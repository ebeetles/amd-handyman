# AMD Handyman — Design Spec

## 1. Design Direction / Concept

**Concept: "On The Level"**

A carpenter's level is the one tool in a handyman's bag that cannot be argued with — the bubble is either centered or it isn't. That physical, unspinnable fact is the organizing idea for this site: **honesty as something measured, not claimed.**

AMD Handyman's stated differentiators — locally owned, honest, hands-on experience — are also the three things every handyman site on Yelp claims in the first sentence. Left as adjectives, they're invisible. "On The Level" gives them a physical object and a visual vocabulary instead: a level vial that has to actually center, ruled tick marks like the edge of a tape measure, a punch-list/checkbox aesthetic (the literal list a homeowner keeps of things that need fixing), and job-site paperwork typography (inspection tags, spec sheets) instead of marketing-brochure type.

This also answers CLAUDE.md's "missing physical presence" problem directly. AMD Handyman has no storefront, no shop window, nothing that reads as "place" the way a shoe-repair counter or a watchmaker's bench does. Instead of forcing a building metaphor onto a mobile trade business, the site's anchor becomes **the job site itself** — real photos of finished work, framed as evidence, with the level/tape-measure motif standing in for the "storefront" the business doesn't have.

**Why not a different metaphor:** A toolbelt or blueprint concept was considered and rejected — both are decorative props that don't do any argumentative work. The level is different: it's the one tool whose entire function is telling the truth about a physical thing, which maps directly onto "honesty and integrity" as a stated differentiator. The concept is chosen because it lets the site *demonstrate* the claim rather than state it.

## 2. Business Info

| Field | Value |
|---|---|
| Business name | AMD Handyman |
| Type | Handyman services — general home repairs, painting, fencing, plumbing, electrical, yard work |
| Phone | (669) 309-2987 |
| Email | amdhandyman@gmail.com |
| Location | San Jose, CA |
| Service area | San Jose and surrounding areas `[placeholder — exact cities beyond San Jose unconfirmed]` |
| Founded / years in business | `[placeholder — exact number of years unconfirmed; copy will say "years of hands-on experience" without a figure until confirmed]` |
| Licensing / insurance | `[placeholder — not yet confirmed]` |
| Differentiators | Locally owned and operated; honesty and integrity; many years of hands-on experience |
| Storefront | None — mobile/on-site service business, no public-facing location |

## 3. Palette

| Name | Hex | Usage |
|---|---|---|
| Paper | `#F2ECDB` | Primary page background — warm, unbleached, evokes site paperwork/a job ticket rather than a white SaaS background |
| Paper Dim | `#E7DEC5` | Alternating section background (value strip, service area) for banding without a hard divider line |
| Card | `#FBF8EF` | Card surfaces (service items, gallery captions, reading-panel rows) — one step lighter than Paper for physical "lift" |
| Ink | `#1C1B17` | Primary text; background of the inverted About/Reading-Panel section; brand wordmark |
| Ink Soft | `#55503F` | Secondary/muted text, captions, helper copy |
| Level Green | `#3E8F5C` | The signature-moment vial bubble; checkmarks in the punch-list; "in spec" / confirmed-true signal — reserved exclusively for things being verified as correct |
| Level Green Dark | `#2E6E45` | Hover/active state for green elements |
| Rust | `#B5502E` | Primary CTA background (Call buttons, sticky bar) — a weathered hardware/tool rust-red, not a generic brand blue |
| Rust Dark | `#8E3C21` | CTA hover/active state |

No prior AMD site uses this combination. Distinct from: warm-light neutral (A&L Pure Water), near-black warm (M&S Watch Repair), warm parchment (Say Ray), claim-ticket sepia (Souren), cool dark (Peninsula), walnut/brass (Vivace), concrete-grey/amber (Salga2). Level Green is used only as a "this checks out" signal, never as decoration — it should never appear on an element that isn't confirming something is true, correct, or complete.

## 4. Typography

```css
@import url('https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@600;700;800&family=Public+Sans:wght@400;500;600;700&family=Space+Mono:wght@400;700&display=swap');
```

