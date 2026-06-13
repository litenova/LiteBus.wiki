# transport.circuit-breaker

- **ID**: `transport.circuit-breaker`
- **Name**: Transport circuit breaker
- **Maturity**: GA
- **Summary**: Shared consecutive-failure counter that temporarily blocks publish and connection-open paths when broker connectivity fails repeatedly.

## What it does

`ITransportCircuitBreaker` tracks consecutive failures against configurable threshold and break duration. When open, `ThrowIfOpen` raises `TransportCircuitBreakerOpenException` before new publish or connection attempts. Successful operations call `RecordSuccess` and reset the counter. `TransportPublishFailurePolicy` decides whether an exception counts (caller cancellation does not).

Each broker module registers a singleton breaker instance. AMQP ties the breaker to `AmqpConnectionManager` publish and open paths. InMemory registers a standalone `TransportCircuitBreaker`. Breaker state feeds observable metrics tagged by broker identity.

Circuit breaker scope is publish- and connection-centric. Consumer receive loops generally do not increment the breaker on handler failures; they rely on ack/requeue semantics instead.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `ITransportCircuitBreaker` | `IsOpen` | Whether the circuit currently rejects operations |
| `ITransportCircuitBreaker` | `FailureCount` | Consecutive failures while closed, or threshold while open |
| `ITransportCircuitBreaker` | `ThrowIfOpen()` | Fail fast when the circuit is open |
| `ITransportCircuitBreaker` | `RecordSuccess()` | Reset failures and close the circuit |
| `ITransportCircuitBreaker` | `RecordFailure()` | Increment failures; open when threshold reached |
| `TransportCircuitBreaker` | (implementation) | Default breaker used by InMemory and AMQP |
| `TransportCircuitBreakerOptions` | `FailureThreshold` | Failures required to open (disabled when `<= 0`) |
| `TransportCircuitBreakerOptions` | `BreakDuration` | How long the circuit stays open (disabled when zero) |
| `TransportPublishFailurePolicy` | `ShouldRecordFailure(Exception)` | Excludes `OperationCanceledException` |
| `TransportPublishFailurePolicy` | `RecordFailureIfApplicable(...)` | Records only when policy allows |
| `TransportCircuitBreakerOpenException` | | Thrown from `ThrowIfOpen` |
| `AmqpCircuitBreakerOptions` | | AMQP-specific breaker settings on `AmqpConnectionOptions` |

## Packages

- `LiteBus.Transport`
- Broker modules register breaker via `TransportMetricsRegistration` and adapter-specific wiring

## Requires

- `transport.single-broker-registration` (one breaker identity per process)
- `transport.metrics` for observable gauges

## Invariants

- Breaker is disabled when `FailureThreshold <= 0` or `BreakDuration` is zero.
- Open state expires after break duration; the next `ThrowIfOpen` closes and resets failures.
- v6 breaking change: AMQP-specific meter names removed; use shared `litebus.transport.circuit_breaker.*` with broker tag.

## Non-goals

- Per-destination or per-queue breaker partitions.
- Consumer-side breaker on message handler exceptions.
- Automatic broker failover to a secondary region.

## Observability

Circuit breaker instrumentation uses meter `LiteBus.Transport` (`LiteBusTransportTelemetry.MeterName`). Register with `AddLiteBusTransportMetrics()` or the AMQP alias `AddLiteBusAmqpMetrics()`.

### Public observable gauges (consumer contract)

| Instrument | Constant | Type | Value | When read |
| --- | --- | --- | --- | --- |
| `litebus.transport.circuit_breaker.open` | `CircuitBreakerOpenInstrumentName` | Observable gauge (`int`) | `1` open, `0` closed | `TransportObservableMetrics` scrapes `ITransportCircuitBreaker.IsOpen` |
| `litebus.transport.circuit_breaker.failure_count` | `CircuitBreakerFailureCountInstrumentName` | Observable gauge (`long`) | Consecutive failures, or threshold while open | Scrapes `ITransportCircuitBreaker.FailureCount` |

Both gauges include tag `litebus.transport.broker` (`BrokerTagName`) when `TransportBrokerIdentity` is registered:

| Broker module | Tag value |
| --- | --- |
| `AmqpTransportModule` | `amqp` |
| `KafkaTransportModule` | `kafka` |
| `AwsSqsTransportModule` | `sqs` |
| `AzureServiceBusTransportModule` | `azure_service_bus` |
| `InMemoryTransportModule` | `inmemory` |

Gauges emit no measurement when no `ITransportCircuitBreaker` is registered.

### Internal counters and activity events (not public contract)

`TransportCircuitBreakerTelemetry` records these on the same meter during state transitions. Names are stable in code but not exposed as public constants; treat renames as implementation detail unless promoted to `LiteBusTransportTelemetry`.

| Instrument | Type | When incremented |
| --- | --- | --- |
| `litebus.transport.circuit_breaker.failure_recorded` | Counter | Each `RecordFailure()` while the circuit remains closed |
| `litebus.transport.circuit_breaker.opened` | Counter | When consecutive failures reach `FailureThreshold` |

When `Activity.Current` is set, the same transitions add activity events `litebus.transport.circuit_breaker.failure_recorded` (with tag `litebus.transport.circuit_breaker.failure_count`) and `litebus.transport.circuit_breaker.opened`.

### Operational signals

- Alert when `litebus.transport.circuit_breaker.open == 1` persists beyond one break duration (see [Hosted-services.md](../../Hosted-services.md)).
- Rising `failure_count` before open indicates repeated publish or connection failures.
- Dispatch integration tests assert dispatch skips publish when the breaker is open (`ProcessPendingAsync_WhenCircuitBreakerOpen_ShouldNotPublish`).

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `RecordFailure_until_threshold_ShouldOpenCircuitAndExposeFailureCount` | `LiteBus.Transport.Amqp.UnitTests` |
| `RecordSuccess_after_failures_ShouldCloseCircuit` | `LiteBus.Transport.Amqp.UnitTests` |
| `GetConnectionAsync_WithUnreachableBroker_Throws` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `PublishAsync_WhenCancelled_ThrowsOperationCanceledException` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `ProcessPendingAsync_WhenBrokerUnreachable_ShouldMarkFailedWithVisibleAfter` | `LiteBus.DurableTransport.IntegrationTests` (AWS SQS, Kafka) |
| `ProcessPendingAsync_WhenCircuitBreakerOpen_ShouldNotPublish` | `LiteBus.DurableTransport.IntegrationTests` (AWS SQS, Kafka) |

### Untested

- `litebus.transport.circuit_breaker.failure_recorded` and `litebus.transport.circuit_breaker.opened` counter increments.
- Observable gauge scrape with `litebus.transport.broker` tag per adapter (AMQP, Azure Service Bus, InMemory).
- `TransportPublishFailurePolicy` excluding cancellation in integration scenarios beyond AMQP publish cancel.
- Break duration expiry and automatic half-open close via `ThrowIfOpen` on a live broker.
- Circuit breaker open during AMQP ingress consume (publish/connection scope only).

### Out-of-scope

- Per-destination or per-queue breaker partitions.
- Consumer-side breaker on message handler exceptions.
- Automatic broker failover to a secondary region.

## Deep docs

- [Architecture.md](../../Architecture.md) (OpenTelemetry metric catalog)
- [Amqp-Transport.md](../../Amqp-Transport.md) (Operations: circuit breaker open)
- [Hosted-services.md](../../Hosted-services.md) (alert on open > 1 minute)
