# Inbox

The inbox stores messages for deferred execution by a background processor, so work accepted at the edge survives a process crash and runs at-least-once with idempotency. This page is the contract and registration reference for the core inbox module. Read [Reliable Messaging](Reliable-Messaging.md) first.

If acceptance must happen in the **same database transaction** as domain persistence (uncommon outside command handlers), see [Transactional messaging writes](Transactional-Messaging-Writes.md).

## Contract

Use `IInbox.AcceptAsync` when the caller should receive an acceptance receipt instead of waiting for handler execution. The inbox is a durable command queue: acceptance stores work; `PipelinedInboxProcessor` executes it with at-least-once semantics.

```csharp
public sealed record ProcessPaymentCommand(Guid PaymentId, decimal Amount) : ICommand;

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

Use a query or read model when a caller needs the final state later.

### `IInbox` vs `IInboxScheduler`

Both resolve to the same `Inbox` instance. Inject `IInbox` when you accept messages for immediate or default visibility. Inject `IInboxScheduler` when the call site should emphasize delayed execution (`ScheduleAfterAsync`, `VisibleAfter` on options). The split is semantic clarity for readers, not a different implementation.

## Core module

`LiteBus.Inbox` registers orchestration only:

| Service | Implementation | Role |
| --- | --- | --- |
| `IInbox` / `IInboxScheduler` | `Inbox` | Serialize and store accepted envelopes |
| `IInboxProcessor` | `PipelinedInboxProcessor` | Lease due envelopes, dispatch, record state |
| `InboxProcessorOptions` | configured instance | Batch size, lease duration, retry policy |

Storage, dispatch, and ingress register inside `AddInboxModule` through `Use*` extensions. The core module does not reference Commands, Events, PostgreSQL, EF Core, or RabbitMQ.

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ProcessPaymentCommand>(
            name: "payments.commands.process-payment",
            version: 1);

        inbox.UseProcessorOptions(new InboxProcessorOptions
        {
            BatchSize = 100,
            LeaseDuration = TimeSpan.FromMinutes(2)
        });

        inbox.UseInMemoryStorage();
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });
});
```

Register every stored message type in `IMessageContractRegistry` with a stable name and version. You may register explicitly on the builder, share registrations through `ILiteBusBuilder.Contracts`, rely on `[MessageContract]` with `RegisterFromAssembly`, or combine explicit registration with analyzer LB1007 warnings when durable types lack explicit registration.

Closed generic types are supported when each closed shape is registered. Open generic contracts are rejected.

## Storage (`Use*` extensions)

| Extension | Package |
| --- | --- |
| `UseInMemoryStorage()` | `LiteBus.Inbox.Storage.InMemory` |
| `UsePostgreSqlStorage(...)` | `LiteBus.Inbox.Storage.PostgreSql` |
| `UseEfCoreStorage(...)` | `LiteBus.Inbox.Storage.EntityFrameworkCore` |

The writer persists through `IInboxStore`. The processor leases through `IInboxLeaseStore` and records results through `IInboxStateWriter`. A single store implementation registers all roles on one singleton instance.

### Schema v1 (greenfield)

PostgreSQL and EF Core ship **schema version 1** with the full column set baked into the initial create. There is no upgrade path from LiteBus v5 tables. Drop legacy inbox tables and apply v1 DDL (migration-owned or `EnsureAsync` in development).

### Transactional writes (domain + inbox)

Default `IInbox.AcceptAsync` commits immediately through the singleton store. Broker ingress uses this path.

| Situation | API |
| --- | --- |
| Ingress, edge accept, standalone storage | `IInbox` |
| Command handler + EF `DbContext` | `ITransactionalInbox<TContext>` — [Inbox EF Core storage](Inbox-EntityFrameworkCore-Storage.md) |
| Command handler + PostgreSQL (Marten, Dapper, ADO.NET) | `ITransactionalInbox` — [Transactional messaging writes](Transactional-Messaging-Writes.md) |

On the transactional EF path, duplicate `message_id` or `idempotency_key` fails `SaveChanges` and rolls back the entire unit of work. There is no silent idempotent accept when sharing a `DbContext` transaction.

