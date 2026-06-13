# Message contract registry

## Header

- **ID**: `runtime.contract-registry`
- **Name**: Message contract registry
- **Maturity**: GA
- **Summary**: Maps CLR message types to stable contract names and versions for inbox, outbox, and transport serialization.

## What it does

`IMessageContractRegistry` extends `IContractWriter` (compose-time registration) and `IContractReader` (runtime resolution). Persisted envelopes store contract name and version as plaintext alongside optionally encrypted payload bytes. Dispatchers and serializers resolve CLR types from stored contract metadata and vice versa.

Registration accepts explicit `Register<T>(name, version)` calls, `[MessageContract]` attribute discovery via `AddFromAssembly`, and deferred replay from `MessageContractBuilder` or `ILiteBusBuilder.Contracts`. Open generic CLR types are rejected; each closed generic shape needs its own registration.

When both attribute and explicit registration exist for a type, name and version must match or compose fails.

## Public surface

### Consumer contracts

- **`[MessageContract(name, version = 1)]`**: Declare stable contract identity on message types for assembly scanning.

### Invocation

- **`IContractWriter.Register<TMessage>(string name, int version = 1)`**, **`Register(Type, string, int)`**: Explicit compose-time registration.
- **`IContractWriter.AddFromAssembly(Assembly)`**: Scan for attributed closed types.
- **`IContractReader.GetContract(Type)`**, **`TryGetContract(Type)`**: Resolve contract metadata for CLR type.
- **`IContractReader.TryGetMessageType(string name, int version)`**: Reverse lookup for dispatch deserialization.

### Registration

- **`MessageModuleBuilder.Contracts`**: Per-module contract writer.
- **`ILiteBusBuilder.Contracts`**: Top-level deferred `MessageContractBuilder`.
- **`IContractWriterExtensions.RegisterFromAssembly`**: Convenience extension on contract writer.

## Packages

- `LiteBus.Messaging.Abstractions`
- `LiteBus.Messaging` (`MessageContractRegistry`)

## Requires

- [runtime.message-module](message-module.md)

## Invariants

- Contract version must be positive.
- Contract name must be non-whitespace.
- Open generic message types cannot register as contracts.
- Duplicate conflicting registrations for the same CLR type or `(name, version)` pair throw `MessageContractAlreadyRegisteredException`.
- Lookup of unregistered types throws `MessageContractNotRegisteredException` at runtime (strict `GetContract`).
- Attribute metadata and explicit registration must agree when both are present.

## Non-goals

- Does not version schemas inside the payload or perform contract evolution automatically.
- Does not use assembly-qualified CLR type names as the persisted identity (stable name/version is required).
- Does not register handlers or mediate messages.

## Observability

No dedicated meters or activities.

**Alternatives**

- Misconfigured contracts surface as `MessageContractNotRegisteredException` at accept, enqueue, or dispatch time.
- Compile-time analyzers LB1007 and LB1017 report missing explicit registration (analyzers axis).

## Deep docs

- [Architecture](../../Architecture.md) (contracts and serialization)
- [Migration Guide v6](../../Migration-Guide-v6.md)

## Test coverage

### Covered

#### `MessageContractRegistryTests.TryGetContract_WhenNotRegistered_ShouldReturnNull`

- **Use case**: Unregistered CLR type returns null from optional lookup.
- **Test kind**: Unit
- **Description**: `TryGetContract` on unknown type.
- **Behavior**: Optional contract lookup.
- **Expected outcome**: `null`.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageContractRegistryTests.TryGetMessageType_WhenNotRegistered_ShouldReturnNull`

- **Use case**: Unknown `(name, version)` pair returns null from reverse lookup.
- **Test kind**: Unit
- **Description**: `TryGetMessageType` for absent contract.
- **Behavior**: Reverse optional lookup.
- **Expected outcome**: `null`.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageContractRegistryTests.AddFromAssembly_ShouldRegisterAttributedClosedTypes`

- **Use case**: `[MessageContract]` types discovered via assembly scan.
- **Test kind**: Unit
- **Description**: Assembly with attributed message types.
- **Behavior**: `AddFromAssembly`.
- **Expected outcome**: Contracts retrievable after scan.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageContractRegistryTests.MessageContractBuilder_ShouldReplayRegistrationsToLiveRegistry`

- **Use case**: Deferred `MessageContractBuilder` replays onto live registry at module build.
- **Test kind**: Unit
- **Description**: Builder with pending registrations.
- **Behavior**: Replay during `MessageModule.Build()`.
- **Expected outcome**: Live registry contains deferred contracts.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageContractRegistryTests.GetContract_WhenAttributePresent_ShouldRequireExplicitRegistration`

- **Use case**: Strict `GetContract` on attributed type without explicit register throws.
- **Test kind**: Unit
- **Description**: Attributed type, no explicit `Register`.
- **Behavior**: `GetContract`.
- **Expected outcome**: Exception requiring explicit registration.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageContractRegistryTests.TryGetContract_WhenAttributePresent_ShouldRegisterOnDemand`

- **Use case**: `TryGetContract` on attributed type registers on demand from attribute metadata.
- **Test kind**: Unit
- **Description**: Attributed closed type, first lookup.
- **Behavior**: On-demand attribute registration path.
- **Expected outcome**: Contract returned; type registered.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageContractRegistryTests.Register_WhenSameTypeAndContractRegisteredTwice_ShouldBeIdempotent`

- **Use case**: Duplicate explicit registration with same name and version is idempotent.
- **Test kind**: Unit
- **Description**: `Register` same type twice.
- **Behavior**: Idempotent commit.
- **Expected outcome**: No exception; single contract entry.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `MessageContractRegistryTests.ApplyContracts_FromInboxAndOutboxBuilders_ShouldNotThrowForSameContract`

- **Use case**: Same contract registered from inbox and outbox module builders without conflict.
- **Test kind**: Unit
- **Description**: Shared message contract on both builders.
- **Behavior**: Cross-module contract merge.
- **Expected outcome**: No `MessageContractAlreadyRegisteredException`.
- **Remarks**: `LiteBus.MessageModule.UnitTests`

#### `DurableMessagingValueObjectTests.MessageContractReference_ShouldCarryNameAndVersion`

- **Use case**: `MessageContractReference` value object carries name and version for envelope metadata.
- **Test kind**: Unit
- **Description**: Construct reference with name and version.
- **Behavior**: Value object accessors.
- **Expected outcome**: Name and version round-trip.
- **Remarks**: `LiteBus.Messaging.Abstractions.UnitTests`

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Open generic contract rejection at registration | Yes (by design) | No dedicated negative test | Unit | Medium |
| Conflicting `(name, version)` pair collision across different CLR types | Yes | No collision test | Unit | Medium |
| `GetContract` throws `MessageContractNotRegisteredException` for unknown type | Yes | Only `TryGetContract` null path tested | Unit | Low |

### Out-of-scope use cases

- Analyzer rules LB1007 and LB1017 (`LiteBus.Analyzers.Tests`; analyzers axis).
- Inbox/outbox writer contract resolution at accept time (durable-core axis).
