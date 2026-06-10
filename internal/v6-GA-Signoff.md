# v6 GA sign-off

Integration sign-off for LiteBus v6.0.0 **Core GA** tag.

**Date:** 2026-06-10  
**Matrix:** [Test-Coverage-Matrix.md](Test-Coverage-Matrix.md)  
**Build target:** .NET 10 (`net10.0`)

## Tier verdict

| Tier | Verdict | Notes |
| --- | --- | --- |
| **Core GA** | **Pass** | Mediator, PostgreSQL/EF durable, AMQP, management, ops docs, test matrix P0/P1 Complete |
| **Platform GA** | **Pass with Beta labels** | Kafka GA; AWS SQS and Azure Service Bus Beta (emulator CI) |
| **Extension** | **Pass** | Saga documented; `ISagaHandler` removed |
| **Full product GA** | **Out of scope** | SQL Server saga, live Azure/AWS certification, Validation module |

## Build and test gates

| Gate | Result |
| --- | --- |
| `dotnet build LiteBus.slnx` | 0 errors |
| `dotnet test LiteBus.slnx` (excl. Azure when no emulator) | 0 failed, 0 `[Fact(Skip)]` |
| Test matrix P0/P1 | 100% Complete |
| Feature docs | Complete (see [v6 feature index](../v6-Feature-Index.md)) |
| Doc infrastructure | Complete; no wiki dumps in canonical docs |

Record exact test counts from the integration test run in CI; local full-suite totals vary with Docker availability.

## Known beta limitations (honest)

| Area | Limitation |
| --- | --- |
| AWS SQS / Azure Service Bus | Beta tier; LocalStack/emulator CI only, not live-account soak |
| Azure integration tests | 8 `SkippableFact` tests skip locally without emulator; CI `TransportAzure` job required for zero skip |
| MySQL EF concurrent lease | Optional P1 Pomelo test not added; PostgreSQL concurrent stress + SQL Server sequential disjoint lease |
| Saga | Inbox-correlated state only; not a workflow engine |

## Integration fixes applied

* SQS ingress requeue test: short visibility timeout and extended poll window for LocalStack timing
* SQL Server outbox contract: separate store instances without table reset between lease calls; sequential disjoint lease
* V6 sample: wired `EnableSaga` for composition smoke tests
* Test stability: longer InMemory ingress receive timeout and saga parallel worker lease duration

## Doc-code verification

* [v6 feature index](../v6-Feature-Index.md) links resolve to shipped pages
* Registration snippets align with `AddInboxModule` / `AddOutboxModule` nested builders
* Purge confirm body `{ "confirm": true }` matches `LiteBusManagementEndpointExtensions`
* Kafka seek-on-failure documented in [Kafka transport](../Kafka-Transport.md)

## Sign-off

Core GA criteria are satisfied. Tag **v6.0.0** for the Core GA path. Platform adapters labeled Beta in docs remain supported with documented constraints.
