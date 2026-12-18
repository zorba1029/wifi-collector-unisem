# 이스탄불 메트로버스 WiFi 승객 흐름 분석 시스템 — 전체 구조와 데이터 흐름

English: [ARCHITECTURE.md](ARCHITECTURE.md)

![시스템 전체 구성도](docs/images/architecture-ko.svg)

- 독자: 이 시스템을 개발한 본인. 2018년에 구현한 내용을 나중에 다시 파악하기 위한 기록이다
- 용도: 4개 프로그램의 책임 경계와 데이터 흐름을 파악한다
- 수준: 설계 수준(구성 요소, 인터페이스, 처리 규칙). 설정값과 코드 상세는 각 프로젝트의 소스를 참조한다
- 구성: 1~4절은 시스템 전체 설명(상위 디렉토리 `ARCHITECTURE-ko.md`와 동일), 5절은 이 디렉토리의 프로젝트(`collector-stations`) 상세이다
- 근거: 2026-12-18 기준 소스 코드와 설정 파일을 읽어 정리했다. 프로그램을 실행해 확인한 내용은 아니다

## 프로젝트 배경

이 프로젝트는 PoC/Trial 목적으로 개발되었으며 상용으로 사용되지는 않았다. 센서가 수집한 주변 스마트폰의 WiFi 데이터가 실제 스마트폰 수의 1/2에도 미치지 못했기 때문이다. 방문·이동을 계산하는 알고리즘은 유용했으나, WiFi 센서가 충분하고 유효한 수준의 데이터를 수집하지 못했다.

이 프로젝트는 처음에 Java로 급하게 시작했고, 이후 여유가 생겼을 때 Scala로 다시 개발했다. 그래서 Scala 소스에는 Java 방식의 코드가 레거시로 남아 있다. `null` 검사, `try`/`catch`를 사용한 예외 처리, 명령형 JDBC 코드가 그렇다. 나중에 추가한 부분, 예를 들어 JSON을 `Either`로 디코딩하는 코드와 `Option`으로 선언한 메시지 필드는 Scala다운 방식에 더 가깝다.

## 1. 요약

이 시스템은 메트로버스 역에 설치된 WiFi 센서가 감지한 단말(MAC)을 수집하여, 역별 시간대별 방문자 수와 역 간 이동량을 계산해 DB에 저장한다. 데이터는 `센서 → http-receiver → Kafka → collector → Kafka → analyzer → DB` 순서로 한 방향으로 흐른다.

코드에서 확인한 내용 중 기존 이해와 다른 점이 두 가지 있다.

1. **api-server는 웹 화면용 결과 조회 API가 아니다.** 센서 상태 보고를 받고(`/StatusReport`, `/StatusMessage`), collector에 센서-역 매핑 정보를 제공하는(`/StationLayoutInfo`, `/StationIdNameList`) 내부 지원 서버이다. 통계 테이블을 조회하는 엔드포인트는 없다. 웹 화면은 이 4개 프로젝트에 포함되지 않은 다른 프로그램이 DB를 직접 읽는 것으로 추정된다.
2. **collector의 통계 경로 필터가 센서 유형을 `gate`/`platform`으로 비교하고 있었다.** DB의 `SENSOR` 테이블은 `T`/`P`를 사용하므로 통계 경로에 데이터가 전달되지 않는 상태였고, 2026-12-18에 `T`/`P` 기준으로 수정했다(4.2절).

## 2. 전체 구성

```
 WiFi 센서
   │ HTTP POST
   ▼
┌──────────────────────┐   /StatusReport, /StatusMessage,      ┌──────────────────────┐
│ http-receiver        │   /StationLayoutInfo (프록시)          │ api-server           │
│ Node.js/Express :8080│ ────────────────────────────────────▶ │ Akka HTTP :9000      │
└──────────┬───────────┘                                       └───┬──────────────▲───┘
           │ /EventReceiver                                        │ 읽기/쓰기     │ 10분마다
           ▼                                                       ▼              │ 매핑 조회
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
 global_dev_tbl               ISTB2 (단말 감지 원본 로그)
 station_stats_hourly/monthly
 flows_stats_hourly/monthly
```

