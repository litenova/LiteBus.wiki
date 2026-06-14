# Tenant scoping

**ID:** `durable-core.tenant-scoping`  
**Maturity:** GA

## Summary

Carry tenant metadata on durable envelopes to support tenant-isolated idempotency, filtering, leasing, and transport routing.

## What it does

Envelope metadata includes `TenantScope` variants. Writers persist tenant ids with each row. Stores and processors can filter by tenant partition. Transport dispatchers and ingress mappers propagate tenant headers. Idempotency uniqueness is scoped per tenant.

## Public surface

### Consumer contracts

- **`TenantScope.Unscoped`**: Default for single-tenant or tenant-agnostic flows.
- **`TenantScope.Isolated(string TenantId)`**: Explicit tenant partition marker.
- **`InboxAcceptMetadata.Tenant` / `OutboxEnqueueMetadata.Tenant`**: Per-message tenant metadata.
- **`ProcessorOptions.TenantId`**: Optional per-processor lease filter for tenant-specific workers.

### Invocation

- Set tenant metadata on accept/enqueue items.
- Use tenant-scoped idempotency keys for duplicate suppression inside a tenant partition.
- Use manager filters and processor tenant options for tenant-specific operations.

### Registration

- No extra module registration is required; tenant fields are part of core metadata.
- Transport ingress may map tenant from trusted application headers when configured.

### Configuration

- Ingress option `TrustApplicationHeaders` controls whether `litebus-tenant-id` is honored from the wire.
- Processor option `TenantId` constrains leasing to one tenant.
- Transport routing strategies can use tenant metadata to compute destination.

### Extension points

