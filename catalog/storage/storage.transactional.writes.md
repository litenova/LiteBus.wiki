# Transactional store bindings

- **ID**: `storage.transactional.writes`
- **Name**: Transactional store bindings
- **Maturity**: GA
- **Summary**: Participate inbox and outbox append writes in the caller database transaction.

## What it does

Transactional bindings let command handlers persist domain state and messaging rows in one commit. PostgreSQL supports ambient `IPostgreSqlTransactionProvider`, manual `CreateTransactionalStore`, and `TransactionalWriteMode` policies. EF Core supports `ITransactionalInbox<TContext>` / `ITransactionalOutbox<TContext>` with `SaveChanges` interceptors, or `UseExistingDbContext` on the store. Background processors continue to use auto-commit singleton stores on pooled connections.

## Public surface

### Consumer contracts

| Type | Role |
| --- | --- |
| `ITransactionalInbox` / `ITransactionalOutbox` | PostgreSQL ambient or manual transactional writers |
| `ITransactionalInbox<TContext>` / `ITransactionalOutbox<TContext>` | EF Core shared `DbContext` writers |
| `ITransactionalInboxStore` / `ITransactionalOutboxStore` | Store-level transactional append on active connection |
| `IPostgreSqlTransactionProvider` | Application-owned ambient Npgsql connection and transaction |
| `PostgreSqlTransactionalInboxParticipant` / `PostgreSqlTransactionalOutboxParticipant` | Resolve transactional store from ambient provider |
| `LiteBusInboxSaveChangesInterceptor` / `LiteBusOutboxSaveChangesInterceptor` | EF staging before `SaveChanges` |

### Invocation

| Method / pattern | Typical caller |
| --- | --- |
| `ITransactionalInbox.AcceptAsync` / `ITransactionalOutbox.EnqueueAsync` | Command handlers inside an active database transaction |
| `IInboxStore.CreateTransactionalStore` / outbox equivalent | Manual Npgsql transaction bind |
| `EfCoreInboxStore.UseExistingDbContext` / `EfCoreOutboxStore.UseExistingDbContext` | EF handler with caller-owned `DbContext` |
| Interceptor `SavingChanges` | EF `SaveChanges` / `SaveChangesAsync` on enrolled context |

### Registration

- PostgreSQL: `EnableAmbientTransactionProvider()` on `PostgreSqlInboxModuleBuilder` / `PostgreSqlOutboxModuleBuilder`.
- EF Core: `EnableSaveChangesInterceptor()` and optional `EnforceTransactionalSetup()` on axis EF module builders.
- Transactional interfaces register as scoped; singleton auto-commit stores remain for processors and ingress.

### Configuration

| Option surface | Purpose |
| --- | --- |
| `TransactionalWriteMode.RequireActiveTransaction` | Throw when ambient provider has no active transaction (production default) |
| `TransactionalWriteMode.AllowImmediateCommit` | Fall back to singleton store when no ambient transaction (development/tests) |
| `EnableSaveChangesInterceptor()` | Register interceptor-backed transactional writer |
| `EnforceTransactionalSetup()` | Fail module build when interceptor missing but transactional API expected |

### Extension points

