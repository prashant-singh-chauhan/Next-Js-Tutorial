# 01 · Prerequisites

> What you should be comfortable with **before** Next.js. You don't need to be an expert — but these are the building blocks the whole framework sits on.

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- React (components, hooks, JSX, Server/Client Components)
- Modern JavaScript (ES2023+) and async
- TypeScript basics
- Node.js & package managers
- Web fundamentals (HTTP, cookies, headers, caching, CDNs)
- The Web `Request`/`Response` APIs

---

## ⚛️ React

Next.js **is** a React framework — everything you build is React components.

You should know:

- **Components** — functions that return JSX.
- **JSX** — the HTML-like syntax (`className` not `class`, `{}` for expressions).
- **Props** — data passed into components.
- **Hooks** — `useState`, `useEffect`, `useRef`, `useContext`, `useReducer`.
- **Server vs Client Components** — the single most important React concept for Next.js 16 (covered deeply in [Module 05](../05-server-client-components/)).

```tsx
// A simple React component
function Greeting({ name }: { name: string }) {
  return <h1>Hello, {name}!</h1>;
}
```

> 👉 If you're rusty on React, work through the React fundamentals first. Next.js assumes it.

---

## 🟨 JavaScript (ES2023+) & async

You'll live in modern JS. Be fluent with:

- **Arrow functions**, destructuring, spread/rest, template literals
- **Modules** — `import` / `export`
- **Optional chaining** `?.` and nullish coalescing `??`
- **Array methods** — `map`, `filter`, `reduce`, `find`

**Async is critical** — Server Components are `async`:

```js
// Promises + async/await
async function getUser(id) {
  const res = await fetch(`https://api.example.com/users/${id}`);
  if (!res.ok) throw new Error("Failed to fetch");
  return res.json();
}
```

Understand: `Promise`, `async`/`await`, `try/catch`, `Promise.all` (parallel work), and the `fetch` API.

---

## 🔷 TypeScript

Next.js in 2026 is **TypeScript-first**. You don't need advanced types, but know:

- Typing variables, functions, props
- `interface` vs `type`
- Generics basics (`Array<T>`, `Promise<T>`)
- Union types (`"a" | "b"`), optional properties (`name?: string`)

```ts
type User = {
  id: string;
  name: string;
  email?: string; // optional
};

function greet(user: User): string {
  return `Hi ${user.name}`;
}
```

Deep-dived in [Module 14](../14-typescript/).

---

## 🟩 Node.js & package managers

- **Node.js v20+** is required for Next.js 16.
- A package manager runs and installs everything. **pnpm** is recommended (fast, disk-efficient), but npm/yarn/bun work too.

```bash
node -v          # should be v20 or higher
pnpm -v          # install: npm i -g pnpm
```

Key concepts: `package.json`, `node_modules`, semver (`^`, `~`), scripts (`pnpm dev`).

---

## 🌐 Web fundamentals

Next.js is a full-stack framework, so server concepts matter:

| Concept | Why it matters |
|---------|----------------|
| **HTTP request/response** | Every page & API call is one |
| **Methods** (GET, POST, …) | Route Handlers dispatch on these |
| **Status codes** (200, 404, 500) | Error handling & redirects |
| **Headers** | Auth, content type, caching |
| **Cookies** | Sessions & auth |
| **Caching & CDNs** | The core of Next.js performance |

---

## 🔧 The Web `Request` / `Response` APIs

Route Handlers and Middleware use the **standard Web platform** `Request`/`Response` objects (the same ones in browsers and modern runtimes):

```ts
// A Route Handler receives a Request, returns a Response
export async function GET(request: Request) {
  const url = new URL(request.url);
  const name = url.searchParams.get("name") ?? "world";
  return Response.json({ message: `Hello, ${name}` });
}
```

Learning these standard APIs pays off everywhere — they're not Next-specific.

---

## ✅ Checklist before moving on

- [ ] I can write a React component with props and `useState`
- [ ] I'm comfortable with `async`/`await` and `fetch`
- [ ] I can add basic TypeScript types
- [ ] Node 20+ and pnpm are installed
- [ ] I understand HTTP requests, cookies, and headers at a high level

---

**Next:** [02 · Getting Started & Project Structure →](../02-getting-started/)
