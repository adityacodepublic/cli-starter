# cli-starter

Minimal TypeScript CLI starter template using [unbuild](https://github.com/unjs/unbuild), [Commander](https://github.com/tj/commander.js), and [yocto-spinner](https://github.com/sindresorhus/yocto-spinner).

Clone this repo as a starting point when spinning up a new Node.js CLI package.

## Quick start

**Requirements:** Node.js 18+ and [pnpm](https://pnpm.io/) (or npm).

```bash
pnpm install
pnpm build
pnpm start
```

### Scripts

```bash
pnpm dev        # Build stub for local development (unbuild --stub)
pnpm build      # Minified production bundle to dist/index.mjs
pnpm start      # Run the built CLI (node ./dist/index.mjs)
pnpm typecheck  # Type-check without emitting (tsc --noEmit)
```

## Files that matter

- [src/index.ts](src/index.ts) — CLI entry point with a sample Commander action and `yocto-spinner` demo.
- [build.config.ts](build.config.ts) — `unbuild` configuration targeting Node 18 (minified ESM output to `dist/`).
- [package.json](package.json) — Package `bin`, `exports`, and scripts (update `name`, `bin`, and `description` for your own CLI).

## License

MIT
