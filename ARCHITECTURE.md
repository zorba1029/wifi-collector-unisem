# Istanbul Metrobus Wi-Fi Passenger-Flow Analysis System — Architecture and Data Flow

한국어: [ARCHITECTURE-ko.md](ARCHITECTURE-ko.md)

![System overview](docs/images/architecture.svg)

- Reader: myself, the developer of this system. This is a record for understanding again later what I implemented in 2018
- Purpose: to understand the responsibility boundaries of the four programs and how data flows between them
- Level: design level (components, interfaces, processing rules). For configuration values and code details, see each project's source
- Layout: sections 1–4 describe the whole system (identical to `ARCHITECTURE.md` in the parent directory); section 5 describes the project in this directory (`collector-stations`) in detail
- Basis: written by reading the source code and configuration files as of 2026-12-18. Nothing here was confirmed by running the programs

## Project background

This project was developed as a PoC/trial and was never used commercially. The Wi-Fi data that the sensors collected from nearby smartphones covered fewer than half of the smartphones actually present. The algorithm that computes visits and flows was useful, but the Wi-Fi sensors could not collect data at a sufficient and valid level.

The project was first started in Java, in a hurry. Later, when there was more time, it was developed again in Scala. For that reason some Java-style code remains in the Scala sources as a legacy: `null` checks, exception handling with `try`/`catch`, and imperative JDBC code. The parts added later, such as JSON decoding into `Either` and message fields declared as `Option`, are closer to idiomatic Scala.

## 1. Summary

The system collects the devices (MAC addresses) detected by Wi-Fi sensors installed at Metrobus stations, computes the number of visitors per station per hour and the number of movements between stations, and stores the results in a database. Data flows in one direction: `sensor → http-receiver → Kafka → collector → Kafka → analyzer → DB`.

Two things found in the code differ from the earlier understanding.

1. **The api-server is not a result-query API for a web UI.** It is an internal support server that receives sensor status reports (`/StatusReport`, `/StatusMessage`) and provides the sensor-to-station mapping to the collector (`/StationLayoutInfo`, `/StationIdNameList`). It has no endpoint that reads the statistics tables. The web UI is presumably a different program, not among these four projects, that reads the database directly.
2. **The collector's statistics-path filter compared the sensor type against `gate`/`platform`.** The `SENSOR` table in the database uses `T`/`P`, so no data reached the statistics path. This was changed to `T`/`P` on 2026-12-18 (section 4.2).

## 2. Overall structure

```
 Wi-Fi sensor
   │ HTTP POST
   ▼
┌──────────────────────┐   /StatusReport, /StatusMessage,      ┌──────────────────────┐
│ http-receiver        │   /StationLayoutInfo (proxy)          │ api-server           │
│ Node.js/Express :8080│ ────────────────────────────────────▶ │ Akka HTTP :9000      │
└──────────┬───────────┘                                       └───┬──────────────▲───┘
           │ /EventReceiver                                        │ read/write   │ mapping query
           ▼                                                       ▼              │ every 10 min
   Kafka A (:9092)                                          metro_istanbul DB     │
   topic-wifi-data-trial                                    (SENSOR, STATION,     │
           │                                                 SensorStatus,        │
           ▼                                                 statusReport)        │
┌──────────────────────┐                                                          │
│ collector-stations   │ ─────────────────────────────────────────────────────────┘
│ Scala/Akka + Redis   │
└──────┬─────────┬─────┘
       │         │
       ▼         ▼
   Kafka B (:9093)
   topic-analyzer-trial      topic-device-log-trial
       │                              │
       ▼                              ▼
┌─────────────────────────────────────────────┐
│ analyzer (Scala/Akka + Quartz)              │
│  ConsumerActor ×10      LogProcessActor ×5  │
└──────┬──────────────────────────┬───────────┘
       ▼                          ▼
 metro_istanbul DB            ISTB1 DB
 global_dev_tbl               ISTB2 (raw device-detection log)
 station_stats_hourly/monthly
 flows_stats_hourly/monthly
```