- **Big Shoulders Display** (headings) — a tall, condensed display face modeled on municipal/fire-escape stencil lettering. Reads as job-site signage, not agency branding — appropriate weight and character for a trade business without tipping into a "rustic tradesman" cliché (no distressed/slab-serif "Americana" fonts).
- **Public Sans** (body, nav, UI copy) — the U.S. federal government's USWDS typeface. Plain, legible, civic-feeling. Reinforces "no runaround, no upsell" directness in body copy without reading cold or corporate.
- **Space Mono** (eyebrows, labels, phone numbers, measurements, the reading panel, CTA button text) — monospace gives anything that reads as "data" — a phone number, a service-area tag, a reading-panel value — the feel of a printed spec sheet or tape-measure marking. Used as a functional label typeface, never for body paragraphs.

**Font-overlap check:** cross-referenced against every completed site in CLAUDE.md (DM Serif Display/Inter; Cormorant Garamond/Spectral/Inter; Crimson Pro/Source Sans 3; Special Elite/Courier Prime; Space Grotesk/IBM Plex Mono/IBM Plex Sans; Fraunces/Hanken Grotesk/DM Mono; Barlow Condensed/Work Sans/DM Mono; Lora/Karla). Big Shoulders Display, Public Sans, and Space Mono appear on none of them. Confirmed no overlap.

### Type Scale

| Element | Font | Size (mobile → desktop) | Line-height | Weight | Letter-spacing |
|---|---|---|---|---|---|
| Eyebrow / kicker | Space Mono | 0.75rem → 0.8125rem | 1.4 | 700 | 0.12em, uppercase |
| H1 (hero headline) | Big Shoulders Display | 2.5rem → 4.25rem | 0.98 | 800 | -0.01em |
| H2 (section headline) | Big Shoulders Display | 1.875rem → 2.75rem | 1.02 | 700 | -0.01em |
| H3 (card / item title) | Big Shoulders Display | 1.25rem → 1.5rem | 1.1 | 600 | 0 |
| Lede (hero subhead) | Public Sans | 1.0625rem → 1.25rem | 1.55 | 400 | 0 |
| Body | Public Sans | 1rem → 1.0625rem | 1.65 | 400 | 0 |
| Body small / caption | Public Sans | 0.875rem | 1.5 | 500 | 0 |
| Muted / helper text | Public Sans | 0.8125rem | 1.5 | 400 | 0 |
| Nav link | Public Sans | 0.9375rem | 1 | 600 | 0 |
| CTA button text | Space Mono | 0.875rem → 0.9375rem | 1 | 700 | 0.04em, uppercase |
| Reading-panel label | Space Mono | 0.75rem | 1.3 | 700 | 0.08em, uppercase |
| Reading-panel value | Space Mono | 1rem → 1.125rem | 1.3 | 400 | 0 |
| Phone number (header / sticky bar) | Space Mono | 1rem → 1.125rem | 1 | 700 | 0 |

## 5. Page Structure

Mobile-first single column throughout; a constrained two-column grid (max-width 1120px) is introduced only above 900px, and only where content genuinely pairs (hero copy + photo, about copy + reading panel).

