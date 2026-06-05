# Semantic Release — Reference

Replace placeholders: `<org>`, `<app-name>`, registry host if not GHCR.

## Full `release-app-images.yml`

```yaml
name: Release app images to GHCR

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: write
  packages: write

concurrency:
  group: release-app-images-${{ github.ref }}
  cancel-in-progress: false

jobs:
  detect_apps:
    name: Detect changed apps with Dockerfiles
    runs-on: ubuntu-latest
    outputs:
      apps_json: ${{ steps.detect.outputs.apps_json }}
      all_apps_json: ${{ steps.detect.outputs.all_apps_json }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Detect apps
        id: detect
        shell: bash
        run: |
          node -e '
            const fs = require("fs");
            const path = require("path");
            const { execSync } = require("child_process");
            const appsDir = path.join(process.cwd(), "apps");
            const appsWithDockerfile = fs.existsSync(appsDir)
              ? fs.readdirSync(appsDir, { withFileTypes: true })
                  .filter((d) => d.isDirectory())
                  .map((d) => d.name)
                  .filter((name) => fs.existsSync(path.join(appsDir, name, "Dockerfile")))
              : [];

            process.stdout.write(`all_apps_json=${JSON.stringify(appsWithDockerfile)}\n`);

            const eventName = process.env.GITHUB_EVENT_NAME || "";
            if (eventName === "workflow_dispatch") {
              process.stdout.write(`apps_json=${JSON.stringify(appsWithDockerfile)}\n`);
              process.exit(0);
            }

            const before = process.env.GITHUB_EVENT_BEFORE || "";
            const sha = process.env.GITHUB_SHA || "HEAD";
            let rangeStart = before;

            if (!rangeStart || /^0+$/.test(rangeStart)) {
              try {
                rangeStart = execSync("git rev-list --max-parents=0 HEAD", { encoding: "utf8" }).trim();
              } catch {
                rangeStart = "";
              }
            }

            let changedFiles = "";
            try {
              if (rangeStart) {
                changedFiles = execSync(`git diff --name-only ${rangeStart} ${sha}`, { encoding: "utf8" });
              } else {
                changedFiles = execSync(`git diff --name-only HEAD~1 ${sha}`, { encoding: "utf8" });
              }
            } catch {
              process.stdout.write(`apps_json=${JSON.stringify(appsWithDockerfile)}\n`);
              process.exit(0);
            }

            const changedApps = new Set();
            for (const file of changedFiles.split("\n")) {
              if (!file.startsWith("apps/")) continue;
              const parts = file.split("/");
              if (parts.length < 2) continue;
              changedApps.add(parts[1]);
            }

            const apps = appsWithDockerfile.filter((name) => changedApps.has(name));
            process.stdout.write(`apps_json=${JSON.stringify(apps)}\n`);
          ' >> "$GITHUB_OUTPUT"
        env:
          GITHUB_EVENT_NAME: ${{ github.event_name }}
          GITHUB_EVENT_BEFORE: ${{ github.event.before }}
          GITHUB_SHA: ${{ github.sha }}

  release_and_publish:
    name: Release and publish (${{ matrix.app }})
    needs: detect_apps
    runs-on: ubuntu-latest
    if: ${{ needs.detect_apps.outputs.apps_json != '[]' }}
    strategy:
      fail-fast: false
      matrix:
        app: ${{ fromJSON(needs.detect_apps.outputs.apps_json) }}

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: Install semantic-release tooling (isolated)
        shell: bash
        run: |
          rm -rf tmp-semrel
          mkdir -p tmp-semrel
          cd tmp-semrel
          npm init -y >/dev/null
          npm install --no-save \
            semantic-release \
            @semantic-release/commit-analyzer \
            @semantic-release/release-notes-generator \
            @semantic-release/github \
            @semantic-release/exec \
            conventional-changelog-conventionalcommits

      - name: Semantic release (${{ matrix.app }})
        id: release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        shell: bash
        run: |
          rm -f "apps/${{ matrix.app }}/.next-version"
          NODE_PATH="$PWD/tmp-semrel/node_modules" \
            node "$PWD/tmp-semrel/node_modules/semantic-release/bin/semantic-release.js" \
              --extends "./apps/${{ matrix.app }}/.releaserc.json"

          if [ -f "apps/${{ matrix.app }}/.next-version" ]; then
            VERSION="$(cat "apps/${{ matrix.app }}/.next-version")"
            echo "released_version=$VERSION" >> "$GITHUB_OUTPUT"
            echo "did_release=true" >> "$GITHUB_OUTPUT"
          else
            echo "did_release=false" >> "$GITHUB_OUTPUT"
          fi

      - name: Log in to GHCR
        if: ${{ steps.release.outputs.did_release == 'true' }}
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - uses: docker/setup-qemu-action@v3
        if: ${{ steps.release.outputs.did_release == 'true' }}

      - uses: docker/setup-buildx-action@v3
        if: ${{ steps.release.outputs.did_release == 'true' }}

      - name: Build and push
        if: ${{ steps.release.outputs.did_release == 'true' }}
        uses: docker/build-push-action@v6
        with:
          context: .
          file: apps/${{ matrix.app }}/Dockerfile
          platforms: linux/arm64
          push: true
          tags: ghcr.io/<org>/${{ matrix.app }}:${{ steps.release.outputs.released_version }}

  prune_images:
    name: Prune GHCR (${{ matrix.app }})
    needs: [detect_apps, release_and_publish]
    if: always() && needs.detect_apps.outputs.all_apps_json != '[]'
    runs-on: ubuntu-latest
    concurrency:
      group: prune-ghcr-${{ matrix.app }}
      cancel-in-progress: false
    strategy:
      fail-fast: false
      matrix:
        app: ${{ fromJSON(needs.detect_apps.outputs.all_apps_json) }}
    permissions:
      packages: write
    steps:
      - name: Prune images
        uses: dataaxiom/ghcr-cleanup-action@v1
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          owner: <org>
          package: ${{ matrix.app }}
          delete-tags: ^\d+\.\d+\.\d+$
          use-regex: true
          keep-n-tagged: 2
          validate: true
          delete-partial-images: true
          delete-orphaned-images: true
          delete-untagged: true
```

