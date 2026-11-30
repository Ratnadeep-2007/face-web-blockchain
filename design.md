# HH Goa 2026 - SIGNAL/ID Design System & Component Style Guide

This document defines the complete visual language, design tokens, color palette, typography hierarchy, UI component specifications, and generative layout rules for **HH Goa 2026 — SIGNAL/ID**.

---

## 1. Design Philosophy & Aesthetic Identity

SIGNAL/ID combines **Goa coastal heritage** (sun, sea waves, Portuguese architectural arches, warm sunset tones) with **cyber-builder utility** (deterministic hash glyphs, monospace data grids, barcodes, high-contrast badges).

- **Brand Motto:** `LESS NOISE. YOUR SIGNAL.`
- **Event Identity:** `#FrameInGoa` / `HH GOA 2026 — OPEN TRIALS`
- **Design Mood:** Vibrant Retro-Tropical meets High-Utility Developer Credential
- **Surface Language:** Warm ivory paper textures, frosted glassmorphism overlays (`backdrop-filter: blur(16px)`), crisp dark emerald strokes, and hot coral & sun gold accents.

---

## 2. Color Palette & Design Tokens

### 2.1 Core Brand Palette

| Token Name | CSS Variable | Hex Code | RGB / HSL | Usage & Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Forest Green** | `--green` | `#064e3b` | `rgb(6, 78, 59)` | Primary brand color, hero headers, buttons, card borders, footer background, primary badge strokes |
| **Night Teal** | `--green-dark` | `#06372f` | `rgb(6, 55, 47)` | Dark high-contrast text, form text, card footers, barcode bars, deep shadows |
| **Hot Coral Pink** | `--pink` | `#eb2c66` | `rgb(235, 44, 102)` | Active tab states, secondary CTAs, step badge numerals, signal highlights, brand logo symbol |
| **Goa Sun Gold** | `--yellow` | `#f8b817` | `rgb(248, 184, 23)` | Sunshine motifs, glyph arcs/petals, badge ribbon accents, warning/ready indicators, sponsor accents |
| **Floral Cream** | `--cream` | `#fffaf0` | `rgb(255, 250, 240)` | Canvas page background, card surfaces, badge bases, pill chip backgrounds |
| **Emerald Border** | `--border` | `rgba(6,78,59,0.15)` | `rgba(6, 78, 59, 0.15)` | Container dividers, glass card boundaries, input container borders |

### 2.2 Supporting & Functional Tones

| Semantic Role | Value | Notes |
| :--- | :--- | :--- |
| **Canvas Background** | `radial-gradient(circle at 92% 6%, rgba(248,184,23,.08), transparent 18rem), radial-gradient(circle at 2% 65%, rgba(235,44,102,.06), transparent 24rem), #fffaf0` | Subtle tropical glow behind glass cards |
| **Glass Surfaces** | `rgba(255, 250, 240, 0.86)` with `backdrop-filter: blur(16px) saturate(1.04)` | Floating panels, form containers, status boxes |
| **Input Background** | `#fffdf9` (`rgba(255, 253, 249, 0.94)`) | High-clarity input surface against ivory cards |
| **Muted Text (Slate)** | `#52665d` / `#395b4e` | Subtitles, lede copy, step descriptions, hint text |
| **Success / Valid** | `#278547` | Ready indicators, active live signal dot, verified checkmarks |
| **Neutral Fallback** | `#dad9da` | Avatar loading fallback, placeholder silhouette background |
| **Badge Sand Gold** | `#fff1c9` / `#ffe0a5` | Goa ID pass background scenes and architectural fills |

---

## 3. Typography System

### 3.1 Font Families

