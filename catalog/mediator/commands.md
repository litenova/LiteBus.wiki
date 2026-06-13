# Commands

**ID**: `mediator.commands`  
**Name**: Commands  
**Maturity**: GA  
**Summary**: Sends state-changing messages through exactly one main handler with optional pipeline stages.

## What it does

A command expresses intent to change state. LiteBus routes it through pre-handlers, one main handler, post-handlers, and error-handlers on failure. Two contracts exist: `ICommand` (void success/failure via exceptions) and `ICommand<TResult>` (returns a value, commonly a created id or DTO). Mediation throws if zero or more than one main handler is registered. `ICommandValidator<TCommand>` is a semantic alias over `ICommandPreHandler<TCommand>` for validation steps.

Handlers resolve from the DI container per mediation, so scoped dependencies such as `DbContext` work inside a request scope.

## Public surface

### Consumer contracts

- **`ICommand`** — void command message. Implement when the operation has no return value beyond success or failure.
- **`ICommand<TResult>`** — result command message. Implement when the caller needs a typed outcome (id, DTO, status).
- **`ICommandHandler<TCommand>`** / **`ICommandHandler<TCommand, TResult>`** — main handler. Implement exactly one per command type; performs the state change.
- **`ICommandPreHandler<TCommand>`**, **`ICommandPostHandler<...>`**, **`ICommandErrorHandler<TCommand>`** — pipeline handlers. Optional cross-cutting work before, after, or on failure.
- **`ICommandValidator<TCommand>`** — validation pre-handler alias. Use when the handler's sole job is input validation before the main handler runs.

### Invocation

- **`ICommandMediator.SendAsync`** — runtime entry point. Accepts the command, optional `CommandMediationSettings`, and `CancellationToken`. Void overload completes when the pipeline finishes; generic overload returns `TCommandResult` from the main handler unless a pre-handler aborts or a post-handler overrides `MessageResult`.
- **`CommandMediatorExtensions.SendAsync`** — convenience overloads without settings or with a single routing tag string. Typical call sites: API controllers, other handlers, application services.

### Registration

- **`IModuleRegistry.AddCommandModule(Action<CommandModuleBuilder>)`** — called inside `AddLiteBus` at compose time. Registers command messages, handlers, and optional durable contracts.
- **`CommandModuleBuilder.Register`**, **`RegisterFromAssembly`** — scan or explicitly register handler and message types. Requires `AddMessageModule()` first.
- **`IServiceCollection.AddLiteBus`** (or Autofac equivalent) — builds modules and registers `ICommandMediator` in DI.

### Configuration

- **`CommandMediationSettings`** — per-call tuning only. `Routing` selects pipeline handlers by tags and predicate; `Items` seeds execution context data. Not stored on the registry.
- Module-level processor or host options live outside this capability; see durable and hosting axes.

### Extension points

- Pipeline pre/post/error handlers on concrete or base command types (polymorphic dispatch).
- Open generic pipeline handlers closed at registration (see `mediator.open-generic-handlers`).
- `[HandlerTag]` / `[HandlerTags]` plus routing settings for per-call handler selection.
- `[HandlerPriority]` for ordering within a pipeline stage.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Commands.Abstractions` | Contracts, mediator interface, settings |
| `LiteBus.Commands` | `CommandMediator`, `CommandModule` |
| `LiteBus.Commands.Extensions.Microsoft.DependencyInjection` | DI registration |

## Requires

- `mediator.module-registration`
- `mediator.handler-pipeline`

## Invariants

- Exactly one main handler per command type; otherwise `MultipleHandlerFoundException` or `NoHandlerFoundException`.
- Pre-handlers run before state changes; validation failures should throw before the main handler runs.
- `ICommand<TResult>` cannot be accepted into the durable inbox (no caller to receive the result on replay).
- Error-handlers that do not rethrow swallow the exception; callers may see success with a partial or null result.

## Non-goals

- Does not guarantee idempotency; retried commands (for example via inbox) require application-level idempotency keys.
- Does not enforce immutability of command types at compile time (discipline only).
- Does not batch multiple commands in one mediator call.
- Does not schedule or defer execution; use the inbox axis for durable accept-and-process-later.

## Observability

No dedicated OpenTelemetry meters, histograms, or activity sources exist for in-process command mediation. The mediator axis does not ship a `*.Extensions.OpenTelemetry` package.

**What to use instead**

- Application logging in handlers or open generic pre/post-handlers.
- ASP.NET middleware or filters around controller `SendAsync` calls for request-scoped timing.
- Durable inbox processor telemetry when commands are replayed from storage (processor axis, not `ICommandMediator` directly).

**Compile-time diagnostics** (package `LiteBus.Analyzers`, enabled via analyzer reference on consuming projects)

| ID | Kind | When emitted | How to enable | Operational note |
| --- | --- | --- | --- | --- |
| LB1008 | Analyzer warning | Command type has no registered `ICommandHandler` | Reference `LiteBus.Analyzers` | Fix before release; runtime would throw `NoHandlerFoundException` |
| LB1010 | Analyzer warning | Two main handlers registered for one command type | Reference `LiteBus.Analyzers` | Fix before release; runtime would throw `MultipleHandlerFoundException` |

## Deep docs

- [Command Module](../../Command-Module.md)
- [Architecture](../../Architecture.md) (mediation pipeline table)

## Test coverage

### Covered use cases

#### `CommandModuleTests.Send_CreateProductCommand_ShouldGoThroughHandlersCorrectly`

- **Use case**: When an API sends a result command, the full pipeline runs and returns the handler output.
- **Test kind**: Unit
- **Description**: `AddLiteBus` with `RegisterFromAssembly` for `CreateProductCommand` fixture assembly; `ICommandMediator` resolved from DI.
- **Behavior**: `SendAsync` on `CreateProductCommand` (`ICommand<TResult>`).
- **Expected outcome**: Six handlers run in global-then-specific order; result correlation id matches the command.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`; `CreateProductCommand` fixture records `ExecutedTypes`.

