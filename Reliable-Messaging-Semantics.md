# Reliable messaging semantics

**Production tier: GA**

Deep reference for delivery guarantees, idempotency, and broker behavior in LiteBus v6. For registration and package layout, start with [Reliable messaging](Reliable-Messaging.md). For atomic domain + inbox/outbox writes, see [Transactional messaging writes](Transactional-Messaging-Writes.md).

## At-least-once

LiteBus durable paths persist before execution (inbox) or before broker publish completes terminal state (outbox). A worker may therefore run the same logical message more than once after crash, lease expiry, or broker redelivery.

Applications must make handlers **idempotent** or deduplicate using:

* `InboxAcceptMetadata.Idempotency` / `OutboxEnqueueMetadata.Idempotency` (`Idempotency.Keyed`)
* Natural keys in domain stores
* Broker message IDs where consumers support dedup

## Inbox accept vs execute

| Step | API | Committed when |
| --- | --- | --- |
| Accept | `IInbox.AcceptAsync` | Row visible in store (Pending) |
| Execute | `PipelinedInboxProcessor` + dispatcher | Terminal status after successful dispatch |

Accept is durable once the store transaction commits. Execution is at-least-once under lease.

## Outbox enqueue vs publish

| Step | API | Committed when |
| --- | --- | --- |
| Enqueue | `IOutbox.EnqueueAsync` | Row in store (often same UoW as domain change) |
| Publish | Processor + `IOutboxDispatcher` | Terminal Published/Failed/DeadLettered |

Transactional outbox: enqueue in the same database transaction as domain entities. EF uses the save-changes interceptor; PostgreSQL uses `ITransactionalOutbox` with ambient provider or manual bind. See [Transactional messaging writes](Transactional-Messaging-Writes.md) and [Domain events and unit of work](Domain-Events-and-Unit-of-Work.md).

## Lease recovery

Processors lease batches with `lease_owner` and `lease_expires_at`. Heartbeat renews leases during long handlers. When lease expires:

* Another worker may lease the same row
* Terminal persist uses conditional update (`lease_owner` match) to avoid overwriting a newer attempt

PostgreSQL and EF Core stores use atomic conditional persist.

## Drain before stop

Hosted services run `IBackgroundService` processor loops. On shutdown:

1. Drain control stops new leases
2. In-flight dispatches complete (subject to cancellation token policy)
3. `HonorShutdownTokenOnPersist` on processor options controls whether cancel aborts terminal persist (default: complete persist)

See [Hosted services](Hosted-services.md) and [Production runbook](Production-Runbook.md).

## Broker ingress ack policy

| Broker | Commit/ack timing | Failure before accept |
| --- | --- | --- |
| Kafka | Offset commit on ack | Seek back; no commit |
| AMQP | BasicAck after accept | Nack requeue or reject |
| SQS | Delete on ack | Visibility timeout extension |
| Azure | Complete/abandon per SDK | Abandon for retry |

Ingress logs `ingress.ack_failed_after_accept` when ack fails after successful accept; broker may redeliver (at-least-once).

## Schema v1 greenfield

PostgreSQL inbox/outbox/saga tables use schema version **1** only. No in-place upgrade from LiteBus v5 tables. See [Migration Guide v6](Migration-Guide-v6.md).

## Comparison table

| Concern | In-process mediator | Durable inbox/outbox |
| --- | --- | --- |
| Crash safety | None | Store + processor |
| Ordering | Handler pipeline order | Store FIFO by created_at within partition/queue |
| Duplicates | None | Possible; idempotency required |
| Cross-service | Single process | Storage + optional broker |

## Tests

| Scenario | Location |
| --- | --- |
| Contract store semantics | `LiteBus.Storage.Testing` |
| Concurrent lease / persist | PostgreSQL + EF integration tests |
| Ingress requeue | Broker integration tests under `LiteBus.DurableTransport.IntegrationTests` |

## Related docs

* [Inbox](Inbox.md), [Outbox](Outbox.md)
* [Custom stores and dispatchers](Custom-Stores-and-Dispatchers.md)
