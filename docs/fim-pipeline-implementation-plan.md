# FIM Pipeline — Implementation Plan

## Summary

Implement a minimal-context, stateless 3-role pipeline for small/FIM models in little-coder, as a **dedicated extension/command path** (not a replacement for the normal pi chat loop).

User-confirmed decisions:
- **Entry point**: dedicated `/fim` command/mode (explicit; normal chat unchanged).
- **Runtime first**: llama.cpp.
- **Edit mode**: true middle infill (`prefix + suffix -> middle`).
- **Roles**: `structured`, `decision`, `fim`; same model may fill multiple roles initially.
- **Laya**: optional small in-app decision model for complexity gating via `/v1/systemone`; Laya classifies, generator splits.

## Target behavior

1. Build a minimal context packet (user instruction + requested files/snippets + criteria).
2. **Structured role** generates an initial JSON task plan.
3. **Decision role (Laya/generator)** evaluates task complexity against criteria.
4. If too complex, **structured/generator role** re-splits the flagged task using the replan prompt; repeat up to max depth.
5. For atomic edit tasks, **FIM role** generates exact middle via llama.cpp `/infill`.
6. **Executor** applies changes through existing guards (`read-guard-edit`, `write-guard`, `permission-gate`, tool gating).
7. Report concise per-task diagnostics; no conversation history resent between stage calls.

## Proposed file layout

```text
.pi/extensions/fim-pipeline/
  index.ts                 # extension entry: /fim command, orchestration wiring, UI/status
  types.ts                 # config, role, task, decision, result types
  config.ts                # load/resolve/validate little_coder.fim_pipeline settings
  client.ts                # stateless HTTP client: chat/completion, /infill, /v1/systemone
  context-packet.ts        # minimal packet builder, truncation/windowing, provenance
  schemas.ts               # JSON schemas + validators + repair helpers
  prompts.ts               # plan prompt, Laya state formatter, replan prompt, FIM instruction
  planner.ts               # initial structured plan generation
  complexity-gate.ts       # Laya/systemone complexity decision + thresholds
  replanner.ts             # split flagged tasks; depth/loop guards
  fim.ts                   # prefix/suffix windowing, /infill call, middle postprocess
  executor.ts              # atomic task execution through guarded file ops
  orchestrator.ts          # stage coordination, retries, abort, diagnostics
  *.test.ts                # unit tests per module
```

Shared helpers (only if needed): `.pi/extensions/_shared/fim-*.ts` or reuse existing `_shared` utilities.

## Phase 1 — Foundation (config, clients, schemas)

### 1.1 Config and types
- [ ] Add `types.ts` with:
  - `FimPipelineConfig`, `ModelRoleConfig`, `ResolvedRole`, `RoleKind = "structured"|"decision"|"fim"`.
  - `TaskOp = "read"|"write"|"fim_infill"`, `PlanTask`, `Plan`, `ComplexityDecision`, `ExecutionResult`.
  - `Criteria` (max split depth, max context chars, allowed ops, single-anchor rule, etc.).
- [ ] Add `config.ts`:
  - Read from `.pi/settings.json` `little_coder.fim_pipeline`.
  - Resolve defaults; allow same model in all roles.
  - Validate endpoint/kind compatibility; emit warnings for missing capabilities.
- [ ] Add settings example to docs (and optionally `.pi/settings.json` comments in docs only).

**Acceptance**: config resolves with one model filling all roles; invalid config gives actionable error.

### 1.2 Stateless transport client
- [ ] Add `client.ts` with `fetch`-based calls:
  - `postJson(url, body, {timeout, headers})`
  - `callSystemOne({baseUrl, state, questions})` for Laya `/v1/systemone`
  - `callInfill({baseUrl, prefix, suffix, options})` for llama.cpp `/infill`
  - `callCompletion({baseUrl, prompt, options})` fallback
  - `callStructured({baseUrl, messages/prompt, schema})` for JSON/structured generation
