# Migration Guide v6

LiteBus v6 is a **greenfield** release for durable messaging. Treat adoption as a fresh integration: new package IDs, nested module builders, schema version **1** DDL, and no backward-compatible shims for removed entry points.

If you are starting a new service on v6, read [Getting Started](Getting-Started.md), [Inbox](Inbox.md), and [Outbox](Outbox.md) instead of mapping every v5 symbol.

Locked design choices are recorded in [Architecture decisions](Architecture-Decisions.md) and the feature guides linked from the [v6 feature index](v6-Feature-Index.md).

## What changed at a glance

| Area | v6 behavior |
| --- | --- |
| Target frameworks | .NET 10 |
| Inbox writer | `IInbox.AcceptAsync` |
| Outbox writer | `IOutbox.EnqueueAsync` |
| Non-EF transactional writers | `ITransactionalInbox` / `ITransactionalOutbox` + `IPostgreSqlTransactionProvider` (see [Transactional messaging writes](Transactional-Messaging-Writes.md)) |
| Event publish | `IEventMediator.PublishAsync` |
| Processors | `PipelinedInboxProcessor` / `PipelinedOutboxProcessor` only |
| Storage registration | Nested `inbox.UsePostgreSqlStorage(...)` inside `AddInboxModule` |
| In-process dispatch | `UseCommandInboxDispatcher()` / `UseEventOutboxDispatcher()` |
| Processor hosting | `EnableInboxProcessor()` / `EnableOutboxProcessor()` on module builders |
| Health | `AddHealthChecks().AddLiteBus()` plus `IDiagnosticCheck` probes on manifest |
| OpenTelemetry | Per-axis packages (`AddLiteBusInboxMetrics`, etc.); aggregate OTel package removed |
| PostgreSQL schema | Version **1** create + validate only; **drop and recreate** legacy tables |

## Greenfield database policy

v6 does not upgrade LiteBus v5 inbox/outbox/saga tables in place. Schema helpers expose `EnsureAsync` and `ValidateAsync` for version **1** shape only.

1. Export data you must keep using application tools.
2. Drop legacy `litebus_*` inbox/outbox tables (and old metadata rows).
3. Apply v1 `create.sql` through migrations or `EnsureAsync` in non-production environments.
4. Register `IDiagnosticCheck` schema probes before production cutover.

See [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md).

## Step 1: Update package references

Install only the packages you compose. Replace monolithic v5 storage packages with v6 storage, dispatch, and ingress packages.

| Concern | v6 package examples |
| --- | --- |
| DI entry | `LiteBus.Extensions.Microsoft.DependencyInjection` |
| Inbox storage | `LiteBus.Inbox.Storage.PostgreSql`, `*.InMemory`, `*.EntityFrameworkCore` |
| Outbox storage | `LiteBus.Outbox.Storage.PostgreSql`, `*.InMemory`, `*.EntityFrameworkCore` |
| In-process dispatch | `LiteBus.Inbox.Dispatch.InProcess`, `LiteBus.Outbox.Dispatch.InProcess` |
| Broker dispatch/ingress | `LiteBus.Inbox.Dispatch.*`, `LiteBus.Outbox.Dispatch.*`, `LiteBus.Inbox.Ingress.*` (Amqp, AzureServiceBus, Aws, Kafka, InMemory) |
| Hosting bridge | `LiteBus.Runtime.Extensions.Microsoft.Hosting` (pulled by DI extension) |
| Management / health | `LiteBus.Extensions.AspNetCore`, `LiteBus.Extensions.Diagnostics.HealthChecks` |
| OpenTelemetry | `LiteBus.Inbox.Extensions.OpenTelemetry`, `LiteBus.Outbox.Extensions.OpenTelemetry`, `LiteBus.Transport.Extensions.OpenTelemetry` |

## Step 2: Nested module registration

Register storage, dispatch, ingress, and processors inside the parent builder:

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ShipOrderCommand>("orders.commands.ship", 1);
        inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });

    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.Contracts.Register<OrderSubmitted>("orders.events.order-submitted", 1);
        outbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
        outbox.UseEventOutboxDispatcher();
        outbox.EnableOutboxProcessor();
    });
});
```

Top-level `IModuleRegistry` storage and dispatcher shortcuts are removed.

## Step 3: Writer and mediator APIs

v6 writers take `InboxAcceptItem` / `OutboxEnqueueItem` with per-message metadata (`InboxAcceptMetadata`, `OutboxEnqueueMetadata`). Durable annotations (idempotency, visibility, trace, tenant, publication target) live on metadata, not parallel option bags. `IInboxScheduler`, `IOutboxScheduler`, `InboxOptions`, and `OutboxOptions` are removed.

```csharp
await inbox.AcceptAsync(
    InboxAcceptItems.From(command, new InboxAcceptMetadata
    {
        Idempotency = new Idempotency.Keyed($"payment:{paymentId}"),
    }),
    cancellationToken);

