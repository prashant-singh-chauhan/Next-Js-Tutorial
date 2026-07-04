# 13 · Configuration (`next.config.ts`)

> One file tunes the whole framework: images, redirects, headers, experimental features, and build behavior.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- `images` config
- `redirects`, `rewrites`, `headers`
- `env`, `basePath`, `assetPrefix`, `trailingSlash`
- `output: 'standalone' | 'export'`
- `transpilePackages`, `serverExternalPackages`
- `experimental` flags & `reactCompiler`
- `turbopack` / `webpack`
- `logging`, `typedRoutes`, `poweredByHeader`
- MDX & bundle analyzer

---

## 📄 The file

TypeScript config with full type-checking and autocomplete:

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  // options go here
};

export default nextConfig;
```

---

## 🖼️ `images`

Control the built-in image optimizer:

```ts
const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      { protocol: "https", hostname: "images.example.com", pathname: "/**" },
      { protocol: "https", hostname: "**.cloudinary.com" },
    ],
    formats: ["image/avif", "image/webp"], // modern formats
    deviceSizes: [640, 750, 828, 1080, 1200, 1920],
    imageSizes: [16, 32, 48, 64, 96, 128, 256],
    // loader: "custom", loaderFile: "./my-loader.ts",
  },
};
```

`remotePatterns` is required to allow external image hosts. More in [Module 16](../16-optimization/).

---

## 🔀 `redirects`, `rewrites`, `headers`

```ts
const nextConfig: NextConfig = {
  async redirects() {
    return [
      { source: "/old", destination: "/new", permanent: true },
      { source: "/blog/:slug", destination: "/posts/:slug", permanent: false },
    ];
  },
  async rewrites() {
    return [{ source: "/proxy/:path*", destination: "https://api.example.com/:path*" }];
  },
  async headers() {
    return [
      {
        source: "/(.*)",
        headers: [
          { key: "X-Frame-Options", value: "DENY" },
          { key: "X-Content-Type-Options", value: "nosniff" },
        ],
      },
    ];
  },
};
```

- **redirect** — changes the URL (301/302)
- **rewrite** — keeps the URL, serves another destination (proxy)
- **headers** — attach headers to matched responses

---

## 🌐 `env`, `basePath`, `assetPrefix`, `trailingSlash`

```ts
const nextConfig: NextConfig = {
  env: { CUSTOM_KEY: "value" },   // inline at build time (prefer .env for secrets)
  basePath: "/docs",             // serve the app under /docs
  assetPrefix: "https://cdn.example.com", // load static assets from a CDN
  trailingSlash: true,           // /about/ instead of /about
};
```

---

## 📦 `output`

```ts
// Self-hosting: minimal standalone server bundle (great for Docker)
const nextConfig: NextConfig = { output: "standalone" };

// Fully static export (no Node server)
const staticConfig: NextConfig = { output: "export" };
```

See [Module 26 · Deployment](../26-deployment/).

---

## 🔧 `transpilePackages` & `serverExternalPackages`

```ts
const nextConfig: NextConfig = {
  transpilePackages: ["ui-lib"],          // transpile untranspiled npm packages
  serverExternalPackages: ["sharp", "pdfkit"], // keep native deps external to the server bundle
};
```

---

## 🧪 `experimental` & React Compiler

```ts
const nextConfig: NextConfig = {
  experimental: {
    ppr: "incremental",   // Partial Prerendering
    dynamicIO: true,      // enforce the modern caching model
    reactCompiler: true,  // auto-memoization (also top-level in newer versions)
  },
};
```

**React Compiler** (stable, opt-in) automatically memoizes components so you rarely need `useMemo`/`useCallback` → [Module 16](../16-optimization/).

---

## ⚡ `turbopack` / `webpack`

Turbopack is the default. Configure it:

```ts
const nextConfig: NextConfig = {
  turbopack: {
    rules: {
      "*.svg": { loaders: ["@svgr/webpack"], as: "*.js" },
    },
  },
};
```

Webpack customization is the **legacy** path — only for edge cases Turbopack doesn't cover yet:

```ts
const nextConfig: NextConfig = {
  webpack(config) {
    // custom loaders/plugins
    return config;
  },
};
```

---

## 🪵 `logging`, `typedRoutes`, `poweredByHeader`

```ts
const nextConfig: NextConfig = {
  logging: { fetches: { fullUrl: true } }, // log fetch URLs in dev
  typedRoutes: true,     // statically typed <Link href> → Module 14
  poweredByHeader: false, // remove the X-Powered-By header (security hygiene)
};
```

---

## 📝 MDX & bundle analyzer

**MDX** — wrap the config to render `.mdx` as pages/content:

```ts
import createMDX from "@next/mdx";

const withMDX = createMDX();
const nextConfig: NextConfig = {
  pageExtensions: ["ts", "tsx", "md", "mdx"],
};
export default withMDX(nextConfig);
```

**Bundle analyzer** — visualize what's in your bundles:

```ts
import withBundleAnalyzer from "@next/bundle-analyzer";
const analyze = withBundleAnalyzer({ enabled: process.env.ANALYZE === "true" });
export default analyze(nextConfig);
```

```bash
ANALYZE=true pnpm build
```

More in [Module 25 (MDX)](../25-advanced-features/) and [Module 16 (analysis)](../16-optimization/).

---

## ✅ Key takeaways

- `next.config.ts` is typed — lean on autocomplete.
- `remotePatterns` unlocks external images.
- `redirects`/`rewrites`/`headers` are async functions returning arrays.
- `output: 'standalone' | 'export'` shapes deployment.
- Turn on `ppr`, `dynamicIO`, `reactCompiler`, `typedRoutes` for the modern stack.

---

**Next:** [14 · TypeScript in Next.js →](../14-typescript/)