```css
/* Body & Global UI */
--font-sans: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;

/* Data, Credentials, Tags & Code */
--font-mono: ui-monospace, Consolas, Menlo, "Cascadia Code", monospace;

/* Hero Headlines & Display */
--font-display: Impact, Haettenschweiler, "Arial Narrow Bold", sans-serif;

/* High-Impact Badges & Ribbons */
--font-heavy: "Arial Black", Arial, sans-serif;

/* Heritage / Editorial Accents */
--font-serif: Georgia, "Times New Roman", serif;
```

### 3.2 Type Hierarchy & Scale

| Style Level | Font Family | Size / Line Height | Weight | Tracking (Letter Spacing) | Usage Example |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display H1** | Display (`Impact`) | `clamp(58px, 7vw, 112px) / 0.88` | 900 | `0` | "YOUR STACK HAS A SIGNAL." |
| **Page H1** | Display (`Impact`) | `clamp(48px, 5vw, 84px) / 0.96` | 900 | `0.02em` | "Build your Signal ID." |
| **Section H2** | Heavy (`Arial Black`) | `clamp(30px, 4vw, 56px) / 1.02` | 900 | `-0.01em` | Principle & Feature Headings |
| **Card Name H2** | Display (`Impact`) | `clamp(26px, 3.5vw, 36px) / 0.96` | 900 | `1.6px` (0.05em) | Builder name on generated SVG |
| **Eyebrow Tag** | Monospace (`ui-monospace`) | `12px / 1` | 900 | `0.16em` | `HH GOA 2026 / OPEN TRIALS` |
| **Lede / Intro** | Sans (`Inter`) | `18px / 1.55` | 500 | `normal` | Hero intro paragraphs |
| **Card Ribbon** | Heavy (`Arial Black`) | `13px – 18px / 1` | 900 | `0.03em` | Builder Class ribbons |
| **Monospace Data** | Monospace (`ui-monospace`) | `11px – 14px / 1.2` | 800-900 | `0.06em` – `0.12em` | Signal IDs, Roles, Team metadata |
| **Button Text** | Monospace (`ui-monospace`) | `11px – 13px / 1` | 900 | `0.06em` | `DOWNLOAD`, `SHARE TO X` |
| **Micro / Hint** | Monospace (`ui-monospace`) | `9px – 10px / 1.2` | 600-800 | `0.08em` | Upload hints, character counters |

---

## 4. UI Component Architecture & Styles

### 4.1 Navigation Bar (`.nav`, `.app-nav`)
- **Container:** Sticky glass bar (`border-radius: 0 0 22px 22px`, `background: rgba(255,250,240,0.82)`, `backdrop-filter: blur(18px)`).
- **Logo Mark (`.logo-mark`):** Dual-tone icon featuring the official HH Goa architectural window seal.
- **Nav Links (`.nav-links`):** Monospace navigation buttons (`13px`, weight 800). Active state indicated by a `3px solid var(--pink)` underline.
- **Tagline Pill (`.tagline-pill`):** `border: 1.5px solid var(--green)`, pill radius (`999px`), monospace uppercase badge: `LESS NOISE. YOUR SIGNAL.`

### 4.2 Buttons & Action Triggers

| Variant | Class / Structure | Normal State | Hover / Focus State | Active / Disabled |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Green** | `button` / `.landing-actions button` | Background: `--green`, Text: `--cream`, Border: `1.5px solid var(--green)`, Radius: `999px` or `10px` | Background: `--green-dark`, translateY(-1px) | Disabled: `opacity: 0.55`, `cursor: wait / not-allowed` |
| **Accent Pink** | `.action-row .outline-pink` | Background: `transparent`, Text: `--pink`, Border: `1px solid var(--pink)` | Background: `rgba(235,44,102,0.08)` | Active state in mode switch: filled `--pink`, text `--cream` |
| **Gold CTA** | `.signal-principle button` | Background: `--yellow`, Text: `--green`, Border: `1.5px solid var(--yellow)` | Background: `#e5a50f`, translateY(-1px) | High-contrast callout button |
| **Pill Mode Switch** | `.mode-switch button` | Background: `transparent`, Text: `--green`, Border: `none`, Radius: `999px` | Background: `rgba(6,78,59,0.06)` | Active item: Background: `--pink`, Text: `--cream` |

