---
title: Troubleshoot OTLP exports
description: Check HTTP errors and missing spans from OpenTelemetry or gateway exports.
---

# Troubleshoot OTLP exports

Check the application exporter, Collector or gateway logs for the HTTP status.

| Status | What to check |
| --- | --- |
| `200` with no events | Check the project and time range. WildEdge can accept a batch that contains no supported spans. Check the OTLP response for partial success and rejected spans. |
| `400` | Check that the exporter sends a valid OTLP trace payload. |
| `401` | Check the `X-Project-Secret` header and confirm the project key is active. |
| `404` | Check the URL in your setup guide. A trace-specific endpoint includes `/v1/traces`. Some exporters append that path to a base endpoint. |
| `413` | Send smaller batches or disable prompt and response capture in your exporter. |
| `415` | Use OTLP over HTTP with protobuf or JSON. |
| `429` | The project key is being rate limited. Check your exporter's retry settings. |
| `503` | WildEdge couldn't store the events. Check your exporter's retry settings. |

WildEdge sends `Retry-After` on retryable `429` and `503` responses. Retry behavior depends on your exporter. See the [gateway setup guides](/llm-gateways) for gateway-specific retry behavior.
