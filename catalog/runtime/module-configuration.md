# Module configuration and shared context

## Header

- **ID**: `runtime.module-configuration`
- **Name**: Module configuration and shared context
- **Maturity**: GA
- **Summary**: Gives each module access to the dependency registry, a typed context bag, and manifest registration hooks.

## What it does

`IModuleConfiguration` is the object passed to every `IModule.Build()` call. It exposes `IDependencyRegistry` for service registration and a context dictionary modules use to share singletons created during composition (for example one `IMessageRegistry` per configuration). `GetOrCreateContext<T>()` is the primary pattern for lazy shared state: the first module to need a registry creates it; later modules receive the same instance.

The configuration object also collects startup tasks, background services, and diagnostic probe descriptors for the host manifest. Registration is deduplicated by implementation type; order follows first registration.

## Public surface

### Invocation

- **`IModuleConfiguration.DependencyRegistry`**: Register `DependencyDescriptor` entries during `Build()`.
- **`GetContext<T>()`**, **`SetContext<T>(T value)`**, **`TryGetContext<T>(out T? value)`**: Typed context bag for cross-module compose-time sharing.
- **`GetOrCreateContext<T>(Func<T> factory)`**: Lazy singleton per context type on this configuration instance.
- **`RegisterStartupTask(Type)`**, **`RegisterBackgroundService(Type)`**, **`RegisterDiagnosticCheck(Type, string name)`**: Collect manifest entries.
- **`StartupTasks`**, **`BackgroundServices`**, **`DiagnosticChecks`**: Read-only views after registration.

### Registration

Created by the hosting adapter per module during the build loop. Context is shared across modules in the same compose graph.

### Extension points

Feature modules store markers (`InboxCoreRegisteredMarker`, registry instances) in context for child adapter validation.

## Packages

- `LiteBus.Runtime.Abstractions`
- `LiteBus.Runtime` (`ModuleConfiguration` implementation)

## Requires

- [runtime.modules](modules.md)
- [runtime.dependency-registry](dependency-registry.md)

## Invariants

- One `IModuleConfiguration` instance is typically created per module during the build loop; context is copied or shared according to the hosting adapter's orchestration (Microsoft DI adapter reuses configuration with shared registry).
- `GetContext<T>()` throws `LiteBusConfigurationException` when the context type was never set and no factory ran.
- `SetContext<T>()` overwrites an existing entry (last writer wins).
- Startup tasks and background services are distinct manifest channels; a type implementing `IStartupTask` cannot register as a background service.
- Duplicate manifest type registration is ignored without reordering.

## Non-goals

- Does not run startup tasks, background services, or diagnostic checks. See [hosting](../hosting/README.md).
- Does not resolve services from the application container at `Build()` time beyond what modules register.
- Is not a general-purpose service locator for application code at runtime.

## Observability

No runtime meters. Diagnostic probe descriptors collected here surface through `LiteBusHostManifest` after `AddLiteBus` completes.

**How to use**

- Read `LiteBusHostManifest.DiagnosticChecks` after compose and wire health endpoints in the hosting axis.
- Probe execution and degraded/unhealthy aggregation belong to `IDiagnosticCheck` runners (hosting axis).

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Architecture](../../Architecture.md)

## Test coverage

### Covered

#### `ModuleConfigurationTests.RegisterStartupTask_ShouldPreserveFirstRegistrationOrderAndDeduplicate`

- **Use case**: Startup task manifest preserves first-registration order and deduplicates types.
- **Test kind**: Unit
- **Description**: Duplicate and distinct startup task registrations.
- **Behavior**: `RegisterStartupTask`.
- **Expected outcome**: Ordered distinct list on `StartupTasks`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationTests.RegisterBackgroundService_ShouldPreserveFirstRegistrationOrderAndDeduplicate`

- **Use case**: Background service manifest preserves order and deduplicates types.
- **Test kind**: Unit
- **Description**: Duplicate and distinct background service registrations.
- **Behavior**: `RegisterBackgroundService`.
- **Expected outcome**: Ordered distinct list on `BackgroundServices`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationTests.RegisterBackgroundService_WhenTypeImplementsStartupTask_ShouldThrow`

