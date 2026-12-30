---
title: Set up gateway telemetry
description: Send model calls from an LLM gateway to WildEdge over OpenTelemetry, from LiteLLM, OpenRouter or Bifrost.
---

# Set up gateway telemetry <Badge type="tip" text="Beta" />

Configure your LLM gateway to export OpenTelemetry (OTLP) traces to WildEdge without changing your app. WildEdge records the model calls the gateway exports as inference events. If your app already emits GenAI spans, see [Send traces with OpenTelemetry](/setup/opentelemetry).

Gateway inference events can include the following fields:

- the provider and the model that served the call
- input, output, cached and reasoning tokens, when the gateway reports them
- latency, and time to first token for streamed calls
- whether the call succeeded, and the error code when it failed
- the gateway and its service name, and the model name your app asked the gateway for
- the cost the gateway reports, when it reports one

LiteLLM and Bifrost can report MCP tool spans with the tool name, MCP server, duration and status. WildEdge skips tool argument and result fields.

When a gateway includes prompt and response text in its traces, WildEdge applies [ingest redaction](/what-we-collect#ingest-redaction) before storing the event's input and output summaries. To keep prompt and response text out of the export, follow your gateway's setup guide.

WildEdge accepts traces only. Don't send OpenTelemetry metrics or logs to it.

See [What WildEdge collects](/what-we-collect) for guidance on failures, latency, usage, and cost.

## LiteLLM

LiteLLM proxy 1.106.6, configured with environment variables. [Set up LiteLLM](/gateways/litellm)

## OpenRouter

OpenRouter Broadcast, configured in the OpenRouter dashboard. [Set up OpenRouter](/gateways/openrouter)

## Bifrost

Bifrost v2.5.1, configured with its `otel` plugin. [Set up Bifrost](/gateways/bifrost)

## Query gateway events

To find gateway events, query the `gateway` column in the [Analytics editor](/monitoring/query) or through [MCP](/mcp). Events sent directly from your app leave this column empty.

| Column | What it holds |
| --- | --- |
| `gateway` | The gateway that reported the call, for example `litellm`. |
| `service_name` | The service name you set on the gateway. |
| `model_provider` | The API provider, for example `openai`. For OpenRouter, this is `openrouter`. The upstream provider is separate. |
| `requested_model_id` | The model name your app sent to the gateway. |
| `request_id` | One gateway request, where the gateway reports it. |
| `reported_cost_amount` | The cost the gateway reports, as an exact decimal. |
| `reported_cost_currency` | The currency of that cost, for example `USD`. |
| `reported_cost_is_estimated` | `true` when the gateway priced the call itself. |

What each gateway puts in these columns is on its setup page.

This query shows reported cost and token use by requested model over the selected time range.

```sql
SELECT
  gateway,
  requested_model_id,
  model_name,
  COUNT(*) AS calls,
  SUM(tokens_in) AS tokens_in,
  SUM(tokens_out) AS tokens_out,
  SUM(reported_cost_amount) AS cost_usd
FROM events
WHERE event_type = 'inference'
  AND gateway IS NOT NULL
  AND reported_cost_currency = 'USD'
GROUP BY ALL
ORDER BY cost_usd DESC
```

Calls without a reported cost have no currency, so the filter leaves them out. Count them separately with `reported_cost_amount IS NULL`. To include calls with estimated costs, sum the `cost_usd` column and remove the currency filter. See [cost columns](/monitoring/query#cost-columns).

## Troubleshooting

See [Troubleshoot OTLP exports](/setup/otlp-troubleshooting) for HTTP errors. Each gateway guide covers its retry behavior.

## Next

[Connect your AI agent](/connect-agent), or follow [Investigate events and traces](/investigate). If your app also exports telemetry, check the [combined setup guide](/setup/sdk-and-gateway) to avoid recording the same call twice.
