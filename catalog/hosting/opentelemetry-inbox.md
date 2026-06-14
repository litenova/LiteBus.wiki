# Inbox OpenTelemetry registration

## Header

- **ID**: `hosting.opentelemetry-inbox`
- **Name**: Inbox OpenTelemetry registration
- **Maturity**: GA
- **Summary**: Registers inbox activity source and meter names on OpenTelemetry builder pipelines.

## What it does

`LiteBus.Inbox.Extensions.OpenTelemetry` provides registration helpers:

- `AddLiteBusInboxInstrumentation()` for tracing
- `AddLiteBusInboxMetrics()` for metrics

These methods subscribe to public constants from `LiteBusInboxTelemetry`.

## Public surface

### Registration

- `TracerProviderBuilder AddLiteBusInboxInstrumentation(this TracerProviderBuilder builder)`
- `MeterProviderBuilder AddLiteBusInboxMetrics(this MeterProviderBuilder builder)`

### Consumer contracts

- `LiteBusInboxTelemetry.ActivitySourceName`
- `LiteBusInboxTelemetry.MeterName`

## Packages

- `LiteBus.Inbox.Extensions.OpenTelemetry`

## Requires

- OpenTelemetry SDK builder pipeline in the application host

## Invariants

- Extension methods validate null builders.
- Metric and activity source names are stable consumer contracts.

## Non-goals

- Exporter configuration.
- Dashboard assets.

## Observability

Registers inbox source/meter only. Actual instrument emission comes from inbox runtime components.

## Test coverage

### Covered use cases

#### `LiteBusInboxOpenTelemetryIntegrationTests.TelemetryConstants_ShouldExposeStableConsumerContractNames`

- **Use case**: stable telemetry contract names
- **Test kind**: Integration
- **Description**: validates public constants on inbox telemetry type
- **Behavior**: reads constant values
- **Expected outcome**: source and meter names match expected stable values
- **Remarks**: `tests/LiteBus.Extensions.IntegrationTests/OpenTelemetry/LiteBusInboxOpenTelemetryIntegrationTests.cs`

#### `LiteBusInboxOpenTelemetryIntegrationTests.AddLiteBusInboxInstrumentation_ShouldSubscribePublicActivitySourceName`

- **Use case**: tracing registration scope
- **Test kind**: Integration
- **Description**: builds tracer provider with inbox instrumentation extension
- **Behavior**: starts activity from inbox source and unrelated source
- **Expected outcome**: inbox activity is captured, unrelated source activity is not
- **Remarks**: `tests/LiteBus.Extensions.IntegrationTests/OpenTelemetry/LiteBusInboxOpenTelemetryIntegrationTests.cs`

#### `LiteBusInboxOpenTelemetryIntegrationTests.AddLiteBusInboxMetrics_ShouldSubscribePublicMeterName`

- **Use case**: metrics registration scope
- **Test kind**: Integration
- **Description**: builds meter provider with inbox metrics extension and meter listener
- **Behavior**: records inbox metric from inbox meter
- **Expected outcome**: listener observes inbox meter name
- **Remarks**: `tests/LiteBus.Extensions.IntegrationTests/OpenTelemetry/LiteBusInboxOpenTelemetryIntegrationTests.cs`

### Untested use cases

| Gap | Priority | Notes |
| --- | --- | --- |
| End-to-end exporter payload shape for inbox metrics and traces | Low | Exporters are application-owned and not tested in-repo. |

### Out-of-scope use cases

- OTLP endpoint lifecycle and retention policy.

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Architecture](../../Architecture.md)
# Inbox OpenTelemetry registration

## Header

- **ID**: `hosting.opentelemetry-inbox`
- **Name**: Inbox OpenTelemetry registration
- **Maturity**: GA
- **Summary**: Registers LiteBus inbox trace sources and metrics meters with OpenTelemetry .NET SDK builders.

## What it does

Applications opt in by calling extension methods on OpenTelemetry builder types after installing the inbox OpenTelemetry package. This wires:

- Tracer: `AddLiteBusInboxInstrumentation()` adds activity source `LiteBusInboxTelemetry.ActivitySourceName`
- Metrics: `AddLiteBusInboxMetrics()` adds meter `LiteBusInboxTelemetry.MeterName`

Instrument names (stable public constants) include queue depth gauges, processor state, and processor pass counters documented in Architecture.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `LiteBusInboxOpenTelemetryExtensions` | `AddLiteBusInboxInstrumentation(TracerProviderBuilder)` | Subscribes `LiteBus.Inbox` activity source |
| `LiteBusInboxOpenTelemetryExtensions` | `AddLiteBusInboxMetrics(MeterProviderBuilder)` | Subscribes `LiteBus.Inbox` meter |
| `LiteBusInboxTelemetry` | Constants | Public meter, activity source, and instrument name contract |

`LiteBusInboxTelemetry` public constants:

