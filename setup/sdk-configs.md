---
title: Remote Config
description: Use the WildEdge SDK to fetch remote app settings and simple feature flags. Set offline defaults and publish overrides from the dashboard.
---

# Remote Config

**Remote Config** lets you change how your app behaves without shipping a new version. You publish settings in the WildEdge dashboard. The SDK fetches those settings, and your code decides when and how to apply them.

A **default** is the value your app can use on first launch, even offline. An **override** replaces that value in the published config until you clear it. The bundled default stays the same.

For example, a camera app can use `show_labels` as a **feature flag**. Set its offline default to `false` and publish an override of `true`. The next time the app fetches the new value, it can show labels on detected objects without an app update.

You can also use numeric settings to adjust a confidence threshold or a string to select a model preset.

::: warning Treat Remote Config as public
Anyone with the config URL can read the published values, including defaults. People who install your app can also inspect its bundled schema.

Keep API keys, passwords, access tokens, DSN secrets, personal data, and other sensitive information out of defaults, overrides, and schema descriptions. Use feature flags for app behavior only. Enforce permissions and paid access on your server.
:::

In the walkthrough below, the camera app shows up to **three detections per frame** when it starts offline. A remote setting raises the limit to **five**. Both cases use the same confidence threshold of **0.8**.

<figure class="workflow-shot">
  <a href="/images/workflows/sdk-configs-read.png"><img src="/images/workflows/sdk-configs-read.png" alt="The detection group shows max_results with an offline default of 3 and an override of 5. min_confidence uses its default of 0.8." width="2012" height="610"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

## Create a group

A group works like a folder in the editor. In JSON, it creates a nested object. For example, a field called `max_results` inside the `detection` group has the path `detection.max_results`.

