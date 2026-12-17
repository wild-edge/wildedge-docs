---
title: Set up app and gateway telemetry
description: Collect telemetry from your app and an LLM gateway while recording each model call once.
---
# Set up app and gateway telemetry

Use app telemetry for local models, direct API calls or agent steps. Use gateway telemetry for the model calls you want to monitor at the gateway.

## 1. Decide which source records each call

| Inference path | Record with |
| --- | --- |
| On-device model with device context | WildEdge SDK |
| Direct model API call | WildEdge SDK or OpenTelemetry |
| Model call through LiteLLM, OpenRouter or Bifrost | Gateway export |

If the gateway already exports a call, exclude that call from app telemetry.

### WildEdge SDK

In Python, `wildedge run` enables all integrations by default. To record only local llama.cpp calls, run:

```sh
wildedge run --integrations llama_cpp
```

On other platforms, enable tracking only for calls the gateway leaves to your app.

### OpenTelemetry SDK

If the app uses different clients for direct and gateway calls, enable model instrumentation only on the direct path. If both paths share a client, filter gateway-bound model spans before exporting to WildEdge when your instrumentation or Collector can distinguish them. Keep the agent and tool spans you want to inspect.

## 2. Configure both sources

1. Set up the [WildEdge SDK](/setup/sdk) or [OpenTelemetry](/setup/opentelemetry) in your app.
2. Follow [Set up gateway telemetry](/llm-gateways) for LiteLLM, OpenRouter, or Bifrost.
3. Use the same WildEdge project if you want to inspect both sources there, with separate project keys so you can revoke either independently.

Check content capture before enabling exports. WildEdge SDK capture is opt-in. OpenTelemetry and gateway capture depends on the exporter.

## 3. Verify each inference path

Make a call on each path you configured. In **Events**, check that each call appears once. Gateway events populate the `gateway` field. Events sent directly from your app leave it empty.

## Next

[Investigate events and traces](/investigate) or [connect your AI agent](/connect-agent).
