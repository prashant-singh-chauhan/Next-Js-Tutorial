# 22 · Testing

> Unit, component, and end-to-end testing for Next.js — including the tricky bits (Server Components, Actions, middleware).

[← Back to all modules](../README.md)

---

## 🎯 What this module covers

- Unit/component: Vitest / Jest + React Testing Library
- Testing Server Components & Server Actions
- MSW for network mocking
- Playwright / Cypress for E2E
- Testing middleware & Route Handlers
- Accessibility & visual regression
- CI integration

---

## 🧪 Unit & component testing

**Vitest** is the modern default (fast, ESM-native). Pair with **React Testing Library**:

```bash
pnpm add -D vitest @testing-library/react @testing-library/jest-dom jsdom @vitejs/plugin-react
```

```ts
// vitest.config.ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  test: { environment: "jsdom", globals: true, setupFiles: "./vitest.setup.ts" },
});
```

```tsx
// button.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { Counter } from "./counter";

test("increments", async () => {
  render(<Counter />);
  await userEvent.click(screen.getByRole("button"));
  expect(screen.getByText("Count: 1")).toBeInTheDocument();
});
```

> **Jest** works too, but needs more config for ESM/Next. New projects tend to pick Vitest.

---

## 🖥️ Testing Server Components & Actions

This is the honest, tricky part:

- **Async Server Components** aren't fully supported by RTL yet. The pragmatic split:
  - Extract logic (data shaping, formatting) into **plain functions** and unit-test those.
  - Test the **presentational Client Components** with RTL by passing props.
  - Cover the **rendered result** with **E2E** (Playwright) — the most reliable way to test a full Server Component page.

- **Server Actions** are just async functions — test them directly, mocking the DB:

```ts
import { createTodo } from "@/app/actions";
import { vi } from "vitest";

vi.mock("@/lib/db", () => ({ db: { todo: { create: vi.fn() } } }));

test("creates a todo", async () => {
  const fd = new FormData();
  fd.set("title", "Test");
  await createTodo(null, fd);
  // assert db.todo.create was called with the right data
});
```

---

## 🌐 MSW — mock the network

Mock Service Worker intercepts `fetch` so tests don't hit real APIs:

```ts
import { setupServer } from "msw/node";
import { http, HttpResponse } from "msw";

const server = setupServer(
  http.get("https://api.example.com/user", () => HttpResponse.json({ name: "Ada" }))
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

Works for both component tests and E2E.

---

## 🎭 End-to-end with Playwright

The best way to test real Next.js behavior — navigation, forms, auth, Server Components, all together:

```bash
pnpm create playwright
```

```ts
// e2e/auth.spec.ts
import { test, expect } from "@playwright/test";

test("user can log in", async ({ page }) => {
  await page.goto("/login");
  await page.getByLabel("Email").fill("user@example.com");
  await page.getByLabel("Password").fill("secret");
  await page.getByRole("button", { name: "Sign in" }).click();
  await expect(page).toHaveURL("/dashboard");
  await expect(page.getByRole("heading")).toContainText("Welcome");
});
```

Playwright starts your dev/prod server, drives a real browser, and tests the actual rendered app. **Cypress** is a solid alternative with a great interactive runner.

---

## 🔌 Testing middleware & Route Handlers

**Route Handlers** — import and call them with a `Request`:

```ts
import { GET } from "@/app/api/hello/route";

test("returns greeting", async () => {
  const res = await GET(new Request("http://localhost/api/hello?name=Ada") as any);
  expect(await res.json()).toEqual({ message: "Hello, Ada" });
});
```

**Middleware** — call the exported function with a mock `NextRequest`, assert the returned response (redirect/rewrite). For realistic coverage, verify gating behavior in **E2E** too.

---

## ♿ Accessibility & visual regression

- **Accessibility** — `@axe-core/playwright` or `jest-axe` catches a11y violations:

  ```ts
  import AxeBuilder from "@axe-core/playwright";
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
  ```

- **Visual regression** — Playwright screenshots compare pixels across runs:

  ```ts
  await expect(page).toHaveScreenshot("home.png");
  ```

---

## 🔄 CI integration

Run tests on every push (GitHub Actions example):

```yaml
# .github/workflows/test.yml
name: Test
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install
      - run: pnpm test          # Vitest
      - run: pnpm exec playwright install --with-deps
      - run: pnpm exec playwright test
```

---

## ✅ Key takeaways

- **Vitest + RTL** for units/components; **Playwright** for E2E.
- Async Server Components are best covered by **E2E**; extract logic into testable functions.
- Server Actions & Route Handlers are functions — call them directly, mock the DB.
- Use **MSW** to mock the network; add **a11y** and **visual** checks.
- Wire it all into **CI**.

---

**Next:** [23 · Error Handling & Resilience →](../23-error-handling/)
