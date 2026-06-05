This guide covers the upgrade from v5.x to v6.0. Version 6 splits durable messaging into orthogonal storage, dispatch, and ingress packages, replaces monolithic state store interfaces, and moves host integration to a manifest model (`IStartupTask`, `IBackgroundService`, `IDiagnosticCheck`).

## Breaking changes overview

| Area | v5 behavior | v6 behavior |
| --- | --- | --- |
| Target frameworks | .NET 8 and .NET 9 | .NET 10 only |
| Inbox writer API | `IInbox.AddAsync` | `IInbox.AcceptAsync` (`AddAsync` removed) |
| Outbox writer API | `IOutbox.AddAsync` | `IOutbox.EnqueueAsync` (`AddAsync` removed) |
| State stores | `IInboxStateStore` / `IOutboxStateStore` | Split into terminal, retention, and diagnostics interfaces |
| Event publish | `IEventPublisher.PublishAsync` | `IEventMediator.PublishAsync` |
| Message registry | Process-wide `MessageRegistryAccessor` with `Clear()` | One `IMessageRegistry` per `AddLiteBus` configuration |
| Contract registration | Per-module only | Shared `ILiteBusBuilder.Contracts` or per-module `Contracts` on builders |
| Storage registration | Top-level `AddPostgreSqlInboxStorage(...)` | Nested `AddInboxModule(inbox => inbox.UsePostgreSqlStorage(...))` |
| Processor hosting | Separate `*.Extensions.Microsoft.Hosting` packages | `EnableInboxProcessor()` / `EnableOutboxProcessor()` on module builders |
| Health checks | `LiteBus.Extensions.Microsoft.HealthChecks` | Removed; use `IDiagnosticCheck` and `LiteBusHostManifest` |
| Package names | `LiteBus.Inbox.PostgreSql`, `LiteBus.PostgreSql` | `LiteBus.Inbox.Storage.PostgreSql`, `LiteBus.Storage.PostgreSql` |

## Step 1: Update package references

Replace v5 package IDs with v6 storage, dispatch, and ingress packages. Install only what you use.

| v5 package | v6 replacement |
| --- | --- |
| `LiteBus.Inbox.PostgreSql` | `LiteBus.Inbox.Storage.PostgreSql` |
| `LiteBus.Outbox.PostgreSql` | `LiteBus.Outbox.Storage.PostgreSql` |
| `LiteBus.PostgreSql` | `LiteBus.Storage.PostgreSql` |
| `LiteBus.Inbox.Extensions.Microsoft.Hosting` | `LiteBus.Runtime.Extensions.Microsoft.Hosting` (via `EnableInboxProcessor`) |
| `LiteBus.Extensions.Microsoft.HealthChecks` | Removed; map `IDiagnosticCheck` in application code |

Reference `LiteBus.Extensions.Microsoft.DependencyInjection` (or individual `*.Extensions.Microsoft.DependencyInjection` packages) for `AddLiteBus`.

## Step 2: Move to nested module registration

v6 uses composite inbox and outbox modules. Register storage, dispatch, and ingress inside the parent builder.

Before (v5 flat registration):

```csharp
services.AddLiteBus(modules =>
{
    modules.AddPostgreSqlInboxStorage(pg => pg.UseDataSource(dataSource));
    modules.AddInboxInProcessDispatcher();
    modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ShipOrderCommand>("orders.commands.ship", 1);
    });
});
```

After (v6 nested registration):

```csharp
services.AddLiteBus(modules =>
{
    modules.AddInboxModule(inbox =>
    {
        inbox.Contracts.Register<ShipOrderCommand>("orders.commands.ship", 1);
        inbox.UsePostgreSqlStorage(pg =>
        {
            pg.UseDataSource(dataSource);
        });
        inbox.UseInProcessDispatcher();
        inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
    });
});
```

The same pattern applies to outbox: `UsePostgreSqlStorage`, `UseEfCoreStorage`, `UseInMemoryStorage`, `UseInProcessDispatcher`, `UseTransport`, and `UseAmqpIngress` are called on `InboxModuleBuilder` / `OutboxModuleBuilder`.