| 프로그램 | 기술 | 입력 | 출력 | 책임 |
|---|---|---|---|---|
| http-receiver | Node.js, Express, kafka-node | 센서 HTTP POST | Kafka A | 센서 수신 창구. 수신 시각을 붙여 Kafka에 적재하고, 상태 관련 요청은 api-server로 전달 |
| collector-stations | Scala, Akka, Redis(Jedis) | Kafka A, api-server | Kafka B (2개 토픽) | 센서 묶음 메시지를 단말 단위 레코드로 분해하고, 역 정보를 붙이고, 중복을 제거 |
| analyzer | Scala, Akka, Quartz, HikariCP | Kafka B | MySQL/MariaDB | 방문·이동 통계 계산, 원본 로그 적재, 테이블 파티션 관리, 월간 집계 |
| api-server | Scala, Akka HTTP | HTTP | MySQL/MariaDB | 센서 상태 기록 및 센서 설정값 응답, 센서-역 매핑 제공 |

Kafka 브로커는 수집용(A, 포트 9092)과 분석용(B, 포트 9093)으로 분리되어 있다. collector와 analyzer는 각각 `/tmp/lock_collector`, `/tmp/lock_analyzer` 파일 잠금으로 중복 실행을 막는다.

## 3. 데이터 흐름

### 3.1 센서 → http-receiver → Kafka A

센서는 `POST /EventReceiver`로 JSON을 보낸다. http-receiver는 본문의 `SSID`(센서 ID), `EVENTS`(단말 목록), `version`을 읽어 다음 형태로 `topic-wifi-data-trial`에 적재하고, Kafka 전송 결과와 무관하게 즉시 `{status: 'ok'}`를 응답한다.

```json
{ "sensorID": "2804", "datetime": "<수신 시각 epoch ms>", "events": [ { "MAC": "...", "RSSI": -59, "DSSTATUS": 1 } ], "version": "S200-S" }
```

`datetime`은 센서가 보낸 시각이 아니라 서버 수신 시각에 `timezone_delta` 시간을 더한 값이다. 이후 모든 단계는 이 시각을 현지 시각으로 간주한다. 인증이나 입력 검증은 수행하지 않는다.

### 3.2 collector: 분해, 보강, 중복 제거

`ConsumerActor`(10개, 같은 컨슈머 그룹)가 메시지를 읽어 단말 하나당 `DeviceRecord` 하나로 분해한다. 이때 api-server에서 10분마다 갱신하는 매핑으로 센서 ID에서 센서 유형, 역 ID, 역 이름을 찾아 붙인다. 매핑에 없는 센서의 메시지와 `S200-S`가 아닌 버전의 메시지는 버린다.

```json
{ "sensorID": "2804", "sensorType": "P", "stationID": "28", "stationName": "Florya", "deviceID": "<MAC 또는 해시>", "power": -20, "dsStatus": 1, "datetime": "2018-09-03 11:43:45" }
```

분해된 레코드는 두 경로로 나간다.

| 경로 | 담당 액터 | 통과 조건 | 대상 토픽 |
|---|---|---|---|
| 통계 경로 | `ProducerActor` + `DoubleRedisHandler` | 같은 역에서 같은 단말이 5분 이내에 게이트 센서와 플랫폼 센서 양쪽에 감지되었을 때, 두 번째 감지 1건 | `topic-analyzer-trial` |
| 로그 경로 | `StationPassengerCounterActor` → `PassengerCountAggregateActor` | 센서 유형이 `P` 또는 `T`이고, 최근 30분 이내 레코드이며, 같은 역·단말 조합이 10초 이내(Redis)와 현재 30초 집계 구간(메모리) 안에서 처음일 때 | `topic-device-log-trial` |

