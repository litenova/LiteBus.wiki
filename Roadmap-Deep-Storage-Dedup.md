# Roadmap: deep storage dedup (`RelationalMessageStore<T>`)

**Priority:** High (maintainability)  
**Production tier:** Not shipped — internal refactor only; no consumer-facing API change when done correctly  
**Status:** Planned (post v6.0 Core GA)

## Summary

v6 introduced **folder-level** shared storage helpers under `src/LiteBus.Storage.EntityFrameworkCore/Stores/` and `src/LiteBus.Storage.PostgreSql/Stores/`. Inbox and outbox adapters still carry large, parallel implementations (`PostgreSqlInboxStore`, `PostgreSqlOutboxStore`, `EfCoreInboxStore`, `EfCoreOutboxStore`).

This roadmap item tracks a **deep dedup**: collapse the shared lease, persist, batch idempotency, and query paths into generic relational store cores, while axis-specific packages remain thin typed facades and public store interfaces stay unchanged.

## Problem

| Symptom | Impact |
| --- | --- |
| ~85% duplicated SQL/EF logic between inbox and outbox stores | Bug fixes and correctness changes (for example atomic `PersistAsync`) must land twice |
| Partial helper extraction only | `PostgreSqlBatchIdempotencyLookup` and `EfCoreBulkUpdateCapabilities` reduce duplication but do not unify the store orchestration |
| Initial storage helper phase (≥50% line reduction in EF+PG stores) not fully met | Technical debt remains; reviewers cannot trust “fix once” for storage semantics |
| Contract tests pass per adapter | Correctness is proven, but implementation drift risk grows with each broker or provider addition |

Deep dedup mirrors what v6 already did for processors in `LiteBus.Messaging/Processing/`: **one engine, two thin shells**.

## Goal

Introduce internal generic store cores (working names below) inside existing layer-3 packages — **no new NuGet package IDs**:

```text
LiteBus.Storage.PostgreSql/Stores/
  RelationalPostgreSqlMessageStore<TEnvelope, TRowMapper>
  (existing helpers: WorkSignal, batch idempotency, UUID parameters)

LiteBus.Storage.EntityFrameworkCore/Stores/
  RelationalEfCoreMessageStore<TEntity, TEnvelope, TMapper>
  (existing helpers: bulk update capabilities, provider-specific lease SQL)

LiteBus.Inbox.Storage.PostgreSql/   → thin PostgreSqlInboxStore facade
LiteBus.Outbox.Storage.PostgreSql/  → thin PostgreSqlOutboxStore facade
LiteBus.Inbox.Storage.EntityFrameworkCore/  → thin EfCoreInboxStore facade
LiteBus.Outbox.Storage.EntityFrameworkCore/ → thin EfCoreOutboxStore facade
```

Public surfaces (`IInboxStore`, `IOutboxStore`, `IInboxProcessingStore`, `IOutboxProcessingStore`, module builders, options types) **must not break**. Consumers continue to install the same adapter packages.

## Non-goals

- Merging inbox and outbox into one package or one table
- A `LiteBus.Storage.Core` meta-package (forbidden by v6 packaging policy)
- Changing persisted envelope field semantics or schema version
- InMemory store dedup beyond small shared helpers (InMemory stores are already small)
- SQL Server–specific storage adapters (separate roadmap item in [Roadmap](Roadmap.md))

## Design constraints

Follow [Dependency graph](Dependency-Graph.md) layer rules:

| Rule | Application |
| --- | --- |
| Layer 3 shared storage | Generic cores live in `LiteBus.Storage.PostgreSql` and `LiteBus.Storage.EntityFrameworkCore` only |
| Layer 4 adapters | Inbox/outbox storage packages reference layer 3; they supply axis-specific mappers and table options |
| Abstractions stay abstract | Store interfaces remain in `*.Abstractions`; mappers implement internal ports, not broker SDK types on public API |
| Tests prove behavior | `LiteBus.Storage.Testing` contract bases must pass unchanged; add concurrent persist and batch idempotency regressions if cores move |

## Proposed architecture

```mermaid
flowchart TB
  subgraph abstractions [Layer 1 abstractions]
    IInboxStore[IInboxStore / IInboxProcessingStore]
    IOutboxStore[IOutboxStore / IOutboxProcessingStore]
  end

  subgraph adapters [Layer 4 adapters thin facades]
    PgInbox[PostgreSqlInboxStore]
    PgOutbox[PostgreSqlOutboxStore]
    EfInbox[EfCoreInboxStore]
    EfOutbox[EfCoreOutboxStore]
  end

  subgraph shared [Layer 3 Stores folder]
    PgCore[RelationalPostgreSqlMessageStore TEnvelope]
    EfCore[RelationalEfCoreMessageStore TEntity TEnvelope]
    Helpers[BatchIdempotency WorkSignal BulkUpdate]
  end

  IInboxStore --> PgInbox
  IOutboxStore --> PgOutbox
  IInboxStore --> EfInbox
  IOutboxStore --> EfOutbox
  PgInbox --> PgCore
  PgOutbox --> PgCore
  EfInbox --> EfCore
  EfOutbox --> EfCore
  PgCore --> Helpers
  EfCore --> Helpers
```

