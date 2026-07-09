# Module 02: Verified IR Extraction

## Overview

Module 02 is the bridge between **untrusted, LLM-generated Python workflow code** and the formally verifiable representations the rest of VibeCheck needs. It takes a single Python function (the "workflow" — typically produced by an LLM from a BPMN specification) and produces two things:

1. A **Workflow Intermediate Representation (WIR)** — a JSON control-flow graph (nodes, edges, guards, task calls) extracted from the code's AST.
2. A **multi-modal correctness certificate** — a confidence score, backed by three independent verification techniques, that the WIR is a faithful model of what the code actually does.

Without this certificate, Module 03's equivalence checking would be checking the wrong thing: a WIR that doesn't match its source code's real behavior would let Module 03 "prove" properties about code that was never actually run. Module 02 exists so that when a WIR reaches Module 03, there's a quantified, evidence-backed reason to trust it — not just an assumption.

**Input**: raw Python source (one workflow function, possibly calling task-API "stub" functions).
**Output**: the WIR JSON, plus `v1_confidence` / `v2_confidence` / `v3_confidence` / `combined_confidence` and a `passed` boolean, served over a FastAPI `/verify` endpoint.

## How it works: three independent verification layers

The central design idea is that no single verification technique is trustworthy alone — each has blind spots. Module 02 runs three techniques that fail in *different, uncorrelated* ways, then combines their evidence:

| Layer | Technique | Question it answers |
|---|---|---|
| **V3 — Structural** | AST → CFG extraction (`ast_extractor/`): dominator analysis, guard-expression flattening, control/data-variable classification | "Does the WIR structurally match the code's syntax?" |
| **V2 — Symbolic** | Bounded concolic execution with Z3 (`z3_sym_engine/`): k-bounded loop unrolling, branch-negation path exploration, container-input seeding | "Are the paths through the WIR logically feasible in the code?" |
| **V1 — Dynamic** | Differential testing (`dynamic_tracer/`): a reference interpreter walks the WIR while the real code runs under `sys.settrace`/`sys.monitoring`, and their execution traces are compared | "Do the code and the WIR actually *behave* the same, on real concrete inputs?" |

**V3** is a gate, not a vote: if the AST can't be faithfully turned into a graph (`abort=True`), verification fails immediately regardless of what V1/V2 say, because a low-fidelity WIR means every downstream check ran against the wrong model. **V1 and V2 are combined as independent evidence of correctness**:

```
combined_confidence = 1 - (1 - v1_confidence) * (1 - v2_confidence)
```

This is the standard parallel-reliability formula: if either layer is confident the code is correct, the combined score is high; both would have to be simultaneously wrong for the certificate to be wrong. A WIR is accepted once `combined_confidence >= 0.95`.

### Worked example — how V1 actually catches a bug

Say a workflow's source has:

```python
def workflow(issue: dict) -> str:
    if issue["priority"] == "urgent":
        return "escalate"
    return "queue"
```

V3 extracts a WIR with a `gateway` node testing `issue["priority"] == "urgent"` and two `return` nodes. V1 then runs the *real* function under tracing, and separately walks the WIR with a reference interpreter, on the same randomly-generated inputs (e.g. `issue={"priority": "urgent"}`, `issue={"priority": "low"}`, ...). For each input, it records an event sequence — which branch was taken, what stub functions were called, what exception (if any) was raised, and (as of the most recent engineering session) what value was actually returned — from *both* the real code and the WIR interpreter, and compares them with a longest-common-subsequence alignment. If a mutated or hallucinated version of this function returned `"escalated"` (a typo) instead of `"escalate"`, the two traces would diverge on that final value, V1's confidence would drop, and `combined_confidence` would fall below the 0.95 threshold — the certificate correctly flags the WIR as untrustworthy even though the *structure* (V3) and the *reachability* (V2) both looked fine.

## Novelties / research contributions

