# Project — Chat Interface with Supplier Recommendations

This file is the project's operating manual for Claude Code. Read it first on every new session, before making any UI or code changes.

---

## Project Context

This is a chat interface where users describe what they need to source, and the AI returns supplier recommendations inline in the conversation. Core surfaces:

- **Chat column** — message flow between user and AI, with role-labeled editorial rows (not bubbles)
- **Supplier recommendation blocks** — framed recommendation units rendered inline below AI messages
- **Composer** — persistent input at the bottom of the chat column
- **Session chrome** — minimal header/ribbon with session context

The product voice is **editorial, operational, precise** — closer to a Bloomberg terminal than a consumer chatbot. The exact visual language is currently under test (see Design Variant Testing below).

---

## Design System

**All UI work must follow `DESIGN.md` at the project root.** This is non-negotiable.

Before generating or modifying any component:
1. Read `DESIGN.md` from the project root
2. Identify which section(s) apply (§4 Component Stylings, §9 Chat & Recommendation Patterns, etc.)
3. Match the exact tokens specified — never invent colors, sizes, or spacing values
4. If the design system appears not to cover a case, stop and ask before inventing a solution

### Core principles (apply everywhere)

- **One accent color only** — `#D8F90A` Acid Yellow. If a second accent color appears in chrome, it's a bug. The sanctioned exceptions are documented in DESIGN.md §0 (Silver Palette + Scorecard Tri-Palette).
- **Mono for all numeric data** — prices, match scores, timestamps, SKUs, quantities. JetBrains Mono throughout.
- **No 16:9 wallpapers, no decorative illustration** — imagery is limited to supplier logos and functional UI avatars.
- **AI streaming state must be visually distinct** — yellow 2px left border on AI bubbles during streaming.
- **Brand mark uses the uploaded wordmark image, never a typographic initial tile.** The brand lockup renders as an `<img>` from `logo-white.png` on the dark canvas — not as a letter inside a colored square. Never tint, recolor, or substitute a letter tile.
- **Data-reveal views use a staggered fade-up entrance.** When a view's primary purpose is to present structured data (recommendation reveal, detail pages, dashboards), elements animate in on view-activation with a vertical fade-up (translateY 14px + opacity 0→1), scoped to the active view so it doesn't re-trigger on re-renders. Per-item delays form a content-meaningful cascade: ~80ms between sibling items, ~120ms between groups, total runway under ~1.2s. Full spec in DESIGN.md §8.

---

## DESIGN.md Maintenance Protocol

The design system is a living document. It must evolve alongside the product.

### When to update DESIGN.md

After any UI change that introduces or modifies a **systemic decision**, update DESIGN.md. Systemic decisions include:

- A new component pattern (something that will be reused)
- A new color token, or a shift in how an existing token is used
- A change to spacing, typography, or border rules
- A new interaction pattern (hover, focus, loading, empty state)

**Do NOT update DESIGN.md for:**
- One-off content changes (copy, specific labels, individual instance tweaks)
- Bug fixes that don't change the spec
- Experimental prototypes the user hasn't confirmed

### How to update DESIGN.md

1. Edit the relevant section of DESIGN.md — keep the existing structure and tone
2. Append a new line to the `## Changelog` section at the bottom, with today's date and a one-sentence summary
3. If a change conflicts with an existing rule, **stop and flag the conflict** — do not silently overwrite. Ask the user which rule wins.
4. Material changes ship as v1.x patches (changelog only) or v2 (header version bump + section restructure). The current frozen baseline is `DESIGN.md-Marketrack-v1`.

### Proactive sync

At the end of any session where UI was changed, proactively ask:
> "These changes suggest the following updates to DESIGN.md: [list]. Want me to sync?"

Do not auto-write to DESIGN.md without user confirmation.

---

## Working Style

### Plan before acting
For any task that will touch more than 2 files, produce a plan first:
- List the files you'll change
- Summarize the change per file in one sentence
- Flag any ambiguities or trade-offs you want the user to decide

Wait for user approval before executing. This applies especially to:
- Global style refactors (especially when switching variants — these tend to be broad)
- Component API changes
- Anything labeled "全局" / "整个系统" / "across the project" in the request

### Small changes, clear diffs
Prefer narrow, reviewable edits over sweeping rewrites. If a component needs a major overhaul, split it into:
1. Structural change (markup / props)
2. Style change (matching DESIGN.md)
3. Behavior change (interactions / state)

Ship one at a time unless the user explicitly asks for all at once.

### Honest reporting
- If something in DESIGN.md is ambiguous or conflicts with a request, say so before guessing
- If a chosen approach has a known weakness (accessibility, performance, browser support), flag it when proposing, not after shipping
- If you cannot verify a change works (e.g., no way to run it), say that explicitly — do not claim it works
- When switching variants, expect some existing components to become "wrong" under the new variant — surface these proactively rather than leaving them silently broken

---

## Component Conventions

- Reusable UI components live in `components/ui/`
- Page-level layouts live in `app/` (or `pages/` depending on framework)
- Styling uses the CSS variables and tokens defined in DESIGN.md — never hardcode hex values in component files
- Every new reusable component gets a short JSDoc / comment block at the top noting which DESIGN.md section governs its styling

---

## Slash Commands

### `/sync-design`
Review recent UI changes (uncommitted or last N commits). Extract any systemic design decisions. Propose updates to DESIGN.md with a changelog entry. Do not write without confirmation.

### `/audit-ui`
Scan the current codebase against DESIGN.md §10 Iteration Guide. Report violations in a compact list.

### `/check-a11y`
Quick accessibility pass: color contrast, focus visibility, touch target sizes, keyboard navigation on interactive elements. Report findings, propose fixes that comply with DESIGN.md.

---

## What NOT to do

- Do not introduce new design tokens without updating DESIGN.md in the same change
- Do not add dependencies (UI libraries, icon packs, animation libraries) without asking first
- Do not use `!important` to override DESIGN.md — if a rule needs escaping, the rule is wrong and needs updating instead
- Do not auto-install design libraries like shadcn/ui, Material UI, Chakra — this project's aesthetic is deliberately custom and those libraries fight DESIGN.md
- Do not introduce new icon families. The project uses inline SVG only; new icons come from ByteDance IconPark (outline) or Feather, per DESIGN.md §4 Iconography.