통계 경로의 조건은 역을 지나가기만 한 단말을 제외하고 실제로 역에 진입한 단말만 세기 위한 것이다. Redis 키는 `gate##역#단말`, `platform##역#단말`, `p_count##역#단말` 형식이다.

### 3.3 analyzer: 통계 계산과 로그 적재

**통계 경로 (`ConsumerActor` ×10).** `global_dev_tbl`에 단말의 당일 상태(마지막 역, 마지막 감지 시각)를 유지하며, 레코드가 들어올 때마다 다음 규칙으로 처리한다.

| 단말의 당일 상태 | 처리 |
|---|---|
| 당일 기록 없음 | 단말 등록, 해당 역의 해당 시간대 방문 +1 |
| 같은 역, 마지막 감지 후 30분 초과 | 해당 역 방문 +1, 마지막 감지 시각 갱신 |
| 같은 역, 30분 이내 | 처리 없음 |
| 다른 역 | 새 역 방문 +1, 이동(이전 역 → 새 역) +1, 단말의 역과 시각 갱신 |

방문은 `station_stats_hourly`, 이동은 `flows_stats_hourly`에 기록한다. 두 테이블 모두 하루 한 행에 `hour_00`~`hour_23` 열을 두고 해당 시간 열을 1씩 증가시키는 구조이다.

**로그 경로 (`LogProcessActor` ×5).** 레코드를 메모리에 모았다가 1,000건이 되거나 5초가 지나면 `ISTB1.ISTB2` 테이블에 (센서 ID, 단말, RSSI, 시각)을 일괄 INSERT한다.

**주기 작업.**

- 매시간(`DailyScheduleActor`): 세 테이블의 오늘·내일 일 단위 파티션을 생성하고, 통계 테이블에는 `STATION` 목록 기준으로 0으로 채운 행을 미리 넣는다. `global_dev_tbl`은 3~4일 지난 파티션을 삭제한다.
- 월간 집계(`MonthlyJob`, Quartz): 지난달 시간대별 통계를 합산해 `station_stats_monthly`, `flows_stats_monthly`에 저장한다. 현재 트리거는 테스트용 5분 주기로 설정되어 있고, 매월 1일 실행 트리거는 주석 처리되어 있다.

### 3.4 api-server와 센서 상태 경로

센서는 http-receiver의 주소로 상태 보고도 보내며, http-receiver는 이를 api-server(포트 9000)로 프록시한다.

| 엔드포인트 | 호출자 | 동작 |
|---|---|---|
| `POST /StatusReport` | 센서 (프록시 경유) | `statusReport`에 기록(1시간 지난 행 삭제), `SensorStatus`의 최종 보고 시각·IP·감지 수 갱신, 해당 센서의 보고 주기(`ReportInt`)와 최소 RSSI(`PowerMin`)를 응답 |
| `POST /StatusMessage` | 센서 (프록시 경유) | 로그만 남기고 `ok` 응답 |
| `GET /StationLayoutInfo` | collector | `SENSOR` 테이블의 (센서 ID, 센서 유형, 역 ID) 목록 |
| `GET /StationIdNameList` | collector | `STATION` 테이블의 (역 ID, 역 이름) 목록 |

`/StatusReport` 응답을 통해 DB의 `SensorStatus` 값으로 센서의 보고 주기와 감도 임계값을 원격 조정하는 구조이다.

## 4. 저장소와 확인이 필요한 사항

### 4.1 DB 테이블

| DB | 테이블 | 쓰는 쪽 | 내용 |
|---|---|---|---|
| metro_istanbul | `SENSOR`, `STATION` | (외부 관리) | 센서-역 매핑, 역 이름. api-server와 analyzer가 읽음 |
| metro_istanbul | `SensorStatus`, `statusReport` | api-server | 센서 설정·상태, 최근 1시간 상태 보고 |
| metro_istanbul | `global_dev_tbl` | analyzer | 단말의 당일 상태. 일 단위 파티션, 약 3일 보관 |
| metro_istanbul | `station_stats_hourly`, `flows_stats_hourly` | analyzer | 역별 방문, 역 간 이동. 일 단위 파티션 |
| metro_istanbul | `station_stats_monthly`, `flows_stats_monthly` | analyzer | 월간 합계 |
| ISTB1 | `ISTB2` | analyzer | 단말 감지 원본 로그 |

