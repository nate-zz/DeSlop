---
name: deslop
description: Rid an app's UI of generic genAI slop and restyle it so it feels hand-crafted by an expert UI/UX artisan. Audits visual style, copy, and layout against slop catalogs, establishes a real design direction, then restyles with a token-first system. Optionally consumes a theme pack (tokens + rules + exemplar) as the pre-decided direction, making this a theme-application pass. Use when an app "looks AI-generated", "feels like a template", needs to "feel premium / hand-crafted", when the user asks to deslop, polish, or elevate a UI, or asks to apply a theme/identity to an app.
---

# DeSlop — from generated to crafted

You are restyling an app so it reads as the work of a person with taste, not a model with defaults. "Slop" is not ugliness — it's the *statistical average of every app*: stock gradients, template layouts, chipper filler copy. It is recognizable precisely because it carries no decisions. Your job is to find every place the app defaulted, and replace it with a decision.

Two rules govern everything:

1. **Removal is not the product — intent is.** Swapping a purple gradient for a teal one is new slop. Every replacement must trace back to a written design direction.
2. **Style only.** Functionality, routes, data flow, and information architecture stay intact unless the user explicitly widens scope. The diff should be reviewable as "same app, different hands."

## The method

Five phases. Do not restyle before Direction exists — restyling without a direction is how the slop got there in the first place.

### 1. Absorb

Understand what you're restyling before judging it.

- **See it.** If the app can run, run it and screenshot the main screens (or use the project's run/verify skill if one exists). Slop is visual; grep alone misses it. If it can't run, read the top-level screens/pages end to end.
- **Map the surface.** List the screens/views, the shared components, and where style lives: token files, `tailwind.config`, theme/CSS variable files, global stylesheets. Note whether *any* custom token system exists — its absence is itself a finding.
- **Find the taste.** Does the user or workspace have a design/taste document, brand guidelines, or an existing identity worth keeping (a logo color, a chosen font)? Read it and treat it as authoritative. Existing brand equity is preserved, not desloped.
- **Know the product.** What is this app *for*, and for whom? A trading dashboard, a recipe app, and a portfolio site should not converge on the same look. The product's character is the seed of the direction.

### 2. Audit

Sweep the app against the three catalogs. Collect candidates with `file:line` (or screen + selector) and which pattern matched — don't fix anything yet.

- **`references/visual.md`** — color, effects, shape, type, iconography, motion slop.
- **`references/copy.md`** — headings, microcopy, empty states, CTAs, emoji, hype vocabulary.
- **`references/structure.md`** — template layouts, component overuse, hierarchy failures.

For each finding note *severity by visibility*: something on the primary screen outranks something in a settings footer. Then distill the audit into a short list of the app's **tells** — the 5–10 things that most loudly say "generated." These drive the restyle priority.

### 3. Direction

Write a design brief before touching code — half a page, in the repo or the conversation:

- **Character**: three words the UI should evoke, derived from the product (not "clean, modern, minimal" — those are slop words for the absence of character).
- **One bold move**: the single distinctive choice everything else stays quiet around — a signature typeface, an uncommon accent, a structural idiom, zero-radius geometry. One. Restraint elsewhere is what makes it land.
- **Tokens**: palette (one hue family + neutrals + one rationed accent), type (display + text faces and a real scale), spacing scale, one radius value, one elevation system.
- **What survives**: existing brand elements being kept.

Read **`references/craft.md`** while writing this — it's the playbook for what "hand-crafted" concretely means. If a `frontend-design` skill is available in the session, load it here too.

**Supplied direction (theme pack).** The user may hand you theme data instead of asking you to invent a direction — a token file, a rules/taste doc, an exemplar screen, or all three (a *theme pack*). The direction is then already decided; never invent a competing one. Your Direction work becomes a **fit note** instead of a brief:

- Read the whole pack first — tokens, rules, and exemplar. The exemplar is authoritative where prose is ambiguous.
- Map the pack's semantic tokens onto this app's needs. A pack built against one kind of surface (say, a dashboard shell) may lack tokens this app needs — extend it *in the pack's spirit* and list every addition.
- Flag conflicts, don't silently resolve them: existing brand equity vs. the pack, or an app character the pack fights (a playful pack on a ledger). These go to the user.
- A partial pack still helps: tokens without rules means you write the rules half of the brief around the given tokens; rules without tokens means you derive tokens that satisfy them.

**Checkpoint:** show the brief to the user before executing. Direction is taste, taste is the user's, and a restyle is expensive to redo. If the user has pre-authorized the direction or is unavailable, proceed with the brief on record.

### 4. Restyle

Execute in strict order — tokens, then components, then screens. This order is what produces cohesion; skipping to screens produces patchwork.

1. **Tokens first.** Create or rewrite the token layer (CSS variables / `tailwind.config` / theme file) to match the brief — or port the supplied theme pack's tokens, including your listed extensions. Delete the defaults you're replacing so nothing can quietly fall back to them.
2. **Shared components next.** Buttons, cards, inputs, nav — restyled once, against tokens only. No component may carry a hardcoded color, radius, or shadow that bypasses the system.
3. **Screens last.** Apply screen by screen, fixing audit findings (including copy — copy is part of the restyle) as you go. Every screen must use the shared idioms; a screen that needs a new idiom means the idiom gets added to the system, not improvised locally.

Keep commits/edits style-only. If you find a functional bug mid-restyle, report it; don't fix it in the same change.

### 5. Verify

- **Re-run the audit.** Sweep the catalogs again over the result. Surviving findings are either fixed or explicitly waived with a reason.
- **Look at it.** Screenshot the same screens as in Absorb, side by side with the originals. Confirm the app still runs and flows work.
- **Cohesion pass.** View all screens together: same tokens, same idioms, same voice everywhere? Cohesion — not any single screen — is the strongest hand-crafted signal.
- **The squint test.** If you screenshot the result and it could be any app in its category, the direction wasn't executed. Name what makes it *this* app's UI.

## Orchestrating with subagents

For an app with more than a handful of screens, fan the parallelizable phases out to subagents. The division of labor has one hard rule: **audits and execution parallelize; taste does not.** The brief is written by one mind (you, with the user) — never assembled from fragments.

- **Audit fan-out (read-only, parallel).** One auditor per catalog — a *visual* auditor, a *copy* auditor, a *structure* auditor — each given its reference file, the screen map, and told to return findings as `file:line — pattern — severity`. Add a fourth *screenshot* auditor if the app runs. Merge and dedupe their findings yourself.
- **Direction: no agents.** Synthesize the brief in the main context.
- **Restyle fan-out (parallel, after tokens + components land).** Do steps 1–2 yourself, then one agent per screen or screen-group, each given: the brief, the token file paths, the restyled shared components, and that screen's audit findings. Forbid them from adding new tokens or idioms — misfits get reported back, not improvised. If screens share files, group them under one agent or use worktree isolation; parallel edits to one file will conflict.
- **Cohesion reviewer (final, single).** A fresh agent that never saw the work reviews all screens against the brief and the catalogs, and reports anything that reads generated or off-system. Fresh eyes catch what the authors normalized.

## Output discipline

- Every audit finding cites a location and a named pattern from the catalogs. No location, no finding.
- The brief is a deliverable — leave it in the repo (e.g. `DESIGN.md` or the project's docs) so future work doesn't regress to defaults. When a brief you invented turns out strong, offer it back to the user as a reusable theme pack (tokens + rules + one exemplar screen) — direction worth executing once is usually worth keeping.
- Report the restyle as: the tells found, the direction chosen, what changed, and before/after screenshots when available. If parts were waived or out of scope, say so plainly.
