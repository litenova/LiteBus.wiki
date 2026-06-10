# Hosted services

LiteBus separates dependency registration from host execution through a **manifest model**. Modules register startup tasks, background services, and diagnostic probes on `IModuleConfiguration`; the generic host bridge runs them after `AddLiteBus` builds the manifest.

| Layer | Responsibility | Package |
| :--- | :--- | :--- |
| `IStartupTask` | One-shot host startup work (`RunAsync`) | `LiteBus.Runtime.Abstractions` |
| `IModuleConfiguration.RegisterStartupTask` | Manifest entry for startup tasks | `LiteBus.Runtime` |
| `IBackgroundService` | Long-running loop (`ExecuteAsync`) | `LiteBus.Runtime.Abstractions` |
| `IModuleConfiguration.RegisterBackgroundService` | Manifest entry for background services | `LiteBus.Runtime` |
| `IDiagnosticCheck` | Framework-neutral readiness probe | `LiteBus.Runtime.Abstractions` |
| `IModuleConfiguration.RegisterDiagnosticCheck` | Manifest entry for probes | `LiteBus.Runtime` |
| `LiteBusHostManifest` | Resolved manifest after module build | `LiteBus.Runtime.Abstractions` |
| Generic host bridge | Maps manifest entries to `IHostedService` | `LiteBus.Runtime.Extensions.Microsoft.Hosting` |

Call `services.AddLiteBus(builder => ...)` using `ILiteBusBuilder`. Register storage, dispatch, ingress, and processors inside nested `AddInboxModule` / `AddOutboxModule` builders.

## Inbox processor

```csharp
builder.Modules.AddInboxModule(inbox =>
{
    inbox.Contracts.Register<MyCommand>("my.command", 1);
    inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
    inbox.UseCommandInboxDispatcher();
    inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
});
```

`EnableInboxProcessor` registers `InboxProcessorBackgroundService` on the manifest.

## Outbox processor

```csharp
builder.Modules.AddOutboxModule(outbox =>
{
    outbox.Contracts.Register<OrderSubmitted>("orders.events.submitted", 1);
    outbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
    outbox.UseEventOutboxDispatcher();
    outbox.EnableOutboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
});
```

## Registration order inside the builder

Call `Use*Storage` and `Use*Dispatcher` before `Enable*Processor` in the same builder lambda. Storage modules register schema initializers as `IStartupTask` when schema initialization is enabled. Startup tasks run sequentially before background services.

```csharp
inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
inbox.UseCommandInboxDispatcher();
inbox.EnableInboxProcessor();
```

## PostgreSQL schema bootstrap

`UsePostgreSqlStorage` registers `PostgreSqlInboxSchemaInitializer` / `PostgreSqlOutboxSchemaInitializer` as `IStartupTask` when `EnableSchemaInitialization` is enabled (the default).

```csharp
inbox.UsePostgreSqlStorage(postgres =>
{
    postgres.UseDataSource(dataSource);
    postgres.EnsureSchemaCreationOnStartup();
});
```

v6 ships **schema version 1** only. There is no multi-version upgrade loop. Production deployments should use migration-owned DDL and call `ValidateAsync` in deploy checks. Development may use `EnsureSchemaCreationOnStartup()`. See [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md).

Disable host schema work with `postgres.DisableSchemaInitialization()` when DDL is fully migration-owned.

## AMQP inbox ingress

`UseAmqpIngress` registers `AmqpInboxConsumer` by default. Use `ingress.DisableIngressConsumer()` or `ingress.HostOptions.Enabled = false` to register the handler without a consumer loop. Register a transport module before ingress; ingress does not bootstrap transport.

## Manual execution

Resolve `InboxProcessorBackgroundService` (or any manifest `IBackgroundService`) and call `ExecuteAsync` when you do not use the generic host. Resolve schema initializers (or any `IStartupTask`) and call `RunAsync` for manual startup work.

## Diagnostics and observability

LiteBus emits OpenTelemetry metrics from inbox, outbox, and transport LiteBus. Register meters with `AddLiteBusInboxMetrics()`, `AddLiteBusOutboxMetrics()`, and `AddLiteBusTransportMetrics()` from the matching `LiteBus.*.Extensions.OpenTelemetry` packages. The aggregate OpenTelemetry meta-package is removed in v6.

