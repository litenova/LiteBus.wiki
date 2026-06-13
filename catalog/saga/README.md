# Saga / orchestration capability catalog

LiteBus saga support is an **Extension tier** feature: correlated state persistence around **inbox command dispatch**. Handlers use standard `ICommandHandler<TCommand>` implementations plus injected `ISagaContext`. A processor hook loads state before dispatch and saves or completes it after successful dispatch.

Saga is **not** a full workflow or orchestration engine. There is no built-in scheduler, timeout framework, compensation DSL, outbox-driven choreography, or transactional inbox + saga commit in one database connection (v6.0).

## How it fits LiteBus

```text
Inbox accept (correlated command)
  -> inbox processor leases envelope
  -> IProcessorEnvelopeHook.BeforeDispatchAsync (load saga state)
  -> IProcessorEnvelopeHook.PrepareDispatchScopeAsync (re-attach scope)
  -> inbox dispatch (in-process command mediation)
  -> ICommandPreHandler re-attaches saga scope in nested DI scope
  -> handler mutates state via ISagaContext
  -> IProcessorEnvelopeHook.AfterDispatchAsync (save or complete saga)
  -> inbox terminal persistence (separate step)
```

Orchestration hooks live in `LiteBus.Orchestration.Abstractions` so saga core does not reference inbox types. Inbox integration registers hooks through `EnableSaga()`.

## Packages

| Package | Layer | Role |
| --- | --- | --- |
| `LiteBus.Orchestration.Abstractions` | 1 | `IProcessorEnvelopeHook`, `IProcessorEnvelope` |
| `LiteBus.Saga.Abstractions` | 1 | `ISagaStore`, `ISagaContext`, correlation and store value objects |
| `LiteBus.Saga` | 2 | `SagaProcessorHook`, `SagaExecutionContext`, in-memory store default |
| `LiteBus.Saga.InboxIntegration` | 4 | `EnableSaga()` on `InboxModuleBuilder` |
| `LiteBus.Saga.Storage.PostgreSql` | 4 | PostgreSQL `ISagaStore` |

## Capabilities

| ID | Name | Maturity |
| --- | --- | --- |
| [saga.processor-envelope-hooks](processor-envelope-hooks.md) | Processor envelope hooks | GA |
| [saga.processor-hook](processor-hook.md) | Saga processor hook | Extension |
| [saga.handler-context](handler-context.md) | Handler saga context | Extension |
| [saga.state-registration](state-registration.md) | Saga state type registration | Extension |
| [saga.inbox-integration](inbox-integration.md) | Inbox saga integration | Extension |
| [saga.inbox-command-scope](inbox-command-scope.md) | Inbox command scope re-attach | Extension |
| [saga.correlation-and-tenancy](correlation-and-tenancy.md) | Correlation and tenancy | Extension |
| [saga.store](store.md) | Saga store contract | Extension |
| [saga.in-memory-store](in-memory-store.md) | In-memory saga store | Extension |
| [saga.postgresql-storage](postgresql-storage.md) | PostgreSQL saga storage | Extension |
| [saga.optimistic-concurrency](optimistic-concurrency.md) | Optimistic concurrency | Extension |

## Test projects

| Project | Role |
| --- | --- |
| `LiteBus.Saga.UnitTests` | Hook, registry, in-memory store around `PipelinedInboxProcessor` |
| `LiteBus.Saga.Storage.PostgreSql.UnitTests` | PostgreSQL saga schema ensure and validate |
| `LiteBus.Storage.PostgreSql.IntegrationTests` | End-to-end inbox + saga + PostgreSQL (orchestration depth, connection ownership) |
| `LiteBus.Composition.UnitTests` | Sample v6 composition registers saga services and persists correlated state |

Each capability page includes **Public surface** (entry APIs and method roles), **Observability**, and **Test coverage** with per-test-method blocks (`#### \`TestMethod\``), plus **Untested** and **Out-of-scope** tables.

### Test method index (saga axis)

