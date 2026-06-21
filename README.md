# Best Day · Aurora Glass

The internal design language for Best Day Fitness ops dashboards.
Dark, precise, calm — with a single luminous "aurora" moment per screen.

**Typeface:** Manrope (single family) + JetBrains Mono for labels.
**Themes:** Aurora Dusk (default) and Aurora Cool, switchable via a toggle.

## Files
- `index.html` — the reference dashboard, with a working Cool/Dusk theme toggle.
- `tokens.css` — both color themes as drop-in CSS variables.
- `aurora-glass.md` — the paste-ready style brief (drop into Claude Code, Cowork, or any AI build tool).

## View it
Open `index.html` in any browser. No build step, no dependencies (fonts load from Google Fonts).

## Use as a design system in Claude Design
Point Claude Design's design-system setup at this repo. It reads `tokens.css` and
`aurora-glass.md` to extract colors, typography, and the signature rule, so every
new project inherits Aurora Glass automatically.

## The signature rule
Everything is flat glass **except the single most important panel/metric**, which
gets the frosted-glass + aurora glow. Exactly one glowing element per view — never
sprinkle the gradient.
