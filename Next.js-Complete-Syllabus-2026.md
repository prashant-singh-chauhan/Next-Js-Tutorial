# The Complete Next.js Syllabus — Every Topic (2026)

An exhaustive index of Next.js topics for **Next.js 16** (App Router). This is a **reference map** organized by domain, not a learning order — use the Next.js 16 Roadmap for a sequenced path. Items marked *(legacy)* refer to the Pages Router or deprecated APIs, kept for reading/maintaining older code.

> **Context:** In Next.js 16 the App Router is the default; the Pages Router is in maintenance (no new features). Turbopack is the default bundler; caching is opt-in; `params`/`searchParams` are async. This syllabus assumes React knowledge — see the Complete React Syllabus.

---

## Part 1 — Prerequisites

- **React** — components, hooks, JSX, Server/Client Components (see React syllabus)
- **JavaScript** (ES2023+) & async (`fetch`, Promises, `async/await`)
- **TypeScript** — Next.js is TS-first in 2026
- **Node.js** (v20+ for Next 16), a package manager (pnpm recommended)
- Web fundamentals: HTTP, request/response, cookies, headers, caching, CDNs
- The Web `Request`/`Response` APIs (Route Handlers & Middleware use them)

---

## Part 2 — Getting Started & Project Structure

- **`create-next-app`** — scaffolding, TS/ESLint/Tailwind/App-Router options
- CLI commands: `next dev` (Turbopack), `next build`, `next start`, `next lint`
- Project layout: `app/`, optional `src/`, `public/`, module path aliases (`@/`)
- `package.json` scripts; the `.next/` build output
- Top-level files: `next.config.ts`, `middleware.ts`, `instrumentation.ts`, `.env*`
- Fast Refresh / HMR; reading the dev overlay & terminal
- Turbopack basics (default dev & build bundler)

---

## Part 3 — App Router: File Conventions

The App Router is convention-driven — file names carry meaning.

**Routing files**
- `page.tsx` — route UI (makes a segment publicly routable)
- `layout.tsx` — shared, persistent UI (root layout required: `<html>`/`<body>`)
- `template.tsx` — like layout but re-mounts on navigation
- `loading.tsx` — automatic Suspense fallback for a segment
- `error.tsx` — segment error boundary (Client Component)
- `global-error.tsx` — root-level error boundary
- `not-found.tsx` — 404 UI (triggered by `notFound()`)
- `forbidden.tsx` / `unauthorized.tsx` — 403/401 UIs
- `route.ts` — Route Handler (API endpoint) — can't coexist with `page` in the same segment
- `default.tsx` — fallback for parallel-route slots

**Metadata files** (file-based SEO assets)
- `favicon.ico`, `icon.*`, `apple-icon.*`
- `opengraph-image.*` / `twitter-image.*` (static or generated via `ImageResponse`)
- `sitemap.ts` / `sitemap.xml`, `robots.ts` / `robots.txt`, `manifest.ts` (PWA)

**Special folders**
- `(group)` — route groups (organize without affecting URL)
- `_folder` — private folders (opt out of routing)
- `@slot` — parallel route slots
- `(.)`, `(..)`, `(...)` — intercepting routes

---

## Part 4 — Routing (App Router)

- Folder-based routing; segments & the URL mapping
- **Nested routes** & nested layouts (layouts compose down the tree)
- **Dynamic routes**: `[id]`
- **Catch-all**: `[...slug]`; **optional catch-all**: `[[...slug]]`
- **Async `params` & `searchParams`** — Promises: `const { id } = await params`
- **Route Groups** `(marketing)` — grouping & multiple root layouts
- **Parallel Routes** (`@analytics`, `@team`) — independent, simultaneous rendering; `default.tsx`
- **Intercepting Routes** — modals that are also real, shareable URLs
- **`generateStaticParams`** — pre-generate dynamic pages at build
- `dynamicParams` — allow/deny params not generated at build
- Linking & navigation:
  - `<Link>` — prefetching, scroll behavior, `replace`
  - `useRouter` (`push`, `replace`, `refresh`, `prefetch`, `back`)
  - `usePathname`, `useSearchParams`, `useParams`
  - `useSelectedLayoutSegment` / `useSelectedLayoutSegments`
  - `redirect`, `permanentRedirect`, `notFound` (server-side control-flow)
