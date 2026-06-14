# runtime.payload-protection

- **ID**: `runtime.payload-protection`
- **Name**: Payload encryption hook
- **Maturity**: GA
- **Summary**: Adds optional payload text encryption and decryption through `IPayloadEncryptor` and `PayloadProtection`.

## What it does

Runtime calls:

- `PayloadProtection.ProtectAsync(payload, encryptor, token)` before durable write
- `PayloadProtection.UnprotectAsync(payload, encryptor, token)` before deserialization

With no encryptor, payload is passed through unchanged.

## Public surface

| API | Role |
| --- | --- |
| `IPayloadEncryptor.EncryptAsync(...)` | Encrypts payload |
| `IPayloadEncryptor.DecryptAsync(...)` | Decrypts payload |
| `PayloadProtection.ProtectAsync(...)` | Encrypt-or-pass-through helper |
| `PayloadProtection.UnprotectAsync(...)` | Decrypt-or-pass-through helper |

## Packages

- `LiteBus.Messaging.Abstractions`
- `LiteBus.Messaging`

## Requires

- `runtime.message-serialization`

## Invariants

- Null payload is rejected.
- Null encryptor returns original payload.
- Contract metadata remains plaintext.

## Non-goals

- Key management and rotation workflows.

## Observability

No dedicated instrumentation in runtime core.

## Test coverage

### Covered use cases

#### `LiteBusV6CompositionSmokeTests.AddLiteBusV6_ShouldPersistSagaStateAcrossCorrelatedCommands`
- **Test kind**: Component
- **Expected outcome**: runtime durable flow keeps correlated payload lifecycle stable

### Untested use cases

| Use case | Priority | Notes |
| --- | --- | --- |
| Direct unit tests for `PayloadProtection` pass-through and encryptor-invocation paths | High | API is source-verified, explicit unit tests are limited |

### Out-of-scope use cases

- Built-in encryptor implementation.
