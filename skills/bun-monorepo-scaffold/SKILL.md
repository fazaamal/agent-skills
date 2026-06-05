---
name: bun-monorepo-scaffold
description: >-
  Scaffolds a Bun workspaces monorepo with apps/, packages/, shared TypeScript
  config, and internal workspace dependencies. Use when starting a new monorepo,
  bootstrapping a Bun + TypeScript project from scratch, adding the first app
  or shared package, or when the user asks how to structure a Bun monorepo.
---

# Bun Monorepo Scaffold

Scaffold a **Bun workspaces** monorepo with `apps/` (runnable services) and `packages/` (shared libraries). Pattern derived from production monorepos using Bun 1.x, TypeScript 5.x, and `tsc -b` project references.

## Before you start

Confirm with the user (or infer from context):

| Decision | Default |
|----------|---------|
| Package scope | `@org/` (e.g. `@acme/`) |
| Module system | ESM (`"type": "module"`) |
| First deliverable | One shared package + one app that imports it |
| Runtime | Bun for dev and prod (`bun`, `bun --watch`) |

## Scaffold checklist

Copy and track progress:

```
- [ ] 1. Init repo root (package.json, tsconfig.base.json, .gitignore)
- [ ] 2. Create first package under packages/
- [ ] 3. Create first app under apps/
- [ ] 4. Wire workspace deps (workspace:*)
- [ ] 5. bun install && build && dev smoke test
- [ ] 6. Add README with setup/run commands
```

## Step 1 — Repository root

```bash
mkdir my-monorepo && cd my-monorepo
git init
bun init -y
```

Replace root `package.json` with:

```json
{
  "name": "my-monorepo",
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "devDependencies": {
    "typescript": "^5.8.0"
  }
}
```

Create `tsconfig.base.json`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022"],
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  }
}
```

Root `.gitignore` (minimum):

```
node_modules/
dist/
.env
.env.local
.envrc
*.log
.DS_Store
```

Optional top-level dirs: `scripts/` (repo-wide scripts), `jobs/` (Nomad/K8s), `.github/workflows/`.

## Step 2 — Shared package

```bash
mkdir -p packages/core/src
```

`packages/core/package.json`:

```json
{
  "name": "@org/core",
  "version": "0.1.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "files": ["dist"],
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  },
  "scripts": {
    "build": "tsc -b",
    "dev": "tsc --watch"
  },
  "peerDependencies": {
    "typescript": ">=5.0"
  }
}
```

`packages/core/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src",
    "composite": true
  },
  "include": ["src/**/*"],
  "exclude": ["src/**/*.test.ts"]
}
```

`packages/core/src/index.ts` — export public API only:

```typescript
export function greet(name: string): string {
  return `Hello, ${name}`
}
```

**Package rules**

- Scoped name: `@org/<short-name>` — never unprefixed names that could collide on npm.
- Build with `tsc -b` + `composite: true` so apps can use project references.
- Publishable packages: add `description`, `exports`, `files: ["dist"]`. Internal-only: still follow the same layout.
- Tests: colocate as `*.test.ts`; exclude from `tsconfig` `include` or use a separate `tsconfig.test.json`.

## Step 3 — App (runnable service)

```bash
mkdir -p apps/api/src
```

`apps/api/package.json`:

```json
{
  "name": "api",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "bun run build:deps && bunx tsc -b",
    "build:deps": "bun --cwd=../../packages/core run build",
    "dev": "bun --watch src/index.ts",
    "start": "bun dist/index.js",
    "predev": "bun run build",
    "prestart": "bun run build"
  },
  "dependencies": {
    "@org/core": "workspace:*"
  }
}
```

`apps/api/tsconfig.json`:

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src",
    "composite": true
  },
  "include": ["src/**/*"],
  "exclude": ["src/**/*.test.ts"],
  "references": [{ "path": "../../packages/core" }]
}
```

`apps/api/src/index.ts`:

```typescript
import { greet } from "@org/core"

console.log(greet("world"))
```

Add `apps/api/.env.example` for any env vars the app needs. Never commit `.env`.

**App rules**

- `"private": true` on every app.
- Internal deps: always `"workspace:*"` (Bun resolves to local packages).
- **ESM imports**: use `.js` extensions in TypeScript import paths when `module` is `NodeNext` (e.g. `import { x } from "./config.js"`).
- Dev: prefer `bun --watch src/index.ts` (no bundler needed for most services).
- `predev` / `prestart` hooks ensure deps are built before run.

## Step 4 — Install and verify

```bash
bun install
bun --cwd packages/core run build
bun --cwd apps/api run build
bun --cwd apps/api run dev
```

Expect the greet output. If TypeScript cannot resolve `@org/core`, check:

1. `workspace:*` in app `package.json`
2. `references` in app `tsconfig.json`
3. Package was built (`dist/` exists)

Run from root:

```bash
bun install          # hoists and links workspaces
bun --filter api dev # optional: Bun workspace filter
```

## Step 5 — README

Every new repo needs a root `README.md` with:

- `bun install`
- How to run the first app (`bun --cwd apps/api run dev`)
- Env vars (point to `apps/<app>/.env.example`)
- How to build all packages

## Adding more workspaces later

**New package** — copy `packages/core` layout; add to consuming app `dependencies` + `tsconfig` `references`.

**New app** — copy `apps/api` layout; list package refs in `build:deps` and `tsconfig` `references`.

**Build order** — apps declare `build:deps` that builds referenced packages first. For many packages, chain or use a root script:

```json
"scripts": {
  "build": "bun --filter './packages/*' run build && bun --filter './apps/*' run build"
}
```

## Optional — Docker (monorepo)

Build context is always the **repo root**:

```dockerfile
# Build (from repo root):
#   docker build -f apps/api/Dockerfile -t api:local .
FROM oven/bun:1 AS builder
WORKDIR /repo
COPY package.json bun.lock tsconfig.base.json ./
COPY packages/core/package.json ./packages/core/
COPY apps/api/package.json ./apps/api/
RUN bun install --frozen-lockfile --ignore-scripts
COPY packages/core/tsconfig.json packages/core/src ./packages/core/
COPY apps/api/tsconfig.json apps/api/src ./apps/api/
RUN cd packages/core && bun run build && cd ../../apps/api && bunx tsc -b
```

Copy only the `package.json` files needed for `bun install` first (layer cache). See [reference.md](reference.md) for a full multi-stage template and `.dockerignore`.

## Optional — root scripts and overrides

```json
{
  "scripts": {
    "postinstall": "bun scripts/your-patch.mjs"
  },
  "overrides": {
    "some-package": "1.2.3"
  }
}
```

Use `overrides` to pin transitive deps repo-wide. Use `postinstall` only for required patches (document why).

## Anti-patterns

| Avoid | Prefer |
|-------|--------|
| Business logic only inside app entrypoints | Shared logic in `packages/` |
| `file:../../packages/foo` paths | `workspace:*` protocol |
| Mixing CJS and ESM without reason | `"type": "module"` + NodeNext everywhere |
| Building Docker from `apps/foo/` context | Root context + `-f apps/foo/Dockerfile` |
| Skipping `composite` / `references` | `tsc -b` graph for fast incremental builds |
| Committing `.env` / `.envrc` | `.env.example` only |

## Additional resources

- Full file templates, `.dockerignore`, and multi-package build graph: [reference.md](reference.md)
