# Foundational messaging module

## Header

- **ID**: `runtime.message-module`
- **Name**: Foundational messaging module
- **Maturity**: GA
- **Summary**: Bootstraps the message registry, contract registry, serializer, mediator, and handler DI registrations.

## What it does

`MessageModule` is the required foundation for all messaging features. Its `Build()` method creates or reuses `IMessageRegistry` and `IMessageContractRegistry` in module configuration context, runs the user-supplied `MessageModuleBuilder` callback, registers core messaging singletons and transient services, replays deferred contracts from `MessageContractBuilder`, and registers newly discovered handler types as scoped services.

Semantic modules (`CommandModule`, `QueryModule`, `EventModule`) and durable modules depend on this wiring. Extension methods such as `AddCommandModule` register an empty `MessageModule` automatically when one is not already present.

## Public surface

### Registration

- **`MessageModule`**: Constructor accepts `Action<MessageModuleBuilder>` callback executed during `Build()`.
- **`MessageModuleBuilder.Register<T>()`**, **`Register(Type)`**: Register message and handler types for descriptor analysis.
- **`MessageModuleBuilder.RegisterFromAssembly(Assembly)`**: Scan assembly for handlers, messages, and `[MessageContract]` types.
- **`AddMessageModule(this IModuleRegistry, Action<MessageModuleBuilder>)`**: Register the foundational module on the module registry.

### Configuration

- **`MessageModuleBuilder.UseTimeProvider(TimeProvider)`**: Override default `TimeProvider.System` for time-sensitive tests or hosts.
- **`MessageModuleBuilder.Contracts`**: Per-module `IContractWriter` for feature-local contract registration.

### Invocation (services registered by `Build()`)

Singletons: `IMessageRegistry`, `IMessageReader`, `IMessageWriter`, `IMessageContractRegistry`, `IMessageSerializer`, `IMessageDispatchScopeFactory`, `TimeProvider`.

Transient: `IMessageMediator`.

Scoped: concrete handler types discovered during registration.

## Packages

- `LiteBus.Messaging`
- `LiteBus.Messaging.Extensions.Microsoft.DependencyInjection` (registration extensions)

## Requires

- [runtime.modules](modules.md)
- [runtime.module-configuration](module-configuration.md)

## Invariants

- Exactly one `MessageModule` type registration is allowed per host configuration.
- `IMessageRegistry`, `IMessageReader`, and `IMessageWriter` resolve to the same singleton instance.
- `IMessageMediator` registers as transient; each mediation resolves handlers from a dispatch scope.
- Handler types added during the builder callback register as scoped when they are concrete classes.
- Default `TimeProvider` is `TimeProvider.System` when `UseTimeProvider` is not called.

## Non-goals

- Does not register command, query, or event mediators. Semantic modules do that.
- Does not scan assemblies automatically unless the caller invokes `RegisterFromAssembly`.
- Does not register inbox, outbox, or transport services.

## Observability

No dedicated meters or activities in `MessageModule` itself.

**Alternatives**

- Downstream semantic modules, durable processors, and hosting OpenTelemetry packages add axis-specific telemetry after this module wires core services.

## Deep docs

- [Architecture](../../Architecture.md) (message registry lifecycle)
- [Extensibility](../../Extensibility.md)

## Test coverage

### Covered

#### `HandlerDependencyLifetimeTests.AddLiteBus_WhenMessageAndCommandModulesRegisterSameHandler_ShouldRegisterHandlerAsScoped`

- **Use case**: Handler types discovered by `MessageModule.Build()` register as scoped in DI.
- **Test kind**: Unit
- **Description**: Full `AddLiteBus` with message and command modules sharing a handler type.
- **Behavior**: Resolve handler twice within one scope vs across scopes.
- **Expected outcome**: Scoped lifetime (same instance per scope).
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `MessageContractRegistryTests.MessageContractBuilder_ShouldReplayRegistrationsToLiveRegistry`

- **Use case**: Deferred contracts from `MessageContractBuilder` replay during `MessageModule.Build()`.
- **Test kind**: Unit
- **Description**: Builder populated before module build.
- **Behavior**: `MessageModule` build path.
- **Expected outcome**: Live `IMessageContractRegistry` contains deferred registrations.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `ModuleConfigurationTests.GetOrCreateContext_ForMessageRegistry_ShouldCreateSeparateInstancesPerConfiguration`

- **Use case**: One `IMessageRegistry` instance per module configuration graph.
- **Test kind**: Unit
- **Description**: Two configuration instances with `GetOrCreateContext<IMessageRegistry>`.
- **Behavior**: Context factory during compose.
- **Expected outcome**: Isolated registry instances.
- **Remarks**: `LiteBus.Runtime.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Duplicate `MessageModule` type registration | Yes | Covered indirectly by `ModuleRegistryTests` only | Unit | Low |
| `MessageModuleBuilder.UseTimeProvider` replaces `TimeProvider.System` | Yes | No dedicated test | Unit | Medium |
| `RegisterFromAssembly` on `MessageModuleBuilder` scans handlers | Yes | Covered in mediator tests, not isolated on message module builder | Unit | Low |

### Out-of-scope use cases

- Auto-registration of empty `MessageModule` when adding command module (`CommandModuleTests`; mediator axis).
- Inbox, outbox, and transport service registration (durable-core and transport axes).
