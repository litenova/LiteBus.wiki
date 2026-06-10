# Outbox

The outbox stores messages for publication after a state change commits, so a message is never published for a change that rolled back and never lost for a change that committed. This page is the contract and registration reference for the neutral outbox core; read [Reliable Messaging](Reliable-Messaging.md) first.

## Core module

`LiteBus.Outbox` is transport-neutral orchestration only. It registers:

| Service | Implementation | Role |
| --- | --- | --- |
| `IOutbox` / `IOutboxScheduler` | `Outbox` | Enqueue and serialize messages into storage |
| `IOutboxProcessor` | `PipelinedOutboxProcessor` | Lease due messages, dispatch, record retry or dead-letter state |
| `OutboxProcessorOptions` | options instance | Batch size, lease duration, retry policy |

Storage and dispatch register inside `AddOutboxModule` through `Use*` extensions.

## Contract

Use `IOutbox.EnqueueAsync` when a message must survive process failure and be published after the surrounding state change commits.

```csharp
public sealed record OrderSubmittedIntegrationEvent
{
    public required Guid OrderId { get; init; }
}

var receipt = await outbox.EnqueueAsync(
    new OrderSubmittedIntegrationEvent { OrderId = orderId },
    new OutboxOptions
    {
        Id = messageId,
        Topic = "orders",
        CorrelationId = correlationId
    },
    cancellationToken);
```

Register each stored message type in `IMessageContractRegistry` with a stable name and version, or apply `[MessageContract]` and call `RegisterFromAssembly` during module configuration.

## Registration (nested builder only)

Register contracts, storage, dispatch, and the processor inside one `AddOutboxModule` call:

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
            name: "orders.events.order-submitted",
            version: 1);

        outbox.UseProcessorOptions(new OutboxProcessorOptions { BatchSize = 100 });

        outbox.UseInMemoryStorage();
        outbox.UseEventOutboxDispatcher();
        outbox.EnableOutboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });
});
```

## Processing versus publishing

Inbox and outbox use asymmetric naming on purpose. Inbox **acceptance** (`AcceptAsync`) only stores a command; **processing** happens later in `PipelinedInboxProcessor`. Outbox **enqueue** (`EnqueueAsync`) only stores an event; **publication** happens later in `PipelinedOutboxProcessor` when a dispatcher calls `IEventMediator` or an external broker. Do not call `PublishAsync` directly for cross-process notifications that must commit with application state.

## Dispatch (`Use*` extensions)

| Extension | Package | Behavior |
| --- | --- | --- |
| `UseEventOutboxDispatcher()` | `LiteBus.Outbox.Dispatch.InProcess` | Deserialize and `IEventMediator.PublishAsync` |
| `UseAmqpDispatch(..., connectionOptions)` | `LiteBus.Outbox.Dispatch.Amqp` | Publish through AMQP with contract headers |
| `UseAzureServiceBusDispatch(..., transportOptions)` | `LiteBus.Outbox.Dispatch.AzureServiceBus` | Publish through Azure Service Bus |
| `UseAwsSqsDispatch(..., transportOptions)` | `LiteBus.Outbox.Dispatch.Aws` | Publish through Amazon SQS |
| `UseKafkaDispatch(..., transportOptions)` | `LiteBus.Outbox.Dispatch.Kafka` | Publish through Kafka |
| `UseInMemoryDispatch(...)` | `LiteBus.Outbox.Dispatch.InMemory` | Publish through in-memory transport (tests, local pipelines) |

Register exactly one dispatcher per outbox module.

## Storage (`Use*` extensions)

| Extension | Package |
| --- | --- |
| `UseInMemoryStorage()` | `LiteBus.Outbox.Storage.InMemory` |
| `UsePostgreSqlStorage(...)` | `LiteBus.Outbox.Storage.PostgreSql` |
| `UseEfCoreStorage(...)` | `LiteBus.Outbox.Storage.EntityFrameworkCore` |

### In-Memory Store

Process-local store for unit tests and local development. Thread-safe within one process. Register a dispatcher before `EnableOutboxProcessor()`.

### PostgreSQL Store

```csharp
builder.Modules.AddOutboxModule(outbox =>
{
    outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
        "orders.events.order-submitted",
        version: 1);

    outbox.UsePostgreSqlStorage(pg =>
    {
        pg.UseDataSource(dataSource);
        pg.EnsureSchemaCreationOnStartup(); // development only
    });

    outbox.UseAmqpDispatch(
        o => o.Topic = "orders.events", new AmqpConnectionOptions
        {
            Uri = new Uri(configuration.GetConnectionString("Amqp"!)
        }));

    outbox.EnableOutboxProcessor();
});
```

Schema is version **1** only. Drop legacy outbox tables and recreate with v1 DDL when adopting v6. See [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md).

### Transactional writes (PostgreSQL ADO.NET)

Bind the store to the caller connection when domain SQL and outbox rows share one transaction:

```csharp
await using var connection = await dataSource.OpenConnectionAsync(cancellationToken);
await using var transaction = await connection.BeginTransactionAsync(cancellationToken);