| Program | Technology | Input | Output | Responsibility |
|---|---|---|---|---|
| http-receiver | Node.js, Express, kafka-node | Sensor HTTP POST | Kafka A | Entry point for sensors. Attaches the receive time and produces to Kafka; forwards status-related requests to the api-server |
| collector-stations | Scala, Akka, Redis (Jedis) | Kafka A, api-server | Kafka B (2 topics) | Splits per-sensor batch messages into per-device records, attaches station information, removes duplicates |
| analyzer | Scala, Akka, Quartz, HikariCP | Kafka B | MySQL/MariaDB | Computes visit and flow statistics, stores the raw log, manages table partitions, runs the monthly aggregation |
| api-server | Scala, Akka HTTP | HTTP | MySQL/MariaDB | Records sensor status and replies with sensor settings; provides the sensor-to-station mapping |

The Kafka brokers are separated into one for collection (A, port 9092) and one for analysis (B, port 9093). The collector and the analyzer prevent duplicate instances with file locks on `/tmp/lock_collector` and `/tmp/lock_analyzer` respectively.

## 3. Data flow

### 3.1 Sensor → http-receiver → Kafka A

A sensor sends JSON with `POST /EventReceiver`. The http-receiver reads `SSID` (sensor ID), `EVENTS` (device list) and `version` from the body, produces the following to `topic-wifi-data-trial`, and immediately replies `{status: 'ok'}` regardless of the Kafka send result.

```json
{ "sensorID": "2804", "datetime": "<receive time, epoch ms>", "events": [ { "MAC": "...", "RSSI": -59, "DSSTATUS": 1 } ], "version": "S200-S" }
```

`datetime` is not a time sent by the sensor; it is the server receive time plus `timezone_delta` hours. Every later stage treats this value as local time. No authentication or input validation is performed.

### 3.2 collector: split, enrich, de-duplicate

`ConsumerActor` (10 instances in the same consumer group) reads each message and splits it into one `DeviceRecord` per device. Using the mapping refreshed from the api-server every 10 minutes, it looks up the sensor type, station ID and station name from the sensor ID and attaches them. Messages from sensors not in the mapping, and messages whose version is not `S200-S`, are discarded.

```json
{ "sensorID": "2804", "sensorType": "P", "stationID": "28", "stationName": "Florya", "deviceID": "<MAC or hash>", "power": -20, "dsStatus": 1, "datetime": "2018-09-03 11:43:45" }
```

The split records leave through two paths.

| Path | Actors | Condition to pass | Target topic |
|---|---|---|---|
| Statistics path | `ProducerActor` + `DoubleRedisHandler` | The same device is detected at the same station by both a gate sensor and a platform sensor within 5 minutes; only the second detection is sent | `topic-analyzer-trial` |
| Log path | `StationPassengerCounterActor` → `PassengerCountAggregateActor` | The sensor type is `P` or `T`, the record is less than 30 minutes old, and the station–device pair is seen for the first time within 10 seconds (Redis) and within the current 30-second aggregation window (memory) | `topic-device-log-trial` |

The statistics-path condition exists to exclude devices that merely pass by a station and to count only devices that actually entered it. The Redis keys have the forms `gate##station#device`, `platform##station#device` and `p_count##station#device`.

### 3.3 analyzer: statistics and log storage

**Statistics path (`ConsumerActor` ×10).** `global_dev_tbl` keeps each device's state for the day (last station, last detection time). Every incoming record is handled by the following rules.

| Device state for the day | Action |
|---|---|
| No record today | Register the device; visit +1 for that station in that hour |
| Same station, more than 30 minutes since the last detection | Visit +1 for that station; update the last detection time |
| Same station, within 30 minutes | Nothing |
| Different station | Visit +1 for the new station; flow +1 (previous station → new station); update the device's station and time |

Visits are recorded in `station_stats_hourly` and flows in `flows_stats_hourly`. Both tables have one row per day with columns `hour_00` to `hour_23`, and the column for the hour is incremented by one.

**Log path (`LogProcessActor` ×5).** Records are buffered in memory and bulk-inserted into `ISTB1.ISTB2` as (sensor ID, device, RSSI, time) when 1,000 records have accumulated or 5 seconds have passed.

**Scheduled jobs.**

- Every hour (`DailyScheduleActor`): creates today's and tomorrow's daily partitions for the three tables, and pre-inserts zero-filled rows into the statistics tables based on the `STATION` list. For `global_dev_tbl` it drops partitions that are 3–4 days old.
- Monthly aggregation (`MonthlyJob`, Quartz): sums last month's hourly statistics and stores them in `station_stats_monthly` and `flows_stats_monthly`. The trigger is currently set to a 5-minute test schedule; the trigger for the 1st of each month is commented out.

