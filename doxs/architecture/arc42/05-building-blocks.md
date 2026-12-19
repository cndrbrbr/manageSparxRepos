# 5. Building Block View

## 5.1 As-is

| File | Content |
|---|---|
| `ea_batch_export_gui.py` | tkinter `App`: folder pickers, `run_export()` (scan, cscript call, detection of the new model folder by directory diff, `names.txt`), `export_names_txt()`, `_unique_model_folder()` |
| `export_all_diagrams.js` | `main()` (open model, loop models), `exportPackagesBelowModelXMI`, `exportPackageXMI`, `exportPackageRecursive` (diagrams incl. element diagrams), `buildUniqueFolder` (`<Model>_n`), `avoidOverwrite` (`file_n.ext`), `ensureFolder` (local + UNC) |
| `start.bat` | starts the GUI |

## 5.2 Target (I1)

```mermaid
flowchart TB
    gui["ea_batch_export_gui.py<br/>tkinter (thin)"] --> core
    cli["ea_batch_export.py main()<br/>argparse, --jsonl"] --> core
    core["ea_batch_export.py core<br/>find_models · plan (manifest) ·<br/>run_js(timeout) · export_names_txt ·<br/>write_atomic"]
    core -- "cscript … &lt;model&gt; &lt;exact folder&gt; --exact" --> js["export_all_diagrams.js"]
```

| Change | Detail |
|---|---|
| new `ea_batch_export.py` | core + CLI; `export_names_txt()` moves here unchanged |
| `export_all_diagrams.js` | optional 3rd argument `--exact`: use `<output-root>` as the model folder (no `buildUniqueFolder`). Without it: behaviour unchanged. |
| `ea_batch_export_gui.py` | calls the core; no directory-diff detection any more |