**1. Three-layer independent verification, not a single technique.** Most LLM-code-verification approaches lean on one signal (usually testing or symbolic execution alone). Combining structural (V3), symbolic (V2), and dynamic-differential (V1) evidence — explicitly designed so each layer's failure mode is uncorrelated with the others' — means a bug that's invisible to one layer (e.g. a logic error that produces a structurally valid, symbolically reachable, but behaviorally wrong program) is still likely to be caught by another.

**2. A WIR reference interpreter as the correctness oracle, not a second copy of the code.** V1 doesn't just re-run the code twice — it walks the *extracted graph itself* with an independent interpreter and checks that the graph's own claimed behavior matches reality. This means V1 is really validating the WIR (Module 03's actual input), not just the source code in isolation.

**3. Return-value observability, added and measured, not just claimed.** For most of this project's development, the dynamic layer observed *control flow* (which branch, which task call, which exception) but never the function's actual *return value* — so two implementations that took identical branches and called identical stubs, but computed a different final answer, looked identical to V1. This was closed in the most recent engineering session by adding a synthetic `return_value` trace event to both the real-code side and the WIR-interpreter side, with a strict false-alarm guard: if the reference interpreter can't evaluate a return expression, no return-value comparison happens for that run at all, rather than fabricating a value. Measured effect on a held-out natural-bug corpus (164 real, LLM-generated behavioral bugs across 3 model families): logic-class bug detection rose from **91.18% to 100%** in same-lineage comparison mode, and from **77.94% to 88.24%** in cross-implementation comparison mode — while the false-alarm rate on correct code stayed exactly unchanged (5.88%), confirmed by re-running the full calibration and getting byte-identical numbers.

**4. A calibration methodology, not a hand-picked threshold.** The 0.95 (self-mode) / 0.10-`combined_confidence`-vs-`tau` (differential mode) operating points are derived empirically: 427 synthetic mutants across 9 operator classes with applicable sites in this corpus (guard negation, dropped steps, wrong-variable substitution, ... — 10 mutation operators are implemented in total, but `off-by-one-loop` never finds an applicable site in this particular corpus) are used to select a threshold via Youden's J statistic on a held-out calibration split, and re-verified on a disjoint evaluation split. Reported detection numbers are separated into three figures — genuine-bug detection, equivalent-mutant specificity, and false-alarm rate on untouched code — rather than one conflated "accuracy" number, because a mutation that happens to be behaviorally equivalent to the original program is not the same failure class as a real miss.

**5. A same-lineage vs. cross-implementation comparison mode, chosen by what can be assumed shared.** Comparing a mutant against its own base program is different from comparing two independently-written implementations of the same task: in the first case, branch-structure divergence is real signal (the mutation caused it); in the second, two correct implementations can legitimately take different branch structure through equally-valid style choices. Module 02 supports both (`comparison_mode: "strict" | "task_only"`), decided by what the two compared programs can assume they share *before* looking at any score — not tuned after the fact to make numbers look better. Measured effect: cross-implementation false-alarm rate (implementation-freedom style differences wrongly flagged as bugs) dropped from 25% to 10% under the appropriate mode, at a measured, reported cost to mutation-detection sensitivity — the trade is stated explicitly rather than hidden.

**6. Honest limitation reporting as a design principle, not an afterthought.** Several capabilities were deliberately *removed* rather than kept as unused/overclaimed surface area — for example, an earlier symbolic-state-merging optimization (QCE) that was never actually wired into the execution loop was deleted rather than left in the codebase implying a capability that didn't exist. Similarly, a wall-clock timeout guarding the `/verify` endpoint is documented with the precise boundary of what it can and cannot protect against (it reliably bounds a hung Python loop; it cannot, in CPython, preempt a single long-running C-level statement holding the interpreter lock — a real, tested, and explicitly documented gap rather than a silently assumed guarantee).

---

*Owner: this module was implemented and is maintained directly against the current source (`module_02_extract/`); this page reflects the current, verified implementation state rather than the original design docs, which have since diverged in places (e.g. the original certificate formula included a V3 term that was later removed for making the verdict vacuous).*
