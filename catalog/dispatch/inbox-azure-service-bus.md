# Inbox Azure Service Bus dispatch

## Header

- **ID**: `dispatch.inbox.azure-service-bus`
- **Name**: Inbox Azure Service Bus dispatch
- **Maturity**: GA
- **Summary**: Publish leased inbox envelopes to Azure Service Bus queues or topics via `UseAzureServiceBusDispatch`.

## What it does

The extension registers `TransportInboxDispatchModule` with `AzureServiceBusTransportModule`. `DefaultDestination` maps to queue or topic name; route maps to subject. Behavior follows the shared transport inbox dispatcher with Azure-specific ack semantics on the consumer side (ingress or remote workers).

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Dispatch.AzureServiceBus` | Registration glue |
| `LiteBus.Inbox.Dispatch` | Shared dispatcher |
| `LiteBus.Transport.AzureServiceBus` | Azure SDK adapter |

## Requires

- `dispatch.transport-core`
- `transport.azure-service-bus`
- `durable-core.inbox`

## Invariants

- One Azure Service Bus transport module per process.
- Publish path uses Service Bus message properties for LiteBus headers.
- Consumer reconnect uses exponential backoff in `AzureServiceBusConsumer` (transport layer).

## Non-goals

- Does not manage Service Bus entity creation (application or infrastructure responsibility).
- Does not consume messages (ingress axis for intake).

## Public surface

### `InboxModuleBuilder.UseAzureServiceBusDispatch(Action<TransportInboxDispatcherOptions>, AzureServiceBusTransportOptions)`

| | |
| --- | --- |
| Package | `LiteBus.Inbox.Dispatch.AzureServiceBus` |
| Registers | `TransportInboxDispatchModule` + `AzureServiceBusTransportModule` |
| `DefaultDestination` | Queue or topic name |
| Route | Service Bus subject (contract name default) |

## Observability

| Signal | Detail |
| --- | --- |
| `transport.publish` | Queue/topic name, subject, message id on producer span |
| `litebus.transport.circuit_breaker.*` | Broker tag `azure_service_bus` |
| `litebus.inbox.processor.dispatch_duration` | Full dispatch including Service Bus send |
| `transport.consume` | Ingress/worker path only, not dispatch |

Optional live-namespace tests in `AzureServiceBusOptionalIntegrationTests` when env vars are configured.

## Deep docs

- [Architecture.md: Transport resilience matrix](../../Architecture.md#transport-resilience-capability-matrix)
- [Integration-Tests.md](../../Integration-Tests.md)

## Test coverage

### `UseAzureServiceBusDispatch(...)`

| Test method | Project |
| --- | --- |
| `InboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.DurableTransport.IntegrationTests` (Azure Theory case) |

### `TransportInboxDispatcher.DispatchAsync` (Service Bus)

| Test method | Project |
| --- | --- |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToServiceBusQueue` | `LiteBus.DurableTransport.IntegrationTests` (emulator) |
| `ProcessPendingAsync_WithLiveConnection_ShouldPublishToAzureServiceBusQueue` | `LiteBus.DurableTransport.IntegrationTests` (optional live namespace) |

**Untested:** Unreachable namespace and circuit-breaker open in `DurableTransport.IntegrationTests`; dispatch failure retry scheduling with emulator only; `ITenantRoutingStrategy` for Azure.

### Out-of-scope

- Service Bus entity creation and IAM (application or infrastructure)
- Consuming messages (`ingress.inbox.azure-service-bus`)
