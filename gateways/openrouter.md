---
title: Set up OpenRouter
description: Send model calls from OpenRouter to WildEdge with Broadcast.
---

# Set up OpenRouter <Badge type="tip" text="Beta" />

OpenRouter sends traces with its Broadcast feature. You set it up in the OpenRouter dashboard. Your app doesn't change.

## 1. Find your project secret

<!--@include: ../parts/project-secret.md-->

## 2. Add WildEdge as a Broadcast destination

1. In OpenRouter, open **Settings → Observability** and turn on **Enable Broadcast**.
2. Edit the **OpenTelemetry Collector** destination.
3. Set **Endpoint** to the full traces URL:

   ```text
   https://ingest.wildedge.dev/api/otlp/v1/traces
   ```

4. Set **Headers** to:

   ```json
   {"X-Project-Secret": "<secret>"}
   ```

5. Turn on **Privacy Mode**. Without it, exports can include the full prompt and response. WildEdge stores truncated summaries. WildEdge also rejects exports over 2 MB.
6. Select **Test Connection**, then save. The test doesn't create an event.

## 3. Verify your first event

Send one request through OpenRouter with the API key you use in your app. Open **Events** in WildEdge. Events appear within a few minutes, one inference event for that request.

## Name the agent

OpenRouter doesn't know which agent in your app sent a request. To group calls by agent in WildEdge, add `agent_id`, `agent_name` or both to the request's `trace` object:

```json
{
  "model": "openai/gpt-4o-mini",
  "messages": [{"role": "user", "content": "What's the weather in Riga?"}],
  "trace": {"agent_id": "weather-agent", "agent_name": "Weather agent"}
}
```

With the OpenAI Python SDK, pass it in `extra_body`:

```python
client.chat.completions.create(
    model="openai/gpt-4o-mini",
    messages=messages,
    extra_body={"trace": {"agent_id": "weather-agent", "agent_name": "Weather agent"}},
)
```

- `agent_id` becomes the event's agent. Without it, `agent_name` is used.
- Use a short, readable ID that stays the same for every call the agent makes, such as `weather-agent`. WildEdge shows it and filters by it. A new ID per run shows each run as a separate agent, and a version in the ID starts a new agent with each release.
- Set it on each request. OpenRouter doesn't carry it from one request to the next.
- Keys in OpenAI's top-level `metadata` field aren't read as the agent. Use `trace`.
- `trace.trace_name` names the trace in OpenRouter. WildEdge doesn't read it as the agent.
- `session_id` and `user` aren't stored yet.

## What you get

- `gateway` and `model_provider` are both `openrouter`, because OpenRouter is the API you call and pay. The provider that served the call, for example `azure`, isn't a column yet.
- `model_name` is OpenRouter's model ID, for example `openai/gpt-4o-mini`.
- `reported_cost_amount` is what OpenRouter charged, in USD, so `reported_cost_is_estimated` is `false`. A stream your app cancels is charged, and its event is marked as failed.
- `request_id` is OpenRouter's generation ID, the one shown in its activity log.
- `agent_id` is the agent you name in the request's `trace` object. See [Name the agent](#name-the-agent).
- Time to first token is recorded on every call, streamed or not. It's how long the model took to start answering, measured by OpenRouter.

See [Query gateway events](/llm-gateways#query-gateway-events) for the columns and an example query.

## Known limitations

- **Fallbacks.** WildEdge records one event per OpenRouter request. Earlier attempts aren't shown separately.
- **Unknown models.** OpenRouter sends no trace when it rejects a request with an unknown model ID.

## Retries

OpenRouter retries failed deliveries from a queue. It doesn't document for how long.

## Troubleshooting

OpenRouter saves a destination only after **Test Connection** passes. If it fails, check that the endpoint ends in `/v1/traces` and that the header is valid JSON. See [status codes](/setup/otlp-troubleshooting) for what each HTTP status means.

## Next

- [Investigate events and traces](/investigate), or [connect your AI agent](/connect-agent) to do it for you.
- If your app also exports telemetry, see [SDK and gateway together](/setup/sdk-and-gateway).
