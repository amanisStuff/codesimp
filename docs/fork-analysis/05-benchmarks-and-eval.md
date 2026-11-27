# 05 — Benchmarks and Evaluation

## Benchmark surfaces

`benchmarks/` includes:

- **Aider Polyglot**: `aider_polyglot.py`
- **GAIA**: `gaia.py`, `gaia_pilot.sh`, `gaia_status.sh`, `gaia_scorer.py`, `gaia_validate_submission.py`, `gaia_inspect.py`
- **Terminal-Bench / Harbor**: `tb_*`, `harbor_*`, adapters in `tb_adapter/`, `harbor_adapter/`
- **RPC client**: `rpc_client.py` + `test_rpc_client.py` (drives pi/little-coder in RPC mode)
- **Smoke**: `smoke.py`

## Evaluation role in this repo

Benchmarks are first-class, not afterthoughts. README and docs reference measured behavior (Aider Polyglot, Terminal-Bench, GAIA). The project’s claims about small-model scaffold fit depend on these harnesses.

## Observed characteristics

- **RPC-driven**: Python harnesses can control the agent via RPC/JSON event streams.
- **Adapter pattern**: Harbor/TB adapters wrap little-coder as an agent implementation.
- **Status/pilot scripts**: shell scripts manage long-running benchmark runs.
- **Repro docs**: `docs/benchmark-*.md` and figures under `docs/figures/`.

## Relevance to FIM pipeline work

A FIM pipeline should be evaluated separately before being merged into default behavior:

1. **Correctness**: exact middle infill produces valid patches; no unintended surrounding edits.
2. **Context efficiency**: tokens/bytes sent per stage vs normal chat turn.
3. **Reliability**: schema-valid structured outputs, repair rate, fallback rate.
4. **Latency**: 3-stage stateless calls vs single-shot chat on small local hardware.
5. **Guard compliance**: read-before-edit/write-guard/permission-gate still enforced.

## Suggested new evals

- `benchmarks/fim_smoke.py`: mock llama.cpp `/infill` + `/v1/systemone` + OpenAI-compatible structured endpoint.
- `benchmarks/fim_patch_cases.jsonl`: small edit cases with prefix/suffix anchors and expected middle.
- Add metrics: `infill_success_rate`, `schema_repair_rate`, `avg_stage_payload_chars`, `guard_block_rate`.