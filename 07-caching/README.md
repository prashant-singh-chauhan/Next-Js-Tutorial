# 07 · Caching (the Next.js 16 Model)

> The most nuanced area of Next.js — and in **Next.js 16 caching is opt-in**. Nothing is cached unless you ask for it.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- The four caching layers
- Opt-in APIs: `use cache`, `cacheLife`, `cacheTag`, Cache Components, `dynamicIO`
- Revalidation: `revalidateTag`, `revalidatePath`, time-based, `updateTag`, `refresh`
- Static vs dynamic rendering triggers
- Invalidation strategy & opting out
- `fetch` cache options

---

## 🧱 The four caching layers

| Layer | Scope | Lives | Purpose |
|-------|-------|-------|---------|
| **Request Memoization** | One render pass | Server (memory) | Dedupe identical fetches while rendering |
| **Data Cache** | Across requests & users | Server (persistent) | Reuse fetched/computed data |
| **Full Route Cache** | Static routes | Server (build/ISR) | Serve prerendered HTML |
| **Router Cache** | One user's session | Client (memory) | Instant back/forward navigation |

> **Mental model:** memoization is per-render; the Data & Route caches persist; the Router Cache is client-side.

---

## 🔑 The big Next.js 16 shift: opt-in

In older Next.js, `fetch` was cached by default and it confused everyone. **In Next.js 16, rendering is dynamic/uncached by default** — you opt into caching explicitly with `use cache`.

---

## 💾 `use cache`

The headline API. Mark a **function, component, or route** as cacheable:

```tsx
// Cache an entire route
"use cache";

export default async function Page() {
  const data = await getExpensiveData();
  return <Dashboard data={data} />;
}
```

```tsx
// Cache a single function
async function getProducts() {
  "use cache";
  const res = await fetch("https://api.example.com/products");
  return res.json();
}
```

```tsx
// Cache a component's output
async function Sidebar() {
  "use cache";
  const links = await getNavLinks();
  return <nav>{/* … */}</nav>;
}
```

---

## ⏱️ `cacheLife` — how long / how stale

Control duration and staleness with named profiles (stable in Next 16 — no `unstable_` prefix):

```tsx
import { unstable_cacheLife as cacheLife } from "next/cache";

async function getData() {
  "use cache";
  cacheLife("hours"); // built-in profile: minutes | hours | days | weeks | max
  return fetch("...").then((r) => r.json());
}
```

Or a custom profile in `next.config.ts`:

```ts
// next.config.ts
export default {
  cacheLife: {
    biweekly: { stale: 3600, revalidate: 86400, expire: 1209600 },
  },
};
```

- **`stale`** — how long to serve without checking
- **`revalidate`** — how often to refresh in the background
- **`expire`** — hard maximum age

---

## 🏷️ `cacheTag` — targeted invalidation

Tag a cached entry so you can invalidate exactly it later:

```tsx
import { unstable_cacheTag as cacheTag } from "next/cache";

async function getPost(id: string) {
  "use cache";
  cacheTag(`post-${id}`, "posts");
  return db.post.findUnique({ where: { id } });
}
```

Then, after a mutation, blow away everything with that tag:

```tsx
import { revalidateTag } from "next/cache";
revalidateTag(`post-${id}`); // or revalidateTag("posts") for all posts
```

---

## 🧩 Cache Components & `dynamicIO`

- **Cache Components** — a composable model where cached and dynamic UI live together; the cached shell renders instantly and dynamic holes stream in (works hand-in-hand with **Partial Prerendering** → [Module 09](../09-rendering-strategies/)).
- **`dynamicIO`** — the config flag that enforces the modern model: I/O (fetches, DB) must be either cached (`use cache`) or explicitly dynamic. It draws a clear static/dynamic boundary.

```ts
// next.config.ts
export default { experimental: { dynamicIO: true } };
```

---

## 🔄 Revalidation

### On-demand by tag

```tsx
"use server";
import { revalidateTag } from "next/cache";

export async function publishPost(id: string) {
  await db.post.update({ where: { id }, data: { published: true } });
  revalidateTag(`post-${id}`); // refresh anything tagged this
}
```

### On-demand by path

```tsx
import { revalidatePath } from "next/cache";
revalidatePath("/blog");          // one route
revalidatePath("/blog/[slug]", "page"); // a dynamic route pattern
```

### Time-based

```tsx
const res = await fetch("https://...", { next: { revalidate: 60 } }); // every 60s
```

### `updateTag` & `refresh`

- **`updateTag`** — update a tagged entry's data in place.
- **`router.refresh()`** (client) — re-fetch server data for the current route without losing client state.

---

## 🔀 Static vs dynamic rendering triggers

A route becomes **dynamic** (rendered per request, not cached) when it uses request-time data:

- `cookies()`, `headers()`, `draftMode()`
- `searchParams`
- `connection()`
- Uncached `fetch` / DB calls (in the Next 16 model)

Everything else can be **static** (prerendered). Mixing both → use PPR.

---

## 🎚️ `fetch` cache options

```tsx
fetch(url, { cache: "force-cache" }); // opt into the Data Cache
fetch(url, { cache: "no-store" });    // never cache (always fresh)
fetch(url, { next: { revalidate: 60 } });      // time-based
fetch(url, { next: { tags: ["products"] } });  // tag for revalidateTag
```

### Opting out entirely

```tsx
export const dynamic = "force-dynamic"; // route-level: never cache this route
```

---

## 🧠 A caching strategy that works

1. **Start uncached** (the Next 16 default) — correct, just not optimal.
2. Add **`use cache`** to expensive, stable data (product lists, docs, marketing pages).
3. **Tag** cached entries with `cacheTag`.
4. **Invalidate** precisely with `revalidateTag` after mutations.
5. Set freshness with **`cacheLife`**.
6. Keep truly per-request data (user dashboards) **dynamic**.

> Cache aggressively where data is shared and stable; stay dynamic where data is personal and fresh.

---

**Next:** [08 · Mutations & Server Actions →](../08-mutations-server-actions/)
