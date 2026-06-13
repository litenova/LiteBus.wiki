# transport.kafka



- **ID**: `transport.kafka`

- **Name**: Kafka transport

- **Maturity**: GA

- **Summary**: Apache Kafka publish and consume via Confluent.Kafka with manual offset commit and seek-on-failure retry.



## What it does



`KafkaTransportModule` registers `KafkaPublisher` and `KafkaConsumer` as transport contracts. Publish maps `Destination` to topic and `Route` to record key. Consume uses a configurable consumer group, manual commit, and seek-backoff when handlers call `ReturnToQueueAsync`. Offset advances only after `AcceptAsync` commits.



Kafka has no queue-style visibility timeout. Uncommitted offsets redeliver after consumer restart or partition rebalance. Applications pair Kafka ingress with inbox idempotency keys and idempotent handlers.



## Public surface



| Type | Role |

| --- | --- |

| `KafkaTransportModule` | Module registration |

| `KafkaTransportOptions` | Bootstrap servers, consumer group, seek backoff tuning |

| `KafkaPublisher.PublishAsync` | Produce records |

| `KafkaConsumer.StartAsync` | Consume loop with manual commit |

| `KafkaMessageMapper` | Record to `TransportMessage` mapping |

| `KafkaSeekBackoff` | Per-offset failure delay before redelivery |



## Packages



- `LiteBus.Transport.Kafka`

- SDK: `Confluent.Kafka`



## Requires



- `transport.publish-consume-contracts`

- `transport.manual-acknowledgement`

- `transport.single-broker-registration`



## Invariants



- Manual offset commit; no auto-commit on consume.

- Seek-on-failure rewinds to failed offset before next read.

- Default consumer group id: `litebus-transport` (override for production).

- Ordering is per partition only.



## Non-goals



- Kafka transactions for exactly-once publish

- Automatic topic creation in production (topics must exist or be created by ops)

- In-session infinite retry without seek backoff cap



## Observability



### Tracing



- `transport.publish` and `transport.consume` activities (`transport.tracing`).



### Circuit breaker metrics



| Item | Value |

| --- | --- |

| Meter | `LiteBus.Transport` |

| Broker tag | `litebus.transport.broker="kafka"` |

| Gauges | `litebus.transport.circuit_breaker.open`, `litebus.transport.circuit_breaker.failure_count` |



### Reserved meter



`LiteBusTransportKafkaTelemetry.MeterName` (`LiteBus.Transport.Kafka`) is a placeholder for future Kafka-specific instruments. Circuit breaker uses the shared transport meter today.



### Application-owned



- Consumer lag monitoring is not emitted by LiteBus transport.



## Test coverage



### Covered



| Test method | Project |

| --- | --- |

| `Build_ShouldRegisterTransportServices` | `LiteBus.Transport.Kafka.UnitTests` |

| `Build_SecondTransportModule_ShouldThrow` | `LiteBus.Transport.Kafka.UnitTests` |

| `ToKafkaMessage_ShouldMapKeyBodyAndHeaders` | `LiteBus.Transport.Kafka.UnitTests` |

| `ToTransportMessage_ShouldExposeCommitDelegate` | `LiteBus.Transport.Kafka.UnitTests` |

| `ToTransportMessage_ReturnToQueueAsync_ShouldSeekToConsumedOffset` | `LiteBus.Transport.Kafka.UnitTests` |

| `ToTransportMessage_DiscardAsync_ShouldNotSeek` | `LiteBus.Transport.Kafka.UnitTests` |

| `RecordSeek_repeatedFailures_ShouldIncreaseBackoff` | `LiteBus.Transport.Kafka.UnitTests` |

| `IsRedelivery_afterSeek_ShouldBeTrueUntilCommit` | `LiteBus.Transport.Kafka.UnitTests` |

| `RecordCommit_afterSeek_ShouldResetBackoff` | `LiteBus.Transport.Kafka.UnitTests` |

| `ProcessPendingAsync_ShouldPublishEnvelopeToKafkaTopic` | `LiteBus.Outbox.Dispatch.Kafka.IntegrationTests` |

| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoute` | `LiteBus.Outbox.Dispatch.Kafka.IntegrationTests` |

| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToKafkaTopic` | `LiteBus.Inbox.Dispatch.Kafka.IntegrationTests` |

| `PublishThroughKafka_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Inbox.Ingress.Kafka.IntegrationTests` |

| `TransientAcceptFailure_ShouldRedeliverSameOffsetWithoutRestart` | `LiteBus.Inbox.Ingress.Kafka.IntegrationTests` |

| `ProcessPendingAsync_WhenBrokerUnreachable_ShouldMarkFailedWithVisibleAfter` | `LiteBus.Outbox.Dispatch.Kafka.IntegrationTests` |

| `ProcessPendingAsync_WhenCircuitBreakerOpen_ShouldNotPublish` | `LiteBus.Outbox.Dispatch.Kafka.IntegrationTests` |



### Untested



- `KafkaPublisher` and `KafkaConsumer` integration against a live broker without durable dispatch/ingress wrapper.

- Circuit breaker gauge scrape with `litebus.transport.broker="kafka"`.

- `transport.publish` / `transport.consume` span tags on Kafka paths.



### Out-of-scope



- Kafka transactions for exactly-once publish.

- Automatic topic creation in production.

- In-session infinite retry without seek backoff cap.



## Deep docs



- [Kafka-Transport.md](../../Kafka-Transport.md)

- [Architecture.md](../../Architecture.md) (Kafka at-least-once semantics)

