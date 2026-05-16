# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **xlsx-preview** (`@hewliyang/xlsx-preview`) — a library and CLI that renders `.xlsx` workbooks to `<canvas>` or PNG. The core extraction is Rust compiled to WASM; the renderer is TypeScript. It's a pnpm workspace monorepo with a Rust workspace underneath.

### Prerequisites

- **Rust stable** (edition 2024 crate deps require ≥ 1.85) with `wasm32-unknown-unknown` target
- **wasm-pack 0.14.0** (`--no-opt` flag requires ≥ 0.14)
- **Node.js ≥ 20**, **pnpm 10.33.0** (declared in root `packageManager`)

### Build order (must follow this sequence)

1. `wasm-pack build crates/xlcore-wasm --target web --out-dir pkg --profile wasm-size --no-opt` — the TS package has a `file:` dependency on `crates/xlcore-wasm/pkg`, so WASM must be built first.
2. `pnpm install` — installs JS deps; `skia-canvas` downloads a prebuilt native binary.
3. `pnpm build` — builds the TS package (`tsc` + `esbuild`).

### Running checks

- `pnpm --filter @hewliyang/xlsx-preview typecheck` — TypeScript type checking
- `pnpm --filter @hewliyang/xlsx-preview lint` — Biome linter
- `pnpm --filter @hewliyang/xlsx-preview test` — Vitest (48 tests)
- `cargo test --workspace --release` — Rust tests (30 tests)
- `pnpm check` — runs typecheck + lint + check:loc + knip; note `check:loc` may fail on files > 900 LoC (pre-existing)

### Hello world / CLI

```bash
node packages/xlsx-preview/dist/cli.js <file.xlsx> --info
node packages/xlsx-preview/dist/cli.js <file.xlsx> -o out.png --scale 2
```

Test fixtures live in `tests/fixtures/` (e.g., `tests/fixtures/kitchensink/kitchensink.xlsx`).

### Gotchas

- The WASM build takes ~6 min on first compile (release profile). Subsequent builds are incremental and fast.
- `cargo build --release -p xlcore-cli` builds the Rust `xlcore` CLI (for HTML preview generation). This is a ~10 min first build.
- The `sharp` npm dependency shows a "ignored build scripts" warning — this is fine, it's unused at runtime.
- No databases, external services, or environment variables are required for development.
