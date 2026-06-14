# Open generic handlers

## Header

- **ID**: `analyzers.open-generic-handler-shape`
- **Diagnostic**: `LB1005` (Error)
- **Maturity**: GA
- **Summary**: Reports open generic handler definitions that expose an unsupported generic arity for bare message-type handler shapes.

## Trigger conditions

`LB1005` reports when all of the following are true:

- Handler type is generic.
- Handler type uses a bare message type parameter in the first handler interface type argument.
- Open generic handler definition exposes type parameter count other than 1.

Diagnostic locations include:

- Type declaration location.
- `typeof(...)` registration location when unsupported handler is referenced in `typeof` expression.

## Bad example

```csharp
using System.Threading;
using System.Threading.Tasks;
using LiteBus.Commands.Abstractions;

public sealed class InvalidLogger<TCommand, TContext> : ICommandPreHandler<TCommand>
    where TCommand : ICommand
{
    public Task PreHandleAsync(TCommand command, CancellationToken cancellationToken = default)
        => Task.CompletedTask;
}
```

Expected diagnostic:

- `LB1005` with arity `2`.

## Good example

```csharp
using System.Threading;
using System.Threading.Tasks;
using LiteBus.Commands.Abstractions;

public sealed class CommandLogger<TCommand> : ICommandPreHandler<TCommand>
    where TCommand : ICommand
{
    public Task PreHandleAsync(TCommand command, CancellationToken cancellationToken = default)
        => Task.CompletedTask;
}
```

## Suppression guidance

- Refactor unsupported generic handler types to one message type parameter.
- Keep auxiliary generic context in constructor dependencies or closed helper services.
- Do not suppress unless compatibility with a fixed external generic contract is required.

## Test coverage

Source: `tests/LiteBus.Analyzers.UnitTests/UnsupportedOpenGenericHandlerAnalyzerTests.cs`

| Test method | Verifies |
| --- | --- |
| `SupportedOpenGenericHandler_ProducesNoDiagnostic` | One-parameter open generic handler is valid |
| `UnsupportedOpenGenericHandler_ProducesDiagnostic` | Unsupported declaration reports `LB1005` |
| `TypeOfUnsupportedOpenGenericHandler_ProducesDiagnostic` | `typeof(InvalidLogger<,>)` usage also reports `LB1005` |
# Open generic handler shape

## analyzers.open-generic-handler-shape

- **ID**: `analyzers.open-generic-handler-shape`
- **Name**: Open generic handler arity check
- **Diagnostic**: LB1005 (Error)
- **Maturity**: GA
- **Summary**: Reports open generic handler types that expose more than one type parameter on the handler type itself.

### What it does

LiteBus open generic handlers must expose exactly one type parameter on the handler type that corresponds to the handled message type. The analyzer reports:

- Handler type declarations with unsupported generic arity on the type.
- `typeof` expressions used in registration that refer to unsupported open generic handler shapes.

Supported patterns follow `HandlerAnalysis.IsUnsupportedOpenGenericHandler` (for example `MyHandler<TCommand>` implementing `ICommandHandler<TCommand>`).

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1005 |
| Title | Unsupported open generic handler |
| Severity | Error |
| Category | LiteBus.Handlers |
| Timing | Syntax node (type declaration or `typeof`) |

**Triggers when** an open generic handler type exposes more than one type parameter on the handler type itself, or a `typeof` registration expression refers to such a shape.

**Message:** `Open generic handler '{0}' exposes {1} type parameters. LiteBus open generic handlers must expose exactly one type parameter that matches the handled message type.`

### Packages

- `LiteBus.Analyzers`

### Requires

- `mediator.generic-messages-handlers`

### Invariants

- Open generic LiteBus handlers use a single message type parameter on the handler class.

### Out-of-scope

- Does not validate that the type parameter matches the handler interface type argument (only arity).
- Does not restrict closed generic handlers.

### Observability

Build output only. No runtime telemetry. LB1005 appears in the IDE error list and `dotnet build` output under category `LiteBus.Handlers`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/UnsupportedOpenGenericHandlerAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `SupportedOpenGenericHandler_ProducesNoDiagnostic` | Single-parameter open generic pre-handler produces no LB1005 |
| `UnsupportedOpenGenericHandler_ProducesDiagnostic` | Handler type with two type parameters reports LB1005 |
| `TypeOfUnsupportedOpenGenericHandler_ProducesDiagnostic` | `typeof(InvalidHandler<,>)` registration expression reports LB1005 |

#### Untested

- Closed generic handlers with invalid arity (out of scope by design).
- Open generic main command handler with valid single parameter (pre-handler path covered only).

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Generic-Messages-and-Handlers.md](../../Generic-Messages-and-Handlers.md)
