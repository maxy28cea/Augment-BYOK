## Cursor Cloud specific instructions

### Overview

Augment-BYOK is a **build toolchain** (not a running service) that patches the official Augment VS Code extension to redirect 13 LLM data-plane endpoints to user-configured BYOK providers. The output is a `.vsix` file. There are **zero npm dependencies** — all code uses only Node.js built-in modules.

### Prerequisites

- **Node.js 20+** (CI uses 20; local v22 works)
- **Python 3** (only used by `tools/lib/zip-dir.py` and `tools/lib/unzip-dir.py` for VSIX pack/unpack)

### Key commands

All commands are defined in `package.json` scripts. The most important ones:

| Command | Purpose |
|---|---|
| `npm run check:fast` | Lint + codestyle + syntax + unit tests (no network needed) |
| `npm test` | Unit tests only (`node --test test/*.test.js`) — 77 tests |
| `npm run check` | Full check including contract tests (needs cached upstream VSIX) |
| `npm run upstream:analyze` | Download & cache upstream VSIX, generate analysis report |
| `npm run build:vsix` | Full build — downloads upstream VSIX, patches, repacks to `dist/*.vsix` |
| `npm run gen` | Regenerate LLM endpoint and provider type specs |

### Caveats

- **No `npm install` needed.** The project has zero dependencies and no lockfile. Running `npm install` is harmless but a no-op.
- **`build:vsix` and `check:contracts` require network access** to download the upstream Augment VSIX from the VS Code Marketplace. They may fail if the upstream extension structure changes (patch compatibility issue, not an environment issue).
- **`check:fast` is the primary development-cycle check** — it runs all linting, codestyle enforcement, syntax checks, and unit tests without needing network access or a cached upstream VSIX.
- The codestyle checker (`npm run check:codestyle`) enforces: max 400 lines per `.js` file, kebab-case file/directory naming, no `foo.js` + `foo/` collisions, and no pure require-forwarder modules. See `docs/CODESTYLE.md` for full rules.
