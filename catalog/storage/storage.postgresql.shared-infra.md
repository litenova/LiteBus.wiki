# PostgreSQL shared infrastructure

- **ID**: `storage.postgresql.shared-infra`
- **Name**: PostgreSQL shared infrastructure
- **Maturity**: GA
- **Summary**: Layer-3 Npgsql helpers reused by inbox, outbox, and saga PostgreSQL adapters.

## What it does

`LiteBus.Storage.PostgreSql` centralizes PostgreSQL concerns that durable store adapters share: identifier quoting, table reference building, advisory locks for schema bootstrap, schema version metadata (`litebus_schema_versions`), idempotency batch lookups, work-signal primitives, ambient transaction typing, and timeout/configuration exceptions. Inbox and outbox storage packages depend on this assembly; applications do not reference it directly unless they implement custom PostgreSQL stores or ambient transaction providers.

## Public surface

### Consumer contracts

| Type | Role |
| --- | --- |
| `PostgreSqlIdentifier` | Safe quoting of schema, table, and index names |
| `PostgreSqlTableReference` | Qualified table name from store options |
| `PostgreSqlAdvisoryLockScope` | Session advisory locks for schema ensure |
| `PostgreSqlSchemaVersionStore` | Read/write table schema version metadata |
| `PostgreSqlIdempotencyResolution` / `PostgreSqlBatchIdempotencyLookup` | Shared idempotency SQL patterns |
| `PostgreSqlWorkSignal` | `LISTEN` / `NOTIFY` listener with poll fallback |
| `IPostgreSqlTransactionProvider` | Ambient connection and transaction for transactional writes |
| `TransactionalWriteMode` | Require active transaction vs allow immediate commit |
| `PostgreSqlDataSourceFactory` | Connection string to data source helper |
| `PostgreSqlSchemaInspector` | Column and index drift detection helpers |

### Invocation

| API | Typical caller |
| --- | --- |
| `PostgreSqlIdentifier.Quote` / `Qualify` | SQL rendering in axis stores |
| `PostgreSqlAdvisoryLockScope` | Schema `EnsureAsync` bootstrap |
| `PostgreSqlWorkSignal.WaitForWorkOrDelayAsync` | Processor background loops (via axis adapters) |
| `IPostgreSqlTransactionProvider` | Application middleware; read by transactional participants |

### Registration

- Not registered directly; types are consumed by layer-4 inbox/outbox PostgreSQL modules.
- `IPostgreSqlTransactionProvider` is application-owned and registered by host code when using ambient transactions.

### Configuration

| Option surface | Purpose |
| --- | --- |
| Store options schema/table names | Flow into `PostgreSqlTableReference` |
| `TransactionalWriteMode` on store options | Ambient participant policy |
| `IPostgreSqlSchemaLogger` | Optional ensure/validate logging |

### Extension points

- Applications implement `IPostgreSqlTransactionProvider` for ambient enlistment.
- Custom PostgreSQL store adapters may reuse identifier, idempotency, and work-signal types from this package.

## Packages

| Package | Layer |
| --- | --- |
| `LiteBus.Storage.PostgreSql` | 3 (shared storage infrastructure) |

## Requires

- `Npgsql` package
- No LiteBus domain packages (abstractions-only consumers are axis adapters at layer 4)

## Invariants

- SQL templates use `{{TokenName}}` placeholders rendered through `PostgreSqlSchemaScriptRenderer`.
- Advisory lock keys are component-scoped so inbox, outbox, and saga bootstrap do not deadlock each other.
- `IPostgreSqlTransactionProvider` is application-owned; LiteBus reads it, never opens domain transactions.

## Non-goals

- Does not implement inbox or outbox store roles (axis adapters do).
- Does not ship EF Core leasing SQL (see `storage.efcore.shared-infra`).
- Does not run EF or Marten migrations.

## Observability

| Signal | Source | Notes |
| --- | --- | --- |
| Schema ensure/validate logs | `IPostgreSqlSchemaLogger` | Optional hook; no OpenTelemetry meter in this package |
| Drift details | `PostgreSqlSchemaDriftException` | Surfaces to diagnostic checks and validate callers |
| Queue depth | `LiteBusInboxTelemetry.QueueDepthInstrumentName` / `LiteBusOutboxTelemetry.QueueDepthInstrumentName` | Indirect; populated by axis stores implementing diagnostics role |

No dedicated meters ship from `LiteBus.Storage.PostgreSql`.