1. Sign in to [WildEdge](https://app.wildedge.dev/) as a company admin and open a project with Remote Config enabled.
2. In **Settings**, find **Remote Config** and select **View**.

<figure class="workflow-shot">
  <a href="/images/workflows/sdk-configs-settings.png"><img src="/images/workflows/sdk-configs-settings.png" alt="Remote Config in project settings with the View button on the right." width="1440" height="206" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

3. Select **Enable edit mode**. On the **Config root** row, select **Add group**.
4. Enter `detection` as the **Group name** and select **Add group** to confirm.

<figure class="workflow-shot" style="max-width: 420px">
  <a href="/images/workflows/sdk-configs-group.png"><img src="/images/workflows/sdk-configs-group.png" alt="Add group dialog with detection entered as the group name." width="840" height="548" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

The new row has its own **Add field** and **Add group** buttons. Use the buttons on **Config root** for top-level settings. You can also [nest groups and move existing fields](#nest-groups-and-move-existing-fields).

## Add fields and offline defaults

1. On the **detection** row, select **Add field**.
2. Enter `max_results` as the **Field name** and choose **integer** for **Type**.
3. Set **Default value** to `3`. Choose a value that works on the device’s first launch without a connection.
4. Expand **Validation rules (optional)**. Set **Minimum** to `1` and **Maximum** to `10`.
5. Select **Add field** to add it to the editor. Devices keep their current settings until you publish and the app fetches the change.

<figure class="workflow-shot" style="max-width: 480px">
  <a href="/images/workflows/sdk-configs-field.png"><img src="/images/workflows/sdk-configs-field.png" alt="Add field dialog inside detection, with max_results, a default of 3, and bounds of 1 and 10." width="960" height="1080" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

Repeat for `min_confidence`. Choose **number** to allow decimals. Set the default to `0.8`, the minimum to `0`, and the maximum to `1`.

### Choose a field type

The **Type** menu offers seven JSON Schema types. Scroll the menu to see the full list.

| Type | Example default | When to use it |
| --- | --- | --- |
| `string` | `balanced` | Text such as a model preset. Enter the text without quotes. You can restrict it to a list of allowed values. |
| `integer` | `3` | A whole number, such as a maximum result count. |
| `number` | `0.8` | A value that can include decimals, such as a confidence threshold. |
| `boolean` | `false` | A switch or feature flag. Choose `true` or `false`. |
| `array` | `["person", "car"]` | An ordered list. Enter a JSON array. An override replaces the entire list. |
| `object` | `{"width": 640, "height": 480}` | Related settings. Enter a JSON object or use **Add group** to build it field by field. |
| `null` | `null` | An explicit JSON null. This type accepts only `null`. A field with no default and no override is absent instead. |

For a string, add each allowed value separately under **Validation rules (optional)**. The default must be one of the choices. For `integer` and `number`, the minimum and maximum are inclusive.

## Publish an override

In **Remote value**, set `max_results` to `5` and leave `min_confidence` alone. The green line marks the changed value.

Before publishing, open **Download → Full config** to review everything a device can fetch. Check inherited defaults for sensitive data, even if you changed only one override.

<figure class="workflow-shot">
  <a href="/images/workflows/sdk-configs-edit.png"><img src="/images/workflows/sdk-configs-edit.png" alt="Remote Config in edit mode with 5 in the max_results remote input, the reset arrow beside it, and Download next to Publish." width="2012" height="770" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

To remove an override, select the **Use default** arrow beside the remote value. To change the default or validation rules, select the pencil beside the field name.

To edit JSON directly, switch from **Fields** to **Raw schema** in the toolbar. Both views use the same draft. The editor checks your schema against the offline defaults and remote values as you type. If a change is invalid, fix it or select **Revert schema** to undo just the edits made since you switched views. You can publish from either view.

The footer shows the size of **Overrides** and **JSON Schema**. Each has a separate **8 KiB** limit, measured as compact UTF-8 JSON. The schema counter excludes revision metadata. The combined full config can exceed 8 KiB.

Select **Publish** to save. WildEdge validates the defaults and the full config, then stores the schema and the explicit overrides together for the project. Each successful publication gets a new **Updated at** revision. The editor returns to read-only mode.

On a fetch, WildEdge starts with the published defaults and applies the overrides. It merges nested objects field by field and replaces arrays and individual values. For example, publishing a new `min_confidence` default changes the online threshold. The `max_results` override stays at `5` until you change or clear it and publish again.

If someone else published while you were editing, download your edits, reload the project, and reapply your changes to the latest revision.

### When devices see a change

**Allow a few minutes for a published change to appear.** Publishing saves a revision on the server. Your app picks it up when it next fetches a fresh response and applies the settings. An app that fetches only at startup may need a restart.

WildEdge uses the following cache settings by default.

| Layer | What happens after publishing |
| --- | --- |
| WildEdge server | WildEdge clears the project’s cached settings after the database commit. Server cache entries normally expire after 60 seconds. |
| Device or HTTP client | A client that caches HTTP responses can reuse a previous response for up to 60 seconds from when it was fetched. |
| Shared HTTP cache | If a caching proxy or CDN handles the request, it can reuse a response for up to 5 minutes from when it was fetched. |

These times do not add up to a fixed delay. A request that reaches WildEdge can see the change immediately. Some caches can serve an older response while refreshing it or if the server is unavailable, so five minutes is not a guaranteed deadline.

::: details Inspect the HTTP cache policy

The public config endpoint sends this `Cache-Control` header by default.

```http
Cache-Control: public, max-age=60, s-maxage=300, stale-while-revalidate=3600, stale-if-error=86400
```

The values are in seconds. A [shared cache](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.2.2.10) uses `s-maxage` in place of `max-age`. Where the cache supports and permits [serving stale responses](https://www.rfc-editor.org/rfc/rfc5861.html), it may reuse an expired response for up to an hour while refreshing it or up to 24 hours after expiry if a refresh fails. These are fallback windows. They do not determine how often your app fetches settings.

The Python SDK can accept an older response if it passes validation. If the request fails and no cache supplies a response, the default behavior is to use the bundled settings.
:::

To check a rollout, compare **Updated at** in the dashboard with `updated_at` in the [public response](#fetch-directly-with-your-dsn). If the response is older, wait a few minutes and fetch again. If the revisions match but the app still uses defaults, check whether the bundled schema accepts the new values.

## Download the config and schema

After publishing, open **Download** in read-only mode. This gives you files for the saved revision. Downloads made while editing can include unpublished changes.

<figure class="workflow-shot">
  <a href="/images/workflows/sdk-configs-download.png"><img src="/images/workflows/sdk-configs-download.png" alt="The published config with the Download menu open, showing Full config, Overrides, and JSON Schema." width="2012" height="810" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

| Download | File | How to use it |
| --- | --- | --- |
| **Full config** | `sdk-config.json` | Check what an online device should receive under `config`. Use this snapshot to test your app against the published values. |
| **JSON Schema** | `sdk-config.schema.json` | **Bundle this file with your app.** It contains the field types, validation rules, and offline defaults the SDK needs. |
| **Overrides** | `sdk-config.overrides.json` | Review just the explicit overrides or pass them to an MCP tool. |

In the camera example, **Full config** includes the override of `5` and the inherited threshold of `0.8`.

```json
{
  "detection": {
    "max_results": 5,
    "min_confidence": 0.8
  }
}
```

The **Overrides** file contains only the value you changed.

```json
{
  "detection": {
    "max_results": 5
  }
}
```

The **JSON Schema** keeps the original offline limit of `3` in `properties.detection.default`. Copying the full config into your defaults would make `5` the offline limit, too.

## Read settings in the app

### Bundle the schema with your app

1. Download **JSON Schema** after publishing. Save `sdk-config.schema.json` alongside your Python script and include it in your application package.
2. [Configure the Python SDK](/setup/sdk#_2-configure-your-project-credentials) with `WILDEDGE_DSN`. At startup, load the local file and register it with `wildedge.set_config_schema()` before calling `get_config()`.
3. Read the settings where your app needs them. You can do this on first launch even if the device has never connected to your WildEdge instance.

```python
from pathlib import Path

import wildedge

schema_path = Path(__file__).with_name("sdk-config.schema.json")
wildedge.set_config_schema(schema_path.read_text(encoding="utf-8"))

# Use bundled defaults immediately, without a network request.
startup = wildedge.get_config(defaults_only=True)
limit = startup["detection"]["max_results"]  # 3

# Fetch when the app is ready to check for remote settings.
settings = wildedge.get_config()
limit = settings["detection"]["max_results"]  # 5 online, 3 if the request fails
threshold = settings["detection"]["min_confidence"]  # 0.8
```

Only the schema is required for offline defaults and validation. The SDK fetches the current config using the DSN. Keep the schema available locally so a server outage cannot prevent startup.

::: details Paste the schema into your app instead

You can also paste the downloaded JSON Schema between the triple quotes. This example omits the optional revision metadata.

```python
import wildedge

wildedge.set_config_schema(r"""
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

settings = wildedge.get_config()
limit = settings["detection"]["max_results"]
threshold = settings["detection"]["min_confidence"]
```

:::

### How the SDK chooses values

The Python SDK fills any missing fields from the bundled defaults and validates the result against the bundled schema. If WildEdge is unreachable or validation fails, `wildedge.get_config()` returns the bundled defaults, even after a previous successful fetch. Use `wildedge.get_config(strict=True)` to raise `ConfigError` on those failures during testing.

| What the device receives | `max_results` | `min_confidence` |
| --- | ---: | ---: |
| Published config with a limit override of `5` | 5 | 0.8 |
| Published config after clearing that override | 3 | 0.8 |
| No connection or a failed fetch | 3 | 0.8 |
| Received limit of `50`, above the bundled maximum of `10` | 3 | 0.8 |

Publishing a new default can change online behavior on the next fresh fetch. To change the offline fallback on installed devices, ship an updated schema with the app. Keep new values compatible with schemas already in use.

## Nest groups and move existing fields

As an optional extension, put the `show_labels` feature flag in a group called `overlay` inside `detection`.

1. Enable edit mode. On **detection**, select **Add field**, enter `show_labels`, choose **boolean**, and set the default to `false`. Select **Add field**.

<figure class="workflow-shot" style="max-width: 480px">
  <a href="/images/workflows/sdk-configs-boolean.png"><img src="/images/workflows/sdk-configs-boolean.png" alt="Add field dialog inside detection with show_labels set to boolean and a default of false." width="960" height="840" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

2. On **detection**, select **Add group** and enter `overlay`. Under **Move existing fields into this group (optional)**, select only `show_labels`. Select **Add group**.

<figure class="workflow-shot" style="max-width: 420px">
  <a href="/images/workflows/sdk-configs-move.png"><img src="/images/workflows/sdk-configs-move.png" alt="Add group dialog inside detection with overlay as the name and only show_labels selected to move." width="840" height="900" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

3. Check the fields under **overlay**. Expand the group if it’s collapsed. After publishing, a compatible app can read the flag at `settings["detection"]["overlay"]["show_labels"]`. The two numeric fields stay directly under `detection`.

<figure class="workflow-shot">
  <a href="/images/workflows/sdk-configs-nested.png"><img src="/images/workflows/sdk-configs-nested.png" alt="The detection group contains max_results, min_confidence, and a nested overlay group with the show_labels switch." width="2012" height="954" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

If you know the structure in advance, create **overlay** first and use **Add field** on its row. Moving a field changes its JSON path. Before publishing, check that installed apps can read the new structure and that their bundled schemas allow it.

## Manage settings with MCP

Company admins can use the [WildEdge MCP tools](/mcp#supported-tools) to read and publish settings.

1. Call `get_sdk_config` to read the saved overrides, schema, and `updated_at` revision.
2. If the project has no schema, call `generate_sdk_config_schema` and review the proposed defaults. This step does not publish anything.
3. With **Read + Write** access, call `set_sdk_config`. Pass **Overrides** as `config`, **JSON Schema** as `config_schema`, and the revision as `expected_updated_at` to avoid overwriting a newer edit.

Each supplied object replaces its saved counterpart. Passing **Full config** as `config` would turn inherited values into explicit overrides, so later changes to those defaults would have no effect.

## Fetch directly with your DSN

Use the same [project DSN](/administration/keys#create-and-test-a-project-key) you use for telemetry. The UUID at the end identifies a **project key**. WildEdge looks up the project that owns the key, so all enabled keys for that project return the same published settings. You don’t need a company slug or a separate project ID.

```text
DSN          https://<ingest-secret>@ingest.wildedge.dev/<project-key-uuid>
Config URL   https://ingest.wildedge.dev/api/sdk-configs/<project-key-uuid>
```

Build the URL locally using the DSN’s host and key UUID. **Keep the ingestion secret out of the config request.** Anyone with the config URL can read the full published config. If an older DSN ends in a key name, copy the current DSN from **Settings → Project Keys**.

To inspect what a device can fetch without the SDK, run this Python example with `WILDEDGE_DSN` set in your environment. It prints the published revision and settings. If you use this approach in your app, validate the result and handle offline fallback yourself.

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

print(json.dumps(payload, indent=2))
```

The response contains the full `config` and its `updated_at` revision. The downloaded schema records its own publication revision in `x-wildedge.updated_at`. An older bundled schema can still accept newer settings. Always validate the values, even when the timestamps match.
