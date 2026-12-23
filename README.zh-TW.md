# ghlearning-appmetrics-sample

[![.NET](https://github.com/gordon-hung/ghlearning-appmetrics-sample/actions/workflows/dotnet.yml/badge.svg)](https://github.com/gordon-hung/ghlearning-appmetrics-sample/actions/workflows/dotnet.yml) [![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/gordon-hung/ghlearning-appmetrics-sample)

[English](README.md) | **繁體中文**

以 `System.Diagnostics.Metrics` 發布 **自訂應用程式指標** 的 ASP.NET Core Web API，並透過 [OpenTelemetry Prometheus exporter](https://github.com/open-telemetry/opentelemetry-specification/blob/main/specification/metrics/sdk_exporters/prometheus.md) 提供給 Prometheus 抓取。專案內附 Grafana 儀表板（`App Metrics-*.json`）。

## 量測內容

`Metrics/AppMetric.cs` 透過 `IMeterFactory` 建立計數器，`Middlewares/AppMetricMiddleware.cs` 記錄每一個請求：

| 指標 | 觸發時機 | 標籤 |
|---|---|---|
| `api_request_response_status_start` | 應用程式啟動 | - |
| `api_request_response_status_stop` | 應用程式停止 | - |
| `api_request_response_status_receive` | 收到請求 | `service_name`、`application_name`、`environment_name`、`request_path` |
| `api_request_response_status_response` | 送出回應 | 上述標籤 + `status_code` |

`TestController`（`/api/Test/ok`、`notfound`、`badrequest`、`error`、`exception`、`randomresponse`）會產生各種狀態碼，讓儀表板有資料可以顯示。

## 端點

| 路徑 | 說明 |
|---|---|
| `/metrics` | Prometheus 抓取端點 |
| `/live`、`/healthz` | 健康檢查 |
| `/swagger`、`/api-docs`、`/scalar/v1` | API 文件（Swagger UI、ReDoc、Scalar），來源為 `/openapi/v1.json` |

## 快速開始

需求：[.NET 11 SDK](https://dotnet.microsoft.com/download)，Docker 可選。

```bash
dotnet run --project src/GHLearning.AppMetricsSample.WebApi
# 或
docker build -f src/GHLearning.AppMetricsSample.WebApi/Dockerfile -t appmetrics-sample .
```

將 Prometheus 指向 `/metrics`，並把 `App Metrics-*.json` 匯入 Grafana。

## 啟用 OpenTelemetry Prometheus exporter

### 步驟 1：安裝套件

```shell
dotnet add package --prerelease OpenTelemetry.Exporter.Prometheus.AspNetCore
```

### 步驟 2：設定 OpenTelemetry MeterProvider

* 使用 [OpenTelemetry.Extensions.Hosting](https://github.com/open-telemetry/opentelemetry-dotnet/blob/main/src/OpenTelemetry.Extensions.Hosting/README.md) 套件：
  ```csharp
  services.AddOpenTelemetry()
      .WithMetrics(builder => builder
          .AddPrometheusExporter());
  ```
* 或直接以 `MeterProviderBuilder.AddPrometheusExporter` 設定：
  ```csharp
  var meterProvider = Sdk.CreateMeterProviderBuilder()
      .AddPrometheusExporter()
      .Build();
  builder.Services.AddSingleton(meterProvider);
  ```

### 步驟 3：設定 Prometheus 抓取端點

以 `UseOpenTelemetryPrometheusScrapingEndpoint` 註冊抓取中介軟體（本專案使用 endpoint routing 版本 `MapPrometheusScrapingEndpoint("/metrics")`）：

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.UseOpenTelemetryPrometheusScrapingEndpoint();
```

可透過多載變更路徑，或使用 predicate 進行進階設定：

```csharp
app.UseOpenTelemetryPrometheusScrapingEndpoint(
        context => context.Request.Path == "/internal/metrics"
            && context.Connection.LocalPort == 5067);
```

搭配 [Kestrel 多重端點](https://learn.microsoft.com/aspnet/core/fundamentals/servers/kestrel/endpoints)，即可把抓取端點開在不同的連接埠。

### 設定

`PrometheusAspNetCoreOptions` 可設定 exporter：

- **ScrapeEndpointPath**：`UseOpenTelemetryPrometheusScrapingEndpoint` 註冊的抓取路徑，預設 `"/metrics"`。
- **ScrapeResponseCacheDurationMilliseconds**：在此時間內的抓取請求會收到相同的快取回應，預設 `300`；設為 `0` 可停用快取。

### 疑難排解

exporter 透過名為 `OpenTelemetry-Exporter-Prometheus` 的 [EventSource](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing.eventsource) 輸出內部記錄，查看方式請參考 [SDK 疑難排解](https://github.com/open-telemetry/opentelemetry-dotnet/blob/main/src/OpenTelemetry/README.md#troubleshooting)。

## 參考資料

* [OpenTelemetry](https://opentelemetry.io/)
* [Prometheus](https://prometheus.io/)

## 給 AI agent

儲存庫慣例與指令請見 [AGENTS.md](AGENTS.md)。
