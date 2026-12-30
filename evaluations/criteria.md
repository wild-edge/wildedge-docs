---
title: Criteria
description: Add a project criterion to check a response with a built-in function or ask an LLM judge to rate it against your instructions.
---

# Criteria

A **criterion** asks one question about a response, such as “Does the reopening date match the article?” Define the check in your project and give it a weight when you [create a rubric](/evaluations/rubrics#create-a-rubric).

## How criterion scores combine

In the [library example](/evaluations/overview#how-an-event-gets-a-score), the article says **12 May** and the summary says **21 May**. Each of the six criteria below uses a Boolean scale with **True** preferred. A true rating earns 100/100. A false rating earns 0/100.

<figure class="workflow-shot">
  <a href="/images/evaluation-criteria.svg"><img src="/images/evaluation-criteria.svg" alt="Clarity and Grammar earn full marks for Language quality. Date accuracy fails and Main event passes, giving Factuality 40/100. Valid JSON and Length check earn full marks for Response format." width="688" height="506"></a>
  <figcaption>Only Date accuracy fails. It accounts for 60% of the Factuality score, so the correct description of the main event earns the remaining 40 points.</figcaption>
</figure>

The sentence is clear and grammatical. The output also parses as a JSON object and contains fewer than 1,000 characters. That gives **Language quality** and **Response format** full marks, even though the date is wrong. [See the rubric weights](/evaluations/rubrics).

## Add a criterion

1. Open **Quality → Scoring**, select **Criteria**, then **Add criterion**.
2. Give the criterion a unique **Name** and write **Instructions** describing what to check.
3. Under **Judge**, choose **Built-in functions** or **LLM as judge**. Configure the function or select the integration and model.
4. Set the **Type** and **Preferred** result. Built-in functions always return a Boolean when they can score the event.
5. Select **Add criterion**. The criterion is now available in **Rubrics → New rubric**.

<figure class="workflow-shot" style="max-width: 500px; margin-inline: auto">
  <a href="/images/workflows/eval-criterion.jpg"><img src="/images/workflows/eval-criterion.jpg" alt="Add criterion dialog with date accuracy instructions, an OpenRouter judge model, Boolean scoring, and True preferred" width="980" height="1722" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>Date accuracy checks the reopening date against the article. The demo simulates ratings. In your project, the selected model receives the input and output.</figcaption>
</figure>

The judge, instructions, and scale belong to the criterion. To change one of them, create a new criterion. Set the weight when you create the rubric.

## Built-in functions

Use a built-in function when you can specify an exact rule. These checks run without an LLM integration. The instructions document the rule for your team. The function and its settings determine the result.

| Function | When it returns true |
| --- | --- |
| **Output complete** | The model reports a stop reason other than the token limit (`length`). |
| **Valid JSON** | The output parses as a JSON object or array. |
| **JSON schema check** | The output parses as JSON and matches the supplied schema. |
| **Length check** | The output contains fewer than 1,000 characters. |
| **Latency budget** | The recorded duration is at or below your limit in milliseconds. |

For a summary endpoint, even `{"title":"Library news"}` passes **Valid JSON**. To require a nonempty `summary` string, choose **JSON schema check** and paste this into **JSON Schema (Draft 2020-12)**.

```json
{
  "type": "object",
  "required": ["summary"],
  "properties": {
    "summary": { "type": "string", "minLength": 1 }
  }
}
```

Use a self-contained schema. The editor rejects references such as `$ref`, regular expressions such as `pattern` and `patternProperties`, and asynchronous schemas.

Set **Preferred** to **True** to reward a match. If a check needs metadata the event lacks, such as a stop reason, the result is **Not scorable**.

## LLM as judge

Use an LLM for questions that depend on meaning, such as factuality, vulgarity, or language style. In company **Settings → LLM integrations**, use **Add integration** to connect OpenRouter if needed. When creating the criterion, choose an active **LLM integration** and the **Model** that will judge the response. The list includes only models that support structured outputs.

::: warning Provider charges and data sharing
WildEdge sends the captured input and output to your selected provider. Each judging request can incur additional LLM charges. [Start with a low sampling rate](/evaluations/live-evals#configure-sampling) to control the number of requests.
:::

Your instructions and scale form part of the judge’s system prompt. WildEdge sends the input and output separately and asks for a rating with a short explanation grounded in the event. If the captured input or output appears truncated, WildEdge skips the LLM call and marks the result **Not scorable**.

| Type | Example | Preferred result |
| --- | --- | --- |
| **Boolean** | Does the reopening date match the article? | True |
| **Numeric** | How vulgar is the wording, from 0 to 10? | Lower |
| **Ordinal** | Is the tone too casual, appropriate, or too formal? Enter the labels in order, one per line. | Appropriate |

### Example instructions for factuality

For the **Date accuracy** criterion in the **Factuality** rubric, set the type to **Boolean** and the preferred result to **True**. Give the judge a specific fact to check.

> Compare the reopening date with the article. Return true only if the dates match. Explain any discrepancy.

Here’s how the judge would apply these instructions to a request for a library newsletter.

**Input**

> Summarize the following article in one sentence. Return a JSON object with a `summary` field.
>
> The library closed for repairs in April. It reopens on 12 May.

**Output**

```json
{"summary":"The library reopens on 21 May."}
```

**Date accuracy** earns **0/100**. The judge returns **False** and explains the discrepancy.

> The summary says the library reopens on 21 May, but the article says 12 May.

This check measures agreement with the supplied article. It cannot establish whether the article itself is accurate. [See how the date error affects the rubric score](/evaluations/overview#how-an-event-gets-a-score).

## Archive or restore a criterion

In **Quality → Scoring → Criteria**, select **Archive** and confirm. If an active rubric uses the criterion, [archive that rubric](/evaluations/rubrics#archive-or-restore-a-rubric) first. This applies even if monitoring is off.

<figure class="workflow-shot" style="max-width: 385px; margin-inline: auto">
  <a href="/images/workflows/eval-criteria.jpg"><img src="/images/workflows/eval-criteria.jpg" alt="The Supported by the article criterion with Archive disabled because Sticking to the truth uses it." width="630" height="697" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>The message below Archive identifies the rubric that still uses this criterion.</figcaption>
</figure>

Archived criteria keep their past ratings. To use one again, choose **Show archived** and select **Unarchive**.
