# 10. Quality Requirements

| ID | Scenario | Expected (target) |
|---|---|---|
| Q-S1 | One model cannot be opened. | `item error`, exit code 2, others exported. |
| Q-S2 | Same tree exported twice, nothing changed. | All models `skipped`. |
| Q-S3 | A model is changed. | Its folder is replaced; no `_n` folders, no `file_2.png`. |
| Q-S4 | Two models `Arch.qea` in different folders. | Two different output folders (relative path). |
| Q-S5 | EA hangs. | Model aborted after the timeout, `cscript` and EA processes ended. |
