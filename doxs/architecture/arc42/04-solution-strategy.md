# 4. Solution Strategy

* **As-is:** Python GUI orchestrates; EA work in a JScript process per model
  (crash isolation, EA licence handling stays in EA); `names.txt` directly from
  SQLite so it works without EA.
* **Target (I1):** extract scan, `cscript` call and `names.txt` from the GUI
  into a GUI-free module with a CLI following findethedox ADR-002; compute a
  stable output folder from the model's relative path and pass it to the
  JScript, which then uses it as-is instead of creating `_n` folders
  (findethedox ADR-003). The GUI becomes a thin front end.
