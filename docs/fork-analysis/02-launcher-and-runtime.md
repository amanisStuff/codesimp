# 02 — Launcher and Runtime

## Entry point

- **Bin**: `bin/little-coder.mjs` (`package.json` `bin.little-coder`).
- **Purpose**: launch bundled pi with little-coder's AGENTS.md, skills, and selected extensions from any working directory.

## Startup flow (observed)

1. **Node preflight**: requires Node >= 22.19.0.
2. **Resolve package root**: `here/..`.
3. **Resolve bundled pi CLI**: checks npm layout (`node_modules/@earendil-works/pi-coding-agent`) then bun/flat sibling layout; resolves `bin.pi` and verifies file exists.
4. **Apply pi runtime patches**: `scripts/patch-pi.mjs` (`applyPiPatches`) best-effort, idempotent, non-blocking.
5. **Discover extensions**:
   - bundled `.pi/extensions/*/index.ts`
   - `LITTLE_CODER_EXTRA_EXTENSIONS` (path-delimited)
   - user dir (`~/.config/little-coder/extensions/` or override)
   - optional `--with-pi-extensions` bridge
6. **Default model resolution**: `bin/default-model.mjs` resolves configured default; only applies on first run / no explicit user model choice.
7. **Settings merge/update checks**: integrates global/user settings; subagent fast-path skips some overhead (`LITTLE_CODER_SUBAGENT=1`).
8. **Spawn pi**: runs pi CLI with `--no-extensions` baseline plus explicit `--extension` flags and system prompt/config.

## Runtime invariants (from AGENTS.md)

- `write` refuses on existing files; use `edit`.
- `edit` requires prior `read` in session.
- `bash` default timeout 30s; slow commands need larger timeout.
- Tool names case-sensitive.
- Prefer dedicated tools over shell.

## Key environment variables (visible in code/docs)

| Variable | Effect |
|---|---|
| `LITTLE_CODER_MODELS_FILE` | Override models.json path |
| `LITTLE_CODER_EXTRA_EXTENSIONS` | Extra extension paths |
| `LITTLE_CODER_EXTENSIONS_DIR` | User extension directory override |
| `LITTLE_CODER_PI_EXTENSIONS` / `--with-pi-extensions` | Load pi ecosystem extensions |
| `LITTLE_CODER_SUBAGENT` | Headless child fast-path |
| `LITTLE_CODER_ALLOWED_TOOLS` | Tool-gating allowlist |
| `LITTLE_CODER_SUBCODER_CONCURRENCY` | Subcoder parallelism (default serial) |
| `LITTLE_CODER_SUBCODER_ACCESS` | `read` (default) or `write` for subcoders |
| `LITTLE_CODER_NO_CTX_PROBE` | Disable llama.cpp context probing |

## FIM/small-model implications

- Launcher already has extension composition points for adding a FIM pipeline extension.
- Headless/subagent spawning pattern (`spawn.ts`) shows how to run isolated child sessions; useful reference, but the planned FIM pipeline should prefer **direct stateless HTTP calls** for minimal context.
- Provider/model resolution is centralized enough to extend with role-based model slots (`structured`, `decision`, `fim`) without redesigning the whole launcher.