- [ ] No session history; every call receives only its packet.
- [ ] Include payload-size/char-count diagnostics and timeout handling.

**Acceptance**: mock fetch tests cover request shaping for all four call types.

### 1.3 Schemas and validation
- [ ] Add `schemas.ts`:
  - JSON schemas for `Plan`, `PlanTask`, `ComplexityDecision`, `ReplanResponse`, `AtomicCommand`.
  - `validateOrRepair(raw, schema, repairFn, maxRepairs=1)`.
  - Strict op/path/field checks; reject unknown ops by default.
- [ ] Add prompt templates in `prompts.ts`, including user-provided replan shape.

**Acceptance**: malformed JSON gets one repair attempt; invalid schema fails clearly.

## Phase 2 — Planning and complexity gate

### 2.1 Context packet builder
- [ ] Add `context-packet.ts`:
  - `buildPlanPacket({instruction, files, criteria})`
  - `buildGatePacket({instruction, plan, task, files, criteria})` — compact for Laya.
  - `buildFimPacket({path, anchor, before, after, intent, maxChars})`
- [ ] Hard cap by chars/tokens estimate; include omission markers.

**Acceptance**: Laya gate packet stays under configured budget (default small, e.g. 2000 chars / ~512 tokens target).

### 2.2 Initial planner
- [ ] Add `planner.ts`:
  - Generate initial plan from user instruction + minimal context.
  - Output schema: `{"criteria":..., "tasks":[{"id","op","path","intent","depends_on","anchor?","status?"}]}`.
  - Normalize IDs/deps; mark non-atomic tasks pending gate.

**Acceptance**: planner returns valid plan for simple edit request in mock test.

### 2.3 Laya complexity gate
- [ ] Add `complexity-gate.ts`:
  - Format `/v1/systemone` request with compact `state`.
  - Default question: `score` complexity (`atomic|moderate|too_complex`) or `noul` "too complex"; configurable.
  - Threshold policy: high-confidence `too_complex` => split; low confidence => conservative split or generator fallback.
- [ ] Support non-Laya decision role via structured JSON decision from generator.

**Acceptance**: mock Laya response gates task correctly; low-confidence path follows policy.

### 2.4 Replanner
- [ ] Add `replanner.ts` using the clarified prompt template:

```text
You were sent this context:
<compact context>

With this instruction:
<user instruction>

You sent this plan:
<task list>

This task was flagged as too complex for our tools by the decision gate:
<flagged task + decision/confidence>

Please segment it into simpler tasks that fit our criteria:
<criteria>

Return ONLY JSON.
```

- [ ] Replace/supplement flagged task with child tasks; preserve dependencies.
- [ ] Enforce `maxSplitDepth` and `maxTasks`; detect loops/no-progress.

**Acceptance**: complex task splits into atomic tasks; depth cap prevents infinite recursion.

## Phase 3 — True middle infill and execution

### 3.1 FIM service
- [ ] Add `fim.ts`:
  - Select anchor from task (line/range/symbol/snippet match).
  - Build smallest prefix/suffix window within `maxContextChars`.
  - Call `/infill`; fallback to `/completion` with FIM template family.
  - Postprocess middle: remove fence/sentinels, keep EOL style, avoid duplicate prefix/suffix.
- [ ] Add model-family template map (start with Qwen/DeepSeek/CodeLlama/StarCoder generic hooks; configurable).

**Acceptance**: given prefix/suffix fixture, returns exact middle; fallback path covered by tests.

### 3.2 Executor
- [ ] Add `executor.ts`:
  - `read`: return bounded snippet/metadata.
  - `write`: only for new files; respect write-guard semantics.
  - `fim_infill`: read current file, compute window, request middle, apply via edit operation.
- [ ] Never bypass existing guards; surface guard errors as task failures.
- [ ] Dry-run mode for diagnostics.

**Acceptance**: edit uses true middle infill and preserves untouched file regions.

