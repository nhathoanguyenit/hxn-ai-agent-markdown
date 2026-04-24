---
name: typescript
description: |
  TypeScript/JavaScript development guidance covering project structure, build tools,
  type system best practices, testing (Vitest/Jest), modern language features,
  error handling, and performance patterns. Activate when working on TypeScript or
  JavaScript projects, writing TS/JS code, or setting up Node.js build configurations.
---

# TypeScript Skill

Comprehensive guidance for TypeScript and JavaScript development. This skill covers conventions, tools, and patterns for writing type-safe, idiomatic, maintainable code.

## Project Structure

### Node.js / NPM Standard Layout
```
project-root/
├── package.json
├── tsconfig.json
├── vitest.config.ts           # or jest.config.ts
├── eslint.config.js           # flat config (ESLint 9+)
├── src/
│   ├── index.ts               # Entry point
│   ├── app.ts
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── models/
│   ├── middleware/
│   ├── utils/
│   └── types/                 # Shared type definitions
│       └── index.ts
├── tests/
│   ├── unit/
│   └── integration/
├── scripts/                   # Build/helper scripts
└── README.md
```

### Framework-Specific Structures

**React (Vite)**
```
├── src/
│   ├── components/
│   ├── hooks/
│   ├── pages/          # or routes/
│   ├── store/          # state management (Zustand, Redux, etc.)
│   ├── api/            # API client code
│   └── styles/
```

**Next.js (App Router)**
```
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── api/
│   │   └── (routes)/
│   ├── components/
│   ├── lib/
│   └── styles/
```

### Package Naming
- NPM packages: `@scope/package-name` (scoped), kebab-case
- Internal modules: camelCase files, PascalCase components/classes
- Avoid barrel files (`index.ts`) that re-export everything—they hurt tree-shaking

## TypeScript Configuration

### Recommended tsconfig.json
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist", "tests"]
}
```

**Key flags explained:**
- `strict: true` — enables all strict checks (non-nullable types, no implicit any, etc.)
- `noUncheckedIndexedAccess` — forces handling of `undefined` from indexed access
- `exactOptionalPropertyTypes` — prevents `undefined` being assigned to optional properties
- `moduleResolution: "bundler"` — for Vite/Webpack/tsup; use `"node16"` for pure Node.js ESM

## Type System Best Practices

### Prefer Primitives, Not Wrapper Types
```typescript
// Bad
const id: Number = 1;
const isActive: Boolean = true;

// Good
const id: number = 1;
const isActive: boolean = true;
```

### Use `type` for Unions/Tuples, `interface` for Objects
```typescript
// type for unions, intersections, mapped types, and tuples
type Status = "idle" | "loading" | "success" | "error";
type Point = readonly [number, number];
type ApiResponse<T> = { data: T; error: null } | { data: null; error: string };

// interface for object shapes that may be extended
interface User {
  readonly id: string;
  email: string;
  name: string;
  createdAt: Date;
}
```

### Discriminated Unions for State
```typescript
// Prefer this over boolean flags or optional fields
type RequestState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: string };

// Exhaustive matching
function handleState<T>(state: RequestState<T>): string {
  switch (state.status) {
    case "idle": return "Waiting...";
    case "loading": return "Loading...";
    case "success": return `Got ${state.data}`;
    case "error": return `Failed: ${state.error}`;
  }
}
```

### Utility Types (use built-ins, don't reinvent)
```typescript
type PartialUser = Partial<User>;        // all optional
type ReadonlyUser = Readonly<User>;      // all readonly
type UserName = Pick<User, "name" | "email">;
type UserWithoutTimestamps = Omit<User, "createdAt">;
type NameOrEmail = Record<"name" | "email", string>;
type DeepPartial<T> = T extends object ? { [P in keyof T]?: DeepPartial<T[P]> } : T;
```

### Generics
```typescript
// Good: constrained, useful generic
function firstOrNull<T>(items: readonly T[]): T | null {
  return items.length > 0 ? items[0] : null;
}

// Use as const for literal types
const ROLES = ["admin", "user", "viewer"] as const;
type Role = (typeof ROLES)[number]; // "admin" | "user" | "viewer"
```

## Coding Conventions

### Naming
| Element | Convention | Example |
|---------|-----------|---------|
| Variables/Functions | camelCase | `getUser()`, `orderItems` |
| Classes/Components | PascalCase | `UserService`, `OrderCard` |
| Constants (runtime) | camelCase | `maxRetryCount` |
| Constants (compile-time) | UPPER_SNAKE_CASE | `API_BASE_URL` |
| Types/Interfaces | PascalCase | `UserProfile`, `ApiResponse` |
| Enums | PascalCase (type), PascalCase (values) | `enum Status { Idle, Loading }` |
| Files (modules) | camelCase or kebab-case | `user-service.ts`, `apiClient.ts` |
| React components | PascalCase file | `UserProfile.tsx` |

### Formatting
- Indent: 2 spaces
- Line length: max 100 characters
- Semicolons: required
- Quotes: single quotes (default in Prettier/ESLint)
- Trailing commas: all (cleaner diffs)
- Use Prettier with consistent config
- Avoid `any` — use `unknown` and narrow with type guards

## Modern ECMAScript & TypeScript Features

| Legacy | Modern Replacement |
|--------|-------------------|
| `var` | `const` / `let` (prefer `const`) |
| `function() {}` | Arrow functions `() => {}` |
| `for (let i = 0; i < arr.length; i++)` | `for...of`, `Array.forEach()`, `.map()` |
| `.then().catch()` | `async` / `await` |
| `||` for defaults | `??` (nullish coalescing) |
| `&&` for conditional access | `?.` (optional chaining) |
| `arguments` object | Rest params `...args` |
| `object.prop in obj` | `Object.hasOwn(obj, "prop")` (ES2022) |
| `new Array(10).fill(0)` | `Array.from({ length: 10 }, () => 0)` |
| String concatenation | Template literals `` `Hello ${name}` `` |

```typescript
// Good: modern patterns
const user = await api.getUser(id);
const displayName = user?.profile?.name ?? "Anonymous";
const { id: userId, email, ...rest } = user;
```

## Error Handling

### Never Throw Non-Errors
```typescript
// Bad
throw "something went wrong";
throw { code: 500 };

