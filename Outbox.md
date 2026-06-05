The outbox stores messages for publication after a state change commits, so a message is never published for a change that rolled back and never lost for a change that committed. This page is the contract and registration reference for the neutral outbox core; read [Reliable Messaging](https://github.com/litenova/LiteBus/wiki/Reliable-Messaging) first for the durable path overview.

## Core module

`modules.Outbox` is transport-neutral orchestration only. It registers:

| Service | Implementation | Role |
| --- | --- | --- |
| `IOutbox` | `Outbox` | Accept and serialize messages into storage |
| `IOutboxProcessor` | `OutboxProcessor` | Lease due messages, dispatch, record retry or dead-letter state |
| `OutboxProcessorOptions` | options instance | Batch size, lease duration, retry policy |

Storage (`IOutboxStore`, `IOutboxLeaseStore`, `IOutboxStateWriter`, `IOutboxDeadLetterStore`, `IOutboxRetentionStore`, `IOutboxDiagnosticsStore`) and dispatch (`IOutboxDispatcher`) are registered separately by storage and dispatch packages, or by application DI.

## Contract

Use `IOutbox.EnqueueAsync` when a message must survive process failure and be published after the surrounding state change commits.

```csharp
public sealed record OrderSubmittedIntegrationEvent
{
    public required Guid OrderId { get; init; }
}
```

```csharp
var receipt = await outbox.EnqueueAsync(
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

Register each stored message type in `IMessageContractRegistry` with a stable name and version, or apply `[MessageContract]` and call `RegisterFromAssembly` during module configuration. Use `OutboxOptions.Id` when the application already has a stable message id. Use `OutboxOptions.IdempotencyKey` when duplicate enqueue attempts must return the original stored row. Use `OutboxOptions.Topic` when dispatch needs a publication target. Use `OutboxOptions.VisibleAfter` for delayed first publication. Retry visibility after failures is controlled by the processor and store state.

## Registration

Register contracts through the core module. Register a store and dispatcher before enabling processor background services.

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
            name: "orders.events.order-submitted",
            version: 1);
    });
});
```

## Processing versus publishing

Inbox and outbox use asymmetric naming on purpose. Inbox **acceptance** (`AcceptAsync`) only stores a command; **processing** happens later in `IInboxProcessor` when a dispatcher runs the handler. Outbox **enqueue** (`EnqueueAsync`) only stores an event; **publication** happens later in `IOutboxProcessor` when a dispatcher calls `IEventMediator` or an external broker. Do not call `PublishAsync` directly for cross-process notifications that must commit with application state; enqueue through `IOutbox` instead.

The processor dispatches through `IOutboxDispatcher`. Register a dispatcher from a dispatch package (for example in-process LiteBus events or an external broker) or provide your own implementation. Prefer `AddOutboxAmqpDispatcher()` over broker-specific alias methods; RabbitMQ and LavinMQ share the same registration:

```csharp
builder.Services.AddSingleton<IOutboxDispatcher, MyBrokerOutboxDispatcher>();
```

Storage modules such as `modules.Outbox.Storage.PostgreSql` or `modules.Outbox.Storage.InMemory` register all store roles. Dispatch modules register `IOutboxDispatcher`. The core module does not reference Events, RabbitMQ, Npgsql, or EF.

## In-Memory Store

`modules.Outbox.Storage.InMemory` provides a process-local store for unit tests and local development. It implements the writer, lease, state, dead-letter, retention, and diagnostics roles on one instance and does not require PostgreSQL or Entity Framework Core.

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
            "orders.events.order-submitted",
            version: 1);
    });

    modules.AddInMemoryOutboxStorage();
    modules.AddOutboxInProcessDispatcher();
});
```

The store is thread-safe for concurrent calls within one process. Lease expiry and retry visibility follow the `OutboxLeaseRequest.Now` value your processor passes, so tests can advance time without waiting on real clocks. Register a dispatcher before enabling `EnableOutboxProcessor()`.

## PostgreSQL Store

The PostgreSQL package provides a raw Npgsql store and is registered separately from the core module.

```csharp
var dataSource = NpgsqlDataSource.Create(connectionString);

