LiteBus v6 splits packages by concern: runtime, messaging, semantic modules, durable orchestration, storage adapters, dispatch adapters, ingress adapters, and shared transport helpers. Applications reference only the packages they compose.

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

Inbox.Abstractions -> Inbox -> Inbox.Extensions.Microsoft.Hosting
Outbox.Abstractions -> Outbox -> Outbox.Extensions.Microsoft.Hosting

Storage.PostgreSql (shared PG helpers)
  -> Inbox.Storage.PostgreSql
  -> Outbox.Storage.PostgreSql

Inbox.Dispatch.Commands / Inbox.Dispatch.Amqp
Outbox.Dispatch.Events / Outbox.Dispatch.Amqp
Inbox.Ingress.Amqp -> LiteBus.Amqp

Inbox.Storage.EntityFrameworkCore / Outbox.Storage.EntityFrameworkCore
Inbox.Storage.InMemory / Outbox.Storage.InMemory

LiteBus.Analyzers (Roslyn, no runtime dependency)
```

Semantic modules and durable core packages depend on Messaging and Runtime.Abstractions. Storage packages depend on abstractions and their store SDK. Dispatch packages depend on abstractions and their execution target. Ingress packages depend on inbox abstractions, inbox core, and AMQP shared helpers.

## v6 Package Table

| Package | Role | Depends on | External |
| --- | --- | --- | --- |
| `LiteBus.Runtime.Abstractions` | DI-neutral module registration | none | none |
| `LiteBus.Runtime` | Module registry and dependency descriptors | `Runtime.Abstractions` | none |
| `LiteBus.Runtime.Extensions.Microsoft.DependencyInjection` | Microsoft DI adapter | `Runtime` | `Microsoft.Extensions.DependencyInjection.Abstractions` |
| `LiteBus.Runtime.Extensions.Autofac` | Autofac adapter | `Runtime` | `Autofac` |
| `LiteBus.Messaging.Abstractions` | Handler contracts, mediation, execution context | `Runtime.Abstractions` | none |
| `LiteBus.Messaging` | Registry, mediators, serializer, contract registry | `Messaging.Abstractions`, `Runtime.Abstractions` | BCL `System.Text.Json` |
| `LiteBus.Commands.Abstractions` | Command contracts and handlers | `Messaging.Abstractions` | none |
| `LiteBus.Commands` | Command mediator and module | `Commands.Abstractions`, `Messaging`, `Runtime.Abstractions` | none |
| `LiteBus.Queries.Abstractions` | Query and stream query contracts | `Messaging.Abstractions` | none |
| `LiteBus.Queries` | Query mediator and module | `Queries.Abstractions`, `Messaging`, `Runtime.Abstractions` | none |
| `LiteBus.Events.Abstractions` | Event contracts and handlers | `Messaging.Abstractions` | none |
| `LiteBus.Events` | Event mediator and module | `Events.Abstractions`, `Messaging`, `Runtime.Abstractions` | none |
| `LiteBus.Inbox.Abstractions` | Inbox contracts, envelopes, store roles, dispatcher contract | `Messaging.Abstractions` | none |
| `LiteBus.Inbox` | `InboxWriter`, `InboxProcessor`, module, processor options | `Inbox.Abstractions`, `Messaging`, `Runtime.Abstractions` | none |
| `LiteBus.Inbox.Extensions.Microsoft.Hosting` | Inbox processor `BackgroundService`, health checks | `Inbox`, Microsoft DI runtime adapter | Microsoft hosting and health-check packages |
| `LiteBus.Inbox.Storage.PostgreSql` | Npgsql inbox store (all three store roles) | `Inbox.Abstractions`, `Storage.PostgreSql` | `Npgsql` |
| `LiteBus.Inbox.Storage.PostgreSql.Extensions.Microsoft.Hosting` | Opt-in PG inbox schema bootstrap | `Inbox.Storage.PostgreSql`, Microsoft DI runtime adapter | Microsoft hosting |
| `LiteBus.Inbox.Storage.EntityFrameworkCore` | EF Core inbox store | `Inbox.Abstractions` | EF Core |
| `LiteBus.Inbox.Storage.InMemory` | Thread-safe in-memory inbox store | `Inbox.Abstractions` | none |
| `LiteBus.Inbox.Dispatch.Commands` | Default `IInboxDispatcher` via `ICommandMediator` | `Inbox.Abstractions`, `Commands.Abstractions`, `Messaging` | none |
| `LiteBus.Inbox.Dispatch.Amqp` | Publish leased inbox envelopes to AMQP | `Inbox.Abstractions`, `Messaging`, `LiteBus.Amqp` | via `LiteBus.Amqp` |
| `LiteBus.Inbox.Ingress.Amqp` | Consume AMQP messages into `IInbox` | `Inbox.Abstractions`, `Inbox`, `Messaging`, `LiteBus.Amqp`, hosting | via `LiteBus.Amqp` |
| `LiteBus.Outbox.Abstractions` | Outbox contracts, envelopes, store roles, dispatcher contract | `Messaging.Abstractions` | none |
| `LiteBus.Outbox` | `OutboxWriter`, `OutboxProcessor`, module | `Outbox.Abstractions`, `Messaging`, `Runtime.Abstractions` | none |
| `LiteBus.Outbox.Extensions.Microsoft.Hosting` | Outbox processor `BackgroundService`, health checks | `Outbox`, Microsoft DI runtime adapter | Microsoft hosting and health-check packages |
| `LiteBus.Outbox.Storage.PostgreSql` | Npgsql outbox store | `Outbox.Abstractions`, `Storage.PostgreSql` | `Npgsql` |
| `LiteBus.Outbox.Storage.PostgreSql.Extensions.Microsoft.Hosting` | Opt-in PG outbox schema bootstrap | `Outbox.Storage.PostgreSql`, Microsoft DI runtime adapter | Microsoft hosting |
| `LiteBus.Outbox.Storage.EntityFrameworkCore` | EF Core outbox store | `Outbox.Abstractions` | EF Core |
| `LiteBus.Outbox.Storage.InMemory` | Thread-safe in-memory outbox store | `Outbox.Abstractions` | none |
| `LiteBus.Outbox.Dispatch.Events` | Default `IOutboxDispatcher` via `IEventPublisher` | `Outbox.Abstractions`, `Events.Abstractions`, `Messaging` | none |
| `LiteBus.Outbox.Dispatch.Amqp` | Publish outbox envelopes to AMQP | `Outbox.Abstractions`, `Messaging`, `LiteBus.Amqp` | via `LiteBus.Amqp` |
| `LiteBus.Storage.PostgreSql` | Shared PG quoting, schema version, advisory locks | none | `Npgsql` |
| `LiteBus.Amqp` | Shared AMQP connection, publish, consume | none | `RabbitMQ.Client` |
| `LiteBus.Analyzers` | Roslyn analyzers for handler and contract rules | Roslyn only | `Microsoft.CodeAnalysis.CSharp` |
| `LiteBus.*.Extensions.Microsoft.DependencyInjection` | Module registration for Microsoft DI | Module package, Microsoft DI runtime adapter | Microsoft DI |
| `LiteBus.*.Extensions.Autofac` | Module registration for Autofac | Module package, Autofac runtime adapter | Autofac |
| `LiteBus` | Aggregate meta-package (core modules; storage/dispatch remain opt-in) | Commands, Queries, Events, Messaging, Inbox, Outbox, abstractions | none |

## Dependency Rules

| From | May depend on | Must NOT depend on |
| --- | --- | --- |
| `*.Abstractions` | `Messaging.Abstractions` | Commands, Events, Npgsql, EF, RabbitMQ, hosting |
| `Inbox` / `Outbox` core | Abstractions, Messaging, Runtime.Abstractions | Commands, Events, Npgsql, EF, RabbitMQ, any Dispatch/Ingress |
| `*.Storage.*` | Abstractions, store SDK, `Storage.PostgreSql` when PG | Dispatch, Ingress, Commands, Events |
| `*.Dispatch.*` | Abstractions, Messaging, target SDK | Storage, Ingress |
| `*.Ingress.*` | Abstractions, Inbox core, `LiteBus.Amqp` | Storage, Dispatch |
| `LiteBus.Amqp` | `RabbitMQ.Client` | Inbox, Outbox abstractions |
| `LiteBus.Analyzers` | Roslyn | runtime libraries |

Additional rules:

- Query packages do not depend on inbox or outbox packages.
- Core inbox and outbox modules register writers and processors only. They do not register dispatchers.
- Processor hosting validates that exactly one dispatcher is registered.
- Stable contracts use names and versions, not assembly-qualified CLR names.
- Closed generic messages are supported when each closed type is registered. Open generic contracts are rejected.

## Registration Reference

### Core mediators

```csharp
builder.Services.AddLiteBus(lb =>
{
    lb.AddCommandModule(c => c.RegisterFromAssembly(typeof(Program).Assembly));
    lb.AddQueryModule(q => q.RegisterFromAssembly(typeof(Program).Assembly));
    lb.AddEventModule(e => e.RegisterFromAssembly(typeof(Program).Assembly));
});
```

### Inbox composition

```csharp
lb.AddInboxModule(inbox =>
{
    inbox.Contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
    inbox.UseProcessorOptions(new InboxProcessorOptions { BatchSize = 50 });
});
lb.AddPostgreSqlInboxStorage(pg => pg.UseDataSource(dataSource));
lb.AddInboxCommandDispatcher();
lb.AddInboxProcessorHosting();
```

### Outbox composition

```csharp
lb.AddOutboxModule(outbox =>
{
    outbox.Contracts.Register<OrderSubmitted>("orders.order-submitted", 1);
});
lb.AddPostgreSqlOutboxStorage(pg => pg.UseDataSource(dataSource));
lb.AddOutboxEventDispatcher(); // or AddOutboxAmqpDispatcher
lb.AddOutboxProcessorHosting();
```

### Storage alternatives

```csharp
lb.AddInMemoryInboxStorage();
lb.AddEfCoreInboxStorage(options => options.UseDbContext<AppDbContext>());

lb.AddInMemoryOutboxStorage();
lb.AddEfCoreOutboxStorage(options => options.UseDbContext<AppDbContext>());
```

### AMQP dispatch and ingress

```csharp
lb.AddOutboxAmqpDispatcher(amqp =>
{
    amqp.ConnectionUri = new Uri(configuration.GetConnectionString("Amqp")!);
    amqp.DefaultExchange = "orders.events";
});

lb.AddInboxAmqpIngress(ingress => ingress.Queue = "commands.inbox");
lb.AddInboxAmqpIngressHosting();
```

RabbitMQ and LavinMQ alias extensions (`AddOutboxRabbitMqDispatcher`, `AddInboxLavinMqIngress`, and others) call the same AMQP implementations because both brokers speak AMQP 0.9.1.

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
