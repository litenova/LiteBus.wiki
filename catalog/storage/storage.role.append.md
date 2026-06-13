# Append store role

- **ID**: `storage.role.append`
- **Name**: Append store role
- **Maturity**: GA
- **Summary**: Persist accepted inbox commands and enqueued outbox events with idempotency-aware inserts.

## What it does

The append role is `IInboxStore.AddAsync` / `AddBatchAsync` and `IOutboxStore.EnqueueAsync` / batch equivalents. Writers serialize envelopes after contract resolution and insert pending rows. Duplicate message identifiers or idempotency keys return the existing envelope instead of creating a second row when the store supports conflict modes. Auto-commit singleton stores commit immediately; transactional bindings stage inserts inside the caller transaction.

## Public surface

### Consumer contracts

| Type | Role |
| --- | --- |
| `IInboxStore` | Inbox accept and batch accept |
| `IOutboxStore` | Outbox enqueue and batch enqueue |
| `ITransactionalInboxStore` | PostgreSQL ambient or manual transactional inbox writes |
| `ITransactionalOutboxStore` | PostgreSQL ambient or manual transactional outbox writes |
| `InboxAcceptItem` / `OutboxEnqueueItem` | Per-message writer input with metadata variants |

### Invocation

| Method | Typical caller |
| --- | --- |
| `IInboxStore.AddAsync` / `AddBatchAsync` | `IInbox.AcceptAsync`, ingress adapters, tests |
| `IOutboxStore.EnqueueAsync` / batch enqueue | `IOutbox.EnqueueAsync`, domain handlers, tests |
| `ITransactionalInboxStore` / `ITransactionalOutboxStore` | Command handlers inside an active database transaction |

### Registration

- Append role registers on the parent inbox or outbox module builder through `UsePostgreSqlStorage`, `UseEntityFrameworkCoreStorage`, or `UseInMemoryStorage`.
- One singleton store instance implements append together with lease, state writer, and operations roles.

### Configuration

| Option surface | Purpose |
| --- | --- |
| Adapter store options (`PostgreSqlInboxStoreOptions`, `EntityFrameworkCoreInboxStoreOptions`, and outbox equivalents) | Schema, table, and conflict behavior |
| `TransactionalWriteMode` (PostgreSQL) | Require active ambient transaction vs allow immediate singleton commit |
| EF `EnableSaveChangesInterceptor` / `EnforceTransactionalSetup` | Stage envelopes until `SaveChanges` |

### Extension points

