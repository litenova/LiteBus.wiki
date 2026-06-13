# Inbox PostgreSQL adapter

- **ID**: `storage.inbox.adapter.postgresql`
- **Name**: Inbox PostgreSQL adapter
- **Maturity**: GA
- **Summary**: Npgsql-backed inbox store implementing every inbox store role on one singleton, with optional schema initializer and transactional participation.

## What it does

`PostgreSqlInboxStore` maps `InboxEnvelope` to the version 1 inbox table. Registration via `UsePostgreSqlStorage` on `InboxModuleBuilder`:

- Registers singleton for `IInboxStore`, lease, state, operations, and composite roles
- Configures `NpgsqlDataSource` through `UseDataSource` or `UseConnectionString`
- Optionally registers `PostgreSqlInboxSchemaInitializer` and `PostgreSqlInboxWorkSignal`
- Supports ambient and manual transactional stores

Default table: `public.litebus_inbox_messages` (customizable).

## Public surface

### Consumer contracts

| Type | Role |
| --- | --- |
| `IInboxStore` / `IInboxLeaseStore` / `IInboxStateWriter` | Append, lease, terminal updates |
| `IInboxOperationsStore` / `IInboxProcessingStore` | Composite processing and operations |
| `IInboxDiagnosticsStore` / `IInboxRetentionStore` / `IInboxDeadLetterStore` | Diagnostics, retention, dead letter |
| `ITransactionalInboxStore` | Transactional append on active Npgsql connection |
| `PostgreSqlInboxStore` | Concrete singleton implementation |
| `PostgreSqlInboxSchema` | Ensure, validate, get create script |

### Invocation

| Method | Typical caller |
| --- | --- |
| `IInboxStore.AddAsync` / `AddBatchAsync` | `IInbox.AcceptAsync`, ingress adapters |
| `IInboxLeaseStore.LeasePendingAsync` | Inbox processor background service |
| `IInboxDiagnosticsStore.GetStatusCountsAsync` | OpenTelemetry queue depth gauges |
| `ITransactionalInboxStore` | Command handlers inside Npgsql transaction |

### Registration

```csharp
inbox.UsePostgreSqlStorage(o =>
{
    o.UseDataSource(dataSource);
    o.EnsureSchemaCreationOnStartup();
});
```

- Registers through parent `InboxModuleBuilder`; validates `InboxCoreRegisteredMarker`.
- All store roles resolve to one `PostgreSqlInboxStore` instance.

### Configuration

| Option surface | Purpose |
| --- | --- |
| `PostgreSqlInboxStoreOptions` | Schema, table, index names, conflict mode, NOTIFY channel |
| `UseDataSource` / `UseConnectionString` | Npgsql connectivity |
| `EnsureSchemaCreationOnStartup()` / `ValidateSchemaCreationOnStartup()` | Schema bootstrap |
| `EnableAmbientTransactionProvider()` | Ambient transactional inbox |
| `TransactionalWriteMode` | Require active transaction vs allow immediate commit |
| `UseListenNotify` | PostgreSQL work signal (`storage.postgresql.work-signal`) |

### Extension points

- Shared `NpgsqlDataSource` across inbox, outbox, and domain when co-located.
- Custom schema/table names flow through options into DDL and queries.
- Application implements `IPostgreSqlTransactionProvider` for ambient path.

## Packages

| Package | Layer |
| --- | --- |
| `LiteBus.Inbox.Storage.PostgreSql` | 4 |
| `LiteBus.Storage.PostgreSql` | 3 (transitive) |

NuGet dependency: `Npgsql`.

## Requires

- `AddInboxModule` with contracts and dispatch before processor
- PostgreSQL 13+ (as exercised in integration tests)
- Shared data source recommended when combining with outbox or domain on same DB

## Invariants

- All roles resolve to the same store instance.
- Parent `InboxCoreRegisteredMarker` validated on module build.
- Storage axis invariants: lease guard, trace context, retention timestamps.

## Non-goals

- Outbox persistence (separate adapter package)
- EF migrations
- Broker ingress (ingress axis)

## Observability

| Meter | Instrument | Type | When observed | Tags | Storage coupling |
| --- | --- | --- | --- | --- | --- |
| `LiteBus.Inbox` | `litebus.inbox.queue.depth` | Observable gauge | OpenTelemetry scrape | `litebus.inbox.status` | `GetStatusCountsAsync` on same singleton store |
| `LiteBus.Inbox` | `litebus.inbox.processor.state` | Observable gauge | Processor loop | State enum | Processor using this store |
| `LiteBus.Inbox` | `litebus.inbox.processor.leases_acquired` | Counter | Each processor pass | — | `LeasePendingAsync` on PostgreSQL store |
| `LiteBus.Inbox` | `litebus.inbox.processor.dispatch_duration` | Histogram | After handler dispatch | — | Processor after lease from this store |
| `LiteBus.Inbox` | `litebus.inbox.processor.lease_lost` | Counter | Lease renewal failure | — | Long-running dispatch on leased row |
| `LiteBus.Inbox` | `litebus.inbox.processor.persist_skipped` | Counter | Terminal persist skipped | — | Lost lease on `PersistAsync` |
| `LiteBus.Inbox` | `litebus.inbox.processor.persist_rejected` | Counter | Competing persist rejected | — | Optimistic lease guard |
| `LiteBus.Inbox` | `litebus.inbox.cleanup.errors` | Counter | Retention cleanup failure | — | `IInboxRetentionStore` on same instance |