### 3.4 api-server and the sensor status path

Sensors also send status reports to the http-receiver's address, and the http-receiver proxies them to the api-server (port 9000).

| Endpoint | Caller | Behavior |
|---|---|---|
| `POST /StatusReport` | Sensor (via proxy) | Writes to `statusReport` (deleting rows older than one hour), updates the last report time, IP and detection count in `SensorStatus`, and replies with that sensor's reporting interval (`ReportInt`) and minimum RSSI (`PowerMin`) |
| `POST /StatusMessage` | Sensor (via proxy) | Only logs the body and replies `ok` |
| `GET /StationLayoutInfo` | collector | List of (sensor ID, sensor type, station ID) from the `SENSOR` table |
| `GET /StationIdNameList` | collector | List of (station ID, station name) from the `STATION` table |

Through the `/StatusReport` reply, the values in the `SensorStatus` table remotely control each sensor's reporting interval and sensitivity threshold.

## 4. Storage and points to verify

### 4.1 Database tables

| DB | Table | Written by | Content |
|---|---|---|---|
| metro_istanbul | `SENSOR`, `STATION` | (managed externally) | Sensor-to-station mapping, station names. Read by the api-server and the analyzer |
| metro_istanbul | `SensorStatus`, `statusReport` | api-server | Sensor settings and status; status reports of the last hour |
| metro_istanbul | `global_dev_tbl` | analyzer | Each device's state for the day. Daily partitions, kept for about 3 days |
| metro_istanbul | `station_stats_hourly`, `flows_stats_hourly` | analyzer | Visits per station, flows between stations. Daily partitions |
| metro_istanbul | `station_stats_monthly`, `flows_stats_monthly` | analyzer | Monthly totals |
| ISTB1 | `ISTB2` | analyzer | Raw device-detection log |

### 4.2 Inconsistencies between code and configuration

1. **Sensor type values did not match.** The api-server returns `T`/`P` from `SENSOR.SensorType` as they are, and the collector's `ConsumerActor` also branches on `P`/`T`. However, `DoubleRedisHandler` handled only `gate`/`platform` and returned `false` for anything else, so no record left for `topic-analyzer-trial`. It was changed to `T` (gate) / `P` (platform) on 2026-12-18 (**resolved**; not built or run). The Redis key prefixes (`gate##`, `platform##`) were left unchanged.
2. **Time correction is scattered across several places.** The http-receiver (`timezone_delta`), the collector (`adjust_sensor_time_delta`, `debug_timezone_delta`), and the analyzer and api-server (`timezone_delta`) each add hours to the server's local time. The values in the repository (-6, 0, -6, 0, -6) appear to be for a development machine in Korea; if the server time zone changes, all of them must be adjusted again. In particular, the collector's 30-minute filter discards every log-path record when this value is off.
3. **The configurations point at different targets.** In the repository defaults, the http-receiver and the collector point at the database on `192.168.0.181:3306`, while the analyzer and the api-server point at `211.43.12.68:3307`. The http-receiver and the collector do not use the database in the active code, so this does not affect behavior.
4. **Unused code in the http-receiver.** Of the 1,843 lines in `wifi.data.controller.js`, only about 280 belong to this system; the rest are query functions from another project (PacketCyber) that are not wired to the router.
5. **The configuration files contain database account passwords in plain text.** They need to be separated out before the repository is shared.

### 4.3 Running the whole system

The order below follows from what each program needs when it starts. It is derived from the code and configuration and has not been run.

| Step | What to start or prepare | Reason |
|---|---|---|
| 1 | Kafka A (:9092) with `topic-wifi-data-trial`; Kafka B (:9093) with `topic-analyzer-trial` and `topic-device-log-trial` | Every consuming actor owns one `KafkaConsumer`, so a topic needs at least as many partitions as its actor pool (10, 10 and 5 respectively) for every actor to receive work |
| 2 | Redis (localhost) | Duplicate detection in the collector |
| 3 | MySQL/MariaDB: `SENSOR`, `STATION`, `SensorStatus`, `statusReport` in `metro_istanbul`; `ISTB2` in `ISTB1` | No program creates these tables. The statistics tables are created by the analyzer |
| 4 | api-server (:9000) | The collector discards every message while it has no sensor-to-station mapping |
| 5 | collector-stations | Needs steps 1, 2 and 4 |
| 6 | analyzer | Needs steps 1 and 3. It does not depend on the collector at start-up |
| 7 | http-receiver (:8080) | Started last, so that sensor events are accepted only when the later stages are ready |

