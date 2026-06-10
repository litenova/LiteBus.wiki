# Azure Service Bus transport

**Production tier: Beta**

`LiteBus.Transport.Azure` integrates Azure Service Bus queues and topics. CI runs against the official emulator when Docker is available. Production certification in live Azure subscriptions is documented but not a Core GA gate.

## Packages to install

| Package | Role |
| --- | --- |
| `LiteBus.Transport.Azure` | Connection options, publish/consume |
| `LiteBus.Inbox.Dispatch.Azure` | Inbox dispatch to Service Bus |
| `LiteBus.Outbox.Dispatch.Azure` | Outbox publish to Service Bus |
| `LiteBus.Inbox.Ingress.Azure` | Broker intake into inbox |

## Registration

```csharp
var connection = new AzureServiceBusTransportOptions
{
    ConnectionString = Environment.GetEnvironmentVariable("AZURE_SERVICEBUS_CONNECTION_STRING")
        ?? "Endpoint=sb://localhost;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=..."
};

builder.Modules.AddInboxModule(inbox =>
{
    inbox.Contracts.Register<ShipOrderCommand>("orders.commands.ship", 1);
    inbox.UsePostgreSqlStorage(connectionString);
    inbox.UseAzureServiceBusDispatch(_ => { }, connection);
    inbox.UseAzureServiceBusIngress(ingress =>
    {
        ingress.UseOptions(new AzureServiceBusInboxIngressOptions
        {
            Destination = "orders-commands",
            Connection = connection,
            RequeueOnFailure = true
        });
    });
    inbox.EnableInboxProcessor();
});
```

## Environment variables

| Variable | Purpose |
| --- | --- |
| `AZURE_SERVICEBUS_CONNECTION_STRING` | Live or emulator connection string |
| `LITEBUS_TEST_AZURE_SERVICEBUS` | When unset, Azure integration tests skip via `SkippableFact` |

CI `TransportAzure` job starts the Service Bus emulator container. Local runs require Docker and the same env wiring as [Integration tests](Integration-Tests.md).

## Options reference

| Type | Notes |
| --- | --- |
| `AzureServiceBusTransportOptions` | Connection string or namespace + credential (adapter-specific) |
| `AzureServiceBusInboxIngressOptions` | `Destination` queue or topic path, `PrefetchCount`, `RequeueOnFailure` |

Session semantics follow Azure SDK defaults; LiteBus does not add a saga session layer on Service Bus.

## Guarantees and non-guarantees

| Guaranteed | Not guaranteed |
| --- | --- |
| At-least-once with manual completion | Exactly-once without idempotent handlers |
| Emulator parity for CI scenarios | Live subscription quota, geo-disaster behavior |

## Operations

| Symptom | Action |
| --- | --- |
| Integration tests skipped | Enable Docker; set connection string for live overlay |
| Dead-letter growth | Inspect ingress poison handling; align `RequeueOnFailure` with ops policy |
| Session lock lost | Reduce handler time; tune prefetch |

## Tests

| Scenario | Location |
| --- | --- |
| Emulator E2E (when Docker present) | `LiteBus.DurableTransport.IntegrationTests.Azure.*` |
| Optional live overlay | Same tests with env-gated connection string |

## Related docs

* [Integration tests](Integration-Tests.md)
* [Production runbook](Production-Runbook.md)
