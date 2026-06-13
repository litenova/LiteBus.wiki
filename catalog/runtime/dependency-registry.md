# Container-neutral dependency registry

## Header

- **ID**: `runtime.dependency-registry`
- **Name**: Container-neutral dependency registry
- **Maturity**: GA
- **Summary**: Collects `DependencyDescriptor` entries and rejects conflicting service bindings at compose time.

## What it does

`IDependencyRegistry` is LiteBus's abstraction over Microsoft DI, Autofac, and other containers. Modules register services with `DependencyDescriptor` records that capture service type, implementation type or instance or factory, lifetime, and optional collection-registration metadata. The default `DependencyRegistry` tracks descriptors and throws `LiteBusConfigurationException` when two modules register the same service type with different bindings. Equal duplicate descriptors are ignored.

Collection registrations use `RegisterCollection` and `DependencyDescriptor.ForCollection` for multi-registration patterns such as `IEnumerable<IProcessorEnvelopeHook>`.

## Public surface

### Invocation

- **`IDependencyRegistry.Register(DependencyDescriptor)`**: Single service binding.
- **`IDependencyRegistry.RegisterCollection(DependencyDescriptor)`**: Multi-registration for the same service abstraction.
- **`DependencyDescriptor`**: Factory methods for type, instance, and factory bindings; `ForCollection` for collections.
- **`InstanceLifetime`**: `Transient`, `Scoped`, `Singleton`.

### Registration

Accessed through `IModuleConfiguration.DependencyRegistry` during each module `Build()`.

### Extension points

DI adapters at layer 5 translate descriptors into Microsoft DI or Autofac without referencing mediator logic.

## Packages

- `LiteBus.Runtime.Abstractions`
- `LiteBus.Runtime`

## Requires

- [runtime.modules](modules.md)

## Invariants

- Single registrations must not use collection metadata; collection registrations must use `ForCollection` and `RegisterCollection`.
- Conflicting bindings for the same `DependencyType` throw at compose time, not at first resolve.
- Handler concrete types discovered through `IMessageRegistry` register as scoped when they are non-abstract classes.
- Mediator and container adapters translate descriptors without referencing mediator logic.

## Non-goals

- Does not wrap the application's entire DI container, only LiteBus module contributions.
- Does not validate that resolved graphs are acyclic or that all dependencies exist in the container.
- Does not implement service discovery or convention-based assembly scanning for arbitrary app services.

## Observability

No dedicated meters or activities.

**Alternatives**

- Binding conflicts throw `LiteBusConfigurationException` at compose time with service type in the message.

## Deep docs

- [Dependency graph](../../Dependency-Graph.md)
- [Architecture](../../Architecture.md)

## Test coverage

### Covered

#### `DependencyRegistryTests.Register_WithDuplicateTypeDescriptor_ShouldIgnoreDuplicate`

- **Use case**: Equal duplicate descriptors are ignored without error.
- **Test kind**: Unit
- **Description**: Same type binding registered twice.
- **Behavior**: `Register` twice.
- **Expected outcome**: Single descriptor in collection.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryTests.Register_WithConflictingBindingForSameServiceType_ShouldThrowLiteBusConfigurationException`

- **Use case**: Conflicting implementations for one service type fail at compose time.
- **Test kind**: Unit
- **Description**: Two different implementation types for same abstraction.
- **Behavior**: Second `Register`.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryTests.Register_ShouldEnumerateDescriptors`

- **Use case**: Registered descriptors are enumerable for adapter translation.
- **Test kind**: Unit
- **Description**: Register multiple descriptors.
- **Behavior**: Enumeration.
- **Expected outcome**: All registrations visible.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryTests.RegisterCollection_ShouldAllowMultipleImplementations`

- **Use case**: Collection registration allows multiple implementations of one abstraction.
- **Test kind**: Unit
- **Description**: Two implementations via `RegisterCollection`.
- **Behavior**: Collection binding.
- **Expected outcome**: Both descriptors stored with collection metadata.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryTests.Register_WithNullDescriptor_ShouldThrowArgumentNullException`

- **Use case**: Null descriptor guard.
- **Test kind**: Unit
- **Description**: `Register(null)`.
- **Behavior**: Argument validation.
- **Expected outcome**: `ArgumentNullException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyDescriptorTests.Equals_WithSameTypeRegistration_ShouldBeEqual`

- **Use case**: Identical type registrations compare equal for deduplication.
- **Test kind**: Unit
- **Description**: Two descriptors with same service and implementation types and lifetime.
- **Behavior**: `Equals`.
- **Expected outcome**: `true`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyDescriptorTests.Equals_WithDifferentImplementationTypes_ShouldNotBeEqual`

- **Use case**: Different implementation types are not equal bindings.
- **Test kind**: Unit
- **Description**: Same service type, different implementation types.
- **Behavior**: `Equals`.
- **Expected outcome**: `false`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyDescriptorTests.Equals_WithSameInstanceReference_ShouldBeEqual`

- **Use case**: Same instance reference descriptors compare equal.
- **Test kind**: Unit
- **Description**: Two instance bindings sharing reference.
- **Behavior**: `Equals`.
- **Expected outcome**: `true`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyDescriptorTests.Equals_WithDifferentInstancesForSameServiceType_ShouldNotBeEqual`

- **Use case**: Different instance bindings conflict.
- **Test kind**: Unit
- **Description**: Two distinct instances for same service type.
- **Behavior**: `Equals`.
- **Expected outcome**: `false`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyDescriptorTests.Equals_WithSameFactoryReference_ShouldBeEqual`

