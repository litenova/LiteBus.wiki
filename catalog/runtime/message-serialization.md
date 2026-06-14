# runtime.message-serialization

- **ID**: `runtime.message-serialization`
- **Name**: Message serialization
- **Maturity**: GA
- **Summary**: Serializes and deserializes message payload text through `IMessageSerializer`, with default `SystemTextJsonMessageSerializer`.

## What it does

Runtime serialization converts CLR message objects to payload strings and back. `MessageModule` registers `IMessageSerializer` to `SystemTextJsonMessageSerializer`, which uses `System.Text.Json` web defaults and wraps JSON conversion failures in `MessageSerializationException`.

## Public surface

| API | Role |
| --- | --- |
| `IMessageSerializer.SerializeAsync<TMessage>(...)` | Serializes message instance to payload text |
| `IMessageSerializer.DeserializeAsync(Type, string, ...)` | Deserializes payload text to CLR message |
| `SystemTextJsonMessageSerializer(JsonSerializerOptions?)` | Default runtime serializer implementation |

## Packages

- `LiteBus.Messaging`
- `LiteBus.Messaging.Abstractions`

## Requires

- `runtime.message-module`
- `runtime.contract-registry`

## Invariants

- Null message or payload values are rejected.
- Cancellation token is checked before serialization and deserialization.
- JSON and unsupported-type failures are surfaced as `MessageSerializationException`.

## Non-goals

- Binary encodings in core runtime package.
- Automatic schema migration support.

## Observability

No serializer-specific meter or activity contract exists in runtime core. Call sites log serialization exceptions with contract context.

## Test coverage

### Covered use cases

#### `LiteBusV6CompositionSmokeTests.AddLiteBusV6_ShouldRegisterCoreServicesAndHostedProcessors`

- **Use case**: runtime composition registers serializer service in core graph
- **Test kind**: Component
- **Description**: v6 composition smoke validates required runtime service registrations
- **Behavior**: `MessageModule` contributes core messaging services including `IMessageSerializer`
- **Expected outcome**: composed host contains messaging runtime services
- **Remarks**: `LiteBus.Runtime.UnitTests`

#### `PlainMessageTests.Send_FakeCommand_ShouldGoThroughHandlersCorrectly`

- **Use case**: message lifecycle through runtime contracts with serializable models
- **Test kind**: Unit
- **Description**: sends plain command through message pipeline
- **Behavior**: pipeline executes with runtime message contracts and serializer abstraction in place
- **Expected outcome**: handler pipeline completes with expected result
- **Remarks**: `LiteBus.Mediator.UnitTests`

### Untested use cases

| Use case | Priority | Notes |
| --- | --- | --- |
| Direct unit tests for `SystemTextJsonMessageSerializer.SerializeAsync` and `DeserializeAsync` success and failure paths | High | Serializer API is source-verified, dedicated unit coverage is limited in runtime and mediator suites |

### Out-of-scope use cases

- Alternative serializers such as Protobuf or Avro in core runtime package.