The topic-creation commands in the analyzer README create `topic-analyzer-trial` with 5 partitions and `topic-device-log-trial` with 3. With those values only 5 of the 10 `ConsumerActor`s and 3 of the 5 `LogProcessActor`s are assigned a partition.

A test request to the entry point looks like this.

```bash
curl -X POST http://localhost:8080/EventReceiver -H 'Content-Type: application/json' -d '{"SSID":"2804","EVENTS":[{"MAC":"AA:BB:CC:DD:EE:FF","RSSI":-59,"DSSTATUS":1}],"version":"S200-S"}'
```

- The sensor ID (`SSID`) must exist in the `SENSOR` table; otherwise the collector discards the message.
- Log path: if the sensor type is `P` or `T`, the record is inserted into `ISTB1.ISTB2` within about 5 seconds.
- Statistics path: the same MAC must be reported by a `T` sensor and a `P` sensor of the same station within 5 minutes. The second request then increases `station_stats_hourly`.
- If the time corrections in section 4.2 do not match the server time zone, the log path discards every record.

## 5. This project in detail: collector-stations

The collector turns per-sensor batch messages into per-device records, attaches station information, and sends only the records needed downstream to Kafka B. It keeps state only in Redis (duplicate detection) and in memory (sensor-to-station mapping, 30-second aggregation); it does not use the database.

### 5.1 Source layout

| File | Role |
|---|---|
| `MetrobusCollectorMain.scala` | Entry point. Prevents duplicate instances with a file lock, then starts `ConsumerContainer` |
| `ConsumerContainer.scala` | Creates the actors and manages the shutdown order |
| `InstanceChecker.scala` | File lock on `/tmp/lock_collector`; prints the configuration at start-up |
| `actors/ConsumerActor.scala` | Consumes Kafka A, splits messages, attaches station information |
| `actors/StationInfoUpdateActor.scala` | Fetches the mapping from the api-server and keeps it in memory |
| `actors/ProducerActor.scala` | Statistics path. Sends records that pass `DoubleRedisHandler` to `topic-analyzer-trial` |
| `actors/StationPassengerCounterActor.scala` | Log path, stage 1. Time filter and Redis duplicate check |
| `actors/PassengerCountAggregateActor.scala` | Log path, stage 2. Removes duplicates within the 30-second window, then sends to `topic-device-log-trial` |
| `redis/DoubleRedisHandler.scala` | Decides whether a device was detected by both gate and platform |
| `redis/PassengerCounterRedisHandler.scala` | Duplicate check within 10 seconds |
| `redis/RedisPool.scala` | Jedis pool. Defines the retention time for duplicate checks (`TIME_WINDOW` = 300 seconds) |
| `messages/Messages.scala` | Actor messages and the definitions of `WifiRecordEx` and `DeviceRecord` |
| `db/DBDataSource.scala` | HikariCP pool. Currently not initialized |

### 5.2 Actor topology

![collector-stations actor topology](docs/images/actors.svg)

```
StationInfoUpdateActor (1) ◀── mapping request every 10 min ── ConsumerActor (×10)
        │ HTTP GET every 10 min                               │
        ▼                                                     ├─ all records ─▶ ProducerActor (×10) ─▶ topic-analyzer-trial
    api-server                                                │
                                                              └─ type P/T ─▶ StationPassengerCounterActor (×10)
                                                                                   │
                                                                                   ▼
                                                                   PassengerCountAggregateActor (1) ─▶ topic-device-log-trial
```

All pool sizes follow `consumer_count` (10 in the repository) and distribute work round-robin. Each `ConsumerActor` owns one `KafkaConsumer`, so the input topic needs at least 10 partitions for all 10 to do work.

### 5.3 Processing order

**ConsumerActor.** It requests the mapping 2–3 seconds after start and begins subscribing after 5 seconds. It repeats `poll(3000)` → process → send `ConsumeRecord` to itself. One message is processed as follows.

