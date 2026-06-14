# Migration Guide v6

Greenfield v6 replaces v5 writer APIs, module composition, and PostgreSQL schema v1. This guide covers **both** the original v6 break from v5 and the **pre-GA naming pass** documented under [Changelog](../Changelog.md) `## Unreleased`. Shipping libraries and `src/` already use v6 names; the tables below help **application code**, samples, and tests that still reference legacy identifiers from pre-rename package versions or copied v5 material.

**Related:** [API design](API-Design.md) (suffix taxonomy, CLR kind rules, inbox/outbox `Message` model), [v6 feature index](v6-Feature-Index.md), [Dependency graph](Dependency-Graph.md).

Historical upgrades: [Migration Guide v5](Migration-Guide-v5.md), [Migration Guide v4](Migration-Guide-v4.md).

---

## Greenfield v6 (from v5)

Adopt v6 as a fresh integration:

| Area | v5 | v6 |
| --- | --- | --- |
| Target framework | .NET 8/9 | `net10.0` only |
| Command scheduling | `ICommandScheduler.ScheduleAsync` | `IInbox.AcceptAsync` with `InboxAcceptItem` |
| Event publication (durable) | `IOutboxWriter.AddAsync` | `IOutbox.EnqueueAsync` with `OutboxEnqueueItem` |
| Module registration | Flat storage/dispatch registrars | Nested `AddInboxModule` / `AddOutboxModule` builders |
| PostgreSQL schema | Upgrade scripts from v5 | Schema **v1** greenfield (`GetCreateScript`; no in-place v5 upgrade) |
| Processors | Sequential legacy loops | Pipelined processors only |
| Registry | Process-wide `MessageRegistry` | One registry per `IModuleConfiguration` |
| Removed | `IEventPublisher`, `IIdempotentCommand`, v5 scheduler aliases | See [Changelog v6.0.0](../Changelog.md) |

Writer items use `*Metadata` for idempotency, visibility, trace, and tenant concerns. `InboxOptions`, `OutboxOptions`, `IInboxScheduler`, and `IOutboxScheduler` are removed.

### Existing PostgreSQL inbox/outbox databases

Schema v1 greenfield scripts create a tenant-scoped idempotency unique index on `(tenant_id, idempotency_key)` where `idempotency_key IS NOT NULL`. Deployments created before this index shape must run the manual migration once per table:

1. Normalize unscoped rows: `UPDATE <table> SET tenant_id = '' WHERE tenant_id IS NULL`.
2. Drop the legacy single-column idempotency unique index.
3. Create the composite unique index on `(tenant_id, idempotency_key)` with the same partial filter.

Embedded SQL: `Sql/inbox/v1/migrate_tenant_idempotency_index.sql` and `Sql/outbox/v1/migrate_tenant_idempotency_index.sql`. Running `ensure_indexes` on a fresh v1 schema applies the composite index directly. Coordinate with saga schema changes when inbox, outbox, and saga share one database.

Entity Framework Core model configuration maps the same composite index. Regenerate or alter EF migrations after upgrading store packages so application-owned migrations match the tenant-scoped shape.

---

## Pre-GA naming pass (complete in shipping libraries)

The rename pass is **complete** in shipping packages: `src/` contains no legacy identifiers from the tables below. Use the tables when upgrading **your** solution from v5, from pre-rename NuGet versions, or from copied samples that still use legacy names.

### Mediation and handlers

| Legacy (remove from apps) | v6 (keep in libraries) | Notes |
| --- | --- | --- |
| `MessageMediationRequest` with embedded `CancellationToken` | `MessageMediationRequest<TMessage, TResult>` | Pass `CancellationToken` only on `IMessageMediator.Mediate(..., cancellationToken)` |
| `MultipleCommandHandlerFoundException` | `MultipleHandlerFoundException` | Consolidated type in `LiteBus.Messaging.Abstractions` |
| `MultipleMessageHandlerFoundException` | `MultipleHandlerFoundException` | Same consolidation |
| `MultipleQueryHandlerFoundException` | `MultipleHandlerFoundException` | Same consolidation |

### In-process dispatch (module builders)

| Legacy | v6 |
| --- | --- |
| `UseInProcessDispatcher()` | `UseInProcessDispatch()` |

Both inbox and outbox in-process dispatch packages register through `UseInProcessDispatch()` on their respective module builders.

### Entity Framework Core storage

| Legacy | v6 |
| --- | --- |
| `UseEfCoreStorage(...)` | `UseEntityFrameworkCoreStorage(...)` |
| `EfCoreInboxStoreOptions` / `EfCoreOutboxStoreOptions` | `EntityFrameworkCoreInboxStoreOptions` / `EntityFrameworkCoreOutboxStoreOptions` |

### AWS SQS packages (NuGet IDs)