builder.Services.AddLiteBus(modules =>
{
    modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
            "orders.events.order-submitted",
            version: 1);
    });

    modules.AddPostgreSqlOutboxStorage(postgres =>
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
modules.AddPostgreSqlOutboxStorage(postgres =>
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
modules.AddPostgreSqlOutboxStorage(postgres =>
{
    postgres.UseDataSource(dataSource);
    postgres.EnsureSchemaCreationOnStartup();
    // postgres.DisableSchemaInitialization(); // when DDL is migration-owned and you want no schema hosted service
});
```

`CreateIfNotExistsAsync` remains available as an alias for `EnsureAsync`.

The store uses `jsonb` payloads and `FOR UPDATE SKIP LOCKED` leases. It does not depend on EF Core.

### Transactional writes (PostgreSQL)

`IOutbox.EnqueueAsync` against the default `PostgreSqlOutboxStore` opens its own connection and commits immediately. That is not atomic with manual SQL or ADO.NET work in another transaction.

When domain state and outbox rows must share one PostgreSQL transaction, bind the store to the caller connection:

```csharp
await using var connection = await dataSource.OpenConnectionAsync(cancellationToken);
await using var transaction = await connection.BeginTransactionAsync(cancellationToken);

var transactionalStore = outboxStore.UseExistingConnection(connection, transaction);

await ExecuteDomainSqlAsync(connection, transaction, cancellationToken);
await transactionalStore.AddAsync(envelope, cancellationToken);

await transaction.CommitAsync(cancellationToken);
```

If the transaction rolls back, neither the domain change nor the outbox row is visible.

## Entity Framework Core (recommended for application DbContext)

When outbox rows must commit with the same Entity Framework Core transaction as domain entities, register EF Core outbox storage with the save-changes interceptor enabled. This is the recommended path for ASP.NET Core and other apps that already use a shared `DbContext`.

```csharp
builder.Services.AddDbContext<OrdersDbContext>(options =>
    options.UseNpgsql(connectionString)
        .AddLiteBusOutboxInterceptor());

builder.Services.AddLiteBus(modules =>
{
    modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmittedIntegrationEvent>(
            "orders.events.order-submitted",
            version: 1);
    });

    modules.AddEfCoreOutboxStorage(ef =>
    {
        ef.UseDbContext<OrdersDbContext>();
        ef.EnableSaveChangesInterceptor();
    });

    modules.AddOutboxInProcessDispatcher();
});
```

Your `OrdersDbContext` implements `IOutboxDbContext` and maps outbox rows with `OutboxEntityFrameworkCoreModelExtensions.GetModelBuilderConfiguration`. At runtime inject `ITransactionalOutbox` inside the same unit of work:

```csharp
await using var transaction = await dbContext.Database.BeginTransactionAsync(cancellationToken);

await domainRepository.SaveOrderAsync(order, cancellationToken);
await transactionalOutbox.EnqueueAsync(new OrderSubmittedIntegrationEvent { OrderId = order.Id }, cancellationToken: cancellationToken);

await dbContext.SaveChangesAsync(cancellationToken);
await transaction.CommitAsync(cancellationToken);
```

`EnableSaveChangesInterceptor()` registers `LiteBusOutboxSaveChangesInterceptor`, which stages envelopes when you call `ITransactionalOutbox.EnqueueAsync` and persists them on the next `SaveChangesAsync`. `AddLiteBusOutboxInterceptor()` attaches that interceptor to the EF Core options pipeline.

For advanced cases where you already hold a context instance, `UseExistingDbContext<TContext>(context)` returns a context-bound `ITransactionalOutboxStore` writer. The default `IOutbox` registration still resolves a scoped store that commits immediately and is intended for tests or non-EF enqueue paths.

See [Entity Framework Core outbox storage](Outbox-EntityFrameworkCore-Storage.md) for mapping details and provider notes.

## Entity Framework Core transactional writes (legacy heading retained for links)

See the section above for the recommended interceptor-based registration. The default `EfCoreOutboxStore` without the interceptor resolves a scoped `DbContext` per call and commits inside `EnqueueAsync`, which is not atomic with manual domain work in the same context.

## Processing Flow

1. Application code stores a message through `IOutbox.EnqueueAsync` in the same transaction as the state change.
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
| `IOutboxStateWriter` | `IOutboxProcessor` | Persist published, failed, or dead-lettered envelopes after in-memory transitions |
| `IOutboxDeadLetterStore` | Application or admin tooling | Requeue dead-lettered messages for manual replay |
| `IOutboxRetentionStore` | Cleanup background services | Delete published messages older than a retention cutoff |
| `IOutboxDiagnosticsStore` | Operators and tooling | Return row counts grouped by `OutboxStatus` |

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
modules.AddOutboxModule(outbox =>
{
    outbox.UseProcessorOptions(new OutboxProcessorOptions { BatchSize = 100 });
    outbox.EnableOutboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
});
```

Processor background services validate that store roles and `IOutboxDispatcher` are registered before the host starts. Inbox and outbox background services are registered separately. See [Hosted services](Hosted-services.md).

## Next

Read [Domain Events and Unit of Work](https://github.com/litenova/LiteBus/wiki/Domain-Events-and-Unit-of-Work) to publish messages alongside an aggregate save, then [Custom Stores and Dispatchers](https://github.com/litenova/LiteBus/wiki/Custom-Stores-and-Dispatchers) to forward messages to a broker.
