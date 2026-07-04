# 25 · Advanced Features

> The power tools: MDX, draft mode, instrumentation/observability, `after()`, custom caching, PWA, multi-zone, and edge streaming.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- MDX (`@next/mdx`)
- Draft Mode / Preview
- `instrumentation.ts` & OpenTelemetry
- `instrumentation-client.ts`
- `after()`
- Custom cache handlers & ISR at scale
- PWA (manifest, service workers, offline)
- Multi-zone / micro-frontends
- Custom server (and why to avoid it)
- Edge functions & streaming at the edge

---

## 📝 MDX

Write content in Markdown with embedded React components:

```ts
// next.config.ts
import createMDX from "@next/mdx";
const withMDX = createMDX();
export default withMDX({ pageExtensions: ["ts", "tsx", "md", "mdx"] });
```

```tsx
// mdx-components.tsx (required at project root)
import type { MDXComponents } from "mdx/types";

export function useMDXComponents(components: MDXComponents): MDXComponents {
  return {
    h1: (props) => <h1 className="text-3xl font-bold" {...props} />,
    a: (props) => <a className="text-brand underline" {...props} />,
    ...components,
  };
}
```

```mdx
{/* app/blog/hello/page.mdx → /blog/hello */}
# Hello

<CustomChart data={...} />
```

Great for docs, blogs, and marketing content.

---

## 👀 Draft Mode / Preview

Let editors preview unpublished CMS content by bypassing the cache:

```ts
// app/api/draft/route.ts
import { draftMode } from "next/headers";
import { redirect } from "next/navigation";

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  // validate a secret token from your CMS here
  (await draftMode()).enable();
  redirect(searchParams.get("slug") ?? "/");
}
```

```tsx
// in a page — fetch draft vs published based on the flag
const { isEnabled } = await draftMode();
const post = await getPost(slug, { preview: isEnabled });
```

Disable with `(await draftMode()).disable()`.

---

## 🔭 `instrumentation.ts` & OpenTelemetry

Run code once when the server starts — perfect for observability setup:

```ts
// instrumentation.ts
export async function register() {
  if (process.env.NEXT_RUNTIME === "nodejs") {
    await import("./otel"); // initialize OpenTelemetry, tracing, etc.
  }
}

// capture request errors globally
export async function onRequestError(err, request, context) {
  await reportToService(err, { request, context });
}
```

Next.js has built-in OpenTelemetry support so traces flow to your APM (Datadog, Honeycomb, Grafana).

### `instrumentation-client.ts`

Runs on the client before hydration — for client-side analytics/telemetry setup and early error capture.

---

## ⏭️ `after()` — post-response work

Run non-blocking work after the response streams (logging, analytics, cache warming) without delaying the user:

```tsx
import { after } from "next/server";

export async function POST() {
  const result = await doWork();
  after(async () => {
    await analytics.track("work_done"); // user isn't blocked on this
  });
  return Response.json(result);
}
```

---

## 🗃️ Custom cache handlers & ISR at scale

When self-hosting across multiple instances, the default filesystem cache isn't shared. Plug in a **custom cache handler** (e.g. Redis) so all instances share ISR/Data Cache state:

```ts
// next.config.ts
export default {
  cacheHandler: require.resolve("./cache-handler.js"),
  cacheMaxMemorySize: 0, // disable in-memory when using an external store
};
```

The handler implements `get`/`set`/`revalidateTag`. Essential for ISR consistency at scale off-Vercel ([Module 26](../26-deployment/)).

---

## 📱 PWA — installable & offline

Add a **manifest** and a **service worker** to make the app installable and offline-capable:

```ts
// app/manifest.ts
import type { MetadataRoute } from "next";

export default function manifest(): MetadataRoute.Manifest {
  return {
    name: "My App",
    short_name: "App",
    start_url: "/",
    display: "standalone",
    background_color: "#ffffff",
    theme_color: "#4f46e5",
    icons: [{ src: "/icon-512.png", sizes: "512x512", type: "image/png" }],
  };
}
```

Register a service worker (in a client component/effect) for offline caching, or use a library like Serwist. Handle push notifications and offline fallbacks as needed.

---

## 🧩 Multi-zone / micro-frontends

Split a large site into independently deployed Next.js apps that appear as one, using `basePath` + `assetPrefix` and rewrites:

```ts
// main app routes /blog to a separate deployment
async rewrites() {
  return [{ source: "/blog/:path*", destination: "https://blog.example.com/blog/:path*" }];
}
```

Each team owns and ships their zone independently.

---

## 🖥️ Custom server (avoid it)

You *can* run Next inside a custom Node server (Express/Fastify), but you **lose Turbopack, ISR optimizations, and automatic scaling**. Prefer Route Handlers, Middleware, and `rewrites` instead. Only use a custom server for genuine edge cases (e.g. attaching a raw WebSocket server).

---

## 🌍 Edge functions & streaming at the edge

Run handlers/middleware on the **Edge runtime** for low global latency, and stream responses from the edge (AI apps, personalization). Remember the Edge constraints (Web APIs only, no Node built-ins) — see [Module 12](../12-runtimes-server-apis/).

---

## ✅ Key takeaways

- **MDX** for content; **Draft Mode** for CMS previews.
- **`instrumentation.ts`** wires up OpenTelemetry & global error capture.
- **`after()`** runs work without blocking the response.
- **Custom cache handlers** (Redis) make ISR consistent when self-hosting at scale.
- **PWA**, **multi-zone**, and **edge streaming** unlock advanced architectures — avoid custom servers.

---

**Next:** [26 · Deployment & Operations →](../26-deployment/)
