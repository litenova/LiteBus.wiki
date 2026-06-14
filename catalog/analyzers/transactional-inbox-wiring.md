# Transactional inbox wiring

## Header

- **ID**: `analyzers.transactional-inbox-dbcontext`
- **Diagnostic**: `LB1016` (Warning)
- **Maturity**: GA
- **Summary**: Reports public constructors that inject `ITransactionalInboxStore` without also injecting a `DbContext` in the same constructor signature.

## Trigger conditions

`LB1016` reports when:

- Named type has a public constructor.
- Constructor has a parameter implementing or equal to `ITransactionalInboxStore`.
- Constructor has no parameter type that inherits from `DbContext`.

## Bad example

```csharp
using LiteBus.Inbox.Abstractions;

public sealed class OrderService
{
    public OrderService(ITransactionalInboxStore inbox)
    {
    }
}
```

Expected diagnostic:

- `LB1016` on constructor declaration.

## Good example

```csharp
using LiteBus.Inbox.Abstractions;
using Microsoft.EntityFrameworkCore;

public sealed class AppDbContext : DbContext
{
}

public sealed class OrderService
{
    public OrderService(ITransactionalInboxStore inbox, AppDbContext dbContext)
    {
    }
}
```

## Suppression guidance

- Keep transactional inbox operations inside an active EF unit-of-work boundary.
- Suppress only when transactional inbox is wrapped by another service that already guarantees scope and the constructor is a false positive.
- Document the unit-of-work boundary next to suppression.

## Test coverage

Source: `tests/LiteBus.Analyzers.UnitTests/TransactionalInboxWithoutDbContextAnalyzerTests.cs`

| Test method | Verifies |
| --- | --- |
| `TransactionalInboxWithoutDbContext_ProducesDiagnostic` | Missing `DbContext` alongside transactional inbox store reports `LB1016` |

Untested in this suite:

- Positive path where constructor includes `DbContext`.
- Multiple constructor combinations with one valid transactional signature.
# Transactional inbox wiring

## analyzers.transactional-inbox-dbcontext

- **ID**: `analyzers.transactional-inbox-dbcontext`
- **Name**: Transactional inbox requires DbContext
- **Diagnostic**: LB1016 (Warning)
- **Maturity**: GA
- **Summary**: Warns when a public constructor injects `ITransactionalInboxStore` without a `DbContext` in the same constructor.

### What it does

For each public instance constructor on a type, when any parameter implements `ITransactionalInboxStore`, checks whether another parameter inherits from EF Core `DbContext`. If no `DbContext` parameter is present, reports a warning on the constructor.

Transactional inbox writes must share the EF Core unit of work with application data changes.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1016 |
| Title | Transactional inbox without DbContext |
| Severity | Warning |
| Category | LiteBus.Inbox |
| Timing | Syntax node (constructor) |

**Triggers when** a public instance constructor injects `ITransactionalInboxStore` and no parameter inherits from EF Core `DbContext`.

**Message:** `Type '{0}' injects ITransactionalInboxStore but does not inject a DbContext in the same constructor. Transactional inbox requires an active EF Core unit of work.`

### Packages

- `LiteBus.Analyzers`

### Requires

- `durable-core.transactional-inbox`
- Storage EF packages at runtime (not required for analyzer package reference)

### Invariants

- Transactional inbox store usage in EF-hosted services should occur in the same constructor scope as the active `DbContext`.

### Out-of-scope

- Does not verify `DbContext` is the same instance bound to the store at runtime.
- Does not apply to PostgreSQL or other non-EF transactional inbox paths.
- Does not require `DbContext` on constructors that only use non-transactional `IInbox` or `IInboxStore`.
- Warning only; non-EF transactional patterns may suppress intentionally.

### Observability

Build output only. No runtime telemetry. LB1016 appears in the IDE warning list and `dotnet build` output under category `LiteBus.Inbox`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/TransactionalInboxWithoutDbContextAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `TransactionalInboxWithoutDbContext_ProducesDiagnostic` | Constructor with `ITransactionalInboxStore` only reports LB1016 |

#### Untested

- Constructor with both `ITransactionalInboxStore` and a derived `DbContext` (pass path).
- `ITransactionalInbox<TContext>` generic store without a matching context parameter type.

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Transactional-Messaging-Writes.md](../../Transactional-Messaging-Writes.md)
