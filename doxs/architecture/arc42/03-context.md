# 3. Context and Scope

```mermaid
flowchart LR
    U((User)) --> GUI["ea_batch_export_gui.py"]
    SRC[("Folder tree<br/>EA models")] --> GUI
    GUI -- "cscript per model" --> JS["export_all_diagrams.js"]
    JS -- "COM EA.Repository" --> EA["Sparx EA"]
    GUI -- "sqlite3 read-only (.qea)" --> SRC
    JS --> OUT[("&lt;out&gt;/&lt;Model&gt;[_n]/<br/>Package/…/*.png<br/>xmi/xmi11, xmi/native")]
    GUI --> OUT2[("&lt;out&gt;/&lt;Model&gt;[_n]/names.txt")]
    OUT2 --> AMD["allmydox<br/>(indexes names.txt)"]
    ORCH["findethedox orchestrator<br/>(target, I2)"] -. "CLI, JSON lines (target)" .-> GUI
```

Interfaces: `cscript //nologo export_all_diagrams.js <model> <outRoot>`
(exit 0 ok, 1 error, 2 usage, 3 file not found); EA COM `OpenFile`,
`PutDiagramImageToFile`, `ExportPackageXMI`; `.qea` table `t_object`.
