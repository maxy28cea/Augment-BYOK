# AGENTS.md

## Cursor Cloud specific instructions

This is a zero-dependency Node.js project (CommonJS) that patches the upstream Augment VS Code extension to support BYOK (Bring Your Own Key) LLM providers. There are no `node_modules` to install.

### Prerequisites

- **Node.js 20+** and **Python 3** must be available.

### Key commands

All development commands are in `package.json`. The most important ones:

| Command | Purpose |
|---|---|
| `npm run check:fast` | Fast CI gate: generated-code sync, syntax, codestyle, unit tests. **Always run before committing.** |
| `npm test` | Unit tests only (77 tests via `node --test`). |
| `npm run check:codestyle` | File naming, line limits, anti-pattern checks. |
| `npm run check:provider-dispatch` | Ensures `provider.type` branching is confined to allowed modules. |
| `npm run upstream:analyze` | Downloads + caches upstream VSIX to `.cache/` (needed once for `npm run check` / `npm run build:vsix`). |
| `npm run check` | Full checks including contract verification against cached upstream. |
| `npm run build:vsix` | Full build: download upstream → patch → repack → `dist/*.vsix`. |

### Caveats

- `npm run check:fast` is the reliable local gate — it does not depend on the upstream VSIX cache and covers all local checks + tests.
- `npm run check` and `npm run build:vsix` depend on the upstream Augment Marketplace VSIX. If the upstream extension updates its code structure (e.g. the `activate` export pattern changes), these commands will fail with a patching error until the repo's patch logic is updated. This is expected and not an environment issue.
- The project has **no npm dependencies** — `package.json` has no `dependencies` or `devDependencies`. No `npm install` is needed.
- Codestyle enforces: single file ≤ 400 lines, kebab-case `.js` filenames, no pure re-export modules. See `docs/CODESTYLE.md`.
