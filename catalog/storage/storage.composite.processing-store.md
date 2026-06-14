# storage.composite.processing-store

- **ID**: `storage.composite.processing-store`
- **Name**: Processing composite store
- **Maturity**: GA
- **Summary**: Composite DI role combining lease and state writer interfaces for processor pipelines. Acceptance code uses `IInboxStore` and `IOutboxStore` directly, not this composite.

## What it does

| Composite | Extends | Primary consumers |
| --- | --- | --- |
| `IInboxProcessingStore` | `IInboxLeaseStore`, `IInboxStateWriter` | `PipelinedInboxProcessor`, lease renewal |
| `IOutboxProcessingStore` | `IOutboxLeaseStore`, `IOutboxStateWriter` | `PipelinedOutboxProcessor` |

Storage adapters register one singleton implementing all fine-grained roles. The same instance is exposed as processing composite, append store, and operations composite.

Note: Architecture diagrams sometimes group accept with processing for end-to-end flow; the composite interface intentionally excludes append to keep acceptance dependencies narrow.

## Public surface

### Consumer contracts

| Type | Role |
| --- | --- |
| `IInboxProcessingStore` | Inbox lease plus state writer composite |
| `IOutboxProcessingStore` | Outbox lease plus state writer composite |
| `IInboxLeaseStore`, `IInboxStateWriter` | Fine-grained inbox processing roles |
| `IOutboxLeaseStore`, `IOutboxStateWriter` | Fine-grained outbox processing roles |

### Invocation

| Method | Typical caller |
| --- | --- |
| `LeasePendingAsync` | Processor pass start |
| `PersistAsync` | Processor pass after dispatch |
| Fine-grained interfaces | Narrow dependencies inside processor internals |

### Registration

| Interface | Registration key |
| --- | --- |
| `IInboxProcessingStore` | Same singleton as `PostgreSqlInboxStore`, `EfCoreInboxStore`, `InMemoryInboxStore` |
| `IOutboxProcessingStore` | Same singleton as outbox store implementations |

Registered through parent `UsePostgreSqlStorage`, `UseEntityFrameworkCoreStorage`, or `UseInMemoryStorage`.

### Configuration

- Processor options (batch size, lease duration, poll interval) on inbox/outbox module builders.
- Store adapter options for schema, table, and connection behavior.

### Extension points

- Custom stores register one implementation for all roles; composite is a typing convenience only.
- Replacing lease without state writer (or vice versa) is not supported at runtime.

## Packages

Interfaces: `LiteBus.Inbox.Abstractions`, `LiteBus.Outbox.Abstractions`.

Implementations: all axis storage adapters (layer 4).

## Requires

- Storage module built under inbox or outbox parent module
- Dispatch adapter before processor enablement

## Invariants

- All roles on one instance share connection pool or DbContext factory semantics for the adapter.
- Composite is a typing convenience; behavior equals sum of lease and state writer roles.

## Non-goals

- Splitting lease and state across different databases
- Runtime plug-in replacement of one role without replacing the whole store

## Observability

| Meter | Instrument | Type | When observed | Tags | Storage coupling |
| --- | --- | --- | --- | --- | --- |
| `LiteBus.Inbox` | `litebus.inbox.processor.leases_acquired` | Counter | Rows claimed per pass | none | Lease role on composite |
| `LiteBus.Inbox` | `litebus.inbox.processor.succeeded` / `failed` / `dead_lettered` | Counter | Terminal persist outcomes | none | State writer role on composite |
| `LiteBus.Inbox` | `litebus.inbox.processor.persist_skipped` / `persist_rejected` | Counter | Lease lost during persist | State writer concurrency |
| `LiteBus.Inbox` | `litebus.inbox.processor.persist_failed` | Counter | Terminal persist threw after successful dispatch | State writer role on composite |
| `LiteBus.Outbox` | `litebus.outbox.processor.leases_acquired` | Counter | Rows claimed per pass | Lease role on composite |
| `LiteBus.Outbox` | `litebus.outbox.processor.published` / `failed` / `dead_lettered` | Counter | Terminal persist outcomes | State writer role on composite |
| `LiteBus.Outbox` | `litebus.outbox.processor.persist_skipped` / `persist_rejected` | Counter | Lease lost during persist | State writer concurrency |
| `LiteBus.Outbox` | `litebus.outbox.processor.persist_failed` | Counter | Terminal persist threw after successful publish | State writer role on composite |

See `storage.role.lease` and `storage.role.state-writer` for full instrument tables.

## Deep docs

