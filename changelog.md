---
title: Changelog
description: What has changed recently
---

# Changelog

## December 2026

**Live Evals**

- [Evaluate a single event](/evaluations/manual-evaluations) from Events or [sample incoming events](/evaluations/live-evals) to track model quality over time.
- Combine [built-in checks and LLM judges](/evaluations/criteria) in [weighted rubrics](/evaluations/rubrics). Adjust weights without rerunning judges, or archive checks and rubrics while keeping past results.

**Overview and cost**

- The [Overview](/monitoring/overview) tiles now follow what a project runs on. Cloud and hybrid projects show **Model Calls** and **Est. Cost** with tokens, and hybrid projects split calls into on-device and cloud.
- Every tile shows the change from the previous period of the same length. Latency, cost and error rate turn red or green; counts stay grey.
- Cloud API calls are priced from their token counts and list prices, including cached input and cache writes, when a gateway does not report the cost. The cost is on the Overview, on each model page and per call, as a **Cost (USD)** metric in the [query builder](/monitoring/query#build-a-query-visually) for dashboard panels, and in SQL as [`cost_usd` and `estimated_cost_usd`](/monitoring/query#cost-columns).
- Time charts on the Overview and model pages mark the point where each new app version first reported.
- Model pages have an [App versions](/monitoring/models#compare-app-versions) table with calls, errors, latency, tokens and cost per call for each release. Select a version to filter the page.

**Time range**

- Drag across any time chart to zoom every chart on the page into that window. Undo, Back, or a double-click returns. Arrows step the range earlier or later.
- Custom ranges take times as well as dates, follow your timezone, and keep it in shared links. Type a span such as `2h` for the last two hours.
- Refresh a page from the time picker, or turn on auto-refresh, which follows the range and pauses in background tabs.
- Models, Events, Runs, Analytics and Model Details stay on screen while new data loads.

**Dashboards**

- [Edit a dashboard](/monitoring/dashboards#arrange-panels) in place: drag panels to move them, drag a corner to resize them, rename and save in one step.
- Show a dashboard full screen, or open it as a kiosk with `kiosk=on` for a wall display.
- Chart panels share one compact frame, and charts and tables on the monitoring pages expand to full view.

**Datasets**

- [Review text and chat responses](/datasets-and-training/datasets#review-text-and-chat-responses) as Pass, Fail or Unscorable, say why, and save an ideal answer.
- Each dataset has a scorecard with pass rate or accuracy per kind of output.
- [Checks](/datasets-and-training/datasets#score-a-dataset) score every item automatically: output complete, valid JSON, latency budget, minimum confidence, exact match, JSON field match, and word and character error rate.
- Company admins can run an LLM judge on chat responses, piloted against human reviews first.

**Platform**

- Connect your coding agent from the app: the [Connect agent](/connect-agent#connect-from-wildedge) dialog creates a token, gives the setup command for Claude Code, Codex, Cursor, Gemini CLI or Claude and ChatGPT, and shows when the agent has connected.
- Project Settings has an [Add an integration](/administration/projects#add-another-integration) card for connecting another app or gateway after the first event.
- Company admins can add OpenAI and OpenRouter LLM integrations under company **Settings**, for the AI Assistant and the LLM judge.
- Calls through a gateway can name the agent that sent them: in the request's `trace` object for [OpenRouter](/gateways/openrouter#name-the-agent), in `metadata` for [LiteLLM](/gateways/litellm#name-the-agent), and as body fields for [Bifrost](/gateways/bifrost#name-the-agent).
- The Gateways page shows the response cache hit rate.
- The company project list is sorted by most recent event.

**Docs**

- New guide: [Send traces with OpenTelemetry](/setup/opentelemetry) from your app, with no SDK or gateway. It covers the exporter setup, sending through an OpenTelemetry Collector, and the tested instrumentations: OpenAI, Anthropic, Ollama, the OpenAI Agents SDK and OpenLLMetry in Python, and OpenAI in JavaScript.
- The guide explains what you get: agent, workflow, tool and retrieval steps grouped into a run with the model calls, error codes such as `RATE_LIMITED` for failed calls, and prompt and response summaries with how to turn capture off.
- New section: [Ingest redaction](/what-we-collect#ingest-redaction) explains which fields WildEdge redacts before storing events, such as email addresses, phone numbers, card numbers and credentials, and what it can miss.

## November 2026

**Datasets**

- [Datasets](/datasets-and-training/datasets) now work for every kind of model output. Items show images, audio, video, PDFs, text and JSON files, chat conversations and input and output summaries.
- Review items one at a time in a side panel, with the input and output side by side. Label with a number key, remove with <kbd>X</kbd>, and move with <kbd>J</kbd> and <kbd>K</kbd>.
- Select items, or every item matching your filters, and set a label, clear it or remove them together. Every change can be undone.
- Filter items by prediction, feedback, confidence, model, device, input modality, event type or who added them. Search by text, label or event ID, and sort by confidence to review the least certain items first.
- Each item keeps a saved copy of its event, so a dataset stays complete after the source events expire.
- Dataset cards show what each dataset was built from and how many items a person has reviewed.
- The ZIP download shows progress and the file types it includes, and reports any files it could not download.

**Platform**

- Added beta [Bifrost](/gateways/bifrost) gateway support over OpenTelemetry, with token use, latency, failures, retries, fallbacks, and estimated cost.
- Agents can read one event's stored data over MCP with `get_raw_event`.
- Dashboard cards show what is on each dashboard, who made it and when it last changed.
- Gateway traces now include MCP tool calls from LiteLLM and Bifrost.
- LiteLLM streams your app cancels are now recorded as failed.

## October 2026

**Platform**

- Added beta [LLM gateway integrations](/llm-gateways) for LiteLLM and OpenRouter over OpenTelemetry. Inspect model calls, token use, latency, and reported costs without installing an SDK in your app.
- Gateway fields are available in Analytics and through MCP. See the integration guide for reporting differences and beta limitations.
- Added an Events gallery for browsing captured attachments, with more consistent payload details and links to individual run spans.
- Agents can view, build, and edit dashboards through MCP.
- Analytics charts support saved display options and thresholds, with improved bar charts and unit formatting.
- Enabled model error notifications for all projects. Added Monday email summaries, notification preferences, and one-click unsubscribe.
- Dashboard time windows now default to a range based on project activity. Fixed links to run traces outside the selected time range.

**Python SDK [v0.3.0](https://github.com/wild-edge/wildedge-python/releases/tag/v0.3.0)**

- Added local Whisper instrumentation for MLX Whisper and faster-whisper.
- Added OpenAI Responses and embeddings instrumentation, plus Anthropic native streaming helpers.
- Improved stream completion, cancellation, and error reporting across integrations.
- Fixed missing inference events for llama.cpp chat/completion methods and Ultralytics `predict()`.
- Renamed the llama.cpp integration to `llama_cpp`. `gguf` remains an alias.
- Improved model metadata, accelerator detection, and SDK startup behavior.

**iOS / macOS SDK [v1.1.6](https://github.com/wild-edge/wildedge-swift/releases/tag/v1.1.6)**

- Added async tracing with task-local span context, preserved across `await` and inherited by child tasks.
- Run, agent, and trace correlation now extends to model lifecycle events, feedback, errors, and memory warnings.
- Fixed device IDs changing on every launch and made model registration thread-safe.
- Added timed inference tracking, classification output helpers, and model quantization detection from filenames.
- Added `ane`, `mps`, and `vulkan` accelerator values and aligned attachment upload handling with the protocol.
- Expanded the car scanner example with on-device vehicle detection and brand classification, with each scan recorded as one run and trace.
- **Compatibility:** custom `WildEdgeClient` conformers need updated tracing and memory-warning methods. Exhaustive accelerator switches need the new cases. Existing installs receive a new device ID once on upgrade.

## September 2026

**Platform**

- Added [OAuth connections for web agents](/mcp_web), including ChatGPT and Claude.
- Added SQL queries, pagination, and feedback submission through MCP.
- Error rates now include failed model calls, with error-code breakdowns and links to the affected events. Failed API calls retain their duration and provider error details.
- Added model error notification rules by model, version, and error code.
- Improved model health comparisons, bar charts, and bounding-box overlays.
- Event and attachment details are directly linkable, and attachments are available in trace views.
- Refreshed project lists and mobile layouts, improved loading and network-error states, and fixed dataset list and rename issues.

**Python SDK [v0.2.2](https://github.com/wild-edge/wildedge-python/releases/tag/v0.2.2)**

- Failed remote calls record HTTP status, provider error codes, and elapsed time, with distinct timeout and connection errors.
- Fixed Anthropic model format reporting.

**Python SDK [v0.2.1](https://github.com/wild-edge/wildedge-python/releases/tag/v0.2.1)**

- Documented recognized LLM providers and OpenAI-compatible endpoints, with provider documentation included in release documentation assets.

## August 2026

**Platform**

- Added a guided MCP connection flow and clearer personal access token creation.
- Published [coding-agent connection instructions](/mcp).
- Fixed event lookup for manually added dataset items.

## July 2026

**Platform**

- Introduced remote MCP access, including separate read and write permissions and tools for working with your WildEdge account.
- Added dataset creation from the event explorer and dataset label overrides.
- Added an Edge Impulse training integration with export checks.
- Improved trace timelines and inference-call views.
- Added invitation deletion and resending.

**Python SDK [v0.2.0](https://github.com/wild-edge/wildedge-python/releases/tag/v0.2.0)**

- Added provider-agnostic `wildedge.llm_api()` tracking for calls made with any HTTP client, including asynchronous calls and time to first token.
- Expanded provider recognition for OpenAI-compatible endpoints.
- Added module-level tracing APIs and a shared default client for CLI and application instrumentation.
- Added end-to-end connectivity checks with `wildedge doctor --send-test-event` and stricter startup options.
- Releases now include version-specific `llms.txt` and `llms-full.txt` documentation assets.

**Android SDK [v1.1.0](https://github.com/wild-edge/wildedge-android/releases/tag/v1.1.0)**

- Added inference attachments with configurable storage and buffered upload.
- Added typed `GenerationConfig` and `ApiMeta` for generation settings and remote model response metadata.
- Added queue memory and serialized-size diagnostics, plus configurable gzip compression.
- Added a car scanner sample with Gemini and OpenRouter, and an on-device ExecuTorch LLM sample.

## June 2026

**Platform**

- Build your own dashboards from saved charts, with configurable presentation options.
- Analytics and the SQL view are now one page. New query engine, faster charts.
- Added model list and per-model quality pages.
- Cleaner project key management and project list.
- Published a benchmarks blog post.

**Python SDK [v0.1.5](https://github.com/wild-edge/wildedge-python/releases/tag/v0.1.5)** (Jun 23)

- Added inference attachments.
- Added macOS CPU frequency and thermal sampling.
- Fixed `accelerator_actual` wiring.

**iOS / macOS SDK [v1.1.0](https://github.com/wild-edge/wildedge-swift/releases/tag/v1.1.0)** (Jun 9)

- Zero-code ExecuTorch LLM interceptor. No code changes in your app.
- New telemetry types: `GenerationConfig` and `ApiMeta`.
- Gzip compression for event batches.
- Added `SDKDiagnostics` (memory, queue size, serialization time).
- `app_version` is auto-detected from the host bundle.
- New LLaMA.cpp and ExecuTorch example apps.
- Inference duration on ONNX paths now reports ML time, not recording length.

## May 2026

**Platform**

- Datasets: register Iceberg-backed datasets, curate and bulk-manage them, and download a prepared zip.
- Dataset analytics with feedback correlation.
- Filter events by geography (IP-based), modality, quantization, model format, error code, app version, and device model.
- Clickable and multi-bar histogram selection. Infinite scroll on Events and Traces.
- Inference attachments: presigned upload, access API, per-period quotas, and billing.
- Self-managed companies, full project settings, team roles, and a refreshed auth flow with suspicious-login handling.
- Classifier analytics now use top-1 confidence instead of average confidence.

## April 2026

**Platform**

- iOS and Android SDKs in the getting started flow.
- Hardware page with per-device performance, thermals, and accelerator info.
- Component-based traces.
- SQL assistant for querying telemetry with your own model.
- Clearer ingest error messages. Model version is now optional on ingest.

**Android SDK [v1.0.0](https://central.sonatype.com/artifact/dev.wildedge/wildedge-android)** (Apr 30)

- First release on Maven Central. See the [setup guide](https://github.com/wild-edge/wildedge-android).

**iOS / macOS SDK [v1.0.11](https://github.com/wild-edge/wildedge-swift/releases/tag/v1.0.11)** (Apr 29)

- Maintenance release.

**iOS / macOS SDK [v1.0.0](https://cocoapods.org/pods/WildEdge)** (Apr 27)

- First release on CocoaPods. See the [setup guide](https://github.com/wild-edge/wildedge-swift).

**Python SDK [v0.1.4](https://github.com/wild-edge/wildedge-python/releases/tag/v0.1.4)** (Apr 20)

- Anthropic SDK integration, with an example using a Haiku model.
- Moved to the production license.

## March 2026

**Python SDK [v0.1.3](https://github.com/wild-edge/wildedge-python/releases/tag/v0.1.3)** (Mar 31)

- Agentic workflow monitoring.
- TTFT support for remote LLM and GGUF integrations.

**Python SDK [v0.1.2](https://github.com/wild-edge/wildedge-python/releases/tag/v0.1.2)** (Mar 23)

- More Pythonic SDK init.
- A missing DSN now turns the client into a no-op.

**Python SDK [v0.1.0](https://pypi.org/project/wildedge-sdk/)** (Mar 17)

- First release on PyPI. See the [setup guide](https://github.com/wild-edge/wildedge-python).
