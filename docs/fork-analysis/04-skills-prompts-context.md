# 04 — Skills, Prompts, and Context

## Skills layout

`skills/` contains 31 markdown files:

- **`skills/tools/`**: tool usage cards (`read`, `write`, `edit`, `bash`, `grep`, `glob`, `webfetch`, browser tools, `dispatch`, `shell_start/session`, `evidence_add`).
- **`skills/knowledge/`**: algorithm/domain cheat sheets (DFS/BFS, DP, two pointers, tree rerooting/zipper, sorting, etc.).
- **`skills/protocols/`**: behavior protocols (`research_protocol`, `task_decomposition`, `cite_before_answer`).

## Injection model

- `skill-inject` and `knowledge-inject` extensions select relevant markdown by intent/recency/error recovery and budget.
- `.pi/settings.json` defines `default_model_profile` budgets: `skill_token_budget: 300`, `knowledge_token_budget: 200`, `thinking_budget: 4096`, `max_tokens: 4096`, `temperature: 0.3`.
- AGENTS.md emphasizes: injected guidance is selected for the current turn; avoid repeating it; cache-stable behavior matters.

## AGENTS.md as runtime contract

`AGENTS.md` is a key behavioral artifact, not just documentation:

- Defines autonomy expectations and refusal boundaries.
- Encodes hard invariants (`write` refuses existing, `edit` needs prior `read`, 30s bash default).
- Sets communication/workspace discovery style.
- Describes per-turn augmentation (skill cards, algorithm cheat sheets).

## Prompt/context strengths

- **Good for small models**: short, targeted skill cards; error-recovery prioritization; budget caps.
- **Good for safety**: invariants repeated in runtime and docs.
- **Good for cache stability**: injection via messages/follow-ups rather than mutating system prompt every turn (per extension guidance).

## Risks / gaps for FIM pipeline

- Current skills assume chat/tool-calling agent loop; no FIM-specific skill for prefix/suffix infill construction.
- No schema-first "structured decision" protocol specialized for tiny stateless requests.
- Context minimization exists, but FIM needs **deterministic excerpt selection** (anchor + prefix/suffix window) to be reliable.
- Laya/systemone-style decision models need a distinct prompt/request format; existing skill cards don't cover `/v1/systemone`.

## Recommended additions

- `skills/tools/fim_infill.md` — how/when to request middle infill; prefix/suffix hygiene.
- `skills/protocols/structured_decision.md` — JSON-only decision outputs, schema repair, atomic commands.
- `skills/protocols/minimal_context_packet.md` — what to include/exclude in stateless stage calls.