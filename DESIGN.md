---
name: Comunidad Agua de Vida
description: The water you arrive at. Deep marine welcome, clear white water where the gift is handed over.
colors:
  abismo: "#082A36"
  mar: "#0B3442"
  marea: "#15606B"
  espuma: "#F5FAFA"
  aqua: "#DDF0F1"
  aqua-2: "#B9E0E3"
  tinta: "#0B3442"
  tinta-suave: "#3D6470"
  sobre-mar: "#E8F4F5"
  sobre-mar-suave: "#B4D3D8"
  oro: "#C9A24E"
  error: "#9B2C2C"
typography:
  display:
    fontFamily: "Cormorant Garamond, Georgia, serif"
    fontSize: "clamp(2.9rem, 9.5vw, 5.6rem)"
    fontWeight: 500
    lineHeight: 0.98
    letterSpacing: "-0.015em"
  headline:
    fontFamily: "Cormorant Garamond, Georgia, serif"
    fontSize: "clamp(2rem, 5.5vw, 2.8rem)"
    fontWeight: 500
    lineHeight: 1.05
  title:
    fontFamily: "Cormorant Garamond, Georgia, serif"
    fontSize: "clamp(1.9rem, 5vw, 2.8rem)"
    fontWeight: 500
    lineHeight: 1.1
  body:
    fontFamily: "Inter, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Inter, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "0.95rem"
    fontWeight: 600
    lineHeight: 1.4
rounded:
  md: "10px"
  lg: "14px"
  pill: "999px"
spacing:
  chip-gap: "0.5rem"
  stack: "1rem"
  section-gap: "clamp(1.25rem, 3vw, 1.75rem)"
  gutter: "clamp(1.25rem, 6vw, 4.5rem)"
  section-y: "clamp(2.5rem, 6vw, 4rem)"
components:
  button-primary:
    backgroundColor: "{colors.mar}"
    textColor: "#FFFFFF"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "1rem 1.5rem"
  button-primary-hover:
    backgroundColor: "{colors.marea}"
  button-on-marine:
    backgroundColor: "{colors.espuma}"
    textColor: "{colors.mar}"
    rounded: "{rounded.pill}"
    padding: "0.95rem 1.4rem"
  input-text:
    backgroundColor: "#FFFFFF"
    textColor: "{colors.tinta}"
    rounded: "{rounded.md}"
    padding: "0.85rem 1rem"
  chip:
    backgroundColor: "#FFFFFF"
    textColor: "{colors.tinta}"
    rounded: "{rounded.pill}"
    padding: "0.5rem 0.9rem"
  chip-selected:
    backgroundColor: "{colors.mar}"
    textColor: "#FFFFFF"
  link-pill:
    backgroundColor: "#FFFFFF"
    textColor: "{colors.tinta}"
    rounded: "{rounded.pill}"
    padding: "0.75rem 1.1rem"
  note-panel:
    backgroundColor: "{colors.aqua}"
    textColor: "{colors.tinta}"
    rounded: "{rounded.lg}"
    padding: "1.25rem 1.4rem"
---

# Design System: Comunidad Agua de Vida

## Overview

**Creative North Star: "The Water You Arrive At"**

Every page is a body of water. The visitor arrives in deep marine water, where the community
greets them in a large, quiet serif. Below (on a phone) or beside it (on a desktop) the water
turns clear and white, and that is where something is handed over: a gift, a form, a link.
The move from dark to light is the community's own story, from darkness to light, so the
palette is not decoration: it is the path.

The mood is calm, warm and unhurried. It feels like an invitation, not a church and not a
marketing funnel. Type carries the identity. The same Cormorant Garamond face used in the
community's PDFs sets every heading, so the page and the gift read as one object. The only
ornament is a thin drawn wave where the two waters meet, plus the small gold drop mark. There
are no stock heroes, no card grids, no icon rows, no gradients on text.

**Key Characteristics:**
- Two waters: drenched marine for welcome, foam white and pale aqua for giving and doing.
- Serif display in large sizes, italic serif for warm asides, Inter for everything functional.
- Pills for every action; soft 10 to 14 px corners for fields and panels.
- One ornament (the wave) and one accent (gold), both used sparingly.
- Mobile first: most visitors arrive on a phone from a reel.

## Colors

A cool marine and aqua palette that runs from deep water to sea foam, with one warm gold note.

