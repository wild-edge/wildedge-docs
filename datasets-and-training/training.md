---
title: Training
description: Track dataset exports to Edge Impulse from your project.
---

# Training <Badge type="tip" text="Beta" /> <a class="we-demo-button" href="https://wildedge.dev/demo/wildedge-demolabs/news-reader/training?hours=168" aria-label="Open Training in the demo">See Demo</a>

Send a reviewed image dataset to Edge Impulse, then use Training to check which images arrived and which labels the export used.

<figure class="workflow-shot">
  <a href="/images/workflows/training-export.jpg"><img src="/images/workflows/training-export.jpg" alt="The export history shows completed Edge Impulse jobs and their exported image counts." width="2160" height="1250"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>The News Reader project shows two completed exports. High-confidence stories sent 8 images with the label Relevant. News review sample sent 15 images using its dataset labels.</figcaption>
</figure>

## Export a dataset

If **Training** is missing, your project may need the integration enabled.

1. In **Project → Training**, select **New training project** and enter the API key for your Edge Impulse project. Check that the integration shows **OK**.
2. Open a ready [dataset with input images](/datasets-and-training/datasets), select **Export → Export to training**, and choose the destination.
3. Choose how images will be labelled. By default, every input image needs a label set by a person. Select **Use model predictions for unlabelled items** to fall back to the top prediction where no human label exists. Any image still missing a label blocks the export. To apply one label to every image in this job, enter a **Forced label**. This leaves the dataset labels unchanged.

## Verify the export

Return to **Training** and select **Show jobs** on the destination project.

| Column | What to check |
| --- | --- |
| **Status** | Look for **Done** to confirm the job finished. |
| **Images** | Compare the number of images sent with the job total. |
| **Forced label** | Check whether the job applied one label to all images. A dash indicates the export used dataset labels. |
| **Message** | Read any error or other detail reported by the job. |
