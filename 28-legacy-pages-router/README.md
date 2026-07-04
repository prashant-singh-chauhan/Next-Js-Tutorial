# 28 · Legacy: Pages Router & Deprecated APIs

> ⚠️ **Read-only.** For **maintaining** pre–App-Router codebases. **Don't use this for new projects** — use the App Router (Modules 03–20).

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Pages Router structure & special files
- Data fetching: `getServerSideProps`, `getStaticProps`, `getStaticPaths`, `getInitialProps`
- API Routes (`pages/api/*`)
- `next/head`
- `next/legacy/image`
- Pages Router i18n routing
- `next/router` vs `next/navigation`
- Custom `_app` / `_document`
- Webpack config & older bundler flags
- `next export`

---

## 📁 Pages Router structure

Before the App Router, routing lived in `pages/`. Each file = a route:

```
pages/
├─ index.tsx          →  /
├─ about.tsx          →  /about
├─ blog/[slug].tsx    →  /blog/:slug
├─ _app.tsx           # wraps every page (global layout/providers)
├─ _document.tsx      # customize <html>/<body>
├─ _error.tsx         # custom error page
├─ 404.tsx            # custom 404
└─ 500.tsx            # custom 500
```

| App Router equivalent | Pages Router |
|-----------------------|--------------|
| `app/layout.tsx` | `_app.tsx` + `_document.tsx` |
| `error.tsx` | `_error.tsx` |
| `not-found.tsx` | `404.tsx` |

---

## 📥 Data fetching (the old model)

Data was fetched in special exported functions, not in the component:

### `getServerSideProps` (SSR — per request)

```tsx
export async function getServerSideProps(context) {
  const data = await fetchData();
  return { props: { data } };
}
export default function Page({ data }) {
  return <div>{data.title}</div>;
}
```
**App Router equivalent:** just `await` in an async Server Component.

### `getStaticProps` (SSG — build time)

```tsx
export async function getStaticProps() {
  const data = await fetchData();
  return { props: { data }, revalidate: 60 }; // ISR
}
```
**App Router equivalent:** static rendering + `revalidate` / `use cache`.

### `getStaticPaths` (dynamic SSG)

```tsx
export async function getStaticPaths() {
  return { paths: [{ params: { slug: "hello" } }], fallback: "blocking" };
}
```
**App Router equivalent:** `generateStaticParams` + `dynamicParams`.

### `getInitialProps` (oldest, avoid)

Runs on both server and client; disables automatic static optimization. Legacy — don't use.

---

## 🔌 API Routes (`pages/api/*`)

The Pages Router equivalent of Route Handlers — a single handler per file:

```ts
// pages/api/hello.ts
import type { NextApiRequest, NextApiResponse } from "next";

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method === "POST") {
    return res.status(201).json({ created: true });
  }
  res.status(200).json({ message: "Hello" });
}
```
**App Router equivalent:** `route.ts` with `GET`/`POST` exports and Web `Request`/`Response` ([Module 10](../10-route-handlers/)).

---

## 🏷️ `next/head`

Metadata was set with a component instead of the Metadata API:

```tsx
import Head from "next/head";

<Head>
  <title>My Page</title>
  <meta name="description" content="…" />
</Head>;
```
**App Router equivalent:** the `metadata` export / `generateMetadata` ([Module 17](../17-metadata-seo/)).

---

## 🖼️ `next/legacy/image`

The older Image component with different layout behavior (`layout="fill"` etc.). New code uses `next/image` ([Module 16](../16-optimization/)).

---

## 🌐 Pages Router i18n (built-in)

Unlike the App Router, the Pages Router had **built-in i18n routing** via config:

```ts
// next.config.js
module.exports = { i18n: { locales: ["en", "fr"], defaultLocale: "en" } };
```

This does **not** exist in the App Router — there you build it with `[lang]` + middleware ([Module 21](../21-internationalization/)).

---

## 🧭 `next/router` vs `next/navigation`

Different hooks in each router:

```tsx
// Pages Router
import { useRouter } from "next/router";
const router = useRouter();
router.query.slug; // params + query combined

// App Router
import { useRouter, useParams, useSearchParams } from "next/navigation";
```

The `next/router` `useRouter` is **not** the same as `next/navigation`'s — don't mix them.

---

## 🧩 Custom `_app` / `_document`

Where global providers and CSS-in-JS registries lived:

```tsx
// pages/_app.tsx
export default function App({ Component, pageProps }) {
  return <ThemeProvider><Component {...pageProps} /></ThemeProvider>;
}
```

```tsx
// pages/_document.tsx — customize the HTML shell / inject styles
import { Html, Head, Main, NextScript } from "next/document";
export default function Document() {
  return (
    <Html><Head /><body><Main /><NextScript /></body></Html>
  );
}
```
**App Router equivalent:** the root `app/layout.tsx` + a `"use client"` providers wrapper ([Module 05](../05-server-client-components/)).

---

## 🔧 Webpack config & `next export`

- **Webpack customization** was the norm; Turbopack is now the default bundler ([Module 27](../27-tooling-dx/)).
- **Create Next App** older flags let you pick Webpack/older bundlers.
- **`next export`** command produced a static site — **replaced by** `output: 'export'` in the config ([Module 26](../26-deployment/)).

---

## 🔀 Migration cheat sheet

| Pages Router | → App Router |
|--------------|--------------|
| `getServerSideProps` | async Server Component |
| `getStaticProps` | static render + `revalidate` / `use cache` |
| `getStaticPaths` | `generateStaticParams` |
| `pages/api/*` | `app/**/route.ts` |
| `next/head` | `metadata` / `generateMetadata` |
| `_app` + `_document` | `app/layout.tsx` + providers |
| `next/router` | `next/navigation` |
| built-in i18n | `[lang]` + middleware |
| `next export` | `output: 'export'` |

Use **`@next/codemod`** to automate much of this ([Module 27](../27-tooling-dx/)).

---

## ✅ Key takeaways

- The Pages Router is in **maintenance** — no new features. Learn it only to maintain old code.
- Data fetching moved from `getX` functions **into** async Server Components.
- `pages/api` → `route.ts`; `next/head` → Metadata API; `_app`/`_document` → `layout.tsx`.
- For new projects, use the App Router throughout (Modules 03–20).

---

[← Back to all modules](../README.md) · 🎉 **You've reached the end of the course!**