- Custom store implementations must implement `IInboxStore` or `IOutboxStore` on the registered singleton.
- Transactional enlistment extends through `ITransactionalInboxStore`, `ITransactionalOutboxStore`, EF interceptors, or `IPostgreSqlTransactionProvider`.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Abstractions` | `IInboxStore`, `ITransactionalInboxStore` |
| `LiteBus.Outbox.Abstractions` | `IOutboxStore`, `ITransactionalOutboxStore` |
| `LiteBus.Inbox.Storage.*`, `LiteBus.Outbox.Storage.*` | Implementations |

## Requires

- Contract registration before writes
- Storage registered on parent inbox/outbox module builder
- For transactional path: EF interceptor, ambient provider, or `CreateTransactionalStore`

## Invariants

- Append is separate from lease and state writer roles; acceptance code must not depend on leasing APIs.
- `visible_after` and scheduling metadata are persisted at insert time.
- `trace_context` must round-trip when present in schema and envelope.
- Idempotency scope is per `tenant_id` with filtered unique index on PostgreSQL and EF.

## Non-goals

- Does not dispatch or process messages.
- Does not update terminal status (state writer role).
- Does not validate handler existence (analyzer/runtime concern).

## Observability

No dedicated storage-layer instruments on append. Inserts do not increment OpenTelemetry counters directly.

| Signal | Source | Notes |
| --- | --- | --- |
| Queue depth after accept | `litebus.inbox.queue.depth` / `litebus.outbox.queue.depth` | Diagnostics role `GetStatusCountsAsync` reflects new pending rows on next scrape |
| PostgreSQL work signal | Application logs | `NOTIFY` after append wakes processors; no dedicated meter |
| Transactional failure | Domain exception | Failed commit rolls back staged rows; no partial messaging row when configured correctly |

Register inbox and outbox meters through `AddLiteBusInboxMetrics()` and `AddLiteBusOutboxMetrics()` from the matching `*.Extensions.OpenTelemetry` packages.

## Deep docs

- [Inbox](../../Inbox.md)
- [Outbox](../../Outbox.md)
- [Transactional messaging writes](../../Transactional-Messaging-Writes.md)

## Test coverage

### Covered

#### `InboxStoreContractTests.AddAsync_ShouldReturnExistingCommandForDuplicateIdempotencyKey`

- **Use case**: Duplicate inbox idempotency key returns existing row
- **Test kind**: Contract
- **Description**: Append the same idempotency key twice for one tenant
- **Behavior**: `AddAsync` called with identical idempotency metadata
- **Expected outcome**: Second call returns the first envelope; one row in store
- **Remarks**: Inherited by PostgreSQL, EF, and InMemory inbox suites

#### `InboxStoreContractTests.AddAsync_SameIdempotencyKeyDifferentTenants_ShouldPersistBoth`

- **Use case**: Idempotency scope is per tenant
- **Test kind**: Contract
- **Description**: Same idempotency key under two tenant ids
- **Behavior**: Two `AddAsync` calls with different `tenant_id`
- **Expected outcome**: Both rows persist independently
- **Remarks**: Validates filtered unique index semantics

#### `InboxStoreContractTests.AddAsync_SameTenantSameIdempotencyKey_ShouldDedup`

- **Use case**: Same tenant and idempotency key deduplicates
- **Test kind**: Contract
- **Description**: Repeated accept with matching tenant and idempotency key
- **Behavior**: Second append with same tenant scope
- **Expected outcome**: Existing envelope returned; no duplicate row
- **Remarks**: `LiteBus.Storage.Testing`

#### `InboxStoreContractTests.AddAsync_WhenCommandIdAlreadyExists_ShouldReturnExistingRow`

- **Use case**: Duplicate message id returns existing inbox row
- **Test kind**: Contract
- **Description**: Append with a message id that already exists
- **Behavior**: `AddAsync` with known `message_id`
- **Expected outcome**: Existing envelope returned without insert
- **Remarks**: Message id takes precedence over new payload

#### `InboxStoreContractTests.AddAsync_ShouldPersistMetadataAndVisibleAfter`

- **Use case**: Append persists scheduling and metadata
- **Test kind**: Contract
- **Description**: Accept with `visible_after` and trace metadata
- **Behavior**: `AddAsync` with scheduled metadata variant
- **Expected outcome**: Stored row matches metadata and `visible_after`
- **Remarks**: Round-trip verified on read/lease

#### `InboxStoreContractTests.AddBatchAsync_ShouldReturnStoredEnvelopesInInputOrder`

- **Use case**: Batch inbox append preserves order
- **Test kind**: Contract
- **Description**: `AddBatchAsync` with multiple distinct items
- **Behavior**: Batch accept in one call
- **Expected outcome**: Returned envelopes match input order
- **Remarks**: Batch API contract

#### `InboxStoreContractTests.AddBatchAsync_ShouldReturnExistingRowForDuplicateIdempotencyKey`

- **Use case**: Batch dedup for duplicate idempotency key
- **Test kind**: Contract
- **Description**: Batch contains an idempotency key already stored
- **Behavior**: `AddBatchAsync` with one duplicate key
- **Expected outcome**: Duplicate slot returns existing envelope
- **Remarks**: Within-batch and store-level dedup

#### `InboxStoreContractTests.AddBatchAsync_WhenMessageIdAlreadyExists_ShouldReturnExistingRow`

- **Use case**: Batch returns existing row when message id exists
- **Test kind**: Contract
- **Description**: Batch item uses an existing message id
- **Behavior**: `AddBatchAsync` with known id
- **Expected outcome**: Existing envelope returned for that slot
- **Remarks**: Mirrors single-item id dedup

#### `OutboxStoreContractTests.AddAsync_ShouldReturnExistingMessageForDuplicateIdempotencyKey`

- **Use case**: Duplicate outbox idempotency key returns existing row
- **Test kind**: Contract
- **Description**: Enqueue same idempotency key twice
- **Behavior**: `EnqueueAsync` / store `AddAsync` with duplicate key
- **Expected outcome**: Second call returns first envelope
- **Remarks**: `LiteBus.Storage.Testing`

#### `OutboxStoreContractTests.AddAsync_ShouldReturnExistingMessageWhenMessageIdAlreadyExists`

- **Use case**: Duplicate outbox message id returns existing row
- **Test kind**: Contract
- **Description**: Enqueue with existing message id
- **Behavior**: Second enqueue with same id
- **Expected outcome**: Existing envelope returned
- **Remarks**: Inherited by PostgreSQL and EF outbox suites

#### `OutboxStoreContractTests.AddAsync_ShouldPersistTopicMetadataAndVisibleAfter`

- **Use case**: Outbox append persists topic and scheduling metadata
- **Test kind**: Contract
- **Description**: Enqueue with topic and `visible_after`
- **Behavior**: `AddAsync` with routing metadata
- **Expected outcome**: Stored row includes topic and deferred visibility
- **Remarks**: Topic index relies on persisted topic column

#### `PostgreSqlInboxStoreTests` (inherits `InboxStoreContractTests`)

- **Use case**: PostgreSQL inbox append contract parity
- **Test kind**: Contract (integration)
- **Description**: Full inbox contract suite against Npgsql store
- **Behavior**: All inherited append tests run on PostgreSQL
- **Expected outcome**: Same outcomes as abstract contract tests
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxStoreTests` (inherits `OutboxStoreContractTests`)

