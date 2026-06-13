# Dead-letter store role

- **ID**: `storage.role.dead-letter`
- **Name**: Dead-letter store role
- **Maturity**: GA
- **Summary**: Requeue dead-lettered inbox or outbox rows for manual operator replay.

## What it does

`IInboxDeadLetterStore` and `IOutboxDeadLetterStore` expose `RequeueAsync` for one or many message identifiers. Implementations move rows from dead-letter status back to pending (or publishing-pending for outbox), clear lease fields, and reset visibility so processors pick them up again. `IInboxManager` / `IOutboxManager` and ASP.NET management endpoints call these APIs for operator workflows.

## Public surface

### Consumer contracts

| Type | Role |
| --- | --- |
| `IInboxDeadLetterStore` | Inbox manual replay |
| `IOutboxDeadLetterStore` | Outbox manual replay |
| `RequeueResult` | Requested vs actual requeue counts |
| `IInboxManager` / `IOutboxManager` | Operator facades over dead-letter store |

### Invocation

| Method | Typical caller |
| --- | --- |
| `RequeueAsync` (ids or envelopes) | `IInboxManager.RequeueDeadLetteredAsync`, management HTTP endpoints |
| `MoveToDeadLetterAsync` (contract tests) | Processor terminal transition into dead-letter status |

### Registration

- Part of operations composite on the singleton store; same instance as append and processing roles.

### Configuration

- No dedicated dead-letter options on store; processor max-attempt policy drives automatic dead lettering.

### Extension points

- Custom stores must implement atomic requeue that clears lease fields and resets status without altering payload or contract version.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Abstractions` | `IInboxDeadLetterStore` |
| `LiteBus.Outbox.Abstractions` | `IOutboxDeadLetterStore` |
| `LiteBus.Inbox`, `LiteBus.Outbox` | Manager implementations |
| `LiteBus.Extensions.AspNetCore` | HTTP requeue endpoints |

## Requires

- Operations composite store registered on the singleton adapter
- Rows already in dead-letter status

## Invariants

- Requeue returns `RequeueResult` with requested vs actual counts.
- Requeued rows are eligible for normal processor leasing.
- Does not modify payload or contract version.

## Non-goals

- No automatic broker DLQ integration (roadmap item).
- Does not delete rows (purge/retention roles).
- Does not change retry policy for in-flight failures.

## Observability

| Meter | Instrument | Type | When observed | Tags | Storage coupling |
| --- | --- | --- | --- | --- | --- |
| `LiteBus.Inbox` | `litebus.inbox.processor.dead_lettered` | Counter | Processor or hook moves row to dead letter | none | Automatic dead letter path |
| `LiteBus.Outbox` | `litebus.outbox.processor.dead_lettered` | Counter | Processor moves outbox row to dead letter | none | Automatic dead letter path |
| `LiteBus.Inbox` | `litebus.inbox.queue.depth` | Observable gauge | Status includes `dead_lettered` | `litebus.inbox.status` | Manual requeue shifts count back to pending |
| `LiteBus.Outbox` | `litebus.outbox.queue.depth` | Observable gauge | Status includes `dead_lettered` | `litebus.outbox.status` | Manual requeue shifts count back to pending |

Management API actions are application-audited; LiteBus does not ship built-in audit logging for operator requeue.

## Deep docs

- [Operations management](../durable-core/operations-management.md)
- [Lease, retry, and dead letter](../durable-core/lease-retry-dead-letter.md)

## Test coverage

### Covered

#### `InboxStoreContractTests.MoveToDeadLetterAsync_ShouldSetDeadLetteredStatus`

- **Use case**: Move inbox row to dead-letter status
- **Test kind**: Contract
- **Description**: Direct dead-letter transition on inbox row
- **Behavior**: `MoveToDeadLetterAsync` on leased row
- **Expected outcome**: Status dead_lettered; `dead_lettered_at` set when supported
- **Remarks**: Prerequisite for manual requeue tests

#### `OutboxStoreContractTests.MoveToDeadLetterAsync_ShouldSetDeadLetteredStatus`

- **Use case**: Move outbox row to dead-letter status
- **Test kind**: Contract
- **Description**: Direct dead-letter transition on outbox row
- **Behavior**: `MoveToDeadLetterAsync`
- **Expected outcome**: Dead-letter status persisted
- **Remarks**: Mirrors inbox contract

#### `InboxStoreContractTests.RequeueDeadLetterAsync_ShouldReturnEnvelopeToPending`

- **Use case**: Requeue single inbox dead-letter row
- **Test kind**: Contract
- **Description**: Manual replay of one dead-lettered inbox message
- **Behavior**: `RequeueAsync` with envelope id
- **Expected outcome**: Status pending; lease fields cleared
- **Remarks**: Core operator replay path

#### `InboxStoreContractTests.RequeueDeadLetterAsync_WithStringIds_ShouldRequeueMatchingRows`

- **Use case**: Requeue inbox dead-letter rows by string ids
- **Test kind**: Contract
- **Description**: Batch requeue by string message ids
- **Behavior**: `RequeueAsync` with id list
- **Expected outcome**: Matching rows return to pending
- **Remarks**: Manager facade uses same store API

#### `OutboxStoreContractTests.RequeueDeadLetterAsync_ShouldReturnMessageToPending`

- **Use case**: Requeue outbox dead-letter row
- **Test kind**: Contract
- **Description**: Manual replay of dead-lettered outbox message
- **Behavior**: `RequeueAsync`
- **Expected outcome**: Row pending and leasable again
- **Remarks**: `LiteBus.Storage.Testing`

#### `PostgreSqlInboxEndToEndTests.ProcessPendingAsync_WhenMaxAttemptsExceeded_ShouldMoveToDeadLetter`

- **Use case**: Processor moves inbox to dead-letter after max attempts
- **Test kind**: Integration
- **Description**: Repeated handler failures exhaust attempts
- **Behavior**: Multiple processor passes until max attempts
- **Expected outcome**: Row dead_lettered in database
- **Remarks**: Automatic dead letter via processor

#### `PostgreSqlOutboxEndToEndTests.ProcessPendingAsync_WhenMaxAttemptsExceeded_ShouldMoveToDeadLetter`

- **Use case**: Processor moves outbox to dead-letter after max attempts
- **Test kind**: Integration
- **Description**: Repeated dispatcher failures exhaust attempts
- **Behavior**: Multiple processor passes
- **Expected outcome**: Outbox row dead_lettered
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxProcessorAfterDispatchIntegrationTests.ProcessPendingAsync_when_after_dispatch_hook_fails_should_dead_letter_from_processing`

