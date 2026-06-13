# PostgreSQL saga storage

- **ID**: `saga.postgresql-storage`
- **Name**: PostgreSQL saga storage
- **Maturity**: Extension
- **Summary**: Production `ISagaStore` backed by PostgreSQL with schema bootstrap and optimistic locking.

## What it does

`PostgreSqlSagaStore` persists saga instances in `litebus_saga_instances` by default (configurable schema and table name). Primary key is tenant-scoped: `correlation_id`, `saga_type` (saga definition id), and `tenant_id`. State is JSON in `state_json`; `optimistic_lock_version` supports concurrent updates.

`UsePostgreSqlSagaStorage(configure)` on `InboxModuleBuilder` registers `PostgreSqlSagaModule`, replaces the default in-memory store, and can wire `NpgsqlDataSource` or connection string helpers through `PostgreSqlSagaModuleBuilder`.

Schema version **1** ships embedded SQL. `EnsureSchemaCreationOnStartup` defaults to `true` via `PostgreSqlSagaStoreOptions`. Schema bootstrap shares the `PostgreSqlSchemaManager` rail with inbox and outbox when co-located in one database.

## Public surface

### `InboxModuleBuilder.UsePostgreSqlSagaStorage`

Compose-time extension on inbox module builder. Registers `PostgreSqlSagaModule`, sets store marker, optional startup schema task. Call after or alongside `EnableSaga()`.

### `PostgreSqlSagaModuleBuilder`

Configures `NpgsqlDataSource`, connection string, and `PostgreSqlSagaStoreOptions` (schema name, table name, ensure/validate flags).

### `PostgreSqlSagaStoreOptions`

- **`SchemaName`** — default `public`.
- **`TableName`** — default `litebus_saga_instances`.
- **`EnsureSchemaCreationOnStartup`** — default `true`.
- **`ValidateSchemaCreationOnStartup`** — optional drift check on startup.

### `PostgreSqlSagaStore`

Production `ISagaStore` implementation. Uses parameterized SQL for load, insert, update, complete, query, and purge.

### `PostgreSqlSagaSchema.EnsureAsync` / `ValidateAsync`

Schema bootstrap and validation helpers used by startup task and unit tests.

## Packages

- `LiteBus.Saga.Storage.PostgreSql`
- `LiteBus.Storage.PostgreSql` (shared schema infrastructure)

## Requires

- `saga.inbox-integration`
- `saga.store`
- PostgreSQL database (often shared with inbox/outbox)
- `Npgsql` data source configuration

## Invariants

- Optimistic updates compare `optimistic_lock_version` on save and complete.
- `tenant_id` column participates in primary key (null tenant uses consistent null key semantics).
- Saga schema is separate from inbox message rows; not one transaction with inbox terminal update in v6.

## Non-goals

- EF Core saga adapter is not shipped.
- Does not migrate legacy saga schemas automatically beyond shipped v1 scripts.
- Does not encrypt state JSON at rest (see payload encryption on inbox/outbox axis for message payloads).

## Observability

No dedicated PostgreSQL saga meters in v6.

**What to use instead**

- Monitor `litebus_saga_instances` (or configured table) row growth.
- Run `QueryAsync` / `PurgeAsync` for retention and support tooling.
- Coordinate schema startup tasks with inbox/outbox when sharing one database (host manifest startup tasks).

## Deep docs

- [Saga — Durability model](../../Saga.md)
- [Saga — Store API and options](../../Saga.md)
- [Cookbook: Inbox saga with PostgreSQL](../../Cookbook-and-Scenarios.md)

## Test coverage

### Covered use cases

#### `PostgreSqlSagaSchemaTests.EnsureAsync_ShouldCreateSagaSchema`

- **Use case**: Schema ensure creates tables required by `PostgreSqlSagaStore`.
- **Test kind**: Unit
- **Description**: `PostgreSqlSagaSchema.EnsureAsync` then `ValidateAsync` on live container.
- **Behavior**: Embedded v1 DDL applied to unique table name.
- **Expected outcome**: Validate succeeds without exception.
- **Remarks**: `tests/LiteBus.Saga.Storage.PostgreSql.UnitTests`.

#### `PostgreSqlSagaInboxEndToEndTests.ProcessPendingAsync_with_EnableSaga_should_persist_state_in_postgresql`

- **Use case**: Full composition persists saga row through PostgreSQL store.
- **Test kind**: Integration
- **Description**: `UsePostgreSqlSagaStorage` with shared test data source.
- **Behavior**: Hook save after in-process dispatch.
- **Expected outcome**: Load returns expected state from PostgreSQL.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_two_workflow_steps_should_advance_single_saga_instance`

- **Use case**: PostgreSQL optimistic version column advances across workflow steps.
- **Test kind**: Integration
- **Description**: Direct table read asserts `optimistic_lock_version == 2`.
- **Behavior**: Two hook-mediated saves.
- **Expected outcome**: Single row; JSON contains expected flags.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_when_capture_fails_compensation_should_restore_prior_saga_state`

- **Use case**: PostgreSQL store retains prior version when handler fails before hook save.
- **Test kind**: Integration
- **Description**: Version stays at 1 after failed capture; compensation bumps to 2.
- **Behavior**: Load/save through hook only on successful dispatch.
- **Expected outcome**: State JSON reflects compensation.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_parallel_workers_should_preserve_single_saga_version_increment`

- **Use case**: PostgreSQL row-level optimistic locking under concurrent hook saves.
- **Test kind**: Integration
- **Description**: Table read matches in-memory loaded version after race.
- **Behavior**: Concurrent processors with delayed handler.
- **Expected outcome**: `optimistic_lock_version <= 2`; single row.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaStoreConnectionTests.SaveAndLoad_under_load_should_not_exhaust_connection_pool`

- **Use case**: Direct store usage releases connections under repeated load.
- **Test kind**: Integration
- **Description**: 40 save/load iterations with `MaxPoolSize = 4`.
- **Behavior**: Direct `PostgreSqlSagaStore` API (bypasses hook).
- **Expected outcome**: Counter reaches 40 without pool errors.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Schema startup task runs before inbox processor in hosted app | Yes | Tests call `EnsureAsync` manually | Integration | Medium |
| `ValidateAsync` detects schema drift on startup | Yes | Only happy-path validate after ensure | Integration | Low |
| Tenant-scoped primary key behavior with non-null tenant | Yes | All tests use null tenant column | Integration | Medium |
| `QueryAsync` / `PurgeAsync` against PostgreSQL store | Yes | No direct API tests | Unit | Medium |

### Out-of-scope use cases

- EF Core saga adapter.
- Legacy schema migration beyond shipped v1 scripts.
- Encryption of state JSON at rest.
