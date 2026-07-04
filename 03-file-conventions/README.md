# 03 · App Router: File Conventions

> The App Router is **convention-driven** — file and folder names carry meaning. Learn the vocabulary and the router builds itself.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Routing files (`page`, `layout`, `template`, `loading`, `error`, …)
- Metadata files (favicons, OG images, sitemap, robots, manifest)
- Special folders (route groups, private folders, slots, intercepting)

---

## 📄 Routing files

These special filenames inside `app/` create behavior automatically:

| File | What it does |
|------|--------------|
| `page.tsx` | The **UI for a route** — makes a segment publicly routable |
| `layout.tsx` | **Shared, persistent UI** that wraps children (root layout is required) |
| `template.tsx` | Like layout, but **re-mounts** on every navigation |
| `loading.tsx` | Automatic **Suspense fallback** shown while a segment loads |
| `error.tsx` | **Error boundary** for a segment (must be a Client Component) |
| `global-error.tsx` | Root-level error boundary (replaces the root layout on crash) |
| `not-found.tsx` | **404 UI**, triggered by `notFound()` |
| `forbidden.tsx` | **403 UI**, triggered by `forbidden()` |
| `unauthorized.tsx` | **401 UI**, triggered by `unauthorized()` |
| `route.ts` | A **Route Handler** (API endpoint) — can't coexist with `page` in the same folder |
| `default.tsx` | Fallback UI for **parallel-route slots** |

### The essential two

**`page.tsx`** — without it, a folder is not a public URL:

```tsx
// app/about/page.tsx  →  /about
export default function AboutPage() {
  return <h1>About us</h1>;
}
```

**`layout.tsx`** — the **root layout** is mandatory and must render `<html>` and `<body>`:

```tsx
// app/layout.tsx
export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

Layouts **compose down** the tree and **persist** across navigation (state is preserved) — see [Module 04](../04-routing/).

### Loading & error, for free

```tsx
// app/dashboard/loading.tsx  → shown instantly while the page streams
export default function Loading() {
  return <p>Loading dashboard…</p>;
}
```

```tsx
// app/dashboard/error.tsx  → must be a Client Component
"use client";
export default function Error({
  error,
  reset,
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div>
      <p>Something went wrong: {error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

More on these in [Module 23](../23-error-handling/).

---

## 🖼️ Metadata files (file-based SEO)

Drop these files in and Next.js wires up the right `<head>` tags and routes:

| File | Produces |
|------|----------|
| `favicon.ico`, `icon.png`, `apple-icon.png` | Favicons & touch icons |
| `opengraph-image.png` / `.tsx` | Social share image (static or generated) |
| `twitter-image.png` / `.tsx` | Twitter/X card image |
| `sitemap.ts` / `sitemap.xml` | `/sitemap.xml` |
| `robots.ts` / `robots.txt` | `/robots.txt` |
| `manifest.ts` / `manifest.json` | PWA manifest |

You can **generate** images with JSX via `ImageResponse`:

```tsx
// app/opengraph-image.tsx
import { ImageResponse } from "next/og";

export default function Image() {
  return new ImageResponse(
    <div style={{ fontSize: 128, background: "black", color: "white" }}>
      My Site
    </div>
  );
}
```

Full coverage in [Module 17](../17-metadata-seo/).

---

## 📂 Special folders

| Syntax | Name | Effect |
|--------|------|--------|
| `(group)` | **Route group** | Organize files **without** affecting the URL |
| `_folder` | **Private folder** | Opt a folder **out** of routing (utils, components) |
| `@slot` | **Parallel route slot** | Render multiple pages in one layout |
| `(.)`, `(..)`, `(...)` | **Intercepting routes** | Intercept a route to show it differently (e.g. modals) |

```
app/
├─ (marketing)/          # route group — URL is / not /marketing
│  ├─ page.tsx           # → /
│  └─ about/page.tsx     # → /about
├─ _components/          # private — never a route
│  └─ button.tsx
└─ dashboard/
   ├─ @analytics/        # parallel slot
   └─ @team/             # parallel slot
```

Each of these is explored in depth in [Module 04 · Routing](../04-routing/).

---

## 🧭 Mental model

> Think of `app/` as a **map**: folders are URL segments, and special filenames declare *what kind of thing* lives at each segment. You rarely write routing config — you name files correctly.

---

## ✅ Quick reference

- Need a page? → `page.tsx`
- Need shared chrome? → `layout.tsx`
- Need a spinner? → `loading.tsx`
- Need error UI? → `error.tsx`
- Need an API? → `route.ts`
- Organize without URLs? → `(group)`
- Hide from routing? → `_folder`

---

**Next:** [04 · Routing →](../04-routing/)
