# Lease store role

- **ID**: `storage.role.lease`
- **Name**: Lease store role
- **Maturity**: GA
- **Summary**: Atomically claim due inbox or outbox rows for one processor pass.

## What it does

`IInboxLeaseStore.LeasePendingAsync` and `IOutboxLeaseStore.LeasePendingAsync` claim rows whose status is pending or failed (inbox) / pending or failed (outbox), whose `visible_after` is due, and whose lease is absent or expired. Implementations set `lease_owner`, `lease_expires_at`, increment `attempt_count`, and return claimed envelopes. PostgreSQL uses `FOR UPDATE SKIP LOCKED`; EF uses provider-specific lease SQL; InMemory serializes with a process lock.

## Public surface

### Consumer contracts

| Type | Role |
| --- | --- |
| `IInboxLeaseStore` | Inbox processor leasing |
| `IOutboxLeaseStore` | Outbox processor leasing |
| `InboxLeaseRequest` / `OutboxLeaseRequest` | Batch size, owner id, lease duration, clock |
| `ILeaseRenewable` | Optional lease renewal during long handlers |

### Invocation

| Method | Typical caller |
| --- | --- |
| `LeasePendingAsync` | `PipelinedInboxProcessor`, `PipelinedOutboxProcessor` |
| Lease renewal (when implemented) | Processor during long-running handler or publish |

### Registration

- Same singleton as append and state writer roles; resolved through processing composite `IInboxProcessingStore` / `IOutboxProcessingStore`.

### Configuration

| Option surface | Purpose |
| --- | --- |
| Processor options (`InboxProcessorOptions`, `OutboxProcessorOptions`) | Batch size, lease duration, poll interval |
| Store options | Tenant scoping and table names per adapter |

### Extension points

- Custom stores must implement lease SQL or in-memory locking consistent with `FOR UPDATE SKIP LOCKED` semantics on relational backends.
- `ILeaseRenewable` allows adapters to extend lease lifetime during dispatch.

## Packages

| Package | Implementations |
| --- | --- |
| `LiteBus.Inbox.Abstractions` | `IInboxLeaseStore` |
| `LiteBus.Outbox.Abstractions` | `IOutboxLeaseStore` |
| All `*.Storage.*` adapters | Same singleton as append role |

## Requires

- `durable-core.inbox-processor` or `durable-core.outbox-processor`
- Store registered before `EnableInboxProcessor` / `EnableOutboxProcessor`

## Invariants

- `IsAvailable` must guard `LeaseExpiresAt is not null` when status is processing or publishing.
- Expired leases become eligible for another worker (at-least-once semantics).
- Multiple processor instances can lease different rows concurrently on PostgreSQL.
- InMemory leasing does not simulate cross-process locking.

## Non-goals

- Does not execute handlers or publish to brokers (processor + dispatch).
- Does not persist terminal outcomes (state writer role).
- Does not accept new messages.

## Observability

| Meter | Instrument | Type | When observed | Tags | Storage coupling |
| --- | --- | --- | --- | --- | --- |
| `LiteBus.Inbox` | `litebus.inbox.processor.leases_acquired` | Counter | Rows claimed in a processor pass | none | Incremented once per leased inbox envelope |
| `LiteBus.Inbox` | `litebus.inbox.processor.lease_lost` | Counter | Lease renewal fails before dispatch completes | none | Store reports lost lease on persist or renewal |
| `LiteBus.Outbox` | `litebus.outbox.processor.leases_acquired` | Counter | Rows claimed in a processor pass | none | Incremented once per leased outbox envelope |
| `LiteBus.Outbox` | `litebus.outbox.processor.lease_lost` | Counter | Lease renewal fails before publish completes | none | Store reports lost lease on persist or renewal |

Queue depth gauges (`litebus.inbox.queue.depth`, `litebus.outbox.queue.depth`) shift from pending to processing when leases succeed.

## Deep docs

