# Query handler purity

## Header

- **ID**: `analyzers.query-handler-purity`
- **Diagnostic**: `LB1003` (Warning)
- **Maturity**: GA
- **Summary**: Reports query and stream query handlers that depend on side-effecting mediator, inbox, outbox, or transport APIs.

## Trigger conditions

`LB1003` runs on types implementing:

- `IQueryHandler<TQuery, TResult>`
- `IStreamQueryHandler<TQuery, TResult>`

It reports when a dependency type in constructor parameters, method parameters, fields, or properties matches or implements one of the impure APIs:

- `ICommandMediator`, `IEventMediator`, `IQueryMediator`
- `IInbox`, `ITransactionalInbox<T>`, `IInboxStore`, `ITransactionalInboxStore`
- `IOutbox`, `IOutboxStore`, `ITransactionalOutboxStore`
- `IMessageTransport`

The analyzer reports each impure dependency metadata type once per handler.

## Bad example

```csharp
using System.Threading;
using System.Threading.Tasks;
using LiteBus.Commands.Abstractions;
using LiteBus.Queries.Abstractions;

public sealed record GetUserQuery(int UserId) : IQuery<string>;

public sealed class GetUserQueryHandler : IQueryHandler<GetUserQuery, string>
{
    private readonly ICommandMediator _commandMediator;

    public GetUserQueryHandler(ICommandMediator commandMediator)
    {
        _commandMediator = commandMediator;
    }

    public Task<string> HandleAsync(GetUserQuery query, CancellationToken cancellationToken = default)
        => Task.FromResult("user");
}
```

Expected diagnostic:

- `LB1003` for dependency `LiteBus.Commands.Abstractions.ICommandMediator`.

## Good example

```csharp
using System.Threading;
using System.Threading.Tasks;
using LiteBus.Queries.Abstractions;

public sealed record GetUserQuery(int UserId) : IQuery<string>;

public sealed class GetUserQueryHandler : IQueryHandler<GetUserQuery, string>
{
    public Task<string> HandleAsync(GetUserQuery query, CancellationToken cancellationToken = default)
        => Task.FromResult("user");
}
```

## Suppression guidance

- Prefer splitting reads and writes rather than suppressing this warning.
- If a read path must trigger side effects for legacy reasons, isolate that behavior and document the reason next to the suppression.
- Keep suppression at handler scope, not project scope.

## Test coverage

Source: `tests/LiteBus.Analyzers.UnitTests/QueryHandlerImpurityAnalyzerTests.cs`

| Test method | Verifies |
| --- | --- |
| `PureQueryHandler_ProducesNoDiagnostic` | Pure query handler is accepted |
| `QueryHandlerWithCommandMediator_ProducesDiagnostic` | `ICommandMediator` dependency reports `LB1003` |
| `QueryHandlerWithInbox_ProducesDiagnostic` | `IInbox` dependency reports `LB1003` |
| `QueryHandlerWithTransactionalInbox_ProducesDiagnostic` | `IInboxStore` dependency reports `LB1003` |
| `StreamQueryHandlerWithCommandMediator_ProducesDiagnostic` | Stream query handlers are covered |
| `QueryHandlerWithImpureField_ProducesDiagnostic` | Field dependency on `IEventMediator` reports `LB1003` |
| `QueryHandlerWithMessageTransport_ProducesDiagnostic` | `IMessageTransport` dependency reports `LB1003` |
# Query handler purity

## analyzers.query-handler-purity

- **ID**: `analyzers.query-handler-purity`
- **Name**: Query handler side-effect guard
- **Diagnostic**: LB1003 (Warning)
- **Maturity**: GA
- **Summary**: Warns when a query or stream query handler depends on command, event, inbox, outbox, or transport APIs.

### What it does

For types implementing `IQueryHandler<TQuery, TResult>` or `IStreamQueryHandler<TQuery, TResult>`, the analyzer inspects constructor parameters, method parameters (including local functions), fields, and properties. When a dependency type matches a known impure interface, it reports a warning once per dependency metadata name per handler type.

Impure dependency types include:

| Dependency | Role |
| --- | --- |
| `ICommandMediator` | Sends commands |
| `IEventMediator` | Publishes events |
| `IQueryMediator` | Nested queries (discouraged for purity) |
| `IInbox`, `ITransactionalInbox<T>`, inbox stores | Durable inbox writes |
| `IOutbox`, outbox stores | Durable outbox writes |
| `IMessageTransport` | Direct broker publish/consume |

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1003 |
| Title | Query handler impurity |
| Severity | Warning |
| Category | LiteBus.Handlers |
| Timing | Syntax node (handler declaration) |

**Triggers when** a type implementing `IQueryHandler<TQuery, TResult>` or `IStreamQueryHandler<TQuery, TResult>` declares a constructor parameter, method parameter, field, or property whose type matches a known impure dependency (see table above). One warning per impure dependency metadata name per handler type.

**Message:** `Query handler '{0}' depends on '{1}'. Query handlers should be side-effect free and must not use command, event, inbox, or outbox APIs.`

### Packages

- `LiteBus.Analyzers`

### Requires

- `mediator.queries` (query handler model)

### Invariants

- Query handlers should be side-effect free relative to LiteBus mediation and durable messaging APIs.

### Out-of-scope

- Does not analyze method bodies for mediator calls obtained indirectly (for example via `IServiceProvider`).
- Does not flag database `DbContext`, HTTP clients, or arbitrary application services.
- Does not apply to command or event handlers.
- Severity is Warning, not Error; teams may suppress with justification.

### Observability

Build output only. No runtime telemetry. LB1003 appears in the IDE warning list and `dotnet build` output under category `LiteBus.Handlers`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/QueryHandlerImpurityAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `PureQueryHandler_ProducesNoDiagnostic` | Query handler with no impure dependencies produces no LB1003 |
| `QueryHandlerWithCommandMediator_ProducesDiagnostic` | Constructor-injected `ICommandMediator` reports LB1003 |
| `QueryHandlerWithInbox_ProducesDiagnostic` | Constructor-injected `IInbox` reports LB1003 |
| `QueryHandlerWithTransactionalInbox_ProducesDiagnostic` | Constructor-injected `IInboxStore` reports LB1003 |
| `StreamQueryHandlerWithCommandMediator_ProducesDiagnostic` | Stream query handler with `ICommandMediator` reports LB1003 |
| `QueryHandlerWithImpureField_ProducesDiagnostic` | Impure `IEventMediator` field reports LB1003 |
| `QueryHandlerWithMessageTransport_ProducesDiagnostic` | Constructor-injected `IMessageTransport` reports LB1003 |

#### Untested

- `IQueryMediator`, `IOutbox`, and transactional outbox store dependencies (listed impure types without dedicated fixtures).
- `IEventMediator` or other impure types only on constructor or method parameters (field path covered).
- Indirect mediator resolution through `IServiceProvider` or method-body-only usage.

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Query-Module.md](../../Query-Module.md)
