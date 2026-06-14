# Cross-assembly handlers

## Header

- **ID**: `analyzers.cross-assembly-handler-name`
- **Diagnostic**: `LB1012` (Warning)
- **Maturity**: GA
- **Summary**: Warns when handler simple names are duplicated across different assemblies, which can cause ambiguous or duplicate registration through assembly scanning.

## Trigger conditions

`LB1012` reports when:

- Handler registrations are collected from source and eligible referenced assemblies.
- Two or more registrations share the same handler simple name (`HandlerType.Name`).
- Those registrations come from different assemblies.

The warning is name-based, not full type identity based.

## Bad example

```csharp
// AssemblyA
public sealed class SharedHandlerName : ICommandHandler<CommandA> { ... }

// AssemblyB
public sealed class SharedHandlerName : ICommandHandler<CommandB> { ... }
```

Expected diagnostic:

- `LB1012` for `SharedHandlerName` with both assembly names in the message.

## Good example

```csharp
public sealed class BillingCreateOrderHandler : ICommandHandler<CreateOrderCommand> { ... }
public sealed class FulfillmentCreateShipmentHandler : ICommandHandler<CreateShipmentCommand> { ... }
```

Distinct handler names avoid false composition matches during scan-based registration.

## Suppression guidance

- Prefer unique, domain-specific handler names per assembly.
- If duplicate names are intentional, avoid broad assembly scanning or isolate registration scopes.
- Suppress only when registration paths are deterministic and reviewed.

## Test coverage

Source: `tests/LiteBus.Analyzers.UnitTests/DuplicateHandlerAcrossAssembliesAnalyzerTests.cs`

| Test method | Verifies |
| --- | --- |
| `DuplicateHandlerAcrossAssemblies_ShouldReportWhenNameExistsInTwoAssemblies` | Duplicate command handler name across two assemblies reports `LB1012` |
| `DuplicateHandlerNameInSameAssembly_ShouldNotReport` | Name differences in same assembly do not report |
| `DuplicateEventHandlerAcrossAssemblies_ShouldReportWhenNameExistsInTwoAssemblies` | Duplicate event handler name across two assemblies reports `LB1012` |
# Cross-assembly handler names

## analyzers.cross-assembly-handler-name

- **ID**: `analyzers.cross-assembly-handler-name`
- **Name**: Cross-assembly handler name collision
- **Diagnostic**: LB1012 (Warning)
- **Maturity**: GA
- **Summary**: Warns when the same handler class name appears in two or more assemblies, which may cause double registration via `RegisterFromAssembly`.

### What it does

At compilation end, groups all discovered handler types by simple type name (not full namespace). When handlers with the same name live in different assemblies, reports a warning naming the handler and two assembly names.

This is a heuristic for duplicate `RegisterFromAssembly` scans picking up two distinct types that share a class name.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1012 |
| Title | Duplicate handler across assemblies |
| Severity | Warning |
| Category | LiteBus.Handlers |
| Timing | Compilation end |

**Triggers when** two or more handler types from different assemblies share the same simple type name (namespace ignored).

**Message:** `Handler name '{0}' is declared in assemblies '{1}' and '{2}'. RegisterFromAssembly may register both handlers for the same message type.`

### Packages

- `LiteBus.Analyzers`

### Requires

- `runtime.message-registry` (assembly scanning registration)
- `mediator.commands` / `mediator.queries` / `mediator.events` (handlers)

### Invariants

- Handler type names should be unique per assembly scan surface, or registration should be explicit enough to avoid duplicate dispatch.

### Out-of-scope

- Does not require unique names within one assembly (LB1001/LB1010 cover duplicate message handling).
- Does not compare handler logic or message types; only simple name and assembly.
- Same namespace and name in different assemblies always warns, even if only one assembly is registered.

### Observability

Build output only. No runtime telemetry. LB1012 appears in the IDE warning list and `dotnet build` output under category `LiteBus.Handlers`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/DuplicateHandlerAcrossAssembliesAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `DuplicateHandlerAcrossAssemblies_ShouldReportWhenNameExistsInTwoAssemblies` | Same command handler simple name in two assemblies reports LB1012 |
| `DuplicateHandlerNameInSameAssembly_ShouldNotReport` | Distinct handler simple names in one assembly produce no LB1012 |
| `DuplicateEventHandlerAcrossAssemblies_ShouldReportWhenNameExistsInTwoAssemblies` | Same event handler simple name in two assemblies reports LB1012 |

#### Untested

- Same simple name duplicated within one assembly (LB1001/LB1010 territory; LB1012 intentionally silent).
- Query handler name collisions across assemblies (command and event paths covered).

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Extensibility.md](../../Extensibility.md)
