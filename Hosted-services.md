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

`AddPostgreSqlInboxStorage` and `AddPostgreSqlOutboxStorage` register `PostgreSqlInboxSchemaInitializer` / `PostgreSqlOutboxSchemaInitializer` by default when `EnsureSchemaCreationOnStartup` is enabled on store options.

Disable with `postgres.DisableSchemaInitialization()` on the storage builder.

## AMQP inbox ingress

`AddInboxAmqpIngress` registers `AmqpInboxConsumer` by default. Use `ingress.DisableIngressConsumer()` or `ingress.HostOptions.Enabled = false` to register the handler without a consumer loop.

## Manual execution

Resolve `InboxProcessorBackgroundService` (or any `IBackgroundService`) and call `ExecuteAsync` when you do not use the generic host.

## Observability

Processor health checks were removed. Add logging or metrics in your own code or wrap `IBackgroundService` implementations at the application boundary.