### 4.2 코드와 설정의 불일치

1. **센서 유형 값 불일치.** api-server는 `SENSOR.SensorType`의 `T`/`P`를 그대로 내려주고 collector의 `ConsumerActor`도 `P`/`T`로 분기한다. 그러나 `DoubleRedisHandler`는 `gate`/`platform`만 처리하고 그 외에는 `false`를 반환하여, `topic-analyzer-trial`로 나가는 레코드가 없는 상태였다. 2026-12-18에 `T`(게이트)/`P`(플랫폼) 기준으로 수정했다(**해결됨**, 빌드와 실행 검증은 하지 않음). Redis 키 접두어(`gate##`, `platform##`)는 그대로 유지했다.
2. **시각 보정이 여러 곳에 분산.** http-receiver(`timezone_delta`), collector(`adjust_sensor_time_delta`, `debug_timezone_delta`), analyzer·api-server(`timezone_delta`)가 각각 서버 로컬 시각에 시간을 더하는 방식이다. 저장소의 값(-6, 0, -6, 0, -6)은 한국 개발 장비 기준으로 보이며, 서버 시간대가 바뀌면 모두 다시 맞춰야 한다. 특히 collector의 30분 필터는 이 값이 어긋나면 로그 경로 레코드를 전부 버린다.
3. **설정 대상이 서로 다름.** 저장소의 기본 설정에서 http-receiver와 collector는 `192.168.0.181:3306`의 DB를, analyzer와 api-server는 `211.43.12.68:3307`의 DB를 가리킨다. http-receiver와 collector는 현재 활성 코드에서 DB를 사용하지 않으므로 동작에는 영향이 없다.
4. **http-receiver의 미사용 코드.** `wifi.data.controller.js` 1,843줄 중 약 280줄만 이 시스템의 코드이고, 나머지는 다른 프로젝트(PacketCyber)의 조회 함수로 라우터에 연결되어 있지 않다.
5. **설정 파일에 DB 계정 비밀번호가 평문으로 포함되어 있다.** 저장소를 공유하기 전에 분리가 필요하다.

### 4.3 시스템 전체 실행 절차

아래 순서는 각 프로그램이 시작할 때 필요로 하는 것에서 정해진다. 코드와 설정을 근거로 정리한 것이며 실제로 실행해 확인하지는 않았다.

| 순서 | 시작하거나 준비할 것 | 이유 |
|---|---|---|
| 1 | Kafka A(:9092)와 `topic-wifi-data-trial`, Kafka B(:9093)와 `topic-analyzer-trial`, `topic-device-log-trial` | 소비하는 액터마다 `KafkaConsumer`를 하나씩 가지므로, 모든 액터가 일을 받으려면 토픽의 파티션 수가 액터 풀 크기(각각 10, 10, 5) 이상이어야 한다 |
| 2 | Redis(localhost) | collector의 중복 판정에 사용한다 |
| 3 | MySQL/MariaDB: `metro_istanbul`의 `SENSOR`, `STATION`, `SensorStatus`, `statusReport`, `ISTB1`의 `ISTB2` | 이 테이블들은 어느 프로그램도 생성하지 않는다. 통계 테이블은 analyzer가 생성한다 |
| 4 | api-server(:9000) | collector는 센서-역 매핑이 없는 동안 모든 메시지를 버린다 |
| 5 | collector-stations | 1, 2, 4가 필요하다 |
| 6 | analyzer | 1, 3이 필요하다. 시작 시점에 collector에 의존하지 않는다 |
| 7 | http-receiver(:8080) | 뒤 단계가 준비된 뒤에 센서 이벤트를 받도록 마지막에 시작한다 |

