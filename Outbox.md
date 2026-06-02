The outbox stores messages for publication after a state change commits, so a message is never published for a change that rolled back and never lost for a change that committed. This page is the contract and registration reference for the neutral outbox core; read [Reliable Messaging](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging) first for the durable path overview.

## Core module

`LiteBus.Outbox` is transport-neutral orchestration only. It registers:

| Service | Implementation | Role |
| --- | --- | --- |
| `IOutbox` | `OutboxWriter` | Accept and serialize messages into storage |
| `IOutboxProcessor` | `OutboxProcessor` | Lease due messages, dispatch, record retry or dead-letter state |
| `OutboxProcessorOptions` | options instance | Batch size, lease duration, retry policy |

Storage (`IOutboxStore`, `IOutboxLeaseStore`, `IOutboxStateStore`) and dispatch (`IOutboxDispatcher`) are registered separately by storage and dispatch packages, or by application DI.

## Contract

Use `IOutbox.AddAsync` when a message must survive process failure and be published after the surrounding state change commits.

```csharp
public sealed record OrderSubmittedIntegrationEvent
{
    public required Guid OrderId { get; init; }
}
```

```csharp
var receipt = await outbox.AddAsync(
    new OrderSubmittedIntegrationEvent
    {
        OrderId = orderId
    },
    new OutboxOptions
    {
        Id = messageId,
        Topic = "orders",
        CorrelationId = correlationId
    },
    cancellationToken);
```

Register each stored message type in `IMessageContractRegistry` with a stable name and version. Use `OutboxOptions.Id` when the application already has a stable message id. Use `OutboxOptions.Topic` when dispatch needs a publication target. Use `OutboxOptions.VisibleAfter` for delayed first publication. Retry visibility after failures is controlled by the processor and store state.

## Registration

Register contracts through the core module. Register a store and dispatcher before enabling processor background services.

```csharp
builder.Services.AddLiteBus(liteBus =>
{
    liteBus.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
            name: "orders.events.order-submitted",
            version: 1);
    });
});
```

The processor dispatches through `IOutboxDispatcher`. Register a dispatcher from a dispatch package (for example in-process LiteBus events or an external broker) or provide your own implementation:

```csharp
builder.Services.AddSingleton<IOutboxDispatcher, MyBrokerOutboxDispatcher>();
```

Storage modules such as `LiteBus.Outbox.Storage.PostgreSql` or `LiteBus.Outbox.Storage.InMemory` register the three store roles. Dispatch modules register `IOutboxDispatcher`. The core module does not reference Events, RabbitMQ, Npgsql, or EF.

## In-Memory Store

`LiteBus.Outbox.Storage.InMemory` provides a process-local store for unit tests and local development. It implements the writer, lease, and state roles on one instance and does not require PostgreSQL or Entity Framework Core.

```csharp
builder.Services.AddLiteBus(liteBus =>
{
    liteBus.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
            "orders.events.order-submitted",
            version: 1);
    });

    liteBus.AddInMemoryOutboxStorage();
    liteBus.AddOutboxInProcessDispatcher();
});
```

The store is thread-safe for concurrent calls within one process. Lease expiry and retry visibility follow the `OutboxLeaseRequest.Now` value your processor passes, so tests can advance time without waiting on real clocks. Register a dispatcher before enabling `EnableOutboxProcessor()`.

## PostgreSQL Store

The PostgreSQL package provides a raw Npgsql store and is registered separately from the core module.

```csharp
var dataSource = NpgsqlDataSource.Create(connectionString);

builder.Services.AddLiteBus(liteBus =>
{
    liteBus.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
            "orders.events.order-submitted",
            version: 1);
    });

    liteBus.AddPostgreSqlOutboxStorage(postgres =>
    {
        postgres.UseDataSource(dataSource);
        postgres.UseOptions(new PostgreSqlOutboxStoreOptions
        {
            SchemaName = "app",
            TableName = "litebus_outbox_messages"
        });
    });
});
```

When you do not already have an `NpgsqlDataSource`, pass a connection string and the module creates one for you:

```csharp
liteBus.AddPostgreSqlOutboxStorage(postgres =>
{
    postgres.UseConnectionString(configuration.GetConnectionString("OrdersDb")!);
});
```