- `ITenantRoutingStrategy` in transport adapters for tenant-aware destination routing.
- Custom stores can extend tenant-aware querying and retention semantics.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Messaging.Abstractions` | `TenantScope` and related durable metadata types |
| `LiteBus.Inbox.Abstractions`, `LiteBus.Outbox.Abstractions` | Tenant fields on accept/enqueue metadata |
| `LiteBus.Inbox.Ingress` | Tenant header mapping on intake |
| `LiteBus.Transport` | Tenant-aware publish routing |

## Requires

- Tenant metadata supplied by application or trusted ingress mapping.
- Store support for tenant fields (all built-in durable stores).

## Invariants

- Idempotency uniqueness is tenant-scoped.
- Null or whitespace tenant normalizes to the unscoped partition behavior in stores.
- Tenant filter on processors only affects leasing, not message persistence.

## Non-goals

- Built-in tenant authorization rules.
- Automatic tenant derivation from authentication context.
- Cross-tenant deduplication with shared idempotency namespace.

## Observability

No dedicated tenant metric exists in durable core.

### Indirect tenant signals

- Queue depth and processor counters can be segmented by tenant through manager query APIs.
- Transport metrics include broker-level tags, while tenant routing decisions are visible through application logs and routing outcomes.

## Deep docs

- [Inbox](../../Inbox.md)
- [Outbox](../../Outbox.md)
- [Architecture](../../Architecture.md)

## Test coverage

### Consolidated test projects

- `LiteBus.Inbox.UnitTests`
- `LiteBus.Outbox.UnitTests`
- `LiteBus.Storage.IntegrationTests`
- `LiteBus.Durable.IntegrationTests`

### Covered use cases

- Tenant metadata persistence on inbox and outbox envelopes.
- Tenant-scoped idempotency behavior for duplicate keys.
- Tenant filter behavior in lease queries and processor options.
- Tenant propagation through transport header mapping.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Mixed-tenant high-concurrency fairness across many processor instances | Yes | Existing tests validate filtering, not throughput fairness characteristics | Integration | Low |

### Out-of-scope use cases

- Centralized tenant policy enforcement service.
# Tenant scoping

**ID:** `durable-core.tenant-scoping`  
**Maturity:** GA

## Summary

Isolate durable rows and processor leasing by tenant metadata on accept, enqueue, ingress, and processor options.

## What it does

`InboxAcceptMetadata.Tenant` and `OutboxEnqueueMetadata.Tenant` persist tenant identifiers with envelopes. Idempotency keys are scoped per tenant. Storage implementations filter lease queries when processor `TenantId` is set. Transport dispatch adapters may use `ITenantRoutingStrategy` to resolve broker destinations from tenant metadata. Ingress reads `litebus-tenant-id` header only when `TrustApplicationHeaders` is true.

## Public surface

### Consumer contracts

- **`TenantScope`**: Discriminated tenant metadata (`Unscoped`, `Isolated(string tenantId)`). Default is single-tenant unscoped partition.
- **`InboxAcceptMetadata.Tenant` / `OutboxEnqueueMetadata.Tenant`**: Persisted tenant on writer metadata records.
- **`InboxEnvelope.TenantId` / `OutboxEnvelope.TenantId`**: Stored tenant column on envelope rows (empty string when unscoped).
- **`InboxMessageFilter.TenantId` / `OutboxMessageFilter.TenantId`**: Operator query and purge predicate.

### Writer invocation

- **`InboxAcceptItem.WithTenant(string tenantId)`**: Convenience helper setting `TenantScope.Isolated` on accept metadata.
- **`OutboxEnqueueItem` metadata**: Compose `Tenant = new TenantScope.Isolated(tenantId)` on enqueue items.
- **`InboxAcceptMetadata.Immediate` / outbox defaults**: Start from unscoped tenant unless overridden.

### Processor leasing

- **`ProcessorOptions.TenantId` / `InboxProcessorOptions.TenantId` / `OutboxProcessorOptions.TenantId`**: When set, limits lease queries to one tenant partition for that worker instance.
- **`InboxLeaseRequest.TenantId` / outbox lease request**: Store-level filter applied during `LeasePendingAsync`.

Configure via **`UseProcessorOptions`** on the inbox or outbox module builder.

### Transport routing

- **`ITenantRoutingStrategy.ResolveDestination(tenantId, contractName, topic)`**: Maps tenant plus contract to broker destination for publish/dispatch adapters.
- **`ITenantRoutingStrategy.ResolveLeaseFilter(tenantId)`**: Maps processor-configured tenant to store lease filter (null leases all tenants).

Register strategy in DI; transport dispatch modules resolve it optionally.

### Ingress propagation

- Header **`litebus-tenant-id`**: Mapped to `TenantScope.Isolated` when ingress binding **`TrustApplicationHeaders`** is true.
- Untrusted bindings ignore application-supplied tenant headers.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Messaging.Abstractions` | `TenantScope` |
| `LiteBus.Inbox.Abstractions`, `LiteBus.Outbox.Abstractions` | Metadata and filters |
| `LiteBus.Transport.Abstractions` | `ITenantRoutingStrategy` |
| Storage and transport adapter packages | Filter and routing implementation |

## Requires

- Consistent tenant id format across writers and processors
- Trusted ingress configuration when accepting application tenant headers
- Processor-per-tenant or filtered leasing for strict isolation workloads

## Invariants

- Null or whitespace tenant normalizes to empty string (shared unscoped partition)
- Same idempotency key string under different tenants creates independent rows
- Tenant filter on processor affects leasing only for that worker instance
- Tenant metadata persisted separately from payload

## Non-goals

- Automatic tenant discovery from HTTP context (application maps to metadata)
- Row-level security inside LiteBus stores (database RLS is application/DB concern)
- Cross-tenant dead-letter replay without explicit operator action

## Observability

No dedicated tenant dimension on inbox or outbox meters. Tenant isolation is operational and query-driven.

### Management and query filters

| Surface | Tenant support | Operational note |
| --- | --- | --- |
| `IInboxManager.QueryAsync` / `PurgeAsync` | `InboxMessageFilter.TenantId` | Slice dashboards and purge by tenant without raw SQL |
| `IOutboxManager.QueryAsync` / `PurgeAsync` | `OutboxMessageFilter.TenantId` | Same for outbox rows |
| HTTP `GET /messages` | Query binding maps `tenantId` parameter | Requires management endpoint registration |

