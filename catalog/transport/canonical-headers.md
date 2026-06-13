# transport.canonical-headers

- **ID**: `transport.canonical-headers`
- **Name**: Canonical wire headers
- **Maturity**: GA
- **Summary**: Stable application header names and typed readers shared across all broker adapters.

## What it does

`TransportHeaders` defines canonical lowercase header names for durable messaging metadata: message id, contract name and version, correlation and causation ids, tenant id, trace context, idempotency key, visibility scheduling fields, and SQS content encoding. Dispatch and ingress map inbox/outbox envelope fields to these names so messages remain wire-compatible when switching brokers.

`TransportHeaderValues` reads header dictionaries with broker-tolerant coercion: strings from UTF-8 byte arrays, integers from numeric or string forms, and invariant-culture parsing. Ingress uses these helpers; adapters copy broker properties into the header dictionary on `TransportMessage`.

Legacy `CorrelationId` (PascalCase) is accepted on ingress only; publishers should emit `correlation-id`.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `TransportHeaders` | `MessageId`, `ContractName`, `ContractVersion`, `CorrelationId`, `CausationId`, `TenantId`, `TraceContext`, `IdempotencyKey`, `VisibleAfter`, `VisibleAfterDelay`, `ContentEncoding`, `LegacyCorrelationId` | Stable wire names |
| `TransportHeaderValues` | `GetString(headers, name)` | Read string header with coercion |
| `TransportHeaderValues` | `GetInt32(headers, name)` | Read numeric header |
| `TransportHeaderValues` | `ConvertToString(value)` | Coerce broker-native values |
| `TransportHeaderMappingException` | | Missing required header on ingress mapping |

## Packages

- `LiteBus.Transport.Abstractions`

## Requires

- None.

## Invariants

- Header names are stable public contract; renames are breaking changes for persisted and in-flight messages.
- Publishers on the LiteBus dispatch path should use `TransportHeaders` constants, not ad hoc names.
- Binary SQS bodies use `litebus-content-encoding: base64` when required.

## Non-goals

- Envelope serialization format selection (JSON contract bodies are owned by messaging and durable axes).
- Automatic header encryption or compression.
- Broker-specific property namespaces beyond the mapped application headers.

## Observability

- Trace context header (`litebus-trace-context`) carries distributed trace propagation when dispatch copies envelope metadata.
- Header values may appear on `transport.publish` and `transport.consume` span tags when mapped to message properties (message id, correlation id).

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `CanonicalHeaders_ShouldUseStableWireNames` | `LiteBus.Transport.UnitTests` |
| `GetString_ShouldReadByteEncodedHeaders` | `LiteBus.Transport.UnitTests` |
| `GetString_ShouldConvertSupportedHeaderValueTypes` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `GetString_WhenHeadersNull_ShouldThrow` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `GetInt32_ShouldParseNumericHeaderVariants` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `GetInt32_WhenValueNotNumeric_ShouldReturnNull` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `PublishAsync_WithLiteBusHeaders_PreservesHeaderValues` | `LiteBus.Transport.Amqp.IntegrationTests` |
| `ToSendMessageRequest_WithBinaryBody_ShouldBase64Encode` | `LiteBus.Transport.AwsSqs.UnitTests` |
| `ToTransportMessage_WithBase64Body_ShouldDecodeBytes` | `LiteBus.Transport.AwsSqs.UnitTests` |
| `MissingContractName_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` (InMemory, Kafka) |
| `MissingContractVersion_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` (InMemory) |
| `WrongContractVersion_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` (InMemory) |
| `InvalidMessageId_ShouldAcceptWithGeneratedInboxId` | `LiteBus.DurableTransport.IntegrationTests` (Kafka, AWS SQS) |

### Untested

- `LegacyCorrelationId` acceptance on ingress with a live broker end-to-end.
- `VisibleAfter` and `VisibleAfterDelay` header round-trip through each broker adapter.
- `TransportHeaderMappingException` throw site on missing contract headers at mapper boundary.

### Out-of-scope

- Envelope serialization format selection.
- Automatic header encryption or compression.
- Broker-specific property namespaces beyond mapped application headers.

## Deep docs

- [Amqp-Transport.md](../../Amqp-Transport.md)
- [Aws-Sqs-Transport.md](../../Aws-Sqs-Transport.md) (Wire encoding)
