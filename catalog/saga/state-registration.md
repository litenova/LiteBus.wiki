# Saga state type registration

- **ID**: `saga.state-registration`
- **Name**: Saga state type registration
- **Maturity**: Extension
- **Summary**: Maps saga definition identifiers and message contract names to CLR state types at module configuration time.

## What it does

`SagaModuleBuilder` collects saga configuration inside the `EnableSaga()` callback. `DefineState<TState>(sagaDefinitionId)` registers a state POCO for a stable workflow partition. `MapContract(contractName, sagaDefinitionId)` links inbox message contract names to that definition so multiple commands can share one saga row. `MapState<TState>(contractName)` is sugar for single-contract workflows where definition id equals contract name.

The collected registry implements `ISagaStateTypeRegistry` and resolves definition ids from contract names at runtime in `SagaProcessorHook`.

Applications own state POCOs and completion rules; LiteBus does not generate state types.

## Public surface

### `SagaModuleBuilder.DefineState<TState>`

Registers a state POCO for one stable saga definition identifier stored in durable rows. Chain inside `EnableSaga(configure => …)`.

### `SagaModuleBuilder.MapContract`

Maps one inbox message contract name to an existing saga definition id. Use when multiple commands share one saga instance row.

### `SagaModuleBuilder.MapState<TState>`

Sugar for single-contract workflows: registers state type and uses contract name as definition id. Equivalent to `DefineState<TState>(contractName)` without separate mapping.

### `ISagaStateTypeRegistry.RegisterStateType<TState>`

Runtime registry API (populated at module build from builder). Associates definition id with CLR state type.

### `ISagaStateTypeRegistry.MapContract`

Runtime contract-to-definition mapping. Contract names must match inbox contract registry entries.

### `ISagaStateTypeRegistry.ResolveDefinitionId`

Returns saga definition id for envelope `ContractName`, or null when unmapped (hook no-ops).

### `ISagaStateTypeRegistry.ResolveStateType`

Returns CLR state type for definition id, or null when unknown.

## Packages

- `LiteBus.Saga`
- `LiteBus.Saga.Abstractions`

## Requires

- `saga.inbox-integration` (`EnableSaga` configure callback)
- Inbox message contract registration for mapped contract names

## Invariants

- Contract names must match `IProcessorEnvelope.ContractName` / inbox contract registry entries.
- Unmapped contracts dispatch without saga scope.
- State types require public parameterless constructors for activation and deserialization.

## Non-goals

- Does not register command handlers (command module owns handler registration).
- Does not validate at compile time that every saga command is mapped (see analyzers axis for durable contract rules).
- Does not version saga state schema (application migration logic).

## Observability

None at registration time. Misconfigured mappings surface at runtime as inactive saga scope (`ISagaContext.IsActive == false`) with no dedicated diagnostic.

**What to use instead**

- Integration tests asserting saga rows exist after correlated dispatch.
- Analyzer rules for durable contract registration (`analyzers.*` axis).

## Deep docs

- [Saga — Registration](../../Saga.md)
- [Saga — Options reference](../../Saga.md)

## Test coverage

### Covered use cases

#### `SagaProcessorHookTests.StateTypeRegistry_ShouldResolveProcessOrderContract`

- **Use case**: Registry resolves definition id and state type for a mapped contract name.
- **Test kind**: Unit
- **Description**: Direct `SagaStateTypeRegistry` with `RegisterStateType<OrderSagaState>("process-order")`.
- **Behavior**: `ResolveDefinitionId` and `ResolveStateType` for `process-order`.
- **Expected outcome**: Definition id `process-order`; state type `OrderSagaState`.
- **Remarks**: `tests/LiteBus.Saga.UnitTests`.

#### `PostgreSqlSagaInboxEndToEndTests.ProcessPendingAsync_with_EnableSaga_should_persist_state_in_postgresql`

- **Use case**: `MapState<TState>` registration in `EnableSaga` callback drives hook resolution at runtime.
- **Test kind**: Integration
- **Description**: `registry.MapState<OrderSagaState>("orders.saga.advance")` in test composition.
- **Behavior**: Correlated dispatch on mapped contract.
- **Expected outcome**: Saga row persisted with correct definition id.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `PostgreSqlSagaOrchestrationDepthTests.ProcessPendingAsync_two_workflow_steps_should_advance_single_saga_instance`

- **Use case**: Multiple contracts can map to one saga definition when using shared workflow id.
- **Test kind**: Integration
- **Description**: Workflow test support registers order workflow contract mapping.
- **Behavior**: Two different command payloads, same correlation and definition.
- **Expected outcome**: Single saga row advanced through both steps.
- **Remarks**: `tests/LiteBus.Storage.PostgreSql.IntegrationTests`.

#### `LiteBusV6CompositionSmokeTests.AddLiteBusV6_ShouldPersistSagaStateAcrossCorrelatedCommands`

- **Use case**: Sample composition registers saga state mapping via `EnableSaga`.
- **Test kind**: Composition
- **Description**: Sample v6 inbox module builder configuration.
- **Behavior**: Correlated commands on registered contract.
- **Expected outcome**: State persisted under sample definition id.
- **Remarks**: `tests/LiteBus.Composition.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| `DefineState` plus `MapContract` for multiple contracts sharing one definition id | Yes | Depth tests use workflow support; explicit multi-contract map not isolated | Unit | Low |
| Unmapped contract dispatches without saga scope | Yes | Passing tests assume mapping; no negative test | Unit | Medium |
| Unknown definition id returns null from `ResolveStateType` | Yes | Not tested in isolation | Unit | Low |

### Out-of-scope use cases

- Compile-time saga mapping validation (analyzers axis).
- Automatic state type code generation.
- Schema versioning for state POCOs.
