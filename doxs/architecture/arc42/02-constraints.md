# 2. Constraints

| ID | Constraint |
|---|---|
| C1 | Diagram and XMI export need Windows, an installed and licensed Sparx EA and `cscript` (Windows Script Host). |
| C2 | `names.txt` works on every OS but only for `.qea` (SQLite). `.eap/.eapx` (Jet) and `.feap` (Firebird) are not read. |
| C3 | Python 3 standard library only (tkinter, sqlite3, csv, subprocess). |
| C4 | `cscript` output is decoded as `mbcs` (Windows code page). |
| C5 | Development rules: `AGENTS.md`. |
