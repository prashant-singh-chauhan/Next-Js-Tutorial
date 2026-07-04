# 02 · Getting Started & Project Structure

> Scaffold a project, learn the CLI, and understand where everything lives.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- `create-next-app` — scaffolding options
- CLI commands (`dev`, `build`, `start`, `lint`)
- Project layout & path aliases
- `package.json` scripts and the `.next/` output
- Top-level config files
- Fast Refresh / HMR and the dev overlay
- Turbopack basics

---

## 🏗️ `create-next-app`

The official scaffolder. Run it and answer the prompts:

```bash
pnpm create next-app@latest my-app
```

You'll be asked about:

| Option | Recommended (2026) |
|--------|--------------------|
| TypeScript | ✅ Yes |
| ESLint | ✅ Yes |
| Tailwind CSS | ✅ Yes (v4) |
| `src/` directory | Preference — many teams use it |
| App Router | ✅ Yes (default) |
| Turbopack | ✅ Yes (default) |
| Import alias | `@/*` (default) |

Non-interactive example:

```bash
pnpm create next-app@latest my-app --ts --tailwind --eslint --app --use-pnpm
```

---

## ⌨️ CLI commands

```bash
next dev      # start dev server (Turbopack) → http://localhost:3000
next build    # production build
next start    # run the production build locally
next lint     # run ESLint
```

In `package.json` these are wired to scripts, so you actually run:

```bash
pnpm dev
pnpm build
pnpm start
pnpm lint
```

- **`dev`** — hot reloading, error overlay, source maps. For daily work.
- **`build`** — optimizes, prerenders static pages, reports route sizes.
- **`start`** — serves the built app (requires `build` first). **Not** for dev.

---

## 📁 Project layout

A typical App Router project:

```
my-app/
├─ app/                 # the App Router — your routes live here
│  ├─ layout.tsx        # root layout (required)
│  ├─ page.tsx          # home page (/)
│  └─ globals.css       # global styles
├─ public/              # static assets served at / (images, favicon)
├─ next.config.ts       # framework configuration
├─ package.json
├─ tsconfig.json
└─ .env.local           # local environment variables (gitignored)
```

**Optional `src/` directory:** move `app/` inside `src/` to separate code from config:

```
my-app/
├─ src/
│  └─ app/
├─ public/
└─ next.config.ts
```

### Path aliases (`@/`)

Configured in `tsconfig.json`, the `@/` alias points to your project root (or `src/`). No more `../../../`:

```tsx
import { Button } from "@/components/button";
import { db } from "@/lib/db";
```

---

## 📄 `package.json` scripts & `.next/`

```jsonc
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  }
}
```

- **`.next/`** — the build output folder. **Never edit it**, and keep it in `.gitignore`. Deleting it is a safe way to clear a corrupted cache.

---

## 🗂️ Top-level files

| File | Purpose |
|------|---------|
| `next.config.ts` | Framework config → [Module 13](../13-configuration/) |
| `middleware.ts` | Runs before requests → [Module 11](../11-middleware/) |
| `instrumentation.ts` | Startup hooks / observability → [Module 25](../25-advanced-features/) |
| `.env`, `.env.local`, `.env.production` | Environment variables |

**Environment variables:**

```bash
# .env.local  (gitignored — for secrets)
DATABASE_URL="postgres://..."
NEXT_PUBLIC_SITE_URL="http://localhost:3000"  # NEXT_PUBLIC_ = exposed to browser
```

> ⚠️ Only variables prefixed `NEXT_PUBLIC_` reach the browser. Everything else is server-only. More in [Module 24](../24-security/).

---

## 🔥 Fast Refresh / HMR

Save a file → the browser updates **instantly** while preserving component state. This is **Fast Refresh** (Hot Module Replacement).

- **Dev overlay** — errors show as a full-screen overlay in the browser with a stack trace and clickable source.
- **Terminal** — the `next dev` output shows compilation, route timing, and server logs. Read both when debugging.

---

## ⚡ Turbopack basics

**Turbopack** is the default bundler in Next.js 16 for both `dev` and `build`. Written in Rust, it's dramatically faster than the old Webpack path.

- You don't configure it to use it — it's automatic.
- Advanced tweaks go under the `turbopack` key in `next.config.ts` → [Module 13](../13-configuration/).
- Webpack config is now the **legacy** path (still supported for edge cases).

---

## ✅ Try it yourself

```bash
pnpm create next-app@latest hello-next --ts --tailwind --app --use-pnpm
cd hello-next
pnpm dev
```

Open `http://localhost:3000`, edit `app/page.tsx`, and watch it hot-reload.

---

**Next:** [03 · App Router: File Conventions →](../03-file-conventions/)