### Port interfaces (internal)

Define small internal ports in layer 3, implemented by axis mappers in layer 4:

| Port | Responsibility |
| --- | --- |
| `IRelationalEnvelopeMapper<TEnvelope, TRead>` | Map row/entity ↔ envelope; status enum mapping |
| `IRelationalLeasePolicy` | Status names for in-flight, terminal transitions, lease column names |
| `IRelationalStoreOptions` | Table name, schema, tenant filter hooks |

PostgreSQL and EF paths share **orchestration** (lease batch, persist with owner guard, requeue, retention queries); they do not share SQL text or EF entity types.

## Phased delivery

### Phase 1 — PostgreSQL core (highest duplication)

1. Extract `RelationalPostgreSqlMessageStore<TEnvelope>` with lease, persist, add batch, requeue, diagnostics count.
2. Reduce `PostgreSqlInboxStore` and `PostgreSqlOutboxStore` to mapper + options wiring.
3. Run full `InboxStoreContractTests` and `OutboxStoreContractTests` on PostgreSQL adapters.
4. Target **≥50% line reduction** in the two PG store files (deferred from v6 integration).

**Estimate:** one focused PR; Docker PostgreSQL integration required in CI.

### Phase 2 — EF Core core

1. Extract `RelationalEfCoreMessageStore<TEntity, TEnvelope>` using existing `EfCoreBulkUpdateCapabilities` and lease SQL components.
2. Thin `EfCoreInboxStore` / `EfCoreOutboxStore`.
3. Extend concurrent persist contract tests to both axes after refactor.
4. Add **MySQL Pomelo concurrent lease contract** (optional P1 from [Test coverage matrix](internal/Test-Coverage-Matrix.md)) if Pomelo testcontainer is available.

**Estimate:** one PR; depends on Phase 1 patterns.

### Phase 3 — Documentation and graph

1. Update [Dependency graph](Dependency-Graph.md) with `Stores/` layout (deferred from v6 integration).
2. Cross-link from [Custom stores and dispatchers](Custom-Stores-and-Dispatchers.md) for adapter authors.
3. Note in [v6 GA sign-off](internal/v6-GA-Signoff.md) addendum when complete.

## Acceptance criteria

| Criterion | Measure |
| --- | --- |
| No public API breaks | Same NuGet IDs, interfaces, and module builder methods |
| Line reduction | ≥50% fewer lines in inbox+outbox PG store files; ≥40% in EF store files |
| Contract parity | All storage contract tests pass for InMemory, PostgreSQL, EF (PostgreSQL + SQL Server where applicable) |
| Correctness preserved | Atomic terminal persist (`lease_owner` + in-flight guard), batch idempotency, NOTIFY work signal unchanged |
| Single fix path | One change in relational core fixes both axes (demonstrate with a controlled bugfix or shared metric) |
| Layer compliance | No layer-4 adapter references from layer 3 except through generic parameters and internal mappers |

## Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| Generic abstraction leaks axis semantics | Keep status/terminal mapping in axis mappers; core only orchestrates |
| EF provider differences (SQL Server, MySQL, SQLite) | Keep provider-specific lease SQL in existing `Leasing/` folder; core delegates |
| Large PR hard to review | Ship Phase 1 (PG) and Phase 2 (EF) separately; no behavior change commits mixed with moves |
| Test flakiness during move | Run contract tests after each extraction step; avoid renaming public test hooks |

## Relationship to other work

| Item | Relationship |
| --- | --- |
| [Messaging/Processing dedup](Architecture.md) | Completed; same “folder not package” pattern |
| [Storage helpers phase](internal/Test-Coverage-Matrix.md) | Foundation for this roadmap; not a substitute |
| SQL Server storage adapters | Future packages; should consume relational EF core once it exists |

## When to schedule

Schedule after **v6.0 Core GA** tag. Do not block GA on this refactor: runtime behavior and contract tests already satisfy Core GA. Prioritize when:

- A second storage correctness fix would require duplicate edits in inbox and outbox stores, or
- A new storage provider (for example SQL Server) would copy a third large facade.

## Tracking

| Field | Value |
| --- | --- |
| Roadmap ID | `RM-STORAGE-DEDUP-01` |
| Priority | High |
| Owner | Platform / storage maintainers |
| Target release | v6.1 or v6.2 (TBD) |
| Matrix impact | Closes “shared store core” note in [v6 GA sign-off](internal/v6-GA-Signoff.md) |

## See also

- [Roadmap](Roadmap.md) — future work index
- [Custom stores and dispatchers](Custom-Stores-and-Dispatchers.md) — adapter author guide
- [PostgreSQL schema management](PostgreSQL-Schema-Management.md) — schema v1 invariants
- [Test coverage matrix](internal/Test-Coverage-Matrix.md) — storage regression rows
