# 03 — Extensions Analysis

## Structure

- Bundled extensions live in `.pi/extensions/*/index.ts`, auto-discovered by launcher.
- Shared helpers in `.pi/extensions/_shared/`: `inject.ts`, `safe-ctx.ts`, `width.ts`, `intervention.ts`, `shell-write.ts`, `skills-root.ts`, etc.
- Tests co-located as `*.test.ts` in many extension dirs.

## Extension inventory (observed)

| Extension | Primary role | FIM/small-model relevance |
|---|---|---|
| `llama-cpp-provider` | Registers local providers/models from `models.json`, probes context window, handles router/swap | **High**: extend for FIM endpoints/capability probing/model roles |
| `tool-gating` | Enforces `LITTLE_CODER_ALLOWED_TOOLS` allowlist | High: constrain pipeline stages to safe tool subsets |
| `write-guard` | Blocks destructive writes; enforces write invariants | High: FIM writes must pass through it |
| `read-guard` / `read-guard-edit` | Prevent context overflow on reads; require read-before-edit | High: preserves small-context safety |
| `permission-gate` | Shell permission/safe-prefix gating | High: limits unsafe command execution |
| `output-parser` | Detects malformed text tool calls; nudges to native tool calls | High: existing recovery for small-model tool-call slips |
| `quality-monitor` | Detects empty/hallucinated/looped responses | Medium: useful for stage failure detection |
| `thinking-budget` | Caps reasoning budget | Medium: controls small-model latency/cost |
| `skill-inject` / `knowledge-inject` | Per-turn skill/knowledge injection with caching | Medium: useful, but FIM pipeline should avoid per-turn bloat |
| `context-watchdog` / `evidence-compact` | Context pressure management | Medium: relevant to minimal-context design |
| `subagent` | Dispatch isolated read-only/write-optional child agents | Medium: orchestration pattern; not minimal-context by itself |
| `plan-mode` | Research/clarify/plan workflow | Medium: UX/orchestration reference |
| `deep-research` | Multi-phase research pipeline with spawned sub-coders | Medium: strong reference for staged orchestration |
| `phase-model` | Per-phase model selection | **High**: conceptual neighbor for role-based model routing |
| `benchmark-profiles` | Benchmark-specific model/profile overrides | Medium: profiles can carry FIM settings later |
| `shell-session` / `bg-shell` | Persistent/background shell control | Low/Medium: not core to FIM infill |
| `browser*` / `webfetch`/`websearch` related | Web interaction tools | Low for core FIM edit path |

## Notable patterns

- **Event-driven hooks**: extensions use `pi.on("before_agent_start")`, `tool_call`, `turn_end`, `model_select`, etc.
- **No prompt rewrite per turn** when avoidable: `inject.ts` pattern uses follow-up/message injection for cache stability.
- **Safety by guardrail**: tool gating + write/read guards + permission gate create layered enforcement.
- **Headless child processes**: subagent/deep-research spawn launcher with env constraints for isolation.

## Gaps for requested FIM pipeline

- No FIM endpoint client (`/infill`, FIM template handling).
- No role-based model routing for `structured/decision/fim`.
- No schema-validated atomic command executor for stateless micro-steps.
- No Laya `/v1/systemone` decision integration.
- No explicit "minimal context packet" builder for infill (prefix/suffix window selection).