---
name: Jonathan Alves — Portfólio
description: A light, code-led developer portfolio where the projects are the page.
colors:
  bg: "oklch(98.6% 0.003 250)"
  surface: "oklch(100% 0 0)"
  tint: "oklch(96.4% 0.006 250)"
  ink: "oklch(21% 0.02 255)"
  ink-2: "oklch(38% 0.018 255)"
  muted: "oklch(48% 0.016 255)"
  line: "oklch(90% 0.008 255)"
  line-strong: "oklch(82% 0.01 255)"
  accent: "oklch(50% 0.18 258)"
  accent-ink: "oklch(42% 0.17 258)"
  accent-soft: "oklch(94.5% 0.03 258)"
  contact-text: "oklch(92% 0.008 255)"
  contact-muted: "oklch(78% 0.012 255)"
  contact-link: "oklch(88% 0.01 255)"
  contact-accent: "oklch(72% 0.14 258)"
typography:
  display:
    fontFamily: "Geist, ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif"
    fontSize: "clamp(2.75rem, 7vw, 4.75rem)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(1.875rem, 4vw, 2.625rem)"
    fontWeight: 650
    lineHeight: 1.15
    letterSpacing: "-0.03em"
  title-lg:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(1.75rem, 3.4vw, 2.25rem)"
    fontWeight: 650
    lineHeight: 1.15
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.1875rem"
    fontWeight: 650
    lineHeight: 1.15
    letterSpacing: "-0.015em"
  lede:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.1875rem"
    fontWeight: 400
    lineHeight: 1.5
  body:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.6
    fontFeature: "\"ss01\""
  body-sm:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 500
    lineHeight: 1.6
    fontFeature: "\"tnum\""
rounded:
  tag: "6px"
  inset: "8px"
  frame: "10px"
  photo: "14px"
  phone: "18px"
  pill: "999px"
spacing:
  gutter: "clamp(16px, 4vw, 40px)"
  wrap: "1120px"
  section: "clamp(64px, 9vw, 120px)"
  project: "clamp(40px, 6vw, 72px)"
  head-gap: "clamp(32px, 5vw, 56px)"
  stack-gap: "6px"
  thumb-gap: "8px"
  media-gap: "14px"
components:
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.surface}"
    rounded: "{rounded.pill}"
    padding: "0 18px"
    height: "44px"
  button-primary-hover:
    backgroundColor: "{colors.accent-ink}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "0 18px"
    height: "44px"
  stack-tag:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-2}"
    typography: "{typography.label}"
    rounded: "{rounded.tag}"
    padding: "3px 10px"
  screenshot-frame:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.frame}"
  gallery-thumb:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.tag}"
  carousel-button:
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    size: "36px"
  rules-panel:
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.frame}"
    padding: "clamp(24px, 3vw, 36px)"
  rules-note:
    backgroundColor: "{colors.accent-soft}"
    textColor: "{colors.accent-ink}"
    rounded: "{rounded.inset}"
    padding: "12px 14px"
  contact-band:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.contact-text}"
    padding: "clamp(72px, 10vw, 136px) 0"
---

# Design System: Jonathan Alves — Portfólio

## Overview

**Creative North Star: "The Shipped Repo"**

The category-standard developer portfolio, executed with care. The page reads like a well-kept project README: a cool near-white ground, near-black ink, a single blue for links and actions, and the work itself (real screenshots of deployed systems) carrying the visual weight. Nothing is themed; the craft is in the restraint, the type, and the hairlines.

Density is relaxed and skimmable. Sections breathe with generous vertical padding, projects are separated by hairline rules rather than boxes, and metadata sits in tabular figures so dates and stacks line up. Depth is flat: screenshots live in thin-bordered frames, never on floating cards. The one dark moment is the contact band at the end, which closes the page in ink.

This world deliberately rejects the boxed "card-soup" portfolio: everything in a card, skill bars, chip clouds, drop shadows.

**Key Characteristics:**
- Light, cool-neutral ground; one blue accent; ink-dark contact band as the closing note.
- Geist variable sans throughout, tight negative tracking on headings, tabular figures for metadata.
- Hairline rules (1px) separate content; no shadows for elevation.
- Screenshots are the hero media, framed in 1px borders with gently rounded corners.
- Pill-shaped actions, small square-ish tags, numbered flow for business rules.

## Colors

A cool, almost colorless neutral scale (hue 250-255) with one saturated blue (hue 258) used sparingly.

