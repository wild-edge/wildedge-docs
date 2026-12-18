---
title: Live Evals
description: Sample incoming gateway events, monitor rolling rubric scores over time, and inspect the responses behind unusual scores.
---

# Live Evals

Use **Live Evals** to monitor the quality of incoming gateway responses. Choose which [rubrics](/evaluations/rubrics) to run and what percentage of traffic to check. WildEdge scores selected events in the background as traffic arrives.

<figure class="workflow-shot">
  <a href="/images/workflows/eval-overview.jpg"><img src="/images/workflows/eval-overview.jpg" alt="Live Evals showing rolling averages above the event list, with separate columns for Answer quality and Language safety" width="1629" height="867" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>In this demo, WildEdge sampled 300 of 6,000 eligible events. The second response scored 25 for Answer quality and 20 for Language safety. Select a row to see why.</figcaption>
</figure>

## What gets sampled?

The sample is the subset of eligible events WildEdge selects for evaluation. An eligible event records a model call through an [LLM gateway](/llm-gateways) with both **input** and **output** text. Cache hits, requests with missing text, and parent spans that group provider attempts are excluded.

At **5%**, expect about 50 evaluations per 1,000 eligible events. The actual count varies. Each selected event runs through all monitored rubrics, so you can compare their scores on the same responses.

## Configure sampling

1. Open your project’s **Live Evals → Events** tab. Select **Configure sampling** during setup or the **Sampling** button showing the current percentage.
2. Under **Rubrics to monitor**, choose the rubrics to run.
3. Set **Percentage of eligible events**. Start with **5%** for a sample, use **100%** for every eligible event, or set **0%** to pause automatic sampling and [evaluate events manually](/evaluations/manual-evaluations).
4. If any selected criterion uses an LLM, set **Daily LLM judge calls** above zero and check that its integration is active.
5. Select **Apply**. Changes apply to new events. Increasing the percentage won’t score past traffic.

::: warning The daily limit counts calls
One event with two different LLM criteria can use two calls. Your provider can charge for each request. The project limit covers automatic and manual evaluations and resets at midnight UTC. A limit of **0** blocks new LLM calls. Built-in functions use no LLM calls.
:::

## Read scores over time

Open **Live Evals → Events** and choose **6h**, **24h**, **7d**, or **30d**. The chart at the top plots event time on the horizontal axis and score on the vertical axis. The counts above the plot show how many eligible events were sampled and how many evaluations you started manually.

- **All rubrics** shows a different color for each rubric. Each line averages up to the 10 most recent available scores for that rubric.
- Select a **rubric** or **criterion** under **Scores over time** to see individual events, the rolling average, and reference lines for the minimum, average, and maximum in the selected range.
- When both sources are present, choose **Sampled only** to keep hand-picked cases out of the trend. Use **Manual only** to review those cases separately.

<figure class="workflow-shot">
  <a href="/images/workflows/eval-trend.jpg"><img src="/images/workflows/eval-trend.jpg" alt="Answer quality chart with individual event scores, a 10-event rolling average, and minimum, average, and maximum lines" width="1617" height="266" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>In this seven-day sample, 63 of 70 events have an Answer quality score. Select a point at 25 to investigate a low score even when the rolling average looks steady.</figcaption>
</figure>

For example, if **Factuality** dips, select **Date accuracy** and open a low point. Compare the dates in the source article and the summary with the judge’s explanation. If the range contains more than 5,000 evaluations, narrow it to inspect older results. The chart and coverage use the latest 5,000.

## Inspect an event

The list below the chart shows a column for each monitored rubric, with the weighted score and individual ratings. **Pending** means scoring is still in progress. **Not scorable** means a required rating is unavailable.

Select a row to compare the captured input and output, inspect the weights, and read any explanations. Expand **Scale and instructions** to see what the judge was asked to do. Choose **Open original event** to investigate timing, model, and trace details in [Events](/monitoring/events).
