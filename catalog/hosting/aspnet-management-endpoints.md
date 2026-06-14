# ASP.NET Core management endpoints

## Header

- **ID**: `hosting.aspnet-management-endpoints`
- **Name**: ASP.NET Core management endpoints
- **Maturity**: GA
- **Summary**: Maps operator endpoints for inbox/outbox management and manifest-based diagnostics.

## What it does

`AddLiteBusManagementEndpoints(...)` maps routes under `RoutePrefix` (default `litebus`) for:

- inbox and outbox message query/requeue/purge
- schema and retention status
- processor pause/resume/drain/state
- health probe execution via `/litebus/health`

Axis routes return `404` when inbox or outbox is not configured on the host. Endpoints require authorization by default.

## Public surface

### Registration

- `IServiceCollection AddLiteBusManagement(Action<LiteBusManagementOptions>? configure = null)`
- `IEndpointRouteBuilder AddLiteBusManagementEndpoints(LiteBusManagementOptions? options = null)`

### Configuration

- `LiteBusManagementOptions.RoutePrefix`
- `LiteBusManagementOptions.AllowAnonymousManagement`
- `LiteBusManagementOptions.AuthorizationPolicy`
- `LiteBusManagementOptions.FailHealthWhenNoProbes`
- `LiteBusManagementOptions.DefaultDrainTimeout`

### Invocation

- `GET /{prefix}/health`
- `GET|POST|DELETE /{prefix}/inbox/*`
- `GET|POST|DELETE /{prefix}/outbox/*`

## Packages

- `LiteBus.Extensions.AspNetCore`

## Requires

- `hosting.host-manifest`
- `hosting.diagnostic-probes`
- Inbox/outbox managers for axis-specific routes

## Invariants

- Authorization is required unless `AllowAnonymousManagement = true`.
- Named policy is used when `AuthorizationPolicy` is provided.
- Health route returns `503` on degraded/unhealthy aggregate probe status.
- Unknown axis routes return `404` fallback message.

## Non-goals

- Built-in identity provider.
- Route-level rate limiting, audit logging, or tenant-specific RBAC.

## Observability

- `/litebus/health` returns probe list with per-probe status and optional data.
- Management edge catches exceptions and maps to HTTP problem responses.

## Test coverage

### Covered use cases

#### `ManagementEndpointTests.Health_ReturnsDegraded_WhenNoProbesAndFailHealthWhenNoProbesIsTrue`

- **Use case**: default empty-probe health policy in management endpoint
- **Test kind**: Unit
- **Description**: host with management endpoint and zero probes, fail-on-empty true
- **Behavior**: calls `/litebus/health`
- **Expected outcome**: HTTP 503
- **Remarks**: `tests/LiteBus.Extensions.UnitTests/AspNetCore/ManagementEndpointTests.cs`

#### `ManagementEndpointAuthorizationIntegrationTests.DestructiveEndpoints_ReturnUnauthorized_WhenAnonymousAndDefaultOptions`

- **Use case**: authorization required by default for destructive endpoints
- **Test kind**: Integration
- **Description**: invokes POST/DELETE management routes without auth
- **Behavior**: sends HTTP requests to destructive inbox routes
- **Expected outcome**: HTTP 401 unauthorized
- **Remarks**: `tests/LiteBus.Extensions.IntegrationTests/AspNetCore/ManagementEndpointAuthorizationIntegrationTests.cs`

#### `ManagementEndpointAuthorizationIntegrationTests.DestructiveEndpoints_AllowAnonymous_WhenAllowAnonymousManagementIsTrue`

- **Use case**: explicit anonymous opt-in
- **Test kind**: Integration
- **Description**: sets `AllowAnonymousManagement = true`
- **Behavior**: calls requeue endpoint anonymously
- **Expected outcome**: HTTP 200
- **Remarks**: `tests/LiteBus.Extensions.IntegrationTests/AspNetCore/ManagementEndpointAuthorizationIntegrationTests.cs`

#### `ManagementEndpointPostgreSqlIntegrationTests.QueryInboxMessages_ReturnsPersistedRows`

