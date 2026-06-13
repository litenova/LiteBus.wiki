# Trace metadata and propagation helpers

## Header

- **ID**: `runtime.trace-metadata`
- **Name**: Trace metadata and propagation helpers
- **Maturity**: GA
- **Summary**: Value objects and helpers for correlation, causation, W3C trace context, and processor-to-mediator propagation.

## What it does

Durable messaging accepts trace metadata through `MessageTrace` discriminated variants (`None`, `Correlated`, `Workflow`, `Distributed`) on accept/enqueue metadata. `DurableEnvelopeMetadataMapper` maps these to sparse store columns (`correlation_id`, `causation_id`, `trace_context`). When inbox or outbox processors dispatch into semantic mediators, `MessageProcessorDiagnostics.ApplyTraceMetadata` copies non-empty stored fields into mediation settings items keyed by `MessageTraceContextKeys`.

`TryGetParentActivityContext` parses persisted W3C trace context strings into `ActivityContext` so processor spans can link to upstream distributed traces. This axis supplies the data model and copy helpers; OpenTelemetry export registration lives in hosting and feature extension packages.

## Public surface

### Consumer contracts

Value objects on accept/enqueue metadata (durable-core axis):

- **`MessageTrace.None`**, **`MessageTrace.Correlated`**, **`MessageTrace.Workflow`**, **`MessageTrace.Distributed`**: Discriminated trace metadata variants.

### Invocation

- **`MessageTraceContextKeys`**: Stable item keys for correlation, causation, tenant, and trace context on mediation settings.
- **`MessageProcessorDiagnostics.ApplyTraceMetadata`**: Copy stored trace columns into mediation settings items.
- **`MessageProcessorDiagnostics.TryGetParentActivityContext`**: Parse W3C `traceparent` from persisted trace context string.
- **`MessageProcessorDiagnostics.FormatError`**, **`ValidateRetryOptions`**: Processor diagnostics helpers (durable-core).

### Extension points

Applications supply trace values on `InboxAcceptMetadata` / `OutboxEnqueueMetadata`; processors copy into mediator settings for handler visibility.

## Packages

- `LiteBus.Messaging.Abstractions`
- `LiteBus.Messaging` (`DurableEnvelopeMetadataMapper`, `MessageProcessorDiagnostics`)

## Requires

- [runtime.message-mediator](message-mediator.md) (downstream consumers of trace items)

## Invariants

- Absent trace metadata maps to `MessageTrace.None`, not nullable sentinel fields on shared records.
- `trace_context` column wiring is end-to-end when present in schema (Architecture storage invariant).
- Only non-whitespace stored values copy into mediation settings items.
- W3C parse failures return false from `TryGetParentActivityContext` without throwing.

## Non-goals

- Does not register OpenTelemetry exporters or define stable processor metric names (hosting and durable-core axes).
- Does not automatically start Activities in the core mediator; adapters and processors opt in.
- Does not generate correlation IDs unless the caller supplies them in metadata.

## Observability

No dedicated meters or activities in this axis.

**Alternatives**

- Call `TryGetParentActivityContext` from processor or hosting code before starting Activities to link parent distributed traces.
- Copy correlation into mediation settings via `ApplyTraceMetadata` for handler logging.
- OpenTelemetry registration: hosting axis and `*.Extensions.OpenTelemetry` packages.

## Deep docs

- [Architecture](../../Architecture.md) (`trace_context` invariant, dispatch tracing)
- [Reliable messaging semantics](../../Reliable-Messaging-Semantics.md) (metadata concerns)

## Test coverage

### Covered

#### `DurableMessagingValueObjectTests.MessageTrace_None_ShouldExposeSingletonInstance`

- **Use case**: Absent trace metadata uses singleton `MessageTrace.None`.
- **Test kind**: Unit
- **Description**: Access `MessageTrace.None`.
- **Behavior**: Singleton variant identity.
- **Expected outcome**: Stable none instance.
- **Remarks**: `LiteBus.Messaging.Abstractions.UnitTests`

#### `DurableMessagingValueObjectTests.MessageTrace_Correlated_ShouldCarryCorrelationId`

- **Use case**: Correlated trace variant carries correlation id.
- **Test kind**: Unit
- **Description**: Construct `MessageTrace.Correlated`.
- **Behavior**: Property access.
- **Expected outcome**: Correlation id matches input.
- **Remarks**: `LiteBus.Messaging.Abstractions.UnitTests`

#### `DurableMessagingValueObjectTests.MessageTrace_Workflow_ShouldCarryCorrelationAndCausationIds`

- **Use case**: Workflow trace variant carries correlation and causation ids.
- **Test kind**: Unit
- **Description**: Construct `MessageTrace.Workflow`.
- **Behavior**: Property access.
- **Expected outcome**: Both ids preserved.
- **Remarks**: `LiteBus.Messaging.Abstractions.UnitTests`

#### `DurableMessagingValueObjectTests.MessageTrace_Distributed_ShouldCarryFullTracePayload`

- **Use case**: Distributed trace variant carries W3C trace context payload.
- **Test kind**: Unit
- **Description**: Construct `MessageTrace.Distributed` with traceparent.
- **Behavior**: Property access.
- **Expected outcome**: Full distributed fields preserved.
- **Remarks**: `LiteBus.Messaging.Abstractions.UnitTests`

#### `DurableMessagingValueObjectTests.DurableMessagingVariants_ShouldSupportPatternMatching`

- **Use case**: Trace and related durable value objects support exhaustive pattern matching.
- **Test kind**: Unit
- **Description**: Switch on variant types including `MessageTrace`.
- **Behavior**: Discriminated union ergonomics.
- **Expected outcome**: All variants reachable in match.
- **Remarks**: `LiteBus.Messaging.Abstractions.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| `MessageProcessorDiagnostics.ApplyTraceMetadata` copies into mediation settings | Yes | Test lives in `LiteBus.Inbox.UnitTests` outside runtime projects | Unit | Medium |
| `TryGetParentActivityContext` W3C parse success/failure | Yes | `MessageProcessorDiagnosticsTraceContextTests` in inbox project | Unit | Medium |
| `DurableEnvelopeMetadataMapper` column mapping | Yes | No test in runtime projects | Unit | Medium |

### Out-of-scope use cases

- `MessageProcessorDiagnosticsTraceContextTests` (`LiteBus.Inbox.UnitTests`).
- OpenTelemetry activity export (hosting and durable-core axes).
- `MessageIdentity`, `Idempotency`, `MessageVisibility`, `TenantScope` value objects (durable-core metadata; tested in same abstractions test file but cataloged under durable accept/enqueue).
