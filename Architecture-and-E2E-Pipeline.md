# Architecture and End-to-End Pipeline

This page traces **one concrete example** all the way through the VibeCheck pipeline, from a business-process diagram to a final pass/fail verdict. For what each module is individually responsible for, see its own page (linked from [Home](Home)); this page is about how they connect.

## The example: a loan-approval process

Picture a simple loan-approval business process, the kind a bank would draw as a BPMN diagram:

> **Start** → *Check active bank account* → (no account) → **Reject: no account** → **End**
> → (has account) → *Check credit score* →
>   - score < 600 → **Reject: poor credit** → **End**
>   - 600 ≤ score < 750 and amount ≤ 5000 → **Approve (Tier 2)** → **End**
>   - 600 ≤ score < 750 and amount > 5000 → **Reject: amount too high** → **End**
>   - score ≥ 750 → **Approve (Tier 1)** → **End**

This is an illustrative sketch of the diagram, not a literal file in the repository — but the Python implementation it corresponds to is real and lives in the repo at `module_02_extract/inputs/loan_approval.py`, used throughout Module 02's own tests and documentation:

```python
def process_loan_application(credit_score: int, requested_amount: float, active_bank_account: bool) -> str:
    status = "PENDING"
    approved_amount = 0.0

    if not active_bank_account:
        status = "REJECTED_NO_ACCOUNT"
        return status

    if credit_score < 600:
        status = "REJECTED_POOR_CREDIT"
    elif credit_score >= 600 and credit_score < 750:
        if requested_amount <= 5000.0:
            status = "APPROVED_TIER_2"
            approved_amount = requested_amount
        else:
            status = "REJECTED_AMOUNT_TOO_HIGH"
    else:
        status = "APPROVED_TIER_1"
        approved_amount = requested_amount

    temp_audit_log = f"Processed {approved_amount} for score {credit_score}"
    return status
```

This is exactly the kind of code an LLM might generate from the diagram above — and it's a good example precisely because it's *almost* right: notice the unused `temp_audit_log` line, a harmless "silent step" that doesn't affect behavior. A naive comparison between the diagram and the code could get confused by cosmetic differences like this; VibeCheck is built to see through them while still catching a genuine logic error, like an accidentally-swapped `<` for `<=` in the credit-score boundary.

## Step by step through the pipeline

### Step 1 — Module 01 takes the BPMN diagram in

The BPMN XML for the diagram above is parsed and stripped of purely visual detail (shape coordinates, colors), leaving the process logic: which tasks exist, which gateway (decision point) follows which, and what condition labels each branch. Module 01 then synthesizes formal temporal-logic (LTLf) properties from that structure — for example, a property equivalent in spirit to *"whenever the process reaches an Approved end state, the credit-score check must have already happened first"* — self-checks that property suite by mutating the diagram and confirming the properties actually notice the mutations, and finally compiles the validated properties into a specification automaton. **Module 01 never looks at the Python code above** — its automaton is built purely from the diagram.

*(Module 01's implementation is in active development on an unmerged feature branch as of this writing — see its own page for detail.)*

### Step 2 — Module 02 takes the Python code in, completely independently

In parallel (and with no knowledge of the BPMN diagram or Module 01's output), the Python function above goes to Module 02's `POST /verify` endpoint. Three things happen:

1. **V3 (structural)**: the function's AST is walked and turned into a WIR — a JSON graph with a `gateway` node for `if not active_bank_account`, another for the nested credit-score/amount decision, `block` nodes for the assignments, and `return` nodes for each exit. Coverage of how much of the source was successfully captured is measured; if it drops too low, verification aborts here regardless of what the other two layers would say.
2. **V2 (symbolic)**: Z3 explores the WIR's paths concretely-and-symbolically — trying to find inputs that reach each branch (e.g., what values of `credit_score`/`requested_amount`/`active_bank_account` reach the `APPROVED_TIER_2` branch) and confirming those paths are actually satisfiable, not just present in the graph.
3. **V1 (dynamic)**: the real function is run under tracing on a batch of randomly-generated inputs (drawing on the same guard literals the code itself compares against, e.g. actual boundary-adjacent credit scores), and a reference interpreter walks the WIR on the *same* inputs. Their event traces — branch taken, any stub/task calls, exceptions, and the final returned value — are compared. Because `temp_audit_log` never shows up as an observable branch or task call, it's invisible to this comparison (via "stutter elimination") — the harmless silent step doesn't cause a false mismatch. But if the code had a real bug — say, `credit_score < 600` was accidentally written as `credit_score <= 600` — a credit score of exactly 600 would take a different branch in the real code than in the WIR-derived expected trace, V1 would catch the divergence, and the certificate would fail.

The three scores combine into `combined_confidence = 1 - (1 - v1)(1 - v2)`, gated by V3's `abort` flag; if `combined_confidence >= 0.95` and V3 didn't abort, the WIR is accepted as a faithful model of the code and handed to Module 03 along with its certificate.

### Step 3 — Module 03 brings both sides together

Because an LLM is often asked to generate several candidate implementations of the same process, Module 03 first lifts each accepted WIR into its own automaton (matching the WIR's Python-side task/stub names against the diagram's BPMN task labels — exact match first, then fuzzy, then semantic, so `check_credit_score()` still matches a diagram task labeled "Check Customer Credit Score" even though the wording differs) and clusters implementations that produce structurally identical automata, so only one representative per cluster needs the expensive final check. That representative's automaton is then compared against Module 01's specification automaton using **divergence-sensitive stuttering bisimulation** — a check that tolerates harmless internal differences (like our unused `temp_audit_log` line) while refusing to tolerate a genuine behavioral divergence (like the `<`/`<=` bug above), and refusing to let a silently-infinite loop pass as equivalent to a normal wait state. The output is a PASS or FAIL per cluster, and on a FAIL, a concrete counter-example trace showing exactly where the code's behavior parts ways with the diagram's.

*(Module 03's implementation is also in active development — see its own page for detail on what's landed vs. documented.)*

### Step 4 — Module 04 shows the human the result

If someone pastes the `process_loan_application` code into the Module 04 Streamlit portal and clicks "Run Verification Pipeline," the portal POSTs it straight to Module 02's `/verify` endpoint (Module 03's batch/clustering flow is a separate, multi-implementation entry point, not this single-script UI path) and renders the resulting certificate: four percentage tiles (V3 coverage, V2 confidence, V1 confidence, combined confidence), a PASSED/FAILED banner, a per-layer telemetry breakdown, and the raw WIR JSON with a download button — everything Module 02 computed, made visible rather than hidden behind a bare yes/no.

## Why the two tracks stay separate until Step 3

It's worth stating explicitly why Module 01 and Module 02 never talk to each other until their outputs meet at Module 03: if Module 01's specification extraction had any visibility into the code it would eventually be checked against, it could — even unintentionally — end up encoding whatever the code happens to do rather than what the diagram actually says. That would make the whole verification circular: the code would always "pass," because the spec would have quietly been shaped to match it. Keeping the two tracks blind to each other until the independent comparison in Module 03 is what makes a PASS verdict actually mean something.
