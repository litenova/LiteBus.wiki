# Inbox in-process command dispatch

## Header

- **ID**: `dispatch.inbox.in-process`
- **Name**: Inbox in-process command dispatch
- **Maturity**: GA
- **Summary**: Deserialize leased inbox envelopes and execute them through `ICommandMediator.SendAsync` in the same process as the processor.

## What it does

`CommandInboxDispatcher` implements `IInboxDispatcher`. It resolves the contract, unprotects and deserializes the payload, verifies the message implements `ICommand`, and sends through the command mediator. Mediation settings mark inbox replay via `InboxExecutionContextKeys.IsInboxExecution` and copy trace metadata from the envelope.

This is the default inbox dispatch path for monolithic services: accept into storage (or via ingress), then run handlers locally when the processor leases the row. No external broker is involved on the dispatch hop.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Dispatch.InProcess` | Dispatcher and registration |
| `LiteBus.Commands.Abstractions` | `ICommand`, `ICommandMediator` |
| `LiteBus.Inbox.Abstractions` | `IInboxDispatcher`, envelopes |

## Requires

- `durable-core.inbox`
- `mediator.commands` (`AddCommandModule` before or with inbox)
- `runtime.contract-registry`
- `dispatch.registration`

## Invariants

- Only `ICommand` payloads succeed; other contract types throw `InvalidOperationException`.
- Commands with results (`ICommand<TResult>`) must not be accepted into inbox (LB1004); dispatch assumes fire-and-forget command shape at accept time.
- After-dispatch hook failures default to dead-letter even when dispatch succeeded.
- At-least-once: handler must be idempotent or use accept-time idempotency keys.

## Non-goals

- Does not publish to external brokers (use transport inbox dispatch).
- Does not dispatch events through `IEventMediator` (planned separately; see Roadmap).
- Does not return command results to the accept caller.

## Public surface

### `InboxModuleBuilder.UseInProcessDispatch()`

| | |
| --- | --- |
| Package | `LiteBus.Inbox.Dispatch.InProcess` |
| Registers | `CommandInboxDispatchModule` → `CommandInboxDispatcher` |

### `CommandInboxDispatcher.DispatchAsync(InboxEnvelope, CancellationToken)`

| | |
| --- | --- |
| Package | `LiteBus.Inbox.Dispatch.InProcess` |
| Flow | Resolve contract → unprotect → deserialize → verify `ICommand` → build `CommandMediationSettings` → `ICommandMediator.SendAsync` |
| Mediation items set | `InboxExecutionContextKeys.IsInboxExecution`, `InboxExecutionContextKeys.ContractName`, trace metadata via `MessageProcessorDiagnostics.ApplyTraceMetadata` |

Optional constructor dependency: `IInboxPayloadProtector` for encrypted payloads.

### `CommandInboxDispatchModule.Build(IModuleConfiguration)`

Registers `IInboxDispatcher` → `CommandInboxDispatcher`. Throws when a second dispatcher is already registered.

## Observability

| Signal | When |
| --- | --- |
| `litebus.inbox.processor.dispatch_duration` | Processor histogram around `DispatchAsync` |
| `litebus.inbox.processor.succeeded` / `failed` / `dead_lettered` | After dispatch and terminal persist |
| Command pipeline tracing | Follows mediator instrumentation when command module registers handlers with diagnostic hooks; no inbox-dispatch-specific activity source |
| No `transport.publish` | In-process path does not touch transport layer |

Register inbox processor metrics through `AddLiteBusInboxMetrics()`. Command-specific spans depend on application or future mediator OpenTelemetry packages.

## Analyzers

- **LB1004**: Result commands cannot be accepted into inbox.
- **LB1007** / **LB1017**: Contract registration for handled command types.
- **LB1014**: Processor without dispatcher.

## Deep docs

- [Inbox.md](../../Inbox.md)
- [Command-Inbox.md](../../Command-Inbox.md)
- [Command-Module.md](../../Command-Module.md)

## Test coverage

### `CommandInboxDispatcher.DispatchAsync`

| Test method | Project |
| --- | --- |
| `DispatchAsync_ShouldExecuteCommandThroughMediator` | `LiteBus.Inbox.Dispatch.InProcess.UnitTests` |
| `DispatchAsync_WhenMessageIsNotACommand_ShouldThrowInvalidOperationException` | `LiteBus.Inbox.Dispatch.InProcess.UnitTests` |
| `DispatchAsync_ShouldSetIsInboxExecutionAndCopyTraceMetadata` | `LiteBus.Inbox.Dispatch.InProcess.UnitTests` |
| `DispatchAsync_WhenCancellationRequested_ShouldPassCancelledTokenToMediator` | `LiteBus.Inbox.Dispatch.InProcess.UnitTests` |
| `ProcessPendingAsync_ShouldExecuteScheduledCommandThroughPostgreSqlStore` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `ProcessPendingAsync_WhenHandlerFails_ShouldMarkFailedWithVisibleAfter` | `LiteBus.Storage.PostgreSql.IntegrationTests` |
| `NestedConfiguration_ShouldAcceptAndProcessCommand` | `LiteBus.Inbox.UnitTests` |

**Untested:** Pipeline behavior branching on `InboxExecutionContextKeys.IsInboxExecution` in a full application host; payload decryption via `IInboxPayloadProtector`.

### `InboxModuleBuilder.UseInProcessDispatch()`

| Test method | Project |
| --- | --- |
| `AddInboxInProcessDispatcher_ShouldRegisterCommandInboxDispatcher` | `LiteBus.Inbox.Dispatch.InProcess.UnitTests` |
| `AddInboxInProcessDispatcher_WhenCalledTwice_ShouldThrow` | `LiteBus.Inbox.Dispatch.InProcess.UnitTests` |
| `AddInboxInProcessDispatcher_WhenAnotherDispatcherRegistered_ShouldThrow` | `LiteBus.Inbox.Dispatch.InProcess.UnitTests` |

### Out-of-scope

- Publishing to external brokers (transport inbox dispatch)
- Dispatching events through `IEventMediator` on the inbox axis (planned separately)
- Returning command results to the accept caller