- Navigation internals: prefetching, layout deduplication, incremental prefetching (Next 16), Router Cache, soft vs hard navigation, scroll restoration

---

## Part 5 — Server & Client Components

- **Server Components by default** — async, server-only, zero client JS, can `await` DB/env
- **`"use client"`** — opts a file + subtree into the browser (needed for state, effects, event handlers, browser APIs)
- The **one-way boundary**; passing Server Components as `children` to Client Components
- Keeping the client boundary low in the tree
- Serializable props across the boundary
- Third-party providers/context at the boundary (`"use client"` wrapper pattern)
- Interleaving server & client; `<Activity>` (React 19.2) for keep-alive UI
- Client-only code guards; `next/dynamic` with `ssr: false`

---

## Part 6 — Data Fetching

- Fetching in `async` Server Components (`await fetch(...)` or direct DB calls)
- **Request Memoization** — dedupes identical requests in one render pass
- Parallel vs sequential fetching; avoiding client-server waterfalls
- The **preload pattern** for kicking off data early
- Client-side fetching with **TanStack Query** / **SWR** for interactive data
- Streaming data with Suspense; `loading.tsx`
- Fetching from Route Handlers vs directly; typing responses
- Third-party data sources, CMS integration, ISR-backed content

---

## Part 7 — Caching (the Next.js 16 Model)

The most nuanced area — and **opt-in** as of Next 16.

**The caching layers**
- **Request Memoization** (per-render dedupe)
- **Data Cache** (persistent across requests)
- **Full Route Cache** (static route output)
- **Router Cache** (client-side navigation cache)

**Next 16 opt-in caching APIs**
- **`use cache`** directive — cache a function / component / route
- **`cacheLife`** — duration/staleness profiles (stable, no `unstable_` prefix)
- **`cacheTag`** — tag cached entries for targeted invalidation
- **Cache Components** — composable cached UI model
- `dynamicIO` / dynamic vs static boundaries

**Revalidation**
- **`revalidateTag`** (on-demand, by tag)
- **`revalidatePath`** (on-demand, by path)
- Time-based revalidation (`revalidate`)
- `updateTag`, `refresh` (client router refresh)
- `unstable_cache` *(older API — being superseded)*

**Concepts**
- Static by default vs dynamic rendering triggers (`cookies()`, `headers()`, dynamic APIs)
- Cache invalidation strategy; opting out of caching
- `cache: 'force-cache' | 'no-store'` on `fetch`

---

## Part 8 — Mutations & Server Actions

- **Server Actions** — `"use server"` async functions run on the server
- Calling from `<form action={fn}>` and from event handlers
- Progressive enhancement (forms work without JS)
- React 19 hooks in Next: `useActionState`, `useFormStatus`, `useOptimistic`, `use()`
- Passing arguments (`.bind`), returning typed results/errors
- **Validation** with Zod; server-side authorization (Actions are public endpoints!)
- Revalidating after mutations (`revalidateTag`/`revalidatePath`), `redirect()`
- Reading `cookies()`/`headers()` inside actions
- Error handling & pending UI; security best practices (CSRF, auth checks, allowed origins)

---

## Part 9 — Rendering Strategies

