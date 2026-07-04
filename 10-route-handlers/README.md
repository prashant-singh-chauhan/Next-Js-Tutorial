# 10 · Route Handlers (APIs)

> When you need a real HTTP endpoint — for webhooks, mobile apps, third parties, or streaming — `route.ts` is your API layer.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- `route.ts` and HTTP methods
- `NextRequest` / `NextResponse` vs Web `Request`/`Response`
- Reading body, query, params, headers, cookies
- Dynamic & catch-all API routes
- Caching & revalidation of GET handlers
- Streaming responses
- CORS, webhooks, file responses, redirects
- Route Handlers vs Server Actions

---

## 🛣️ `route.ts` and methods

Export a function named after each HTTP method you want to support:

```ts
// app/api/hello/route.ts  →  /api/hello
export async function GET() {
  return Response.json({ message: "Hello" });
}

export async function POST(request: Request) {
  const body = await request.json();
  return Response.json({ received: body }, { status: 201 });
}
```

Supported: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`.

> ⚠️ A `route.ts` **cannot** live in the same folder as a `page.tsx`.

---

## 🔧 `NextRequest` / `NextResponse`

Next's supersets of the standard Web `Request`/`Response`, with conveniences like `cookies`, `nextUrl`, and helpers:

```ts
import { NextRequest, NextResponse } from "next/server";

export async function GET(request: NextRequest) {
  const query = request.nextUrl.searchParams.get("q");
  const token = request.cookies.get("session")?.value;

  return NextResponse.json({ query, hasToken: Boolean(token) });
}
```

Plain `Request`/`Response` work too — use `NextRequest`/`NextResponse` when you want the extras.

---

## 📥 Reading input

```ts
export async function POST(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> } // dynamic segment — async!
) {
  const { id } = await params;                     // route param
  const body = await request.json();               // JSON body
  const form = await request.formData();           // form body (alternative)
  const q = request.nextUrl.searchParams.get("q"); // query string
  const auth = request.headers.get("authorization"); // header
  const session = request.cookies.get("session");  // cookie

  return NextResponse.json({ id, body });
}
```

---

## 🔢 Dynamic & catch-all API routes

```
app/api/users/[id]/route.ts       →  /api/users/123
app/api/files/[...path]/route.ts  →  /api/files/a/b/c.png
```

```ts
// app/api/users/[id]/route.ts
export async function GET(
  _req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  const user = await db.user.findUnique({ where: { id } });
  if (!user) return NextResponse.json({ error: "Not found" }, { status: 404 });
  return NextResponse.json(user);
}
```

---

## 💾 Caching & revalidation of GET handlers

GET handlers are **dynamic (uncached) by default** in Next.js 16. Opt into caching with route segment config or `use cache`:

```ts
export const revalidate = 3600; // cache & revalidate hourly
export const dynamic = "force-static"; // fully static

// or per-response headers
return new Response(data, {
  headers: { "Cache-Control": "public, max-age=3600" },
});
```

---

## 🌊 Streaming responses

Return a `ReadableStream` to stream data (AI tokens, large exports, SSE):

```ts
export async function GET() {
  const encoder = new TextEncoder();
  const stream = new ReadableStream({
    async start(controller) {
      for (const chunk of ["Hello", " ", "world"]) {
        controller.enqueue(encoder.encode(chunk));
        await new Promise((r) => setTimeout(r, 300));
      }
      controller.close();
    },
  });
  return new Response(stream, {
    headers: { "Content-Type": "text/plain; charset=utf-8" },
  });
}
```

---

## 🌍 CORS

```ts
export async function GET() {
  return NextResponse.json(
    { ok: true },
    {
      headers: {
        "Access-Control-Allow-Origin": "*",
        "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
        "Access-Control-Allow-Headers": "Content-Type, Authorization",
      },
    }
  );
}

export async function OPTIONS() {
  return new Response(null, {
    status: 204,
    headers: {
      "Access-Control-Allow-Origin": "*",
      "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
      "Access-Control-Allow-Headers": "Content-Type, Authorization",
    },
  });
}
```

---

## 🪝 Webhooks (e.g. Stripe)

The canonical use case — receive events from external services and **verify the signature**:

```ts
// app/api/webhooks/stripe/route.ts
import Stripe from "stripe";
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(request: Request) {
  const body = await request.text(); // raw body needed for signature
  const sig = request.headers.get("stripe-signature")!;

  let event;
  try {
    event = stripe.webhooks.constructEvent(body, sig, process.env.STRIPE_WEBHOOK_SECRET!);
  } catch {
    return new Response("Invalid signature", { status: 400 });
  }

  if (event.type === "checkout.session.completed") {
    // fulfill the order
  }
  return NextResponse.json({ received: true });
}
```

---

## 📎 File responses & redirects

```ts
// Return a file
export async function GET() {
  const buffer = await generatePdf();
  return new Response(buffer, {
    headers: {
      "Content-Type": "application/pdf",
      "Content-Disposition": 'attachment; filename="report.pdf"',
    },
  });
}

// Redirect
import { redirect } from "next/navigation";
export async function GET() {
  redirect("https://example.com");
}
```

---

## ⚖️ Route Handlers vs Server Actions

| Use a **Server Action** when… | Use a **Route Handler** when… |
|-------------------------------|-------------------------------|
| Mutating data from your own UI | You need a **public HTTP endpoint** |
| Form submissions | Receiving **webhooks** |
| You want progressive enhancement | Serving **mobile / external** clients |
| Type-safe RPC-style calls | **Streaming** responses / file downloads |
| — | Client-side **polling** (`fetch('/api/...')`) |

> Don't build an internal API route just to call it from your own Server Component — fetch the data directly ([Module 06](../06-data-fetching/)).

---

## ✅ Key takeaways

- Export `GET`/`POST`/etc. from `route.ts` to build APIs.
- `params` is **async** here too — `await` it.
- GET handlers are uncached by default; opt in with `revalidate`/`use cache`.
- Route Handlers shine for webhooks, external clients, and streaming.

---

**Next:** [11 · Middleware →](../11-middleware/)
