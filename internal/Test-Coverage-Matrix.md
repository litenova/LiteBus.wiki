# Test coverage matrix

Living matrix for v6 and pre-v6 regression coverage. GA sign-off requires **100% Complete** for P0/P1 rows.

**Sign-off date:** 2026-06-10  
**Policy:** Zero `[Fact(Skip)]` in default CI; Azure uses `SkippableFact` when emulator absent.

## Legend

| Status | Meaning |
| --- | --- |
| Complete | Outcome tests exist and pass in CI or Docker-gated jobs |
| Partial | Smoke or wiring only; not GA-grade |
| Missing | No test; blocks GA |

## P0 flows

| ID | Domain | Flow / edge case | Unit | Integration | Contract | Component | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-01 | Processor | Host stop mid-handler without drain → Processing row | — | — | — | InboxProcessorComponentHost | Complete |
| T-03 | Ingress | Ack fails after accept | Inbox.Ingress.UnitTests | — | — | — | Complete |
| T-04 | EF storage | Inbox SaveChanges rollback | — | Inbox EF Integration | — | — | Complete |
| T-05 | EF storage | Concurrent PersistAsync same envelope | — | Outbox EF Integration | OutboxStoreContractTests | — | Complete |
| T-07 | Kafka | Seek on ingress transient failure | Transport.UnitTests | Durable.IntegrationTests (Ingress/Kafka) | — | — | Complete |
| T-08 | Processor | Lease lost mid-handler → no duplicate terminal persist | Inbox.UnitTests | PG Integration | — | — | Complete |
| T-09 | Storage | Duplicate handler under lease reclaim | — | PG lease stress | Inbox/Outbox contract | — | Complete |

## P1 flows

| ID | Domain | Flow / edge case | Unit | Integration | Contract | Component | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T-02 | Processor | Drain then stop → terminal state | — | — | — | Processor component hosts | Complete |
| T-06 | PostgreSQL | NOTIFY listener reconnect | — | PG WorkSignal tests | — | — | Complete |
| T-10 | PostgreSQL | Batch idempotency 50% collision | — | PG Integration | OutboxStoreContractTests | — | Complete |
| T-11 | Processor | HonorShutdownTokenOnPersist true/false | Inbox/Outbox UnitTests | — | — | — | Complete |
| T-12 | Processor | Pause / resume / drain control | Inbox/Outbox UnitTests | — | — | Component hosts | Complete |
| T-13 | Management | Purge without confirm → 400 | — | AspNetCore Integration | — | — | Complete |
| T-14 | Management | Anonymous → 401 | — | AspNetCore Integration | — | — | Complete |
| T-16 | Analyzers | LB1001–LB1013 triggers | Analyzers.Tests | — | — | — | Complete |
| T-17 | Composition | Duplicate module service → exception | Runtime.UnitTests | — | — | — | Complete |
| T-19 | Enterprise | Payload encryption round-trip | Enterprise.UnitTests | — | — | — | Complete |
| T-20 | Enterprise | Tenant lease filter scoping | Enterprise.UnitTests | — | — | — | Complete |
| T-21 | Durable messaging | PG outbox `ITransactionalOutbox` commit/rollback with domain | Storage.IntegrationTests | Storage.UnitTests | Inbox/Outbox.UnitTests | — | Complete |
| T-22 | Durable messaging | PG inbox `ITransactionalInbox` commit/rollback with domain | Storage.IntegrationTests | Storage.UnitTests | Inbox.UnitTests | — | Complete |
| T-23 | Durable messaging | Ambient `IPostgreSqlTransactionProvider` participation | Storage.IntegrationTests | Storage.UnitTests | — | — | Complete |
| T-24 | Durable messaging | `RequireActiveTransaction` when provider missing | Storage.UnitTests | — | — | — | Complete |

## P2 flows

| ID | Domain | Flow / edge case | Status | Notes |
| --- | --- | --- | --- | --- |
| T-15 | Health | FailHealthWhenNoProbes true/false | Complete | AspNetCore Integration |
| T-18 | Saga | Sample/composition smoke | Complete | Runtime.UnitTests + Storage.IntegrationTests (PG orchestration) |

## Pre-v6 mediator regression

| Concept | Test home | Status |
| --- | --- | --- |
| Command pipeline pre/post/error | CommandModuleTests | Complete |
| Query pipeline + streaming | QueryModuleTests | Complete |
| Event priority + parallel isolation | EventModuleTests | Complete |
| Handler tags / predicates | Command + Query module tests | Complete |
| Polymorphic dispatch | MessageModuleTests | Complete |
| Open generic handlers | Message/Command module tests | Complete |
| Message registry reader/writer | MessageModuleTests | Complete |
| Contract registration + analyzers | Analyzers.Tests | Complete |
| Autofac composition | Extensions.Autofac.UnitTests | Complete |

## v6 durable messaging

| Subsystem | Contract | Integration | Component | Status |
| --- | --- | --- | --- | --- |
| Broker transport matrix | — | Durable.IntegrationTests | — | Complete |
| v6 composition smoke | — | — | Runtime.UnitTests | Complete |
| Inbox InMemory/PG/EF | Yes | Yes | Partial | Complete |
| Outbox InMemory/PG/EF | Yes | Yes | Partial | Complete |
| InProcess dispatch | Unit | E2E | — | Complete |
| AMQP dispatch + ingress | Integration | E2E | — | Complete |
| Kafka transport | Docker CI | E2E | — | Complete |
| AWS SQS transport | LocalStack CI | Partial | — | Complete |
| Azure Service Bus | SkippableFact emulator | Partial | — | Partial (Beta tier) |
| Processors pipelined | Unit | E2E | Component hosts | Complete |
| NOTIFY wake | Integration | — | — | Complete |
| OpenTelemetry meters | Integration | — | — | Complete |

## Feature doc traceability (minimum proof)

| Feature area | Doc page | Matrix proof | Status |
| --- | --- | --- | --- |
| Commands / Queries / Events | Command/Query/Event modules | Module unit tests | Complete |
| Streaming queries | Query-Module.md | QueryModuleTests stream tests | Complete |
| Kafka / AWS / Azure | Broker transport docs | Durable.IntegrationTests broker folders | Complete (Azure emulator-gated) |
| Management API | Operations-and-Management.md | AspNetCore integration | Complete |
| Saga Extension | Saga.md | Storage.IntegrationTests (PG orchestration) + Runtime.UnitTests | Complete |
| Security / tenant | Security-and-Tenancy.md | Enterprise.UnitTests | Complete |
| Production runbook | Production-Runbook.md | Linked test rows above | Complete |

## Skips and opt-in tests

| Kind | Count (local default) | CI expectation |
| --- | --- | --- |
| `[Fact(Skip)]` | 0 | 0 |
| Azure `SkippableFact` | 8 when emulator absent | 0 skip when TransportAzure job runs |

## Optional P1 (deferred)

| Item | Status | Notes |
| --- | --- | --- |
| MySQL Pomelo concurrent lease contract | Missing | Optional; PostgreSQL concurrent stress + SQL Server sequential disjoint lease |
| SQL Server EF concurrent READPAST | Partial | Sequential disjoint lease; PG covers true concurrency |
