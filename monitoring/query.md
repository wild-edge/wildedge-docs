---
title: Query
description: Explore inference traffic with the visual Builder or write SQL for custom analysis.
---

# Query <a class="we-demo-button" href="https://wildedge.dev/demo/wildedge-demolabs/car-classifier/analytics?hours=168" aria-label="Open Builder in the demo">See Demo</a>

In your workspace, open **Observability → Dashboards** and choose a dashboard. Select **Edit → Add panel → Build new chart** to open Analytics. On an empty dashboard, start with **Add panel**. Choose **Builder** for common aggregations or **SQL** for custom calculations.

## Build a query visually

In your workspace, set the time range to **7d**. Choose **Event count**, group by **Time**, split by **Model name**, and add the **Event type → inference** filter. Run the query, then select **Bar** and **Stack**. The height of each bar shows total traffic for that bucket, and the colored segments show the contribution from each model.

<figure class="workflow-shot">
  <a href="/images/workflows/query-builder.jpg"><img src="/images/workflows/query-builder.jpg" alt="The Car Classifier demo shows the Inference volume sample in Builder with event count grouped by time." width="2160" height="1895"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>The read-only demo opens a prepared result. Select Bar to compare event counts over time.</figcaption>
</figure>

## Write or generate SQL

Use **SQL** to choose an explicit bucket size or write custom aggregations. This query returns one row per day and model. For a stacked bar chart, use **day** on the X axis, **inferences** on the Y axis, and **model_name** as the series.

If your company has configured **AI Assistant**, enter “Count inference events by day and model for the selected time range,” then select **Generate**. Review the draft SQL before running it.

<figure class="workflow-shot">
  <a href="/images/workflows/query-sql.jpg"><img src="/images/workflows/query-sql.jpg" alt="The SQL editor with a query for daily inference counts grouped by model." width="2160" height="1325"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>You can edit the example in the demo. Run it in your workspace to see results.</figcaption>
</figure>

```sql
SELECT DATE_TRUNC('day', event_timestamp) AS day,
       model_name, COUNT(*) AS inferences
FROM events
WHERE event_type = 'inference'
GROUP BY 1, 2
ORDER BY 1, 2;
```

[Open the SQL editor in the demo](https://wildedge.dev/demo/wildedge-demolabs/car-classifier/analytics?mode=sql&hours=168).

## Query inference latency

In the Analytics editor, select **SQL**, choose a time range, and run the query below. It returns p95 inference duration in milliseconds and the number of calls with a recorded duration for each model. Use the call count to see how much traffic each percentile represents.

```sql
SELECT model_name,
       quantile_cont(duration_ms, 0.95) AS p95_ms,
       count(*) AS calls
FROM events
WHERE event_type = 'inference' AND duration_ms IS NOT NULL
GROUP BY model_name
ORDER BY p95_ms DESC;
```

Select **Table** to compare latency and call count side by side. Save the result as a chart to reuse it in a dashboard.

## Query cost {#cost-columns}

Two columns price cloud API calls in US dollars:

| Column | Value |
| --- | --- |
| `cost_usd` | The cost a gateway reported, when it is in USD. Otherwise the estimate. |
| `estimated_cost_usd` | Always the estimate: token counts times the model's current list price, with cached input and cache writes priced separately. |

Both are empty for on-device models, for models without a known list price, and for calls that reported no tokens. This query returns the cost of each model's calls and the share of calls it could price:

```sql
SELECT model_name,
       sum(cost_usd) AS cost_usd,
       count(cost_usd) / count(*) AS priced_share
FROM events
WHERE event_type = 'inference'
GROUP BY model_name
ORDER BY cost_usd DESC NULLS LAST;
```

The estimate uses list prices, so discounts, batch pricing, and free tiers are not included.

To chart cost without SQL, choose **Cost (USD)** in the [query builder](#build-a-query-visually). It sums `cost_usd`, and you can add the chart to a dashboard like any other query.

[Explore Dashboards](/monitoring/dashboards) · [Look up telemetry fields](/telemetry)
