# Inbox ingress capability catalog

Inbox ingress consumes messages from external brokers (or in-memory channels in tests) and accepts them into the durable inbox store through `IInbox.AcceptAsync`. Ingress is the **intake** hop: broker delivery to persisted `InboxEnvelope`. Execution happens later when the inbox processor leases the envelope and dispatches through `IInboxDispatcher`.

Ingress does not run command handlers, return handler results, or replace outbox publish. Pair ingress with inbox storage, a dispatch adapter, and `EnableInboxProcessor` for end-to-end durable command intake.

## How it fits LiteBus

```text
External publisher
  -> broker queue / topic / channel
  -> IMessageConsumer subscription (transport layer)
  -> TransportInboxIngressConsumer (IBackgroundService)
  -> TransportInboxIngressHandler.AcceptAsync
  -> IInbox.AcceptAsync(InboxAcceptItem)
  -> inbox store row
  -> (later) PipelinedInboxProcessor -> IInboxDispatcher
```

Broker adapters register as **inbox child modules** through `Use*Ingress` on `InboxModuleBuilder`. Shared accept, mapping, acknowledgement, and batch logic lives in `LiteBus.Inbox.Ingress`.

## Packages

| Package | Layer | Role |
| --- | --- | --- |
| `LiteBus.Inbox.Ingress` | 4 | Shared handler, consumer, mapper, ack policy, telemetry |
| `LiteBus.Inbox.Ingress.Amqp` | 4 | `UseAmqpIngress` (GA) |
| `LiteBus.Inbox.Ingress.Kafka` | 4 | `UseKafkaIngress` (Beta) |
| `LiteBus.Inbox.Ingress.AzureServiceBus` | 4 | `UseAzureServiceBusIngress` (Beta) |
| `LiteBus.Inbox.Ingress.AwsSqs` | 4 | `UseAwsSqsIngress` (Beta) |
| `LiteBus.Inbox.Ingress.InMemory` | 4 | `UseInMemoryIngress` (GA, testing) |
| `LiteBus.Transport.*` | 2 | Broker consume primitives (`IMessageConsumer`) |

## Capabilities

| ID | Name | Maturity |
| --- | --- | --- |
| [ingress.registration](registration.md) | Inbox ingress registration | GA |
| [ingress.transport-handler](transport-handler.md) | Transport-to-inbox accept handler | GA |
| [ingress.transport-consumer](transport-consumer.md) | Ingress background consumer loop | GA |
| [ingress.header-mapping](header-mapping.md) | Wire header to accept metadata | GA |
| [ingress.safety-options](safety-options.md) | Ingress safety and authorization options | GA |
| [ingress.batch-accept](batch-accept.md) | Batch inbox accept buffering | GA |
| [ingress.host-loop](host-loop.md) | Host loop and consumer enablement | GA |
| [ingress.ack-policy](ack-policy.md) | Requeue and discard policy | GA |
| [ingress.telemetry](telemetry.md) | Ingress OpenTelemetry metrics | GA |
| [ingress.amqp](amqp.md) | AMQP inbox ingress | GA |
| [ingress.kafka](kafka.md) | Kafka inbox ingress | Beta |
| [ingress.azure-service-bus](azure-service-bus.md) | Azure Service Bus inbox ingress | Beta |
| [ingress.aws-sqs](aws-sqs.md) | AWS SQS inbox ingress | Beta |
| [ingress.inmemory](inmemory.md) | In-memory inbox ingress | GA |

## Capability page template

Each file under this folder follows the same shape:

| Section | Content |
| --- | --- |
| **Public surface** | Registration extensions, handler and consumer types, options records, and stable telemetry constants consumers reference |
| **Observability** | Inbox meter instruments, transport consume activities, circuit breaker gauges when transport is bootstrapped, and structured log event IDs with trigger conditions |
| **Test coverage** | **Covered** (one row per test method and project), **Untested** gaps, **Out-of-scope** limits |

## Test coverage

Primary test projects referenced across capability pages:

| Project | Role |
| --- | --- |
| `LiteBus.Inbox.Ingress.UnitTests` | Shared handler, consumer, mapper, ack policy |
| `LiteBus.Inbox.Ingress.Amqp.UnitTests` | AMQP module registration and handler |
| `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` | RabbitMQ and LavinMQ end-to-end, batch, failure |
| `LiteBus.Inbox.Ingress.Kafka.IntegrationTests` | Redpanda/Kafka ingress E2E and failure scenarios |
| `LiteBus.Inbox.Dispatch.Kafka.IntegrationTests` | Kafka inbox dispatch wire tests |
| `LiteBus.Outbox.Dispatch.Kafka.IntegrationTests` | Kafka outbox dispatch and failure scenarios |
| `LiteBus.Inbox.Ingress.InMemory.IntegrationTests` | Cross-broker ingress behavior (idempotency, headers, requeue) without Docker |
| `LiteBus.Storage.PostgreSql.IntegrationTests` | PostgreSQL plus AMQP ingress registration and E2E |
| `LiteBus.Inbox.Ingress.InMemory.IntegrationTests` | Manual handler accept through in-memory transport |

### Axis out-of-scope

Honest limits of ingress in v6. These are not bugs; they are intentional boundaries or roadmap items.

| Limit | Notes |
| --- | --- |
| HTTP or webhook ingress | No shipped adapter; application controllers call `IInbox.AcceptAsync` directly. |
| Outbox or event ingress | Ingress accepts commands into inbox only; events use outbox enqueue and dispatch. |
| Unified `UseTransportIngress` API | Each broker is a separate opt-in package by design. |
| Transactional accept at broker edge | `ITransactionalInbox` is for handler-scoped writes, not broker consume plus SQL in one transaction. |
| Exactly-once end-to-end | At-least-once intake with idempotent accept; handler side effects remain application-owned. |
| Built-in broker connectivity health probes | Ingress registers background work only; `IDiagnosticCheck` is hosting axis. |
| Ingress-side contract migration | Deserializes registered contract version on the wire; evolution is durable-core concern. |
| Dedicated ingress distributed tracing activities | Transport consume activities exist; ingress-specific activities are roadmap. |
| Per-broker ingress dashboards | Shared instrument names only; alert recipes are application-owned. |

## Deep docs

- [Inbox](../../Inbox.md) (Ingress section)
- [Inbox AMQP ingress](../../Inbox-Amqp-Ingress.md)
- [AMQP transport](../../Amqp-Transport.md)
- [Kafka transport](../../Kafka-Transport.md)
- [Azure Service Bus transport](../../Azure-Service-Bus-Transport.md)
- [AWS SQS transport](../../Aws-Sqs-Transport.md)
- [Reliable messaging semantics](../../Reliable-Messaging-Semantics.md)
- [Hosted services](../../Hosted-services.md)
- [v6 feature index](../../v6-Feature-Index.md)
- [Roadmap — ingress adapters](../../Roadmap.md)