#### `CommandModuleTests.Send_UpdateProductCommand_ShouldGoThroughHandlersCorrectly`

- **Use case**: When a void command is sent, mediation completes after the pipeline without a return value.
- **Test kind**: Unit
- **Description**: Same host setup as create-product fixture with `UpdateProductCommand` assembly scan.
- **Behavior**: `SendAsync` on void `ICommand`.
- **Expected outcome**: Six handlers execute in documented order.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

#### `CommandModuleTests.Send_LogActivityCommand_ShouldGoThroughHandlersCorrectly`

- **Use case**: When a generic auditable command is sent, the closed generic handler resolves and runs.
- **Test kind**: Unit
- **Description**: `LogActivityCommand<TPayload>` closed generic command registered via assembly scan.
- **Behavior**: Closed generic `ICommand` mediation.
- **Expected outcome**: Pipeline executes through the generic command handler.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

#### `CommandModuleTests.mediating_a_command_that_is_aborted_in_pre_handler_goes_through_correct_handlers`

- **Use case**: When a pre-handler aborts a result command, the main handler is skipped and the abort result is returned.
- **Test kind**: Unit
- **Description**: Command fixture with pre-handler calling `Abort(result)`.
- **Behavior**: `SendAsync` on result command with abort in pre-stage.
- **Expected outcome**: Only pre-handlers run; returned result reflects abort payload.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

#### `MissingCommandHandlerAnalyzerTests.CommandWithoutHandler_ProducesDiagnostic`

- **Use case**: When zero handlers are registered for a command type, the missing-handler analyzer reports at compile time.
- **Test kind**: Analyzer
- **Description**: Source with command type and no handler implementation.
- **Behavior**: `MissingCommandHandlerAnalyzer` (LB1008) runs at compile time.
- **Expected outcome**: Diagnostic on the unhandled command type.
- **Remarks**: `tests/LiteBus.Analyzers.Tests`.

#### `DuplicateCommandHandlerAnalyzerTests.DuplicateCommandHandlers_ProduceDiagnostic`

- **Use case**: When two main handlers are registered for one command type, the duplicate-handler analyzer reports at compile time.
- **Test kind**: Analyzer
- **Description**: Source with two `ICommandHandler<T>` implementations for the same command.
- **Behavior**: `DuplicateCommandHandlerAnalyzer` (LB1010).
- **Expected outcome**: Diagnostic naming both handler types.
- **Remarks**: `tests/LiteBus.Analyzers.Tests`.

#### `PostHandlerResultOverrideTests.Send_CommandWithResult_PostHandlerOverridesResult`

- **Use case**: When a result command's post-handler overrides `MessageResult`, the caller receives the overridden value.
- **Test kind**: Unit
- **Description**: Command with result and post-handler writing to `MessageResult`.
- **Behavior**: Post-handler `MessageResult` substitution on commands.
- **Expected outcome**: Mediator returns the post-handler value, not the main handler result.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `MediationCorrectnessTests.Send_Command_WithHandledErrorOutcome_ShouldSuppressException`

- **Use case**: When an error-handler swallows a command failure without rethrowing, the caller sees success.
- **Test kind**: Unit
- **Description**: Command pipeline with error-handler that does not rethrow.
- **Behavior**: Error-handler outcome on failing command.
- **Expected outcome**: `SendAsync` completes without throwing.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| When validation is registered as `ICommandValidator<T>`, it runs as a pre-handler before the main handler | Yes | No test references `ICommandValidator<T>`; alias behavior is assumed from `ICommandPreHandler<T>` | Unit | Medium |
| When no main handler exists at runtime, `SendAsync` throws `NoHandlerFoundException` | Yes | LB1008 covers compile-time discovery; no runtime-only registration gap test | Unit | Low |
| When a command is registered through Autofac `AddLiteBus`, mediation behaves like Microsoft DI | Yes | Only Microsoft DI fixtures in command module tests | Integration | Low |
| When a post-handler publishes a domain event after command success, subscribers run in the same process | Yes | Cross-mediator publish is illustrated in samples, not automated in command tests | Unit | Low |

### Out-of-scope use cases

- No batch send API: each `SendAsync` handles one command; batching is application or durable-writer responsibility.
- No fire-and-forget command variant: void commands still block until the pipeline completes.
- No distributed mediator: cross-service work uses durable inbox/outbox and transport, not direct `ICommandMediator` fan-out.
- `ICommand<TResult>` cannot be accepted into the durable inbox because replay has no caller to receive the result (analyzer LB1001 family covers scheduling violations).
