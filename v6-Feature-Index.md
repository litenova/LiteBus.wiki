# v6 feature index

Quick map from capability to documentation and primary packages. For install commands, see [Home](Home.md). For the full cross-axis inventory (not limited to v6), see [Capability catalog](Capability-Catalog.md).

## Mediator (GA)

| Capability | Doc | Packages |
| --- | --- | --- |
| Commands | [Command module](Command-Module.md) | `LiteBus.Commands`, `*.Extensions.Microsoft.DependencyInjection` |
| Queries | [Query module](Query-Module.md) | `LiteBus.Queries`, `*.Extensions.Microsoft.DependencyInjection` |
| Events | [Event module](Event-Module.md) | `LiteBus.Events`, `*.Extensions.Microsoft.DependencyInjection` |
| Handler pipeline | [The handler pipeline](The-Handler-Pipeline.md) | Core mediator packages |
| Execution context | [Execution context](Execution-Context.md) | `LiteBus.Runtime` |

## Durable messaging core (GA)

| Capability | Doc | Writer API |
| --- | --- | --- |
| Inbox accept + processor | [Inbox](Inbox.md) | `IInbox.AcceptAsync(InboxAcceptItem)` |
| Outbox enqueue + processor | [Outbox](Outbox.md) | `IOutbox.EnqueueAsync(OutboxEnqueueItem)` |
| Delivery semantics | [Reliable messaging semantics](Reliable-Messaging-Semantics.md) | Metadata on `*Item` |
| Atomic domain + durable writes | [Transactional messaging writes](Transactional-Messaging-Writes.md) | `ITransactionalInbox` / `ITransactionalOutbox` |
| Domain events → outbox | [Domain events and unit of work](Domain-Events-and-Unit-of-Work.md) | `OutboxEnqueueMetadata` |

## Storage (GA)

| Store | Inbox package | Outbox package |
| --- | --- | --- |
| PostgreSQL | `LiteBus.Inbox.Storage.PostgreSql` | `LiteBus.Outbox.Storage.PostgreSql` |
| Entity Framework Core | `LiteBus.Inbox.Storage.EntityFrameworkCore` | `LiteBus.Outbox.Storage.EntityFrameworkCore` |
| InMemory | `LiteBus.Inbox.Storage.InMemory` | `LiteBus.Outbox.Storage.InMemory` |

Shared PostgreSQL primitives: `LiteBus.Storage.PostgreSql`.

## Dispatch (GA in-process; broker adapters documented)

| Path | Inbox | Outbox |
| --- | --- | --- |
| In-process | `UseInProcessDispatch()` | `UseInProcessDispatch()` |
| AMQP | `LiteBus.Inbox.Dispatch.Amqp` | `LiteBus.Outbox.Dispatch.Amqp` |
| Azure Service Bus | `*.Dispatch.AzureServiceBus` | `*.Dispatch.AzureServiceBus` |
| AWS SQS | `*.Dispatch.AwsSqs` | `*.Dispatch.AwsSqs` |
| Kafka | `*.Dispatch.Kafka` | `*.Dispatch.Kafka` |
| InMemory | `*.Dispatch.InMemory` | `*.Dispatch.InMemory` |

## Ingress (GA AMQP; Kafka, AWS SQS, and Azure Service Bus Beta)

| Broker | Tier | Package |
| --- | --- | --- |
| AMQP | GA | `LiteBus.Inbox.Ingress.Amqp` |
| Azure Service Bus | Beta | `LiteBus.Inbox.Ingress.AzureServiceBus` |
| AWS SQS | Beta | `LiteBus.Inbox.Ingress.AwsSqs` |
| Kafka | Beta | `LiteBus.Inbox.Ingress.Kafka` |
| InMemory | GA (testing) | `LiteBus.Inbox.Ingress.InMemory` |

Transport platform: `LiteBus.Transport.*`.

## Hosting and operations (GA)

| Capability | Doc | Registration |
| --- | --- | --- |
| Manifest (startup, background, diagnostics) | [Hosted services](Hosted-services.md) | `IModuleConfiguration` |
| Management HTTP | [Hosted services](Hosted-services.md) | `LiteBus.Extensions.AspNetCore` |
| Health checks | [Hosted services](Hosted-services.md) | `LiteBus.Extensions.Diagnostics.HealthChecks` |
| OpenTelemetry | [Architecture](Architecture.md) | `*.Extensions.OpenTelemetry` per axis |

## Saga (Extension)

| Capability | Doc | Package |
| --- | --- | --- |
| Correlated inbox state | [Saga](Saga.md) | `LiteBus.Saga.InboxIntegration` |

## Analyzers

See [Analyzers](Analyzers.md) for LB1001–LB1017. Highlights:

| Rule | Topic |
| --- | --- |
| LB1004 | Command with result stored through inbox (`IInbox.AcceptAsync`, `AcceptBatchAsync`, transactional inbox) |
| LB1007 / LB1017 | Durable contract registration (handled types vs attributed types) |
| LB1014–LB1017 | Processor without dispatcher, transactional EF interceptor, transactional inbox DbContext, explicit contract registration |

## Samples and migration

| Resource | Location |
| --- | --- |
| v6 sample host | `samples/LiteBus.Samples.V6` |
| Greenfield upgrade | [Migration Guide v6](Migration-Guide-v6.md) |
| Historical v4/v5 | [Migration Guide v4](Migration-Guide-v4.md), [Migration Guide v5](Migration-Guide-v5.md) |
| Architecture | [Architecture](Architecture.md), [Dependency graph](Dependency-Graph.md) |
| Cookbook | [Cookbook and scenarios](Cookbook-and-Scenarios.md) |
| Cheat sheet | [LiteBus cheat sheet](LiteBus-Cheat-Sheet.md) |
