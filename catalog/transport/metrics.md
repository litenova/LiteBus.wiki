# transport.metrics



- **ID**: `transport.metrics`

- **Name**: Circuit breaker metrics

- **Maturity**: GA

- **Summary**: Observable OpenTelemetry gauges for transport circuit breaker open state and failure count, tagged by broker adapter.



## What it does



`TransportMetricsRegistration.RegisterIfNeeded` registers `TransportObservableMetrics` once per module configuration, optionally recording `TransportBrokerIdentity` for tag values. `TransportObservableMetricsInitializer` runs as an `IStartupTask` and creates observable instruments when the host starts. Gauges read live breaker state from the registered `ITransportCircuitBreaker` at observation time.



Applications call `AddLiteBusTransportMetrics()` on the OpenTelemetry `MeterProviderBuilder` to subscribe to the shared meter. `AddLiteBusAmqpMetrics()` in the AMQP OpenTelemetry package registers the same meter for backward compatibility after v6 meter consolidation.



## Public surface



| API | Role |

| --- | --- |

| `TransportMetricsRegistration.RegisterIfNeeded(IModuleConfiguration, string? broker)` | One-time metrics and broker identity registration |

| `TransportObservableMetrics` | Creates observable gauges on `LiteBus.Transport` meter |

| `TransportObservableMetricsInitializer` | Host startup hook that instantiates metrics |

| `TransportBrokerIdentity` | Holds stable broker tag value for gauge dimensions |

| `TransportMetricsRegisteredMarker` | Context marker preventing duplicate registration |

| `LiteBusTransportTelemetry.MeterName` | `LiteBus.Transport` |

| `LiteBusTransportTelemetry.CircuitBreakerOpenInstrumentName` | `litebus.transport.circuit_breaker.open` |

| `LiteBusTransportTelemetry.CircuitBreakerFailureCountInstrumentName` | `litebus.transport.circuit_breaker.failure_count` |

| `LiteBusTransportTelemetry.BrokerTagName` | `litebus.transport.broker` |

| `AddLiteBusTransportMetrics()` | `LiteBus.Transport.Extensions.OpenTelemetry` |

| `AddLiteBusAmqpMetrics()` | `LiteBus.Transport.Amqp.Extensions.OpenTelemetry` (alias) |

## Packages



- `LiteBus.Transport`

- `LiteBus.Transport.Extensions.OpenTelemetry`

- `LiteBus.Transport.Amqp.Extensions.OpenTelemetry` (alias)



## Requires



- `transport.circuit-breaker`

- `hosting.opentelemetry-transport` (application wiring)



## Invariants



- Broker tag values: `amqp`, `kafka`, `sqs`, `azure_service_bus`, `inmemory`.

- Metrics register at most once per module configuration via `TransportMetricsRegisteredMarker` context.

- Public instrument names on `LiteBusTransportTelemetry` are consumer contract; renames are breaking changes.



## Non-goals



- Per-message publish/consume counters at transport layer (processor telemetry covers durable paths).

- Legacy `litebus.amqp.circuit_breaker.*` instruments (removed in v6).

- Broker-specific meters (`LiteBus.Transport.Kafka`, `LiteBus.Transport.AwsSqs`, and similar) unless you add custom instrumentation.



## Observability



### Meter and registration



| Item | Value |

| --- | --- |

| Meter | `LiteBus.Transport` |

| Registration API | `MeterProviderBuilder.AddLiteBusTransportMetrics()` |

| AMQP alias | `AddLiteBusAmqpMetrics()` (same meter name) |

| Module hook | `TransportMetricsRegistration.RegisterIfNeeded` from each broker `*TransportModule.Build()` |

| Startup | `TransportObservableMetricsInitializer` as `IStartupTask` |



### Observable gauges (public contract)



| Instrument | Description | Observation source |

| --- | --- | --- |

| `litebus.transport.circuit_breaker.open` | `1` when open, `0` when closed | `ITransportCircuitBreaker.IsOpen` |

| `litebus.transport.circuit_breaker.failure_count` | Consecutive publish/connection failures | `ITransportCircuitBreaker.FailureCount` |



Dimension `litebus.transport.broker` is set from `TransportBrokerIdentity.Broker` when the broker module passed a name to `RegisterIfNeeded`.



### Related circuit breaker signals



`TransportCircuitBreaker.RecordFailure` also increments internal counters on the same meter (not public constants):



| Instrument | Type | When |

| --- | --- | --- |

| `litebus.transport.circuit_breaker.failure_recorded` | Counter | Each qualifying failure while closed |

| `litebus.transport.circuit_breaker.opened` | Counter | Threshold reached and circuit opens |



See `transport.circuit-breaker` for breaker behavior and activity events on `Activity.Current`.



### Reserved broker meter identities



`LiteBusTransportKafkaTelemetry`, `LiteBusTransportAwsTelemetry`, `LiteBusTransportAzureServiceBusTelemetry`, and `LiteBusInMemoryTelemetry` define placeholder meter names for future adapter-specific instruments. Circuit breaker gauges today use only `LiteBus.Transport`.



## Test coverage



### Covered



| Test method | Project |

| --- | --- |

| `RecordFailure_until_threshold_ShouldOpenCircuitAndExposeFailureCount` | `LiteBus.Transport.Amqp.UnitTests` |

| `RecordSuccess_after_failures_ShouldCloseCircuit` | `LiteBus.Transport.Amqp.UnitTests` |

| `ProcessPendingAsync_WhenCircuitBreakerOpen_ShouldNotPublish` | `LiteBus.DurableTransport.IntegrationTests` (AWS SQS, Kafka) |



### Untested



- `AddLiteBusTransportMetrics` subscribing `LiteBus.Transport` meter in an OpenTelemetry host.

- `AddLiteBusAmqpMetrics` alias registering the shared meter.

- Observable gauge export with `litebus.transport.broker` dimension per adapter.

- `litebus.transport.circuit_breaker.failure_recorded` and `litebus.transport.circuit_breaker.opened` counter export.

- `TransportObservableMetricsInitializer` running on generic host startup.



### Out-of-scope



- Per-message publish/consume counters at transport layer.

- Legacy `litebus.amqp.circuit_breaker.*` instruments.

- Pre-built Grafana or Prometheus dashboard bundles.



## Deep docs



- [Architecture.md](../../Architecture.md)

- [Hosted-services.md](../../Hosted-services.md)

- [hosting.opentelemetry-transport](../hosting/opentelemetry-transport.md)

