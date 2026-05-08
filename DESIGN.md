# Design System — Acid Editorial (Dark) · A-lite branch
## Wired's editorial discipline, rewritten for chat + supplier recommendations

> **Version: DESIGN.md-Marketrack-v1** · frozen 2026-05-08
> Sanctioned reference for the Marketrack chat + supplier recommendation product. Future material changes ship as v1.x patches (changelog only) or v2 (header bump + section restructure).

---

## 0. A-LITE Deviations (active rules for this project)

This project runs on **Variant A as the baseline** with the following approved overrides. Sections §1–§10 below remain the reference baseline; where an A-lite rule appears, **A-lite wins**.

- **Messages use bubbles, not editorial rows** (overrides §4 "Message Row" + §7 "Don't use chat bubbles"). AI messages are left-aligned with a 32px circular avatar + a soft dark bubble (`#141414` bg, 1px `#1F1F1F` hairline, 8px radius, Paper text). USER messages are right-aligned with an Acid Yellow bubble (`#D8F90A` bg, near-black text, 8px radius, no border). Role kickers (`USER` / `AI`) are **dropped** — avatar + position carry the signal.
- **Borders are soft, not 2px hard white** (overrides §6 depth table rows 3–4 + §7 "Do use 2px hard borders"). Primary surfaces use the **module approach**: `#141414` surface on `#0A0A0A` canvas carries the block weight via brightness step. Key framed blocks (`.supp-card`, `.score-card`, `.type-card`, `.supp-mini`, `.case-item`) carry a 1px `#1F1F1F` or `#2A2A2A` hairline on top. 2px `#EDEDED` hard borders are retired across the UI (the `.auto-judge-card` keeps a 1px Acid Yellow accent border as the sole exception).
- **Radius scale expanded** (overrides §5 "Border Radius Scale"). Active scale:
  - `8px` — chat bubbles (both AI and USER), file chips
  - `4px` — cards, inputs, composer, theme tabs, logo containers, score chips
  - `0` — CTA buttons (brutalist angle preserved on action-tier)
  - `50%` — avatars, icon buttons
  - `9999px` — status pills (`.pill`, `.tag-sm`)
- **Entrance animations permitted on the Recommendations tab only** (extends §4 / §7 no-transform rule for `#view-rec` only). Approved patterns:
  - **Fade-up reveal**: `opacity 0 + translateY(14px) → 0`, `cubic-bezier(0.2, 0.8, 0.3, 1)`, 550ms, staggered ~80ms — full spec in §8 *Entrance Animation — Staggered Fade-Up*.
  - **Scorecard count-up + ring-draw**: triptych of mini-ring + score number animates on view activation — full spec, structure, and timing in §9 *Match-Score Scorecard (A-lite reveal pattern)*.
  - Animations re-trigger each time the user navigates to `#view-rec` (on `go('rec')`).
  - All other tabs (`#view-chat`, `#view-detail`) stay static — no hover lift, no entrance effects, no transforms. §7 "Don't rely on hover lift or scale effects" still applies outside the rec tab.
- **Rings use a disciplined 3-tier palette** (overrides §4 match-score "single Acid Yellow" rule for ring glyphs specifically). The rec-hero three concentric rings tier by position: outer `#4A4A4A` (muted) → middle `#EDEDED` (paper) → inner `#D8F90A` (acid). Scorecard mini-rings tier by match quality: `.fit.best` → Acid Yellow, default → Paper, `[data-color="move"]` → Muted. Match-score **numbers** (e.g. `92`, `94% MATCH`) still render Acid Yellow per §4 — only the ring stroke is tiered.

- **Silver Palette expansion** (extends §2 single-accent rule and overrides §Gradient System for the explicit selectors below). A-lite introduces a sanctioned silver/grayscale gradient family that gives surfaces brand presence without competing with Acid Yellow. Permitted only on these selectors:
  - `.msg.user .bubble` — `linear-gradient(135deg, #3A3A3A 0%, #1A1A1A 100%)` background, `#EDEDED` text, 1px `#2A2A2A` border, **2px Acid Yellow `#D8F90A` left-accent thread**, 4px radius, `padding: 10px 14px`, `font-size: 14.5px`, `max-width: 440px`. This replaces the original A-lite solid Acid Yellow user bubble — Acid Yellow is now retired to a single edge thread on USER messages.
  - `.rec-hero h1` — silver-fill text via `linear-gradient(135deg, #FFFFFF 0%, #9A9A9A 100%)` + `background-clip: text` + `-webkit-text-fill-color: transparent`. The only place type "sings" through fill — body copy and other headlines stay solid.
  - `.det-hero .logo` — `linear-gradient(135deg, #2A2A2A 0%, #0A0A0A 100%)` with 1px `#2A2A2A` border, `#EDEDED` text. Detail-page hero supplier-logo tile only.
  - `.cap-item .bar > span` — `linear-gradient(90deg, #5A5A5A 0%, #B0B0B0 100%)`, `border-radius: 0`, `box-shadow: none`. Capability bars on the detail page render in silver — Acid Yellow is reserved for the single hero metric on that page.
  - `.mini-bar > span` — `linear-gradient(90deg, #D8F90A 0%, #5EEAD4 100%)`, `border-radius: 0`. Directional fill on small inline progress bars. The teal endpoint `#5EEAD4` is permitted **only here**; do not introduce teal anywhere else.
  Outside these explicit selectors, silver, teal, or any other multi-stop non-acid gradient remains prohibited.

- **Scorecard tri-palette** (extends §0 ring tier rule from grayscale to color, scoped to the recommendation-reveal scorecard triptych only). The three scorecards map color to match-quality position:
  - Card 1 `[data-color="move"]` — **Warm Orange `#FB923C`** (良好适配)
  - Card 2 `.fit.best` — **Acid Yellow `#D8F90A`** (最佳适配, the winner — never demote)
  - Card 3 `[data-color="stand"]` — **Lime Green `#A3E635`** (基本适配)
  Each color applies coherently across the card: `.score-body .sc` (the score number), `.mini-ring circle.val` (ring stroke), `.fit` tag (fill `rgba(c, 0.12–0.14)`, text `c`, border `rgba(c, 0.30–0.35)`), card vertical tint background `linear-gradient(180deg, rgba(c, 0.05) 0%, rgba(c, 0) 70%), #141414`, and card border `rgba(c, 0.25–0.30)`. This triptych is **the** sanctioned place where multiple accent colors coexist; do not introduce orange or lime anywhere else in the system.