| Constant | Value |
| --- | --- |
| `ActivitySourceName` / `MeterName` | `LiteBus.Inbox` |
| `QueueDepthInstrumentName` | `litebus.inbox.queue.depth` |
| `ProcessorStateInstrumentName` | `litebus.inbox.processor.state` |
| `QueueStatusAttributeName` | `litebus.inbox.status` |
| `ProcessorLeaseLostInstrumentName` | `litebus.inbox.processor.lease_lost` |
| `ProcessorPersistSkippedInstrumentName` | `litebus.inbox.processor.persist_skipped` |
| `ProcessorPersistRejectedInstrumentName` | `litebus.inbox.processor.persist_rejected` |
| `ProcessorLeasesAcquiredInstrumentName` | `litebus.inbox.processor.leases_acquired` |
| `ProcessorDispatchDurationInstrumentName` | `litebus.inbox.processor.dispatch_duration` (histogram, ms) |
| `ProcessorPersistFailedInstrumentName` | `litebus.inbox.processor.persist_failed` |
| `DiagnosticsUnavailableInstrumentName` | `litebus.inbox.diagnostics.unavailable` |
| `CleanupErrorInstrumentName` | `litebus.inbox.cleanup.errors` |

Runtime counters on the same meter (not duplicated as constants on `LiteBusInboxTelemetry`): `litebus.inbox.processor.passes`, `succeeded`, `failed`, `dead_lettered`, `loop_errors`.

Namespace: `LiteBus.Inbox.Extensions.OpenTelemetry`, `LiteBus.Inbox`.

## Packages

- `LiteBus.Inbox.Extensions.OpenTelemetry`
- Core telemetry types ship in inbox implementation packages referenced transitively

## Requires

- `hosting.add-lite-bus-microsoft-di` with inbox module (metrics sources must be registered in DI)
- Application-owned OpenTelemetry SDK setup (`AddOpenTelemetry`, OTLP exporter, and similar)
- `durable-core.inbox` (inbox axis) for meaningful signal

## Invariants

- Telemetry meter and activity source names are public contract; renames are breaking changes.
- Registration is explicit per axis; v6 removed aggregate OpenTelemetry meta-package auto-registration.
- Export sinks (Prometheus, Azure Monitor, Datadog) remain application-owned.

## Non-goals

- Does not configure exporters, sampling, or resource attributes.
- Does not register outbox or transport instruments (separate capabilities).
- Does not create dashboards or alert rules.

## Observability

### Traces

| Activity source | Typical activities |
| --- | --- |
| `LiteBus.Inbox` | Processor pass spans (`inbox.processor.pass`), handler dispatch |

Subscribe via `AddLiteBusInboxInstrumentation()`.

### Metrics (meter `LiteBus.Inbox`)

| Instrument | Type | Tags / encoding |
| --- | --- | --- |
| `litebus.inbox.queue.depth` | Observable gauge | `litebus.inbox.status` |
| `litebus.inbox.processor.state` | Observable gauge | `0` Running, `1` Paused, `2` Draining |
| `litebus.inbox.processor.passes` | Counter | Per processor pass |
| `litebus.inbox.processor.succeeded` | Counter | Successful dispatch |
| `litebus.inbox.processor.failed` | Counter | Retryable failures |
| `litebus.inbox.processor.dead_lettered` | Counter | Dead-letter transitions |
| `litebus.inbox.processor.loop_errors` | Counter | Unhandled loop exceptions |
| `litebus.inbox.processor.lease_lost` | Counter | Lease renewal failure during dispatch |
| `litebus.inbox.processor.persist_skipped` | Counter | Terminal persist skipped (lease lost) |
| `litebus.inbox.processor.persist_failed` | Counter | Terminal persist threw after successful dispatch |
| `litebus.inbox.diagnostics.unavailable` | Counter | Queue depth probe failed against backing store |
| `litebus.inbox.processor.persist_rejected` | Counter | Terminal persist rejected |
| `litebus.inbox.processor.leases_acquired` | Counter | Envelopes leased per pass |
| `litebus.inbox.processor.dispatch_duration` | Histogram (ms) | Handler dispatch duration |
| `litebus.inbox.cleanup.errors` | Counter | Retention cleanup failures |

Subscribe via `AddLiteBusInboxMetrics()`.

### Health checks

No direct mapping. Use diagnostic probes for readiness; use queue depth and `loop_errors` for alerting.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `TelemetryConstants_ShouldExposeStableConsumerContractNames` | `LiteBus.Extensions.OpenTelemetry.IntegrationTests` |
| `AddLiteBusInboxInstrumentation_ShouldSubscribePublicActivitySourceName` | `LiteBus.Extensions.OpenTelemetry.IntegrationTests` |
| `AddLiteBusInboxMetrics_ShouldSubscribePublicMeterName` | `LiteBus.Extensions.OpenTelemetry.IntegrationTests` |

### Untested

- End-to-end processor metric emission (`litebus.inbox.queue.depth`, processor pass counters) through a registered meter provider during a real processor pass.
- Trace activities from inbox processor and handler spans in an integrated host.
- Registration when inbox module is absent from DI.

### Out-of-scope

- OTLP exporter, sampling, and resource attribute configuration.
- Outbox or transport instrument registration (separate capabilities).
- Pre-built dashboards or alert rule assets.

## Deep docs

- [Architecture](../../Architecture.md)
- [v6 feature index](../../v6-Feature-Index.md)
