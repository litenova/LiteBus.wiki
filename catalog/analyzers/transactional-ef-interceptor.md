# Transactional EF interceptor

## Header

- **ID**: `analyzers.transactional-ef-interceptor`
- **Diagnostic**: `LB1015` (Warning)
- **Maturity**: GA
- **Summary**: Reports transactional EF inbox or outbox storage configuration that calls `EnforceTransactionalSetup()` without `EnableSaveChangesInterceptor()` in the same scope.

## Trigger conditions

`LB1015` reports when:

- Invocation matches `EnforceTransactionalSetup()` on:
  - `EfCoreInboxStorageModuleBuilder`, or
  - `EfCoreOutboxStorageModuleBuilder`.
- No `EnableSaveChangesInterceptor()` invocation is found in the same enclosing callback or method scope.

## Bad example

```csharp
public static void Configure(EfCoreOutboxStorageModuleBuilder builder)
{
    builder.EnforceTransactionalSetup();
}
```

Expected diagnostic:

- `LB1015` with axis text `Outbox EF Core storage configuration`.

## Good example

```csharp
public static void Configure(EfCoreInboxStorageModuleBuilder builder)
{
    builder.EnableSaveChangesInterceptor();
    builder.EnforceTransactionalSetup();
}
```

## Suppression guidance

- Prefer adding interceptor enablement rather than suppressing.
- Suppress only if interceptor registration occurs in generated or external configuration and cannot be represented in same scope.
- Keep suppression near the affected configuration block.

## Test coverage

Source: `tests/LiteBus.Analyzers.UnitTests/TransactionalStorageWithoutInterceptorAnalyzerTests.cs`

| Test method | Verifies |
| --- | --- |
| `TransactionalOutboxWithoutInterceptor_ProducesDiagnostic` | Missing interceptor reports `LB1015` |
| `TransactionalInboxWithInterceptor_ProducesNoDiagnostic` | Interceptor in same scope satisfies the rule |
# Transactional EF interceptor

## analyzers.transactional-ef-interceptor

- **ID**: `analyzers.transactional-ef-interceptor`
- **Name**: Transactional EF requires save interceptor
- **Diagnostic**: LB1015 (Warning)
- **Maturity**: GA
- **Summary**: Warns when inbox or outbox EF storage calls `EnforceTransactionalSetup()` without `EnableSaveChangesInterceptor()` in the same configuration scope.

### What it does

When module configuration invokes `EnforceTransactionalSetup()` on:

- `EfCoreInboxStorageModuleBuilder`
- `EfCoreOutboxStorageModuleBuilder`

the analyzer searches the enclosing configuration scope (lambda, method, or constructor body) for a call to `EnableSaveChangesInterceptor()`. If missing, reports a warning naming inbox or outbox EF storage configuration.

Scope is syntactic: sibling calls inside the same module builder callback satisfy the rule.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1015 |
| Title | Transactional storage without interceptor |
| Severity | Warning |
| Category | LiteBus.Configuration |
| Timing | Invocation (syntax node) |

**Triggers when** `EnforceTransactionalSetup()` is invoked on `EfCoreInboxStorageModuleBuilder` or `EfCoreOutboxStorageModuleBuilder` without a sibling `EnableSaveChangesInterceptor()` call in the same syntactic scope.

**Message:** `{0} calls EnforceTransactionalSetup() without EnableSaveChangesInterceptor() in the same configuration scope. Transactional inbox and outbox require the EF Core save-changes interceptor.`

### Packages

- `LiteBus.Analyzers`
- Runtime: `LiteBus.Inbox.Storage.EntityFrameworkCore`, `LiteBus.Outbox.Storage.EntityFrameworkCore`

### Requires

- `durable-core.transactional-inbox` or `durable-core.transactional-outbox`
- EF Core storage adapters

### Invariants

- Transactional inbox and outbox with EF require the save-changes interceptor so envelope rows commit with application `SaveChanges`.

### Out-of-scope

- Does not apply to PostgreSQL or InMemory storage modules.
- Does not verify interceptor is registered in DI globally; only module builder callback scope.
- `EnableSaveChangesInterceptor` in a different method from `EnforceTransactionalSetup` may not satisfy the analyzer.

### Observability

Build output only. No runtime telemetry. LB1015 appears in the IDE warning list and `dotnet build` output under category `LiteBus.Configuration`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/TransactionalStorageWithoutInterceptorAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `TransactionalOutboxWithoutInterceptor_ProducesDiagnostic` | Outbox EF `EnforceTransactionalSetup()` without interceptor in scope reports LB1015 |
| `TransactionalInboxWithInterceptor_ProducesNoDiagnostic` | Inbox EF builder with both calls in the same scope produces no LB1015 |

#### Untested

- Inbox EF `EnforceTransactionalSetup()` without interceptor (outbox negative path covered; inbox negative not isolated).
- Interceptor and enforce calls split across different methods (documented syntactic scope limit).

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Transactional-Messaging-Writes.md](../../Transactional-Messaging-Writes.md)
