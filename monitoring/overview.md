---
title: Overview
description: See a project's latency, devices, model calls, estimated cost, and errors at a glance, compared with the period before.
---

# Overview <a class="we-demo-button" href="https://wildedge.dev/demo/wildedge-demolabs/car-classifier?hours=168" aria-label="Open the Overview in the demo">See Demo</a>

**Overview** is the first page of every project. Open **Observability → Overview** to check project health for the selected time range and compare it with the previous period.

<figure class="workflow-shot">
  <a href="/images/workflows/overview-cloud.jpg"><img src="/images/workflows/overview-cloud.jpg" alt="Overview of a support agent for one hour: p95 latency 720 ms, one active device, 680 model calls up 240%, estimated cost $0.0865 up 385% with 491,040 tokens, and a 0% error rate, above the model health panel and the latency chart." width="2160" height="1335"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>In the hour after release 2.4.0, the support agent made 3.4 times as many model calls as the hour before, and its estimated cost rose 385%.</figcaption>
</figure>

## Read the tiles

The tiles follow what your project's calls run on. WildEdge picks the layout from the calls in the selected range:

| Project | Tiles |
| --- | --- |
| **On-device** models only | p95 Latency, Active Devices, Total Inferences, Error Rate |
| **Cloud** API calls only, from the SDK or a gateway | p95 Latency, Active Devices, Model Calls, Est. Cost, Error Rate |
| **Hybrid**, both kinds | The cloud tiles, with Model Calls split into on-device and cloud calls |

- **p95 Latency**: about 95% of timed calls finished at or below this duration.
- **Model Calls** and **Total Inferences** count recorded inference events.
- **Est. Cost** covers cloud API calls only, with the tokens they used underneath. See [estimated cost](#estimated-cost).
- **Error Rate** is the share of calls that failed. Select the failed-call count under it to open those calls in [Events](/monitoring/events).

## Compare with the previous period

Each tile shows how it changed against the period of the same length just before the selected range. For the last 24 hours, that is the 24 hours before them.

<figure class="workflow-shot">
  <a href="/images/workflows/overview-tiles.png"><img src="/images/workflows/overview-tiles.png" alt="Overview tiles: p95 latency 720 ms with 0%, one active device with 0%, 680 model calls up 240% in grey, estimated cost $0.0865 up 385% in red, and error rate 0% with 0 pts." width="1212" height="157" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>Counts change in grey. Latency, cost, and error rate turn red when they get worse and green when they improve.</figcaption>
</figure>

- Latency, cost, and counts change by a percentage. Error rate changes by percentage points, so 2% to 3% reads **1 pts**.
- A count going up is neither good nor bad, so it stays grey.
- The comparison appears for ranges up to 7 days, when the period before is fully inside your plan's retention. Longer ranges show the values without a change.

## Estimated cost

WildEdge prices each cloud API call from its token counts and the model's current list price, including cached input and cache writes. When an LLM gateway reports the cost in US dollars, that reported cost is used instead.

- On-device models and models without a known list price have no cost.
- The estimate uses list prices. Discounts, batch pricing, and free tiers are not included, so compare it with your provider's bill before relying on it.
- The same cost is in **Models**, per model and per call, and in SQL as `cost_usd` and `estimated_cost_usd`. See [Query](/monitoring/query#cost-columns).

## Spot releases on the charts

A small triangle under a chart's time axis marks the bucket where a new app version first reported. Hover over that bucket to see **New version** with the version name. Versions that were already reporting at the start of the range have no marker.

Markers appear on the Overview and model detail time charts. To compare versions side by side, open a model and use [App versions](/monitoring/models#compare-app-versions).

## Change the time range

The time range at the top applies to every page in the project.

- **Presets and custom ranges.** Pick 1h, 6h, 24h, 7d, or 30d, or open the calendar to choose dates and times. In **Custom**, type a span such as `2h` under **Last** for the last two hours.
- **Zoom in.** Drag across any time chart to set the range to that window. Every chart reloads with finer buckets. Select **Undo** in the message that appears, use the browser's Back button, or double-click the chart to return.
- **Step through time.** The arrows on either side move the range one window earlier or later. They stop at now and at the start of your plan's retention.
- **Refresh.** The refresh button reloads the page's data. Its menu shows when the data was last updated.

<figure class="workflow-shot">
  <a href="/images/workflows/time-picker-refresh.png"><img src="/images/workflows/time-picker-refresh.png" alt="The time range picker set to 24h with its refresh menu open: Updated 14:27:48, Refresh now, and an Auto-refresh switch that refreshes every 5 minutes." width="620" height="260" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>Auto-refresh follows the range: every 5 minutes for the last 24 hours.</figcaption>
</figure>

**Auto-refresh** keeps a page current while you watch it. The interval follows the range: every 30 seconds for 1 hour, 1 minute for 6 hours, 5 minutes for 24 hours, 30 minutes for 7 days, and 2 hours for 30 days. It pauses while the tab is in the background and catches up when you return. Fixed custom ranges do not auto-refresh.

The range, timezone, and auto-refresh are part of the page address, so a link opens the same view for a teammate. Add `refresh=on` to a link to start with auto-refresh on.
