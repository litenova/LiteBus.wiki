LiteBus v6 splits packages by concern: runtime, messaging, semantic modules, durable orchestration, storage adapters, dispatch adapters, ingress adapters, and shared transport helpers. Applications reference only the packages they compose.

## Layer assignment

| Layer | Number | Packages |
|---|---|---|
| Platform contracts | 0 | `Runtime.Abstractions`, `Transport.Abstractions` |
| Domain abstractions | 1 | `Messaging.Abstractions`, `Commands.Abstractions`, `Events.Abstractions`, `Queries.Abstractions`, `Inbox.Abstractions`, `Outbox.Abstractions`, `Saga.Abstractions` |
| Core implementations | 2 | `Runtime`, `Messaging`, `Commands`, `Events`, `Queries`, `Inbox`, `Outbox`, `Saga`, `Transport`, `Transport.Amqp`, `Transport.AzureServiceBus`, `Transport.Aws`, `Transport.InMemory`, `Transport.Kafka` |
| Shared storage infrastructure | 3 | `Storage.PostgreSql`, `Storage.EntityFrameworkCore` |
| Integration adapters | 4 | `Inbox.Storage.*`, `Inbox.Dispatch.*`, `Inbox.Ingress.*`, `Outbox.Storage.*`, `Outbox.Dispatch.*`, `Saga.Storage.*` |
| Hosting / composition | 5 | `Runtime.Extensions.Microsoft.DI`, `Runtime.Extensions.Autofac`, `Runtime.Extensions.*.Hosting`, `*.Extensions.Microsoft.DependencyInjection`, `*.Extensions.Autofac`, `Inbox.Extensions.OpenTelemetry`, `Outbox.Extensions.OpenTelemetry`, `Transport.Extensions.OpenTelemetry`, `Extensions.AspNetCore` |

Only the `LiteBus` aggregate meta-package bundles core modules. Storage, dispatch, ingress, transport brokers, and OpenTelemetry packages remain opt-in.

## Layer Map

```text
Runtime.Abstractions
  -> Runtime
    -> Runtime.Extensions.Microsoft.DependencyInjection
    -> Runtime.Extensions.Autofac

Messaging.Abstractions
  -> Messaging
    -> Messaging.Extensions.Microsoft.DependencyInjection
    -> Messaging.Extensions.Autofac

Commands.Abstractions -> Commands
Queries.Abstractions  -> Queries
Events.Abstractions   -> Events

Inbox.Abstractions -> Inbox

Storage.PostgreSql (shared PG helpers)
  -> Inbox.Storage.PostgreSql
  -> Outbox.Storage.PostgreSql

Transport.Abstractions -> Transport (circuit breaker, header parsing)
  -> Transport.Amqp / Transport.AzureServiceBus / Transport.Aws / Transport.InMemory / Transport.Kafka

Inbox.Dispatch.InProcess / Inbox.Dispatch.Transport
Outbox.Dispatch.InProcess / Outbox.Dispatch.Transport
Inbox.Ingress.Transport / Inbox.Ingress.Amqp -> modules.Transport.Amqp

Inbox.Storage.EntityFrameworkCore / Outbox.Storage.EntityFrameworkCore
Inbox.Storage.InMemory / Outbox.Storage.InMemory

Runtime.Extensions.Microsoft.Hosting / Runtime.Extensions.Autofac.Hosting

modules.Analyzers (Roslyn, no runtime dependency)
```

Semantic modules and durable core packages depend on Messaging and Runtime.Abstractions. Storage packages depend on abstractions and their store SDK. Dispatch packages depend on abstractions and their execution target. Ingress packages depend on inbox abstractions, inbox core, and AMQP shared helpers.

## v6 Package Table

