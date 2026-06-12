# Roadmap

LiteBus stays an in-process mediator for application-layer work. The command, query, and event APIs remain separate because they model different CQS concepts.

## v6 Reliability Platform (implemented)

v6 restructures durable messaging into orthogonal packages and completes neutral inbox/outbox naming.

### Core orchestration

- `IInbox.AcceptAsync` stores messages for later execution and returns `InboxReceipt<T>`.
- `IOutbox.EnqueueAsync` stores events for later publication and returns `OutboxReceipt<T>`.
- `ICommandMediator.SendAsync` always executes immediately in process.
- `IEventMediator.PublishAsync` always publishes to in-process handlers immediately.
- Core inbox and outbox modules register writers and processors only. Dispatchers are explicit.
- Processor background services validate that exactly one `IInboxDispatcher` or `IOutboxDispatcher` is registered.

### Storage adapters (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Storage.PostgreSql` | Shared PostgreSQL schema helpers |
| `LiteBus.Storage.EntityFrameworkCore` | Shared EF Core relational leasing SQL and model helpers |
| `LiteBus.Inbox.Storage.PostgreSql` | Npgsql inbox store |
| `LiteBus.Outbox.Storage.PostgreSql` | Npgsql outbox store |
| `LiteBus.Inbox.Storage.EntityFrameworkCore` | EF Core inbox store ([docs](Inbox-EntityFrameworkCore-Storage.md)) |
| `LiteBus.Outbox.Storage.EntityFrameworkCore` | EF Core outbox store ([docs](Outbox-EntityFrameworkCore-Storage.md)) |
| `LiteBus.Inbox.Storage.InMemory` | In-memory inbox store for tests |
| `LiteBus.Outbox.Storage.InMemory` | In-memory outbox store for tests |

PostgreSQL schema helpers support migration-owned DDL (`GetCreateScript`), explicit bootstrap (`EnsureAsync`), opt-in host bootstrap (`EnableSchemaInitialization` plus `EnsureSchemaCreationOnStartup`), version metadata, advisory-locked creation, and `ValidateAsync` (after ensure on the host, or standalone in deploy jobs). EF Core stores use application migrations; see the EF storage docs linked above.

### Dispatch adapters (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Dispatch.InProcess` | Default inbox dispatcher through `ICommandMediator` |
| `LiteBus.Outbox.Dispatch.InProcess` | In-process outbox dispatcher through `IEventMediator` |
| `LiteBus.Inbox.Dispatch` | Shared transport inbox dispatcher and envelope mapping |
| `LiteBus.Inbox.Dispatch.Amqp` | `UseAmqpDispatch` |
| `LiteBus.Inbox.Dispatch.AzureServiceBus` | `UseAzureServiceBusDispatch` |
| `LiteBus.Inbox.Dispatch.AwsSqsSqs` | `UseAwsSqsDispatch` |
| `LiteBus.Inbox.Dispatch.Kafka` | `UseKafkaDispatch` |
| `LiteBus.Inbox.Dispatch.InMemory` | `UseInMemoryDispatch` |
| `LiteBus.Outbox.Dispatch` | Shared transport outbox dispatcher and envelope mapping |
| `LiteBus.Outbox.Dispatch.Amqp` | `UseAmqpDispatch` |
| `LiteBus.Outbox.Dispatch.AzureServiceBus` | `UseAzureServiceBusDispatch` |
| `LiteBus.Outbox.Dispatch.AwsSqsSqs` | `UseAwsSqsDispatch` |
| `LiteBus.Outbox.Dispatch.Kafka` | `UseKafkaDispatch` |
| `LiteBus.Outbox.Dispatch.InMemory` | `UseInMemoryDispatch` |

RabbitMQ and LavinMQ use the same AMQP 0.9.1 implementations through alias registration extensions.

