# Bun Monorepo — Reference Templates

Copy-paste templates for common layouts. Adjust `@org/` scope and names.

## Target directory layout

```
my-monorepo/
├── package.json
├── bun.lock
├── tsconfig.base.json
├── .gitignore
├── README.md
├── scripts/                  # optional repo-wide scripts
├── apps/
│   └── api/
│       ├── package.json
│       ├── tsconfig.json
│       ├── .env.example
│       ├── Dockerfile        # optional
│       └── src/
│           └── index.ts
└── packages/
    └── core/
        ├── package.json
        ├── tsconfig.json
        └── src/
            └── index.ts
```

## Root package.json (extended)

```json
{
  "name": "my-monorepo",
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "scripts": {
    "build": "bun --filter './packages/*' run build && bun --filter './apps/*' run build",
    "dev:api": "bun --cwd apps/api run dev"
  },
  "devDependencies": {
    "typescript": "^5.8.0"
  }
}
```

## Package with optional devDependency on @types/node

```json
{
  "name": "@org/core",
  "version": "0.1.0",
  "description": "Shared core utilities.",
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
  "devDependencies": {
    "@types/node": "^20.0.0"
  },
  "peerDependencies": {
    "typescript": ">=5.0"
  },
  "peerDependenciesMeta": {
    "typescript": { "optional": true }
  }
}
```

## App with multiple package dependencies

`apps/worker/package.json`:

```json
{
  "name": "worker",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "build:deps": "bun --cwd=../../packages/core run build && bun --cwd=../../packages/utils run build",
    "build": "bun run build:deps && bunx tsc -b",
    "dev": "bun --watch src/index.ts",
    "start": "bun dist/index.js",
    "predev": "bun run build",
    "prestart": "bun run build"
  },
  "dependencies": {
    "@org/core": "workspace:*",
    "@org/utils": "workspace:*",
    "zod": "^3.23.0"
  }
}
```

`apps/worker/tsconfig.json` references:

```json
{
  "references": [
    { "path": "../../packages/core" },
    { "path": "../../packages/utils" }
  ]
}
```

## Alternative app bundler (tsup)

Some apps use `tsup` instead of `tsc -b` when a single-file CJS bundle is desired:

```json
{
  "scripts": {
    "build": "bun tsup src/index.ts --format cjs --dts --out-dir dist",
    "dev": "bun --watch run src/index.ts"
  },
  "devDependencies": {
    "tsup": "^8.4.0",
    "typescript": "^5.8.0"
  }
}
```

Prefer `tsc -b` when the app imports workspace packages (project references stay in sync).

## .dockerignore (monorepo)

```
.git
.gitignore
.cursor
**/.env
**/.env.*
**/.envrc
**/node_modules
**/dist
**/*.md

# Shrink context: exclude app/package trees, then un-ignore what the Dockerfile COPYs
apps/*/
!apps/api/
packages/*/
!packages/core/
```

Adjust `!` lines to match packages copied in the Dockerfile.

## Multi-stage Dockerfile (full)

```dockerfile
# Build (from repo root):
#   docker build -f apps/api/Dockerfile -t api:local .
# Run:
#   docker run --rm --env-file apps/api/.env api:local

FROM oven/bun:1 AS builder
WORKDIR /repo

COPY package.json bun.lock tsconfig.base.json ./
COPY packages/core/package.json ./packages/core/
COPY apps/api/package.json ./apps/api/
RUN bun install --frozen-lockfile --ignore-scripts

COPY packages/core/tsconfig.json ./packages/core/
COPY packages/core/src ./packages/core/src
COPY apps/api/tsconfig.json ./apps/api/
COPY apps/api/src ./apps/api/src

RUN cd packages/core && bun run build \
  && cd ../../apps/api && bunx tsc -b

FROM oven/bun:1-slim AS runner
WORKDIR /repo

COPY --from=builder /repo/package.json /repo/bun.lock ./
COPY --from=builder /repo/apps/api/package.json ./apps/api/
COPY --from=builder /repo/packages/core/package.json ./packages/core/
RUN bun install --frozen-lockfile --production --ignore-scripts

COPY --from=builder /repo/apps/api/dist ./apps/api/dist
COPY --from=builder /repo/packages/core/dist ./packages/core/dist

ENV NODE_ENV=production
WORKDIR /repo/apps/api
CMD ["bun", "run", "dist/index.js"]
```

## Bun workspace commands

| Task | Command |
|------|---------|
| Install all | `bun install` |
| Run script in one workspace | `bun --cwd apps/api run dev` |
| Filter by name | `bun --filter api run build` |
| Filter all packages | `bun --filter './packages/*' run build` |
| Add dep to one workspace | `cd apps/api && bun add zod` |
| Add workspace dep | `"@org/core": "workspace:*"` in package.json, then `bun install` |

## TypeScript project references graph

```
tsconfig.base.json
    ↑ extends
packages/core/tsconfig.json  (composite: true)
    ↑ references
apps/api/tsconfig.json       (composite: true)
```

Build order: packages first, then apps. `tsc -b` at the app level builds referenced projects automatically when needed.

## Naming conventions

| Kind | Pattern | Example |
|------|---------|---------|
| Shared package | `@org/<domain>` | `@acme/auth`, `@acme/db` |
| Runnable app | short kebab-case, unscoped | `api`, `worker`, `post-bot` |
| Private apps | `"private": true` | always for `apps/*` |

## Verification script

After scaffold, run:

```bash
set -e
bun install
bun --cwd packages/core run build
test -f packages/core/dist/index.js
bun --cwd apps/api run build
test -f apps/api/dist/index.js
bun --cwd apps/api run start
```

Expected: app starts and prints output from the shared package.
