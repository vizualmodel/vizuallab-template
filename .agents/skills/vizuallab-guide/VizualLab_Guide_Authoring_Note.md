# VizualLab Guide authoring note

Defaults for model authors · updated December 2026

The Guide gives a visitor two ways into a model. Discover answers “What can I investigate?” Theory answers “How does this model work, and when can I trust it?” The model team owns the Guide and can adapt these conventions to its subject.

## Discover

Open with the Guide navigation, followed immediately by the experiments. Reserve the model masthead, introductory illustration and extended introduction for Theory. Place **Save current setup as experiment** beside the Discover controls.

Give each experiment one equal-sized tile with a preview, a short title, one or two sentences and two actions. **Open experiment** leads to its page. **Run experiment** applies the saved setup through the model and opens its observations. If starting a run would discard current work, offer to preserve it first. Choose a preview that helps someone select the experiment. For Earth–Mars separation, a preview of the distance curve tells the reader more than a second picture of the planets. The bundled image supplies the default; a personal recording can replace it with a snapshot or playable movie.

List experiment titles on the left in tile order. Selecting a title moves focus to its tile. On a narrow screen, collapse the list into an “Experiments” menu. Generate the list and tiles from the same records so a new experiment appears in both.

A thin `discover.md` can supply a page title, an optional sentence of context and an ordered list of curated experiment IDs. The Guide renders the catalogue into the resulting HTML and includes the user's saved experiments. A model that needs no editorial introduction or custom order can generate Discover directly.

## Theory

Author `theory.md` as a readable, illustrated article and render it to HTML. Give the model its full title and introduction here. Explain what it computes, the assumptions that matter, and where its predictions have been checked. Link from an assumption to an experiment where the reader can see its effect. Model authors choose the depth and imagery appropriate to their audience.

## One experiment, one Markdown entry

Keep each experiment in its own folder. Put the tile fields in YAML front matter at the top of `experiment.md`. Use the Markdown body for the full page. Keep its preview image and the model's own exported settings alongside it. This gives an author one place to change the experiment and lets the model reuse its existing recipe reader. Settings may differ substantially between models.

An illustrative Gravitational Dynamics entry follows. The filenames and fields show an authoring convention.

```markdown
---
id: earth-mars-one-year
title: A year of Earth–Mars separation
summary: Follow the changing distance between the two planets over one year.
image: distance-preview.png
image_alt: Earth–Mars distance plotted against time
recipe: setup.json
---

How does the distance between Earth and Mars change over a year?

Run the experiment and open the separation plot. Find the lowest point
in the displayed interval. Does it fall inside the year or at an endpoint?

Try shifting the starting date by six months. How does the answer change?
```

Render the title and run action on the full page using the same metadata and recipe as the tile. The recipe should capture the inputs and observation choices needed to repeat the experiment, including its initial conditions and time interval. Use the model's export to populate it. A plot generated from an actual run makes a good preview. Use a neutral placeholder while a preview is unavailable.

## Saving a personal experiment

On Discover, **Save current setup as experiment** opens a small dialog. Require a name and optionally ask “What are you investigating?” Capture the actual setup and selected observations when the user invokes the action. Save a local, rerunnable experiment and show its tile in Discover, marked as personal. Keep existing scenarios accessible when adopting this layout.

When an agent is available, give it the captured recipe and the user's question to draft the summary and experiment text for review. Saving and rerunning should also work offline with a simple generated entry. A saved setup describes a run the user can perform. Include a finding only when an actual result supports it. Let the user export the experiment folder or deliberately contribute it to the model repository later.

## Recorded previews and local attachments

Use the shared shell’s **Record** dialog to capture model output. Offer the model’s supported snapshot, live movie and retained-result movie targets. For accelerated calculations that suspend live visualization, generate movies from retained results. Recording settings and movie playback remain independent of scientific computation.

**Use as experiment preview** saves a personal recording and selects it for the captured source experiment. The tile and detail page use the same recipe ID, with current observations displayed separately. Browsing an experiment page does not associate an unrelated running calculation with it. Snapshots display as images; movies have playback controls and do not autoplay. A movie’s **poster** is its still cover before playback. **Use current frame as poster** selects that cover; save the preview afterwards to keep the choice.

**Save to local attachments** keeps additional takes without selecting a new Guide preview. **Record → Local attachments** lets users reopen/play, download, select previews or remove saved recordings. **Use as experiment preview** also stores its recording there. These files and preview choices live in browser storage for the app address, independently of bundled Guide assets.

The shared **Download** section offers Movie (Snapshot for PNG), Poster, Metadata and All. All downloads one ZIP with those three files. Use these portable files when archiving or deliberately updating bundled content; do not persist browser `blob:` URLs in Markdown. The experiment-folder export is a separate model-owned operation: check what it includes before claiming that it contains personal recordings.

## Themes

Give model authors a few visual starting points and let readers select among the themes a Guide offers. For example, a light field-notebook theme might pair a serif heading with warm paper tones, and a dark observatory theme might use a condensed heading and a cool accent. Implement these as small stylesheets with named CSS properties for typography, page and tile surfaces, text, borders, actions and keyboard focus. Authors can override individual properties while using the same Markdown and layout. Check that labels and actual model plots stay legible in every theme, especially plots exported with a transparent background.
