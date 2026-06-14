# Module registration

**ID**: `mediator.module-registration`  
**Name**: Module registration  
**Maturity**: GA  
**Summary**: Registers message types, handlers, and optional persisted contracts through LiteBus modules at compose time.

## What it does

LiteBus builds a single `IMessageRegistry` per host configuration. The messaging module creates the registry and exposes `MessageModuleBuilder` for handler and message registration. Semantic modules (`CommandModule`, `QueryModule`, `EventModule`) consume the same registry instance and add type-specific registration helpers. `RegisterFromAssembly` scans assemblies for handlers, messages, and `[MessageContract]` types. Open generic handlers are stored and closed against registered messages during the registration pass, not at mediation time.

`AddLiteBus` runs module `Build()` in topological order after the configuration callback. Duplicate registration of the same module type throws at compose time.

## Public surface

### Consumer contracts

- **`IRegistrableCommandConstruct`**, **`IRegistrableQueryConstruct`**, event registrable constructs — marker interfaces assemblies implement so semantic `RegisterFromAssembly` filters discoverable types. Application messages implement module-specific message interfaces (`ICommand`, `IQuery`, and similar).

### Invocation

No runtime invocation API. Registration runs at host build time through module `Build()`.

### Registration

- **`IModuleRegistry.AddMessageModule(Action<MessageModuleBuilder>)`** — required once before semantic modules. Creates `IMessageRegistry`.
- **`IModuleRegistry.AddCommandModule`**, **`AddQueryModule`**, **`AddEventModule`** — semantic module builders with `Register`, `RegisterFromAssembly`, and `Contracts` writer.
- **`MessageModuleBuilder.Register<T>()`**, **`Register(Type)`**, **`RegisterFromAssembly(Assembly)`** — low-level handler and message registration; also calls `Contracts.AddFromAssembly` for `[MessageContract]` discovery.
- **`IServiceCollection.AddLiteBus`** / Autofac **`AddLiteBus`** — host entry that builds modules and registers mediators in DI.

### Configuration

- **`CommandModuleBuilder.Contracts`**, query and event analogs — compose-time `IContractWriter` for durable contract names (not per-call settings).
- Module `*Options` for processors and stores belong to other axes; not configured on `MessageModuleBuilder`.

### Extension points

