---
title: Manual evaluations
description: Run your project’s monitored rubrics on a single inference event, even when automatic sampling is paused.
---

# Manual evaluations

Use **Evaluate now** to check a response someone reported or to test a new rubric before sampling live traffic. WildEdge scores the recorded output using the original input as context. It does not send the request back to the original model.

## Evaluate a single event

1. Open [Observability → Events](/monitoring/events#find-an-event). Select an [eligible inference event](/evaluations/live-evals#what-gets-sampled) with captured input and output.
2. In the event details, select **Evaluate now**. WildEdge queues all rubrics marked **Monitor in Live Evals** for that project. You can do this even at **0%** sampling.
3. Look for **Evaluating** while the checks run. Select **View in Live Evals** to inspect the rubric scores, individual ratings, and explanations.
4. To find the result again, open **Quality → Monitoring** and choose a range that includes the original event’s timestamp. Look for **Manual evaluation**.

<figure class="workflow-shot">
  <a href="/images/workflows/eval-trigger.jpg"><img src="/images/workflows/eval-trigger.jpg" alt="The first Article Summarizer event selected in Events with Evaluate now in its details panel." width="1967" height="354" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>To try this in the <a href="https://wildedge.dev/demo/wildedge-demolabs/news-reader/live-evals?hours=168">News Reader demo</a>, set sampling to 0% and leave only Sticking to the truth selected. Open Events and select the most recent Article Summarizer event.</figcaption>
</figure>

LLM judges send the captured input and output to the configured provider. Each manual check can incur a charge even when automatic sampling is paused.

## Read the result

<figure class="workflow-shot" style="max-width: 400px; margin-inline: auto">
  <a href="/images/workflows/eval-result.jpg"><img src="/images/workflows/eval-result.jpg" alt="Manual evaluation of the library summary. Sticking to the truth scores 0 because the summary reverses the digits in the opening date." width="700" height="1099" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>The article says 12 May and the summary says 21 May. Expand Input to compare the article with the judge’s explanation.</figcaption>
</figure>

## If you can’t start an evaluation

- **Evaluate now is missing.** Only company admins can start evaluations. Check the [event requirements](/evaluations/live-evals#what-gets-sampled), including the captured text and event metadata.
- **Evaluate now is disabled.** Follow **Configure manual evaluations**, select at least one rubric, and check that each LLM judge has an active integration. Leave the sampling rate at **0%** for manual use only. Select **Apply** and return to the event.
- **The event already has a status.** Select **View in Live Evals** to open the result in Monitoring. The event keeps the rubrics used when it was first evaluated.

## Trigger an evaluation through MCP

Connect your [AI agent](/connect-agent) with a company admin’s **Read + Write** token.

1. Use `list_events` to find the event ID and timestamp.
2. Call `get_live_eval_policy` to review the monitored rubrics and get the current revision.
3. Pass the event reference and revision to `evaluate_live_event`. Repeating the request returns the existing evaluation.
4. Use `list_live_scores` with a time range that includes the original event to check the results.