## Dispatch (`Use*` extensions)

| Extension | Package | Behavior |
| --- | --- | --- |
| `UseCommandInboxDispatcher()` | `LiteBus.Inbox.Dispatch.InProcess` | Deserialize and `ICommandMediator.SendAsync` |
| `UseAmqpDispatch(..., connectionOptions)` | `LiteBus.Inbox.Dispatch.Amqp` | Publish leased envelope through AMQP |
| `UseAzureServiceBusDispatch(..., transportOptions)` | `LiteBus.Inbox.Dispatch.AzureServiceBus` | Publish through Azure Service Bus |
| `UseAwsSqsDispatch(..., transportOptions)` | `LiteBus.Inbox.Dispatch.Aws` | Publish through Amazon SQS |
| `UseKafkaDispatch(..., transportOptions)` | `LiteBus.Inbox.Dispatch.Kafka` | Publish through Kafka |
| `UseInMemoryDispatch(...)` | `LiteBus.Inbox.Dispatch.InMemory` | Publish through in-memory transport (tests, local pipelines) |

Without a registered dispatcher, module build fails when the processor is enabled.

## Ingress

Broker ingress extensions consume messages into `IInbox.AcceptAsync`: `UseAmqpIngress`, `UseAzureServiceBusIngress`, `UseAwsSqsIngress`, `UseKafkaIngress`, and `UseInMemoryIngress`. Each package registers the matching transport module when `IMessageConsumer` is not already registered.

## Processing flow

1. Application code accepts a message through `IInbox.AcceptAsync` in the same transaction as the state change when possible.
2. The writer resolves contract name and version from `message.GetType()`.
3. The writer serializes the message and stores an `InboxEnvelope`.
4. `PipelinedInboxProcessor` leases due envelopes.
5. The processor calls `IInboxDispatcher.DispatchAsync` for each envelope inside a per-message DI scope.
6. The processor persists completed, retry, or dead-letter state through `IInboxStateWriter.PersistAsync`.

## Delivery semantics

Inbox processing is **at-least-once**, not exactly-once. A handler may run more than once after worker crash, lease expiry, heartbeat loss, or broker redelivery. Use `InboxOptions.IdempotencyKey` for insert-time deduplication; implement idempotent handlers for side effects.

`HonorShutdownTokenOnPersist` on `InboxProcessorOptions` controls terminal persist cancellation:

| Value | Behavior |
| --- | --- |
| `false` (default) | Terminal `PersistAsync` receives `CancellationToken.None`. Shutdown may block until persist completes; lower risk of duplicate dispatch if persist is interrupted. |
| `true` | Terminal persist receives the shutdown token. Faster drain on host stop; higher risk of duplicate dispatch if persist is canceled mid-write. |

On graceful shutdown, in-flight envelopes may remain in `Processing` until the lease expires unless the processor drains or releases leases. Document operator expectations for your deployment.

## Saga orchestration

Saga integrates through `inbox.EnableSaga(...)` from `LiteBus.Saga.InboxIntegration`. Saga hooks implement `IProcessorEnvelopeHook` from `LiteBus.Orchestration.Abstractions`; the inbox core maps `InboxEnvelope` through an adapter. Saga does not reference inbox types on its public surface.

```csharp
inbox.EnableSaga(registry =>
{
    registry.Register<OrderSagaState>("process-order");
    inbox.UsePostgreSqlSagaStorage(pg => pg.UseDataSource(dataSource));
});
```

## Retry and dead letter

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

## Processor lifetime note

`IInboxProcessor` registers as transient, but `InboxProcessorBackgroundService` holds one processor instance for the process lifetime so `LeaseOwner` stays stable. This is intentional.

## Next

- Atomic domain + inbox: [Transactional messaging writes](Transactional-Messaging-Writes.md)
- Custom storage: [Custom stores and dispatchers](Custom-Stores-and-Dispatchers.md)
- Hosted workers: [Hosted services](Hosted-services.md)
- Schema: [PostgreSQL schema management](PostgreSQL-Schema-Management.md)
