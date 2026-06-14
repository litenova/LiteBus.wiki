# Transport axis capability catalog

LiteBus transport is a broker-neutral publish and consume platform at layer 0–2. Applications register one broker adapter per process. Dispatch and ingress axes compose transport through `IMessageTransport` and `IMessageConsumer`; they do not live in this axis.

## Role in LiteBus

```text
Durable dispatch (inbox/outbox)  -->  IMessageTransport.PublishAsync
Ingress (inbox)                  -->  IMessageConsumer.StartAsync
Raw consumer hosts               -->  IMessageConsumer + TransportConsumerHandlerInvoker
```

Transport copies durable envelope metadata to canonical wire headers. It does not accept messages into inbox storage, lease rows, or run mediators.

## Page template

Each capability file under this folder follows the same shape:

| Section | Purpose |
| --- | --- |
| **Public surface** | Types, members, and registration entry points consumers call |
| **Observability** | OpenTelemetry meters, gauges, activities, tags, and broker dimensions (circuit breaker detail on `transport.circuit-breaker` and `transport.metrics`) |
| **Test coverage** | `### Covered` table (test method + project), plus `### Untested` and `### Out-of-scope` |

Primary test sources: `tests/LiteBus.Transport*`, per-broker `tests/LiteBus.Inbox.Dispatch.*` / `tests/LiteBus.Outbox.Dispatch.*`, and `tests/LiteBus.Composition.UnitTests` for registration matrices.

## Packages

| Package | Layer | Role |
| --- | --- | --- |
| `LiteBus.Transport.Abstractions` | 0 | Contracts, headers, acknowledgement model |
| `LiteBus.Transport` | 2 | Circuit breaker, header mapping, consumer invoker, tracing |
| `LiteBus.Transport.Amqp` | 2 | RabbitMQ / LavinMQ (AMQP 0.9.1) |
| `LiteBus.Transport.Kafka` | 2 | Apache Kafka (Confluent) |
| `LiteBus.Transport.AzureServiceBus` | 2 | Azure Service Bus |
| `LiteBus.Transport.AwsSqs` | 2 | Amazon SQS |
| `LiteBus.Transport.InMemory` | 2 | Channel-based in-process broker |
| `LiteBus.Transport.Extensions.OpenTelemetry` | 5 | `AddLiteBusTransportMetrics()` |
| `LiteBus.Transport.Amqp.Extensions.OpenTelemetry` | 5 | `AddLiteBusAmqpMetrics()` (backward-compatible alias) |

## Capabilities

| ID | Name | Maturity | File |
| --- | --- | --- | --- |
| `transport.publish-consume-contracts` | Publish and consume contracts | GA | [publish-consume-contracts.md](publish-consume-contracts.md) |
| `transport.manual-acknowledgement` | Manual acknowledgement model | GA | [manual-acknowledgement.md](manual-acknowledgement.md) |
| `transport.canonical-headers` | Canonical wire headers | GA | [canonical-headers.md](canonical-headers.md) |
| `transport.envelope-header-mapping` | Envelope-to-header mapping | GA | [envelope-header-mapping.md](envelope-header-mapping.md) |
| `transport.circuit-breaker` | Transport circuit breaker | GA | [circuit-breaker.md](circuit-breaker.md) |
| `transport.consumer-handler-invoker` | Consumer handler invoker | GA | [consumer-handler-invoker.md](consumer-handler-invoker.md) |
| `transport.single-broker-registration` | Single broker per process | GA | [single-broker-registration.md](single-broker-registration.md) |
| `transport.tenant-routing` | Tenant routing strategy | GA | [tenant-routing.md](tenant-routing.md) |
| `transport.tracing` | Publish and consume tracing | GA | [tracing.md](tracing.md) |
| `transport.metrics` | Circuit breaker metrics | GA | [metrics.md](metrics.md) |
| `transport.amqp` | AMQP transport | GA | [amqp.md](amqp.md) |
| `transport.kafka` | Kafka transport | GA | [kafka.md](kafka.md) |
| `transport.azure-service-bus` | Azure Service Bus transport | Beta | [azure-service-bus.md](azure-service-bus.md) |
| `transport.aws-sqs` | AWS SQS transport | Beta | [aws-sqs.md](aws-sqs.md) |
| `transport.inmemory` | In-memory transport | GA | [inmemory.md](inmemory.md) |

**Capability count:** 15

## Circuit breaker observability (axis summary)

Shared meter `LiteBus.Transport` exposes public gauges tagged by `litebus.transport.broker`:

| Instrument | Meaning |
| --- | --- |
| `litebus.transport.circuit_breaker.open` | `1` open, `0` closed |
| `litebus.transport.circuit_breaker.failure_count` | Consecutive publish/connection failures |

Broker tag values: `amqp`, `kafka`, `sqs`, `azure_service_bus`, `inmemory`.

Register with `AddLiteBusTransportMetrics()` (or AMQP alias). Internal counters `failure_recorded` and `opened` also increment on state transitions; see [circuit-breaker.md](circuit-breaker.md) and [metrics.md](metrics.md).

## Test projects

| Project | Scope |
| --- | --- |
| `tests/LiteBus.Transport.UnitTests` | Wire contracts, header mapping, header value coercion |
| `tests/LiteBus.Transport.Amqp.UnitTests` | AMQP circuit breaker, ack policy, module registration |
| `tests/LiteBus.Transport.Amqp.IntegrationTests` | RabbitMQ and LavinMQ publish/consume (shared base class) |
| `tests/LiteBus.Transport.Kafka.UnitTests` | Kafka mapper, seek backoff, module registration |
| `tests/LiteBus.Transport.AzureServiceBus.UnitTests` | Service Bus module registration |
| `tests/LiteBus.Transport.AwsSqs.UnitTests` | SQS mapper, requeue backoff, module registration |
| `tests/LiteBus.Transport.InMemory.UnitTests` | In-memory publish, ack, invoker requeue |
| `tests/LiteBus.Inbox.Dispatch.InMemory.IntegrationTests` / `tests/LiteBus.Outbox.Dispatch.InMemory.IntegrationTests` / `tests/LiteBus.Inbox.Ingress.InMemory.IntegrationTests` | In-memory dispatch and ingress transport hops |
| `tests/LiteBus.Composition.UnitTests` | Cross-broker dispatch and ingress registration matrix (no live broker) |

## Deep docs

| Topic | Location |
| --- | --- |
| Platform overview | [Architecture.md](../../Architecture.md) (Transport Platform) |
| Package graph | [Dependency-Graph.md](../../Dependency-Graph.md) |
| AMQP | [Amqp-Transport.md](../../Amqp-Transport.md) |
| Kafka | [Kafka-Transport.md](../../Kafka-Transport.md) |
| Azure Service Bus | [Azure-Service-Bus-Transport.md](../../Azure-Service-Bus-Transport.md) |
| AWS SQS | [Aws-Sqs-Transport.md](../../Aws-Sqs-Transport.md) |
