---
title: Live Evals
description: Sample incoming inference events, track rubric scores over time, and inspect the model outputs behind unusual scores.
---

# Live Evals

Open **Quality → Monitoring** to see how Live Evals scores model outputs as events arrive. Choose which [rubrics](/evaluations/rubrics) to run and what percentage of eligible events to sample. WildEdge scores each selected event in the background.

<figure class="workflow-shot">
  <a href="/images/workflows/eval-overview.jpg"><img src="/images/workflows/eval-overview.jpg" alt="News Reader scores for four article summaries. The first library summary scores 100 for format and style but 0 for factual accuracy." width="2160" height="1250" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>The first summary in the <a href="https://wildedge.dev/demo/wildedge-demolabs/news-reader/live-evals?hours=168">News Reader demo</a> reads well and uses the right format, but it changes the library opening date. Select the row to see why it scored 0 for Sticking to the truth.</figcaption>
</figure>

## What gets sampled?

Live Evals checks individual [inference events](/monitoring/events) with both **input** and **output** text. It skips cache hits, events with missing or blank text, and parent spans that group multiple attempts.

To check whether an event qualifies for sampling or **Evaluate now**, inspect its [event fields](/telemetry#event-envelope). Both currently require an event ID, a timestamp, `span_role` set to `provider_attempt`, and a nonempty `gateway` field.

At **5%**, expect about 50 evaluations per 1,000 eligible events. The actual count varies. Each selected event runs through all monitored rubrics, so you can compare their scores on the same responses.

## Configure sampling

1. Open **Quality → Monitoring**. The **Events** tab opens by default. Select **Configure sampling** during setup or the **Sampling** button showing the current percentage.
2. Under **Rubrics to monitor**, choose the rubrics to run.
3. Set **Percentage of eligible events**. Start with **5%** for a sample, use **100%** for every eligible event, or set **0%** to pause automatic sampling and [evaluate events manually](/evaluations/manual-evaluations).
4. If a criterion uses an LLM judge, check that its OpenRouter integration is active.
5. Select **Apply**. Changes apply to new events. Increasing the percentage won’t score past traffic.

<figure class="workflow-shot" style="max-width: 460px; margin-inline: auto">
  <a href="/images/workflows/eval-sampling.jpg"><img src="/images/workflows/eval-sampling.jpg" alt="Configure sampling with all three News Reader rubrics selected and sampling set to 100%." width="805" height="865" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>News Reader evaluates all four eligible events. The demo resamples the same events when you change the percentage. In your project, changes apply to new events.</figcaption>
</figure>

::: warning Consider additional LLM judge costs before enabling sampling
When you use an LLM as a judge, WildEdge sends the captured input and output to your provider for each judging request. Your provider may charge for each request in addition to the original model call.

For example, at 5% sampling, WildEdge selects about 50 of every 1,000 eligible events. Two different LLM criteria per event can generate about 100 additional requests. Built-in functions make no LLM calls.
:::

## Read scores over time

Open **Quality → Monitoring** and choose a time range that includes the original events. The chart at the top plots event time on the horizontal axis and score on the vertical axis. The counts above the plot show how many eligible events were sampled and how many evaluations you started manually.

- **All rubrics** shows a different color for each rubric. Each line averages up to the 10 most recent available scores for that rubric.
- Select a **rubric** or **criterion** under **Scores over time** to see individual events, the rolling average, and reference lines for the minimum, average, and maximum in the selected range.
- When both sources are present, choose **Sampled only** to keep hand-picked cases out of the trend. Use **Manual only** to review those cases separately.

<figure class="workflow-shot">
  <a href="/images/workflows/eval-trend.jpg"><img src="/images/workflows/eval-trend.jpg" alt="Language style scores for four summaries, ranging from 55 to 100 with an average of 82.5." width="1946" height="282" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>Select the point at 55 to see which grammar and word choice issues lowered the score.</figcaption>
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
