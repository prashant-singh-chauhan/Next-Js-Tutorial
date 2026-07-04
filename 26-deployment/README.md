# 26 · Deployment & Operations

> Ship it. Vercel for zero-config, Docker for self-hosting, static export for CDNs — plus what you keep and give up on each.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Vercel (zero-config)
- Self-hosting (`output: 'standalone'`, Docker)
- Static export
- Other platforms (Netlify, Cloudflare, AWS, …)
- On/off-Vercel trade-offs
- CI/CD & secret management
- Caching/CDN config; cache handlers for self-hosting
- Monitoring (Web Vitals, errors, OpenTelemetry, logs)

---

## ▲ Vercel (zero-config)

The company behind Next.js. Push to Git → it deploys. You get, out of the box:

- **Preview deploys** per pull request
- **ISR & edge caching** managed automatically
- **Image optimization** as a service
- **Analytics & Speed Insights** (Web Vitals)
- **Server Actions, `after()`, PPR** fully supported

```bash
pnpm i -g vercel
vercel        # deploy a preview
vercel --prod # deploy to production
```

Best choice if you want to focus on the app, not infrastructure.

---

## 🐳 Self-hosting with `output: 'standalone'` + Docker

Run Next.js on your own infrastructure. `standalone` output bundles only what's needed:

```ts
// next.config.ts
export default { output: "standalone" };
```

```dockerfile
# Dockerfile (multi-stage, Node 20+)
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN corepack enable && pnpm install --frozen-lockfile

FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN corepack enable && pnpm build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
```

Put it behind a reverse proxy (Nginx/Caddy) for TLS. Configure trusted proxy headers so redirects and IP detection work ([Module 11](../11-middleware/)).

---

## 📤 Static export

For sites with no server needs (docs, landing pages):

```ts
export default { output: "export" };
```

```bash
next build   # → ./out (pure HTML/CSS/JS)
```

Deploy `./out` to any static host: GitHub Pages, S3+CloudFront, Cloudflare Pages, Netlify. **Gives up**: Server Actions, ISR, Route Handlers, dynamic rendering, image optimization API.

---

## 🌐 Other platforms

| Platform | Notes |
|----------|-------|
| **Netlify** | First-class Next adapter |
| **Cloudflare** | Via **OpenNext** — edge-first, global |
| **AWS** | **SST** or **Amplify** for full features |
| **Railway / Render / Fly.io** | Great for the Docker `standalone` image |

---

## ⚖️ On-Vercel vs off-Vercel trade-offs

**Works everywhere (self-host keeps):** Server Actions, ISR, `after()`, Turbopack builds, streaming, middleware.

**You manage yourself off-Vercel (give up the managed version):**

- **Image optimization** — provide `sharp`, or use an external image CDN
- **Edge ISR / global cache** — set up your own CDN + cache handler
- **Vercel Analytics / Speed Insights** — swap for your own RUM
- **Automatic edge distribution** — you choose regions

> Next.js is **not locked to Vercel** — everything runs self-hosted. You just take on the ops that Vercel otherwise handles.

---

## 🔄 CI/CD & secrets

```yaml
# .github/workflows/deploy.yml
name: Deploy
on: { push: { branches: [main] } }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm build
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
      # deploy step (push image / vercel / etc.)
```

- Keep **separate secrets per environment** (dev/preview/prod).
- Never commit `.env*` files with secrets.
- Inject secrets at build/runtime via the platform's secret store.

---

## 🗄️ Caching/CDN & cache handlers for self-hosting

- Put a **CDN** in front (Cloudflare, CloudFront) and respect `Cache-Control` headers.
- For **ISR across multiple instances**, configure a shared **cache handler** (Redis) so revalidation is consistent ([Module 25](../25-advanced-features/)):

```ts
export default { cacheHandler: require.resolve("./cache-handler.js"), cacheMaxMemorySize: 0 };
```

---

## 📊 Monitoring

Watch these in production:

- **Web Vitals** (LCP, INP, CLS) — Vercel Speed Insights, or `useReportWebVitals` → your analytics
- **Error tracking** — Sentry ([Module 23](../23-error-handling/))
- **Tracing** — OpenTelemetry via `instrumentation.ts` ([Module 25](../25-advanced-features/))
- **Logs** — structured server logs shipped to your log platform

```tsx
"use client";
import { useReportWebVitals } from "next/web-vitals";
export function WebVitals() {
  useReportWebVitals((metric) => sendToAnalytics(metric));
  return null;
}
```

---

## ✅ Key takeaways

- **Vercel** = zero-config with every feature; best default.
- **`output: 'standalone'` + Docker** = full self-hosting on any platform.
- **`output: 'export'`** = static sites on any CDN (with feature trade-offs).
- Off-Vercel you keep the framework features but manage images, CDN, and analytics.
- Separate secrets per environment; monitor Web Vitals, errors, and traces.

---

**Next:** [27 · Tooling & Developer Experience →](../27-tooling-dx/)