`AddLiteBus` registers `LiteBusHostManifest`, which lists startup tasks, background services, and diagnostic probe descriptors.

### Consumer-owned diagnostic probes

```csharp
inbox.AddDiagnosticCheck<PostgreSqlInboxSchemaDiagnosticCheck>("litebus.inbox.schema");
```

Implement `IDiagnosticCheck` in application code for schema validation, broker connectivity, or deployment-specific readiness rules.

### Health endpoint behavior

`LiteBus.Extensions.AspNetCore` maps `GET /litebus/health` to manifest probes. `LiteBusManagementOptions.FailHealthWhenNoProbes` defaults to **`true`**: when the manifest has zero probes, the endpoint returns degraded/unhealthy. Local samples set `false` so demos work without registering probes. Production templates should keep the default `true` and register at least one probe.

```csharp
builder.Services.AddLiteBusManagement(options => options.FailHealthWhenNoProbes = false);
builder.Services.AddHealthChecks().AddLiteBus();
app.AddLiteBusManagementEndpoints();
```

Probe `DiagnosticResult.Data` is included in the JSON health response.

### Operator query APIs

`IInboxManager` and `IOutboxManager` expose `GetStatusCountsAsync`, filtered queries, selective requeue, purge (with confirmation guards), and dead-letter replay.

### ASP.NET Core management endpoints

Management routes (`/litebus/inbox/*`, `/litebus/outbox/*`, `/litebus/health`) require authentication by default. Anonymous access is denied unless you set `AllowAnonymousManagement = true` (samples use this in Development only).

```csharp
builder.Services.AddAuthentication().AddJwtBearer(/* ... */);
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("LiteBusOperator", policy => policy.RequireRole("operator"));
});
builder.Services.AddLiteBusManagement(options =>
{
    options.AuthorizationPolicy = "LiteBusOperator";
});

app.UseAuthentication();
app.UseAuthorization();
app.AddLiteBusManagementEndpoints();
```

Apply rate limits and audit logging in application code. LiteBus does not ship authentication.

### Scheduled messages

`IInboxScheduler` and `IOutboxScheduler` accept messages with a future `VisibleAfter` timestamp:

```csharp
await inboxScheduler.ScheduleAfterAsync(new ShipOrder(orderId), TimeSpan.FromMinutes(15));
```

Both schedulers are implemented by the core `Inbox` and `Outbox` types and register alongside `IInbox` / `IOutbox`.

### Shared contracts on `ILiteBusBuilder`

```csharp
services.AddLiteBus(builder =>
{
    builder.Contracts.Register<OrderSubmitted>("orders.events.submitted", 1);

    builder.Modules.AddInboxModule(inbox =>
    {
        inbox.UsePostgreSqlStorage(pg => pg.UseConnectionString(connectionString));
        inbox.UseCommandInboxDispatcher();
        inbox.EnableInboxProcessor();
    });

    builder.Modules.AddOutboxModule(outbox =>
    {
        outbox.UsePostgreSqlStorage(pg => pg.UseConnectionString(connectionString));
        outbox.UseEventOutboxDispatcher();
        outbox.EnableOutboxProcessor();
    });
});
```

Autofac hosts use the same `ILiteBusBuilder` overload on `ContainerBuilder.AddLiteBus`.

### OpenTelemetry operations examples

| Signal | Suggested alert |
| --- | --- |
| `litebus.inbox.queue.depth` (tag `litebus.inbox.status=Pending`) | Pending depth above SLO for 5 minutes |
| `litebus.inbox.processor.loop_errors` | Any sustained increase |
| `litebus.transport.circuit_breaker.open` | Value `1` for more than one minute |
| Lease-lost / persist-rejected counters | Spike after deploy or DB failover |

Export through your OTLP sink (Prometheus, Azure Monitor, Datadog). Instrument names on public telemetry types are stable contract; do not rename without a major release.

See [Architecture](Architecture.md) for the full metric catalog.
