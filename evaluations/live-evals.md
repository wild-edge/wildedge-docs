---
title: Live Evals
description: Sample incoming inference events, track rubric scores over time, and inspect the model outputs behind unusual scores.
---

# Live Evals

Use **Live Evals** to monitor the quality of model outputs as events arrive in your project. Choose which [rubrics](/evaluations/rubrics) to run and what percentage of eligible events to sample. WildEdge scores each selected event in the background.

<figure class="workflow-shot">
  <a href="/images/workflows/eval-overview.jpg"><img src="/images/workflows/eval-overview.jpg" alt="Live Evals showing rolling averages above the event list, with separate columns for Answer quality and Language safety" width="1629" height="867" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>In this demo, WildEdge sampled 300 of 6,000 eligible events. The second response scored 25 for Answer quality and 20 for Language safety. Select a row to see why.</figcaption>
</figure>

## What gets sampled?

Live Evals checks individual [inference events](/monitoring/events) with both **input** and **output** text. It skips cache hits, events with missing or blank text, and parent spans that group multiple attempts.

To check whether an event qualifies for sampling or **Evaluate now**, inspect its [event fields](/telemetry#event-envelope). Both currently require an event ID, a timestamp, `span_role` set to `provider_attempt`, and a nonempty `gateway` field.

At **5%**, expect about 50 evaluations per 1,000 eligible events. The actual count varies. Each selected event runs through all monitored rubrics, so you can compare their scores on the same responses.

## Configure sampling

1. Open your project’s **Live Evals → Events** tab. Select **Configure sampling** during setup or the **Sampling** button showing the current percentage.
2. Under **Rubrics to monitor**, choose the rubrics to run.
3. Set **Percentage of eligible events**. Start with **5%** for a sample, use **100%** for every eligible event, or set **0%** to pause automatic sampling and [evaluate events manually](/evaluations/manual-evaluations).
4. If a criterion uses an LLM judge, check that its OpenRouter integration is active.
5. Select **Apply**. Changes apply to new events. Increasing the percentage won’t score past traffic.

::: warning Estimate judge costs before enabling sampling
At 5% sampling, 1,000 eligible events and two different LLM criteria can generate about 100 judge requests. Each request sends the captured input and output to your provider and may incur a charge. Built-in functions make no LLM calls.
:::

## Read scores over time

Open **Live Evals → Events** and choose a time range that includes the original events. The chart at the top plots event time on the horizontal axis and score on the vertical axis. The counts above the plot show how many eligible events were sampled and how many evaluations you started manually.

- **All rubrics** shows a different color for each rubric. Each line averages up to the 10 most recent available scores for that rubric.
- Select a **rubric** or **criterion** under **Scores over time** to see individual events, the rolling average, and reference lines for the minimum, average, and maximum in the selected range.
- When both sources are present, choose **Sampled only** to keep hand-picked cases out of the trend. Use **Manual only** to review those cases separately.

<figure class="workflow-shot">
  <a href="/images/workflows/eval-trend.jpg"><img src="/images/workflows/eval-trend.jpg" alt="Answer quality chart with individual event scores, a 10-event rolling average, and minimum, average, and maximum lines" width="1617" height="266" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>In this seven-day sample, 63 of 70 events have an Answer quality score. Select a point at 25 to investigate a low score even when the rolling average looks steady.</figcaption>
</figure>

For example, if **Factuality** dips, select **Date accuracy** and open a low point. Compare the dates in the source article and the summary with the judge’s explanation. If the range contains more than 5,000 evaluations, narrow it to inspect older results. The chart and coverage use the latest 5,000.

## Inspect an event

The list below the chart shows weighted scores and individual ratings by rubric. If you see a status instead of a score, open the event to check the individual criteria.

| Status | What it means |
| --- | --- |
| **Pending** | Scoring is still in progress. |
| **Not requested** | The project wasn’t monitoring this rubric when it evaluated the event. |
| **Not scorable** | A required rating is unavailable. For example, the captured output may be incomplete. |
| **Failed** | A check failed to run. A company admin can select **Retry** when available. WildEdge blocks retries when the provider may already have charged for the attempt. |

In the event details, compare the captured input and output, inspect the weights, and read any explanations. Expand **Scale and instructions** to see what the judge was asked to do. Choose **Open original event** to investigate timing, model, and trace details in [Events](/monitoring/events).