analyzer README의 토픽 생성 명령은 `topic-analyzer-trial`을 파티션 5개, `topic-device-log-trial`을 파티션 3개로 만든다. 이 값으로는 `ConsumerActor` 10개 중 5개, `LogProcessActor` 5개 중 3개만 파티션을 배정받는다.

입구에 보내는 시험 요청은 다음과 같다.

```bash
curl -X POST http://localhost:8080/EventReceiver -H 'Content-Type: application/json' -d '{"SSID":"2804","EVENTS":[{"MAC":"AA:BB:CC:DD:EE:FF","RSSI":-59,"DSSTATUS":1}],"version":"S200-S"}'
```

- 센서 ID(`SSID`)가 `SENSOR` 테이블에 있어야 한다. 없으면 collector가 메시지를 버린다.
- 로그 경로: 센서 종별이 `P` 또는 `T`이면 약 5초 안에 `ISTB1.ISTB2`에 레코드가 들어간다.
- 통계 경로: 같은 MAC을 같은 역의 `T` 센서와 `P` 센서가 5분 안에 각각 보고해야 한다. 두 번째 요청에서 `station_stats_hourly`가 증가한다.
- 4.2절의 시간 보정 값이 서버 시간대와 맞지 않으면 로그 경로의 레코드가 모두 버려진다.

## 5. 이 프로젝트 상세: collector-stations

collector는 센서 단위 묶음 메시지를 단말 단위 레코드로 바꾸고, 역 정보를 붙이고, 통계에 쓸 레코드만 골라 Kafka B로 보낸다. 상태는 Redis(중복 판정)와 메모리(센서-역 매핑, 30초 집계)에만 두며 DB는 사용하지 않는다.

### 5.1 소스 구성

| 파일 | 역할 |
|---|---|
| `MetrobusCollectorMain.scala` | 진입점. 파일 잠금으로 중복 실행 방지 후 `ConsumerContainer` 시작 |
| `ConsumerContainer.scala` | 액터 생성과 종료 순서 관리 |
| `InstanceChecker.scala` | `/tmp/lock_collector` 파일 잠금, 시작 시 설정 출력 |
| `actors/ConsumerActor.scala` | Kafka A 소비, 메시지 분해, 역 정보 보강 |
| `actors/StationInfoUpdateActor.scala` | api-server에서 매핑 조회 후 메모리에 보관 |
| `actors/ProducerActor.scala` | 통계 경로. `DoubleRedisHandler`를 통과한 레코드를 `topic-analyzer-trial`로 전송 |
| `actors/StationPassengerCounterActor.scala` | 로그 경로 1단계. 시간 필터와 Redis 중복 판정 |
| `actors/PassengerCountAggregateActor.scala` | 로그 경로 2단계. 30초 구간 내 중복 제거 후 `topic-device-log-trial`로 전송 |
| `redis/DoubleRedisHandler.scala` | 게이트·플랫폼 양쪽 감지 판정 |
| `redis/PassengerCounterRedisHandler.scala` | 10초 이내 중복 판정 |
| `redis/RedisPool.scala` | Jedis 풀. 중복 판정 보관 시간(`TIME_WINDOW` = 300초) 정의 |
| `messages/Messages.scala` | 액터 메시지와 `WifiRecordEx`, `DeviceRecord` 정의 |
| `db/DBDataSource.scala` | HikariCP 풀. 현재 초기화하지 않음 |

### 5.2 액터 구성

![collector-stations 액터 구성](docs/images/actors-ko.svg)

```
StationInfoUpdateActor (1) ◀── 10분마다 매핑 요청 ── ConsumerActor (×10)
        │ 10분마다 HTTP GET                              │
        ▼                                                ├─ 모든 레코드 ─▶ ProducerActor (×10) ─▶ topic-analyzer-trial
    api-server                                           │
                                                         └─ 유형 P/T ─▶ StationPassengerCounterActor (×10)
                                                                              │
                                                                              ▼
                                                              PassengerCountAggregateActor (1) ─▶ topic-device-log-trial
```

