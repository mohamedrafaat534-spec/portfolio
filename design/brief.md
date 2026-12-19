# Design brief

Source: the interview, without Stitch
Mood: loud, curious, precise. Minimal and precise with a technical edge, crisp black-and-gold contrast, lists instead of boxes, and generous whitespace.

## Style

- Style: Modern, with a Technical touch: monospace dates and labels.
- Feel: loud, curious, precise.
- Personal detail: a subtle film-strip perforation divider (thin repeating squares in the muted colour) between major sections.
- Motion: subtle and short, 150 to 300 ms: things settle into place, nothing bounces. When the visitor prefers reduced motion, nothing moves.

## Colours

| Token | Light | Dark | Used for |
|---|---|---|---|
| background | #fafaf9 | #111211 | page background: soft white (light), near-black (dark) |
| surface | #f1f1ef | #1b1c1b | the rare box, code |
| text | #1b1b1a | #ececea | headings and body text |
| muted | #5f5f5b | #a1a19c | secondary text, dates, section headings, dividers |
| accent | #8a6500 | #e5b842 | links on hover, focus ring, buttons, progress line: gold |
| on-accent | #ffffff | #111211 | text on an accent-coloured button |

## Type

| Role | Font | Size | Weight |
|---|---|---|---|
| headings | "Geist", system-ui, sans-serif | name 1.5rem, section 1rem, project 1rem | 600 |
| body | "Geist", system-ui, sans-serif | 1rem, line height 1.6 | 400 |
| details | "JetBrains Mono", ui-monospace, Menlo, Consolas, monospace | dates and labels 0.875rem | 400 |

## Shapes

- Corner radius: none on lists; 0.375rem only where something must look clickable; the photo is round.
- Borders: thin dividers between list items, 1px in the muted colour thinned out; subtle repeating square film-strip perforations between sections.
- Shadows: none.

## Layout

- One column, at most 40rem wide, centred, text flush left, with 1.25rem space at the sides on phones.
- 5rem between sections, 1rem between items in a list.
- Projects: a borderless list, one below the other; no cards and no columns.

## Components

- Links: text colour, underlined in the muted colour; the gold accent on hover, and keyboard focus shows a 2px accent ring.
- Projects: the title, one line of description in the muted colour, then the links in a row.
- Skills: a plain list in the muted colour, separated by middle dots.
- Section headings: small, in the heading font, in the muted colour.
- Dates and labels: in the details monospace font (`JetBrains Mono`), in the muted colour (the Technical touch).

## Signature

- Move: Reading progress line
- Guide: guides/ui-atoms/scroll-progress-indicator.md
- Where: a thin gold accent line at the very top of the window that grows from left to right as the visitor scrolls.

## Sections

1. `bio`: the name, headline, pitch, highlights, availability, location, languages, and bio paragraphs.
2. `events`: DevFest Cairo '26 workshop attendance (kept here as there are no GitHub projects in `site/content.json` yet; `projects` will lead once added).
3. `links`: LinkedIn and email.
4. `cv`: experience, education and skills.
