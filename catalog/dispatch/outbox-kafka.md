# Outbox Kafka dispatch

## Header

- **ID**: `dispatch.outbox.kafka`
- **Name**: Outbox Kafka dispatch
- **Maturity**: GA
- **Summary**: Publish leased outbox envelopes to Kafka topics with contract headers via `UseKafkaDispatch`.

## What it does

Registers `TransportOutboxDispatchModule` with `KafkaTransportModule`. Outbox processor produces records to the configured topic with key from topic metadata, resolver, or contract name. Payload and headers follow the same mapping as other transport outbox adapters.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Outbox.Dispatch.Kafka` | Registration glue |
| `LiteBus.Outbox.Dispatch` | Shared dispatcher |
| `LiteBus.Transport.Kafka` | Confluent adapter |

## Requires

- `dispatch.transport-core`
- `transport.kafka`
- `durable-core.outbox`

## Invariants

- Default hook failure policy: `CompleteDespiteHookFailure`.
- At-least-once: consumers must deduplicate using headers or business logic.
- No broker-level deduplication of republished outbox rows after processor crash.

## Non-goals

- Does not use Kafka idempotent producer settings as outbox exactly-once guarantee.
- Does not consume from topics.

## Public surface

### `OutboxModuleBuilder.UseKafkaDispatch(Action<TransportOutboxDispatcherOptions>, KafkaTransportOptions)`

| | |
| --- | --- |
| Package | `LiteBus.Outbox.Dispatch.Kafka` |
| Registers | `TransportOutboxDispatchModule` + `KafkaTransportModule` |

Route resolution: envelope `Topic` → `ResolveRoute` → contract name (record key).

## Observability

| Signal | Detail |
| --- | --- |
| `transport.publish` | Topic destination, record key, message id tags |
| `litebus.transport.circuit_breaker.open` / `failure_count` | Tag `litebus.transport.broker="kafka"` |
| `litebus.outbox.processor.published` / `failed` | Terminal outcomes after Kafka publish attempt |
| `litebus.outbox.processor.dispatch_duration` | Includes producer send latency |

Failure paths increment circuit breaker when broker is unreachable (`KafkaDispatchFailureIntegrationTests`).

## Deep docs

- [Outbox.md](../../Outbox.md)
- [Architecture.md: Kafka at-least-once semantics](../../Architecture.md#kafka-at-least-once-semantics)

## Test coverage

### `UseKafkaDispatch(...)`

| Test method | Project |
| --- | --- |
| `OutboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.Composition.UnitTests` (Kafka Theory case) |

### `TransportOutboxDispatcher.DispatchAsync` (Kafka broker)

| Test method | Project |
| --- | --- |
| `ProcessPendingAsync_ShouldPublishEnvelopeToKafkaTopic` | `LiteBus.Outbox.Dispatch.Kafka.IntegrationTests` |
| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoute` | `LiteBus.Outbox.Dispatch.Kafka.IntegrationTests` |
| `ProcessPendingAsync_WhenBrokerUnreachable_ShouldMarkFailedWithVisibleAfter` | `LiteBus.Outbox.Dispatch.Kafka.IntegrationTests` |
| `ProcessPendingAsync_WhenCircuitBreakerOpen_ShouldNotPublish` | `LiteBus.Outbox.Dispatch.Kafka.IntegrationTests` |

**Untested:** After-dispatch hook failure with default `CompleteDespiteHookFailure`; Kafka idempotent producer as exactly-once guarantee.

### Out-of-scope

- Kafka idempotent producer as outbox exactly-once guarantee
- Consuming from Kafka topics