| Test method | Project | Primary capabilities |
| --- | --- | --- |
| `StateTypeRegistry_ShouldResolveProcessOrderContract` | `LiteBus.Saga.UnitTests` | state-registration |
| `AfterDispatch_WhenDirtyAndComplete_ThrowsInvalidOperationException` | `LiteBus.Saga.UnitTests` | processor-hook, in-memory-store |
| `ProcessPendingAsync_PersistsSagaStateAfterSuccessfulDispatch` | `LiteBus.Saga.UnitTests` | processor-envelope-hooks, processor-hook, handler-context, store, in-memory-store, inbox-command-scope |
| `EnsureAsync_ShouldCreateSagaSchema` | `LiteBus.Saga.Storage.PostgreSql.UnitTests` | postgresql-storage |
| `ProcessPendingAsync_with_EnableSaga_should_persist_state_in_postgresql` | `LiteBus.Storage.PostgreSql.IntegrationTests` | inbox-integration, postgresql-storage, correlation-and-tenancy |
| `ProcessPendingAsync_two_workflow_steps_should_advance_single_saga_instance` | `LiteBus.Storage.PostgreSql.IntegrationTests` | optimistic-concurrency, store, state-registration |
| `ProcessPendingAsync_when_capture_fails_compensation_should_restore_prior_saga_state` | `LiteBus.Storage.PostgreSql.IntegrationTests` | processor-hook, handler-context |
| `ProcessPendingAsync_parallel_workers_should_preserve_single_saga_version_increment` | `LiteBus.Storage.PostgreSql.IntegrationTests` | optimistic-concurrency, postgresql-storage |
| `SaveAndLoad_under_load_should_not_exhaust_connection_pool` | `LiteBus.Storage.PostgreSql.IntegrationTests` | store, postgresql-storage |
| `AddLiteBusV6_ShouldRegisterCoreServicesAndHostedProcessors` | `LiteBus.Composition.UnitTests` | inbox-integration |
| `AddLiteBusV6_ShouldPersistSagaStateAcrossCorrelatedCommands` | `LiteBus.Composition.UnitTests` | inbox-integration, handler-context, in-memory-store, correlation-and-tenancy |

## Coverage gaps

Honest limits of the saga axis in v6. These are intentional non-goals or deferred work, not documentation omissions.

### Not a workflow engine

LiteBus does not ship a saga scheduler, timeout framework, sleep/wake, or visual designer. Applications enqueue the next inbox command explicitly or use external orchestration for timers.

### Inbox commands only

Saga hooks run on inbox command dispatch, not on outbox event publish or direct mediator calls. Event-driven choreography across services requires accepting correlated commands into inbox (or custom hooks outside this axis).

### No outbox saga integration

`EnableSaga()` wires inbox only. Outbox processors do not load or save saga state through `SagaProcessorHook`.

### No built-in compensation DSL

Rollback and compensation are application logic in handlers (idempotent side effects, compensating commands). There is no `Compensate()` API or automatic reverse pipeline.

### No transactional inbox + saga commit

Inbox terminal persistence and saga save use separate connections and steps in v6. A crash after saga save but before inbox completion can advance saga state while the inbox message retries. Single-transaction commit requires a future store-level seam (`ITransactionalInbox` + saga participation), not shipped in v6.

### No EF Core saga storage

Only in-memory (default) and PostgreSQL adapters ship. Teams on EF-only stacks implement `ISagaStore` or use PostgreSQL for saga rows.

### Removed v5 handler shape

`ISagaHandler<TCommand, TState>` was removed in v6. Migration is standard command handlers plus `ISagaContext`; no catalog entry exists for the old pattern.

### Remote dispatch scope

`SagaInboxCommandScopePreHandler` targets in-process inbox dispatch. Broker dispatch that executes handlers in another process does not automatically propagate saga scope unless that consumer host also enables saga with shared storage.

### No saga-specific telemetry

No dedicated OpenTelemetry meters for saga load/save/complete counts in v6. Use inbox processor metrics, application logging, and store query/purge operations.

### No automatic correlation generation

Accept paths must supply correlation (and tenant when needed). LiteBus does not invent correlation ids for saga.

### State schema evolution

Store persists JSON blobs; versioned state migration is application-owned. No built-in saga state upgrader runs on load.

### Analyzer coverage

Compile-time rules for saga mapping live in the analyzers axis (durable contract registration). See `docs/catalog/analyzers/` for LB1001–LB1017 detail.

## Deep docs

- [Saga](../../Saga.md)
- [Architecture — Saga orchestration](../../Architecture.md)
- [Roadmap — Saga orchestration (implemented)](../../Roadmap.md)
- [Cookbook: Inbox saga with PostgreSQL](../../Cookbook-and-Scenarios.md)
