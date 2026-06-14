# Contract registration

## Header

- **ID**: `analyzers.missing-contract-on-handled-type`, `analyzers.explicit-contract-registration`
- **Diagnostics**: `LB1007` (Warning), `LB1017` (Warning)
- **Maturity**: GA
- **Summary**: Guards durable command and event contract discovery by checking attribute and configuration registration paths.

## Rule split

### LB1007

Reports for handled durable command or event message types when all of the following are true:

- Type is used by a command or event handler.
- Type does not declare `[MessageContract]`.
- Type is not explicitly registered by `Contracts.Register<T>()`, `Register(typeof(T), ...)`, `RegisterFromAssembly(...)`, or `AddFromAssembly(...)`.

### LB1017

Reports for attributed durable message types when all of the following are true:

- Type declares `[MessageContract(...)]`.
- Type is durable (`ICommand`, `ICommand<TResult>`, or `IEvent`).
- Type is not explicitly registered by `Register` or assembly scanning (`RegisterFromAssembly` or `AddFromAssembly`).

## Bad example

```csharp
using System.Threading;
using System.Threading.Tasks;
using LiteBus.Commands.Abstractions;

public sealed record ProcessPaymentCommand(int PaymentId) : ICommand;

public sealed class ProcessPaymentCommandHandler : ICommandHandler<ProcessPaymentCommand>
{
    public Task HandleAsync(ProcessPaymentCommand command, CancellationToken cancellationToken = default)
        => Task.CompletedTask;
}
```

Expected diagnostic:

- `LB1007` because `ProcessPaymentCommand` has no attribute and no registration.

## Good example

```csharp
using LiteBus.Commands.Abstractions;
using LiteBus.Messaging.Abstractions;

[MessageContract("payments.process-payment", 1)]
public sealed record ProcessPaymentCommand(int PaymentId) : ICommand;

public static class ModuleConfiguration
{
    public static void Configure(ContractsRegistry contracts)
    {
        contracts.Register<ProcessPaymentCommand>("payments.process-payment", 1);
    }
}
```

This avoids both warnings:

- `LB1007` is satisfied by attribute and explicit registration.
- `LB1017` is satisfied by explicit registration.

## Suppression guidance

- Prefer explicit registration over suppression because contract discovery predictability matters in durable paths.
- If registration happens in generated code or external composition, suppress at the narrowest scope and document where registration occurs.
- Do not suppress broadly in `.editorconfig` unless a whole project intentionally relies on runtime-only contract discovery.

## Test coverage

Source: `tests/LiteBus.Analyzers.UnitTests/MissingMessageContractRegistrationAnalyzerTests.cs`, `tests/LiteBus.Analyzers.UnitTests/ExplicitMessageContractRegistrationAnalyzerTests.cs`

| Test method | Verifies |
| --- | --- |
| `MessageWithContractAttribute_ProducesNoDiagnostic` | Attribute satisfies `LB1007` |
| `HandledMessageWithoutContractRegistration_ProducesDiagnostic` | Missing attribute and registration reports `LB1007` |
| `MessageRegisteredThroughTypeOfRegister_ProducesNoDiagnostic` | `Register(typeof(T), ...)` satisfies `LB1007` |
| `ClosedGenericHandledMessage_ProducesClosedTypeRegistrationSuggestion` | `LB1007` message uses closed generic display |
| `MessageRegisteredThroughContractsRegister_ProducesNoDiagnostic` | `Register<T>` satisfies `LB1007` |
| `HandledEventWithoutContractRegistration_ProducesDiagnostic` | Event handlers are included in `LB1007` |
| `HandledMessageCoveredByRegisterFromAssembly_ProducesNoDiagnostic` | `RegisterFromAssembly` satisfies `LB1007` |
| `QueryHandler_ProducesNoDiagnostic` | Query handlers are excluded from `LB1007` |
| `AttributedMessageWithoutExplicitRegistration_ProducesDiagnostic` | Attributed durable type without registration reports `LB1017` |
| `AttributedMessageWithExplicitRegister_ProducesNoDiagnostic` | Explicit `Register<T>` satisfies `LB1017` |
| `AttributedMessageCoveredByRegisterFromAssembly_ProducesNoDiagnostic` | `RegisterFromAssembly` satisfies `LB1017` |
# Contract registration analysis

Two complementary capabilities guard durable message contract registration for commands and events handled in the application.

---

## analyzers.missing-contract-on-handled-type

- **ID**: `analyzers.missing-contract-on-handled-type`
- **Name**: Missing contract on handled durable type
- **Diagnostic**: LB1007 (Warning)
- **Maturity**: GA
- **Summary**: Warns when a handled command or event type lacks `[MessageContract]` and explicit contract registration.

### What it does

At compilation end, for each main command or event handler registration:

1. Skips open generic message type parameters and generic type definitions.
2. Checks whether the message type has `[MessageContract]`.
3. Checks whether `Contracts.Register<T>()` or `RegisterFromAssembly` / `AddFromAssembly` covers the type or its containing assembly.

If neither attribute nor registration is found, reports a warning on the handler location naming the message type and handler.

`Register` detection matches only `IContractWriter` / `IMessageContractRegistry` / `MessageContractBuilder` surfaces, not unrelated `Register<T>()` methods.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1007 |
| Title | Missing message contract registration |
| Severity | Warning |
| Category | LiteBus.Contracts |
| Timing | Compilation end |