- **Use case**: Startup task types cannot use the background service channel.
- **Test kind**: Unit
- **Description**: Type implementing `IStartupTask` passed to `RegisterBackgroundService`.
- **Behavior**: Channel validation.
- **Expected outcome**: Exception.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationTests.GetContext_WhenMissing_ShouldThrowLiteBusConfigurationException`

- **Use case**: Missing context type fails fast on `GetContext<T>()`.
- **Test kind**: Unit
- **Description**: Fresh configuration without `SetContext`.
- **Behavior**: `GetContext<T>()`.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationTests.SetContext_ShouldAllowGetContext`

- **Use case**: Context round-trips after `SetContext`.
- **Test kind**: Unit
- **Description**: Set and get same typed value.
- **Behavior**: `SetContext` then `GetContext`.
- **Expected outcome**: Equal value returned.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationTests.SetContext_WithLaterValue_ShouldOverwriteExistingContext`

- **Use case**: Last writer wins on context overwrite.
- **Test kind**: Unit
- **Description**: Two `SetContext` calls for same type.
- **Behavior**: Overwrite semantics.
- **Expected outcome**: Second value returned by `GetContext`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationTests.TryGetContext_WhenMissing_ShouldReturnFalse`

- **Use case**: Optional context lookup without throw.
- **Test kind**: Unit
- **Description**: `TryGetContext` on empty configuration.
- **Behavior**: Optional lookup.
- **Expected outcome**: `false`, `out` default.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationTests.GetOrCreateContext_ForMessageRegistry_ShouldCreateSeparateInstancesPerConfiguration`

- **Use case**: Each module configuration instance gets isolated context objects.
- **Test kind**: Unit
- **Description**: Two configuration instances each call `GetOrCreateContext<IMessageRegistry>`.
- **Behavior**: Factory invoked per configuration.
- **Expected outcome**: Distinct registry instances.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationTests.GetOrCreateContext_ShouldCreateOnce`

- **Use case**: Factory runs once per context type per configuration.
- **Test kind**: Unit
- **Description**: Multiple `GetOrCreateContext` calls with counting factory.
- **Behavior**: Lazy singleton within configuration.
- **Expected outcome**: Factory invoked once; same instance returned.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationDiagnosticCheckTests.RegisterDiagnosticCheck_SameTypeTwice_ShouldIgnoreSecondRegistration`

- **Use case**: Duplicate diagnostic probe registration is ignored.
- **Test kind**: Unit
- **Description**: Same probe type registered twice with different names.
- **Behavior**: `RegisterDiagnosticCheck`.
- **Expected outcome**: Single descriptor.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `ModuleConfigurationDiagnosticCheckTests.AddLiteBus_ShouldRegisterLiteBusHostManifestWithDiagnosticChecks`

- **Use case**: Collected diagnostic descriptors appear on host manifest after compose.
- **Test kind**: Unit
- **Description**: Full `AddLiteBus` with module registering diagnostic check.
- **Behavior**: End-to-end manifest collection.
- **Expected outcome**: `LiteBusHostManifest` contains probe descriptor.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryTests.ModuleConfiguration_RegisterBackgroundService_ShouldExposeRegisteredType`

- **Use case**: Background service type registered on configuration is visible on manifest view.
- **Test kind**: Unit
- **Description**: Register background service, read `BackgroundServices`.
- **Behavior**: Manifest exposure.
- **Expected outcome**: Registered type listed.
- **Remarks**: `LiteBus.Runtime.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Cross-module context sharing beyond `IMessageRegistry` | Yes | Only registry isolation tested | Unit | Low |
| `RegisterDiagnosticCheck` with duplicate name, different type | Yes | Name collision not tested | Unit | Low |

### Out-of-scope use cases

- Startup task and background service execution (`MicrosoftBackgroundServiceHostingExtensionsTests`, `AutofacBackgroundServiceHostingExtensionsTests`; hosting axis).
- Diagnostic probe runtime execution (`DiagnosticCheckRunnerTests`; hosting axis).