Compare per-tenant pending depth by filtering status counts or querying pending rows per tenant id.

### Transport signals (adapter-specific)

| Signal | Role |
| --- | --- |
| `ITenantRoutingStrategy.ResolveDestination` | Broker destination may vary per tenant; log destination in transport publish activities |
| Transport envelope headers | `TransportHeaders.TenantId` may propagate on wire when adapters map envelope tenant |
| `litebus.transport.*` metrics | No standard tenant tag on public transport instruments; adapter logs may include route |

### Processor leasing

When **`ProcessorOptions.TenantId`** is set, lease batches exclude other tenants. Observable queue depth gauges remain global unless you run per-tenant processor instances and filter management queries.

### Registration checklist

1. Map HTTP or broker context to **`TenantScope.Isolated`** at application edge.
2. Set processor **`TenantId`** when deploying dedicated workers per tenant.
3. Register **`ITenantRoutingStrategy`** when broker destinations differ by tenant.
4. Enable trusted ingress headers only on authenticated ingress bindings.

## Deep docs

- [Security and tenancy](../../Security-and-Tenancy.md)
- [Inbox](../../Inbox.md) (ingress tenant headers)
- [Architecture](../../Architecture.md)

## Test coverage

### Covered use cases

#### `InboxStoreContractTests.LeasePendingAsync_WhenTenantFilterDoesNotMatchStoredTenant_ShouldNotLeaseRow`

- **Use case**: When lease request tenant filter does not match stored tenant, the row is not leased.
- **Test kind**: Contract
- **Description**: Cross-tenant lease isolation on inbox stores.
- **Behavior**: Pending row for tenant A; lease with tenant B filter.
- **Expected outcome**: Empty lease batch.
- **Remarks**: Shared inbox store contract suite (`LiteBus.Storage.Testing`)

#### `InboxStoreContractTests.QueryAsync_WhenTenantFilterDoesNotMatchStoredTenant_ShouldExcludeOtherTenantRows`

- **Use case**: When query filter tenant does not match stored rows, other tenants are excluded.
- **Test kind**: Contract
- **Description**: Cross-tenant query isolation on inbox stores.
- **Behavior**: Rows for multiple tenants; query with single-tenant filter.
- **Expected outcome**: Only matching tenant rows returned.
- **Remarks**: Shared inbox store contract suite (`LiteBus.Storage.Testing`)

#### `OutboxStoreContractTests.LeasePendingAsync_WhenTenantFilterDoesNotMatchStoredTenant_ShouldNotLeaseRow`

- **Use case**: When outbox lease tenant filter does not match stored tenant, the row is not leased.
- **Test kind**: Contract
- **Description**: Cross-tenant lease isolation on outbox stores.
- **Behavior**: Pending row for tenant A; lease with tenant B filter.
- **Expected outcome**: Empty lease batch.
- **Remarks**: Shared outbox store contract suite (`LiteBus.Storage.Testing`)

#### `OutboxStoreContractTests.QueryAsync_WhenTenantFilterDoesNotMatchStoredTenant_ShouldExcludeOtherTenantRows`

- **Use case**: When outbox query tenant filter does not match stored rows, other tenants are excluded.
- **Test kind**: Contract
- **Description**: Cross-tenant query isolation on outbox stores.
- **Behavior**: Rows for multiple tenants; query with single-tenant filter.
- **Expected outcome**: Only matching tenant rows returned.
- **Remarks**: Shared outbox store contract suite (`LiteBus.Storage.Testing`)

#### `TenantLeaseFilterTests.InboxLeaseRequest_FiltersByTenantId`

- **Use case**: When inbox processor options specify a tenant id, lease requests filter to that tenant partition.
- **Test kind**: Unit
- **Description**: `ProcessorOptions.TenantId` applied to inbox lease request construction.
- **Behavior**: Lease filter with configured tenant.
- **Expected outcome**: Only matching tenant rows are eligible for lease.
- **Remarks**: `tests/LiteBus.Enterprise.UnitTests`

