# SSND Design System for Interactive Mathematics

This document defines the visual contract for the Interactive Mathematics
platform. It is derived from the public website of **Spojená škola sv. Jána
Bosca Nová Dubnica** ([ssnd.sk](https://www.ssnd.sk/)), then extended where an
interactive mathematics product has requirements the source website does not
cover.

The goal is visual alignment, not page reproduction. Do not copy the school's
photography, logo artwork, editorial layouts, or WordPress/Breakdance markup.

## 1. Provenance and terminology

The live site was inspected on **17 July 2026** using:

- computed styles at a `1440 × 1000` desktop viewport;
- computed styles at a `390 × 844` mobile viewport (375 px document width);
- the site's generated `global-settings.css` and page-level styles;
- desktop and mobile DOM structure and responsive behavior.

Values in this document have one of two statuses:

- **Observed** — directly present in SSND CSS variables or live computed styles.
- **Adapted** — introduced for graph legibility, accessibility, classroom
  projection, dark mode, or reusable application controls.

An adapted token is part of this product's design system, but must not be
described as an official SSND brand token.

## 2. Design principles

1. **Academic blue anchors the product.** Navigation, primary text, axes, and
   the application shell use the SSND blue.
2. **Violet identifies the secondary-school context.** The mathematics course
   belongs to the SŠ branch, so violet is the principal branch accent.
3. **Color supports meaning; it never carries meaning alone.** Graph series and
   result states also use labels, markers, dash patterns, or direct annotation.
4. **Projection comes first.** Light mode uses white surfaces, large type,
   strong outlines, and restrained shadows that remain clear on a classroom
   projector.
5. **The interface is friendly, not childish.** Rounded cards and pill actions
   come from the school website, while mathematical workspaces remain precise
   and visually quiet.

## 3. Source palette

These colors are **observed** on the live SSND site.

| Token | Hex | SSND role | Product use |
|---|---:|---|---|
| `--color-school-blue` | `#24336B` | Primary brand, body text, headings, primary actions | Shell, text, axes, primary graph |
| `--color-school-sand` | `#F1EBE4` | Warm neutral and soft backgrounds | Quiet panels, grouped controls |
| `--color-school-ms` | `#F6964E` | Materská škola | Supporting graph/accent source |
| `--color-school-zs` | `#EF5555` | Základná škola | Error/target accent source |
| `--color-school-ss` | `#7E5FA7` | Stredná škola / SOŠ-IT | Course accent, secondary graph |
| `--color-school-teal` | `#36B9BF` | Auxiliary color used sparingly | Supporting graph source |
| `--color-school-lime` | `#A2C306` | Auxiliary color used sparingly | Verified-state source |
| `--color-school-white` | `#FFFFFF` | Page background and inverse text | Canvas and surfaces |

The source also contains subtle branch washes such as violet at approximately
`rgb(126 95 167 / 9%)` and branch gradients fading toward transparent sand.
Use these as large, low-emphasis backgrounds—not as text colors.

### Branch mapping

| Branch | Slovak label | Accent |
|---|---|---:|
| MŠ | Materská škola | Orange `#F6964E` |
| ZŠ | Základná škola | Red `#EF5555` |
| SŠ | Stredná škola / SOŠ-IT | Violet `#7E5FA7` |

This application is an SŠ course. Keep blue as the stable application anchor
and use violet for the active course identity. Orange, red, teal, and lime are
supporting visualization colors, not competing page themes.

## 4. Contrast and accessible use

Ratios below use sRGB relative luminance against white or SSND blue. They were
calculated programmatically and rounded to two decimal places.

| Pair | Ratio | Rule |
|---|---:|---|
| Blue on white | `11.93:1` | Safe for all text and UI boundaries |
| Blue on sand | `10.08:1` | Safe for all text |
| White on violet | `5.14:1` | Safe for normal text |
| Blue on orange | `5.33:1` | Use blue text when orange is a filled surface |
| Blue on teal | `5.03:1` | Use blue text when teal is a filled surface |
| Blue on lime | `5.87:1` | Use blue text when lime is a filled surface |
| White on red | `3.44:1` | Insufficient for normal text |
| Blue on red | `3.46:1` | Insufficient for normal text |
| Orange on white | `2.24:1` | Accent only; not text or a thin graph stroke |
| Teal on white | `2.37:1` | Accent only; not text or a thin graph stroke |
| Lime on white | `2.03:1` | Accent only; not text or a thin graph stroke |

Use `4.5:1` as the minimum normal-text target and `3:1` as the minimum for
large text and meaningful UI/graph boundaries. The raw orange, teal, and lime
remain valuable brand colors, but their accessible graph derivatives must be
used on white. Red should appear as a border, marker, icon, or non-text wash;
use the adapted strong red for text or critical boundaries.

### Non-color encoding

- Primary graph: solid `3px` line and direct label.
- Secondary graph: solid `2.5px` line with circular markers.
- Tertiary graph: `8 5` dash pattern with square markers.
- Asymptote: `8 7` dash pattern and an `asymptota` label.
- Original geometry: translucent fill plus solid outline.
- Transformed geometry: no fill plus dashed outline and prime labels (`A′`).
- Invalid/verified results: icon and text label in addition to color.

## 5. Semantic product tokens

The following mappings are **adapted** for the mathematics platform.

### Light / classroom projector

| Semantic token | Value | Use |
|---|---:|---|
| `--color-canvas` | `#FFFFFF` | Page and whiteboard background |
| `--color-surface` | `#FFFFFF` | Cards, controls, formulas |
| `--color-surface-soft` | `#F1EBE4` | Grouped controls and quiet results |
| `--color-ink` | `#24336B` | Primary text, axes, main navigation |
| `--color-muted` | `#5D668A` | Secondary text; `5.63:1` on white |
| `--color-line` | `color-mix(in srgb, #24336B 18%, white)` | Dividers and graph grid |
| `--color-accent` | `#7E5FA7` | SŠ identity and selected states |
| `--color-accent-soft` | `rgb(126 95 167 / 9%)` | Selected backgrounds |
| `--color-focus` | `#7E5FA7` | 3 px focus ring with offset |
| `--color-warning` | `#A84E0E` | Accessible orange derivative |
| `--color-danger` | `#B32632` | Accessible red derivative |
| `--color-verified` | `#526C00` | Accessible lime derivative |
| `--plot-primary` | `#24336B` | First graph/shape |
| `--plot-secondary` | `#7E5FA7` | Second graph/shape |
| `--plot-tertiary` | `#13797D` | Accessible teal derivative |
| `--plot-asymptote` | `#A84E0E` | Accessible orange derivative |
| `--plot-target` | `#B32632` | Target or transformed endpoint |
| `--plot-verified` | `#526C00` | Verified point or interval |

Visualization strokes should normally be `2.5px–3px`. Grid lines may be
lighter because they are decorative, but axes, points, handles, and boundaries
must remain distinguishable on low-contrast projectors.

### Dark extension

SSND does **not** expose a dark theme on the inspected website. This table is a
product extension for optional self-study mode and must not be presented as
part of the source identity.

| Semantic token | Dark value |
|---|---:|
| `--color-canvas` | `#0F172A` |
| `--color-surface` | `#18233D` |
| `--color-surface-soft` | `#24304D` |
| `--color-ink` | `#F8FAFC` |
| `--color-muted` | `#CBD5E1` |
| `--color-line` | `#475569` |
| `--color-accent` | `#AFA0D0` |
| `--color-accent-soft` | `rgb(175 160 208 / 14%)` |
| `--color-focus` | `#FFB06B` |
| `--color-warning` | `#FFB06B` |
| `--color-danger` | `#FF8C96` |
| `--color-verified` | `#C6DD54` |
| `--plot-primary` | `#B9C0D7` |
| `--plot-secondary` | `#AFA0D0` |
| `--plot-tertiary` | `#68D0D5` |
| `--plot-asymptote` | `#FFB06B` |
| `--plot-target` | `#FF8C96` |
| `--plot-verified` | `#C6DD54` |

Dark-mode plot colors are lighter derivatives rather than unchanged source
colors. This preserves separation from the dark canvas and avoids decorative
glow effects that would blur fine graph geometry.

## 6. Typography

### Observed SSND system

SSND uses **Urbanist** for both body text and headings. The live CSS declares a
base size of `18px`, a modular ratio of `1.25`, and the same font family for
body and heading roles.

| Role | Desktop size / line height | Mobile size / line height | Weight |
|---|---:|---:|---:|
| Body | `18 / 28.8px` | `16 / 25.6px` | `400` |
| Hero H1 | `70 / 84px` | `28 / 33.6px` | `700` |
| Section H2 | `43.945 / 52.734px` | `23.426 / 28.111px` | `700` |
| H4 / statistics | `28.125 / 33.75px` | responsive | `700` |
| H5 / subheading | `22.5 / 27px` | responsive | `600` |
| Prominent action | `18 / 18px` | `16 / 16px` | `500` |

Use these product expressions:

```css
--font-sans: "Urbanist", ui-sans-serif, system-ui, sans-serif;
--text-body: clamp(1rem, 1.25vw, 1.125rem);
--text-display: clamp(1.75rem, 4.86vw, 4.375rem);
--text-section: clamp(1.464rem, 3.05vw, 2.747rem);
--leading-body: 1.6;
--leading-heading: 1.2;
```

The attachment's suggestion to use Times New Roman is not supported by the
inspected SSND site. Do not add it as an identity font. Mathematical formulas
must keep the fonts supplied by KaTeX; ordinary italic variables inside prose
may use the surrounding font.

## 7. Layout and spacing

### Observed measurements

| Token | Observed value | Meaning |
|---|---:|---|
| Source default section width | `1120px` | Global Breakdance setting |
| Homepage composition width | `1340px` | Computed page-level override |
| Horizontal page padding | `20px` | Desktop and mobile edge space |
| Column/grid gap | `32px` | Primary layout gap |
| Desktop section padding | `100px` | Vertical section rhythm |
| Transition duration | `300ms` | Site-wide interaction timing |

The application should use the homepage composition width because interactive
graphs benefit from the larger canvas:

```css
--layout-max: 83.75rem; /* 1340px */
--space-page-x: 1.25rem; /* 20px */
--space-grid: 2rem; /* 32px */
--space-section-y: clamp(4rem, 8vw, 6.25rem); /* adapted mobile floor */
```

Desktop labs use a flexible visualization column plus a `20–25rem` control
column. Collapse to one column before either panel becomes narrower than its
usable controls. Do not allow document-level horizontal scrolling; wide
coordinate tables may scroll inside their own labeled container.

The school site uses a sticky header, full desktop navigation, and a collapsed
menu on the inspected mobile viewport. Preserve this behavior, but keep lesson
section navigation horizontally scrollable rather than hiding its destinations.

## 8. Shape, depth, and motion

### Observed

- News cards and card imagery use `16px` corner radii.
- News cards use a very restrained shadow:
  `0 5px 20px rgb(0 0 0 / 3%)`.
- Prominent actions are pills with `9999px` radius and `16px 32px` padding.
- Primary actions use a filled branch/brand color; secondary actions use a
  transparent background and colored outline/text.
- Common transitions last `300ms` with an ease/ease-in-out curve.

### Adapted component rules

| Component | Radius | Notes |
|---|---:|---|
| Content or lab card | `16px` | Mirrors observed SSND cards |
| Visualization canvas | `16px` | Same surface family as cards |
| Input/select/segmented control | `8px` | Product extension for dense controls |
| Primary/secondary action | `9999px` | SSND pill language |
| Status badge | `9999px` | Always includes a text label |

Hover movement is limited to `2–4px` and must not be required to understand or
operate a control. Under `prefers-reduced-motion: reduce`, remove transforms and
reduce transition duration to effectively zero.

## 9. Component application

### Course shell

- White background with blue text and a blue primary brand mark.
- Violet identifies the active SŠ course or current destination.
- Sticky header remains compact enough for a classroom projection.
- Focus styles are never removed; use a 3 px ring with a 3 px offset.

### Landing and lesson cards

- Use white or sand surfaces, 16 px corners, and the observed subtle shadow.
- Use a small violet branch marker rather than flooding an entire card.
- Keep headings blue. Raw red, orange, teal, and lime never become body text.
- Card actions follow the filled/outline pill pair from the school site.

### Mathematics labs

- Keep the canvas visually dominant over controls.
- Use blue for axes and the primary object; violet for the secondary object.
- Use accessible derivatives for tertiary series, warnings, and verified states.
- Place a visible legend or direct series label next to every multi-series graph.
- Preserve SVG `<title>` and `<desc>` content and use non-color line patterns.

### Results and validation

- Default result: sand surface with blue value.
- Selected result: violet wash with blue or violet text that passes contrast.
- Invalid result: danger border, icon, and explicit Slovak explanation.
- Verified result: lime wash with blue text, check icon, and `Overené` label.

## 10. Copy-ready Tailwind CSS v4 tokens

This is implementation guidance for a later styling pass. It is intentionally
not applied to `src/index.css` by this documentation change.

```css
@import "tailwindcss";

@theme {
  --color-school-blue: #24336b;
  --color-school-sand: #f1ebe4;
  --color-school-ms: #f6964e;
  --color-school-zs: #ef5555;
  --color-school-ss: #7e5fa7;
  --color-school-teal: #36b9bf;
  --color-school-lime: #a2c306;

  --color-school-orange-strong: #a84e0e;
  --color-school-red-strong: #b32632;
  --color-school-teal-strong: #13797d;
  --color-school-lime-strong: #526c00;

  --font-sans: "Urbanist", ui-sans-serif, system-ui, sans-serif;
  --radius-control: 0.5rem;
  --radius-card: 1rem;
  --radius-pill: 9999px;
  --shadow-school-card: 0 5px 20px rgb(0 0 0 / 3%);
}

:root {
  --color-canvas: #ffffff;
  --color-surface: #ffffff;
  --color-surface-soft: #f1ebe4;
  --color-ink: #24336b;
  --color-muted: #5d668a;
  --color-line: color-mix(in srgb, #24336b 18%, white);
  --color-accent: #7e5fa7;
  --color-accent-soft: rgb(126 95 167 / 9%);
  --color-focus: #7e5fa7;
  --color-warning: #a84e0e;
  --color-danger: #b32632;
  --color-verified: #526c00;
  --plot-primary: #24336b;
  --plot-secondary: #7e5fa7;
  --plot-tertiary: #13797d;
  --plot-asymptote: #a84e0e;
  --plot-target: #b32632;
  --plot-verified: #526c00;
  --layout-max: 83.75rem;
  --space-page-x: 1.25rem;
  --space-grid: 2rem;
  --space-section-y: clamp(4rem, 8vw, 6.25rem);
  --motion-standard: 300ms;
}

[data-theme="dark"] {
  --color-canvas: #0f172a;
  --color-surface: #18233d;
  --color-surface-soft: #24304d;
  --color-ink: #f8fafc;
  --color-muted: #cbd5e1;
  --color-line: #475569;
  --color-accent: #afa0d0;
  --color-accent-soft: rgb(175 160 208 / 14%);
  --color-focus: #ffb06b;
  --color-warning: #ffb06b;
  --color-danger: #ff8c96;
  --color-verified: #c6dd54;
  --plot-primary: #b9c0d7;
  --plot-secondary: #afa0d0;
  --plot-tertiary: #68d0d5;
  --plot-asymptote: #ffb06b;
  --plot-target: #ff8c96;
  --plot-verified: #c6dd54;
}
```

## 11. Copy-ready Urbanist loading

The current application does not load Urbanist. A later implementation may use
the following links in `index.html`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  href="https://fonts.googleapis.com/css2?family=Urbanist:wght@400;500;600;700;800&display=swap"
  rel="stylesheet"
/>
```

For privacy-sensitive or offline classroom deployment, self-host the same WOFF2
weights and keep the declared fallback stack. Do not block rendering while the
web font loads.

## 12. Acceptance checklist for the later implementation

- The application shell is recognizably aligned with SSND without copying its
  page composition or assets.
- Blue remains the dominant shell and text color; violet communicates SŠ.
- All normal text meets a `4.5:1` contrast target.
- Meaningful graph lines and UI boundaries meet a `3:1` target.
- Every graph series and status has a non-color identifier.
- Desktop, tablet, mobile, and classroom-projection layouts have no document
  overflow.
- Keyboard focus remains visible and touch targets are at least `44 × 44px`.
- Motion respects `prefers-reduced-motion`.
- KaTeX formula typography remains intact.
- Dark mode, if implemented, is described as a product extension—not an SSND
  source theme.
