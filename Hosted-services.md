# Hosted services

LiteBus separates dependency registration from host execution.

| Layer | Responsibility | Package |
| :--- | :--- | :--- |
| `IStartupTask` | Contract: `RunAsync(CancellationToken)` for one-shot host startup work | `modules.Runtime.Abstractions` |
| `IModuleConfiguration.RegisterStartupTask` | Manifest of startup task types modules want the host to run before background services | `modules.Runtime` |
| `IBackgroundService` | Contract: `ExecuteAsync(CancellationToken)` until canceled | `modules.Runtime.Abstractions` |
| `IModuleConfiguration.RegisterBackgroundService` | Manifest of background service types modules want the host to run | `modules.Runtime` |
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

## Observability

Processor health checks were removed. Add logging or metrics in your own code or wrap `IBackgroundService` implementations at the application boundary.