See [PostgreSQL Schema Management](https://github.com/litenova/LiteBus/wiki/PostgreSQL-Schema-Management) for migration-owned SQL files, explicit bootstrap, and opt-in host schema creation.

```csharp
// Option A: explicit bootstrap during startup or a deploy job
await PostgreSqlOutboxSchema.EnsureAsync(dataSource, outboxOptions, cancellationToken);

// Option B: opt-in host bootstrap — EnableSchemaInitialization (default) registers PostgreSqlOutboxSchemaInitializer;
// EnsureSchemaCreationOnStartup() makes the initializer run EnsureAsync on startup
liteBus.AddPostgreSqlOutboxStorage(postgres =>
{
    postgres.UseDataSource(dataSource);
    postgres.EnsureSchemaCreationOnStartup();
    // postgres.DisableSchemaInitialization(); // when DDL is migration-owned and you want no schema hosted service
});
```

`CreateIfNotExistsAsync` remains available as an alias for `EnsureAsync`.

The store uses `jsonb` payloads and `FOR UPDATE SKIP LOCKED` leases. It does not depend on EF Core.

## Processing Flow

1. Application code stores a message through `IOutbox.AddAsync` in the same transaction as the state change.
2. The writer resolves a stable contract name and version.
3. The writer serializes the message and stores an outbox envelope.
4. `IOutboxProcessor.ProcessPendingAsync` leases due messages.
5. The processor calls `IOutboxDispatcher.DispatchAsync` for each message.
6. The processor marks the message published, failed for retry, or dead-lettered.

## Store Roles

| Interface | Used by | Responsibility |
| --- | --- | --- |
| `IOutboxStore` | `IOutbox` | Append a pending outbox envelope and return the stored row |
| `IOutboxLeaseStore` | `IOutboxProcessor` | Atomically claim due messages for one publisher |
| `IOutboxStateStore` | `IOutboxProcessor` | Record published, failed, or dead-lettered publication results |

The role split keeps writers from depending on publisher-only operations. A single database implementation can still implement all roles when one table owns the transaction boundary.

## Generic Messages

Closed generic message types are supported when each closed shape is registered with its own stable contract.

```csharp
public sealed record ExportCompletedEvent<TPayload>
{
    public required TPayload Payload { get; init; }
}

outbox.Contracts.Register<ExportCompletedEvent<CustomerExport>>(
    "exports.events.customer-completed",
    version: 1);
```

Open generic outbox contracts are not supported. Do not register `ExportCompletedEvent<>` as a persisted contract because the processor or dispatcher must deserialize each row into one concrete CLR type.

## Storage Record

| Field | Purpose |
| --- | --- |
| message id | Unique outbox message identity |
| contract name | Stable persisted message name |
| contract version | Payload version used by dispatchers |
| serialized payload | Message data |
| topic | Optional publication target |
| created timestamp | Storage time |
| visible-after timestamp | Retry visibility |
| status | pending, publishing, published, failed, dead-lettered |
| attempt count | Retry policy input |
| lease owner | Publisher identity |
| lease expiration | Crash recovery |
| last error | Failure diagnostics |
| correlation id | Trace grouping |
| causation id | Parent operation tracking |
| tenant id | Tenant isolation when needed |

## Retry and Dead Letter

`OutboxProcessorOptions` uses the same `RetryOptions` type as the inbox. Failed messages are retried after a delay, then moved to `DeadLettered` when attempts are exhausted.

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

## Processor background service

`IOutboxProcessor.ProcessPendingAsync` runs one pass. For a generic-host background loop, enable the outbox processor on the outbox module builder:

```csharp
liteBus.AddOutboxModule(outbox =>
{
    outbox.UseProcessorOptions(new OutboxProcessorOptions { BatchSize = 100 });
    outbox.EnableOutboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
});
```

Processor background services validate that store roles and `IOutboxDispatcher` are registered before the host starts. Inbox and outbox background services are registered separately. See [Hosted services](Hosted-services.md).

## Next

Read [Domain Events and Unit of Work](https://github.com/litenova/LiteBus/wiki/Domain-Events-and-Unit-of-Work) to publish messages alongside an aggregate save, then [Custom Stores and Dispatchers](https://github.com/litenova/LiteBus/wiki/Custom-Stores-and-Dispatchers) to forward messages to a broker.
