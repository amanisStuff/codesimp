# FIM Pipeline Plan (fork)

## Fork baseline

- **Project**: `little-coder` v1.20.0 (pi-based coding agent tuned for small local models)
- **Branch**: `feat/fim-pipeline` (forked from `main` at `89d4fa0`)
- **Runtime**: Node.js ESM launcher (`bin/little-coder.mjs`) + bundled pi extensions under `.pi/extensions/` + skills under `skills/`
- **Current model path**: `openai-completions` chat providers registered by `.pi/extensions/llama-cpp-provider/`; model profiles in `.pi/settings.json`; shipped models in `models.json`
- **Existing small-model aids**: `tool-gating`, `output-parser`, `skill-inject`, `knowledge-inject`, `thinking-budget`, `quality-monitor`, `write-guard`, `read-guard-edit`, `context-watchdog`

## Goal

Optimize little-coder for small models and FIM models with a **minimal-context, no-history-resend** pipeline:

1. **Structured/decision model** produces structured output (plan/decision).
2. **Decision/simplifier model** reduces work to atomic read/write-like commands.
3. **FIM model** produces exact middle-infill content for true `prefix + suffix -> middle` edits.

The same model may fill multiple roles initially; users can configure distinct models later.

## Clarified requirements

- **Entry point (explained simply)**: add a dedicated FIM pipeline mode/command (planned: `/fim ...` or a `fim_pipeline` tool) that runs this 3-stage flow. It does **not** replace the normal chat agent loop; it is a focused path for small/FIM models where we control context explicitly.
- **Runtime target first**: llama.cpp.
- **Edit strategy**: true middle infill (`prefix/suffix/middle`), not whole-file regeneration.
- **Role assignment**: same model can fill multiple roles at first.
- **Bundled small decision model**: include support for a small in-app decision model like **Laya** (ggml-org/Laya-GGUF, 0.4B ModernBERT decision model via llama.cpp `/v1/systemone`) as a default/optional decision role. Laya is a classifier/decision endpoint, not a text-generation/FIM model; it fits narrow decision gates, while planning/FIM may use a generative model.

## Proposed architecture

```text
User task
  -> FIM Orchestrator (new extension)
      -> Stage 1: Structured decision
           input:  minimal task packet (goal, file path, small excerpt/metadata)
           call:   stateless HTTP request, no chat history resend
           output: validated JSON plan
      -> Stage 2: Simplify to atomic commands
           input:  one plan step + local snippet
           call:   stateless HTTP request
           output: validated atomic command (read/write/fim_infill)
      -> Stage 3: FIM infill
           input:  prefix, suffix, small instruction
           call:   llama.cpp /infill (fallback /completion with FIM template)
           output: exact middle text
      -> Apply through existing guards (read-guard/write-guard/permission-gate)
      -> Report concise result + diagnostics
```

## Design principles

- **Minimal context**: each stage gets only the data it needs; no full conversation replay.
- **Stateless calls**: fresh HTTP request per stage; explicit prompt/schema per call.
- **Strict validation**: JSON schema validation + one repair retry max; fail clearly.
- **Safety preserved**: file mutations flow through existing guard/permission semantics.
- **Composable roles**: roles are configurable slots; default can point all slots to one local model.

## Model roles (initial)

| Role | Purpose | Default (initial) | Notes |
|---|---|---|---|
| `structured` | Produce structured plan/decision JSON | configurable; can reuse same model | Prefer JSON schema/grammar-constrained output |
| `decision` | Simplify/route to atomic command | Laya-capable slot (optional) or same generative model | Laya uses `/v1/systemone` for choice/score/noul decisions; not for long-form generation |
| `fim` | Exact middle infill | configurable local llama.cpp FIM-capable model | Uses `/infill` or FIM prompt template |

> Initial implementation should allow all three roles to resolve to the same configured model when FIM/structured capabilities permit; warn when a selected model cannot satisfy a role.

## Planned config shape (draft)

```jsonc
// .pi/settings.json -> little_coder.fim_pipeline
{
  "enabled": true,
  "roles": {
    "structured": { "provider": "llamacpp", "model": "qwen3.6-35b-a3b" },
    "decision":   { "provider": "llamacpp", "model": "qwen3.6-35b-a3b" },
    "fim":        { "provider": "llamacpp", "model": "qwen3.6-35b-a3b" }
  },
  "laya": {
    "enabled": false,
    "baseUrl": "http://127.0.0.1:8080",
    "endpoint": "/v1/systemone",
    "model": "ggml-org/Laya-GGUF"
  },
  "maxContextChars": 6000,
  "maxRepairAttempts": 1
}
```

## Implementation phases

### Phase 1 — Foundation
- [ ] Add `docs/fim-pipeline-plan.md` (this file) and keep it updated.
- [ ] Add shared config/types for model roles and FIM pipeline settings.
- [ ] Add stateless llama.cpp client helpers: chat/completions, `/infill`, `/completion`, `/v1/systemone` (Laya).
- [ ] Add JSON schema validation and repair helper for structured outputs.

### Phase 2 — Orchestrator
- [ ] New extension `.pi/extensions/fim-pipeline/` with `/fim` command (or equivalent explicit entry point).
- [ ] Stage 1: structured plan generation (minimal packet).
- [ ] Stage 2: atomic command reduction.
- [ ] Stage 3: true middle infill and guarded file application.
- [ ] Diagnostics/logging: per-stage model, latency, payload size, validation result.

### Phase 3 — Small-model/FIM hardening
- [ ] FIM template profiles per model family (Qwen, DeepSeek, StarCoder, CodeLlama).
- [ ] Context windowing: pick smallest prefix/suffix window around anchor.
- [ ] Deterministic fallback: infill -> completion template -> structured edit suggestion.
- [ ] Laya integration for narrow decisions (route yes/no, choose command type, confidence gate).

### Phase 4 — Tests & docs
- [ ] Unit tests for config resolution, request shaping, schema validation, infill parsing.
- [ ] Integration smoke test with mock llama.cpp endpoints.
- [ ] Update `README.md`, `docs/extensions.md`, and `models.json`/settings examples.

## Risks / open questions

- **Laya role boundary**: Laya is strong for decision classification but not code generation; need clear role mapping so it is not used for FIM/planning text generation.
- **FIM endpoint variance**: llama.cpp servers may expose `/infill`, `/completion`, or only OpenAI-compatible routes depending on build/config; need capability probing.
- **Model FIM token formats**: true infill quality depends on correct template/tokenization per model family.
- **Guard compatibility**: pipeline must respect `read-guard-edit`, `write-guard`, `permission-gate`, and allowed-tool policies.
- **Context minimization vs correctness**: too little context can break edits; need anchor selection and small surrounding window heuristics.

## Next implementation step

Start Phase 1 on this branch: define config/types and a stateless llama.cpp client that can call `/infill` and `/v1/systemone`, with tests for request shaping and validation.