# AGENTS.md

This is a **Spin template** for Vite + Lit. This file is for agents working
on the template itself (`spin.toml`, `_base/`). Projects scaffolded from it
carry their own AGENTS.md, rendered from `_base/AGENTS.md`.

## What a Spin template is

- `spin.toml` — manifest: metadata, `[params]`, `[[include]]` rules,
  `[[post]]` hooks, `exclude`.
- `_base/` — file tree. `*.tmpl` files are rendered through Go's
  `text/template` (suffix stripped on write); everything else copies
  verbatim. Binary assets are never `.tmpl`.

Docs: `https://spincli.pages.dev/docs/templates/anatomy`.

## Params

| param           | type     | default     | used in                          |
| --------------- | -------- | ----------- | -------------------------------- |
| variant         | select   | typescript  | index.html.tmpl, my-element.*    |
| package_manager | select   | npm         | install hook, Dockerfile.tmpl    |
| use_docker      | bool     | false       | Dockerfile / .dockerignore       |
| git_init        | bool     | true        | git post-hook (conditional)      |
| description     | textarea | ""          | README.md.tmpl, my-element.*     |
| include_agents_md | bool     | true        | AGENTS.md (include rule)            |
| include_demo     | bool     | true        | starter UI ({{ if .include_demo }}) gating     |
| tailwind         | bool     | false       | package.json.tmpl, vite.config.*.tmpl, demo UI, CSS |

## File tree rules

- `src/my-element.ts` is `src/my-element.ts.tmpl` (renders `{{ .name }}`,
  `{{ if .description }}`). Lit's `${expr}` and `html` template literals do
  not collide with Go's `{{ }}`.
- Variant files gated by `[[include]]` on `{{ eq .variant "..." }}`:
  `my-element.ts.tmpl`/`my-element.js.tmpl`, `vite.config.ts`/`.js`,
  `tsconfig.json` (TS only).
- This template was the branding pilot — the JS and TS variants must stay
  visually and functionally identical (brand block, Spin palette, community
  links). Watch for drift between the two files.
- Include rule paths match the stripped output name. Files not in any rule
  are still copied (verified implementation behavior).
- `exclude` drops `node_modules/`, `.git/`, `dist/`.

## Hooks

1. Git init gated on `git_init` via `{{ if .git_init }}...{{ end }}` in the
   `run` string — rendered empty commands are no-ops (verified).
2. `{{ .package_manager }} install`.

## Iteration loop

```sh
spin new tmp ./templates/vite-lit --print-params
spin new tmp ./templates/vite-lit --dry-run
spin new tmp ./templates/vite-lit --dest /tmp/x --no-hooks --param variant=typescript
cd /tmp/x && bun install && bun run build
```

## Lit-specific notes

- Build is `vite build` for both variants (no tsc step).
- The whole starter is one custom element. TS variant uses decorators
  (`@customElement`, `@property`); JS variant uses `static get
  properties()` and `window.customElements.define`. Keep the JS class
  styles mirroring the TS class.
- The element renders in light DOM (`createRenderRoot()` returns `this`):
  no shadow root, no `static styles`. The palette lives in `src/index.css`
  (light + dark), which `index.html.tmpl` links.
- The class must be registered — `customElements.define('my-element',
  MyElement)` at the end of both `my-element.ts.tmpl` and
  `my-element.js.tmpl`. Rollup tree-shakes an unregistered class out of the
  bundle entirely (silent empty page).
- `index.html.tmpl` hosts the element (`<my-element></my-element>`); the
  component renders its own content, including the `{{ .name }}` heading.
- Bump pins in `package.json.tmpl` (`lit`, `vite`, `typescript`,
  `@types/node`) from create-vite releases.

## Branding

Spin look: `src/assets/spin.png`, the palette in `src/index.css`
(`--accent: #ff5a1f`, `--bg: #fff7ed` / `#1c1b19` dark), and the starter UI
in `my-element.ts.tmpl` — a hero with a file-tree showcase and the SPIN
brand footer, driven by `src/site.ts.tmpl`. The showcase is gated on
`{{ if .include_demo }}`; blank scaffolds render a minimal project-name
block instead. Community links: `github.com/sam0uly/spin`,
`discord.gg/DTGm9MaEKH`, `x.com/sam0uly`; docs: `spincli.pages.dev`.

## Publishing

Plain git repo: `spin new myapp https://github.com/spin-templates/vite-lit`.
`tags` + `repository` in `spin.toml` feed search. See spin-docs
`5.templates/5.publish.md` for registry publishing.
