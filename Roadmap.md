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
| `modules.Storage.PostgreSql` | Shared PostgreSQL schema helpers |
| `modules.Storage.EntityFrameworkCore` | Shared EF Core relational leasing SQL and model helpers |
| `modules.Inbox.Storage.PostgreSql` | Npgsql inbox store |
| `modules.Outbox.Storage.PostgreSql` | Npgsql outbox store |
| `modules.Inbox.Storage.EntityFrameworkCore` | EF Core inbox store ([docs](Inbox-EntityFrameworkCore-Storage.md)) |
| `modules.Outbox.Storage.EntityFrameworkCore` | EF Core outbox store ([docs](Outbox-EntityFrameworkCore-Storage.md)) |
| `modules.Inbox.Storage.InMemory` | In-memory inbox store for tests |
| `modules.Outbox.Storage.InMemory` | In-memory outbox store for tests |

PostgreSQL schema helpers support migration-owned DDL (`GetCreateScript`, `GetUpgradeScript`), explicit bootstrap (`EnsureAsync`), opt-in host bootstrap (`EnableSchemaInitialization` plus `EnsureSchemaCreationOnStartup`), version metadata, advisory-locked upgrades, and `ValidateAsync` (after ensure on the host, or standalone in deploy jobs). EF Core stores use application migrations; see the EF storage docs linked above.

### Dispatch adapters (implemented)

| Package | Role |
| --- | --- |
| `modules.Inbox.Dispatch.InProcess` | Default inbox dispatcher through `ICommandMediator` |
| `modules.Outbox.Dispatch.InProcess` | In-process outbox dispatcher through `IEventMediator` |
| `modules.Inbox.Dispatch.Amqp` | Publish leased inbox envelopes to AMQP |
| `modules.Outbox.Dispatch.Amqp` | Publish outbox envelopes to AMQP |

RabbitMQ and LavinMQ use the same AMQP 0.9.1 implementations through alias registration extensions.

### Ingress adapters (implemented)

| Package | Role |
| --- | --- |
| `modules.Inbox.Ingress.Amqp` | Consume AMQP messages into `IInbox` |
| `modules.Transport.Amqp` | Shared connection, publish, and consume primitives |

### Developer tooling (implemented)

| Package | Role |
| --- | --- |
| `modules.Analyzers` | Roslyn rules for duplicate handlers, query impurity, missing contracts, inbox misuse |

Analyzer rules include LB1001, LB1003, LB1004, LB1005, LB1007, LB1008, LB1009, and LB1010 (duplicate command and query handlers, missing command and query handlers, query impurity, result commands in inbox, unsupported open generics, missing contract registration).

## Domain Events and Unit of Work

LiteBus can publish POCO events, so domain models do not need a LiteBus dependency. The recommended pattern is documented in [Domain Events and Unit of Work](Domain-Events-and-Unit-of-Work): aggregates collect domain events, the application layer drains them near the transaction boundary, and `IOutbox.EnqueueAsync` stores cross-process notifications in the same database transaction as the state change.

Command handlers own state changes. Query handlers should not send commands, publish events, or write through repositories. Event handlers should be idempotent when retries or durability are part of the application.

## Idempotency

At-least-once processing requires duplicate-safe handlers. Applications supply `InboxOptions.IdempotencyKey` for acceptance-level deduplication. Event handlers that update projections or call external systems should use a similar local key.

The v5 `IIdempotentCommand` marker was removed. Idempotency keys belong in inbox options or application logic, not command type hierarchies.

## Future Work

These items extend the v6 reliability platform. Scope is CQRS infrastructure only; LiteBus does not ship consumer domain types, aggregates, or application-specific business modules.

### v6 naming consistency

Shared packages follow `modules.{Area}.{Technology}` (for example `modules.Storage.PostgreSql`, `modules.Transport.Amqp`). In-process mediator dispatch targets use `*.Dispatch.InProcess` (for example `modules.Inbox.Dispatch.InProcess`, `modules.Outbox.Dispatch.InProcess`). Inbox PostgreSQL and EF Core stores default to `litebus_inbox_messages` with primary key column `message_id`, aligned with outbox storage naming.

### Storage and persistence

- `modules.Inbox.Storage.SqlServer` and `modules.Outbox.Storage.SqlServer` with the same schema helper and migration-owned DDL model as PostgreSQL.
- Contract migration and payload upgrader hooks for evolving envelope contracts without breaking in-flight messages.
- Optional idempotency record store abstraction for handler-level deduplication beyond `InboxOptions.IdempotencyKey`.

### Dispatch and ingress

- `modules.Inbox.Dispatch.InProcess` for event replay through `IEventMediator` when inbox envelopes target in-process event handlers.
- Webhook and gRPC outbox dispatch adapters for HTTP callbacks and RPC publication targets.
- Kafka and Azure Service Bus transport adapters (explicitly outside core; community or separate packages).
- HTTP webhook ingress adapter that writes accepted payloads to `IInbox`.
- Dead-letter requeue and admin APIs for inspecting, replaying, and purging failed inbox and outbox records.

### Mediator pipeline (application layer hooks)

- `modules.Validation` FluentValidation bridge for command and query pre-execution validation.
- `modules.Authorization` pipeline behaviors for permission checks before handler execution.
- `modules.Caching` for query result caching with explicit invalidation hooks.
- Ambient transaction and unit-of-work hook interfaces only (no ORM coupling; applications wire EF Core or other providers).

### Observability

- `modules.OpenTelemetry` with activities, metrics, and trace propagation on AMQP publish and consume paths.
- `modules.Diagnostics.HealthChecks` (or ASP.NET Core `IHealthCheck` adapters on inbox/outbox PostgreSQL stores) for connectivity, schema version, and queue depth. Not shipped in v6.0; use `ValidateAsync` and application probes until then.

### Developer experience

- Nested or guarded module registration on `IModuleRegistry` (for example `EnableOutboxProcessor` only when `AddOutboxModule` ran first, or inbox dispatch extensions that require inbox storage). Builder-style chaining is deferred; apps install only the packages they need and call the matching `Add*` extensions in order.
- Published `modules.Testing` package with fake mediators, inbox/outbox test doubles, and assertion helpers.
- Source generators and AOT-friendly registration as an opt-in alternative to reflection-based discovery.
- Contract catalog CLI and JSON Schema export for envelope contract documentation and CI validation.
- Stricter analyzers (for example non-command inbox writes, processor enabled without a registered dispatcher).

### Orchestration

- Saga or process manager module with persisted instance state and correlation identifiers; no domain types in LiteBus assemblies.

## Compatibility

Reflection-based registration remains the default developer path. AOT and trimming work should stay opt-in and linker-friendly.

## Next

Read [Migration Guide v6](Migration-Guide-v6) to upgrade from v5, or [Contributing](Contributing) to help with future packages.