- Application implements `IPostgreSqlTransactionProvider` for ambient PostgreSQL enlistment.
- Custom EF interceptors must not bypass staged envelope replay on `SaveChanges`.
- Manual bind uses store factory methods; LiteBus never opens or commits the domain transaction.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Storage.PostgreSql` | Ambient participant, `ITransactionalInboxStore` |
| `LiteBus.Outbox.Storage.PostgreSql` | Ambient participant, `ITransactionalOutboxStore` |
| `LiteBus.Inbox.Storage.EntityFrameworkCore` | Interceptor, `TransactionalInbox<TContext>` |
| `LiteBus.Outbox.Storage.EntityFrameworkCore` | Interceptor, `TransactionalOutbox<TContext>` |
| `LiteBus.Storage.PostgreSql` | `IPostgreSqlTransactionProvider`, `TransactionalWriteMode` |

## Requires

- Distinct writer APIs: use transactional interfaces inside command handlers, `IInbox`/`IOutbox` for ingress and auto-commit paths
- One `NpgsqlDataSource` per database when sharing PostgreSQL across axes and domain libraries
- EF interceptor attached to `DbContextOptions` when using save-changes path

## Invariants

- LiteBus does not open or commit the domain transaction.
- `RequireActiveTransaction` throws when ambient provider has no active transaction (default for production).
- `AllowImmediateCommit` falls back to singleton store (development/tests only).
- Processors intentionally use separate connections from request-scoped transactions.

## Non-goals

- Does not enlist non-PostgreSQL databases in PostgreSQL ambient provider.
- Does not make ingress transactional with HTTP request `DbContext` automatically.
- InMemory transactional simulation is limited (use explicit test patterns).

## Observability

No dedicated transactional-write instruments. Committed rows appear in queue depth on the next OpenTelemetry scrape; rolled-back rows never surface in diagnostics counts.

| Meter | Instrument | Type | When observed | Tags | Storage coupling |
| --- | --- | --- | --- | --- | --- |
| `LiteBus.Inbox` (`LiteBusInboxTelemetry.MeterName`) | `litebus.inbox.queue.depth` | Observable gauge | After successful commit | `litebus.inbox.status` | Pending count increases when transactional accept commits |
| `LiteBus.Outbox` (`LiteBusOutboxTelemetry.MeterName`) | `litebus.outbox.queue.depth` | Observable gauge | After successful commit | `litebus.outbox.status` | Pending count increases when transactional enqueue commits |

| Signal | Source | Notes |
| --- | --- | --- |
| Transaction rollback | Domain exception | Staged EF envelopes and uncommitted Npgsql rows never reach diagnostics |
| Duplicate idempotency on commit | EF interceptor abort | Transaction aborted; no partial messaging row |
| Processor metrics | `litebus.inbox.processor.*` / `litebus.outbox.processor.*` | Unaffected by request-scoped transactions; processors use singleton stores |

Register inbox and outbox meters through `AddLiteBusInboxMetrics()` and `AddLiteBusOutboxMetrics()` from the matching `*.Extensions.OpenTelemetry` packages.

## Deep docs

- [Transactional messaging writes](../../Transactional-Messaging-Writes.md)
- [Inbox EF Core storage](../../Inbox-EntityFrameworkCore-Storage.md)
- [Outbox EF Core storage](../../Outbox-EntityFrameworkCore-Storage.md)

## Test coverage

### Covered

#### `PostgreSqlInboxTransactionalIntegrationTests.CreateTransactionalStore_ShouldCommitDomainAndInboxTogether`

- **Use case**: PostgreSQL manual bind commits inbox with domain
- **Test kind**: Integration
- **Description**: Open Npgsql transaction, insert domain row and inbox accept through `CreateTransactionalStore`
- **Behavior**: Commit transaction
- **Expected outcome**: Domain and inbox rows visible together
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxTransactionalIntegrationTests.CreateTransactionalStore_ShouldRollbackDomainAndInboxTogether`

- **Use case**: PostgreSQL manual bind rolls back inbox with domain
- **Test kind**: Integration
- **Description**: Same as commit test but roll back transaction
- **Behavior**: Rollback after staged inbox accept
- **Expected outcome**: Neither domain nor inbox row persists
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxTransactionalIntegrationTests.UseExistingConnection_ShouldCommitDomainAndOutboxTogether`

- **Use case**: PostgreSQL use-existing connection commits outbox with domain
- **Test kind**: Integration
- **Description**: Enqueue outbox on caller-owned Npgsql connection inside transaction
- **Behavior**: Commit transaction
- **Expected outcome**: Domain and outbox rows visible together
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxTransactionalIntegrationTests.UseExistingConnection_ShouldRollbackDomainAndOutboxTogether`

