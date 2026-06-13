# Per-mediation DI scopes

## Header

- **ID**: `runtime.dispatch-scopes`
- **Name**: Per-mediation DI scopes
- **Maturity**: GA
- **Summary**: Creates a dependency injection scope for each message mediation so scoped services resolve correctly.

## What it does

`IMessageDispatchScopeFactory` abstracts creating a scope around handler resolution and execution. When the host registers `IServiceScopeFactory`, `MessageDispatchScopeFactory` creates a standard scoped container per mediation. Scopeless hosts fall back to `RootMessageDispatchScopeFactory`, which resolves from the root provider without creating scopes.

`MessageModule` registers the factory as a singleton resolved through a factory method that inspects the built host for `IServiceScopeFactory`. Background processor workers also rely on per-message scopes when `DispatcherConcurrency` is above one (durable-core axis).

## Public surface

### Invocation

- **`IMessageDispatchScopeFactory.CreateScope()`**: Creates disposable scope wrapping handler resolution for one mediation.
- **`MessageDispatchScopeFactory`**: Uses host `IServiceScopeFactory` when available.
- **`RootMessageDispatchScopeFactory`**: Root provider fallback without nested scopes.

### Registration

- **`MessageModule`** registers factory singleton via internal `ResolveMessageDispatchScopeFactory` inspecting host capabilities at build time.

## Packages

- `LiteBus.Messaging`
- `LiteBus.Messaging.Abstractions` (scope abstraction on factory interface)

## Requires

- [runtime.message-module](message-module.md)
- [runtime.message-mediator](message-mediator.md)

## Invariants

- Each top-level mediation creates one dispatch scope disposed after the strategy completes.
- Nested mediations preserve outer execution context; inner scopes follow strategy implementation.
- Handler types registered as scoped resolve once per scope, not singleton-per-process.
- Factory selection happens once at module build based on host capabilities.

## Non-goals

- Does not replace ASP.NET request scopes for HTTP-triggered work unless mediation runs inside that scope explicitly.
- Does not manage unit-of-work or database transaction boundaries.
- Does not pool scopes across unrelated messages.

## Observability

No dedicated meters or activities.

**Alternatives**

- Scoped handler misconfiguration (singleton handler with scoped dependency) surfaces as captive dependency issues at runtime resolve; use `HandlerDependencyLifetimeTests` pattern to validate lifetimes during compose.

## Deep docs

- [Architecture](../../Architecture.md) (processor concurrency and scoped handlers)
- [Execution context](../../Execution-Context.md) (mediator axis)

## Test coverage

### Covered

#### `HandlerDependencyLifetimeTests.AddLiteBus_WhenMessageAndCommandModulesRegisterSameHandler_ShouldRegisterHandlerAsScoped`

- **Use case**: Handlers register as scoped when message module discovers concrete handler types.
- **Test kind**: Unit
- **Description**: Full host compose with shared handler type.
- **Behavior**: DI lifetime resolution.
- **Expected outcome**: Handler is scoped, not singleton.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `MediationScopeRetentionTests.Mediate_delayed_task_retains_dispatch_scope_until_task_completes`

- **Use case**: Dispatch scope retained until async handler work completes.
- **Test kind**: Unit
- **Description**: Handler defers work after return.
- **Behavior**: Scope lifetime tied to strategy completion.
- **Expected outcome**: Scoped service available in deferred continuation.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediationScopeRetentionTests.Mediate_stream_result_retains_dispatch_scope_until_enumeration_completes`

- **Use case**: Dispatch scope retained until stream enumeration completes.
- **Test kind**: Unit
- **Description**: Async enumerable query handler.
- **Behavior**: Scope lifetime through stream disposal.
- **Expected outcome**: Scope active for entire enumeration.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MediationCorrectnessTests.Send_Command_ShouldRetainAmbientScopeUntilHandlerContinuationCompletes`

- **Use case**: Ambient execution context and scoped dependencies available in handler continuation.
- **Test kind**: Unit
- **Description**: Deferred ambient command handler.
- **Behavior**: Mediation with scoped dependency access after await.
- **Expected outcome**: Dependency still resolvable in continuation.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| `RootMessageDispatchScopeFactory` when host lacks `IServiceScopeFactory` | Yes | No scopeless host fixture | Unit | Medium |
| `MessageDispatchScopeFactory` selected when `IServiceScopeFactory` present | Yes | Only end-to-end scoped handler test | Unit | Low |

### Out-of-scope use cases

- Parallel processor worker scoping (`PipelinedInboxProcessorTests`; durable-core axis).
- ASP.NET request scope integration (hosting axis).