- **Use case**: After-dispatch hook failure dead-letters from processing
- **Test kind**: Integration
- **Description**: Hook throws after successful handler dispatch
- **Behavior**: Processor with failing `AfterDispatchAsync` hook
- **Expected outcome**: Row dead_lettered from processing status
- **Remarks**: Hook-driven dead letter path

#### `EfCoreInboxProcessorDeadLetterEndToEndTests.ProcessPendingAsync_WhenMaxAttemptsExceeded_ShouldMoveToDeadLetter`

- **Use case**: EF inbox dead-letter after max attempts
- **Test kind**: Integration
- **Description**: EF store with failing handler to exhaustion
- **Behavior**: Processor passes until limit
- **Expected outcome**: Dead-letter status in EF-backed table
- **Remarks**: `LiteBus.Inbox.Storage.EntityFrameworkCore.IntegrationTests`

#### `EfCoreOutboxProcessorDeadLetterEndToEndTests.ProcessPendingAsync_WhenMaxAttemptsExceeded_ShouldMoveToDeadLetter`

- **Use case**: EF outbox dead-letter after max attempts
- **Test kind**: Integration
- **Description**: EF store with failing dispatcher to exhaustion
- **Behavior**: Processor passes until limit
- **Expected outcome**: Dead-letter status persisted
- **Remarks**: `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests`

### Untested

- ASP.NET management HTTP requeue endpoints (hosting axis; store `RequeueAsync` is covered).
- Automatic broker DLQ integration (roadmap).

### Out-of-scope

- Hard delete or retention purge of dead-letter rows.
- Changing retry policy for in-flight failures still being processed.
- Broker-native dead-letter queues without store participation.
