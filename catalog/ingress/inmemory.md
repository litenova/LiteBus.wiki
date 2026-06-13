# ingress.inmemory

- **ID**: `ingress.inmemory`
- **Name**: In-memory inbox ingress
- **Maturity**: GA
- **Summary**: Subscribes to an in-memory transport channel and accepts messages into the inbox for tests and local pipelines.

## What it does

`UseInMemoryIngress` registers `InMemoryInboxIngressModule`. The module maps `InMemoryInboxIngressOptions` into shared transport ingress options and bootstraps `InMemoryTransportModule` when no consumer is registered. The same handler and consumer types run as broker ingress, but deliveries flow through channel-based `LiteBus.Transport.InMemory`.

No external broker is required. Publishers use the in-memory transport publisher on the same logical destination name.

## Public surface

```csharp
inbox.UseInMemoryIngress(ingress =>
{
    ingress.UseOptions(new InMemoryInboxIngressOptions
    {
        Destination = "commands.inbox",
        PrefetchCount = 10,
        RequeueOnFailure = true
    });
});
```

| Builder API | Role |
| --- | --- |
| `InboxModuleBuilder.UseInMemoryIngress(Action<InMemoryInboxIngressModuleBuilder>)` | Registration extension |
| `InMemoryInboxIngressModuleBuilder.UseOptions(InMemoryInboxIngressOptions)` | Logical queue name |
| `InMemoryInboxIngressModuleBuilder.DisableIngressConsumer()` | Handler without background loop |
| `InMemoryInboxIngressModule` | Child module; bootstraps `InMemoryTransportModule` when needed |

## Packages

- `LiteBus.Inbox.Ingress.InMemory`
- `LiteBus.Transport.InMemory` (transitive when bootstrapped)

## Requires

- `ingress.registration`
- Shared ingress capabilities
- `transport.inmemory`
- Inbox storage (often `LiteBus.Inbox.Storage.InMemory` in tests)

## Invariants

- `Destination` is required at compose time.
- Process-local only; no cross-process delivery.
- GA for testing and local composition, not a production broker replacement.

## Non-goals

- Durability across process restarts (storage axis provides envelope durability after accept).
- Production multi-node intake.
- Simulating broker-specific edge cases (TTL, DLQ, federation).

## Observability

Same ingress and transport signals as broker adapters; primarily exercised in test hosts.

| Instrument | Broker tag | Notes |
| --- | --- | --- |
| `ingress.ack_failed_after_accept` | — | In-memory ack rarely fails; counter path exists |
| `litebus.transport.circuit_breaker.*` | `inmemory` | Registered when transport bootstraps |
| `transport.consume` | — | Per delivery in handler |

Structured logs EventId 3002, 3003, 3004 apply when the shared consumer runs.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `UseInMemoryIngress_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.DurableTransport.IntegrationTests` |
| `PublishThroughInMemoryTransport_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Transport.InMemory.IntegrationTests` |
| `DuplicateMessageId_ShouldCreateSingleInboxRow` | `LiteBus.DurableTransport.IntegrationTests` |
| `UnknownContract_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` |
| `InvalidJson_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` |
| `StoreFull_ShouldNotIncreasePendingRowsBeyondCapacity` | `LiteBus.DurableTransport.IntegrationTests` |
| `RequeueEnabled_WithTransientStoreFailure_ShouldEventuallyAccept` | `LiteBus.DurableTransport.IntegrationTests` |
| `RequeueDisabled_WithPoisonMessage_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` |
| `MissingContractName_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` |
| `MissingContractVersion_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` |
| `WrongContractVersion_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` |
| `InvalidMessageId_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` |
| `WrongClrShape_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` |
| `InboxIngressExtensions_ShouldRegisterIngressServices` | `LiteBus.DurableTransport.IntegrationTests` (InMemory case) |

### Untested

- `DisableIngressConsumer` with in-memory ingress (covered for AMQP in PostgreSQL registration tests only).
- Cross-process in-memory delivery (by design process-local).

### Out-of-scope

- Durability across process restarts (storage axis provides envelope durability after accept).
- Production multi-node intake.
- Simulating broker-specific edge cases (TTL, DLQ, federation).

## Deep docs

- [Inbox](../../Inbox.md)
- [Dependency graph](../../Dependency-Graph.md)
