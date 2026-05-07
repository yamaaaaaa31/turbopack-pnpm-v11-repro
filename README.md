# Turbopack fails to resolve `next/package.json` with pnpm v11 `enableGlobalVirtualStore`

Minimal reproduction for a Turbopack issue with pnpm v11's `enableGlobalVirtualStore: true`.

## Symptom

`next dev` fails to compile because Turbopack cannot find `next/package.json`:

```
Error: Next.js inferred your workspace root, but it may not be correct.
We couldn't find the Next.js package (next/package.json) from the project directory:
  <project>/app
Filesystem root used for resolution: <project>
To fix this, set turbopack.root in your Next.js config,
or ensure the Next.js package is resolvable from the project directory.
```

This does not happen with the webpack dev mode (`next dev --webpack`).

## Reproduction

Requires Node.js with [Corepack](https://nodejs.org/api/corepack.html) enabled
(`corepack enable`). The pnpm version is pinned via `packageManager` in
`package.json`.

```bash
git clone https://github.com/<your-name>/turbopack-pnpm-v11-repro.git
cd turbopack-pnpm-v11-repro
pnpm install
pnpm dev
# open http://localhost:3000
```

The error appears in the terminal as soon as the app route is requested.

## Why this happens

`pnpm-workspace.yaml` enables pnpm v11's global virtual store:

```yaml
enableGlobalVirtualStore: true
```

With this flag, `node_modules/next` is a symlink whose real path is **outside**
the project root, e.g.:

```
node_modules/next
  -> ~/Library/pnpm/store/v11/links/.../node_modules/next
```

Turbopack appears to refuse to resolve `next/package.json` through this
symlink and reports the project as if Next.js itself were not installed.

## Workaround (and why it is not great)

Setting `turbopack.root` to the project directory is **not** sufficient — the
real path of `node_modules/next/package.json` lives outside it.

A working but ugly workaround is to set `turbopack.root` to the common
ancestor of the project root and the real path of `node_modules/next/package.json`,
which can be as broad as the user's home directory. That defeats the purpose
of the security/performance scoping documented for `turbopack.root`.

Disabling `enableGlobalVirtualStore` or switching to webpack dev mode also
avoids the issue but is not a fix.

## Verified versions

Reproduces on both:

- `next@16.2.4` (the version pinned in this repo)
- `next@canary` (`16.3.0-canary.11` at the time of writing)

## Environment

```
Operating System:
  Platform: darwin
  Arch: arm64
  Version: Darwin Kernel Version 25.4.0
Binaries:
  Node: 22.22.2
  pnpm: 11.0.6
Relevant Packages:
  next: 16.2.4
  react: 19.2.5
  react-dom: 19.2.5
```

## Related issues / PRs

- https://github.com/vercel/next.js/issues/91896
- https://github.com/vercel/next.js/issues/84342
- https://github.com/vercel/next.js/pull/92886
