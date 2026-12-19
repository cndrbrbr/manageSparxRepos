# 11. Risks and Technical Debt

| ID | Finding (verified in code) | Addressed in |
|---|---|---|
| T-S1 | `buildUniqueFolder` (JS) and `_unique_model_folder` (Python) create `<Model>_n` on every re-run → duplicates downstream. | I1 (`--exact`, ADR-003) |
| T-S2 | The `names.txt` folder is found by comparing folder lists before/after the JS run – fragile if other folders appear. | I1 (core decides the folder) |
| T-S3 | No timeout on `cscript`; a hanging EA blocks the batch. | I1 |
| T-S4 | `names.txt` only for `.qea`; the other formats produce no searchable text. | later (not in I1) |
| T-S5 | `names.txt` is one CSV text; allmydox sees one long paragraph – element-level context is lost. | I5 candidate F2 |
| T-S6 | No automated tests. | I1: pytest (+ CI on Windows; EA-dependent tests skipped without EA) |
