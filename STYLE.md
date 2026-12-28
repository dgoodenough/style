# Ledger — the style guide

The design system for dgoodenough's data projects. Live specimen:
**https://dgoodenough.github.io/style/**

Influences: **Aligulac** (dense, functional tables), **FiveThirtyEight** (headline numerals,
disciplined palette), **McMaster-Carr** (speed as the aesthetic), **UDisc** (clean and
consistent) — and twenty years of **Excel**, whose black header bands, hairline grids, and
red/green conditional formatting are the visual mother tongue here.

## Principles

0. **Dark by default; newsprint for paper.** Screens get the dark theme — the data glows
   against grey chrome. Print-adjacent projects (checklists, reports) use the `.ledger-light`
   "newsprint" variant: warm greys, nothing brighter than off-white. Printing always forces
   newsprint.
1. **Greyscale carries structure; color carries meaning.** The page is dark chrome, light ink,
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
  green ramp (dark: `#263c30 → #4fd688`); absence is the sheet colour, highlighted absence is
  a red fill, upcoming is yellow.
- **Pageviews:** every live page carries the GoatCounter snippet from [`index.html`](index.html)
  just before `</head>` (counts only, no cookies). For generated pages, put it in the template.
- **Python charts:** `plt.style.use("ledger.mplstyle")` — white background, grey grid, green
  first series, greyscale for the rest, red/yellow reserved for semantics.
- **Print (checklists, reports):** black on white only, band headers, hairline grids,
  `@page` margins ~0.3–0.4in, 8–9pt body, tabular numerals. Pale fills print fine
  (`print-color-adjust: exact`) but must never be the only signal.
- **READMEs:** lead with the headline stat, use tables over prose lists, link the live page
  first.

## Tokens quick reference (dark defaults · newsprint variant in parentheses)

| Token | Dark (default) | Use |
| --- | --- | --- |
| `--paper` / `--paper-2` | `#24272b` / `#2a2e33` (`#edebe4` / `#e2dfd7`) | the data sheet / zebra rows |
| `--chrome` / `--chrome-2` | `#17191c` / `#1f2226` (`#c6c3bc` / `#d6d3cb`) | app background / control panels — the sheet sits a step above the chrome |
| `--grid` / `--grid-strong` | `#33373d` / `#454a52` | hairlines / control borders |
| `--ink` / `--ink-2` / `--ink-3` | `#e7eaf0` / `#9aa3b2` / `#6d7480` | text hierarchy |
| `--band` / `--band-ink` | `#000000` / `#ffffff` | Excel header band (black in both themes) |
| `--pos` / `--pos-fill` | `#4fd688` / `#1d3a2a` (`#0f7040` / `#d3e6da`) | green: have/happened (also `--accent`) |
| `--neg` / `--neg-fill` | `#ef6f64` / `#46211e` (`#b3362c` / `#f0d9d5`) | red: missing/never |
| `--pend` / `--pend-fill` / `--pend-solid` | `#d9ab26` / `#3d3416` | yellow: pending |
| `--*-fill-ink` | e.g. `#9fe8bf` on `--pos-fill` | text on a semantic fill |
| `--font` | system sans stack | everything; `tabular-nums` on data |

Heatmaps (dark): sheet `#24272b` for absence, ramp `#263c30 → #2b5a3d → #2e7d4f → #3aa967 →
#4fd688` for presence — the data literally glows.

First consumer: [FIFAGami](https://dgoodenough.github.io/fifagami/).
