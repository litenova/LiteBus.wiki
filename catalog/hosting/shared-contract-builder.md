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
