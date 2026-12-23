---
title: Remote Config
description: Set defaults and publish overrides in Remote Config. Use the WildEdge SDK to fetch settings, validate them, and start offline.
---

# Remote Config

Use **Remote Config** to change app settings and feature flags without shipping a new app version. Open **Settings → Remote Config** in your project to set defaults and publish overrides.

Bundle the generated JSON Schema with your app so it can start with local defaults, even offline. Your app chooses when to ask the SDK for updates, for example when connectivity returns. If the fetch fails or the response doesn’t match the schema, the SDK returns the bundled defaults.

<figure class="workflow-shot">
  <a href="/images/remote-config.svg"><img src="/images/remote-config.svg" alt="A phone starts with the bundled summer theme and requests settings from Remote Config. The SDK uses the winter theme if the response passes validation and falls back to summer if the request or validation fails." width="688" height="387"></a>
  <figcaption>The app starts with the summer theme. It can switch to winter after the SDK fetches and validates the published settings.</figcaption>
</figure>

::: warning Treat Remote Config as public
Anyone with the config URL can read the published values, including defaults. People who install your app can also inspect its bundled schema.

Keep API keys, passwords, access tokens, DSN secrets, personal data, and other sensitive information out of defaults, overrides, and schema descriptions. Use feature flags for app behavior only. Enforce permissions and paid access on your server.
:::

The page opens in read-only mode. **Updated at** identifies the published revision. In the **Remote value** column, **Default** means the field inherits its published default. A green line and an **Override** badge mark a value that differs from that default.

Here, `llm.use_flex_tier` changes from `true` to `false` and `theme` changes from `summer` to `winter`. An app that starts offline with the bundled schema still uses `true` and `summer`.

<figure class="workflow-shot">
  <a href="/images/workflows/sdk-configs-read.png"><img src="/images/workflows/sdk-configs-read.png" alt="Settings → Remote Config showing the published revision, overrides for use_flex_tier and theme, and inherited defaults for model and confidence_threshold." width="2076" height="1080"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

## Open Remote Config

