# ingress.aws-sqs

- **ID**: `ingress.aws-sqs`
- **Name**: AWS SQS inbox ingress
- **Maturity**: Beta
- **Summary**: Polls an SQS queue and accepts messages into the inbox through shared transport ingress.

## What it does

`UseAwsSqsIngress` registers `AwsSqsInboxIngressModule`. The module maps `AwsSqsInboxIngressOptions` (queue URL destination, prefetch batch size, requeue) into shared transport ingress options, bootstraps `AwsSqsTransportModule` when needed, and registers the shared handler and consumer.

SQS visibility timeout and delete-on-ack semantics are implemented in the transport consumer; ingress applies shared accept-then-ack ordering on top.

## Public surface

```csharp
inbox.UseAwsSqsIngress(ingress =>
{
    ingress.UseOptions(new AwsSqsInboxIngressOptions
    {
        Destination = queueUrl,
        PrefetchCount = 10,
        Connection = sqsOptions,
        RequeueOnFailure = true
    });
});
```

| Builder API | Role |
| --- | --- |
| `InboxModuleBuilder.UseAwsSqsIngress(Action<AwsSqsInboxIngressModuleBuilder>)` | Registration extension |
| `AwsSqsInboxIngressModuleBuilder.UseOptions(AwsSqsInboxIngressOptions)` | Queue URL and connection |
| `AwsSqsInboxIngressModuleBuilder.DisableIngressConsumer()` | Handler without poll loop |
| `AwsSqsInboxIngressModule` | Child module |

## Packages

- `LiteBus.Inbox.Ingress.AwsSqs`
- `LiteBus.Transport.AwsSqs` (transitive when bootstrapped)

## Requires

- `ingress.registration`
- Shared ingress capabilities
- `transport.aws-sqs`
- Inbox storage and contracts

## Invariants

- `Destination` (queue URL) and `Connection` are required at compose time.
- Standard LiteBus wire headers required for contract resolution.
- Beta tier per v6 feature index.

## Non-goals

- SNS fan-out configuration (application wiring).
- FIFO ordering guarantees beyond SQS and transport adapter behavior.
- GA tier declaration.

## Observability

### Ingress metrics

| Instrument | When incremented |
| --- | --- |
| `ingress.ack_failed_after_accept` | SQS delete-on-ack fails after inbox accept |

Meter `LiteBus.Inbox` via `AddLiteBusInboxMetrics()`.

### Transport tracing and metrics

| Signal | Broker tag | Registration |
| --- | --- | --- |
| `transport.consume` activity | — | SQS OpenTelemetry or `AddLiteBusTransportInstrumentation()` |
| `litebus.transport.circuit_breaker.open` | `sqs` | Transport metrics when ingress bootstraps adapter |
| `litebus.transport.circuit_breaker.failure_count` | `sqs` | same |

Visibility timeout and delete semantics are transport-layer; ingress applies accept-then-ack ordering on top.

### Structured logs

EventId 3002, 3003, 3004 from `TransportInboxIngressLogMessages`.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `PublishThroughSqs_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.DurableTransport.IntegrationTests` |
| `UnknownContract_ShouldNotWriteToStore` | `LiteBus.DurableTransport.IntegrationTests` |
| `InvalidJson_ShouldNotWriteToStore` | `LiteBus.DurableTransport.IntegrationTests` |
| `StoreFull_ShouldDrainQueueAndKeepPrefilledRow` | `LiteBus.DurableTransport.IntegrationTests` |
| `RequeueEnabled_WithTransientStoreFailure_ShouldEventuallyAccept` | `LiteBus.DurableTransport.IntegrationTests` |
| `RequeueDisabled_WithPoisonMessage_ShouldDrainQueue` | `LiteBus.DurableTransport.IntegrationTests` |
| `DuplicateMessageId_ShouldCreateSingleInboxRow` | `LiteBus.DurableTransport.IntegrationTests` |
| `MissingContractName_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` |
| `WrongContractVersion_ShouldDiscardWithoutStoreWrite` | `LiteBus.DurableTransport.IntegrationTests` |
| `InvalidMessageId_ShouldAcceptWithGeneratedInboxId` | `LiteBus.DurableTransport.IntegrationTests` |
| `InboxIngressExtensions_ShouldRegisterIngressServices` | `LiteBus.DurableTransport.IntegrationTests` (AWS SQS case) |

### Untested

- SQS FIFO ordering and deduplication semantics.
- Delete-on-ack failure with `ingress.ack_failed_after_accept` metric assertion.
- High `PrefetchCount` receive batch sizing under LocalStack load.

### Out-of-scope

- SNS fan-out configuration (application wiring).
- FIFO ordering guarantees beyond SQS and transport adapter behavior.
- GA tier declaration.

## Deep docs

- [AWS SQS transport](../../Aws-Sqs-Transport.md)
- [v6 feature index — Ingress](../../v6-Feature-Index.md)
