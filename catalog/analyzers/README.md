# Analyzers capability catalog

LiteBus ships compile-time Roslyn analyzers in the `LiteBus.Analyzers` package. They catch handler registration mistakes, durable contract gaps, inbox misuse, and module wiring errors before the application runs. Analyzers have no runtime dependency on LiteBus libraries.

Reference the package from application and test projects that use LiteBus mediators or durable writers:

```xml
<PackageReference Include="LiteBus.Analyzers" PrivateAssets="all" />
```

## How this axis fits LiteBus

Analyzers protect capabilities documented in other catalog axes. They do not add runtime behavior. Each rule maps to one or more runtime invariants (single handler per message, inbox result semantics, contract registration, transactional EF wiring, processor/dispatcher coupling).

| Protected axis | Example rules |
| --- | --- |
| Mediator | LB1001, LB1008, LB1009, LB1003, LB1010, LB1011, LB1012, LB1005 |
| Runtime / contracts | LB1007, LB1017 |
| Durable core (inbox) | LB1004, LB1016 |
| Durable core (outbox) | LB1013 |
| Dispatch / processors | LB1014 |
| Storage (EF transactional) | LB1015, LB1013, LB1016 |

## Rule inventory

Sixteen rules ship as LB1001 through LB1017. LB1002 and LB1006 are intentionally unused (numbering gap only).

| ID | Diagnostic | Severity | Capability doc |
| --- | --- | --- | --- |
| LB1001 | Duplicate command handler | Error | [handler-duplicates.md](handler-duplicates.md) |
| LB1003 | Query handler impurity | Warning | [query-handler-purity.md](query-handler-purity.md) |
| LB1004 | Command with result scheduled to inbox | Error | [inbox-accept-rules.md](inbox-accept-rules.md) |
| LB1005 | Unsupported open generic handler | Error | [open-generic-handlers.md](open-generic-handlers.md) |
| LB1007 | Missing message contract registration | Warning | [contract-registration.md](contract-registration.md) |
| LB1008 | Missing command handler | Error | [handler-coverage.md](handler-coverage.md) |
| LB1009 | Missing query handler | Error | [handler-coverage.md](handler-coverage.md) |
| LB1010 | Duplicate query handler | Error | [handler-duplicates.md](handler-duplicates.md) |
| LB1011 | Orphan handler tag | Warning | [handler-tags.md](handler-tags.md) |
| LB1012 | Duplicate handler across assemblies | Warning | [cross-assembly-handlers.md](cross-assembly-handlers.md) |
| LB1013 | Transactional outbox without DbContext | Warning | [transactional-outbox-wiring.md](transactional-outbox-wiring.md) |
| LB1014 | Processor enabled without dispatcher | Error | [processor-dispatcher-coupling.md](processor-dispatcher-coupling.md) |
| LB1015 | Transactional storage without interceptor | Warning | [transactional-ef-interceptor.md](transactional-ef-interceptor.md) |
| LB1016 | Transactional inbox without DbContext | Warning | [transactional-inbox-wiring.md](transactional-inbox-wiring.md) |
| LB1017 | Explicit message contract registration recommended | Warning | [contract-registration.md](contract-registration.md) |

## Capability index

| Capability ID | Name | Diagnostic |
| --- | --- | --- |
| `analyzers.duplicate-command-handler` | Duplicate command handler detection | LB1001 |
| `analyzers.query-handler-purity` | Query handler side-effect guard | LB1003 |
| `analyzers.inbox-result-command-guard` | Inbox accept rejects result commands | LB1004 |
| `analyzers.open-generic-handler-shape` | Open generic handler arity check | LB1005 |
| `analyzers.missing-contract-on-handled-type` | Missing contract on handled durable type | LB1007 |
| `analyzers.missing-command-handler` | Missing command handler detection | LB1008 |
| `analyzers.missing-query-handler` | Missing query handler detection | LB1009 |
| `analyzers.duplicate-query-handler` | Duplicate query handler detection | LB1010 |
| `analyzers.orphan-handler-tag` | Orphan handler tag detection | LB1011 |
| `analyzers.cross-assembly-handler-name` | Cross-assembly handler name collision | LB1012 |
| `analyzers.transactional-outbox-dbcontext` | Transactional outbox requires DbContext | LB1013 |
| `analyzers.processor-dispatcher-coupling` | Processor requires dispatcher registration | LB1014 |
| `analyzers.transactional-ef-interceptor` | Transactional EF requires save interceptor | LB1015 |
| `analyzers.transactional-inbox-dbcontext` | Transactional inbox requires DbContext | LB1016 |
| `analyzers.explicit-contract-registration` | Explicit contract registration recommendation | LB1017 |

## Test coverage

All shipped rules have Roslyn analyzer tests in `tests/LiteBus.Analyzers.Tests` (61 test methods across 15 test classes). Each capability doc lists test methods under **Test coverage** with three subsections: **Covered** (one row per test method), **Untested**, and **Out-of-scope**. Every capability also documents **Public surface** (diagnostic ID, trigger patterns, message template) and **Observability** (build output only; no runtime telemetry).

| Test class | Rule | Tests |
| --- | --- | --- |
| `DuplicateCommandHandlerAnalyzerTests` | LB1001 | 3 |
| `DuplicateQueryHandlerAnalyzerTests` | LB1010 | 2 |
| `MissingCommandHandlerAnalyzerTests` | LB1008 | 6 |
| `MissingQueryHandlerAnalyzerTests` | LB1009 | 8 |
| `QueryHandlerImpurityAnalyzerTests` | LB1003 | 7 |
| `CommandWithResultScheduledToInboxAnalyzerTests` | LB1004 | 4 |
| `MissingMessageContractRegistrationAnalyzerTests` | LB1007 | 8 |
| `ExplicitMessageContractRegistrationAnalyzerTests` | LB1017 | 3 |
| `UnsupportedOpenGenericHandlerAnalyzerTests` | LB1005 | 3 |
| `OrphanHandlerTagAnalyzerTests` | LB1011 | 5 |
| `DuplicateHandlerAcrossAssembliesAnalyzerTests` | LB1012 | 3 |
| `ProcessorEnabledWithoutDispatcherAnalyzerTests` | LB1014 | 5 |
| `TransactionalStorageWithoutInterceptorAnalyzerTests` | LB1015 | 2 |
| `TransactionalInboxWithoutDbContextAnalyzerTests` | LB1016 | 1 |
| `TransactionalOutboxWithoutDbContextAnalyzerTests` | LB1013 | 1 |

Implementation: `src/LiteBus.Analyzers`. Release tracking: `src/LiteBus.Analyzers/AnalyzerReleaseTracking/AnalyzerReleases.Unshipped.md`.

## Deep docs

- [Analyzers.md](../../Analyzers.md) — rule inventory and suppression guidance
- [Troubleshooting.md](../../Troubleshooting.md) — common diagnostic messages
- [AGENTS.md](../../AGENTS.md) — analyzer inventory for maintainers
