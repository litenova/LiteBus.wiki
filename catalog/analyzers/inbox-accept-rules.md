# Inbox accept rules

## Header

- **ID**: `analyzers.inbox-result-command-guard`
- **Diagnostic**: `LB1004` (Error)
- **Maturity**: GA
- **Summary**: Reports result-bearing commands passed to inbox accept APIs because inbox persistence discards handler return values.

## Trigger conditions

`LB1004` reports when:

- Invocation target is `AcceptAsync` or `AcceptBatchAsync`.
- Receiver type is `IInbox`, `ITransactionalInbox`, or a type implementing either.
- Message type implements `ICommand<TResult>`.

Batch detection includes:

- Implicit arrays, explicit arrays, and collection expressions.
- `InboxAcceptItem<T>` and `InboxAcceptItem.From(...)` item shapes.
- Explicit generic calls such as `AcceptAsync<CreateUserCommand>(...)`.

## Bad example

```csharp
using System.Threading;
using System.Threading.Tasks;
using LiteBus.Commands.Abstractions;
using LiteBus.Inbox.Abstractions;

public sealed record CreateUserCommand(string Name) : ICommand<int>;

public sealed class UserService
{
    public Task ScheduleAsync(IInbox inbox, CreateUserCommand command, CancellationToken cancellationToken)
        => inbox.AcceptAsync(command, cancellationToken: cancellationToken);
}
```

Expected diagnostic:

- `LB1004` on `AcceptAsync(...)`.

## Good example

```csharp
using System.Threading;
using System.Threading.Tasks;
using LiteBus.Commands.Abstractions;
using LiteBus.Inbox.Abstractions;

public sealed record ProcessPaymentCommand(int PaymentId) : ICommand;

public sealed class PaymentService
{
    public Task ScheduleAsync(IInbox inbox, ProcessPaymentCommand command, CancellationToken cancellationToken)
        => inbox.AcceptAsync(command, cancellationToken: cancellationToken);
}
```

## Suppression guidance

- Do not suppress for production code paths, convert stored commands to result-less `ICommand`.
- If a result is required immediately, send with `ICommandMediator` instead of storing through inbox.
- Keep any suppression local to migrations where old message contracts cannot be changed yet.

## Test coverage

Source: `tests/LiteBus.Analyzers.UnitTests/CommandWithResultScheduledToInboxAnalyzerTests.cs`

| Test method | Verifies |
| --- | --- |
| `VoidCommandStoredInInbox_ProducesNoDiagnostic` | Result-less command is accepted |
| `CommandWithResultStoredInInbox_ProducesDiagnostic` | Result command in `AcceptAsync` reports `LB1004` |
| `ExplicitGenericAcceptAsyncWithCommandResult_ProducesDiagnostic` | Explicit generic `AcceptAsync<T>` reports `LB1004` |
| `CommandWithResultStoredThroughInboxImplementation_ProducesDiagnostic` | Interface implementations of `IInbox` are recognized |

Untested in this suite:

- `AcceptBatchAsync` fixture coverage for mixed item sources and collection expressions.
# Inbox accept rules

## analyzers.inbox-result-command-guard

- **ID**: `analyzers.inbox-result-command-guard`
- **Name**: Inbox accept rejects result commands
- **Diagnostic**: LB1004 (Error)
- **Maturity**: GA
- **Summary**: Reports when `ICommand<TResult>` is passed to inbox acceptance APIs.

### What it does

The inbox replays stored commands later and discards handler results. Only void commands (`ICommand` without a result type argument) may be accepted into durable inbox storage.

The analyzer inspects invocations of `AcceptAsync` and `AcceptBatchAsync` on:

- `LiteBus.Inbox.Abstractions.IInbox`
- `LiteBus.Inbox.Abstractions.ITransactionalInbox` (and generic transactional inbox)

For batch calls, it resolves message types from:

- Generic method type arguments
- `InboxAcceptItem<T>.From(...)` in array, collection, or collection-expression batches
- Closed `InboxAcceptItem<T>` expression types

When the resolved message type implements `ICommand<TResult>`, reports an error naming the command and result type.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1004 |
| Title | Command with result scheduled to inbox |
| Severity | Error |
| Category | LiteBus.Inbox |
| Timing | Invocation (syntax node) |

**Triggers when** an invocation of `AcceptAsync` or `AcceptBatchAsync` on `IInbox` or `ITransactionalInbox` resolves a message type that implements `ICommand<TResult>` (including batch elements via generic type arguments or closed `InboxAcceptItem<T>`).

**Message:** `Type '{0}' implements ICommand<{1}> and cannot be stored through IInbox.AcceptAsync or AcceptBatchAsync. Use a void command for inbox storage or send the command immediately through ICommandMediator.`

### Packages

- `LiteBus.Analyzers`

### Requires

- `durable-core.inbox-accept`
- `mediator.commands`

### Invariants

- Inbox storage is for result-less commands only; commands with return values must use `ICommandMediator.SendAsync` for immediate execution.

### Out-of-scope

- Does not analyze outbox enqueue (events and commands with results may go to outbox per outbox rules).
- Does not trace commands built indirectly when batch elements are not syntactically visible (dynamic lists).
- Does not cover non-inbox code paths that mutate inbox stores.

### Observability

Build output only. No runtime telemetry. LB1004 appears in the IDE error list and `dotnet build` output under category `LiteBus.Inbox`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/CommandWithResultScheduledToInboxAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `VoidCommandStoredInInbox_ProducesNoDiagnostic` | `ICommand` accepted through `IInbox.AcceptAsync` produces no LB1004 |
| `CommandWithResultStoredInInbox_ProducesDiagnostic` | `ICommand<int>` accepted through `AcceptAsync` reports LB1004 |
| `ExplicitGenericAcceptAsyncWithCommandResult_ProducesDiagnostic` | Explicit `AcceptAsync<T>` with a result command reports LB1004 |
| `CommandWithResultStoredThroughInboxImplementation_ProducesDiagnostic` | Accept on a subtype of `IInbox` still reports LB1004 |

#### Untested

- `AcceptBatchAsync` with collection expressions or `InboxAcceptItem<T>` batches (documented resolution paths; no batch fixture).
- `ITransactionalInbox` accept call sites (inbox interface subtype path covered; transactional interface not isolated).

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Inbox.md](../../Inbox.md)
- [Reliable-Messaging-Semantics.md](../../Reliable-Messaging-Semantics.md)
