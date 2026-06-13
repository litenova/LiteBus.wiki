# Message serialization

## Header

- **ID**: `runtime.message-serialization`
- **Name**: Message serialization
- **Maturity**: GA
- **Summary**: JSON serialization for message payloads at durable and dispatch boundaries.

## What it does

`IMessageSerializer` abstracts serializing CLR message instances to string payloads and deserializing them back using registered contract metadata. The default implementation `SystemTextJsonMessageSerializer` uses `System.Text.Json` with web defaults. Inbox, outbox, and transport dispatch adapters depend on this abstraction rather than calling JSON APIs directly.

Serialization runs after contract resolution and before optional payload encryption. Contract name and version travel outside the serialized payload in envelope columns.

## Public surface

### Invocation

- **`IMessageSerializer.Serialize<T>(T message, CancellationToken)`**: Serialize message instance to string payload.
- **`IMessageSerializer.Deserialize(Type messageType, string payload, CancellationToken)`**: Deserialize payload to CLR instance using resolved message type.

### Registration

- **`MessageModule`** registers singleton `SystemTextJsonMessageSerializer` as default `IMessageSerializer`.
- Replace by registering equal or conflicting `DependencyDescriptor` for `IMessageSerializer` (conflicts throw at compose time).

## Packages

- `LiteBus.Messaging.Abstractions`
- `LiteBus.Messaging`

## Requires

- [runtime.message-module](message-module.md)
- [runtime.contract-registry](contract-registry.md)

## Invariants

- One `IMessageSerializer` singleton is registered per host unless explicitly replaced with an equal duplicate descriptor.
- Deserialization targets the CLR type from contract registry resolution, not inferred from JSON shape alone.
- Closed generic messages require registered contracts; open generic contracts are rejected at registration.
- Serializer replacement must preserve wire compatibility with stored rows when upgrading live systems.

## Non-goals

- Does not encrypt payloads. See [runtime.payload-protection](payload-protection.md).
- Does not compress payloads (deferred per [Roadmap](../../Roadmap.md)).
- Does not provide polymorphic JSON discriminators beyond contract registry mapping.

## Observability

No dedicated meters or activities.

**Alternatives**

- Serialization failures (`JsonException`) surface at accept, enqueue, or dispatch boundaries; log payload contract name/version with the exception (avoid logging raw PII payloads).

## Deep docs

- [Architecture](../../Architecture.md) (contracts and serialization)

## Test coverage

### Covered

_No automated tests in `LiteBus.Runtime.UnitTests`, `LiteBus.MessageModule.UnitTests`, or `LiteBus.Messaging.Abstractions.UnitTests` assert `IMessageSerializer` or `SystemTextJsonMessageSerializer` directly._

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| `Serialize` / `Deserialize` round-trip for representative DTO | Yes | No isolated serializer unit test in runtime test projects | Unit | High |
| Custom `IMessageSerializer` replacement preserves wire compatibility | Yes | No compatibility contract test in runtime suite | Unit | Medium |
| `JsonException` on malformed payload at deserialize | Yes | Covered in inbox/outbox tests outside runtime projects | Unit | Low |

### Out-of-scope use cases

- Inbox/outbox envelope factory round-trip (`InboxEnvelopeFactoryTests`, `OutboxEnvelopeFactoryTests`; durable-core axis).
- Broker wire format mapping (transport axis).
