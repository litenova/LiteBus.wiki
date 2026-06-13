# Handler tags

## analyzers.orphan-handler-tag

- **ID**: `analyzers.orphan-handler-tag`
- **Name**: Orphan handler tag detection
- **Diagnostic**: LB1011 (Warning)
- **Maturity**: GA
- **Summary**: Warns when a `[HandlerTag]` on a handler is never referenced by mediation tag filters in the same compilation.

### What it does

At compilation start, collects all tag strings referenced by:

- `CommandMediationSettings`, `QueryMediationSettings`, and event routing tag properties
- Mediator extension overloads `SendAsync`, `QueryAsync`, `PublishAsync`, `StreamAsync` with tag parameters
- String literals in tag collection initializers on mediation filter types

For each handler type with `[HandlerTag]` or `[HandlerTags]`, reports a warning when the tag string is not in the referenced set.

### Public surface

| Field | Value |
| --- | --- |
| Diagnostic ID | LB1011 |
| Title | Orphan handler tag |
| Severity | Warning |
| Category | LiteBus.Handlers |
| Timing | Compilation end |

**Triggers when** a handler type carries `[HandlerTag]` or `[HandlerTags]` and none of its tag strings appear in command, query, or event mediation filter tag collections or mediator extension tag overloads collected from the same compilation.

**Message:** `Handler '{0}' is tagged with '{1}', but no command, query, or event mediation filter references that tag in this compilation`

### Packages

- `LiteBus.Analyzers`

### Requires

- `mediator.handler-filtering`

### Invariants

- Handler tags should correspond to mediation filters that select those handlers at runtime.

### Out-of-scope

- Tags referenced only in another assembly not in the compilation are treated as orphan (cross-project tag usage may warn).
- Does not validate tag spelling across environments or configuration files outside C# source.
- Does not verify that tagged handlers are actually selected at runtime.

### Observability

Build output only. No runtime telemetry. LB1011 appears in the IDE warning list and `dotnet build` output under category `LiteBus.Handlers`.

### Test coverage

Source: `tests/LiteBus.Analyzers.Tests/OrphanHandlerTagAnalyzerTests.cs`

#### Covered

| Test method | Verifies |
| --- | --- |
| `OrphanHandlerTag_ShouldReportWhenTagIsNotReferenced` | `[HandlerTag]` with no mediation reference reports LB1011 |
| `OrphanHandlerTag_ShouldNotReportWhenTagIsReferenced` | Tag on `CommandRoutingSettings.Tags` suppresses LB1011 |
| `OrphanHandlerTag_ShouldNotReportWhenQueryFilterTagsAreReferenced` | Tag on `QueryRoutingSettings.Tags` suppresses LB1011 |
| `OrphanHandlerTag_ShouldNotReportWhenExtensionMethodTagIsReferenced` | Tag passed through `SendAsync(..., tag)` suppresses LB1011 |
| `OrphanHandlerTag_ShouldNotReportWhenEventRoutingTagsAreReferenced` | Tag on `EventRoutingSettings.Tags` suppresses LB1011 |

#### Untested

- `[HandlerTags("a", "b")]` where only one tag is referenced (partial orphan within one attribute).
- Tags referenced only in another solution or project not in the compilation graph.

### Deep docs

- [Analyzers.md](../../Analyzers.md)
- [Handler-Filtering.md](../../Handler-Filtering.md)
