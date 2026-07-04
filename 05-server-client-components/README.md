# 05 · Server & Client Components

> The most important mental model in Next.js 16. Get this right and everything else follows.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Server Components by default
- `"use client"` and what it opts into
- The one-way boundary
- Passing Server Components as `children`
- Keeping the client boundary low
- Serializable props
- Third-party providers at the boundary
- Interleaving server & client; `<Activity>`
- Client-only guards; `next/dynamic` with `ssr: false`

---

## 🖥️ Server Components (the default)

**Every component in `app/` is a Server Component unless you say otherwise.** They render on the server and send **zero JavaScript** to the browser for their own logic.

Server Components can:

- Be `async` and `await` directly
- Talk to the database, filesystem, and environment secrets
- Keep heavy dependencies on the server (no client bundle cost)

```tsx
// app/page.tsx — a Server Component (no directive needed)
import { db } from "@/lib/db";

export default async function Page() {
  const users = await db.user.findMany(); // direct DB access — safe!
  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
}
```

They **cannot** use `useState`, `useEffect`, event handlers, or browser APIs — that's what Client Components are for.

---

## 🌐 `"use client"`

Add `"use client"` at the top of a file to opt it (and everything it imports) into the browser. Use it when you need:

- **State** (`useState`, `useReducer`)
- **Effects** (`useEffect`)
- **Event handlers** (`onClick`, `onChange`)
- **Browser APIs** (`window`, `localStorage`)
- Most **hooks** and interactive libraries

```tsx
// app/counter.tsx
"use client";
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Count: {count}</button>;
}
```

> `"use client"` marks a **boundary**, not just one file. Everything imported below it also runs on the client.

---

## ➡️ The one-way boundary

The rule: **Client Components cannot import Server Components**, but Server Components can *render* Client Components.

```
✅ Server → renders → Client
❌ Client → imports → Server
```

But there's a powerful escape hatch: **pass Server Components as `children`** (or any prop) to a Client Component.

---

## 🎁 Passing Server Components as `children`

You can slot server-rendered content **into** a Client Component without making it a client component:

```tsx
// app/layout.tsx (Server Component)
import ClientShell from "./client-shell";
import ServerSidebar from "./server-sidebar"; // stays on the server!

export default function Layout() {
  return (
    <ClientShell>
      <ServerSidebar />
    </ClientShell>
  );
}
```

```tsx
// app/client-shell.tsx
"use client";
export default function ClientShell({ children }: { children: React.ReactNode }) {
  return <div className="shell">{children}</div>; // renders server children as-is
}
```

The `<ServerSidebar>` was rendered on the server; `ClientShell` just places its output. This lets you keep interactivity thin while keeping data-fetching on the server.

---

## 🪜 Keep the client boundary low

Push `"use client"` as far **down** the tree as possible. Don't mark a whole page as client just because one button needs `onClick` — extract the button:

```
❌ "use client" on the page → the entire page ships JS
✅ "use client" on <LikeButton> only → the rest stays server-rendered
```

Smaller client boundary = less JavaScript = faster app.

---

## 📦 Serializable props

Props passed from a Server Component to a Client Component must be **serializable** (they cross the network as JSON-like data):

- ✅ strings, numbers, booleans, plain objects, arrays, `Date`, `Map`, `Set`
- ❌ functions, class instances, Symbols

```tsx
// ✅ ok
<Client name="Ada" items={[1, 2, 3]} />

// ❌ not ok — functions can't serialize
<Client onSave={() => {}} />
```

> Exception: **Server Actions** *can* be passed as function props (they're special references) — see [Module 08](../08-mutations-server-actions/).

---

## 🔌 Third-party providers at the boundary

Many libraries (theme, query, state) use React Context, which requires a Client Component. Wrap them in a `"use client"` file and place it in your root layout:

```tsx
// app/providers.tsx
"use client";
import { ThemeProvider } from "next-themes";

export function Providers({ children }: { children: React.ReactNode }) {
  return <ThemeProvider attribute="class">{children}</ThemeProvider>;
}
```

```tsx
// app/layout.tsx (Server Component)
import { Providers } from "./providers";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

The layout stays a Server Component; only the provider wrapper is client.

---

## 🔀 Interleaving & `<Activity>`

You can freely nest server and client components (via the children pattern). React 19.2's **`<Activity>`** component lets you keep parts of the UI mounted but **hidden** (state preserved, work deprioritized) — useful for tabs and keep-alive views:

```tsx
import { Activity } from "react";

<Activity mode={isActive ? "visible" : "hidden"}>
  <ExpensivePanel />
</Activity>
```

Hidden `Activity` subtrees keep their state so switching back is instant.

---

## 🚧 Client-only code & `next/dynamic`

Some code must never run on the server (e.g. a library that touches `window`). Import it dynamically with SSR disabled:

```tsx
"use client";
import dynamic from "next/dynamic";

const Map = dynamic(() => import("./map"), { ssr: false });

export default function Page() {
  return <Map />; // only rendered in the browser
}
```

You can also guard directly:

```tsx
if (typeof window !== "undefined") {
  // browser-only code
}
```

> Note: `ssr: false` in `next/dynamic` only works inside Client Components.

---

## ✅ Decision guide

| Do you need… | Component type |
|--------------|----------------|
| Data fetching, DB, secrets | **Server** (default) |
| `useState`/`useEffect` | **Client** (`"use client"`) |
| `onClick` / forms interactivity | **Client** |
| `window`/`localStorage` | **Client** |
| Just displaying data | **Server** |

**Default to Server. Reach for Client only when you need interactivity — and keep it small.**

---

**Next:** [06 · Data Fetching →](../06-data-fetching/)
