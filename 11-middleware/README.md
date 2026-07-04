# 11 · Middleware

> Code that runs **before** a request reaches a route — for auth gating, redirects, rewrites, headers, and A/B tests.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- `middleware.ts` — the request interceptor
- The `matcher` config & path filtering
- Rewrites, redirects, headers & cookies
- Auth gating, geolocation, A/B testing, bots
- `NextResponse.next/redirect/rewrite/json`
- The Edge runtime & its limits
- Security awareness & proxy config

---

## 🚦 `middleware.ts`

A single file at the project root (next to `app/`) that runs on matching requests **before** rendering:

```ts
// middleware.ts
import { NextRequest, NextResponse } from "next/server";

export function middleware(request: NextRequest) {
  console.log("Incoming:", request.nextUrl.pathname);
  return NextResponse.next(); // continue to the route
}
```

---

## 🎯 The `matcher` config

Limit which paths run middleware — crucial for performance. Skip static assets:

```ts
export const config = {
  matcher: [
    // run on everything except static files, images, and _next internals
    "/((?!_next/static|_next/image|favicon.ico|.*\\.(?:png|jpg|svg)$).*)",
  ],
};
```

Or target specific routes:

```ts
export const config = {
  matcher: ["/dashboard/:path*", "/admin/:path*"],
};
```

---

## 🔀 The four response actions

```ts
NextResponse.next();                         // continue
NextResponse.redirect(new URL("/login", request.url)); // send a redirect
NextResponse.rewrite(new URL("/maintenance", request.url)); // serve different content, same URL
NextResponse.json({ error: "Blocked" }, { status: 403 });   // respond directly
```

- **Redirect** — the URL in the browser changes.
- **Rewrite** — the URL stays; different content is served (great for proxies, A/B, maintenance pages).

### Setting headers & cookies

```ts
export function middleware(request: NextRequest) {
  const response = NextResponse.next();

  // response header
  response.headers.set("x-custom", "value");

  // cookie
  response.cookies.set("visited", "true", { httpOnly: true, maxAge: 3600 });

  // forward a header to the route/server
  const requestHeaders = new Headers(request.headers);
  requestHeaders.set("x-user-id", "123");
  return NextResponse.next({ request: { headers: requestHeaders } });
}
```

---

## 🔐 Auth gating

The most common use — redirect unauthenticated users:

```ts
export function middleware(request: NextRequest) {
  const token = request.cookies.get("session")?.value;
  const isProtected = request.nextUrl.pathname.startsWith("/dashboard");

  if (isProtected && !token) {
    const loginUrl = new URL("/login", request.url);
    loginUrl.searchParams.set("from", request.nextUrl.pathname);
    return NextResponse.redirect(loginUrl);
  }
  return NextResponse.next();
}

export const config = { matcher: ["/dashboard/:path*"] };
```

> ⚠️ Middleware is a **coarse gate**, not the final authority. Middleware should do lightweight checks (does a token cookie exist?); do the **real** authorization in Server Components and Actions ([Module 18](../18-authentication/)). Never treat middleware as your only auth check.

---

## 🌍 Geolocation & A/B testing

```ts
export function middleware(request: NextRequest) {
  // Geo (provided by your host, e.g. Vercel)
  const country = request.headers.get("x-vercel-ip-country") ?? "US";
  if (country === "FR") {
    return NextResponse.rewrite(new URL("/fr", request.url));
  }

  // A/B test via cookie
  const bucket = request.cookies.get("bucket")?.value ?? (Math.random() < 0.5 ? "a" : "b");
  const res = NextResponse.rewrite(new URL(`/home-${bucket}`, request.url));
  res.cookies.set("bucket", bucket);
  return res;
}
```

### Bot handling

```ts
const ua = request.headers.get("user-agent") ?? "";
if (/bot|crawler|spider/i.test(ua)) {
  // serve a lightweight version, rate-limit, etc.
}
```

---

## ⚡ The Edge runtime & limits

Middleware runs on the **Edge runtime** by default — lightweight and globally distributed, but with **limits**:

- No Node.js APIs (`fs`, native modules)
- No heavy computation (keep it fast — it runs on every matched request)
- A subset of Web APIs only

Keep middleware **thin**: read a cookie, check a header, redirect/rewrite. Don't query databases or run expensive logic there.

---

## 🛡️ Security awareness

- Middleware has historically been a target for **bypass vulnerabilities** (crafted paths skipping the matcher). **Keep Next.js patched** — security releases are frequent.
- Never rely on middleware alone for authorization; enforce again server-side.
- Be careful rewriting to internal paths based on user input (avoid SSRF/path traversal).

---

## 🔧 Proxy configuration (Next 16)

Next 16 improved proxy/rewrite handling. When self-hosting behind a reverse proxy, configure trusted origins and forwarded headers so redirects, `allowedOrigins`, and IP detection work correctly. See [Module 13](../13-configuration/) and [Module 26](../26-deployment/).

---

## ✅ Key takeaways

- One `middleware.ts` runs before matched routes.
- Always set a **`matcher`** to avoid running on static assets.
- Use `next` / `redirect` / `rewrite` / `json` to control the request.
- Great for coarse auth gates, redirects, geo, and A/B — but **enforce real auth server-side**.
- Keep it fast (Edge runtime) and keep Next.js patched.

---

**Next:** [12 · Runtimes & Server APIs →](../12-runtimes-server-apis/)
