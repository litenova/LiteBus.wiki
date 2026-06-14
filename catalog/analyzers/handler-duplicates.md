# Handler duplicates

## Header

- **ID**: `analyzers.duplicate-command-handler`, `analyzers.duplicate-query-handler`
- **Diagnostics**: `LB1001` (Error), `LB1010` (Error)
- **Maturity**: GA
- **Summary**: Reports when more than one main handler is discovered for the same command, query, or stream query message type.

## Trigger conditions

### LB1001 (duplicate command handler)

Reports when two or more handlers are registered for one command message type in the command pipeline:

- `ICommandHandler<TCommand>`
- `ICommandHandler<TCommand, TResult>`

### LB1010 (duplicate query handler)

Reports when two or more handlers are registered for one query type in either pipeline:

- Query pipeline: `IQueryHandler<TQuery, TResult>`
- Stream query pipeline: `IStreamQueryHandler<TQuery, TResult>`

## Bad example

```csharp
using System.Threading;
using System.Threading.Tasks;
using LiteBus.Commands.Abstractions;

public sealed record CreateUserCommand(string Name) : ICommand;

public sealed class FirstCreateUserCommandHandler : ICommandHandler<CreateUserCommand>
{
    public Task HandleAsync(CreateUserCommand command, CancellationToken cancellationToken = default) => Task.CompletedTask;
}

public sealed class SecondCreateUserCommandHandler : ICommandHandler<CreateUserCommand>
{
    public Task HandleAsync(CreateUserCommand command, CancellationToken cancellationToken = default) => Task.CompletedTask;
}
```

Expected diagnostic:

- `LB1001` on the second registration point.

## Good example

```csharp
using System.Threading;
using System.Threading.Tasks;
using LiteBus.Queries.Abstractions;

public sealed record GetUserQuery(int UserId) : IQuery<string>;

public sealed class GetUserQueryHandler : IQueryHandler<GetUserQuery, string>
{
    public Task<string> HandleAsync(GetUserQuery query, CancellationToken cancellationToken = default)
        => Task.FromResult("Ada");
}
```

## Suppression guidance

- Do not suppress by default, this rule prevents runtime `MultipleHandlerFoundException` style ambiguity.
- If multiple handlers are intentional, split responsibilities into pre, post, or error handlers, or use event handlers.
- Keep one main handler per command and one per query type.

## Test coverage

Source: `tests/LiteBus.Analyzers.UnitTests/DuplicateCommandHandlerAnalyzerTests.cs`, `tests/LiteBus.Analyzers.UnitTests/DuplicateQueryHandlerAnalyzerTests.cs`

| Test method | Verifies |
| --- | --- |
| `SingleCommandHandler_ProducesNoDiagnostic` | Single command handler is valid |
| `DuplicateCommandHandlers_ProduceDiagnostic` | Duplicate command handlers report `LB1001` |
| `DuplicateCommandHandlersWithResult_ProduceDiagnostic` | Duplicate result command handlers report `LB1001` |
| `SingleQueryHandler_ProducesNoDiagnostic` | Single query handler is valid |
| `DuplicateQueryHandlers_ProduceDiagnostic` | Duplicate query handlers report `LB1010` |

Untested in this suite:

- Duplicate stream query handler fixture for `LB1010` (logic is implemented, dedicated stream duplicate fixture is not present).
# Handler duplicate detection

Two capabilities ensure each command or query type has exactly one main handler in a compilation.

---

## analyzers.duplicate-command-handler

- **ID**: `analyzers.duplicate-command-handler`
- **Name**: Duplicate command handler detection
- **Diagnostic**: LB1001 (Error)
- **Maturity**: GA
- **Summary**: Reports when more than one `ICommandHandler<TCommand>` or `ICommandHandler<TCommand, TResult>` is registered for the same command type.

### What it does

At compilation end, the analyzer collects all command handler implementations in the project and eligible referenced assemblies (non-System, non-Microsoft, non-LiteBus application assemblies). When two or more handlers implement the main command handler interface for the same closed command type, it reports an error naming both handler types.

