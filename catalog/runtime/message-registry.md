# Message and handler type registry

## Header

- **ID**: `runtime.message-registry`
- **Name**: Message and handler type registry
- **Maturity**: GA
- **Summary**: Compose-time registry linking message types to handler, pre-handler, post-handler, and error-handler descriptors.

## What it does

`IMessageRegistry` combines write (`IMessageWriter`) and read (`IMessageReader`) views of registered messaging types. During module `Build()`, modules call `Register(Type)` to analyze CLR types and commit `MessageDescriptor` entries with linked `IHandlerDescriptor` instances. The registry maintains message-centric lookup by type and handler-centric ordered lists for incremental DI registration.

v6 uses one registry instance per `IModuleConfiguration` graph, not a process-wide static. Tests create isolated registries by building a fresh module configuration.

Open generic handler definitions are closed over concrete message types discovered during registration. Generic message lookup normalizes to generic type definitions.

## Public surface

### Consumer contracts

Handler and message types registered for descriptor analysis (main, pre-, post-, error-handlers implementing messaging abstractions).

### Invocation

- **`IMessageWriter.Register(Type)`**: Analyze and commit message and handler descriptors.
- **`IMessageReader.Find(Type)`**: Lookup `IMessageDescriptor` by message type (exact or generic definition).
- **`IMessageReader` enumeration**: All committed `IMessageDescriptor` instances.
- **`IMessageReader.Handlers`**: Handler-centric descriptor list for DI registration.
- **`IMessageReader.Count`**: Committed message descriptor count.

### Registration

- **`MessageModuleBuilder.Register<T>()`**, **`Register(Type)`**, **`RegisterFromAssembly(Assembly)`**: Primary registration paths at compose time.

## Packages

- `LiteBus.Messaging.Abstractions` (interfaces)
- `LiteBus.Messaging` (`MessageRegistry` implementation)

## Requires

- [runtime.message-module](message-module.md)

## Invariants

- Registration is compose-time only; application code must not call `Register` at runtime in production hosts.
- Each committed message type maps to at most one `MessageDescriptor` per normalized lookup key.
- Handler descriptors receive monotonic `RegistrationSequence` values for stable ordering ties.
- Duplicate analysis of the same CLR type is skipped via internal processed-type tracking.
- `Count` reflects committed message descriptors, not pending registrations.

## Non-goals

- Does not auto-register application handlers without explicit `Register` or `RegisterFromAssembly`.
- Does not persist registry contents; durable rows store contract name/version and payload separately.
- Does not replace the contract registry for persisted envelope identity.

## Observability

No dedicated meters or activities.

**Alternatives**

- Registration failures (unsupported open generic arity) throw at compose time with handler type in the exception.

## Deep docs

- [Architecture](../../Architecture.md) (message registry lifecycle)
- [Generic messages and handlers](../../Generic-Messages-and-Handlers.md) (mediator axis cross-link)

## Test coverage

### Covered

#### `MessageRegistryTests.Register_RecordClass_ShouldRegisterAsMessage`

- **Use case**: Record class message types register as messages.
- **Test kind**: Unit
- **Description**: Register `record class` message type.
- **Behavior**: `Register(Type)`.
- **Expected outcome**: Descriptor committed; `Count` incremented.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_RecordStruct_ShouldRegisterAsMessage`

- **Use case**: Record struct message types register as messages.
- **Test kind**: Unit
- **Description**: Register `record struct` message type.
- **Behavior**: `Register`.
- **Expected outcome**: Message descriptor exists.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_RegularClass_ShouldRegisterAsMessage`

- **Use case**: Class message types register as messages.
- **Test kind**: Unit
- **Description**: Register reference type message.
- **Behavior**: `Register`.
- **Expected outcome**: Descriptor committed.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_RegularStruct_ShouldRegisterAsMessage`

- **Use case**: Struct message types register as messages.
- **Test kind**: Unit
- **Description**: Register value type message.
- **Behavior**: `Register`.
- **Expected outcome**: Descriptor committed.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_CustomValueType_ShouldRegisterAsMessage`

- **Use case**: Custom struct messages register when not BCL types.
- **Test kind**: Unit
- **Description**: Application-defined struct message.
- **Behavior**: `Register`.
- **Expected outcome**: Descriptor committed.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_SystemType_ShouldNotRegisterAsMessage`

- **Use case**: BCL types in `System` namespace are excluded from message registration.
- **Test kind**: Unit
- **Description**: Register `System.String` or similar BCL type.
- **Behavior**: `Register`.
- **Expected outcome**: No message descriptor; `Count` unchanged.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_SameTypeMultipleTimes_ShouldRegisterOnce`