| Package | Role | Depends on | External |
| --- | --- | --- | --- |
| `modules.Runtime.Abstractions` | DI-neutral module registration | none | none |
| `modules.Runtime` | Module registry and dependency descriptors | `Runtime.Abstractions` | none |
| `modules.Runtime.Extensions.Microsoft.DependencyInjection` | Microsoft DI adapter | `Runtime` | `Microsoft.Extensions.DependencyInjection.Abstractions` |
| `modules.Runtime.Extensions.Autofac` | Autofac adapter | `Runtime` | `Autofac` |
| `modules.Messaging.Abstractions` | Handler contracts, mediation, execution context | `Runtime.Abstractions` | none |
| `modules.Messaging` | Registry, mediators, serializer, contract registry | `Messaging.Abstractions`, `Runtime.Abstractions` | BCL `System.Text.Json` |
| `modules.Commands.Abstractions` | Command contracts and handlers | `Messaging.Abstractions` | none |
| `modules.Commands` | Command mediator and module | `Commands.Abstractions`, `Messaging`, `Runtime.Abstractions` | none |
| `modules.Queries.Abstractions` | Query and stream query contracts | `Messaging.Abstractions` | none |
| `modules.Queries` | Query mediator and module | `Queries.Abstractions`, `Messaging`, `Runtime.Abstractions` | none |
| `modules.Events.Abstractions` | Event contracts and handlers | `Messaging.Abstractions` | none |
| `modules.Events` | Event mediator and module | `Events.Abstractions`, `Messaging`, `Runtime.Abstractions` | none |
| `modules.Inbox.Abstractions` | Inbox contracts, envelopes, store roles, dispatcher contract | `Messaging.Abstractions` | none |
| `modules.Inbox` | `InboxWriter`, `InboxProcessor`, module, processor options | `Inbox.Abstractions`, `Messaging`, `Runtime.Abstractions` | none |
| `modules.Inbox.Storage.PostgreSql` | Npgsql inbox store (all three store roles), optional `PostgreSqlInboxSchemaInitializer` | `Inbox.Abstractions`, `Storage.PostgreSql` | `Npgsql` |
| `modules.Inbox.Storage.EntityFrameworkCore` | EF Core inbox store | `Inbox.Abstractions` | EF Core |
| `modules.Inbox.Storage.InMemory` | Thread-safe in-memory inbox store | `Inbox.Abstractions` | none |
| `modules.Inbox.Dispatch.InProcess` | Default `IInboxDispatcher` via `ICommandMediator` | `Inbox.Abstractions`, `Commands.Abstractions`, `Messaging` | none |
| `modules.Inbox.Dispatch.Transport` | Publish leased inbox envelopes through `IMessageTransport` | `Inbox.Abstractions`, `Messaging`, `Transport.Abstractions` | none |
| `modules.Inbox.Ingress.Amqp` | Consume AMQP messages into `IInbox` | `Inbox.Abstractions`, `Inbox`, `Messaging`, `modules.Transport.Amqp` | via `modules.Transport.Amqp` |
| `modules.Outbox.Abstractions` | Outbox contracts, envelopes, store roles, dispatcher contract | `Messaging.Abstractions` | none |
| `modules.Outbox` | `OutboxWriter`, `OutboxProcessor`, module | `Outbox.Abstractions`, `Messaging`, `Runtime.Abstractions` | none |
| `modules.Outbox.Storage.PostgreSql` | Npgsql outbox store, optional `PostgreSqlOutboxSchemaInitializer` | `Outbox.Abstractions`, `Storage.PostgreSql` | `Npgsql` |
| `modules.Outbox.Storage.EntityFrameworkCore` | EF Core outbox store | `Outbox.Abstractions` | EF Core |
| `modules.Outbox.Storage.InMemory` | Thread-safe in-memory outbox store | `Outbox.Abstractions` | none |
| `modules.Outbox.Dispatch.InProcess` | Default `IOutboxDispatcher` via `IEventPublisher` | `Outbox.Abstractions`, `Events.Abstractions`, `Messaging` | none |
| `modules.Outbox.Dispatch.Transport` | Publish outbox envelopes through `IMessageTransport` | `Outbox.Abstractions`, `Messaging`, `Transport.Abstractions` | none |
| `modules.Transport.Abstractions` | `IMessageTransport`, `IMessageConsumer`, transport headers | none | none |
| `modules.Transport` | Circuit breaker metrics and header value parsing | `Transport.Abstractions` | none |
| `modules.Transport.Amqp` | RabbitMQ adapter | `Transport.Abstractions`, `Transport` | `RabbitMQ.Client` |
| `modules.Inbox.Extensions.OpenTelemetry` | Register inbox traces and metrics | `Inbox` | `OpenTelemetry` |
| `modules.Outbox.Extensions.OpenTelemetry` | Register outbox traces and metrics | `Outbox` | `OpenTelemetry` |
| `modules.Transport.Extensions.OpenTelemetry` | Register transport circuit breaker metrics | `Transport` | `OpenTelemetry` |
| `modules.Storage.PostgreSql` | Shared PG quoting, schema version, advisory locks | none | `Npgsql` |
| `modules.Analyzers` | Roslyn analyzers for handler and contract rules | Roslyn only | `Microsoft.CodeAnalysis.CSharp` |
| `modules.*.Extensions.Microsoft.DependencyInjection` | Module registration for Microsoft DI | Module package, Microsoft DI runtime adapter | Microsoft DI |
| `modules.Runtime.Extensions.Microsoft.Hosting` | Maps `IBackgroundService` to generic host `IHostedService` | `Runtime.Abstractions`, Microsoft hosting | none |
| `modules.Runtime.Extensions.Autofac.Hosting` | Maps `IBackgroundService` to generic host `IHostedService` | `Runtime.Abstractions`, Autofac hosting | none |
| `modules.*.Extensions.Autofac` | Module registration for Autofac | Module package, Autofac runtime adapter | Autofac |
| `LiteBus` | Aggregate meta-package (core modules; storage/dispatch remain opt-in) | Commands, Queries, Events, Messaging, Inbox, Outbox, abstractions | none |

