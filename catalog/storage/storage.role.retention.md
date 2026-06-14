# Retention store role

- **ID**: `storage.role.retention`
- **Name**: Retention store role
- **Maturity**: GA
- **Summary**: Delete aged terminal inbox and outbox rows by effective completion or publication time.

## What it does

`IInboxRetentionStore.DeleteCompletedOlderThanAsync` and `IOutboxRetentionStore.DeletePublishedOlderThanAsync` remove rows whose terminal timestamp is before a cutoff. Inbox uses `COALESCE(completed_at, created_at)`; outbox uses `COALESCE(published_at, created_at)`. Background cleanup services in inbox/outbox modules call these APIs on a schedule configured through processor/host options.

## Public surface

### Consumer contracts

| Type | Role |
| --- | --- |
| `IInboxRetentionStore` | Inbox terminal row cleanup |
| `IOutboxRetentionStore` | Outbox terminal row cleanup |
| Delete result types | Returned deleted row counts |

### Invocation

| Method | Typical caller |
| --- | --- |
| `DeleteCompletedOlderThanAsync` | Inbox cleanup background service |
| `DeletePublishedOlderThanAsync` | Outbox cleanup background service |

### Registration

- Part of operations composite on singleton store; cleanup services resolve retention interface from DI.

### Configuration

| Option surface | Purpose |
| --- | --- |
| Processor/host retention options | Cutoff interval and schedule for cleanup background service |
| Per-application scheduling | Separate cutoffs per tenant if application runs multiple cleanup passes |

### Extension points

- Custom stores must implement effective-timestamp semantics per Architecture retention cutoff table.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Abstractions` | `IInboxRetentionStore` |
| `LiteBus.Outbox.Abstractions` | `IOutboxRetentionStore` |
| `LiteBus.Inbox`, `LiteBus.Outbox` | Cleanup background services |

## Requires

- Operations composite store on singleton adapter
- Terminal status rows (completed/published or equivalent)

## Invariants

- Retention uses finish time when `completed_at` / `published_at` is set, not first accept time.
- Pending, processing, and dead-letter rows are not deleted by retention APIs.
- Deletes are hard deletes, not archival.

## Non-goals

- No S3/archive export before delete.
- No per-tenant retention policies in storage layer (application schedules separate cutoffs if needed).
- Does not purge arbitrary filters (see query-purge role).

## Observability

| Meter | Instrument | Type | When observed | Tags | Storage coupling |
| --- | --- | --- | --- | --- | --- |
| `LiteBus.Inbox` | `litebus.inbox.cleanup.errors` | Counter | Retention background service throws | none | Failed `DeleteCompletedOlderThanAsync` |
| `LiteBus.Outbox` | `litebus.outbox.cleanup.errors` | Counter | Retention background service throws | none | Failed `DeletePublishedOlderThanAsync` |
| `LiteBus.Inbox` | `litebus.inbox.queue.depth` | Observable gauge | Completed count drops after delete | `litebus.inbox.status=completed` | Diagnostics reflects fewer completed rows |
| `LiteBus.Outbox` | `litebus.outbox.queue.depth` | Observable gauge | Published count drops after delete | `litebus.outbox.status=published` | Diagnostics reflects fewer published rows |

Delete APIs return affected row counts directly; no dedicated retention throughput meter.

## Deep docs

- [Architecture — Retention cutoff semantics](../../Architecture.md#retention-cutoff-semantics)
- [Inbox](../../Inbox.md)
- [Outbox](../../Outbox.md)

## Test coverage

### Covered

#### `InboxRetentionStoreContractTests.DeleteCompletedOlderThanAsync_ShouldRemoveEligibleRows`

- **Use case**: Delete inbox rows older than cutoff by completion time
- **Test kind**: Contract
- **Description**: Completed rows with `completed_at` before cutoff
- **Behavior**: `DeleteCompletedOlderThanAsync` with past cutoff
- **Expected outcome**: Eligible rows removed; count returned
- **Remarks**: `LiteBus.Storage.Testing`

#### `InboxRetentionStoreContractTests.DeleteCompletedOlderThanAsync_WhenCompletedAtIsRecentButCreatedAtIsOld_ShouldRetainRow`

- **Use case**: Retain inbox row when completion is recent
- **Test kind**: Contract
- **Description**: Old `created_at` but recent `completed_at`
- **Behavior**: Delete with cutoff between created and completed times
- **Expected outcome**: Row retained
- **Remarks**: Validates `COALESCE(completed_at, created_at)` semantics

#### `InboxRetentionStoreContractTests.DeleteCompletedOlderThanAsync_WhenCutoffIsBeforeAllRows_ShouldDeleteNothing`

- **Use case**: Delete nothing when cutoff before all rows
- **Test kind**: Contract
- **Description**: Cutoff earlier than every effective timestamp
- **Behavior**: `DeleteCompletedOlderThanAsync` with distant-past cutoff
- **Expected outcome**: Zero deletes
- **Remarks**: Safe no-op path

#### `OutboxRetentionStoreContractTests.DeletePublishedOlderThanAsync_ShouldRemoveEligibleRows`

- **Use case**: Delete outbox rows older than cutoff by publication time
- **Test kind**: Contract
- **Description**: Published rows before cutoff
- **Behavior**: `DeletePublishedOlderThanAsync`
- **Expected outcome**: Eligible rows removed
- **Remarks**: `LiteBus.Storage.Testing`

#### `OutboxRetentionStoreContractTests.DeletePublishedOlderThanAsync_WhenPublishedAtIsRecentButCreatedAtIsOld_ShouldRetainRow`

- **Use case**: Retain outbox row when publication is recent
- **Test kind**: Contract
- **Description**: Old enqueue time but recent `published_at`
- **Behavior**: Delete with intermediate cutoff
- **Expected outcome**: Row retained
- **Remarks**: Validates `COALESCE(published_at, created_at)`

#### `OutboxRetentionStoreContractTests.DeletePublishedOlderThanAsync_WhenCutoffIsBeforeAllRows_ShouldDeleteNothing`

- **Use case**: Delete nothing when outbox cutoff before all rows
- **Test kind**: Contract
- **Description**: Cutoff before all effective timestamps
- **Behavior**: `DeletePublishedOlderThanAsync` with early cutoff
- **Expected outcome**: Zero deletes
- **Remarks**: Safe no-op path

#### `PostgreSqlInboxRetentionStoreTests` (inherits `InboxRetentionStoreContractTests`)

- **Use case**: PostgreSQL inbox retention contract suite
- **Test kind**: Contract (integration)
- **Description**: Full retention contract on Npgsql inbox store
- **Behavior**: Inherited delete tests against PostgreSQL
- **Expected outcome**: Same outcomes as abstract contract
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxRetentionStoreTests` (inherits `OutboxRetentionStoreContractTests`)

