1. Sign in to [WildEdge](https://app.wildedge.dev/) and open the project that should receive the events.
2. Open **Settings → Project Keys**, select the key name, then **Reveal DSN**.

The DSN looks like this:

```text
https://<secret>@ingest.wildedge.dev/<key>
```

Copy the part between `https://` and `@`. This is your project secret.

::: warning Protect the secret
Anyone with the secret can send events to your project. Keep it out of source control and load it from your secret store. Use a separate project key for each integration, so you can revoke one without affecting the others.
:::