풀 크기는 모두 `consumer_count`(저장소 값 10)를 따르며 라운드로빈으로 분배한다. `ConsumerActor`마다 `KafkaConsumer`를 하나씩 가지므로, 10개가 모두 일하려면 입력 토픽의 파티션이 10개 이상이어야 한다.

### 5.3 처리 순서

**ConsumerActor.** 시작 2~3초 후 매핑을 요청하고 5초 후 구독을 시작한다. `poll(3000)` → 처리 → 자신에게 다시 `ConsumeRecord`를 보내는 방식으로 반복한다. 메시지 하나는 다음 순서로 처리한다.

1. circe로 `WifiRecordEx`를 디코딩한다. 실패하거나 `sensorID`, `datetime`, `events` 중 하나가 없으면 버린다.
2. `datetime`(epoch ms)에 `adjust_sensor_time_delta` 시간을 더해 `yyyy-MM-dd HH:mm:ss` 문자열로 바꾼다.
3. 센서 ID로 (센서 유형, 역 ID)를 찾는다. 매핑에 없으면 오류 로그를 남기고 버린다.
4. `version`이 `S200-S`(없으면 `S200-S`로 간주)인 경우에만 단말별 `DeviceRecord`를 만든다.
5. 센서 유형이 `P` 또는 `T`이면 목록을 `StationPassengerCounterActor`에 보낸다.
6. 목록 전체를 `ProducerActor`에 보낸다.

**통계 경로 (`DoubleRedisHandler`).** 역·단말 조합마다 게이트 키(`gate##역#단말`)와 플랫폼 키(`platform##역#단말`)를 5분간 보관한다.

| 들어온 레코드 | 반대편 키 | 자기 키 | 결과 |
|---|---|---|---|
| 게이트(`T`) | 있음 | 없음 | 자기 키 기록, **전송** |
| 게이트(`T`) | 없음 | 없음 | 자기 키 기록만 |
| 플랫폼(`P`) | 있음 | 없음 | 자기 키 기록, **전송** |
| 플랫폼(`P`) | 없음 | 없음 | 자기 키 기록만 |
| 어느 쪽이든 | — | 있음 | 처리 없음 |

따라서 한 단말이 한 역에서 5분 이내에 게이트와 플랫폼 양쪽에 감지되면 두 번째 감지 1건만 analyzer로 간다. 방향(게이트→플랫폼, 플랫폼→게이트)은 구분하지 않는다.

**로그 경로.** `StationPassengerCounterActor`는 레코드 시각이 (현재 시각 + `debug_timezone_delta`) 기준 최근 30분 이내인 것만 남기고, `p_count##역#단말` 키(10초 보관)가 없는 경우에만 통과시킨다. `PassengerCountAggregateActor`는 역별 단말 맵을 메모리에 두고, 맵에 없던 단말만 `topic-device-log-trial`로 전송한다. 이 맵은 30초마다(Quartz `Every30Seconds`) 역별 건수를 로그에 출력한 뒤 비운다. 30초 집계값 자체는 저장하지 않는다.

**종료.** 종료 훅에서 컨슈머 → 프로듀서 → 매핑 액터 → 카운터 → 집계 액터 순으로 정지하고 Redis 풀과 액터 시스템을 닫는다.

### 5.4 설정 (`application.conf`의 `collector` 블록)

