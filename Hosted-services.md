# Hosted services

LiteBus separates dependency registration from host execution.

| Layer | Responsibility | Package |
| :--- | :--- | :--- |
| `IStartupTask` | Contract: `RunAsync(CancellationToken)` for one-shot host startup work | `modules.Runtime.Abstractions` |
| `IModuleConfiguration.RegisterStartupTask` | Manifest of startup task types modules want the host to run before background services | `modules.Runtime` |
| `IBackgroundService` | Contract: `ExecuteAsync(CancellationToken)` until canceled | `modules.Runtime.Abstractions` |
| `IModuleConfiguration.RegisterBackgroundService` | Manifest of background service types modules want the host to run | `modules.Runtime` |
| `IDiagnosticCheck` | Framework-neutral probe contract for readiness and operator checks | `modules.Runtime.Abstractions` |
| `IModuleConfiguration.RegisterDiagnosticCheck` | Manifest of diagnostic probe types modules or applications register | `modules.Runtime` |
| `LiteBusHostManifest` | Resolved manifest of startup tasks, background services, and diagnostic probes | `modules.Runtime.Abstractions` |
| `IDependencyRegistry.Register` | Service descriptors only (`DependencyDescriptor`) | `modules.Runtime.Abstractions` |
| Generic host bridge | Runs startup tasks, then maps each background service to `IHostedService` | `modules.Runtime.Extensions.Microsoft.Hosting` or `modules.Runtime.Extensions.Autofac.Hosting` |

Call `services.AddLiteBus(...)` or `containerBuilder.AddLiteBus(...)`. The DI adapter registers services; the hosting extension registers startup tasks and background services as generic host `IHostedService` after all modules build.

## Inbox processor

```csharp
modules.AddInboxModule(inbox =>
{
    inbox.Contracts.Register<MyCommand>("my.command", 1);
    inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
});

modules.AddPostgreSqlInboxStorage(pg => pg.UseDataSource(dataSource));
modules.AddInboxInProcessDispatcher();
```

`EnableInboxProcessor` registers `InboxProcessorBackgroundService`.

## Outbox processor

```csharp
modules.AddOutboxModule(outbox =>
{
    outbox.Contracts.Register<OrderSubmitted>("orders.events.submitted", 1);
    outbox.EnableOutboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
});

modules.AddPostgreSqlOutboxStorage(pg => pg.UseDataSource(dataSource));
modules.AddOutboxInProcessDispatcher();
```

`EnableOutboxProcessor` registers `OutboxProcessorBackgroundService`.

## PostgreSQL schema bootstrap

`AddPostgreSqlInboxStorage` and `AddPostgreSqlOutboxStorage` register `PostgreSqlInboxSchemaInitializer` / `PostgreSqlOutboxSchemaInitializer` as `IStartupTask` when `EnableSchemaInitialization` is enabled on the storage builder (the default).

```csharp
modules.AddPostgreSqlInboxStorage(postgres =>
{
    postgres.UseDataSource(dataSource);
    postgres.EnsureSchemaCreationOnStartup(); // sets EnsureSchemaCreationOnStartup = true
});
```

The generic host runs startup tasks sequentially before processor or ingress loops. When `EnsureSchemaCreationOnStartup` is `true`, the initializer calls `EnsureAsync`. When `ValidateSchemaCreationOnStartup` is `true` (the default), it calls `ValidateAsync`, including validate-only startup when ensure is `false`. Disable schema startup with `postgres.DisableSchemaInitialization()` when you manage DDL externally. See [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md).

## Registration order

Register storage (and dispatchers) before enabling processor loops so dependencies exist when modules build:

```csharp
modules.AddPostgreSqlInboxStorage(/* ... */);
modules.AddInboxInProcessDispatcher();
modules.AddInboxModule(inbox => inbox.EnableInboxProcessor(/* ... */));
```

The same pattern applies to outbox: storage, dispatcher, then `EnableOutboxProcessor`.

Startup tasks (`IStartupTask`, including PostgreSQL schema initializers) run sequentially in registration order before background services such as inbox or outbox processors start. Register storage modules before processor modules so schema work completes first. `IBackgroundService` loops wait on a startup gate until startup tasks finish.

## AMQP inbox ingress

`AddInboxAmqpIngress` registers `AmqpInboxConsumer` by default. Use `ingress.DisableIngressConsumer()` or `ingress.HostOptions.Enabled = false` to register the handler without a consumer loop.

## Manual execution