### 4.3 Form Cards & Input Controls (`.form-card`, `.builder-form`)
- **Card Container:** `border: 1px solid var(--border)`, `border-radius: 14px`, `background: rgba(255,250,240,0.86)`, `box-shadow: 0 14px 36px rgba(6,55,47,0.08)`.
- **Field Headings:** Step numbered circle (`22px` circular badge with `--pink` background and white bold number), followed by uppercase field name and right-aligned character meter (`0/32`).
- **Text Inputs & Textareas:**
  - Base: `background: rgba(255,253,249,0.94)`, `border: 1px solid rgba(6,78,59,0.16)`, `border-radius: 8px`, `padding: 12px 13px`, `color: #06372f`.
  - Focus: `border-color: var(--pink)`, `box-shadow: 0 0 0 3px rgba(235,44,102,0.08)`, `outline: none`.
- **Upload Dropzone (`.upload-card`):**
  - Border: `1px dashed rgba(6,78,59,0.2)`.
  - Dragging state: `border-color: var(--pink)`, `background: rgba(235,44,102,0.055)`, `transform: translateY(-1px)`.
  - Indicator: `.success-dot` (22px circle with green checkmark or spinning indicator).
- **Banner Notice (`.generate-banner`):** Forest green container (`--green`), white monospace text with gold asterisk badge (`* STACK SIGNAL READY`).

### 4.4 Loading Avatars (`.photo-loading-avatar`)
- Dual-color animated spinner ring with `--pink` and `--yellow` stroke segments (`animation: signal-avatar-spin 1.1s linear infinite`).
- Shimmer light sweep (`animation: signal-avatar-shine 1.35s ease-in-out infinite`).
- Accessible support with `@media (prefers-reduced-motion: reduce)`.

### 4.5 Status Messages & Alerts (`.status-message`)
- **Style:** Left-bordered card (`border: 1px solid rgba(6,78,59,.18)`, `border-left: 4px solid var(--green)`, `border-radius: 10px`, `background: rgba(255,255,255,.74)`).
- **Typography:** `font: 600 12px/1.45 ui-monospace, monospace`, `color: #35564a`.
- **Accessibility:** Configured with `role="status"` and `aria-live="polite"`.

---

## 5. Builder ID & Team Signal Visual Specifications

### 5.1 Individual Builder Card (SVG Specification)
- **Canvas Resolution:** `1536 x 1024` (Aspect ratio: `3:2`).
- **Front Side Layout (Left Half):**
  - **Photo Slot:** `x="58" y="170" width="274" height="348" rx="12"`, face-centered portrait clip.
  - **Generative Signal Glyph:** `transform="translate(389, 282) scale(0.95)"`, circular frequency rings, sun petals, arc paths, and node intersections.
  - **Builder Name:** `x="390" y="616"`, `Impact` font, scaled dynamically (`18px – 30px`) based on character length, color: `#064e3b`.
  - **Role Badge:** `x="198" y="699"`, `Arial Black`, color: `#06372f`.
  - **Builder Class:** `x="554" y="699"`, `Arial Black`, stack-derived classification.
  - **Team Name:** `x="390" y="779"`, uppercase bold text.
  - **Credential Barcode & ID:** `x="417" y="819"`, procedural barcode generator seeded by Signal ID + clean monospace ID.
- **Back Side Layout (Right Half):**
  - Goa community manifesto text on ivory backing.
  - Final punchline in electric pink (`#eb2c66`): *"Come for the code, stay for the vibes."*

