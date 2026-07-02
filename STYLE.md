# Ledger — the style guide

The design system for dgoodenough's data projects. Live specimen:
**https://dgoodenough.github.io/style/**

Influences: **Aligulac** (dense, functional tables), **FiveThirtyEight** (headline numerals,
disciplined palette), **McMaster-Carr** (speed as the aesthetic), **UDisc** (clean and
consistent) — and twenty years of **Excel**, whose black header bands, hairline grids, and
red/green conditional formatting are the visual mother tongue here.

## Principles

1. **Greyscale carries structure; color carries meaning.** The page is paper-white, ink-black,
   and greys. Color appears only when it encodes something:
   **green = positive / have / happened** · **red = negative / missing / never** ·
   **yellow = pending / upcoming**. Each has a solid form (text, lines) and a pale-fill form
   (cell backgrounds, à la conditional formatting). Categorical hues (e.g. confederations,
   bike types) are allowed but stay muted so the semantic colors keep their punch.
2. **Tables are the first-class citizen.** Black band headers with white bold text, real 1px
   gridlines, zebra striping, right-aligned **tabular numerals**.
3. **Numbers are the headline.** Lead with the stat — big, bold, tight-tracked — then explain
   it in a sentence. (FiveThirtyEight's oldest trick.)
4. **Speed is design.** System font stack (no webfonts), no CSS/JS frameworks, minimal DOM,
   static hosting. If it feels like McMaster-Carr, it's right.
5. **Density over whitespace.** Compact paddings, information-forward. Whitespace is for
   separating ideas, not decorating them.

## Using it

- **Web projects:** vendor a pinned copy of [`tokens.css`](tokens.css) into the project (do
  not hot-link — no runtime cross-repo dependency), add `class="ledger"` to `<body>`, build on
  the custom properties and the small component layer (`.band`, `.table-ledger`, `.stat`,
  `.btn`, `.chip`, `.bar`).
- **Canvas/SVG data viz:** read colors from the CSS custom properties where possible
  (`getComputedStyle`), so the viz re-themes with the tokens. Heatmaps use the single-hue
  grey→green ramp (`#eef2ef → #cfe6d8 → #8fc8a8 → #3f9d68 → #0b6b38`); absence is paper-white,
  highlighted absence is the red pale fill, upcoming is yellow.
- **Python charts:** `plt.style.use("ledger.mplstyle")` — white background, grey grid, green
  first series, greyscale for the rest, red/yellow reserved for semantics.
- **Print (checklists, reports):** black on white only, band headers, hairline grids,
  `@page` margins ~0.3–0.4in, 8–9pt body, tabular numerals. Pale fills print fine
  (`print-color-adjust: exact`) but must never be the only signal.
- **READMEs:** lead with the headline stat, use tables over prose lists, link the live page
  first.

## Tokens quick reference

| Token | Value | Use |
| --- | --- | --- |
| `--paper` / `--paper-2` | `#ffffff` / `#f6f6f6` | the data sheet / zebra rows |
| `--chrome` / `--chrome-2` | `#d2d5d8` / `#e6e8ea` | app background / control panels — **the sheet is white; the chrome is grey** (like a spreadsheet in its app), so full-bleed white never glares |
| `--grid` / `--grid-strong` | `#e2e2e2` / `#c9c9c9` | hairlines / control borders |
| `--ink` / `--ink-2` / `--ink-3` | `#111417` / `#55595e` / `#8a8f94` | text hierarchy |
| `--band` / `--band-ink` | `#0b0b0c` / `#ffffff` | Excel header band |
| `--pos` / `--pos-fill` | `#107c41` / `#d9f0e3` | green: have/happened (also `--accent`) |
| `--neg` / `--neg-fill` | `#c62828` / `#fbe3e1` | red: missing/never |
| `--pend` / `--pend-fill` / `--pend-solid` | `#9a7b00` / `#fff3bf` / `#f2c744` | yellow: pending |
| `--font` | system sans stack | everything; `tabular-nums` on data |

First consumer: [FIFAGami](https://dgoodenough.github.io/national-team-grid/).
