---
title: SDK Configs
description: Create nested settings in the WildEdge dashboard, publish defaults and overrides, and fetch the full current config with your project DSN.
---

# SDK Configs

With **SDK Configs**, your app can fetch settings from WildEdge whenever it needs them. You define the fields in the dashboard and decide how your app uses them. For example, you could select a model preset at startup or enable a benchmark for the next run.

In this example, a camera app shows up to **three detections per frame** when it starts offline. A remote setting raises the limit to **five**. Both cases use the same confidence threshold of **0.8**.

<figure class="workflow-shot">
  <a href="/images/workflows/sdk-configs-read.png"><img src="/images/workflows/sdk-configs-read.png" alt="The detection group shows max_results with an offline default of 3 and a remote override of 5. min_confidence uses its default of 0.8." width="2012" height="610"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

## Create a group

1. Sign in to [WildEdge](https://app.wildedge.dev/) as a company admin and open a project with SDK Configs enabled.
2. Go to **Settings → SDK Configs**, select **View**, then **Enable edit mode**.
3. Select **Add group**, enter `detection` as the **Group name**, then select **Add group** to confirm.

A group creates a nested JSON object. Use **Add field** on the `detection` row to create `detection.max_results`. Use **Add field** on the **Config root** row for a top-level field.

You can also select existing fields when creating a group, or add a group inside another group. This keeps related settings together as your config grows. Moving a field changes its path, so check which path installed apps read before moving it.

## Add fields and offline defaults

On the `detection` row, select **Add field**. Enter `max_results`, choose **integer**, and set **Default value** to `3`. Expand **Validation rules (optional)** and set **Minimum** to `1` and **Maximum** to `10`, then select **Add field**.

<figure class="workflow-shot" style="max-width: 480px">
  <a href="/images/workflows/sdk-configs-field.png"><img src="/images/workflows/sdk-configs-field.png" alt="Add field dialog inside detection, with max_results, a default of 3, and bounds of 1 and 10." width="960" height="1132" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

Repeat for `min_confidence`. Choose **number** so the field accepts decimals. Set the default to `0.8`, the minimum to `0`, and the maximum to `1`.

Choose defaults that work on a device’s first launch, even if it has never connected to WildEdge. Offline, the app uses the defaults in its bundled schema. Online, publishing a new default changes what devices receive on the next fresh fetch, unless an override takes precedence. Ship an updated schema to change the offline fallback.

## Publish an override

In **Remote value**, set `max_results` to `5` and leave `min_confidence` alone. The green line marks the changed value. Review the settings before publishing. Anyone with the config URL can read the resulting values. Keep secrets and personal data out of both defaults and overrides.

<figure class="workflow-shot">
  <a href="/images/workflows/sdk-configs-edit.png"><img src="/images/workflows/sdk-configs-edit.png" alt="SDK Configs in edit mode with 5 in the max_results remote input, the reset arrow beside it, and Download next to Publish." width="2012" height="686" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

To remove an override, select the **Use offline default** arrow beside the remote value. To change the default or validation rules, select the pencil beside the field name.

To edit JSON directly, switch from **Fields** to **Raw schema** in the toolbar. Both views use the same draft. The editor checks your schema against the offline defaults and remote values as you type. If a change is invalid, fix it or select **Revert schema** to undo just the edits made since you switched views. You can publish from either view.

Select **Publish** to save the schema and remote values together. The dashboard returns to read-only mode, marks changed values with **Override**, and updates **Updated at**. If someone else has published since you opened the editor, download your edits and reload the current version before trying again.

## Download the config and schema

**Download → Full config** gives you the resolved values for the current editor state. After you publish, the public endpoint returns these values under `config`.

```json
{
  "detection": {
    "max_results": 5,
    "min_confidence": 0.8
  }
}
```

**Download → Remote overrides** gives you only the values set explicitly. In this example, only the limit changes.

```json
{
  "detection": {
    "max_results": 5
  }
}
```

**Download → JSON Schema** gives you the types, validation rules, and offline defaults to bundle with your app. For a group, the schema stores the defaults together in the group’s `default` object.

On a server with the SDK Configs [MCP tools](/mcp) enabled, a company admin with write access can publish the overrides and schema together with `set_sdk_config`. Pass **Remote overrides** as `config` and **JSON Schema** as `config_schema`. Each supplied object replaces its saved counterpart. Passing **Full config** as `config` would turn inherited values into explicit overrides, so later changes to those defaults would have no effect.

## Fetch with your DSN

Use the same [project DSN](/administration/keys#create-and-test-a-project-key) you use for telemetry. The UUID at the end identifies a **project key**. WildEdge looks up the project that owns the key, so all enabled keys for that project return the same published settings. You don’t need a company slug or a separate project ID.

```text
DSN          https://<ingest-secret>@ingest.wildedge.dev/<project-key-uuid>
Config URL   https://ingest.wildedge.dev/api/sdk-configs/<project-key-uuid>
```

Build the URL locally using the DSN’s host and key UUID. **Keep the ingestion secret out of the config request.** Anyone with the config URL can read the full published config. If an older DSN ends in a key name, copy the current DSN from **Settings → Project Keys**.

To check what a device can fetch, run this Python example with `WILDEDGE_DSN` set in your environment. It uses only the standard library and prints the full current config.

```python
import json
import os
from urllib.parse import urlsplit
from urllib.request import urlopen
from uuid import UUID

dsn = urlsplit(os.environ["WILDEDGE_DSN"])
key_id = UUID(dsn.path.strip("/"))
host = dsn.netloc.rsplit("@", 1)[-1]
url = f"{dsn.scheme}://{host}/api/sdk-configs/{key_id}"

with urlopen(url, timeout=5) as response:
    payload = json.load(response)

print(json.dumps(payload["config"], indent=2))
```

The response includes the full `config` and its `updated_at` revision. The server combines the published defaults with overrides, merging nested objects and replacing arrays and scalar values. Even when there are no overrides, the response includes every published default. Fields without either a default or an override are absent.

Cached responses can briefly return an earlier revision. Compare the response’s `updated_at` with `x-wildedge.updated_at` in the bundled schema when both are available. Always validate the values, even when the timestamps match.

## Read settings in the app

After [configuring the SDK with your project DSN](/setup/sdk#_2-configure-your-project-credentials), paste the downloaded JSON Schema between the triple quotes in your app. This Python-style pseudocode illustrates the SDK call with a compact version of the camera schema. If your SDK lacks `get_config()`, use the HTTP example above to fetch the full config.

```python
import json

schema = json.loads(r"""
{
  "type": "object",
  "properties": {
    "detection": {
      "type": "object",
      "properties": {
        "max_results": { "type": "integer", "minimum": 1, "maximum": 10 },
        "min_confidence": { "type": "number", "minimum": 0, "maximum": 1 }
      },
      "default": { "max_results": 3, "min_confidence": 0.8 }
    }
  },
  "additionalProperties": false
}
""")

settings = SDK.get_config(schema=schema)
limit = settings["detection"]["max_results"]
threshold = settings["detection"]["min_confidence"]
```

The `SDK.get_config()` example combines the two sources in three steps.

1. Read the bundled defaults so the app has usable settings before its first network request.
2. Fetch the full config using the DSN. Both `max_results` and `min_confidence` come from the server. An app bundled with a different threshold still receives `0.8`.
3. Validate the settings against the bundled schema before using them. The Python SDK fills any missing keys from bundled defaults before validation. If the fetch fails or the result violates a rule, the Python SDK falls back to the bundled defaults unless you enable strict mode.

| What the device receives | `max_results` | `min_confidence` |
| --- | ---: | ---: |
| Published config with a limit override of `5` | 5 | 0.8 |
| Published config after clearing that override | 3 | 0.8 |
| No connection or a failed fetch | 3 | 0.8 |
| Received limit of `50`, above the bundled maximum of `10` | 3 | 0.8 |

A device can pick up a new valid remote limit on a later fetch without an app release. The app still decides when to read the settings and how to apply them.
