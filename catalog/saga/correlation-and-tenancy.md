# Correlation and tenancy

- **ID**: `saga.correlation-and-tenancy`
- **Name**: Correlation and tenancy
- **Maturity**: Extension
- **Summary**: Keys saga instances by inbox correlation id, saga definition id, and optional tenant id.

## What it does

`SagaCorrelation` identifies one saga instance in durable storage. `CorrelationId` typically matches the inbox envelope trace correlation so related commands converge on one row. `SagaDefinitionId` partitions workflows when multiple message contracts share state. `TenantId` scopes rows in multi-tenant hosts and is part of the storage primary key when present.

`SagaProcessorHook` builds correlation from `IProcessorEnvelope.CorrelationId`, resolved saga definition id, and envelope `TenantId`. Accept paths supply correlation through `InboxAcceptMetadata.Trace` (for example `MessageTrace.Correlated`) and optional `InboxAcceptMetadata.Tenant`.

Messages without correlation dispatch normally but skip saga scope (`ISagaContext.IsActive` is false).

## Public surface

### `SagaCorrelation`

Value object with `CorrelationId`, `SagaDefinitionId`, and optional `TenantId`. Passed to `ISagaStore` operations and exposed on `ISagaContext.Correlation` when active.

### Inbox accept: `InboxAcceptMetadata.Trace`

Supply `MessageTrace.Correlated(correlationId)` so envelope correlation flows to saga hook. Required for saga participation.

### Inbox accept: `InboxAcceptMetadata.Tenant`

Optional tenant scope on accept. Must match on subsequent correlated accepts for the same workflow row when using tenant-isolated storage.

### Internal: `SagaCorrelationKey.BuildStorageKey`

Constructs store dictionary or SQL primary key from correlation fields. Shared by in-memory and PostgreSQL stores.

## Packages

- `LiteBus.Saga.Abstractions`
- `LiteBus.Saga` (key construction)

## Requires

- Inbox accept with correlated trace metadata for saga participation
- `saga.state-registration` (definition id resolution)

## Invariants

- Empty or whitespace correlation id disables saga for that dispatch.
- Tenant id on accept metadata must match tenant id on subsequent correlated accepts for the same workflow row.
- Completed saga instances ignore further correlated scope activation.

## Non-goals

- Does not generate correlation ids (application or accept path supplies them).
- Does not enforce causation chains (`CausationId` on envelope is not part of saga primary key).
- Does not isolate tenants without explicit tenant metadata on envelopes.

## Observability

None specific to correlation construction.

**What to use instead**

- Inbox accept logging with correlation and tenant ids at application edge.
- Tenant-scoped inbox metrics when tenant isolation is enabled on storage (durable-core axis).
- Store `QueryAsync` filtered by `CorrelationId` or `TenantId` for support tooling.

## Deep docs

- [Saga — Correlation and tenancy](../../Saga.md)

## Test coverage

### Covered use cases

#### `SagaProcessorHookTests.ProcessPendingAsync_PersistsSagaStateAfterSuccessfulDispatch`

- **Use case**: Correlated accept converges handler mutations on one saga instance keyed by correlation id.
- **Test kind**: Unit
- **Description**: Accept with `MessageTrace.Correlated("order-42")`.
- **Behavior**: Single dispatch; correlation matches store load key.
- **Expected outcome**: Row keyed by `order-42` and `process-order` definition.
- **Remarks**: `tests/LiteBus.Saga.UnitTests`.

#### `PostgreSqlSagaInboxEndToEndTests.ProcessPendingAsync_with_EnableSaga_should_persist_state_in_postgresql`

- **Use case**: Correlation from accept metadata flows through hook to PostgreSQL primary key.
- **Test kind**: Integration
- **Description**: Correlation id `order-9001` on accept.
- **Behavior**: Load by `SagaCorrelation` after dispatch.
- **Expected outcome**: Matching PostgreSQL row.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_two_workflow_steps_should_advance_single_saga_instance`

- **Use case**: Two accepts with same correlation id advance one saga row.
- **Test kind**: Integration
- **Description**: Random correlation reused across reserve and capture accepts.
- **Behavior**: Hook rebuilds same correlation on each dispatch.
- **Expected outcome**: Single row; version 2.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `LiteBusV6CompositionSmokeTests.AddLiteBusV6_ShouldPersistSagaStateAcrossCorrelatedCommands`

- **Use case**: Sample composition correlates multiple commands on one saga instance.
- **Test kind**: Composition
- **Description**: Fixed correlation id on two accepts.
- **Behavior**: Shared correlation across two processor passes.
- **Expected outcome**: `Step == 2` on one instance.
- **Remarks**: `tests/LiteBus.Composition.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Tenant-scoped saga rows via `TenantScope.Isolated` on accept | Yes | All tests use null tenant | Integration | Medium |
| Missing correlation disables saga scope (`IsActive == false`) | Yes | No negative test | Unit | Medium |
| Mismatched tenant on subsequent accept creates separate row | Yes | Not tested | Integration | Low |

### Out-of-scope use cases

- Automatic correlation id generation.
- `CausationId` in saga primary key.
- Cross-tenant saga instance merging.
