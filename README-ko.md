# collector-stations

![시스템 전체 아키텍처](docs/images/architecture-ko.svg)

*시스템 전체 아키텍처 — 이 프로젝트를 강조 표시했다.*

이스탄불 메트로버스 WiFi 승객 흐름 분석 시스템의 스트림 처리 단계이다. Kafka에서 센서 원본 메시지를 소비하여 단말 단위 레코드로 분해하고, 역 정보를 붙이고, Redis로 중복을 제거한 뒤, analyzer가 사용할 두 개의 Kafka 토픽으로 내보낸다.

English: [README.md](README.md)

> **프로젝트 상태.** 이 시스템은 PoC/Trial 목적으로 개발되었으며 상용으로 사용되지는 않았다. WiFi 센서가 감지한 단말 수가 실제 스마트폰 수의 1/2에도 미치지 못했기 때문이다. 분석 알고리즘은 유용했으나 센서가 충분하고 유효한 수준의 데이터를 수집하지 못했다.

## 이 프로젝트의 의미

상용화에는 이르지 못했지만, 이 프로젝트는 개발자로서 나에게 매우 의미 있는 작업이었다. **동시성 모델로서의 액터(Akka)**, **함수형 프로그래밍(Scala)**, **Kafka를 사용한 분산 데이터 처리**라는 세 가지를 바탕으로, 4개의 프로그램으로 이루어진 하나의 시스템 전체를 처음부터 끝까지 혼자서 설계하고 구현했기 때문이다.

### 프로세스 안의 동시성: 액터

Scala로 작성한 세 프로그램에서는 책임 하나하나를 액터 클래스로 나누어 설계하고 구현했다. 액터는 자신의 상태를 혼자 소유하고 다른 액터와는 메시지로만 통신하므로, 잠금 없이 동시성을 다룰 수 있다.

여기에 더해 일부 컨슈머는 같은 액터를 여러 개 동시에 생성하여 실행한다. collector의 `ConsumerActor` 10개, analyzer의 `ConsumerActor` 10개와 `LogProcessActor` 5개가 그렇다. 각 액터는 자신만의 Kafka 컨슈머를 하나씩 가지고 같은 컨슈머 그룹에 속하므로, Kafka가 토픽의 파티션을 액터들에게 나누어 주고 액터들은 서로 간섭 없이 병렬로 처리한다.

### 프로세스 사이의 동시성: Kafka

같은 생각을 프로그램 사이로 넓혔다. 주 데이터 경로의 프로그램들은 서로를 직접 호출하지 않는다. 앞 단계는 토픽에 메시지를 남기고, 뒤 단계는 그 토픽을 읽는 것으로만 협력한다. 그래서 각 프로그램은 따로 실행하고, 따로 멈추고, 따로 늘릴 수 있다. 여러 애플리케이션이 Kafka를 사이에 두고 함께 일하는 모습은, 마치 하나의 액터 시스템 안에서 액터들이 동작하는 것과 같다.

### 액터 모델과 Kafka 모델의 유사성

이 시스템을 만들면서, 우연하게도 액터 모델과 Kafka 모델이 매우 비슷하다는 것을 알게 되었다.

| 액터 모델 (Akka) | Kafka 모델 |
|---|---|
| 액터 | 애플리케이션(컨슈머) |
| 메일박스 | 토픽의 파티션 |
| 메시지 | 레코드 |
| 같은 액터 여러 개를 묶은 라우터 풀 | 컨슈머 그룹 |
| 액터는 메시지를 한 번에 하나씩 처리한다 | 한 파티션은 그룹 안의 한 컨슈머만 순서대로 읽는다 |
| 상태를 공유하지 않고 메시지로만 통신한다 | 프로그램끼리 직접 호출하지 않고 토픽으로만 통신한다 |
| 보내는 쪽은 받는 액터가 어디에 있는지 몰라도 된다 | 프로듀서는 누가, 몇 개의 프로그램이 읽는지 몰라도 된다 |

두 모델이 닮은 것은 둘 다 "상태를 공유하지 않고, 비동기 메시지로만 협력한다"는 같은 원리 위에 서 있기 때문일 것이다. 차이도 있다. 액터의 메일박스는 한 프로세스의 메모리 안에 있고 읽으면 사라지지만, Kafka의 토픽은 디스크에 남는 로그여서 다시 읽을 수 있고 프로세스와 장비의 경계를 넘는다. 다시 말해 Kafka는 액터 모델의 생각을 프로세스 밖, 시스템 전체로 넓혀 준다.