All other Variant A rules remain in force: single accent color (with the two sanctioned expansions above as the only exceptions), mono for numeric data, zero shadows, gradients limited to the progress shimmer + Silver Palette + scorecard tints, Inter/JetBrains Mono/Playfair type stack, mono-caps role labels and data, editorial hierarchy, no decorative imagery.

---

## 1. Visual Theme & Atmosphere

This system takes Wired's editorial discipline — 2px hard rules, square corners, typographic hierarchy, zero shadows — and inverts it into a dark canvas with a single acid-yellow accent. The result reads like a Bloomberg terminal pressed into service as a chat product, or a rave flyer that decided to become enterprise software. The grid is quieter than Wired's newsstand density (this is a product, not a magazine), but the same principles hold: no shadows, no rounded corners, no gradients, no decoration that doesn't earn its place.

The signature move carries over: **ALL-CAPS mono kickers** label every distinct voice in the interface — USER, AI, SUPPLIER, SYSTEM — the way WIRED kickers label story categories. That mono caps rhythm is what makes the interface instantly recognizable as "editorial software" rather than generic SaaS chat.

There is exactly one accent color that matters: **Acid Yellow `#D8F90A`** — used for AI's live thinking state, match-score highlights, primary CTAs, focus outlines, and any data value that deserves to glow. Everything else is grayscale on near-black.

**Key Characteristics:**
- Dark canvas (`#0A0A0A`) as the page baseline — not pure black, to avoid OLED cave-ness
- Single saturated accent: `#D8F90A` Acid Yellow, used sparingly and only on dark surfaces
- Square corners on every container, message, button, input (only icon buttons / avatars are circular)
- 2px hard borders in warm white (`#EDEDED`) on primary surfaces — printerly, not webby
- Mono ALL-CAPS role labels above every message and recommendation (tracking 0.9–1.2px)
- Hairline rules instead of cards — supplier recommendations are rule-separated editorial blocks
- Zero shadows, zero gradients, zero glassmorphism — depth comes from rule weight alone
- Typography does the work that colors usually do

---

## 2. Color Palette & Roles

### Canvas & Surface
- **Canvas Black** (`#0A0A0A`): Default page background. Near-black to avoid OLED burn-out, preserves readability on long sessions.
- **Surface Ink** (`#000000`): Reserved for specific "ribbon" moments — section headers, modal headers, inverted utility strips. Never the main canvas.
- **Elevated Surface** (`#141414`): One step lighter than canvas — for composer input row, fixed header, any "always-on-top" chrome.
- **Hairline Tint** (`#1F1F1F`): Barely-there separators between rows of the same type.
- **Hard Rule** (`#2A2A2A`): Slightly more present than hairline tint — for module dividers, between-recommendation rules.

### Ink (Text)
- **Paper** (`#EDEDED`): Default text color. Warm off-white — not `#FFFFFF`, which reads as harsh on dark.
- **Paper Strong** (`#FFFFFF`): Headlines, strong emphasis, primary button label on yellow fill.
- **Ink Muted** (`#8A8A8A`): Timestamps, metadata, secondary info, kicker labels at rest.
- **Ink Disabled** (`#4A4A4A`): Inactive state, disabled labels, empty-composer placeholder accents.

### The Single Accent
- **Acid Yellow** (`#D8F90A`): The one brand color. Used for:
  - AI "thinking" / live streaming state indicator
  - Match score highlights (e.g., "94% MATCH")
  - Primary CTA fill (button background)
  - Focus outline on inputs
  - Active tab / active nav indicator
  - Hover state on inline links
- **Acid Yellow Pressed** (`#B8D608`): 15% darker — for `:active` states and "just-pressed" feedback.
- **Acid Yellow Muted** (`#6B7C05`): For yellow text on near-yellow backgrounds (rare — contrast aid).

**Strict rule:** Acid Yellow appears ONLY on dark surfaces (`#0A0A0A`, `#141414`, `#000000`). If you ever ship a light-mode surface (e.g., a PDF export or print view), Acid Yellow must be replaced with `#000000`. Never use Acid Yellow on `#FFFFFF` — contrast insufficient (~1.9:1).

### Semantic (Minimal)
WIRED's original omitted these; a chat product cannot. Keep them desaturated and editorial.
- **Signal Red** (`#FF4D4D`): Errors, destructive actions, disconnected state.
- **Signal Green** (`#4ADE80`): Success confirmations, "supplier online" indicators.
- **Signal Amber** (`#FFB020`): Warnings, "verifying" states. Distinct from Acid Yellow — lower saturation, more orange.

### Gradient System
**Essentially none.** The system is flat — if an area needs "glow," it uses Acid Yellow on Canvas Black at full saturation; the color does the glowing.

**Single sanctioned exception — progress / loading shimmer.** Progress-bar fills and indeterminate loading indicators may use a single-hue linear gradient `linear-gradient(90deg, transparent, #D8F90A, transparent)`, where motion along the gradient axis communicates activity. This is the only gradient permitted in Variant A. All other surfaces — buttons, backgrounds, cards, text, borders — remain strictly flat.

---

## 3. Typography Rules

Three faces, three jobs. Dropped Wired's BreveText serif body — chat messages need sans-serif legibility, not editorial reading weight. The serif is kept only as a rare display face for "hero" moments (empty states, greeting).

