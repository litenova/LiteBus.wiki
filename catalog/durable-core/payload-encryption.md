# Payload encryption at rest

**ID:** `durable-core.payload-encryption`  
**Maturity:** GA

## Summary

Encrypt serialized inbox and outbox payload bodies before persistence, while leaving contract metadata readable for routing and diagnostics.

## What it does

When configured, writers call an encryptor before storing payload text. Dispatch and processor paths decrypt payload text before deserialization. Inbox and outbox use axis-specific protector interfaces so each can use separate keys or providers.

## Public surface

### Consumer contracts

- **`IPayloadEncryptor`**: Core abstraction with `EncryptAsync` and `DecryptAsync`.
- **`IInboxPayloadProtector`** and **`IOutboxPayloadProtector`**: Axis-specific wrappers over `IPayloadEncryptor`.
- **`InboxModuleBuilder.UsePayloadEncryption(IPayloadEncryptor)`**
- **`OutboxModuleBuilder.UsePayloadEncryption(IPayloadEncryptor)`**

### Invocation

- Encryption is transparent after registration.
- Accept/enqueue and transactional writer paths call encryption automatically before store append.
- Processor and dispatcher paths decrypt automatically before message deserialization.

### Registration

- Register encryption separately on inbox and outbox builders.
- You can use the same encryptor instance for both axes, or independent implementations per axis.

### Configuration

- Key management and algorithm choice are application-owned.
- Contract fields (name and version) remain plaintext by design.
- Payload validation behavior for outbox transport dispatch remains controlled by dispatcher options (`ValidatePayloadBeforeDispatch`).

### Extension points

- Custom encryptor implementations can integrate KMS, HSM, envelope encryption, or key rotation.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Messaging.Abstractions` | `IPayloadEncryptor` |
| `LiteBus.Inbox.Abstractions` | `IInboxPayloadProtector`, builder registration |
| `LiteBus.Outbox.Abstractions` | `IOutboxPayloadProtector`, builder registration |
| `LiteBus.Inbox`, `LiteBus.Outbox` | Writer and processor integration with payload protection |

## Requires

- Encryptor registration on each axis where payload protection is needed.
- Compatible decrypt behavior for all stored payloads, including historical rows.

## Invariants

- Contract name and version are not encrypted.
- Encryption is applied before store write and decryption before deserialize.
- Inbox and outbox can use different protector registrations.

## Non-goals

- Built-in key vault or key rotation policy.
- Field-level selective payload encryption.
- Encryption of all envelope metadata columns.

## Observability

No payload-encryption-specific metric exists.

### Failure signals

- **Kind**: Exceptions and logs on encryption/decryption failures.
- **When emitted**: Writer encrypt path failures, processor decrypt path failures.
- **Operational note**: Treat repeated decrypt failures as data/key mismatch incidents.

### Indirect processor impact

- `failed` and `dead_lettered` counters can rise when payload decrypt or deserialize fails during processing.

## Deep docs

- [Inbox](../../Inbox.md)
- [Outbox](../../Outbox.md)
- [Architecture](../../Architecture.md)

## Test coverage

### Consolidated test projects

- `LiteBus.Inbox.UnitTests`
- `LiteBus.Outbox.UnitTests`
- `LiteBus.Durable.IntegrationTests`

### Covered use cases

- Builder-level payload encryption registration per axis.
- Encrypt-on-write and decrypt-on-dispatch behavior through inbox and outbox pipelines.
- Failure handling paths when payload cannot be decrypted.

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Online key rotation with mixed historical and new ciphertext | Application-owned pattern | No canonical end-to-end fixture in durable-core tests | Integration | Medium |

### Out-of-scope use cases

- Vendor-specific key lifecycle orchestration.
# Payload encryption at rest

**ID:** `durable-core.payload-encryption`  
**Maturity:** GA

## Summary

Encrypt serialized message payloads at rest while keeping contract name and version plaintext for dispatch and diagnostics.

## What it does

Applications register `IPayloadEncryptor` through `UsePayloadEncryption` on inbox and outbox module builders. Writers encrypt before store insert; dispatchers decrypt after read. Axis-specific `IInboxPayloadProtector` / `IOutboxPayloadProtector` registrations isolate encryptor keys per axis. Transactional accept and enqueue paths use the same protector when configured.

## Public surface

### Consumer contracts

- **`IPayloadEncryptor`**: Application-supplied encrypt and decrypt for serialized payload strings. Contract name and version stay plaintext in envelope rows.
- **`IInboxPayloadProtector`**: Inbox DI key extending `IPayloadEncryptor`. Resolved by inbox writers, transactional accept, and inbox dispatchers.
- **`IOutboxPayloadProtector`**: Outbox DI key extending `IPayloadEncryptor`. Resolved by outbox writers, transactional enqueue, and outbox dispatchers.

### Registration

- **`InboxModuleBuilder.UsePayloadEncryption(IPayloadEncryptor)`**: Registers encryptor and wraps it as `IInboxPayloadProtector` at module build.
- **`OutboxModuleBuilder.UsePayloadEncryption(IPayloadEncryptor)`**: Registers encryptor and wraps it as `IOutboxPayloadProtector` at module build.

Register distinct encryptor instances per axis when keys or algorithms must differ. Omit registration to store plaintext JSON (default).

### Runtime call sites

| Component | Operation |
| --- | --- |
| `InboxEnvelopeFactory` | Encrypt on accept before store insert |
| `CommandInboxDispatcher` / `TransportInboxDispatcher` | Decrypt after load before handler or transport dispatch |
| Outbox envelope factory and dispatchers | Same pattern on outbox axis |
| Transactional EF accept/enqueue interceptors | Encrypt within domain unit-of-work when protector registered |

### Extension points

- Application implements **`IPayloadEncryptor`** with chosen algorithm, key source, and rotation policy.
- Multi-tenant key selection from envelope metadata is application logic inside the encryptor; LiteBus passes ciphertext as opaque strings.

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Inbox.Abstractions`, `LiteBus.Outbox.Abstractions` | Builder extension |
| `LiteBus.Inbox`, `LiteBus.Outbox` | Payload protector adapters |
| `LiteBus.Messaging.Abstractions` | `IPayloadEncryptor` contract |
| Application | Encryption algorithm and key management |

