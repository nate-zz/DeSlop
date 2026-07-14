# The craft playbook

What "hand-crafted by an expert" concretely means. Read while writing the Direction brief and keep open during the Restyle. The through-line: **a crafted UI is a small number of strong decisions applied everywhere; slop is a large number of defaults applied inconsistently.**

## Direction

- **Character from the product.** Derive the three character words from what the app is and who uses it — a climbing logbook, a ledger, and a synth patch editor should diverge *at the brief stage*. Banned as character words: clean, modern, minimal, sleek, premium. Those describe execution quality, not character; a brief made of them regenerates slop.
- **One bold move.** The single distinctive commitment — a display face with real personality, zero-radius geometry, an editorial layout, a signature accent like international orange, a print or terminal metaphor. Exactly one, stated in the brief, visible on every screen. Two bold moves compete; zero is a template.
- **Steal like a designer.** Name 1–3 reference points (an app, a print era, a physical object) and take their *logic*, not their skin.
- **Honor existing equity.** A logo color, an established typeface, a mascot — these are constraints to design around, and often free raw material for the bold move.
- **A supplied theme pack short-circuits invention.** If the user provided tokens + rules + exemplar, this section's job is already done — your work is fit and extension (see SKILL.md), and the pack's rules doc *is* the core of the brief.

## Tokens

The token layer is where craft becomes enforceable. Everything downstream references it; nothing bypasses it.

- **Color:** one hue family for surfaces and structure, real neutrals (usually warmed or cooled toward the hue — pure gray next to a strong hue looks dead), and **one accent, rationed**: the accent marks the primary action and live state, nothing else. Semantic names (`surface`, `surface-raised`, `ink`, `ink-muted`, `accent`, `danger`), not color names. Dark themes get designed surface steps (3–4 lightness stops), not inverted grays.
- **Type:** a display face chosen for character and a text face chosen for reading, or one face used at two committed weights. A real scale (e.g. 1.2–1.333 ratio) with 4–6 sizes total; line-heights set per size. `tabular-nums` wherever digits align.
- **Space:** one scale (4- or 8-based), used for *all* padding, gaps, and margins. Rhythm is more visible than any color choice.
- **Shape & elevation:** one radius (maybe a second for pills/avatars); one shadow system of 2–3 steps, or borders instead of shadows — choose per the direction, not per component.

## Execution details that read as human

These are the tells reviewers can't name but always feel:

- **Optical over mathematical.** Play/arrow icons nudged toward visual center; letter-spacing widened on all-caps labels; headings' negative space balanced by eye, not just by the scale.
- **Designed states.** Focus rings that fit the direction (not the browser default and not removed); hover as a subtle shift (background step, not scale-up); pressed states; disabled that's legible. Empty, loading, and error states written and styled per screen — the craft shows most where the data isn't.
- **Alignment discipline.** Edges land on shared lines; baselines align across columns; icons sit on the text's optical baseline. "Almost aligned" is the strongest generated tell at close range.
- **Motion with a job.** Transitions mark state changes (open, reorder, confirm) at 120–250ms with intentional easing. Nothing animates just for existing; nothing on scroll unless it carries meaning.
- **Contrast that's confident.** Real hierarchy needs real jumps — a 15px/13px "hierarchy" is noise. Big where it matters, quiet elsewhere, honest text contrast (WCAG AA minimum) everywhere.

## Discipline

- **Restraint is the aesthetic.** After the bold move, prefer the quieter option at every fork. When a screen looks flat, the fix is hierarchy and rhythm, not another effect.
- **New need → new token, never a one-off.** A hardcoded hex or ad-hoc padding mid-restyle is the system starting to rot; extend the system instead.
- **Cohesion check.** All screens side by side must look like one product with one voice — same tokens, same idioms, density varying only by each screen's job.
- **The final question.** Point at three decisions in the result a template could not contain. If you can't, the app has been cleaned, not crafted — go back to the brief.
