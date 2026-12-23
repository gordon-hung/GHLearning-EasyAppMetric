# ghlearning-appmetrics-sample

[![.NET](https://github.com/gordon-hung/ghlearning-appmetrics-sample/actions/workflows/dotnet.yml/badge.svg)](https://github.com/gordon-hung/ghlearning-appmetrics-sample/actions/workflows/dotnet.yml) [![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/gordon-hung/ghlearning-appmetrics-sample)

**English** | [繁體中文](README.zh-TW.md)

An ASP.NET Core Web API that publishes **custom application metrics** with `System.Diagnostics.Metrics` and exposes them through the [OpenTelemetry Prometheus exporter](https://github.com/open-telemetry/opentelemetry-specification/blob/main/specification/metrics/sdk_exporters/prometheus.md) so Prometheus can scrape them. A Grafana dashboard (`App Metrics-*.json`) is included.

## What it measures

`Metrics/AppMetric.cs` creates counters through `IMeterFactory`, and `Middlewares/AppMetricMiddleware.cs` records every request:

| Metric | When | Labels |
|---|---|---|
| `api_request_response_status_start` | application started | - |
| `api_request_response_status_stop` | application stopped | - |
| `api_request_response_status_receive` | request received | `service_name`, `application_name`, `environment_name`, `request_path` |
| `api_request_response_status_response` | response sent | the labels above + `status_code` |

`TestController` (`/api/Test/ok`, `notfound`, `badrequest`, `error`, `exception`, `randomresponse`) produces different status codes so the dashboard has data to show.

## Endpoints

| Path | Description |
|---|---|
| `/metrics` | Prometheus scrape endpoint |
| `/live`, `/healthz` | Health checks |
| `/swagger`, `/api-docs`, `/scalar/v1` | API documentation (Swagger UI, ReDoc, Scalar) from `/openapi/v1.json` |

## Getting started

Prerequisite: [.NET 11 SDK](https://dotnet.microsoft.com/download). Docker is optional.

```bash
dotnet run --project src/GHLearning.AppMetricsSample.WebApi
# or
docker build -f src/GHLearning.AppMetricsSample.WebApi/Dockerfile -t appmetrics-sample .
```

Point Prometheus at `/metrics` and import `App Metrics-*.json` into Grafana.

## Enabling the OpenTelemetry Prometheus exporter

### Step 1: Install the package

```shell
dotnet add package --prerelease OpenTelemetry.Exporter.Prometheus.AspNetCore
```

### Step 2: Configure the OpenTelemetry MeterProvider

* With the [OpenTelemetry.Extensions.Hosting](https://github.com/open-telemetry/opentelemetry-dotnet/blob/main/src/OpenTelemetry.Extensions.Hosting/README.md) package:
  ```csharp
  services.AddOpenTelemetry()
      .WithMetrics(builder => builder
          .AddPrometheusExporter());
  ```
* Or configure it directly with `MeterProviderBuilder.AddPrometheusExporter`:
  ```csharp
  var meterProvider = Sdk.CreateMeterProviderBuilder()
      .AddPrometheusExporter()
      .Build();
  builder.Services.AddSingleton(meterProvider);
  ```

### Step 3: Configure the Prometheus scraping endpoint

Register the scraping middleware with `UseOpenTelemetryPrometheusScrapingEndpoint` (this project uses the `MapPrometheusScrapingEndpoint("/metrics")` endpoint-routing variant):

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.UseOpenTelemetryPrometheusScrapingEndpoint();
```

Overloads let you change the path, or use a predicate for advanced configuration:

```csharp
app.UseOpenTelemetryPrometheusScrapingEndpoint(
        context => context.Request.Path == "/internal/metrics"
            && context.Connection.LocalPort == 5067);
```

Combine this with [multiple Kestrel endpoints](https://learn.microsoft.com/aspnet/core/fundamentals/servers/kestrel/endpoints) to expose the scraping endpoint on a different port.

### Configuration

`PrometheusAspNetCoreOptions` configures the exporter:

- **ScrapeEndpointPath** - path of the scrape endpoint registered by `UseOpenTelemetryPrometheusScrapingEndpoint`. Default: `"/metrics"`.
- **ScrapeResponseCacheDurationMilliseconds** - scrape requests within this window receive the same cached response. Default: `300`; set to `0` to disable caching.

### Troubleshooting

The exporter logs through an [EventSource](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing.eventsource) named `OpenTelemetry-Exporter-Prometheus`. See [SDK troubleshooting](https://github.com/open-telemetry/opentelemetry-dotnet/blob/main/src/OpenTelemetry/README.md#troubleshooting) to view these internal logs.

## References

* [OpenTelemetry](https://opentelemetry.io/)
* [Prometheus](https://prometheus.io/)

## For AI agents

See [AGENTS.md](AGENTS.md) for repository conventions and commands.
