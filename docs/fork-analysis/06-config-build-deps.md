# 06 — Config, Build, and Dependencies

## Package/build

- **Package**: `package.json` (`little-coder@1.20.0`, ESM).
- **Scripts**:
  - `test`: `vitest run`
  - `test:py`: `python3 -m pytest benchmarks/test_rpc_client.py -q`
  - `typecheck`: `tsc --noEmit`
  - `build:pi-package`: `node scripts/build-pi-package.mjs`
- **TS config**: `tsconfig.json`, strict-ish bundler/node resolution; no emit.
- **Vitest**: `vitest.config.ts`.

## Dependencies

| Dep | Role | FIM relevance |
|---|---|---|
| `@earendil-works/pi-coding-agent` | Core pi runtime/extension API | Host for new extension |
| `@sinclair/typebox` | Schema/type tooling (available in deps) | Useful for structured output schemas |
| `playwright` | Browser tooling | Unrelated to core FIM path |

Dev deps: `typescript`, `vitest`.

## Model/provider config

- **`models.json`**: shipped provider/model catalog. Default `llamacpp/qwen3.6-35b-a3b`; providers `llamacpp`, `ollama`, `lmstudio` all `openai-completions`.
- **`.pi/settings.json`**: `little_coder.default_model_profile` and `model_profiles` with budgets/temperature/benchmark overrides.
- **Runtime override**: user models file (`~/.config/little-coder/models.json` or `LITTLE_CODER_MODELS_FILE`).

## llama-cpp-provider behavior

`.pi/extensions/llama-cpp-provider/index.ts` + `config.ts`:

- Loads merged provider config.
- Probes live llama.cpp context (`/props`) or router `/v1/models` metadata.
- Re-registers provider on model switch to track context window changes.
- Currently assumes chat-completions style model registration; no FIM capability model.

## Config gaps for planned pipeline

Need new config surface (prefer under `.pi/settings.json -> little_coder.fim_pipeline`):

- role slots: `structured`, `decision`, `fim` (provider/model/baseUrl/apiKey/endpoint/kind)
- optional Laya/systemone config (`/v1/systemone`)
- FIM options: endpoint preference (`/infill` first), template family, max prefix/suffix chars
- validation: `maxRepairAttempts`, JSON schema strictness
- safety: dry-run mode, require confirmation, respect permission mode

## Build/test implications

- New extension should include `*.test.ts` like existing extensions.
- Schema/request shaping can be unit-tested without live llama.cpp by mocking `fetch`.
- Any new docs should be added to package files only if intended for npm publish; otherwise keep under `docs/`.