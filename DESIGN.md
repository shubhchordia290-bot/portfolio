---
name: Shubh Chordia
description: A personal portfolio set as a Swiss International Style poster series.
colors:
  signal-red: "#e2231a"
  ink: "#0d0d0d"
  ink-2: "#4a4d52"
  paper: "#ffffff"
  grid-rule: "#c9ccd1"
  on-red-2: "#ffe3e1"
typography:
  display:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(3.6rem, 15.5vw, 15rem)"
    fontWeight: 850
    lineHeight: 0.84
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(2.4rem, 5vw, 4.5rem)"
    fontWeight: 800
    lineHeight: 0.95
    letterSpacing: "-0.035em"
  title:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(1.6rem, 2.4vw, 2.2rem)"
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  body-large:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.3rem"
    fontWeight: 400
    lineHeight: 1.45
  body:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.5
    fontFeature: "tnum"
  label:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 700
    lineHeight: 1.5
rounded:
  none: "0px"
spacing:
  pad: "clamp(1.25rem, 3.2vw, 3rem)"
  gap: "clamp(0.75rem, 1.6vw, 1.5rem)"
  section: "clamp(4rem, 10vw, 8rem)"
  col8-x: "calc(var(--pad) + 7 * ((100% - 2 * var(--pad) - 11 * var(--gap)) / 12 + var(--gap)))"
components:
  button-on-red:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "0.95rem 1.4rem"
    typography: "{typography.label}"
  button-on-red-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
  button-primary:
    backgroundColor: "{colors.signal-red}"
    textColor: "{colors.paper}"
    rounded: "{rounded.none}"
    padding: "0.95rem 1.4rem"
    typography: "{typography.label}"
  button-primary-hover:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
  index-row-hover:
    backgroundColor: "{colors.signal-red}"
    textColor: "{colors.paper}"
---

# Design System: Shubh Chordia

## Overview

**Creative North Star: "The Swiss Poster Series"**

Every page is a strictly gridded poster where type is the image. White stock, black ink, one signal-red field per page, and a cool grey hairline grid that shows the twelve columns the poster is built on. One grotesk family carries everything, set flush-left and ragged-right; the display sizes are at poster scale, heavy and tight, and they are allowed to run across the red field.

Geometry is the only ornament: a red field, a black rule, a circle, a column, a set of bands. There are no photographs, no gradients as decoration, no shadows and no rounded corners. Density is low on the plates and calm in the reading sections, where content sits in fixed column spans (heads in columns 1-3, prose from column 5) so every page reads as one series.

The poster is static. Motion is confined to the red wipe under index rows, the arrow nudge on actions and the thickening link underline.

**Key Characteristics:**
- 12-column grid, visible as grey hairlines behind poster plates.
- One red field per page; everything else is black, white and grey.
- One family (Archivo variable), weights 400 to 850, negative tracking at display sizes.
- Square corners and flat surfaces everywhere; black rules (1px and 2px) do the structuring.
- Content stacks as full-width horizontal rows: index rows, experience bands, diary entries, principles.

## Colors

A three-ink poster palette: paper, ink and one signal red, with a grey only for the grid and secondary text.

### Primary
- **Signal Red** (signal-red): the page's single field (the landing hero field, the inner-page plate shape), the primary action on ink, the hover wipe under index rows, link underlines and text selection. White text on it passes AA (about 4.7:1).

### Neutral
- **Poster Ink** (ink): all type, all structural rules, the contact close band, focus outlines, the scrollbar thumb.
- **Second Ink** (ink-2): secondary text such as organisation names under a role, and placeholder text.
- **Offset Paper** (paper): the page stock and type on red or ink.
- **Grid Hairline** (grid-rule): the visible column lines behind the hero and plates; never used for type.
- **Red Tint** (on-red-2): reserved secondary text on red. Defined as a token but not yet used by any shipped element.

### Named Rules
**The One Field Rule.** Each page carries exactly one red field (the hero field, or one plate shape). Red elsewhere is limited to small signals: underlines, the hover wipe, the action block on ink.

