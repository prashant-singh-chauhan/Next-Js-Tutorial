# 17 · Metadata & SEO

> Next.js has a first-class Metadata API — static or dynamic, plus file-based OG images, sitemaps, and structured data.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- The Metadata API (static export)
- `generateMetadata` (dynamic)
- Titles, Open Graph, Twitter, canonical, robots
- Metadata files (OG image, icon, sitemap, robots, manifest)
- `ImageResponse` for OG images
- Structured data (JSON-LD)
- `generateSitemaps`, internationalized metadata, hreflang

---

## 🏷️ Static metadata

Export a `metadata` object from any `page.tsx` or `layout.tsx`:

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Home",
  description: "The best app in 2026",
  keywords: ["next.js", "react"],
  openGraph: {
    title: "Home",
    description: "The best app in 2026",
    url: "https://example.com",
    images: ["/og.png"],
  },
  twitter: { card: "summary_large_image" },
};
```

Layout metadata is **merged** down into pages.

---

## 🔄 Dynamic metadata with `generateMetadata`

Fetch data to build metadata per route (async, deduped with your page's data fetch):

```tsx
import type { Metadata } from "next";

export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>;
}): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);

  return {
    title: post.title,
    description: post.excerpt,
    openGraph: { images: [post.coverImage] },
    alternates: { canonical: `https://example.com/blog/${slug}` },
  };
}
```

---

## 📑 Titles, OG, Twitter, canonical, robots

**Title templates** — set a pattern once in the layout:

```tsx
export const metadata: Metadata = {
  title: {
    template: "%s | My Site", // page title fills %s
    default: "My Site",
  },
};
```

**Canonical & robots:**

```tsx
export const metadata: Metadata = {
  alternates: { canonical: "https://example.com/page" },
  robots: { index: true, follow: true, googleBot: { "max-image-preview": "large" } },
};
```

---

## 🗂️ Metadata files

Drop these in `app/` and Next wires up the tags/routes ([Module 03](../03-file-conventions/)):

| File | Output |
|------|--------|
| `icon.png`, `apple-icon.png`, `favicon.ico` | Favicons |
| `opengraph-image.(png\|tsx)` | OG image |
| `twitter-image.(png\|tsx)` | Twitter card |
| `sitemap.ts` | `/sitemap.xml` |
| `robots.ts` | `/robots.txt` |
| `manifest.ts` | PWA manifest |

**`sitemap.ts`:**

```ts
import type { MetadataRoute } from "next";

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await getPosts();
  return [
    { url: "https://example.com", lastModified: new Date(), priority: 1 },
    ...posts.map((p) => ({
      url: `https://example.com/blog/${p.slug}`,
      lastModified: p.updatedAt,
    })),
  ];
}
```

**`robots.ts`:**

```ts
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: { userAgent: "*", allow: "/", disallow: "/admin" },
    sitemap: "https://example.com/sitemap.xml",
  };
}
```

---

## 🖼️ `ImageResponse` — OG images from JSX

Generate branded social images dynamically:

```tsx
// app/blog/[slug]/opengraph-image.tsx
import { ImageResponse } from "next/og";

export const size = { width: 1200, height: 630 };
export const contentType = "image/png";

export default async function Image({ params }: { params: { slug: string } }) {
  const post = await getPost(params.slug);
  return new ImageResponse(
    (
      <div style={{ display: "flex", flexDirection: "column", width: "100%", height: "100%", background: "#0f172a", color: "white", padding: 60, justifyContent: "center" }}>
        <div style={{ fontSize: 64, fontWeight: 700 }}>{post.title}</div>
        <div style={{ fontSize: 32, opacity: 0.7 }}>example.com</div>
      </div>
    ),
    size
  );
}
```

---

## 📊 Structured data (JSON-LD)

Add rich results by embedding JSON-LD (render it as a script in the component):

```tsx
export default async function Product({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await getProduct(id);

  const jsonLd = {
    "@context": "https://schema.org",
    "@type": "Product",
    name: product.name,
    offers: { "@type": "Offer", price: product.price, priceCurrency: "USD" },
  };

  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
      />
      <h1>{product.name}</h1>
    </>
  );
}
```

---

## 🌐 Large sites & i18n

**`generateSitemaps`** — split huge sitemaps into chunks:

```ts
export async function generateSitemaps() {
  return [{ id: 0 }, { id: 1 }]; // /sitemap/0.xml, /sitemap/1.xml
}
```

**Internationalized metadata** — set `alternates.languages` (hreflang) so search engines serve the right locale:

```tsx
export const metadata: Metadata = {
  alternates: {
    canonical: "https://example.com/en/page",
    languages: {
      "en-US": "https://example.com/en/page",
      "fr-FR": "https://example.com/fr/page",
    },
  },
};
```

Pair with [Module 21 · i18n](../21-internationalization/).

---

## ✅ Key takeaways

- Export `metadata` (static) or `generateMetadata` (dynamic) from pages/layouts.
- Use **title templates** and set canonical + robots.
- File-based `sitemap.ts`, `robots.ts`, `manifest.ts`, and OG images just work.
- Generate branded OG images with **`ImageResponse`**.
- Add **JSON-LD** for rich results; **hreflang** for i18n.

---

**Next:** [18 · Authentication & Authorization →](../18-authentication/)
