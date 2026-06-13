# Runtime and messaging platform catalog

This axis documents the container-neutral foundation LiteBus builds on: module composition, dependency registration, the message registry, contract mapping for persisted payloads, and the core mediation engine. Semantic mediators (commands, queries, events) sit on top of these capabilities and are cataloged separately under [mediator](../mediator/README.md).

**Maturity legend**

| Tier | Meaning |
| --- | --- |
| GA | Production-ready; stable public contract |
| Beta | Shipped; exercise in non-critical paths first |
| Extension | Optional package on top of runtime capabilities |
| Planned | Documented on [Roadmap](../../Roadmap.md); not shipped |

## Document template

Each capability file uses three primary sections:

| Section | Content |
| --- | --- |
| **Public surface** | Consumer contracts, invocation APIs, registration, configuration, and extension points (replaces legacy Entry APIs tables) |
| **Observability** | Per-instrument detail when present, or explicit none with alternatives |
| **Test coverage** | One block per test method (`Use case`, `Test kind`, `Description`, `Behavior`, `Expected outcome`, `Remarks`), plus **Untested** and **Out-of-scope** tables |

## Layer placement

| Layer | Packages | Role |
| --- | --- | --- |
| 0 | `LiteBus.Runtime.Abstractions` | `IModule`, `IModuleRegistry`, `IDependencyRegistry`, manifest registration hooks |
| 1 | `LiteBus.Messaging.Abstractions` | Handler contracts, mediation requests, contract registry interfaces, trace value objects |
| 2 | `LiteBus.Runtime`, `LiteBus.Messaging` | Default registry, mediator, serializer, contract registry implementations |

Hosting adapters (`AddLiteBus`, generic host orchestrator, health checks) belong to the [hosting](../hosting/README.md) axis. They consume the module graph produced here.

## How the pieces connect

```text
AddLiteBus callback (hosting)
  -> ILiteBusBuilder.Modules.Register(IModule...)
  -> IModuleRegistry.BuildOrder()  [topological sort, freeze]
  -> each IModule.Build(IModuleConfiguration)
       -> IDependencyRegistry.Register(DependencyDescriptor)
       -> GetOrCreateContext<IMessageRegistry>()
       -> RegisterStartupTask / RegisterBackgroundService / RegisterDiagnosticCheck
  -> DI adapter translates descriptors into Microsoft DI or Autofac
```

`MessageModule` is the foundational messaging module. Command, query, event, inbox, and outbox modules depend on it through `IRequires<MessageModule>` or implicit registration helpers.

## Capability index

| ID | Name | Maturity | Summary |
| --- | --- | --- | --- |
| [runtime.modules](modules.md) | Module contract (`IModule`) | GA | Compose-time registration hook for every LiteBus feature |
| [runtime.module-registry](module-registry.md) | Module registry and build order | GA | Collect modules, expand composites, topological sort, freeze |
| [runtime.module-configuration](module-configuration.md) | Module configuration and shared context | GA | Dependency registry, context bag, manifest registration hooks |
| [runtime.module-dependencies](module-dependencies.md) | Module dependency ordering (`IRequires`) | GA | Marker interfaces declare module prerequisites |
| [runtime.composite-modules](composite-modules.md) | Composite parent/child modules | GA | Parent modules declare child modules at registration time |
| [runtime.dependency-registry](dependency-registry.md) | Container-neutral dependency registry | GA | Collect and validate `DependencyDescriptor` entries |
| [runtime.litebus-builder](litebus-builder.md) | Composition builder surface | GA | `ILiteBusBuilder` for modules and deferred contracts |
| [runtime.message-module](message-module.md) | Foundational messaging module | GA | Bootstraps registry, contracts, serializer, mediator |
| [runtime.message-registry](message-registry.md) | Message and handler type registry | GA | Compose-time message and handler type registration |
| [runtime.handler-descriptors](handler-descriptors.md) | Handler descriptor model | GA | Metadata for pipeline stage, priority, and tags |
| [runtime.contract-registry](contract-registry.md) | Message contract registry | GA | Stable contract name and version for persisted payloads |
| [runtime.message-mediator](message-mediator.md) | Core message mediator | GA | Shared execution engine behind semantic mediators |
| [runtime.mediation-strategies](mediation-strategies.md) | Pluggable mediation strategies | GA | Single-handler and stream execution strategies |
| [runtime.message-resolution](message-resolution.md) | Message resolve strategies | GA | Polymorphic and assignable-type descriptor lookup |
| [runtime.message-serialization](message-serialization.md) | Message serialization | GA | JSON serialization for envelope payloads |
| [runtime.payload-protection](payload-protection.md) | Payload encryption at rest | GA | Optional encrypt/decrypt wrapper for stored bodies |
| [runtime.trace-metadata](trace-metadata.md) | Trace metadata and propagation | GA | Correlation, causation, and W3C trace context helpers |
| [runtime.dispatch-scopes](dispatch-scopes.md) | Per-mediation DI scopes | GA | Isolated scoped services per mediation call |

