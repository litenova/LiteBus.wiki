# Operations and management

**ID:** `durable-core.operations-management`  
**Maturity:** GA

## Summary

Provide operator-facing APIs to query durable messages, inspect schema and retention state, purge safely, and control processor lifecycle.

## What it does

Inbox and outbox managers expose browse, status, replay, purge, schema info, and retention control operations. Processor control interfaces support pause, resume, and drain workflows. ASP.NET management endpoints can map these contracts to HTTP routes in hosting extensions.

## Public surface

### Consumer contracts

- **`IInboxManager` / `IOutboxManager`**: Query, get by id, requeue, purge, status counts, schema info, retention status, and manual retention purge.
- **`IInboxProcessorControl` / `IOutboxProcessorControl`**: `State`, `PauseAsync`, `ResumeAsync`, and `DrainAsync`.
- **Filter and paging models**: `InboxMessageFilter`, `OutboxMessageFilter`, page request and page result types.
- **`RequeueResult`**: Requested versus actual replay counts.
- **`StoreSchemaInfo` and `RetentionRunStatus`**: Schema and cleanup diagnostics models.

### Invocation

- Query message pages for operational triage.
- Requeue dead letters globally or by id.
- Purge with guarded confirmation for broad filters.
- Pause or drain processors during maintenance windows.

### Registration

- Managers are registered by inbox and outbox core modules.
- Processor control is available when processor hosting is enabled.
- HTTP endpoints are provided by `LiteBus.Extensions.AspNetCore` when configured.

### Configuration

- Purge requires explicit `confirm=true` for unrestricted filters.
- Retention host options control automatic cleanup cadence and age thresholds.
- Processor host options influence pause and drain operational behavior.

### Extension points

