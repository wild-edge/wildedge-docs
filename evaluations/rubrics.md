---
title: Rubrics
description: Group project criteria into rubrics, assign weights, and see how individual ratings contribute to each score.
---

# Rubrics

A **rubric** combines a set of [criteria](/evaluations/criteria) into one score. Each criterion has a weight that determines how much it counts.

Suppose you ask a model to summarize a library announcement in JSON. The announcement says the library reopens on **12 May**, but the summary says **21 May**.

You can use three rubrics to score the same response.

- **Language quality** - Is the summary clear and grammatically correct?
- **Factuality** - Does it describe the right event and give the correct date?
- **Response format** - Is the output valid JSON under 1,000 characters?

Each rubric gives you a separate score. The wrong date lowers **Factuality** without affecting **Language quality** or **Response format**.

<figure class="workflow-shot">
  <a href="/images/evaluation-rubrics.svg"><img src="/images/evaluation-rubrics.svg" alt="Language quality gives Clarity and Grammar 50% each. Factuality gives Date accuracy 60% and Main event 40%. Response format gives Valid JSON 60% and Length check 40%." width="688" height="452"></a>
  <figcaption>Each rubric has its own set of criteria. The effective weights within each rubric add up to 100%.</figcaption>
</figure>

[See how the criteria score the library summary](/evaluations/criteria#how-criterion-scores-combine).

## Create a rubric

1. Open **Quality → Scoring**. On the **Rubrics** tab, select **New rubric** and enter a unique name.
2. Select criteria from **Project criteria**. Use **Add criterion** if you need another check.
3. Drag each slider or enter a weight from 0 to 1. At least one weight must be greater than zero. Review the **Effective weight** beside each check.
4. Select **Save rubric**. The set of criteria is now fixed.
5. Select **Monitor in Live Evals** for the rubrics you want to run. You can also select them when you [configure sampling](/evaluations/live-evals#configure-sampling).

<figure class="workflow-shot" style="max-width: 540px; margin-inline: auto">
  <a href="/images/workflows/eval-weights.jpg"><img src="/images/workflows/eval-weights.jpg" alt="Adjust weights for Factuality with sliders and numeric fields for Date accuracy and Main event" width="980" height="798" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>In this Factuality rubric, Date accuracy carries more weight than Main event because readers need to know when to visit the library.</figcaption>
</figure>

## How weights work

The effective weight is the weight you entered divided by the sum of all weights in the rubric. In the example above, the weights add up to 1.5, so Date accuracy accounts for 0.9 ÷ 1.5 = 60% of the Factuality score.

| Criterion | Weight | Effective weight | Score | Points |
| --- | ---: | ---: | ---: | ---: |
| Date accuracy | 0.9 | 60% | 0 | 0 |
| Main event | 0.6 | 40% | 100 | 40 |
| **Factuality** | **1.5** | **100%** | | **40/100** |

WildEdge converts each rating to a 0-100 score, with higher scores closer to the preferred result. For example, a vulgarity rating of 8 on a 0-10 scale becomes 20/100 when **Lower** is preferred. Each score contributes its effective share to the total.

A missing rating for a criterion with a positive weight leaves the rubric score unavailable. A zero-weight criterion still runs and can incur LLM charges, but contributes no points.

## Adjust weights

Open **Rubrics → Adjust weights**, update the values, and select **Save weights**. WildEdge recalculates historical scores using the original ratings without calling the judges again. To add or remove a criterion, create a new rubric.

## Archive or restore a rubric

To stop scoring new events but keep the rubric in the active list, clear **Monitor in Live Evals**. To remove it from the active list, open **Quality → Scoring → Rubrics** and select **Archive** or **Archive and stop monitoring**. Archiving the last monitored rubric sets sampling to **0%**.

<figure class="workflow-shot">
  <a href="/images/workflows/eval-rubrics.jpg"><img src="/images/workflows/eval-rubrics.jpg" alt="The Rubrics tab with three monitored rubrics, their weights, the Show active filter, and the archive controls." width="2160" height="1205" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>In the <a href="https://wildedge.dev/demo/wildedge-demolabs/news-reader/live-evals?hours=168&amp;tab=rubrics">News Reader demo</a>, Language style gives Grammar and Word choice equal weight. Each rubric has its own monitoring checkbox and archive action.</figcaption>
</figure>

Archived rubrics disappear from the chart and score columns. Open a previously evaluated event to see its past scores.

To restore a rubric, choose **Show archived** and select **Unarchive**. Restore any [archived criteria](/evaluations/criteria#archive-or-restore-a-criterion) it uses first. Turn **Monitor in Live Evals** back on and check the [sampling rate](/evaluations/live-evals#configure-sampling).