## Dependency Rules

| From | May depend on | Must NOT depend on |
| --- | --- | --- |
| `*.Abstractions` | `Messaging.Abstractions` | Commands, Events, Npgsql, EF, RabbitMQ, hosting |
| `Inbox` / `Outbox` core | Abstractions, Messaging, Runtime.Abstractions | Commands, Events, Npgsql, EF, RabbitMQ, any Dispatch/Ingress |
| `*.Storage.*` | Abstractions, store SDK, `Storage.PostgreSql` when PG | Dispatch, Ingress, Commands, Events |
| `*.Dispatch.*` | Abstractions, Messaging, `Transport.Abstractions` | Storage, Ingress, broker SDKs |
| `*.Ingress.*` | Abstractions, Inbox core, `Transport.Abstractions` (and `Transport` for ingress mapping) | Storage, Dispatch |
| `modules.Transport` | `Transport.Abstractions` | Inbox, Outbox, broker SDKs |
| `modules.Transport.Amqp` | `Transport.Abstractions`, `Transport` | Inbox, Outbox abstractions |
| `*.Extensions.OpenTelemetry` | Matching core package (`Inbox`, `Outbox`, or `Transport`) | Storage, dispatch, ingress |
| `modules.Analyzers` | Roslyn | runtime libraries |

Additional rules:

- Query packages do not depend on inbox or outbox packages.
- Core inbox and outbox modules register writers and processors only. They do not register dispatchers.
- Processor background services validate that exactly one dispatcher is registered.
- Stable contracts use names and versions, not assembly-qualified CLR names.
- Closed generic messages are supported when each closed type is registered. Open generic contracts are rejected.

## Registration Reference

### Core mediators

```csharp
builder.Services.AddLiteBus(modules =>
{
    modules.AddCommandModule(c => c.RegisterFromAssembly(typeof(Program).Assembly));
    modules.AddQueryModule(q => q.RegisterFromAssembly(typeof(Program).Assembly));
    modules.AddEventModule(e => e.RegisterFromAssembly(typeof(Program).Assembly));
});
```

### Inbox composition

```csharp
modules.AddInboxModule(inbox =>
{
    inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
    inbox.UseProcessorOptions(new InboxProcessorOptions { BatchSize = 50 });
    inbox.EnableInboxProcessor();
    inbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
    inbox.UseInProcessDispatcher();
});
```

### Outbox composition

```csharp
modules.AddOutboxModule(outbox =>
{
    outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
    outbox.EnableOutboxProcessor();
    outbox.UsePostgreSqlStorage(pg => pg.UseDataSource(dataSource));
    outbox.UseInProcessDispatcher(); // or outbox.UseTransport(..., new AmqpTransportModule(...))
});
```

### Storage alternatives

```csharp
modules.AddInMemoryInboxStorage();
modules.AddEfCoreInboxStorage(options => options.UseDbContext<AppDbContext>());

modules.AddInMemoryOutboxStorage();
modules.AddEfCoreOutboxStorage(options => options.UseDbContext<AppDbContext>());
```

### Transport dispatch and ingress

```csharp
modules.AddOutboxModule(outbox =>
{
    outbox.UseTransport(
        options => options.DefaultDestination = "orders.events",
        new AmqpTransportModule(new AmqpConnectionOptions
        {
            Uri = new Uri(configuration.GetConnectionString("Amqp")!)
        }));
});

modules.AddInboxModule(inbox =>
{
    inbox.UseAmqpIngress(ingress => ingress.Queue = "commands.inbox");
    // AmqpInboxConsumer is registered by default; use ingress.DisableIngressConsumer() for handler-only registration
});
```

RabbitMQ and LavinMQ alias ingress extensions (`AddInboxRabbitMqIngress`, `AddInboxLavinMqIngress`, and others) call the same AMQP implementations because both brokers speak AMQP 0.9.1.

## Test Dependencies

Test-only packages live under `tests/Directory.Packages.props`.

| Package | Used for |
| --- | --- |
| `xunit`, `xunit.runner.visualstudio` | Unit and integration test execution |
| `AwesomeAssertions` | Test assertions |
| `Microsoft.NET.Test.Sdk` | .NET test host |
| `coverlet.collector`, `coverlet.msbuild` | Coverage collection |
| `Testcontainers.PostgreSql` | PostgreSQL storage integration tests |
| `Testcontainers.RabbitMq` | AMQP dispatch and ingress integration tests |
| `Npgsql` | PostgreSQL integration tests |

PostgreSQL and AMQP integration tests require Docker. CI skips them gracefully when Docker is unavailable.

## Next

See [Architecture](Architecture) for Storage / Dispatch / Ingress flow diagrams, or [Migration Guide v6](Migration-Guide-v6) for v5 to v6 renames.
