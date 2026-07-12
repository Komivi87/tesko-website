---
version: alpha
name: Evervault Analysis (Dark)
description: The dark-mode companion to the Evervault Analysis. Evervault's marketing site is dark-native — its default scheme already renders white and lavender text over a deep navy-black canvas lit by violet glow-washes — so this dark specification is identical to the base DESIGN.md. It pairs a Roobert geometric-sans display voice with an Inter body layer and a Roboto Mono code layer, and it signs its work with full-round white pill CTAs, soft-violet secondary buttons, rounded dark-slate feature cards, syntax-highlighted code panels, and a recurring purple bloom behind every hero and section band.

colors:
  primary: "#6633ee"
  primary-hover: "#7a3dff"
  primary-soft: "#855cf1"
  on-primary: "#ffffff"
  canvas: "#010314"
  surface: "#2a2b3a"
  border: "#383a4d"
  cta-surface: "#ffffff"
  cta-text: "#010314"
  text-primary: "#ffffff"
  text-secondary: "#dfe1f4"
  text-muted: "#babcd2"
  text-subtle: "#5e6077"

typography:
  display:
    fontFamily: Roobert
    fontSize: 56px
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: -1px
  heading-1:
    fontFamily: Roobert
    fontSize: 48px
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: -0.5px
  heading-2:
    fontFamily: Roobert
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: -0.3px
  heading-3:
    fontFamily: Roobert
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: 0
  heading-4:
    fontFamily: Roobert
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: 0
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.6
    letterSpacing: 0
  body-md:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: 500
    lineHeight: 1.6
    letterSpacing: 0
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0
  link:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0
  caption:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: 580
    lineHeight: 1.4
    letterSpacing: 0.2px
  mono-code:
    fontFamily: Roboto Mono
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: 0
  mono-eyebrow:
    fontFamily: Roboto Mono
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0.5px

rounded:
  none: 0px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 20px
  pill: 24px
  full: 9999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  huge: 40px
  section: 96px

components:
  nav:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.text-secondary}"
    typography: "{typography.link}"
    padding: "{spacing.sm} {spacing.xl}"
  button-primary:
    backgroundColor: "{colors.cta-surface}"
    textColor: "{colors.cta-text}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.pill}"
    padding: "{spacing.sm} {spacing.xl}"
  button-secondary:
    backgroundColor: "{colors.primary-soft}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.pill}"
    padding: "{spacing.sm} {spacing.xl}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.text-primary}"
    borderColor: "{colors.border}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.pill}"
    padding: "{spacing.sm} {spacing.xl}"
  text-link:
    backgroundColor: "transparent"
    textColor: "{colors.primary}"
    typography: "{typography.link}"
  hero:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.text-primary}"
    typography: "{typography.display}"
    padding: "{spacing.section}"
  glow-wash:
    backgroundColor: "{colors.primary}"
    rounded: "{rounded.full}"
  feature-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-primary}"
    borderColor: "{colors.border}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  icon-tile:
    backgroundColor: "{colors.surface}"
    borderColor: "{colors.border}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
    size: 44px
  highlight-word:
    textColor: "{colors.primary}"
    typography: "{typography.display}"
  code-block:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.text-secondary}"
    borderColor: "{colors.border}"
    typography: "{typography.mono-code}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  eyebrow:
    textColor: "{colors.text-muted}"
    typography: "{typography.mono-eyebrow}"
  badge:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-secondary}"
    borderColor: "{colors.border}"
    typography: "{typography.mono-eyebrow}"
    rounded: "{rounded.sm}"
    padding: "{spacing.xxs} {spacing.sm}"
  text-input:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.text-primary}"
    borderColor: "{colors.surface}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  form-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-primary}"
    borderColor: "{colors.border}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  logo-cloud:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.text-muted}"
    typography: "{typography.caption}"
  footer:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.text-muted}"
    typography: "{typography.body-sm}"
    padding: "{spacing.section}"

  # ─── Examples (illustrative) — auto-derived; resolve any TO_FILL markers below ───
  ex-pricing-tier:
    description: "Default Pricing tier card. Re-uses feature-card chrome — dark-slate surface, rounded corners, hairline border."
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-primary}"
    borderColor: "{colors.border}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-pricing-tier-featured:
    description: "Featured/highlighted tier — violet-accented surface with the brand purple as the active indicator + glow."
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-primary}"
    borderColor: "{colors.primary}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-product-selector:
    description: "What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-cart-drawer:
    description: "Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart)."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
    item-divider: "{colors.border}"
  ex-app-shell-row:
    description: "Sidebar nav row inside the App Shell example. Active state uses brand violet as the indicator."
    backgroundColor: "{colors.canvas}"
    activeIndicator: "{colors.primary}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm} {spacing.md}"
  ex-data-table-cell:
    description: "Default data-table th + td chrome. Header uses mono eyebrow (tracked); body uses body-sm."
    headerBackground: "{colors.surface}"
    headerTypography: "{typography.mono-eyebrow}"
    bodyTypography: "{typography.body-sm}"
    cellPadding: "{spacing.sm} {spacing.md}"
    rowBorder: "{colors.border}"
  ex-auth-form-card:
    description: "Sign-in / sign-up card. Re-uses form-card chrome with text-input primitives inside."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-modal-card:
    description: "Modal dialog surface — same rounded dark-slate chrome as feature-card with elevated shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xl}"
  ex-empty-state-card:
    description: "Empty-state frame — dark-slate card with a violet-accented icon and muted caption."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.xxl}"
    captionTypography: "{typography.body-md}"
  ex-toast:
    description: "Toast notification surface — rounded dark-slate card + medium shadow."
    backgroundColor: "{colors.surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.sm} {spacing.md}"
    typography: "{typography.body-sm}"

