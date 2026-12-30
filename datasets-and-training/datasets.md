---
title: Datasets
description: Collect production inferences with their inputs and outputs, review and label them one at a time or in bulk, and export them for evaluation or training. Works for images, audio, video, documents, text, chat and sensor data.
---

# Datasets

Turn production inferences into a set of examples your team can inspect, label, check, and export. Start with a question such as *Which car photos does our model struggle with?* Filter the events, save the examples together, and review the predictions against the original photos.

[Walk through your first dataset](/datasets-and-training/first-dataset) · [Open the car classifier demo](https://wildedge.dev/demo/wildedge-demolabs/car-classifier/datasets/car-review-sample?hours=168)

<figure class="dataset-example">
  <img src="/images/workflows/car-review-example.webp" alt="Rear view of a white SUV from the car classifier demo." width="768" height="452">
  <figcaption>
    <strong>Honda CR-V · 98% confidence</strong>
    <span>Compare the captured photo with the prediction in the <a href="https://wildedge.dev/demo/wildedge-demolabs/car-classifier/events?hasAttachments=true&amp;show-details=true&amp;highlighted-event=demo-car-event-33&amp;attachment-id=demo-car-attachment-33&amp;hours=168">source event</a>.</span>
  </figcaption>
</figure>

1. **[Collect examples](#create-a-dataset)** from filtered events or save them one at a time.
2. **[Review and score](#review-items-one-at-a-time)** by correcting labels, writing reference answers, and running checks on saved outputs.
3. **[Use the results](#download-or-export)** by downloading a ZIP, reading the manifest, or sending labelled images to Edge Impulse.

Dataset items keep a saved copy of the event and retain access to its captured files after the source event expires. Only content captured with the original event is available to review.

## What a dataset can hold

A dataset accepts any inference event. Each item shows the files and text your app sent with it:

| Content | How it appears |
| --- | --- |
| **Images** | Thumbnail in the table, full view in the item panel. Detection boxes can be shown over the image. |
| **Audio** | Player in the table and the item panel. |
| **Video** | Player in the table and the item panel. |
| **PDF** | Inline document preview. |
| **Text and JSON files** | Inline preview, for prompts, completions, sensor windows or structured outputs. |
| **Chat** | The last user message in the table and the full conversation in the item panel. |
| **Input and output summaries** | Short text your app sent instead of a file. These work without attachment capture. |

An item can have several input and output files, for example a photo with a question, or a voice command with its transcript. Step through them with the arrows on the preview.

<figure class="workflow-shot">
  <a href="/images/workflows/dataset-modalities.jpg"><img src="/images/workflows/dataset-modalities.jpg" alt="Four dataset items: a car photo with a spoken question and its answer, an invoice PDF with the extracted fields, an accelerometer window and a support chat." width="1536" height="1841" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
</figure>

Files need [attachment capture](/datasets-and-training/capture#capture-content-in-your-app). Without it, items show only the event and its summaries.

## Create a dataset

In **Events**, filter the Event Explorer and select **Add all to dataset**, or open a single event and select **Add to dataset**. Choose an existing dataset or create one in the picker. You can also start with **New dataset** in **Datasets** and add events later.

For a batch, check the estimate before you add it. The dataset shows **Adding** while the background job runs. See the [walkthrough](/datasets-and-training/first-dataset#build-a-dataset-in-your-project) for the full flow.

An agent connected over [MCP](/mcp) can inspect saved datasets with `list_datasets` and `list_dataset_events`. Use the dashboard to create a dataset and add items.

## Find the items to review

- **Analysis charts.** **Confidence distribution**, **Top predictions** and **Feedback signals** show where the model was unsure, what it predicted and how users rated the results. Select a bar to filter the items.
- **Review queues.** Start in **Needs review**, return to **Reviewed**, or look for **Failed checks** and **Missing output** when those queues appear.
- **Filters.** Narrow by prediction, feedback, confidence, model, device, input modality, event type or who added the item.
- **Search.** Find items by text, label or event ID.
- **Sort.** Order by newest or oldest event, recently added, or least or most confident. **Least confident** is a good place to start reviewing.

Filters, search and sort are kept in the URL, so you can share a filtered view.

## Review items one at a time

Click a row to open it in the item panel. The panel shows the input and output side by side, the label, user feedback, and the event's details. Use **Open in Event Explorer** to see the original event and its run while the source event is still available.

The panel is built for going through items quickly from the keyboard:

| Key | Action |
| --- | --- |
| <kbd>1</kbd>-<kbd>9</kbd> | Set one of the suggested labels and go to the next item |
| <kbd>L</kbd> | Type a new label |
| <kbd>C</kbd> | Clear the label you set |
| <kbd>X</kbd> or <kbd>Delete</kbd> | Remove the item from the dataset and go to the next one |
| <kbd>J</kbd> / <kbd>K</kbd> or the arrow keys | Next or previous item |
| <kbd>Esc</kbd> | Close the panel |

The suggested labels are the most common predictions in the dataset. For classification, accepting the prediction sets it as the reviewed label. Setting a different label records a Fail and saves the correction. The item retains the original prediction alongside the reviewed label. Press <kbd>?</kbd> in the item panel for the shortcuts available for the current item.

Use **Copy link to this item** to send a teammate straight to an item.

### Review text and chat responses

For text and chat outputs, the panel asks whether you would accept the response for that input:

| Key | Action |
| --- | --- |
| <kbd>P</kbd> | **Pass** and go to the next item |
| <kbd>F</kbd> | **Fail** |
| <kbd>U</kbd> | **Unscorable**, when the item can't be judged either way |
| <kbd>1</kbd>-<kbd>8</kbd> | Say why: Wrong, Made up, Ignored context, Too long, Truncated, Refused, Bad format, or Bad input |

Under **Ideal answer**, save the response you wanted. **Use response as draft** starts from the model's reply. For structured extraction, save expected JSON for **JSON field match**. For audio transcription, save a corrected transcript for the error-rate checks. Marking a transcript **Pass** uses the saved output as its reference.

<figure class="workflow-shot">
  <a href="/images/workflows/dataset-text-review.webp"><img src="/images/workflows/dataset-text-review.webp" alt="Item 1 of 3: the customer asked for a desk lamp they ordered, the assistant said the lookup kept returning the same page, the ideal answer says to stop when search_orders returns no next cursor, and the review is set to Fail." width="853" height="480" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>A failed support reply, saved with the answer the assistant should have given.</figcaption>
</figure>

## Score a dataset

Open **Analysis** to see a scorecard for each kind of output. It shows how many items were reviewed and the pass rate, or accuracy for classifications, with the counts that passed, failed, or were unscorable. Select a count to filter the items. Pass rate and classification accuracy divide passes by the number of items marked Pass or Fail. Unscorable items count toward review coverage but are excluded from the rate. For example, 9 passes, 3 fails, and 2 unscorable items give a 75% pass rate and 14 reviewed items.

<figure class="workflow-shot">
  <a href="/images/workflows/dataset-scorecard.jpg"><img src="/images/workflows/dataset-scorecard.jpg" alt="Order pagination loops dataset with 12 items. The Analysis scorecard for text shows a 75% pass rate from human review, 12 of 12 reviewed, 9 passed and 3 failed, above the reviewed items." width="2160" height="1350" loading="lazy"><span class="workflow-shot-open">Open full-size screenshot</span></a>
  <figcaption>Nine of twelve support replies passed human review. The three failures are the pagination loop.</figcaption>
</figure>

**Checks** score eligible items automatically, alongside human review. Select **Add check** and pick one that fits your outputs:

| Check | Fails an item when |
| --- | --- |
| **Output complete** | A text output stopped at the model's token limit. On by default for datasets with text. |
| **Valid JSON** | A text output is not a JSON object or array. |
| **Latency budget** | The call took longer than the budget you set. |
| **Minimum confidence** | A classification or detection is below the confidence you set. |
| **Exact match** | A text output differs from the item's expected answer, after case folding, removing punctuation, and normalizing whitespace between words. |
| **JSON field match** | Any field of the expected JSON differs from the output. |
| **Word error rate** and **Character error rate** | A transcript differs from its reference by more than the maximum rate. |

Checks that compare against a reference use the expected answer, JSON, or transcript saved in the item panel. Items without a required reference show **no reference yet**. A check can also mark an item unscorable when evidence is missing, such as a stop reason for **Output complete** or full output text for **Valid JSON**.

### Judge chat responses with an LLM

An **LLM judge** scores chat responses against a rubric, using a model through an OpenRouter integration from the **LLM Integrations** card in company **Settings**. Company admins can set up one judge per dataset.

1. Select **Add check**, then **LLM judge**. Choose the provider and model, and edit the rubric.
2. Run a **Pilot** first. It compares the judge with recent human Pass and Fail reviews and reports how many it agreed with, with each disagreement listed.
3. When the agreement looks right, run it on the **Entire dataset** or on **Selected items**. **Estimate cost** shows the number of items and the expected cost first.

Use saved text chat or generation items with both an input and a response. Runs accept up to 1,000 items at a time. Items with missing text or requests that exceed the size limit are skipped. Use **Skip scored items** to avoid rescoring items with results.

Running a judge sends the saved input, response, and ideal answer, when present, to the provider. Human verdicts stay in WildEdge.

## Change many items at once

Select rows with their checkboxes, or use **Select all matching** to select all items that match your filters within the 1,000-item limit. You can set or clear verdicts, set or clear labels, or remove selected items. Use **Undo** in the confirmation notice to reverse a change.

## Download or export

| Option | What you get |
| --- | --- |
| **Download ZIP** | A metadata file per item plus its input files, prepared in your browser. The dialog shows progress, the file types included and any files that could not be downloaded. The browser caps the input payload at 128 MiB. |
| **API access** | A paginated manifest endpoint that returns every item with presigned file URLs, for scripts and training pipelines. |
| **Export to training** | Sends input images and their labels to Edge Impulse. [Track training exports](/datasets-and-training/training). |


A ZIP can contain partial results if it reaches the size limit or a page fails to load. Check the completion status before using the archive. Look for `_missing_input_files.json` for files that failed to download and `_export_incomplete.json` if a manifest page failed to load.

### Read the manifest

Open **Export → API access** and copy the manifest URL. Sign in with an account that can access the project. While signed in, open a page in your browser to inspect the JSON:

```text
/api/company/<company>/projects/<project>/datasets/<dataset>/manifest?page=1&page_size=25
```

The response contains `rows`, `total`, `page`, and `page_size`. Increment `page` until you have read all `total` rows. Rows carry the source event ID, any review fields, and file links where available. Download the files promptly because presigned URLs expire after one hour.