- Applications can expose manager contracts through custom admin APIs.
- Diagnostic checks can be added via module builders (`AddDiagnosticCheck<TCheck>(name)`).

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Abstractions` | Inbox management and processor control contracts |
| `LiteBus.Outbox.Abstractions` | Outbox management and processor control contracts |
| `LiteBus.Inbox`, `LiteBus.Outbox` | Manager and control implementations |
| `LiteBus.Extensions.AspNetCore` | Optional HTTP management endpoints |

## Requires

- Registered storage adapters implementing operations store roles.
- Processor enabled for pause/resume/drain controls.
- Host integration for endpoint exposure when using HTTP management.

## Invariants

- Purge safety guard blocks unrestricted destructive deletes without confirmation.
- Requeue only transitions dead-letter rows back to pending.
- Processor control transitions states without bypassing lease safety rules.

## Non-goals

- Built-in authentication or authorization for management APIs.
- Cross-axis unified admin service that hides inbox/outbox distinctions.
- Automatic dead-letter replay policies.

## Observability

### Processor state gauges

- `litebus.inbox.processor.state` and `litebus.outbox.processor.state` expose running, paused, and draining states.

### Queue depth and status counts

- Queue depth gauges expose status-tagged backlog trends.
- `GetStatusCountsAsync` provides direct operational counts outside metric scrape windows.

### Cleanup and diagnostics

- `litebus.inbox.cleanup.errors` and `litebus.outbox.cleanup.errors` counters surface cleanup failures.
- Schema diagnostics from `GetSchemaInfoAsync` support deploy validation.

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Diagnostics and health](../../Diagnostics-and-Health.md)
- [Architecture](../../Architecture.md)

## Test coverage

### Consolidated test projects

- `LiteBus.Inbox.UnitTests`
- `LiteBus.Outbox.UnitTests`
- `LiteBus.Storage.IntegrationTests`
- `LiteBus.Extensions.IntegrationTests`

### Covered use cases

- Manager query, get-by-id, purge guard, and requeue operations.
- Processor pause, drain, and resume control behavior.
- Retention status and manual purge invocation.
- Management endpoint route behavior in extension tests.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| End-to-end authorization policy around management endpoints | Application-owned | Framework endpoint behavior exists; app auth is not covered in core tests | Integration | Low |

### Out-of-scope use cases

- Opinionated built-in RBAC for operational APIs.
# Operations and management

**ID:** `durable-core.operations-management`  
**Maturity:** GA

## Summary

Operator APIs and HTTP endpoints to query envelopes, control processors, purge rows, run retention, and inspect schema and queue health.

## What it does

`IInboxManager` and `IOutboxManager` expose browse, get-by-id, dead-letter requeue, filtered purge, status counts, schema info, and retention purge/status. ASP.NET extensions map management routes under a configurable prefix. Processor control supports pause, resume, and drain through hosted service integration. Purge of unrestricted filters requires explicit confirmation to prevent accidental full-table delete.

## Public surface

### Consumer contracts

- **`IInboxManager` / `IOutboxManager`**: Operator-facing browse, replay, purge, and diagnostics API. Inject in tools, runbooks, or HTTP handlers.
- **`InboxMessageFilter` / `OutboxMessageFilter`**: Query and purge predicates (status, contract, tenant, correlation, created range, message ids). Use `DeadLettered` static shortcut for replay workflows.
- **`InboxMessagePageRequest` / `OutboxMessagePageRequest`**: Page size and continuation cursor for `QueryAsync`.
- **`RequeueResult`**: Requested versus actually requeued counts from `RequeueAsync`.
- **`StoreSchemaInfo`**: Expected and recorded schema versions from `GetSchemaInfoAsync`.
- **`RetentionRunStatus`**: Configured retention policy and most recent cleanup outcome from `GetRetentionStatusAsync`.
- **`IInboxProcessorControl` / `IOutboxProcessorControl`**: Pause, resume, drain, and state inspection for background processors.

### Invocation (manager API)

- **`QueryAsync(filter, pageRequest, CancellationToken)`**: Returns one page of stored envelopes matching optional predicates.
- **`GetMessageAsync(messageId, CancellationToken)`**: Returns one envelope by id, or null when absent.
- **`RequeueDeadLettersAsync(CancellationToken)`**: Moves every dead-lettered row back to pending.
- **`RequeueAsync(messageIds, CancellationToken)`**: Requeues supplied ids; returns `RequeueResult` with requested vs actual counts.
- **`PurgeAsync(filter, confirm, CancellationToken)`**: Deletes matching rows. Throws `InboxManagementException` / `OutboxManagementException` when `confirm` is false and the filter is unrestricted.
- **`GetStatusCountsAsync(CancellationToken)`**: Returns row counts grouped by status enum.
- **`GetSchemaInfoAsync(CancellationToken)`**: Returns schema version metadata for the active store backend.
- **`GetRetentionStatusAsync(CancellationToken)`**: Returns retention configuration and last cleanup outcome.
- **`RunRetentionPurgeAsync(CancellationToken)`**: Deletes completed (inbox) or published (outbox) rows older than configured retention immediately.

### Processor control

- **`IInboxProcessorControl.PauseAsync` / `ResumeAsync`**: Blocks or restores new lease batches while in-flight work continues per processor options.
- **`IInboxProcessorControl.DrainAsync(timeout, CancellationToken)`**: Processes pending rows then stops accepting new passes until resume.
- **`GetState()`**: Returns Running, Paused, or Draining for observable processor state gauges.

Outbox control mirrors inbox through **`IOutboxProcessorControl`**.

### HTTP surface

Register options with **`AddLiteBusManagement`**, then map routes with **`AddLiteBusManagementEndpoints`**. Default prefix is `litebus`; configure via **`LiteBusManagementOptions.RoutePrefix`**, **`AllowAnonymous`**, and **`AuthorizationPolicy`**.

| Route (under `{prefix}/inbox` or `{prefix}/outbox`) | Maps to |
| --- | --- |
| `GET /messages` | `QueryAsync` |
| `GET /messages/{messageId}` | `GetMessageAsync` |
| `POST /messages/requeue` | `RequeueAsync` (body: message ids) |
| `POST /messages/requeue-dead-letters` | `RequeueDeadLettersAsync` |
| `DELETE /messages` | `PurgeAsync` (requires `{ "confirm": true }` when unrestricted) |
| `GET /status-counts` | `GetStatusCountsAsync` |
| `GET /schema` | `GetSchemaInfoAsync` |
| `GET /retention/status` | `GetRetentionStatusAsync` |
| `POST /retention/purge` | `RunRetentionPurgeAsync` |
| `GET /processor/state` | Processor control state |
| `POST /processor/pause`, `/resume`, `/drain` | Processor control |

`GET {prefix}/health` runs registered **`IDiagnosticCheck`** probes through **`LiteBusHostManifest`**.

When an axis is not registered, its route group returns **404 Not Found** for all paths.

### Registration and configuration

- **`InboxModuleBuilder.EnableCleanup(configure?)` / outbox equivalent**: Registers scheduled retention background service and **`InboxCleanupHostOptions`** / outbox cleanup options.
- Managers register automatically when inbox or outbox modules build with storage that implements query, purge, dead-letter, retention, and diagnostics roles.
- **`AddLiteBusManagementEndpoints`** requires **`IInboxManager`** or **`IOutboxManager`** in DI for axis routes; processor routes require the matching processor control registration.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox`, `LiteBus.Outbox` | Manager implementations |
| `LiteBus.Inbox.Abstractions`, `LiteBus.Outbox.Abstractions` | Manager interfaces, filters |
| `LiteBus.Extensions.AspNetCore` | HTTP management routes |
| `LiteBus.Extensions.Diagnostics.HealthChecks` | Health bridge |

