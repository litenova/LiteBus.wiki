# Hosted services

LiteBus separates dependency registration from host execution.

| Layer | Responsibility | Package |
| :--- | :--- | :--- |
| `IBackgroundService` | Contract: `ExecuteAsync(CancellationToken)` until canceled | `LiteBus.Runtime.Abstractions` |
| `IModuleConfiguration.RegisterBackgroundService` | Manifest of background service types modules want the host to run | `LiteBus.Runtime` |
| `IDependencyRegistry.Register` | Service descriptors only (`DependencyDescriptor`) | `LiteBus.Runtime.Abstractions` |
| Generic host bridge | Maps each background service to `IHostedService` | `LiteBus.Runtime.Extensions.Microsoft.Hosting` or `LiteBus.Runtime.Extensions.Autofac.Hosting` |

Call `services.AddLiteBus(...)` or `containerBuilder.AddLiteBus(...)`. The DI adapter registers services; the hosting extension registers background services as generic host `IHostedService` after all modules build.

## Inbox processor

```csharp
liteBus.AddInboxModule(inbox =>
{
    inbox.Contracts.Register<MyCommand>("my.command", 1);
    inbox.EnableInboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
});

liteBus.AddPostgreSqlInboxStorage(pg => pg.UseDataSource(dataSource));
liteBus.AddInboxInProcessDispatcher();
```

`EnableInboxProcessor` registers `InboxProcessorBackgroundService`.

## Outbox processor

```csharp
liteBus.AddOutboxModule(outbox =>
{
    outbox.Contracts.Register<OrderSubmitted>("orders.events.submitted", 1);
    outbox.EnableOutboxProcessor(host => host.PollInterval = TimeSpan.FromSeconds(1));
});

liteBus.AddPostgreSqlOutboxStorage(pg => pg.UseDataSource(dataSource));
liteBus.AddOutboxInProcessDispatcher();
```

`EnableOutboxProcessor` registers `OutboxProcessorBackgroundService`.

## PostgreSQL schema bootstrap

`AddPostgreSqlInboxStorage` and `AddPostgreSqlOutboxStorage` register `PostgreSqlInboxSchemaInitializer` / `PostgreSqlOutboxSchemaInitializer` as `IBackgroundServiceStartupInitializer` when `EnableSchemaInitialization` is enabled on the storage builder (the default).

```csharp
liteBus.AddPostgreSqlInboxStorage(postgres =>
{
    postgres.UseDataSource(dataSource);
    postgres.EnsureSchemaCreationOnStartup(); // sets EnsureSchemaCreationOnStartup = true
});
```

The generic host runs startup initializers sequentially before processor or ingress loops. When `EnsureSchemaCreationOnStartup` is `true`, the initializer calls `EnsureAsync`. When `ValidateSchemaCreationOnStartup` is `true` (the default), it calls `ValidateAsync`, including validate-only startup when ensure is `false`. Disable the background service with `postgres.DisableSchemaInitialization()` when you manage DDL externally. See [PostgreSQL Schema Management](PostgreSQL-Schema-Management.md).

## Registration order

Register storage (and dispatchers) before enabling processor loops so dependencies exist when modules build:

```csharp
liteBus.AddPostgreSqlInboxStorage(/* ... */);
liteBus.AddInboxInProcessDispatcher();
liteBus.AddInboxModule(inbox => inbox.EnableInboxProcessor(/* ... */));
```

The same pattern applies to outbox: storage, dispatcher, then `EnableOutboxProcessor`.

Startup initializers (`IBackgroundServiceStartupInitializer`, including PostgreSQL schema initializers) run sequentially in registration order before continuous background services such as inbox or outbox processors start. Register storage modules before processor modules so schema work completes first. Other `IBackgroundService` loops wait on a startup gate until initializers finish.

## AMQP inbox ingress

`AddInboxAmqpIngress` registers `AmqpInboxConsumer` by default. Use `ingress.DisableIngressConsumer()` or `ingress.HostOptions.Enabled = false` to register the handler without a consumer loop.

## Manual execution

Resolve `InboxProcessorBackgroundService` (or any `IBackgroundService`) and call `ExecuteAsync` when you do not use the generic host.

## Observability

Processor health checks were removed. Add logging or metrics in your own code or wrap `IBackgroundService` implementations at the application boundary.
