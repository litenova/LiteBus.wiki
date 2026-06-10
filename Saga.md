# Saga (Extension tier)

**Production tier: Extension**

LiteBus saga support provides **correlated state persistence around inbox command dispatch**. It is a process-manager pattern: handlers mutate durable state keyed by `CorrelationId` while the inbox processor delivers commands at-least-once.

Saga is **not** a full workflow engine. There is no built-in scheduler, timeout framework, compensation DSL, or outbox-driven choreography.

## What it is

- A processor hook (`SagaProcessorHook`) that loads saga state before dispatch and saves or completes it after successful dispatch.
- Handler access through injected `ISagaContext` (`GetState`, `SetState`, `Complete`).
- State keyed by `SagaCorrelation` (`CorrelationId` + contract name as `SagaType`).
- Default in-memory store for development; optional PostgreSQL persistence for production.

## What it is not

| Not included | Use instead |
| --- | --- |
| `ISagaHandler<TCommand, TState>` (removed in v6.0) | `ICommandHandler<TCommand>` + `ISagaContext` |
| Outbox or event-driven saga | Inbox commands only |
| EF Core saga storage | PostgreSQL or custom `ISagaStore` |
| Saga scheduler / timeouts | Application timers or external orchestration |
| Built-in compensation framework | Handler logic and idempotent side effects |

## Packages to install

| Package | Role |
| --- | --- |
| `LiteBus.Saga` | Core saga store, processor hook, `MapState` builder |
| `LiteBus.Saga.InboxIntegration` | `EnableSaga()` on `InboxModuleBuilder` |
| `LiteBus.Saga.Storage.PostgreSql` | Optional PostgreSQL `ISagaStore` (production) |

Reference inbox, command module, and storage packages as usual. See [Dependency Graph](Dependency-Graph.md) for layer rules.

## Registration

Enable saga on the inbox module builder. Map each state type to the contract name used by correlated commands:

```csharp
builder.Modules.AddInboxModule(inbox =>
{
    inbox.Contracts.Register<AdvanceOrderSagaCommand>("orders.saga.advance", 1);
    inbox.UseInMemoryStorage();
    inbox.UseCommandInboxDispatcher();
    inbox.EnableInboxProcessor();

    // Default: InMemorySagaStore when no other store is registered.
    inbox.EnableSaga(registry => registry.MapState<OrderSagaState>("orders.saga.advance"));

    // Production: PostgreSQL saga storage (requires LiteBus.Saga.Storage.PostgreSql).
    // inbox.UsePostgreSqlSagaStorage(pg =>
    // {
    //     pg.UseConnectionString(connectionString);
    //     pg.UseOptions(new PostgreSqlSagaStoreOptions { SchemaName = "litebus", TableName = "saga_state" });
    // });
});
```

Register command handlers normally through `AddCommandModule`. Saga handlers are standard `ICommandHandler<TCommand>` implementations.

## Handler pattern

Inject `ISagaContext` and mutate state during dispatch:

```csharp
public sealed class AdvanceOrderSagaCommandHandler : ICommandHandler<AdvanceOrderSagaCommand>
{
    private readonly ISagaContext _sagaContext;

    public AdvanceOrderSagaCommandHandler(ISagaContext sagaContext) => _sagaContext = sagaContext;

    public Task HandleAsync(AdvanceOrderSagaCommand command, CancellationToken cancellationToken = default)
    {
        if (!_sagaContext.IsActive)
        {
            return Task.CompletedTask;
        }

        var state = _sagaContext.GetState<OrderSagaState>();
        state.Step++;
        _sagaContext.SetState(state);
        return Task.CompletedTask;
    }
}
```

Call `Complete()` when the workflow reaches a terminal business state. The hook marks the saga instance completed after dispatch succeeds.

## Correlation

`InboxOptions.CorrelationId` is **required** for saga state load and save. The hook uses the envelope `ContractName` as `SagaType` and looks up the mapped state type via `MapState<TState>(contractName)`.

```csharp
await inbox.AcceptAsync(
    new AdvanceOrderSagaCommand(orderId),
    new InboxOptions { CorrelationId = correlationId });
```

Messages without `CorrelationId` dispatch normally but skip saga scope (`ISagaContext.IsActive` is false).

## Failure semantics

| Scenario | Behavior |
| --- | --- |
| Handler throws | Dispatch fails; saga state is **not** saved for that attempt |
| Handler succeeds, `SetState` called | State persisted with optimistic concurrency (`SagaConcurrencyException` on conflict) |
| At-least-once redelivery | Handlers must be **idempotent**; reload state with `GetState` before mutating |
| Completed saga | Further correlated messages dispatch without active saga scope |

## Options reference

| Type | Package | Notes |
| --- | --- | --- |
| `SagaModuleBuilder.MapState<TState>(string)` | `LiteBus.Saga` | Maps contract name to CLR state type; parameterless constructor required |
| `InboxModuleBuilder.EnableSaga(Action<SagaModuleBuilder>?)` | `LiteBus.Saga.InboxIntegration` | Registers hook and default in-memory store |
| `InboxModuleBuilder.UsePostgreSqlSagaStorage(...)` | `LiteBus.Saga.Storage.PostgreSql` | Replaces default store; schema v1 via `PostgreSqlSagaSchema` |
| `PostgreSqlSagaStoreOptions` | `LiteBus.Saga.Storage.PostgreSql` | `SchemaName`, `TableName`, schema startup flags |

Inbox processor options (`BatchSize`, `LeaseDuration`, and similar) apply unchanged. See [Inbox](Inbox.md).

## Limits

| Area | v6 scope |
| --- | --- |
| Trigger | Inbox command dispatch only |
| Storage | InMemory (default), PostgreSQL (shipped), custom `ISagaStore` |
| Handler API | `ISagaContext` injection only |
| Orchestration | Application-owned multi-step logic in handlers |
| Outbox / events | Not integrated with saga hook |

## Operations

Monitor inbox processor metrics and saga row growth when using PostgreSQL storage. Stuck `Processing` inbox rows follow standard inbox runbook procedures ([Inbox](Inbox.md), [Production Runbook](Production-Runbook.md) when available).

For optimistic concurrency failures (`SagaConcurrencyException`), retry the inbox message or reconcile state manually. Concurrent workers on the same correlation are tested in PostgreSQL integration tests.

## Tests

Reference implementations and proof of behavior:

| Test | Proves |
| --- | --- |
| [`SagaProcessorHookTests`](tests/LiteBus.Saga.UnitTests/SagaProcessorHookTests.cs) | InMemory load/save around dispatch |
| [`PostgreSqlSagaInboxEndToEndTests`](tests/LiteBus.Storage.PostgreSql.IntegrationTests/PostgreSqlSagaInboxEndToEndTests.cs) | PostgreSQL persistence after `EnableSaga` |
| [`PostgreSqlSagaOrchestrationDepthTests`](tests/LiteBus.Storage.PostgreSql.IntegrationTests/PostgreSqlSagaOrchestrationDepthTests.cs) | Multi-step workflow, compensation, concurrency |
| [`LiteBusV6CompositionSmokeTests`](tests/LiteBus.Composition.UnitTests/LiteBusV6CompositionSmokeTests.cs) | Sample composition with InMemory saga |

## See also

- [Cookbook: Inbox saga with PostgreSQL](Cookbook-and-Scenarios.md) (recipe section)
- [LiteBus.Samples.V6](../samples/LiteBus.Samples.V6/LiteBusV6Composition.cs) — InMemory saga demo
- [Architecture](Architecture.md) — `IProcessorEnvelopeHook` orchestration model