## Requires

- Storage implementing query, purge, dead-letter, retention, diagnostics roles
- Authentication/authorization configured for management endpoints in production
- Inbox/outbox module registered for axis-specific routes (404 when axis absent)

## Invariants

- Unrestricted purge without narrowing filter requires `{ "confirm": true }` body (HTTP) or `confirm: true` parameter (API)
- Requeue returns `RequeueResult` with requested vs actual counts
- Drain stops new leases; in-flight work completes per processor options
- Management does not bypass lease ownership for active processing rows

## Non-goals

- Built-in RBAC beyond ASP.NET policies you configure
- Guaranteed instant process exit without hosted-service stop
- Cross-region replication management

## Observability

Management actions log at Information when invoked through HTTP handlers. Operator queries complement processor and queue telemetry; they do not replace it.

### Queue depth gauges

| Instrument | Constant | Meter | Tags | Registration |
| --- | --- | --- | --- | --- |
| `litebus.inbox.queue.depth` | `LiteBusInboxTelemetry.QueueDepthInstrumentName` | `LiteBus.Inbox` | `litebus.inbox.status` | `AddLiteBusInboxMetrics()` |
| `litebus.outbox.queue.depth` | `LiteBusOutboxTelemetry.QueueDepthInstrumentName` | `LiteBus.Outbox` | `litebus.outbox.status` | `AddLiteBusOutboxMetrics()` |

`GetStatusCountsAsync` returns the same status groupings as the depth gauge tags. Compare API counts to OTel scrapes when validating dashboards.

### Processor state gauges

| Instrument | Constant | Values | When read |
| --- | --- | --- | --- |
| `litebus.inbox.processor.state` | `LiteBusInboxTelemetry.ProcessorStateInstrumentName` | Running, Paused, Draining | Observable scrape of `IInboxProcessorControl` |
| `litebus.outbox.processor.state` | `LiteBusOutboxTelemetry.ProcessorStateInstrumentName` | Running, Paused, Draining | Observable scrape of `IOutboxProcessorControl` |

HTTP `GET .../processor/state` exposes the same state to operators without OTel.

### Retention and cleanup

| Instrument | Constant | When incremented |
| --- | --- | --- |
| `litebus.inbox.cleanup.errors` | `LiteBusInboxTelemetry.CleanupErrorInstrumentName` | Scheduled or manual retention purge throws |
| `litebus.outbox.cleanup.errors` | `LiteBusOutboxTelemetry.CleanupErrorInstrumentName` | Outbox retention purge throws |

`GetRetentionStatusAsync` surfaces last run outcome for runbooks when metrics are unavailable.

### Health and diagnostics

- **`GET {prefix}/health`**: Aggregates **`IDiagnosticCheck`** results from **`LiteBusHostManifest`**. Respects **`FailHealthWhenNoProbes`** on hosting options.
- **`LiteBus.Extensions.Diagnostics.HealthChecks`**: Maps diagnostic aggregate to ASP.NET **`IHealthCheck`** when registered separately from management routes.

### Operational signals

- Rising pending depth with flat processing rate: processor lag or lease contention (see queue depth gauges).
- Paused processor state persisting unexpectedly: operator pause not followed by resume, or drain timeout exceeded.
- Purge or requeue HTTP **400**: unrestricted filter without confirm, or operator safety exception from manager API.