| Probe | Source | Purpose |
| --- | --- | --- |
| `inbox.postgresql.schema` | Schema diagnostic check | DDL drift detection |

Register through `AddLiteBusInboxMetrics()` from `LiteBus.Inbox.Extensions.OpenTelemetry`. Instrument names are constants on `LiteBusInboxTelemetry`.

## Deep docs

- [PostgreSQL schema management](../../PostgreSQL-Schema-Management.md)
- [Reliable messaging](../../Reliable-Messaging.md)
- [Dependency graph](../../Dependency-Graph.md)
- [v6 feature index — Storage](../../v6-Feature-Index.md)

## Test coverage

### Covered

#### `PostgreSqlInboxStoreTests` (inherits `InboxStoreContractTests`)

- **Use case**: Full inbox store contract on PostgreSQL
- **Test kind**: Contract (integration)
- **Description**: All abstract inbox store contract tests against Npgsql store
- **Behavior**: Append, lease, persist, query, purge, diagnostics
- **Expected outcome**: Same outcomes as `LiteBus.Storage.Testing` contract suite
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxEndToEndTests.ProcessPendingAsync_ShouldExecuteScheduledCommandThroughPostgreSqlStore`

- **Use case**: Processor executes command through PostgreSQL store
- **Test kind**: Integration
- **Description**: Accept and process command end-to-end
- **Behavior**: `ProcessPendingAsync` with handler registered
- **Expected outcome**: Command handled; row terminal completed
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlModuleRegistrationTests.AddPostgreSqlInboxStorage_ShouldRegisterWriterLeaseAndStateRoles`

- **Use case**: Register inbox storage roles on module build
- **Test kind**: Unit
- **Description**: Build inbox module with PostgreSQL storage
- **Behavior**: Inspect DI registrations
- **Expected outcome**: All inbox store roles registered on singleton
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxHostingIntegrationTests.ProcessorBackgroundService_ShouldProcessAcceptedCommandThroughPostgreSqlStore`

- **Use case**: Processor background service with PostgreSQL store
- **Test kind**: Integration
- **Description**: Full generic host with inbox processor
- **Behavior**: Accept command; processor background loop runs
- **Expected outcome**: Command processed to completion
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxHostingIntegrationTests.ProcessorBackgroundService_WhenPendingRowInserted_ShouldWakeViaNotifyBeforePollTimeout`

- **Use case**: Processor wakes via NOTIFY after append
- **Test kind**: Integration
- **Description**: Insert pending row while processor waiting
- **Behavior**: NOTIFY work signal path
- **Expected outcome**: Processor pass before poll timeout
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxIngressEndToEndTests.PublishThroughRabbitMq_ShouldStoreInPostgreSqlAndDispatchCommand`

- **Use case**: AMQP ingress persists to PostgreSQL inbox
- **Test kind**: Integration
- **Description**: Broker message consumed into PostgreSQL inbox
- **Behavior**: Ingress accept plus processor dispatch
- **Expected outcome**: Row in PostgreSQL; handler invoked
- **Remarks**: Storage persistence leg; ingress wiring in same test project

#### `PostgreSqlReliableMessagingEndToEndTests.OutboxToInbox_ShouldPublishProcessAndDispatchCommand`

- **Use case**: Reliable messaging outbox-to-inbox chain
- **Test kind**: Integration
- **Description**: Outbox publish consumed into PostgreSQL inbox
- **Behavior**: Cross-axis durable chain
- **Expected outcome**: Command stored and processed once
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlReliableMessagingEndToEndTests.DuplicateBrokerDelivery_ShouldExecuteHandlerOnce`

- **Use case**: Duplicate broker delivery idempotent through store
- **Test kind**: Integration
- **Description**: Same broker message delivered twice
- **Behavior**: Idempotency through inbox store
- **Expected outcome**: Handler runs once
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxProcessorLeaseStressTests.ProcessPendingAsync_parallel_workers_should_produce_single_terminal_state_per_message`

- **Use case**: Parallel workers single terminal state per message
- **Test kind**: Integration
- **Description**: Multiple processor workers on same inbox table
- **Behavior**: Concurrent lease and persist
- **Expected outcome**: Exactly one terminal state per message id
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxStorePersistResultTests.PersistAsync_when_lease_reclaimed_should_report_lease_lost`

- **Use case**: Persist reports lease lost when reclaimed
- **Test kind**: Integration
- **Description**: Persist after another worker reclaimed lease
- **Behavior**: `PersistAsync` with stale lease
- **Expected outcome**: Lease-lost result; feeds processor telemetry path
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxTransactionalIntegrationTests.CreateTransactionalStore_ShouldCommitDomainAndInboxTogether`

- **Use case**: Transactional inbox commits with domain
- **Test kind**: Integration
- **Description**: Manual transactional store on shared Npgsql transaction
- **Behavior**: Commit transaction
- **Expected outcome**: Domain and inbox rows committed atomically
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

### Untested

- Custom schema names end-to-end beyond create-script rendering (script tests cover rendering; full adapter E2E uses default names).

### Out-of-scope

- Outbox persistence (separate adapter package).
- EF migrations (EF adapter or app-owned migrations).
- Broker ingress wiring (ingress axis).
