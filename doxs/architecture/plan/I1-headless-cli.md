# I1 – Headless CLI and stable output folders (manageSparxRepos)

**Status:** Proposal – awaiting developer approval. No code changed.
System plan: findethedox `doxs/architecture/plan/orchestrator-implementation-plan.md`, increment I1.
ADRs: findethedox ADR-002 (CLI contract), ADR-003 (deterministic paths) – *Accepted* (2026-12-19).
Decisions: Q2 Windows main environment, Q3 replace `_n` folders, Q5 pytest + GitHub Actions.

## 1. Changes

| # | Change | Files |
|---|---|---|
| 1 | Move scan, `cscript` call and `export_names_txt()` out of the GUI; `export_tree(src, out, *, diagrams=True, xmi=True, legacy_names=False, prune=False, timeout_s=1800, on_event)` | new `ea_batch_export.py` |
| 2 | CLI: `python ea_batch_export.py --src DIR --out DIR [--no-diagrams] [--no-xmi] [--legacy-names] [--prune] [--timeout SEC] [--jsonl] [--version]` | `ea_batch_export.py` |
| 3 | Output folder `<out>/<relative folder of model>/<sanitised stem>/`, built in `<folder>.tmp`, then replaced; `manifest.json` | `ea_batch_export.py` |
| 4 | JScript: optional 3rd argument `--exact` → `<output-root>` is used as the model folder, `buildUniqueFolder` is skipped. Without the argument the script behaves exactly as today. `--no-diagrams` / `--no-xmi` passed as `--no-png` / `--no-xmi` | `export_all_diagrams.js` |
| 5 | Timeout per model; on timeout the `cscript` process tree (incl. EA) is ended | `ea_batch_export.py` |
| 6 | Skip unchanged models (manifest); `--prune` removes manifest folders whose model is gone | `ea_batch_export.py` |
| 7 | Non-Windows: diagram/XMI part reported as `skipped` with reason; `names.txt` still written | `ea_batch_export.py` |
| 8 | GUI calls `export_tree` with a log callback; folder diff logic removed | `ea_batch_export_gui.py` |
| 9 | `--legacy-names`: today's behaviour (`_n` folders, no manifest) | both |
| 10 | README (CLI, layout), `requirements-dev.txt` (`pytest`), GitHub Actions (`windows-latest`, `ubuntu-latest`; EA tests skipped) | docs, `.github/workflows/tests.yml` |

`cscript` exit codes 0/1/2/3 are mapped: 0 → ok, 1 → item error, 2/3 →
item error with message. JSON-lines events and process exit codes as in
findethedox ADR-002 (`tool: "sparx-export"`).

## 2. Acceptance criteria

| AC | Criterion |
|---|---|
| AC-S1 | CLI and GUI produce the same output for the same input. |
| AC-S2 | Unchanged models are skipped on the second run; no `_n` folders, no `file_2.png`. |
| AC-S3 | `export_all_diagrams.js` without `--exact` behaves unchanged. |
| AC-S4 | `names.txt` identical to the current implementation for the same `.qea`. |
| AC-S5 | `--jsonl` lines validate against the contract schema; exit codes 0/2/1. |

## 3. Test concept

| Type | Test | Needs EA |
|---|---|---|
| Unit | path derivation, manifest logic, prune selection, `cscript` exit-code mapping, event output | no |
| Unit | `export_names_txt` on a fixture `.qea` (SQLite with a minimal `t_object`), incl. `;`, line breaks and NULLs | no |
| Integration | `export_tree(diagrams=False, xmi=False)` twice → skipped; touch model → re-export; delete + `--prune` | no |
| Integration | `run_js` with a stub `cscript` (Python script printing text and returning codes; timeout case) | no |
| Contract | CLI subprocess with `--jsonl`, schema validation | no |
| E2E | real export of a small fixture `.qea` with one package and one diagram | yes (`@pytest.mark.ea`, skipped otherwise) |
| Regression | `--legacy-names` output equals today's layout (stub cscript) | no |

## 4. Risks and documentation

* JScript cannot be unit-tested in CI; the `--exact` branch is small and covered by the EA E2E test (manual run on a machine with EA before review if no runner has EA).
* Manuals: `doxs/manuals/` created with installation, CLI and GUI usage; README updated.
