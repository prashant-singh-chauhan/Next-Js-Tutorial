# 18 · Authentication & Authorization

> Who is the user (authentication) and what may they do (authorization) — done safely in the App Router.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Auth.js (NextAuth v5)
- Clerk, Lucia, Supabase Auth, Firebase Auth
- Session-based vs token-based; OAuth/OIDC
- Protecting routes (middleware + server checks)
- Role-based access control (RBAC)
- Reading auth in Server Components & Actions
- CSRF & Server Action security

---

## 🔐 The landscape

| Solution | Best for |
|----------|----------|
| **Auth.js (NextAuth v5)** | Free, self-hosted, OAuth + credentials, full control |
| **Clerk** | Fastest DX, prebuilt UI, orgs/MFA out of the box (paid) |
| **Lucia** | Lightweight, you own the session logic |
| **Supabase Auth** | Bundled with a Supabase Postgres backend |
| **Firebase Auth** | Google ecosystem, mobile + web |

---

## 🧩 Auth.js (NextAuth v5)

The App Router-native version. Configure providers and a shared `auth()` helper:

```ts
// auth.ts
import NextAuth from "next-auth";
import GitHub from "next-auth/providers/github";

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [GitHub],
  callbacks: {
    async session({ session, token }) {
      session.user.role = token.role as string; // enrich the session
      return session;
    },
    async jwt({ token, user }) {
      if (user) token.role = (user as any).role;
      return token;
    },
  },
});
```

```ts
// app/api/auth/[...nextauth]/route.ts
export { GET, POST } from "@/auth";
```

Read the session anywhere on the server:

```tsx
import { auth } from "@/auth";

export default async function Page() {
  const session = await auth();
  if (!session) return <p>Please sign in</p>;
  return <p>Hello {session.user?.name}</p>;
}
```

Client components use `SessionProvider` + `useSession`:

```tsx
"use client";
import { SessionProvider, useSession } from "next-auth/react";
```

---

## 🚀 Clerk (prebuilt UI)

Minimal setup, hosted components:

```tsx
// app/layout.tsx
import { ClerkProvider, SignInButton, UserButton, SignedIn, SignedOut } from "@clerk/nextjs";

export default function RootLayout({ children }) {
  return (
    <ClerkProvider>
      <html><body>
        <SignedOut><SignInButton /></SignedOut>
        <SignedIn><UserButton /></SignedIn>
        {children}
      </body></html>
    </ClerkProvider>
  );
}
```

```ts
// server-side
import { auth } from "@clerk/nextjs/server";
const { userId } = await auth();
```

---

## 🎫 Session vs token; OAuth/OIDC

- **Session-based** — server stores session state; client holds an opaque cookie. Easy to revoke.
- **Token-based (JWT)** — the token itself carries claims; stateless and scalable, but harder to revoke.
- **OAuth / OIDC** — delegate login to Google/GitHub/etc.; the provider proves identity and returns tokens.

Auth.js supports both strategies; choose JWT for stateless/edge, database sessions for easy revocation.

---

## 🛡️ Protecting routes — defense in depth

Use **two layers**:

**1. Middleware** — a fast, coarse gate that redirects obvious anonymous traffic:

```ts
// middleware.ts
import { auth } from "@/auth";

export default auth((req) => {
  if (!req.auth && req.nextUrl.pathname.startsWith("/dashboard")) {
    return Response.redirect(new URL("/login", req.url));
  }
});

export const config = { matcher: ["/dashboard/:path*"] };
```

**2. Server-side checks** — the real authority, in every protected Server Component/Action:

```tsx
import { auth } from "@/auth";
import { redirect } from "next/navigation";

export default async function Dashboard() {
  const session = await auth();
  if (!session) redirect("/login"); // authoritative
  return <Panel user={session.user} />;
}
```

> ⚠️ **Never rely on middleware alone.** Middleware can be bypassed by crafted requests; always re-check on the server where the data lives.

---

## 👮 Role-based access control (RBAC)

Store roles on the user/session and enforce them:

```tsx
import { auth } from "@/auth";
import { forbidden, unauthorized } from "next/navigation";

export default async function AdminPage() {
  const session = await auth();
  if (!session) unauthorized();          // → unauthorized.tsx (401)
  if (session.user.role !== "admin") forbidden(); // → forbidden.tsx (403)
  return <Admin />;
}
```

Centralize checks in a helper:

```ts
export async function requireRole(role: string) {
  const session = await auth();
  if (!session) unauthorized();
  if (session.user.role !== role) forbidden();
  return session;
}
```

---

## 📖 Reading auth in Actions & secure cookies

```tsx
"use server";
import { auth } from "@/auth";

export async function deleteAccount() {
  const session = await auth();
  if (!session) throw new Error("Unauthorized"); // Actions are public endpoints!
  await db.user.delete({ where: { id: session.user.id } });
}
```

Set session cookies securely:

```ts
cookieStore.set("session", token, {
  httpOnly: true,   // not readable by JS (XSS-safe)
  secure: true,     // HTTPS only
  sameSite: "lax",  // CSRF mitigation
  path: "/",
});
```

---

## 🔒 CSRF & Server Action security

- Server Actions include built-in **origin checks** to mitigate CSRF; configure `serverActions.allowedOrigins` behind proxies.
- Always **authorize inside** the action — the UI hiding a button is not security.
- Use `httpOnly` + `sameSite` cookies for sessions.

More in [Module 24 · Security](../24-security/).

---

## ✅ Key takeaways

- Pick a provider: **Auth.js** (control) or **Clerk** (speed).
- Use `auth()` on the server to read the session everywhere.
- **Defense in depth:** middleware gate **plus** server-side checks — never middleware alone.
- Enforce **RBAC** with `forbidden()`/`unauthorized()`.
- Always authorize inside Server Actions; use secure cookies.

---

**Next:** [19 · Databases & Full-Stack →](../19-databases-fullstack/)