### Font Family
- **Editorial Display** (`Playfair Display` fallback `Georgia, serif`) — Rare display type: empty-state headlines, agent name in greeting, major section titles. Never body.
- **UI Primary** (`Inter` fallback `system-ui, -apple-system, sans-serif`) — Everything: user messages, AI messages, buttons, nav, inputs, labels, body.
- **Mono Label** (`JetBrains Mono` fallback `ui-monospace, SFMono-Regular, monospace`) — Role kickers (USER, AI, SUPPLIER), timestamps, data values, match scores, numeric highlights. **ALWAYS UPPERCASE** for labels and data.

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|---|---|---|---|---|---|---|
| Empty State Headline | Editorial Display | 40px / 2.5rem | 400 | 1.10 | -0.4px | "WHAT CAN I HELP YOU SOURCE?" — rare, never in chat flow |
| Section Title | Inter | 20px / 1.25rem | 700 | 1.20 | -0.2px | "Recommended Suppliers", module labels |
| Message Body | Inter | 15px / 0.94rem | 400 | 1.55 | 0 | Standard message text — both user and AI |
| AI Long Response | Inter | 15px / 0.94rem | 400 | 1.60 | 0.1px | Slightly looser leading for AI's longer reasoning outputs |
| Button Label | Inter | 14px / 0.88rem | 600 | 1.20 | 0.4px | Primary CTA — optional UPPERCASE |
| Input Text | Inter | 15px / 0.94rem | 400 | 1.40 | 0 | Composer input |
| Role Kicker | JetBrains Mono | 11px / 0.69rem | 500 | 1.20 | 1.2px | UPPERCASE — "USER" / "AI" / "SUPPLIER" above every message |
| Timestamp | JetBrains Mono | 11px / 0.69rem | 400 | 1.20 | 1.0px | UPPERCASE — "2 MIN AGO" / "14:32" |
| Match Score | JetBrains Mono | 14px / 0.88rem | 600 | 1.20 | 0.8px | UPPERCASE — "94% MATCH" — colored `#D8F90A` |
| Data Value | JetBrains Mono | 13px / 0.81rem | 500 | 1.40 | 0.6px | UPPERCASE — supplier stats, SKU numbers, pricing |
| Caption / Meta | Inter | 12px / 0.75rem | 400 | 1.40 | 0.2px | Minor UI metadata |

### Principles
- **Three faces, three jobs.** Inter for reading and clicking, JetBrains Mono for labeling and data, Playfair for rare editorial display. They never trade roles.
- **Mono is always UPPERCASE.** Every JetBrains Mono usage as a label carries `text-transform: uppercase` and ≥0.8px letter-spacing. Lowercase mono should not appear anywhere in the UI (mono in code blocks is an exception).
- **Message body stays ordinary.** Don't stylize message content with display faces or uppercase — messages are read, not admired.
- **Numbers and scores get mono.** Anything quantitative (prices, match %, SKUs, quantities, dates) renders in JetBrains Mono. This is the single strongest cue that the interface is "operational," not decorative.
- **Acid Yellow colors data, never chrome.** When Acid Yellow appears in text, it's almost always on a number or score — not on a headline or body word.

### Note on Font Substitutes
Playfair Display's metrics run slightly wider than WiredDisplay. If you switch to Instrument Serif or GT Sectra, loosen display line-height by +0.05. Inter and JetBrains Mono work at stated token values. **Never substitute Inter with a condensed sans** (Oswald, Barlow Condensed) — chat messages need standard x-height for quick scanning.

---

## 4. Component Stylings

### Message Row (core pattern)

Messages are NOT bubbles. They are editorial rows separated by hairline rules.

**Structure:**
- `Mono Kicker` (role label: USER / AI / SUPPLIER / SYSTEM) in 11px JetBrains Mono uppercase, `#8A8A8A`, sitting 4px above the message body
- `Message body` in 15px Inter regular, `#EDEDED`
- `Timestamp` in 11px JetBrains Mono uppercase, `#4A4A4A`, aligned opposite the kicker on the same row
- Vertical padding: 16px top, 20px bottom
- Separated from the next message from a different speaker by a 1px `#1F1F1F` hairline rule. Same-speaker consecutive messages merge with a 12px gap and no rule.

**USER messages:**
- Kicker color: `#8A8A8A`
- Body color: `#EDEDED`
- Left-aligned full-width — no right-alignment, no bubble, no background

**AI messages:**
- Kicker: "AI" in `#D8F90A` Acid Yellow when actively streaming, `#8A8A8A` when idle
- Body color: `#EDEDED`
- When AI is actively streaming, a 2px Acid Yellow vertical rule appears on the far left of the message row — `border-left: 2px solid #D8F90A`. Disappears on completion.

**SYSTEM messages:**
- All mono uppercase in `#8A8A8A`, 12px — e.g., "NEW SESSION STARTED · 14:32"
- Full-width, centered or left-aligned, with hairline rules above and below
- No body text — the mono caps IS the message

### Recommendation Block (supplier card)

Supplier recommendations are the **only** "contained" UI element. They carry a visible structure without becoming rounded cards.

**Structure:**
- `2px solid #EDEDED` border on all four sides
- `0` border radius
- Internal padding: 20px
- Background: `#0A0A0A` (same as canvas — border does the work)
- When hovered: background shifts to `#141414`, border stays `#EDEDED` — no lift, no shadow

**Block anatomy (top to bottom):**
1. **Header row**: mono kicker "SUPPLIER · [CATEGORY]" on the left in `#8A8A8A`, match score on the right in `#D8F90A` Acid Yellow (e.g., "94% MATCH")
2. **Hairline rule** `#2A2A2A`, full block width
3. **Supplier name** in Inter 17px / 600 / `#FFFFFF`
4. **One-line description** in Inter 14px / 400 / `#8A8A8A`
5. **Data grid** — 2 or 3 columns of `LABEL` / `VALUE` pairs:
   - Label in JetBrains Mono 10px UPPERCASE `#8A8A8A`
   - Value in JetBrains Mono 14px / 500 `#EDEDED`
6. **Action row**: single primary CTA (e.g., "REQUEST QUOTE") + tertiary "VIEW DETAILS" link

Recommendations never stack as shadowed cards. When multiple appear, they share a 20px vertical gap with a 1px `#2A2A2A` rule between them — or sit in a 2-column grid with a 20px gutter and no rule.

### Buttons

**Primary CTA — Acid Fill**
- Background: `#D8F90A` Acid Yellow
- Text: `#000000`, Inter 14px / 600 / 0.4px tracking, optional UPPERCASE
- Border: `2px solid #D8F90A` (matches fill — no double-outline)
- Border radius: `0`
- Padding: 12px vertical, 20px horizontal
- Hover: background → `#B8D608` Acid Yellow Pressed, border matches
- Active: background → `#B8D608`, no transform (no push-down, no ripple)
- Transition: 120ms color only
- Use for: "Send", "Request Quote", "Confirm" — one per screen region

