The inbox and outbox modules define storage as a set of small interfaces and ship a PostgreSQL implementation. When you need a different database, or want the outbox to publish to a message broker instead of in-process handlers, you implement these roles yourself. This page lists each role, what it must guarantee, and how the processor uses it. Read [Reliable Messaging](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging) first; this page assumes you know the durable path.

## Why the roles are split

Scheduling code, the leasing processor, and result recording are separated into distinct interfaces so a store exposes only what each caller needs. The application's scheduling path depends on the writer alone; the processor depends on the lease and state roles. A single class may implement all the roles against one table, which is what the PostgreSQL package does, but the split lets you expose narrower capabilities or back different roles with different storage.

## Inbox store roles

The inbox has three roles, all in `LiteBus.Inbox.Abstractions`.

| Role | Used by | Responsibility |
| --- | --- | --- |
| `ICommandInboxWriter` | `ICommandScheduler.ScheduleAsync` | Append a pending command envelope. On a duplicate idempotency key, return the previously stored envelope instead of inserting a second row. |
| `ICommandInboxLeaseStore` | Inbox processor | Atomically claim due commands for one worker: set owner and expiry, increment the attempt count. Expired leases must become claimable again. |
| `ICommandInboxStateStore` | Inbox processor | Record the outcome after the handler runs: completed, failed with a next-visible time, or dead-lettered. Clear lease metadata on each transition. |

### Writer

```csharp
public interface ICommandInboxWriter
{
    Task<InboxCommandEnvelope> AddAsync(InboxCommandEnvelope envelope, CancellationToken cancellationToken = default);
}
```

The envelope arrives with its identifier, contract name and version, serialized payload, visibility timestamp, idempotency key, and tracing metadata already assigned. Write it inside the caller's transaction boundary when one exists. Detect duplicates by idempotency key and return the existing envelope; this is what makes `ScheduleAsync` safe to retry.

### Lease store

```csharp
public interface ICommandInboxLeaseStore
{
    Task<IReadOnlyList<InboxCommandEnvelope>> LeasePendingAsync(
        InboxLeaseRequest request,
        CancellationToken cancellationToken = default);
}
```

`InboxLeaseRequest` carries the batch size, owner name, lease duration, and current time. Claim pending, failed-and-due, and expired-processing commands in one atomic step so two workers never hold the same command. The atomic claim is what gives the inbox at-least-once execution after a crash.

### State store

```csharp
public interface ICommandInboxStateStore
{
    Task MarkCompletedAsync(Guid commandId, CancellationToken cancellationToken = default);
    Task MarkFailedAsync(InboxCommandFailure failure, CancellationToken cancellationToken = default);
    Task MoveToDeadLetterAsync(InboxCommandDeadLetter deadLetter, CancellationToken cancellationToken = default);
}
```

The processor calls `MarkCompletedAsync` after `SendAsync` returns, `MarkFailedAsync` with the next-visible time after a throw, and `MoveToDeadLetterAsync` when retries are exhausted. Each transition should clear the lease so the row reflects a settled state.

## Outbox store roles

The outbox mirrors the inbox, in `LiteBus.Outbox.Abstractions.Store`: `IOutboxMessageWriter`, `IOutboxMessageLeaseStore`, and `IOutboxMessageStateStore`. They carry the same guarantees as their inbox counterparts, operating on `OutboxMessageEnvelope` and `OutboxLeaseRequest`. Implement them the same way: idempotent append by message id, atomic lease, and settle-and-clear on each state transition.

## The dispatcher: where the event goes

Publication is a separate role from storage. The outbox processor leases a message, then hands it to an `IOutboxDispatcher`:

```csharp
public interface IOutboxDispatcher
{
    Task DispatchAsync(OutboxMessageEnvelope message, CancellationToken cancellationToken = default);
}
```

The dispatcher decides the destination: in-process LiteBus event handlers, a broker such as RabbitMQ or Kafka, an HTTP endpoint, or anything else. It receives the serialized envelope and is responsible for resolving the contract and deserializing the payload when the transport needs the CLR event. Throw when publication fails; the processor reads retry or dead-letter state from that exception, so do not swallow errors. To publish through LiteBus event handlers in the current process, opt in to the built-in dispatcher with `UseLiteBusEventDispatcher()` as shown on [Outbox](https://github.com/litenova/LiteBus/wiki/Outbox).

A broker dispatcher sketch:

```csharp
public sealed class BrokerOutboxDispatcher : IOutboxDispatcher
{
    private readonly IMessageContractRegistry _contracts;
    private readonly IBrokerClient _broker;

    public BrokerOutboxDispatcher(IMessageContractRegistry contracts, IBrokerClient broker)
    {
        _contracts = contracts;
        _broker = broker;
    }

    public async Task DispatchAsync(OutboxMessageEnvelope message, CancellationToken cancellationToken = default)
    {
        // Resolve the CLR type from the stored contract name and version, then forward the raw payload.
        await _broker.PublishAsync(message.Topic, message.Payload, cancellationToken);
        // Throwing here lets the processor apply retry visibility; do not catch and ignore.
    }
}
```

## Registering custom implementations

Register your store roles and dispatcher in DI before enabling processor background services, in place of the PostgreSQL package:

```csharp
builder.Services.AddSingleton<ICommandInboxWriter, MyInboxStore>();
builder.Services.AddSingleton<ICommandInboxLeaseStore, MyInboxStore>();
builder.Services.AddSingleton<ICommandInboxStateStore, MyInboxStore>();

builder.Services.AddSingleton<IOutboxDispatcher, BrokerOutboxDispatcher>();
```

A single class implementing several roles can be registered once per interface against the same instance. The processor resolves each role from DI, so it does not care whether one class or several back them.

## Guarantees your implementation must hold

- **Idempotent append.** A repeated idempotency key (inbox) or message id (outbox) must return the existing row, not create a duplicate.
- **Atomic lease.** Two workers must never hold the same row at once; claim and stamp ownership in one operation.
- **Reclaimable expiry.** An expired lease must become claimable again so a crashed worker's rows are retried.
- **Settle and clear.** Completed, failed, and dead-letter transitions must clear lease metadata so state is unambiguous.

Hold these and the processor's at-least-once behavior and retry logic work unchanged against your storage.

## Next

Read [Hosted services](https://github.com/litenova/LiteBus/wiki/Hosted-services) to run the workers that drive these roles, then [Troubleshooting](https://github.com/litenova/LiteBus/wiki/Troubleshooting) for the exceptions a store or dispatcher can surface.
