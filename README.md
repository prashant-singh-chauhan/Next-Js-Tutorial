# 🚀 The Complete Next.js Course (2026)

> A hands-on, module-by-module guide to **Next.js 16** (App Router) — built for how the framework actually works in 2026: **server-first components** and **opt-in caching**.

Each module lives in its own folder with a focused `README.md`. Start at the top, or jump to whatever you need. Every module covers its concepts with plain-language explanations and modern, copy-pasteable code.

---

## 📚 How to use this course

- **Brand new?** Follow the modules in order — they build on each other.
- **Have a specific need?** Jump straight to the module in the table below.
- **Every folder is self-contained** — a single `README.md` with concepts + examples.

> **The two mindset shifts for Next.js 16:** components are **Server Components by default**, and **caching is opt-in**. Master those and the rest clicks into place.

---

## 🗺️ Modules

### 1 · Foundations
| # | Module | What you'll learn |
|---|--------|-------------------|
| 01 | [Prerequisites](./01-prerequisites/) | React, JS/TS, Node, web fundamentals you need first |
| 02 | [Getting Started & Project Structure](./02-getting-started/) | `create-next-app`, CLI, project layout, Turbopack |
| 03 | [App Router: File Conventions](./03-file-conventions/) | The special files & folders that drive the router |

### 2 · Core Must-Know
| # | Module | What you'll learn |
|---|--------|-------------------|
| 04 | [Routing](./04-routing/) | Nested, dynamic, parallel & intercepting routes; navigation |
| 05 | [Server & Client Components](./05-server-client-components/) | The boundary, `"use client"`, composition patterns |
| 06 | [Data Fetching](./06-data-fetching/) | Fetching in Server Components, memoization, streaming |
| 07 | [Caching (the Next.js 16 model)](./07-caching/) | `use cache`, `cacheLife`, `cacheTag`, revalidation |
| 08 | [Mutations & Server Actions](./08-mutations-server-actions/) | `"use server"`, forms, `useActionState`, validation |
| 09 | [Rendering Strategies](./09-rendering-strategies/) | SSG, SSR, ISR, Streaming, Partial Prerendering |

### 3 · Real-App Skills
| # | Module | What you'll learn |
|---|--------|-------------------|
| 10 | [Route Handlers (APIs)](./10-route-handlers/) | `route.ts`, `NextRequest`/`NextResponse`, webhooks |
| 11 | [Middleware](./11-middleware/) | `middleware.ts`, matchers, auth gating, rewrites |
| 12 | [Runtimes & Server APIs](./12-runtimes-server-apis/) | Node vs Edge, `cookies()`, `after()`, `connection()` |
| 13 | [Configuration](./13-configuration/) | `next.config.ts` — images, redirects, experimental flags |
| 14 | [TypeScript in Next.js](./14-typescript/) | Typing pages, actions, typed routes, metadata |
| 15 | [Styling](./15-styling/) | Tailwind v4, CSS Modules, theming, shadcn/ui |
| 16 | [Optimization](./16-optimization/) | `next/image`, `next/font`, code splitting, React Compiler |
| 17 | [Metadata & SEO](./17-metadata-seo/) | Metadata API, OG images, sitemaps, JSON-LD |

### 4 · Full-Stack
| # | Module | What you'll learn |
|---|--------|-------------------|
| 18 | [Authentication & Authorization](./18-authentication/) | Auth.js v5, Clerk, RBAC, protecting routes |
| 19 | [Databases & Full-Stack](./19-databases-fullstack/) | Prisma/Drizzle, Supabase, Stripe, real-time, email |
| 20 | [Forms, State & Client Concerns](./20-forms-state/) | RHF + Zod, state management, hydration |

### 5 · Production & Specialization
| # | Module | What you'll learn |
|---|--------|-------------------|
| 21 | [Internationalization (i18n)](./21-internationalization/) | `[lang]` routing, `next-intl`, locale detection |
| 22 | [Testing](./22-testing/) | Vitest, RTL, Playwright, testing Server Components |
| 23 | [Error Handling & Resilience](./23-error-handling/) | `error.tsx`, `notFound()`, Sentry, graceful degradation |
| 24 | [Security](./24-security/) | XSS, CSP, secrets, Server Action security |
| 25 | [Advanced Features](./25-advanced-features/) | MDX, Draft Mode, instrumentation, PWA, multi-zone |
| 26 | [Deployment & Operations](./26-deployment/) | Vercel, Docker self-hosting, monitoring |
| 27 | [Tooling & Developer Experience](./27-tooling-dx/) | DevTools, codemods, ESLint, upgrades |

### 6 · Reference (read-only)
| # | Module | What you'll learn |
|---|--------|-------------------|
| 28 | [Legacy: Pages Router](./28-legacy-pages-router/) | `getServerSideProps`, `pages/api`, for maintaining old code |

---

## 🎯 Suggested learning path

1. **Core must-know** → Modules 02–09 (setup, routing, components, data, caching, actions, rendering)
2. **Real-app skills** → Modules 10–17
3. **Full-stack** → Modules 18–20
4. **Production** → Modules 22–27
5. **Specialize / reference** → Modules 21, 25
6. **Read-only** → Module 28

---

## ⚙️ Requirements

- **Node.js 20+** (required for Next.js 16)
- **pnpm** recommended (`npm i -g pnpm`)
- A code editor with TypeScript support (VS Code)

```bash
# Scaffold a new project to follow along
pnpm create next-app@latest my-app
```

---

*Built for Next.js 16 · App Router · 2026. The Pages Router (Module 28) is in maintenance mode — read-only, for legacy code.*
