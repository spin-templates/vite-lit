# Spin Template: Vite + Lit

A [Spin](https://spincli.pages.dev) template for scaffolding **Vite + Lit** projects with HMR and TypeScript support.

## Usage

```bash
# From the official Spin registry
spin new myapp official/vite-lit

# Directly from the template repository
spin new myapp https://github.com/spin-templates/vite-lit
```

## Parameters

| Parameter       | Type     | Description                       | Default    |
| --------------- | -------- | --------------------------------- | ---------- |
| variant         | select   | Which language variant?           | typescript |
| package_manager | select   | Which package manager?            | npm        |
| use_docker      | bool     | Include Docker support?           | false      |
| description     | textarea | What is your project description? | —          |

## Variants

- **javascript**: Lit with `src/my-element.js`
- **typescript**: Lit + TypeScript with `tsconfig.json`, `src/my-element.ts`

## Hooks

### Post-hooks

- `git init && git add -A && git commit -m "Initial commit - Spin"` — initializes git repo
- `<package_manager> install` — installs project dependencies

License [MIT](./LICENSE)
