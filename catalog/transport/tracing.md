# transport.tracing

- **ID**: `transport.tracing`
- **Name**: Publish and consume tracing
- **Maturity**: GA
- **Summary**: OpenTelemetry activities for transport publish and receive operations with stable activity names.

## What it does

`TransportTracing` exposes an `ActivitySource` named `LiteBus.Transport` and helpers to start producer and consumer spans. Activity names are stable public constants: `transport.publish` and `transport.consume`. Broker adapters call these helpers around native SDK publish and receive operations. Applications register the activity source with their OpenTelemetry tracer provider alongside inbox and outbox processor spans.

## Public surface

| API | Role |
| --- | --- |
| `TransportTracing.ActivitySource` | `ActivitySource` for transport spans |
| `TransportTracing.StartPublishActivity(destination, route, messageId)` | Producer span around publish |
| `TransportTracing.StartConsumeActivity(TransportMessage)` | Consumer span around receive |
| `LiteBusTransportTelemetry.ActivitySourceName` | `LiteBus.Transport` |
| `LiteBusTransportTelemetry.PublishActivityName` | `transport.publish` |
| `LiteBusTransportTelemetry.ConsumeActivityName` | `transport.consume` |

## Packages

- `LiteBus.Transport`

## Requires

- `transport.publish-consume-contracts`
- Application tracer provider registration (hosting axis)

## Invariants

- Activity and source names are public contract; renames are breaking changes.
- Spans are no-ops when no listener is registered (`StartActivity` returns null).

## Non-goals

- Automatic W3C trace context injection into all broker property bags (trace context header mapping is separate via envelope headers).
- Per-broker activity source names (all adapters share `LiteBus.Transport`).

## Observability

### Activity source

| Constant | Value |
| --- | --- |
| `ActivitySourceName` | `LiteBus.Transport` |

Register with `TracerProviderBuilder.AddSource("LiteBus.Transport")` in application OpenTelemetry setup.

### Publish span (`transport.publish`)

| Property | Value |
| --- | --- |
| Kind | `ActivityKind.Producer` |
| Started by | `TransportTracing.StartPublishActivity` |
| Typical callers | Broker publishers (`AmqpPublisher`, `KafkaPublisher`, `SqsPublisher`, and similar) |

Tags set when values are non-empty:

| Tag | Source |
| --- | --- |
| `messaging.destination.name` | `destination` parameter |
| `messaging.kafka.message_key` | `route` parameter (cross-broker key name for consistency) |
| `messaging.message.id` | `messageId` parameter |

### Consume span (`transport.consume`)

| Property | Value |
| --- | --- |
| Kind | `ActivityKind.Consumer` |
| Started by | `TransportTracing.StartConsumeActivity` |
| Typical callers | Broker consumers on each delivery |

Tags set when values are non-empty:

| Tag | Source |
| --- | --- |
| `messaging.destination.name` | `TransportMessage.Destination` |
| `messaging.kafka.message_key` | `TransportMessage.Route` |
| `messaging.message.id` | `TransportMessage.MessageId` |
| `messaging.correlation_id` | `TransportMessage.CorrelationId` |
| `messaging.operation` | Always `receive` |

### Circuit breaker activity events

When a publish span is active, `TransportCircuitBreakerTelemetry` may add events `litebus.transport.circuit_breaker.failure_recorded` and `litebus.transport.circuit_breaker.opened` (see `transport.circuit-breaker`).

## Test coverage

### Covered

No dedicated tests in `LiteBus.Transport*` or `LiteBus.DurableTransport.IntegrationTests` assert span names, tags, or activity source registration.

### Untested

- `transport.publish` span creation and tag values on a live broker publish.
- `transport.consume` span creation and tag values on receive.
- `TracerProviderBuilder.AddSource(LiteBus.Transport)` subscription.
- Circuit breaker activity events attached to an active publish span.

### Out-of-scope

- Automatic W3C trace context injection into all broker property bags.
- Per-broker activity source names.
- Pre-built trace dashboards.

## Deep docs

- [Architecture.md](../../Architecture.md) (Dispatch tracing)
- [hosting.opentelemetry-transport](../hosting/opentelemetry-transport.md)
