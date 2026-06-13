# State writer store role

- **ID**: `storage.role.state-writer`
- **Name**: State writer store role
- **Maturity**: GA
- **Summary**: Persist processor outcomes: completed, retry scheduling, and dead-letter transitions.

## What it does

`IInboxStateWriter.PersistAsync` and `IOutboxStateWriter.PersistAsync` apply terminal or intermediate state after dispatch. Processors pass structured persist results (succeeded, failed with retry delay, dead-lettered) including `completed_at` / `published_at`, `last_error`, lease clearance, and status changes. State writes run on the same singleton store instance that leased the row, typically on a separate pooled connection from the HTTP request path.

## Public surface

### Consumer contracts

| Type | Role |
| --- | --- |
| `IInboxStateWriter` | Inbox outcome persistence |
| `IOutboxStateWriter` | Outbox outcome persistence |
| `InboxPersistResult` / `OutboxPersistResult` | Processor-to-store outcome models |
| `PersistOutcome` variants | Succeeded, failed, dead-lettered discriminated results |

### Invocation

| Method | Typical caller |
| --- | --- |
| `PersistAsync` (single and batch) | `PipelinedInboxProcessor`, `PipelinedOutboxProcessor` after dispatch |
| `MarkFailedAsync` (contract tests) | Direct store tests for retry scheduling |

### Registration

- Resolved from the same singleton as lease role via `IInboxProcessingStore` / `IOutboxProcessingStore`.

### Configuration

| Option surface | Purpose |
| --- | --- |
| Processor retry and dead-letter options | `visible_after` on failed outcomes, max attempts |
| Store options | Schema and connection behavior per adapter |

### Extension points

- Custom stores must apply optimistic concurrency on persist (lease owner match) and return skip counts when lease is lost.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Abstractions` | `IInboxStateWriter` |
| `LiteBus.Outbox.Abstractions` | `IOutboxStateWriter` |
| `LiteBus.Inbox`, `LiteBus.Outbox` | Processors invoke state writers after dispatch |

## Requires

- Prior successful lease on the same envelope
- Registered storage adapter implementing processing composite roles

## Invariants

- Completed inbox rows set `completed_at`; published outbox rows set `published_at`.
- Failed retries clear or shorten lease and update `visible_after` per processor options.
- Dead-letter transitions set `dead_lettered_at` where schema supports operational history columns.
- State writer does not re-run dispatch.

## Non-goals

- Does not perform manual operator replay (dead-letter store role).
- Does not delete aged rows (retention role).
- Does not accept or enqueue new work.

## Observability

| Meter | Instrument | Type | When observed | Tags | Storage coupling |
| --- | --- | --- | --- | --- | --- |
| `LiteBus.Inbox` | `litebus.inbox.processor.succeeded` | Counter | Terminal persist marks completed | none | `PersistAsync` succeeded outcome |
| `LiteBus.Inbox` | `litebus.inbox.processor.failed` | Counter | Terminal persist marks failed with retry | none | Failed outcome with `visible_after` |
| `LiteBus.Inbox` | `litebus.inbox.processor.dead_lettered` | Counter | Row moved to dead letter | none | Dead-letter persist path |
| `LiteBus.Inbox` | `litebus.inbox.processor.persist_skipped` | Counter | Persist skipped because lease lost | none | Store returns skip when lease reclaimed |
| `LiteBus.Inbox` | `litebus.inbox.processor.persist_rejected` | Counter | Persist rejected because lease lost | none | Competing worker won lease |
| `LiteBus.Outbox` | `litebus.outbox.processor.published` | Counter | Terminal persist marks published | none | Successful publish outcome |
| `LiteBus.Outbox` | `litebus.outbox.processor.failed` | Counter | Publish failed with retry scheduled | none | Failed outcome with `visible_after` |
| `LiteBus.Outbox` | `litebus.outbox.processor.dead_lettered` | Counter | Outbox row dead lettered | none | Max attempts or hook failure |
| `LiteBus.Outbox` | `litebus.outbox.processor.persist_skipped` | Counter | Persist skipped because lease lost | none | Store skip count |
| `LiteBus.Outbox` | `litebus.outbox.processor.persist_rejected` | Counter | Persist rejected because lease lost | none | Competing worker won lease |

Queue depth gauges update when terminal statuses change (`litebus.inbox.status`, `litebus.outbox.status`).

## Deep docs

- [Lease, retry, and dead letter](../durable-core/lease-retry-dead-letter.md)
- [Envelope lifecycle](../durable-core/envelope-lifecycle.md)

## Test coverage

### Covered

#### `InboxStoreContractTests.MarkFailedAsync_ShouldSetFailedStateAndVisibleAfter`

- **Use case**: Mark inbox failed with retry visibility
- **Test kind**: Contract
- **Description**: Direct failed state write on leased row
- **Behavior**: `MarkFailedAsync` with `visible_after`
- **Expected outcome**: Status failed; lease cleared; retry scheduled
- **Remarks**: State writer contract without full processor

#### `OutboxStoreContractTests.MarkFailedAsync_ShouldSetFailedStateAndVisibleAfter`

- **Use case**: Mark outbox failed with retry visibility
- **Test kind**: Contract
- **Description**: Direct failed state write on leased outbox row
- **Behavior**: `MarkFailedAsync` with deferred retry
- **Expected outcome**: Failed status and future `visible_after`
- **Remarks**: Mirrors inbox failed contract

#### `PostgreSqlInboxStoreBatchMarkFailedTests.PersistAsync_batch_with_null_visible_after_should_persist_failed_status`

- **Use case**: Batch persist failed with null visible_after
- **Test kind**: Integration
- **Description**: PostgreSQL batch persist of failed outcomes without retry delay
- **Behavior**: `PersistAsync` batch with null `visible_after`
- **Expected outcome**: Failed status persisted
- **Remarks**: PostgreSQL-specific batch path

#### `PostgreSqlInboxStorePersistResultTests.PersistAsync_batch_completed_should_use_envelope_completed_at`

- **Use case**: Persist completed uses envelope completed_at
- **Test kind**: Integration
- **Description**: Batch completed persist on PostgreSQL inbox store
- **Behavior**: `PersistAsync` with completed outcome and explicit timestamp
- **Expected outcome**: Row `completed_at` matches envelope value
- **Remarks**: Timestamp ownership on terminal write

#### `PostgreSqlInboxStorePersistResultTests.PersistAsync_when_lease_reclaimed_should_report_lease_lost`

- **Use case**: Persist reports lease lost after reclaim
- **Test kind**: Integration
- **Description**: Competing lease causes persist skip
- **Behavior**: Persist after another worker reclaimed row
- **Expected outcome**: Skip count reported; row unchanged by loser
- **Remarks**: Drives `persist_skipped` / `persist_rejected` metrics

#### `PostgreSqlInboxProcessorAfterDispatchIntegrationTests.PersistAsync_when_completed_already_persisted_should_skip_dead_letter_transition`

- **Use case**: Skip dead-letter when already completed
- **Test kind**: Integration
- **Description**: Late dead-letter persist after success
- **Behavior**: Persist dead-letter on completed row
- **Expected outcome**: No status regression to dead letter
- **Remarks**: Idempotent terminal state guard

#### `PostgreSqlInboxEndToEndTests.ProcessPendingAsync_WhenHandlerFails_ShouldMarkFailedWithVisibleAfter`

- **Use case**: Processor marks inbox failed after handler error
- **Test kind**: Integration
- **Description**: Full processor pass with failing handler
- **Behavior**: `ProcessPendingAsync` with exception-throwing handler
- **Expected outcome**: Row failed with retry `visible_after`
- **Remarks**: End-to-end state writer via processor

#### `PostgreSqlOutboxEndToEndTests.ProcessPendingAsync_WhenDispatcherFails_ShouldMarkFailedWithVisibleAfter`

- **Use case**: Processor marks outbox failed after dispatcher error
- **Test kind**: Integration
- **Description**: Full outbox pass with failing dispatcher
- **Behavior**: `ProcessPendingAsync` with always-failing dispatcher
- **Expected outcome**: Failed status with deferred retry
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxEndToEndTests.ProcessPendingAsync_ShouldExecuteScheduledCommandThroughPostgreSqlStore`