## Deep docs

- [Operations and management](../../Operations-and-Management.md)
- [Production runbook](../../Production-Runbook.md)
- [Diagnostics and health](../../Diagnostics-and-Health.md)
- [Hosted services](../../Hosted-services.md)

## Test coverage

### Covered use cases

#### `InboxManagerTests.RequeueAsync_WithMessageIds_ShouldReturnRowsToPending`

- **Use case**: When an operator requeues specific inbox message ids, dead-lettered rows return to pending.
- **Test kind**: Unit
- **Description**: In-memory inbox with dead-lettered rows and `IInboxManager` resolved from module host.
- **Behavior**: `RequeueAsync` with explicit message id list.
- **Expected outcome**: Matching rows move to pending status.
- **Remarks**: `tests/LiteBus.Inbox.UnitTests`

#### `InboxManagerRequeueTests.RequeueAsync_should_return_requested_and_requeued_counts`

- **Use case**: When partial requeue succeeds, the manager exposes requested versus actual counts.
- **Test kind**: Unit
- **Description**: Requeue with ids where some rows are not dead-lettered or missing.
- **Behavior**: `IInboxManager.RequeueAsync` partial match.
- **Expected outcome**: `RequeueResult` reflects requested and requeued counts.
- **Remarks**: `tests/LiteBus.Inbox.UnitTests`

#### `RequeueResultTests.RequeueResult_should_expose_requested_and_requeued_counts`

- **Use case**: When `RequeueResult` is constructed, both count properties are readable.
- **Test kind**: Unit
- **Description**: Value object construction with known counts.
- **Behavior**: `RequeueResult` property access.
- **Expected outcome**: Requested and requeued counts match inputs.
- **Remarks**: `tests/LiteBus.Inbox.UnitTests`

#### `OutboxManagerTests.RequeueAsync_WithMessageIds_ShouldReturnRowsToPending`

- **Use case**: When an operator requeues specific outbox message ids, dead-lettered rows return to pending.
- **Test kind**: Unit
- **Description**: In-memory outbox with dead-lettered rows.
- **Behavior**: `IOutboxManager.RequeueAsync` with message ids.
- **Expected outcome**: Matching rows move to pending status.
- **Remarks**: `tests/LiteBus.Outbox.UnitTests`

#### `InboxManagerTests.PurgeAsync_WithoutConfirm_ShouldThrowForUnrestrictedFilter`

- **Use case**: When an operator purges with an unrestricted filter and no confirm flag, the inbox manager rejects the operation.
- **Test kind**: Unit
- **Description**: Empty or all-matching filter with `confirm: false`.
- **Behavior**: `IInboxManager.PurgeAsync` safety guard.
- **Expected outcome**: `InboxManagementException` thrown.
- **Remarks**: `tests/LiteBus.Inbox.UnitTests`

#### `OutboxManagerTests.PurgeAsync_WithoutConfirm_ShouldThrowForUnrestrictedFilter`

- **Use case**: When an operator purges with an unrestricted filter and no confirm flag, the outbox manager rejects the operation.
- **Test kind**: Unit
- **Description**: Empty or all-matching filter with `confirm: false`.
- **Behavior**: `IOutboxManager.PurgeAsync` safety guard.
- **Expected outcome**: `OutboxManagementException` thrown.
- **Remarks**: `tests/LiteBus.Outbox.UnitTests`

#### `InboxManagerTests.GetMessageAsync_ShouldReturnStoredEnvelope`

- **Use case**: When an operator requests one message by id, the stored envelope is returned.
- **Test kind**: Unit
- **Description**: Accept command then call get-by-id.
- **Behavior**: `IInboxManager.GetMessageAsync`.
- **Expected outcome**: Envelope matches stored row.
- **Remarks**: `tests/LiteBus.Inbox.UnitTests`

#### `InboxStoreContractTests.PurgeAsync_ShouldDeleteMatchingRows`

- **Use case**: When purge runs against matching rows at the store layer, selected envelopes are deleted.
- **Test kind**: Contract
- **Description**: Store implementing purge role with narrowed filter.
- **Behavior**: Purge role on inbox store adapter.
- **Expected outcome**: Matching rows removed; others retained.
- **Remarks**: Shared store contract suite

