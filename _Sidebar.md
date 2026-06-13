### Start here `GA`

* [Home](Home.md)
* [v6 feature index](v6-Feature-Index.md)
* [Capability catalog](Capability-Catalog.md)
* [LiteBus vs. MediatR](LiteBus-and-MediatR-Differences.md)
* [Getting started](Getting-Started.md)
* [Cheat sheet](LiteBus-Cheat-Sheet.md)

### Core concepts `GA`

* [Command module](Command-Module.md)
* [Query module](Query-Module.md)
* [Event module](Event-Module.md)
* [The handler pipeline](The-Handler-Pipeline.md)
* [Execution context](Execution-Context.md)

### Handler composition `GA`

* [Handler priority](Handler-Priority.md)
* [Handler filtering](Handler-Filtering.md)
* [Polymorphic dispatch](Polymorphic-Dispatch.md)
* [Generic messages and handlers](Generic-Messages-and-Handlers.md)
* [Open generic handlers](Open-Generic-Handlers.md)

### Reliable messaging `GA`

* [Reliable messaging](Reliable-Messaging.md)
* [Reliable messaging semantics](Reliable-Messaging-Semantics.md)
* [Inbox](Inbox.md)
* [Outbox](Outbox.md)
* [Transactional messaging writes](Transactional-Messaging-Writes.md)
* [Domain events and unit of work](Domain-Events-and-Unit-of-Work.md)
* [PostgreSQL schema management](PostgreSQL-Schema-Management.md)
* [Inbox EF Core storage](Inbox-EntityFrameworkCore-Storage.md)
* [Outbox EF Core storage](Outbox-EntityFrameworkCore-Storage.md)

### Transport `GA` / `Beta`

* [AMQP transport](Amqp-Transport.md) `GA`
* [Inbox AMQP](Inbox-Amqp.md) `GA`
* [Outbox AMQP dispatch](Outbox-Amqp-Dispatch.md) `GA`
* [Inbox AMQP ingress](Inbox-Amqp-Ingress.md) `GA`
* [Kafka transport](Kafka-Transport.md) `GA`
* [AWS SQS transport](Aws-Sqs-Transport.md) `Beta`
* [Azure Service Bus transport](Azure-Service-Bus-Transport.md) `Beta`

### Hosting and operations `GA`

* [Hosted services](Hosted-services.md)
* [Custom stores and dispatchers](Custom-Stores-and-Dispatchers.md)
* [Analyzers](Analyzers.md)
* [Operations and management](Operations-and-Management.md) `GA`
* [Diagnostics and health](Diagnostics-and-Health.md) `GA`
* [Security and tenancy](Security-and-Tenancy.md) `GA`
* [Production runbook](Production-Runbook.md) `GA`

### Testing `GA`

* [Testing](Testing.md)
* [Testing LiteBus](Testing-LiteBus.md)
* [Integration tests](Integration-Tests.md)

### Internals and extending `GA`

* [Architecture](Architecture.md)
* [API design reference](API-Design.md)
* [Handler resolution internals](Handler-Resolution-Internals.md)
* [Dependency graph](Dependency-Graph.md)
* [Extensibility](Extensibility.md)
* [Architecture decisions](Architecture-Decisions.md)

### Extension `Extension`

* [Saga](Saga.md)

### Reference

* [Capability catalog](Capability-Catalog.md)
* [Glossary](Glossary.md)
* [Best practices](Best-Practices.md)
* [Performance considerations](Performance-Considerations.md)
* [Troubleshooting](Troubleshooting.md)
* [Cookbook and scenarios](Cookbook-and-Scenarios.md)
* [Migration guides](Migration-Guides.md)
  * [v6 migration (greenfield)](Migration-Guide-v6.md)
  * [v5 migration (historical)](Migration-Guide-v5.md)
  * [v4 migration (historical)](Migration-Guide-v4.md)
* [Migrating from MediatR](Migrating-from-MediatR.md)
* [Roadmap](Roadmap.md)
  * [Deep storage dedup (RelationalMessageStore)](Roadmap-Deep-Storage-Dedup.md)
* [Contributing](Contributing.md)
