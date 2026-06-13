# Outbox PostgreSQL adapter

- **ID**: `storage.outbox.adapter.postgresql`
- **Name**: Outbox PostgreSQL adapter
- **Maturity**: GA
- **Summary**: Npgsql-backed outbox store implementing every outbox store role on one singleton, with topic index, schema initializer, NOTIFY work signal, and transactional enqueue.

## What it does

`PostgreSqlOutboxStore` maps `OutboxEnvelope` to version 1 outbox table including `topic` and routing metadata. Registration via `UsePostgreSqlStorage` on `OutboxModuleBuilder`.

Default table: `public.litebus_outbox_messages`. Shares `LiteBus.Storage.PostgreSql` primitives with inbox adapter.

## Public surface

### Consumer contracts

| Type | Role |
| --- | --- |
| `IOutboxStore` / `IOutboxLeaseStore` / `IOutboxStateWriter` | Enqueue, lease, terminal updates |
| `IOutboxOperationsStore` / `IOutboxProcessingStore` | Composite processing and operations |
| `IOutboxDiagnosticsStore` / `IOutboxRetentionStore` / `IOutboxDeadLetterStore` | Diagnostics, retention, dead letter |
| `ITransactionalOutboxStore` | Transactional enqueue on active Npgsql connection |
| `PostgreSqlOutboxStore` | Concrete singleton implementation |
| `PostgreSqlOutboxSchema` | Ensure, validate, get create script |

### Invocation

| Method | Typical caller |
| --- | --- |
| `IOutboxStore.EnqueueAsync` | `IOutbox.EnqueueAsync`, domain handlers |
| `IOutboxLeaseStore.LeasePendingAsync` | Outbox processor background service |
| `IOutboxDiagnosticsStore.GetStatusCountsAsync` | OpenTelemetry queue depth gauges |
| `ITransactionalOutboxStore` | Command handlers inside Npgsql transaction |

### Registration

```csharp
outbox.UsePostgreSqlStorage(o =>
{
    o.UseDataSource(dataSource);
    o.EnsureSchemaCreationOnStartup();
});
```

- One singleton implements all outbox roles.
- Share `NpgsqlDataSource` with inbox when co-located on same database.

### Configuration

| Option surface | Purpose |
| --- | --- |
| `PostgreSqlOutboxStoreOptions` | Schema, table, topic index, NOTIFY channel |
| `UseDataSource` / `UseConnectionString` | Npgsql connectivity |
| `EnsureSchemaCreationOnStartup()` / `ValidateSchemaCreationOnStartup()` | Schema bootstrap |
| `EnableAmbientTransactionProvider()` | Ambient transactional outbox |
| `TransactionalWriteMode` | Require active transaction vs allow immediate commit |
| `UseListenNotify` | Work signal after enqueue |

### Extension points

- Custom schema/table names through store options.
- Application `IPostgreSqlTransactionProvider` for ambient transactional enqueue.

## Packages

| Package | Layer |
| --- | --- |
| `LiteBus.Outbox.Storage.PostgreSql` | 4 |
| `LiteBus.Storage.PostgreSql` | 3 (transitive) |

## Requires

- `AddOutboxModule` with contracts and dispatch
- PostgreSQL reachable from host
- Single shared `NpgsqlDataSource` when co-located with inbox on same database

## Invariants

- One singleton implements all outbox roles.
- Topic index created in schema v1 for destination-oriented dispatch.
- Retention uses `COALESCE(published_at, created_at)`.

## Non-goals

- Inbox storage
- Message broker publish (dispatch axis)

## Observability

| Meter | Instrument | Type | When observed | Tags | Storage coupling |
| --- | --- | --- | --- | --- | --- |
| `LiteBus.Outbox` | `litebus.outbox.queue.depth` | Observable gauge | OpenTelemetry scrape | `litebus.outbox.status` | `GetStatusCountsAsync` on singleton store |
| `LiteBus.Outbox` | `litebus.outbox.processor.state` | Observable gauge | Processor loop | State enum | Processor using this store |
| `LiteBus.Outbox` | `litebus.outbox.processor.leases_acquired` | Counter | Each processor pass | — | `LeasePendingAsync` |
| `LiteBus.Outbox` | `litebus.outbox.processor.dispatch_duration` | Histogram | After publication | — | Dispatch duration |
| `LiteBus.Outbox` | `litebus.outbox.processor.lease_lost` | Counter | Lease renewal failure | — | Long publication |
| `LiteBus.Outbox` | `litebus.outbox.processor.persist_skipped` | Counter | Skipped terminal persist | — | Lost lease |
| `LiteBus.Outbox` | `litebus.outbox.processor.persist_rejected` | Counter | Rejected persist | — | Competing workers |
| `LiteBus.Outbox` | `litebus.outbox.cleanup.errors` | Counter | Retention cleanup failure | — | Retention store role |

