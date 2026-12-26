# Mission and positioning

These are the goals of the project and the limits of its scope. They do not describe a finished system.

Keys `project_mission`, `project_positioning` of `docs/semi-sight-intelligence_Project-Goals.md` in the private repository, copied unchanged; the rest of that file is not published.

```yaml
project_mission: Build an executable, verifiable, deployable, teardown-capable, reproducible semiconductor anomaly inference
  platform for constrained hardware that produces evidence-grounded diagnosis. Use Rust-first Hybrid only where stable system-facing
  boundaries gain evidence-backed whole-system value, while retaining Python where AI/ML ecosystem, experimentation, training,
  export, analysis, and high-change integration provide stronger value.
project_positioning:
  is:
  - an evidence-grounded anomaly inference and diagnosis platform
  - a constrained-hardware deployment and reproducibility exercise
  - a language-neutral contract system with evidence-gated implementation candidates
  - a reversible Rust-first Hybrid architecture strategy
  is_not:
  - a blanket Python-to-Rust rewrite
  - a Pure Rust success metric
  - a prebuilt distributed product
  - a reason to activate optional AI, UI, retrieval, observability, FFI, or platform mechanisms without consumers and evidence
  - Production-ready merely because architecture documents or probes exist
```