- **Use case**: PostgreSQL outbox append contract parity
- **Test kind**: Contract (integration)
- **Description**: Full outbox contract suite against Npgsql store
- **Behavior**: All inherited enqueue tests run on PostgreSQL
- **Expected outcome**: Same outcomes as abstract contract tests
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `TransactionalInboxAcceptTests.AcceptAsync_should_stage_envelope_with_contract_and_metadata`

- **Use case**: EF transactional inbox stages envelope before save
- **Test kind**: Unit
- **Description**: `ITransactionalInbox` accept inside DbContext transaction
- **Behavior**: `AcceptAsync` before `SaveChanges`
- **Expected outcome**: Envelope staged with contract name, version, and metadata; not visible until commit
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.UnitTests`

#### `TransactionalOutboxEnqueueTests.EnqueueAsync_should_stage_envelope_with_contract_and_metadata`

- **Use case**: EF transactional outbox stages envelope before save
- **Test kind**: Unit
- **Description**: `ITransactionalOutbox` enqueue inside DbContext transaction
- **Behavior**: `EnqueueAsync` before `SaveChanges`
- **Expected outcome**: Staged envelope with contract resolution and metadata
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.UnitTests`

#### `PostgreSqlTransactionalWritersIntegrationTests.AmbientProvider_should_enqueue_outbox_in_active_transaction`

- **Use case**: Ambient PostgreSQL provider enqueues in active transaction
- **Test kind**: Integration
- **Description**: Outbox append through ambient `IPostgreSqlTransactionProvider`
- **Behavior**: Enqueue inside open Npgsql transaction
- **Expected outcome**: Row visible only after commit; rolled back with transaction
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

### Untested

- Append path with payload encryption on PostgreSQL raw store (EF transactional encrypt tests exist in `TransactionalInboxAcceptTests.AcceptAsync_should_encrypt_payload_when_protector_configured`).
- Auto-commit `IInbox.AcceptAsync` from HTTP without dedicated storage-layer unit test (covered in hosting integration tests).

### Out-of-scope

- Handler existence validation at append time (analyzer and runtime concern).
- Dispatch or processor execution during append.
- Terminal status updates during append (state writer role).