### 3.3 Orchestrator and extension entry
- [ ] Add `orchestrator.ts` to run stages in order with per-task state.
- [ ] Add `index.ts`:
  - register `/fim <instruction>` command (and optional tool) behind feature flag/config.
  - show status/diagnostics in UI; support abort.
  - keep normal agent behavior unchanged when not invoked.
- [ ] Add concise final report: tasks planned/split/executed/failed, payload sizes, gate decisions.

**Acceptance**: `/fim` runs end-to-end on mock llama.cpp; normal chat unaffected.

## Phase 4 — Hardening, tests, docs

### 4.1 Tests
- [ ] Unit tests: config resolution, packet truncation, schema validation/repair, Laya decision parsing, replan depth cap, FIM window/postprocess.
- [ ] Integration test: mock llama.cpp server with `/v1/systemone`, `/infill`, `/completion`/chat endpoints.
- [ ] Smoke test script under `benchmarks/` or extension tests for local run.

### 4.2 Docs
- [ ] Update `docs/fim-pipeline-plan.md` with Laya complexity-gate flow.
- [ ] Add `docs/fim-pipeline-implementation-plan.md` (this file) status checkboxes as work progresses.
- [ ] Update `README.md` and `docs/extensions.md` with `/fim` usage, config, and Laya role caveat.

### 4.3 Observability/evals
- [ ] Metrics: `schema_repair_rate`, `gate_split_rate`, `avg_split_depth`, `infill_success_rate`, `avg_payload_chars`, `guard_block_rate`.
- [ ] Debug log flag for per-stage request/response metadata (redacted).

## Config draft

```jsonc
{
  "little_coder": {
    "fim_pipeline": {
      "enabled": false,
      "entrypoint": "command", // /fim
      "roles": {
        "structured": { "provider": "llamacpp", "model": "qwen3.6-35b-a3b", "kind": "chat" },
        "decision":   { "provider": "llamacpp", "model": "laya", "kind": "systemone", "baseUrl": "http://127.0.0.1:8080" },
        "fim":        { "provider": "llamacpp", "model": "qwen3.6-35b-a3b", "kind": "infill" }
      },
      "criteria": {
        "maxSplitDepth": 3,
        "maxTasks": 24,
        "maxContextChars": 6000,
        "gatePacketMaxChars": 2000,
        "singleAnchorEdit": true
      },
      "gate": {
        "type": "score", // score|noul|choice
        "tooComplexThreshold": 0.7,
        "lowConfidenceThreshold": 0.45
      },
      "retries": { "schemaRepair": 1, "transport": 1 },
      "dryRun": false
    }
  }
}
```

## Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Laya state too large (small context) | Poor/invalid decisions | Aggressive packet compression; char budget; summary-first state |
| Ambiguous Laya confidence | Wrong split/atomic decision | Confidence thresholds; conservative split; generator fallback |
| FIM template mismatch | Bad infill | Model-family templates; `/infill` first; postprocess sanity checks |
| Infinite/pointless splitting | Stalls pipeline | `maxSplitDepth`, no-progress detection, fallback to user |
| Guard bypass/regression | Unsafe edits | Executor uses existing guarded paths; no direct unsafe writes |
| Normal chat regression | User disruption | Feature-flagged `/fim` entry point; no default-loop changes initially |

## Definition of done (initial MVP)

- [ ] `/fim` command available behind config flag.
- [ ] Same model can serve all roles; separate Laya decision role supported.
- [ ] Complexity gate uses `/v1/systemone` when configured.
- [ ] Flagged tasks are re-split via generator prompt with max depth.
- [ ] Atomic edit tasks use true middle infill via llama.cpp `/infill` (fallback supported).
- [ ] All edits pass existing guard/permission checks.
- [ ] Unit tests pass for config/client/schema/gate/replan/fim/executor.
- [ ] Docs updated with config, caveats, and usage.