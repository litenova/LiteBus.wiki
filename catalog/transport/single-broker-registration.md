# transport.single-broker-registration

- **ID**: `transport.single-broker-registration`
- **Name**: Single broker registration
- **Maturity**: GA
- **Summary**: Enforces at most one `IMessageTransport` implementation registered per LiteBus module configuration.

## What it does

Each broker transport module calls `TransportModuleRegistration.EnsureTransportNotRegistered` at the start of `Build`. If `IMessageTransport` is already registered, registration throws `TransportAlreadyRegisteredException` naming the conflicting module. This guard keeps publish and consume implementations paired to one broker SDK graph per process.

Dispatch and ingress extensions register the matching transport module when `IMessageConsumer` is not already present. Applications that register transport explicitly must do so before a second adapter is attempted.

## Public surface

| API | Role |
| --- | --- |
| `TransportModuleRegistration.EnsureTransportNotRegistered(configuration, moduleName)` | Compose-time guard |
| `TransportAlreadyRegisteredException` | Thrown when a second transport module registers |
| `AmqpTransportModule` | AMQP adapter module |
| `KafkaTransportModule` | Kafka adapter module |
| `AzureServiceBusTransportModule` | Azure Service Bus adapter module |
| `AwsSqsTransportModule` | AWS SQS adapter module |
| `InMemoryTransportModule` | In-memory adapter module |

## Packages

- `LiteBus.Transport` (guard)
- Each `LiteBus.Transport.*` adapter module

## Requires

- `runtime.module-configuration` (outside this axis)

## Invariants

- Exactly one broker adapter per process is supported; mixing AMQP publish with Kafka consume in one host is rejected at compose time.
- Metrics registration uses a context marker so observable metrics register once even when dispatch and ingress both touch transport.

## Non-goals

- Multi-broker routing within one process.
- Dynamic hot-swap of broker adapter without rebuilding the module registry.
- Transport kind enum or meta-package that references every broker SDK.

## Observability

- None specific to the registration guard.
- The surviving broker module registers circuit breaker metrics with one `litebus.transport.broker` tag value.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `Build_SecondTransportModule_ShouldThrow` | `LiteBus.Transport.Kafka.UnitTests` |
| `Build_SecondTransportModule_ShouldThrow` | `LiteBus.Transport.AwsSqs.UnitTests` |
| `Build_ShouldRejectDuplicateTransportRegistration` | `LiteBus.Transport.AzureServiceBus.UnitTests` |
| `InboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.DurableTransport.IntegrationTests` |
| `OutboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.DurableTransport.IntegrationTests` |
| `InboxIngressExtensions_ShouldRegisterIngressServices` | `LiteBus.DurableTransport.IntegrationTests` |

### Untested

- `TransportAlreadyRegisteredException` message content naming both modules for AMQP as second registrant.
- Duplicate registration when `IMessageConsumer` exists but `IMessageTransport` does not (partial registration edge case).

### Out-of-scope

- Multi-broker routing within one process.
- Dynamic hot-swap of broker adapter without rebuilding the module registry.
- Transport kind enum or meta-package that references every broker SDK.

## Deep docs

- [Architecture.md](../../Architecture.md) (Register one transport module per process)
- [Dependency-Graph.md](../../Dependency-Graph.md) (Granular opt-in packages)
- [AGENTS.md](../../../AGENTS.md) (Granular opt-in packages)
