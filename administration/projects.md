---
title: Companies & projects
description: Organize applications and environments into WildEdge projects and connect each one to the right telemetry destination.
---

# Companies & projects <a class="we-demo-button" href="https://wildedge.dev/demo/wildedge-demolabs/empty-demo-app?hours=168" aria-label="Open a new project overview in the demo">See Demo</a>

Your **company** holds your team and billing. A **project** holds the telemetry and settings for an application or environment, including events, runs, dashboards, datasets, and training integrations.

[Sign in to WildEdge](https://app.wildedge.dev/)

## Decide when to create a project

Use one project for each application you investigate independently. If staging and production need separate telemetry, dashboards, or ingestion credentials, give them separate projects, such as `support-bot-staging` and `support-bot-prod`. Use distinct [keys](/administration/keys) for integrations within a project if you need to disable them independently.

## Create a project

1. In WildEdge, open **Projects** from the profile menu or select the company name in the breadcrumb.
2. Confirm you’re in the intended company, then select **Create Project**.
3. Enter a project name and select **Create Project**.
4. In **Overview**, select the app platform or gateway you want to connect. Follow the setup steps with an ingestion key from this project.
5. Send an inference and open [Events](/monitoring/events) to confirm it arrived.

<figure class="workflow-shot">
  <a href="/images/workflows/admin-project-overview.png"><img src="/images/workflows/admin-project-overview.png" alt="A new project Overview is waiting for its first event and offers Python, iOS and macOS, Android, LiteLLM, OpenRouter, and Bifrost setup." width="2160" height="1205"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>Choose what to connect from the new project’s Overview.</figcaption>
</figure>

The demo opens the Overview of an empty project. Sign in to create a project in your own company.

## Add another integration

To send events from another app, platform, or LLM gateway later, open the project's **Settings** and use **Add an integration**. It has the same setup steps as a new project's Overview: the ingestion key, the install snippet, and a prompt to copy into your coding agent.

<figure class="workflow-shot">
  <a href="/images/workflows/settings-integration.png"><img src="/images/workflows/settings-integration.png" alt="Add an integration card in project Settings, with Python, iOS and macOS, and Android under Application, and LiteLLM, OpenRouter, and Bifrost under LLM gateway." width="768" height="291" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>Pick what you are connecting to see its setup steps.</figcaption>
</figure>

The company project list is sorted by most recent event, so live projects come first and projects that never reported come last.
