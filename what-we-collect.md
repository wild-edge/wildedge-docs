---
title: Troubleshooting guide
description: Choose telemetry for investigating failures, latency, cost, device issues, and model changes.
---

# Troubleshooting guide

Use this page to identify which telemetry can help explain a problem. See [Telemetry reference](/telemetry) for event and field definitions and [Integration coverage](/integration-coverage) for collection behavior. Open **Events** in your project or [connect your AI agent](/connect-agent) to inspect it.

Field availability depends on the SDK, integration, runtime, and provider. The fields below describe supported signals, not a guarantee that every event contains them. A missing value means unknown, not zero.

## Start with the symptom

| Problem | Inspect |
| --- | --- |
| Calls fail or time out | [Failures](#failures) |
| Responses are slow | [Latency](#latency) |
| Token use or cost increases | [Usage and cost](#usage-and-cost) |
| Only some devices struggle | [Device performance](#device-performance) |
| Results change after a release | [Model behavior](#model-behavior) |
| A multi-step run fails | [Runs and traces](#runs-and-traces) |
| You need the original example | [Captured content](#captured-content) |

## Failures

**Applies to:** WildEdge SDK integrations, direct OpenTelemetry traces and gateway exports.

Start with the failed inference or error event. Compare the error code, model, and elapsed time before opening the surrounding run.

| Signal | Use it to check |
| --- | --- |
| `success`, `error_code` | Which calls failed and how failures are classified |
| `http_status`, `provider_error_code` | Whether a remote provider rejected the request |
| `duration_ms` | Whether failure was immediate or followed a long wait |
| `error_message`, `stack_trace_hash` | Error details and repeated failures, when supplied |
| `related_event_id` | The event linked to an SDK error |

WildEdge SDK integrations can report inference failures and separate error events. Direct OpenTelemetry traces record failures on inference events and map recognized Python OpenAI and Anthropic exceptions to error codes. WildEdge skips OpenTelemetry exception messages and stack traces. Gateways report the failures they export. For example, [OpenRouter](/gateways/openrouter#known-limitations) sends no trace for an unknown model ID.

Error text can contain content from your code or a provider. Review what your integration sends before treating error messages as content-free telemetry.

## Latency

**Applies to:** llama.cpp, MLX, Transformers, remote model APIs, and gateway calls.

Separate total call duration from the delay before output starts. For local models, inspect load time and hardware state as well.

| Signal | Use it to check |
| --- | --- |
| `duration_ms` | Total inference duration |
| `time_to_first_token_ms` | Delay before generation starts |
| `tokens_out`, `tokens_per_second` | Output size and generation throughput |
| `model_load` duration | Model startup overhead |
| Span durations | Time spent in tools, retrieval, or other application work |

SDK integrations supply timing supported by the runtime or provider. Gateways supply exported call timing. OpenRouter reports time to first token for streamed and non-streamed calls.

Compare calls with similar models, input sizes, and output sizes. Longer output can increase total duration without indicating slower generation.

## Usage and cost

**Applies to:** every cloud API call that reports tokens, from a WildEdge SDK, OpenTelemetry or a gateway. LiteLLM, OpenRouter, and Bifrost can also report their own cost.

Compare usage by requested model and the model that served the call. Check missing prices before interpreting totals.

| Signal | Use it to check |
| --- | --- |
| `tokens_in`, `tokens_out` | Input and output token use |
| `cached_input_tokens`, `reasoning_tokens_out` | Cached input and reasoning usage, when reported |
| `requested_model_id`, `model_name`, `model_provider` | Gateway routing and model selection |
| `reported_cost_amount`, `reported_cost_currency` | Gateway-reported cost |
| `reported_cost_is_estimated` | Whether that cost is an estimate |
| `cost_usd`, `estimated_cost_usd` | Cost in USD: the gateway's reported cost when it is in USD, otherwise an estimate from tokens and list prices |
| `request_id` | Related gateway attempts, where supported |

WildEdge estimates the cost of each cloud API call from its tokens and the model's list price, and shows it on the [Overview](/monitoring/overview#estimated-cost) and model pages. The `reported_cost_*` fields come from gateway exports: LiteLLM and Bifrost report estimated prices, and OpenRouter reports the amount charged. Missing cost does not mean a free call. [Gateway fields and query examples](/llm-gateways#query-gateway-events) cover these differences.

If the gateway exports a model call, exclude that call from app telemetry. See [SDK and gateway together](/setup/sdk-and-gateway).

## Device performance

**Applies to:** Core ML, TensorFlow Lite, ONNX Runtime, and other SDK-tracked local runtimes.

Compare device models first. Accelerator values identify execution targets such as CPU or GPU. They do not necessarily identify a chipset or prove that its NPU was used.

Filter by device, app version, and model version. Compare affected devices with devices running the same model successfully.

| Signal | Use it to check |
| --- | --- |
| Device model, OS version, app version | Whether the issue is limited to a device class or release |
| Thermal state and CPU frequency | Whether heat or throttling coincides with slower calls |
| Available memory | Whether memory pressure coincides with failures |
| `accelerator_actual` | Which accelerator ran the inference |
| Model load and unload events | Startup overhead and model eviction |
| Requested and actual accelerator | Differences between configuration and reported execution |

These signals require SDK instrumentation and platform support. Gateway exports do not describe the calling device's hardware. A missing accelerator value does not prove the requested accelerator was used.

## Model behavior

**Applies to:** ONNX Runtime, Transformers, Core ML, and other integrations that supply model and prediction metadata.

Compare the same task across model versions, app releases, runtimes, and device classes. Use feedback and captured examples to assess whether a change improved results.

| Signal | Use it to check |
| --- | --- |
| Model name, version, format, quantization | Which model configuration changed |
| `resolved_model_id`, `system_fingerprint`, `service_tier` | Provider metadata returned for an SDK-tracked API call |
| Classification labels, confidence, bounding boxes | Changes in predictions, where supplied |
| Image brightness, audio quality, text length and language | Changes in input measurements, where supplied |
| Generation settings and stop reason | Changes in generation configuration or completion behavior |
| Feedback linked to an inference | User acceptance, rejection, or edits |

SDK support varies by integration. Some values require manual tracking. Gateway exports provide call metadata and usage, not the same prediction, input-quality, or feedback signals as SDK instrumentation.

Confidence and input statistics help locate changes. They do not establish whether a prediction was correct. Inspect feedback or examples before drawing that conclusion.

## Runs and traces

Start with one failed or slow event, then follow its run or trace to inspect preceding steps.

| Signal | Use it to check |
| --- | --- |
| `trace_id`, `span_id`, `parent_span_id` | Parent and child relationships |
| `run_id`, `agent_id` | Events associated with an agent run |
| Span name, kind, duration, status | Which application step failed or took time |
| `conversation_id`, `step_index` | Conversation or execution position, when supplied |

Run and trace relationships depend on the context passed between steps. WildEdge groups agent, workflow, tool and retrieval spans from direct OpenTelemetry exports by trace ID.

[Investigate events and traces](/investigate) provides prompts for a first investigation.

## Captured content

Measurements can identify a problem without showing the original input or output. To inspect an example, check whether content was explicitly supplied or capture was enabled for that integration.

| Content | How it reaches WildEdge |
| --- | --- |
| Input or output files | Attachments uploaded separately and referenced by an inference event |
| Span input and output previews | Optional `input_summary` and `output_summary` |
| Custom context | Values supplied in `attributes` |
| Error details | Error messages supplied by your code or integration |

Capture in WildEdge SDKs is opt-in. Follow your SDK guide to configure capture or supply attachments. Support and upload limits depend on the integration and project configuration.

For direct OpenTelemetry traces, WildEdge extracts text from exported GenAI messages and stores truncated summaries. Some libraries capture text by default. Check your [OpenTelemetry capture settings](/setup/opentelemetry#before-you-start) before exporting.

WildEdge keeps prompt and response text from gateway traces as event summaries, when the gateway exports it. LiteLLM leaves it out by default, Bifrost with `disable_content_logging`, and OpenRouter in Privacy Mode.

Review summaries, attributes, error messages, and attachments for sensitive content. Disabling attachments does not remove content supplied in other fields.

## Ingest redaction

WildEdge automatically redacts supported fields in SDK and OpenTelemetry events after receiving them and before storing them. Trace details and downstream exports show the redacted values. For example, an email address in an error message appears as `[email]`.

| Field | What WildEdge keeps |
| --- | --- |
| Inference and span input and output summaries, error messages, and event and span text attributes | The surrounding text, with placeholders for detected email addresses, phone numbers, payment card numbers, IP addresses, and recognized credentials such as bearer tokens and private keys. |
| Attributes with known sensitive keys, such as `user_email` or `ssn` | The attribute is removed. |
| Model download URL | The scheme, host, and optional port. WildEdge removes credentials, paths, query strings, and fragments. If it cannot extract an origin, it stores `[url]`. |

Pattern matching can miss names, postal addresses, and unrecognized identifiers or secrets. Coverage is limited to the fields above. Filter custom JSON, attachment contents, and other application-supplied values before sending them. To keep sensitive values within your environment, filter in your application or OpenTelemetry Collector, or leave content capture off. Redaction applies to newly received events. Historical events retain their existing values.

## Missing events or fields

1. Confirm that events are going to the intended project.
2. Check that your SDK integration, OpenTelemetry instrumentation or gateway exports the signal you need.
3. Run one inference and find its event before expanding the time range.
4. Check exporter or SDK logs if the event does not arrive.

For connection checks, see [WildEdge SDK setup](/setup/sdk) or [Troubleshoot OTLP exports](/setup/otlp-troubleshooting). Use the [API reference](https://app.wildedge.dev/api/docs) for endpoint schemas.

## Next

- [Investigate events and traces](/investigate) with these fields.
- [Telemetry reference](/telemetry): every field, type, and unit.