- **Use case**: inbox query route returns persisted data
- **Test kind**: Integration
- **Description**: accepts command to PostgreSQL inbox and queries route
- **Behavior**: calls `GET /litebus/inbox/messages`
- **Expected outcome**: response includes expected message id, contract, and pending status
- **Remarks**: `tests/LiteBus.Extensions.IntegrationTests/AspNetCore/ManagementEndpointPostgreSqlIntegrationTests.cs`

### Untested use cases

| Gap | Priority | Notes |
| --- | --- | --- |
| Custom route prefix path collision with app endpoints | Medium | Option exists, but dedicated conflict tests are not present. |

### Out-of-scope use cases

- Multi-cluster operator control and federation.

## Deep docs

- [Hosted services](../../Hosted-services.md)
- [Diagnostics and health](../../Diagnostics-and-Health.md)
# ASP.NET Core management endpoints

## Header

- **ID**: `hosting.aspnet-management-endpoints`
- **Name**: ASP.NET Core management endpoints
- **Maturity**: GA
- **Summary**: Operator HTTP APIs for inbox/outbox inspection, processor control, retention, and manifest health under a configurable route prefix.

## What it does

`AddLiteBusManagement` registers `LiteBusManagementOptions`. `AddLiteBusManagementEndpoints` maps routes under `{RoutePrefix}/inbox`, `{RoutePrefix}/outbox`, and `{RoutePrefix}/health` (default prefix `litebus`).

When `IInboxManager` or `IOutboxManager` is not registered, the corresponding route group returns 404 for all paths. Management routes require authentication by default; `AllowAnonymousManagement` is for local development only.

Capabilities exposed per axis (when manager registered):

- Message query, get by id, requeue, dead-letter replay, purge (with confirmation)
- Status counts, schema info, retention status and purge
- Processor state, pause, resume, drain

Health route runs manifest probes and returns 200 or 503 JSON with probe details.

## Public surface

| Type | Member | Role |
| --- | --- | --- |
| `LiteBusManagementServiceCollectionExtensions` | `AddLiteBusManagement(Action<LiteBusManagementOptions>?)` | Registers options singleton |
| `LiteBusManagementEndpointExtensions` | `AddLiteBusManagementEndpoints(options?)` | Maps route groups |
| `LiteBusManagementOptions` | `RoutePrefix`, `AllowAnonymousManagement`, `AuthorizationPolicy`, `FailHealthWhenNoProbes`, `DefaultDrainTimeout` | HTTP binding options |
| `InboxMessageQueryBinding`, `OutboxMessageQueryBinding` | | Query parameter binding for message list |
| `InboxMessagePurgeBinding`, `OutboxMessagePurgeBinding` | `Confirm` | Destructive operation guard |

Representative routes (default prefix `litebus`):

| Route | Method | Role |
| --- | --- | --- |
| `/litebus/inbox/messages` | GET | Query inbox rows |
| `/litebus/inbox/messages/{id}` | GET | Get by id |
| `/litebus/inbox/messages/requeue` | POST | Requeue selected ids |
| `/litebus/inbox/messages/requeue-dead-letters` | POST | Replay dead letters |
| `/litebus/inbox/messages` | DELETE | Purge (requires `Confirm`) |
| `/litebus/inbox/status-counts` | GET | Status histogram |
| `/litebus/inbox/schema` | GET | Schema metadata |
| `/litebus/inbox/retention/status` | GET | Retention run status |
| `/litebus/inbox/retention/purge` | POST | Run retention purge |
| `/litebus/inbox/processor/state` | GET | Processor gate state |
| `/litebus/inbox/processor/pause` | POST | Pause processor |
| `/litebus/inbox/processor/resume` | POST | Resume processor |
| `/litebus/inbox/processor/drain` | POST | Drain with timeout |
| `/litebus/outbox/*` | (mirror) | Outbox axis equivalents |
| `/litebus/health` | GET | Manifest diagnostic probes |

Namespace: `LiteBus.Extensions.AspNetCore`.

## Packages

- `LiteBus.Extensions.AspNetCore`

## Requires

- `hosting.add-lite-bus-microsoft-di`
- `durable-core.*` manager registrations for inbox/outbox routes (durable axis)
- `hosting.diagnostic-probes` for `/health`
- ASP.NET Core authentication/authorization for production (`AuthorizationPolicy`)

