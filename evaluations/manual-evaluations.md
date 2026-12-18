---
title: Manual evaluations
description: Run the monitored rubrics on one recorded gateway response from Events, even when automatic sampling is paused.
---

# Manual evaluations

Use **Evaluate now** to check a response someone reported or to test a new rubric before sampling live traffic. WildEdge scores the recorded output using the original input as context. It does not send the request back to the original model.

## Evaluate a single event

1. Open the project’s main [Events](/monitoring/events#find-an-event) page. Select a gateway inference with captured input and output.
2. In the event details, select **Evaluate now**. WildEdge queues all rubrics marked **Monitor in Live Evals** for that project. You can do this even at **0%** sampling.
3. Look for **Evaluating** while the checks run. Select **View in Live Evals** to inspect the rubric scores, individual ratings, and explanations.
4. To find the result again, open **Live Evals → Events** and choose a range that includes the original event’s timestamp. Look for **Manual evaluation**.

<figure class="workflow-shot">
  <a href="/images/workflows/eval-trigger.jpg"><img src="/images/workflows/eval-trigger.jpg" alt="Events list with the second inference selected and Evaluate now at the top of the details panel" width="1623" height="234" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>In the demo, the first event already has an Evaluated badge. Select the second event to see Evaluate now in the side panel.</figcaption>
</figure>

LLM judges send the captured text to the configured provider and can incur charges. The same [daily call limit](/evaluations/live-evals#configure-sampling) applies as for automatic sampling.

## Read the result

<figure class="workflow-shot" style="max-width: 400px; margin-inline: auto">
  <a href="/images/workflows/eval-result.jpg"><img src="/images/workflows/eval-result.jpg" alt="Manual evaluation showing two rubric scores, the judge’s explanations, and the original question and response about a late package" width="618" height="1346" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>The reply passed Output complete but offered no help. The judge also flagged an insult, giving the response a vulgarity rating of 8/10 and a Language safety score of 20/100.</figcaption>
</figure>

## If you can’t start an evaluation

- **Evaluate now is missing.** Only company admins can start evaluations. Check that the selected row represents a provider call with both input and output text. Cache hits are ineligible.
- **Evaluate now is disabled.** Follow **Configure manual evaluations**, select at least one rubric, and check the integration and daily limit for any LLM judges. Leave the sampling rate at **0%** for manual use only. Select **Apply** and return to the event.
- **The event already has a status.** Open the existing evaluation in Live Evals. The event keeps the rubrics used when it was first evaluated.

## Trigger an evaluation through MCP

A [connected AI agent](/connect-agent) with write access can use `list_events` to find the event ID and timestamp, then `get_live_eval_policy` to read the current revision and monitored rubrics. Pass the event reference and revision to `evaluate_live_event`. Use `list_live_scores` to check the results.
