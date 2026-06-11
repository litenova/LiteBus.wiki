# v6 feature index

Master index of shipped LiteBus v6 capabilities. Each row links to its doc page and states the production tier.

## Core mediator (GA)

| Capability | Doc | Tier |
| --- | --- | --- |
| Commands | [Command module](Command-Module.md) | GA |
| Queries + streaming | [Query module](Query-Module.md) | GA |
| Events + concurrency | [Event module](Event-Module.md) | GA |
| Handler pipeline | [The handler pipeline](The-Handler-Pipeline.md) | GA |
| Execution context | [Execution context](Execution-Context.md) | GA |
| Handler priority | [Handler priority](Handler-Priority.md) | GA |
| Handler filtering (tags) | [Handler filtering](Handler-Filtering.md) | GA |
| Polymorphic dispatch | [Polymorphic dispatch](Polymorphic-Dispatch.md) | GA |
| Open generic handlers | [Open generic handlers](Open-Generic-Handlers.md) | GA |
| Generic messages | [Generic messages and handlers](Generic-Messages-and-Handlers.md) | GA |
| Analyzers LB1001–LB1013 | [Analyzers](Analyzers.md) | GA |
| Module composition / manifest | [Architecture](Architecture.md), [Hosted services](Hosted-services.md) | GA |
| Autofac hosting | [Getting started](Getting-Started.md) § Autofac | GA |

## Durable messaging (GA)

| Capability | Doc | Tier |
| --- | --- | --- |
| Reliable messaging overview | [Reliable messaging](Reliable-Messaging.md), [semantics](Reliable-Messaging-Semantics.md) | GA |
| Inbox core (`AcceptAsync`) | [Inbox](Inbox.md) | GA |
| Outbox core (`EnqueueAsync`) | [Outbox](Outbox.md) | GA |
| Transactional writers (EF and PostgreSQL) | [Transactional messaging writes](Transactional-Messaging-Writes.md) | GA |
| Domain events + UoW | [Domain events and unit of work](Domain-Events-and-Unit-of-Work.md) | GA |
| PostgreSQL schema v1 | [PostgreSQL schema management](PostgreSQL-Schema-Management.md) | GA |
| EF Core inbox storage | [Inbox Entity Framework Core storage](Inbox-EntityFrameworkCore-Storage.md) | GA |
| EF Core outbox storage | [Outbox Entity Framework Core storage](Outbox-EntityFrameworkCore-Storage.md) | GA |
| InMemory storage (tests) | [Testing](Testing.md) | GA |
| In-process dispatch | [Inbox](Inbox.md), [Outbox](Outbox.md) § dispatch | GA |
| `UseCommandInboxDispatcher` | [Inbox](Inbox.md), [Dependency graph](Dependency-Graph.md) | GA |
| `UseEventOutboxDispatcher` | [Outbox](Outbox.md), [Dependency graph](Dependency-Graph.md) | GA |
| Custom stores/dispatchers | [Custom stores and dispatchers](Custom-Stores-and-Dispatchers.md) | GA |

## Transport and ingress

| Capability | Doc | Tier |
| --- | --- | --- |
| AMQP (RabbitMQ, LavinMQ) | [AMQP transport](Amqp-Transport.md), [Inbox AMQP](Inbox-Amqp.md), [Outbox AMQP dispatch](Outbox-Amqp-Dispatch.md), [Inbox AMQP ingress](Inbox-Amqp-Ingress.md) | GA |
| Kafka | [Kafka transport](Kafka-Transport.md) | GA |
| AWS SQS | [AWS SQS transport](Aws-Sqs-Transport.md) | Beta |
| Azure Service Bus | [Azure Service Bus transport](Azure-Service-Bus-Transport.md) | Beta |
| InMemory transport (CI) | [Testing](Testing.md), [Integration tests](Integration-Tests.md) | GA (testing) |

## Operations (GA)

| Capability | Doc | Tier |
| --- | --- | --- |
| Hosted services / manifest | [Hosted services](Hosted-services.md) | GA |
| Management API | [Operations and management](Operations-and-Management.md) | GA |
| Health / diagnostics | [Diagnostics and health](Diagnostics-and-Health.md) | GA |
| OpenTelemetry meters | [Architecture](Architecture.md) § telemetry | GA |
| Payload encryption / tenant | [Security and tenancy](Security-and-Tenancy.md) | GA |
| Production runbook | [Production runbook](Production-Runbook.md) | GA |

## Extension

| Capability | Doc | Tier |
| --- | --- | --- |
| Saga (inbox-correlated state) | [Saga](Saga.md) | Extension |
| Orchestration hooks | [Architecture](Architecture.md) § hooks | Extension |

## Adoption and quality

| Topic | Doc |
| --- | --- |
| Getting started | [Getting started](Getting-Started.md) |
| Cheat sheet | [LiteBus cheat sheet](LiteBus-Cheat-Sheet.md) |
| Migration v6 (greenfield) | [Migration Guide v6](Migration-Guide-v6.md) |
| Cookbook / scenarios | [Cookbook and scenarios](Cookbook-and-Scenarios.md) |
| Troubleshooting | [Troubleshooting](Troubleshooting.md) |
| Testing library | [Testing LiteBus](Testing-LiteBus.md) |
| Integration test matrix | [Integration tests](Integration-Tests.md) |
| Test coverage matrix (internal) | [internal/Test-Coverage-Matrix.md](internal/Test-Coverage-Matrix.md) |
| v6 GA sign-off (internal) | [internal/v6-GA-Signoff.md](internal/v6-GA-Signoff.md) |
| Package map | [Dependency graph](Dependency-Graph.md) |
| Performance | [Performance considerations](Performance-Considerations.md) |
| Roadmap / future | [Roadmap](Roadmap.md), [deep storage dedup](Roadmap-Deep-Storage-Dedup.md) |