## Step 3: Rename writer APIs

| v5 call | v6 call |
| --- | --- |
| `IInbox.AddAsync(...)` | `IInbox.AcceptAsync(...)` |
| `IOutbox.AddAsync(...)` | `IOutbox.EnqueueAsync(...)` |

For Entity Framework Core transactional outbox, use `ITransactionalOutbox.EnqueueAsync` with `EnableSaveChangesInterceptor()` on the EF storage builder. Default `IOutbox.EnqueueAsync` commits in a separate store transaction unless you use the transactional APIs documented in [Outbox Entity Framework Core Storage](Outbox-EntityFrameworkCore-Storage.md).

## Step 4: Replace state store dependencies

Processors and cleanup services depend on narrow store roles. Storage modules register one singleton instance for all roles.

| Capability | Inbox interface | Outbox interface |
| --- | --- | --- |
| Append work | `IInboxStore` | `IOutboxStore` |
| Lease due rows | `IInboxLeaseStore` | `IOutboxLeaseStore` |
| Persist processor outcomes | `IInboxStateWriter` | `IOutboxStateWriter` |
| Delete aged terminal rows | `IInboxRetentionStore` | `IOutboxRetentionStore` |
| Queue diagnostics | `IInboxDiagnosticsStore` | `IOutboxDiagnosticsStore` |
| Dead-letter replay | `IInboxDeadLetterStore` | `IOutboxDeadLetterStore` |

Replace `IInboxStateStore` / `IOutboxStateStore` constructor parameters with the role your component actually uses.

Retention deletes rows where `COALESCE(completed_at, created_at)` (inbox) or `COALESCE(published_at, created_at)` (outbox) is before the cutoff. Schema version 5 adds terminal timestamp columns; see [Architecture](Architecture.md).

## Step 5: Use `ILiteBusBuilder.Contracts` for shared contracts

When multiple modules share contract registrations, use the overload that exposes `ILiteBusBuilder`:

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
        inbox.UseInProcessDispatcher();
        inbox.EnableInboxProcessor();
    });

    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.UseInMemoryStorage();
        outbox.UseInProcessDispatcher();
        outbox.EnableOutboxProcessor();
    });
});
```

Registrations on `builder.Contracts` are applied to every module that uses `IMessageContractRegistry` after all modules finish building. Per-module `inbox.Contracts.Register<T>(...)` remains valid when contracts are inbox- or outbox-specific.

## Step 6: Replace health checks with `IDiagnosticCheck`

`LiteBus.Extensions.Microsoft.HealthChecks` is removed. LiteBus registers framework-neutral probes through the module manifest instead of ASP.NET Core `IHealthCheck` types.

Register application-owned probes on the inbox or outbox builder:

```csharp
modules.AddInboxModule(inbox =>
{
    inbox.AddDiagnosticCheck<PostgreSqlInboxSchemaDiagnosticCheck>("litebus.inbox.schema");
});
```

Implement `IDiagnosticCheck` in your application assembly:

```csharp
public sealed class PostgreSqlInboxSchemaDiagnosticCheck : IDiagnosticCheck
{
    public string Name => "litebus.inbox.schema";

    public async Task<DiagnosticResult> CheckAsync(CancellationToken cancellationToken = default)
    {
        // Validate schema, broker connectivity, or deployment-specific rules.
        return new DiagnosticResult(DiagnosticStatus.Healthy, "Schema version matches.");
    }
}
```

After `AddLiteBus`, resolve `LiteBusHostManifest` and run each registered probe when mapping to ASP.NET Core health endpoints, Kubernetes readiness, or custom operator jobs. See [Hosted services](Hosted-services.md).

Built-in inbox and outbox modules register queue depth probes automatically. Storage-specific schema validation remains application-owned.

## Step 7: Update event publication

Replace `IEventPublisher` with `IEventMediator`:

```csharp
// v5
await eventPublisher.PublishAsync(new OrderSubmitted(orderId), cancellationToken);