**Secondary CTA — Outlined**
- Background: `transparent`
- Text: `#EDEDED`, Inter 14px / 600 / 0.4px tracking
- Border: `2px solid #EDEDED`
- Border radius: `0`
- Padding: 12px vertical, 20px horizontal
- Hover: background → `#EDEDED`, text → `#0A0A0A` (pure inversion)
- Transition: 120ms color/background only

**Tertiary — Inline Link**
- Text: `#EDEDED`, Inter 14px regular, underline always present
- Hover: color → `#D8F90A`, underline stays
- No padding, no border, no background

**Icon Button**
- Border radius: `50%` — the only circular shape in the system (alongside avatars)
- Size: 32–40px square footprint
- Border: none, or `1px solid #2A2A2A` depending on placement
- Icon stroke: 1.5px, `#EDEDED` at rest, `#D8F90A` when active
- Used exclusively for: voice input, attach, regenerate, copy, icon-only controls

### Composer (input)

The chat composer is the strongest persistent UI element.

- Container background: `#141414` (Elevated Surface)
- Border: `2px solid #2A2A2A` at rest, `2px solid #D8F90A` on focus
- Border radius: `0`
- Padding: 14px vertical, 16px horizontal
- Text: Inter 15px / 400 / `#EDEDED`
- Placeholder: Inter 15px / 400 / `#4A4A4A`
- Focus: border swaps to `#D8F90A`. No glow, no outline ring, no box-shadow.
- Send button sits inside the composer, flush right — icon button style, icon turns `#D8F90A` when the input has content.

### Inputs & Forms (non-composer)
- Background: `#0A0A0A`
- Border: `2px solid #2A2A2A` at rest, `#D8F90A` on focus
- Border radius: `0`
- Padding: 10px vertical, 14px horizontal
- Focus outline: the 2px border itself — no additional outline or shadow.
- Error: border swaps to `#FF4D4D`, error text below in the same red, 12px Inter.
- Disabled: background `#141414`, text `#4A4A4A`, border `#2A2A2A`.

### Editorial Ribbons & Section Markers
- Full-bleed `#000000` strip at ~36px tall
- Label inside: JetBrains Mono 12px / 600 / 1.2px tracking, `#EDEDED`, UPPERCASE
- Used for: session headers, "RECOMMENDED SUPPLIERS" modules, category separators
- No rounded ends, no padding refinement

### Data Highlights
- Any metric, count, price, or score that should stand out: wrap the numeric value in a span with `color: #D8F90A` and JetBrains Mono font
- Never highlight words — only numbers and mono-formatted identifiers (SKUs, IDs)
- Never more than **one** Acid Yellow highlight visible in the viewport at once (excluding the composer focus border and the active-streaming AI marker) — this is what keeps yellow feeling like an accent, not a theme

### Iconography

This system uses **inline SVG icons only** — no icon fonts, no sprite sheets, no runtime icon libraries (lucide-react, heroicons, react-icons, etc.). Every icon ships as a hand-pasted `<svg>` element in markup. This keeps icons themeable via CSS (`currentColor`), eliminates an extra dependency, and avoids the FOIT/jank of font-based icons on a dark canvas.

**Style — linear / outline only.**
- All icons are stroke-based, never filled. `fill="none"`, `stroke="currentColor"`, no two-tone or duotone fills (the few small dots inside IconPark glyphs that *are* solid use `fill="currentColor"` and read as part of the line — that's fine).
- No emoji, no flat-color glyphs, no Material Icons filled style, no gradient icons.
- Keep stroke joins and caps **rounded** (see polish rule below) — the system reads as "linear, soft-cornered, technical-but-warm," not as brutalist hairlines.

**Two size/weight tiers:**

| Tier | viewBox | Stroke width | Use cases |
|---|---|---|---|
| **Compact UI** | `0 0 24 24` | `2` (occasionally `2.5–2.6` on bare arrows) | Composer affordances (attach, mic, send arrow), file-chip dot, inline action buttons, breadcrumb chevrons, status icons inside chat |
| **Illustrative** | `0 0 48 48` | `3` | Bot avatars, hero/section illustrations, empty-state glyphs, large explainer icons |

Rendered size at the use site is set via `width`/`height` attributes or CSS — common sizes: 11–16px for compact, 24–48px for illustrative. Don't mix tiers in the same row (e.g. don't put a 24/2 and a 48/3 next to each other inside a button group).

**Required SVG attributes (compact tier):**
```html
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="…"/></svg>
```

**Required SVG attributes (illustrative tier, IconPark-native):**
```html
<svg viewBox="0 0 48 48" fill="none" stroke="currentColor" stroke-width="3"
     stroke-linecap="round" stroke-linejoin="miter"><path d="…"/></svg>
```

**Global polish rule (active in both tiers — mandatory):**
```css
svg[stroke] { stroke-linecap: round; stroke-linejoin: round; }
```
This rule overrides IconPark's default `stroke-linejoin: miter` so all corners read as soft. Keep this rule global; do not opt out per-icon.

**Source library — ByteDance IconPark.**
- Primary source for new illustrative icons: <https://github.com/bytedance/IconPark> (or <https://iconpark.oceanengine.com/official>)
- Pull the **outline** style at 48px viewBox; the system's stroke-width 3 + global rounded polish gives them the right feel
- For compact-tier UI icons, Feather-style 24×24 stroke-2 paths are equivalent and welcome — match what's already in `app.html`'s composer/chat affordances rather than introducing a third visual family

**Color & state:**
- Default icon color = inheriting `currentColor` from parent text (`#8A8A8A` muted, `#EDEDED` paper, `#D8F90A` for active/streaming)
- Hover on `.icon-btn`: color steps from `#8A8A8A` → `#EDEDED` (no fill, no background, no scale)
- Active / selected icon: color = `#D8F90A`. Apply this only on the single active item (matches the "one Acid Yellow on screen" discipline)
- Disabled icon: color = `#4A4A4A`

