# Tests every design decision is put to

These are requirements on how decisions are taken and what the system has to meet. They do not describe a finished system.

Keys `goals_every_decision_is_measured_against` of `docs/semi-sight-intelligence_Project-Goals.md` in the private repository, copied unchanged; the rest of that file is not published.

```yaml
goals_every_decision_is_measured_against:
  purpose: These goals are decision tests applied before a choice is taken. Merely citing a goal is not compliance; the decision
    record must show how the choice was derived against it.
  G1_accumulated_result_serves_later_work:
    rule: Optimize for the finished system and downstream consumers, not only the current task or locally cheapest path.
    tests:
    - Identify the furthest known consumer of every published contract, artifact, runtime surface, and evidence field.
    - Reject a local shortcut when a later stage must undo it or when reversal cost is predictably rising.
    - Lay minimum-sufficient groundwork when current ownership already determines a reusable interface, but do not implement
      a future consumer early.
  G2_finished_whole_logically_runs:
    rule: The complete mandatory system must deploy, execute, verify, emit evidence, and teardown under its declared qualifying
      environment.
    subgoals:
      G2_a_qualifying_environment: The qualifying environment, CPU architecture, operating system, container boundary, storage
        reserve, and activated capabilities are explicit and machine-readable. Cross-platform support is required only where
        an identified consumer and evidence justify it.
      G2_b_domain_and_diagnostic_defensibility: A DiagnosticReport must trace conclusions to verified model output, declared
        domain logic, selected artifacts, tool results, and resolvable evidence references rather than arbitrary counters
        or silent heuristics.
      G2_c_portable_and_rerunnable: Code, contracts, dependencies, native identities, artifacts, configuration, and deployment
        inputs needed to execute after redeployment must be addressable and reproducible. Numeric bit-identity is required
        only when the relevant contract explicitly fixes all execution inputs and determinism conditions.
  G3_executability_is_the_verdict:
    rule: Document consistency establishes authority and scope; executable evidence establishes feasibility and behavior.
    tests:
    - Convert testable claims into assertions, probes, validators, or negative tests.
    - Do not accept static review as proof of runtime, ABI, FFI, concurrency, resource, packaging, or deployment behavior.
    - Prefer document-as-data with bounded validation over regex comparison of prose.
  G4_surface_unachievable_goals_honestly:
    rule: When all proportionate avenues are exhausted and a mandatory goal remains unachievable, record the attempts, evidence,
      blocker, owner, and affected gate instead of hiding the failure or silently weakening the goal.
    handoff: A task outside the owning scope records and hands off the finding; it does not unilaterally reopen a frozen decision.
  G5_evidence_gated_out_of_sequence_correction:
    rule: A defect or architecture risk discovered out of sequence may be corrected early only when all gate conditions hold.
    gate_conditions:
    - Demonstrated by a failing test, executed probe, measured command, or concrete incompatible artifact, not prediction
      alone.
    - Cost asymmetry is measured on at least one side using named artifacts, consumers, or operational impact.
    - Reversal or repair cost is rising rather than flat.
    change_form: A frozen L0-L5 surface is amended through the applicable C2-C4 change record or ADR, a targeted diff, owner
      ruling, invalidation analysis, and rollback path.
  G6_groundwork_is_not_future_implementation:
    rule: Groundwork publishes the minimum reusable capability owned by the current scope; future implementation decides a
      later consumer, workflow, or product behavior.
    gate_conditions:
    - The need is demonstrated against an already named consumer or frozen contract.
    - Cost asymmetry is measured using concrete artifacts or intervening tasks.
    - Deferral would increase reversal cost because an intermediate consumer or contract will ossify the surface.
    boundary_examples:
    - Publish a singular accessor for data already owned; do not design a future consumer bulk iteration API.
    - Make a canonical schema capable of carrying an accepted field; do not decide when an optional workflow populates it.
    - Create verification scaffolding with explicit must_not_decide and retirement conditions; do not ship it as the future
      implementation.
  G7_decision_attention_is_budgeted:
    rule: Owner attention, governance objects, probes, and build resources are scarce. Escalate only decisions whose later
      cost, shared surface, frozen authority, or irreversible mechanism warrants owner-level deliberation.
    anti_pattern: Do not turn reversible bookkeeping, local implementation detail, or already-ruled issues into new architecture
      deliberations.
```
