# Operations and management

**Production tier: GA**

`LiteBus.Extensions.AspNetCore` exposes HTTP management endpoints for inbox/outbox processors, retention, and diagnostics. Map routes with `AddLiteBusManagementEndpoints()` after registering `AddLiteBusManagement()`.

When an axis is not registered on the host (for example inbox-only configuration), requests under that axis prefix return **404 Not Found** with an axis-not-configured message instead of **500 Internal Server Error**.

## Packages to install

| Package | Role |
| --- | --- |
| `LiteBus.Extensions.AspNetCore` | Management routes, health bridge |
| Inbox/outbox + storage as required | Processor control targets |

## Registration

```csharp
builder.Services.AddLiteBusManagement(options =>
{
    options.AuthorizationPolicy = "LiteBusOperator";
    options.FailHealthWhenNoProbes = true;
});

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.AddLiteBusManagementEndpoints();
app.Run();
```

Register authentication before mapping routes. When `AllowAnonymousManagement` is `false` (default), unauthenticated callers receive **401** unless you assign `AuthorizationPolicy`.

## Options reference

| Property | Default | Notes |
| --- | --- | --- |
| `AllowAnonymousManagement` | `false` | Set `true` only for local demos |
| `AuthorizationPolicy` | `null` | When set, applied to all management routes |
| `FailHealthWhenNoProbes` | `true` | Health fails when no `IDiagnosticCheck` registered |
| `RoutePrefix` | `litebus` | Route group prefix |

## Endpoints (summary)

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/inbox/messages` | Query inbox rows |
| DELETE | `/inbox/messages` | Purge with filter; requires confirm body when unrestricted |
| POST | `/inbox/processor/drain` | Stop leasing; finish in-flight |
| POST | `/inbox/processor/pause` / `resume` | Processor control |
| POST | `/inbox/retention/purge` | Run retention cleanup |
| GET/DELETE/POST | `/outbox/...` | Outbox equivalents |

### Purge confirmation (v6)

Unrestricted purge (no narrowing query parameters) requires JSON body:

```json
{ "confirm": true }
```

Requests without `confirm: true` return **400**. Narrow filters (status, age, tenant) may purge without the body when the filter is explicit.

## Guarantees and non-guarantees

| Guaranteed | Not guaranteed |
| --- | --- |
| Drain stops new leases; in-flight work completes per processor options | Instant process exit without hosted-service stop |
| Auth enforced when configured | RBAC beyond ASP.NET authentication you configure |

## Operations

| Task | Endpoint / doc |
| --- | --- |
| Stuck `Processing` rows | [Production runbook](Production-Runbook.md) |
| Pre-deploy drain | `POST .../processor/drain`, then stop host |
| Audit purge | Logged at Information; use confirm body in automation |

## Tests

| Scenario | Location |
| --- | --- |
| Purge without confirm → 400 | `LiteBus.Extensions.AspNetCore.UnitTests` |
| Outbox routes when outbox not registered → 404 | `LiteBus.Extensions.AspNetCore.UnitTests` |
| Anonymous → 401 | `LiteBus.Extensions.AspNetCore.IntegrationTests` |
| Manifest probe registration | `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` |

## Related docs

* [Diagnostics and health](Diagnostics-and-Health.md)
* [Hosted services](Hosted-services.md)
* [Production runbook](Production-Runbook.md)
