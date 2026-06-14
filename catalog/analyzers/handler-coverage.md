# Handler coverage

## Header

- **ID**: `analyzers.missing-command-handler`, `analyzers.missing-query-handler`
- **Diagnostics**: `LB1008` (Error), `LB1009` (Error)
- **Maturity**: GA
- **Summary**: Reports command, query, and stream query message types that do not have a main handler in the analyzed compilation and eligible referenced assemblies.

## Trigger conditions

### LB1008 (missing command handler)

The analyzer reports when a concrete `ICommand` or `ICommand<TResult>` type has no covering main command handler:

- No `ICommandHandler<TCommand>` or `ICommandHandler<TCommand, TResult>` for the type.
- No handler registered for a base command type that is assignable from the concrete type.
- No supported open generic main command handler that closes for the type.

### LB1009 (missing query handler)

The analyzer reports when a concrete query type has no matching main query handler:

- `IQuery<TResult>` requires `IQueryHandler<TQuery, TResult>`.
- `IStreamQuery<TResult>` requires `IStreamQueryHandler<TQuery, TResult>`.
- Stream queries are checked against stream query handlers, not regular query handlers.

## Bad example

```csharp
using LiteBus.Commands.Abstractions;
using LiteBus.Queries.Abstractions;

public sealed record CreateUserCommand(string Name) : ICommand;
public sealed record GetUserQuery(int UserId) : IQuery<string>;
```

Expected diagnostics:

- `LB1008` on `CreateUserCommand`
- `LB1009` on `GetUserQuery`

## Good example

```csharp
using System.Threading;
using System.Threading.Tasks;
using LiteBus.Commands.Abstractions;
using LiteBus.Queries.Abstractions;

public sealed record CreateUserCommand(string Name) : ICommand;
public sealed record GetUserQuery(int UserId) : IQuery<string>;

public sealed class CreateUserCommandHandler : ICommandHandler<CreateUserCommand>
{
    public Task HandleAsync(CreateUserCommand command, CancellationToken cancellationToken = default)
        => Task.CompletedTask;
}

public sealed class GetUserQueryHandler : IQueryHandler<GetUserQuery, string>
{
    public Task<string> HandleAsync(GetUserQuery query, CancellationToken cancellationToken = default)
        => Task.FromResult("ok");
}
```

## Suppression guidance

- Treat both diagnostics as correctness errors, not style warnings.
- Suppress only when handler registration happens outside analyzable source boundaries and that boundary is documented.
- Keep suppression local and include a comment with the registration path.

## Test coverage

Source: `tests/LiteBus.Analyzers.UnitTests/MissingCommandHandlerAnalyzerTests.cs`, `tests/LiteBus.Analyzers.UnitTests/MissingQueryHandlerAnalyzerTests.cs`

| Test method | Verifies |
| --- | --- |
| `CommandWithHandler_ProducesNoDiagnostic` | Covered command type does not report `LB1008` |
| `CommandWithoutHandler_ProducesDiagnostic` | Unhandled command reports `LB1008` |
| `DerivedCommandWithBaseHandler_ProducesNoDiagnostic` | Base command handler satisfies derived command coverage |
| `CommandWithOpenGenericHandler_ProducesNoDiagnostic` | Open generic command handler satisfies coverage |
| `CommandInReferencedAssemblyWithHandler_ProducesNoDiagnostic` | Coverage resolves across referenced assembly message types |
| `CommandInReferencedAssemblyWithoutHandler_ProducesDiagnostic` | Referenced assembly command without handler reports `LB1008` |
| `QueryWithHandler_ProducesNoDiagnostic` | Covered query type does not report `LB1009` |
| `QueryWithoutHandler_ProducesDiagnostic` | Unhandled query reports `LB1009` |
| `StreamQueryWithHandler_ProducesNoDiagnostic` | Covered stream query does not report `LB1009` |
| `StreamQueryWithoutHandler_ProducesDiagnostic` | Unhandled stream query reports `LB1009` |
| `QueryInReferencedAssemblyWithHandler_ProducesNoDiagnostic` | Referenced assembly query coverage is recognized |
| `QueryInReferencedAssemblyWithoutHandler_ProducesDiagnostic` | Referenced assembly query without handler reports `LB1009` |
| `StreamQueryInReferencedAssemblyWithHandler_ProducesNoDiagnostic` | Referenced assembly stream query coverage is recognized |
| `StreamQueryInReferencedAssemblyWithoutHandler_ProducesDiagnostic` | Referenced assembly stream query without handler reports `LB1009` |
# Handler coverage detection

Two capabilities verify that every declared command or query type has a matching main handler in the compilation.

---

## analyzers.missing-command-handler

- **ID**: `analyzers.missing-command-handler`
- **Name**: Missing command handler detection
- **Diagnostic**: LB1008 (Error)
- **Maturity**: GA
- **Summary**: Reports command types with no `ICommandHandler` in the analyzed compilation.

### What it does

Collects concrete command types (`ICommand` and `ICommand<TResult>`) from source and eligible referenced assemblies. For each type, checks whether a main command handler or an open generic command handler covers it. Reports an error on the command type when no handler is found.