1. Decode `WifiRecordEx` with circe. Discard the message if decoding fails or if any of `sensorID`, `datetime`, `events` is missing.
2. Add `adjust_sensor_time_delta` hours to `datetime` (epoch ms) and format it as a `yyyy-MM-dd HH:mm:ss` string.
3. Look up (sensor type, station ID) by sensor ID. If it is not in the mapping, log an error and discard the message.
4. Build a `DeviceRecord` per device only when `version` is `S200-S` (a missing version is treated as `S200-S`).
5. If the sensor type is `P` or `T`, send the list to `StationPassengerCounterActor`.
6. Send the whole list to `ProducerActor`.

**Statistics path (`DoubleRedisHandler`).** For each station–device pair it keeps a gate key (`gate##station#device`) and a platform key (`platform##station#device`) for 5 minutes.

| Incoming record | Opposite key | Own key | Result |
|---|---|---|---|
| Gate (`T`) | present | absent | Write own key, **send** |
| Gate (`T`) | absent | absent | Write own key only |
| Platform (`P`) | present | absent | Write own key, **send** |
| Platform (`P`) | absent | absent | Write own key only |
| Either | — | present | Nothing |

So when a device is detected by both gate and platform at one station within 5 minutes, only the second detection goes to the analyzer. The direction (gate→platform or platform→gate) is not distinguished.

**Log path.** `StationPassengerCounterActor` keeps only records whose time is within the last 30 minutes relative to (current time + `debug_timezone_delta`), and lets a record through only when the key `p_count##station#device` (kept for 10 seconds) does not exist. `PassengerCountAggregateActor` holds a per-station device map in memory and sends only devices that were not yet in the map to `topic-device-log-trial`. Every 30 seconds (Quartz `Every30Seconds`) it writes the per-station counts to the log and clears the map. The 30-second totals themselves are not stored.

**Shutdown.** The shutdown hook stops consumers → producers → mapping actor → counters → aggregate actor in that order, then closes the Redis pools and the actor system.

### 5.4 Configuration (the `collector` block of `application.conf`)

| Key | Meaning | Value in the repository |
|---|---|---|
| `consumer.collector_topic`, `collector_group` | Input topic and consumer group | `topic-wifi-data-trial`, `group-wifi-data-trial-product` |
| `consumer.collector_broker_info` | Kafka A address | port 9092 |
| `consumer.consumer_count` | Size of each actor pool | 10 |
| `producer.analyzer_topic`, `device_log_topic` | Output topics | `topic-analyzer-trial`, `topic-device-log-trial` |
| `producer.analyzer_broker_info`, `analyzer_acks` | Kafka B address and acks | port 9093, 1 |
| `redis_server.redis_server_ip` | Redis address | localhost |
| `api_service.server_ip_port`, `station_layout_info_url` | api-server address and path | port 9000, `StationLayoutInfo` |
| `adjust_sensor_time_delta` | Correction of the record time (hours) | 0 |
| `debug_timezone_delta` | Correction of the current time for the 30-minute filter (hours) | -6 |
| `timezone_delta` | Not read by the code | -9 |

### 5.5 Build and run

```bash
sbt assembly
```

```bash
java -Dconfig.file=collector.conf -cp target/scala-2.13/metrobus-collector-stations.jar com.unisem.metrobus.collector.MetrobusCollectorMain
```

Redis, Kafka A/B and the api-server must be up before starting.

### 5.6 Points to note

1. **If the api-server does not respond, every message is discarded.** While the mapping is empty, `ConsumerActor` keeps committing offsets while discarding records, so the data of that period cannot be recovered.
2. **`DoubleRedisHandler` was changed to `T`/`P` on 2026-12-18.** Before that it compared against `gate`/`platform` and no record left through the statistics path. The change has not been built or run.
3. **If `debug_timezone_delta` does not match the server time zone, every log-path record is discarded by the 30-minute filter.**
4. Offsets are auto-committed and failed processing is not retried, so the delivery guarantee is close to at-most-once.
5. Inside the actors, `poll(3000)`, Redis calls and `Await.ready` (up to 30 seconds) run directly on the default dispatcher.
6. `build.sbt` uses Scala 2.13.8 but pins `akka-slf4j_2.12` 2.4.17, and `mainClass` lacks the package name. The script (`scripts/run-server.sh`) refers to `metrobus-collector-actor.jar`, while `assemblyJarName` is `metrobus-collector-stations.jar`.