- **Use case**: PostgreSQL use-existing connection rolls back outbox with domain
- **Test kind**: Integration
- **Description**: Enqueue outbox then roll back shared transaction
- **Behavior**: Rollback after staged enqueue
- **Expected outcome**: Neither domain nor outbox row persists
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlTransactionalWritersIntegrationTests.AmbientProvider_should_enqueue_outbox_in_active_transaction`

- **Use case**: Ambient provider enqueues outbox in active transaction
- **Test kind**: Integration
- **Description**: `ITransactionalOutbox` through ambient `IPostgreSqlTransactionProvider`
- **Behavior**: Enqueue inside open Npgsql transaction
- **Expected outcome**: Row visible only after commit; rolled back with transaction
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlTransactionalWritersIntegrationTests.TransactionalOutbox_manual_bind_should_commit_with_domain`

- **Use case**: Manual bind outbox commits with domain
- **Test kind**: Integration
- **Description**: Manual transactional outbox store on active connection
- **Behavior**: Commit shared transaction
- **Expected outcome**: Outbox and domain rows committed atomically
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlTransactionalWritersIntegrationTests.ManualBind_inbox_and_outbox_should_roll_back_together`

- **Use case**: Manual bind inbox and outbox roll back together
- **Test kind**: Integration
- **Description**: Both axes enlisted on one Npgsql transaction
- **Behavior**: Rollback after staging both
- **Expected outcome**: No inbox or outbox rows persist
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlTransactionalParticipantTests.InboxParticipant_should_throw_when_provider_inactive_and_require_active`

- **Use case**: Require active transaction when provider inactive (inbox)
- **Test kind**: Unit
- **Description**: `TransactionalWriteMode.RequireActiveTransaction` with inactive provider
- **Behavior**: Resolve transactional inbox participant
- **Expected outcome**: Configuration exception thrown
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlTransactionalParticipantTests.OutboxParticipant_should_throw_when_provider_inactive_and_require_active`

- **Use case**: Require active transaction when provider inactive (outbox)
- **Test kind**: Unit
- **Description**: Same policy for outbox participant
- **Behavior**: Resolve transactional outbox participant
- **Expected outcome**: Configuration exception thrown
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlTransactionalParticipantTests.InboxParticipant_should_fallback_to_singleton_when_allow_immediate_commit`

- **Use case**: Allow immediate commit fallback (inbox)
- **Test kind**: Unit
- **Description**: `TransactionalWriteMode.AllowImmediateCommit` with inactive provider
- **Behavior**: Resolve transactional inbox participant
- **Expected outcome**: Falls back to singleton auto-commit store
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `PostgreSqlTransactionalParticipantTests.OutboxParticipant_should_fallback_to_singleton_when_allow_immediate_commit`

- **Use case**: Allow immediate commit fallback (outbox)
- **Test kind**: Unit
- **Description**: Same fallback policy for outbox
- **Behavior**: Resolve transactional outbox participant
- **Expected outcome**: Falls back to singleton auto-commit store
- **Remarks**: `LiteBus.Storage.PostgreSql.UnitTests`

#### `EfCoreInboxTransactionalUnitTests.UseExistingDbContext_defers_persistence_until_save_changes`

- **Use case**: EF defer inbox persistence until SaveChanges
- **Test kind**: Unit
- **Description**: `UseExistingDbContext` on EF inbox store
- **Behavior**: Accept before `SaveChanges`
- **Expected outcome**: No row until save; row appears after save
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.UnitTests`

#### `EfCoreOutboxTransactionalUnitTests.UseExistingDbContext_defers_persistence_until_save_changes`

- **Use case**: EF defer outbox persistence until SaveChanges
- **Test kind**: Unit
- **Description**: `UseExistingDbContext` on EF outbox store
- **Behavior**: Enqueue before `SaveChanges`
- **Expected outcome**: No row until save; row appears after save
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.UnitTests`

#### `EfCoreInboxSaveChangesInterceptorRollbackTests.SaveChangesAsync_ShouldNotPersistInboxMessage_WhenTransactionRollsBack`

