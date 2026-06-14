# transport.kafka

- **ID**: `transport.kafka`
- **Name**: Kafka transport
- **Maturity**: GA
- **Summary**: Kafka adapter built on `Confluent.Kafka` with manual offset commit and seek-based redelivery.

## What it does

`KafkaTransportModule` registers `KafkaPublisher` and `KafkaConsumer` behind transport contracts. Publish maps `Destination` to topic and `Route` to record key. Consume disables auto-commit and only commits on `AcceptAsync`.

When handlers call `ReturnToQueueAsync`, the adapter seeks to the consumed offset and applies configurable exponential backoff via `KafkaSeekBackoff`.

## Public surface

### Registration and runtime types

| API | Role |
| --- | --- |
| `KafkaTransportModule` | Registers Kafka publisher and consumer |
| `KafkaPublisher.PublishAsync` | Produces one Kafka record |
| `KafkaConsumer.StartAsync` | Runs consume loop with manual commit |
| `KafkaMessageMapper` | Maps `TransportPublishRequest` and consumed records |
| `KafkaSeekBackoff` | Tracks per-offset retry delay |
| `LiteBusTransportKafkaTelemetry.MeterName` | Reserved Kafka meter name |

### Options

| Property | Default | Purpose |
| --- | --- | --- |
| `BootstrapServers` | required | Kafka bootstrap server list |
| `ClientId` | `null` | Producer and consumer client id |
| `ConsumerGroupId` | `litebus-transport` | Kafka consumer group |
| `MessageTimeoutMs` | `null` | Producer message timeout |
| `SeekFailureBackoffInitial` | `250ms` | Initial seek retry delay |
| `SeekFailureBackoffMax` | `30s` | Max seek retry delay |
| `SeekFailureBackoffMultiplier` | `2.0` | Exponential backoff multiplier |

### Ack mapping

| Transport call | Kafka action |
| --- | --- |
| `AcceptAsync` | Commit consumed offset |
| `DiscardAsync` | Commit consumed offset |
| `ReturnToQueueAsync` | Seek to consumed offset (do not commit) |

## Packages

- `LiteBus.Transport.Kafka`

## Requires

- `transport.publish-consume-contracts`
- `transport.manual-acknowledgement`
- `transport.single-broker-registration`

## Invariants

- Consumer auto-commit is disabled.
- Offset progression happens only through explicit ack delegates.
- Ordering guarantee is partition-scoped, not topic-scoped.

## Non-goals

- Exactly-once transaction support.
- Topic provisioning and ACL management.
- Multi-broker compose in one process.

## Observability

### Metrics

| Item | Value |
| --- | --- |
| Shared meter | `LiteBus.Transport` |
| Broker tag | `litebus.transport.broker="kafka"` |
| Shared gauges | `litebus.transport.circuit_breaker.open`, `litebus.transport.circuit_breaker.failure_count` |
| Reserved adapter meter | `LiteBus.Transport.Kafka` (`LiteBusTransportKafkaTelemetry.MeterName`) |
| OpenTelemetry registration | `AddLiteBusTransportMetrics()` |

### Tracing

- Activity source `LiteBus.Transport` with spans `transport.publish` and `transport.consume`.
- Consume spans include destination, key, message id, and correlation id when present.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `Build_ShouldRegisterTransportServices` | `LiteBus.Transport.UnitTests` (`Kafka/`) |
| `Build_SecondTransportModule_ShouldThrow` | `LiteBus.Transport.UnitTests` (`Kafka/`) |
| `ToKafkaMessage_ShouldMapKeyBodyAndHeaders` | `LiteBus.Transport.UnitTests` (`Kafka/`) |
| `ToTransportMessage_ShouldExposeCommitDelegate` | `LiteBus.Transport.UnitTests` (`Kafka/`) |
| `ToTransportMessage_ReturnToQueueAsync_ShouldSeekToConsumedOffset` | `LiteBus.Transport.UnitTests` (`Kafka/`) |
| `RecordSeek_repeatedFailures_ShouldIncreaseBackoff` | `LiteBus.Transport.UnitTests` (`Kafka/`) |
| `PublishThroughKafka_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Durable.IntegrationTests` (`Ingress/Kafka/`) |
| `TransientAcceptFailure_ShouldRedeliverSameOffsetWithoutRestart` | `LiteBus.Durable.IntegrationTests` (`Ingress/Kafka/`) |
| `ProcessPendingAsync_ShouldPublishEnvelopeToKafkaTopic` | `LiteBus.Durable.IntegrationTests` (`Dispatch/Outbox/Kafka/`) |
| `ProcessPendingAsync_WhenCircuitBreakerOpen_ShouldNotPublish` | `LiteBus.Durable.IntegrationTests` (`Dispatch/Outbox/Kafka/`) |

### Untested

- Raw `KafkaPublisher` and `KafkaConsumer` against a live broker outside durable wrappers.
- Exported gauge assertions for broker tag `kafka`.
- Trace assertions for `transport.publish` and `transport.consume` on Kafka paths.

### Out-of-scope

- Exactly-once Kafka transactions.
- Automatic topic creation policy for production.

## Deep docs

- [Kafka-Transport.md](../../Kafka-Transport.md)
- [Architecture.md](../../Architecture.md)
- [manual-acknowledgement.md](manual-acknowledgement.md)
