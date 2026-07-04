# 21 · Internationalization (i18n)

> The App Router has **no built-in i18n routing** — you build it with a `[lang]` segment + middleware. Here's the modern pattern.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- App Router i18n with `[lang]` + middleware
- Locale detection & redirection
- Libraries: `next-intl`, `next-i18next`, Lingui, FormatJS
- Localized routing, metadata & static generation per locale
- RTL support & `Intl` formatting

---

## 🌍 The core pattern: `[lang]` dynamic segment

Wrap your app in a locale segment so every route is locale-aware:

```
app/
└─ [lang]/
   ├─ layout.tsx
   ├─ page.tsx          → /en, /fr, /es
   └─ about/page.tsx    → /en/about, /fr/about
```

```tsx
// app/[lang]/page.tsx
export default async function Page({
  params,
}: {
  params: Promise<{ lang: string }>;
}) {
  const { lang } = await params;
  const dict = await getDictionary(lang);
  return <h1>{dict.home.title}</h1>;
}
```

Pre-generate locales at build:

```tsx
export function generateStaticParams() {
  return [{ lang: "en" }, { lang: "fr" }, { lang: "es" }];
}
```

---

## 🧭 Locale detection & redirection in middleware

Redirect `/` to the user's best-guess locale based on the `Accept-Language` header:

```ts
// middleware.ts
import { NextRequest, NextResponse } from "next/server";
import { match } from "@formatjs/intl-localematcher";
import Negotiator from "negotiator";

const locales = ["en", "fr", "es"];
const defaultLocale = "en";

function getLocale(request: NextRequest) {
  const headers = { "accept-language": request.headers.get("accept-language") ?? "" };
  const languages = new Negotiator({ headers }).languages();
  return match(languages, locales, defaultLocale);
}

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  const hasLocale = locales.some((l) => pathname.startsWith(`/${l}`));
  if (hasLocale) return;

  const locale = getLocale(request);
  return NextResponse.redirect(new URL(`/${locale}${pathname}`, request.url));
}

export const config = { matcher: ["/((?!_next|api|.*\\.).*)"] };
```

You can also persist the choice in a cookie for return visits.

---

## 📚 Dictionaries (no library)

A simple, dependency-free approach — JSON per locale, lazy-loaded on the server:

```ts
// dictionaries.ts
const dictionaries = {
  en: () => import("./dictionaries/en.json").then((m) => m.default),
  fr: () => import("./dictionaries/fr.json").then((m) => m.default),
};
export const getDictionary = (locale: string) => dictionaries[locale]();
```

---

## 🧰 Libraries

| Library | Strengths |
|---------|-----------|
| **next-intl** | Most popular for App Router; typed messages, formatting, routing helpers |
| **next-i18next** | Mature, big ecosystem (more Pages-Router oriented) |
| **Lingui** | Compile-time extraction, small runtime |
| **FormatJS (react-intl)** | ICU message syntax, powerful formatting |

**next-intl** quickstart:

```tsx
// app/[locale]/layout.tsx
import { NextIntlClientProvider } from "next-intl";
import { getMessages } from "next-intl/server";

export default async function Layout({ children, params }) {
  const { locale } = await params;
  const messages = await getMessages();
  return (
    <html lang={locale}>
      <body>
        <NextIntlClientProvider messages={messages}>{children}</NextIntlClientProvider>
      </body>
    </html>
  );
}
```

```tsx
import { useTranslations } from "next-intl";
const t = useTranslations("Home");
<h1>{t("title")}</h1>;
```

---

## 🏷️ Localized metadata & static generation

Generate metadata per locale (with hreflang) and prerender each locale:

```tsx
export async function generateMetadata({ params }) {
  const { lang } = await params;
  const dict = await getDictionary(lang);
  return {
    title: dict.meta.title,
    alternates: {
      languages: { "en-US": "/en", "fr-FR": "/fr" },
    },
  };
}
```

See [Module 17 · Metadata & SEO](../17-metadata-seo/) for hreflang details.

---

## ↔️ RTL & `Intl` formatting

**RTL** — set `dir` based on locale:

```tsx
const rtl = ["ar", "he", "fa"];
<html lang={lang} dir={rtl.includes(lang) ? "rtl" : "ltr"}>
```

Style with logical properties (`margin-inline-start`, `ps-4` in Tailwind) so layouts flip automatically.

**`Intl`** — the built-in browser/Node API handles dates, numbers, currency, and plurals per locale — no library needed:

```ts
new Intl.NumberFormat("fr-FR", { style: "currency", currency: "EUR" }).format(1234.5);
// "1 234,50 €"
new Intl.DateTimeFormat("ja-JP", { dateStyle: "long" }).format(new Date());
```

---

## ✅ Key takeaways

- App Router i18n = **`[lang]` segment + middleware** (no built-in routing).
- Detect locale from `Accept-Language`, redirect, and remember via cookie.
- Use **next-intl** for a full-featured setup, or plain JSON dictionaries for simple sites.
- Prerender per locale and emit **hreflang** metadata.
- Handle **RTL** with `dir` + logical CSS; format with `Intl`.

---

**Next:** [22 · Testing →](../22-testing/)