### 5.2 Team Signal Frame (SVG Specification)
- **Canvas Resolution:** `1080 x 1350` (Vertical poster / Instagram & X ready `4:5` ratio).
- **Structure:**
  - **Arch Portal Header:** Traditional triple-arch Portuguese-Goan window frame (`#fff8e7` fill, triple emerald/pink/gold borders).
  - **Combined Team Glyph:** Central synthesis of 2-3 builders' frequencies and tech signatures.
  - **Connection Vectors:** Procedural bezier connectors linking individual member photo nodes to the central frequency core.
  - **Builder Grid:** 2 or 3 circular member badges with individual role, name, and Signal ID credentials.
  - **Footer Wave & Seals:** Wave baseline geometry, `#FrameInGoa` seal, and `LESS NOISE. OUR SIGNAL.` seal.

---

## 6. Generative Engine & Signal Classification

### 6.1 Signal Types
Deterministic seed assigns 1 of 4 foundational frequency geometry styles:

```
[SEED] ───► [MODULO 4] ───┬──► 0: TRACE  (Linear circuit trajectories & orthogonal data nodes)
                          ├──► 1: ORBIT  (Concentric orbital paths & planetary frequency rings)
                          ├──► 2: MESH   (Interconnected network nodes & polygonal mesh lattices)
                          └──► 3: PULSE  (Radial wave bursts & solar petal harmonics)
```

### 6.2 Builder Classes Matrix

| Primary Stack Inputs | Semantic Keywords | Generated Builder Class |
| :--- | :--- | :--- |
| **AI + Systems** | `pytorch`, `cuda`, `transformers`, `tensorflow` | `MODEL ENGINEER` |
| **AI + Backend** | `langgraph`, `langchain`, `crewai`, `agents`, `rag` | `AGENT ARCHITECT` |
| **AI + Web3** | `agents`, `llm` + `solidity`, `ethereum`, `solana` | `AGENT PROTOCOLIST` |
| **Web3 + Systems** | `solidity`, `foundry`, `hardhat` + `rust` | `PROTOCOL SMITH` |
| **Frontend + Design** | `figma`, `ui/ux` + `tailwind`, `react`, `nextjs` | `INTERFACE ENGINEER` |
| **Cloud + Systems** | `kubernetes`, `docker`, `terraform` + `aws/gcp` | `INFRASTRUCTURE OPERATOR` |
| **Mobile + Design** | `react native`, `flutter`, `swift`, `kotlin` | `MOBILE EXPERIENCE BUILDER` |
| **Full Stack (General)**| `react` + `node/postgres/python` | `FULL-STACK SHIPPER` |
| **AI + Full Stack** | `ai` + `frontend` + `backend` | `PRODUCT SYNTHESIST` |

---

## 7. Responsive Layout Breakpoints & Rules

| Viewport Width | Target Devices | Layout Adjustments |
| :--- | :--- | :--- |
| **> 1180px** | Desktop Displays | 2-column studio layout (`.75fr / 1.6fr`), dual-side SVG card preview side-by-side, 3-column team row. |
| **768px – 1180px** | Tablets & Laptops | Single-column studio stack, centered card preview, 2-column or 3-column adapted team builder. |
| **< 768px** | Mobile Devices | Full-width vertical flow, sticky bottom action row with blur backdrop (`backdrop-filter: blur(12px)`), single-column team inputs, touch-optimized hit targets (min `48px`). |

---

## 8. Accessibility & Performance Checklist

1. **Color Contrast:** All body text meets WCAG AA standards (Forest Green `#064e3b` and Night Teal `#06372f` against Cream `#fffaf0` exceed `10:1` contrast ratio).
2. **Reduced Motion:** Spinners and shimmering overlays disable animations automatically under `@media (prefers-reduced-motion: reduce)`.
3. **Screen Readers:** All non-text graphics include semantic `aria-label` or `aria-hidden="true"`, and status updates use `role="status"` with `aria-live="polite"`.
4. **Privacy-First Architecture:** Photo decoding, face-aware focal framing, background extraction, and card rendering execute strictly **client-side** in Web Workers / Canvas.
