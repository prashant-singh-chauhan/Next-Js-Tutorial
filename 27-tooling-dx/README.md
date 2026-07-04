# 27 · Tooling & Developer Experience

> The tools that make Next.js pleasant: DevTools, AI-assisted upgrades, codemods, linting, and a sane migration strategy.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Next.js DevTools & the DevTools MCP
- `@next/codemod`
- ESLint, Prettier / Biome
- Turbopack configuration & performance
- `next info`
- Debugging & source maps
- Upgrade guides & version migration

---

## 🛠️ Next.js DevTools & the DevTools MCP

**Next.js DevTools** surface route info, render modes, cache status, and the error overlay right in the browser during `next dev`.

The **DevTools MCP** (`next-devtools-mcp`) exposes this to AI coding assistants (like Claude Code) so they can **inspect your app and assist with upgrades/migrations** using live project context:

```bash
# Add the MCP server so your AI assistant can read Next.js DevTools context
npx next-devtools-mcp@latest
```

This is a 2026 highlight — AI-assisted upgrades that understand your actual routes, config, and warnings.

---

## 🔧 `@next/codemod`

Automated code transformations for upgrades and API changes. Run the interactive upgrade helper:

```bash
npx @next/codemod@latest upgrade latest
```

Or apply a specific codemod (e.g. migrating to async `params`):

```bash
npx @next/codemod@latest next-async-request-api ./app
```

Codemods handle mechanical rewrites (async `params`, renamed imports, `next/image` migration) so upgrades are far less painful.

---

## 🧹 ESLint, Prettier / Biome

**ESLint** with the Next config catches Next-specific issues:

```bash
pnpm lint
```

```js
// eslint.config.mjs (flat config)
import next from "eslint-config-next";
export default [...next()];
```

**Formatting** — pick one:

- **Prettier** — the ubiquitous formatter (pairs with ESLint).
- **Biome** — a fast, all-in-one formatter + linter (Rust) replacing ESLint+Prettier for many teams in 2026.

```bash
pnpm add -D --save-exact @biomejs/biome
pnpm biome check --write .
```

---

## ⚡ Turbopack configuration & performance

Turbopack is the default bundler (dev + build). It's dramatically faster than Webpack, especially on large apps and incremental rebuilds. Configure loaders/aliases under the `turbopack` key ([Module 13](../13-configuration/)):

```ts
export default {
  turbopack: { resolveAlias: { "@ui": "./src/components/ui" } },
};
```

Rarely need to tune it — it's fast by default.

---

## ℹ️ `next info`

Print your environment for bug reports and debugging:

```bash
next info
```

Outputs OS, Node, Next, React versions and relevant packages — include it when filing issues.

---

## 🐛 Debugging & source maps

- **Server debugging** — attach a Node debugger:

  ```bash
  NODE_OPTIONS='--inspect' pnpm dev
  ```
  Then connect via `chrome://inspect` or VS Code's Node debugger.

- **Client debugging** — browser DevTools with source maps (enabled in dev).
- **Hydration debugging** — the dev overlay pinpoints server/client mismatches; check the diff it shows and defer browser-only work to `useEffect` ([Module 20](../20-forms-state/)).
- **Source maps in production** — enable to get readable stack traces in Sentry (weigh the exposure).

VS Code launch config:

```jsonc
// .vscode/launch.json
{
  "configurations": [
    { "type": "node", "request": "launch", "name": "Next.js debug", "runtimeExecutable": "pnpm", "runtimeArgs": ["dev"] }
  ]
}
```

---

## ⬆️ Upgrade guides & migration strategy

- Follow the official **upgrade guide** for each major; run `@next/codemod upgrade`.
- Upgrade **React and Next together** (they're coupled).
- Read the **breaking changes** section — Next 16 examples: async `params`/`searchParams`, opt-in caching, Turbopack default.
- Upgrade **incrementally** (one major at a time), run tests ([Module 22](../22-testing/)), and use preview deploys to verify before promoting.
- Use the **DevTools MCP** for AI-assisted migration on large codebases.

---

## ✅ Key takeaways

- **DevTools + DevTools MCP** give AI-assisted, context-aware upgrades.
- **`@next/codemod upgrade`** automates mechanical migration.
- Lint with **eslint-config-next**; format with **Prettier** or **Biome**.
- **Turbopack** is fast by default; `next info` helps with bug reports.
- Upgrade React+Next together, incrementally, with tests and preview deploys.

---

**Next:** [28 · Legacy: Pages Router →](../28-legacy-pages-router/)