await outbox.EnqueueAsync(
    OutboxEnqueueItems.WithTopic(integrationEvent, "orders.events"),
    cancellationToken);
```

| Call site | v6 API |
| --- | --- |
| Store command for later execution | `IInbox.AcceptAsync(InboxAcceptItem)` |
| Store event for later publication | `IOutbox.EnqueueAsync(OutboxEnqueueItem)` |
| Deferred visibility | `InboxAcceptMetadata.Visibility` / `OutboxEnqueueMetadata.Visibility` |
| EF atomic enqueue | `ITransactionalOutbox<TContext>.EnqueueAsync` with interceptor enabled |
| In-process command | `ICommandMediator.SendAsync` |
| In-process event | `IEventMediator.PublishAsync` |

## Step 4: Store role interfaces

Processors and cleanup depend on narrow store roles. Replace monolithic state store dependencies with the role your component uses (`IInboxLeaseStore`, `IInboxStateWriter`, `IOutboxRetentionStore`, and so on). See [Architecture](Architecture.md).

Retention uses `COALESCE(completed_at, created_at)` for inbox and `COALESCE(published_at, created_at)` for outbox against v1 columns.

## Step 5: Shared contracts

```csharp
services.AddLiteBus(builder =>
{
    builder.Contracts.Register<OrderSubmitted>("orders.events.order-submitted", 1);
    builder.Contracts.Register<ShipOrderCommand>("orders.commands.ship", 1);

    builder.Modules.AddMessageModule(messaging => messaging.RegisterFromAssembly(assembly));
    builder.Modules.AddCommandModule(commands => commands.RegisterFromAssembly(assembly));

    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.UseInMemoryStorage();
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor();
    });

    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.UseInMemoryStorage();
        outbox.UseEventOutboxDispatcher();
        outbox.EnableOutboxProcessor();
    });
});
```

Explicit `Contracts.Register` is recommended for durable types. Runtime `[MessageContract]` resolution still works in `GetContract`; analyzers warn when durable types lack explicit registration.

## Step 6: Health and diagnostics

```csharp
inbox.AddDiagnosticCheck<PostgreSqlInboxSchemaDiagnosticCheck>("litebus.inbox.schema");

builder.Services.AddLiteBusManagement(); // FailHealthWhenNoProbes defaults to true
builder.Services.AddHealthChecks().AddLiteBus();
app.UseAuthentication();
app.UseAuthorization();
app.AddLiteBusManagementEndpoints();
```

Samples set `FailHealthWhenNoProbes = false` for local demos without probes. **Breaking change:** management endpoints now require authentication by default. Register ASP.NET Core authentication and set `AuthorizationPolicy`, or set `AllowAnonymousManagement = true` only for local development.

## Step 7: Processor and transactional semantics

Document these behaviors in your runbooks (full detail in [Inbox](Inbox.md) and [Architecture](Architecture.md)):

- **At-least-once** delivery; idempotent handlers required.
- **`HonorShutdownTokenOnPersist`** default `false` on processor options.
- **EF transactional duplicates** abort the entire unit of work on conflict.
- **Encryption key rotation** for `IPayloadEncryptor` is application-owned.
- **Saga** hooks use `IProcessorEnvelopeHook` via `inbox.EnableSaga()`.

## Step 8: Tests

Each `AddLiteBus` configuration owns one `IMessageRegistry`. Do not use process-wide static accessors or `Clear()`. Use a fresh service provider per test. Reference `LiteBus.Storage.Testing` contract bases where applicable.

## MediatR vocabulary mapping

| MediatR | LiteBus v6 |
| --- | --- |
| `IRequest` / `IRequest<TResponse>` | `ICommand` / `ICommand<TResult>` or `IQuery<TResult>` |
| `INotification` | `IEvent` |
| `IMediator.Send` | `ICommandMediator.SendAsync` or `IQueryMediator.QueryAsync` |
| `IMediator.Publish` | `IEventMediator.PublishAsync` |
| Deferred command | `IInbox.AcceptAsync` |
| Transactional integration event (EF) | `ITransactionalOutbox<TContext>.EnqueueAsync` before `SaveChangesAsync` |
| Transactional integration event (PostgreSQL) | `ITransactionalOutbox.EnqueueAsync` with ambient provider or manual bind — [Transactional messaging writes](Transactional-Messaging-Writes.md) |

## Capabilities not shipped in v6

See [Roadmap](Roadmap.md) for deferred items: built-in idempotency middleware, per-contract retry classifiers, SQS FIFO integration, multi-bus instances, schema drift CLI, and others.

## Next steps

- [Architecture](Architecture.md) for delivery semantics, telemetry stability, and composition model
- [Hosted services](Hosted-services.md) for manifest and management endpoints
- [Dependency Graph](Dependency-Graph.md) for `Use*` extension to package mapping
- [Migration Guide v5](Migration-Guide-v5.md) only if you still maintain a v4-era codebase stepping through historical releases