## Deep docs

- [PostgreSQL schema management](../../PostgreSQL-Schema-Management.md)
- [Dependency graph — Storage.PostgreSql](../../Dependency-Graph.md)
- [Transactional messaging writes](../../Transactional-Messaging-Writes.md)

## Test coverage

### Covered

#### `PostgreSqlIdentifierTests.Quote_ShouldEscapeEmbeddedQuotes`

- **Use case**: Quote embedded quotes in identifiers
- **Test kind**: Unit
- **Description**: Identifier containing double quotes
- **Behavior**: `PostgreSqlIdentifier.Quote`
- **Expected outcome**: Escaped quoted identifier safe for SQL
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlIdentifierTests.Qualify_ShouldReturnQuotedSchemaAndTable`

- **Use case**: Build qualified schema.table names
- **Test kind**: Unit
- **Description**: Schema and table name pair
- **Behavior**: `Qualify`
- **Expected outcome**: `"schema"."table"` form
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlIdentifierTests.StableHash_ShouldBeDeterministicForSameInput`

- **Use case**: Deterministic stable hash for lock keys
- **Test kind**: Unit
- **Description**: Same input hashed twice
- **Behavior**: `StableHash`
- **Expected outcome**: Identical hash values
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlIdentifierTests.IndexName_ShouldTrimOverlongIdentifiers`

- **Use case**: Trim overlong PostgreSQL index names
- **Test kind**: Unit
- **Description**: Index name exceeding PostgreSQL limit
- **Behavior**: `IndexName`
- **Expected outcome**: Trimmed name within limit
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlAdvisoryLockScopeTests.CreateLockKeys_ShouldUseIndependentHashesForEachPart`

- **Use case**: Independent advisory lock key parts
- **Test kind**: Unit
- **Description**: Lock key from multi-part input
- **Behavior**: `CreateLockKeys`
- **Expected outcome**: Distinct keys per component part
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlAdvisoryLockScopeTests.CreateLockKeys_ShouldBeDeterministicForSameInput`

- **Use case**: Deterministic advisory lock keys
- **Test kind**: Unit
- **Description**: Same input produces same keys
- **Behavior**: `CreateLockKeys`
- **Expected outcome**: Identical lock keys on repeat
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlAdvisoryLockScopeTests.CreateLockKeys_ShouldDifferForDifferentInputs`

- **Use case**: Different inputs yield different lock keys
- **Test kind**: Unit
- **Description**: Two distinct lock inputs
- **Behavior**: `CreateLockKeys`
- **Expected outcome**: Different key pairs
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlTableReferenceTests.Create_exposes_schema_and_table_names`

- **Use case**: Table reference exposes schema and table
- **Test kind**: Unit
- **Description**: Create reference from explicit names
- **Behavior**: `PostgreSqlTableReference.Create`
- **Expected outcome**: Schema and table properties set
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlTableReferenceTests.ForStore_reads_names_from_options`

- **Use case**: Table reference reads store options
- **Test kind**: Unit
- **Description**: Build reference from inbox/outbox store options
- **Behavior**: `ForStore`
- **Expected outcome**: Names match options
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlTableReferenceTests.ForMetadata_reads_metadata_names_from_options`

- **Use case**: Metadata table names from options
- **Test kind**: Unit
- **Description**: Metadata table reference from options
- **Behavior**: `ForMetadata`
- **Expected outcome**: Metadata schema and table names match options
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlTableReferenceTests.Create_rejects_blank_identifiers`

- **Use case**: Reject blank schema or table identifiers
- **Test kind**: Unit
- **Description**: Blank schema or table name
- **Behavior**: `Create` with invalid input
- **Expected outcome**: Argument exception thrown
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlSchemaInspectorTests.InferVersionFromColumns_returns_zero_when_no_version_columns_exist`

- **Use case**: Infer schema version zero when no version columns
- **Test kind**: Unit
- **Description**: Empty column set
- **Behavior**: `InferVersionFromColumns`
- **Expected outcome**: Version 0
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlSchemaInspectorTests.InferVersionFromColumns_returns_highest_matching_version`