## Requires

- Application-owned `IPayloadEncryptor` implementation
- Consistent keys across all writers and dispatchers reading the same store
- Key rotation plan outside LiteBus (re-encryption not built-in)

## Invariants

- Contract name and version remain plaintext in envelope rows
- Ciphertext stored as opaque bytes or strings; stores treat payload as blob
- Decrypt failure surfaces at dispatch time
- Encryption optional; default path stores plaintext JSON

## Non-goals

- Envelope field-level encryption of metadata columns
- Automatic key rotation or multi-key decrypt in framework
- HSM integration (application wraps encryptor)

## Observability

No dedicated encryption meter or activity source ships with payload protection. Instrumentation flows through dispatch and processor paths.

### Dispatch and processor signals

| Signal | Kind | When emitted | Operational note |
| --- | --- | --- | --- |
| Dispatch exception | Log + processor retry | `DecryptAsync` throws during dispatcher load | Row may enter failed/retry or dead-letter per retry policy |
| `litebus.inbox.processor.failed` | Counter (internal name) | Decrypt or handler failure before terminal complete | Rising rate after enabling encryption may indicate key mismatch |
| `litebus.inbox.processor.dead_lettered` | Counter (internal name) | Retry exhausted or hook policy after decrypt failure | Inspect dead-letter payload metadata, not ciphertext |
| `litebus.outbox.processor.dead_lettered` | Counter (internal name) | Outbox decrypt failure on publish path | Same key-consistency checks as inbox |
| `litebus.inbox.processor.dispatch_duration` / outbox equivalent | Histogram | Includes decrypt time inside dispatch span | Compare before/after enabling encryption |

Register public processor instruments through **`AddLiteBusInboxMetrics()`** and **`AddLiteBusOutboxMetrics()`**. Counters above use stable names in code but are not all exposed as public constants on telemetry types.

### What is not emitted

- No counter for encrypt operations at accept/enqueue time
- No gauge for ciphertext size or algorithm id
- No separate health check for key availability

### Registration checklist

