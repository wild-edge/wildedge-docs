---
title: Evaluations
description: Score model outputs with project criteria and weighted rubrics. Evaluate one inference event or sample incoming events.
---

# Evaluations

In projects with Live Evals enabled, open **Quality → Monitoring** to review scored responses. Open **Quality → Scoring** to define how to judge them. Choose the [criteria](/evaluations/criteria) you care about and group them into [rubrics](/evaluations/rubrics). WildEdge automatically scores each selected response against those criteria and gives you a score from 0 to 100 for each rubric.

With [Live Evals](/evaluations/live-evals), you choose what percentage of incoming events to evaluate. At **5%** sampling, WildEdge scores about 50 out of every 1,000 eligible events. You can track quality trends without evaluating every request.

[Watch WildEdge Live Evals on YouTube](https://www.youtube.com/watch?v=ATa1f8nCDHY) or [try the News Reader demo](https://wildedge.dev/demo/wildedge-demolabs/news-reader/live-evals?hours=168). Open the library summary that scored 0 for **Sticking to the truth**. Compare the date in the article with the date in the on-device model’s summary. The demo uses simulated ratings and makes no model calls.

## What does a criterion check?

An [inference event](/monitoring/events) can record the **input** sent to a model and the **output** it returned. A criterion checks one aspect of the event. For example, a format check needs only the output, while a factuality check compares a summary with the original text.

[Live Evals](/evaluations/live-evals#what-gets-sampled) requires both fields even when a check uses only one. If you use an [LLM judge](/evaluations/criteria#llm-as-judge), WildEdge sends both fields to the provider.

### Sentiment analysis

Use the output alone to classify the tone of the response as **positive**, **neutral**, or **negative**.

- **Output** - “That is a lovely image.”
- **Rating** - **Positive**. The word “lovely” expresses approval.

### Sticking to the facts

Compare the summary with the original announcement. The judge needs the input to verify the date and the invitation.

- **Input** - “Summarize this announcement. The library’s grand opening is on 21 May 2026. VIP guests are invited.”
- **Output** - “The library opens on 21.05.2026. VIPs are invited.”
- **Rating** - **Pass**. The date appears in a different format, but it still means 21 May 2026. The summary also preserves the invitation.

### JSON validity

Use the [**Valid JSON** built-in function](/evaluations/criteria#built-in-functions) to check whether the response parses as a JSON object or array.

- **Output** - `{"summary":"The library opens on 21 May 2026."}`
- **Rating** - **Pass**. The response is a valid JSON object.

A trailing comma would make the same response fail, as in `{"summary":"The library opens on 21 May 2026.",}`.

## How an event gets a score

Now consider a different announcement. The library is **reopening** after repairs. This time the model changes the date itself.

**Input**

> Summarize the following article in one sentence. Return a JSON object with a `summary` field.
>
> The library closed for repairs in April. It reopens on 12 May.

**Output**

```json
{"summary":"The library reopens on 21 May."}
```

Three rubrics score the same response independently. A summary can be easy to read and arrive in the right format while getting a key fact wrong.

<div class="we-map-fit">
<div class="we-map we-evaluation" role="figure" aria-label="The library summary scores 100 for Language quality, 40 for Factuality, and 100 for Response format. Only the reopening date is wrong.">
<div class="we-step"><span>01</span> Event</div>
<a class="we-node we-node-core" href="/monitoring/events.html#inspect-the-selected-event"><strong>Library reopening</strong><span>Input · The article says 12 May.</span><span>Output · The summary says 21 May.</span></a>
<div></div>
<div class="we-fan" aria-hidden="true"><i></i><i></i><i></i></div>
<div class="we-step"><span>02</span> Rubrics</div>
<div class="we-row we-row-3">
<a class="we-node" href="/evaluations/criteria.html#how-criterion-scores-combine"><strong>Language quality</strong><strong>100/100</strong><span>Clarity · Pass</span><span>Grammar · Pass</span></a>
<a class="we-node" href="/evaluations/rubrics.html#how-weights-work"><strong>Factuality</strong><strong>40/100</strong><span>Date accuracy · Fail</span><span>Main event · Pass</span></a>
<a class="we-node" href="/evaluations/criteria.html#built-in-functions"><strong>Response format</strong><strong>100/100</strong><span>Valid JSON · Pass</span><span>Length check · Pass</span></a>
</div>
</div>
</div>

### Why Factuality scored 40/100

The **Main event** check asks what happened and to whom. The summary correctly says the library is reopening, so it earns **40 of 40 points**.

The **Date accuracy** check compares the reopening date with the source article. The judge returns **False**, worth **0 of 60 points**, and can explain why.

> The article says the library reopens on 12 May. The summary says 21 May, nine days later. A reader relying on the summary would get the reopening date wrong.

The wrong date affects only **Factuality**. The sentence is clear and grammatical, and the response is a valid JSON object under 1,000 characters. **Language quality** and **Response format** therefore each score **100/100**.

In [Monitoring](/evaluations/live-evals#inspect-an-event), select the event to read the judge’s explanation alongside the original input and output.

## Start with one event

1. [Add project criteria](/evaluations/criteria) for the checks you care about.
2. [Create a rubric](/evaluations/rubrics) and choose how much each check counts.
3. [Evaluate one event manually](/evaluations/manual-evaluations) to see whether the ratings match your expectations.
4. [Set up Live Evals](/evaluations/live-evals) to sample new events and watch scores over time.

Company admins configure evaluations and can trigger them manually. Project members can inspect results.
