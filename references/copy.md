# Copy slop catalog

UI text is part of the interface; generated copy betrays a generated app even after a visual restyle. Sweep every user-visible string: headings, buttons, empty states, errors, toasts, onboarding, marketing pages, meta titles.

## Hype vocabulary

The words a model reaches for when it has nothing to say about the product:

- **Verbs:** Unleash, Supercharge, Elevate, Empower, Revolutionize, Transform, Streamline, Unlock.
- **Adverbs:** Seamlessly, Effortlessly, Blazingly.
- **Claims:** "in seconds", "like never before", "take X to the next level", "all in one place", "built for the modern Y", "your X, reimagined".
- **The ✨ AI badge.** "AI-powered" as a feature name, sparkle emoji on anything model-adjacent.

Fix: name what the feature *does* with the product's own vocabulary. "Search your receipts by ingredient" beats "Effortlessly unlock your data" in every register.

## Tone & format tells

- **Emoji in headings, buttons, and section titles.** "Get Started 🚀", "Features ✨". Emoji in UI chrome reads generated; at most it belongs in user content.
- **Exclamation marks in interface copy.** "Welcome back!" "Item created successfully!" Interfaces are calm.
- **Title Case On Every Heading And Button.** Pick sentence case (usual best default) or a deliberate all-caps/small-caps system idiom — one, everywhere.
- **Chipper failure.** "Oops! Something went wrong 😅" — an error that apologizes but doesn't say what happened or what to do next.
- **Em dashes.** The signature punctuation of generated prose — taglines and descriptions built as "clause — punchy reframe." Avoid them in UI copy and marketing text entirely: use a period and a shorter second sentence, a comma, or parentheses. (One in long-form docs is fine; one in a hero line is a tell.)
- **Alliterative triads.** "Fast. Flexible. Free." Three-adjective slogans and three-benefit rhythms are pure template.

## Structural tells

- **Fabricated social proof.** "Trusted by 10,000+ developers", five-star testimonial cards with stock names, logo strips of companies with no relationship to the app. On a personal or new project this is worse than slop — it's fiction.
- **"Why choose us?" / "What our users say" sections** existing because the template had them, not because there's content.
- **Interchangeable value props.** If the hero line works verbatim for a competitor — or for a completely different product — it says nothing. ("Everything you need to manage your workflow.")
- **Copy-pasted empty states.** "No items yet. Create your first item to get started!" repeated across sections with the noun swapped.

## Microcopy craft (the fixes)

- **Buttons say the action's object:** "Save recipe", not "Submit" / "Get Started 🚀".
- **Errors: what happened + what to do.** "Couldn't reach the server — your draft is saved locally. Retry?" beats any Oops.
- **Empty states are an onboarding surface.** Say what will appear here and the one action that makes it appear — in the product's voice, written per screen.
- **Confirmations state the consequence:** "Delete 3 workouts? This can't be undone." not "Are you sure?"
- **One voice.** Decide the register (dry, warm, terse, playful) in the Direction brief and apply it to every string. A consistent unusual voice reads crafted; an inconsistent neutral one reads assembled.

## Detection sweep

```
grep -rniE "unleash|supercharge|effortless|seamless|blazing|revolutioniz|empower|next level|in seconds|reimagined|oops|🚀|✨|—" src/ --include='*.{tsx,jsx,vue,svelte,html,ts,js}'
```
Also read the app's strings top to bottom once, aloud in your head. Slop copy is easier to hear than to grep.
