# Outbox Azure Service Bus dispatch

## Header

- **ID**: `dispatch.outbox.azure-service-bus`
- **Name**: Outbox Azure Service Bus dispatch
- **Maturity**: GA
- **Summary**: Publish leased outbox envelopes to Azure Service Bus with contract headers via `UseAzureServiceBusDispatch`.

## What it does

Registers shared `TransportOutboxDispatcher` with Azure Service Bus transport. Outbox processor publication targets a queue or topic configured in `TransportOutboxDispatcherOptions.DefaultDestination`. Subject/route follows outbox topic metadata or contract name fallback.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Outbox.Dispatch.AzureServiceBus` | Registration glue |
| `LiteBus.Outbox.Dispatch` | Shared dispatcher |
| `LiteBus.Transport.AzureServiceBus` | Azure SDK adapter |

## Requires

- `dispatch.transport-core`
- `transport.azure-service-bus`
- `durable-core.outbox`

## Invariants

- Default hook failure policy: `CompleteDespiteHookFailure`.
- At-least-once publication semantics match other transport outbox adapters.
- Abandon/requeue behavior applies on consumer side when downstream uses Service Bus ingress.

## Non-goals

- Does not implement Service Bus sessions or duplicate detection configuration.
- Does not batch multiple outbox rows into one Service Bus message.

## Public surface

### `OutboxModuleBuilder.UseAzureServiceBusDispatch(Action<TransportOutboxDispatcherOptions>, AzureServiceBusTransportOptions)`

| | |
| --- | --- |
| Package | `LiteBus.Outbox.Dispatch.AzureServiceBus` |
| Registers | `TransportOutboxDispatchModule` + `AzureServiceBusTransportModule` |

## Observability

| Signal | Detail |
| --- | --- |
| `transport.publish` | Service Bus send span with destination and subject |
| `litebus.transport.circuit_breaker.*` | Tag `azure_service_bus` |
| `litebus.outbox.processor.published` / `failed` / `dead_lettered` | Processor terminal counters |
| `litebus.outbox.processor.dispatch_duration` | Histogram including Service Bus SDK send time |

## Deep docs

- [Outbox.md](../../Outbox.md)
- [Integration-Tests.md](../../Integration-Tests.md)

## Test coverage

### `UseAzureServiceBusDispatch(...)`

| Test method | Project |
| --- | --- |
| `OutboxDispatchExtensions_ShouldRegisterTransportDispatcher` | `LiteBus.DurableTransport.IntegrationTests` (Azure Theory case) |

### `TransportOutboxDispatcher.DispatchAsync` (Service Bus)

| Test method | Project |
| --- | --- |
| `ProcessPendingAsync_ShouldPublishEnvelopeToServiceBusQueue` | `LiteBus.DurableTransport.IntegrationTests` (emulator) |
| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoute` | `LiteBus.DurableTransport.IntegrationTests` |

**Untested:** After-dispatch hook failure with `CompleteDespiteHookFailure`; unreachable namespace and circuit-breaker for outbox dispatch; Service Bus sessions or duplicate-detection configuration.

### Out-of-scope

- Service Bus session semantics and broker duplicate detection
- Batching multiple outbox rows into one Service Bus message
