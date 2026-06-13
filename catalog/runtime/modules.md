# Module contract

## Header

- **ID**: `runtime.modules`
- **Name**: Module contract (`IModule`)
- **Maturity**: GA
- **Summary**: Every LiteBus feature ships as an `IModule` that registers services and shared context during host composition.

## What it does

`IModule` is the single extension point for adding behavior to a LiteBus host. Each module receives an `IModuleConfiguration` during startup and uses it to register dependency descriptors, publish shared context objects (such as `IMessageRegistry`), and declare manifest entries for startup tasks, background services, and diagnostic probes.

Modules run once at compose time. They do not execute message handling logic themselves; they wire the types that do.

## Public surface

### Consumer contracts

- **`IModule`**: Implement on custom feature or adapter packages. Override `Build(IModuleConfiguration)` to register services and manifest entries.
- **`ICompositeModule`**: Parent modules that declare child modules at registration time (see [composite-modules](composite-modules.md)).
- **`IRequires<TModule>`**: Marker interface declaring module prerequisites (see [module-dependencies](module-dependencies.md)).

### Invocation

- **`IModule.Build(IModuleConfiguration configuration)`**: Called once per module in topological order after `IModuleRegistry.BuildOrder()`. Registers `DependencyDescriptor` entries, shared context, and manifest hooks.

### Registration

Modules register through `IModuleRegistry.Register(IModule)` inside the `AddLiteBus` configuration callback. Duplicate module **types** throw `LiteBusConfigurationException`.

### Extension points

Custom modules compose storage, dispatch, ingress, or semantic mediators by implementing `IModule` and optionally `ICompositeModule` / `IRequires<TModule>`.

## Packages

- `LiteBus.Runtime.Abstractions` (contract)
- `LiteBus.Runtime` (internal registry and configuration implementations)

## Requires

None. This is the root composition contract.

## Invariants

- `Build()` runs after `IModuleRegistry.BuildOrder()` resolves dependency order and before the DI adapter materializes descriptors.
- Modules must not register host framework types directly (`IHostedService`, ASP.NET types). Use `RegisterStartupTask`, `RegisterBackgroundService`, and `RegisterDiagnosticCheck` on `IModuleConfiguration` instead.
- Duplicate registration of the same module **type** throws `LiteBusConfigurationException` at compose time.

## Non-goals

- Does not define message semantics (commands vs events). Semantic modules build on `MessageModule`.
- Does not execute startup tasks or background loops. The [hosting](../hosting/README.md) axis runs manifest entries.
- Does not replace application DI container configuration outside LiteBus module `Build()` callbacks.

## Observability

No dedicated meters or activities at the module contract level.

**Alternatives**

- Register `IDiagnosticCheck` implementations through `IModuleConfiguration.RegisterDiagnosticCheck` for compose-time probes surfaced on `LiteBusHostManifest` (hosting axis executes them).
- Application logging inside custom `Build()` methods is consumer-owned.

## Deep docs

- [Extensibility](../../Extensibility.md)
- [Architecture](../../Architecture.md) (startup model)

## Test coverage

### Covered

#### `ModuleConfigurationTests.RegisterStartupTask_ShouldPreserveFirstRegistrationOrderAndDeduplicate`

- **Use case**: When a module registers startup tasks during `Build()`, manifest order is stable and duplicates are ignored.
- **Test kind**: Unit
- **Description**: Two registrations of the same startup task type plus a distinct second type.
- **Behavior**: `RegisterStartupTask` called from test module `Build()`.
- **Expected outcome**: Manifest lists distinct types in first-registration order.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationTests.RegisterBackgroundService_ShouldPreserveFirstRegistrationOrderAndDeduplicate`

- **Use case**: When a module registers background services during `Build()`, manifest order is stable and duplicates are ignored.
- **Test kind**: Unit
- **Description**: Duplicate and distinct background service types registered through configuration.
- **Behavior**: `RegisterBackgroundService` on `IModuleConfiguration`.
- **Expected outcome**: Single entry per type; order preserved.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationTests.RegisterBackgroundService_WhenTypeImplementsStartupTask_ShouldThrow`

- **Use case**: When a type implements `IStartupTask`, it cannot register on the background service manifest channel.
- **Test kind**: Unit
- **Description**: Type implementing both channels attempted as background service.
- **Behavior**: `RegisterBackgroundService` with invalid type.
- **Expected outcome**: Exception before manifest commit.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationDiagnosticCheckTests.RegisterDiagnosticCheck_SameTypeTwice_ShouldIgnoreSecondRegistration`

- **Use case**: When a module registers the same diagnostic probe twice, only the first registration is kept.
- **Test kind**: Unit
- **Description**: Duplicate `RegisterDiagnosticCheck` calls with same implementation type.
- **Behavior**: Diagnostic descriptor collection on configuration.
- **Expected outcome**: Single descriptor; second call ignored.
- **Remarks**: `LiteBus.Runtime.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Custom third-party `IModule` with only dependency registration (no manifest hooks) | Yes | No isolated minimal module fixture | Unit | Low |
| `Build()` called twice on same module instance | No (by design) | Not asserted | Unit | Low |

### Out-of-scope use cases

- Manifest entry execution (`DiagnosticCheckRunnerTests`, `MicrosoftBackgroundServiceHostingExtensionsTests`; hosting axis).
- ASP.NET or generic host adapter wiring beyond module `Build()` callback.
