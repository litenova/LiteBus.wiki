# PostgreSQL schema management

- **ID**: `storage.postgresql.schema-management`
- **Name**: PostgreSQL schema management
- **Maturity**: GA
- **Summary**: Version-1 DDL templates, `EnsureAsync` / `ValidateAsync`, startup initializers, and drift detection for PostgreSQL durable stores.

## What it does

`PostgreSqlSchemaManager` (internal) drives schema version 1 bootstrap and validation for inbox, outbox, and shared metadata tables. Component packages (`PostgreSqlInboxSchema`, `PostgreSqlOutboxSchema`) supply embedded SQL, `GetCreateScript` rendering for custom object names, optional `IStartupTask` initializers, and `IDiagnosticCheck` probes. Table schema version (physical columns) is separate from per-row contract version (message payload shape).

## Public surface

### Consumer contracts

| Type | Role |
| --- | --- |
| `PostgreSqlInboxSchema` / `PostgreSqlOutboxSchema` | Ensure, validate, get create script |
| `PostgreSqlInboxSchemaInitializer` / `PostgreSqlOutboxSchemaInitializer` | Host startup tasks |
| `PostgreSqlInboxSchemaDiagnosticCheck` / `PostgreSqlOutboxSchemaDiagnosticCheck` | Schema validation probes |
| `PostgreSqlSchemaSqlPaths` / `PostgreSqlInboxSchemaSqlPaths` | SQL file catalog constants |
| `PostgreSqlSchemaDriftException` | Drift details for operators |

### Invocation

| Method | Typical caller |
| --- | --- |
| `EnsureAsync` | Startup initializers, manual bootstrap |
| `ValidateAsync` | Startup validation, diagnostic checks, CI probes |
| `GetCreateScript` | DBA copy-paste, migration tooling owned by application |
| `CreateIfNotExistsAsync` | Delegates to `EnsureAsync` |

### Registration

- `EnsureSchemaCreationOnStartup()` / `ValidateSchemaCreationOnStartup()` on PostgreSQL module builders.
- `DisableSchemaInitialization()` suppresses startup task registration.
- Diagnostic checks register through module manifest when schema validation enabled.

### Configuration

| Option surface | Purpose |
| --- | --- |
| `PostgreSqlInboxStoreOptions` / `PostgreSqlOutboxStoreOptions` | Schema name, table name, index names for script rendering |
| `EnsureSchemaCreationOnStartup()` | Register `IStartupTask` that calls `EnsureAsync` |
| `ValidateSchemaCreationOnStartup()` | Register validate-only or post-ensure validation |
| `IPostgreSqlSchemaLogger` | Optional logging hook for ensure/validate lines |

### Extension points

- Applications copy canonical SQL from embedded resources; no Flyway/Liquibase package ships.
- Custom object names flow through store options into `GetCreateScript` rendering.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Storage.PostgreSql` | Metadata table, locks, drift exceptions |
| `LiteBus.Inbox.Storage.PostgreSql` | Inbox v1 create and index scripts |
| `LiteBus.Outbox.Storage.PostgreSql` | Outbox v1 create and index scripts |

## Requires

- `NpgsqlDataSource` or connection string via `UseDataSource` / `UseConnectionString`
- PostgreSQL database (v6 ships schema version 1 only; no in-place v5 upgrade)

## Invariants

- Runtime loads embedded SQL resources; loose `sql/` files in the NuGet package are for DBA copy-paste only.
- `EnsureAsync` uses advisory locks; concurrent startup waits up to two minutes for another session to finish.
- `ValidateAsync` throws `PostgreSqlSchemaDriftException` when version or required columns/indexes mismatch.
- Greenfield v6 adoption drops legacy LiteBus tables and applies v1 scripts.

## Non-goals

- No Flyway/Liquibase integration package (applications copy canonical SQL).
- No multi-version upgrade loop beyond shipped v1 scripts.
- EF Core schema creation (application-owned migrations; see `storage.efcore.schema-ownership`).

## Observability

| Probe | Source | Purpose |
| --- | --- | --- |
| `inbox.postgresql.schema` | `PostgreSqlInboxSchemaDiagnosticCheck` | Validate inbox table version, columns, indexes |
| `outbox.postgresql.schema` | `PostgreSqlOutboxSchemaDiagnosticCheck` | Validate outbox table version, columns, indexes |

| Signal | Source | Notes |
| --- | --- | --- |
| Ensure/validate log lines | `IPostgreSqlSchemaLogger` | Optional hook; no OpenTelemetry meter |
| Schema info API | `GetSchemaInfoAsync` on diagnostics store | Reports expected version 1 and configured object names |
| Queue depth | `litebus.inbox.queue.depth` / `litebus.outbox.queue.depth` | Unrelated to DDL; unchanged by schema bootstrap |

Management endpoints expose schema metadata through manager APIs backed by diagnostics store.

## Deep docs

- [PostgreSQL schema management](../../PostgreSQL-Schema-Management.md)
- [Architecture — Storage axis](../../Architecture.md#storage-axis)

## Test coverage

### Covered

#### `PostgreSqlInboxSchemaTests.EnsureAsync_ShouldCreateSchemaAndBeIdempotent`

- **Use case**: Inbox ensure creates schema idempotently
- **Test kind**: Integration
- **Description**: Call `EnsureAsync` twice on empty database
- **Behavior**: First call creates objects; second call succeeds without error
- **Expected outcome**: Inbox table and indexes exist; no duplicate-object failure
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxSchemaTests.EnsureAsync_ShouldHandleConcurrentBootstrap`

