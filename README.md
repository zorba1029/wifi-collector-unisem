# collector-stations

![Overall system architecture](docs/images/architecture.svg)

*Overall system architecture — this project is highlighted.*

Stream-processing stage of the Istanbul Metrobus Wi-Fi passenger-flow system. It consumes raw sensor messages from Kafka, splits them into one record per detected device, enriches each record with station information, removes duplicates with Redis, and produces the result to two Kafka topics for the analyzer.

한국어: [README-ko.md](README-ko.md)

> **Project status.** This system was built as a PoC/trial and was never used commercially. The Wi-Fi sensors detected fewer than half of the smartphones actually present, so although the analysis algorithm was useful, the sensors could not collect enough valid data.

## Why this project matters

Although it never reached commercial use, this project meant a great deal to me as a developer. Building on three things — **the Actor model (Akka) as a concurrency model**, **functional programming (Scala)**, and **distributed data processing with Kafka** — I designed and implemented an entire system of four programs, from start to finish, entirely on my own.

### Concurrency inside a process: actors

In the three programs written in Scala, I designed and implemented each responsibility as its own actor class. An actor owns its state alone and communicates with other actors only through messages, so concurrency can be handled without locks.

On top of that, some consumers create and run several instances of the same actor at once: 10 `ConsumerActor`s in the collector, and 10 `ConsumerActor`s and 5 `LogProcessActor`s in the analyzer. Each actor owns its own Kafka consumer and belongs to the same consumer group, so Kafka distributes the partitions of the topic among the actors, and the actors process them in parallel without interfering with one another.

### Concurrency between processes: Kafka

I extended the same idea to the space between programs. The programs on the main data path never call each other directly. An earlier stage leaves messages on a topic, and a later stage reads that topic; that is the only way they cooperate. Each program can therefore be started, stopped and scaled on its own. Several applications working together with Kafka between them behave just like actors inside one actor system.

### The similarity between the Actor model and the Kafka model

While building this system I came to notice that, by coincidence, the Actor model and the Kafka model are remarkably alike.

| Actor model (Akka) | Kafka model |
|---|---|
| Actor | Application (consumer) |
| Mailbox | Topic partition |
| Message | Record |
| Router pool of identical actors | Consumer group |
| An actor processes one message at a time | A partition is read in order by one consumer of the group |
| No shared state; communication only by messages | No direct calls between programs; communication only through topics |
| The sender need not know where the receiving actor is | The producer need not know who reads, or how many programs do |

The two models probably resemble each other because both stand on the same principle: share no state, and cooperate only through asynchronous messages. There are differences too. An actor's mailbox lives in the memory of one process and a message is gone once it is read, whereas a Kafka topic is a log kept on disk that can be read again and that crosses process and machine boundaries. In other words, Kafka extends the idea of the Actor model beyond the process, to the whole system.

I believe that programming with Kafka is a very large structural and design change — one that shifts a developer's programming paradigm. The starting point of design moves from wiring programs together with function calls and request–response, to independent programs cooperating around a flow of messages. This project is my record of designing and implementing that change myself, on both the actor side and the Kafka side.

### In this project

This is the program with the most actor design in it. Five kinds of actors each take one responsibility, and `ConsumerActor`, `ProducerActor` and `StationPassengerCounterActor` each run as 10 concurrent instances. At the same time the program as a whole is one stage of the pipeline — it reads from an input topic and writes to two output topics — and so behaves like a single actor at the system level. It is where actors inside a process and Kafka between processes meet in one program.

### Functional programming in the code

- Actors exchange only immutable `case class` / `case object` messages.
- A missing field or an unknown sensor is an `Option`, and a JSON decoding failure is an `Either`; both are handled by pattern matching instead of `null` checks and exceptions.
- A batch message becomes per-device records through `map` and `filter` pipelines, and the log path is a chain of `filter` → `filter` → `foreach`.
- Mutable state (`var`, a mutable `HashMap` in the aggregation actor) exists, but only inside actors.
- The imperative parts are a legacy of the first version, which was written in Java before the project was developed again in Scala.

Details and code are in [ARCHITECTURE.md](ARCHITECTURE.md), section 5.8.

## Position in the pipeline

![Position of this project in the system](docs/images/position.svg)

```
http-receiver ──▶ Kafka A (topic-wifi-data-trial) ──▶ collector-stations ──┬─▶ Kafka B (topic-analyzer-trial)   ──▶ analyzer: visit/flow statistics
                                                          ▲      │         └─▶ Kafka B (topic-device-log-trial) ──▶ analyzer: raw detection log
                                         sensor-station   │      ▼
                                         mapping (HTTP)   │    Redis (duplicate detection)
                                                      api-server
```

State is kept only in Redis and in memory. The database is not used.

### All projects

The system consists of the following four projects.

