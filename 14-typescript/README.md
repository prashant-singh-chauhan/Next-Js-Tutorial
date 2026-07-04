# 14 · TypeScript in Next.js

> Next.js is TS-first in 2026. Learn to type pages, actions, routes, and metadata — and get end-to-end safety.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- The Next.js TS plugin & setup
- Typing pages, layouts, and async `params`/`searchParams`
- Typing Route Handlers
- Typed Routes
- Typing Server Actions
- Typing metadata
- End-to-end type safety (tRPC / typed API)

---

## 🔌 The TS plugin & setup

`create-next-app --ts` sets everything up. The **Next.js TypeScript plugin** adds editor intelligence (route validation, config hints) via `tsconfig.json`:

```jsonc
// tsconfig.json (key bits)
{
  "compilerOptions": {
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./*"] }, // or ["./src/*"]
    "strict": true
  }
}
```

Next auto-generates `next-env.d.ts` and route types — don't edit them.

---

## 📄 Typing pages, layouts & async params

Remember: **`params` and `searchParams` are Promises** in Next.js 16.

```tsx
// app/blog/[slug]/page.tsx
type PageProps = {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
};

export default async function Page({ params, searchParams }: PageProps) {
  const { slug } = await params;
  const { sort } = await searchParams;
  return <h1>{slug} — {sort}</h1>;
}
```

Layouts:

```tsx
export default function Layout({
  children,
  params,
}: {
  children: React.ReactNode;
  params: Promise<{ slug: string }>;
}) {
  return <section>{children}</section>;
}
```

> **Tip:** Next.js can generate `PageProps` / `LayoutProps` helper types automatically — check the generated types before hand-writing them.

---

## 🛣️ Typing Route Handlers

```ts
// app/api/users/[id]/route.ts
import { NextRequest, NextResponse } from "next/server";

export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
): Promise<NextResponse> {
  const { id } = await params;
  return NextResponse.json({ id });
}
```

---

## 🔗 Typed Routes

Enable statically typed `<Link href>` so typos and dead links become **compile errors**:

```ts
// next.config.ts
export default { typedRoutes: true };
```

```tsx
import Link from "next/link";

<Link href="/dashboard" />        // ✅ valid route
<Link href="/dashbord" />         // ❌ type error — no such route
<Link href={`/blog/${slug}`} />   // ✅ dynamic routes are typed too
```

`useRouter().push()` becomes type-checked as well.

---

## ⚙️ Typing Server Actions

Return a typed result shape so your UI (and `useActionState`) knows what to expect:

```tsx
"use server";
import { z } from "zod";

type ActionResult =
  | { ok: true; id: string }
  | { ok: false; error: string };

const Schema = z.object({ title: z.string().min(1) });

export async function createTodo(
  _prev: ActionResult | null,
  formData: FormData
): Promise<ActionResult> {
  const parsed = Schema.safeParse({ title: formData.get("title") });
  if (!parsed.success) return { ok: false, error: "Invalid title" };

  const todo = await db.todo.create({ data: parsed.data });
  return { ok: true, id: todo.id };
}
```

```tsx
"use client";
const [state, action] = useActionState(createTodo, null);
// state is typed as ActionResult | null
```

---

## 🏷️ Typing metadata

```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Home",
  description: "Welcome",
};

// Dynamic
export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>;
}): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);
  return { title: post.title, description: post.excerpt };
}
```

More in [Module 17 · Metadata & SEO](../17-metadata-seo/).

---

## 🔒 End-to-end type safety

For a fully typed client↔server contract without writing DTOs twice:

- **tRPC** — call server procedures from the client with full inference, no codegen:

  ```ts
  // server
  export const appRouter = router({
    getUser: publicProcedure.input(z.string()).query(({ input }) => db.user.find(input)),
  });
  ```
  ```ts
  // client — fully typed, autocompletes
  const user = await trpc.getUser.query("123");
  ```

- **Zod** at every boundary (fetch responses, form input, env vars) turns runtime data into typed values.
- **Prisma/Drizzle** generate types from your schema → your DB rows are typed end-to-end ([Module 19](../19-databases-fullstack/)).

---

## ✅ Key takeaways

- `params`/`searchParams` are `Promise<…>` — type and `await` them.
- Turn on **`typedRoutes`** to catch bad links at compile time.
- Type Server Action results as a discriminated union for clean UI handling.
- Use `Metadata` / `generateMetadata` types for SEO.
- tRPC + Zod + Prisma/Drizzle give end-to-end safety.

---

**Next:** [15 · Styling →](../15-styling/)