### Transport platform (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Transport.Abstractions` | `IMessageTransport`, `IMessageConsumer`, `ITenantRoutingStrategy`, transport headers |
| `LiteBus.Transport` | Shared circuit breaker metrics and header value parsing |
| `LiteBus.Transport.Amqp` | RabbitMQ adapter |
| `LiteBus.Transport.AzureServiceBus` | Azure Service Bus adapter |
| `LiteBus.Transport.AwsSqs` | Amazon SQS adapter |
| `LiteBus.Transport.Kafka` | Apache Kafka (Confluent) adapter |
| `LiteBus.Transport.InMemory` | Channel-based transport for tests and CI |
| `LiteBus.Inbox.Ingress` | Generic transport ingress into `IInbox` |

Broker dispatch packages (`*.Dispatch.Amqp`, `*.Dispatch.InMemory`) register the matching transport module with the shared dispatcher. Register one transport module per process.

### Ingress adapters (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Ingress.Amqp` | `UseAmqpIngress` |
| `LiteBus.Inbox.Ingress.AzureServiceBus` | `UseAzureServiceBusIngress` |
| `LiteBus.Inbox.Ingress.AwsSqsSqs` | `UseAwsSqsIngress` |
| `LiteBus.Inbox.Ingress.Kafka` | `UseKafkaIngress` |
| `LiteBus.Inbox.Ingress.InMemory` | `UseInMemoryIngress` |
| `LiteBus.Inbox.Ingress` | Shared `TransportInboxIngressHandler` and `TransportInboxIngressConsumer` |
| `LiteBus.Transport.Amqp` | Shared connection, publish, and consume primitives |

### Developer tooling (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Analyzers` | Roslyn rules for duplicate handlers, query impurity, missing contracts, inbox misuse |

Analyzer rules include LB1001, LB1003, LB1004, LB1005, LB1007, LB1008, LB1009, LB1010, LB1011, LB1012, and LB1013 (duplicate command and query handlers, missing command and query handlers, query impurity, result commands in inbox, unsupported open generics, missing contract registration, orphan handler tags, duplicate handler names across assemblies, transactional outbox without a database context).

### Saga orchestration (implemented)

| Package | Role |
| --- | --- |
| `LiteBus.Saga.Abstractions` | `ISaga`, `ISagaStore`, `ISagaContext`, correlation identifiers |
| `LiteBus.Saga` | `EnableSagaSupport()`, `SagaProcessorHook`, in-memory store default |
| `LiteBus.Saga.Storage.PostgreSql` | PostgreSQL saga instance persistence |

Call `EnableSagaSupport()` on `InboxModuleBuilder` to register the inbox processor hook that loads and persists saga state around dispatch. Map saga state types to contract names in the optional configure callback. Use `UsePostgreSqlSagaStorage()` when PostgreSQL persistence is required.

### Payload encryption and tenant isolation (implemented)

- `IPayloadEncryptor` and `UsePayloadEncryption()` on inbox and outbox module builders encrypt payloads at rest while contract name and version stay plaintext.
- `ITenantRoutingStrategy` on transport dispatch adapters resolves destinations and processor lease filters from tenant metadata.
- `InboxOptions.TenantId`, `OutboxOptions.TenantId`, and processor `TenantId` scope lease queries in storage implementations.

## Domain Events and Unit of Work

LiteBus can publish POCO events, so domain models do not need a LiteBus dependency. The recommended pattern is documented in [Domain Events and Unit of Work](Domain-Events-and-Unit-of-Work): aggregates collect domain events, the application layer drains them near the transaction boundary, and `IOutbox.EnqueueAsync` stores cross-process notifications in the same database transaction as the state change.

Command handlers own state changes. Query handlers should not send commands, publish events, or write through repositories. Event handlers should be idempotent when retries or durability are part of the application.

## Idempotency

At-least-once processing requires duplicate-safe handlers. Applications supply `InboxOptions.IdempotencyKey` for acceptance-level deduplication. Event handlers that update projections or call external systems should use a similar local key.

The v5 `IIdempotentCommand` marker was removed. Idempotency keys belong in inbox options or application logic, not command type hierarchies.

