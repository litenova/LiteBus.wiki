# Custom stores and dispatchers

The inbox and outbox modules define storage as narrow interfaces and ship PostgreSQL, EF Core, and InMemory implementations. When you need a different database, or want the outbox to publish to a message broker instead of in-process handlers, you implement these roles yourself. Read [Reliable Messaging](Reliable-Messaging.md) first.

## Custom stores and transactional writes

You do not reimplement contract resolution or serialization. Implement the store roles and let callers use `IInboxEnvelopeFactory` / `IOutboxEnvelopeFactory` with `StoreBoundTransactionalInbox` / `StoreBoundTransactionalOutbox`, or expose `ITransactionalInboxStore` / `ITransactionalOutboxStore` that writes inside the caller's transaction without committing independently.

Participation patterns and registration examples: [Transactional messaging writes](Transactional-Messaging-Writes.md).

## Why the roles are split

Acceptance code, the leasing processor, and result recording are separated so callers depend on minimal surfaces. A single class may implement all roles against one table, which is what built-in stores do.

## Inbox store roles

| Role | Used by | Responsibility |
| --- | --- | --- |
| `IInboxStore` | `IInbox.AcceptAsync` | Append a pending inbox envelope. On duplicate idempotency key, return the existing row. |
| `IInboxLeaseStore` | `PipelinedInboxProcessor` | Atomically claim due envelopes for one worker. |
| `IInboxStateWriter` | `PipelinedInboxProcessor` | `PersistAsync` terminal outcomes (completed, retry, dead-letter). |

The writer receives envelopes with identifier, contract name and version, payload, visibility, idempotency key, and tracing metadata already assigned. Write inside the caller's transaction boundary when one exists.

## Outbox store roles

| Role | Used by | Responsibility |
| --- | --- | --- |
| `IOutboxStore` | `IOutbox.EnqueueAsync` | Append a pending outbox envelope. |
| `IOutboxLeaseStore` | `PipelinedOutboxProcessor` | Atomically claim due messages. |
| `IOutboxStateWriter` | `PipelinedOutboxProcessor` | `PersistAsync` published, retry, or dead-letter state. |

## Dispatchers

```csharp
public interface IInboxDispatcher
{
    Task DispatchAsync(InboxEnvelope envelope, CancellationToken cancellationToken = default);
}

public interface IOutboxDispatcher
{
    Task DispatchAsync(OutboxEnvelope envelope, CancellationToken cancellationToken = default);
}
```

Register built-in dispatchers through nested `Use*` extensions:

| Path | In-process | External broker |
| --- | --- | --- |
| Inbox | `UseCommandInboxDispatcher()` — `LiteBus.Inbox.Dispatch.InProcess` | `UseAmqpDispatch(..., connectionOptions)` — `LiteBus.Inbox.Dispatch.Amqp`; `UseInMemoryDispatch(...)` — `LiteBus.Inbox.Dispatch.InMemory` |
| Outbox | `UseEventOutboxDispatcher()` — `LiteBus.Outbox.Dispatch.InProcess` | `UseAmqpDispatch(..., connectionOptions)` — `LiteBus.Outbox.Dispatch.Amqp`; `UseInMemoryDispatch(...)` — `LiteBus.Outbox.Dispatch.InMemory` |

Throw when dispatch fails; the processor records retry or dead-letter state from the exception.

## Registering custom implementations

Register store roles and dispatchers in DI, then reference them from custom module code or replace built-in registrations:

```csharp
builder.Modules.AddInboxModule(inbox =>
{
    inbox.Contracts.Register<MyCommand>("my.command", 1);
    // custom store modules register IInboxStore / IInboxLeaseStore / IInboxStateWriter
    inbox.UseCommandInboxDispatcher();
    inbox.EnableInboxProcessor();
});
```

## Guarantees your implementation must hold

- **Idempotent append.** Repeated idempotency key returns the existing row.
- **Atomic lease.** Two workers must never hold the same row at once.
- **Reclaimable expiry.** Expired leases become claimable again.
- **Terminal persist.** `PersistAsync` returns explicit outcomes when lease is lost (see `PersistResult`).

## Next

Read [Hosted services](Hosted-services.md) and [Troubleshooting](Troubleshooting.md).
