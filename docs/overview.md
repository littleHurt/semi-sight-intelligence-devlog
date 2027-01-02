# Purpose and architecture

Everything on this page is a goal, a requirement or a plan, except the state column under *Planned units*, which says what has
been written. It is not a description of a working system.

## Purpose

The project starts from the premise that wafer defect work needs more than a class label: an engineer should be able to see which
model produced a result, what the conclusion rests on, and whether the same inputs lead to the same decision again. The project
aims at that, on hardware without a GPU.

## Requirements the design is held to

- The mandatory path is to run on CPU only, with no GPU and no LLM API key. A deterministic rule-based agent is to produce the
  diagnostic report when no LLM is present.
- One schema authority: JSON Schema (Draft 2020-12), with Rust types and Python models derived from it.
- One set of evidence files (a run manifest, an event log and an artifact index); other forms are to be derived from them.
- Model and data artifacts are to be loaded only after their path, size and digest are checked.
- Storage use is to stay under a fixed ceiling of 64 GiB, build output and caches included.
- An optional component receives no code, image or resource budget before a named consumer needs it.

## Language strategy

Rust-first Hybrid, decided for each unit separately and reversible. Python is kept by choice for model work. A Rust
implementation is chosen only when evidence about the whole system supports it, and keeping Python is a valid outcome.

## Planned units

| unit | role | state |
|---|---|---|
| environment probe | detect environment, resources and artifacts | only a preflight inside the deployment tool; unit not built |
| inference | verified CPU inference with ONNX | first version written, unfinished |
| agent | deterministic routing and the diagnostic report | first version of the rule-based report with measured map quantities, unfinished; routing not built |
| retrieval package build | a read-only retrieval package | not built, later release |
| deployment tool | deploy, verify, tear down, clean up | first version written, unfinished |
| contracts package | canonical schemas and fixtures; not a runtime | schemas written; package not built |
| MCP server, UI, LLM adapters | optional | not built, not activated |

Verification probes are scaffolding and do not count as these units.
