# 06 · Data Fetching

> In Next.js 16 you fetch data **on the server, in the component that needs it** — no `useEffect`, no loading spaghetti.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Fetching in async Server Components
- Request Memoization
- Parallel vs sequential fetching & waterfalls
- The preload pattern
- Client-side fetching (TanStack Query / SWR)
- Streaming with Suspense & `loading.tsx`
- Route Handlers vs direct fetching; typing responses
- Third-party sources, CMS, ISR-backed content

---

## 🖥️ Fetch in async Server Components

The default and best way. Just `await` in the component:

```tsx
// app/products/page.tsx
export default async function Products() {
  const res = await fetch("https://api.example.com/products");
  const products: Product[] = await res.json();

  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

Or call your database directly — no API layer needed:

```tsx
import { db } from "@/lib/db";

export default async function Page() {
  const posts = await db.post.findMany();
  return <PostList posts={posts} />;
}
```

---

## ♻️ Request Memoization

Within a **single render pass**, identical `fetch` calls are **deduplicated** automatically. Call the same fetch in a layout and a page — it runs once:

```tsx
// This helper can be called from multiple components; fetch runs once per request
async function getUser(id: string) {
  const res = await fetch(`https://api.example.com/users/${id}`);
  return res.json();
}
```

For non-`fetch` data (e.g. an ORM call), wrap it in React's `cache()` to get the same dedupe:

```tsx
import { cache } from "react";
export const getUser = cache(async (id: string) => db.user.findUnique({ where: { id } }));
```

---

## ⚡ Parallel vs sequential fetching

**Sequential** (a waterfall — slow, each waits for the last):

```tsx
const user = await getUser(id);          // waits
const posts = await getPosts(user.id);   // then waits again
```

**Parallel** (kick both off, then await together — fast):

```tsx
const userPromise = getUser(id);
const postsPromise = getPosts(id);
const [user, posts] = await Promise.all([userPromise, postsPromise]);
```

> Rule: if two fetches don't depend on each other, run them in parallel. Avoid client→server waterfalls by fetching on the server.

---

## 🚀 The preload pattern

Start fetching data **before** you need it, so it's ready when the component renders:

```tsx
// lib/data.ts
import { cache } from "react";

export const getItem = cache(async (id: string) => {
  const res = await fetch(`https://api.example.com/items/${id}`);
  return res.json();
});

export const preload = (id: string) => {
  void getItem(id); // fire and forget — warms the cache
};
```

```tsx
// component
preload(id);          // kick off early
const otherData = await getSomethingElse();
const item = await getItem(id); // already in flight → resolves fast
```

---

## 🌐 Client-side fetching (when you need it)

For **interactive** data that changes based on user actions (polling, infinite scroll, live filters), fetch on the client with **TanStack Query** or **SWR**:

```tsx
"use client";
import { useQuery } from "@tanstack/react-query";

function Notifications() {
  const { data, isLoading } = useQuery({
    queryKey: ["notifications"],
    queryFn: () => fetch("/api/notifications").then((r) => r.json()),
    refetchInterval: 5000, // poll every 5s
  });

  if (isLoading) return <p>Loading…</p>;
  return <span>{data.count} new</span>;
}
```

> Default to server fetching. Reach for TanStack Query/SWR for **interactive, client-driven** data.

---

## 🌊 Streaming with Suspense

Wrap slow parts in `<Suspense>` so fast content shows immediately while slow content streams in:

```tsx
import { Suspense } from "react";

export default function Page() {
  return (
    <>
      <Header />
      <Suspense fallback={<p>Loading feed…</p>}>
        <SlowFeed />
      </Suspense>
    </>
  );
}
```

A `loading.tsx` file is **automatic Suspense** for a whole route segment:

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return <Skeleton />;
}
```

---

## 🔀 Route Handlers vs direct fetching

- **Direct fetching / DB calls in Server Components** → the default. No API needed for your own data.
- **Route Handlers (`route.ts`)** → when you need a **public HTTP endpoint** (mobile clients, webhooks, third parties, client-side polling). See [Module 10](../10-route-handlers/).

Don't create an internal API route just to call it from your own Server Component — fetch the data directly.

### Typing responses

```ts
type Product = { id: string; name: string; price: number };

const res = await fetch("https://api.example.com/products");
const products = (await res.json()) as Product[];
```

For real safety, validate with **Zod** at the boundary:

```ts
import { z } from "zod";
const ProductSchema = z.object({ id: z.string(), name: z.string(), price: z.number() });
const products = z.array(ProductSchema).parse(await res.json());
```

---

## 📰 Third-party data & CMS

- Fetch from any CMS (Sanity, Contentful, Payload, WordPress) the same way — `await fetch()` or their SDK in a Server Component.
- Pair with **ISR** (`revalidate`) or **`use cache`** + `cacheTag` so content updates without a rebuild → [Module 07](../07-caching/).

```tsx
const res = await fetch("https://cms.example.com/posts", {
  next: { revalidate: 3600 }, // refresh at most once an hour
});
```

---

## ✅ Key takeaways

- Fetch on the **server**, in the component that needs the data.
- Identical fetches are **memoized** per render; use `cache()` for non-fetch calls.
- Parallelize independent fetches with `Promise.all`.
- Stream slow UI with `<Suspense>` / `loading.tsx`.
- Use TanStack Query/SWR only for interactive client data.

---

**Next:** [07 · Caching (the Next.js 16 model) →](../07-caching/)