#### `InboxStoreContractTests.QueryAsync_ShouldFilterAndPageByCreatedAt`

- **Use case**: When an operator queries with created-at bounds and paging, the store returns a filtered page.
- **Test kind**: Contract
- **Description**: Multiple rows with varied timestamps.
- **Behavior**: Query role with filter and page request.
- **Expected outcome**: Page contains only matching subset; cursor when more rows exist.
- **Remarks**: Shared store contract suite

#### `InboxStoreContractTests.GetStatusCountsAsync_ShouldGroupByStatus`

- **Use case**: When status counts are requested, the store groups rows by lifecycle status.
- **Test kind**: Contract
- **Description**: Rows in multiple inbox statuses.
- **Behavior**: Diagnostics role `GetStatusCountsAsync`.
- **Expected outcome**: Count map keyed by `InboxStatus`.
- **Remarks**: Shared store contract suite

#### `InMemoryInboxGetAllFilterTests.GetAll_WithStatusAndContractName_ShouldFilterResults`

- **Use case**: When in-memory store queries filter by status and contract name, only matching rows are returned.
- **Test kind**: Unit
- **Description**: In-memory adapter with heterogeneous rows.
- **Behavior**: Filter predicate on status and contract.
- **Expected outcome**: Subset matches both predicates.
- **Remarks**: In-memory storage tests

#### `InboxCleanupBackgroundServiceTests.ExecuteAsync_ShouldDeleteCompletedRowsOlderThanRetention`

- **Use case**: When scheduled inbox cleanup runs, completed rows past retention are purged.
- **Test kind**: Unit
- **Description**: Hosted service with retention options and aged completed rows.
- **Behavior**: `EnableInboxCleanup` background loop execution.
- **Expected outcome**: Old completed rows deleted; recent rows retained.
- **Remarks**: `tests/LiteBus.Inbox.UnitTests`

#### `PostgreSqlInboxHostingIntegrationTests.CleanupBackgroundService_ShouldPurgeCompletedRowsPastRetention`

- **Use case**: When PostgreSQL-hosted retention cleanup runs, completed rows older than policy are removed from the database.
- **Test kind**: Integration
- **Description**: Real PostgreSQL store with cleanup host service enabled.
- **Behavior**: Background retention pass against live schema.
- **Expected outcome**: Eligible rows purged per retention cutoff.
- **Remarks**: PostgreSQL hosting integration tests

#### `InboxProcessorControlTests.PauseAsync_should_block_processing_until_resume`

- **Use case**: When the processor is paused, no new dispatches run until resume.
- **Test kind**: Unit
- **Description**: Processor with pending rows and control API.
- **Behavior**: `PauseAsync` then attempt processing pass.
- **Expected outcome**: Processing blocked until `ResumeAsync`.
- **Remarks**: `tests/LiteBus.Inbox.UnitTests`; see also drain test

#### `InboxProcessorControlTests.DrainAsync_should_process_pending_messages_and_complete`

- **Use case**: When drain is requested, pending messages complete and the processor stops accepting new passes.
- **Test kind**: Unit
- **Description**: Pending inbox rows with drain timeout.
- **Behavior**: `DrainAsync` on processor control.
- **Expected outcome**: In-flight and pending work completes; processor enters draining/stopped state.
- **Remarks**: `tests/LiteBus.Inbox.UnitTests`

#### `PostgreSqlSchemaHostingTests.InboxSchemaInitializer_WhenEnabled_ShouldCreateSchemaOnStartup`

- **Use case**: When schema initialization is enabled on startup, `GetSchemaInfoAsync` reflects a present schema.
- **Test kind**: Integration
- **Description**: PostgreSQL host with schema initializer startup task.
- **Behavior**: Schema hosting initializer on first run.
- **Expected outcome**: Schema created; schema info reports expected version.
- **Remarks**: PostgreSQL schema hosting tests

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| ASP.NET management HTTP routes | Yes | Manager logic tested; `AddLiteBusManagementEndpoints` routes not in durable tests | Integration | Medium |
| Built-in `IHealthCheck` adapter | No | `IDiagnosticCheck` only | — | — |
| Cross-region replication management | No | N/A | — | — |

### Out-of-scope use cases

- Built-in RBAC beyond ASP.NET policies you configure
- Guaranteed instant process exit without host stop
- Cross-region replication operations
