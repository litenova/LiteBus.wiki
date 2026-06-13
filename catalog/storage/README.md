# Storage axis capability catalog

Capabilities for durable message persistence: shared storage infrastructure, store roles, axis adapters, schema management, and transactional bindings. Dispatch, ingress, and processor loops are documented under other axes.

**Maturity legend**

| Tier | Meaning |
| --- | --- |
| GA | Production-ready; stable public contract |
| Beta | Shipped; exercise in non-critical paths first |
| Extension | Optional package on top of storage adapters |
| Planned | Documented on [Roadmap](../../Roadmap.md); not shipped |

## Capability index

| ID | Name | Maturity | Summary |
| --- | --- | --- | --- |
| [storage.postgresql.shared-infra](storage.postgresql.shared-infra.md) | PostgreSQL shared infrastructure | GA | Identifier quoting, advisory locks, idempotency helpers, work signals, transaction provider |
| [storage.efcore.shared-infra](storage.efcore.shared-infra.md) | EF Core shared infrastructure | GA | Provider-specific lease SQL, bulk updates, relational model helpers |
| [storage.postgresql.schema-management](storage.postgresql.schema-management.md) | PostgreSQL schema management | GA | DDL templates, `EnsureAsync` / `ValidateAsync`, host initializers, drift detection |
| [storage.role.append](storage.role.append.md) | Append store role | GA | Accept inbox commands and enqueue outbox events with idempotency |
| [storage.role.lease](storage.role.lease.md) | Lease store role | GA | Atomic claim of due rows for processor passes |
| [storage.role.state-writer](storage.role.state-writer.md) | State writer store role | GA | Persist completed, retry, and dead-letter outcomes |
| [storage.role.dead-letter](storage.role.dead-letter.md) | Dead-letter store role | GA | Manual replay of dead-lettered rows |
| [storage.role.retention](storage.role.retention.md) | Retention store role | GA | Delete aged terminal rows by effective completion time |
| [storage.role.diagnostics](storage.role.diagnostics.md) | Diagnostics store role | GA | Status counts and schema version metadata for operators |
| [storage.role.query-purge](storage.role.query-purge.md) | Query and purge store roles | GA | Filtered message queries and destructive purge |
| [storage.composite.processing-store](storage.composite.processing-store.md) | Processing composite store | GA | Lease + state writer roles used by processors |
| [storage.composite.operations-store](storage.composite.operations-store.md) | Operations composite store | GA | Dead-letter, retention, diagnostics, query, and purge for managers |
| [storage.transactional.writes](storage.transactional.writes.md) | Transactional store bindings | GA | Domain and messaging rows in one database transaction (PostgreSQL ambient/manual and EF interceptor paths) |
| [storage.postgresql.work-signal](storage.postgresql.work-signal.md) | PostgreSQL work signal | GA | `NOTIFY`-driven processor wake with poll fallback |
| [storage.inbox.adapter.postgresql](storage.inbox.adapter.postgresql.md) | Inbox PostgreSQL adapter | GA | Npgsql inbox store with all roles on one singleton |
| [storage.inbox.adapter.efcore](storage.inbox.adapter.efcore.md) | Inbox EF Core adapter | GA | `DbContext`-backed inbox store; app-owned migrations |
| [storage.inbox.adapter.inmemory](storage.inbox.adapter.inmemory.md) | Inbox InMemory adapter | GA | Thread-safe in-process inbox store for tests |
| [storage.outbox.adapter.postgresql](storage.outbox.adapter.postgresql.md) | Outbox PostgreSQL adapter | GA | Npgsql outbox store with all roles on one singleton |
| [storage.outbox.adapter.efcore](storage.outbox.adapter.efcore.md) | Outbox EF Core adapter | GA | `DbContext`-backed outbox store; app-owned migrations |
| [storage.outbox.adapter.inmemory](storage.outbox.adapter.inmemory.md) | Outbox InMemory adapter | GA | Thread-safe in-process outbox store for tests |
| [storage.efcore.schema-ownership](storage.efcore.schema-ownership.md) | EF Core schema ownership | GA | Model configuration helpers; LiteBus does not run EF migrations |

**Capability count:** 21

Each capability page documents:

- **Public surface** (Consumer contracts, Invocation, Registration, Configuration, Extension points) in place of legacy Entry APIs tables
- **Observability** with per-instrument detail where storage roles feed metrics or diagnostic probes
- **Test coverage** as one block per test method (Use case, Test kind, Description, Behavior, Expected outcome, Remarks) mapped to `tests/LiteBus.Storage*`, `tests/LiteBus.Inbox.Storage*`, and `tests/LiteBus.Outbox.Storage*`

## Related documentation

- [Architecture — Storage axis](../../Architecture.md#storage-axis)
- [Dependency graph — storage packages](../../Dependency-Graph.md)
- [PostgreSQL schema management](../../PostgreSQL-Schema-Management.md)
- [Transactional messaging writes](../../Transactional-Messaging-Writes.md)
- [Inbox EF Core storage](../../Inbox-EntityFrameworkCore-Storage.md)
- [Outbox EF Core storage](../../Outbox-EntityFrameworkCore-Storage.md)

## Layer map

```text
Layer 3  LiteBus.Storage.PostgreSql, LiteBus.Storage.EntityFrameworkCore
Layer 4  LiteBus.Inbox.Storage.*, LiteBus.Outbox.Storage.*
Layer 1  LiteBus.Inbox.Abstractions, LiteBus.Outbox.Abstractions (store interfaces)
```

Adapters register through parent module builders (`UsePostgreSqlStorage`, `UseEntityFrameworkCoreStorage`, `UseInMemoryStorage`) inside `AddInboxModule` / `AddOutboxModule`. One singleton store instance implements every role for that backend.