- **Use case**: Inbox concurrent bootstrap under advisory lock
- **Test kind**: Integration
- **Description**: Parallel `EnsureAsync` from multiple tasks
- **Behavior**: Advisory lock serializes bootstrap
- **Expected outcome**: All callers succeed; single schema created
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxSchemaTests.ValidateAsync_ShouldThrowWhenTableIsMissing`

- **Use case**: Inbox validate throws when table missing
- **Test kind**: Integration
- **Description**: `ValidateAsync` on database without inbox table
- **Behavior**: Validation against empty schema
- **Expected outcome**: `PostgreSqlSchemaDriftException` thrown
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxSchemaTests.CreateIfNotExistsAsync_ShouldDelegateToEnsureAsync`

- **Use case**: Inbox create-if-not-exists delegates to ensure
- **Test kind**: Integration
- **Description**: `CreateIfNotExistsAsync` on empty database
- **Behavior**: Delegates to ensure path
- **Expected outcome**: Same objects as `EnsureAsync`
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxSchemaTests.EnsureAsync_ShouldCreateSchemaAndBeIdempotent`

- **Use case**: Outbox ensure creates schema idempotently
- **Test kind**: Integration
- **Description**: Call `EnsureAsync` twice on empty database
- **Behavior**: First call creates objects; second call succeeds
- **Expected outcome**: Outbox table and indexes exist
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxSchemaTests.EnsureAsync_ShouldHandleConcurrentBootstrap`

- **Use case**: Outbox concurrent bootstrap under advisory lock
- **Test kind**: Integration
- **Description**: Parallel outbox `EnsureAsync`
- **Behavior**: Advisory lock serializes bootstrap
- **Expected outcome**: All callers succeed
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxSchemaTests.ValidateAsync_ShouldThrowWhenTableIsMissing`

- **Use case**: Outbox validate throws when table missing
- **Test kind**: Integration
- **Description**: `ValidateAsync` without outbox table
- **Behavior**: Validation against empty schema
- **Expected outcome**: Drift exception thrown
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxSchemaTests.CreateIfNotExistsAsync_ShouldDelegateToEnsureAsync`

- **Use case**: Outbox create-if-not-exists delegates to ensure
- **Test kind**: Integration
- **Description**: `CreateIfNotExistsAsync` on empty database
- **Behavior**: Delegates to ensure path
- **Expected outcome**: Same objects as `EnsureAsync`
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaHostingTests.InboxSchemaInitializer_WhenEnabled_ShouldCreateSchemaOnStartup`

- **Use case**: Inbox schema initializer creates on startup when enabled
- **Test kind**: Integration
- **Description**: Host with ensure-on-startup enabled
- **Behavior**: Run startup task
- **Expected outcome**: Inbox schema exists after host start
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaHostingTests.InboxSchemaInitializer_WhenValidateOnly_ShouldValidateWithoutEnsure`

- **Use case**: Inbox validate-only startup without ensure
- **Test kind**: Integration
- **Description**: Validate-only flag with pre-created schema
- **Behavior**: Startup validation task
- **Expected outcome**: Validation passes without creating objects
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaHostingTests.InboxSchemaInitializer_WhenDisabled_ShouldNotCreateSchemaOnStartup`

- **Use case**: Inbox initializer skipped when disabled
- **Test kind**: Integration
- **Description**: Schema initialization disabled on module builder
- **Behavior**: Host startup without ensure task
- **Expected outcome**: No schema created automatically
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaHostingTests.InboxSchemaInitializer_WhenValidationEnabled_ShouldValidateAfterEnsure`

