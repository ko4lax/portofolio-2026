# DESIGN.md

Direction for nifnux.tech. Agents read this before touching UI, and treat it as the
gate: a change that breaks these lines is wrong even if it looks nicer.

## Direction

- **Product.** A personal portfolio for Hanif Nugraha, UI/UX designer, for people hiring
  design and front-end work.
- **Character.** Exact, editorial, a little austere.
- **World.** A printed dossier: ink on warm paper, ruled columns, footnotes.
- **Moments.** The portrait (duotone until you engage with it), the outlined display
  type in the hero, and the inverted ink panel that closes the home page. That is the
  whole colour story.
- **Signature.** Mono metadata voice: labels, dates, metrics and tags set in Plex Mono at
  11px, with hairline rules carrying the grid. No other surface gets decoration.

## Tokens

`--ink #121212`, `--ink-soft #2b2b27`, `--paper #fafaf8`, `--surface #f0f0ed`,
`--muted #5c5c57`, `--hairline #dbdbd5`. Neutral ramp `--neutral-50..900`.
Type: Archivo (display), Inter (body), IBM Plex Mono (metadata). Radii: 0. Controls are
rectangles. Everything sits on a 4px grid.

## Banned here

Hue gradients, gradient text, glows, coloured shadows, blobs, emoji as icons, pulsing or
looping decoration, `hover:scale`, `transition-all`, animating width or height, uppercase
tracked labels on body copy, `font-bold` and up, shadow-based depth.

## Do not

Change the product, the section order, or the copy's claims. Proof numbers and names come
from the source data only. New decoration is not a fix for removed decoration.
