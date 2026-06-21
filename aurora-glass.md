# AURORA GLASS — Design System

> Build all UI to this spec. Paste at the top of any AI build session, or save as
> `STYLE.md` / `CLAUDE.md` in a repo so it loads automatically.

## Aesthetic
Dark, precise, calm dashboard UI on frosted glass. Deep base + a subtle ambient
glow + one luminous "aurora" moment per screen. Restraint over decoration.

## Typeface
- **Everything:** `Manrope` (single family) — 700/800 for display & numbers, 500/600 body. `tabular-nums` on metrics.
- **Labels / metrics / timestamps:** `JetBrains Mono`, UPPERCASE, letter-spacing 0.1em.

## Themes (two, toggleable)
Default is **Aurora Dusk**; **Aurora Cool** is the alternate. Toggle by swapping a
`theme-dusk` / `theme-cool` class on `<body>`. See `tokens.css` for exact values.

- **Dusk:** indigo base `#0A0B14`, glass `rgba(40,39,60,.52)`, signature gradient violet→peach `#8B7FF7→#FF9E7A`, positive `#5FD3C0`.
- **Cool:** indigo base `#0A0C16`, glass `rgba(34,38,64,.52)`, signature gradient violet→teal `#8B7FF7→#4FD1C5`, positive `#4FD1C5`.

## Structure
- Spacing scale 4 / 8 / 12 / 16 / 24 / 32 · radius sm8 md12 lg16 · pills 999.
- Frosted panels: `backdrop-filter: blur(14px)` + faint white top-gradient.
- Depth = the ambient glow + ONE frosted hero element. No heavy drop shadows.

## The signature rule
Everything is flat glass EXCEPT the single most important panel/metric, which gets
the frosted-glass + aurora glow. Exactly one glowing element per view. Never
sprinkle the gradient.

## Avoid (reads as generic AI output)
Inter font · purple-on-everything · centered hero text · emoji in headers ·
rounded-pill buttons · heavy box-shadows · gradient on every card · default Tailwind blue.

## Quality floor
Responsive to mobile · visible keyboard focus (2px accent outline) ·
respect `prefers-reduced-motion`.
