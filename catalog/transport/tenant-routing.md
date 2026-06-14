# transport.tenant-routing

- **ID**: `transport.tenant-routing`
- **Name**: Tenant routing strategy
- **Maturity**: GA
- **Summary**: Optional strategy interface that resolves publish route and lease filter from tenant metadata.

## What it does

`ITenantRoutingStrategy` lets dispatch components translate tenant context into routing decisions:

- `ResolveDestination` picks outbound route from tenant id, contract name, and topic hint
- `ResolveLeaseFilter` maps processor tenant scope to lease filtering

Transport modules do not call this interface directly. Dispatch adapters consume it when present.

## Public surface

| API | Role |
| --- | --- |
| `ITenantRoutingStrategy.ResolveDestination(string? tenantId, string contractName, string? topic)` | Computes publish route |
| `ITenantRoutingStrategy.ResolveLeaseFilter(string? tenantId)` | Computes lease filter value |

## Packages

- `LiteBus.Transport.Abstractions`
- Used by `LiteBus.Inbox.Dispatch` and `LiteBus.Outbox.Dispatch`

## Requires

- `transport.publish-consume-contracts`
- `transport.canonical-headers` (`tenant-id` propagation)

## Invariants

- Strategy is optional; default routing remains active when absent.
- Tenant metadata can still flow through canonical headers without strategy customization.

## Non-goals

- Automatic tenant discovery from host context.
- Per-tenant broker client pools in transport modules.
- Hard multi-tenant isolation policy at transport layer.

## Observability

- No dedicated tenant-routing meter or activity.
- Tenant metadata may appear indirectly in mapped headers and consume correlations.

## Test coverage

### Covered

No dedicated tests in `LiteBus.Transport.UnitTests`, `LiteBus.Transport.IntegrationTests`, or `LiteBus.Durable.IntegrationTests` target `ITenantRoutingStrategy`.

### Untested

- Dispatch integration that asserts route changes from `ResolveDestination`.
- Lease filtering behavior through `ResolveLeaseFilter` in multi-tenant processor hosts.

### Out-of-scope

- Host-context tenant resolution.
- Storage-side tenant partition policy.

## Deep docs

- [Architecture.md](../../Architecture.md)
- [dispatch.transport-core](../dispatch/transport-core.md)