**Don't:**
- Don't introduce a third icon family (no Material, no Bootstrap Icons, no FontAwesome)
- Don't add background tiles, borders, or rounded squares behind icons (an "icon button" is `.icon-btn` — square hit-target, transparent ground)
- Don't fill icons. The one exception is small dots/punctuation inside an IconPark glyph that the original design intended as solid
- Don't animate icons except: spinner (`@keyframes spin` on a loading glyph) or color cross-fade on hover/active. No pulse, no wiggle, no morph

---

## 5. Layout Principles

### Spacing System
- **Base unit**: 4px
- **Scale**: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64
- **Message vertical rhythm**: 16px above kicker, 4px between kicker and body, 20px below body before the next hairline rule
- **Block padding** (recommendations, modals): 20px
- **Section spacing**: 32–48px between major modules

### Grid & Container
- **Chat column max width**: 760px, centered in viewport
- **Supplier recommendations**: inline in chat flow at full chat-column width, OR in a dedicated right panel as 2-column grid with 20px gutter
- **Page margins**: 24px on mobile, 48px on desktop, generous beyond 1280px
- No 12-column rigidity — this is product UX, not a magazine spread

### Whitespace Philosophy
Less breathing room than a typical SaaS app, more than a dense dashboard. The page should feel "read" — like scanning a terminal transcript — not "browsed" like a marketing site. If an area looks empty enough to fit another supplier recommendation, consider whether a hairline rule or mono kicker should live there instead of pure air.

### Border Radius Scale
Three radii only. This is non-negotiable.
- `0` — every container, every message row, every button, every input, every block
- `50%` — icon buttons, avatars
- `9999px` — only inside inline text spans that need to read as full pill ("LIVE", "BETA", status badges)

---

## 6. Depth & Elevation

| Level | Treatment | Use |
|---|---|---|
| 0 | No border, no shadow — canvas only | Default surface (message rows, body content) |
| 1 | 1px `#1F1F1F` hairline | Barely-there separator between same-speaker content |
| 2 | 1px `#2A2A2A` rule | Between modules, between recommendations |
| 3 | 2px `#EDEDED` border | Recommendation blocks, outlined buttons, inputs (resting state) |
| 4 | 2px `#D8F90A` border | Focused inputs, active tab indicators, live AI streaming marker |
| 5 | `#000000` ribbon strip | Session headers, section markers |

**Depth is rule weight, not shadow.** There is exactly one shadow token in this system: `box-shadow: none`. No elevation, no glow, no scrim. If something needs to "come forward," it gets a heavier rule or an Acid Yellow accent. Nothing floats.

### Decorative Depth
None. No gradients, no glow, no halos, no glassmorphism, no backdrop blur. The visual interest comes from typographic contrast + one saturated color on a restrained canvas.

---

## 7. Do's and Don'ts

### Do
- **Do** use 2px hard borders on every primary surface (recommendation blocks, outlined buttons, inputs). No 1px softness.
- **Do** put a JetBrains Mono ALL-CAPS kicker above every distinct message (USER / AI / SUPPLIER / SYSTEM).
- **Do** render all numbers, scores, prices, SKUs, timestamps in JetBrains Mono — never in Inter.
- **Do** keep Acid Yellow `#D8F90A` as a rare accent — at most one primary highlight per viewport.
- **Do** separate recommendations with hairline rules or whitespace, never with shadowed cards.
- **Do** use `#000000` only for ribbon strips and modal headers — the main canvas stays `#0A0A0A`.
- **Do** make the AI streaming state visually distinct: 2px Acid Yellow left border on the active message row.
- **Do** keep message rows left-aligned full-width — no bubbles, no right-align on user messages.

### Don't
- **Don't** add `box-shadow` to anything. Ever.
- **Don't** round corners on rectangular containers — `border-radius: 0` is law.
- **Don't** use chat bubbles (rounded message containers). Messages are editorial rows.
- **Don't** use Acid Yellow on light backgrounds or as large fill areas — contrast fails and it becomes shouty.
- **Don't** use serif (Editorial Display) inside flowing message text. Serif is for rare hero moments only.
- **Don't** use lowercase in mono labels — JetBrains Mono is always UPPERCASE for role kickers and data.
- **Don't** use gradients, blurs, glassmorphism, atmospheric effects.
- **Don't** rely on hover lift or scale effects. Hovers are color/border swaps, nothing more.
- **Don't** introduce a second accent color. If you need to signal another state, use the semantic palette (`#FF4D4D`, `#4ADE80`, `#FFB020`) — never invent a new brand color.

---

## 8. Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | <640px | Single column, composer docks to bottom, recommendation blocks stack full-width, nav collapses to hamburger |
| Tablet | 640–1023px | Single column chat, optional right-side supplier panel as slide-over |
| Desktop | 1024–1439px | Chat column 760px centered, optional persistent right panel for supplier details (320–400px) |
| Large Desktop | ≥1440px | Same layout, wider page margins, max chat column stays 760px |

### Touch Targets
- Primary button: 44×44px minimum (12px vertical padding + 14px text satisfies WCAG AAA)
- Icon buttons: 40×40px minimum
- Composer send button: 44×44px
- Mono kicker labels are not interactive — no tap target concern

### Collapsing Strategy
- **Composer**: fixed to bottom viewport edge on mobile, inline below chat on desktop
- **Supplier panel**: slide-over modal on mobile, inline or side-panel on desktop
- **Recommendation blocks**: stack vertically below 640px, optional 2-column grid above
- **Message density**: vertical rhythm tightens from 20px → 16px on mobile; kicker + timestamp move to separate lines on narrow viewports

### Image & Avatar Behavior
- Supplier logos (if shown): 32px square, `border-radius: 0`, grayscale filter by default, full color on hover
- AI avatar (if shown): 24px circle, `#D8F90A` when streaming, `#2A2A2A` at rest
- No decorative imagery anywhere else in the UI

### Brand Mark (wordmark image)
The product brand lockup is an uploaded wordmark image, not a typographic initial tile. (Legacy letter-tile `.mini-logo` / `.brand-logo` squares have been removed from the codebase — the image replaces them. Do not reintroduce them.)
- **Asset selection by canvas tone** (mandatory):
  - **Dark canvas** (Variant A / A-lite, `#0A0A0A` family): use `logo-white.png` — the white-ink wordmark
  - **Light canvas** (e.g. Variant B / future light surfaces): use the dark-ink wordmark variant (when introduced — do not stretch white-on-dark onto a light bg)
  - The asset must always read as a single high-contrast lockup against the surface beneath it. Never use a tinted, low-contrast, or off-tone variant for "subtle" branding — brand mark is a hard read, not a watermark