var transactionalStore = outboxStore.UseExistingConnection(connection, transaction);

await ExecuteDomainSqlAsync(connection, transaction, cancellationToken);
await transactionalStore.EnqueueAsync(envelope, cancellationToken);

await transaction.CommitAsync(cancellationToken);
```

### Entity Framework Core (recommended for application DbContext)

```csharp
builder.Services.AddDbContext<OrdersDbContext>(options =>
    options.UseNpgsql(connectionString)
        .AddLiteBusOutboxInterceptor());

builder.Modules.AddOutboxModule(outbox =>
{
    outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
        "orders.events.order-submitted",
        version: 1);

    outbox.UseEfCoreStorage(ef =>
    {
        ef.UseDbContext<OrdersDbContext>();
        ef.EnableSaveChangesInterceptor();
    });

    outbox.UseEventOutboxDispatcher();
    outbox.EnableOutboxProcessor();
});
```

Inject `ITransactionalOutbox<OrdersDbContext>` inside the same unit of work:

```csharp
await using var transaction = await dbContext.Database.BeginTransactionAsync(cancellationToken);

await domainRepository.SaveOrderAsync(order, cancellationToken);
await transactionalOutbox.EnqueueAsync(
    new OrderSubmittedIntegrationEvent { OrderId = order.Id },
    cancellationToken: cancellationToken);

await dbContext.SaveChangesAsync(cancellationToken);
await transaction.CommitAsync(cancellationToken);
```

Duplicate idempotency conflicts on the transactional EF path abort the entire unit of work. See [Outbox Entity Framework Core Storage](Outbox-EntityFrameworkCore-Storage.md).

## Delivery semantics

Outbox publication is **at-least-once**. A crash between successful broker publish and terminal `PersistAsync` can cause duplicate publication. Consumers must deduplicate or handle retries idempotently.

`HonorShutdownTokenOnPersist` on `OutboxProcessorOptions` mirrors the inbox option (default `false` uses `CancellationToken.None` on terminal persist).

## Processing flow

1. Application code enqueues through `IOutbox.EnqueueAsync` in the same transaction as the state change.
2. The writer resolves contract name and version.
3. The writer serializes and stores an outbox envelope.
4. `PipelinedOutboxProcessor` leases due messages.
5. The processor calls `IOutboxDispatcher.DispatchAsync` for each message.
6. The processor marks the message published, failed for retry, or dead-lettered.

## Store roles

| Interface | Used by | Responsibility |
| --- | --- | --- |
| `IOutboxStore` | `IOutbox` | Append a pending outbox envelope |
| `IOutboxLeaseStore` | `IOutboxProcessor` | Atomically claim due messages |
| `IOutboxStateWriter` | `IOutboxProcessor` | Persist published, failed, or dead-lettered envelopes |
| `IOutboxDeadLetterStore` | Operator tooling | Requeue dead-lettered messages |
| `IOutboxRetentionStore` | Cleanup services | Delete published messages past retention |
| `IOutboxDiagnosticsStore` | Operators | Status counts |

## Retry and dead letter

```csharp
outbox.UseProcessorOptions(new OutboxProcessorOptions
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

## Next

Read [Domain Events and Unit of Work](Domain-Events-and-Unit-of-Work.md), then [Custom Stores and Dispatchers](Custom-Stores-and-Dispatchers.md) for broker adapters.
