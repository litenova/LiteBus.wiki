# Dispatcher registration

## Header

- **ID**: `dispatch.registration`
- **Name**: Dispatcher registration
- **Maturity**: GA
- **Summary**: Register exactly one inbox and one outbox dispatcher per module through nested `Use*Dispatch` extensions on composite module builders.

## What it does

Dispatch adapters register as child modules of `InboxModule` or `OutboxModule`. `InboxModuleBuilder.RegisterDispatcher` and `OutboxModuleBuilder.RegisterDispatcher` accept an `IInboxDispatcherModule` or `IOutboxDispatcherModule` implementation. Each broker-specific `Use*Dispatch` extension constructs the matching dispatcher module (and often a transport child module) and passes it to `RegisterDispatcher`.

Calling more than one dispatcher registration method on the same builder throws `LiteBusConfigurationException` at compose time. The shared transport modules also guard against duplicate `IInboxDispatcher` or `IOutboxDispatcher` registrations in the dependency registry.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Abstractions` | `IInboxDispatcherModule`, builder surface |
| `LiteBus.Outbox.Abstractions` | `IOutboxDispatcherModule`, builder surface |
| `LiteBus.Inbox.Dispatch.*` / `LiteBus.Outbox.Dispatch.*` | Concrete dispatcher modules |

## Requires

- `durable-core.inbox` or `durable-core.outbox` (parent module must be registered)
- For in-process dispatch: `mediator.commands` (inbox) or `mediator.events` (outbox)
- For transport dispatch: matching `transport.*` broker module registered by the dispatch extension

## Invariants

- Exactly one `IInboxDispatcher` and one `IOutboxDispatcher` per respective module configuration scope.
- Dispatcher sub-modules declare `IRequires<InboxModule>` or `IRequires<OutboxModule>` for topological ordering.
- Transport dispatch modules require `IMessageTransport` to be registered before the dispatcher (usually via the same `Use*Dispatch` call).

## Non-goals

- Does not register storage, ingress, or processor loops (those are sibling child modules).
- Does not allow combining in-process and broker dispatch on the same axis in one module (choose one execution target).
- Does not provide a unified `UseTransportDispatch(TransportKind, ...)` meta-API; each broker is a separate package.

## Public surface

### `InboxModuleBuilder.RegisterDispatcher(IInboxDispatcherModule)`

| | |
| --- | --- |
| Package | `LiteBus.Inbox.Abstractions` |
| Returns | `InboxModuleBuilder` for chaining |
| Role | Low-level registration; stores the dispatcher child module for `InboxModule.Build()` |

Throws `LiteBusConfigurationException` when a second dispatcher module is registered on the same builder.

### `OutboxModuleBuilder.RegisterDispatcher(IOutboxDispatcherModule)`

| | |
| --- | --- |
| Package | `LiteBus.Outbox.Abstractions` |
| Returns | `OutboxModuleBuilder` for chaining |
| Role | Low-level registration; stores the dispatcher child module for `OutboxModule.Build()` |

### `InboxModuleBuilder.UseInProcessDispatch()`

| | |
| --- | --- |
| Package | `LiteBus.Inbox.Dispatch.InProcess` |
| Registers | `CommandInboxDispatchModule` → `CommandInboxDispatcher` as `IInboxDispatcher` |
| Requires | `AddCommandModule` and contract registration for handled command types |

### `OutboxModuleBuilder.UseInProcessDispatch()`

| | |
| --- | --- |
| Package | `LiteBus.Outbox.Dispatch.InProcess` |
| Registers | `EventOutboxDispatchModule` → `EventOutboxDispatcher` as `IOutboxDispatcher` |
| Requires | `AddEventModule` and contract registration for published event types |

### Broker `Use*Dispatch` extensions (inbox and outbox)

| Extension | Package | Transport child |
| --- | --- | --- |
| `UseAmqpDispatch(configure, AmqpConnectionOptions)` | `*.Dispatch.Amqp` | `AmqpTransportModule` |
| `UseAzureServiceBusDispatch(configure, AzureServiceBusTransportOptions)` | `*.Dispatch.AzureServiceBus` | `AzureServiceBusTransportModule` |
| `UseAwsSqsDispatch(configure, AwsSqsTransportOptions)` | `*.Dispatch.AwsSqs` | `AwsSqsTransportModule` |
| `UseKafkaDispatch(configure, KafkaTransportOptions)` | `*.Dispatch.Kafka` | `KafkaTransportModule` |
| `UseInMemoryDispatch(configure?)` | `*.Dispatch.InMemory` | `InMemoryTransportModule` |

Each extension builds `TransportInboxDispatcherOptions` or `TransportOutboxDispatcherOptions`, wraps `TransportInboxDispatchModule` or `TransportOutboxDispatchModule`, and calls `RegisterDispatcher`.

Registration runs inside `AddInboxModule(...)` or `AddOutboxModule(...)` alongside storage and processor enablement. v6 removed flat top-level dispatcher registrars; compose through the parent module builder only.

## Observability

| Signal | Source | When emitted |
| --- | --- | --- |
| No registration-time metrics | — | Compose is silent until the processor runs |
| `transport.publish` activity | `LiteBusTransportTelemetry.PublishActivityName` on activity source `LiteBus.Transport` | Transport dispatchers during `DispatchAsync` |
| `litebus.inbox.processor.dispatch_duration` histogram | `LiteBusInboxTelemetry.ProcessorDispatchDurationInstrumentName` | Processor wraps every inbox `DispatchAsync` call |
| `litebus.outbox.processor.dispatch_duration` histogram | `LiteBusOutboxTelemetry.ProcessorDispatchDurationInstrumentName` | Processor wraps every outbox `DispatchAsync` call |
| `litebus.inbox.processor.succeeded` / `failed` / `dead_lettered` | Inbox processor pass counters | After dispatch returns or throws |
| `litebus.outbox.processor.published` / `failed` / `dead_lettered` | Outbox processor pass counters | After dispatch returns or throws |
| `litebus.transport.circuit_breaker.*` | `LiteBusTransportTelemetry` meter | Broker publish failures on transport dispatch paths |

Register inbox/outbox meters through `AddLiteBusInboxMetrics()` / `AddLiteBusOutboxMetrics()` and transport meters through broker OpenTelemetry packages (`AddLiteBusAmqpMetrics()`, and similar).

## Analyzers

- **LB1014**: Inbox or outbox processor enabled without a dispatcher in the same module builder scope.

## Deep docs

- [Inbox.md](../../Inbox.md)
- [Outbox.md](../../Outbox.md)
- [Dependency-Graph.md](../../Dependency-Graph.md)
- [Migration-Guide-v6.md](../../Migration-Guide-v6.md)

## Test coverage

### `InboxModuleBuilder.UseInProcessDispatch()`

| Test method | Project |
| --- | --- |
| `AddInboxInProcessDispatcher_ShouldRegisterCommandInboxDispatcher` | `LiteBus.Inbox.Dispatch.InProcess.UnitTests` |
| `AddInboxInProcessDispatcher_WhenCalledTwice_ShouldThrow` | `LiteBus.Inbox.Dispatch.InProcess.UnitTests` |
| `AddInboxInProcessDispatcher_WhenAnotherDispatcherRegistered_ShouldThrow` | `LiteBus.Inbox.Dispatch.InProcess.UnitTests` |
| `AddInboxModule_WithNestedStorageAndDispatcher_ShouldResolveInboxServices` | `LiteBus.Inbox.UnitTests` |

**Untested:** Autofac `AddLiteBus` registration parity.

### `OutboxModuleBuilder.UseInProcessDispatch()`

| Test method | Project |
| --- | --- |
| `AddOutboxInProcessDispatcher_ShouldRegisterInProcessOutboxDispatcher` | `LiteBus.Outbox.Dispatch.InProcess.UnitTests` |
| `AddOutboxInProcessDispatcher_WhenCalledTwice_ShouldThrow` | `LiteBus.Outbox.Dispatch.InProcess.UnitTests` |
| `AddOutboxInProcessDispatcher_WhenAnotherDispatcherRegistered_ShouldThrow` | `LiteBus.Outbox.Dispatch.InProcess.UnitTests` |

### Inbox broker `Use*Dispatch(...)`

| Test method | Project | Broker case |
| --- | --- | --- |
| `InboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.DurableTransport.IntegrationTests` | InMemory, AMQP, Azure, AWS SQS, Kafka (Theory data) |
| `InboxModuleBuilderAwsDispatchExtensions_should_expose_use_aws_sqs_dispatch` | `LiteBus.Inbox.Dispatch.AwsSqs.UnitTests` | AWS SQS public API surface |

**Untested:** Duplicate `IInboxDispatcher` registration in the dependency registry when bypassing builder guards.

### Outbox broker `Use*Dispatch(...)`

| Test method | Project | Broker case |
| --- | --- | --- |
| `OutboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.DurableTransport.IntegrationTests` | InMemory, AMQP, Azure, AWS SQS, Kafka (Theory data) |
| `UseAmqpDispatch_WithAmqpTransportModule_ShouldRegisterTransportOutboxDispatcher` | `LiteBus.Outbox.Dispatch.Amqp.IntegrationTests` | AMQP module wiring |

### `RegisterDispatcher` / LB1014

| Test method | Project |
| --- | --- |
| `ProcessorBackgroundService_WhenDispatcherMissing_ShouldThrowOnBuild` | `LiteBus.Inbox.UnitTests` |

**Untested:** LB1014 analyzer diagnostic (covered in `LiteBus.Analyzers.Tests`, not dispatch test projects).

### Out-of-scope

- Registering storage, ingress, or processor loops (sibling child modules)
- Combining in-process and broker dispatch on the same inbox or outbox module
- Unified `UseTransportDispatch(TransportKind, ...)` meta-API across brokers
- Flat v5-style top-level dispatcher registrars (removed in v6)