Open generic handlers with exactly one type parameter matching LiteBus conventions can satisfy coverage for derived or related command types per `MessageAnalysis.HasMainHandler`.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1008 |
| Title | Missing command handler |
| Severity | Error |
| Category | LiteBus.Handlers |
| Timing | Compilation end |

**Triggers when** a concrete `ICommand` or `ICommand<TResult>` type in the analyzed compilation (including eligible referenced assemblies) has no matching main command handler or open generic handler that covers it.

**Message:** `Command type '{0}' has no command handler. Register ICommandHandler<{0}> or a handler for a base command type that covers it.`

### Packages

- `LiteBus.Analyzers`
- Indirectly requires command abstractions in the analyzed project

### Requires

- `mediator.commands`
- `mediator.generic-messages-handlers` (open generic handler coverage)

### Invariants

- Every concrete command type used in the application must be dispatchable via a registered main handler.

### Out-of-scope

- Does not require handlers for abstract command base types unless a concrete leaf type is also uncovered.
- Does not scan LiteBus framework assemblies for message types.
- Does not verify handler is registered in DI; only that a handler type exists in the compilation graph.

### Observability

Build output only. No runtime telemetry. LB1008 appears in the IDE error list and `dotnet build` output under category `LiteBus.Handlers`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/MissingCommandHandlerAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `CommandWithHandler_ProducesNoDiagnostic` | Command with a main handler produces no LB1008 |
| `CommandWithoutHandler_ProducesDiagnostic` | Command without a handler reports LB1008 on the command type |
| `DerivedCommandWithBaseHandler_ProducesNoDiagnostic` | Derived command covered by `ICommandHandler<BaseCommand>` passes |
| `CommandWithOpenGenericHandler_ProducesNoDiagnostic` | Open generic `ICommandHandler<TCommand>` satisfies concrete commands |
| `CommandInReferencedAssemblyWithHandler_ProducesNoDiagnostic` | Command in a referenced assembly with handler in the main project passes |
| `CommandInReferencedAssemblyWithoutHandler_ProducesDiagnostic` | Command only in a referenced assembly without a handler reports LB1008 |

#### Untested

- Handler type present in compilation but never registered in DI at runtime.
- Commands visible only through source generators or partial classes hidden from Roslyn.

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Generic-Messages-and-Handlers.md](../../Generic-Messages-and-Handlers.md)

---

## analyzers.missing-query-handler

- **ID**: `analyzers.missing-query-handler`
- **Name**: Missing query handler detection
- **Diagnostic**: LB1009 (Error)
- **Maturity**: GA
- **Summary**: Reports query and stream query types with no main handler in the analyzed compilation.

### What it does

Collects types implementing `IQuery`, `IQuery<TResult>`, or `IStreamQuery<TResult>`. For standard queries, expects `IQueryHandler<TQuery, TResult>`. For stream queries, expects `IStreamQueryHandler<TQuery, TResult>`. Types that only implement `IStreamQuery<TResult>` are checked against stream query handlers, not standard query handlers.

Message and handler discovery includes eligible referenced assemblies using the same filter as handler registration scanning.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1009 |
| Title | Missing query handler |
| Severity | Error |
| Category | LiteBus.Handlers |
| Timing | Compilation end |

**Triggers when** a concrete `IQuery`, `IQuery<TResult>`, or `IStreamQuery<TResult>` type has no matching `IQueryHandler` or `IStreamQueryHandler` in the analyzed compilation (including eligible referenced assemblies).

**Message:** `Query type '{0}' has no query handler. Register IQueryHandler<{0}, TResult> or a handler for a base query type that covers it.`

### Packages

- `LiteBus.Analyzers`

### Requires

- `mediator.queries`

### Invariants

- Every concrete query or stream query type must have exactly one main handler type discoverable in the compilation.

### Out-of-scope

- Does not validate query result type consistency between message and handler.
- Does not cover commands or events.

### Observability

Build output only. No runtime telemetry. LB1009 appears in the IDE error list and `dotnet build` output under category `LiteBus.Handlers`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/MissingQueryHandlerAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `QueryWithHandler_ProducesNoDiagnostic` | Query with `IQueryHandler` produces no LB1009 |
| `QueryWithoutHandler_ProducesDiagnostic` | Query without a handler reports LB1009 |
| `StreamQueryWithHandler_ProducesNoDiagnostic` | Stream query with `IStreamQueryHandler` passes |
| `StreamQueryWithoutHandler_ProducesDiagnostic` | Stream query without a stream handler reports LB1009 |
| `QueryInReferencedAssemblyWithHandler_ProducesNoDiagnostic` | Referenced query with handler in main project passes |
| `QueryInReferencedAssemblyWithoutHandler_ProducesDiagnostic` | Referenced query without handler reports LB1009 |
| `StreamQueryInReferencedAssemblyWithHandler_ProducesNoDiagnostic` | Referenced stream query with stream handler passes |
| `StreamQueryInReferencedAssemblyWithoutHandler_ProducesDiagnostic` | Referenced stream query without handler reports LB1009 |

#### Untested

- Mismatch between `IQuery<TResult>` result type and handler `TResult` type parameter.
- Stream query types that have a standard `IQueryHandler` but no `IStreamQueryHandler`.

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Query-Module.md](../../Query-Module.md)
