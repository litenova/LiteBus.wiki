The inbox stores messages for deferred execution by a background processor, so work accepted at the edge survives a process crash and runs at-least-once with idempotency. This page is the contract and registration reference for the core inbox module; read [Reliable Messaging](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging) first for how the inbox fits the durable path.

## Contract

Use `IInbox.AcceptAsync` when the caller should receive an acceptance receipt instead of waiting for a durable command queue to run the handler. The inbox is a durable command queue: acceptance stores work; a background processor executes it with at-least-once semantics.

```csharp
public sealed record ProcessPaymentCommand(Guid PaymentId, decimal Amount) : ICommand;
```

```csharp
var receipt = await inbox.AcceptAsync(
    new ProcessPaymentCommand(paymentId, amount),
    new InboxOptions
    {
        IdempotencyKey = $"payment:{paymentId}",
        CorrelationId = correlationId
    },
    cancellationToken);
```

The receipt confirms acceptance into the inbox. It does not contain the business result from the message handler.

```csharp
public sealed record InboxReceipt<T>
    where T : notnull
{
    public required Guid Id { get; init; }
    public required Type MessageType { get; init; }
    public required string ContractName { get; init; }
    public required int ContractVersion { get; init; }
    public required DateTimeOffset AcceptedAt { get; init; }
    public string? CorrelationId { get; init; }
    public string? CausationId { get; init; }
    public string? TenantId { get; init; }
}
```

Use a query or read model when a caller needs the final state later. Acceptance is explicit through `IInbox.AcceptAsync`. `AddAsync` remains as an obsolete alias.

## Core module

`modules.Inbox` registers orchestration only:

| Service | Implementation | Role |
| --- | --- | --- |
| `IInbox` | `Inbox` | Serialize and store accepted envelopes |
| `IInboxProcessor` | `InboxProcessor` | Lease due envelopes, dispatch, record state |
| `InboxProcessorOptions` | configured instance | Batch size, lease duration, retry policy |

Storage and dispatch are registered separately. The core module does not reference Commands, Events, PostgreSQL, EF Core, or RabbitMQ.

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>(
            name: "payments.commands.process-payment",
            version: 1);

        inbox.UseProcessorOptions(new InboxProcessorOptions
        {
            BatchSize = 100,
            LeaseDuration = TimeSpan.FromMinutes(2)
        });
    });
});
```

Register every stored message type in `IMessageContractRegistry` with a stable name and version. Closed generic types are supported when each closed shape is registered.

## Storage

The writer persists through `IInboxStore`. The processor leases through `IInboxLeaseStore` and records results through `IInboxStateStore`. A single database implementation can implement all three roles against one table.

Register a storage module (for example PostgreSQL) or provide your own store implementations in DI before the processor runs.

## Dispatch

The processor executes each leased envelope through `IInboxDispatcher`. Register a dispatch module (for example `modules.Inbox.Dispatch.InProcess` or AMQP) or provide your own implementation.

Without a registered dispatcher, hosted service construction fails when DI cannot resolve `IInboxProcessor`.

## Processing flow

1. Application code stores a message through `IInbox.AddAsync` in the same transaction as the state change when possible.
2. `InboxWriter` resolves a stable contract name and version.
3. `InboxWriter` serializes the message and stores an `InboxEnvelope`.
4. `IInboxProcessor.ProcessPendingAsync` leases due envelopes.
5. The processor calls `IInboxDispatcher.DispatchAsync` for each envelope.
6. The processor marks the envelope completed, failed for retry, or dead-lettered.

## Store roles

| Interface | Used by | Responsibility |
| --- | --- | --- |
| `IInboxStore` | `IInbox` | Append a pending inbox envelope and return the stored row |
| `IInboxLeaseStore` | `IInboxProcessor` | Atomically claim due envelopes for one worker |
| `IInboxStateStore` | `IInboxProcessor` | Record completed, failed, or dead-lettered execution results |

## Idempotency

Pass `InboxOptions.IdempotencyKey` when the store should deduplicate acceptance. When a matching key already exists, `AddAsync` returns the existing envelope receipt instead of inserting a duplicate row.

Handlers must still be idempotent because the processor delivers **at-least-once** semantics.

## Retry and dead letter

`InboxProcessorOptions` uses shared `RetryOptions` for failed dispatch attempts.

```csharp
inbox.UseProcessorOptions(new InboxProcessorOptions
{
    BatchSize = 100,
    LeaseDuration = TimeSpan.FromMinutes(2),
    Retry = new RetryOptions
    {
        MaxAttempts = 12,
        InitialDelay = TimeSpan.FromSeconds(10),
        MaxDelay = TimeSpan.FromMinutes(10),
        Backoff = RetryBackoff.Exponential,
        UseJitter = true
    }
});
```

When attempts are exhausted, the processor moves the envelope to dead-letter state.

## Processor background service

`IInboxProcessor.ProcessPendingAsync` runs one pass. For a generic-host loop, enable the inbox processor on the inbox module builder:

```csharp
modules.AddInboxModule(inbox =>
{
    inbox.UseProcessorOptions(new InboxProcessorOptions { BatchSize = 100 });
    inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
});
```

Register storage and dispatch before starting the host. See [Hosted services](Hosted-services.md).

## Next

Read [Custom Stores and Dispatchers](https://github.com/litenova/LiteBus/wiki/Custom-Stores-and-Dispatchers) to wire PostgreSQL storage and command dispatch, then [Domain Events and Unit of Work](https://github.com/litenova/LiteBus/wiki/Domain-Events-and-Unit-of-Work) when inbox acceptance belongs inside a transactional boundary.
