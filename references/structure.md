# Structure slop catalog

Layout and component-choice tells. These survive any palette swap — a teal version of the same template is the same template. Judge against what *this* product actually needs on each screen.

## The template landing page

The canonical generated marketing page, in order: sticky nav → centered hero (h1 + subhead + primary/secondary button pair) → logo strip → three-column icon-card feature grid → alternating image/text feature rows → testimonial carousel → three-tier pricing with a highlighted "Most Popular" → FAQ accordion → gradient CTA band → fat link footer.

No single section is a crime; the *complete sequence* is. Flag it as one finding, then ask which sections have real content behind them — sections that exist only because the template had a slot (see fabricated proof in `copy.md`) get cut, not restyled.

## The template dashboard

- **The four-stat-tile row** at the top — regardless of whether those four numbers matter — often with meaningless green/red delta arrows against an arbitrary prior period.
- **Chart-card grid** below it, charts chosen by availability (line, donut, bars) rather than by question answered.
- **"Recent activity" table** as filler for remaining space.

Fix by asking: what does the user check this screen *for*? Lead with that answer at real hierarchy; delete tiles that no decision depends on.

## Component overuse

- **Cards for everything.** Every logical group gets a border+radius+shadow box; cards nested in cards; a page that is nothing but a grid of identical cards. Whitespace and typographic hierarchy can group most content without chrome.
- **Badge/pill overuse.** Status pills, category chips, "New" and "Beta" tags scattered until nothing reads as signal.
- **Modal overuse.** Multi-step or primary flows in dialogs that should be pages; confirm-dialogs for reversible actions.
- **Toast spam.** A toast for every success including ones the UI already shows; stacking toasts.
- **Sidebar-with-icons for four items**; hamburger menus hiding two links; tabs where there's one tab of content.
- **Accordion/FAQ reflex.** Content hidden behind disclosure for no space reason.

## Hierarchy failures

- **Everything centered.** Center-aligned headings, text blocks, and CTAs down the whole page. Reads brochure, not product.
- **Everything equal.** Every section the same visual weight, every card the same size — no focal point, so no screen has a *point*. Each screen should have one thing it's about, visibly.
- **`max-w-7xl mx-auto` as the only layout idea.** One centered column at one width for every kind of content, with content-free symmetric padding.
- **Sameness mistaken for cohesion.** Cohesion = shared tokens, idioms, and voice across *different* screens shaped by their jobs. Sameness = every screen is the same card grid. The first reads designed; the second reads generated. (Its inverse — every screen a different one-off layout — is the other failure; both are audit findings.)

## Density

- **Uniform airiness.** Generous padding everywhere, including data-dense working screens that want compactness. Density is a per-screen decision: marketing breathes, tools concentrate.
- **No rhythm.** Vertical gaps of 12/16/20/24/32px mixed with no scale; adjacent elements almost-aligned. Spacing must come off the token scale, and edges should land on shared lines.

## Detection

Structure slop is seen, not grepped. Render every screen (or read every page component top to bottom) and, for each, write one line: *what is this screen for, and does its layout serve that or a template?* Screens whose line ends "template" are the findings.