## Future Work

These items extend the v6 reliability platform. Scope is CQRS infrastructure only; LiteBus does not ship consumer domain types, aggregates, or application-specific business LiteBus.

### v6 naming consistency (complete)

Extension names, package IDs, durable item properties, and related public types are aligned for v6.0.0 GA. Rename tables: [Migration Guide v6](Migration-Guide-v6.md). Shared packages follow `LiteBus.{Area}.{Technology}` (for example `LiteBus.Storage.PostgreSql`, `LiteBus.Transport.Amqp`, `LiteBus.Transport.AwsSqs`). In-process mediator dispatch uses `UseInProcessDispatch()` on both inbox and outbox module builders (`*.Dispatch.InProcess`). Inbox PostgreSQL and EF Core stores default to `litebus_inbox_messages` with primary key column `message_id`, aligned with outbox storage naming.

### Storage and persistence

- **Deep storage dedup (`RelationalMessageStore<T>`)** — collapse duplicated inbox/outbox PostgreSQL and EF Core store logic into shared relational cores under `LiteBus.Storage.* /Stores/`; thin axis facades only. High priority for long-term maintenance; planned post v6.0 Core GA. See [Roadmap: deep storage dedup](Roadmap-Deep-Storage-Dedup.md).
- `LiteBus.Inbox.Storage.SqlServer` and `LiteBus.Outbox.Storage.SqlServer` with the same schema helper and migration-owned DDL model as PostgreSQL.
- Contract migration and payload upgrader hooks for evolving envelope contracts without breaking in-flight messages.
- Optional idempotency record store abstraction for handler-level deduplication beyond `InboxOptions.IdempotencyKey`.

### Dispatch and ingress

- `LiteBus.Inbox.Dispatch.InProcess` for event replay through `IEventMediator` when inbox envelopes target in-process event handlers.
- Webhook and gRPC outbox dispatch adapters for HTTP callbacks and RPC publication targets.
- HTTP webhook ingress adapter that writes accepted payloads to `IInbox`.

### Mediator pipeline (application layer hooks)

- `LiteBus.Validation` FluentValidation bridge for command and query pre-execution validation.
- `LiteBus.Authorization` pipeline behaviors for permission checks before handler execution.
- `LiteBus.Caching` for query result caching with explicit invalidation hooks.
- Ambient transaction and unit-of-work hook interfaces only (no ORM coupling; applications wire EF Core or other providers).

### Observability

- Additional OpenTelemetry activities on dispatch and ingress paths beyond the stable meters documented in [Architecture](Architecture).
- ASP.NET Core `IHealthCheck` adapter package (applications can map `IDiagnosticCheck` and `LiteBusHostManifest` today). Storage and broker probes remain application-owned via `AddDiagnosticCheck<T>()`.

### Developer experience

- Nested or guarded module registration on `IModuleRegistry` (for example `EnableOutboxProcessor` only when `AddOutboxModule` ran first, or inbox dispatch extensions that require inbox storage).
- Flat `ILiteBusBuilder` helpers (`RegisterFromAssembly`, `UsePostgreSqlInbox`, `UsePostgreSqlOutbox`) that bypass nested module builders. Deferred; apps install only the packages they need and call the matching `AddInboxModule` / `AddOutboxModule` extensions in order.
- Published `LiteBus.Testing` package with fake mediators, inbox/outbox test doubles, and assertion helpers.
- Source generators and AOT-friendly registration as an opt-in alternative to reflection-based discovery.
- Contract catalog CLI and JSON Schema export for envelope contract documentation and CI validation.
- Additional analyzers for processor enabled without a registered dispatcher and other registration guardrails.

## Compatibility

Reflection-based registration remains the default developer path. AOT and trimming work should stay opt-in and linker-friendly.

## Next

Read [Migration Guide v6](Migration-Guide-v6.md) to upgrade from v5 or apply pre-GA renames, or [Contributing](Contributing) to help with future packages.
