---
name: vizuallab-guide
description: Create or revise a model’s VizualLab Guide, including Discover, Theory, themes, runnable experiments and recorded previews. Use when changing how users discover, save, run or preview experiments through the Guide.
---

# Author a VizualLab Guide

Read the relevant section of the [Guide authoring note](./VizualLab_Guide_Authoring_Note.md). Use its layout, authoring, and theme conventions as defaults. Adapt them when the model or the requested investigation calls for a different presentation.

Inspect the model’s existing Guide and the code that serves the affected page or action. Keep the change scoped to the request.

## Create or revise a Guide page

Edit the Markdown source when the page is generated from Markdown. For Discover, derive the tiles and navigation list from the same experiment entries. For Theory, ground explanations of the model’s assumptions, capabilities, and limits in its scientific documentation and validation evidence.

Open the changed page through the VizualLab Guide control and check the affected navigation, content, or theme in the rendered page.

## Add or revise a runnable experiment

1. State the question the user can investigate and identify the observation that will help answer it.
2. Configure the experiment in the model and capture its setup using the model’s existing recipe format. Include the initial conditions, run settings, and selected observations needed to reproduce it.
3. Keep the experiment text, tile metadata, recipe, and preview together using the convention in the authoring note. Use the same recipe for the tile and the experiment page.
4. Run the experiment from Discover and from its detail page. Check that each opens the intended observation with the advertised settings. For a time series, check the quantity, units, and interval. Base any reported finding or result preview on an actual run.

When changing how users save personal experiments, capture the live model settings directly. An agent may draft the description from that capture. Verify that a saved experiment can be reopened and rerun after restarting the model, including with the agent disconnected.

## Recording and experiment previews

When integrating recording, reuse the shared shell’s Record dialog, storage and `ExperimentPreview`; consult the installed shell’s README and capture contract. Models supply targets, capabilities, rendering and source identity. For accelerated calculations that suspend visualization, use retained-result capture where supported and explain unavailable choices.

Use the same stable recipe ID for the tile, detail page and captured-source association, retaining distinct run/case identities. Associate the source when applying or running the setup, never merely by browsing a page. Follow the model’s provenance rules when scientific inputs change.

Show the selected preview on both Guide views, including alongside current observations: PNG as an image, MP4 with controls and its poster, without autoplay. Personal media stays browser-local; keep bundled assets as fallbacks. See [recorded previews and local attachments](./VizualLab_Guide_Authoring_Note.md#recorded-previews-and-local-attachments) for poster selection, saving, browsing and portable downloads.

Verify actual snapshot/movie display and playback, association, coexistence with current observations and reload persistence. Capture and preview playback must preserve scientific state.