| # | Project | Technology | Role | GitHub |
|---|---|---|---|---|
| 1 | http-receiver | Node.js · Express | Receives sensor events over HTTP and produces them to Kafka | [zorba1029/wifi-receiver-unisem](https://github.com/zorba1029/wifi-receiver-unisem) |
| 2 | **collector-stations** (this project) | Scala · Akka · Redis | Splits, enriches and de-duplicates the records, then produces them to Kafka | [zorba1029/wifi-collector-unisem](https://github.com/zorba1029/wifi-collector-unisem) |
| 3 | analyzer | Scala · Akka · Quartz | Computes visit and flow statistics and stores the results in the database | [zorba1029/wifi-analyzer-unisem](https://github.com/zorba1029/wifi-analyzer-unisem) |
| 4 | api-server | Scala · Akka HTTP | Receives sensor status reports and serves the sensor-to-station mapping | [zorba1029/wifi-api-server-unisem](https://github.com/zorba1029/wifi-api-server-unisem) |

Data flows through 1 → 2 → 3; 4 is a support server for sensor status reports and the mapping.

## Tech stack

Scala 2.13.8, sbt 1.1.1, Akka 2.5.11, Akka HTTP 10.1.0 (client), kafka-clients 1.0.0, Jedis 2.9.0, circe 0.9.3, akka-quartz-scheduler, Logback.

## What it does

1. **Split and enrich.** Each input message holds one sensor's list of detected devices. `ConsumerActor` turns it into one `DeviceRecord` per device and attaches the sensor type, station ID and station name. The sensor-to-station mapping is fetched from the api-server every 10 minutes. Messages from unknown sensors, and messages whose version is not `S200-S`, are dropped.
2. **Statistics path.** A record is forwarded to `topic-analyzer-trial` only when the same device has been seen at the same station by both a gate sensor (`T`) and a platform sensor (`P`) within 5 minutes; only the second detection is sent. This keeps devices that merely pass by a station out of the statistics.
3. **Log path.** Records from `P`/`T` sensors that are less than 30 minutes old are de-duplicated per station and device (10 seconds in Redis, plus the current 30-second window in memory) and sent to `topic-device-log-trial`.

Output record:

```json
{ "sensorID": "2804", "sensorType": "P", "stationID": "28", "stationName": "Florya", "deviceID": "...", "power": -20, "dsStatus": 1, "datetime": "2018-09-03 11:43:45" }
```

## Actors

![collector-stations actor topology](docs/images/actors.svg)

| Actor | Instances | Responsibility |
|---|---|---|
| `ConsumerActor` | `consumer_count` (10) | Consume Kafka A, decode, enrich, dispatch |
| `StationInfoUpdateActor` | 1 | Fetch `/StationLayoutInfo` and `/StationIdNameList` from the api-server |
| `ProducerActor` | 10 | Statistics path: `DoubleRedisHandler` filter, produce to `topic-analyzer-trial` |
| `StationPassengerCounterActor` | 10 | Log path: 30-minute filter and Redis de-duplication |
| `PassengerCountAggregateActor` | 1 | Log path: per-window de-duplication, produce to `topic-device-log-trial` |

Each `ConsumerActor` owns one `KafkaConsumer`, so the input topic needs at least as many partitions as `consumer_count`.

## Configuration

Main keys of the `collector` block in `application.conf`:

| Key | Meaning |
|---|---|
| `consumer.collector_topic`, `collector_group`, `collector_broker_info` | Input topic, consumer group, Kafka A address |
| `consumer.consumer_count` | Size of every actor pool |
| `producer.analyzer_topic`, `device_log_topic`, `analyzer_broker_info` | Output topics and Kafka B address |
| `redis_server.redis_server_ip` | Redis address |
| `api_service.server_ip_port` | api-server address |
| `adjust_sensor_time_delta` | Hours added to each record's timestamp |
| `debug_timezone_delta` | Hours added to the current time for the 30-minute filter |

## Build and run

Redis, both Kafka brokers and the api-server must be running first.

```bash
sbt assembly
```

```bash
java -Dconfig.file=collector.conf -cp target/scala-2.13/metrobus-collector-stations.jar com.unisem.metrobus.collector.MetrobusCollectorMain
```

A lock on `/tmp/lock_collector` prevents a second instance. Logs go to `logs/collector.log`.

### Starting the whole system

Start the parts in this order: Kafka A and B with their topics → Redis → MySQL/MariaDB with the pre-existing tables → api-server → collector-stations → analyzer → http-receiver. The reasons, the partition counts each topic needs and a test request are in [ARCHITECTURE.md](ARCHITECTURE.md), section 4.3. The order is derived from the code and has not been run.

## Known issues

- If the api-server does not respond, the mapping stays empty and every message is dropped while offsets are still committed.
- `DoubleRedisHandler` was changed on 2026-12-18 to match sensor types `T`/`P`. Before that it compared against `gate`/`platform` and nothing reached the statistics path. The change has not been built or run.
- If `debug_timezone_delta` does not match the server time zone, the 30-minute filter drops every record on the log path.
- Offsets are auto-committed and nothing is retried, so delivery is effectively at-most-once.
- `build.sbt` pins `akka-slf4j_2.12` under Scala 2.13 and omits the package in `mainClass`; `scripts/run-server.sh` refers to a JAR name different from `assemblyJarName`.
- `application.conf` contains a database password in plain text.

## Further reading

[ARCHITECTURE.md](ARCHITECTURE.md) describes the whole system (sections 1–4) and this project in detail (section 5). A Korean version is in [ARCHITECTURE-ko.md](ARCHITECTURE-ko.md). Section 4.3 gives the start order of the whole system, section 5.7 the data formats, and section 5.8 the functional-programming techniques used in the code.