- **Use case**: Infer highest matching schema version
- **Test kind**: Unit
- **Description**: Column set matching v1 layout
- **Behavior**: `InferVersionFromColumns`
- **Expected outcome**: Version 1 inferred
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlSchemaInspectorTests.InferVersionFromColumns_stops_at_first_missing_column_group`

- **Use case**: Stop version inference at first missing column group
- **Test kind**: Unit
- **Description**: Partial column set between versions
- **Behavior**: `InferVersionFromColumns`
- **Expected outcome**: Stops at highest complete version group
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlSchemaInspectorTests.ValidateRequiredColumns_reports_missing_columns`

- **Use case**: Report missing required columns
- **Test kind**: Unit
- **Description**: Column list missing required names
- **Behavior**: `ValidateRequiredColumns`
- **Expected outcome**: Missing column names returned
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlSchemaInspectorTests.ValidateRequiredColumns_returns_empty_when_all_columns_exist`

- **Use case**: Validate succeeds when all columns exist
- **Test kind**: Unit
- **Description**: Full v1 column set present
- **Behavior**: `ValidateRequiredColumns`
- **Expected outcome**: Empty missing list
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlStorageUtilityTests.CreateFromConnectionString_ShouldReturnDataSource`

- **Use case**: Create data source from connection string
- **Test kind**: Unit
- **Description**: Valid connection string
- **Behavior**: `PostgreSqlDataSourceFactory.CreateFromConnectionString`
- **Expected outcome**: Non-null `NpgsqlDataSource`
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlStorageUtilityTests.CreateFromConnectionString_WhenConnectionStringMissing_ShouldThrow`

- **Use case**: Throw when connection string missing
- **Test kind**: Unit
- **Description**: Null or empty connection string
- **Behavior**: Factory create
- **Expected outcome**: Configuration exception
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlStorageUtilityTests.SchemaSqlPaths_ShouldExposeCanonicalFiles`

- **Use case**: Expose canonical embedded SQL path constants
- **Test kind**: Unit
- **Description**: Read SQL path constants
- **Behavior**: `PostgreSqlSchemaSqlPaths` / inbox/outbox variants
- **Expected outcome**: Non-empty canonical path strings
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlTransactionalParticipantTests.InboxParticipant_should_throw_when_provider_inactive_and_require_active`

- **Use case**: Require active transaction when policy set (inbox)
- **Test kind**: Unit
- **Description**: Inactive ambient provider with require policy
- **Behavior**: Resolve inbox transactional participant
- **Expected outcome**: Exception thrown
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlTransactionalParticipantTests.OutboxParticipant_should_throw_when_provider_inactive_and_require_active`

- **Use case**: Require active transaction when policy set (outbox)
- **Test kind**: Unit
- **Description**: Inactive ambient provider for outbox
- **Behavior**: Resolve outbox transactional participant
- **Expected outcome**: Exception thrown
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlTransactionalParticipantTests.InboxParticipant_should_fallback_to_singleton_when_allow_immediate_commit`

- **Use case**: Fallback to singleton when immediate commit allowed (inbox)
- **Test kind**: Unit
- **Description**: Allow immediate commit with inactive provider
- **Behavior**: Resolve inbox participant
- **Expected outcome**: Singleton store returned
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlTransactionalParticipantTests.OutboxParticipant_should_fallback_to_singleton_when_allow_immediate_commit`

- **Use case**: Fallback to singleton when immediate commit allowed (outbox)
- **Test kind**: Unit
- **Description**: Allow immediate commit for outbox
- **Behavior**: Resolve outbox participant
- **Expected outcome**: Singleton store returned
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlStorageExceptionTests.PostgreSqlStorageConfigurationException_exposes_message`

- **Use case**: Configuration exception carries message
- **Test kind**: Unit
- **Description**: Construct configuration exception
- **Behavior**: Read `Message`
- **Expected outcome**: Message preserved
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlStorageExceptionTests.PostgreSqlStorageTimeoutException_exposes_message`

- **Use case**: Timeout exception carries message
- **Test kind**: Unit
- **Description**: Construct timeout exception
- **Behavior**: Read `Message`
- **Expected outcome**: Message preserved
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

### Untested

- Custom `IPostgreSqlSchemaLogger` implementations beyond default logging.
- In-place schema upgrade from legacy LiteBus table layouts (v6 ships version 1 only).
- Work-signal listener behavior under sustained PostgreSQL failover (reconnect covered in adapter-specific tests).

### Out-of-scope

- Raw SQL Server, Cosmos DB, DynamoDB, or Oracle store adapters.
- Cross-axis single-table inbox and outbox storage.
- Built-in multi-region replication or active-active storage (database infrastructure).