- **Use case**: Duplicate registration of the same CLR type is idempotent.
- **Test kind**: Unit
- **Description**: `Register` same type twice.
- **Behavior**: Idempotent commit.
- **Expected outcome**: Single descriptor; `Count` is 1.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_GenericRecordStruct_ShouldRegisterGenericTypeDefinition`

- **Use case**: Generic record struct messages normalize to generic type definition key.
- **Test kind**: Unit
- **Description**: Register closed generic record struct.
- **Behavior**: Generic normalization.
- **Expected outcome**: Lookup by generic definition succeeds.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_GenericRecordClass_ShouldRegisterGenericTypeDefinition`

- **Use case**: Generic record class messages normalize to generic type definition key.
- **Test kind**: Unit
- **Description**: Register closed generic record class.
- **Behavior**: Generic normalization.
- **Expected outcome**: Generic definition descriptor stored.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_Handler_ShouldRegisterHandlerAndMessage`

- **Use case**: Registering a handler also registers its message type.
- **Test kind**: Unit
- **Description**: Handler type with message generic parameter.
- **Behavior**: `Register(handlerType)`.
- **Expected outcome**: Both handler and message descriptors linked.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_OpenGenericHandler_ShouldLinkToExistingConcreteMessageType`

- **Use case**: Open generic handler closes over already-registered concrete message.
- **Test kind**: Unit
- **Description**: Concrete message registered first, then open generic handler.
- **Behavior**: Open generic linking.
- **Expected outcome**: Handler descriptor linked to concrete message.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_ConcreteMessageAfterOpenGenericHandler_ShouldLinkOpenGenericHandler`

- **Use case**: Concrete message registered after open generic handler still links.
- **Test kind**: Unit
- **Description**: Open handler first, concrete message second.
- **Behavior**: Late linking pass.
- **Expected outcome**: Handler applies to concrete message.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_OpenGenericHandler_ShouldApplyToMultipleConcreteMessageTypes`

- **Use case**: One open generic handler applies to multiple concrete messages satisfying constraints.
- **Test kind**: Unit
- **Description**: Two concrete commands and one open generic pre-handler.
- **Behavior**: Multi-close linking.
- **Expected outcome**: Handler linked to both messages.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_OpenGenericHandler_ShouldNotApplyToTypesNotSatisfyingConstraints`

- **Use case**: Generic constraints prevent invalid handler closing.
- **Test kind**: Unit
- **Description**: Message type not satisfying handler constraint.
- **Behavior**: Constraint check during link.
- **Expected outcome**: No link created.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_OpenGenericHandlerTwice_ShouldOnlyRegisterOnce`

- **Use case**: Duplicate open generic handler registration is deduplicated.
- **Test kind**: Unit
- **Description**: Register same open generic handler type twice.
- **Behavior**: Deduplication.
- **Expected outcome**: Single open generic handler entry.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Find_ExactType_ShouldReturnDescriptorInConstantTime`

- **Use case**: Exact type lookup returns committed descriptor.
- **Test kind**: Unit
- **Description**: Register message, `Find(exactType)`.
- **Behavior**: Exact lookup.
- **Expected outcome**: Non-null descriptor for exact type.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.NewRegistryInstance_ShouldNotRetainOpenGenericHandlersFromAnotherInstance`

- **Use case**: Registry isolation per module configuration (no cross-instance open generic state).
- **Test kind**: Unit
- **Description**: Two fresh `MessageRegistry` instances.
- **Behavior**: Open generic registered on first instance only.
- **Expected outcome**: Second instance has no linked handlers from first.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageRegistryTests.Register_OpenGenericHandlerWithMultipleGenericParameters_ShouldThrowUnsupportedOpenGenericHandlerException`

- **Use case**: Open generic handlers with arity greater than one are rejected.
- **Test kind**: Unit
- **Description**: Handler with two generic parameters.
- **Behavior**: `Register`.
- **Expected outcome**: `UnsupportedOpenGenericHandlerException`.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `SystemNamespaceFilteringTests.Register_MessageInNamespaceStartingWithSystem_ShouldRegisterAsMessage`

- **Use case**: Application types in namespaces starting with `System.` (but not BCL) are allowed.
- **Test kind**: Unit
- **Description**: Custom type under `System.MyApp` namespace.
- **Behavior**: `Register`.
- **Expected outcome**: Message registered.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `SystemNamespaceFilteringTests.Register_SystemNamespaceType_ShouldNotRegisterAsMessage`

- **Use case**: True BCL `System.*` types remain excluded.
- **Test kind**: Unit
- **Description**: BCL type registration attempt.
- **Behavior**: Namespace filter.
- **Expected outcome**: Not registered as message.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Compose-time guard rejecting runtime `Register` calls in production hosts | Yes (by convention) | No enforcement test | Unit | Low |
| `Handlers` enumeration order matches registration sequence | Yes | Order asserted only indirectly through mediation | Unit | Low |

### Out-of-scope use cases

- Semantic module handler registration (`CommandModuleTests`, `EventModuleTests`; mediator axis).
- Runtime handler discovery without explicit registration (not supported in v6).
