# transport.aws-sqs

- **ID**: `transport.aws-sqs`
- **Name**: AWS SQS transport
- **Maturity**: Beta
- **Summary**: Amazon SQS publish and long-poll consume through `LiteBus.Transport.AwsSqs`.

## What it does

`AwsSqsTransportModule` registers `SqsPublisher` and `SqsConsumer` using the AWS SDK for .NET. `Destination` is the queue URL; SQS has no separate route dimension. Long polling is configured on `AwsSqsTransportOptions`. Failed handlers use `SqsRequeueBackoff` before delete or visibility timeout extension patterns.

CI validates against LocalStack; live AWS account testing is application responsibility before critical workloads.

## Public surface

| API | Role |
| --- | --- |
| `AwsSqsTransportModule` | DI registration |
| `AwsSqsTransportOptions` | Region, credentials, service URL (LocalStack), long poll wait |
| `SqsPublisher.PublishAsync` | `SendMessage` |
| `SqsConsumer.StartAsync` | Long-poll receive loop |
| `SqsMessageMapper` | Message attributes and body mapping |
| `SqsRequeueBackoff` | Visibility timeout backoff from receive count |
| `LiteBusTransportAwsTelemetry.MeterName` | Reserved meter identity (`LiteBus.Transport.AwsSqs`) |

## Packages

| Package | Role |
| --- | --- |
| `LiteBus.Transport.AwsSqs` | Core adapter |

## Requires

- `transport.publish-consume-contracts`
- `transport.single-broker-registration`
- IAM-permitted SQS queue URL and AWS credentials or LocalStack endpoint

## Invariants

- One transport module per process.
- At-least-once delivery; handlers must be idempotent.
- Message attributes carry canonical LiteBus headers within SQS size limits.

## Non-goals

- SNS fan-out configuration (application composes SNS to SQS separately)
- FIFO ordering guarantees unless application uses FIFO queues with deduplication outside LiteBus defaults
- Cross-account queue policy automation

## Observability

### Tracing

- `transport.publish` and `transport.consume` activities (`transport.tracing`).

### Circuit breaker metrics

| Item | Value |
| --- | --- |
| Meter | `LiteBus.Transport` |
| Broker tag | `litebus.transport.broker="sqs"` |
| Gauges | `litebus.transport.circuit_breaker.open`, `litebus.transport.circuit_breaker.failure_count` |
| Registration | `TransportMetricsRegistration.RegisterIfNeeded(configuration, "sqs")` |

### Reserved meter

`LiteBusTransportAwsTelemetry.MeterName` is a placeholder for future SQS-specific instruments beyond shared circuit breaker gauges.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `Build_ShouldRegisterTransportServices` | `LiteBus.Transport.AwsSqs.UnitTests` |
| `Build_SecondTransportModule_ShouldThrow` | `LiteBus.Transport.AwsSqs.UnitTests` |
| `ToSendMessageRequest_ShouldMapBodyAndHeaders` | `LiteBus.Transport.AwsSqs.UnitTests` |
| `ToSendMessageRequest_WithBinaryBody_ShouldBase64Encode` | `LiteBus.Transport.AwsSqs.UnitTests` |
| `ToTransportMessage_WithBase64Body_ShouldDecodeBytes` | `LiteBus.Transport.AwsSqs.UnitTests` |
| `ToTransportMessage_ShouldExposeAckDelegates` | `LiteBus.Transport.AwsSqs.UnitTests` |
| `ComputeRequeueVisibilityTimeout_shouldHonorReceiveCount` | `LiteBus.Transport.AwsSqs.UnitTests` |
| `ComputePollBackoff_shouldIncreaseWithBatchFailures` | `LiteBus.Transport.AwsSqs.UnitTests` |
| `ProcessPendingAsync_ShouldPublishEnvelopeToSqsQueue` | `LiteBus.Inbox.Ingress.AwsSqs.IntegrationTests` |
| `ProcessPendingAsync_WhenTopicMissing_ShouldUseContractNameAsRoute` | `LiteBus.Inbox.Ingress.AwsSqs.IntegrationTests` |
| `ProcessPendingAsync_ShouldPublishLeasedEnvelopeToSqsQueue` | `LiteBus.Inbox.Ingress.AwsSqs.IntegrationTests` |
| `PublishThroughSqs_ShouldAcceptProcessAndDispatchCommand` | `LiteBus.Inbox.Ingress.AwsSqs.IntegrationTests` |
| `UnknownContract_ShouldNotWriteToStore` | `LiteBus.Inbox.Ingress.AwsSqs.IntegrationTests` |
| `RequeueDisabled_WithPoisonMessage_ShouldDrainQueue` | `LiteBus.Inbox.Ingress.AwsSqs.IntegrationTests` |
| `ProcessPendingAsync_WhenBrokerUnreachable_ShouldMarkFailedWithVisibleAfter` | `LiteBus.Inbox.Ingress.AwsSqs.IntegrationTests` |
| `ProcessPendingAsync_WhenCircuitBreakerOpen_ShouldNotPublish` | `LiteBus.Inbox.Ingress.AwsSqs.IntegrationTests` |

### Untested

- Raw `SqsPublisher` / `SqsConsumer` integration without durable dispatch or ingress.
- Circuit breaker gauge export with `litebus.transport.broker="sqs"`.
- Live AWS account (non-LocalStack) publish and consume.

### Out-of-scope

- SNS fan-out configuration.
- FIFO ordering guarantees unless application configures FIFO outside LiteBus defaults.
- Cross-account queue policy automation.

## Deep docs

- [Aws-Sqs-Transport.md](../../Aws-Sqs-Transport.md)
- [Architecture.md](../../Architecture.md) (Transport Platform)