Adjust `platforms` (`linux/amd64`, multi-arch) per target infra.

## `.releaserc.json` with `package.json` version sync

Optional — keeps `apps/<app>/package.json` `version` aligned with the release:

```json
{
  "branches": ["main"],
  "tagFormat": "<app-name>@${version}",
  "plugins": [
    ["@semantic-release/commit-analyzer", { "preset": "conventionalcommits" }],
    ["@semantic-release/release-notes-generator", { "preset": "conventionalcommits" }],
    [
      "@semantic-release/exec",
      {
        "prepareCmd": "node -e \"const fs=require('fs');const p='apps/<app-name>/package.json';const j=JSON.parse(fs.readFileSync(p));j.version='${nextRelease.version}';fs.writeFileSync(p,JSON.stringify(j,null,2)+'\\n')\"",
        "successCmd": "node -e \"require('fs').writeFileSync('apps/<app-name>/.next-version', '${nextRelease.version}')\""
      }
    ],
    [
      "@semantic-release/github",
      {
        "successComment": false,
        "failComment": false,
        "releasedLabels": false
      }
    ]
  ]
}
```

If `prepareCmd` mutates `package.json`, add a follow-up commit step or use `@semantic-release/git` (only if you accept bot commits on `main`).

## Tags-only workflow (no Docker)

Minimal variant — drop `Dockerfile` detection and image steps; keep matrix + `.releaserc.json`:

```yaml
# detect: all apps with .releaserc.json instead of Dockerfile
.filter((name) => fs.existsSync(path.join(appsDir, name, ".releaserc.json")))
```

Remove GHCR login/build/prune jobs.

## Package publish workflow (contrast)

For `packages/<lib>/` on GitHub Packages — **not** semantic-release per app:

```yaml
on:
  push:
    branches: [main]
    paths: ["packages/<lib>/**"]
  workflow_dispatch:
    inputs:
      version: { description: "Semver", required: true, type: string }

# Version from input or package.json; publish from staging dir without workspace:*
```

Key rules:

- `npm publish` from a temp dir copying `package.json`, `dist/`, `README.md` only.
- Set version with `node -e` on `package.json` — avoid `npm version` in a Bun workspace (fails on `workspace:*` siblings).
- Tag format for manual releases: `<lib-name>-v1.2.3` (convention, not enforced by semantic-release).

## Conventional commit examples

```
feat(api): expose POST /users endpoint
fix(api): handle empty request body

feat(worker)!: remove legacy queue format

BREAKING CHANGE: worker job payload schema changed

chore(deps): bump typescript
docs(api): update README setup section
```

## Detection logic summary

| Trigger | Apps selected |
|---------|---------------|
| `push` to `main` | Apps with `Dockerfile` **and** files changed under `apps/<name>/` in push range |
| `workflow_dispatch` | All apps with `Dockerfile` |
| Diff failure | Fallback: all apps with `Dockerfile` |

Changes only in `packages/` do **not** trigger an app release unless that app's directory also changed (or dispatch is used).

## GHCR package naming

- GHCR package name = app directory name (e.g. `api`, `worker`).
- Full image: `ghcr.io/<org>/api:1.0.0`
- Git tag: `api@1.0.0` (different from image tag — image uses semver segment only)

## Permissions and secrets

| Secret / token | Purpose |
|----------------|---------|
| `GITHUB_TOKEN` (default) | Tags, releases, GHCR push (with `packages: write`) |
| Custom PAT | Only if org policy blocks default token for package delete/prune |

`contents: write` is required for semantic-release to create tags and GitHub releases.
