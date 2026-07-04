# 08 · Mutations & Server Actions

> Server Actions are how you **change data** in Next.js 16 — type-safe functions that run on the server, callable straight from a form or event handler.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Server Actions (`"use server"`)
- Calling from `<form action>` and event handlers
- Progressive enhancement
- React 19 hooks: `useActionState`, `useFormStatus`, `useOptimistic`, `use()`
- Passing arguments (`.bind`), typed results/errors
- Validation with Zod; server-side authorization
- Revalidating after mutations; `redirect()`
- Reading `cookies()`/`headers()`; error handling & security

---

## ⚙️ Server Actions

An `async` function marked `"use server"`. It **runs on the server** but can be called from client code as if it were local:

```tsx
// app/actions.ts
"use server";
import { db } from "@/lib/db";
import { revalidatePath } from "next/cache";

export async function createTodo(formData: FormData) {
  const title = formData.get("title") as string;
  await db.todo.create({ data: { title } });
  revalidatePath("/todos");
}
```

Mark either a whole file (`"use server"` at the top) or an individual inline function.

---

## 📝 Calling from a form

Pass the action directly to `<form action>`. No API route, no `fetch`, no `onSubmit`:

```tsx
// app/todos/page.tsx (Server Component)
import { createTodo } from "@/app/actions";

export default function Page() {
  return (
    <form action={createTodo}>
      <input name="title" required />
      <button type="submit">Add</button>
    </form>
  );
}
```

### Calling from an event handler

```tsx
"use client";
import { deleteTodo } from "@/app/actions";

<button onClick={() => deleteTodo(id)}>Delete</button>;
```

---

## 🌱 Progressive enhancement

Because forms use the native `action` attribute, **they work before JavaScript loads** — the browser submits the form and the server handles it. Once JS hydrates, submissions become client-side and smoother. You get resilience for free.

---

## 🪝 React 19 hooks

### `useActionState` — track result & pending

```tsx
"use client";
import { useActionState } from "react";
import { createTodo } from "@/app/actions";

export function TodoForm() {
  const [state, formAction, isPending] = useActionState(createTodo, null);

  return (
    <form action={formAction}>
      <input name="title" />
      <button disabled={isPending}>{isPending ? "Saving…" : "Add"}</button>
      {state?.error && <p className="text-red-500">{state.error}</p>}
    </form>
  );
}
```

The action's signature becomes `(prevState, formData) => newState`.

### `useFormStatus` — pending state for a child button

```tsx
"use client";
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "…" : "Submit"}</button>;
}
```

### `useOptimistic` — instant UI before the server responds

```tsx
"use client";
import { useOptimistic } from "react";

function Todos({ todos }: { todos: Todo[] }) {
  const [optimistic, addOptimistic] = useOptimistic(todos, (state, newTodo: Todo) => [
    ...state,
    newTodo,
  ]);

  async function action(formData: FormData) {
    const title = formData.get("title") as string;
    addOptimistic({ id: "temp", title }); // show immediately
    await createTodo(formData); // then persist
  }

  return (
    <form action={action}>
      {optimistic.map((t) => (
        <div key={t.id}>{t.title}</div>
      ))}
      <input name="title" />
    </form>
  );
}
```

### `use()` — unwrap promises/context

```tsx
"use client";
import { use } from "react";
const data = use(dataPromise); // suspends until resolved
```

---

## 🎯 Passing arguments with `.bind`

To pass extra data alongside `FormData`, bind it:

```tsx
// Server Action
"use server";
export async function updateTodo(id: string, formData: FormData) { /* … */ }
```

```tsx
// Client
const updateWithId = updateTodo.bind(null, todo.id);
<form action={updateWithId}>…</form>;
```

### Typed results & errors

Return a plain object your UI can read:

```tsx
"use server";
export async function createTodo(prev: unknown, formData: FormData) {
  const title = formData.get("title");
  if (!title) return { ok: false, error: "Title is required" } as const;
  await db.todo.create({ data: { title: String(title) } });
  return { ok: true } as const;
}
```

---

## ✅ Validation with Zod

Never trust input. Validate on the server:

```tsx
"use server";
import { z } from "zod";

const Schema = z.object({
  title: z.string().min(1).max(100),
  priority: z.enum(["low", "high"]),
});

export async function createTodo(prev: unknown, formData: FormData) {
  const parsed = Schema.safeParse({
    title: formData.get("title"),
    priority: formData.get("priority"),
  });
  if (!parsed.success) {
    return { error: parsed.error.flatten().fieldErrors };
  }
  await db.todo.create({ data: parsed.data });
  return { ok: true };
}
```

---

## 🔐 Server-side authorization — critical

> **Server Actions are public HTTP endpoints.** Anyone can call them. **Always** check auth and authorization inside the action — never rely on the UI hiding a button.

```tsx
"use server";
import { auth } from "@/lib/auth";

export async function deletePost(id: string) {
  const session = await auth();
  if (!session) throw new Error("Unauthorized");

  const post = await db.post.findUnique({ where: { id } });
  if (post?.authorId !== session.user.id) throw new Error("Forbidden");

  await db.post.delete({ where: { id } });
}
```

---

## 🔄 Revalidating & redirecting after a mutation

```tsx
"use server";
import { revalidateTag, revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

export async function publish(id: string) {
  await db.post.update({ where: { id }, data: { published: true } });
  revalidateTag(`post-${id}`); // refresh cached data
  revalidatePath("/blog");      // or by path
  redirect(`/blog/${id}`);      // navigate away
}
```

---

## 🍪 Reading `cookies()` / `headers()`

Actions can read request context:

```tsx
"use server";
import { cookies, headers } from "next/headers";

export async function whoami() {
  const cookieStore = await cookies();       // async in Next 16
  const token = cookieStore.get("session")?.value;
  const ua = (await headers()).get("user-agent");
  // …
}
```

---

## 🛡️ Security best practices

- **Authenticate & authorize** inside every action (they're public).
- **Validate** all input with Zod.
- Next.js checks **allowed origins** to mitigate CSRF; configure `serverActions.allowedOrigins` for proxied setups.
- Don't leak secrets in returned errors.
- Handle errors gracefully and show user-friendly messages.

More in [Module 24 · Security](../24-security/).

---

## ✅ Key takeaways

- Server Actions replace most hand-written API routes for mutations.
- Wire them to `<form action>` for progressive enhancement.
- Use `useActionState` (result/pending), `useOptimistic` (instant UI).
- **Validate and authorize on the server — always.**
- Revalidate the cache and/or `redirect()` when done.

---

**Next:** [09 · Rendering Strategies →](../09-rendering-strategies/)
