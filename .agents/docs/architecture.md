# Architecture

`fact-finder` is a research kit, not an agent runtime. The client owns execution. The repo
owns everything around it.

`pyproject.toml` lists the module layers, and `make boundaries` enforces them. Skills, bundles, hooks,
and the contract are package data, so a consumer gets them from its pin. Consumer code imports only
`fact_finder.api`.

## Source boundary

A bundle is one `<name>.toml`. `client_configs` generates each client's shape and deny list from its
server. It adds only what is missing and keeps every existing value. A server name it did not add is a
collision: the command fails and changes nothing. `config/sources.json` says which sources a repo
wants. The local `.research/wiring.json` records what research added. `reconcile_clients` is the one
path that brings client files in line with both.

`read_only_control` names one mechanism from a closed set. `research doctor` fails when `url_suffix`,
`server_flag`, `arg_absent`, or `statement_allowlist` does not hold. It reports `credential_scope`,
`credential`, and `native` as declared, because they live in a grant no file can show. Doctor never
contacts a server, so a pass says nothing about what the upstream server does.

## SQL boundary

`readonly_sql` parses preserved SQL under eight dialect readings and requires every reading that parses
to be read-only. It cannot detect `SELECT side_effect_proc()`. The read-only role on the connection is
the real guard.

## Validation

Each finding has a kind, and `validation.assess_case` decides what blocks. `evidence_findings` reads
the evidence contract through `evidence_files`, which loads `evidence_models`. `acceptance` records a
person's override in `overrides.json`. `feedback.problem` renders every message in one format.

## Deliberate omissions

The repo has no subprocess runners, cycle markers, retry loop, progress hash, stall detector, machine
challenge state, permission bypass flags, status renderer, or publishing layer. See
[the decision record](decisions/native-goals.md) and [the canary](../../evals/native-goal/README.md).

## Detailed enforcement inventory

Paths and symbols are relative to the repository root. These are checks on the contracts;
the [safety boundaries](../../AGENTS.md#stop-and-ask) still apply.

| Rule | Enforced by |
| --- | --- |
| No agent SDK import or process spawn in `src/`, `evals/`, or `scripts/`. Exempt: `scripts/check_agent_setup.py` (client version probes), `tests/`, and the verify helper (it runs `git`, `uv`, and the built CLI, and stubs agent clients) | `make lint` (ruff TID251), `make rules` |
| Preserved SQL is read-only under every dialect reading | `tests/test_readonly_sql.py::test_rejected`, `tests/test_readonly_sql.py::test_writes_the_parser_reads_as_reads_are_rejected` |
| Write SQL, unreadable SQL, and out-of-case artifacts cannot be accepted | `tests/test_validation.py::test_write_sql_blocks_and_cannot_be_accepted`, `tests/test_gate_honesty.py::test_unreadable_queries_fail_closed`, `tests/test_validation.py::test_artifact_outside_the_case_blocks_and_cannot_be_accepted` |
| Each bundle meets a named read-only control, and enabled servers match it | `tests/test_readonly_contract.py::test_bundle_satisfies_its_declared_control`, `tests/test_doctor.py::test_removed_readonly_suffix_fails` |
| Every bundle's claude.ai connector write tools are denied in the shared `.claude/settings.json` | `tests/test_source_bundles.py::test_setup_denies_every_bundles_connector_writes_in_shared_settings` |
| Network clients, cloud SDKs, and warehouse drivers appear only in `src/fact_finder/google_api.py` | `make rules` |
| No `noqa` or per-file ignore turns off a TID251 ban outside the named owners | `make rules`, `tests/test_import_bans.py::test_only_named_owners_skip_the_import_bans`, `tests/test_import_bans.py::test_the_core_bans_stay_listed` |
| No permission-bypass flag ships | `tests/test_readonly_contract.py::test_no_permission_bypass_flag_ships_anywhere` |
| Layers hold, and models forbid unknown fields | `make boundaries`, `make lint` (ruff TID251 bans pydantic.BaseModel) |
| Instruction text stays under its limit, and doc links resolve | `tests/test_docs_contract.py::test_all_instruction_text_stays_under_the_limit`, `tests/test_docs_contract.py::test_relative_doc_links_resolve` |
| `make verify` can fail: its control asserts a wrong result and must observe FAIL | `.agents/skills/verify-fact-finder/verify::control` |
| A skipped, xfailed, or xpassed test fails the run | `tests/conftest.py::pytest_sessionfinish` |
| Tests never sleep or read elapsed time: a sleep is slow and flaky, so wait on an event or inject a fake clock | `make lint` (ruff TID251; the banned calls are in tests/ruff.toml) |
| A test never skips or xfails without a literal reason string | `tests/test_strict_mode.py::test_every_skip_has_a_reason` |
