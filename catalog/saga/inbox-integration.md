# Inbox saga integration

- **ID**: `saga.inbox-integration`
- **Name**: Inbox saga integration
- **Maturity**: Extension
- **Summary**: Registers saga modules, processor hook, default store, and command scope support on the inbox module builder.

## What it does

`InboxModuleBuilder.EnableSaga(configure?)` is the single entry point for inbox-hosted saga. It registers `SagaModule` (hook, execution context, state registry, default in-memory store unless overridden) and `SagaInboxCommandScopeModule` (command pre-handler for scope re-attach).

Saga integrates as a child module of inbox configuration, preserving layer rules: saga core does not reference inbox abstractions on public surfaces; the integration package bridges builders.

Optional PostgreSQL storage replaces the default store via `UsePostgreSqlSagaStorage()` (see `saga.postgresql-storage`).

## Public surface

### `InboxModuleBuilder.EnableSaga`

Single compose-time entry point on the inbox module builder. Registers `SagaModule` with optional `SagaModuleBuilder` callback, then `SagaInboxCommandScopeModule`. Returns the inbox builder for chaining. No top-level `IModuleRegistry` shortcut exists.

### `InboxModuleBuilder.UsePostgreSqlSagaStorage`

Optional follow-on call replacing default in-memory store with PostgreSQL adapter. Sets `SagaStoreRegisteredMarker` so `SagaModule` skips default store registration. See `saga.postgresql-storage`.

### Transitive registrations

`EnableSaga()` wires: `SagaProcessorHook` as `IProcessorEnvelopeHook`, singleton `SagaExecutionContext` as `ISagaContext`, `ISagaStateTypeRegistry`, default `InMemorySagaStore` (unless overridden), and `SagaInboxCommandScopePreHandler` via command module message registry.

## Packages

- `LiteBus.Saga.InboxIntegration`
- `LiteBus.Saga` (transitive via module registration)
- `LiteBus.Saga.Storage.PostgreSql` (optional)

## Requires

- Inbox module with processor enabled (`inbox.*` axis)
- Command module for handler dispatch
- `saga.state-registration` (configure callback)

## Invariants

- `EnableSaga()` must be called on the inbox module builder; there is no top-level registry shortcut.
- Default `ISagaStore` is `InMemorySagaStore` until `UsePostgreSqlSagaStorage` sets `SagaStoreRegisteredMarker`.
- Inbox processor options (`BatchSize`, `LeaseDuration`, `DispatcherConcurrency`, and similar) apply unchanged.

## Non-goals

- Does not enable saga on outbox processors.
- Does not register inbox storage or dispatch (application composes those separately).
- Does not wire saga to ingress transports directly (correlation must be on accepted inbox items).

## Observability

Uses inbox processor observability; no separate manifest entry or meter for `EnableSaga()`.

**What to use instead**

- `LiteBusHostManifest` lists inbox processor background service (unchanged by saga).
- Inbox processor counters for dispatch outcomes.
- Composition smoke tests to verify `ISagaStore` and `ISagaContext` resolve from DI.

## Deep docs

- [Saga — Registration](../../Saga.md)
- [Architecture — Saga orchestration](../../Architecture.md)
- [Roadmap — Saga orchestration (implemented)](../../Roadmap.md)

## Test coverage

### Covered use cases

#### `PostgreSqlSagaInboxEndToEndTests.ProcessPendingAsync_with_EnableSaga_should_persist_state_in_postgresql`

- **Use case**: `EnableSaga` with PostgreSQL storage persists state after inbox dispatch.
- **Test kind**: Integration
- **Description**: Full `AddLiteBus` with inbox PostgreSQL storage, in-process dispatch, `EnableSaga`, and `UsePostgreSqlSagaStorage`.
- **Behavior**: Correlated accept and processor pass.
- **Expected outcome**: Saga instance loaded from PostgreSQL store.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_two_workflow_steps_should_advance_single_saga_instance`

- **Use case**: `EnableSaga` wiring supports multi-step workflows with durable storage.
- **Test kind**: Integration
- **Description**: Shared saga test provider built via `EnableSaga` callback.
- **Behavior**: Two correlated accepts, two processor passes.
- **Expected outcome**: Single saga row at version 2.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_when_capture_fails_compensation_should_restore_prior_saga_state`

- **Use case**: Integration composition survives handler failure and compensation paths.
- **Test kind**: Integration
- **Description**: Same `EnableSaga` provider as depth tests.
- **Behavior**: Failure then compensation correlated commands.
- **Expected outcome**: Saga state rolled back and compensated.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_parallel_workers_should_preserve_single_saga_version_increment`

- **Use case**: `EnableSaga` registers hook and store for concurrent processor scenarios.
- **Test kind**: Integration
- **Description**: Parallel processors against shared `EnableSaga` composition.
- **Behavior**: Racing increment commands on one correlation.
- **Expected outcome**: Bounded version increment; single saga row.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `LiteBusV6CompositionSmokeTests.AddLiteBusV6_ShouldRegisterCoreServicesAndHostedProcessors`

- **Use case**: Sample composition registers saga services alongside inbox/outbox processors.
- **Test kind**: Composition
- **Description**: `AddLiteBusV6` resolves `ISagaStore` and `ISagaContext`.
- **Behavior**: DI service resolution after module build.
- **Expected outcome**: Saga services non-null; manifest lists processor background services.
- **Remarks**: `tests/LiteBus.Composition.UnitTests`.

#### `LiteBusV6CompositionSmokeTests.AddLiteBusV6_ShouldPersistSagaStateAcrossCorrelatedCommands`

- **Use case**: Sample `EnableSaga` configuration persists in-memory saga state.
- **Test kind**: Composition
- **Description**: Sample v6 host with default in-memory saga store.
- **Behavior**: Two correlated commands processed.
- **Expected outcome**: `Step == 2`.
- **Remarks**: `tests/LiteBus.Composition.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| `EnableSaga()` without PostgreSQL registers default in-memory store explicitly | Yes | Composition uses sample wiring; no isolated assert on store type | Unit | Low |
| Calling `EnableSaga()` twice throws or replaces registration | Yes | Not tested | Unit | Low |
| `EnableSaga()` without configure callback uses empty registry | Yes | Implicit in tests with callback only | Unit | Low |

### Out-of-scope use cases

- `EnableSaga()` on outbox module.
- Ingress transport wiring without inbox accept.
- Outbox saga integration.