1. **Skip link** — visually hidden until focused, jumps to `#main`.
2. **Sticky header** — brand mark (small level-icon glyph + "AMD Handyman" in Big Shoulders Display) on the left. Below 800px: nav collapses into a `<details>`/`<summary>` disclosure; call button is not shown here (it lives in the sticky bottom bar instead, avoiding duplicate CTAs competing for thumb space). Above 800px: inline nav links (Services, Work, About, Contact) plus a visible "Call Now" button in Rust on the right.
3. **Hero** — Paper background. Eyebrow: "SAN JOSE, CA · LOCALLY OWNED". Headline: "Honest handyman work, on the level." Lede: 1–2 sentences on general repairs, painting, fencing, plumbing, electrical, and yard work, no upsell. Dual CTA row: primary "Call (669) 309-2987" (Rust button, `tel:` link), secondary "Email Us" (outline button, `mailto:` link). Right column (desktop) / below copy (mobile): `nd-photo-cover.jpg` in a framed card with a caption strip underneath reading the job type. Two-column above 900px (55/45 copy/photo split), single column stacked below.
4. **Value strip** — Paper Dim background. Three tick-marked items, each a checkmark glyph + short label: "Locally Owned", "Honest, Straight Answers", "Years of Hands-On Experience". One column on mobile, three columns with hairline vertical dividers from 700px up.
5. **Services — "The Punch List"** — Paper background. Section eyebrow "WHAT NEEDS FIXING" + H2 "The Punch List". Checkbox-styled list items (☐ glyph rendered via CSS, not emoji) for: General Repairs, Painting (Interior & Exterior), Fencing, Plumbing, Electrical, Yard Work. Each item: H3 title + one-line description. Single column on mobile; two-column grid with hairline dividers between cells from 640px up.
6. **Work Gallery — "Proof, Not Promises"** — Paper Dim background. Eyebrow explicitly states these are real, unstaged job photos, not stock images — directly operationalizing CLAUDE.md's photo-priority rule as on-page copy. Three cards (`nd-photo-gallery-1/2/3.jpg`), each with a Space Mono caption tag (e.g., "Finished — Room Addition"). Single column mobile, three-column grid from 900px up.
7. **About / Reading Panel** — Inverted section, Ink background with Paper text, for visual pacing and contrast against the light sections above and below. Left: 2–3 short paragraphs of owner-voice copy about the business's approach (hands-on, direct, no subcontracting out the actual work `[placeholder — confirm]`). Right: the **Reading Panel** (see Signature Design Moment) — label/value rows styled as an inspection readout: Estimates → "Straight, in writing"; Communication → "Direct, no runaround"; Pricing → `[placeholder — confirm rate structure]`; The Work → "On the level". Two-column from 900px up; reading panel stacks below copy on mobile.
8. **Service Area** — Paper background. Short heading + tag-list of served cities/neighborhoods, styled as small bordered chips (like inspection stamps). San Jose confirmed; additional cities marked `[placeholder]` until confirmed.
9. **Contact** — Paper Dim background, centered card, max-width 640px. Repeats dual CTA (Call / Email) plus the phone number and email as plain visible text (not only inside buttons) for users who prefer to copy them manually.
10. **Footer** — Ink background, small Space Mono text: business name, service area line, year. No social links unless confirmed to exist `[placeholder]`.
11. **Sticky bottom call bar** — fixed to viewport bottom on all breakpoints, Rust background, white Space Mono text, real `tel:` link, thin Level Green top border (1px) tying the persistent CTA back to the level motif without repeating the full graphic. Hidden only when the on-screen keyboard would conflict (not applicable here since there's no form).

## 6. Signature Design Moment

**The Level Vial Rule.**

A small horizontal bubble-level graphic — a rounded rectangular "vial" containing one circular "bubble" — used as the section-divider element between every major section of the page (in place of a plain `<hr>` or spacing gap). The bubble sits dead-center between two ruled tick marks when the design "checks out," which is to say: always. It is not a loading indicator and never signals an error state — its permanent centered position is the point.

**Exact execution rules:**
- Vial dimensions: 120px × 28px (desktop), 88px × 22px (mobile), centered horizontally in a full-width divider row with 1px horizontal rules extending from each side of the vial to the container edges.
- Vial body: `--card` background, 1px `--ink-soft` border, `border-radius: 999px`.
- Bubble: 16px diameter circle (12px on mobile), `--level-green` fill, centered both vertically and horizontally within the vial, with two thin tick lines flanking it at ±20px.
- On page load only, the bubble performs a single settle animation: starts offset ±6px from center, eases to center over 600ms (`cubic-bezier(0.34, 1.56, 0.64, 1)` — a slight overshoot-and-settle, like a real level being placed down). It does not loop, pulse, or re-trigger on scroll.
- **What not to do:** do not animate it on every scroll-into-view (it would feel like a loading spinner and cheapen the "this is simply true" message); do not use it as a decorative background pattern; do not recolor the bubble red/amber anywhere — an off-center or non-green bubble would contradict the entire concept.
- `prefers-reduced-motion: reduce` — bubble renders centered immediately with no animation, no exceptions.
- Mobile adaptation: same element, scaled down (88px × 22px), no behavioral changes.
- Accessibility: the divider is `aria-hidden="true"` (purely decorative) — it never carries content or serves as an interactive control.

## 7. Layout & Spacing

- Max content width: `1120px`, centered via `margin-inline: auto`.
- Section vertical padding: `96px` top/bottom desktop (≥900px), `56px` mobile.
- Content horizontal padding: `24px` mobile, `32px` tablet (600–899px), `0` desktop (content relies on the 1120px max-width container instead of additional gutters).
- Card internal padding: `24px` mobile, `32px` desktop.
- Gap between grid items (services grid, gallery grid, value strip): `24px` mobile-stacked, `32px` desktop grid.
- Header height: `72px`, sticky with `--paper` background and a 1px `--ink-soft` bottom border at 10% opacity.
- Sticky bottom call bar height: `56px`, fixed `z-index` above all other content; page `padding-bottom: 56px` on `body` to prevent the bar from covering the footer.

## 8. Responsive Behavior

Breakpoints (min-width, mobile-first):

| Breakpoint | Value | What changes |
|---|---|---|
| Base (mobile) | `< 600px` | Single column everywhere. Header nav fully collapsed into `<details>`. Hero photo stacks below copy. Value strip, services, gallery all single-column. Vial divider at mobile scale (88×22px). |
| Small tablet | `≥ 600px` | Section horizontal padding increases to 32px. Value-strip items begin using a 2-column wrap if three don't fit comfortably (fallback only; 3-col target is 700px). |
| Tablet | `≥ 700px` | Value strip becomes 3 columns with hairline dividers. |
| Tablet-large | `≥ 640px` | Services grid becomes 2 columns. |
| Desktop-nav | `≥ 800px` | Header nav becomes inline links; `<details>` disclosure is removed from layout (still in DOM, just unused/hidden via CSS at this width). |
| Desktop | `≥ 900px` | Hero becomes 2-column (55/45 copy/photo). About section becomes 2-column (copy/reading panel). Work gallery becomes 3 columns. Section vertical padding increases to 96px. Vial divider scales up to 120×28px. |
| Desktop-wide | `≥ 1120px` | Container hits max-width and centers; no further reflow, only additional whitespace on the sides. |

Images use `srcset`/responsive `<img>` sizing with `object-fit: cover` inside fixed-aspect-ratio containers so gallery cards don't jump between breakpoints as image dimensions vary (the three real photos are different native aspect ratios: 1024×683, 1024×768, 768×1024).

## 9. Photography / Assets

**Current state:** four real, unstaged photos are available in the site directory — no stock photography is needed or should be used, per CLAUDE.md's photo-priority rule.

| File | Native size | Content | Slot | What it communicates |
|---|---|---|---|---|
| `nd-photo-cover.jpg` | 1024×683 | Finished bathroom remodel — subway tile, pedestal sink, clawfoot tub, restored double-hung window | Hero, large framed card | Leads with a fully finished, high-craft result on the very first screen — sets the quality bar immediately rather than opening on a generic tool/truck stock photo |
| `nd-photo-gallery-1.jpg` | 1024×768 | Finished interior room — French doors to yard, new plank flooring, fresh paint (same space as gallery-3, different angle) | Gallery card 1 | Shows a room addition / interior renovation from one angle — flooring and paint work |
| `nd-photo-gallery-3.jpg` | 1024×768 | Same finished room as gallery-1, second angle (French doors, second window, flooring) | Gallery card 2 | Confirms the same job from a second angle — reinforces "this is a real, walked-through job site," not a single staged frame |
| `nd-photo-gallery-2.jpg` | 768×1024 | Garage/storage interior, exposed rafters, in-progress/cluttered state | Gallery card 3 | An honest, unpolished in-progress or before-state shot — deliberately kept in the gallery rather than cropped out, since an all-polished set would start to read as staged/stock |

**Caption strategy:** every photo gets a Space Mono tag naming what's actually happening (e.g., "Bathroom Remodel — Finished," "Room Addition — Flooring & Paint," "Garage — Before/In Progress") rather than a generic "Our Work" label. Exact project descriptions, neighborhoods, and dates are unconfirmed and stay marked `[placeholder]` in captions until verified — captions should describe only what is visibly true in the photo (e.g. "finished bathroom" is visible fact; "3-day turnaround" would not be, unless confirmed).

**Alt text:** descriptive, literal (what's pictured), never keyword-stuffed — e.g. `alt="Finished bathroom remodel with white subway tile, pedestal sink, and restored clawfoot tub"`.

**Future photo opportunities:** exterior/fencing photos, an electrical or plumbing close-up, and a genuine "before" paired with one of the existing "afters" if the same job's before-shot can be sourced — would strengthen the before/after pairing beyond the current single incidental before-state (garage) photo.

## 10. Implementation Notes

Suggested class names for Claude Code to use when building `index.html`, so structure maps directly onto this spec:

```
.site-header, .brand, .brand-mark, .nav, .nav-toggle (details/summary), .btn-call-header
.hero, .hero-copy, .hero-eyebrow, .hero-photo, .hero-photo-caption
.value-strip, .value-item, .value-check
.punch-list, .punch-item, .punch-checkbox, .punch-title, .punch-desc
.gallery, .gallery-card, .gallery-photo, .gallery-caption
.about-inverted, .about-copy, .reading-panel, .reading-row, .reading-label, .reading-value
.service-area, .area-tag
.contact-card, .btn-primary, .btn-secondary
.site-footer
.call-bar (sticky bottom bar)
.level-divider, .level-vial, .level-bubble, .level-tick (signature moment — aria-hidden="true")
```

Signature-moment CSS (level divider):

```css
.level-divider {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-block: 0;
}
.level-divider::before,
.level-divider::after {
  content: "";
  flex: 1;
  height: 1px;
  background: var(--ink-soft);
  opacity: 0.25;
}
.level-vial {
  width: 88px;
  height: 22px;
  border-radius: 999px;
  background: var(--card);
  border: 1px solid var(--ink-soft);
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}
@media (min-width: 900px) {
  .level-vial { width: 120px; height: 28px; }
}
.level-bubble {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--level-green);
  animation: settle 600ms cubic-bezier(0.34, 1.56, 0.64, 1) both;
}
@media (min-width: 900px) {
  .level-bubble { width: 16px; height: 16px; }
}
@keyframes settle {
  from { transform: translateX(-6px); }
  to   { transform: translateX(0); }
}
@media (prefers-reduced-motion: reduce) {
  .level-bubble { animation: none; }
}
```

CTA button (Rust):

```css
.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 14px 24px;
  background: var(--rust);
  color: var(--paper);
  font-family: 'Space Mono', monospace;
  font-weight: 700;
  font-size: 0.9375rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  border-radius: 6px;
  text-decoration: none;
}
.btn-primary:hover,
.btn-primary:focus-visible { background: var(--rust-dark); }
```

Values that must be kept exact: `120px`/`28px` desktop vial size, `88px`/`22px` mobile vial size, `600ms` settle duration, `1120px` max content width, `96px`/`56px` section padding split at the `900px` breakpoint.

## 11. Pre-Launch Verification Checklist

- [ ] Confirm exact years in business (currently unstated — copy avoids a specific number)
- [ ] Confirm licensing/insurance status and whether it should be displayed
- [ ] Confirm full list of service-area cities beyond San Jose
- [ ] Confirm or replace project details in gallery captions (exact job type, neighborhood, timeframe) — captions currently describe only what's visibly true in each photo
- [ ] Confirm pricing structure / whether "free estimates" or similar can be stated
- [ ] Source 2–3 real customer review quotes (Nextdoor/Google) before adding any testimonial content — none exist yet and none should be fabricated
- [ ] Confirm whether AMD Handyman has any social media presence to link in the footer
- [ ] Verify phone and email are correctly linked as `tel:+16693092987` and `mailto:amdhandyman@gmail.com`
- [ ] Confirm business owner is comfortable with the "On The Level" honesty framing (some owners prefer not to foreground the theme of trust explicitly)

## 12. Deliverable

A single, self-contained `index.html` file — all CSS inline in a `<style>` block, no external stylesheets, no JS frameworks (vanilla JS only if strictly needed, e.g. for the `<details>` nav toggle, which works without JS anyway). Google Fonts loaded via `@import`. No build step. Ready for direct deployment to Vercel.