#### `TenantLeaseFilterTests.OutboxLeaseRequest_FiltersByTenantId`

- **Use case**: When outbox processor options specify a tenant id, lease requests filter to that tenant partition.
- **Test kind**: Unit
- **Description**: Processor tenant filter on outbox lease path.
- **Behavior**: Outbox lease request with tenant id.
- **Expected outcome**: Scoped lease batch excludes other tenants.
- **Remarks**: `tests/LiteBus.Enterprise.UnitTests`

#### `TenantLeaseFilterTests.TenantRoutingStrategy_ResolveLeaseFilter_ReturnsConfiguredTenant`

- **Use case**: When a tenant routing strategy is configured, lease filter resolution returns the processor tenant.
- **Test kind**: Unit
- **Description**: Test double implementing `ITenantRoutingStrategy`.
- **Behavior**: `ResolveLeaseFilter` with configured tenant id.
- **Expected outcome**: Filter matches configured tenant.
- **Remarks**: `tests/LiteBus.Enterprise.UnitTests`

#### `InboxStoreContractTests.AddAsync_SameIdempotencyKeyDifferentTenants_ShouldPersistBoth`

- **Use case**: When the same idempotency key is used under different tenants, both rows persist independently.
- **Test kind**: Contract
- **Description**: Store append with tenant-scoped idempotency keys.
- **Behavior**: Two accepts differing only by tenant id.
- **Expected outcome**: Two independent envelope rows.
- **Remarks**: Shared inbox store contract suite

#### `InboxStoreContractTests.AddAsync_SameTenantSameIdempotencyKey_ShouldDedup`

- **Use case**: When the same tenant and idempotency key collide, the store deduplicates to one row.
- **Test kind**: Contract
- **Description**: Duplicate keyed accept within one tenant partition.
- **Behavior**: Second accept with same tenant and key.
- **Expected outcome**: Single row; dedup semantics apply.
- **Remarks**: Shared inbox store contract suite

#### `EfCoreOutboxStoreParityTests.LeasePendingAsync_FiltersByTenantId`

- **Use case**: When EF Core outbox store leases pending rows, tenant id on the lease request filters results.
- **Test kind**: Unit
- **Description**: EF outbox store with rows for multiple tenants.
- **Behavior**: `LeasePendingAsync` with tenant filter.
- **Expected outcome**: Only matching tenant messages leased.
- **Remarks**: EF Core outbox store parity tests

#### `InboxAcceptItemTests.WithTenant_should_apply_tenant_metadata`

- **Use case**: When `WithTenant` is called on an accept item, isolated tenant metadata is applied.
- **Test kind**: Unit
- **Description**: Accept item helper construction.
- **Behavior**: `InboxAcceptItem.WithTenant(tenantId)`.
- **Expected outcome**: Metadata carries `TenantScope.Isolated` with supplied id.
- **Remarks**: Inbox abstractions unit tests

#### `TransportInboxIngressMapperTests.ToInboxAcceptMetadata_ShouldMapOptionalHeadersWhenTrusted`

- **Use case**: When ingress trusts application headers, optional `litebus-tenant-id` maps to tenant metadata.
- **Test kind**: Unit
- **Description**: Ingress mapper with trusted binding and tenant header present.
- **Behavior**: `ToInboxAcceptMetadata` header mapping.
- **Expected outcome**: `InboxAcceptMetadata.Tenant` set to isolated scope.
- **Remarks**: Inbox ingress unit tests

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Dedicated processor instance per tenant E2E | Yes | Filter unit-tested; not full multi-host E2E | Integration | Medium |
| Tenant-aware AMQP routing strategy | Yes | Strategy interface tested; broker routing E2E limited | Integration | Low |
| Automatic tenant from HTTP context | No (by design) | Application maps to metadata | — | — |

### Out-of-scope use cases

- Automatic tenant discovery from HTTP context
- Database row-level security inside LiteBus stores
- Cross-tenant dead-letter replay without operator action