**The Hairline Is Not Ink Rule.** Grey is for the grid and secondary text only. Rules that divide content are black.

## Typography

**Display Font:** Archivo (self-hosted variable, 100-900 axis) with Helvetica Neue, Arial, sans-serif
**Body Font:** Archivo, same stack
**Label/Mono Font:** none; labels are Archivo at weight 600-800

**Character:** One grotesk at every role, contrast made by size and weight rather than by pairing. Display is near-black weight (850), tight leading (0.84-0.86) and tracked in (-0.04em). Numbers are tabular site-wide.

### Hierarchy
- **Display** (850, clamp(3.6rem, 15.5vw, 15rem), 0.84): the landing name only, one word per line. Inner-page plate titles use the same weight and tracking at clamp(3rem, 11vw, 10.5rem), line-height 0.86.
- **Headline** (800, clamp(2.4rem, 5vw, 4.5rem), 0.95): index-row titles and the contact close heading.
- **Title** (800, clamp(1.6rem, 2.4vw, 2.2rem), 1.1): role names, diary entry titles, principle heads. Lead paragraphs use the same size at 600.
- **Hero line** (700, clamp(1.9rem, 3.4vw, 3.25rem), 1.12, -0.02em): the one-line headline in paper on the landing red field.
- **Body large** (400-500, 1.3rem, 1.35-1.45): prose paragraphs, plate subtitles, principle text. Prose caps at 68ch.
- **Body** (400, 1.0625rem, 1.5; diary bodies 1.6): running text and index descriptions.
- **Label** (600-800, 1.0625-1.3rem): the name mark (800, 1.3rem), nav links (600), dates (700), section heads (800, 1.3rem). Never uppercase, never letterspaced open.

### Named Rules
**The Type Is The Image Rule.** No pictures stand in for a headline. Scale and weight of Archivo do the visual work.

**The Flush-Left Rule.** All type is flush-left, ragged-right, with `text-wrap: balance` on headings and `pretty` on paragraphs. Nothing is centred.

## Layout

A 12-column grid (`repeat(12, minmax(0, 1fr))`) with `gap` gutters and `pad` side margins, applied to header, sections, plates and the close band. Recurring spans: section head 1-3, prose 5-11 (wide prose 5-12); in rows, date/when 1-2, title 3-7, detail 8-12; principles head 1-5, text 7-12; index rows title 1-7, description 8-11, arrow 12.

The landing hero fills the first viewport (`100svh` minus header): the name spans columns 1-11, a red field five columns wide bleeds off the right edge, and the hero line and action sit in columns 9-12 on the red. Inner pages open with a plate (min-height clamp(22rem, 62vh, 40rem), content bottom-aligned) closed by a 2px black rule. Plate subtitles sit on a paper ground (0.2rem block padding, sized to their text) that knocks the hairlines out from behind them. Sections breathe at `section` vertical padding and are separated by 1px black rules.

`col8-x` is the x of the column-8 grid line, `calc(pad + 7 × (column + gap))`. Rectilinear red geometry registers its left edge to it: the landing field (inset 0 0 0 col8-x, five columns to the bleed), the Experience bands (clipped at col8-x) and the IVB Diaries column (starting at col8-x, two columns plus one gutter wide).

**The Snap To Grid Rule.** Red geometry starts and ends on grid lines (use `col8-x` or another column line computed the same way), never on a percentage. Two exceptions: the circle is placed freely (right 4%), and at 860px and below, where the hairlines are hidden, the bands clip at 70% and the column is 24vw wide on the right edge.

**The Hairlines Behind Display Only Rule.** Grid hairlines may run behind display type and red geometry, never behind body text; body text on a plate gets a paper ground.

At 860px and below every span collapses to full width, the hero field becomes a full-bleed red block under the name, the grid hairlines are hidden, and nav wraps under the mark. Under 420px the Contact nav item is dropped (the close band is still on the page).

