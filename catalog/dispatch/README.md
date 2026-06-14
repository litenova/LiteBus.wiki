# Dispatch axis capability catalog

Dispatch adapters turn a leased durable envelope into a side effect. Inbox processors call `IInboxDispatcher.DispatchAsync`; outbox processors call `IOutboxDispatcher.DispatchAsync`. The processor records success or failure from thrown exceptions and store state transitions.

Dispatch sits between the durable core (accept/enqueue, lease, retry, dead-letter) and execution targets (in-process mediators or broker transports). Storage and ingress are separate axes; dispatch does not accept new messages or persist terminal outcomes.

## How dispatch fits LiteBus

```text
Inbox store (leased envelope)
  -> PipelinedInboxProcessor
  -> IInboxDispatcher
     -> In-process: ICommandMediator.SendAsync
     -> Transport: IMessageTransport.PublishAsync (AMQP, Kafka, SQS, Azure Service Bus, InMemory)

Outbox store (leased envelope)
  -> PipelinedOutboxProcessor
  -> IOutboxDispatcher
     -> In-process: IEventMediator.PublishAsync
     -> Transport: IMessageTransport.PublishAsync with contract headers
```

Register exactly one dispatcher per inbox or outbox module. Processor background services fail at startup when no dispatcher is registered (LB1014 at compile time when the pattern is detectable).

## Capability index

| ID | Name | Maturity |
| --- | --- | --- |
| [dispatch.registration](registration.md) | Dispatcher registration | GA |
| [dispatch.processor-coupling](processor-coupling.md) | Processor pipeline coupling | GA |
| [dispatch.transport-core](transport-core.md) | Shared transport dispatchers | GA |
| [dispatch.transport-envelope-mapping](transport-envelope-mapping.md) | Envelope-to-wire header mapping | GA |
| [dispatch.inbox.in-process](inbox-in-process.md) | Inbox in-process command dispatch | GA |
| [dispatch.outbox.in-process](outbox-in-process.md) | Outbox in-process event dispatch | GA |
| [dispatch.inbox.amqp](inbox-amqp.md) | Inbox AMQP dispatch | GA |
| [dispatch.outbox.amqp](outbox-amqp.md) | Outbox AMQP dispatch | GA |
| [dispatch.inbox.azure-service-bus](inbox-azure-service-bus.md) | Inbox Azure Service Bus dispatch | GA |
| [dispatch.outbox.azure-service-bus](outbox-azure-service-bus.md) | Outbox Azure Service Bus dispatch | GA |
| [dispatch.inbox.aws-sqs](inbox-aws-sqs.md) | Inbox AWS SQS dispatch | GA |
| [dispatch.outbox.aws-sqs](outbox-aws-sqs.md) | Outbox AWS SQS dispatch | GA |
| [dispatch.inbox.kafka](inbox-kafka.md) | Inbox Kafka dispatch | GA |
| [dispatch.outbox.kafka](outbox-kafka.md) | Outbox Kafka dispatch | GA |
| [dispatch.inbox.inmemory](inbox-inmemory.md) | Inbox InMemory transport dispatch | GA |
| [dispatch.outbox.inmemory](outbox-inmemory.md) | Outbox InMemory transport dispatch | GA |

## Catalog page template

Each capability page includes:

- **Public surface** — registration extensions, dispatcher methods, and options with package and behavior notes
- **Observability** — activity sources, meters, instrument names, tags, and when signals emit
- **Test coverage** — grouped by public method; tables list test method and project

Primary test projects:

- `tests/LiteBus.Inbox.Dispatch.*.IntegrationTests` and `tests/LiteBus.Outbox.Dispatch.*.IntegrationTests` (per-broker dispatch)
- `tests/LiteBus.Inbox.Ingress.*.IntegrationTests` (per-broker ingress)
- `tests/LiteBus.Composition.UnitTests` (registration matrix without live brokers)

## Related docs

- [Architecture: Dispatch axis](../../Architecture.md#dispatch-axis)
- [Inbox: Dispatch extensions](../../Inbox.md#dispatch-use-extensions)
- [Outbox: Dispatch extensions](../../Outbox.md#dispatch-use-extensions)
- [Dependency graph: Dispatch packages](../../Dependency-Graph.md)
- [Integration tests: Dispatch matrix](../../Integration-Tests.md)
- [v6 feature index: Dispatch row](../../v6-Feature-Index.md)
