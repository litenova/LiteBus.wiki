# Shared contract builder

## Header

- **ID**: `hosting.shared-contract-builder`
- **Name**: Shared contract builder on `ILiteBusBuilder`
- **Maturity**: GA
- **Summary**: Allows cross-module contract registration once on `ILiteBusBuilder.Contracts`.

## What it does

The `AddLiteBus(Action<ILiteBusBuilder>)` overload exposes `ILiteBusBuilder.Contracts` as a shared `IContractWriter`. These registrations are deferred and replayed when message modules build. This enables one composition callback to register contracts once for inbox, outbox, and transport paths.

## Public surface

### Consumer contracts

- `ILiteBusBuilder.Contracts` (`IContractWriter`)
- `ILiteBusBuilder.Modules` (`IModuleRegistry`)

### Registration

- Available in both Microsoft DI and Autofac `AddLiteBus(Action<ILiteBusBuilder>)` overloads.

## Packages

- `LiteBus.Runtime`
- `LiteBus.Messaging.Abstractions`

## Requires

- `hosting.add-lite-bus-microsoft-di` or `hosting.add-lite-bus-autofac`
- `runtime.contract-registry`

## Invariants

- Shared contracts are applied during module build, not at callback declaration time.
- Shared contracts and module-local contracts can coexist in one composition.

## Non-goals

- Not a replacement for module-local contract registration when per-module ownership is required.
- Not an API for runtime contract mutation.

## Observability

No direct signals. Contract mismatches are surfaced at runtime by consumers resolving contract names and versions.

## Test coverage

### Covered use cases

#### `LiteBusBuilderTests.AddLiteBus_WithSharedContracts_ShouldRegisterContractsInResolvedRegistry`

- **Use case**: shared contract registration path
- **Test kind**: Unit
- **Description**: registers shared contract through `builder.Contracts`
- **Behavior**: resolves contract registry after composition
- **Expected outcome**: configured contract resolves to expected type
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/LiteBusBuilderTests.cs`

#### `LiteBusBuilderTests.AddLiteBus_WithSharedAndModuleContracts_ShouldApplyBothWithoutConflict`

- **Use case**: mixed shared and module contracts
- **Test kind**: Unit
- **Description**: registers one shared and one module contract
- **Behavior**: resolves both contracts from registry
- **Expected outcome**: both mappings exist with expected versions
- **Remarks**: `tests/LiteBus.Runtime.UnitTests/LiteBusBuilderTests.cs`

### Untested use cases

| Gap | Priority | Notes |
| --- | --- | --- |
| Conflict resolution when duplicate shared registrations point to different types | Medium | Expected behavior depends on registry rules in messaging axis. |

### Out-of-scope use cases

- Runtime mutation of contracts after host start.

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Migration guide v6](../../Migration-Guide-v6.md)
# Shared contract builder

## Header

- **ID**: `hosting.shared-contract-builder`
- **Name**: Shared contract builder (`ILiteBusBuilder`)
- **Maturity**: GA
- **Summary**: Defers message contract registration across multiple modules from a single `AddLiteBus` callback.

## What it does

`ILiteBusBuilder` exposes `Contracts` (`IContractWriter`) and `Modules` (`IModuleRegistry`). Contract registrations on the builder are stored in a `MessageContractBuilder` and replayed when `MessageModule` builds, sharing one `IMessageContractRegistry` across semantic and durable modules.

This avoids repeating identical `Contracts.Register<T>(name, version)` calls in separate inbox and outbox module lambdas.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `ILiteBusBuilder` | `Contracts` | Deferred `IContractWriter`; replayed at `MessageModule.Build()` |
| `ILiteBusBuilder` | `Modules` | Same `IModuleRegistry` passed to `AddLiteBus` |
| `LiteBusBuilder` | (internal) | Constructs builder with registry and `MessageContractBuilder` |
| `IContractWriter` | `Register<T>(name, version)` | Compose-time contract registration (messaging abstractions) |
| `MessageContractBuilder` | (internal) | Stores deferred registrations until replay |

Entry overload: `IServiceCollection.AddLiteBus(Action<ILiteBusBuilder>)` and `ContainerBuilder.AddLiteBus(Action<ILiteBusBuilder>)` only; the `Action<IModuleRegistry>` overload does not expose the builder.

Namespace: `LiteBus.Runtime.Composition` (`ILiteBusBuilder`), `LiteBus.Extensions.Microsoft.DependencyInjection` / `LiteBus.Extensions.Autofac` (entry).

## Packages

- `LiteBus.Runtime` (`LiteBusBuilder`, `ILiteBusBuilder`)
- `LiteBus.Messaging.Abstractions` (`IContractWriter`, `MessageContractBuilder`)

## Requires

- `hosting.add-lite-bus-microsoft-di` or `hosting.add-lite-bus-autofac` (builder is only available through those entry points)
- `runtime.contract-registry` (messaging axis)

## Invariants

- Shared contracts apply to the module configuration context set before modules build.
- Contract registration remains compose-time only; runtime contract mutation is not supported.

## Non-goals

- Does not replace per-module `Contracts.Register` on inbox/outbox builders when contracts differ per axis.
- Does not register handlers or modules by itself.

## Observability

None. Contract registration does not emit metrics or health signals. Missing contract registration at runtime is covered by analyzers (LB1007, LB1017) and dispatch failures, not hosting observability.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `AddLiteBus_WithSharedContracts_ShouldRegisterContractsInResolvedRegistry` | `LiteBus.Runtime.UnitTests` |
| `AddLiteBus_WithSharedAndModuleContracts_ShouldApplyBothWithoutConflict` | `LiteBus.Runtime.UnitTests` |

### Untested

- Shared contracts through Autofac `AddLiteBus` with `ILiteBusBuilder`.
- Contract version conflict between shared and per-module registrations.
- Deferred replay timing relative to `MessageModule.Build()` (asserted only through resolved registry).

### Out-of-scope

- Per-module `Contracts.Register` when contracts differ per axis (supported; not builder-only).
- Handler or module registration on `ILiteBusBuilder` beyond `Modules`.
- Runtime contract mutation after compose.

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Architecture](../../Architecture.md)