## Elevation & Depth

None. The system is completely flat: no `box-shadow`, no blur, no tonal layering. Depth is only stacking order, used so that type can cross the red field (field at z 0, type at z 1).

### Named Rules
**The Printed Flat Rule.** Nothing floats. Separation comes from black rules, the red field and the ink close band.

## Shapes

Square corners throughout (0px). The one curve is geometric and deliberate: the circle, used as the red plate shape on Learning Philosophy . Plate shapes are a vocabulary of three: circle (Learning Philosophy), horizontal bands clipped to the right of the plate (Experience), a vertical column (IVB Diaries). New inner pages pick one shape, red, behind the title. Rules come in two weights: 1px for the header base, sections, entries and principles; 2px for index rows, experience bands and plate bottoms.

## Components

### Buttons
Flat, rectangular blocks with an arrow.
- **Shape:** square (0px), 2px border in the fill colour.
- **On red (hero):** paper block, ink text, 700 weight, 0.95rem 1.4rem padding.
- **Primary (on ink close band):** signal-red block, paper text.
- **Hover / Focus:** colours invert (on red: to ink; on ink: to paper) over 0.25s on the shared ease; the arrow slides 4px right. Focus is a 3px outline offset 3px, ink on paper and paper on red or ink.

### Links
Ink text with a 2px signal-red underline at 0.22em offset; hover thickens it to 4px. No colour change.

### Navigation
The name mark (800, 1.3rem) left, four links (600) right, on paper with a 1px ink base rule. The current page and hovered links get a 4px red underline at 0.35em offset.

### Index Row (signature)
A full-width link row on the 12-column grid between 2px ink rules: headline-size title, body description, SVG arrow. On hover or focus a red field wipes in from the left via `clip-path: inset()` over 0.55s, the text turns paper and the arrow moves 6px right. The wipe extends into the side margins.

### Poster Plate
The opening of every inner page: visible grid hairlines, one red shape, the page title at plate display size crossing the shape, a body-large subtitle in columns 1-6 on a paper ground that knocks out the hairlines, a 2px ink rule beneath. Rectilinear shapes snap to `col8-x`.

### Rows: Bands, Entries, Principles
Content collections are stacked full-width grid rows, newest first. Experience bands (2px rules, last one closed) put when / role and organisation / detail in 1-2 / 3-7 / 8-12. Diary entries use the same spans with 1px rules and 1.6 body leading. Principles put the head in 1-5 and the text in 7-12 with 1px rules. Add new roles or entries by repeating the row; never switch to cards.

### Close Band
Ink background, paper type, headline-size heading in columns 1-8, the red primary button with the email address beside it as a text link (1.3rem, 600, red underline), social links at 1.3rem, a 1px dark rule and small grey footer line.

### Unprinted Placeholder
A dashed outline slot (1.5px) holding bracketed copy the owner has not written yet; white dashes on red and ink. It is a temporary content marker, removed as real copy lands, not a decorative element for new surfaces.

## Do's and Don'ts

### Do:
- **Do** place every element on the 12-column grid using the recurring spans listed in Layout.
- **Do** give each page one red field and keep all other red to underlines, the wipe and the action.
- **Do** set display type in Archivo at 800-850 with negative tracking (-0.035em to -0.04em) and tight leading.
- **Do** snap rectilinear red geometry to grid lines (`col8-x`), and keep hairlines out from behind body text.
- **Do** separate content with black rules (1px or 2px), never with boxes or backgrounds.
- **Do** add new diary entries, roles and principles as another full-width row of the existing pattern.
- **Do** keep motion to the index wipe, arrow nudges and underline thickening, all disabled under reduced motion.

### Don't:
- **Don't** round corners, add shadows, blurs or gradients-as-decoration.
- **Don't** introduce a second accent colour or a second typeface.
- **Don't** centre type or set it in uppercase tracked labels.
- **Don't** lay collections out as card grids.
- **Don't** animate the poster itself (name, plate, shapes).