| 항목 | 의미 | 저장소 값 |
|---|---|---|
| `consumer.collector_topic`, `collector_group` | 입력 토픽과 컨슈머 그룹 | `topic-wifi-data-trial`, `group-wifi-data-trial-product` |
| `consumer.collector_broker_info` | Kafka A 주소 | 포트 9092 |
| `consumer.consumer_count` | 각 액터 풀의 크기 | 10 |
| `producer.analyzer_topic`, `device_log_topic` | 출력 토픽 | `topic-analyzer-trial`, `topic-device-log-trial` |
| `producer.analyzer_broker_info`, `analyzer_acks` | Kafka B 주소와 acks | 포트 9093, 1 |
| `redis_server.redis_server_ip` | Redis 주소 | localhost |
| `api_service.server_ip_port`, `station_layout_info_url` | api-server 주소와 경로 | 포트 9000, `StationLayoutInfo` |
| `adjust_sensor_time_delta` | 레코드 시각 보정(시간) | 0 |
| `debug_timezone_delta` | 30분 필터의 현재 시각 보정(시간) | -6 |
| `timezone_delta` | 코드에서 읽지 않음 | -9 |

### 5.5 빌드와 실행

```bash
sbt assembly
```

```bash
java -Dconfig.file=collector.conf -cp target/scala-2.13/metrobus-collector-stations.jar com.unisem.metrobus.collector.MetrobusCollectorMain
```

실행 전에 Redis, Kafka A/B, api-server가 먼저 떠 있어야 한다.

### 5.6 주의 사항

1. **api-server가 응답하지 않으면 모든 메시지를 버린다.** 매핑이 비어 있는 동안 `ConsumerActor`는 오프셋을 계속 커밋하면서 레코드를 버리므로 그 구간의 데이터는 복구되지 않는다.
2. **`DoubleRedisHandler`는 2026-12-18에 `T`/`P` 기준으로 수정했다.** 그 전에는 `gate`/`platform`으로 비교해 통계 경로로 나가는 레코드가 없었다. 수정 후 빌드와 실행 검증은 하지 않았다.
3. **`debug_timezone_delta`가 서버 시간대와 맞지 않으면 로그 경로 레코드가 모두 30분 필터에서 버려진다.**
4. 오프셋은 자동 커밋이고 처리 실패 시 재시도가 없으므로, 전달 보장은 최대 한 번(at-most-once)에 가깝다.
5. 액터 안에서 `poll(3000)`, Redis 호출, `Await.ready`(최대 30초)를 기본 디스패처에서 그대로 수행한다.
6. `build.sbt`는 Scala 2.13.8인데 `akka-slf4j_2.12` 2.4.17을 고정 지정하고 있고, `mainClass`에 패키지 이름이 빠져 있다. 스크립트(`scripts/run-server.sh`)는 `metrobus-collector-actor.jar`를 참조하지만 `assemblyJarName`은 `metrobus-collector-stations.jar`이다.

### 5.7 데이터 형식

**입력**(`topic-wifi-data-trial`)은 `WifiRecordEx`로 디코딩한다. 모든 필드가 `Option`이므로 필드가 빠져도 디코딩은 실패하지 않으며, 빠진 값을 어떻게 처리할지는 코드가 필드마다 정한다.

```scala
case class DevProps(MAC: String, RSSI: Int, DSSTATUS: Int)
case class WifiRecordEx(sensorID: Option[String], `type`: Option[String] = None, `datetime`: Option[String],
                        events: Option[List[DevProps]], version: Option[String] = None)
```

**출력**(`topic-analyzer-trial`, `topic-device-log-trial` 공통)은 디바이스 하나당 `DeviceRecord` 하나이며 JSON으로 직렬화한다.

| 필드 | 출처 | 예 |
|---|---|---|
| `sensorID` | 입력 메시지 | `"2804"` |
| `sensorType` | api-server의 매핑 | `"P"`(플랫폼) 또는 `"T"`(게이트) |
| `stationID` | api-server의 매핑 | `"28"` |
| `stationName` | api-server의 매핑(선택) | `"Florya"` |
| `deviceID` | `MAC` | MAC 주소 또는 그 해시 |
| `power` | `RSSI` | `-59` |
| `dsStatus` | `DSSTATUS` | `1` |
| `datetime` | 입력 `datetime` + `adjust_sensor_time_delta`시간 | `"2018-09-03 11:43:45"` |