**Triggers when** a main command or event handler is registered for a closed message type that lacks both `[MessageContract]` and explicit `Contracts.Register` / `RegisterFromAssembly` coverage in the compilation.

**Message:** `Message type '{0}' is handled by '{1}' but has no durable contract registration. Apply [MessageContract("name", version)] or call Contracts.Register<{2}>(...) during module configuration.`

### Packages

- `LiteBus.Analyzers`

### Requires

- `runtime.contract-registry`
- `runtime.message-contract-attribute`
- `durable-core.envelope-serialization` (persisted contract name/version)

### Invariants

- Durable commands and events that handlers process should declare stable contract identity for envelope persistence and dispatch.

### Out-of-scope

- Does not apply to query types (queries are not durable envelope messages in this model).
- Does not require registration for types only sent via inbox/outbox without handlers in the compilation.
- Warning severity; runtime on-demand contract resolution may still work for attributed types (see LB1017).

### Observability

Build output only. No runtime telemetry. LB1007 appears in the IDE warning list and `dotnet build` output under category `LiteBus.Contracts`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/MissingMessageContractRegistrationAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `MessageWithContractAttribute_ProducesNoDiagnostic` | Handled command with `[MessageContract]` produces no LB1007 |
| `HandledMessageWithoutContractRegistration_ProducesDiagnostic` | Handled command without attribute or registration reports LB1007 on the handler |
| `MessageRegisteredThroughTypeOfRegister_ProducesNoDiagnostic` | Non-generic `Register(typeof(T), ...)` satisfies LB1007 |
| `ClosedGenericHandledMessage_ProducesClosedTypeRegistrationSuggestion` | Closed generic handled message reports constructed type name in LB1007 |
| `MessageRegisteredThroughContractsRegister_ProducesNoDiagnostic` | `Contracts.Register<T>` satisfies LB1007 |
| `HandledEventWithoutContractRegistration_ProducesDiagnostic` | Handled event without contract registration reports LB1007 |
| `HandledMessageCoveredByRegisterFromAssembly_ProducesNoDiagnostic` | `RegisterFromAssembly` covering the message assembly satisfies LB1007 |
| `QueryHandler_ProducesNoDiagnostic` | Query handlers are not subject to LB1007 |

#### Untested

- Durable message types used only via inbox/outbox with no handler in the compilation (handler-driven rule; no fixture).
- Open generic message type definitions skipped by design (no positive/negative generic-definition fixture).

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Inbox.md](../../Inbox.md)
- [Outbox.md](../../Outbox.md)

---

## analyzers.explicit-contract-registration

- **ID**: `analyzers.explicit-contract-registration`
- **Name**: Explicit contract registration recommendation
- **Diagnostic**: LB1017 (Warning)
- **Maturity**: GA
- **Summary**: Warns when a type declares `[MessageContract]` but has no explicit `Contracts.Register` or assembly scan in the compilation.

### What it does

Scans durable command and event types with `[MessageContract]`. When explicit registration or `RegisterFromAssembly` covering the type or assembly is missing, warns that runtime on-demand resolution still works but explicit registration is recommended for predictable discovery.

This is the complement of LB1007: LB1007 fires on unregistered un-attributed handled types; LB1017 fires on attributed types without compose-time registration.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1017 |
| Title | Explicit message contract registration recommended |
| Severity | Warning |
| Category | LiteBus.Contracts |
| Timing | Compilation end |

**Triggers when** a command or event type declares `[MessageContract]` but the compilation has no matching `Contracts.Register<T>` or `RegisterFromAssembly` covering the type or its assembly.

**Message:** `Message type '{0}' declares [MessageContract] but has no explicit Contracts.Register<{0}> or RegisterFromAssembly configuration. Runtime on-demand resolution still works; register explicitly for predictable contract discovery.`

### Packages

- `LiteBus.Analyzers`

### Requires

- `runtime.contract-registry`
- `runtime.message-contract-attribute`

### Invariants

- Attributed durable types should be registered at module configuration when possible, not relied on solely for runtime on-demand resolution.

### Out-of-scope

- Does not error; registration at runtime via `AddFromAssembly` on the message registry is out of band for this rule.
- Does not fire when LB1007 would apply (no attribute on unregistered handled type).

### Observability

Build output only. No runtime telemetry. LB1017 appears in the IDE warning list and `dotnet build` output under category `LiteBus.Contracts`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/ExplicitMessageContractRegistrationAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `AttributedMessageWithoutExplicitRegistration_ProducesDiagnostic` | `[MessageContract]` type without compose-time registration reports LB1017 |
| `AttributedMessageWithExplicitRegister_ProducesNoDiagnostic` | `Contracts.Register<T>` satisfies LB1017 |
| `AttributedMessageCoveredByRegisterFromAssembly_ProducesNoDiagnostic` | `RegisterFromAssembly` satisfies LB1017 |

#### Untested

- Attributed event types without explicit registration (command path covered; event symmetry not isolated).
- Contract name or version mismatch between attribute and `Register` arguments (no cross-check rule).

### Deep docs

- [Analyzers.md](../../Analyzers.md) (Contract registration split section)