- **Use case**: EF inbox interceptor rolls back staged envelope
- **Test kind**: Integration
- **Description**: Accept via interceptor then roll back EF transaction
- **Behavior**: `SaveChangesAsync` inside rolled-back transaction
- **Expected outcome**: No inbox row in database
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `EfCoreOutboxSaveChangesInterceptorIntegrationTests.SaveChangesAsync_ShouldNotPersistOutboxMessage_WhenTransactionRollsBack`

- **Use case**: EF outbox interceptor rolls back staged envelope
- **Test kind**: Integration
- **Description**: Enqueue via interceptor then roll back EF transaction
- **Behavior**: `SaveChangesAsync` inside rolled-back transaction
- **Expected outcome**: No outbox row in database
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `EfCoreOutboxSaveChangesInterceptorIntegrationTests.SaveChangesAsync_ShouldPersistOutboxMessage_WhenTransactionCommits`

- **Use case**: EF outbox interceptor commits staged envelope
- **Test kind**: Integration
- **Description**: Enqueue via interceptor and commit transaction
- **Behavior**: `SaveChangesAsync` then commit
- **Expected outcome**: Outbox row persisted
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `EfCoreOutboxSaveChangesInterceptorIntegrationTests.SaveChangesAsync_ShouldPersistEveryEnvelopeField_IncludingIdempotencyKeyAndTraceContext`

- **Use case**: EF outbox interceptor persists all envelope fields
- **Test kind**: Integration
- **Description**: Enqueue with idempotency key and trace context via interceptor
- **Behavior**: Commit after `SaveChanges`
- **Expected outcome**: All metadata columns round-trip
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `EfCoreInboxSaveChangesInterceptorAbortTests.SaveChangesAsync_WhenDuplicateIdempotencyKeyConflicts_ShouldAbortTransaction`

- **Use case**: EF duplicate idempotency aborts inbox transaction
- **Test kind**: Integration
- **Description**: Stage duplicate idempotency key through interceptor
- **Behavior**: `SaveChangesAsync` with conflicting key
- **Expected outcome**: Transaction aborted; no duplicate row
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `EfCoreOutboxSaveChangesInterceptorAbortTests.SaveChangesAsync_WhenDuplicateIdempotencyKeyConflicts_ShouldAbortTransaction`

- **Use case**: EF duplicate idempotency aborts outbox transaction
- **Test kind**: Integration
- **Description**: Stage duplicate idempotency key through outbox interceptor
- **Behavior**: `SaveChangesAsync` with conflicting key
- **Expected outcome**: Transaction aborted; no duplicate row
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `TransactionalInboxAcceptTests.AcceptAsync_should_stage_envelope_with_contract_and_metadata`

- **Use case**: EF transactional inbox accepts with contract metadata
- **Test kind**: Unit
- **Description**: `ITransactionalInbox` accept inside DbContext transaction
- **Behavior**: `AcceptAsync` before `SaveChanges`
- **Expected outcome**: Envelope staged with contract name, version, and metadata
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.UnitTests`

#### `TransactionalInboxAcceptTests.AcceptAsync_should_encrypt_payload_when_protector_configured`

- **Use case**: EF transactional inbox encrypts payload at stage
- **Test kind**: Unit
- **Description**: Accept with payload protector configured
- **Behavior**: `AcceptAsync` then `SaveChanges`
- **Expected outcome**: Stored payload encrypted
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.UnitTests`

#### `TransactionalOutboxEnqueueTests.EnqueueAsync_should_stage_envelope_with_contract_and_metadata`

