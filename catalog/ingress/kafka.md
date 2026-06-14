# ingress.kafka

- **ID**: `ingress.kafka`
- **Name**: Kafka inbox ingress
- **Maturity**: Beta
- **Summary**: Consumes Kafka topics and accepts records into the inbox through shared transport ingress.

## Purpose and scope

`UseKafkaIngress` registers `KafkaInboxIngressModule`. The module maps `KafkaInboxIngressOptions` (topic destination, prefetch, requeue) into `TransportInboxIngressOptions`, bootstraps `KafkaTransportModule` when needed, and registers the shared handler and consumer.

Kafka consumer offsets commit after successful accept and ack path in the transport adapter. Beta tier: fewer ingress tuning knobs are exposed on `KafkaInboxIngressOptions` than on AMQP (no `TrustApplicationHeaders`, batch accept, or declare flags on the broker builder).

## Beta rationale

Kafka ingress is marked Beta because the core intake path is stable, but parity coverage is still narrower than AMQP in two areas:

- Option surface parity (builder exposes fewer ingress controls).
- Matrix depth parity (header edge-case and requeue-off matrices are intentionally incomplete in broker Docker tests).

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

## Kafka options and parity vs AMQP

| Capability | Kafka ingress | AMQP ingress |
| --- | --- | --- |
| Destination required | `Destination` required | `QueueName` required |
| Connection required | `Connection` required | `Connection` required |
| Prefetch setting | yes | yes |
| `RequeueOnFailure` toggle | yes (default true) | yes (default true) |
| `TrustApplicationHeaders` exposure on broker options | no | yes |
| Batch accept knobs on broker options | no | yes |
| Declare destination knobs | no | yes |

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
- Identity and idempotency default to broker-scoped values (`RequireStableIdentity=true`, `TrustApplicationHeaders=false`).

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

## Identity, idempotency, and headers

Kafka ingress inherits shared mapper defaults:

| Setting | Default | Result |
| --- | --- | --- |
| `RequireStableIdentity` | true | Missing broker delivery id fails closed |
| `TrustApplicationHeaders` | false | Broker id drives identity and idempotency key |
| Broker-scoped idempotency key | `ingress:{destination}:{brokerMessageId}` | Duplicate redelivery can absorb into existing inbox row |

`KafkaInboxIngressOptions` does not expose trusted-header toggles directly, which is part of the current Beta surface.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `PublishThroughKafka_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Durable.IntegrationTests` (`Ingress/Kafka/`) |
| `UnknownContract_ShouldNotWriteToStore` | `LiteBus.Durable.IntegrationTests` (`Ingress/Kafka/`) |
| `InvalidJson_ShouldNotWriteToStore` | `LiteBus.Durable.IntegrationTests` (`Ingress/Kafka/`) |
| `StoreFull_ShouldNotIncreasePendingRowsBeyondCapacity` | `LiteBus.Durable.IntegrationTests` (`Ingress/Kafka/`) |
| `TransientAcceptFailure_ShouldRedeliverSameOffsetWithoutRestart` | `LiteBus.Durable.IntegrationTests` (`Ingress/Kafka/`) |
| `InboxIngressExtensions_ShouldRegisterIngressServices` (Kafka case) | `LiteBus.Durable.IntegrationTests` (`Registration/`) |

Shared broker infrastructure: `LiteBus.Transport.IntegrationTesting` (`KafkaBrokerHost`, Redpanda default, `KafkaIngressTestSupport`).

### Untested (Kafka Docker; covered elsewhere)

- Duplicate MessageId idempotency (`LiteBus.Durable.IntegrationTests/Ingress/InMemory/`).
- Header edge cases (missing contract name, wrong version, invalid MessageId) (`Ingress/InMemory/`).
- `RequeueOnFailure = false` poison drain and explicit on/off pair (`Ingress/InMemory/`, `Ingress/AwsSqs/`).
- `KafkaInboxIngressModuleBuilder.ConfigureHost` retry interval tuning under live broker load.
- Offset commit failure after accept with `ingress.ack_failed_after_accept` metric assertion.
- Azure and AWS style header edge-case parity inside Kafka broker suite itself.

### Out-of-scope

- GA production tier declaration (Beta per v6 feature index).
- Full parity with AMQP ingress option surface on the Kafka builder.
- Kafka outbox ingress (outbox uses dispatch).

## Deep docs

- [Kafka transport](../../Kafka-Transport.md)
- [Integration tests](../../Integration-Tests.md) (Kafka harness notes)
- [v6 feature index — Ingress](../../v6-Feature-Index.md)
