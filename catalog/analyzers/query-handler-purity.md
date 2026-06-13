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
