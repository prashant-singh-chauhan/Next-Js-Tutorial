# 15 · Styling

> From global CSS to Tailwind v4 to component libraries — how to style Next.js apps in 2026.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Global CSS & CSS Modules
- Tailwind CSS v4 (the common default)
- CSS-in-JS with RSC caveats
- Sass/SCSS, PostCSS, CSS variables
- Dark mode / theming with `next-themes`
- Component libraries (shadcn/ui, Radix, MUI, …)

---

## 🌍 Global CSS & CSS Modules

**Global CSS** — imported once in the root layout:

```css
/* app/globals.css */
:root { --brand: #4f46e5; }
body { font-family: system-ui; }
```

```tsx
// app/layout.tsx
import "./globals.css";
```

**CSS Modules** — locally scoped styles, no naming collisions:

```css
/* button.module.css */
.primary { background: var(--brand); color: white; }
```

```tsx
import styles from "./button.module.css";
export function Button() {
  return <button className={styles.primary}>Click</button>;
}
```

---

## 🎨 Tailwind CSS v4

The de-facto default. Tailwind **v4** uses a CSS-first config — no more `tailwind.config.js` for most setups:

```css
/* app/globals.css */
@import "tailwind css";

@theme {
  --color-brand: #4f46e5;
  --font-display: "Inter", sans-serif;
}
```

```tsx
export default function Card() {
  return (
    <div className="rounded-2xl bg-white p-6 shadow-md dark:bg-neutral-900">
      <h2 className="text-xl font-semibold text-brand">Hello</h2>
    </div>
  );
}
```

Utility classes work identically across Server and Client Components since they're just class names.

> `create-next-app --tailwind` wires up v4 for you.

---

## 💅 CSS-in-JS (with RSC caveats)

Runtime CSS-in-JS libraries (styled-components, Emotion) rely on client-side context, so they need `"use client"` **and** a registry to work with streaming SSR:

```tsx
// styled-components registry (client component) required for SSR
"use client";
// ...StyleRegistry setup
```

> **Recommendation for 2026:** prefer **zero-runtime** solutions that work seamlessly with Server Components:
> - **Tailwind CSS** (simplest)
> - **vanilla-extract** (typed, compile-time)
> - **PandaCSS** / **StyleX** (build-time atomic CSS)
>
> Reach for runtime CSS-in-JS only when migrating existing code.

---

## 🧵 Sass/SCSS, PostCSS, CSS variables

**Sass** — install `sass` and use `.scss`:

```bash
pnpm add -D sass
```

```scss
// styles.module.scss
$radius: 12px;
.card { border-radius: $radius; }
```

**PostCSS** — configured automatically (Tailwind uses it). Add plugins in `postcss.config.mjs`.

**CSS variables** — the most portable theming primitive; they cross the server/client boundary for free:

```css
:root { --space: 1rem; }
.box { padding: var(--space); }
```

---

## 🌓 Dark mode & theming with `next-themes`

Add class-based dark mode without hydration flicker:

```bash
pnpm add next-themes
```

```tsx
// app/providers.tsx
"use client";
import { ThemeProvider } from "next-themes";

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <ThemeProvider attribute="class" defaultTheme="system" enableSystem>
      {children}
    </ThemeProvider>
  );
}
```

```tsx
// app/layout.tsx
import { Providers } from "./providers";
export default function RootLayout({ children }) {
  return (
    <html suppressHydrationWarning>
      <body><Providers>{children}</Providers></body>
    </html>
  );
}
```

```tsx
// a toggle (client component)
"use client";
import { useTheme } from "next-themes";
const { theme, setTheme } = useTheme();
<button onClick={() => setTheme(theme === "dark" ? "light" : "dark")}>Toggle</button>
```

Then style with Tailwind's `dark:` variant or `[data-theme]` selectors.

---

## 🧩 Component libraries

| Library | Style | Notes |
|---------|-------|-------|
| **shadcn/ui** | Copy-in components on Radix + Tailwind | The 2026 favorite — you own the code |
| **Radix UI** | Unstyled, accessible primitives | Foundation for many kits |
| **MUI** | Full design system | Runtime CSS-in-JS; needs client setup |
| **Chakra / Mantine** | Batteries-included | Good DX, some client overhead |
| **Ant Design** | Enterprise components | Heavy; dashboards/admin |

**shadcn/ui** example:

```bash
pnpm dlx shadcn@latest init
pnpm dlx shadcn@latest add button
```

```tsx
import { Button } from "@/components/ui/button";
<Button variant="outline">Click</Button>;
```

You get accessible, Tailwind-styled components as source you can edit — no black-box dependency.

---

## ✅ Key takeaways

- **Tailwind v4** is the pragmatic default; CSS-first config.
- CSS Modules for scoped component styles; global CSS in the root layout.
- Prefer **zero-runtime** CSS over runtime CSS-in-JS with RSC.
- Use **`next-themes`** for flicker-free dark mode.
- **shadcn/ui** gives you ownable, accessible components.

---

**Next:** [16 · Optimization →](../16-optimization/)
