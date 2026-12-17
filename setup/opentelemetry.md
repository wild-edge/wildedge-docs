---
title: Send traces with OpenTelemetry
description: Export GenAI traces from an application or OpenTelemetry Collector to WildEdge.
---

# Send traces with OpenTelemetry

If your app already uses OpenTelemetry, send its GenAI traces to WildEdge. For on-device inference and device metrics, use a [WildEdge SDK](/setup/sdk). If you want to collect model calls at an LLM gateway, use [gateway telemetry](/llm-gateways).

## Before you start

**Choose one source per model call.** If your app and gateway both export the same call, WildEdge can record it twice. See [SDK and gateway together](/setup/sdk-and-gateway).

**Check content capture before exporting.** WildEdge stores prompt and response text from exported GenAI messages as summaries. To omit that text, disable content capture in your instrumentation. WildEdge applies [ingest redaction](/what-we-collect#ingest-redaction) to the summaries it stores.

**Using Anthropic in Python?** The tested Anthropic Python SDK emits its own spans. Adding `opentelemetry-instrumentation-genai-anthropic` can record each call twice.

## 1. Find your project secret

<!--@include: ../parts/project-secret.md-->

## 2. Configure your exporter

### Already using OpenTelemetry

Load your project secret into `WILDEDGE_PROJECT_SECRET` from your secret store, then set these variables in the environment that starts your app:

```sh
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=https://ingest.wildedge.dev/api/otlp/v1/traces
export OTEL_EXPORTER_OTLP_TRACES_HEADERS="X-Project-Secret=${WILDEDGE_PROJECT_SECRET}"
export OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/protobuf
```

If your exporter is configured in code, use the same endpoint, header and protocol there. WildEdge accepts traces only. Keep metrics and logs on their existing destinations.

Changing the trace endpoint can replace your current destination. To send traces to both, add WildEdge as an exporter in your Collector's traces pipeline. Set the OTLP/HTTP exporter's `traces_endpoint` to the full URL above and set its `X-Project-Secret` header.

### Try it with Python

In a Python environment, install the exporter, the OpenAI client and its instrumentation:

```sh
python -m pip install openai opentelemetry-distro opentelemetry-exporter-otlp-proto-http opentelemetry-instrumentation-genai-openai
```

Set the three exporter variables above and load your OpenAI API key into `OPENAI_API_KEY`. Save this as `app.py`:

```python
from openai import OpenAI

response = OpenAI().chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Say hello."}],
)
print(response.choices[0].message.content)
```

Run it with traces enabled for this process:

```sh
OTEL_SERVICE_NAME=my-app OTEL_TRACES_EXPORTER=otlp \
  OTEL_METRICS_EXPORTER=none OTEL_LOGS_EXPORTER=none \
  opentelemetry-instrument python app.py
```

## 3. Verify your first event

Make one model call, then open **Events** in WildEdge. Within a few minutes, look for an inference event with the model, provider, latency and status. Token counts and the served model appear when the instrumentation reports them.

## What you get

WildEdge records model calls as inference events. Agent, workflow, tool and retrieval spans with the same trace ID appear in the same run. Recognized Python OpenAI and Anthropic exceptions map to error codes such as `RATE_LIMITED`.

WildEdge extracts text from `gen_ai.input.messages` and `gen_ai.output.messages` and truncates it for summaries. It skips tool messages and non-text parts.

## Tested integrations

WildEdge reads model spans that follow the [OpenTelemetry GenAI conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/). For more libraries, see [Python GenAI instrumentation](https://github.com/open-telemetry/opentelemetry-python-genai#released-instrumentations), [OpenTelemetry JS contrib](https://github.com/open-telemetry/opentelemetry-js-contrib/tree/main/packages) and [OpenLLMetry](https://github.com/traceloop/openllmetry).

| Language | Client | Instrumentation | Tested version |
| --- | --- | --- | --- |
| Python | OpenAI | `opentelemetry-instrumentation-genai-openai` | 1.4b0 |
| Python | Anthropic | Built into the `anthropic` SDK | `anthropic` 2.22.0 |
| Python | Ollama | `opentelemetry-instrumentation-genai-ollama` | 1.4b0 |
| Python | OpenAI Agents SDK | `opentelemetry-instrumentation-genai-openai-agents` for agent and tool spans. Add the OpenAI instrumentation for model calls. | 1.4b0 with `openai-agents` 0.27.0 |
| Python | OpenAI via OpenLLMetry | `opentelemetry-instrumentation-openai`<br>Captures prompt and response text by default. Set `TRACELOOP_TRACE_CONTENT=false` before starting your app to disable capture. | 0.64.1 |
| JavaScript | OpenAI | `@opentelemetry/instrumentation-openai` | 0.25.0 with `openai` 4 to 6 |

## Known limitations

- **Model operations.** WildEdge records `chat`, `text_completion` and `generate_content` model spans. It skips embeddings and other model operations.
- **Ollama errors.** The Python Ollama instrumentation reports `ResponseError` as `UNKNOWN` in WildEdge.
- **Other spans.** WildEdge skips unrelated application spans such as HTTP requests and database queries.

## Troubleshooting

| Problem | Check |
| --- | --- |
| HTTP 200 but no event | Check your project and time range. Confirm your instrumentation exports a supported GenAI client span. Inspect the OTLP response for partial success. |
| Duplicate events | Check for overlapping instrumentation or a gateway that exports the same call. |
| Missing agent or tool steps | Check that your framework exports the steps and model calls with the same trace ID. |
| Missing prompt or response text | Check content capture settings and the exported message attributes. |
| HTTP export errors | See [Troubleshoot OTLP exports](/setup/otlp-troubleshooting). |

## Next

[Investigate events and traces](/investigate) or [connect your AI agent](/connect-agent).
