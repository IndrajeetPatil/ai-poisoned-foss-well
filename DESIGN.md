---
version: beta
name: Poisoning the FOSS Well
description: >-
  Technical, hardware-catalogue identity modelled on oxide.computer: near-black
  canvas, light-weight Inter Tight headings, uppercase Geist Mono labels,
  hairline neutral borders, sharp-cornered panels, softly rounded images, and a
  single green accent.
colors:
  primary: "{colors.green}"
  canvas: "#0b0e12"
  raise: "#131519"
  raise-2: "#181a1d"
  stroke: "#303235"
  stroke-soft: "#1f2124"
  text-strong: "#eeeeee"
  text: "#bababb"
  text-muted: "#a3a4a5"
  text-faint: "#818284"
  green: "#00d892"
  green-soft: "#70eab7"
  green-surface: "#002923"
  red: "#ff6785"
  red-surface: "#38110b"
  yellow: "#febb55"
  yellow-surface: "#271f00"
  blue: "#8199fe"
  blue-surface: "#201b34"
typography:
  display:
    fontFamily: Inter Tight, Inter, system-ui, sans-serif
    fontSize: 2.8em
    fontWeight: 300
    letterSpacing: -0.025em
    lineHeight: 1
  heading:
    fontFamily: Inter Tight, Inter, system-ui, sans-serif
    fontSize: 1.55em
    fontWeight: 300
    letterSpacing: -0.025em
    lineHeight: 1.05
  body:
    fontFamily: Inter, system-ui, sans-serif
    fontSize: 30px
    fontWeight: 400
  label:
    fontFamily: Geist Mono, SFMono-Regular, Consolas, Liberation Mono, Menlo, monospace
    fontWeight: 400
    letterSpacing: 0.06em
    textTransform: uppercase
  mono:
    fontFamily: Geist Mono, SFMono-Regular, Consolas, Liberation Mono, Menlo, monospace
rounded:
  sm: 2px
  image: 10px
components:
  page:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.text}"
  card:
    backgroundColor: "{colors.raise}"
    border: "1px solid {colors.stroke}"
    rounded: "{rounded.sm}"
  image-artifact:
    border: "1px solid {colors.stroke}"
    boxShadow: none
    rounded: "{rounded.image}"
---

# DESIGN.md

The visual design specification of the Poisoning the FOSS Well presentation deck.

## Overview

The deck borrows the visual language of [oxide.computer](https://oxide.computer/): a
near-black canvas, large light-weight headings, uppercase monospaced labels, and
thin neutral hairlines that make every slide read like a page from a hardware
spec sheet. Colour is scarce. Green is the only accent; red, yellow, and blue
appear only as label text or status tints that encode meaning.

The deck format is Quarto RevealJS (`theme: simple`). `style.css` overrides the
theme's `--r-*` variables and defines every component; the tokens above mirror
its `--deck-*` custom properties.

## Colours

| Token | Value | Use |
| --- | --- | --- |
| `canvas` | `#0b0e12` | Slide background |
| `raise` | `#131519` | Cards, widget cells, image matting |
| `stroke` | `#303235` | Hairline borders and grid gaps |
| `stroke-soft` | `#1f2124` | Dividers inside a surface |
| `text-strong` | `#eeeeee` | Headings, emphasis, key numbers |
| `text` | `#bababb` | Body copy |
| `text-muted` | `#a3a4a5` | Secondary copy and notes |
| `text-faint` | `#818284` | Labels, sources, and captions |
| `green` | `#00d892` | Accent: links, section indices, arrows, progress bar |
| `red` | `#ff6785` | Harm, failure, and shutdown states |
| `yellow` | `#febb55` | Caution and context |
| `blue` | `#8199fe` | Neutral information and "before" states |

Each signal colour has a `-surface` tint used only behind status pills.

## Typography

- **Headings:** `Inter Tight` at weight 300 with negative tracking (`-0.025em`).
  Slide titles are 1.55em; section dividers and the title slide go larger.

- **Body:** `Inter` at weight 400 on a 30px base; emphasis switches to
  `text-strong` at weight 500 rather than going bold.

- **Labels:** `Geist Mono`, uppercase, `0.06em` tracking. Use them for
  timeline dates, status pills, captions, and card kickers that carry the
  card's headline. Drop any label that only names what follows (such as
  "Speaker", "Why it matters", or "Input 01").

- **Code:** inline code is `Geist Mono` in `text-strong`, with no background.

## Layout and components

- **Cards** (`.card`): `raise` surface, 1px `stroke` border, 2px corners. A
  card may open with a `[Label]{.card-label}` kicker when the label is the
  card's headline; add `.tone-red`, `.tone-yellow`, `.tone-blue`, or
  `.tone-green` to colour that kicker only.

- **Notes** (`.note`): caveats and boundaries; no box, just a top hairline and
  an inline label.

- **Takeaways** (`.takeaway`): one-sentence conclusions in the heading face,
  prefixed with a green mono arrow.

- **Sources** (`.source`): small, faint, centred, and always last on the slide.

- **Hairline grids:** multi-cell widgets (`.foss-inputs`, `.flood-meter`,
  `.cost-stack`, `.well-action-rail`, `.business-shock`, `.evidence__steps`)
  set a `stroke` background with 1px gaps between `raise` cells, so dividers
  are always exactly one hairline.

- **Evidence panels** (`.evidence`): native HTML stand-ins for announcements,
  with a mono header bar (`__repo`, `__status`), a title, mono metadata,
  dated steps, and an optional quote or footnote.

- **Images and embeds:** `.artifact` screenshots, the `.hero` photo, and the
  `.video-frame` get a 1px `stroke` border and 10px rounded corners, no shadow.
  The hero photo is greyscale with a mono photo-credit caption.

- **Section dividers** (`.section-slide`): oversized heading, a hairline, and
  a one-line lede.

## One fact, one place

Each fact appears once per slide. If a screenshot or panel already shows
something, cards beside it add context instead of restating it, and source
lines name the source rather than repeating headlines.

## Do's and don'ts

- **Do** keep layouts sparse and top-aligned, separated by hairlines and
  spacing.

- **Do** reserve green for interaction and structure, and signal colours for
  meaning.

- **Don't** add shadows, gradients, glows, coloured borders, or accent bars.

- **Don't** round panels beyond 2px (images take 10px) or introduce colours
  outside the palette.

- **Don't** use painted or generated illustrations; prefer evidence
  screenshots, native HTML diagrams, or the greyscale hero photo.
