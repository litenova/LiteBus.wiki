# Composition builder surface

## Header

- **ID**: `runtime.litebus-builder`
- **Name**: Composition builder surface (`ILiteBusBuilder`)
- **Maturity**: GA
- **Summary**: Fluent callback object exposing the module registry and deferred shared contract registrations.

## What it does

`ILiteBusBuilder` is the parameter type for `AddLiteBus` configuration callbacks. It pairs `IModuleRegistry Modules` with `IContractWriter Contracts` backed by a `MessageContractBuilder`. Contract registrations made on `builder.Contracts` during the callback are deferred until `MessageModule.Build()` replays them onto the live `IMessageContractRegistry` singleton.

This lets applications register durable message contracts once at the top level without reaching into individual module builders.

## Public surface

### Invocation

- **`ILiteBusBuilder.Modules`**: `IModuleRegistry` for `Register(IModule)` and module extension methods.
- **`ILiteBusBuilder.Contracts`**: `IContractWriter` / deferred `MessageContractBuilder` for top-level contract registration.

### Registration

Created by `AddLiteBus` hosting adapters. Consumer code uses the callback parameter:

```csharp
services.AddLiteBus(builder =>
{
    builder.Modules.AddMessageModule(m => m.RegisterFromAssembly(typeof(MyCommand).Assembly));
    builder.Contracts.Register<MyCommand>("my.command", 1);
});
```

### Configuration

Deferred contracts apply when `MessageModule` builds and finds a non-empty `MessageContractBuilder` in module configuration context.

## Packages

- `LiteBus.Runtime` (builder implementation)
- `LiteBus.Runtime.Extensions.Microsoft.DependencyInjection` (creates builder during `AddLiteBus`; hosting axis)

## Requires

- [runtime.module-registry](module-registry.md)
- [runtime.contract-registry](contract-registry.md)

## Invariants

- Deferred contract registrations apply only when `MessageModule` builds and finds a non-empty `MessageContractBuilder` in module configuration context.
- The same `MessageContractBuilder` instance is shared between `LiteBusBuilder` and the module configuration context populated by the hosting adapter.
- Module registration through `builder.Modules` follows the same freeze rules as direct `IModuleRegistry` use.

## Non-goals

- Does not register modules by itself; the callback must call `Register`.
- Does not replace per-module `MessageModuleBuilder.Contracts` for feature-local contract registration.
- Does not apply contracts at runtime after the host is built.

## Observability

No dedicated meters or activities.

**Alternatives**

- Contract registration failures throw at `MessageModule.Build()` or first `GetContract` call; log compose exceptions at the `AddLiteBus` call site.

## Deep docs

- [Architecture](../../Architecture.md) (contracts and serialization)
- [Migration Guide v6](../../Migration-Guide-v6.md) (registry lifecycle)

## Test coverage

### Covered

#### `LiteBusBuilderTests.AddLiteBus_WithSharedContracts_ShouldRegisterContractsInResolvedRegistry`

- **Use case**: Contracts registered on `builder.Contracts` during `AddLiteBus` replay onto the live registry.
- **Test kind**: Unit
- **Description**: `AddLiteBus` callback registers contract on shared builder.
- **Behavior**: Full compose with `MessageModule`.
- **Expected outcome**: `IMessageContractRegistry` resolves registered contract after build.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `LiteBusBuilderTests.AddLiteBus_WithSharedAndModuleContracts_ShouldApplyBothWithoutConflict`

- **Use case**: Top-level shared contracts merge with module-local contract registration without conflict.
- **Test kind**: Unit
- **Description**: Contracts on both `builder.Contracts` and `MessageModuleBuilder.Contracts`.
- **Behavior**: `AddLiteBus` compose.
- **Expected outcome**: Both contract sets available on registry.
- **Remarks**: `LiteBus.Runtime.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| `ILiteBusBuilder` behavior when `MessageModule` is omitted from the graph | Yes | Deferred contracts never replay | Unit | Medium |
| Autofac `AddLiteBus` with shared contracts | Yes | Only Microsoft DI fixture | Integration | Low |

### Out-of-scope use cases

- Microsoft DI and Autofac `AddLiteBus` adapter internals beyond contract replay (hosting axis).
- Module registration ordering inside the callback (covered under module-registry).
