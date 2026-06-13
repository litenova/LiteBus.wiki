# Payload encryption at rest

## Header

- **ID**: `runtime.payload-protection`
- **Name**: Payload encryption at rest
- **Maturity**: GA
- **Summary**: Optional encrypt/decrypt wrapper for serialized payloads stored in inbox and outbox tables.

## What it does

`IPayloadEncryptor` defines async encrypt and decrypt operations on serialized payload text. `PayloadProtection.ProtectAsync` and `UnprotectAsync` apply the encryptor when configured, or pass through plaintext when it is null. Inbox and outbox module builders register an encryptor through `UsePayloadEncryption()`; writers and dispatch adapters call the helpers at storage boundaries.

Contract name, version, routing metadata, and trace columns remain plaintext so leasing, diagnostics, and dispatch routing continue without decrypting bodies.

## Public surface

### Consumer contracts

- **`IPayloadEncryptor`**: Application implements encrypt/decrypt for serialized payload strings.

### Invocation

- **`IPayloadEncryptor.EncryptAsync(string plaintext, CancellationToken)`**: Transform serialized payload before persistence.
- **`IPayloadEncryptor.DecryptAsync(string ciphertext, CancellationToken)`**: Restore plaintext after load.
- **`PayloadProtection.ProtectAsync(string payload, IPayloadEncryptor? encryptor, CancellationToken)`**: Null-safe protect helper.
- **`PayloadProtection.UnprotectAsync(string payload, IPayloadEncryptor? encryptor, CancellationToken)`**: Null-safe unprotect helper.

### Registration

- **`InboxModuleBuilder.UsePayloadEncryption(IPayloadEncryptor)`** / outbox equivalent registers encryptor in DI (durable-core registration; helpers live in `LiteBus.Messaging`).

## Packages

- `LiteBus.Messaging.Abstractions` (`IPayloadEncryptor`)
- `LiteBus.Messaging` (`PayloadProtection`)

## Requires

- [runtime.message-serialization](message-serialization.md)

## Invariants

- Null encryptor means pass-through (no transformation).
- Encryption applies to payload text after serialization and before persistence; decryption runs after load and before deserialization.
- Key rotation and multi-key decrypt are application responsibilities; LiteBus stores ciphertext as opaque strings.
- Misconfigured decrypt fails at dispatch time with encryptor exceptions, not silent corruption.

## Non-goals

- Does not encrypt contract names, headers, or trace columns.
- Does not manage keys, HSM integration, or envelope encryption key rotation policies.
- Does not provide field-level encryption inside message DTOs.

## Observability

No dedicated meters or activities.

**Alternatives**

- Decrypt failures appear as processor or dispatch exceptions; alert on repeated decrypt errors per contract name in application logs.

## Deep docs

- [Architecture](../../Architecture.md) (payload encryption and tenant isolation)

## Test coverage

### Covered

_No automated tests in `LiteBus.Runtime.UnitTests`, `LiteBus.MessageModule.UnitTests`, or `LiteBus.Messaging.Abstractions.UnitTests` cover `PayloadProtection` or `IPayloadEncryptor`._

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Null encryptor pass-through on `ProtectAsync` / `UnprotectAsync` | Yes | No unit test in runtime projects | Unit | Medium |
| Round-trip encrypt/decrypt through protect helpers | Yes | Covered in `LiteBus.Enterprise.UnitTests` outside scope | Unit | Medium |
| Decrypt failure with misconfigured key | Yes | No negative test in runtime projects | Unit | Low |

### Out-of-scope use cases

- `PayloadEncryptionTests` end-to-end inbox/outbox dispatch (`LiteBus.Enterprise.UnitTests`).
- `InboxEnvelopeFactoryTests.CreateAsync_should_encrypt_payload_when_protector_configured` (`LiteBus.Inbox.UnitTests`).
- Module builder `UsePayloadEncryption` registration wiring (durable-core axis).