- **Use case**: PostgreSQL outbox retention contract suite
- **Test kind**: Contract (integration)
- **Description**: Full retention contract on Npgsql outbox store
- **Behavior**: Inherited delete tests against PostgreSQL
- **Expected outcome**: Same outcomes as abstract contract
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `EfCoreInboxRetentionStorePostgreSqlContractTests` (inherits `InboxRetentionStoreContractTests`)

- **Use case**: EF Core inbox retention contract on PostgreSQL
- **Test kind**: Contract (integration)
- **Description**: Retention delete semantics on EF inbox store with Npgsql provider
- **Behavior**: Inherited retention contract tests
- **Expected outcome**: Same outcomes as abstract contract
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `EfCoreInboxRetentionStoreSqlServerContractTests` (inherits `InboxRetentionStoreContractTests`)

- **Use case**: EF Core inbox retention contract on SQL Server
- **Test kind**: Contract (integration)
- **Description**: Retention delete semantics on EF inbox store with SQL Server provider
- **Behavior**: Inherited retention contract tests
- **Expected outcome**: Same outcomes as abstract contract
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `EfCoreOutboxRetentionStorePostgreSqlContractTests` (inherits `OutboxRetentionStoreContractTests`)

- **Use case**: EF Core outbox retention contract on PostgreSQL
- **Test kind**: Contract (integration)
- **Description**: Retention delete semantics on EF outbox store with Npgsql provider
- **Behavior**: Inherited retention contract tests
- **Expected outcome**: Same outcomes as abstract contract
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `EfCoreOutboxRetentionStoreSqlServerContractTests` (inherits `OutboxRetentionStoreContractTests`)

- **Use case**: EF Core outbox retention contract on SQL Server
- **Test kind**: Contract (integration)
- **Description**: Retention delete semantics on EF outbox store with SQL Server provider
- **Behavior**: Inherited retention contract tests
- **Expected outcome**: Same outcomes as abstract contract
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `PostgreSqlInboxHostingIntegrationTests.CleanupBackgroundService_ShouldPurgeCompletedRowsPastRetention`

- **Use case**: Cleanup background service purges completed inbox rows
- **Test kind**: Integration
- **Description**: Hosted cleanup loop calls retention store
- **Behavior**: Completed rows aged past retention policy
- **Expected outcome**: Rows removed by background service
- **Remarks**: Manifest plus retention role E2E

#### `InMemoryOutboxIdempotencyIndexTests.DeletePublishedOlderThanAsync_ShouldRemoveIdempotencyIndexEntry`

- **Use case**: InMemory outbox retention clears idempotency index
- **Test kind**: Unit
- **Description**: Retention delete removes auxiliary idempotency map entry
- **Behavior**: Delete published row via retention API
- **Expected outcome**: Idempotency index entry removed with row
- **Remarks**: `LiteBus.Outbox.Storage.InMemory.UnitTests`

### Untested

- Per-tenant retention policies with different cutoffs in one store instance.
- Archival export before hard delete.

### Out-of-scope

- S3 or external archive before delete.
- Predicate-based operator purge (query-purge role).
- Deleting pending, processing, or dead-letter rows via retention APIs.
