# AGENTS.md

Scaffolded with [Spin](https://spincli.pages.dev). This file helps agentic
tools work in this project without being told the obvious twice.

## Stack

Vite + Lit 3. Version pins live in `package.json`. The scaffold was
generated in either the JavaScript or TypeScript variant — in the TS
variant the build runs `tsc -b` first, so type errors block builds.

## Commands

- `npm run dev` — Vite dev server with HMR
- `npm run build` — `tsc -b && vite build` (TS variant) or `vite build`
  (JS variant)
- `npm run preview` — serve the production build locally

If the project uses bun/pnpm/yarn (check for `bun.lock` / `pnpm-lock.yaml`),
use that package manager instead of npm.

## Layout

- `index.html` — host page; loads the stylesheet and renders `<my-element>`
- `src/my-element.ts` — the blueprint-sheet showcase: a bordered sheet with
  corner ticks, a dimension line (framework label), display headline,
  tagline, CTA buttons (GitHub + Registry, each with a 14px `.btn-icon`
  SVG), docs and community refs, and a 4-cell title block
  (Project/Stack/Scaffold/License). Gated on the `include_demo` scaffold
  option — blank scaffolds render a minimal project-name block (`.blank`)
  instead. Replace this file as the app grows.
- `src/site.ts` — the content the starter renders from (name, description,
  links, tool rows, toggles). Edit this before touching `my-element.ts`.
- `src/theme.ts` — theme preference resolution (see below); `initTheme()`
  runs at module top (there is no main file)
- `src/index.css` — global styles and the design tokens (see below); the
  theme switcher markup lives inline in `my-element.ts` (no separate
  component)
- `public/` — static assets served at `/` (favicon)

## Design tokens

`src/index.css` defines the palette as CSS custom properties (light in
`:root`, dark in `:root[data-theme='dark']`). Use them instead of hardcoded
colors:

- `--ui-bg`, `--ui-bg-muted`, `--ui-bg-elevated`, `--ui-bg-accented`,
  `--ui-bg-inverted` — surfaces
- `--ui-text`, `--ui-text-muted`, `--ui-text-dimmed`, `--ui-text-highlighted`,
  `--ui-text-inverted` — text
- `--ui-border`, `--ui-border-muted`, `--ui-border-accented` — borders
- `--ui-primary` — orange accent

Semantic role vars sit on top: `--page-bg`, `--sheet-bg`, `--sheet-border`,
`--sheet-shadow`, `--btn-secondary-border`. If you add colors, add both
light and dark sides. Fonts: Space Grotesk (display), Inter (body), JetBrains
Mono (labels/refs) via Google Fonts in `index.html`.

Themes: `src/theme.ts` resolves the preference (localStorage key `theme`;
`system` follows `prefers-color-scheme`) and sets `data-theme` on `<html>`.
The segmented Light/Dark/System switcher at the sheet's top right controls
it; `initTheme()` runs at the top of `src/my-element.ts`.

## Conventions

- One custom element per file, registered with
  `customElements.define('my-element', MyElement)`.
- Template literals for markup, tagged with `html`. Never hand-write
  `createElement` when `html` works.
- The element uses light DOM — `createRenderRoot()` returns `this`, so it
  renders into the host page and is styled by `src/index.css`, not shadow
  DOM or `static styles`.
- Attributes and properties: use `@property({ type: ... })` (TS) or
  `static get properties()` (JS) for anything reactive.