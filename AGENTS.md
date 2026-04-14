## Cursor Cloud specific instructions

### Project overview

Augment-BYOK is a zero-dependency Node.js project that patches the official Augment VS Code extension VSIX to support Bring Your Own Key (BYOK) LLM routing. There is no `npm install` step — the project has zero runtime or dev dependencies.

### Prerequisites

- Node.js 20+ and Python 3 (used by `tools/lib/zip-dir.py` and `tools/lib/unzip-dir.py` during build).
- No package installation required — all tooling uses only Node.js built-in modules.

### Key commands

See `package.json` `scripts` for the full list. The most important:

| Task | Command |
|---|---|
| Unit tests (77 tests) | `npm test` |
| Fast lint + checks + tests | `npm run check:fast` |
| Full checks (needs upstream cache) | `npm run upstream:analyze && npm run check` |
| Build VSIX | `npm run build:vsix` |

### Non-obvious caveats

- **`npm run check:fast` is the primary CI-safe check** — it does not require downloading the upstream VSIX. It runs: endpoint sync check, provider-type sync check, provider dispatch check, payload syntax check, codestyle check, and all unit tests.
- **`npm run check` adds contract checks** that require `npm run upstream:analyze` to have been run first (downloads + caches the upstream VSIX). The contracts check and full build may fail if the upstream Augment extension changes its `activate` export pattern — this is a known upstream compatibility issue, not an environment problem.
- **No linter like ESLint is used** — code style is enforced by the custom `npm run check:codestyle` script (file line limits, naming conventions, etc.). See `docs/CODESTYLE.md`.
- **Code generation**: `npm run gen` regenerates endpoint and provider-type sync files. Always run `npm run check:llm-endpoints` and `npm run check:provider-types` after modifying endpoint or provider-type definitions.
- **This is a VS Code extension build pipeline** — there is no dev server to start. The "application" is a `.vsix` file built by `npm run build:vsix`. Runtime testing requires installing the VSIX in VS Code with LLM API keys configured.
