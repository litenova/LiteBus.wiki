# Transactional outbox wiring

## Header

- **ID**: `analyzers.transactional-outbox-dbcontext`
- **Diagnostic**: `LB1013` (Warning)
- **Maturity**: GA
- **Summary**: Reports public constructors that inject `ITransactionalOutboxStore` without also injecting a `DbContext` in the same constructor signature.

## Trigger conditions

`LB1013` reports when:

- Named type has a public constructor.
- Constructor has a parameter implementing or equal to `ITransactionalOutboxStore`.
- Constructor has no parameter type that inherits from `DbContext`.

## Bad example

```csharp
using LiteBus.Outbox.Abstractions;

public sealed class OrderService
{
    public OrderService(ITransactionalOutboxStore outbox)
    {
    }
}
```

Expected diagnostic:

- `LB1013` on constructor declaration.

## Good example

```csharp
using LiteBus.Outbox.Abstractions;
using Microsoft.EntityFrameworkCore;

public sealed class AppDbContext : DbContext
{
}

public sealed class OrderService
{
    public OrderService(ITransactionalOutboxStore outbox, AppDbContext dbContext)
    {
    }
}
```

## Suppression guidance

- Keep outbox enqueue and domain persistence in the same EF unit of work.
- Suppress only for adapter layers that intentionally resolve `DbContext` through factory or ambient scope and cannot express it in constructor parameters.
- Include a comment describing the alternate transaction boundary.

## Test coverage

Source: `tests/LiteBus.Analyzers.UnitTests/TransactionalOutboxWithoutDbContextAnalyzerTests.cs`

| Test method | Verifies |
| --- | --- |
| `TransactionalOutboxWithoutDbContext_ShouldReportMissingDbContext` | Missing `DbContext` alongside transactional outbox store reports `LB1013` |

Untested in this suite:

- Positive path where constructor includes `DbContext`.
- Multi-constructor types where one constructor is valid and one is invalid.
# Transactional outbox wiring

## analyzers.transactional-outbox-dbcontext

- **ID**: `analyzers.transactional-outbox-dbcontext`
- **Name**: Transactional outbox requires DbContext
- **Diagnostic**: LB1013 (Warning)
- **Maturity**: GA
- **Summary**: Warns when a public constructor injects `ITransactionalOutboxStore` without a `DbContext` in the same constructor.

### What it does

Mirrors LB1016 for the outbox axis. When a public constructor parameter implements `ITransactionalOutboxStore` and no parameter inherits from `DbContext`, reports a warning.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1013 |
| Title | Transactional outbox without DbContext |
| Severity | Warning |
| Category | LiteBus.Outbox |
| Timing | Syntax node (constructor) |

**Triggers when** a public instance constructor injects `ITransactionalOutboxStore` and no parameter inherits from EF Core `DbContext`.

**Message:** `Type '{0}' injects ITransactionalOutboxStore but does not inject a DbContext in the same constructor. Transactional outbox requires an active EF Core unit of work.`

### Packages

- `LiteBus.Analyzers`

### Requires

- `durable-core.transactional-outbox`

### Invariants

- Transactional outbox enqueue should occur in the same EF unit of work as domain persistence.

### Out-of-scope

- Same limitations as LB1016 for non-EF stores and indirect context access.
- Does not analyze `IOutbox` or non-transactional `IOutboxStore` injection.

### Observability

Build output only. No runtime telemetry. LB1013 appears in the IDE warning list and `dotnet build` output under category `LiteBus.Outbox`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/TransactionalOutboxWithoutDbContextAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `TransactionalOutboxWithoutDbContext_ShouldReportMissingDbContext` | Constructor with `ITransactionalOutboxStore` only reports LB1013 |

#### Untested

- Constructor with both `ITransactionalOutboxStore` and a derived `DbContext` (pass path).
- Non-transactional `IOutbox` injection (out of scope; no fixture needed).

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Transactional-Messaging-Writes.md](../../Transactional-Messaging-Writes.md)
