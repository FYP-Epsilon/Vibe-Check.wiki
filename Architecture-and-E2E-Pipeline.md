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
2. **V2 (symbolic)**: Z3 explores the WIR's paths concretely-and-symbolically — negating branch conditions one at a time and solving for concrete inputs that reach the branch not yet explored (e.g., a `credit_score` value that satisfies `>= 600`, then one that additionally satisfies `< 750`, and so on), confirming those paths are actually reachable in the real code rather than just present in the graph. This *would* produce a concrete input sitting exactly on a boundary like `credit_score = 600` as a natural side effect of exploring both sides of that guard — but V2's confidence score measures path-feasibility/coverage, not a per-input correctness comparison against the WIR, so finding that input isn't the same as verifying what happens at it is *correct*.
3. **V1 (dynamic)**: the real function is run under tracing on a batch of randomly-generated inputs, and a reference interpreter walks the WIR on the *same* inputs. Their event traces — branch taken, any stub/task calls, exceptions, and the final returned value — are compared. Input generation is type-driven: `bool` parameters are drawn from both `True` and `False` on essentially every run; `str` parameters are drawn from a pool of the actual string literals the code's own guards compare against (e.g. `"urgent"`), guaranteeing both sides of a string-valued guard get exercised; `int`/`float` parameters, by contrast, are drawn uniformly from a fixed range (`-100`–`100`) with no targeting of specific boundary values. Because `temp_audit_log` never shows up as an observable branch or task call, it's invisible to V1's comparison (via "stutter elimination") — the harmless silent step doesn't cause a false mismatch. A bug V1 *would* catch reliably: if `if not active_bank_account:` were accidentally inverted to `if active_bank_account:`, V1's traces would diverge on nearly every run (both `True` and `False` are drawn constantly), and the certificate would fail.

**An honest gap, stated rather than hidden**: a bug that only manifests at an exact numeric boundary — say `credit_score < 600` typo'd as `credit_score <= 600` — is a genuinely harder case for the current implementation. V1's uniform `-100`–`100` sampling isn't guaranteed to land on `600` at all (it's outside that range entirely, in this example), and V2, while it would happily generate `600` as a matter of exploring both sides of that guard, doesn't itself compare the WIR's predicted outcome against the code's actual outcome at that point — it isn't a per-input oracle the way V1 is. Pooling numeric guard literals for V1 the same way string literals already are is a real, open backlog item — the project's own mutation-calibration notes describe this as a case that was anticipated going in, distinct from the (already-fixed, string-only) literal-coverage gaps V1's string pool addresses today.

The three scores combine into `combined_confidence = 1 - (1 - v1)(1 - v2)`, gated by V3's `abort` flag; if `combined_confidence >= 0.95` and V3 didn't abort, the WIR is accepted as a faithful model of the code and handed to Module 03 along with its certificate.

### Step 3 — Module 03 brings both sides together

Because an LLM is often asked to generate several candidate implementations of the same process, Module 03 uses two distinct mechanisms in sequence, not one:

- **Clustering, via bisimulation (comparing implementations against *each other*).** Each accepted WIR is first lifted into its own automaton (matching the WIR's Python-side task/stub names against the diagram's BPMN task labels — exact match first, then fuzzy, then semantic, so `check_credit_score()` still matches a diagram task labeled "Check Customer Credit Score" even though the wording differs). **Divergence-sensitive stuttering bisimulation** is then computed per implementation — a check that tolerates harmless internal differences (like our unused `temp_audit_log` line) while refusing to let a silently-infinite loop pass as equivalent to a normal wait state — and implementations whose canonical, bisimulation-reduced structure hashes identically are clustered together, so only one representative per cluster needs the expensive final check.
- **Spec conformance, via model checking (comparing the representative against Module 01's spec).** The chosen representative is checked against properties derived from Module 01's LTLf property suite using automata-theoretic model checking: each property is translated into a "monitor" automaton for its *negation*, an on-the-fly product of the representative's automaton and the monitor is explored, and a violating state being reachable in that product is what a FAIL means (an empty/unreachable product is a PASS). This is where a genuine behavioral divergence — like the `<`/`<=` bug above, if it survived Module 02 — would actually be flagged against the specification, distinct from the clustering step above.

The output is a PASS or FAIL per cluster, and on a FAIL, a concrete counter-example trace showing exactly where the code's behavior parts ways with the diagram's.

*(Module 03's implementation is also in active development — see its own page for detail on what's landed vs. documented.)*

### Step 4 — Module 04 shows the human the result

If someone pastes the `process_loan_application` code into the Module 04 Streamlit portal and clicks "Run Verification Pipeline," the portal POSTs it straight to Module 02's `/verify` endpoint (Module 03's batch/clustering flow is a separate, multi-implementation entry point, not this single-script UI path) and renders the resulting certificate: four percentage tiles (V3 coverage, V2 confidence, V1 confidence, combined confidence), a PASSED/FAILED banner, a per-layer telemetry breakdown, and the raw WIR JSON with a download button — everything Module 02 computed, made visible rather than hidden behind a bare yes/no.

## Why the two tracks stay separate until Step 3

It's worth stating explicitly why Module 01 and Module 02 never talk to each other until their outputs meet at Module 03: if Module 01's specification extraction had any visibility into the code it would eventually be checked against, it could — even unintentionally — end up encoding whatever the code happens to do rather than what the diagram actually says. That would make the whole verification circular: the code would always "pass," because the spec would have quietly been shaped to match it. Keeping the two tracks blind to each other until the independent comparison in Module 03 is what makes a PASS verdict actually mean something.
