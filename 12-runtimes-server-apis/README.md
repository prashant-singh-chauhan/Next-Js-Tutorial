# 12 · Runtimes & Server APIs

> Where your server code runs (Node vs Edge) and the built-in functions you'll reach for constantly.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Node.js vs Edge runtime; choosing per route
- `preferredRegion`
- Built-in functions: `cookies()`, `headers()`, `draftMode()`
- Control flow: `notFound()`, `redirect()`, `forbidden()`, `unauthorized()`, …
- `after()` — post-response work
- `connection()` — opt into dynamic
- `revalidatePath()` / `revalidateTag()`
- `userAgent()`, `ImageResponse`
- `NextRequest` / `NextResponse`

---

## 🏃 Node.js vs Edge runtime

| | **Node.js runtime** (default) | **Edge runtime** |
|---|---|---|
| APIs | Full Node.js (`fs`, crypto, native modules) | Web APIs only (subset) |
| Cold start | Slower | Near-instant |
| Location | Regional | Globally distributed |
| Use for | DB access, heavy libs, most work | Ultra-light, latency-sensitive checks |

Choose per route/handler:

```tsx
export const runtime = "nodejs"; // or "edge"
```

> In 2026 the **Node.js runtime is the default and recommended** choice for most routes. Reach for Edge only when you need global low-latency and your code fits the constraints. Middleware runs on Edge by default.

### `preferredRegion`

Pin where a route executes (reduce latency to your DB):

```tsx
export const preferredRegion = "iad1"; // or ["iad1", "sfo1"], or "auto"
```

---

## 🍪 Request data functions

All **async** in Next.js 16 — `await` them:

```tsx
import { cookies, headers, draftMode } from "next/headers";

const cookieStore = await cookies();
const session = cookieStore.get("session")?.value;
cookieStore.set("theme", "dark", { httpOnly: true }); // only in Actions/Handlers

const headerList = await headers();
const ua = headerList.get("user-agent");

const { isEnabled } = await draftMode(); // CMS preview toggle
```

> Using any of these makes a route **dynamic** ([Module 09](../09-rendering-strategies/)).

---

## 🧭 Server-side control flow

Call these to short-circuit rendering with the right response:

```tsx
import {
  notFound,
  redirect,
  permanentRedirect,
  forbidden,
  unauthorized,
} from "next/navigation";

if (!post) notFound();                 // → not-found.tsx (404)
if (!user) redirect("/login");         // → 307
if (moved) permanentRedirect("/new");  // → 308
if (!hasRole) forbidden();             // → forbidden.tsx (403)
if (!session) unauthorized();          // → unauthorized.tsx (401)
```

`forbidden()`/`unauthorized()` pair with `forbidden.tsx`/`unauthorized.tsx` files ([Module 23](../23-error-handling/)).

---

## ⏭️ `after()` — run work after the response

Do non-blocking work (logging, analytics, cache warming) **after** the response has streamed to the user:

```tsx
import { after } from "next/server";

export default async function Page() {
  after(async () => {
    await logAnalytics({ page: "/home" }); // doesn't delay the response
  });
  return <Home />;
}
```

Great for anything the user shouldn't wait on.

---

## 🔌 `connection()` — opt into dynamic rendering

Force a route to render at request time without reading cookies/headers (e.g. you need a fresh `Date.now()` or random value per request):

```tsx
import { connection } from "next/server";

export default async function Page() {
  await connection(); // waits for a real request → dynamic
  return <p>Rendered at {new Date().toISOString()}</p>;
}
```

---

## 🔄 Revalidation helpers

```tsx
import { revalidatePath, revalidateTag } from "next/cache";
revalidatePath("/blog");
revalidateTag("posts");
```

Covered in depth in [Module 07 · Caching](../07-caching/).

---

## 🕵️ `userAgent()`

Parse the UA header into a structured object:

```tsx
import { userAgent } from "next/server";

export function middleware(request: NextRequest) {
  const { device, browser, os, isBot } = userAgent(request);
  if (device.type === "mobile") { /* … */ }
}
```

---

## 🖼️ `ImageResponse` — generate images with JSX

Create dynamic OG images, badges, and social cards at the edge:

```tsx
import { ImageResponse } from "next/og";

export default function OG() {
  return new ImageResponse(
    (
      <div style={{ display: "flex", fontSize: 80, background: "#111", color: "#fff", width: "100%", height: "100%", alignItems: "center", justifyContent: "center" }}>
        Hello 👋
      </div>
    ),
    { width: 1200, height: 630 }
  );
}
```

More in [Module 17 · Metadata & SEO](../17-metadata-seo/).

---

## 🔧 `NextRequest` / `NextResponse`

The enhanced request/response objects used in Route Handlers and Middleware — with `cookies`, `nextUrl`, `geo`, and helper methods. See [Module 10](../10-route-handlers/) and [Module 11](../11-middleware/).

---

## ✅ Key takeaways

- **Node.js runtime** is the default and best choice for most routes; Edge is for ultra-light, global work.
- `cookies()`, `headers()`, `draftMode()` are **async** and make a route dynamic.
- Control flow: `notFound`, `redirect`, `forbidden`, `unauthorized`.
- `after()` runs work post-response; `connection()` opts into per-request rendering.
- `ImageResponse` generates images from JSX.

---

**Next:** [13 · Configuration →](../13-configuration/)
