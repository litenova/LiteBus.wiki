# Microsoft DI hosting bridge

## Header

- **ID**: `hosting.microsoft-hosting-bridge`
- **Name**: Microsoft DI hosting bridge
- **Maturity**: GA
- **Summary**: Maps manifest startup tasks, background services, and diagnostic probes onto `IServiceCollection` and a single orchestrator `IHostedService`.

## What it does

`MicrosoftBackgroundServiceHostingExtensions.RegisterBackgroundServices` deduplicates startup task and background service types, registers each as a singleton, and registers one factory-backed `IHostedService` that resolves `LiteBusHostOrchestrator`.

`MicrosoftDiagnosticHostingExtensions.RegisterDiagnosticChecks` registers each distinct probe implementation type as a singleton.

`BackgroundServiceHostedServiceExtensions.GetHostedServiceForBackgroundService<T>()` resolves the orchestrator index entry for a specific background service type (advanced testing scenarios).

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `MicrosoftBackgroundServiceHostingExtensions` | `RegisterBackgroundServices(services, startupTasks, backgroundServices)` | Singleton task/service types + orchestrator `IHostedService` |
| `MicrosoftDiagnosticHostingExtensions` | `RegisterDiagnosticChecks(services, descriptors)` | Singleton probe types deduplicated by implementation type |
| `BackgroundServiceHostedServiceExtensions` | `GetHostedServiceForBackgroundService<T>(serviceProvider)` | Test helper: resolve background service from orchestrator index |
| `BackgroundServiceHostedServiceIndex` | (internal) | Type-to-instance map for test resolution |
| `MicrosoftDependencyRegistryAdapter` | `Register(DependencyDescriptor)` | Maps LiteBus DI descriptors to MS DI |

Called internally from `ServiceCollectionExtensions.AddLiteBus`; not typically invoked by applications directly.

Namespace: `LiteBus.Runtime.Extensions.Microsoft.Hosting`, `LiteBus.Runtime.Extensions.Microsoft.DependencyInjection`.

## Packages

- `LiteBus.Runtime.Extensions.Microsoft.Hosting`
- Transitive: `LiteBus.Runtime.Extensions.Hosting`

## Requires

- `hosting.generic-host-orchestrator`
- `hosting.add-lite-bus-microsoft-di`

## Invariants

- At most one orchestrator `IHostedService` registers for LiteBus manifest execution.
- Duplicate startup task, background service, or probe types deduplicate while preserving first-seen order for orchestration lists.
- Bridge packages may reference `Microsoft.Extensions.Hosting`; core runtime packages do not.

## Non-goals

- Does not register ASP.NET middleware or health check middleware.
- Does not register OpenTelemetry providers.

## Observability

Enables `LiteBusHealthCheck` and management health routes to resolve `IDiagnosticCheck` implementations from `IServiceProvider`. No meters registered at the bridge layer.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `RegisterBackgroundServices_WhenImplementationTypeRepeated_ShouldRegisterSingleHostedService` | `LiteBus.Runtime.UnitTests` |
| `MicrosoftAddLiteBus_RegisterBackgroundServiceTwice_ShouldRegisterSingleHostedService` | `LiteBus.Runtime.UnitTests` |
| `AddLiteBus_ShouldRegisterLiteBusHostManifestWithDiagnosticChecks` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_WhenServicesNull_ShouldThrow` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_WhenStartupTasksNull_ShouldThrow` | `LiteBus.Runtime.UnitTests` |
| `RegisterBackgroundServices_WhenBackgroundServicesNull_ShouldThrow` | `LiteBus.Runtime.UnitTests` |
| `MicrosoftAdapter_RegisterDuplicateTypeDescriptor_ShouldRegisterOnce` | `LiteBus.Runtime.UnitTests` |
| `MicrosoftAdapter_RegisterConflictingBindingForSameServiceType_ShouldThrowLiteBusConfigurationException` | `LiteBus.Runtime.UnitTests` |
| `MicrosoftAdapter_RegisterDifferentInstancesForSameServiceType_ShouldThrowLiteBusConfigurationException` | `LiteBus.Runtime.UnitTests` |
| `MicrosoftAdapter_RegisterScopedFactory_ShouldRegisterWithScopedLifetime` | `LiteBus.Runtime.UnitTests` |
| `MicrosoftAdapter_RegisterCollection_ShouldAllowMultipleImplementations` | `LiteBus.Runtime.UnitTests` |

### Untested

- `RegisterDiagnosticChecks` deduplication and singleton registration on `IServiceCollection`.
- `GetHostedServiceForBackgroundService<T>()` test helper resolution.
- Generic host `Host.CreateDefaultBuilder` integration with LiteBus orchestrator start sequence.

### Out-of-scope

- ASP.NET middleware or health check middleware registration.
- OpenTelemetry provider registration.

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Dependency graph](../../Dependency-Graph.md)