### Primary
- **Commit Blue** (accent): links, inline arrows, list-point dashes, focus outlines, the selected gallery thumbnail.
- **Deep Commit Blue** (accent-ink): hover state of the primary button, text on the soft accent wash, selection text.
- **Blue Wash** (accent-soft): background of the business-rules note and text selection. Never a section background.

### Neutral
- **Cool Paper** (bg): page ground.
- **White Frame** (surface): inside of screenshot frames, tags, rules panel, secondary buttons.
- **Cool Tint** (tint): alternate section band (BI section), image placeholders, carousel-button hover.
- **Ink** (ink): headings, primary text, primary button fill, contact band and footer ground.
- **Graphite** (ink-2): secondary body copy, project points, nav links, tag text.
- **Slate** (muted): metadata, captions, dates, section intros.
- **Hairline** (line): default 1px rules and frame borders.
- **Strong Hairline** (line-strong): button borders, flow-step rings and connectors, phone-screen borders, list markers.

### On Ink (contact band)
- **Ink Light Text** (contact-text), **Ink Muted** (contact-muted), **Ink Link** (contact-link), and **Ink Blue** (contact-accent, underline on hover) adapt the scale for the dark band. Headings and the email address on ink use White Frame.

### Named Rules
**The One Blue Rule.** Blue is reserved for interaction: links, focus, the selected state, and a few small markers. It never fills a large surface; the only filled blue is the pale Blue Wash note.

**The Ink Close Rule.** Ink becomes a background exactly once, for the contact band and footer at the end of the page.

## Typography

**Display Font:** Geist (variable 100-900, self-hosted woff2, latin + latin-ext) with ui-sans-serif / system-ui fallback
**Body Font:** Geist (same family)

**Character:** One neutral, engineered grotesque at many weights. Hierarchy comes from size, weight (400 / 500 / 550 / 600 / 650 / 700) and tightened tracking, not from a second family. Stylistic set `ss01` is on globally.

### Hierarchy
- **Display** (700, clamp 2.75-4.75rem, 1.0, -0.035em): the name in the hero only.
- **Headline** (650, clamp 1.875-2.625rem, 1.15, -0.03em): section titles and the contact heading.
- **Title Large** (650, clamp 1.75-2.25rem, -0.03em): project names.
- **Title** (650, 1.125-1.1875rem, -0.015em): experience entries, BI dashboards.
- **Lede** (400, 1.1875rem, 1.5, max 52ch): one-sentence project summary in Ink.
- **Body** (400, 1.0625rem, 1.6, max 58-64ch): running copy; Body Small (0.9375rem) for nav, buttons, flow descriptions, BI text.
- **Label** (500, 0.8125-0.875rem, tabular figures): tags, dates, captions, project meta, carousel counter. Sentence case, no uppercase tracking.

### Named Rules
**The Tabular Meta Rule.** Every date, count and meta line uses `font-variant-numeric: tabular-nums` so figures align.

**The Negative Tracking Rule.** Headings tighten as they grow (-0.015em at title size to -0.035em at display); body copy is never tracked.

## Layout

A single centered column (max 1120px content, fluid gutter 16-40px) with a sticky 56px translucent top bar. Sections use fluid vertical padding (64-120px); projects within a section are separated by a 1px top rule and 40-72px padding.

Project compositions reuse three grids: the featured project (5fr text / 6fr points above a full-width gallery), the split project (1fr / 1fr, text beside media, optionally reversed), and the two-column experience/education band (7fr / 5fr). The BI section is a 2-up grid of carousels. Skills render as a definition table (220px term column, hairline rows).

Breakpoints: at 900px every multi-column grid collapses to one column and gallery thumbnails go from 6 to 3 per row; at 680px the hero stacks with the photo first as a 112px circle, the top-bar name hides and nav centers, and BI and skills go single-column.

## Elevation & Depth

Flat. Depth is expressed with 1px hairlines, the Cool Tint band, and the single Ink band, never with drop shadows. The only `box-shadow` in the system is a 1px accent ring that doubles the border of the selected gallery thumbnail; it is a state marker, not elevation. The top bar uses a translucent background with `backdrop-filter: saturate(1.4) blur(10px)` to stay legible over content.

### Named Rules
**The Hairline Rule.** Separation is a 1px line in Hairline or Strong Hairline. If something needs to stand apart, give it a border or a tint band, not a shadow.

## Shapes

Gently rounded, never sharp and never blobby. Small elements (tags, thumbnails) use 6px; inset notes and BI carousels 8px; screenshot frames and the rules panel 10px; the hero photo 14px; phone screens 18px to echo device corners. Interactive actions (buttons, carousel arrows) are full pills; flow steps are circles. Media is clipped by its frame (`overflow: hidden`) with a 1px border.