| Legacy package ID | v6 package ID |
| --- | --- |
| `LiteBus.Transport.AwsSqsSqs` | `LiteBus.Transport.AwsSqs` |
| `LiteBus.Inbox.Dispatch.AwsSqsSqs` | `LiteBus.Inbox.Dispatch.AwsSqs` |
| `LiteBus.Outbox.Dispatch.AwsSqsSqs` | `LiteBus.Outbox.Dispatch.AwsSqs` |
| `LiteBus.Inbox.Ingress.AwsSqsSqs` | `LiteBus.Inbox.Ingress.AwsSqs` |

Extension method names (`UseAwsSqsDispatch`, `UseAwsSqsIngress`) are unchanged.

### ASP.NET management bindings

| Legacy | v6 |
| --- | --- |
| `*QueryParameters` | `*QueryBinding` |
| `*PurgeParameters` | `*PurgeBinding` |

### Durable writer items (inbox/outbox symmetry)

| Legacy | v6 | Notes |
| --- | --- | --- |
| `OutboxEnqueueItem.Event` | `Message` | Durable vocabulary is message-centric |
| Outbox untyped `EventType` | `MessageType` | Aligns with `InboxReceipt.MessageType` |
| `InboxAcceptItems` / `OutboxEnqueueItems` | *(removed)* | Use static factories on `InboxAcceptItem` / `OutboxEnqueueItem` |

`OutboxEnqueueItem<TEvent>` keeps the `TEvent` type parameter at the CQRS layer.

### Event mediation settings

| Legacy | v6 |
| --- | --- |
| Nested settings bags on `EventMediationSettings` | `EventRoutingSettings`, `EventExecutionSettings`, `EventHandlerFilter` |

### Saga module extensions

| Legacy | v6 |
| --- | --- |
| `InboxModuleBuilderExtensions` (saga package) | `InboxModuleBuilderSagaExtensions` |
| `InboxModuleBuilderExtensions` (PostgreSQL saga) | `InboxModuleBuilderPostgreSqlSagaExtensions` |

### Testing doubles (`LiteBus.Testing`)

| Legacy | v6 | Notes |
| --- | --- | --- |
| `FakeCommandMediator`, `FakeQueryMediator`, other `Fake*` mediator/store/transport types in `LiteBus.Testing` | `TestCommandMediator`, `TestQueryMediator`, matching `Test*` names | Applies to **library test doubles** in the `LiteBus.Testing` package only |

**Not in scope:** sample **message** types in test projects (for example `FakeCommand`, `FakeParentCommand` under `tests/**/FakeCommand/` folders) are ordinary command fixtures used to exercise the mediation pipeline. They are unrelated to `LiteBus.Testing` and do not need renaming.

---

## Intentionally unchanged

- `SendAsync` / `PublishAsync` / `QueryAsync` on semantic mediators
- `IOutbox.EnqueueAsync` method name
- `OutboxEnqueueItem<TEvent>` type name and `TEvent` type parameter
- Granular package split (inbox vs outbox, per broker, per store)
- `Use*` registration pattern on module builders

---

## Application migration checklist

When upgrading a consumer solution, search application code, samples, and copied test helpers (not shipping library sources) for **legacy** identifiers from the tables above. In particular, replace:

- `UseInProcessDispatcher` (use `UseInProcessDispatch`)
- `UseEfCoreStorage` (use `UseEntityFrameworkCoreStorage`)
- `FakeCommandMediator`, `FakeQueryMediator`, and other legacy `LiteBus.Testing` `Fake*` doubles (use `Test*` names; do **not** rename unrelated test message fixtures such as `FakeCommand`)
- `*QueryParameters` / `*PurgeParameters` on public ASP.NET types (use `*Binding`)
- `item.Event` / untyped outbox `EventType` (use `Message` / `MessageType`)
- `MultipleCommandHandlerFoundException`, `MultipleMessageHandlerFoundException`, `MultipleQueryHandlerFoundException`
- NuGet or project references ending in `AwsSqsSqs` or `*.Aws` transport/dispatch/ingress IDs (use `*.AwsSqs` package IDs)

Current v6 names such as `MessageMediationRequest<TMessage, TResult>`, `UseInProcessDispatch`, `UseEntityFrameworkCoreStorage`, `LeaseRenewalRequest`, `SagaSaveItem<TState>`, `MessageErrorContext`, and `InboxAcceptMetadata.Immediate` are expected in shipping libraries.

Run `dotnet build` on your solution after applying renames.

---

## Next

- [Getting started](Getting-Started.md) — mediator and durable quickstart
- [Inbox](Inbox.md) / [Outbox](Outbox.md) — writer and processor guides
- [API design](API-Design.md) — suffix taxonomy and CLR kinds
