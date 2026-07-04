# 19 · Databases & Full-Stack

> Next.js is a full-stack framework — talk to databases directly from Server Components, handle payments, real-time, uploads, and email.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- ORMs: Prisma, Drizzle, Kysely
- BaaS: Supabase, Firebase, Appwrite, PlanetScale, Neon
- Connection pooling & serverless/edge considerations
- API layers: tRPC, GraphQL, REST
- Payments: Stripe
- Real-time: WebSockets, SSE, Pusher/Ably, Liveblocks
- File uploads & media
- Email

---

## 🗄️ ORMs

Query your database **directly in Server Components and Actions** — no separate API needed.

### Prisma

```prisma
// schema.prisma
model Post {
  id        String   @id @default(cuid())
  title     String
  published Boolean  @default(false)
  createdAt DateTime @default(now())
}
```

```ts
// lib/db.ts
import { PrismaClient } from "@prisma/client";
export const db = globalThis.prisma ?? new PrismaClient();
if (process.env.NODE_ENV !== "production") globalThis.prisma = db;
```

```tsx
// Server Component
const posts = await db.post.findMany({ where: { published: true } });
```

```bash
npx prisma migrate dev   # create & apply migrations
npx prisma studio        # visual data browser
```

### Drizzle (typed, SQL-first, lightweight)

```ts
import { drizzle } from "drizzle-orm/node-postgres";
import { pgTable, text, boolean } from "drizzle-orm/pg-core";

export const posts = pgTable("posts", {
  id: text("id").primaryKey(),
  title: text("title").notNull(),
  published: boolean("published").default(false),
});

const db = drizzle(process.env.DATABASE_URL!);
const rows = await db.select().from(posts);
```

### Kysely

A type-safe SQL query builder — closest to raw SQL with full typing. Great when you want SQL control without an ORM abstraction.

---

## ☁️ BaaS (Backend-as-a-Service)

| Service | What you get |
|---------|--------------|
| **Supabase** | Postgres + Auth + Storage + Realtime |
| **Firebase** | NoSQL (Firestore) + Auth + hosting |
| **Appwrite** | Open-source BaaS |
| **PlanetScale** | Serverless MySQL (Vitess) |
| **Neon** | Serverless Postgres with branching |

```ts
// Supabase example (server)
import { createClient } from "@supabase/supabase-js";
const supabase = createClient(process.env.SUPABASE_URL!, process.env.SUPABASE_KEY!);
const { data } = await supabase.from("posts").select("*");
```

---

## 🔌 Connection pooling (serverless!)

Serverless/edge functions spin up many short-lived instances — each opening a DB connection can **exhaust your database**. Use a pooler:

- **Neon / Supabase** — built-in pooler endpoints (use the pooled connection string)
- **PlanetScale** — HTTP-based driver, no pooling headaches
- **Prisma** — use **Prisma Accelerate** or a PgBouncer URL
- **Edge runtime** — needs an HTTP/serverless driver (Neon serverless, PlanetScale) since TCP isn't available

> Rule: on serverless, always connect through a **pooled** endpoint, and prefer HTTP drivers on the Edge.

---

## 🔗 API layers

- **tRPC** — end-to-end typed RPC, zero schema duplication. Great inside a single Next.js app.
- **GraphQL (Apollo)** — flexible querying for many clients; more setup.
- **REST** — plain Route Handlers ([Module 10](../10-route-handlers/)).

Often you need **no API at all** — Server Components + Server Actions cover most CRUD.

---

## 💳 Payments — Stripe

Checkout + webhook is the standard flow:

```tsx
// Server Action: create a Checkout session
"use server";
import Stripe from "stripe";
import { redirect } from "next/navigation";
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function checkout() {
  const session = await stripe.checkout.sessions.create({
    mode: "payment",
    line_items: [{ price: "price_123", quantity: 1 }],
    success_url: "https://example.com/success",
    cancel_url: "https://example.com/cart",
  });
  redirect(session.url!);
}
```

Fulfill orders via a **webhook Route Handler** (verify the signature!) — see [Module 10](../10-route-handlers/).

---

## ⚡ Real-time

| Approach | Use for |
|----------|---------|
| **SSE** (Server-Sent Events) | One-way server→client streams (notifications, AI tokens) |
| **WebSockets** | Two-way (chat, presence) — needs a persistent server |
| **Pusher / Ably** | Managed realtime (no server to run) |
| **Liveblocks** | Collaborative multiplayer (cursors, docs) |

SSE via a Route Handler streaming a `ReadableStream` works on serverless; raw WebSockets usually need a separate/long-lived server ([Module 25](../25-advanced-features/)).

---

## 📤 File uploads & media

- **UploadThing** — the easiest Next.js-native uploader
- **S3 / R2** — presigned URLs from a Server Action/Route Handler; upload directly from the client
- **Image CDNs** (Cloudinary, imgix) — transform & serve; allowlist in `images.remotePatterns`

```ts
// Presigned URL pattern (server)
"use server";
export async function getUploadUrl(key: string) {
  return await s3PresignPut(key); // client PUTs the file directly to storage
}
```

---

## 📧 Email

- **Resend** — modern email API
- **React Email** — build emails as React components

```tsx
import { Resend } from "resend";
import WelcomeEmail from "@/emails/welcome";

const resend = new Resend(process.env.RESEND_API_KEY);
await resend.emails.send({
  from: "hi@example.com",
  to: user.email,
  subject: "Welcome!",
  react: <WelcomeEmail name={user.name} />,
});
```

Send from Server Actions after signup, and consider `after()` so the user isn't blocked ([Module 12](../12-runtimes-server-apis/)).

---

## ✅ Key takeaways

- Query the DB **directly** in Server Components/Actions — Prisma or Drizzle.
- On serverless/edge, use **pooled connections** and HTTP drivers.
- Stripe = Checkout + signature-verified **webhook**.
- Pick the lightest realtime option (SSE/managed) that fits.
- Resend + React Email for transactional mail; upload via presigned URLs/UploadThing.

---

**Next:** [20 · Forms, State & Client Concerns →](../20-forms-state/)