**Capability count:** 18

## Test projects

Primary unit coverage for this axis (referenced in capability Test coverage sections):

| Project | Scope |
| --- | --- |
| `tests/LiteBus.Runtime.UnitTests` | Module graph, dependency registry, builder, manifest collection, DI adapter translation |
| `tests/LiteBus.MessageModule.UnitTests` | Message registry, mediator, resolve strategies, contracts, pipeline correctness |
| `tests/LiteBus.Messaging.Abstractions.UnitTests` | Durable messaging value objects (`MessageTrace`, `MessageContractReference`, identity, visibility) |

Cross-axis tests (inbox envelope factories, payload encryption integration, processor trace context) are cited under **Out-of-scope** where they exercise runtime types but live in other test projects.

## Coverage gaps

Known limitations for this axis. Some items appear on [Roadmap](../../Roadmap.md); others are intentional boundaries.

| Gap | Notes |
| --- | --- |
| No process-wide message registry | v6 requires compose-time registration per host; runtime handler discovery is not supported for production patterns. |
| No hot reload of modules or handlers | After `BuildOrder()`, the module graph is frozen; adding handlers requires restart and recompose. |
| Open generic contracts rejected | Each closed generic message shape needs an explicit contract registration. |
| No built-in payload compression | Only optional encryption via `IPayloadEncryptor`; compression is deferred. |
| Encryption key rotation not built-in | Applications own re-encryption and multi-key decrypt strategies. |
| Trace helpers do not export telemetry | W3C propagation and item keys exist; OpenTelemetry registration belongs to hosting and `*.Extensions.OpenTelemetry` packages. |
| No automatic handler assembly scan by default | Assemblies must opt in through `RegisterFromAssembly` on module builders. |
| No version-aware handler resolution in default strategy | Contract versioning covers storage identity, not automatic handler selection by version. |
| No isolated `IMessageSerializer` unit tests in runtime projects | Serialization round-trip covered in durable-core tests only. |
| Manifest execution not in this axis | `IModuleConfiguration` collects startup tasks, background services, and diagnostic descriptors; the generic host orchestrator runs them under [hosting](../hosting/README.md). |
| `AddLiteBus` and DI adapters not documented here | Microsoft DI and Autofac translation lives in the hosting axis even though modules register through this layer. |
| Semantic mediation settings | Command/query/event `*Settings` types and mediators are cataloged under [mediator](../mediator/README.md), not here. |
| Multi-bus named instances | One LiteBus graph per `AddLiteBus` call; named bus instances are roadmap/deferred. |

## Deep docs

- [Architecture](../../Architecture.md) (startup model, contracts, registry lifecycle)
- [Extensibility](../../Extensibility.md) (custom modules and strategies)
- [Dependency graph](../../Dependency-Graph.md) (package layers and edges)
