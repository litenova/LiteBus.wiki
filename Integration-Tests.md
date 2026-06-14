# Integration tests

This page is the reference for LiteBus integration tests: which projects exist, what infrastructure each one uses, and which behavioral scenarios they prove. It is written for maintainers adding broker or storage coverage and for contributors running the suite locally or in CI.

For handler-level and in-memory processor recipes, see [Testing LiteBus](Testing-LiteBus.md). For durable messaging setup snippets, see [Testing](Testing.md).

> [!NOTE]
> Project counts, trait names, and container images reflect the repository at the time this page was written. When in doubt, inspect `tests/` and `.github/workflows/build-and-test.yml`.

## How integration tests are organized

LiteBus splits integration tests by **concern**, not by a single mega-project. Each project owns one adapter surface (a broker, a database, a host bridge) and proves **outcomes**: store row transitions, wire headers, processor passes, manifest registration, or HTTP responses. Tests that only assert "the module builds" or "the type resolves from DI" are rare; registration smoke tests exist mainly in the durable transport matrix.

```mermaid
flowchart TB
  subgraph fast [No Docker]
    DTFast["InMemory transport + registration smoke"]
    HC["HealthChecks integration"]
    OT["OpenTelemetry integration"]
  end

  subgraph docker [Docker / Testcontainers]
    DTBrokers["Broker transport / Kafka, AWS, Azure"]
    PG["Storage.PostgreSql"]
    EF["Inbox/Outbox EF Core"]
    AMQP["Transport + Ingress + Dispatch AMQP"]
    ASP["Extensions.AspNetCore + PostgreSQL"]
  end

  subgraph shared [Shared libraries]
    ST["LiteBus.Storage.Testing contract suites"]
    DTT["LiteBus.Transport.IntegrationTesting helpers"]
    LT["LiteBus.Testing DI helpers"]
  end

  DTBrokers --> DTT
  PG --> ST
  EF --> ST
  AMQP --> DTT
```

### Project inventory

| Project | Layer tested | Docker | Primary fixture |
|---------|--------------|:------:|-----------------|
| `LiteBus.Inbox.Ingress.Kafka.IntegrationTests` | Kafka ingress into `IInbox` | Yes | `KafkaBrokerFixture` |
| `LiteBus.Inbox.Dispatch.Kafka.IntegrationTests` | Inbox processor → Kafka publish | Yes | `KafkaBrokerFixture` |
| `LiteBus.Outbox.Dispatch.Kafka.IntegrationTests` | Outbox processor → Kafka publish | Yes | `KafkaBrokerFixture` |
| `LiteBus.Inbox.Ingress.AwsSqs.IntegrationTests` | SQS ingress into `IInbox` | Yes | `LocalStackSqsFixture` |
| `LiteBus.Inbox.Ingress.AzureServiceBus.IntegrationTests` | Service Bus ingress into `IInbox` | Yes | `ServiceBusEmulatorFixture` |
| `LiteBus.Inbox.Ingress.InMemory.IntegrationTests` | In-memory ingress (no broker) | No | None |
| `LiteBus.Inbox.Dispatch.InMemory.IntegrationTests` | In-memory inbox dispatch | No | None |
| `LiteBus.Outbox.Dispatch.InMemory.IntegrationTests` | In-memory outbox dispatch | No | None |
| `LiteBus.Storage.PostgreSql.IntegrationTests` | PostgreSQL inbox/outbox/saga storage, schema, hosting | Yes | `PostgreSqlFixture` |
| `LiteBus.Inbox.Storage.EntityFrameworkCore.IntegrationTests` | EF Core inbox store and processor E2E | Yes | `PostgreSqlFixture`, `SqlServerFixture` |
| `LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests` | EF Core outbox store and processor E2E | Yes | `PostgreSqlFixture`, `SqlServerFixture` |
| `LiteBus.Transport.Amqp.IntegrationTests` | AMQP publish/consume/ack/nack wire behavior | Yes | `RabbitMqFixture`, `LavinMqFixture` |
| `LiteBus.Inbox.Ingress.Amqp.IntegrationTests` | AMQP ingress into `IInbox` | Yes | `RabbitMqBrokerFixture`, `LavinMqBrokerFixture` |
| `LiteBus.Inbox.Dispatch.Amqp.IntegrationTests` | Inbox processor → AMQP publish | Yes | RabbitMQ/LavinMQ + optional `PostgreSqlFixture` |
| `LiteBus.Outbox.Dispatch.Amqp.IntegrationTests` | Outbox processor → AMQP publish | Yes | RabbitMQ/LavinMQ + optional `PostgreSqlFixture` |
| `LiteBus.Extensions.AspNetCore.IntegrationTests` | Management HTTP endpoints | Yes | `PostgreSqlFixture` |
| `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` | `AddLiteBus` health check aggregation | No | InMemory inbox only |
| `LiteBus.Extensions.OpenTelemetry.IntegrationTests` | OTel meter/activity subscription | No | SDK smoke only |
| `LiteBus.Inbox.Ingress.InMemory.IntegrationTests` | Legacy in-memory transport wire tests | No | **Deprecated**; scenarios ported to `Inbox.Ingress.InMemory` and dispatch InMemory projects |

