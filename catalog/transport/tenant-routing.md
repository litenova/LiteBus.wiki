# transport.tenant-routing

- **ID**: `transport.tenant-routing`
- **Name**: Tenant routing strategy
- **Maturity**: GA
- **Summary**: Optional hook that resolves publish destinations and processor lease filters from tenant metadata on durable envelopes.

## What it does

`ITenantRoutingStrategy` defines two resolution methods. `ResolveDestination` maps tenant id, contract name, and optional topic hint to the transport route (typically the `Route` field on publish). `ResolveLeaseFilter` maps processor-configured tenant id to the store lease filter so multi-tenant hosts can partition processing.

The interface lives in `Transport.Abstractions` because routing is a transport concern, but registration and invocation occur in dispatch adapters (`TransportInboxDispatcher`, `TransportOutboxDispatcher`), not in broker modules. When no strategy is registered, dispatch uses default destination options from module configuration.

## Public surface

| API | Role |
| --- | --- |
| `ITenantRoutingStrategy.ResolveDestination(tenantId, contractName, topic)` | Map tenant and contract to publish route |
| `ITenantRoutingStrategy.ResolveLeaseFilter(tenantId)` | Map processor tenant to lease filter (`null` = all tenants) |

Consumers: `TransportInboxDispatcher`, `TransportOutboxDispatcher` (dispatch axis).

## Packages

- `LiteBus.Transport.Abstractions` (contract)
- Consumed by `LiteBus.Inbox.Dispatch` and `LiteBus.Outbox.Dispatch` (dispatch axis)

## Requires

- `transport.publish-consume-contracts`
- `transport.canonical-headers` (`tenant-id` header on wire when tenant is present)

## Invariants

- Strategy is optional; null registration preserves single-tenant default routing.
- Tenant id on envelopes flows through header mapping when present.

## Non-goals

- Automatic tenant discovery from HTTP context at transport layer.
- Per-tenant broker connection pools inside one adapter.
- Tenant isolation in InMemory transport beyond logical routing (application must register separate destinations or strategies).

## Observability

- Tenant id may appear on dispatch and ingress traces when copied to `tenant-id` header and consume span correlation tags.
- No dedicated tenant routing metrics at transport layer.

## Test coverage

### Covered

No dedicated tests in `LiteBus.Transport*` or `LiteBus.DurableTransport.IntegrationTests` reference `ITenantRoutingStrategy`.

### Untested

- `ResolveDestination` changing publish route on outbox or inbox dispatch integration paths.
- `ResolveLeaseFilter` partitioning processor leases in a multi-tenant host.
- Tenant id header round-trip through `TransportEnvelopeHeaderMapper` into route resolution.

### Out-of-scope

- Automatic tenant discovery from HTTP context at transport layer.
- Per-tenant broker connection pools inside one adapter.
- Tenant isolation in InMemory transport beyond logical routing.

## Deep docs

- [Architecture.md](../../Architecture.md) (Processor pipeline `TenantId` option)
- [dispatch.transport-core](../dispatch/transport-core.md)
