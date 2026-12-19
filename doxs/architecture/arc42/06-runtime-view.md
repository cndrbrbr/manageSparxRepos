# 6. Runtime View

## 6.1 As-is – one model

1. Remember existing folders in `<out>`.
2. Windows: `cscript export_all_diagrams.js <model> <out>` → JS creates
   `<out>/<Model>` or `<Model>_n`, exports PNG + XMI.
3. `.qea`: new folder = directory diff (or `_unique_model_folder()`), write
   `names.txt` there.

## 6.2 Target (I1) – one model

```mermaid
sequenceDiagram
    participant C as CLI / GUI
    participant K as core
    participant J as cscript + JS
    participant M as manifest.json
    C->>K: export_tree(src, out, options)
    K->>K: target = out / rel(model parent) / stem
    K->>M: read
    alt unchanged (mtime + size + tool version)
        K-->>C: item skipped
    else new / changed
        K->>J: cscript js model target.tmp --exact (timeout)
        J-->>K: exit code + text
        K->>K: names.txt into target.tmp (.qea)
        K->>M: write manifest
        K->>K: replace target with target.tmp
        K-->>C: item ok / error
    end
```

On non-Windows hosts the diagram/XMI part is reported as `skipped` with
reason, `names.txt` still runs (as today).