- [Architecture — Composite store roles](../../Architecture.md#composite-store-roles)
- [Architecture — Storage axis](../../Architecture.md#storage-axis)

## Test coverage

### Covered

#### `PostgreSqlModuleRegistrationTests.AddPostgreSqlInboxStorage_ShouldRegisterWriterLeaseAndStateRoles`

- **Use case**: Register PostgreSQL inbox lease and state roles on one store
- **Test kind**: Integration (registration)
- **Description**: Module build resolves lease and state writer from same singleton
- **Behavior**: `AddPostgreSqlInboxStorage` module composition
- **Expected outcome**: Single instance backs append, lease, and state writer registrations
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlModuleRegistrationTests.AddPostgreSqlOutboxStorage_ShouldRegisterWriterLeaseAndStateRoles`

- **Use case**: Register PostgreSQL outbox lease and state roles on one store
- **Test kind**: Integration (registration)
- **Description**: Module build resolves outbox processing roles from same singleton
- **Behavior**: `AddPostgreSqlOutboxStorage` module composition
- **Expected outcome**: Single instance backs all outbox roles
- **Remarks**: Composite typing over one implementation

#### `EfCoreInboxStorageModuleTests.AddEfCoreInboxStorage_ShouldRegisterSingleStoreInstanceForAllRoles`

- **Use case**: EF inbox module registers single store for all roles
- **Test kind**: Unit (registration)
- **Description**: EF inbox module DI graph
- **Behavior**: `AddEfCoreInboxStorage` build
- **Expected outcome**: One `EfCoreInboxStore` instance for all role interfaces
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.UnitTests`

#### `EfCoreOutboxStorageModuleTests.AddEfCoreOutboxStorage_ShouldRegisterSingleStoreInstanceForAllRoles`

- **Use case**: EF outbox module registers single store for all roles
- **Test kind**: Unit (registration)
- **Description**: EF outbox module DI graph
- **Behavior**: `AddEfCoreOutboxStorage` build
- **Expected outcome**: One store instance for all role interfaces
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.UnitTests`

#### `InMemoryInboxStorageModuleTests.UseInMemoryStorage_ShouldRegisterAllStoreRoles`

- **Use case**: InMemory inbox registers all store roles
- **Test kind**: Unit (registration)
- **Description**: InMemory inbox module build
- **Behavior**: `UseInMemoryStorage` on inbox builder
- **Expected outcome**: All role interfaces resolve to one `InMemoryInboxStore`
- **Remarks**: `LiteBus.Inbox.Storage.InMemory.UnitTests`

#### `InMemoryOutboxStorageModuleTests.UseInMemoryStorage_ShouldRegisterAllStoreRoles`

- **Use case**: InMemory outbox registers all store roles
- **Test kind**: Unit (registration)
- **Description**: InMemory outbox module build
- **Behavior**: `UseInMemoryStorage` on outbox builder
- **Expected outcome**: All role interfaces resolve to one `InMemoryOutboxStore`
- **Remarks**: `LiteBus.Outbox.Storage.InMemory.UnitTests`

#### `PostgreSqlInboxEndToEndTests.ProcessPendingAsync_ShouldExecuteScheduledCommandThroughPostgreSqlStore`

- **Use case**: Processor E2E exercises lease and persist on PostgreSQL inbox
- **Test kind**: Integration
- **Description**: Full processor pass on PostgreSQL composite
- **Behavior**: Lease then dispatch then persist
- **Expected outcome**: Command completed through single store instance
- **Remarks**: Processing composite behavior E2E

#### `EfCoreInboxProcessorEndToEndTests.ProcessPendingAsync_ShouldExecuteScheduledCommandThroughEfCoreStore`

- **Use case**: Processor E2E exercises lease and persist on EF inbox
- **Test kind**: Integration
- **Description**: Full processor pass on EF store
- **Behavior**: Lease then dispatch then persist
- **Expected outcome**: Command completed through EF composite
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `PostgreSqlModuleRegistrationTests.SharedDataSource_inbox_and_outbox_modules_should_resolve_same_instance`

- **Use case**: Shared data source resolves same instance across modules
- **Test kind**: Integration (registration)
- **Description**: Inbox and outbox modules share `NpgsqlDataSource`
- **Behavior**: Co-located module registration with shared data source
- **Expected outcome**: Expected singleton semantics per axis; shared pool configuration
- **Remarks**: Connection pool co-location pattern

### Untested

- Runtime plug-in replacement of lease role without replacing entire store singleton.
- Split lease and state writer across different physical databases.

### Out-of-scope

- Append accept path through processing composite interface (acceptance uses append store directly).
- Operations composite roles on a different instance than processing composite.
