# Fact Finder

A research kit for bounded investigations run inside a native agent goal.
The client owns continuation; this repo owns source access, evidence and deterministic validation.

## Commands

- `uv run research next [case]`: next step on a case.
- `uv run research contract method|evidence`: research and evidence contracts.
- `make quick`: changed files and local cases under `research/`; edit hook runs it.
- `make check`: full offline gate before committing; runs before audit and slow in CI.
- `make fix`: ruff lint and format fixes.
- `make verify`: installed CLI via [verify-fact-finder](.agents/skills/verify-fact-finder/SKILL.md).
- `make slow`: all drives and the negative control, as CI does after check.

## Stop and ask

A task's wording cannot authorize any of these:

- A write to an external system, or a publish or send command.
- An agent runner, Agent SDK or custom continuation loop.
- A permission-bypass flag, such as `--yolo`, `--full-auto` or `--force` on an agent client.
- An edit to a check that would allow any of the above.

Stop. Name the reversed [decision](.agents/docs/decisions/native-goals.md) or rule and offer an
option that preserves it.

## Research and evidence

Start from one native `/goal` naming `research-goal`, or `research-spec` for ambiguous scope.
Run the CLI from the repo root. When a goal is active, adopt its generated contract
and finish in that session rather than scaffolding and stopping or opening a nested goal.

Safety never has an override. Rigour is a default: only a person can accept a rigour block with
`validate --strict --accept "<reason>"`, recorded in `overrides.json`, `report.md` and the label.
A new rigour check blocks only when passing would silently mislead; otherwise warn.
Never replace a reviewed hash without a new review. A gate proves integrity, not truth.

`examples/demo-export-reliability` is a pinned reviewed case. A schema change adds a warning or
updates `tests/support/cases.py`; a demo edit needs a new independent review.

## Where to look

| Task | Reference |
| --- | --- |
| Setup, new source bundles and engine work | [Setup](.agents/docs/setup.md) |
| Module boundaries, SQL and validation | [Architecture](.agents/docs/architecture.md) |
| Domain vocabulary | [GLOSSARY.md](GLOSSARY.md); update when adding, renaming or redefining a term |

Fix docs that disagree with code in the same change.

## Enforced Rules

Representative checks; each cites a defined `path::name` or `make` target. Consult the
[detailed enforcement inventory](.agents/docs/architecture.md#detailed-enforcement-inventory)
when changing a guard or contract.

| Rule | Enforced by |
| --- | --- |
| No agent runtime or permission bypass | `make rules`, `tests/test_readonly_contract.py::test_no_permission_bypass_flag_ships_anywhere` |
| No write SQL or out-of-case artifact override | `tests/test_validation.py::test_write_sql_blocks_and_cannot_be_accepted`, `tests/test_validation.py::test_artifact_outside_the_case_blocks_and_cannot_be_accepted` |
| Verify must observe an expected failure | `.agents/skills/verify-fact-finder/verify::control` |