- **Use case**: EF transactional outbox enqueues with contract metadata
- **Test kind**: Unit
- **Description**: `ITransactionalOutbox` enqueue inside DbContext transaction
- **Behavior**: `EnqueueAsync` before `SaveChanges`
- **Expected outcome**: Staged envelope with contract resolution and metadata
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.UnitTests`

#### `TransactionalOutboxEnqueueTests.EnqueueAsync_should_encrypt_payload_when_protector_configured`

- **Use case**: EF transactional outbox encrypts payload at stage
- **Test kind**: Unit
- **Description**: Enqueue with payload protector configured
- **Behavior**: `EnqueueAsync` then `SaveChanges`
- **Expected outcome**: Stored payload encrypted
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.UnitTests`

#### `EfCoreInboxStorageModuleTests.AddEfCoreInboxStorage_WithSaveChangesInterceptor_ShouldRegisterTransactionalInbox`

- **Use case**: EF inbox module registers transactional inbox with interceptor
- **Test kind**: Unit
- **Description**: Module build with `EnableSaveChangesInterceptor()`
- **Behavior**: Resolve `ITransactionalInbox<TContext>`
- **Expected outcome**: Transactional inbox and interceptor registered
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.UnitTests`

#### `EfCoreInboxStorageModuleTests.AddEfCoreInboxStorage_WithEnforceTransactionalSetupWithoutInterceptor_ShouldThrowOnBuild`

- **Use case**: EF inbox module throws without interceptor when enforced
- **Test kind**: Unit
- **Description**: `EnforceTransactionalSetup()` without interceptor registration
- **Behavior**: Module build
- **Expected outcome**: Configuration exception at build time
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.UnitTests`

#### `EfCoreOutboxStorageModuleTests.AddEfCoreOutboxStorage_WithEnforceTransactionalSetupWithoutInterceptor_ShouldThrowOnBuild`

- **Use case**: EF outbox module throws without interceptor when enforced
- **Test kind**: Unit
- **Description**: `EnforceTransactionalSetup()` without interceptor registration
- **Behavior**: Module build
- **Expected outcome**: Configuration exception at build time
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.UnitTests`

#### `EfCoreOutboxTransactionalIntegrationTests.UseExistingDbContext_ShouldCommitDomainAndOutboxTogether`

- **Use case**: EF use-existing DbContext commits outbox with domain
- **Test kind**: Integration
- **Description**: Shared `DbContext` transaction with domain entity and outbox enqueue
- **Behavior**: `SaveChanges` and commit
- **Expected outcome**: Domain and outbox rows committed together
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `EfCoreOutboxTransactionalIntegrationTests.UseExistingDbContext_ShouldRollbackDomainAndOutboxTogether`

- **Use case**: EF use-existing DbContext rolls back outbox with domain
- **Test kind**: Integration
- **Description**: Shared transaction rolled back after staging
- **Behavior**: Rollback without commit
- **Expected outcome**: Neither domain nor outbox row persists
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `LiteBusInboxSaveChangesInterceptorUnitTests.SavingChanges_when_context_is_not_inbox_db_context_should_clear_pending_without_replay`

- **Use case**: Inbox interceptor ignores non-inbox DbContext
- **Test kind**: Unit
- **Description**: SaveChanges on context without `IInboxDbContext`
- **Behavior**: Interceptor `SavingChanges`
- **Expected outcome**: Pending queue cleared; no replay attempted
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.UnitTests`

#### `LiteBusOutboxSaveChangesInterceptorUnitTests.SavingChanges_when_context_is_not_outbox_db_context_should_clear_pending_without_replay`

- **Use case**: Outbox interceptor ignores non-outbox DbContext
- **Test kind**: Unit
- **Description**: SaveChanges on context without `IOutboxDbContext`
- **Behavior**: Interceptor `SavingChanges`
- **Expected outcome**: Pending queue cleared; no replay attempted
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.UnitTests`

### Untested

- InMemory transactional enlistment with real `DbContext` (InMemory store is isolated).
- HTTP ingress auto-commit participating in request-scoped EF transaction without application middleware.

### Out-of-scope

- Two-phase commit across PostgreSQL and a second database.
- Saga instance row in same transaction as inbox terminal update (saga catalog).
- Automatic transactional ingress from HTTP without application middleware.