---


## Overview

> **Dark-native note:** Evervault's site ships dark by default — there is no separate light theme to invert. This DESIGN-DARK specification is therefore identical to the base `DESIGN.md`; both describe the same deep-navy, violet-lit scheme. It is kept as a distinct file only so dark-mode consumers and preview tooling have a canonical dark reference.

Evervault is the marketing site for a payments-security and encryption-infrastructure platform, and its design reads like a modern developer product: confident, dark, and quietly technical. The foundation is a deep navy near-black (`{colors.canvas}` — #010314) carrying white and lavender text, lit from behind by the system's signature move — a **violet radial glow-wash** (`{colors.primary}` — #6633ee) that blooms above every hero and behind most section bands. Colour is disciplined: a single violet family does all the accenting, and everything else is a cool grayscale of white, lavender, and slate.

Typography is a three-voice stack. **Roobert** — a geometric grotesque sans — sets every display headline and section title with a tight, contemporary weight, while **Inter** (weight 500) keeps body copy and UI clean and legible on the dark canvas, and **Roboto Mono** (weight 600) carries the developer layer: code panels, API snippets, log rows, and tracked eyebrow labels. The result feels precise and engineering-native without turning cold.

The system signs its work with a few unmistakable details: **full-round white pill CTAs** (`{component.button-primary}`) that pop against the dark ground, **soft-violet secondary buttons** (`{component.button-secondary}`), **rounded dark-slate feature cards** (`{colors.surface}` — #2a2b3a) with faint hairline borders, **syntax-highlighted code panels** that showcase the developer experience, and the recurring **purple bloom** that gives the otherwise monochrome page its atmosphere and depth.

**Key Characteristics:**
- A dark-native system: white + lavender text on deep navy-black `{colors.canvas}`, accented by a single violet family (`{colors.primary}`).
- Signature violet radial glow-washes (`{component.glow-wash}`) blooming behind heroes and section bands — the brand's atmospheric fingerprint.
- A sans/sans/mono trio: Roobert display (`{typography.display}`), Inter body (`{typography.body-sm}`), Roboto Mono code + eyebrows (`{typography.mono-code}`).
- Full-round white pill CTAs (`{component.button-primary}`) and soft-violet secondary pills (`{component.button-secondary}`), both at `{rounded.pill}`.
- Rounded dark-slate cards (`{colors.surface}`, `{rounded.lg}`) with hairline borders (`{colors.border}`), and code panels that foreground the developer product.

## Colors

Source pages analyzed: the homepage, the Relay product page, the pricing page, and the customers page. The palette is consistent across all four — a dark-native, near-monochrome system with a single violet accent family.

### Brand & Accent
- **Violet** (`{colors.primary}` — #6633ee): the brand's one accent. Links, highlighted headline words ("Trust"), active indicators, secondary-button fills, and the radial glow-washes all derive from it.
- **Violet Hover** (`{colors.primary-hover}` — #7a3dff): the brighter hover state for links and accents.
- **Soft Violet** (`{colors.primary-soft}` — #855cf1): the filled secondary-button base and the lighter glow-gradient stop.
- **On-Primary** (`{colors.on-primary}` — #ffffff): white label on violet fills.

### Surface
- **Canvas** (`{colors.canvas}` — #010314): the deep navy near-black page background across every page.
- **Surface** (`{colors.surface}` — #2a2b3a): the elevated dark-slate fill for feature cards, form cards, icon tiles, and badges.
- **Border** (`{colors.border}` — #383a4d): the faint hairline for card borders and dividers on the dark ground.
- **CTA Surface** (`{colors.cta-surface}` — #ffffff): the white pill primary CTA.
- **CTA Text** (`{colors.cta-text}` — #010314): navy-black label on the white pill.

### Text
- **Primary** (`{colors.text-primary}` — #ffffff): all headings and primary body on the dark canvas.
- **Secondary** (`{colors.text-secondary}` — #dfe1f4): lavender-tinted secondary body and code text.
- **Muted** (`{colors.text-muted}` — #babcd2): muted lavender-gray for meta, eyebrows, and footer links.
- **Subtle** (`{colors.text-subtle}` — #5e6077): the quietest gray for fine print and inactive states.

> Note: dembrandt also surfaced `#007bff`, `#0066dc`, `#3c93ff`, and `#ffcc00`. These originate from `--leva-colors-*` CSS variables — defaults of the **Leva** developer GUI library used in an interactive demo widget, not brand chrome. They render nowhere in the marketing page and are deliberately excluded from the palette.

## Typography

### Font Family
Three families define the voice. **Roobert** — a geometric grotesque sans — sets every display headline and section title, giving the page its contemporary product character. **Inter** (weight 500) handles body copy, links, and UI, staying quiet and legible on the dark canvas. **Roboto Mono** (weight 600) carries the developer layer: code snippets, API examples, log rows, and tracked eyebrow labels.

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| `{typography.display}` | 56px | 600 | 1.05 | -1px | Hero headline (Roobert) |
| `{typography.heading-1}` | 48px | 600 | 1.1 | -0.5px | Major section headings (Roobert) |
| `{typography.heading-2}` | 32px | 500 | 1.15 | -0.3px | Sub-section / band headings (Roobert) |
| `{typography.heading-3}` | 24px | 500 | 1.25 | 0 | Card headings (Roobert) |
| `{typography.heading-4}` | 18px | 500 | 1.35 | 0 | Small headings, feature titles (Roobert) |
| `{typography.body-lg}` | 16px | 500 | 1.6 | 0 | Lead paragraphs (Inter) |
| `{typography.body-md}` | 15px | 500 | 1.6 | 0 | Default body copy (Inter) |
| `{typography.body-sm}` | 14px | 500 | 1.5 | 0 | Dense body, card copy, button labels (Inter) |
| `{typography.link}` | 13px | 500 | 1.4 | 0 | Nav links, inline links (Inter) |
| `{typography.caption}` | 12px | 580 | 1.4 | 0.2px | Fine meta, logo-cloud captions (Inter) |
| `{typography.mono-code}` | 14px | 600 | 1.5 | 0 | Code panels, API snippets, log rows (Roboto Mono) |
| `{typography.mono-eyebrow}` | 12px | 600 | 1.4 | 0.5px | Eyebrows, badges, tracked labels (Roboto Mono) |

### Principles
The distinctive move is the sans/mono contrast: contemporary Roobert display headlines with negative tracking paired with a Roboto Mono developer layer for code and eyebrows. Inter body stays quiet between the two. Headlines run tight (weight 500–600, negative letter-spacing) for a modern, engineered feel; the mono layer signals "this is a developer product" wherever it appears.

### Note on Font Substitutes
Roobert is a licensed geometric grotesque — substitute a comparable modern sans such as "Inter", "Söhne", "Aeonik", or system-ui (tighten letter-spacing slightly on display sizes to match). Roboto Mono and Inter are open-source (Google Fonts / rsms) — use them directly.

## Layout

### Spacing System
- **Base unit**: 8px.
- **Tokens (front matter)**: `{spacing.xxs}` 4px · `{spacing.xs}` 8px · `{spacing.sm}` 12px · `{spacing.md}` 16px · `{spacing.lg}` 20px · `{spacing.xl}` 24px · `{spacing.xxl}` 32px · `{spacing.huge}` 40px · `{spacing.section}` 96px.
- Buttons and nav use compact `{spacing.sm} {spacing.xl}` padding; feature bands breathe at `{spacing.section}` with generous vertical whitespace between glow-lit sections.

### Grid & Container
Content is centered in a ~1200px container (top breakpoint 1440px+). The homepage is a single-column narrative punctuated by 2- and 3-up feature-card grids; the Relay product and pricing pages pair a heading + copy on the left with a card, mockup, or code panel on the right. The customers page runs a logo grid and quote cards. Section bands alternate flat canvas with glow-washed bloom zones.

### Whitespace Philosophy
Whitespace and the violet glow do the compositional work together. Sections are separated by large empty gaps rather than solid dividers, and the recurring purple bloom marks the start of major bands, giving the dark page rhythm and depth without hard rules. Where a boundary is needed, a faint hairline (`{colors.border}`) does the work quietly.

### Responsive Strategy

#### Breakpoints
| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 768px | Single column; nav collapses to a menu; 2-/3-up card grids stack to 1-up; code panels scroll horizontally |
| Tablet | 768–1023px | Card grids drop to 2-up; two-column feature rows begin stacking |
| Laptop | 1024–1439px | Multi-column grids intact; tightened gutters |
| Desktop | ≥ 1440px | Full layout; centered container; generous glow-lit section whitespace |

Breakpoint data is dense (dembrandt detected 27 media-query widths from 2000px down to 430px), indicating a carefully tuned fluid layout with many intermediate adjustments rather than a few hard jumps.

#### Touch Targets
The primary CTA (`{component.button-primary}`) and secondary pill (`{component.button-secondary}`) carry enough padding for a comfortable ≥44px tap height. Nav links collapse into a mobile menu while the white pill CTA stays visible.

#### Collapsing Strategy
The top nav collapses to a hamburger menu on mobile. Two-column feature rows stack; 2-/3-up card grids reflow to 1-up. Code panels gain horizontal scroll rather than wrapping. Glow-washed bands stay full-bleed.

#### Image Behavior
Feature sections lead with rounded product mockups (card visuals, payment-method UIs, encryption diagrams) on dark-slate surfaces. Customer logos render as monochrome lavender-gray marks in a logo cloud. Code panels are live-styled text, not images. Assets lazy-load below the fold.

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| 0 — Flat | 1px `{colors.border}` hairline or none | Dividers, inline elements |
| 1 — Card | `{colors.surface}` fill + hairline border + soft drop shadow | Feature cards, form cards, code panels, icon tiles |
| 2 — Elevated | `{colors.surface}` + layered shadow with a faint violet inset ring | Floating mockups, modal/toast surfaces, the payment-method card |
| 3 — Glow | violet radial bloom (`{colors.primary}` → transparent) | Atmospheric depth behind heroes and section bands |

Elevation is understated on the surfaces themselves — the design leans on the dark-slate/canvas contrast, hairline borders, and soft shadows with a subtle violet inset ring (dembrandt captured `rgba(190,167,255,0.24) 0 0 0 1px inset` on elevated cards). The real depth cue is the **violet glow-wash**, which sits behind content to lift entire bands off the canvas.

### Decorative Depth
Evervault's primary decorative device is the **violet radial glow-wash** — a purple bloom (`{colors.primary}` / `{colors.primary-soft}`) that recurs behind heroes, feature bands, and the footer. Combined with syntax-highlighted code panels and rounded dark-slate cards, it gives the monochrome dark page its signature atmosphere.

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0px | Full-bleed bands, dividers |
| `{rounded.sm}` | 8px | Badges, inputs, small tiles |
| `{rounded.md}` | 12px | Icon tiles, code panels, toasts |
| `{rounded.lg}` | 16px | Feature cards, form cards, modals, pricing tiers |
| `{rounded.xl}` | 20px | Large container panels, mockup frames |
| `{rounded.pill}` | 24px | Pill CTAs (primary + secondary buttons) |
| `{rounded.full}` | 9999px | Circular avatars, glow-wash bloom, status dots |

### Photography Geometry
Product mockups and diagrams sit in rounded (`{rounded.lg}`–`{rounded.xl}`) dark-slate frames. Buttons are full-round pills (`{rounded.pill}`). Customer avatars and status dots are fully round (`{rounded.full}`). The overall shape language is soft and rounded — a deliberately friendly counterpoint to the technical, encryption-heavy subject matter.

## Components

### Buttons

**`button-primary`** — the white pill CTA ("Get Started", "Talk to an Expert", "Try for free")
- White background `{colors.cta-surface}`, navy-black label `{colors.cta-text}`, type `{typography.body-sm}`, rounded `{rounded.pill}`, padding `{spacing.sm} {spacing.xl}`. The high-contrast pop against the dark canvas.

**`button-secondary`** — the soft-violet pill CTA
- Violet background `{colors.primary-soft}`, white label `{colors.on-primary}`, type `{typography.body-sm}`, rounded `{rounded.pill}`, padding `{spacing.sm} {spacing.xl}`.

**`button-ghost`** — outlined transparent pill (nav "Log in", secondary actions)
- Transparent fill, white label `{colors.text-primary}`, 1px `{colors.border}` border, type `{typography.body-sm}`, rounded `{rounded.pill}`, padding `{spacing.sm} {spacing.xl}`.

**`text-link`** — inline violet text CTA ("Learn more ->")
- Transparent, violet label `{colors.primary}`, type `{typography.link}`, hover shifts to white with a color-shift arrow.

### Cards & Containers

**`feature-card`** — a dark-slate product/feature card
- Dark-slate fill `{colors.surface}`, 1px `{colors.border}` hairline, white text `{colors.text-primary}`, type `{typography.body-sm}`, rounded `{rounded.lg}`, padding `{spacing.xl}`, usually with an `{component.icon-tile}` and a heading + `{component.text-link}`.

**`icon-tile`** — a small rounded feature-icon square
- Dark-slate fill `{colors.surface}`, 1px `{colors.border}` border, rounded `{rounded.md}`, 44px, holding a monochrome/violet glyph.

**`form-card`** — the "Add Payment Method" / secure-form surface
- Dark-slate fill `{colors.surface}`, 1px `{colors.border}` border, white text, rounded `{rounded.lg}`, padding `{spacing.xl}`, containing `{component.text-input}` primitives.

### Inputs & Forms

**`text-input`** — a form field (card number, expiry, CVC)
- Canvas fill `{colors.canvas}`, 1px `{colors.surface}` border, white text `{colors.text-primary}`, type `{typography.body-sm}`, rounded `{rounded.sm}`, padding `{spacing.sm} {spacing.md}`.

### Navigation

**`nav`** — the top navigation bar
- On the canvas `{colors.canvas}`, lavender links `{colors.text-secondary}` in `{typography.link}`, padding `{spacing.sm} {spacing.xl}`. Logo left, product/pricing/customers links center, "Log in" `{component.button-ghost}` + white-pill CTA right.

**`footer`** — the footer band
- On the canvas `{colors.canvas}` (glow-lit), muted lavender links `{colors.text-muted}` in `{typography.body-sm}`, padding `{spacing.section}`, multi-column link groups + logo.

### Signature Components

**`hero`** — the homepage / product hero
- On the canvas `{colors.canvas}`, Roobert `{typography.display}` headline with a violet `{component.highlight-word}` accent ("Flexible Payments Security"), Inter subtext, a `{component.button-primary}` + `{component.button-secondary}`, over a `{component.glow-wash}` bloom.

**`glow-wash`** — the signature violet radial bloom
- Violet `{colors.primary}` → transparent radial gradient (with `{colors.primary-soft}` stops), fully round `{rounded.full}`, sitting behind heroes, feature bands, and the footer. The brand's atmospheric fingerprint.

**`highlight-word`** — a violet-accented headline word
- Violet `{colors.primary}` set in the surrounding heading type — used to color one or two key words per headline ("Trust", "You own it").

**`code-block`** — a syntax-highlighted developer panel
- On the canvas `{colors.canvas}` inside a bordered frame `{colors.border}`, lavender/violet mono text `{typography.mono-code}`, rounded `{rounded.md}`, padding `{spacing.lg}` — showcasing SDK / REST API usage.

**`eyebrow`** — a tracked mono section label
- Muted lavender `{colors.text-muted}` in `{typography.mono-eyebrow}`, tracked — introduces section bands.

**`badge`** — a small mono tag (compliance marks, "SOC 2", "HIPAA")
- Dark-slate `{colors.surface}` background, lavender text `{colors.text-secondary}`, 1px `{colors.border}` border, mono `{typography.mono-eyebrow}`, rounded `{rounded.sm}`, padding `{spacing.xxs} {spacing.sm}`.

**`logo-cloud`** — the customer trust strip
- On the canvas `{colors.canvas}`, monochrome lavender-gray `{colors.text-muted}` logos with a `{typography.caption}` label ("Global leaders trust Evervault to secure their most sensitive payment data").

### Examples (illustrative)

> Auto-derived kit-mirror demonstration surfaces (`scripts/derive-examples-block.mjs`). Each `ex-*` entry references brand-native primitives so downstream consumers (`/preview-design`, `/generate-kit`) re-skin the same 10 surfaces consistently. `TO_FILL` markers indicate missing primitives — resolve in the LLM judgment pass.

**`ex-pricing-tier`** — Default Pricing tier card. Re-uses feature-card chrome — dark-slate surface, rounded corners, hairline border.
- Properties: `backgroundColor`, `textColor`, `borderColor`, `rounded`, `padding`

**`ex-pricing-tier-featured`** — Featured/highlighted tier — violet-accented surface with the brand purple as the active indicator + glow.
- Properties: `backgroundColor`, `textColor`, `borderColor`, `rounded`, `padding`

**`ex-product-selector`** — What's Included summary card — re-purposed for SaaS / B2B verticals (NOT a literal product gallery).
- Properties: `backgroundColor`, `rounded`, `padding`

**`ex-cart-drawer`** — Subscription summary — re-purposed for SaaS / B2B (line items per add-on, not literal cart).
- Properties: `backgroundColor`, `rounded`, `padding`, `item-divider`

**`ex-app-shell-row`** — Sidebar nav row inside the App Shell example. Active state uses brand violet as the indicator.
- Properties: `backgroundColor`, `activeIndicator`, `rounded`, `padding`

**`ex-data-table-cell`** — Default data-table th + td chrome. Header uses mono eyebrow typography; body uses body-sm.
- Properties: `headerBackground`, `headerTypography`, `bodyTypography`, `cellPadding`, `rowBorder`

**`ex-auth-form-card`** — Sign-in / sign-up card. Re-uses form-card chrome with text-input primitives inside.
- Properties: `backgroundColor`, `rounded`, `padding`

**`ex-modal-card`** — Modal dialog surface — same rounded dark-slate chrome as feature-card with elevated shadow.
- Properties: `backgroundColor`, `rounded`, `padding`

**`ex-empty-state-card`** — Empty-state frame — dark-slate card with a violet-accented icon and muted caption.
- Properties: `backgroundColor`, `rounded`, `padding`, `captionTypography`

**`ex-toast`** — Toast notification surface — rounded dark-slate card + medium shadow.
- Properties: `backgroundColor`, `rounded`, `padding`, `typography`


## Do's and Don'ts

### Do
- Keep the system dark-native — white + lavender text on deep navy `{colors.canvas}` — and let a single violet family (`{colors.primary}`) do all the accenting.
- Use the violet radial glow-wash (`{component.glow-wash}`) behind heroes and section bands — the signature atmospheric device.
- Set headlines in Roobert (`{typography.display}`) with tight negative tracking, and put code + eyebrows in Roboto Mono (`{typography.mono-code}`); keep Inter for body.
- Make primary CTAs white pills (`{component.button-primary}`) and secondary CTAs soft-violet pills (`{component.button-secondary}`); keep all buttons full-round (`{rounded.pill}`).
- Build cards as rounded dark-slate surfaces (`{colors.surface}`, `{rounded.lg}`) with faint hairline borders (`{colors.border}`), and foreground the developer product with syntax-highlighted code panels.

### Don't
- Don't introduce the Leva demo colors (`#007bff`, `#0066dc`, `#3c93ff`, `#ffcc00`) as brand chrome — they are a debug-GUI library's defaults, not part of the palette.
- Don't add a second accent hue — the system is deliberately monochrome-plus-violet; more color dilutes the encryption-grade calm.
- Don't set body in Roobert or headlines in Inter, and don't use Roboto Mono for prose — the sans/sans/mono roles are fixed.
- Don't square off the buttons or over-round the cards — the pill CTAs against `{rounded.lg}` cards is the intended contrast.
- Don't flatten the page to pure black-on-black — the violet glow-wash and the dark-slate/canvas contrast are what give the design its depth.
