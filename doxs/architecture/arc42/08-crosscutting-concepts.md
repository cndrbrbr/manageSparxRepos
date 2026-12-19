# 8. Cross-cutting Concepts

* **Naming:** `sanitizeFileName` (JS) / `_sanitize_filename` (Python); file
  names contain package path, diagram title and diagram ID.
* **Error handling:** per diagram / package (JS), per model (Python).
* **Paths:** local and UNC supported by `ensureFolder`.
* **Target:** sub-task contract (findethedox ADR-002), output layout and
  manifest (ADR-003).