| Probe | Source | Purpose |
| --- | --- | --- |
| `outbox.postgresql.schema` | Schema diagnostic check | DDL drift detection |

Register through `AddLiteBusOutboxMetrics()`. Constants on `LiteBusOutboxTelemetry`.

## Deep docs

- [PostgreSQL schema management](../../PostgreSQL-Schema-Management.md)
- [Outbox](../../Outbox.md)
- [Transactional messaging writes](../../Transactional-Messaging-Writes.md)

## Test coverage

### Covered

#### `PostgreSqlOutboxStoreTests` (inherits `OutboxStoreContractTests`)

- **Use case**: Full outbox store contract on PostgreSQL
- **Test kind**: Contract (integration)
- **Description**: All abstract outbox store contract tests against Npgsql store
- **Behavior**: Enqueue, lease, persist, query, purge, diagnostics
- **Expected outcome**: Same outcomes as `LiteBus.Storage.Testing` contract suite
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxEndToEndTests.ProcessPendingAsync_ShouldPublishEventThroughPostgreSqlStore`

- **Use case**: Processor publishes through PostgreSQL outbox store
- **Test kind**: Integration
- **Description**: Enqueue and process event end-to-end
- **Behavior**: Processor pass with in-process dispatcher
- **Expected outcome**: Event published; row terminal published
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxEndToEndTests.AddAsync_WithVisibleAfter_ShouldDeferPublishingUntilDue`

- **Use case**: Deferred outbox publish until visible_after
- **Test kind**: Integration
- **Description**: Enqueue with future `visible_after`
- **Behavior**: Processor before and after due time
- **Expected outcome**: No publish until visible; publish after due
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlModuleRegistrationTests.AddPostgreSqlOutboxStorage_ShouldRegisterWriterLeaseAndStateRoles`

- **Use case**: Register outbox storage roles on module build
- **Test kind**: Unit
- **Description**: Build outbox module with PostgreSQL storage
- **Behavior**: Inspect DI registrations
- **Expected outcome**: All outbox store roles on singleton
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxTransactionalIntegrationTests.UseExistingConnection_ShouldCommitDomainAndOutboxTogether`

- **Use case**: Transactional outbox commits with domain
- **Test kind**: Integration
- **Description**: Enqueue on caller Npgsql connection in transaction
- **Behavior**: Commit transaction
- **Expected outcome**: Domain and outbox rows committed together
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxTransactionalIntegrationTests.UseExistingConnection_ShouldRollbackDomainAndOutboxTogether`

- **Use case**: Transactional outbox rolls back with domain
- **Test kind**: Integration
- **Description**: Enqueue then rollback shared transaction
- **Behavior**: Rollback without commit
- **Expected outcome**: Neither row persists
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlReliableMessagingEndToEndTests.OutboxToInbox_ShouldPublishProcessAndDispatchCommand`

- **Use case**: Outbox-to-inbox reliable messaging chain
- **Test kind**: Integration
- **Description**: Outbox publish consumed into inbox on PostgreSQL
- **Behavior**: Cross-axis durable chain
- **Expected outcome**: Command processed once downstream
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlTransactionalWritersIntegrationTests.AmbientProvider_should_enqueue_outbox_in_active_transaction`

- **Use case**: Ambient provider enqueues outbox in active transaction
- **Test kind**: Integration
- **Description**: `ITransactionalOutbox` through ambient provider
- **Behavior**: Enqueue inside open transaction
- **Expected outcome**: Row visible only after commit
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

### Untested

- Custom topic index names with non-default schema (create-script tests cover DDL; E2E uses defaults).

### Out-of-scope

- Inbox persistence (separate adapter).
- Broker publish implementation (dispatch axis).