- Markup: `<img class="brand-mark-lg" src="logo-white.png" alt="Marketrack" />` (or `.brand-mark` for the compact size)
- Sizes:
  - Topbar (compact ribbon): `.brand-mark` — `height: 18px; width: auto; display: block;`
  - Hero / large surface: `.brand-mark-lg` — `height: 24px; width: auto; display: block;`
- No frame, no background tile, no border — the asset sits directly on the canvas. If contrast against a surface is insufficient, swap the asset variant — never re-introduce a tile or border
- Never substitute a letter in a colored box. If the asset is missing, show nothing rather than faking it

### Entrance Animation — Staggered Fade-Up
Data-reveal views (recommendation reveal, detail pages, dashboards) animate their contents in on view activation.
- Keyframe:
  ```css
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(14px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  ```
- Applied properties: `animation: fadeUp 0.55s cubic-bezier(0.2, 0.8, 0.3, 1) both;`
- **Scoping** — selector must be rooted at the active view (e.g. `#view-rec.active .rec-hero h1`) so the animation only fires when the view becomes visible and does not re-trigger on in-view mutations
- **Stagger cadence** — content-grouped, not uniform:
  - Eyebrow → H1 → Paragraph → Hero rings: ~80ms between siblings starting at 0.05s (`0.05 / 0.13 / 0.21 / 0.30`)
  - Primary diagnostic card: +~120ms gap after the hero group (`0.42s`)
  - Scorecard triptych: ~80ms between cards (`0.58 / 0.66 / 0.74`)
  - Supplier bottom + supplier-mini cascade: ~80ms between items (`0.85 / 0.93 / 1.01 / 1.09`)
  - Total runway ≈ 1.1s — never exceed 1.2s
- **No hover or scroll re-triggers** — this is an entrance, not a scroll-reveal. Once played, elements stay rendered; `both` fill mode keeps the final state locked.
- **Respect reduced motion** — wrap the animation block in `@media (prefers-reduced-motion: no-preference)` if adding new surfaces; existing A-lite rules will be updated in a follow-up pass.

---

## 9. Chat & Recommendation Patterns

*This section does not exist in the Wired original — it's specific to this product context.*

### Conversation Flow
- New messages append to the bottom; scroll auto-anchors to latest on send
- A 1px `#1F1F1F` hairline appears between messages from different speakers; same-speaker consecutive messages merge with only 12px vertical gap (no rule)
- Streaming AI output: the 2px Acid Yellow left-border appears for the duration of streaming and disappears on completion
- When AI is "thinking" before the first token, show a mono caps "AI · THINKING" line with a blinking `#D8F90A` cursor after the dot

### Supplier Recommendations in Flow
When the AI returns supplier recommendations, they render inline below the AI's message body, NOT as a separate message:
1. AI message body ends with a lead-in sentence ("Three suppliers match your criteria:")
2. 16px gap
3. Vertical stack of Recommendation Blocks (see §4)
4. Each block carries its own 2px `#EDEDED` border — they are the only framed elements in the entire flow

### Match Score Logic
Match scores in **inline supplier recommendations** (the rule-separated blocks in chat flow) always render as `NN% MATCH` in JetBrains Mono, `#D8F90A` Acid Yellow. Never as a progress bar, never as stars, never as a colored dot. The number and the word do all the work.

**A-lite carve-out — Recommendation Reveal scorecard.** The dedicated recommendation-reveal view (`#view-rec`) renders the three top-match suppliers as a scorecard triptych that pairs the score with a circular ring meter. This is the single sanctioned exception to "no progress bar / ring on match scores" — see §Match-Score Scorecard below. Outside `#view-rec`, the text-only rule still binds.

### Match-Score Scorecard (A-lite reveal pattern)

Used **only** on the recommendation-reveal view. The triptych presents the three top supplier-archetype matches as cards with a ring meter + name + score + unit, color-mapped to the §0 Scorecard Tri-Palette.

**Structure (top to bottom):**
1. `.tag-line` — flex row, `margin-bottom: 18px`
   - Left: `.lb` archetype kicker — JetBrains Mono 10.5px, UPPERCASE, `letter-spacing: 1px`, color `#8A8A8A` (e.g. `创新尝试型`)
   - Right: `.fit` adapter tag — JetBrains Mono 10px, UPPERCASE, `letter-spacing: 0.8px`, `padding: 3px 9px`, `border-radius: 0`. Fill / text / border colors come from the tri-palette per `data-pos`
2. `.score-body` — flex row, `gap: 18px`, `align-items: center`
   - **`.mini-ring`** — 76×76px frame containing an SVG `viewBox="0 0 56 56"` rotated `-90deg`:
     - `.trk` track circle: `cx=28 cy=28 r=22`, `stroke: #1F1F1F`, `stroke-width: 6`, no fill
     - `.val` value circle: same geometry, `stroke-width: 6`, `stroke-linecap: round`, `stroke-dasharray: 138.23` (= 2π·22), `stroke-dashoffset = 138.23 × (1 − score/100)`. Stroke color and `drop-shadow(0 0 6px rgba(c, 0.55))` glow come from the tri-palette per `data-pos`
   - **`.right`** column:
     - `.nm` archetype short name — Inter 15px / 600 / `#FFFFFF`, `margin-bottom: 4px` (e.g. `高创意·高势能`)
     - `.sc` score — JetBrains Mono 44px / 600 / `letter-spacing: -0.5px` / `line-height: 1`, color from tri-palette
     - `.unit` — JetBrains Mono 10.5px UPPERCASE, `letter-spacing: 1px`, `#8A8A8A`, `margin-top: 6px` (e.g. `匹配度 / 100`)

**Card chrome:** `padding: 22px`, `border-radius: 4px`, single 1px tinted border, vertical tint background — all from the §0 tri-palette spec. Three cards in a `grid-template-columns: repeat(3, 1fr)` with `gap: 16px`.

**Entrance animation — count-up + ring-draw.** Triggered on view activation (`#view-rec.active`) and re-triggered each time the user navigates back to the rec view. Stages:

- **Ring draw** — for each `.mini-ring circle.val`, the JS:
  1. Reads its target `stroke-dashoffset` from the markup, caches it on `dataset.targetOffset`
  2. Sets `transition: none`, then sets `stroke-dashoffset` to the full circumference (`138.23`), forcing a reflow so the reset commits
  3. After `300 + index × 70ms`, sets `transition: stroke-dashoffset 0.9s cubic-bezier(0.4, 0, 0.2, 1)` and writes the cached target offset
  - Result: rings draw clockwise from 0 to their score arc, ~70ms staggered between cards, ~900ms each
- **Count-up** — for each `.score-body .sc`:
  1. Caches the target integer on `dataset.target`, sets `textContent = '0'`
  2. After 620ms, runs an rAF loop for 1100ms with `eased = 1 − (1 − p)³` (ease-out cubic), writing `Math.round(target × eased)` each frame
  3. Snaps to the exact target on completion
  - Result: numbers tick up from 0 → score over ~1.1s, starting in sync with the ring draw

The two animations begin within ~300ms of each other and finish within ~1.4s of view activation — the scorecard reads as "settling into focus" rather than "loading." Total runway stays under the §8 1.2s entrance ceiling for the scorecard group itself; the surrounding fade-up cascade can extend past it for downstream items.

**Reduced motion:** if `prefers-reduced-motion: reduce`, skip both transitions — render rings at their target offset immediately and write the final score without count-up.

**Reference implementation:** [`design-demo.html`](design-demo.html) §4 and [`app.html`](app.html) `#view-rec .scorecard-grid` + `animateRecView()`.

### Empty State
When the chat is fresh (no messages yet):
- Editorial Display (Playfair) headline: "WHAT CAN I HELP YOU SOURCE?" at 40px, `#EDEDED`, centered
- Below: 2–3 suggested prompt chips in outlined-button style (2px `#2A2A2A` border, `#EDEDED` text, `0` radius)
- Composer sits below in its normal position
- No illustration, no icon — the editorial headline is the whole empty state

### Status Indicators
- "SUPPLIER ONLINE": Mono caps 11px, with a `#4ADE80` 6×6px square (not circle) before the label
- "VERIFYING": Mono caps 11px, `#FFB020` 6×6px square
- "DISCONNECTED": Mono caps 11px, `#FF4D4D` 6×6px square
- Squares, not dots — they match the overall square-corner discipline

---

## 10. Agent Prompt Guide

### Quick Color Reference
- **Canvas**: "Canvas Black `#0A0A0A`"
- **Ribbon / Deep Black**: "Surface Ink `#000000`"
- **Text**: "Paper `#EDEDED`"
- **Strong Text**: "Paper Strong `#FFFFFF`"
- **Muted Text / Metadata**: "Ink Muted `#8A8A8A`"
- **Hairline**: "`#1F1F1F`"
- **Hard Rule**: "`#2A2A2A`"
- **The One Accent**: "Acid Yellow `#D8F90A`"

### Example Component Prompts

1. *"Create a chat message row with an UPPERCASE JetBrains Mono kicker 'AI' in `#8A8A8A` (or `#D8F90A` if streaming), body text in Inter 15px `#EDEDED`, and a timestamp 'NOW' in mono uppercase `#4A4A4A` aligned right. No bubble, no background, full-width left-aligned. Hairline rule `#1F1F1F` separating this from the next message from a different speaker."*

2. *"Design a supplier recommendation block: 2px solid `#EDEDED` border, `0` radius, `#0A0A0A` background, 20px padding. Header row has 'SUPPLIER · TEXTILES' kicker on the left in mono uppercase `#8A8A8A`, and '94% MATCH' on the right in JetBrains Mono `#D8F90A`. Below a 1px `#2A2A2A` rule, show supplier name in Inter 17px/600 white, then a 2-column data grid with UPPERCASE mono labels and values."*

3. *"Build the composer: `#141414` background, 2px `#2A2A2A` border (swaps to `#D8F90A` on focus), `0` radius, Inter 15px input, placeholder `#4A4A4A`. A send icon button sits flush right inside the composer — icon is `#4A4A4A` when empty, `#D8F90A` when there's content."*

4. *"Create an empty state: Playfair Display 40px headline 'WHAT CAN I HELP YOU SOURCE?' centered in `#EDEDED`. Below it, 3 outlined button chips with 2px `#2A2A2A` border, `0` radius, Inter 14px text `#EDEDED`, each containing a suggested prompt."*

5. *"Design a session ribbon: full-bleed `#000000` strip, 36px tall, containing 'SESSION · SUPPLIER SOURCING · 14:32' in JetBrains Mono 12px / 600 / 1.2px tracking, `#EDEDED`, uppercase."*

### Iteration Guide

When refining existing screens generated with this system:

1. **Audit bubbles first.** If any message has a rounded background container, flatten it. Messages are rows separated by rules, not containers.

2. **Audit kickers.** Every message and every recommendation must carry a JetBrains Mono UPPERCASE kicker. If any message reads as generic text without a role label, add one (USER / AI / SUPPLIER / SYSTEM).

3. **Audit corners.** If you see any `border-radius` other than `0`, `50%` (icons/avatars), or `9999px` (text pills), flatten it.

4. **Audit shadows.** Strip every `box-shadow`. If a recommendation needs to feel framed, use 2px `#EDEDED` border instead.

5. **Audit Acid Yellow.** Count `#D8F90A` instances visible on screen. If more than one primary highlight is showing, demote secondary ones to `#EDEDED`. Acid Yellow is a scalpel, not a marker. **Sanctioned exception**: the recommendation-reveal scorecard triptych may show Acid Yellow alongside Warm Orange `#FB923C` and Lime Green `#A3E635` — but only on the three scorecard surfaces and only mapped to match-quality position (see §0 Scorecard tri-palette). Outside that triptych, the single-accent rule still binds.

6. **Audit typeface roles.** Inter only for body/UI, JetBrains Mono only for UPPERCASE labels and numeric data, Playfair only for rare display headlines. Never trade roles.

7. **Audit numeric rendering.** Any price, score, count, SKU, ID, or timestamp must render in JetBrains Mono. If a number is rendering in Inter, switch it.