## Invariants

- Authentication is denied by default; anonymous access requires explicit opt-in.
- Purge operations require confirmation guards via request body (`Confirm`).
- Management exceptions map to HTTP 400; unexpected failures map to HTTP 500 at the ASP.NET boundary.
- Processor control endpoints return 404 when processor not enabled on the host.

## Non-goals

- Does not ship authentication providers, JWT configuration, rate limits, or audit logging.
- Does not replace metrics backends for time-series alerting.
- Does not expose raw transport consumer controls outside inbox/outbox processor and manager surfaces.

## Observability

### Health route (`GET /litebus/health`)

Uses `DiagnosticCheckRunner` with `LiteBusManagementOptions.FailHealthWhenNoProbes`. Returns HTTP 200 when aggregate is healthy or degraded; HTTP 503 when unhealthy. JSON includes per-probe `status`, `description`, and `data` (same semantics as `LiteBusHealthCheck`).

### Operator metrics complement

Management HTTP does not emit OpenTelemetry instruments. Pair with:

| Meter | Use |
| --- | --- |
| `LiteBus.Inbox` | `litebus.inbox.queue.depth`, `litebus.inbox.processor.state` |
| `LiteBus.Outbox` | `litebus.outbox.queue.depth`, `litebus.outbox.processor.state` |

Processor pause/drain state is reflected in `processor.state` gauge when OTL is registered.

## Test coverage

### Covered

| Test method | Project |
| --- | --- |
| `Health_ReturnsDegraded_WhenNoProbesAndFailHealthWhenNoProbesIsTrue` | `LiteBus.Extensions.AspNetCore.UnitTests` |
| `Health_ReturnsHealthy_WhenNoProbesAndFailHealthWhenNoProbesIsFalse` | `LiteBus.Extensions.AspNetCore.UnitTests` |
| `Health_IncludesProbeData_WhenProbeFails` | `LiteBus.Extensions.AspNetCore.UnitTests` |
| `Requeue_SelectiveIds_ReturnsOk` | `LiteBus.Extensions.AspNetCore.UnitTests` |
| `Purge_WithoutConfirmBody_ReturnsBadRequest` | `LiteBus.Extensions.AspNetCore.UnitTests` |
| `Purge_WithConfirmBody_ReturnsOk` | `LiteBus.Extensions.AspNetCore.UnitTests` |
| `DestructiveEndpoints_ReturnUnauthorized_WhenAnonymousAndDefaultOptions` | `LiteBus.Extensions.AspNetCore.IntegrationTests` |
| `DestructiveEndpoints_ReturnUnauthorized_WhenAnonymousAndNamedPolicy` | `LiteBus.Extensions.AspNetCore.IntegrationTests` |
| `DestructiveEndpoints_ReturnForbidden_WhenAuthenticatedWithoutPolicyRole` | `LiteBus.Extensions.AspNetCore.IntegrationTests` |
| `DestructiveEndpoints_AllowAnonymous_WhenAllowAnonymousManagementIsTrue` | `LiteBus.Extensions.AspNetCore.IntegrationTests` |
| `QueryInboxMessages_ReturnsPersistedRows` | `LiteBus.Extensions.AspNetCore.IntegrationTests` |
| `Purge_WithConfirm_DeletesRowsInStore` | `LiteBus.Extensions.AspNetCore.IntegrationTests` |
| `Health_IncludesRegisteredDiagnosticProbe` | `LiteBus.Extensions.AspNetCore.IntegrationTests` |

### Untested

- Processor pause, resume, and drain HTTP endpoints (authorization tested for destructive routes only).
- Outbox-only host returns 404 for entire inbox route group.
- Schema info, retention status, status counts, and dead-letter requeue routes.
- `POST /litebus/outbox/*` management routes.

### Out-of-scope

- Built-in authentication providers, JWT configuration, or audit logging.
- Rate limiting and abuse protection on `/litebus/*`.
- Raw transport consumer controls outside inbox/outbox manager surfaces.
- Metrics backends for time-series alerting (OpenTelemetry capabilities).

## Deep docs

- [Hosted services (management endpoints)](../../Hosted-services.md)
