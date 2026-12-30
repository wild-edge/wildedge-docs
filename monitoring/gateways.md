---
title: Gateways
description: Track gateway spend, see how requests were routed, and investigate failed provider attempts.
---

# Gateways <a class="we-demo-button" href="https://wildedge.dev/demo/wildedge-demolabs/the-one-with-the-gateway/gateways?hours=168" aria-label="Open Gateways in the demo">See Demo</a>

Open **Observability → Gateways** to see costs, routing and retries. In the demo, choose **The One with the Gateway** to see this page. Start with a time range, then open individual provider attempts in Events.

<figure class="workflow-shot">
  <a href="/images/workflows/gateways.jpg"><img src="/images/workflows/gateways.jpg" alt="Seven days of gateway traffic with 3,987 requests, 4,065 attempts and 293 failed requests." width="2304" height="2742"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>Of 3,987 requests, 78 succeeded after a failed attempt. Rate limits accounted for 274 of the 293 failed requests.</figcaption>
</figure>

## Read the gateway overview

| Section | What it tells you |
| --- | --- |
| **Requests, Failed requests, Spend, p95 Latency** | Compare request volume, failure rate, reported spend, and end-to-end latency across observed attempts. |
| **Request outcomes** | See when requests succeeded on their first observed attempt, recovered after a failed attempt, or had no observed successful attempt. |
| **Failure contributors** | Rank failures by requested model, gateway, and error code. |
| **Routing & recovery** | Compare requested and served models, attempts per request, and latency. |
| **Recent failed requests** | Open **View events** on a row to inspect the provider attempts linked to that request ID. |

## Inspect a failed request

In **Recent failed requests**, select **View events**, open an attempt, and expand **Gateway details**. The example below shows a rate-limited OpenRouter attempt that took 350 ms. The request ID lets you identify the other recorded attempts for the same request when there are any.

<figure class="workflow-shot">
  <a href="/images/workflows/gateways-attempt.jpg"><img src="/images/workflows/gateways-attempt.jpg" alt="Failed OpenRouter provider attempt showing the RATE_LIMITED error, duration, and request ID in Gateway details." width="2304" height="1820" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

[Open a rate-limited request in the demo](https://wildedge.dev/demo/wildedge-demolabs/the-one-with-the-gateway/events?hours=168&source=gateway&spanRole=provider_attempt&requestId=demo-gateway-request-6) · [Set up gateway monitoring](/llm-gateways)