- **Use case**: Processor completes inbox command through store
- **Test kind**: Integration
- **Description**: Successful handler dispatch and persist
- **Behavior**: Full inbox processor pass
- **Expected outcome**: Row completed with `completed_at`
- **Remarks**: Lease plus state writer E2E

#### `PostgreSqlOutboxEndToEndTests.ProcessPendingAsync_ShouldPublishEventThroughPostgreSqlStore`

- **Use case**: Processor publishes outbox event through store
- **Test kind**: Integration
- **Description**: Successful publish and terminal persist
- **Behavior**: Full outbox processor pass
- **Expected outcome**: Row published with `published_at`
- **Remarks**: Lease plus state writer E2E

#### `EfCoreInboxProcessorHandlerFailureEndToEndTests.ProcessPendingAsync_WhenHandlerFails_ShouldMarkFailedWithVisibleAfter`

- **Use case**: EF inbox handler failure persists failed state
- **Test kind**: Integration
- **Description**: EF Core store with failing handler
- **Behavior**: Processor pass on EF inbox store
- **Expected outcome**: Failed row with retry schedule
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `EfCoreOutboxProcessorDispatcherFailureEndToEndTests.ProcessPendingAsync_WhenDispatcherFails_ShouldMarkFailedWithVisibleAfter`

- **Use case**: EF outbox dispatcher failure persists failed state
- **Test kind**: Integration
- **Description**: EF Core store with failing dispatcher
- **Behavior**: Processor pass on EF outbox store
- **Expected outcome**: Failed status persisted
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests`

### Untested

- Dedicated `IInboxStateWriter` unit tests isolated from processor pipeline (behavior covered via contract and E2E suites).
- State writer metrics emission asserted at storage layer (processor OpenTelemetry packages own counters).

### Out-of-scope

- Manual operator replay of dead-letter rows (dead-letter role).
- Retention delete of aged terminal rows (retention role).
- Accept or enqueue of new work (append role).
