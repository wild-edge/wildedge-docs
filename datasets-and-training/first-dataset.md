---
title: Build your first dataset
description: Inspect sample car predictions in the WildEdge demo, then build and review a dataset from your own events.
---

# Build your first dataset

Use the car classifier demo to follow a photo from its inference event to a saved dataset. Then repeat the workflow with a small batch from your own project.

## Explore the car classifier demo

The public demo is read-only. You can inspect captured photos in Events and browse saved rows in Datasets. Create datasets, save reviews, and export from your own project.

1. [Open a captured event](https://wildedge.dev/demo/wildedge-demolabs/car-classifier/events?hasAttachments=true&show-details=true&highlighted-event=demo-car-event-33&attachment-id=demo-car-attachment-33&hours=168). Compare the white SUV in **Attachments** with the reported **Honda CR-V** prediction at **98%** confidence.
2. [Open Car review sample](https://wildedge.dev/demo/wildedge-demolabs/car-classifier/datasets/car-review-sample?hours=168). Find the row for `demo-car-event-33`. The table shortens event IDs, so hover over the event link to see the full ID. If the dataset preview is blank, follow the event link to inspect the photo and prediction.
3. [Open Low-confidence review](https://wildedge.dev/demo/wildedge-demolabs/car-classifier/datasets/low-confidence-review?hours=168). Follow a row’s event link and compare the captured photo with the reported prediction. Consider whether the image gives you enough evidence to confirm the result.

<figure class="workflow-shot">
  <a href="/images/workflows/event-attachment.jpg"><img src="/images/workflows/event-attachment.jpg" alt="The selected car inference shows its captured photo and Honda CR-V prediction." width="2304" height="1445" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>Start at the inference event so you can see exactly what was captured before opening the same example in the dataset.</figcaption>
</figure>

## Build a dataset in your project

1. **Find a small batch.** In **Events**, choose a short time range, filter to your classifier, and select **Attachments → Has attachments**. Add a confidence filter if you want to focus on uncertain predictions. Open one event to confirm the photo is available.
2. **Save the matching events.** Select **Add all to dataset** and check the estimate. The batch includes matches beyond the visible page. Narrow the filters if there are too many, then choose **New dataset**, name it, and confirm **Add to dataset**.
3. **Review the photos.** Open the dataset once the items are ready and sort by **Least confident**. In the item panel, mark a correct classification **Pass**. For a wrong classification, set the correct label. Use **Unscorable** when the photo lacks enough detail for a judgment.
4. **Read the scorecard.** Open **Analysis** to check how many items you reviewed and the accuracy among items with a Pass or Fail verdict. Use the counts to return to examples that need attention.
5. **Take the results with you.** Choose **Export → Download ZIP** to save item metadata and captured inputs, or [send labelled images to Edge Impulse](/datasets-and-training/training) if your project has a training integration.

::: tip Pick examples for the question you want to answer
A low-confidence batch helps you investigate uncertain predictions. To estimate quality across production traffic, also sample ordinary calls across labels, devices, and conditions. Low confidence alone does not establish that a prediction was wrong.
:::

[Set up content capture](/datasets-and-training/capture#capture-content-in-your-app) · [See dataset review and scoring options](/datasets-and-training/datasets#score-a-dataset)