- **Static Rendering (SSG)** — default; prerendered at build
- **Dynamic Rendering (SSR)** — per-request; triggered by dynamic APIs
- **Incremental Static Regeneration (ISR)** — `revalidate`, on-demand revalidation
- **Streaming SSR** — Suspense boundaries flushing HTML progressively
- **Partial Prerendering (PPR)** — static shell + streamed dynamic holes
- Route segment config: `dynamic`, `revalidate`, `dynamicParams`, `fetchCache`, `runtime`, `preferredRegion`, `maxDuration`
- Choosing per-route strategy by data freshness & traffic
- Static export (`output: 'export'`) for fully static sites

---

## Part 10 — Route Handlers (APIs)

- `app/**/route.ts` — GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS
- **`NextRequest`** / **`NextResponse`** and Web `Request`/`Response`
- Reading body, query, params (async), headers, cookies
- Dynamic segments in handlers; catch-all API routes
- Caching & revalidation of GET handlers
- Streaming responses; `ReadableStream`
- CORS, webhooks (Stripe, etc.), file responses, redirects
- When to use Route Handlers vs Server Actions

---

## Part 11 — Middleware

- `middleware.ts` — runs before routes are matched
- The **`matcher`** config; path filtering
- Rewrites, redirects, setting request/response headers & cookies
- Auth gating, geolocation/AB testing, bot handling
- `NextResponse.next/redirect/rewrite/json`
- Runs at the Edge by default; limitations
- Security awareness (middleware/proxy bypass classes — keep patched)
- Proxy configuration (Next 16)

---

## Part 12 — Runtimes & Server APIs

**Runtimes**
- **Node.js runtime** (default, full APIs) vs **Edge runtime** (lightweight, limited APIs)
- Choosing per route/handler; `preferredRegion`

**Built-in functions**
- `cookies()`, `headers()`, `draftMode()`
- `notFound()`, `redirect()`, `permanentRedirect()`, `forbidden()`, `unauthorized()`
- `after()` — run work after the response streams
- `connection()` — opt into dynamic rendering
- `revalidatePath()`, `revalidateTag()`
- `userAgent()`, `ImageResponse` (OG image generation)
- `NextRequest`, `NextResponse`

---

## Part 13 — Configuration (`next.config.ts`)

- `images` — remote patterns, domains, formats, sizes, loaders
- `redirects`, `rewrites`, `headers` (config-based)
- `env`, runtime config, `basePath`, `assetPrefix`, `trailingSlash`
- `output: 'standalone' | 'export'` (self-hosting / static export)
- `transpilePackages`, `serverExternalPackages`
- `experimental` flags (PPR, `reactCompiler`, `dynamicIO`, etc.)
- `reactCompiler` (stable, opt-in)
- `turbopack` config, `webpack` customization *(legacy path)*
- `logging`, `typedRoutes`, `poweredByHeader`
- MDX config, bundle analyzer

---

## Part 14 — TypeScript in Next.js

- The Next.js TS plugin; project setup
- Typing pages, layouts, and **async `params`/`searchParams`**
- Typing Route Handlers (`NextRequest`/`NextResponse`)
- **Typed Routes** (statically typed `<Link href>`)
- Typing Server Actions and their return values
- Typing metadata (`Metadata`, `generateMetadata`)
- End-to-end type safety with tRPC / typed API layers

---

## Part 15 — Styling

- Global CSS, CSS Modules
- **Tailwind CSS** (v4) — the common default
- CSS-in-JS with RSC caveats (styled-components/Emotion need `"use client"` + registry setup); prefer zero-runtime (vanilla-extract, PandaCSS, StyleX)
- Sass/SCSS, PostCSS, CSS variables
- Dark mode / theming; `next-themes`
- Component libraries: shadcn/ui, Radix, MUI, Chakra, Mantine, Ant Design

---

## Part 16 — Optimization