- Explicit `Register(typeof(OpenHandler<>))` for open generics in assemblies separate from scanned messages.
- `[MessageContract]` attribute for closed durable contract discovery.
- Custom handler types with `[HandlerTag]`, `[HandlerPriority]` discovered via assembly scan.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Messaging`, `LiteBus.Messaging.Abstractions` | Registry, `MessageModule` |
| `LiteBus.Commands`, `LiteBus.Commands.Abstractions` | Command module |
| `LiteBus.Queries`, `LiteBus.Queries.Abstractions` | Query module |
| `LiteBus.Events`, `LiteBus.Events.Abstractions` | Event module |
| `LiteBus.Runtime`, `LiteBus.Runtime.Abstractions` | Module registry and composition |
| `LiteBus.Messaging.Extensions.Microsoft.DependencyInjection` | DI wiring (layer 5) |
| `LiteBus.Commands.Extensions.Microsoft.DependencyInjection` (and Queries, Events analogs) | Semantic module DI |
| `LiteBus.Extensions.Microsoft.DependencyInjection`, `LiteBus.Extensions.All` | Aggregate entry points |

Autofac variants use the `*.Extensions.Autofac` suffix.

## Requires

- `runtime.composition` (external): `AddLiteBus` and `IModuleRegistry`

## Invariants

- `AddMessageModule()` must be called exactly once before `AddCommandModule()`, `AddQueryModule()`, or `AddEventModule()`.
- One `IMessageRegistry` instance is shared per module configuration; tests should use a fresh registry per case, not a process-wide static.
- Handler descriptors link to messages during registration; mediation reads committed descriptors only.
- `RegisterFromAssembly` on `MessageModuleBuilder` also calls `Contracts.AddFromAssembly` for `[MessageContract]` discovery.

## Non-goals

- Does not register `IHostedService`, health checks, or ASP.NET types directly (manifest model handles host work).
- Does not auto-register every CLR type in an assembly for semantic modules; command/query/event builders filter by registrable construct interfaces.
- Does not replace explicit handler registration when open generics live in a different assembly than scanned messages (register the open generic type explicitly).

## Observability

No runtime metrics or logs at registration time.

**Compile-time diagnostics** (package `LiteBus.Analyzers`; reference from consuming projects)

| ID | Kind | When emitted | How to enable | Operational note |
| --- | --- | --- | --- | --- |
| LB1005 | Analyzer warning | Open generic handler has unsupported arity | Reference `LiteBus.Analyzers` | Fails at startup if missed |
| LB1008 | Analyzer warning | Command without handler | Reference `LiteBus.Analyzers` | Registration gap before deploy |
| LB1009 | Analyzer warning | Query or stream query without handler | Reference `LiteBus.Analyzers` | Same |
| LB1010 | Analyzer warning | Duplicate main handlers | Reference `LiteBus.Analyzers` | Same |
| LB1011 | Analyzer warning | Handler tag never referenced | Reference `LiteBus.Analyzers` | Dead tag cleanup |
| LB1012 | Analyzer warning | Duplicate handler name across assemblies | Reference `LiteBus.Analyzers` | Cross-assembly collision risk |

**What to use instead at runtime**

- `LiteBusHostManifest` and diagnostic probes (hosting axis) for compose-time health checks.
- Application logging in `AddLiteBus` configuration callback for registration audit trails.

## Deep docs

- [Architecture](../../Architecture.md) (startup model, mediation pipeline)
- [Handler Resolution Internals](../../Handler-Resolution-Internals.md)
- [Getting Started](../../Getting-Started.md)

## Test coverage

### Covered use cases

#### `CommandModulePrerequisiteGuardTests.AddCommandModule_WithoutMessageModule_ShouldThrowLiteBusConfigurationException`

- **Use case**: When `AddCommandModule` runs without `AddMessageModule`, compose fails with a clear error
- **Test kind**: Unit
- **Description**: Registration order guard for command module
- **Behavior**: `AddLiteBus` with command module only
- **Expected outcome**: `LiteBusConfigurationException` mentioning `AddMessageModule`
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`

#### `QueryModulePrerequisiteGuardTests.AddQueryModule_WithoutMessageModule_ShouldThrowLiteBusConfigurationException`

- **Use case**: When `AddQueryModule` runs without `AddMessageModule`, compose fails with a clear error
- **Test kind**: Unit
- **Description**: Registration order guard for query module
- **Behavior**: `AddLiteBus` with query module only
- **Expected outcome**: `LiteBusConfigurationException` mentioning `AddMessageModule`
- **Remarks**: `tests/LiteBus.QueryModule.UnitTests`

#### `EventModulePrerequisiteGuardTests.AddEventModule_WithoutMessageModule_ShouldThrowLiteBusConfigurationException`

- **Use case**: When `AddEventModule` runs without `AddMessageModule`, compose fails with a clear error
- **Test kind**: Unit
- **Description**: Registration order guard for event module
- **Behavior**: `AddLiteBus` with event module only
- **Expected outcome**: `LiteBusConfigurationException` mentioning `AddMessageModule`
- **Remarks**: `tests/LiteBus.EventModule.UnitTests`

#### `MessageModuleRegistrationGuardTests.AddMessageModule_WhenCalledTwice_ShouldThrowLiteBusConfigurationException`

- **Use case**: When `AddMessageModule` is called twice, compose fails
- **Test kind**: Unit
- **Description**: Single message module invariant
- **Behavior**: Duplicate `AddMessageModule` in one configuration
- **Expected outcome**: `LiteBusConfigurationException`
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`

#### `CommandModuleTests.Send_CreateProductCommand_ShouldGoThroughHandlersCorrectly`

- **Use case**: When `RegisterFromAssembly` scans a command assembly, handlers and messages are wired for mediation.
- **Test kind**: Unit
- **Description**: `CommandModuleBuilder.RegisterFromAssembly` inside `AddLiteBus`.
- **Behavior**: End-to-end registration plus `SendAsync`.
- **Expected outcome**: `SendAsync` resolves handlers from DI.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`; registration and send combined.