// Good
throw new Error("Something went wrong");
throw new ApiError(500, "Failed to fetch user");
```

### Result Pattern (Recommended for business logic)
```typescript
type Result<T, E = Error> = { ok: true; value: T } | { ok: false; error: E };

function parseJson(input: string): Result<unknown> {
  try {
    return { ok: true, value: JSON.parse(input) };
  } catch (err) {
    return { ok: false, error: err instanceof Error ? err : new Error(String(err)) };
  }
}

// Usage
const result = parseJson('{"key": "value"}');
if (!result.ok) {
  console.error(result.error);
  return;
}
console.log(result.value);
```

### Async Error Boundaries
```typescript
// Wrap async route handlers to avoid uncaught rejections
function asyncHandler(fn: (req: Request, res: Response) => Promise<void>) {
  return (req: Request, res: Response, next: NextFunction) => {
    fn(req, res, next).catch(next);
  };
}
```

## Testing

### Vitest (Recommended) / Jest

```typescript
// vitest.config.ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    globals: true,
    environment: "node", // or "jsdom" for browser code
    include: ["tests/**/*.test.ts"],
    coverage: {
      provider: "v8",
      include: ["src/**/*.ts"],
    },
  },
});
```

### Test Patterns
```typescript
import { describe, it, expect, vi, beforeEach } from "vitest";

describe("UserService", () => {
  describe("findById()", () => {
    it("returns user when found", async () => {
      // Arrange
      const repo = { findById: vi.fn().mockResolvedValue({ id: "1", name: "Alice" }) };
      const service = new UserService(repo);

      // Act
      const result = await service.findById("1");

      // Assert
      expect(result).toMatchObject({ id: "1", name: "Alice" });
      expect(repo.findById).toHaveBeenCalledWith("1");
    });

    it("throws NotFoundError when user does not exist", async () => {
      const repo = { findById: vi.fn().mockResolvedValue(null) };
      const service = new UserService(repo);

      await expect(service.findById("999")).rejects.toThrow(NotFoundError);
    });
  });
});
```

### Mocking Guidelines
- Mock external boundaries (DB, HTTP, file system) — not internals
- Use `vi.fn()` for simple mocks, `vi.spyOn()` for partial mocks
- Avoid `vi.mock()` hoisting when possible; prefer dependency injection
- Clear mocks in `beforeEach` to prevent test pollution

### Coverage Targets
- Unit tests: 80%+ line coverage
- Integration tests for critical paths (auth, payment, data access)
- E2E tests for user-facing flows (Puppeteer, Playwright)

## Node.js Patterns

### ES Modules (preferred over CommonJS)
```json
// package.json
{
  "type": "module",
  "exports": {
    ".": "./dist/index.js",
    "./utils": "./dist/utils/index.js"
  }
}
```

### Environment Variables
```typescript
// Use Zod for validated env vars
import { z } from "zod";

const envSchema = z.object({
  NODE_ENV: z.enum(["development", "production", "test"]).default("development"),
  PORT: z.coerce.number().int().positive().default(3000),
  DATABASE_URL: z.string().url(),
  API_KEY: z.string().min(1),
});

export const env = envSchema.parse(process.env);
```

### Async Local Storage (for request context)
```typescript
import { AsyncLocalStorage } from "async_hooks";

export const requestContext = new AsyncLocalStorage<{ requestId: string; userId: string }>();

// In middleware
app.use((req, res, next) => {
  requestContext.run({ requestId: crypto.randomUUID(), userId: req.user.id }, next);
});

// Anywhere in the call chain
const ctx = requestContext.getStore();
log.info(`Request ${ctx?.requestId} completed`);
```

## Performance Patterns

- Use `Map` / `Set` over plain objects for frequent lookups/deletes
- Avoid `JSON.parse(JSON.stringify(obj))` for deep cloning — use `structuredClone()`
- Prefer `ReadonlyArray<T>` / `readonly T[]` for function parameters that shouldn't mutate
- Use lazy initialization for expensive singletons:
  ```typescript
  let db: Database | null = null;
  export function getDb(): Database {
    if (!db) db = new Database(env.DATABASE_URL);
    return db;
  }
  ```
- Avoid unnecessary re-renders in React: `useMemo`, `useCallback`, `React.memo`

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| `any` type | Use `unknown` + type narrowing, or proper generics |
| Mutable `const` objects | `const user = { name: "A" }` — const prevents reassignment, not mutation. Use `as const` or `Readonly<>` |
| `==` (loose equality) | Always use `===` / `!==` |
| Floating point math | Use a library like `decimal.js` for currency |
| Callback hell | `async/await` with `try/catch` |
| Unhandled promise rejections | Always `.catch()` or `await` with try/catch |
| Large `node_modules` | Use modern tools (pnpm, tsup, or Node.js built-in test runner) |
| Forgetting `await` in async functions | Enable `no-floating-promises` in ESLint |
| `var` or `let` when `const` would do | Prefer `const` by default; use `let` only when reassigning |
| Over-engineering types | Favor inferred types; explicit types only at public API boundaries |
