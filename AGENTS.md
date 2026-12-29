# AI Output Humanizer Skill — Agent Guidance

This file is this project's agent charter, the per-project twin of the global agents constitution; the two-layer naming is ruled 2026-12-29 (`dl-20261229T155736-2563`) and defined in `~/.agents/agents-md-detail/new-project-scaffolding.md`.

## Purpose

See `PURPOSE.md` — one-paragraph outcome.

## Project structure

- `skills/ai-output-humanizer/SKILL.md` — the skill definition (primary artifact)
- `skills/ai-output-humanizer/references/` — pattern catalog, vocabulary tiers, tolerance matrix, examples
- `docs/` — architecture, domain model, developer workflows, UX

## Hubs and spokes

See `docs/agents-detail/project-navigation.md` for the full directory map.

## Test command

```bash
node tests/regex-scan-selftest.mjs   # pattern cases + engine parity + dispatcher tests (fast, no LLM)
./scripts/run-tests.sh [--k N] [--only TC-NN]   # full eval harness (default k=3; slow)
```

Runs the non-deterministic evaluation harness. Default: k=3, 7 test cases. See `tests/README.md` for details.

## Test command exemption

No standard unit-test framework applies. The test harness uses `opencode run` to exercise the skill and an LLM judge to score outputs. This is the project's test suite — run it before declaring changes complete.
