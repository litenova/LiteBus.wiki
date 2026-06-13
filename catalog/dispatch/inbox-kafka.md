# Inbox Kafka dispatch

## Header

- **ID**: `dispatch.inbox.kafka`
- **Name**: Inbox Kafka dispatch
- **Maturity**: GA
- **Summary**: Publish leased inbox envelopes to Kafka topics through `UseKafkaDispatch` with manual offset semantics on the consumer side.

## What it does

Registers `TransportInboxDispatchModule` with `KafkaTransportModule`. `DefaultDestination` is the topic; route is the record key (defaults via contract name or custom resolver). Kafka transport uses manual offset commit on consume; dispatch publish does not commit offsets.

Pair Kafka dispatch with inbox idempotency and idempotent handlers. Kafka has no queue-style lease equivalent on the broker.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Dispatch.Kafka` | Registration glue |
| `LiteBus.Inbox.Dispatch` | Shared dispatcher |
| `LiteBus.Transport.Kafka` | Confluent adapter |

## Requires

- `dispatch.transport-core`
- `transport.kafka`
- `durable-core.inbox`

## Invariants

- Consumer offset commit happens on ingress/consume path, not dispatch.
- Failed consume records seek back for in-session retry (transport behavior).
- Handlers must tolerate redelivery after rebalance or uncommitted offsets.

## Non-goals

- Does not implement Kafka transactions for consume-process-produce loops.
- Does not manage topic creation or schema registry.

## Public surface

### `InboxModuleBuilder.UseKafkaDispatch(Action<TransportInboxDispatcherOptions>, KafkaTransportOptions)`

| | |
| --- | --- |
| Package | `LiteBus.Inbox.Dispatch.Kafka` |
| Registers | `TransportInboxDispatchModule` + `KafkaTransportModule` |
| `DefaultDestination` | Kafka topic name |
| Route | Record key (contract name default) |

## Observability

| Signal | Detail |
| --- | --- |
| `transport.publish` | Tags include topic as `messaging.destination.name`, record key as `messaging.kafka.message_key` |
| `litebus.transport.circuit_breaker.*` | Broker tag `kafka` |
| `transport.consume` | Not emitted on dispatch; consumer/ingress path only |
| `litebus.inbox.processor.*` | Standard inbox processor counters and dispatch duration histogram |

Register Kafka metrics through `LiteBus.Transport.Kafka.Extensions.OpenTelemetry` when available.

## Deep docs

- [Architecture.md: Kafka at-least-once semantics](../../Architecture.md#kafka-at-least-once-semantics)

## Test coverage

### `UseKafkaDispatch(...)`

| Test method | Project |
| --- | --- |
| `InboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.Composition.UnitTests` (Kafka Theory case) |

### `TransportInboxDispatcher.DispatchAsync` (Kafka broker)

| Test method | Project |
| --- | --- |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToKafkaTopic` | `LiteBus.Inbox.Dispatch.Kafka.IntegrationTests` |

**Untested:** Inbox dispatch failure when bootstrap servers are unreachable (outbox failure suite exists; inbox mirror absent); custom `ResolveRoute` record keys; Kafka transactions.

### Out-of-scope

- Kafka transactions for consume-process-produce loops
- Topic creation and schema registry management