- **`next/image`** — automatic optimization, responsive `sizes`, `priority`, placeholders, remote images, loaders
- **`next/font`** — self-hosted Google/local fonts, zero layout shift, subsetting
- **`next/script`** — loading strategies (`beforeInteractive`, `afterInteractive`, `lazyonload`), worker scripts
- **`next/dynamic`** — dynamic imports, lazy loading, `ssr: false`
- **Lazy loading** & code splitting (automatic per-route)
- `optimizePackageImports`, tree-shaking, bundle analysis (`@next/bundle-analyzer`)
- Prefetching & navigation performance (Next 16 improvements)
- **React Compiler** (opt-in) for automatic memoization

---

## Part 17 — Metadata & SEO

- **Metadata API** — static `metadata` export
- **`generateMetadata`** — dynamic, per-route (async, can fetch)
- Title templates, Open Graph, Twitter cards, canonical URLs, robots meta
- **Metadata files** — `opengraph-image`, `twitter-image`, `icon`, `sitemap`, `robots`, `manifest`
- **`ImageResponse`** — generate OG images with JSX
- Structured data (JSON-LD)
- `generateSitemaps` for large sites; internationalized metadata
- Canonical/hreflang for i18n

---

## Part 18 — Authentication & Authorization

- **Auth.js (NextAuth v5)** — providers, sessions, JWT, callbacks, `SessionProvider` pattern
- **Clerk**, **Lucia**, **Supabase Auth**, **Firebase Auth**
- Session-based vs token-based; OAuth/OIDC
- Protecting routes: middleware gates + server-side checks
- Role-based access control (RBAC); `forbidden()`/`unauthorized()`
- Reading auth in Server Components & Actions; secure cookies
- CSRF & Server Action security

---

## Part 19 — Databases & Full-Stack

- **ORMs**: Prisma, Drizzle, Kysely — schema, migrations, querying in Server Components/Actions
- **BaaS**: Supabase, Firebase, Appwrite, PlanetScale, Neon (serverless Postgres)
- Connection pooling & serverless/edge database considerations
- **API layers**: tRPC (type-safe), GraphQL (Apollo), REST
- **Payments**: Stripe (Checkout, webhooks via Route Handlers)
- **Real-time**: WebSockets, SSE, Pusher/Ably, Liveblocks
- File uploads & media (UploadThing, S3, image CDNs)
- Email (Resend, React Email)

---

## Part 20 — Forms, State & Client Concerns

- Forms: React Hook Form + Zod; native form actions
- Server Actions as the primary mutation path
- **State management** (server-first mindset):
  - Server state → Server Components + caching, or TanStack Query
  - Form/mutation state → Server Actions + `useActionState`/`useOptimistic`
  - URL state → `searchParams`
  - Client UI state → `useState`/`useReducer`, Zustand, Redux Toolkit, Jotai
  - Config → React Context
- Hydration & avoiding server/client mismatches

---

## Part 21 — Internationalization (i18n)

- App Router i18n (no built-in i18n routing — implement with `[lang]` dynamic segment + middleware)
- Locale detection & redirection in middleware
- Libraries: `next-intl`, `next-i18next`, Lingui, FormatJS
- Localized routing, metadata, and static generation per locale
- RTL support; `Intl` formatting

---

## Part 22 — Testing

- Unit/component: **Vitest** / **Jest** + **React Testing Library**
- Testing Server Components & Server Actions (patterns & limitations)
- **MSW** for network mocking
- **Playwright** / **Cypress** for E2E (navigation, forms, auth flows)
- Testing middleware & Route Handlers
- Accessibility & visual regression testing
- CI integration

---

## Part 23 — Error Handling & Resilience

- `error.tsx` / `global-error.tsx` boundaries
- `notFound()` + `not-found.tsx`; `forbidden()`/`unauthorized()`
- Error handling in Server Actions & Route Handlers
- Expected vs unexpected errors; user-facing messages
- Retry & fallback UI; graceful degradation
- Logging & error tracking (Sentry)

---

## Part 24 — Security

