# 1. Introduction and Goals

> The system-wide view of the document workflow (all four repositories)
> is documented in findethedox: [arc42](https://github.com/cndrbrbr/findethedox/tree/main/doxs/architecture/arc42) and
> [ADRs](https://github.com/cndrbrbr/findethedox/tree/main/doxs/architecture/adr) (added by findethedox PR #4). This folder documents
> only this repository and references the system documentation instead of
> copying it.

## 1.1 Purpose

manageSparxRepos finds Sparx Enterprise Architect models in a folder tree and
exports, per model, all diagrams as PNG, all packages below the root models as
XMI 1.1 and native XML, and – for `.qea` files – a `names.txt` list of all
elements. `names.txt` is indexed by allmydox (step ① of the workflow).

| ID | Requirement | Status |
|---|---|---|
| S1 | Recursive search for `.qea .qeax .eap .eapx .feap` | As-is |
| S2 | PNG of every diagram (packages and elements) with unique names | As-is |
| S3 | XMI 1.1 + native export of every package below the models | As-is |
| S4 | `names.txt` (`Name;ea_guid;Stereotype;Notes;Datum`) from `t_object` for `.qea`, without EA | As-is |
| S5 | GUI with folders, start, live log | As-is |
| S6 | Headless command-line mode with machine-readable progress | **Target (I1)** |
| S7 | Stable output folder per model; unchanged models skipped | **Target (I1)** |

## 1.2 Quality goals

1. Robustness – errors per diagram/package/model never stop the batch.
2. Idempotency – re-running on unchanged models produces nothing new (target).
3. Completeness – every diagram, including diagrams under elements.

## 1.3 Stakeholders

Owner/developer (cndrbrbr); architects using the exports; the findethedox
orchestrator (target) as a programmatic caller.