Resolve `InboxProcessorBackgroundService` (or any `IBackgroundService`) and call `ExecuteAsync` when you do not use the generic host. Resolve schema initializers (or any `IStartupTask`) and call `RunAsync` for manual startup work.

## Diagnostics and observability

LiteBus emits OpenTelemetry metrics from inbox, outbox, and transport modules. Register meters with `AddLiteBusInboxMetrics()`, `AddLiteBusOutboxMetrics()`, and `AddLiteBusTransportMetrics()` from the matching `*.Extensions.OpenTelemetry` packages, then export through your OTLP sink (Azure Monitor, Prometheus, Datadog, and so on). Alert on metric thresholds in your observability backend rather than in LiteBus configuration.

`AddLiteBus` registers `LiteBusHostManifest`, which lists startup tasks, background services, and consumer-owned diagnostic probes.

### Consumer-owned diagnostic probes

Register probes on the inbox or outbox module builder:

```csharp
modules.AddInboxModule(inbox =>
{
    inbox.AddDiagnosticCheck<PostgreSqlInboxSchemaDiagnosticCheck>("litebus.inbox.schema");
});
```

Implement `IDiagnosticCheck` in application code. Use it for storage schema validation, broker connectivity, or any deployment-specific readiness rule. LiteBus does not ship storage-specific probes.

Resolve `LiteBusHostManifest` and run each registered probe when mapping to ASP.NET Core `IHealthCheck`, Kubernetes readiness endpoints, or a custom database snapshot job.

### Operator query APIs

`IInboxManager` and `IOutboxManager` expose `GetStatusCountsAsync`, filtered queries, purge, and dead-letter replay for support tooling and scheduled snapshots.

### ASP.NET Core management endpoints

`LiteBus.Extensions.AspNetCore` maps operator APIs to minimal endpoints:

```csharp
app.MapGroup("/api").AddLiteBusManagementEndpoints(new LiteBusManagementOptions
{
    RoutePrefix = "litebus",
    AuthorizationPolicy = "LiteBusOperator"
});
```

| Endpoint | Backing API |
| --- | --- |
| `GET /litebus/inbox/messages` | `IInboxManager.QueryAsync` |
| `POST /litebus/inbox/messages/requeue-dead-letters` | `IInboxManager.RequeueDeadLettersAsync` |
| `DELETE /litebus/inbox/messages` | `IInboxManager.PurgeAsync` |
| `GET /litebus/inbox/status-counts` | `IInboxManager.GetStatusCountsAsync` |
| Mirror under `/litebus/outbox/*` | `IOutboxManager` |
| `GET /litebus/health` | Manifest `IDiagnosticCheck` probes |

Apply an authorization policy in application code. LiteBus does not ship authentication.

### Scheduled messages

`IInboxScheduler` and `IOutboxScheduler` accept messages with a future `VisibleAfter` timestamp:

```csharp
await inboxScheduler.ScheduleAfterAsync(new ShipOrder(orderId), TimeSpan.FromMinutes(15));
```

Both schedulers are implemented by the core `Inbox` and `Outbox` types and register alongside `IInbox` / `IOutbox`.

### Shared contracts on `ILiteBusBuilder`

The `ILiteBusBuilder` overload of `AddLiteBus` defers shared contract registration across modules. Register storage, dispatch, and processors through nested `AddInboxModule` / `AddOutboxModule` builder calls:

```csharp
services.AddLiteBus(builder =>
{
    builder.Contracts.Register<OrderSubmitted>("orders.events.submitted", 1);
    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.UsePostgreSqlStorage(pg => pg.UseConnectionString(connectionString));
        inbox.EnableInboxProcessor();
    });
    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.UsePostgreSqlStorage(pg => pg.UseConnectionString(connectionString));
        outbox.EnableOutboxProcessor();
    });
});
```

Autofac hosts use the same `ILiteBusBuilder` overload on `ContainerBuilder.AddLiteBus`.

### Common export paths

| Destination | Approach |
| --- | --- |
| Azure Application Insights | `AddLiteBusInboxMetrics()` / `AddLiteBusOutboxMetrics()` plus Azure Monitor OTLP exporter; alert on `litebus.inbox.queue.depth` |
| Prometheus / Grafana | Same meters with a Prometheus exporter |
| Local database history | `BackgroundService` polling `IInboxManager.GetStatusCountsAsync()` |
| Kubernetes readiness | App-owned `IHealthCheck` executing manifest `IDiagnosticCheck` instances |

See [Architecture](Architecture.md) for the stable metric catalog.