- Server Action security (auth, allowed origins, input validation)
- XSS, `dangerouslySetInnerHTML`, sanitization (DOMPurify)
- CSP & nonces; secure headers (config or middleware)
- Auth token storage; secure/httpOnly cookies
- Server-only secrets; avoiding env leaks to the client (`NEXT_PUBLIC_` boundary)
- Middleware/proxy bypass classes; keeping Next.js patched (regular security releases)
- SSRF, cache poisoning awareness

---

## Part 25 — Advanced Features

- **MDX** (`@next/mdx`) — Markdown + components, `mdx-components.tsx`
- **Draft Mode / Preview** — CMS preview workflows
- **`instrumentation.ts`** — startup hooks, OpenTelemetry, observability
- `instrumentation-client.ts`; custom telemetry
- **`after()`** for post-response work
- Custom cache handlers; ISR at scale
- **PWA** — manifest, service workers, offline
- Multi-zone / micro-frontend setups; `basePath` & `assetPrefix`
- Custom server (and why to avoid it)
- Edge functions & streaming at the edge

---

## Part 26 — Deployment & Operations

- **Vercel** — zero-config, preview deploys, ISR/edge cache, Analytics, Speed Insights
- **Self-hosting** — `output: 'standalone'`, **Docker** (Node 20+), reverse proxy
- **Static export** (`output: 'export'`) to any static host/CDN
- Other platforms: Netlify, Cloudflare (OpenNext), AWS (SST/Amplify), Railway, Render, Fly.io
- What you keep off-Vercel (Server Actions, ISR, Turbopack builds, `after()`) vs give up (managed image optimization, edge ISR, Vercel Analytics)
- CI/CD; environment/secret management per environment
- Caching/CDN configuration; cache handlers for self-hosting
- Monitoring: Web Vitals, error tracking, OpenTelemetry, logs

---

## Part 27 — Tooling & Developer Experience

- **Next.js DevTools** & the **DevTools MCP** (`next-devtools-mcp`) — AI-assisted upgrades/migrations
- **`@next/codemod`** — automated migration codemods
- **ESLint** (`eslint-config-next`), Prettier / Biome
- Turbopack configuration & performance
- `next info` for debugging environments
- Debugging (server & client), source maps, hydration debugging
- Upgrade guides & version migration strategy

---

## Part 28 — Legacy: Pages Router & Deprecated APIs *(read-only)*

For maintaining pre–App-Router codebases; **don't use for new projects**.

- **Pages Router** structure: `pages/`, file-based routing, `_app.tsx`, `_document.tsx`, `_error.tsx`, `404.tsx`, `500.tsx`
- Data fetching: **`getServerSideProps`**, **`getStaticProps`**, **`getStaticPaths`**, **`getInitialProps`**
- **API Routes** (`pages/api/*`) — the Pages Router equivalent of Route Handlers
- **`next/head`** (vs the Metadata API)
- **`next/legacy/image`**
- Pages Router i18n routing (built-in, config-based — App Router lacks this)
- `next/router` (`useRouter` from `next/router`) vs App Router's `next/navigation`
- Custom `_app`/`_document` patterns for CSS-in-JS
- **Webpack** config customization (Turbopack is now default)
- **Create Next App with Webpack** / older bundler flags
- `next export` command *(replaced by `output: 'export'`)*

---

## How to navigate this syllabus

Not learned linearly or all at once. For a sequenced path, use the **Next.js 16 Roadmap**. Rough priority:

1. **Core must-know:** Parts 2–9 (setup, routing, server/client components, data, caching, actions, rendering)
2. **Real-app skills:** Parts 10–17 (handlers, middleware, config, TS, styling, optimization, SEO)
3. **Full-stack:** Parts 18–20 (auth, DB, forms/state)
4. **Production:** Parts 22–27 (testing, errors, security, deploy, tooling)
5. **Specialize / reference:** Parts 21, 25
6. **Read-only:** Part 28 (Pages Router / deprecated)

The single biggest Next.js 16 mindset shifts: **server-first components** and **opt-in caching**. Master those two and the rest falls into place.
