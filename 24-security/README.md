# 24 · Security

> Full-stack means full-stack responsibility. Lock down actions, sanitize output, protect secrets, and keep Next.js patched.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Server Action security (auth, origins, validation)
- XSS, `dangerouslySetInnerHTML`, sanitization
- CSP & nonces; secure headers
- Auth token storage; secure/httpOnly cookies
- Server-only secrets & the `NEXT_PUBLIC_` boundary
- Middleware/proxy bypass classes; patching
- SSRF & cache poisoning awareness

---

## ⚙️ Server Action security

Server Actions are **public HTTP endpoints**. Treat every one as attacker-reachable:

```tsx
"use server";
import { auth } from "@/auth";
import { z } from "zod";

const Schema = z.object({ postId: z.string().uuid() });

export async function deletePost(input: unknown) {
  // 1) authenticate
  const session = await auth();
  if (!session) throw new Error("Unauthorized");

  // 2) validate input
  const { postId } = Schema.parse(input);

  // 3) authorize the specific resource
  const post = await db.post.findUnique({ where: { id: postId } });
  if (post?.authorId !== session.user.id) throw new Error("Forbidden");

  // 4) perform the action
  await db.post.delete({ where: { id: postId } });
}
```

Configure **allowed origins** behind a proxy to keep CSRF protection working:

```ts
// next.config.ts
export default { serverActions: { allowedOrigins: ["example.com", "*.example.com"] } };
```

---

## 🧼 XSS & sanitization

React escapes values by default — `{userInput}` is safe. The danger is **`dangerouslySetInnerHTML`**:

```tsx
// ❌ Dangerous — injects raw HTML
<div dangerouslySetInnerHTML={{ __html: userContent }} />
```

If you must render user/CMS HTML, **sanitize** it first:

```tsx
import DOMPurify from "isomorphic-dompurify";

<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userContent) }} />;
```

Never build HTML from unsanitized input. Prefer rendering Markdown through a safe renderer over raw HTML.

---

## 🛡️ CSP & secure headers

A **Content Security Policy** is your strongest defense against XSS. Set it (with a per-request nonce) in middleware:

```ts
// middleware.ts
import { NextResponse } from "next/server";

export function middleware(request) {
  const nonce = Buffer.from(crypto.randomUUID()).toString("base64");
  const csp = `default-src 'self'; script-src 'self' 'nonce-${nonce}'; style-src 'self' 'unsafe-inline';`;

  const headers = new Headers(request.headers);
  headers.set("x-nonce", nonce);
  const res = NextResponse.next({ request: { headers } });
  res.headers.set("Content-Security-Policy", csp);
  return res;
}
```

Other headers worth setting (via `next.config.ts` `headers()` or middleware):

```
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
Permissions-Policy: camera=(), microphone=()
```

---

## 🍪 Auth token storage & cookies

- Store sessions in **`httpOnly`, `secure`, `sameSite`** cookies — never in `localStorage` (readable by XSS):

```ts
cookieStore.set("session", token, {
  httpOnly: true,   // JS can't read it
  secure: true,     // HTTPS only
  sameSite: "lax",  // CSRF mitigation
  path: "/",
  maxAge: 60 * 60 * 24 * 7,
});
```

More in [Module 18 · Authentication](../18-authentication/).

---

## 🔑 Server-only secrets & the `NEXT_PUBLIC_` boundary

**The rule:** any env var prefixed `NEXT_PUBLIC_` is **inlined into the client bundle** and visible to everyone. Everything else stays server-only.

```bash
# .env.local
DATABASE_URL="postgres://..."          # ✅ server-only — safe
STRIPE_SECRET_KEY="sk_live_..."        # ✅ server-only — safe
NEXT_PUBLIC_ANALYTICS_ID="G-123"       # ⚠️ shipped to the browser — only public values!
```

- Never put a secret behind `NEXT_PUBLIC_`.
- Mark server-only modules with the **`server-only`** package to fail the build if imported into client code:

```ts
import "server-only"; // top of a module that must never reach the browser
```

---

## 🔒 Middleware / proxy bypass classes

Middleware has had classes of **bypass vulnerabilities** (crafted paths that evade the matcher or skip middleware entirely). Mitigations:

- **Keep Next.js updated** — the team ships regular security releases; subscribe to advisories.
- Never make middleware your **only** auth check — enforce again in Server Components/Actions.
- Be strict with matchers and validate paths you rewrite.

---

## 🌐 SSRF & cache poisoning awareness

- **SSRF** — if you `fetch()` a URL derived from user input, an attacker could make your server hit internal endpoints. Allowlist hosts; never proxy arbitrary user-supplied URLs.
- **Cache poisoning** — be careful caching responses that vary by untrusted headers; don't cache per-user data in shared caches. Scope `cacheTag`s carefully ([Module 07](../07-caching/)).

---

## ✅ Security checklist

- [ ] Every Server Action: authenticate → validate (Zod) → authorize → act
- [ ] `serverActions.allowedOrigins` set for proxied deployments
- [ ] No `dangerouslySetInnerHTML` without DOMPurify
- [ ] CSP + security headers configured
- [ ] Sessions in `httpOnly`/`secure`/`sameSite` cookies, not `localStorage`
- [ ] No secrets behind `NEXT_PUBLIC_`; use `server-only`
- [ ] Next.js kept up to date
- [ ] No fetching of arbitrary user-supplied URLs (SSRF)

---

**Next:** [25 · Advanced Features →](../25-advanced-features/)
