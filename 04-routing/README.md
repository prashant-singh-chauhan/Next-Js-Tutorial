# 04 · Routing (App Router)

> Folders become URLs. Learn nested, dynamic, parallel, and intercepting routes — plus how navigation works under the hood.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Folder-based routing & the URL mapping
- Nested routes & nested layouts
- Dynamic, catch-all, and optional catch-all routes
- Async `params` & `searchParams`
- Route groups & multiple root layouts
- Parallel & intercepting routes
- `generateStaticParams` & `dynamicParams`
- Linking & navigation hooks
- Navigation internals (prefetching, caching, soft/hard nav)

---

## 🗂️ Folder-based routing

A folder = a URL segment. A `page.tsx` inside it makes that segment public:

```
app/page.tsx            →  /
app/blog/page.tsx       →  /blog
app/blog/first/page.tsx →  /blog/first
```

---

## 🪆 Nested routes & layouts

Layouts wrap the pages below them and **persist** across navigation (they don't re-render or lose state when you move between sibling routes):

```
app/
├─ layout.tsx           # wraps everything
└─ dashboard/
   ├─ layout.tsx        # wraps all /dashboard/* pages
   ├─ page.tsx          # /dashboard
   └─ settings/page.tsx # /dashboard/settings
```

```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <section>
      <nav>Dashboard nav</nav>
      {children}
    </section>
  );
}
```

Layouts **compose**: root → dashboard → page.

---

## 🔢 Dynamic routes

Wrap a folder name in brackets to capture a value:

```
app/blog/[slug]/page.tsx       →  /blog/anything
app/shop/[...slug]/page.tsx    →  /shop/a/b/c   (catch-all)
app/docs/[[...slug]]/page.tsx  →  /docs and /docs/a/b (optional catch-all)
```

| Pattern | Matches | Example |
|---------|---------|---------|
| `[id]` | one segment | `/blog/123` |
| `[...slug]` | one **or more** segments | `/shop/a/b/c` |
| `[[...slug]]` | zero or more | `/docs` **and** `/docs/a/b` |

---

## ⏳ Async `params` & `searchParams`

> **Next.js 16 change:** `params` and `searchParams` are **Promises**. You must `await` them.

```tsx
// app/blog/[slug]/page.tsx
export default async function Post({
  params,
  searchParams,
}: {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
}) {
  const { slug } = await params;
  const { sort } = await searchParams;
  return <h1>Post: {slug} (sorted by {sort})</h1>;
}
```

In a Client Component, read them with the `use()` hook instead:

```tsx
"use client";
import { use } from "react";

export default function Page({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = use(params);
  return <p>{slug}</p>;
}
```

---

## 📦 Route groups & multiple root layouts

`(group)` folders organize files **without** changing the URL. Great for separating sections that need different layouts:

```
app/
├─ (marketing)/
│  ├─ layout.tsx      # marketing chrome
│  └─ page.tsx        # → /
└─ (shop)/
   ├─ layout.tsx      # shop chrome
   └─ cart/page.tsx   # → /cart
```

You can even have **multiple root layouts** by giving each group its own `<html>`/`<body>` (omit the top-level `app/layout.tsx`).

---

## 🪟 Parallel routes

Render multiple independent pages in the same layout using `@slot` folders. Each slot streams independently:

```
app/dashboard/
├─ layout.tsx
├─ @analytics/page.tsx
├─ @team/page.tsx
└─ page.tsx
```

```tsx
// app/dashboard/layout.tsx
export default function Layout({
  children,
  analytics,
  team,
}: {
  children: React.ReactNode;
  analytics: React.ReactNode;
  team: React.ReactNode;
}) {
  return (
    <>
      {children}
      <div className="grid grid-cols-2">
        {analytics}
        {team}
      </div>
    </>
  );
}
```

Add a **`default.tsx`** in each slot as a fallback for unmatched states (e.g. after a refresh on a nested route).

---

## 🎭 Intercepting routes

Show a route's content **in the current context** (like a modal) while keeping it a real, shareable URL. Uses `(.)`, `(..)`, `(...)` matchers:

- `(.)` — same level
- `(..)` — one level up
- `(...)` — from the root

Classic use: a photo grid where clicking opens a **modal**, but visiting the URL directly shows a **full page**.

```
app/
├─ feed/page.tsx
├─ photo/[id]/page.tsx         # full page (direct visit)
└─ feed/
   └─ (..)photo/[id]/page.tsx  # intercepted modal (clicked from feed)
```

Combine with parallel routes (`@modal`) for the full modal pattern.

---

## 🏗️ `generateStaticParams` & `dynamicParams`

Pre-build dynamic pages at build time:

```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await fetch("https://.../posts").then((r) => r.json());
  return posts.map((p: { slug: string }) => ({ slug: p.slug }));
}
```

- **`dynamicParams`** controls what happens for params **not** generated at build:
  - `true` (default) → render on-demand (like ISR)
  - `false` → return 404 for unknown params

```tsx
export const dynamicParams = false; // only pre-built slugs allowed
```

---

## 🔗 Linking & navigation

### `<Link>`

Client-side navigation with automatic **prefetching**:

```tsx
import Link from "next/link";

<Link href="/dashboard" prefetch>Dashboard</Link>
<Link href="/login" replace>Login</Link>  // replace history entry
```

### Navigation hooks (Client Components)

```tsx
"use client";
import {
  useRouter,
  usePathname,
  useSearchParams,
  useParams,
  useSelectedLayoutSegment,
} from "next/navigation";

const router = useRouter();
router.push("/dashboard");   // navigate
router.replace("/login");    // navigate, replace history
router.refresh();            // re-fetch server data for current route
router.prefetch("/next");    // warm the cache
router.back();               // history back

const pathname = usePathname();          // "/blog/hello"
const query = useSearchParams();         // ?sort=asc → query.get("sort")
const params = useParams();              // { slug: "hello" }
const segment = useSelectedLayoutSegment(); // active child segment
```

### Server-side control flow

Call these inside Server Components / Actions to redirect or 404:

```tsx
import { redirect, permanentRedirect, notFound } from "next/navigation";

if (!user) redirect("/login");        // 307
if (moved) permanentRedirect("/new"); // 308
if (!post) notFound();                // renders not-found.tsx
```

---

## ⚙️ Navigation internals

Worth understanding for performance:

- **Prefetching** — `<Link>` prefetches routes in the viewport so navigation feels instant. Next 16 added **incremental prefetching** (fetches only what's needed).
- **Layout deduplication** — shared layouts aren't re-rendered on navigation.
- **Router Cache** — client-side cache of visited routes for instant back/forward.
- **Soft vs hard navigation** — soft = client-side (fast, preserves state); hard = full page reload.
- **Scroll restoration** — scroll position is restored on back/forward automatically.

---

## ✅ Key takeaways

- Folders = URLs; `page.tsx` makes them public.
- `params`/`searchParams` are **async** — always `await` (or `use()`).
- `[id]`, `[...slug]`, `[[...slug]]` cover every dynamic case.
- Parallel (`@slot`) + intercepting (`(.)`) routes unlock modals & dashboards.
- Use `<Link>` and `next/navigation` — never `<a>` for internal links.

---

**Next:** [05 · Server & Client Components →](../05-server-client-components/)