- **Use case**: Same factory delegate descriptors compare equal.
- **Test kind**: Unit
- **Description**: Shared factory reference on two descriptors.
- **Behavior**: `Equals`.
- **Expected outcome**: `true`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyDescriptorTests.Equals_WithDifferentFactoriesForSameServiceType_ShouldNotBeEqual`

- **Use case**: Different factory bindings conflict.
- **Test kind**: Unit
- **Description**: Distinct factory delegates for same service type.
- **Behavior**: `Equals`.
- **Expected outcome**: `false`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyDescriptorTests.Equals_WithSameTypesButDifferentLifetime_ShouldNotBeEqual`

- **Use case**: Lifetime mismatch makes otherwise equal type bindings unequal.
- **Test kind**: Unit
- **Description**: Same types, different `InstanceLifetime`.
- **Behavior**: `Equals`.
- **Expected outcome**: `false`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyDescriptorTests.FactoryConstructor_WithSingletonLifetime_ShouldRetainLifetime`

- **Use case**: Factory descriptor preserves declared lifetime.
- **Test kind**: Unit
- **Description**: Factory constructor with singleton lifetime.
- **Behavior**: Descriptor construction.
- **Expected outcome**: `InstanceLifetime.Singleton` on descriptor.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryAdapterTests.MicrosoftAdapter_RegisterDuplicateTypeDescriptor_ShouldRegisterOnce`

- **Use case**: Microsoft DI adapter deduplicates equal descriptors.
- **Test kind**: Unit
- **Description**: Duplicate descriptor applied to `ServiceCollection`.
- **Behavior**: Adapter translation.
- **Expected outcome**: Single DI registration.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryAdapterTests.MicrosoftAdapter_RegisterConflictingBindingForSameServiceType_ShouldThrowLiteBusConfigurationException`

- **Use case**: Microsoft DI adapter propagates binding conflicts.
- **Test kind**: Unit
- **Description**: Conflicting descriptors for one service type.
- **Behavior**: Adapter `Register`.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryAdapterTests.MicrosoftAdapter_RegisterDifferentInstancesForSameServiceType_ShouldThrowLiteBusConfigurationException`

- **Use case**: Conflicting instance bindings fail through Microsoft adapter.
- **Test kind**: Unit
- **Description**: Two instance descriptors for same abstraction.
- **Behavior**: Adapter registration.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryAdapterTests.MicrosoftAdapter_RegisterScopedFactory_ShouldRegisterWithScopedLifetime`

- **Use case**: Scoped factory descriptors translate to scoped Microsoft DI registration.
- **Test kind**: Unit
- **Description**: Factory descriptor with scoped lifetime.
- **Behavior**: Adapter translation and resolve.
- **Expected outcome**: Scoped service lifetime in container.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryAdapterTests.MicrosoftAdapter_RegisterCollection_ShouldAllowMultipleImplementations`

- **Use case**: Collection descriptors register multiple implementations in Microsoft DI.
- **Test kind**: Unit
- **Description**: Two collection implementations.
- **Behavior**: `RegisterCollection` via adapter.
- **Expected outcome**: `IEnumerable<T>` resolves both.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryAdapterTests.AutofacAdapter_RegisterDuplicateTypeDescriptor_ShouldRegisterOnce`

- **Use case**: Autofac adapter deduplicates equal descriptors.
- **Test kind**: Unit
- **Description**: Duplicate descriptor on Autofac builder.
- **Behavior**: Adapter translation.
- **Expected outcome**: Single component registration.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryAdapterTests.AutofacAdapter_RegisterConflictingBindingForSameServiceType_ShouldThrowLiteBusConfigurationException`

- **Use case**: Autofac adapter propagates binding conflicts.
- **Test kind**: Unit
- **Description**: Conflicting Autofac descriptors.
- **Behavior**: Adapter `Register`.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryAdapterTests.AutofacAdapter_RegisterScopedFactory_ShouldResolveOncePerLifetimeScope`

- **Use case**: Scoped factory resolves once per Autofac lifetime scope.
- **Test kind**: Unit
- **Description**: Scoped factory descriptor on Autofac container.
- **Behavior**: Two resolves within same scope vs new scope.
- **Expected outcome**: Same instance per scope; distinct across scopes.
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `DependencyRegistryAdapterTests.AutofacAdapter_RegisterCollection_ShouldAllowMultipleImplementations`

- **Use case**: Collection registration works through Autofac adapter.
- **Test kind**: Unit
- **Description**: Multiple collection implementations.
- **Behavior**: `RegisterCollection` via Autofac adapter.
- **Expected outcome**: All implementations resolvable.
- **Remarks**: `LiteBus.Runtime.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Exhaustive lifetime matrix for every `InstanceLifetime` combination | Yes | Partial coverage | Unit | Low |
| Transient factory re-resolve semantics on Autofac | Yes | Only scoped factory tested on Autofac | Unit | Low |

### Out-of-scope use cases

- Hosted service manifest deduplication via `AddLiteBus` (`DependencyRegistryAdapterTests.MicrosoftAddLiteBus_*`; hosting axis).
- Application-wide DI container configuration outside LiteBus descriptors.
