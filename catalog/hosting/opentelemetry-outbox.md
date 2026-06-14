# Outbox OpenTelemetry registration

## Header

- **ID**: `hosting.opentelemetry-outbox`
- **Name**: Outbox OpenTelemetry registration
- **Maturity**: GA
- **Summary**: Registers outbox activity source and meter names on OpenTelemetry builder pipelines.

## What it does

`LiteBus.Outbox.Extensions.OpenTelemetry` exposes registration helpers:

- `AddLiteBusOutboxInstrumentation()` for tracing
- `AddLiteBusOutboxMetrics()` for metrics

These methods subscribe to public constants from `LiteBusOutboxTelemetry`.

## Public surface

### Registration

- `TracerProviderBuilder AddLiteBusOutboxInstrumentation(this TracerProviderBuilder builder)`
- `MeterProviderBuilder AddLiteBusOutboxMetrics(this MeterProviderBuilder builder)`

### Consumer contracts

- `LiteBusOutboxTelemetry.ActivitySourceName`
- `LiteBusOutboxTelemetry.MeterName`

## Packages

- `LiteBus.Outbox.Extensions.OpenTelemetry`

## Requires

- OpenTelemetry SDK builder pipeline in the application host

## Invariants

- Extension methods validate null builders.
- Meter and activity source names are stable contract values.

## Non-goals

- Exporter registration and configuration.

## Observability

Registers outbox source/meter only. Instrument emission happens in outbox runtime package.

## Test coverage

### Covered use cases

#### `LiteBusOutboxOpenTelemetryIntegrationTests.TelemetryConstants_ShouldExposeStableConsumerContractNames`

- **Use case**: stable outbox telemetry constant names
- **Test kind**: Integration
- **Description**: checks public outbox telemetry constants
- **Behavior**: reads `ActivitySourceName` and `MeterName`
- **Expected outcome**: values match expected constants
- **Remarks**: `tests/LiteBus.Extensions.IntegrationTests/OpenTelemetry/LiteBusOutboxOpenTelemetryIntegrationTests.cs`

#### `LiteBusOutboxOpenTelemetryIntegrationTests.AddLiteBusOutboxInstrumentation_ShouldSubscribePublicActivitySourceName`

- **Use case**: tracing registration scope for outbox source
- **Test kind**: Integration
- **Description**: builds tracer provider with outbox instrumentation
- **Behavior**: starts activity from outbox and unrelated source
- **Expected outcome**: outbox activity is captured, unrelated is ignored
- **Remarks**: `tests/LiteBus.Extensions.IntegrationTests/OpenTelemetry/LiteBusOutboxOpenTelemetryIntegrationTests.cs`

#### `LiteBusOutboxOpenTelemetryIntegrationTests.AddLiteBusOutboxMetrics_ShouldSubscribePublicMeterName`

- **Use case**: outbox meter registration scope
- **Test kind**: Integration
- **Description**: builds meter provider with outbox metrics extension
- **Behavior**: emits one counter from outbox meter
- **Expected outcome**: listener observes outbox meter
- **Remarks**: `tests/LiteBus.Extensions.IntegrationTests/OpenTelemetry/LiteBusOutboxOpenTelemetryIntegrationTests.cs`

### Untested use cases

| Gap | Priority | Notes |
| --- | --- | --- |
| End-to-end exporter payload format for outbox telemetry | Low | Export pipeline is app-owned. |

### Out-of-scope use cases

- Managed dashboard packaging.

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Architecture](../../Architecture.md)
# Outbox OpenTelemetry registration

## Header

- **ID**: `hosting.opentelemetry-outbox`
- **Name**: Outbox OpenTelemetry registration
- **Maturity**: GA
- **Summary**: Registers LiteBus outbox trace sources and metrics meters with OpenTelemetry .NET SDK builders.

## What it does

Opt-in extensions add outbox instrumentation to OpenTelemetry providers:

- Tracer: `AddLiteBusOutboxInstrumentation()` adds `LiteBusOutboxTelemetry.ActivitySourceName`
- Metrics: `AddLiteBusOutboxMetrics()` adds `LiteBusOutboxTelemetry.MeterName`

Outbox processor and publish paths emit counters and gauges documented in Architecture.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `LiteBusOutboxOpenTelemetryExtensions` | `AddLiteBusOutboxInstrumentation(TracerProviderBuilder)` | Subscribes `LiteBus.Outbox` activity source |
| `LiteBusOutboxOpenTelemetryExtensions` | `AddLiteBusOutboxMetrics(MeterProviderBuilder)` | Subscribes `LiteBus.Outbox` meter |
| `LiteBusOutboxTelemetry` | Constants | Public meter, activity source, and instrument name contract |

`LiteBusOutboxTelemetry` public constants:

| Constant | Value |
| --- | --- |
| `ActivitySourceName` / `MeterName` | `LiteBus.Outbox` |
| `QueueDepthInstrumentName` | `litebus.outbox.queue.depth` |
| `ProcessorStateInstrumentName` | `litebus.outbox.processor.state` |
| `QueueStatusAttributeName` | `litebus.outbox.status` |
| `ProcessorLeaseLostInstrumentName` | `litebus.outbox.processor.lease_lost` |
| `ProcessorPersistSkippedInstrumentName` | `litebus.outbox.processor.persist_skipped` |
| `ProcessorPersistRejectedInstrumentName` | `litebus.outbox.processor.persist_rejected` |
| `ProcessorLeasesAcquiredInstrumentName` | `litebus.outbox.processor.leases_acquired` |
| `ProcessorDispatchDurationInstrumentName` | `litebus.outbox.processor.dispatch_duration` (histogram, ms) |
| `ProcessorPersistFailedInstrumentName` | `litebus.outbox.processor.persist_failed` |
| `DiagnosticsUnavailableInstrumentName` | `litebus.outbox.diagnostics.unavailable` |
| `CleanupErrorInstrumentName` | `litebus.outbox.cleanup.errors` |

Runtime counters on the same meter: `litebus.outbox.processor.passes`, `published`, `failed`, `dead_lettered`, `loop_errors`.

Namespace: `LiteBus.Outbox.Extensions.OpenTelemetry`, `LiteBus.Outbox`.

## Packages

- `LiteBus.Outbox.Extensions.OpenTelemetry`

## Requires

- OpenTelemetry SDK setup in the application
- Outbox module registered via `AddLiteBus`
- `durable-core.outbox` (outbox axis)

## Invariants

- Instrument names on `LiteBusOutboxTelemetry` are stable public contract.
- Separate package from inbox OpenTelemetry; hosts install only what they run.

## Non-goals

- Does not register inbox or transport meters.
- Does not configure alerting or SLO definitions.

## Observability

### Traces

| Activity source | Typical activities |
| --- | --- |
| `LiteBus.Outbox` | Processor pass spans (`outbox.processor.pass`), publish dispatch |

Subscribe via `AddLiteBusOutboxInstrumentation()`.

### Metrics (meter `LiteBus.Outbox`)

| Instrument | Type | Tags / encoding |
| --- | --- | --- |
| `litebus.outbox.queue.depth` | Observable gauge | `litebus.outbox.status` |
| `litebus.outbox.processor.state` | Observable gauge | `0` Running, `1` Paused, `2` Draining |
| `litebus.outbox.processor.passes` | Counter | Per processor pass |
| `litebus.outbox.processor.published` | Counter | Successful publish |
| `litebus.outbox.processor.failed` | Counter | Retryable failures |
| `litebus.outbox.processor.dead_lettered` | Counter | Dead-letter transitions |
| `litebus.outbox.processor.loop_errors` | Counter | Unhandled loop exceptions |
| `litebus.outbox.processor.lease_lost` | Counter | Lease renewal failure during publish |
| `litebus.outbox.processor.persist_skipped` | Counter | Terminal persist skipped |
| `litebus.outbox.processor.persist_failed` | Counter | Terminal persist threw after successful publish |
| `litebus.outbox.diagnostics.unavailable` | Counter | Queue depth probe failed against backing store |
| `litebus.outbox.processor.persist_rejected` | Counter | Terminal persist rejected |
| `litebus.outbox.processor.leases_acquired` | Counter | Messages leased per pass |
| `litebus.outbox.processor.dispatch_duration` | Histogram (ms) | Publish dispatch duration |
| `litebus.outbox.cleanup.errors` | Counter | Retention cleanup failures |

Subscribe via `AddLiteBusOutboxMetrics()`.

### Health checks

No direct mapping. Use diagnostic probes for readiness; use queue depth and `loop_errors` for alerting.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `TelemetryConstants_ShouldExposeStableConsumerContractNames` | `LiteBus.Extensions.OpenTelemetry.IntegrationTests` |
| `AddLiteBusOutboxInstrumentation_ShouldSubscribePublicActivitySourceName` | `LiteBus.Extensions.OpenTelemetry.IntegrationTests` |
| `AddLiteBusOutboxMetrics_ShouldSubscribePublicMeterName` | `LiteBus.Extensions.OpenTelemetry.IntegrationTests` |

### Untested

- End-to-end outbox processor metric emission during publish and loop error paths.
- Trace correlation between outbox dispatch and transport publish activities.
- Registration when outbox module is absent from DI.

### Out-of-scope

- Inbox or transport meter registration.
- Alerting and SLO definition assets.
- Exporter configuration.

## Deep docs

- [Architecture](../../Architecture.md)
- [Hosted services](../../Hosted-services.md)
