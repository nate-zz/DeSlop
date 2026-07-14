# Visual slop catalog

The style-level tells. For each hit, record `file:line` (or screen + selector), the pattern name, and how visible it is. Grep techniques assume Tailwind/CSS-in-JS/vanilla CSS — adapt to the stack found in Absorb.

## Color

- **Purple-gradient "AI product" styling.** `from-purple-*`, `from-indigo-* to-pink-*`, `from-violet-*`; hex pairs like `#8B5CF6→#EC4899`, `#667eea→#764ba2`. The single loudest tell.
- **Stock framework palette as brand.** Primary is `blue-500`/`indigo-600`/`violet-500` untouched; grays are `gray-50/100/200` cards on white. Check `tailwind.config`/theme file: if no custom colors are defined, the whole palette is a default.
- **Multi-hue pastel blob backgrounds.** Two to four radial gradients in competing hues parked in the corners (often with `blur-3xl opacity-30` divs). If a backdrop needs color: one hue family, one light direction.
- **Gradient text.** `bg-clip-text text-transparent bg-gradient-to-r` on headings.
- **Unrationed accent.** The brand color on headings, icons, borders, backgrounds, and links simultaneously — accent that highlights everything highlights nothing.
- **Slop dark mode.** Pure `#000` or `slate-900` body + `slate-800` cards + `gray-400` text; low-contrast gray-on-gray. Dark themes need designed surface steps and sufficient text contrast, not inverted grays.

## Effects

- **Glassmorphism everywhere.** `backdrop-blur` + `bg-white/10` + `border-white/20` as the default card treatment rather than a deliberate, sparing choice.
- **Glow abuse.** Colored `box-shadow`/`shadow-{color}-500/50` halos on buttons and cards; `drop-shadow` on text.
- **Elevation soup.** `shadow-sm/md/lg/xl` mixed arbitrarily; border + shadow + ring on the same element. A crafted UI has one elevation system with 2–3 steps.
- **Decorative noise.** Grain overlays, grid/dot background patterns, floating shapes — decoration that encodes no information.
- **The "LIVE" status badge.** A pulsing green dot (`animate-pulse` + `bg-green-500 rounded-full`) beside "LIVE", "ONLINE", "Operational", "System Active" — on apps with no live system behind it, or repeated as chrome on every card/header. It's cockpit cosplay: status theater instead of status. A real status indicator is fine *if* it reflects an actual monitored state, appears once where the state matters, and has designed non-green states. If it can never be anything but green, delete it.

## Shape

- **Uniform `rounded-xl`/`rounded-2xl` on everything** including tiny elements; pill (`rounded-full`) buttons as the unconsidered default.
- **Inconsistent radii.** Three or more radius values across sibling components with no logic.
- **Icon-in-tinted-box.** The feature-card idiom: colored rounded square with a white icon centered in it. Instant template.

## Typography

- **No typeface decision.** Default stack, or Inter/system-ui everywhere with nothing chosen for display. (Inter is fine as a *text* face inside a system; Inter-as-the-entire-identity is a default.)
- **No scale.** Heading sizes that don't form a ratio (`text-4xl`, `text-2xl`, `text-lg` sprinkled ad hoc); arbitrary weight mixing.
- **Reflexive `tracking-tight` on every heading**; `font-bold` as the only emphasis tool.
- **Data set in a proportional font.** Tables, prices, and timers without `tabular-nums` or a mono face.

## Iconography & imagery

- **Emoji as UI icons.** 🚀 ✨ 🎉 💡 ⚡ in buttons, headings, empty states, feature cards.
- **Mixed icon sets** (heroicons + lucide + fontawesome in one app), or oversized decorative icons carrying no meaning.
- **Undesigned avatar/image fallbacks.** Random-color initial circles, stock illustration packs (open-peeps/unDraw style) fighting the app's palette.

## Motion

- **Entrance animation on everything.** `fade-in-up` / stagger-on-scroll for every section; `animate-pulse` placeholders that outnumber content.
- **`hover:scale-105` on cards** and `transition-all` as the default. Motion should mark state change, not existence.
- **Spinner theater.** Full-screen spinners for sub-100ms operations; skeleton screens shaped nothing like the content they precede.

## Detection sweep

```
grep -rn "from-purple\|from-indigo\|from-violet\|bg-clip-text\|backdrop-blur\|hover:scale\|rounded-2xl\|animate-pulse\|tracking-tight\|LIVE\|Operational" src/
```
Then check the theme/config layer for absence of custom tokens, and screenshot — several of these (blob backgrounds, elevation soup, cohesion) are only visible rendered.
