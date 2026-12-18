# collector-stations

![시스템 전체 아키텍처](docs/images/architecture-ko.svg)

*시스템 전체 아키텍처 — 이 프로젝트를 강조 표시했다.*

이스탄불 메트로버스 WiFi 승객 흐름 분석 시스템의 스트림 처리 단계이다. Kafka에서 센서 원본 메시지를 소비하여 단말 단위 레코드로 분해하고, 역 정보를 붙이고, Redis로 중복을 제거한 뒤, analyzer가 사용할 두 개의 Kafka 토픽으로 내보낸다.

English: [README.md](README.md)

> **프로젝트 상태.** 이 시스템은 PoC/Trial 목적으로 개발되었으며 상용으로 사용되지는 않았다. WiFi 센서가 감지한 단말 수가 실제 스마트폰 수의 1/2에도 미치지 못했기 때문이다. 분석 알고리즘은 유용했으나 센서가 충분하고 유효한 수준의 데이터를 수집하지 못했다.

## 파이프라인에서의 위치

![시스템에서 이 프로젝트의 위치](docs/images/position-ko.svg)

```
http-receiver ──▶ Kafka A (topic-wifi-data-trial) ──▶ collector-stations ──┬─▶ Kafka B (topic-analyzer-trial)   ──▶ analyzer: 방문·이동 통계
                                                          ▲      │         └─▶ Kafka B (topic-device-log-trial) ──▶ analyzer: 감지 원본 로그
                                         센서-역 매핑      │      ▼
                                         (HTTP)           │    Redis (중복 판정)
                                                      api-server
```

상태는 Redis와 메모리에만 둔다. DB는 사용하지 않는다.

### 전체 프로젝트 리스트

이 시스템은 아래와 같이 4개의 프로젝트로 구성되어 있다.