Pre-handlers, post-handlers, and error-handlers are not counted as main handlers for this rule.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1001 |
| Title | Duplicate command handler |
| Severity | Error |
| Category | LiteBus.Handlers |
| Timing | Compilation end |

**Triggers when** two or more types in the analyzed compilation implement `ICommandHandler<TCommand>` or `ICommandHandler<TCommand, TResult>` for the same closed command type (including eligible referenced application assemblies).

**Message:** `Command type '{0}' has more than one command handler ('{1}' and '{2}'). Each command type must have exactly one handler.`

### Packages

- `LiteBus.Analyzers` (analyzer-only reference)

### Requires

- `mediator.commands` (command handler model)
- `runtime.message-registry` (handler discovery at runtime mirrors this invariant)

### Invariants

- Each concrete command type must have exactly one main command handler in a given application composition.

### Out-of-scope

- Does not detect duplicate event handlers (events allow multiple handlers by design).
- Does not detect duplicate pre/post/error handlers.
- Does not validate runtime `RegisterFromAssembly` ordering; only types present in the analyzed compilation graph.

### Observability

Build output only. No runtime telemetry. LB1001 appears in the IDE error list and `dotnet build` output under category `LiteBus.Handlers`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/DuplicateCommandHandlerAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `SingleCommandHandler_ProducesNoDiagnostic` | One `ICommandHandler<T>` for a void command produces no LB1001 |
| `DuplicateCommandHandlers_ProduceDiagnostic` | Two main handlers for the same `ICommand` report LB1001 with both type names |
| `DuplicateCommandHandlersWithResult_ProduceDiagnostic` | Two main handlers for the same `ICommand<TResult>` report LB1001 |

#### Untested

- Duplicate main handlers split across referenced assemblies in the same compilation graph (same rule path as in-project duplicates; no multi-project fixture).
- Pre-handler, post-handler, or error-handler pairs for the same command type (excluded by design).

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Command-Module.md](../../Command-Module.md)

---

## analyzers.duplicate-query-handler

- **ID**: `analyzers.duplicate-query-handler`
- **Name**: Duplicate query handler detection
- **Diagnostic**: LB1010 (Error)
- **Maturity**: GA
- **Summary**: Reports when more than one `IQueryHandler<TQuery, TResult>` or `IStreamQueryHandler<TQuery, TResult>` exists for the same query type.

### What it does

Same compilation-end scan as LB1001, but for query and stream query main handlers. Stream queries implementing `IStreamQuery<TResult>` without a stream query handler interface are handled by LB1009, not LB1010.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1010 |
| Title | Duplicate query handler |
| Severity | Error |
| Category | LiteBus.Handlers |
| Timing | Compilation end |

**Triggers when** two or more types implement `IQueryHandler<TQuery, TResult>` or `IStreamQueryHandler<TQuery, TResult>` for the same closed query type.

**Message:** `Query type '{0}' has more than one query handler ('{1}' and '{2}'). Each query type must have exactly one handler.`

### Packages

- `LiteBus.Analyzers`

### Requires

- `mediator.queries`
- `runtime.message-registry`

### Invariants

- Each concrete query or stream query type must have exactly one main handler.

### Out-of-scope

- Does not apply to commands or events.
- Does not treat `IStreamQuery<TResult>` marker-only types as duplicate-query violations (coverage is on LB1009).

### Observability

Build output only. No runtime telemetry. LB1010 appears in the IDE error list and `dotnet build` output under category `LiteBus.Handlers`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/DuplicateQueryHandlerAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `SingleQueryHandler_ProducesNoDiagnostic` | One `IQueryHandler<TQuery, TResult>` produces no LB1010 |
| `DuplicateQueryHandlers_ProduceDiagnostic` | Two main query handlers for the same query type report LB1010 |

#### Untested

- Duplicate `IStreamQueryHandler<TQuery, TResult>` pairs for the same stream query type.
- Duplicate query handlers across referenced assemblies (no multi-project fixture).

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Query-Module.md](../../Query-Module.md)
