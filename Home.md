# LiteBus documentation

LiteBus is an in-process mediator for .NET 10 that keeps commands, queries, and events as separate, first-class concepts. Durable messaging uses orthogonal **Storage**, **Dispatch**, and **Ingress** adapters without turning the mediator into a broker.

Documentation lives in this repository under `docs/`. The [GitHub wiki](https://github.com/litenova/LiteBus/wiki) is a legacy mirror; treat repo docs as canonical.

## Start here

| Step | Page | What you get |
| --- | --- | --- |
| 1 | [LiteBus vs. MediatR](LiteBus-and-MediatR-Differences.md) | Whether LiteBus fits your project |
| 2 | [Getting Started](Getting-Started.md) | Install, register, first command/query/event |
| 3 | [LiteBus cheat sheet](LiteBus-Cheat-Sheet.md) | Interfaces and registration on one page |
| 4 | [v6 feature index](v6-Feature-Index.md) | Every shipped v6 capability and its doc |
| 5 | [Capability catalog](Capability-Catalog.md) | Full cross-axis inventory with stable IDs, packages, and deep docs |

## Install paths

**Mediator only (in-process):**

```bash
dotnet add package LiteBus.Commands.Extensions.Microsoft.DependencyInjection
dotnet add package LiteBus.Queries.Extensions.Microsoft.DependencyInjection
dotnet add package LiteBus.Events.Extensions.Microsoft.DependencyInjection
```

**Core durable path (PostgreSQL + in-process dispatch):** add `LiteBus.Inbox`, `LiteBus.Outbox`, `LiteBus.Inbox.Storage.PostgreSql`, `LiteBus.Outbox.Storage.PostgreSql`, `LiteBus.Inbox.Dispatch.InProcess`, and `LiteBus.Outbox.Dispatch.InProcess`. Register storage and dispatch inside nested `AddInboxModule` / `AddOutboxModule` builders. See [Inbox](Inbox.md) and [Outbox](Outbox.md).

**Production ingress/dispatch (AMQP):** add `LiteBus.Transport.Amqp`, `LiteBus.Inbox.Dispatch.Amqp` or `LiteBus.Outbox.Dispatch.Amqp`, and optionally `LiteBus.Inbox.Ingress.Amqp`. See [AMQP transport](Amqp-Transport.md).

## Production tiers (v6)

Tiers apply per **surface** (transport platform, dispatch adapter, ingress adapter), not always per broker. A broker can ship GA dispatch while ingress remains Beta.

| Tier | Scope | Notes |
| --- | --- | --- |
| **GA** | In-process mediator; PostgreSQL and EF Core durable storage; AMQP transport, dispatch, and ingress; in-process and InMemory dispatch; management, health, and OpenTelemetry | Primary enterprise path |
| **Beta** | Kafka ingress; AWS SQS and Azure Service Bus transport and ingress | Shipped and covered by Docker/emulator CI; validate in non-critical paths before live-account production reliance |
| **Extension** | Saga (correlated inbox state) | Optional inbox integration; not a full orchestration engine. See [Saga](Saga.md). |

Kafka **transport** and **dispatch** are GA; Kafka **ingress** is Beta. AWS SQS and Azure Service Bus **dispatch** adapters are GA glue over the transport packages; transport and ingress for those brokers remain Beta until live-account certification completes.

Full matrix: [v6 feature index](v6-Feature-Index.md).

## Reading order

1. [Command](Command-Module.md), [Query](Query-Module.md), [Event](Event-Module.md) modules
2. [The handler pipeline](The-Handler-Pipeline.md) and [execution context](Execution-Context.md)
3. [Reliable messaging semantics](Reliable-Messaging-Semantics.md), [Inbox](Inbox.md), [Outbox](Outbox.md)
4. [Architecture](Architecture.md) and [dependency graph](Dependency-Graph.md)
5. [Migration Guide v6](Migration-Guide-v6.md) when adopting from older LiteBus or MediatR

## Upgrade and reference

- [Migration Guide v6](Migration-Guide-v6.md) and [Migration Guide v5](Migration-Guide-v5.md) for historical upgrades
- [Glossary](Glossary.md)
- [Roadmap](Roadmap.md)
