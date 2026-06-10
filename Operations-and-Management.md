# Operations and management

**Production tier: GA**

`LiteBus.Extensions.AspNetCore` exposes HTTP management endpoints for inbox/outbox processors, retention, and diagnostics. Endpoints are **off by default** until you call `MapLiteBusManagement`.

## Packages to install

| Package | Role |
| --- | --- |
| `LiteBus.Extensions.AspNetCore` | Management routes, health bridge |
| Inbox/outbox + storage as required | Processor control targets |

## Registration

```csharp
builder.Services.AddLiteBusManagement(options =>
{
    options.RequireAuthentication = true;
    options.FailHealthWhenNoProbes = true;
});

var app = builder.Build();
app.MapLiteBusManagement(); // optional path prefix via overload
app.Run();
```

Register authentication before mapping routes. Anonymous callers receive **401** when `RequireAuthentication` is true (default in production templates).

## Options reference

| Property | Default | Notes |
| --- | --- | --- |
| `RequireAuthentication` | `false` in samples, `true` recommended in production | Gates all management routes |
| `FailHealthWhenNoProbes` | `true` | Health fails when no `IDiagnosticCheck` registered |
| `PathPrefix` | `/litebus` | Route group prefix |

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
| Purge without confirm → 400 | `LiteBus.Extensions.AspNetCore.IntegrationTests` |
| Anonymous → 401 | Same |
| Manifest probe registration | `LiteBus.Extensions.Diagnostics.HealthChecks.IntegrationTests` |

## Related docs

* [Diagnostics and health](Diagnostics-and-Health.md)
* [Hosted services](Hosted-services.md)
* [Production runbook](Production-Runbook.md)
