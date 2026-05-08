# Marketrack

## Design system — what to read in DESIGN.md

![](1.png)
![](2.png)
![](3.png)
![](4.jpg)

The spec is dense; here's what the sections cover and what to read first.

### Read first
- **§0 A-LITE Deviations** — Active overrides on top of the baseline. **A-lite always wins** when it conflicts with §1–§10. Includes the bubble pattern, soft-border module approach, expanded radius scale, sanctioned **Silver Palette** (5 explicit selectors), and the **Scorecard Tri-Palette** (orange / acid / lime).
- **§2 Color Palette & Roles** — The token list. Acid Yellow `#D8F90A` is the only accent; everything else is grayscale on near-black.
- **§3 Typography** — Three faces (Inter / JetBrains Mono / Playfair Display), three jobs. Mono caps kickers + mono numerics are signature.

### Read when building
- **§4 Component Stylings** — Buttons, composer, inputs, data highlights, **iconography** (inline SVG only, IconPark + Feather, two stroke tiers).
- **§5 Layout Principles** — Spacing scale (4px base), max widths, radius scale.
- **§8 Responsive Behavior** — Brand mark image rules, **staggered fade-up entrance animation** (full keyframe + cadence).
- **§9 Chat & Recommendation Patterns** — Match score logic, **Match-Score Scorecard component** with full ring + count-up + ring-draw spec.

### Read when reviewing / auditing
- **§7 Do's and Don'ts** — One-line rules for the most common mistakes.
- **§10 Agent Prompt Guide / Iteration Guide** — Audit checklist (8 items). Use as the structural pass before any PR review.

### Hot rules to not break
1. **One accent color** — `#D8F90A` only. The Silver Palette and Scorecard Tri-Palette are the only sanctioned exceptions; both are scoped to specific selectors.
2. **Zero shadows.** Depth comes from rule weight and brightness step, not from `box-shadow`.
3. **Gradients limited to a whitelist** — progress shimmer + Silver Palette (5 selectors) + scorecard tri-palette tints. Anything else is a violation.
4. **Mono for all numerics** — JetBrains Mono on every price, score, count, SKU, timestamp.
5. **Square corners on buttons** (`border-radius: 0`); 4px on cards/inputs; 8px on chat bubbles. No other radii except `50%` for circles and `9999px` for pills.
6. **Inline SVG icons only** — no icon fonts, no runtime icon libraries. Pull new icons from ByteDance IconPark (outline) at the spec'd stroke tier.

---

AI chat interface for sourcing supplier recommendations. Users describe what they need to source; the AI returns ranked supplier matches inline in the conversation.

## Stack

Pure static HTML / CSS / JS — no build step, no framework, no dependencies. Open the file in a browser, or serve the directory.

## Files

| File | Purpose |
|---|---|
| **`app.html`** | The product. Self-contained single-page application with chat → recommendation → detail flow. |
| **`design-demo.html`** | Visual reference for [`DESIGN.md`](./DESIGN.md). Showcases every sanctioned component, color, and animation in one screen. Open this when verifying a design decision against the spec. |
| **`DESIGN.md`** | The design system. **Single source of truth** for all visual decisions. Currently frozen at `DESIGN.md-Marketrack-v1`. |
| **`CLAUDE.md`** | Operating manual for AI coding assistants. Tells the assistant how to read the spec, when to update it, and what's out of bounds. Safe for humans to read too. |
| **`logo-white.png`** | The product wordmark — white-ink lockup for dark canvas. Required asset. |
| **`.claude/launch.json`** | Local dev-server config (Python static HTTP server on port 8000). |

## Run locally

```bash
python3 -m http.server 8000
```

Then open:

- <http://localhost:8000/app.html> — the product
- <http://localhost:8000/design-demo.html> — design reference

## Working with the spec

When you make a UI change that introduces a systemic decision (a new pattern, token, or interaction), **update DESIGN.md in the same change** and append a line to its Changelog section. Do not silently invent new tokens or override rules with `!important`. See `CLAUDE.md` → "DESIGN.md Maintenance Protocol" for the full workflow.

## License

Internal — not yet published.
