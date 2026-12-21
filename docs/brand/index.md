# Mermaiden brand guide

![Mermaiden in navy and turquoise on warm white](logo-light.svg)

**Let the machine draw. Keep the meaning.**

Mermaiden is a Python library that lets people and agents take turns editing a diagram and export it as Mermaid text.

## When to use Mermaiden

Use Mermaiden when an editor, documentation tool or agent needs to change the same diagram over time. You can
save a snapshot, hand it to an agent and review the result. The agent restores the snapshot and submits two
commands in one batch to rename a participant and add a message. Mermaiden validates the batch. If the message
points to a missing participant, Mermaiden rolls back the rename too. You can correct the target and try again.

Pass the [snapshot](../how-to/persist-and-restore.md) to the next editor. Generate Mermaid text to show the
diagram in a document. The checks catch broken references. You still decide whether the diagram describes the
right system.

Mermaiden is independent of the [Mermaid project](https://mermaid.js.org/), which provides the diagram
syntax and renderer.

## Logo and symbol

![Mermaiden in warm white and bright turquoise on navy](logo-dark.svg)

The two ends of the M connect through a turquoise node. The dot over the **i** repeats that node in the wordmark.
Use the full logo where readers first encounter the name. Keep the space around the lettering and scale the whole
image proportionally.

Each logo includes its background. The standalone symbols are transparent.

- For light surfaces, use the [logo on warm white](logo-light.svg) or the [navy M](symbol-light.svg).
- For dark surfaces, use the [logo on navy](logo-dark.svg) or the [warm white M](symbol-dark.svg).

On a narrow screen, let the logo shrink to the available width. When space is tight and the name is already
visible, use the symbol. In a browser tab, use the [favicon](favicon.svg). Its heavier strokes and navy
background keep the nodes visible at small sizes.

<img src="favicon.svg" width="16" height="16" alt="Mermaiden favicon at 16 pixels">
<img src="favicon.svg" width="24" height="24" alt="Mermaiden favicon at 24 pixels">
<img src="favicon.svg" width="32" height="32" alt="Mermaiden favicon at 32 pixels">

For a logo that identifies the project, use `alt="Mermaiden"`. For a logo that links to the home page on its
own, use `alt="Mermaiden home"`. If the adjacent text already gives the same name or link destination, use
`alt=""` on the decorative image. Keep the tagline as live text so it can wrap and scale independently.

## Color and type

- **Navy** `#0B2239` forms the lettering on light surfaces and the background of the dark logo.
- **Warm white** `#FFFAF0` forms the lettering on dark surfaces and the background of the light logo.
- **Turquoise** `#007F79` marks the center node and the dot over the i on warm white or white.
- **Bright turquoise** `#38E2CA` marks the same two points on navy or near black.

The wordmark uses custom SVG outlines and needs no font download. Preserve the spelling **Mermaiden** in prose.
Use the system sans-serif (`system-ui, sans-serif`) for headings and body text and a monospace face
(`ui-monospace, monospace`) for commands, identifiers and Mermaid source.

## Reuse

The Mermaiden name, wordmark, symbols, favicon and documentation artwork are separate from the software.
This guide grants no license to use them as your own branding or to imply endorsement. Ask the copyright
holder for written permission before copying, modifying or redistributing the artwork.

The [repository license](../../LICENSE) sets the current software terms. The proposed change to MPL-2.0 in
[#166](https://github.com/szpak-dev/mermaiden/issues/166) concerns the software. It grants no permission to
reuse the brand assets.