## Components

### Buttons
Calm, pill-shaped, confident.
- **Shape:** full pill (999px), min height 44px, 18px side padding, Body Small at weight 550, optional 1.1em leading or trailing SVG icon with 8px gap.
- **Primary:** Ink fill and border, White Frame text. One per view (hero "Ver projetos").
- **Hover:** primary shifts to Deep Commit Blue; secondary border darkens from Strong Hairline to Graphite. 0.2s color transitions.
- **Secondary:** White Frame fill, Strong Hairline border, Ink text (GitHub, LinkedIn, E-mail).
- **Text link:** Commit Blue, weight 550, trailing arrow icon, underline on hover only.

### Stack Tags
- **Style:** White Frame fill, 1px Hairline border, 6px radius, 3px 10px padding, Label type in Graphite. Laid out in a wrapping row with 6px gaps, directly under the project they describe.
- **State:** static; not interactive.

### Screenshot Gallery (signature)
A large framed stage (16:10, `object-fit: contain`, 1px Hairline, 10px radius) with a caption in Slate, above a 6-column grid of 4:3 thumbnails (6px radius, 62% opacity at rest). Hover lifts a thumbnail to full opacity; the pressed thumbnail gets a Commit Blue border plus 1px ring. Image swaps fade, blur 6px and scale to 0.985 over 0.12s, then settle back with `cubic-bezier(0.16, 1, 0.3, 1)` over 0.45-0.6s.

### Dashboard Carousel
Framed (1px Hairline, 8px radius, White Frame) horizontal scroll-snap track of 16:9 slides with 10px inner padding and hidden scrollbar. A bottom bar under a hairline carries a tabular "n / total" counter on the left and two 36px pill arrow buttons on the right (transparent at rest, Cool Tint fill and Hairline border on hover, 30% opacity when disabled).

### Business-Rules Flow
A White Frame panel (1px Hairline, 10px radius, 24-36px padding) with a small Title, then an ordered list of steps: 28px numbered circles (Strong Hairline ring, tabular Graphite numeral) joined by a 1px Strong Hairline connector. The final step inverts to an Ink-filled circle. Each step is a weight-600 term over a Slate Body Small description. A Blue Wash note (8px radius) closes the panel.

### Project Points
Unbulleted lists where each item starts with an 8px x 1.5px Commit Blue dash. Graphite text, 10px between items, max 64ch.

### Entries (experience, education)
Stacked entries separated by a 1px rule with 24px above and below. Head row: Title on the left, tabular Slate date on the right (baseline-aligned). Role line in Slate, then a bulleted list in Graphite with Strong Hairline markers.

### Skills Table
Definition list rendered as rows: 220px term column (weight 600) and a Graphite description column, 16px vertical padding, hairline top on each row and bottom on the last.

### Navigation
Sticky top bar, 56px tall, translucent Cool Paper (88%) with blur and a bottom hairline. Name on the left in Ink at 650; nav links in Graphite Body Small, Ink on hover. On phones the name hides and links center.

### Contact Band
Full-bleed Ink section with 72-136px padding: Headline in White Frame, a short paragraph in Ink Muted, the email address as a large (clamp 1.25-2.25rem, 600) underlined link whose underline turns Ink Blue on hover, and a row of icon links (44px min height) in Ink Link. A footer continues the Ink ground below a darker hairline.

## Do's and Don'ts

### Do:
- **Do** let real screenshots carry the page, each in a 1px Hairline frame with 10px corners.
- **Do** separate projects and rows with 1px hairlines and whitespace instead of boxes.
- **Do** keep blue for links, focus (2px outline, 3px offset), and selected states only.
- **Do** set every date, count and meta line in tabular figures.
- **Do** keep actions as 44px-tall pills with a single Ink primary per view.
- **Do** use inline stroke SVG icons (24px viewBox, 1.75 stroke, round caps) at 1.1em.
- **Do** honor `prefers-reduced-motion` by cutting transitions and smooth scrolling.

### Don't:
- **Don't** put content in floating cards with drop shadows; the system has no elevation shadows.
- **Don't** add skill bars, proficiency levels or decorative chip clouds; stacks are plain tags beside the project that used them.
- **Don't** fill large areas with the accent; Blue Wash is the only blue surface.
- **Don't** introduce a second typeface; hierarchy comes from Geist weights and tracking.
- **Don't** use the Ink background anywhere except the closing contact band and footer.