Supporting libraries (not test executors):

| Library | Role |
|---------|------|
| `LiteBus.Transport.IntegrationTesting` | Shared broker fixtures, xUnit traits, `DockerTestGate`, `FlakyInbox`, polling helpers, Kafka/AWS/Azure fixture hosts |
| `LiteBus.Storage.Testing` (`tests/`) | Abstract `InboxStoreContractTests`, `OutboxStoreContractTests`, retention contract suites (not a vstest executor; `IsTestProject=false`) |
| `LiteBus.Testing` | `AddInboxStoreRoles`, `LiteBusTestBase`, manual `MessageRegistry` isolation |

## Shared infrastructure patterns

### Testcontainers and images

All Docker-backed fixtures use [Testcontainers for .NET](https://dotnet.testcontainers.org/) (central version in `tests/Directory.Packages.props`).

| Container | Image / module | Used by |
|-----------|----------------|---------|
| PostgreSQL | `postgres:16-alpine` via `Testcontainers.PostgreSql` | PostgreSQL storage, EF Core, AspNetCore management, AMQP+PG combos |
| SQL Server | `Testcontainers.MsSql` | EF Core inbox/outbox on SQL Server |
| RabbitMQ | `rabbitmq:4-management` via `Testcontainers.RabbitMq` | AMQP transport, ingress, dispatch, PG reliable messaging |
| LavinMQ | `cloudamqp/lavinmq` via generic `ContainerBuilder` | Second AMQP broker for compatibility |
| Kafka (Redpanda) | `docker.redpanda.com/redpandadata/redpanda:v24.3.7` via `Testcontainers.Redpanda` (default); Confluent via `Testcontainers.Kafka` when `LITEBUS_KAFKA_TEST_BROKER=confluent` | Kafka ingress, dispatch, outbox |
| LocalStack | `localstack/localstack:4.2` via `Testcontainers.LocalStack` | AWS SQS durable transport |
| Azure Service Bus emulator | `Testcontainers.ServiceBus` + `servicebus-emulator-config.json` | Azure durable transport |

### Fixture lifetime

| Pattern | When used | Example |
|---------|-----------|---------|
| `ICollectionFixture<T>` | One expensive container per test collection | `KafkaBrokerCollection`, `ServiceBusEmulatorCollection`, `LocalStackSqsCollection` |
| `IClassFixture<T>` | One container shared by all tests in a class | `PostgreSqlFixture` in storage and EF Core projects |
| Per-test fixture | Isolated broker when tests mutate queues or need clean state | `AmqpInboxIngressBatchIntegrationTests` creates its own `RabbitMqBrokerFixture` |
| Inline `new Fixture()` + `try/finally` | Composite scenarios (PG + RabbitMQ in one test) | `PostgreSqlReliableMessagingEndToEndTests` |

### Docker unavailable behavior

Projects differ in how they handle a missing Docker daemon:

| Behavior | Projects | Mechanism |
|----------|----------|-----------|
| **Fail fast** with clear message | PostgreSQL storage, most AMQP, EF Core | Fixture `InitializeAsync` throws `InvalidOperationException` with `DockerRequiredMessage` |
| **Skip tests** | Durable transport (Kafka/AWS/Azure emulator) | `DockerTestGate` + `[SkippableFact]` + `Skip.IfNot(_fixture.IsAvailable)` (Azure emulator) |
| **No Docker needed** | InMemory transport matrix, health checks, OpenTelemetry | Always runs |

CI (`.github/workflows/build-and-test.yml`) runs unit tests without Docker, then runs durable transport in three filtered batches (`TransportFast`, `TransportDocker`, `TransportAzure`), then all other `*IntegrationTests*` projects when Docker is available.

### Environment variable overrides (local troubleshooting)

Fixtures can bypass Testcontainers when a connection string is already available:

| Variable | Bypasses |
|----------|----------|
| `LITEBUS_TEST_POSTGRES_CONNECTION_STRING` | PostgreSQL Testcontainers in storage, EF Core, AspNetCore, AMQP+PG projects |
| `LITEBUS_TEST_AZURE_SERVICEBUS_CONNECTION_STRING` + `LITEBUS_TEST_AZURE_SERVICEBUS_QUEUE` | Optional **live** Azure namespace tests only (`AzureServiceBusOptionalIntegrationTests`) |

Emulator-based Azure tests still require Docker; the env vars do not replace the emulator fixture.

### Typical test shape (durable messaging)

Most inbox/outbox integration tests follow the same pipeline:

1. Build `ServiceCollection` → `AddLiteBus(registry => …)`.
2. Register contracts, storage (`UseInMemoryStorage` or PostgreSQL/EF), and dispatch/ingress adapter.
3. **Ingress path:** publish to broker → wait for consumer → assert store/handler state.
4. **Dispatch path:** `IInbox.AcceptAsync` or `IOutbox.AddAsync` → `ProcessPendingAsync` → assert broker message or handler side effect.
5. Assert on **observable outcomes** (row status, headers on wire, handler invocation), not on internal types.

---

## Broker-backed transport integration tests

**Shared helpers:** `tests/LiteBus.Transport.IntegrationTesting/`  
**Per-broker executors:** `LiteBus.Inbox.Ingress.*.IntegrationTests`, `LiteBus.Inbox.Dispatch.*.IntegrationTests`, `LiteBus.Outbox.Dispatch.*.IntegrationTests` (Kafka, AWS SQS, Azure Service Bus, AMQP, InMemory).

InMemory scenarios run without Docker. Kafka, AWS SQS (LocalStack), and Azure Service Bus use Testcontainers.

### xUnit categories (CI filters)

| Trait | Constant | Docker | Scope |
|-------|----------|:------:|-------|
| `TransportFast` | `TransportTestTraits.Fast` | No | InMemory wire tests, `BrokerDispatchIngressRegistrationIntegrationTests` |
| `TransportDocker` | `TransportTestTraits.Docker` | Yes | Kafka, LocalStack SQS |
| `TransportAzure` | `TransportTestTraits.Azure` | Yes (emulator) | Azure Service Bus emulator + optional live overlay |

```bash
dotnet test LiteBus.slnx --filter "Category=TransportFast"
dotnet test LiteBus.slnx --filter "Category=TransportDocker"
dotnet test LiteBus.slnx --filter "Category=TransportAzure"
dotnet test LiteBus.slnx --filter "Category=TransportDocker&FullyQualifiedName~Kafka"
```

### Fixtures per broker

| Broker | Fixture | Collection | Notes |
|--------|---------|------------|-------|
| InMemory | None | N/A | Uses `UseInMemoryStorage` + in-memory transport modules |
| Kafka | `KafkaBrokerFixture` | `KafkaBrokerCollection` | Default Redpanda image; process-wide host via `KafkaBrokerSharedLifecycle`; per-test consumer group via `KafkaIngressTestSupport.CreateConnection`; override with `LITEBUS_KAFKA_TEST_IMAGE` or `LITEBUS_KAFKA_TEST_BROKER` |
| AWS SQS | `LocalStackSqsFixture` | `LocalStackSqsCollection` | Creates per-scenario queues via `CreateQueueAsync(prefix)` |
| Azure | `ServiceBusEmulatorFixture` | `ServiceBusEmulatorCollection` | Pre-declared queues in `Azure/servicebus-emulator-config.json`; `IsAvailable` gates skips |

Pre-declared Azure emulator queues: `litebus-ingress`, `litebus-dispatch`, `litebus-outbox`, `litebus-fail`. `ResolveQueue(prefix)` maps scenario names to those queues.

### Shared test messages

Defined in `TransportTestMessages.cs` under `LiteBus.Transport.IntegrationTesting`:

| Type | Used for |
|------|----------|
| `RemoteWorkCommand` | Inbox dispatch (processor publishes to broker) |
| `ShipOrderCommand` | Inbox ingress E2E (broker → accept → handler) |
| `OrderSubmittedIntegrationEvent` | Outbox dispatch |

### Scenario classes (by folder)

#### InMemory (`InMemory/`)

| Test class | Scenarios |
|------------|-----------|
| `InMemoryInboxDispatchIntegrationTests` | Inbox processor publishes leased envelope to in-memory destination with headers |
| `InMemoryOutboxDispatchIntegrationTests` | Outbox processor publishes event; full header propagation; contract-name route fallback |
| `InMemoryInboxIngressModuleIntegrationTests` | `UseInMemoryIngress` E2E accept → process → dispatch |
| `InMemoryIngressFailureIntegrationTests` | Unknown contract, invalid JSON, store full (no broker write) |
| `InMemoryIngressHeaderEdgeCaseIntegrationTests` | Missing/wrong contract headers, invalid MessageId, wrong CLR shape |
| `InMemoryIngressIdempotencyIntegrationTests` | Duplicate MessageId → single inbox row |
| `InMemoryIngressRequeueBehaviorIntegrationTests` | `RequeueOnFailure` on/off with transient failures |

#### Kafka (`LiteBus.*.Kafka.IntegrationTests`)

Shared infrastructure lives in `tests/LiteBus.Transport.IntegrationTesting/Kafka/` (`KafkaBrokerHost`, `KafkaBrokerFixture`, `KafkaIngressTestSupport`, `KafkaTransportTestInfrastructure`).

Ingress tests run production `TransportInboxIngressConsumer` and `InboxProcessorBackgroundService` through `ExecuteAsync` on background tasks. Short-lived test hosts call `DisposeProviderSafelyAsync` before tearing down Kafka clients because `IHostedService` orchestration can block on librdkafka shutdown.

| Project | Test class | Scenarios |
|---------|------------|-----------|
| `LiteBus.Inbox.Ingress.Kafka.IntegrationTests` | `KafkaInboxIngressEndToEndIntegrationTests` | Publish → ingress → processor → dispatch |
| | `KafkaInboxIngressFailureIntegrationTests` | Unknown contract, invalid JSON, store full; transient seek redelivery |
| `LiteBus.Inbox.Dispatch.Kafka.IntegrationTests` | `KafkaInboxDispatchIntegrationTests` | Inbox dispatch to Kafka topic with headers |
| `LiteBus.Outbox.Dispatch.Kafka.IntegrationTests` | `KafkaOutboxDispatchIntegrationTests` | Outbox dispatch; contract-name route fallback |
| | `KafkaDispatchFailureIntegrationTests` | Unreachable broker; circuit breaker |

Header edge cases, duplicate MessageId idempotency, and requeue-on-failure are covered in `LiteBus.Inbox.Ingress.InMemory.IntegrationTests` (and AWS for requeue). The Kafka Docker suite focuses on broker intake, end-to-end flow, dispatch/outbox wire shape, and transport seek behavior.

#### AWS SQS (`Aws/`)

| Test class | Scenarios |
|------------|-----------|
| `AwsSqsInboxIngressEndToEndIntegrationTests` | SQS → ingress → handler |
| `AwsSqsInboxIngressFailureIntegrationTests` | Unknown contract, invalid JSON, store full |
| `AwsSqsIngressIdempotencyIntegrationTests` | Duplicate MessageId |
| `AwsSqsIngressHeaderEdgeCaseIntegrationTests` | Header edge cases (SQS-specific MessageId behavior) |
| `AwsSqsIngressRequeueBehaviorIntegrationTests` | Requeue disabled (drain) vs enabled (transient store failure via `FlakyInbox`) |
| `AwsSqsInboxDispatchIntegrationTests` | Inbox dispatch to SQS |
| `AwsSqsOutboxDispatchIntegrationTests` | Outbox dispatch; contract-name route fallback |
| `AwsSqsDispatchFailureIntegrationTests` | Unreachable broker; circuit breaker |

#### Azure (`Azure/`)

| Test class | Scenarios |
|------------|-----------|
| `AzureServiceBusInboxIngressEndToEndIntegrationTests` | Emulator ingress E2E |
| `AzureServiceBusInboxIngressFailureIntegrationTests` | Unknown contract, invalid JSON, store full |
| `AzureServiceBusInboxDispatchIntegrationTests` | Inbox dispatch with full LiteBus headers |
| `AzureServiceBusOutboxDispatchIntegrationTests` | Outbox dispatch; contract-name route fallback |
| `AzureServiceBusOptionalIntegrationTests` | **Live namespace only** when env vars set; skips otherwise |

#### Registration (root)

| Test class | Scenarios |
|------------|-----------|
| `BrokerDispatchIngressRegistrationIntegrationTests` | `[Theory]` over every broker `Use*Dispatch` / `Use*Ingress` extension; asserts `TransportInboxDispatcher`, `IMessageConsumer`, etc. resolve without a live broker |

### Ingress ack policy (cross-broker)

`TransportInboxIngressConsumer` discards (no requeue) when acceptance throws:

- `MessageContractNotRegisteredException`
- `InboxDispatchException` (missing/invalid transport headers)
- `InboxStorageException` (capacity / persistence rejection)
- `InvalidOperationException`, `ArgumentException`, `FormatException`, `JsonException`

Other failures honor `RequeueOnFailure` (default `true`). Unit reference: `LiteBus.Inbox.Ingress.UnitTests/TransportInboxIngressConsumerTests.cs`.

### Coverage matrix (ingress)

| Scenario | InMemory | Kafka | AWS | Azure | AMQP sibling |
|----------|:--------:|:-----:|:---:|:-----:|:------------:|
| Happy-path E2E | yes | yes | yes | yes | yes |
| Unknown contract | yes | yes | yes | yes | yes |
| Invalid JSON | yes | yes | yes | yes | yes |
| Store full | yes | yes | yes | yes | yes |
| Duplicate MessageId | yes | — | yes | — | yes (PG+AMQP) |
| Header edge cases | yes | — | partial | — | unit |
| Requeue on/off | yes | — | yes | — | — |

### Coverage matrix (dispatch)

| Scenario | InMemory | Kafka | AWS | Azure | AMQP sibling |
|----------|:--------:|:-----:|:---:|:-----:|:------------:|
| Inbox E2E + headers | yes | yes | yes | yes | yes |
| Outbox E2E + headers | yes | yes | yes | yes | yes |
| Contract-name route fallback | yes | yes | yes | yes | yes |
| Unreachable broker / circuit breaker | — | yes | yes | — | transport IT |

AMQP wire scenarios live in sibling projects (next section), not in a single consolidated transport matrix project.

---

## PostgreSQL storage integration tests

**Project:** `tests/LiteBus.Storage.PostgreSql.IntegrationTests/`  
**Fixture:** `PostgreSqlFixture` (`postgres:16-alpine`, retry loop, optional `LITEBUS_TEST_POSTGRES_CONNECTION_STRING`)

### What this project proves

PostgreSQL is the **reference durable store** for inbox, outbox, saga, schema management, work signals, and full-stack reliable messaging.

| Area | Representative tests | Scenarios |
|------|---------------------|-----------|
| **Store contracts** | `PostgreSqlInboxStoreTests`, `PostgreSqlOutboxStoreTests`, retention variants | Inherit `LiteBus.Storage.Testing` contract suites (leasing, idempotency, dead-letter, visibility) |
| **Schema** | `PostgreSqlInboxSchemaTests`, `PostgreSqlOutboxSchemaTests`, `PostgreSqlSchemaDriftTests`, `PostgreSqlSchemaScriptTests` | Create, validate, idempotent bootstrap, concurrent bootstrap, drift detection |
| **Schema hosting** | `PostgreSqlSchemaHostingTests` | `IStartupTask` initializers: enable/disable, validate-only, second-run idempotency |
| **Processor E2E (inbox)** | `PostgreSqlInboxEndToEndTests` | Happy path, handler failure + retry, dead-letter, lease reclaim, deferred visibility, unknown contract |
| **Processor E2E (outbox)** | `PostgreSqlOutboxEndToEndTests` | Publish path through PostgreSQL store |
| **Transactional outbox** | `PostgreSqlOutboxTransactionalIntegrationTests` | Domain + outbox commit/rollback on shared connection (`UseExistingConnection`) |
| **Transactional writers** | `PostgreSqlInboxTransactionalIntegrationTests`, `PostgreSqlTransactionalWritersIntegrationTests` | `ITransactionalInbox` / `ITransactionalOutbox`: manual `CreateTransactionalStore`, combined inbox+outbox rollback, ambient `IPostgreSqlTransactionProvider` — see [Transactional messaging writes](Transactional-Messaging-Writes.md) |
| **Hosting / manifest** | `PostgreSqlInboxHostingIntegrationTests` | `IBackgroundService` processor loop, LISTEN/NOTIFY wake, retention cleanup |
| **Work signals** | `PostgreSqlInboxWorkSignalNotifyTests`, `PostgreSqlOutboxWorkSignalNotifyTests`, `*WorkSignalTests` | Notify wake vs poll; reconnection after listener break (some quarantined) |
| **Lease stress** | `PostgreSqlInboxProcessorLeaseStressTests` | Parallel workers → single terminal state per message |
| **Persist results** | `PostgreSqlInboxStorePersistResultTests`, `PostgreSqlInboxStoreBatchMarkFailedTests` | Batch completion timestamps, lease-lost reporting |
| **Saga** | `PostgreSqlSagaInboxEndToEndTests`, `PostgreSqlSagaOrchestrationDepthTests` | Saga state in PostgreSQL; multi-step workflow; compensation; parallel version safety |
| **Reliable messaging chain** | `PostgreSqlReliableMessagingEndToEndTests` | Outbox → RabbitMQ → inbox → in-process handler; duplicate delivery; ingress failures |
| **Cross-store ingress** | `PostgreSqlInboxIngressEndToEndTests` | AMQP ingress with PostgreSQL backing store |
| **Module registration** | `PostgreSqlModuleRegistrationTests` | Storage roles, schema flags, processor/ingress manifest entries, invalid combinations |
| **Utilities** | `PostgreSqlStorageUtilityTests`, `PostgreSqlIdentifierTests`, `PostgreSqlAdvisoryLockScopeTests` | Connection factory, SQL identifiers, advisory lock keys |

### Composite broker usage

`PostgreSqlReliableMessagingEndToEndTests` and `PostgreSqlInboxIngressEndToEndTests` spin up `RabbitMqBrokerFixture` inside the test alongside the shared PostgreSQL fixture. That pattern tests **storage + broker** together without pulling the full durable transport matrix project.

### Quarantined tests

Some work-signal reconnection tests carry `[Trait("Category", "Quarantine")]` due to timing sensitivity. Exclude them in routine runs if needed:

```bash
dotnet test tests/LiteBus.Storage.PostgreSql.IntegrationTests --filter "Category!=Quarantine"
```

---

## Entity Framework Core storage integration tests

**Projects:**

- `tests/LiteBus.Inbox.Storage.EntityFrameworkCore.IntegrationTests/`
- `tests/LiteBus.Outbox.Storage.EntityFrameworkCore.IntegrationTests/`

Both use the same fixture pattern as PostgreSQL storage (Testcontainers PostgreSQL and SQL Server). Tests use dedicated `IntegrationInboxDbContext` / `IntegrationOutboxDbContext` types and EF interceptors where transactional behavior matters.

### Inbox EF Core scenarios

| Test class | Scenarios |
|------------|-----------|
| `EfCoreInboxStorePostgreSqlContractTests`, `EfCoreInboxStoreSqlServerContractTests` | Full inbox store contract on EF Core |
| `EfCoreInboxProcessorEndToEndTests` | Processor happy path through EF store |
| `EfCoreInboxProcessorHandlerFailureEndToEndTests` | Handler failure → retry visibility |
| `EfCoreInboxProcessorDeadLetterEndToEndTests` | Max attempts → dead-letter |
| `EfCoreInboxProcessorLeaseExpiryEndToEndTests` | Lease expiry → reclaim |
| `EfCoreInboxProcessorDeferredVisibilityEndToEndTests` | `VisibleAfter` scheduling |
| `EfCoreInboxProcessorUnknownContractEndToEndTests` | Unknown contract terminal state |
| `EfCoreInboxSaveChangesInterceptorAbortTests` | Duplicate idempotency key aborts transaction |

### Outbox EF Core scenarios

| Test class | Scenarios |
|------------|-----------|
| `EfCoreOutboxStorePostgreSqlContractTests`, `EfCoreOutboxStoreSqlServerContractTests` | Full outbox store contract |
| `EfCoreOutboxProcessorEndToEndTests` | Processor publishes through EF store |
| `EfCoreOutboxProcessorDispatcherFailureEndToEndTests` | Dispatcher failure → retry |
| `EfCoreOutboxProcessorDeadLetterEndToEndTests` | Max attempts → dead-letter |
| `EfCoreOutboxProcessorLeaseExpiryEndToEndTests` | Lease reclaim |
| `EfCoreOutboxProcessorDeferredVisibilityEndToEndTests` | Deferred publish |
| `EfCoreOutboxTransactionalIntegrationTests` | DbContext transaction rolls back or commits outbox rows with domain changes |
| `EfCoreOutboxSaveChangesInterceptorIntegrationTests` | Interceptor persists all envelope fields; rollback behavior |

Outbox EF Core PostgreSQL tests can share `PostgreSqlCollection` for collection-scoped fixture reuse.

---

## AMQP integration tests

AMQP coverage is split across four projects: low-level transport, ingress, and dispatch (inbox and outbox). RabbitMQ and LavinMQ are both exercised where broker differences matter.

### `LiteBus.Transport.Amqp.IntegrationTests`

**Fixtures:** `RabbitMqFixture`, `LavinMqFixture`  
**Focus:** Wire protocol behavior without inbox/outbox LiteBus.

| Test class | Scenarios |
|------------|-----------|
| `AmqpTransportIntegrationTests` | Publish/consume/ack; nack+requeue redelivery; LiteBus header preservation; stop prevents delivery; cancellation; double-start guard; unreachable broker; connection/channel recovery |
| `RabbitMqAmqpTransportIntegrationTests`, `LavinMqAmqpTransportIntegrationTests` | Broker-specific smoke paths |
| `AmqpHeaderValuesTests` | Header parsing helpers (no container) |

### `LiteBus.Inbox.Ingress.Amqp.IntegrationTests`

**Fixtures:** `RabbitMqBrokerFixture`, `LavinMqBrokerFixture`  
**Storage:** InMemory inbox (fast ingress focus)

| Test class | Scenarios |
|------------|-----------|
| `AmqpInboxIngressEndToEndTests` | RabbitMQ and LavinMQ → accept → process → dispatch |
| `AmqpInboxIngressFailureTests` | Unknown contract, invalid JSON, store full → nack without requeue |
| `AmqpInboxIngressBatchIntegrationTests` | Batch accept at prefetch threshold and `BatchMaxWait` |

### `LiteBus.Inbox.Dispatch.Amqp.IntegrationTests`

| Test class | Scenarios |
|------------|-----------|
| `AmqpInboxDispatcherIntegrationTests` | InMemory storage → AMQP publish with headers |
| `RabbitMqInboxDispatchIntegrationTests`, `LavinMqInboxDispatchIntegrationTests` | Broker-specific dispatch |
| `PostgreSqlAmqpInboxDispatchIntegrationTests` | PostgreSQL store + AMQP dispatch; envelope marked completed in DB |

### `LiteBus.Outbox.Dispatch.Amqp.IntegrationTests`

| Test class | Scenarios |
|------------|-----------|
| `AmqpOutboxDispatchIntegrationTests` | Outbox → AMQP; contract-name routing key fallback |
| `PostgreSqlAmqpOutboxDispatchIntegrationTests` | PostgreSQL outbox + AMQP; row marked published |

---

## Hosting and composition integration tests

These projects validate framework bridges (layer 5) without replacing broker or storage matrices.

### `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests`

**Docker:** No  
**Setup:** InMemory inbox + registered `IDiagnosticCheck` probes + `AddHealthChecks().AddLiteBus()`

| Scenario | Expected health |
|----------|-----------------|
| Unhealthy probe registered | `Unhealthy` |
| Healthy probe registered | `Healthy` |
| No probes registered | `Degraded` |

### `LiteBus.Extensions.OpenTelemetry.IntegrationTests`

**Docker:** No  
**Setup:** OpenTelemetry SDK builder with `AddLiteBusInboxInstrumentation` / metrics extensions

Proves public `ActivitySourceName`, `MeterName`, and instrument constants are subscribed correctly (stable consumer contract).

### `LiteBus.Extensions.AspNetCore.IntegrationTests`

**Docker:** Yes (PostgreSQL)  
**Setup:** `TestServer` host with management endpoints mapped; real PostgreSQL inbox/outbox storage

| Test | Scenario |
|------|----------|
| `QueryInboxMessages_ReturnsPersistedRows` | HTTP query reflects store contents |
| `Purge_WithConfirm_DeletesRowsInStore` | Operator purge API |
| `Health_IncludesRegisteredDiagnosticProbe` | Management health includes LiteBus probes |

---

## Shared store contract tests

**Library:** `tests/LiteBus.Storage.Testing/`

Abstract test classes define **store behavior contracts** inherited by InMemory unit tests, PostgreSQL integration tests, and EF Core integration tests. One implementation, many backends.

| Suite | Covers (high level) |
|-------|---------------------|
| `InboxStoreContractTests` | Idempotency, leasing, attempt counts, dead-letter, retention, diagnostics query, purge |
| `OutboxStoreContractTests` | Enqueue, lease, publish marking, retry visibility, dead-letter |
| `InboxRetentionStoreContractTests` / `OutboxRetentionStoreContractTests` | Retention-specific roles |

When adding a custom inbox or outbox store, inherit these suites in your test project before writing broker-specific tests.

---

## Running integration tests locally

### Full solution (Docker required for most integration projects)

```bash
dotnet test LiteBus.slnx
```

If Docker is not running, PostgreSQL and AMQP integration tests **fail** during fixture setup. Durable transport Docker/Azure categories **skip** individual tests where `[SkippableFact]` is used.

### Unit tests only

```bash
dotnet test LiteBus.slnx --filter "FullyQualifiedName!~IntegrationTests"
```

### Exclude PostgreSQL integration tests

```bash
dotnet test LiteBus.slnx --filter "FullyQualifiedName!~PostgreSql"
```

### By concern

```bash
# Broker transport (CI category batches)
dotnet test LiteBus.slnx --filter "Category=TransportFast"
dotnet test LiteBus.slnx --filter "Category=TransportDocker"
dotnet test LiteBus.slnx --filter "Category=TransportAzure"
dotnet test LiteBus.slnx --filter "Category=TransportDocker&FullyQualifiedName~Kafka"

# PostgreSQL storage only
dotnet test tests/LiteBus.Storage.PostgreSql.IntegrationTests

# AMQP ingress only
dotnet test tests/LiteBus.Inbox.Ingress.Amqp.IntegrationTests
```

### Optional live Azure overlay

Set both variables, then run the Azure category:

```bash
export LITEBUS_TEST_AZURE_SERVICEBUS_CONNECTION_STRING="Endpoint=sb://..."
export LITEBUS_TEST_AZURE_SERVICEBUS_QUEUE="your-queue"
dotnet test LiteBus.slnx --filter "Category=TransportAzure"
```

---

## What this does not cover

- **Unit tests** (`*UnitTests*` projects): handler logic, mappers, module build order, circuit breaker math. Run via the CI unit-test filter.
- **Benchmarks** (`benchmarks/`): performance, not correctness contracts.
- **Samples** (`samples/`): manual smoke, not automated integration proof.
- **Production Azure Service Bus** as the default CI path: CI uses the emulator; live namespace is opt-in.
- **Every broker on every scenario:** see the ingress/dispatch matrices above for intentional gaps (for example Azure duplicate MessageId ingress, Kafka requeue behavior).

---

## Next

- [Testing](Testing.md) — InMemory processor recipes, ack policy summary, quick CI filters  
- [Testing LiteBus](Testing-LiteBus.md) — handler unit tests, mediation pipeline, `WebApplicationFactory`  
- [Hosted services](Hosted-services.md) — `IStartupTask`, `IBackgroundService`, and manifest registration tested by PostgreSQL hosting integration tests  
- [Reliable Messaging](Reliable-Messaging.md) — outbox → broker → inbox patterns exercised in `PostgreSqlReliableMessagingEndToEndTests`
