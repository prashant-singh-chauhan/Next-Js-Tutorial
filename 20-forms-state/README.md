# 20 · Forms, State & Client Concerns

> In a server-first world, most "state" lives on the server or in the URL. Learn what state goes where — and how to build forms.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Forms: React Hook Form + Zod; native form actions
- Server Actions as the primary mutation path
- State management (server-first mindset)
- Hydration & avoiding server/client mismatches

---

## 📝 Forms

### Native form actions (simplest)

Wire a Server Action straight to `<form>` — works without JS ([Module 08](../08-mutations-server-actions/)):

```tsx
import { createUser } from "@/app/actions";

<form action={createUser}>
  <input name="email" type="email" required />
  <button>Sign up</button>
</form>;
```

### React Hook Form + Zod (rich client validation)

For complex forms with instant field-level validation:

```tsx
"use client";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const Schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});
type FormValues = z.infer<typeof Schema>;

export function SignupForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<FormValues>({
    resolver: zodResolver(Schema),
  });

  async function onSubmit(values: FormValues) {
    await signup(values); // call a Server Action
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("email")} />
      {errors.email && <p>{errors.email.message}</p>}
      <input type="password" {...register("password")} />
      {errors.password && <p>{errors.password.message}</p>}
      <button>Sign up</button>
    </form>
  );
}
```

> **Share the Zod schema** between client (RHF) and server (Action) so validation rules never drift.

---

## ⚙️ Server Actions = primary mutation path

Prefer Server Actions over hand-rolled `fetch('/api')` for mutations. You get progressive enhancement, type safety, and easy revalidation. Pair with `useActionState` / `useOptimistic` for pending & optimistic UI ([Module 08](../08-mutations-server-actions/)).

---

## 🧠 State management — where does state live?

The server-first mindset: **don't reach for a global store by default.** Classify your state:

| Kind of state | Where it belongs | Tools |
|---------------|------------------|-------|
| **Server data** (DB records, API results) | Server Components + caching | `use cache`, or **TanStack Query** for interactive data |
| **Form / mutation state** | Server Actions | `useActionState`, `useOptimistic` |
| **URL state** (filters, tabs, pagination) | The URL | `searchParams`, `useSearchParams` |
| **Client UI state** (modals, toggles) | Local component state | `useState`, `useReducer` |
| **Shared client state** (cart, theme UI) | A small store | **Zustand**, **Jotai**, Redux Toolkit |
| **App config** (theme, locale) | Context | React Context (`"use client"` provider) |

### URL as state (underused, powerful)

Filters and tabs in the URL are shareable, bookmarkable, and survive refresh:

```tsx
"use client";
import { useRouter, useSearchParams, usePathname } from "next/navigation";

const params = useSearchParams();
const sort = params.get("sort") ?? "new";

function setSort(value: string) {
  const next = new URLSearchParams(params);
  next.set("sort", value);
  router.push(`${pathname}?${next}`);
}
```

The server reads the same value via `searchParams` and re-renders — no client store needed.

### Client store example (Zustand)

Only for genuinely client-side shared state (e.g. a UI-only cart):

```ts
"use client";
import { create } from "zustand";

export const useCart = create<{ items: string[]; add: (id: string) => void }>((set) => ({
  items: [],
  add: (id) => set((s) => ({ items: [...s.items, id] })),
}));
```

---

## 💧 Hydration & avoiding mismatches

**Hydration** = React attaching interactivity to server-rendered HTML. A **mismatch** happens when the server HTML differs from the first client render. Common causes & fixes:

| Cause | Fix |
|-------|-----|
| `Date.now()` / `Math.random()` in render | Compute in `useEffect`, or use `connection()` server-side |
| `localStorage` / `window` during render | Read in `useEffect` (client only) |
| Locale/timezone-dependent formatting | Use stable formatting or format client-side |
| Theme class applied by JS | `suppressHydrationWarning` on `<html>` + `next-themes` |

```tsx
// Reading a browser value safely
"use client";
import { useEffect, useState } from "react";

const [saved, setSaved] = useState<string | null>(null);
useEffect(() => setSaved(localStorage.getItem("k")), []); // runs only on client
```

> Rule: **render the same thing on server and first client paint.** Defer anything browser-specific to `useEffect`.

---

## ✅ Key takeaways

- Use **native form actions** for simple forms; **RHF + Zod** for complex ones — share the schema.
- **Server Actions** are the default mutation path.
- Put state where it belongs: server data → Server Components/TanStack Query; URL state → `searchParams`; UI state → `useState`; shared client → Zustand/Jotai.
- Avoid hydration mismatches by deferring browser-only work to `useEffect`.

---

**Next:** [21 · Internationalization (i18n) →](../21-internationalization/)
