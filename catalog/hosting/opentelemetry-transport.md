# Transport OpenTelemetry registration

## Header

- **ID**: `hosting.opentelemetry-transport`
- **Name**: Transport OpenTelemetry registration
- **Maturity**: GA
- **Summary**: Registers transport meter names on OpenTelemetry metric pipelines.

## What it does

`LiteBus.Transport.Extensions.OpenTelemetry` provides `AddLiteBusTransportMetrics()` to register the transport meter (`LiteBusTransportTelemetry.MeterName`) on `MeterProviderBuilder`.

This capability handles registration only. It does not create exporters or dashboards.

## Public surface

### Registration

- `MeterProviderBuilder AddLiteBusTransportMetrics(this MeterProviderBuilder builder)`

### Consumer contracts

- `LiteBusTransportTelemetry.MeterName`

## Packages

- `LiteBus.Transport.Extensions.OpenTelemetry`

## Requires

- OpenTelemetry metric provider setup in host
- Transport package that emits the registered metrics

## Invariants

- Registration helper validates null builder.
- Registers exactly one meter name from transport telemetry constants.

## Non-goals

- Trace source registration for transport in this package.
- Exporter setup.

## Observability

Registers transport meter so host exporters can capture transport metrics such as circuit-breaker state gauges.

## Test coverage

### Covered use cases

No dedicated transport OpenTelemetry integration test currently exists in `LiteBus.Extensions.IntegrationTests`.

### Untested use cases

| Gap | Priority | Notes |
| --- | --- | --- |
| Builder extension subscribes expected transport meter name | High | Add an integration test mirroring inbox/outbox OpenTelemetry tests. |
| End-to-end transport metric export shape | Medium | Application-owned exporter path is not tested in-repo. |

### Out-of-scope use cases

- Export endpoint credential and retry configuration.

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Architecture](../../Architecture.md)
# Transport OpenTelemetry registration

## Header

- **ID**: `hosting.opentelemetry-transport`
- **Name**: Transport OpenTelemetry registration
- **Maturity**: GA
- **Summary**: Registers LiteBus transport circuit breaker and shared transport metrics with OpenTelemetry meter providers.

## What it does

Transport adapters record circuit breaker state on the shared `LiteBus.Transport` meter. Applications register the meter with:

- `MeterProviderBuilder.AddLiteBusTransportMetrics()` from `LiteBus.Transport.Extensions.OpenTelemetry`
- `MeterProviderBuilder.AddLiteBusAmqpMetrics()` from `LiteBus.Transport.Amqp.Extensions.OpenTelemetry` (backward-compatible alias registering the same shared meter)

Circuit breaker gauges use dimension `litebus.transport.broker` (`amqp`, `kafka`, `sqs`, `azure_service_bus`, `inmemory`). v6 moved AMQP breaker instruments from broker-specific meter names to the shared transport meter.

Transport publish and consume paths also emit activities (`transport.publish`, `transport.consume`) when trace sources are registered through application OpenTelemetry setup referencing `LiteBus.Transport` activity sources.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `LiteBusTransportOpenTelemetryExtensions` | `AddLiteBusTransportMetrics(MeterProviderBuilder)` | Subscribes `LiteBus.Transport` meter |
| `LiteBusTransportAmqpOpenTelemetryExtensions` | `AddLiteBusAmqpMetrics(MeterProviderBuilder)` | Alias; same meter as transport extension |
| `LiteBusTransportTelemetry` | Constants | Meter, activity source, instrument names |

`LiteBusTransportTelemetry` public constants:

| Constant | Value |
| --- | --- |
| `ActivitySourceName` | `LiteBus.Transport` |
| `MeterName` | `LiteBus.Transport` |
| `PublishActivityName` | `transport.publish` |
| `ConsumeActivityName` | `transport.consume` |
| `CircuitBreakerOpenInstrumentName` | `litebus.transport.circuit_breaker.open` |
| `CircuitBreakerFailureCountInstrumentName` | `litebus.transport.circuit_breaker.failure_count` |
| `BrokerTagName` | `litebus.transport.broker` |

Obsolete AMQP-only meter names (`litebus.amqp.circuit_breaker.*`) removed in v6; use shared transport instruments with broker tag `amqp`.

Namespace: `LiteBus.Transport.Extensions.OpenTelemetry`, `LiteBus.Transport.Amqp.Extensions.OpenTelemetry`.

## Packages

- `LiteBus.Transport.Extensions.OpenTelemetry`
- `LiteBus.Transport.Amqp.Extensions.OpenTelemetry` (AMQP alias)

## Requires

- Transport module registered (dispatch or ingress)
- Application OpenTelemetry meter provider
- `transport.*` capabilities for meaningful broker signal

## Invariants

- Breaking change in v6: prefer `litebus.transport.circuit_breaker.*` with broker tag over removed `litebus.amqp.circuit_breaker.*` on a separate meter.
- Broker-specific extension packages register the shared transport meter, not unused SDK references alone.

## Non-goals

- Does not register inbox or outbox meters.
- Does not replace broker-native monitoring (RabbitMQ management, CloudWatch, and similar).
- Reserved per-broker meter identities documented in Architecture are placeholders for future adapter-specific instruments.

## Observability

### Traces

| Activity source | Activity names |
| --- | --- |
| `LiteBus.Transport` | `transport.publish`, `transport.consume` |

Applications must add the activity source to `TracerProviderBuilder` (no dedicated `AddLiteBusTransportInstrumentation` in v6; subscribe `LiteBusTransportTelemetry.ActivitySourceName` manually or via custom OTel setup).

### Metrics (meter `LiteBus.Transport`)

| Instrument | Type | Tags |
| --- | --- | --- |
| `litebus.transport.circuit_breaker.open` | Observable gauge | `litebus.transport.broker` (`amqp`, `kafka`, `sqs`, `azure_service_bus`, `inmemory`) |
| `litebus.transport.circuit_breaker.failure_count` | Observable gauge | Same broker tag |

Subscribe via `AddLiteBusTransportMetrics()` or `AddLiteBusAmqpMetrics()`.

### Health checks

Circuit breaker open state is not mapped to ASP.NET health checks. Alert on `litebus.transport.circuit_breaker.open == 1` sustained beyond broker recovery time (see Hosted-services alert guidance).

## Test coverage

### Covered

No dedicated tests in `LiteBus.Extensions.OpenTelemetry.IntegrationTests` or `LiteBus.Runtime*`. Circuit breaker behavior tested in transport unit and dispatch integration tests (see `transport.circuit-breaker` capability).

### Untested

- `AddLiteBusTransportMetrics` subscribes `LiteBus.Transport` meter name.
- `AddLiteBusAmqpMetrics` alias registers the shared transport meter.
- Circuit breaker gauge recording with `litebus.transport.broker` dimension through OTel meter provider.
- `transport.publish` and `transport.consume` activity source subscription.

### Out-of-scope

- Inbox or outbox meter registration (separate capabilities).
- Broker-native monitoring replacements (RabbitMQ management, CloudWatch, and similar).
- Reserved per-broker meter identities documented in Architecture (placeholders only).
- Pre-built Grafana or Prometheus dashboard bundles.

## Deep docs

- [Architecture](../../Architecture.md)
- [Hosted services (alert suggestions)](../../Hosted-services.md)