1. Implement **`IPayloadEncryptor`** in application code.
2. Call **`UsePayloadEncryption`** on each axis builder that shares the store.
3. Register OTel processor metrics to observe decrypt failures indirectly.
4. Log key id or tenant inside the encryptor when rotation debugging is required (application-owned).

## Deep docs

- [Roadmap](../../Roadmap.md) (payload encryption note)
- [Architecture](../../Architecture.md) (encryption rotation)
- [Security and tenancy](../../Security-and-Tenancy.md)

## Test coverage

### Covered use cases

#### `PayloadEncryptionTests.Inbox_RoundTripsEncryptedPayloadThroughDispatch`

- **Use case**: When inbox encryption is configured, accept stores ciphertext and dispatch delivers plaintext to the handler.
- **Test kind**: Unit
- **Description**: Inbox module with test encryptor and in-process dispatcher.
- **Behavior**: Full accept, process, dispatch round trip.
- **Expected outcome**: Handler receives decrypted message body.
- **Remarks**: `tests/LiteBus.Enterprise.UnitTests`

#### `PayloadEncryptionTests.CommandInboxDispatcher_DecryptsProtectedPayload`

- **Use case**: When a protected payload is loaded, the in-process inbox dispatcher decrypts before mediation.
- **Test kind**: Unit
- **Description**: Dispatcher with `IInboxPayloadProtector` registered.
- **Behavior**: Dispatch leased envelope with ciphertext payload.
- **Expected outcome**: Successful dispatch to handler.
- **Remarks**: `tests/LiteBus.Enterprise.UnitTests`

#### `PayloadEncryptionTests.EventOutboxDispatcher_DecryptsProtectedPayload`

- **Use case**: When a protected outbox payload is loaded, the outbox dispatcher decrypts before publication.
- **Test kind**: Unit
- **Description**: Outbox dispatcher with `IOutboxPayloadProtector`.
- **Behavior**: Dispatch leased outbox envelope with ciphertext.
- **Expected outcome**: Successful publish path with decrypted body.
- **Remarks**: `tests/LiteBus.Enterprise.UnitTests`

#### `InboxEnvelopeFactoryTests.CreateAsync_should_encrypt_payload_when_protector_configured`

- **Use case**: When a protector is registered, the inbox envelope factory encrypts payload before persistence projection.
- **Test kind**: Unit
- **Description**: Factory with `IInboxPayloadProtector` mock or test double.
- **Behavior**: `CreateAsync` for accept item.
- **Expected outcome**: Stored payload column contains ciphertext, not plaintext JSON.
- **Remarks**: Inbox unit tests

#### `TransactionalOutboxEnqueueTests.EnqueueAsync_should_encrypt_payload_when_protector_configured`

- **Use case**: When transactional outbox enqueue runs with a protector, ciphertext is written within the EF unit of work.
- **Test kind**: Unit
- **Description**: EF transactional outbox with `IOutboxPayloadProtector`.
- **Behavior**: `EnqueueAsync` through transactional writer.
- **Expected outcome**: Encrypted payload persisted on outbox entity.
- **Remarks**: EF Core outbox tests

#### `TransactionalInboxAcceptTests.AcceptAsync_should_encrypt_payload_when_protector_configured`

- **Use case**: When transactional inbox accept runs with a protector, ciphertext is written within the EF unit of work.
- **Test kind**: Unit
- **Description**: EF transactional inbox with `IInboxPayloadProtector`.
- **Behavior**: `AcceptAsync` through transactional writer.
- **Expected outcome**: Encrypted blob stored on inbox entity.
- **Remarks**: EF Core inbox tests

### Untested use cases

| Use case | Supported? | Gap | Suggested test kind | Priority |
| --- | --- | --- | --- | --- |
| Multi-tenant key selection from metadata | Yes | Application encryptor concern; no sample multi-key test | Unit | Low |
| Key rotation with multi-key decrypt | No | Not built-in | — | — |
| PostgreSQL store round-trip with encryption | Yes | Covered via unit/EF tests; no dedicated PostgreSQL E2E | Integration | Low |

### Out-of-scope use cases

- Envelope metadata column encryption
- Automatic key rotation in framework
- HSM integration (application wraps encryptor)
