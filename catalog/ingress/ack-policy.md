# ingress.ack-policy

- **ID**: `ingress.ack-policy`
- **Name**: Requeue and discard policy
- **Maturity**: GA
- **Summary**: Decides whether a failed delivery returns to the broker queue or is discarded after inbox accept errors.

## What it does

`IngressAckPolicy.ShouldRequeue` centralizes requeue decisions for `TransportInboxIngressConsumer`. When `RequeueOnFailure` is false, all failures discard. When true, transient failures requeue unless the root exception matches a non-requeue type.

Non-requeue exception types (poison or configuration errors):

- `MessageContractNotRegisteredException`
- `InboxDispatchException`
- `InboxIngressException`
- `InboxStorageException`
- `InvalidOperationException`
- `ArgumentException`
- `FormatException`
- `JsonException`

Reflection wrappers (`TargetInvocationException`, single-inner `AggregateException`) unwrap before classification.

## Public surface

| API | Role |
| --- | --- |
| `IngressAckPolicy.ShouldRequeue(Exception, bool requeueOnFailure)` | Classify failure for requeue vs discard |
| `IngressAckPolicy.UnwrapException(Exception)` | Unwrap reflection wrappers before classification |
| `TransportInboxIngressOptions.RequeueOnFailure` | Broker-level toggle (when false, all failures discard) |

Non-requeue exception types (poison or configuration): `MessageContractNotRegisteredException`, `InboxDispatchException`, `InboxIngressException`, `InboxStorageException`, `InvalidOperationException`, `ArgumentException`, `FormatException`, `JsonException`. `TargetInvocationException` and single-inner `AggregateException` unwrap before classification.

## Packages

- `LiteBus.Inbox.Ingress`

## Requires

- `ingress.transport-consumer`
- Transport message `ReturnToQueueAsync` / `DiscardAsync` implementations per broker

## Invariants

- Successful accept always attempts ack; ack failure is handled separately (requeue for idempotent retry).
- Policy applies to authorization callback failures the same as store failures.
- `RequeueOnFailure = false` drains poison messages instead of infinite requeue loops.

## Non-goals

- Dead-letter queue configuration (broker and ops concern).
- Inbox processor retry policy (processor axis).
- Custom exception taxonomy plug-in at runtime.

## Observability

No ack-policy-specific metrics or activities. Outcomes are visible indirectly:

| Outcome | Signal |
| --- | --- |
| Discard (no requeue) | Broker message removed or nacked without requeue; no inbox row for poison paths |
| Requeue | `ReturnToQueueAsync` on transport message; broker redelivers |
| Ack after success | `AcceptAsync` on transport message |

Consumer logs and broker telemetry reflect discard vs requeue; `ingress.ack_failed_after_accept` applies only when accept succeeded but ack failed (separate path from policy classification).

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `ShouldRequeue_WhenRequeueOnFailureTrueAndDiscardException_ShouldReturnFalse` | `LiteBus.Inbox.Ingress.UnitTests` |
| `ShouldRequeue_WhenRequeueOnFailureTrueAndTransientIOException_ShouldReturnTrue` | `LiteBus.Inbox.Ingress.UnitTests` |
| `ShouldRequeue_WhenRequeueOnFailureFalse_ShouldReturnFalseForTransientFailure` | `LiteBus.Inbox.Ingress.UnitTests` |
| `HandleDeliveryAsync_WhenStorageFull_ShouldDiscardWithoutRequeue` | `LiteBus.Inbox.Ingress.UnitTests` |
| `UnknownContract_ShouldNackWithoutRequeueAndSkipStore` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `InvalidJson_ShouldNackWithoutRequeueAndSkipStore` | `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` |
| `UnknownContract_ShouldNotWriteToStore` | `LiteBus.DurableTransport.IntegrationTests` (Kafka, Azure, AWS) |
| `InvalidJson_ShouldNotWriteToStore` | `LiteBus.DurableTransport.IntegrationTests` (Kafka, Azure, AWS) |
| `UnknownContract_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` (InMemory) |
| `InvalidJson_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` (InMemory) |
| `UnknownContract_ShouldNackWithoutRequeueAndSkipPostgreSqlStore` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `InvalidJson_ShouldNackWithoutRequeueAndSkipPostgreSqlStore` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `RequeueEnabled_WithTransientStoreFailure_ShouldEventuallyAccept` | `LiteBus.DurableTransport.IntegrationTests` (AMQP, Azure, AWS, InMemory) |
| `RequeueDisabled_WithPoisonMessage_ShouldDrainQueue` | `LiteBus.DurableTransport.IntegrationTests` (AWS, InMemory) |
| `RequeueDisabled_WithPoisonMessage_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` (InMemory) |

### Untested

- `TargetInvocationException` and single-inner `AggregateException` unwrapping in integration scenarios.
- Every non-requeue exception type listed in policy (`InboxDispatchException`, `InboxStorageException`, and similar) exercised on a live broker.

### Out-of-scope

- Dead-letter queue configuration (broker and ops concern).
- Inbox processor retry policy (processor axis).
- Custom exception taxonomy plug-in at runtime.

## Deep docs

- [AMQP transport — Guarantees](../../Amqp-Transport.md)
- [Reliable messaging semantics](../../Reliable-Messaging-Semantics.md)