#### `CommandModuleBuilderTests.RegisterFromAssembly_WithNullAssembly_ThrowsArgumentNullException`

- **Use case**: When `RegisterFromAssembly` receives null, argument validation fails.
- **Test kind**: Unit
- **Description**: `CommandModuleBuilder` with null assembly argument.
- **Behavior**: Null guard on builder API.
- **Expected outcome**: `ArgumentNullException`.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

#### `CommandModuleBuilderTests.RegisterFromAssembly_DoesNotRegisterMarkerInterfaces`

- **Use case**: When semantic `RegisterFromAssembly` scans marker interfaces, they are not registered as messages.
- **Test kind**: Unit
- **Description**: Assembly containing `IRegistrableCommandConstruct` markers only.
- **Behavior**: Registrable construct filtering.
- **Expected outcome**: Marker interfaces excluded from registry.
- **Remarks**: `tests/LiteBus.CommandModule.UnitTests`.

#### `MessageRegistryTests.Register_Handler_ShouldRegisterHandlerAndMessage`

- **Use case**: When a handler type is registered, the message type is registered automatically.
- **Test kind**: Unit
- **Description**: Fresh `MessageRegistry` with handler registration.
- **Behavior**: Handler-driven message registration.
- **Expected outcome**: Both handler and message descriptors exist.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `MessageRegistryTests.Register_SameTypeMultipleTimes_ShouldRegisterOnce`

- **Use case**: When the same message type is registered twice, only one descriptor is kept.
- **Test kind**: Unit
- **Description**: Duplicate `Register` calls for same message type.
- **Behavior**: Idempotent message registration.
- **Expected outcome**: Single descriptor in registry.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

#### `MessageRegistryTests.NewRegistryInstance_ShouldNotRetainOpenGenericHandlersFromAnotherInstance`

- **Use case**: When a new `MessageRegistry` is created, state from another instance is not retained.
- **Test kind**: Unit
- **Description**: Two separate registry instances with open generic handler on first.
- **Behavior**: Per-configuration registry isolation.
- **Expected outcome**: Open generic links do not leak.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`; supports test isolation.

#### `ModuleRegistryTests.Register_DuplicateModuleType_ShouldThrowLiteBusConfigurationException`

- **Use case**: When duplicate module types are registered, compose fails.
- **Test kind**: Unit
- **Description**: `IModuleRegistry` with same module type registered twice.
- **Behavior**: Duplicate module guard at compose time.
- **Expected outcome**: `LiteBusConfigurationException`.
- **Remarks**: `tests/LiteBus.Runtime.UnitTests`; runtime composition.

#### `MessageContractRegistryTests.AddFromAssembly_ShouldRegisterAttributedClosedTypes`

- **Use case**: When `[MessageContract]` types are discovered, `AddFromAssembly` registers closed contracts.
- **Test kind**: Unit
- **Description**: Assembly with attributed closed message types.
- **Behavior**: Contract discovery on message module build.
- **Expected outcome**: Contract retrievable after assembly scan.
- **Remarks**: `tests/LiteBus.MessageModule.UnitTests`.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| When open generic handlers live in a different assembly than messages, explicit `Register(typeof(Handler<>))` still closes them | Yes | Closing order tested in `MessageRegistryTests`; cross-assembly explicit registration not isolated | Unit | Low |
| When Autofac `AddLiteBus` is used, handler registration matches Microsoft DI | Yes | Microsoft DI fixtures dominate module tests | Integration | Low |

### Out-of-scope use cases

- Module registration does not register `IHostedService`, health checks, or ASP.NET types directly (manifest model handles host work).
- No convention-based handler naming without `RegisterFromAssembly` or explicit `Register`.
- No hot reload of handler registrations without rebuilding host configuration.
