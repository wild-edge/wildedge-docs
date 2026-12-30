---
title: Set up app telemetry
description: Record inference calls in your application with the Python, iOS / macOS, or Android SDK, then confirm your first event arrives.
---
# Set up app telemetry

Use a WildEdge SDK to record inference calls in your application, including on-device models. Choose your platform, configure your project credentials, then confirm that events arrive. If your app already emits OpenTelemetry GenAI spans, see [Send traces with OpenTelemetry](/setup/opentelemetry).

Trying WildEdge for the first time? The Python quickstarts for an [on-device model](/quickstart/on-device) or a [cloud API](/quickstart/cloud) get you to a first event in a few minutes.

If your gateway also sends telemetry to WildEdge, follow [Set up app and gateway telemetry](/setup/sdk-and-gateway) to avoid recording the same call twice.

## 1. Choose your platform

| Platform | Setup guide | Examples |
| --- | --- | --- |
| Python | [Install and configure](https://github.com/wild-edge/wildedge-python#install) | [Python examples](https://github.com/wild-edge/wildedge-python/tree/main/examples) |
| iOS / macOS | [Getting started](https://github.com/wild-edge/wildedge-swift#getting-started) | [Swift examples](https://github.com/wild-edge/wildedge-swift/tree/main/Examples) |
| Android | [Quick start](https://github.com/wild-edge/wildedge-android#quick-start) | [Android samples](https://github.com/wild-edge/wildedge-android/tree/main/samples) |

The platform guides contain the installation commands and supported integrations.

## 2. Configure your project credentials

Sign in to [WildEdge](https://app.wildedge.dev/) and open **Settings → Project Keys** in your project. Select a key name, then **Reveal DSN**. Configure that DSN using your platform guide.

Keep credentials out of source control. Use separate project keys for integrations you may need to revoke independently.

## 3. Choose what to capture

Input and output capture is opt-in. Follow your SDK guide to configure capture or supply attachments through its tracking API. Support varies by integration.

See [Captured content](/what-we-collect#captured-content) for the ways content can reach WildEdge.

## 4. Check your first event

Run one inference through an integration enabled in your SDK. Open **Observability → Events** in your WildEdge project and find the new event. Check the model, timing, and available telemetry. Captured inputs and outputs are available only when capture is enabled and supported by the integration.

## Run an example

| What you are building | Examples |
| --- | --- |
| Local LLM on a desktop or server | [llama.cpp](https://github.com/wild-edge/wildedge-python/blob/main/examples/gguf_example.py), [MLX](https://github.com/wild-edge/wildedge-python/blob/main/examples/mlx_example.py), [Transformers](https://github.com/wild-edge/wildedge-python/blob/main/examples/transformers_example.py) |
| On-device inference on iOS / macOS | [Core ML car scanner](https://github.com/wild-edge/wildedge-swift/tree/main/Examples/CarScannerExample), [ONNX Runtime](https://github.com/wild-edge/wildedge-swift/tree/main/Examples/OnnxExample), [ExecuTorch](https://github.com/wild-edge/wildedge-swift/tree/main/Examples/execuTorchExample) |
| On-device inference on Android | [Image classification](https://github.com/wild-edge/wildedge-android/tree/main/samples/image-classification), [local LLM](https://github.com/wild-edge/wildedge-android/tree/main/samples/local-llm) |
| Remote model calls from Python | [OpenAI](https://github.com/wild-edge/wildedge-python/blob/main/examples/openai_example.py), [Anthropic](https://github.com/wild-edge/wildedge-python/blob/main/examples/anthropic_example.py), [other HTTP APIs](https://github.com/wild-edge/wildedge-python/blob/main/examples/llm_api_example.py) |
| Local and remote models in one pipeline | [Python demo app](https://github.com/wild-edge/python-demo-app) |

Use [Remote Config](/setup/sdk-configs) to change app behavior and feature flags. The SDK fetches remote config using your project DSN and falls back to bundled defaults when offline.

## Next: investigate

[Connect your AI agent](/connect-agent), or [investigate events and traces](/investigate) in your project.
