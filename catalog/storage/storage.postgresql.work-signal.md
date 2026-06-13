# PostgreSQL work signal

- **ID**: `storage.postgresql.work-signal`
- **Name**: PostgreSQL work signal
- **Maturity**: GA
- **Summary**: Wakes inbox and outbox processors promptly after append using PostgreSQL `NOTIFY`, with timed poll fallback when the listener connection drops.

## What it does

On successful append, PostgreSQL stores invoke `NOTIFY` on a configured channel. `PostgreSqlWorkSignal` maintains a dedicated listener connection, subscribes with `LISTEN`, and signals the processor wait handle.

When notifications are unavailable, processors fall back to configured `PollInterval`. On listener disconnect, `PostgreSqlWorkSignal` reconnects after a short delay (documented in production runbook).

InMemory and EF Core stores use in-process signals instead; this capability is PostgreSQL-specific.

## Public surface

### Consumer contracts

| Type | Role |
| --- | --- |
| `PostgreSqlWorkSignal` | Listener lifecycle, `WaitAsync`, `PulseAsync` |
| `IInboxWorkSignal` / outbox equivalent | Processor abstraction over work signal |
| `PostgreSqlInboxStore` / `PostgreSqlOutboxStore` append paths | Trigger `NOTIFY` after successful insert |

### Invocation

| Method | Typical caller |
| --- | --- |
| `PostgreSqlWorkSignal.WaitForWorkOrDelayAsync` | Inbox/outbox processor background loops |
| Store `AddAsync` / `EnqueueAsync` | Invokes `NOTIFY` on configured channel after commit |
| `PulseAsync` | Test and manual wake paths |

### Registration

- Registered automatically when `PostgreSqlInboxStoreOptions.UseListenNotify` / outbox equivalent is enabled on PostgreSQL storage module builders.
- Listener uses a dedicated connection separate from the append pool.

### Configuration

| Option surface | Purpose |
| --- | --- |
| `UseListenNotify` | Enable NOTIFY on append and LISTEN listener |
| Notify channel name on store options | Per-axis channel (inbox vs outbox) |
| Processor `PollInterval` | Fallback when NOTIFY missed or listener disconnected |

### Extension points

- Custom PostgreSQL stores may call `PostgreSqlWorkSignal.PulseAsync` after append if reusing shared infrastructure.
- Applications cannot replace NOTIFY with external pub/sub through LiteBus APIs (non-goal).

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Storage.PostgreSql` | `PostgreSqlWorkSignal` implementation |
| `LiteBus.Inbox.Storage.PostgreSql` | Inbox channel registration |
| `LiteBus.Outbox.Storage.PostgreSql` | Outbox channel registration |

## Requires

- PostgreSQL storage adapter
- Processor enabled with poll interval as fallback
- Database user permission for `LISTEN` and `NOTIFY`

## Invariants

- NOTIFY is best-effort optimization; correctness does not depend on notification delivery.
- Listener uses a separate connection from the append pool.

## Non-goals

- Cross-database signaling
- Redis or external pub/sub replacement
- Waking processors on lease expiry only (poll still handles that)

## Observability

No dedicated work-signal meter. Processor loop state reflects wake activity indirectly.

| Meter | Instrument | Type | When observed | Tags | Storage coupling |
| --- | --- | --- | --- | --- | --- |
| `LiteBus.Inbox` | `litebus.inbox.processor.state` | Observable gauge | Each processor loop iteration | Processor state enum | NOTIFY wake reduces time until next pass; no separate wake counter |
| `LiteBus.Outbox` | `litebus.outbox.processor.state` | Observable gauge | Each processor loop iteration | Processor state enum | Same for outbox processor |

| Signal | Source | Notes |
| --- | --- | --- |
| Listener reconnect | Application logs | Emitted when LISTEN connection drops and reconnects |
| Queue depth change | `litebus.inbox.queue.depth` / `litebus.outbox.queue.depth` | Append plus NOTIFY does not increment metrics directly; depth updates on next diagnostics scrape |
| Processor pass activity | `litebus.inbox.processor.leases_acquired` / `litebus.outbox.processor.leases_acquired` | Increments when processor runs after wake or poll |

Instrument names are public constants on `LiteBusInboxTelemetry` and `LiteBusOutboxTelemetry`.

## Deep docs

- [Production runbook — work signals](../../Production-Runbook.md)
- [Architecture — Storage axis](../../Architecture.md#storage-axis)

## Test coverage

### Covered

#### `PostgreSqlInboxWorkSignalNotifyTests.WaitForWorkOrDelayAsync_when_row_inserted_should_wake_before_poll_timeout`

- **Use case**: Inbox NOTIFY wakes wait before poll timeout
- **Test kind**: Integration
- **Description**: Insert inbox row while processor wait is active
- **Behavior**: Append triggers NOTIFY; listener receives notification
- **Expected outcome**: `WaitForWorkOrDelayAsync` returns before poll interval elapses
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxWorkSignalNotifyTests.WaitForWorkOrDelayAsync_when_row_inserted_should_wake_before_poll_timeout`

- **Use case**: Outbox NOTIFY wakes wait before poll timeout
- **Test kind**: Integration
- **Description**: Insert outbox row while processor wait is active
- **Behavior**: Append triggers NOTIFY; listener receives notification
- **Expected outcome**: Wait completes before poll interval elapses
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxWorkSignalTests.WaitForWorkOrDelayAsync_after_listener_breaks_should_open_new_connection`

- **Use case**: Inbox listener reconnects after connection break
- **Test kind**: Integration
- **Description**: Force break on LISTEN connection
- **Behavior**: Subsequent wait after reconnect delay
- **Expected outcome**: New listener connection opened; wait still functional
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlOutboxWorkSignalTests.WaitForWorkOrDelayAsync_after_listener_breaks_should_open_new_connection`

- **Use case**: Outbox listener reconnects after connection break
- **Test kind**: Integration
- **Description**: Force break on outbox LISTEN connection
- **Behavior**: Subsequent wait after reconnect delay
- **Expected outcome**: New listener connection opened; wait still functional
- **Remarks**: `LiteBus.Storage.PostgreSql.IntegrationTests`

#### `PostgreSqlInboxHostingIntegrationTests.ProcessorBackgroundService_WhenPendingRowInserted_ShouldWakeViaNotifyBeforePollTimeout`

- **Use case**: Processor background service wakes via NOTIFY on insert
- **Test kind**: Integration
- **Description**: Full host with processor and PostgreSQL inbox store
- **Behavior**: Accept command while processor is waiting
- **Expected outcome**: Processor pass starts before poll timeout
- **Remarks**: End-to-end host plus work signal; `LiteBus.Storage.PostgreSql.IntegrationTests`

### Untested

- Work-signal behavior when database user lacks `LISTEN` / `NOTIFY` permission.
- Cross-database NOTIFY channels.

### Out-of-scope

- Redis or external pub/sub replacement for processor wake.
- Waking processors on lease expiry only (poll handles that path).
- EF Core or InMemory NOTIFY (PostgreSQL adapter only).
