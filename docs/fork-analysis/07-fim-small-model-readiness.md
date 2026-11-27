# 07 — FIM / Small-Model Readiness and Gap Analysis

## User-requested target

1. Use a model with **structured output**.
2. Use a **decision model** to simplify tasks into read/write-like commands.
3. Use a **FIM model** for exact true middle infill.
4. Keep context **minimal** and **not resent at each generation**.
5. Allow same model to fill roles initially; user-configurable later.
6. Add small in-app decision model option like **Laya**.

## Readiness summary

| Capability | Current state | Gap | Priority |
|---|---|---:|---|
| Small-model guardrails | Strong (write/read/permission/tool-gating/quality/output-parser) | Must integrate pipeline with guards | P0 |
| Local llama.cpp provider | Strong for chat-completions context probing | No `/infill`, `/completion` FIM, `/v1/systemone` client | P0 |
| Structured output | Partial (ad-hoc parsing in some flows) | Need schema-validated stateless JSON stage | P0 |
| Role-based model routing | Partial conceptually (`phase-model`) | No explicit `structured/decision/fim` role config | P0 |
| True middle infill | Missing | Need prefix/suffix windowing + infill application | P0 |
| Minimal-context stateless calls | Missing in main loop; subagent spawns full sessions | Need direct HTTP single-shot stage calls | P0 |
| Laya decision support | Missing | Add optional `/v1/systemone` client and role mapping | P1 |
| FIM model templates | Missing | Per-family FIM token/template handling | P1 |
| Evals for FIM pipeline | Missing | Add smoke/unit/integration cases and metrics | P1 |

## Recommended first implementation (low risk)

### A. Add foundation, no behavior change by default
- Create `.pi/extensions/fim-pipeline/` with config/types/client modules.
- Add settings schema under `little_coder.fim_pipeline`.
- Implement stateless clients:
  - `structuredCall()` — JSON schema request/parse/repair
  - `decisionCall()` — Laya `/v1/systemone` or JSON decision
  - `fimInfillCall()` — llama.cpp `/infill`, fallback `/completion`

### B. Add explicit entry point
- Register `/fim` command (or tool) that runs the pipeline only when invoked.
- Avoid changing normal agent loop behavior initially.

### C. Apply through existing safety model
- Read target file first; compute anchor window.
- Generate middle via FIM only.
- Apply edit via existing edit/write path so guards/permissions still trigger.

## Laya integration note

Laya (ggml-org/Laya-GGUF) is a **decision model** exposed by llama.cpp as `/v1/systemone` (choice/score/noul), not a generative coding/FIM model. Use it for narrow decisions (route/classify/choose action) where structured classification helps; do not use it for infill text generation.

## Main risks

- **Endpoint variability**: llama.cpp builds/configs expose different capabilities.
- **Template mismatch**: wrong FIM tokens degrade infill quality.
- **Over-minimization**: too little context causes wrong edits; windowing heuristics matter.
- **Role confusion**: decision/classifier models vs generative/FIM models must be validated at config/runtime.