나는 Kafka를 이용한 프로그램이 개발자의 프로그래밍 패러다임을 바꾸는 매우 큰 구조적·설계적 변화라고 생각한다. 프로그램을 함수 호출과 요청-응답으로 엮던 방식에서, 메시지의 흐름을 가운데 두고 독립된 프로그램들이 협력하는 방식으로 설계의 출발점이 바뀌기 때문이다. 이 프로젝트는 그 변화를 액터와 Kafka 양쪽에서 직접 설계하고 구현해 본 기록이다.

### 이 프로젝트에서는

액터 설계가 가장 많이 들어간 프로그램이다. 다섯 종류의 액터가 각자 하나의 책임을 맡고, `ConsumerActor`, `ProducerActor`, `StationPassengerCounterActor`는 각각 10개씩 동시에 실행된다. 동시에 이 프로그램 전체는 입력 토픽에서 읽어 두 개의 출력 토픽에 쓰는 파이프라인의 한 단계, 곧 시스템 수준에서 하나의 액터처럼 동작한다. 프로세스 안의 액터와 프로세스 사이의 Kafka가 한 프로그램 안에서 만나는 지점이다.

### 코드에 쓰인 함수형 프로그래밍

- 액터는 불변 `case class` / `case object` 메시지만 주고받는다.
- 빠진 필드나 모르는 센서는 `Option`으로, JSON 디코딩 실패는 `Either`로 표현하고, `null` 검사와 예외 대신 패턴 매칭으로 처리한다.
- 묶음 메시지는 `map`과 `filter` 파이프라인으로 디바이스 단위 레코드가 되고, 로그 경로는 `filter` → `filter` → `foreach`의 연결이다.
- 변경 가능한 상태(`var`, 집계 액터의 변경 가능한 `HashMap`)도 있지만 액터 안에만 있다.
- 명령형으로 남은 부분은 Scala로 다시 개발하기 전, Java로 작성한 첫 버전의 레거시이다.

상세와 코드는 [ARCHITECTURE-ko.md](ARCHITECTURE-ko.md) 5.8절에 있다.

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

![collector-stations 액터 구성](docs/images/actors-ko.svg)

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

### 시스템 전체 실행 순서

다음 순서로 시작한다: Kafka A·B와 토픽 → Redis → MySQL/MariaDB와 사전 테이블 → api-server → collector-stations → analyzer → http-receiver. 순서의 이유, 토픽별로 필요한 파티션 수, 시험 요청 예시는 [ARCHITECTURE-ko.md](ARCHITECTURE-ko.md) 4.3절에 있다. 이 순서는 코드를 근거로 정리한 것이며 실행해 확인하지는 않았다.

## 알려진 문제

- api-server가 응답하지 않으면 매핑이 빈 상태로 남아, 오프셋은 커밋하면서 모든 메시지를 버린다.
- `DoubleRedisHandler`는 2026-12-18에 센서 유형 `T`/`P` 기준으로 수정했다. 그 전에는 `gate`/`platform`으로 비교하여 통계 경로로 나가는 레코드가 없었다. 수정 후 빌드와 실행 검증은 하지 않았다.
- `debug_timezone_delta`가 서버 시간대와 맞지 않으면 30분 필터가 로그 경로의 레코드를 모두 버린다.
- 오프셋은 자동 커밋이고 재시도가 없어, 전달 보장은 사실상 최대 한 번(at-most-once)이다.
- `build.sbt`가 Scala 2.13에서 `akka-slf4j_2.12`를 고정 지정하고 `mainClass`에 패키지 이름이 빠져 있다. `scripts/run-server.sh`의 JAR 이름은 `assemblyJarName`과 다르다.
- `application.conf`에 DB 비밀번호가 평문으로 들어 있다.

## 더 읽을 문서

[ARCHITECTURE-ko.md](ARCHITECTURE-ko.md): 시스템 전체 구조(1~4절)와 이 프로젝트의 상세(5절). 영문판은 [ARCHITECTURE.md](ARCHITECTURE.md)이다. 4.3절에 시스템 전체 실행 절차, 5.7절에 데이터 형식, 5.8절에 코드에 쓰인 함수형 프로그래밍 기법이 있다.
