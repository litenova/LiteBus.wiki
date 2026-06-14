# transport.tracing

- **ID**: `transport.tracing`
- **Name**: Publish and consume tracing
- **Maturity**: GA
- **Summary**: Stable `ActivitySource` and span names for broker-neutral transport publish and consume operations.

## What it does

`TransportTracing` starts producer and consumer activities around broker adapter operations. All adapters use one activity source, `LiteBus.Transport`, with span names `transport.publish` and `transport.consume`.

Spans include destination, route, message id, and correlation metadata when available.

## Public surface

| API | Role |
| --- | --- |
| `TransportTracing.ActivitySource` | Shared `ActivitySource` instance |
| `TransportTracing.StartPublishActivity(destination, route, messageId)` | Starts producer activity |
| `TransportTracing.StartConsumeActivity(TransportMessage)` | Starts consumer activity |
| `LiteBusTransportTelemetry.ActivitySourceName` | Source constant `LiteBus.Transport` |
| `LiteBusTransportTelemetry.PublishActivityName` | Span constant `transport.publish` |
| `LiteBusTransportTelemetry.ConsumeActivityName` | Span constant `transport.consume` |

## Packages

- `LiteBus.Transport`

## Requires

- `transport.publish-consume-contracts`
- Host tracer provider registration for `LiteBus.Transport`

## Invariants

- Source name and span names are public observability contract.
- Span creation is no-op if no listener is subscribed.
- All broker adapters use the shared source, not broker-specific sources.

## Non-goals

- Automatic trace context injection into all broker-native headers.
- Broker-specific activity sources.
- Packaged trace dashboard artifacts.

## Observability

### Activity source and names

| Constant | Value |
| --- | --- |
| `ActivitySourceName` | `LiteBus.Transport` |
| `PublishActivityName` | `transport.publish` |
| `ConsumeActivityName` | `transport.consume` |

### Publish tags (`transport.publish`)

| Tag | Value source |
| --- | --- |
| `messaging.destination.name` | `destination` argument |
| `messaging.kafka.message_key` | `route` argument |
| `messaging.message.id` | `messageId` argument |

### Consume tags (`transport.consume`)

| Tag | Value source |
| --- | --- |
| `messaging.destination.name` | `TransportMessage.Destination` |
| `messaging.kafka.message_key` | `TransportMessage.Route` |
| `messaging.message.id` | `TransportMessage.MessageId` |
| `messaging.correlation_id` | `TransportMessage.CorrelationId` |
| `messaging.operation` | literal `receive` |

### Related circuit-breaker events

When a transport activity is active, breaker transitions may add activity events:

- `litebus.transport.circuit_breaker.failure_recorded`
- `litebus.transport.circuit_breaker.opened`

## Test coverage

### Covered

No direct tests in `LiteBus.Transport.UnitTests` or `LiteBus.Transport.IntegrationTests` assert trace source, span names, or span tags.

### Untested

- Span and tag assertions for publish path per broker.
- Span and tag assertions for consume path per broker.
- Activity event assertions for breaker transition events.

### Out-of-scope

- Turnkey trace backend setup.
- Automatic trace context propagation policy beyond mapped headers.

## Deep docs

- [Architecture.md](../../Architecture.md)
- [canonical-headers.md](canonical-headers.md)
- [circuit-breaker.md](circuit-breaker.md)