8. **Audit gradients.** Permitted gradients in Variant A / A-lite are: (a) the progress/loading shimmer `transparent → #D8F90A → transparent` (§Gradient System), (b) the Silver Palette set on the five selectors listed in §0 (`.msg.user .bubble`, `.rec-hero h1`, `.det-hero .logo`, `.cap-item .bar > span`, `.mini-bar > span`), and (c) the scorecard tri-palette tint backgrounds + their `.fit` tag fills (§0 Scorecard tri-palette). Any gradient outside this whitelist — on buttons, generic cards, headers, backgrounds, or new selectors — is a violation and must be removed.

---

## Changelog

- `2026-05-08` — **🏁 v1 frozen.** Tagged `DESIGN.md-Marketrack-v1` after a full audit + sync session: §0 A-lite (Silver Palette + Scorecard Tri-Palette), §4 Iconography, §8 Brand Mark + Staggered Fade-Up, §9 Match-Score Scorecard, §10 audit whitelists. App code (`app.html`) and reference demo (`design-demo.html`) verified against the spec. From now on, material changes ship as v1.x patches (changelog only) or v2 (header bump + restructure).
- `2026-05-08` — **Iconography section added.** §4 gains a new *Iconography* subsection codifying inline-SVG-only delivery, two stroke tiers (compact 24×24 stroke-2 and illustrative 48×48 stroke-3), required attributes per tier, the global `svg[stroke] { stroke-linecap: round; stroke-linejoin: round; }` polish rule, color inheritance via `currentColor`, and the recommended source library (ByteDance IconPark, outline style). Linear / stroke-only — no fills, no icon fonts, no runtime icon libraries.
- `2026-05-08` — **Match-Score Scorecard component fully specified.** §9 gains a new subsection (*Match-Score Scorecard — A-lite reveal pattern*) defining the triptych used in the recommendation reveal: structure (`.tag-line` → `.score-body` with 76px `.mini-ring` + name/score/unit column), SVG ring geometry (`viewBox 0 0 56 56`, `r=22`, `stroke-width 6`, `dasharray 138.23`, `dashoffset = 138.23 × (1 − score/100)`), tri-palette stroke + drop-shadow glow, and the entrance animation (ring-draw 900ms cubic-bezier(0.4,0,0.2,1) with 70ms per-card stagger; count-up 1100ms ease-out cubic starting at 620ms; reduced-motion fallback). §9 *Match Score Logic* updated with an A-lite carve-out clarifying that text-only `NN% MATCH` still binds for inline recommendations, while the rec-reveal view uses the scorecard pattern. §0 entrance-animation bullet trimmed to point at the §8 / §9 specs rather than restating numbers.
- `2026-05-08` — **Silver Palette + Scorecard Tri-Palette codified; brand-mark asset is canvas-tone-aware.** §0 A-lite gains two new sanctioned exceptions to the single-accent and zero-gradient rules: (1) Silver Palette — five explicit selectors (`.msg.user .bubble`, `.rec-hero h1`, `.det-hero .logo`, `.cap-item .bar > span`, `.mini-bar > span`) may use specified silver/teal gradients; the USER bubble switches from solid Acid Yellow to silver-with-yellow-thread. (2) Scorecard Tri-Palette — the recommendation-reveal scorecard triptych maps Warm Orange `#FB923C` / Acid Yellow `#D8F90A` / Lime Green `#A3E635` to match-quality position (move/best/stand) across score number, ring stroke, fit tag, card tint, and card border. §10 audit items 5 and 8 updated to reflect both whitelists. §8 Brand Mark section updated to require canvas-tone-matched asset variants — `logo-white.png` on dark canvas (Variant A / A-lite); a dark-ink variant must be introduced before any light-canvas surface ships. Old asset filename `logo宽.png` retired in favor of `logo-white.png`.
- `2026-05-08` — **Brand-mark + entrance-animation rules codified.** §8 Responsive Behavior gains two new subsections: Brand Mark (wordmark image asset, 18px topbar / 24px hero, no tile fallback — replaces the deprecated `.mini-logo` letter square) and Entrance Animation — Staggered Fade-Up (550ms `cubic-bezier(0.2, 0.8, 0.3, 1)` fadeUp keyframe, scoped to active view, content-grouped stagger schedule, total runway ≤1.2s). CLAUDE.md cross-variant general rules updated in parallel — the *pattern* is cross-variant, the *exact timing/sizes* are Variant A's.
- `2026-05-08` — **Gradient rule carve-out.** Narrow exception added to §Gradient System: progress/loading shimmer (`transparent → #D8F90A → transparent`) is the single sanctioned gradient in Variant A. §10 audit item 8 updated to match. All other surfaces remain strictly flat.
- `2026-04-23` — **A-lite branch established.** Bubbles restored (AI left + avatar, USER right + Acid Yellow), 2px hard white borders retired in favor of module surface (`#141414` on `#0A0A0A`) + 1px `#1F1F1F`/`#2A2A2A` hairlines on key framed blocks, radii opened to 4px cards / 8px bubbles / 0 CTAs, rec-view-only entrance animations added (fade-up stagger + count-up + ring draw), rec-hero concentric rings + scorecard mini-rings tiered to 3-tone palette (muted/paper/acid). All A-lite overrides live in the new §0 at the top of this doc; pure Variant A retained below as baseline reference.
- `2026-04-23` — **Initial version.** Adapted from Wired DESIGN.md for dark canvas + Acid Yellow `#D8F90A` accent + chat/supplier-recommendation product context. Key deviations from the Wired original:
  - Canvas inverted to dark (`#0A0A0A` + supporting dark surfaces)
  - BreveText serif body dropped — chat messages use Inter for legibility
  - Accent color swapped from Link Blue `#057dbc` → Acid Yellow `#D8F90A`
  - Added §9 (Chat & Recommendation Patterns) — not in Wired original
  - Display type scaled down from 64px hero to 40px empty-state headline
  - Added minimal semantic palette (red/green/amber) — a product necessity Wired omits
  - Font stack reduced from 7 faces to 3 (Playfair / Inter / JetBrains Mono) for vibe-coding simplicity

*Future updates should be appended here with date and summary — use the `/sync-design` command to auto-capture changes.*
