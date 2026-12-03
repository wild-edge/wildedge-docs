---
title: Models
description: Compare model performance and investigate drift, failed calls, and token usage for on-device, direct API, and gateway-served models.
---

# Models <a class="we-demo-button" href="https://wildedge.dev/demo/wildedge-demolabs/car-classifier/models?hours=168" aria-label="Open Models in the demo">See Demo</a>

Open **Models** in your project to compare the models that reported calls in the selected time range. Select a model to see when its behavior changed and which calls failed.

## Find a model to investigate

Start with the time range where you noticed a problem. Filter by app version or device to isolate a rollout or a hardware issue. For gateway traffic, filter by gateway, model provider, service name, or requested model. When you open a model, its detail page keeps the selected time range and filters.

| Column | How to read it |
| --- | --- |
| **Status** and **Trend** | Start with **Review** or **Watch**, then read **Trend** for the signal that changed. **Stable** means the comparison found no major movement. **No data** means there was too little comparable telemetry to assess drift. |
| **Inference calls** | The number of recorded inference events. Check the sample size before drawing conclusions from a high error rate or slow p95. |
| **p95 call latency** | About 95% of timed inferences finished at or below this duration. Use it to compare how slow calls get for each model. |
| **Call error rate** | The share of recorded model calls that failed. It includes both reported error events and inferences marked as failed. |
| **Last seen** | The most recent recorded model call in the selected scope. |

<figure class="workflow-shot">
  <a href="/images/workflows/models-inventory.jpg"><img src="/images/workflows/models-inventory.jpg" alt="The Models list compares inference volume, p95 latency, error rate, trends, and last-seen times for Gemini and two Core ML models." width="1280" height="720"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>In this seven-day window, Gemini has the highest p95 latency and fewer inference calls than the two on-device models.</figcaption>
</figure>

## Investigate a model

This example follows a classifier served through LiteLLM. Over 24 hours it recorded 345 model calls, 19 failures, and a p95 latency of 3.2 seconds. Start at the top to see what happened, then follow the failures into Events and check whether prediction behavior shifted in the same window.

<figure class="workflow-shot">
  <a href="/images/workflows/models-detail-gateway.jpg"><img src="/images/workflows/models-detail-gateway.jpg" alt="Full desktop Model Details view with the project navigation, 24-hour range, expanded drift comparison, call summary cards, and three operational charts." width="1440" height="900" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>The overview puts call volume, latency, and errors on the same timeline.</figcaption>
</figure>

### 1. Find when the problem started

Read **Call Volume**, **Latency Trend**, and **Call error rate** together. In this example, volume rises in the later half, and error spikes recur throughout the window. **Model calls** and **Call Volume** count both inference and error events, the same population used to calculate the error rate. The list’s **Inference calls** count uses inference events only.

<figure class="workflow-shot">
  <a href="/images/workflows/models-investigate-trends.jpg"><img src="/images/workflows/models-investigate-trends.jpg" alt="Aligned call volume, latency, and error-rate charts. Call volume rises later in the range and errors spike at several points." width="1220" height="395" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>Compare a spike across all three charts. A bucket with few calls can show a high error rate from a single failure.</figcaption>
</figure>

### 2. Open the failed calls

Select **19 failed calls** under **Call error rate**. [Events](/monitoring/events) opens with the model, format, time range, and failed-call filter already applied. Open a row to inspect what was reported for that call.

<figure class="workflow-shot">
  <a href="/images/workflows/models-investigate-errors.jpg"><img src="/images/workflows/models-investigate-errors.jpg" alt="Filtered Events view showing failed gateway-flash calls and repeated TIMEOUT error codes." width="1210" height="422" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>The visible provider attempts report TIMEOUT. The event rows show the gateway and provider for each attempt.</figcaption>
</figure>

### 3. Check what changed between the two halves

Expand **Comparison details** to see the dates and inference count behind **Drift status**. Both halves need at least 30 inferences and a comparable signal. Try a wider range if either half has too few samples.

<figure class="workflow-shot">
  <a href="/images/workflows/models-investigate-drift.jpg"><img src="/images/workflows/models-investigate-drift.jpg" alt="Expanded Drift status showing Stable and the date ranges and sample counts for the earlier and later halves." width="1220" height="129" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>The two halves have enough samples to compare. Drift status is Stable even though the window contains failed calls.</figcaption>
</figure>

For models that report prediction confidence, a drop in confidence or a rise in error rate can drive the status. Open **Confidence Distribution** for a closer look. In this example, most predictions remain in the highest confidence bin in both halves. Confidence describes the model’s predictions. Use labeled outcomes to assess accuracy.

<figure class="workflow-shot">
  <a href="/images/workflows/models-investigate-confidence.png"><img src="/images/workflows/models-investigate-confidence.png" alt="Confidence histogram with earlier and later observations concentrated in the 0.9 to 1.0 bin." width="350" height="281" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>Most of the reported confidence values stayed in the 0.9–1.0 range.</figcaption>
</figure>

### 4. Check generation metrics when available

Use **Time to First Token** and **Token Throughput** to see where generation slowed. For a model assessed on generation signals, slower time to first token, shifts in output length, or a rising error rate can drive drift status.

<figure class="workflow-shot">
  <a href="/images/workflows/models-investigate-tokens.png"><img src="/images/workflows/models-investigate-tokens.png" alt="Input and output token totals charted over time as two lines." width="1162" height="281" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>Average input and output tokens vary throughout the window. Compare them with latency over the same period to see whether longer inputs or outputs coincide with slower calls.</figcaption>
</figure>

**Token Usage** charts average tokens per inference. The dashed **Cached input** and **Cache writes** lines show portions of the input total. **Reasoning output** shows a portion of the output total. Each series averages the inferences that reported its metric. When coverage is partial, the chart shows how many inferences reported the breakdown.

Prompt-cache tokens describe work reported by the model provider for an inference. A gateway response-cache hit serves a stored response and can skip the provider call altogether. Check response-cache hit rate on the Gateways page.

## Read the signals for your workload

The charts depend on the telemetry reported in the selected scope. A model can show both **Prediction signals** and **Generation** if it reports both kinds of telemetry.

| Where the model runs | Where to look |
| --- | --- |
| **On-device model**, such as Core ML or TensorFlow Lite | Use **Device Breakdown** to compare average latency, p95, and inference count when multiple device models reported. For classifiers, use **Confidence Trend**, **Confidence Distribution**, and **Prediction Class Balance** to see whether prediction confidence or the mix of predicted labels shifted. Confidence drift (PSI) summarizes how much the confidence distribution changed when enough samples are available. |
| **Direct API model** | Under **Generation**, compare **Time to First Token** and **Token Throughput** to see whether responses started more slowly or tokens arrived more slowly once generation began. Use **Token Usage** to see whether input or output length changed. |
| **Model served through a gateway** | Check the **Via** label for gateway and provider context. Filter to a gateway, provider, or requested model to isolate the calls you want to compare. For request-level routing, retries, fallbacks, and response-cache hit rate, open [Gateways](/monitoring/gateways). |

[Open Gemini details in the demo](https://wildedge.dev/demo/wildedge-demolabs/car-classifier/models/gemini-3.8-flash?format=api&hours=168)