- **Use case**: Inbox validate after ensure when both enabled
- **Test kind**: Integration
- **Description**: Ensure then validate on startup
- **Behavior**: Sequential startup tasks
- **Expected outcome**: Schema created and validation passes
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaHostingTests.OutboxSchemaInitializer_WhenEnabled_ShouldCreateSchemaOnStartup`

- **Use case**: Outbox schema initializer creates on startup when enabled
- **Test kind**: Integration
- **Description**: Host with outbox ensure-on-startup
- **Behavior**: Run startup task
- **Expected outcome**: Outbox schema exists after host start
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaHostingTests.OutboxSchemaInitializer_WhenValidateOnly_ShouldValidateWithoutEnsure`

- **Use case**: Outbox validate-only startup without ensure
- **Test kind**: Integration
- **Description**: Validate-only with pre-created outbox schema
- **Behavior**: Startup validation task
- **Expected outcome**: Validation passes without ensure
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaHostingTests.OutboxSchemaInitializer_WhenDisabled_ShouldNotCreateSchemaOnStartup`

- **Use case**: Outbox initializer skipped when disabled
- **Test kind**: Integration
- **Description**: Schema initialization disabled
- **Behavior**: Host startup without ensure task
- **Expected outcome**: No outbox schema created automatically
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaHostingTests.SchemaInitializer_SecondRun_ShouldRemainIdempotent`

- **Use case**: Second initializer run remains idempotent
- **Test kind**: Integration
- **Description**: Run schema initializer twice across host restarts
- **Behavior**: Second ensure/validate cycle
- **Expected outcome**: No errors; schema unchanged
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlModuleRegistrationTests.DisableSchemaInitialization_OnInboxStorage_ShouldNotRegisterSchemaInitializer`

- **Use case**: Disable inbox schema initialization on module builder
- **Test kind**: Unit
- **Description**: `DisableSchemaInitialization()` on inbox PostgreSQL builder
- **Behavior**: Inspect host manifest
- **Expected outcome**: No inbox schema startup task registered
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlModuleRegistrationTests.DisableSchemaInitialization_OnOutboxStorage_ShouldNotRegisterSchemaInitializer`

- **Use case**: Disable outbox schema initialization on module builder
- **Test kind**: Unit
- **Description**: `DisableSchemaInitialization()` on outbox PostgreSQL builder
- **Behavior**: Inspect host manifest
- **Expected outcome**: No outbox schema startup task registered
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaScriptTests.InboxGetCreateScript_ShouldIncludeCurrentVersionObjects`

- **Use case**: Inbox create script includes v1 objects
- **Test kind**: Unit
- **Description**: Render inbox DDL with default options
- **Behavior**: `GetCreateScript`
- **Expected outcome**: Script contains table, indexes, and metadata references for v1
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaScriptTests.OutboxGetCreateScript_ShouldIncludeCurrentVersionObjects`

- **Use case**: Outbox create script includes v1 objects
- **Test kind**: Unit
- **Description**: Render outbox DDL with default options
- **Behavior**: `GetCreateScript`
- **Expected outcome**: Script contains table, indexes, and topic index for v1
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaDriftTests.InboxValidateAsync_WhenRequiredColumnMissing_ShouldThrowWithMissingColumns`

- **Use case**: Drift when inbox column missing
- **Test kind**: Integration
- **Description**: Inbox table missing required column
- **Behavior**: `ValidateAsync`
- **Expected outcome**: Drift exception lists missing columns
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaDriftTests.OutboxValidateAsync_WhenRequiredColumnMissing_ShouldThrowWithMissingColumns`

- **Use case**: Drift when outbox column missing
- **Test kind**: Integration
- **Description**: Outbox table missing required column
- **Behavior**: `ValidateAsync`
- **Expected outcome**: Drift exception lists missing columns
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaDriftTests.InboxValidateAsync_WhenRequiredIndexMissing_ShouldThrowWithMissingIndexes`

- **Use case**: Drift when inbox index missing
- **Test kind**: Integration
- **Description**: Inbox table without required index
- **Behavior**: `ValidateAsync`
- **Expected outcome**: Drift exception lists missing indexes
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlSchemaDriftTests.OutboxValidateAsync_WhenRequiredIndexMissing_ShouldThrowWithMissingIndexes`

- **Use case**: Drift when outbox index missing
- **Test kind**: Integration
- **Description**: Outbox table without required index
- **Behavior**: `ValidateAsync`
- **Expected outcome**: Drift exception lists missing indexes
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

### Untested

- Standalone schema drift CLI (validation exists via `ValidateAsync` and diagnostic checks only).
- Automatic in-place upgrade from v5 LiteBus tables to v6 version 1.
- Flyway or Liquibase packaging beyond embedded SQL copy-paste.

### Out-of-scope

- EF Core `EnsureCreated` or LiteBus-driven EF migrations.
- Cross-axis single physical table for inbox and outbox.
- EF migration templates shipped inside NuGet packages.