// v6
await eventMediator.PublishAsync(new OrderSubmitted(orderId), cancellationToken);
```

In-process publication is unchanged. Cross-process delivery still flows through `IOutbox.EnqueueAsync` and the outbox processor.

## Step 8: Update tests and isolation

Remove calls to `MessageRegistryAccessor` and `IMessageRegistry.Clear()`. Each `AddLiteBus` configuration owns its registry instance. Use a fresh service provider per test case.

For storage contract tests, reference `LiteBus.Storage.Testing` and inherit `InboxStoreContractTests` or `OutboxStoreContractTests`.

## MediatR vocabulary mapping

LiteBus and MediatR solve different problems, but teams migrating from MediatR often map concepts as follows.

| MediatR | LiteBus | Notes |
| --- | --- | --- |
| `IRequest` / `IRequest<TResponse>` | `ICommand` / `ICommand<TResult>` or `IQuery<TResult>` | Commands mutate state; queries read. LiteBus keeps CQS types separate. |
| `IRequestHandler<TRequest>` | `ICommandHandler<TCommand>` or `IQueryHandler<TQuery, TResult>` | One handler per command or query type. |
| `INotification` | `IEvent` | Domain and integration events. |
| `INotificationHandler<TNotification>` | `IEventHandler<TEvent>` | Multiple handlers per event are supported. |
| `IPipelineBehavior<TRequest, TResponse>` | Pre-handlers and post-handlers on the messaging pipeline | Register through module builders; behaviors wrap the main handler path. |
| `IMediator.Send` | `ICommandMediator.SendAsync` or `IQueryMediator.QueryAsync` | No unified `IMediator`; entry points match message kind. |
| `IMediator.Publish` | `IEventMediator.PublishAsync` | In-process only unless you enqueue to outbox. |
| `[StoreInInbox]` / deferred send | `IInbox.AcceptAsync` | Commands never defer through `SendAsync` in v6. |
| Outbox / transactional publish | `IOutbox.EnqueueAsync` or `ITransactionalOutbox.EnqueueAsync` | Pair with EF Core interceptor for atomic domain + outbox commits. |
| MediatR behaviors for validation | Future `modules.Validation` bridge (not shipped) | Implement pre-handlers today or validate in handlers. |
| `IHealthCheck` in the host | Application `IHealthCheck` calling `IDiagnosticCheck` from `LiteBusHostManifest` | LiteBus does not register ASP.NET Core health checks directly. |

MediatR dispatches in memory only. LiteBus adds durable inbox and outbox stores, lease-based processors, and transport adapters while keeping command, query, and event semantics explicit.

## Pre-batch API snapshot (before v6 module split)

If your codebase predates the composite module pattern, search for these removed or obsolete entry points:

| Legacy pattern | v6 replacement |
| --- | --- |
| `modules.AddPostgreSqlInboxStorage(...)` | `AddInboxModule(inbox => inbox.UsePostgreSqlStorage(...))` |
| `modules.AddEfCoreInboxStorage(...)` | `AddInboxModule(inbox => inbox.UseEfCoreStorage(...))` |
| `modules.AddInMemoryInboxStorage(...)` | `AddInboxModule(inbox => inbox.UseInMemoryStorage(...))` |
| `modules.AddInboxInProcessDispatcher()` inside flat registry | `inbox.UseInProcessDispatcher()` inside `AddInboxModule` |
| `modules.AddInboxAmqpDispatcher(...)` | `inbox.UseTransport(..., new AmqpTransportModule(...))` |
| `modules.AddInboxAmqpIngress(...)` | `inbox.UseAmqpIngress(...)` |
| `modules.AddInboxProcessorHosting(...)` | `inbox.EnableInboxProcessor(...)` |
| `ICommandScheduler.ScheduleAsync` (v5 naming) | `IInbox.AcceptAsync` |
| `IInboxStateStore.MarkCompletedAsync` | `IInboxStateWriter.PersistAsync` with terminal envelope |
| `IEventPublisher` | `IEventMediator` |

## Next steps

- Read [Architecture](Architecture.md) for store roles, retention semantics, and OpenTelemetry metric names.
- Read [Hosted services](Hosted-services.md) for startup tasks, background services, and diagnostic probes.
- See [Migration Guide v5](Migration-Guide-v5.md) if you are upgrading from v4.