| 순서 | 프로젝트 | 기술 | 역할 | GitHub |
|---|---|---|---|---|
| 1 | http-receiver | Node.js · Express | 센서 이벤트를 HTTP로 수신하여 Kafka에 적재 | [zorba1029/wifi-receiver-unisem](https://github.com/zorba1029/wifi-receiver-unisem) |
| 2 | **collector-stations** (이 프로젝트) | Scala · Akka · Redis | 레코드를 분해·보강·중복 제거하여 다시 Kafka에 적재 | [zorba1029/wifi-collector-unisem](https://github.com/zorba1029/wifi-collector-unisem) |
| 3 | analyzer | Scala · Akka · Quartz | 방문·이동 통계를 계산하여 DB에 저장 | [zorba1029/wifi-analyzer-unisem](https://github.com/zorba1029/wifi-analyzer-unisem) |
| 4 | api-server | Scala · Akka HTTP | 센서 상태 보고를 수신하고 센서-역 매핑을 제공 | [zorba1029/wifi-api-server-unisem](https://github.com/zorba1029/wifi-api-server-unisem) |

데이터는 1 → 2 → 3 순서로 흐르며, 4는 센서 상태 보고와 매핑 제공을 맡는 지원 서버이다.

## 기술 스택

Scala 2.13.8, sbt 1.1.1, Akka 2.5.11, Akka HTTP 10.1.0(클라이언트), kafka-clients 1.0.0, Jedis 2.9.0, circe 0.9.3, akka-quartz-scheduler, Logback.

## 처리 내용

1. **분해와 보강.** 입력 메시지 하나에는 센서 하나가 감지한 단말 목록이 들어 있다. `ConsumerActor`가 이를 단말별 `DeviceRecord`로 나누고 센서 유형, 역 ID, 역 이름을 붙인다. 센서-역 매핑은 api-server에서 10분마다 가져온다. 매핑에 없는 센서의 메시지와 버전이 `S200-S`가 아닌 메시지는 버린다.
2. **통계 경로.** 같은 단말이 같은 역에서 5분 이내에 게이트 센서(`T`)와 플랫폼 센서(`P`) 양쪽에 감지된 경우에만 `topic-analyzer-trial`로 보내며, 두 번째 감지 1건만 전송한다. 역을 지나가기만 한 단말을 통계에서 제외하기 위한 조건이다.
3. **로그 경로.** `P`/`T` 센서의 레코드 중 30분 이내의 것을 역·단말 조합 기준으로 중복 제거하여(Redis 10초, 메모리의 현재 30초 구간) `topic-device-log-trial`로 보낸다.

출력 레코드:

```json
{ "sensorID": "2804", "sensorType": "P", "stationID": "28", "stationName": "Florya", "deviceID": "...", "power": -20, "dsStatus": 1, "datetime": "2018-09-03 11:43:45" }
```

## 액터 구성

| 액터 | 개수 | 책임 |
|---|---|---|
| `ConsumerActor` | `consumer_count`(10) | Kafka A 소비, 디코딩, 보강, 분배 |
| `StationInfoUpdateActor` | 1 | api-server의 `/StationLayoutInfo`, `/StationIdNameList` 조회 |
| `ProducerActor` | 10 | 통계 경로: `DoubleRedisHandler` 필터, `topic-analyzer-trial` 전송 |
| `StationPassengerCounterActor` | 10 | 로그 경로: 30분 필터와 Redis 중복 판정 |
| `PassengerCountAggregateActor` | 1 | 로그 경로: 구간 내 중복 제거, `topic-device-log-trial` 전송 |

`ConsumerActor`마다 `KafkaConsumer`를 하나씩 가지므로 입력 토픽의 파티션 수가 `consumer_count` 이상이어야 한다.

## 설정

`application.conf`의 `collector` 블록 주요 항목:

| 항목 | 의미 |
|---|---|
| `consumer.collector_topic`, `collector_group`, `collector_broker_info` | 입력 토픽, 컨슈머 그룹, Kafka A 주소 |
| `consumer.consumer_count` | 모든 액터 풀의 크기 |
| `producer.analyzer_topic`, `device_log_topic`, `analyzer_broker_info` | 출력 토픽과 Kafka B 주소 |
| `redis_server.redis_server_ip` | Redis 주소 |
| `api_service.server_ip_port` | api-server 주소 |
| `adjust_sensor_time_delta` | 레코드 시각에 더할 시간 |
| `debug_timezone_delta` | 30분 필터에서 현재 시각에 더할 시간 |

## 빌드와 실행

Redis, 두 Kafka 브로커, api-server가 먼저 실행되어 있어야 한다.

```bash
sbt assembly
```

```bash
java -Dconfig.file=collector.conf -cp target/scala-2.13/metrobus-collector-stations.jar com.unisem.metrobus.collector.MetrobusCollectorMain
```

`/tmp/lock_collector` 파일 잠금으로 중복 실행을 막는다. 로그는 `logs/collector.log`에 기록된다.

## 알려진 문제

- api-server가 응답하지 않으면 매핑이 빈 상태로 남아, 오프셋은 커밋하면서 모든 메시지를 버린다.
- `DoubleRedisHandler`는 2026-12-18에 센서 유형 `T`/`P` 기준으로 수정했다. 그 전에는 `gate`/`platform`으로 비교하여 통계 경로로 나가는 레코드가 없었다. 수정 후 빌드와 실행 검증은 하지 않았다.
- `debug_timezone_delta`가 서버 시간대와 맞지 않으면 30분 필터가 로그 경로의 레코드를 모두 버린다.
- 오프셋은 자동 커밋이고 재시도가 없어, 전달 보장은 사실상 최대 한 번(at-most-once)이다.
- `build.sbt`가 Scala 2.13에서 `akka-slf4j_2.12`를 고정 지정하고 `mainClass`에 패키지 이름이 빠져 있다. `scripts/run-server.sh`의 JAR 이름은 `assemblyJarName`과 다르다.
- `application.conf`에 DB 비밀번호가 평문으로 들어 있다.

## 더 읽을 문서

[ARCHITECTURE-ko.md](ARCHITECTURE-ko.md): 시스템 전체 구조(1~4절)와 이 프로젝트의 상세(5절). 영문판은 [ARCHITECTURE.md](ARCHITECTURE.md)이다.