### 5.7 Data formats

**Input** (`topic-wifi-data-trial`) is decoded into `WifiRecordEx`. Every field is an `Option`, so a missing field does not fail decoding; the code decides what to do with each missing value.

```scala
case class DevProps(MAC: String, RSSI: Int, DSSTATUS: Int)
case class WifiRecordEx(sensorID: Option[String], `type`: Option[String] = None, `datetime`: Option[String],
                        events: Option[List[DevProps]], version: Option[String] = None)
```

**Output** (both `topic-analyzer-trial` and `topic-device-log-trial`) is one `DeviceRecord` per device, serialized as JSON.

| Field | Source | Example |
|---|---|---|
| `sensorID` | Input message | `"2804"` |
| `sensorType` | Mapping from the api-server | `"P"` (platform) or `"T"` (gate) |
| `stationID` | Mapping from the api-server | `"28"` |
| `stationName` | Mapping from the api-server (optional) | `"Florya"` |
| `deviceID` | `MAC` | MAC address or its hash |
| `power` | `RSSI` | `-59` |
| `dsStatus` | `DSSTATUS` | `1` |
| `datetime` | Input `datetime` + `adjust_sensor_time_delta` hours | `"2018-09-03 11:43:45"` |

**Redis keys** (all are hashes with an expiry).

| Key | Written by | Expiry | Meaning |
|---|---|---|---|
| `gate##<stationID>#<deviceID>` | `DoubleRedisHandler` | 300 s | The device was seen by a gate sensor of the station |
| `platform##<stationID>#<deviceID>` | `DoubleRedisHandler` | 300 s | The device was seen by a platform sensor of the station |
| `p_count##<stationID>#<deviceID>` | `PassengerCounterRedisHandler` | 10 s | The device was already passed to the log path |

**Mapping kept in memory** (refreshed every 10 minutes): `sensorID → (sensorType, stationID)` and `stationID → stationName`, both immutable `Map`s.

### 5.8 Functional programming in the code

The data handling is written in a functional style; state and side effects stay imperative but are confined inside actors.

| Technique | Where | What it does |
|---|---|---|
| Immutable messages as `case class` / `case object` | `messages/Messages.scala` | Actors exchange only these values, so nothing mutable crosses an actor boundary |
| `Option` instead of `null` | `WifiRecordEx`, `sensorToStationMap.get(sensorID)` | A missing field or an unknown sensor is a value (`None`) that the code must handle by pattern matching |
| `Either` for failure | `decode[WifiRecordEx](body) match { case Right(..) / case Left(..) }` | A JSON decoding failure is a value, not an exception |
| Pattern matching | `receive`, sensor type and version branches | One `match` per decision, including destructuring `Some((sensorType, stationId))` |
| Collection pipelines | `ConsumerActor`, `StationPassengerCounterActor` | Records are transformed with `map`/`filter` instead of loops (below) |
| Immutable `Map` replaced as a whole | Sensor-to-station mapping | An update swaps the reference; readers never see a half-updated map |

```scala
// ConsumerActor: one batch message -> a list of per-device records
devList.map(item => DeviceRecord(sensorID, sensorType, stationId, stationName,
                                 item.MAC, item.RSSI, item.DSSTATUS, localDTStr))
       .filter(_.isValid)

// StationPassengerCounterActor: time filter -> Redis duplicate check -> send
records.filter(isWithin30Minutes)
       .filter(redisHandler.process(actorId, jedis, _))
       .foreach(sendToAggregator)
```

The second snippet is condensed from the code; the first filter is an inline function there.

Where the code is not functional: actor state is held in `var`s and, in `PassengerCountAggregateActor`, in mutable `HashMap`s; `DeviceRecord.isValid` checks for `null`; and Redis and HTTP calls block inside the actors. The actor boundary is what keeps this mutable state safe — only one message is processed at a time.

**Why these parts remain.** They are a legacy of the first version, which was written in Java before the project was developed again in Scala (see "Project background"). The code was converted step by step, so the newer a part is, the more functional its style. A comment in `Messages.scala`, "2018/5/25, modified DeviceRecord class to case class", records one step of that conversion.