### Primary
- **Mar, Deep Marine** (#0B3442): the community's color. Background of the welcome, the
  primary button, selected chips, h2 headings and body text on white.
- **Abismo, Abyss** (#082A36): the deepest water, top of the marine gradient and the
  browser theme color.
- **Marea, Tide Teal** (#15606B): the lighter end of the marine gradient, hover state of
  the primary button and fields, scrollbar thumb.

### Secondary
- **Oro, Drop Gold** (#C9A24E): only in the drop mark (line art and faint fills). It is
  the single warm note in the system.

### Neutral
- **Espuma, Sea Foam** (#F5FAFA): page background of the clear-water side.
- **Aqua, Pale Aqua** (#DDF0F1): confirmation panels, link hover fill, quiet surfaces.
- **Aqua 2, Shallow Aqua** (#B9E0E3): borders of fields, chips and link pills; dividers;
  focus ring on white; text selection.
- **Tinta, Ink** (#0B3442): text on light surfaces. **Tinta suave, Soft Ink** (#3D6470):
  secondary text, legends, footer.
- **Sobre mar, Foam on Marine** (#E8F4F5): text on marine. **Sobre mar suave** (#B4D3D8):
  quieter text on marine. Headlines on marine are pure white.
- **Error, Clay Red** (#9B2C2C): validation messages and invalid field borders only.

### Named Rules
**The Two Waters Rule.** Welcome and meaning live on marine; actions and forms live on
white. A form never sits on marine.
**The Single Gold Rule.** Gold belongs to the drop mark and nothing else: no gold buttons,
no gold text, no gold borders.

## Typography

**Display Font:** Cormorant Garamond 500, normal and italic (with Georgia, serif)
**Body Font:** Inter 400 and 600 (with system-ui, -apple-system, Segoe UI, sans-serif)

**Character:** A literary, gently classical serif meets a plain, honest sans. The serif
speaks; the sans works.

### Hierarchy
- **Display** (500, clamp(2.9rem, 9.5vw, 5.6rem), 0.98): the community name as h1, white on
  marine, balanced wrapping.
- **Headline** (500, clamp(2rem, 5.5vw, 2.8rem), 1.05): section headings (h2) in Mar on white.
- **Title** (500 italic, clamp(1.9rem, 5vw, 2.8rem), 1.1): warm asides like "Bienvenidos.";
  the italic serif is also used at 1.45em for the slogan line inside body copy.
- **Body** (400, 1.0625rem, 1.6): paragraphs, max width about 34 to 36rem.
- **Label** (600, 0.95rem): field labels, buttons, link pills, legends.

### Named Rules
**The Same Book Rule.** Headings use the same serif as the community's PDFs, so page and
gift look like one object. Never swap the display face for a different serif or a sans.

## Layout

Mobile is a single column: marine welcome first, the wave, then the white section. Side
padding is fluid (clamp(1.25rem, 6vw, 4.5rem)); vertical section padding is
clamp(2.5rem, 6vw, 4rem). Text columns stay narrow (30 to 40rem) even on large screens.

From 960 px the page becomes two columns: the marine welcome is sticky at full viewport
height on the left, and the white side scrolls on the right, so the wave turns vertical and
runs down their shared edge. The button that jumps to the gift on mobile is hidden on
desktop, because the gift is already in view.

## Elevation & Depth

Mostly flat. Depth comes from the water gradient (a linear marine gradient plus a faint
aqua radial glow top right), not from stacked cards. Shadows appear only on objects that are
handed over or pressed: the gift cover (a soft, low shadow plus a -2 degree tilt, as if laid
on a table) and the pill buttons (a soft dark shadow beneath that grows on hover).

### Named Rules
**The Handed Object Rule.** Only real objects (a cover, a button) cast a shadow. Panels and
sections never float.

## Shapes

Pills (999px) for every action and choice: buttons, chips, social links. Fields use 10px
corners, confirmation panels 14px, cover images 10px. The wave is the only curve drawn as
ornament: a thin line (1.2px, 35% foam) over a solid foam front that drifts slowly (26 s
loop), and stops under reduced motion.

## Components

### Buttons
- **Shape:** full pill (999px).
- **Primary:** Mar background, white Inter 600 text, padding 1rem 1.5rem, soft dark shadow.
- **Hover / Focus:** background shifts to Marea and lifts 1px; focus shows a 3px Shallow
  Aqua outline with a 3px offset (foam outline on marine).
- **On marine:** Sea Foam background with Mar text and a down arrow, used to jump to the gift.
- **Disabled:** 60% opacity with a progress cursor while the form sends.

### Chips
- **Style:** white pill, 1.5px Shallow Aqua border, Ink text at 0.92rem.
- **State:** hover darkens the border to Marea; selected fills with Mar and white text.
  They are real checkboxes, visually hidden, so they work with keyboard and screen readers.

### Cards / Containers
- No cards. The only container is the confirmation panel: Pale Aqua background, 14px corners,
  1.25rem by 1.4rem padding, serif title in Mar.

### Inputs / Fields
- **Style:** white field, 1.5px Shallow Aqua border, 10px corners, 0.85rem by 1rem padding,
  label stacked above in Inter 600.
- **Focus:** global 3px Shallow Aqua outline; hover darkens the border to Marea.
- **Error:** Clay Red border and a Clay Red message line below the form.

### Navigation
- No nav bar yet. Social links are white pills with a 20px line icon in Mar, 1.5px Shallow
  Aqua border, and a Pale Aqua fill on hover.

### The Drop Mark
A line drawing in gold: a water drop inside two concentric circles, with five short rays at
the top. It sits above the h1 on marine at 88 to 128px. It is a placeholder until the
community's own logo is defined.

### The Wave
The seam between the two waters. Horizontal on mobile, vertical on desktop, always the last
thing in the marine section, always slowly drifting, always still under reduced motion.

## Do's and Don'ts

### Do:
- **Do** open every page in marine (#082A36 to #15606B) and hand things over on Sea Foam (#F5FAFA).
- **Do** set headings in Cormorant Garamond 500 and functional text in Inter.
- **Do** use pills (999px) for every action and choice.
- **Do** keep text columns at 30 to 40rem.
- **Do** stop all motion under prefers-reduced-motion.

### Don't:
- **Don't** put forms or long reading on marine.
- **Don't** use gold (#C9A24E) outside the drop mark.
- **Don't** add card grids, stock hero photos with text over them, gradient text or icon rows.
- **Don't** add a second ornament: the wave is the only one.
- **Don't** cast shadows on sections or panels; only on handed objects and buttons.