1. Sign in to [WildEdge](https://app.wildedge.dev/) as a company admin and open your project.
2. Select **Settings** in the sidebar. On the **Remote Config** card, select **View**.

<figure class="workflow-shot">
  <a href="/images/workflows/sdk-configs-settings.png"><img src="/images/workflows/sdk-configs-settings.png" alt="Remote Config in project settings with the View button on the right." width="1440" height="206" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

If the card is missing, check that you have the company admin role and that Remote Config is enabled for the project.

## Add a typed key-value pair

Each field is a key-value pair. The **key** is the name your app reads. The **type** defines which values it accepts. For example, a boolean accepts `true` or `false`, while a string can hold a model name.

1. Select **Enable edit mode** and open **Fields**.
2. Select **Add field** on **Config root** for a top-level key, or on a group for a nested key.
3. Enter the key in **Field name**, choose a **Type**, and set a **Default value** that works offline.
4. Optionally, expand **Validation rules** to limit the allowed values or set a numeric range. Select **Add field** to confirm.

WildEdge generates a **JSON Schema** from these fields, defaults, and rules. [Bundle the schema with your app](#bundle-the-schema-with-your-app) so the SDK can check each remote config against the values your code expects. For example, if the schema expects a boolean and the server sends the string `"false"`, the Python SDK rejects the response and returns the bundled defaults.

### Group related keys

Groups are optional. A group works like a folder in the editor and becomes a nested object in JSON. To create one, select **Add group** on **Config root**, enter a **Group name**, and select **Add group** to confirm.

For example, create a group called `llm` for the next two fields. Adding `model` inside it gives your app the path `llm.model`.

<figure class="workflow-shot" style="max-width: 420px">
  <a href="/images/workflows/sdk-configs-group.png"><img src="/images/workflows/sdk-configs-group.png" alt="Add group dialog with llm entered as the group name." width="840" height="548" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

### String for text

Choose **string** for a text value such as a model name. On the **llm** row, add a field named `model` with the default `google/gemini-2.5-flash-lite`. Enter the text without quotes.

<figure class="workflow-shot" style="max-width: 480px">
  <a href="/images/workflows/sdk-configs-model.png"><img src="/images/workflows/sdk-configs-model.png" alt="String field named model inside llm with google/gemini-2.5-flash-lite as the default." width="960" height="928" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

### Boolean for a switch

Choose **boolean** to enable or disable a feature. For example, add `use_flex_tier` to **llm** with a default of `true`. Your app can check this flag before requesting flex tier for a background job.

<figure class="workflow-shot" style="max-width: 480px">
  <a href="/images/workflows/sdk-configs-boolean.png"><img src="/images/workflows/sdk-configs-boolean.png" alt="Boolean field named use_flex_tier inside llm with true selected as its default." width="960" height="840" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

### String with a list of allowed values

Use this option when your app supports a fixed set of choices. For example, a theme selector can accept either `summer` or `winter`.

1. On **Config root**, select **Add field**. Enter `theme`, choose **string**, and set the default to `summer`.
2. Expand **Validation rules (optional)** and select **Add allowed value**. The editor fills the first option with `summer`.
3. Select **Add allowed value** again and enter `winter`. Select **Add field** to confirm.

<figure class="workflow-shot" style="max-width: 480px">
  <a href="/images/workflows/sdk-configs-field.png"><img src="/images/workflows/sdk-configs-field.png" alt="String field named theme with summer selected as the default and summer and winter listed as allowed values." width="960" height="1204" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

The dashboard shows **enum** and offers a dropdown. The schema records the choices as `"enum": ["summer", "winter"]`. Your app receives one string, such as `"winter"`.

### Number with validation rules

Choose **number** for a value that can include decimals. Use **Minimum** and **Maximum** to set the range your app accepts. Both limits are inclusive.

For example, to allow a confidence threshold from `0` to `1` with an offline default of `0.9`, follow these steps.

1. On **Config root**, select **Add group** and create `local_inference`.
2. On the **local_inference** row, select **Add field**. Enter `confidence_threshold`, choose **number**, and set the default to `0.9`.
3. Expand **Validation rules (optional)**. Set **Minimum** to `0` and **Maximum** to `1`, then select **Add field**.

<figure class="workflow-shot" style="max-width: 480px">
  <a href="/images/workflows/sdk-configs-nested.png"><img src="/images/workflows/sdk-configs-nested.png" alt="Number field confidence_threshold inside local_inference with a default of 0.9 and bounds of 0 and 1." width="960" height="1080" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

The generated JSON Schema includes `"minimum": 0` and `"maximum": 1`. With this schema bundled, the Python SDK accepts `0`, `0.9`, and `1`. If the server sends `-0.1` or `1.1`, the SDK rejects the response and returns the bundled defaults.

## Supported field types

The **Type** menu offers seven JSON Schema types.

| Type | Example default | When to use it |
| --- | --- | --- |
| `boolean` | `true` | A switch or feature flag, such as whether to allow flex tier. |
| `string` | `summer` | Text such as a model name or a theme. Add allowed values to restrict the choices. |
| `number` | `0.9` | A value that can include decimals, such as a confidence threshold. |
| `integer` | `3` | A whole number, such as a retry limit. |
| `array` | `["en", "fr"]` | An ordered list. Enter a JSON array. An override replaces the entire list. |
| `object` | `{"enabled": true}` | Related settings. Enter a JSON object or use **Add group** to build it field by field. |
| `null` | `null` | An explicit JSON null. This type accepts only `null`. A field with no default and no override is absent instead. |

## Publish overrides

To override a default, change the field in the **Remote value** column. For example, switch `use_flex_tier` off and choose `winter` for `theme`. Leave `model` and `confidence_threshold` at their defaults.

<figure class="workflow-shot">
  <a href="/images/workflows/sdk-configs-edit.png"><img src="/images/workflows/sdk-configs-edit.png" alt="Remote Config in edit mode with use_flex_tier switched off and winter selected in the theme dropdown." width="2012" height="1046" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

Before publishing, open **Download → Full config** to review everything a device can fetch. Check inherited defaults for sensitive data, too.

To clear an override, select the **Use default** arrow beside the remote value. For example, clearing the theme override makes the app follow the published theme default again. To change the default itself or the validation rules, select the pencil beside the field name.

To edit the JSON Schema directly, switch from **Fields** to **Raw schema**. Both views use the same draft. The editor checks the schema against the defaults and overrides as you type. If a change is invalid, fix it or select **Revert schema** to undo the edits made since you switched views.

The footer shows the size of **Overrides** and **JSON Schema**. Each has a separate **8 KiB** limit, measured as compact UTF-8 JSON. The schema counter excludes revision metadata. The combined full config can exceed 8 KiB.

Select **Publish** to save the schema and overrides together. WildEdge validates the defaults and the full config, then returns you to the read-only view. Look for **Published** in the footer and a new **Updated at** timestamp at the top.

On a fetch, WildEdge starts with the published defaults and applies the overrides. It merges nested objects field by field and replaces arrays and individual values. For example, overriding `llm.use_flex_tier` leaves `llm.model` at its published default.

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
  <a href="/images/workflows/sdk-configs-download.png"><img src="/images/workflows/sdk-configs-download.png" alt="The published config with the Download menu open, showing Full config, Overrides, and JSON Schema." width="2012" height="1046" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

| Download | File | How to use it |
| --- | --- | --- |
| **Full config** | `sdk-config.json` | Check what an online device should receive under `config`. Use this snapshot to test your app against the published values. |
| **JSON Schema** | `sdk-config.schema.json` | **Bundle this file with your app.** It contains the field types, validation rules, and offline defaults the SDK needs. |
| **Overrides** | `sdk-config.overrides.json` | Review just the explicit overrides or pass them to an MCP tool. |

**Full config** includes the selected theme, the flex tier flag, and the two inherited values.

```json
{
  "llm": {
    "model": "google/gemini-2.5-flash-lite",
    "use_flex_tier": false
  },
  "theme": "winter",
  "local_inference": {
    "confidence_threshold": 0.9
  }
}
```

**Overrides** contains only the two values you set explicitly.

```json
{
  "llm": { "use_flex_tier": false },
  "theme": "winter"
}
```

**JSON Schema** keeps the offline defaults of `true` for `llm.use_flex_tier` and `summer` for `theme`. If you copy the full config into your defaults, the app will also start in winter mode with flex tier disabled when it cannot reach WildEdge.

## Read settings in the app

### Bundle the schema with your app

The Python SDK uses the schema bundled with your app for offline defaults and validation. You can update published values independently as long as they remain compatible with that schema.

1. Download **JSON Schema** after publishing. Save `sdk-config.schema.json` alongside your Python script and include it in your application package.
2. [Configure the Python SDK](/setup/sdk#_2-configure-your-project-credentials) with `WILDEDGE_DSN`. At startup, load the local file and register it with `wildedge.set_config_schema()`.
3. Read the bundled defaults immediately. Call `wildedge.get_config()` when the app is ready to fetch remote settings.

```python
from pathlib import Path

import wildedge

schema_path = Path(__file__).with_name("sdk-config.schema.json")
wildedge.set_config_schema(schema_path.read_text(encoding="utf-8"))

# Start with the bundled theme without making a network request.
startup = wildedge.get_config(defaults_only=True)
theme = startup["theme"]  # "summer"

# Apply the published settings if the fetch and validation succeed.
settings = wildedge.get_config()
theme = settings["theme"]  # "winter" after a successful fetch
model = settings["llm"]["model"]
threshold = settings["local_inference"]["confidence_threshold"]  # 0.9


def use_flex_tier(*, can_wait: bool) -> bool:
    return can_wait and settings["llm"]["use_flex_tier"]
```

For a background request, call `use_flex_tier(can_wait=True)`. The published override makes it return `False`. If the config fetch fails, the bundled flag allows flex tier for that request. An interactive request with `can_wait=False` always gets `False`.

::: details Paste the schema into your app instead

You can also paste the downloaded JSON Schema between the triple quotes. This example omits the optional revision metadata.

```python
import wildedge

wildedge.set_config_schema(r"""
{
  "type": "object",
  "properties": {
    "llm": {
      "type": "object",
      "properties": {
        "model": { "type": "string" },
        "use_flex_tier": { "type": "boolean" }
      },
      "default": {
        "model": "google/gemini-2.5-flash-lite",
        "use_flex_tier": true
      }
    },
    "theme": {
      "type": "string",
      "default": "summer",
      "enum": ["summer", "winter"]
    },
    "local_inference": {
      "type": "object",
      "properties": {
        "confidence_threshold": { "type": "number", "minimum": 0, "maximum": 1 }
      },
      "default": { "confidence_threshold": 0.9 }
    }
  },
  "additionalProperties": false
}
""")

settings = wildedge.get_config()
theme = settings["theme"]
allow_flex = settings["llm"]["use_flex_tier"]
```

:::

### How the SDK chooses values

The Python SDK fills missing fields from the bundled defaults and validates the result against the bundled schema. If WildEdge is unreachable or any field fails validation, `wildedge.get_config()` returns the complete set of bundled defaults, even after a previous successful fetch.

| What the app receives | `llm.use_flex_tier` | `theme` |
| --- | --- | --- |
| Published config with both overrides | `false` | `winter` |
| Published config after clearing only the theme override | `false` | `summer` |
| No connection or a failed fetch | `true` | `summer` |
| A response with an unsupported theme such as `spring` | `true` | `summer` |

Publishing a new default can change online behavior on the next fresh fetch. To change the offline fallback on installed devices, ship an updated schema with the app. Keep new values compatible with schemas already in use.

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
