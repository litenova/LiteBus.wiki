# v6 feature index

Quick map from capability to documentation and primary packages. For install commands, see [Home](Home.md). For the full cross-axis inventory, see [Capability catalog](Capability-Catalog.md).

## Mediator

| Capability | Doc | Packages |
| --- | --- | --- |
| Commands | [Command module](Command-Module.md) | `LiteBus.Commands`, `*.Extensions.Microsoft.DependencyInjection` |
| Queries | [Query module](Query-Module.md) | `LiteBus.Queries`, `*.Extensions.Microsoft.DependencyInjection` |
| Events | [Event module](Event-Module.md) | `LiteBus.Events`, `*.Extensions.Microsoft.DependencyInjection` |
| Handler pipeline | [The handler pipeline](The-Handler-Pipeline.md) | Core mediator packages |
| Execution context | [Execution context](Execution-Context.md) | `LiteBus.Messaging.Abstractions` |

## Durable messaging core

| Capability | Doc | Writer API |
| --- | --- | --- |
| Inbox accept + processor | [Inbox](Inbox.md) | `IInbox.AcceptAsync(InboxAcceptItem)` |
| Outbox enqueue + processor | [Outbox](Outbox.md) | `IOutbox.EnqueueAsync(OutboxEnqueueItem)` |
| Delivery semantics | [Reliable messaging semantics](Reliable-Messaging-Semantics.md) | Metadata on `*Item` |
| Atomic domain + durable writes | [Transactional messaging writes](Transactional-Messaging-Writes.md) | `ITransactionalInbox` / `ITransactionalOutbox` |
| Domain events → outbox | [Domain events and unit of work](Domain-Events-and-Unit-of-Work.md) | `OutboxEnqueueMetadata` |

## Storage

| Store | Inbox package | Outbox package |
| --- | --- | --- |
| PostgreSQL | `LiteBus.Inbox.Storage.PostgreSql` | `LiteBus.Outbox.Storage.PostgreSql` |
| Entity Framework Core | `LiteBus.Inbox.Storage.EntityFrameworkCore` | `LiteBus.Outbox.Storage.EntityFrameworkCore` |
| InMemory | `LiteBus.Inbox.Storage.InMemory` | `LiteBus.Outbox.Storage.InMemory` |

Shared PostgreSQL primitives: `LiteBus.Storage.PostgreSql`.

## Dispatch

Broker dispatch adapters ship for every transport package. Tiers match [Home](Home.md): AMQP and Kafka dispatch are GA; AWS SQS and Azure Service Bus dispatch are GA glue over Beta transport packages.

| Path | Inbox | Outbox |
| --- | --- | --- |
| In-process | `UseInProcessDispatch()` | `UseInProcessDispatch()` |
| AMQP | `LiteBus.Inbox.Dispatch.Amqp` | `LiteBus.Outbox.Dispatch.Amqp` |
| Azure Service Bus | `*.Dispatch.AzureServiceBus` | `*.Dispatch.AzureServiceBus` |
| AWS SQS | `*.Dispatch.AwsSqs` | `*.Dispatch.AwsSqs` |
| Kafka | `*.Dispatch.Kafka` | `*.Dispatch.Kafka` |
| InMemory | `*.Dispatch.InMemory` | `*.Dispatch.InMemory` |

## Ingress

| Broker | Tier | Package |
| --- | --- | --- |
| AMQP | GA | `LiteBus.Inbox.Ingress.Amqp` |
| Azure Service Bus | Beta | `LiteBus.Inbox.Ingress.AzureServiceBus` |
| AWS SQS | Beta | `LiteBus.Inbox.Ingress.AwsSqs` |
| Kafka | Beta | `LiteBus.Inbox.Ingress.Kafka` |
| InMemory | GA (testing) | `LiteBus.Inbox.Ingress.InMemory` |

Transport platform: `LiteBus.Transport.*`. Kafka transport is GA; AWS SQS and Azure Service Bus transport are Beta.

## Hosting and operations

| Capability | Doc | Registration |
| --- | --- | --- |
| Manifest (startup, background, diagnostics) | [Hosted services](Hosted-services.md) | `IModuleConfiguration` |
| Management HTTP | [Operations and management](Operations-and-Management.md) | `LiteBus.Extensions.AspNetCore` |
| Health checks | [Diagnostics and health](Diagnostics-and-Health.md) | `LiteBus.Extensions.Diagnostics.HealthChecks` |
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
