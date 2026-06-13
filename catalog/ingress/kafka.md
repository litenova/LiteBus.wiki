# ingress.kafka

- **ID**: `ingress.kafka`
- **Name**: Kafka inbox ingress
- **Maturity**: Beta
- **Summary**: Consumes Kafka topics and accepts records into the inbox through shared transport ingress.

## What it does

`UseKafkaIngress` registers `KafkaInboxIngressModule`. The module maps `KafkaInboxIngressOptions` (topic destination, prefetch, requeue) into `TransportInboxIngressOptions`, bootstraps `KafkaTransportModule` when needed, and registers the shared handler and consumer.

Kafka consumer offsets commit after successful accept and ack path in the transport adapter. Beta tier: fewer ingress tuning knobs are exposed on `KafkaInboxIngressOptions` than on AMQP (no `TrustApplicationHeaders`, batch accept, or declare flags on the broker builder).

## Public surface

```csharp
inbox.UseKafkaIngress(ingress =>
{
    ingress.UseOptions(new KafkaInboxIngressOptions
    {
        Destination = "orders.commands",
        PrefetchCount = 10,
        Connection = new KafkaTransportOptions { BootstrapServers = "localhost:9092" },
        RequeueOnFailure = true
    });
});
```

| Builder API | Role |
| --- | --- |
| `InboxModuleBuilder.UseKafkaIngress(Action<KafkaInboxIngressModuleBuilder>)` | Registration extension |
| `KafkaInboxIngressModuleBuilder.UseOptions(KafkaInboxIngressOptions)` | Topic and connection (connection required) |
| `KafkaInboxIngressModuleBuilder.ConfigureHost(Action<TransportInboxIngressHostOptions>)` | Retry and enablement |
| `KafkaInboxIngressModuleBuilder.DisableIngressConsumer()` | Handler without consumer loop |
| `KafkaInboxIngressModule` | Child module |

## Packages

- `LiteBus.Inbox.Ingress.Kafka`
- `LiteBus.Transport.Kafka` (transitive when bootstrapped)

## Requires

- `ingress.registration`
- Shared ingress capabilities
- `transport.kafka`
- Inbox storage and contracts

## Invariants

- `Destination` (topic) and `Connection` are required at compose time.
- Consumer group and offset semantics follow `KafkaTransportOptions` (transport axis).
- Idempotency uses broker record identifiers mapped through shared header mapping when present.

## Non-goals

- GA production tier declaration (Beta per v6 feature index).
- Full parity with AMQP ingress option surface on the Kafka builder.
- Kafka outbox ingress (outbox uses dispatch).

## Observability

### Ingress metrics

| Instrument | When incremented |
| --- | --- |
| `ingress.ack_failed_after_accept` | Offset commit / ack fails after inbox accept |

Meter `LiteBus.Inbox` via `AddLiteBusInboxMetrics()`.

### Transport tracing and metrics

| Signal | Registration |
| --- | --- |
| `transport.consume` activity | `AddLiteBusTransportInstrumentation()` or Kafka OpenTelemetry package |
| `litebus.transport.circuit_breaker.*` with tag `kafka` | `AddLiteBusTransportMetrics()` when ingress bootstraps Kafka transport |

### Structured logs

EventId 3002, 3003, 3004 from shared ingress consumer (`TransportInboxIngressLogMessages`).

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `PublishThroughKafka_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Inbox.Ingress.Kafka.IntegrationTests` |
| `UnknownContract_ShouldNotWriteToStore` | `LiteBus.Inbox.Ingress.Kafka.IntegrationTests` |
| `InvalidJson_ShouldNotWriteToStore` | `LiteBus.Inbox.Ingress.Kafka.IntegrationTests` |
| `StoreFull_ShouldNotIncreasePendingRowsBeyondCapacity` | `LiteBus.Inbox.Ingress.Kafka.IntegrationTests` |
| `TransientAcceptFailure_ShouldRedeliverSameOffsetWithoutRestart` | `LiteBus.Inbox.Ingress.Kafka.IntegrationTests` |
| `InboxIngressExtensions_ShouldRegisterIngressServices` (Kafka case) | `LiteBus.Composition.UnitTests` |

Shared broker infrastructure: `LiteBus.Transport.IntegrationTesting` (`KafkaBrokerHost`, Redpanda default, `KafkaIngressTestSupport`).

### Untested (Kafka Docker; covered elsewhere)

- Duplicate MessageId idempotency (`LiteBus.Inbox.Ingress.InMemory.IntegrationTests`).
- Header edge cases (missing contract name, wrong version, invalid MessageId) (`LiteBus.Inbox.Ingress.InMemory.IntegrationTests`).
- `RequeueOnFailure` poison vs transient store failure (`LiteBus.Inbox.Ingress.InMemory.IntegrationTests`, AWS SQS integration tests).
- `KafkaInboxIngressModuleBuilder.ConfigureHost` retry interval tuning under live broker load.
- Offset commit failure after accept with `ingress.ack_failed_after_accept` metric assertion.

### Out-of-scope

- GA production tier declaration (Beta per v6 feature index).
- Full parity with AMQP ingress option surface on the Kafka builder.
- Kafka outbox ingress (outbox uses dispatch).

## Deep docs

- [Kafka transport](../../Kafka-Transport.md)
- [Integration tests](../../Integration-Tests.md) (Kafka harness notes)
- [v6 feature index — Ingress](../../v6-Feature-Index.md)