- [Architecture — Storage axis](../../Architecture.md#storage-axis)
- [Reliable messaging semantics](../../Reliable-Messaging-Semantics.md)

## Test coverage

### Covered

#### `InboxStoreContractTests.LeasePendingAsync_ShouldLeaseAndCompleteCommand`

- **Use case**: Lease and complete inbox command
- **Test kind**: Contract
- **Description**: Single pending inbox row is leased and driven to completed
- **Behavior**: `LeasePendingAsync` then terminal persist
- **Expected outcome**: Row transitions pending to processing to completed
- **Remarks**: Core lease plus state writer path

#### `InboxStoreContractTests.LeasePendingAsync_WhenVisibleAfterInFuture_ShouldNotLeaseCommand`

- **Use case**: Skip inbox lease when not yet visible
- **Test kind**: Contract
- **Description**: Row with future `visible_after`
- **Behavior**: `LeasePendingAsync` before due time
- **Expected outcome**: Empty lease batch
- **Remarks**: Scheduling metadata honored at lease time

#### `InboxStoreContractTests.LeasePendingAsync_ShouldOrderByCreatedAtAndRespectBatchSize`

- **Use case**: Inbox lease ordering and batch limit
- **Test kind**: Contract
- **Description**: Multiple pending rows with varied `created_at`
- **Behavior**: Lease with small batch size
- **Expected outcome**: Oldest rows first; count limited to batch size
- **Remarks**: FIFO ordering invariant

#### `InboxStoreContractTests.LeasePendingAsync_WhenFailedAndVisibleAfterReached_ShouldLeaseAgain`

- **Use case**: Re-lease failed inbox row after retry due
- **Test kind**: Contract
- **Description**: Failed row with past `visible_after`
- **Behavior**: Second `LeasePendingAsync` after retry window
- **Expected outcome**: Row leased again for retry
- **Remarks**: Failed status remains leasable when due

#### `InboxStoreContractTests.LeasePendingAsync_ShouldIncrementAttemptCountAtLeaseTime`

- **Use case**: Attempt count increments at lease
- **Test kind**: Contract
- **Description**: Lease increments `attempt_count`
- **Behavior**: Single lease operation
- **Expected outcome**: `attempt_count` increased by one
- **Remarks**: Used for max-attempt dead lettering

#### `InboxStoreContractTests.LeasePendingAsync_ShouldSetLeaseExpiresAtWhenProcessing`

- **Use case**: Lease sets expiry timestamp
- **Test kind**: Contract
- **Description**: Processing row receives `lease_expires_at`
- **Behavior**: Lease with configured duration
- **Expected outcome**: Non-null `lease_expires_at` on leased envelope
- **Remarks**: `IsAvailable` guard depends on this field

#### `InboxStoreContractTests.LeasePendingAsync_ShouldRoundTripTraceContext`

- **Use case**: Trace context survives lease
- **Test kind**: Contract
- **Description**: Append with trace metadata then lease
- **Behavior**: `LeasePendingAsync` on traced row
- **Expected outcome**: Trace context identical on leased envelope
- **Remarks**: JSON column round-trip

#### `InboxStoreContractTests.LeasePendingAsync_WhenLeaseExpires_ShouldReclaimProcessingCommand`

- **Use case**: Reclaim inbox row when lease expires
- **Test kind**: Contract
- **Description**: Stale processing row with expired lease
- **Behavior**: Second worker leases after expiry
- **Expected outcome**: Row reclaimed and leased again
- **Remarks**: At-least-once semantics

#### `InboxStoreContractTests.LeasePendingAsync_ConcurrentWorkers_ShouldLeaseDisjointCommands`

- **Use case**: Concurrent inbox workers lease disjoint rows
- **Test kind**: Contract
- **Description**: Parallel lease from two owners
- **Behavior**: Concurrent `LeasePendingAsync` calls
- **Expected outcome**: No overlapping message ids between workers
- **Remarks**: PostgreSQL uses `SKIP LOCKED`

#### `OutboxStoreContractTests.LeasePendingAsync_ShouldRespectRetryVisibility`

- **Use case**: Outbox lease respects retry visibility
- **Test kind**: Contract
- **Description**: Failed outbox row with future then past `visible_after`
- **Behavior**: Lease before and after retry due
- **Expected outcome**: Skipped until visible; leased when due
- **Remarks**: Mirrors inbox retry semantics

#### `OutboxStoreContractTests.LeasePendingAsync_WhenVisibleAfterInFuture_ShouldNotLeaseMessage`

- **Use case**: Skip outbox lease when not yet visible
- **Test kind**: Contract
- **Description**: Deferred publish row
- **Behavior**: Lease before `visible_after`
- **Expected outcome**: Empty lease batch
- **Remarks**: Scheduling at enqueue time

#### `OutboxStoreContractTests.LeasePendingAsync_ShouldOrderByCreatedAtAndRespectBatchSize`

- **Use case**: Outbox lease ordering and batch limit
- **Test kind**: Contract
- **Description**: Multiple pending outbox rows
- **Behavior**: Lease with batch cap
- **Expected outcome**: Oldest first; respects batch size
- **Remarks**: FIFO ordering

#### `OutboxStoreContractTests.LeasePendingAsync_WhenLeaseExpires_ShouldReclaimPublishingMessage`

- **Use case**: Reclaim outbox row when lease expires
- **Test kind**: Contract
- **Description**: Stale publishing row
- **Behavior**: Lease after `lease_expires_at`
- **Expected outcome**: Row reclaimed for another publish attempt
- **Remarks**: Publishing status reclaim path

#### `OutboxStoreContractTests.LeasePendingAsync_ConcurrentPublishers_ShouldLeaseDisjointMessages`

- **Use case**: Concurrent outbox publishers lease disjoint rows
- **Test kind**: Contract
- **Description**: Parallel lease from two owners
- **Behavior**: Concurrent `LeasePendingAsync`
- **Expected outcome**: Disjoint message sets per worker
- **Remarks**: Production multi-instance pattern

#### `PostgreSqlInboxProcessorLeaseStressTests.ProcessPendingAsync_parallel_workers_should_produce_single_terminal_state_per_message`

- **Use case**: Parallel PostgreSQL inbox workers single terminal state
- **Test kind**: Integration
- **Description**: Multiple processor instances compete for one message
- **Behavior**: Parallel `ProcessPendingAsync` loops
- **Expected outcome**: Exactly one terminal outcome per message id
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `InMemoryOutboxStoreLeaseAvailabilityTests.LeasePendingAsync_WhenPublishingWithNullLeaseExpiry_ShouldNotLeaseImmediately`

- **Use case**: InMemory null lease expiry blocks immediate reclaim
- **Test kind**: Unit
- **Description**: Publishing row with null `lease_expires_at`
- **Behavior**: Immediate second lease attempt
- **Expected outcome**: Row not available for reclaim
- **Remarks**: InMemory-specific availability guard

#### `InMemoryOutboxStoreLeaseAvailabilityTests.LeasePendingAsync_WhenPublishingWithNullLeaseExpiryBecomesStale_ShouldReclaim`

- **Use case**: InMemory reclaim after null lease becomes stale
- **Test kind**: Unit
- **Description**: Publishing row ages past implicit stale threshold
- **Behavior**: Lease after time advance
- **Expected outcome**: Row reclaimed
- **Remarks**: `LiteBus.Outbox.Storage.InMemory.UnitTests`

### Untested

- `ILeaseRenewable` long-handler renewal paths without processor integration coverage.
- Cross-process InMemory lease simulation (by design in-process only).

### Out-of-scope

- Handler execution and broker publish (processor and dispatch axes).
- Terminal outcome persistence (state writer role).
- Accepting new messages during lease (append role).
