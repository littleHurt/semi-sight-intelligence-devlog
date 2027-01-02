# Execution plan

This is a plan. Its dates are targets, and what it describes is not built unless the text says so. Codes such as T1-02, OSF-EVID-06 or OR-0276 are identifiers of tasks, open items and decisions in the private repository. The text was written before the first milestone (M1); work on M1 and M2 has since been carried out, with open items.

Sections "2. Ahead", "3. How a milestone is run", "4. Assigned open items", "5. When to re-plan" of `docs/execution_plan.md` in the private repository, copied unchanged; the rest of that file is not published.

## 2. Ahead

Release 1 is `portable_minimal`, shown as a demonstrable release. Release 2 adds the standard profile. Formal Acceptance follows.

### M0 Plan and permissions (target 2027-01-10)

| task | what | done when |
|---|---|---|
| T0-01 | rule what a public summary may say before Acceptance (S1-S7), with its ChangeRecord | the ruling is committed; nothing is published before it |
| T0-02 | create the public summary repository: allow-list export, new history, read-only licence | the export is reproducible by one script and holds only listed files |
| T0-03 | amend the Main Plan: an implementation phase between Readiness and Acceptance, the model work (WP-13) moved into it | ChangeRecord committed and independently reviewed |
| T0-04 | short licence policy (`OSF-PLAN-18`) | a dependency or dataset can be judged allowed or not |
| T0-05 | choose the dataset and verify its licence | the licence text is recorded and satisfies T0-04 |
| T0-06 | authorize M1 | one ruling naming its units and limits |

### M1 Thin end-to-end (target 2027-02-28)

| task | what | done when |
|---|---|---|
| T1-01 | prepare data and train a small wafer-map classifier; export to ONNX | the export runs and its inputs are addressable by digest |
| T1-02 | inference unit: verified artifact loading, CPU inference (Python first) | a tampered artifact is refused; a reference input gives the recorded output |
| T1-03 | rule-based agent producing a DiagnosticReport from that output | it runs with no GPU and no LLM key and validates against the schema |
| T1-04 | the three canonical evidence files from the real path (`OSF-SLICE-01`, `OSF-EVID-06`) | structural and value checks run on the emitted files |
| T1-05 | one command to deploy, verify and tear down (`OR-0276` (ii)) | it runs from a clean checkout and leaves the declared residual only |

### M2 Depth (target 2027-03-21)

| task | what | done when |
|---|---|---|
| T2-01 | defect taxonomy and severity grades with cited sources (`OSF-PLAN-06`, `-07`) | each grade resolves to a source or is declared an assumption |
| T2-02 | wafer spatial analysis for yield questions | a report cites the spatial evidence it used |
| T2-03 | differential and replay checks on the real units | Tier-1 replay reproduces the recorded decision |
| T2-04 | security and failure negatives, resource and Storage preflight | each negative fails for its stated reason |
| T2-05 | retire the verification scaffolds the real units replace | the registry rows are closed or re-deferred with a reason |

### M3 Demonstrable release 1 (target 2027-04-11)

| task | what | done when |
|---|---|---|
| T3-01 | demonstration path and documentation | a new reader can run it from the documents alone |
| T3-02 | release-level checks and independent review | findings dispositioned |
| T3-03 | update the public summary | the export holds only what T0-01 allows |

### R2 and Acceptance (after M3, not yet broken into tasks)

Packaged retrieval, authenticated MCP, an optional LLM adapter (each needs its own activation), then Acceptance and claim activation.

## 3. How a milestone is run

One authorization ruling, one written plan and one independent review of the milestone. The full S1-S7 workflow only for a shared, frozen or
irreversible choice. No sealed record per step. Unchanged: the owner's word for commit, push and merge; the stop conditions of `OR-0250`;
gate and claim verdicts are the owner's; a material change is still reviewed; the three canonical evidence files; `blocked` is never `pass`.

## 4. Assigned open items

`OSF-SLICE-17`, `OSF-EVID-08` with M1; `OSF-PLAN-20` with M2. `U1` and `SERDE1` run when a task touches their locks.
The public summary is updated at the close of each milestone.

## 5. When to re-plan

M1 not done by 2027-03-14; or a dataset with an acceptable licence is not found; or the owner's available time changes.
The first answer to a slip is a later date or a smaller scope, not weaker checks.
