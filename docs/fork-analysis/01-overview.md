# 01 — Project Overview

## Identity

- **Name**: `little-coder` (package `little-coder`, v1.20.0)
- **Purpose**: A coding agent tuned for small local language models, built on top of [pi](https://github.com/badlogic/pi-mono) (`@earendil-works/pi-coding-agent`).
- **License**: Apache-2.0
- **Runtime**: Node.js >= 22.19.0, ESM (`"type": "module"`)

## What this fork contains

| Area | Path | Role |
|---|---|---|
| Launcher | `bin/little-coder.mjs` | Resolves bundled pi, applies patches, discovers extensions, merges settings, spawns pi |
| Extensions | `.pi/extensions/*` | Core behavior adaptations: guards, injection, providers, orchestration, UI |
| Shared extension utilities | `.pi/extensions/_shared/` | Injection, width, intervention, shell-write, safe-ctx helpers |
| Skills | `skills/{tools,knowledge,protocols}/` | Markdown skill cards/cheat sheets injected per turn |
| Benchmarks | `benchmarks/` | Aider Polyglot, GAIA, Terminal-Bench/Harbor adapters, RPC client, smoke tests |
| Config | `models.json`, `.pi/settings.json` | Provider/model defaults and per-model profiles |
| Docs | `docs/`, `README.md`, `CHANGELOG.md` | Architecture (historical + current notes), benchmarks, extensions guide |
| Build/scripts | `scripts/`, `install.sh`, `tsconfig.json`, `vitest.config.ts` | pi-package build, patching, install, tests |

## Current git baseline

- Branch at analysis time: `main` at `89d4fa0` (clean worktree before feature branch).
- Recent focus: edit/read-before-edit deadlock fix, router context windows, project AGENTS.md, manual-mode confirmation, pi-package smoke/build flow.

## High-level design

little-coder does **not** fork pi. It ships pi as a dependency and composes behavior through:

1. **Bundled extension set** loaded explicitly (no ambient extension discovery by default).
2. **AGENTS.md + skills** for small-model guidance.
3. **Runtime guards** (write/read/edit/permission/tool gating) as hard invariants.
4. **Benchmark harnesses** that run the same agent through RPC/headless modes.

## Relevance to FIM/small-model goal

The codebase already has strong small-model scaffolding (context budgeting, skill injection, tool-call recovery, guards). What it lacks is a **first-class FIM/infill execution path** and a **stateless, minimal-context multi-role pipeline** (structured decision -> atomic command -> true middle infill). The existing extension architecture is the right place to add it without forking pi.