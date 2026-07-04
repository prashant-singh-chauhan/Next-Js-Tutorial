# 09 · Rendering Strategies

> Static, dynamic, incremental, streaming, and partial — how and *when* your pages turn into HTML.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Static Rendering (SSG)
- Dynamic Rendering (SSR)
- Incremental Static Regeneration (ISR)
- Streaming SSR
- Partial Prerendering (PPR)
- Route segment config
- Choosing a per-route strategy
- Static export

---

## 🧊 Static Rendering (SSG)

**The default.** Pages are rendered to HTML **at build time** and served from cache/CDN. Fast, cheap, great for content that's the same for everyone.

```tsx
// Static by default — no dynamic APIs used
export default async function Page() {
  const posts = await getPosts(); // cached data
  return <PostList posts={posts} />;
}
```

Use for: marketing pages, blogs, docs, product listings.

---

## ⚡ Dynamic Rendering (SSR)

Rendered **on every request**. Triggered automatically when a route uses request-time data:

- `cookies()`, `headers()`, `draftMode()`
- `searchParams`
- `connection()`
- uncached fetch/DB calls

```tsx
import { cookies } from "next/headers";

export default async function Dashboard() {
  const theme = (await cookies()).get("theme")?.value; // → dynamic
  return <Panel theme={theme} />;
}
```

Or force it:

```tsx
export const dynamic = "force-dynamic";
```

Use for: personalized dashboards, per-user data, anything request-specific.

---

## 🔁 Incremental Static Regeneration (ISR)

Static speed **plus** periodic freshness. Serve a cached page, regenerate it in the background on a schedule or on-demand:

```tsx
// Time-based: regenerate at most every 60s
export const revalidate = 60;

// or per-fetch
const data = await fetch(url, { next: { revalidate: 3600 } });
```

**On-demand ISR** — regenerate exactly when data changes:

```tsx
"use server";
import { revalidatePath, revalidateTag } from "next/cache";
revalidatePath("/blog/[slug]", "page");
revalidateTag("posts");
```

Use for: large content sites, e-commerce catalogs, CMS-backed pages.

---

## 🌊 Streaming SSR

Send HTML to the browser **in chunks** as it becomes ready, instead of waiting for the whole page. Powered by `<Suspense>` boundaries:

```tsx
import { Suspense } from "react";

export default function Page() {
  return (
    <>
      <Header />                              {/* sent immediately */}
      <Suspense fallback={<Skeleton />}>
        <SlowRecommendations />               {/* streams in when ready */}
      </Suspense>
    </>
  );
}
```

Users see meaningful content sooner (better perceived performance & Core Web Vitals). A `loading.tsx` wraps a whole segment in streaming automatically.

---

## 🧩 Partial Prerendering (PPR)

The best of both worlds: a **static shell** is prerendered and served instantly, while **dynamic holes** stream in per request — all in a single page, single request.

```tsx
// next.config.ts
export default { experimental: { ppr: "incremental" } };
```

```tsx
// app/product/[id]/page.tsx
export const experimental_ppr = true;

export default function Product() {
  return (
    <>
      <StaticHeader />                        {/* prerendered shell */}
      <Suspense fallback={<PriceSkeleton />}>
        <LivePrice />                         {/* dynamic hole — per request */}
      </Suspense>
    </>
  );
}
```

PPR pairs with **Cache Components** ([Module 07](../07-caching/)) and is the direction Next.js is heading: static-fast pages that still contain personalized, always-fresh regions.

---

## 🎛️ Route segment config

Per-route knobs exported from a `layout.tsx` / `page.tsx` / `route.ts`:

| Export | Values | Purpose |
|--------|--------|---------|
| `dynamic` | `"auto"` \| `"force-dynamic"` \| `"error"` \| `"force-static"` | Rendering mode |
| `revalidate` | `false` \| `0` \| `number` | ISR interval (seconds) |
| `dynamicParams` | `true` \| `false` | Allow params not pre-built |
| `fetchCache` | `"auto"` \| `"force-cache"` \| `"force-no-store"` … | Default fetch caching |
| `runtime` | `"nodejs"` \| `"edge"` | Execution runtime |
| `preferredRegion` | `"auto"` \| region(s) | Where to run |
| `maxDuration` | `number` | Max execution seconds |

```tsx
export const dynamic = "force-static";
export const revalidate = 3600;
export const runtime = "nodejs";
```

---

## 🧭 Choosing a strategy

| Data characteristic | Strategy |
|---------------------|----------|
| Same for everyone, rarely changes | **Static (SSG)** |
| Same for everyone, changes periodically | **ISR** |
| Per-user / per-request | **Dynamic (SSR)** |
| Mostly static + a few dynamic bits | **PPR** |
| Slow data you can stream | **Streaming** + Suspense |

Decide **per route** based on data freshness and traffic. Static where you can, dynamic where you must, PPR to blend them.

---

## 📤 Static export

Output a fully static site (HTML/CSS/JS) deployable to any static host or CDN — no Node server:

```ts
// next.config.ts
export default { output: "export" };
```

```bash
next build   # emits ./out
```

Trade-offs: **no** Server Actions, ISR, Route Handlers, or dynamic rendering. Great for docs/landing pages hosted on GitHub Pages, S3, Cloudflare Pages, etc. More in [Module 26](../26-deployment/).

---

## ✅ Key takeaways

- Static is the default; dynamic APIs opt a route into per-request rendering.
- ISR = static speed + scheduled/on-demand freshness.
- Streaming shows fast content first; Suspense marks the slow parts.
- **PPR** blends a static shell with dynamic holes — the modern default direction.
- Tune behavior with route segment config exports.

---

**Next:** [10 · Route Handlers (APIs) →](../10-route-handlers/)