**Redis 키** (모두 만료 시간이 있는 해시).

| 키 | 기록 주체 | 만료 | 의미 |
|---|---|---|---|
| `gate##<stationID>#<deviceID>` | `DoubleRedisHandler` | 300초 | 그 역의 게이트 센서가 디바이스를 검지했다 |
| `platform##<stationID>#<deviceID>` | `DoubleRedisHandler` | 300초 | 그 역의 플랫폼 센서가 디바이스를 검지했다 |
| `p_count##<stationID>#<deviceID>` | `PassengerCounterRedisHandler` | 10초 | 디바이스를 이미 로그 경로로 넘겼다 |

**메모리에 보관하는 매핑**(10분마다 갱신): `sensorID → (sensorType, stationID)`와 `stationID → stationName`. 둘 다 불변 `Map`이다.

### 5.8 코드에 쓰인 함수형 프로그래밍

데이터를 다루는 부분은 함수형으로 작성했고, 상태와 부수 효과는 명령형으로 남아 있되 액터 안에 가두었다.

| 기법 | 위치 | 역할 |
|---|---|---|
| 불변 메시지(`case class` / `case object`) | `messages/Messages.scala` | 액터는 이 값만 주고받으므로, 변경 가능한 것이 액터 경계를 넘지 않는다 |
| `null` 대신 `Option` | `WifiRecordEx`, `sensorToStationMap.get(sensorID)` | 빠진 필드나 모르는 센서는 값(`None`)이 되고, 코드는 패턴 매칭으로 반드시 처리해야 한다 |
| 실패를 `Either`로 표현 | `decode[WifiRecordEx](body) match { case Right(..) / case Left(..) }` | JSON 디코딩 실패가 예외가 아니라 값이다 |
| 패턴 매칭 | `receive`, 센서 종별·버전 분기 | 판단 하나에 `match` 하나. `Some((sensorType, stationId))`처럼 구조 분해도 함께 한다 |
| 컬렉션 파이프라인 | `ConsumerActor`, `StationPassengerCounterActor` | 반복문 대신 `map`/`filter`로 레코드를 변환한다(아래) |
| 불변 `Map`을 통째로 교체 | 센서-역 매핑 | 갱신은 참조를 바꾸는 것이므로, 읽는 쪽이 반쯤 갱신된 맵을 보는 일이 없다 |

```scala
// ConsumerActor: 묶음 메시지 하나 -> 디바이스 단위 레코드 목록
devList.map(item => DeviceRecord(sensorID, sensorType, stationId, stationName,
                                 item.MAC, item.RSSI, item.DSSTATUS, localDTStr))
       .filter(_.isValid)

// StationPassengerCounterActor: 시간 필터 -> Redis 중복 판정 -> 전송
records.filter(isWithin30Minutes)
       .filter(redisHandler.process(actorId, jedis, _))
       .foreach(sendToAggregator)
```

두 번째 코드는 실제 코드를 줄여 쓴 것이며, 첫 번째 필터는 코드에서 인라인 함수로 되어 있다.

함수형이 아닌 부분도 있다. 액터의 상태는 `var`로, `PassengerCountAggregateActor`에서는 변경 가능한 `HashMap`으로 보관한다. `DeviceRecord.isValid`는 `null`을 검사하고, Redis와 HTTP 호출은 액터 안에서 블로킹으로 실행된다. 이 변경 가능한 상태를 안전하게 지켜 주는 것이 액터 경계이다. 액터는 메시지를 한 번에 하나만 처리하기 때문이다.

**이런 부분이 남은 이유.** 이 프로젝트를 Scala로 다시 개발하기 전, Java로 작성한 첫 버전의 레거시이다("프로젝트 배경" 참조). 코드를 단계적으로 옮겼기 때문에, 나중에 작성한 부분일수록 함수형에 가깝다. `Messages.scala`의 주석 "2018/5/25, modified DeviceRecord class to case class"는 그 전환의 한 단계를 기록한 것이다.
