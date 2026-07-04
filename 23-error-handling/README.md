# 23 · Error Handling & Resilience

> Catch errors gracefully with boundary files, distinguish expected from unexpected failures, and keep the app usable when things break.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- `error.tsx` / `global-error.tsx`
- `notFound()` + `not-found.tsx`; `forbidden()` / `unauthorized()`
- Error handling in Actions & Route Handlers
- Expected vs unexpected errors
- Retry & fallback UI; graceful degradation
- Logging & error tracking (Sentry)

---

## 🚧 `error.tsx` — segment error boundary

A `error.tsx` catches errors thrown while rendering a route segment (and its children). It **must be a Client Component** and receives `error` + `reset`:

```tsx
// app/dashboard/error.tsx
"use client";
import { useEffect } from "react";

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    // report to your error service
    console.error(error);
  }, [error]);

  return (
    <div>
      <h2>Something went wrong.</h2>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

`reset()` re-renders the segment to retry. Because boundaries are **nested**, an error in `/dashboard/settings` is caught by the nearest `error.tsx` — the rest of the app keeps working.

---

## 🌐 `global-error.tsx`

Catches errors in the **root layout** itself. Since it replaces the root, it must render its own `<html>`/`<body>`:

```tsx
// app/global-error.tsx
"use client";
export default function GlobalError({ error, reset }: { error: Error; reset: () => void }) {
  return (
    <html>
      <body>
        <h2>Application error</h2>
        <button onClick={reset}>Reload</button>
      </body>
    </html>
  );
}
```

Only active in production (dev shows the overlay).

---

## 🔍 `notFound()` & `not-found.tsx`

Trigger a 404 from server code and render custom UI:

```tsx
import { notFound } from "next/navigation";

const post = await getPost(slug);
if (!post) notFound(); // throws → renders not-found.tsx
```

```tsx
// app/blog/[slug]/not-found.tsx
export default function NotFound() {
  return <h2>Post not found.</h2>;
}
```

### `forbidden()` / `unauthorized()`

Pair with `forbidden.tsx` (403) and `unauthorized.tsx` (401):

```tsx
import { forbidden, unauthorized } from "next/navigation";
if (!session) unauthorized();
if (session.user.role !== "admin") forbidden();
```

```tsx
// app/forbidden.tsx
export default function Forbidden() {
  return <h2>403 — You don't have access.</h2>;
}
```

---

## ⚙️ Errors in Actions & Route Handlers

**Server Actions** — return typed errors for expected cases; throw for unexpected:

```tsx
"use server";
export async function transfer(prev: unknown, formData: FormData) {
  const amount = Number(formData.get("amount"));
  if (amount <= 0) return { error: "Amount must be positive" }; // expected → show in UI
  try {
    await bank.transfer(amount);
    return { ok: true };
  } catch {
    return { error: "Transfer failed. Please try again." }; // unexpected → friendly message
  }
}
```

**Route Handlers** — return the right status code:

```ts
export async function GET() {
  try {
    const data = await getData();
    return NextResponse.json(data);
  } catch {
    return NextResponse.json({ error: "Internal error" }, { status: 500 });
  }
}
```

---

## 🎯 Expected vs unexpected errors

| Type | Example | Handle with |
|------|---------|-------------|
| **Expected** | Invalid form input, not found, no permission | Return a value / `notFound()` / `forbidden()` — show a clear message |
| **Unexpected** | DB down, bug, network failure | Let it throw → caught by `error.tsx` + logged; show a generic message |

> Don't leak internal details (stack traces, SQL) to users. Show friendly copy; log the specifics.

---

## 🔁 Retry & graceful degradation

- **Retry** — the `reset()` in `error.tsx`; for data, retry with backoff in fetch helpers.
- **Fallback UI** — render partial content when one section fails (isolate with nested `error.tsx` / `<Suspense>`).
- **Graceful degradation** — if a non-critical widget (recommendations, live prices) fails, render the page without it rather than crashing the whole route.

```tsx
// Isolate a risky section so its failure doesn't take down the page
<Suspense fallback={<Skeleton />}>
  <MaybeFlakyWidget />
</Suspense>
```

---

## 📈 Logging & error tracking (Sentry)

Wire up centralized error tracking so you learn about failures before users report them:

```bash
pnpm add @sentry/nextjs
npx @sentry/wizard@latest -i nextjs
```

The wizard sets up client, server, and edge configs plus `instrumentation.ts`. Then errors, including the `digest` from `error.tsx`, are captured automatically. Combine with structured logging and the `after()` API for non-blocking logging ([Module 12](../12-runtimes-server-apis/)).

---

## ✅ Key takeaways

- Nest `error.tsx` boundaries so one failure doesn't sink the whole app.
- `global-error.tsx` catches root-layout crashes.
- `notFound()` / `forbidden()` / `unauthorized()` render dedicated UIs.
- Distinguish **expected** (return values) from **unexpected** (throw + log) errors.
- Never leak internals; degrade gracefully; track with **Sentry**.

---

**Next:** [24 · Security →](../24-security/)
