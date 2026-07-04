# 16 · Optimization

> Next.js ships built-in components that make images, fonts, scripts, and bundles fast by default — plus the React Compiler for automatic memoization.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- `next/image`
- `next/font`
- `next/script`
- `next/dynamic`
- Lazy loading & code splitting
- `optimizePackageImports`, tree-shaking, bundle analysis
- Prefetching & navigation performance
- React Compiler

---

## 🖼️ `next/image`

Automatic image optimization: modern formats, responsive sizes, lazy loading, and no layout shift.

```tsx
import Image from "next/image";

// Local import → width/height inferred, blur placeholder available
import hero from "@/public/hero.jpg";
<Image src={hero} alt="Hero" placeholder="blur" priority />;

// Remote → provide dimensions and allowlist the host in next.config
<Image
  src="https://images.example.com/p.jpg"
  alt="Product"
  width={800}
  height={600}
  sizes="(max-width: 768px) 100vw, 50vw"
/>;
```

Key props:

- **`priority`** — preload above-the-fold images (LCP boost)
- **`sizes`** — tell the browser how big the image renders responsively
- **`placeholder="blur"`** — blur-up while loading
- **`fill`** — fill a positioned parent (with `object-cover`)

Remote hosts must be allowed via `images.remotePatterns` ([Module 13](../13-configuration/)).

---

## 🔤 `next/font`

Self-host Google or local fonts with **zero layout shift** and no external request:

```tsx
// app/layout.tsx
import { Inter } from "next/font/google";

const inter = Inter({ subsets: ["latin"], display: "swap", variable: "--font-inter" });

export default function RootLayout({ children }) {
  return (
    <html className={inter.variable}>
      <body>{children}</body>
    </html>
  );
}
```

Local fonts:

```tsx
import localFont from "next/font/local";
const myFont = localFont({ src: "./MyFont.woff2" });
```

Fonts are downloaded at build time, self-hosted, and subsetted — fast and privacy-friendly.

---

## 📜 `next/script`

Load third-party scripts with a strategy so they don't block rendering:

```tsx
import Script from "next/script";

<Script src="https://analytics.example.com/s.js" strategy="afterInteractive" />;
```

| Strategy | When it loads |
|----------|---------------|
| `beforeInteractive` | Before hydration (critical, rare) |
| `afterInteractive` | After hydration (default — analytics) |
| `lazyOnload` | During idle time (chat widgets) |
| `worker` | Off the main thread (experimental, Partytown) |

---

## 🧩 `next/dynamic` — lazy loading

Code-split heavy or below-the-fold components so they don't bloat the initial bundle:

```tsx
import dynamic from "next/dynamic";

const Chart = dynamic(() => import("@/components/chart"), {
  loading: () => <p>Loading chart…</p>,
});

// Client-only (skip SSR) — only inside Client Components
const Map = dynamic(() => import("@/components/map"), { ssr: false });
```

---

## ✂️ Lazy loading & code splitting

Next.js **automatically splits code per route** — each page only ships what it needs. `next/dynamic` and `React.lazy` let you split *within* a route. The result: users download only the JS for what they actually see.

---

## 📦 Bundle optimization

**`optimizePackageImports`** — tree-shake large libraries (icon sets, utility kits) so only used exports ship:

```ts
// next.config.ts
export default {
  experimental: { optimizePackageImports: ["lucide-react", "date-fns"] },
};
```

**Bundle analysis** — see what's actually in your bundles:

```bash
pnpm add -D @next/bundle-analyzer
ANALYZE=true pnpm build
```

Import only what you use (tree-shaking works best with named imports):

```ts
import { format } from "date-fns";       // ✅ tree-shakeable
// import _ from "lodash";               // ❌ pulls everything → use lodash-es/specific fns
```

---

## 🚀 Prefetching & navigation performance

- `<Link>` **prefetches** routes as they enter the viewport → instant navigation.
- Next 16 uses **incremental prefetching** — it fetches only what changed, reducing data transfer.
- Layouts are deduplicated and cached client-side (Router Cache) for instant back/forward.

You get most of this for free just by using `<Link>` ([Module 04](../04-routing/)).

---

## 🧠 React Compiler

The **React Compiler** (stable, opt-in) automatically memoizes components and values — so you can stop hand-writing `useMemo`, `useCallback`, and `React.memo` in most cases:

```ts
// next.config.ts
export default { reactCompiler: true }; // or experimental.reactCompiler in some versions
```

Write straightforward components; the compiler handles re-render optimization. Fewer bugs, less boilerplate.

---

## ✅ Key takeaways

- Use `next/image` and `next/font` — they fix LCP and layout shift for free.
- Load third-party JS with `next/script` strategies, not raw `<script>`.
- Code-split heavy/optional UI with `next/dynamic`.
- Analyze bundles and use `optimizePackageImports` for big libraries.
- Turn on the **React Compiler** to auto-memoize.

---

**Next:** [17 · Metadata & SEO →](../17-metadata-seo/)
