# VibeCheck: Verified Translation Validation Framework

**VibeCheck is a post-hoc formal verification framework that mathematically checks whether LLM-generated Python workflow code actually does what its originating BPMN business-process specification says it should.**

## The problem

Large language models are increasingly used to turn a business-process diagram (BPMN — Business Process Model and Notation, the industry-standard way to draw a workflow like "loan application → credit check → approve or reject") into executable code. That code usually *looks* right and often *is* right — but "usually" isn't good enough when the process being automated is a loan approval, an incident escalation, or anything else where a subtle logical mistake (a swapped condition, a skipped step, a wrong default) has real consequences. LLMs can hallucinate plausible-looking control flow that quietly diverges from the spec, and that divergence is hard to catch by reading the code, because the code still compiles, still runs, and still looks like it does the right thing.

VibeCheck's answer is not "trust the LLM" and not "manually review every line" — it's **formally verify the generated code against the original specification**, the same way safety-critical software is checked against its requirements, and produce a quantified, evidence-backed certificate rather than a gut feeling.

## The approach: two independent tracks, meeting in the middle

```
   BPMN XML                              LLM-Generated Python Code
      │                                              │
      ▼                                              ▼
┌─────────────┐                              ┌──────────────────┐
│  Module 01  │                              │    Module 02      │
│Spec Analysis│                              │Verified IR         │
│             │                              │Extraction           │
│ BPMN → LTLf │                              │ Python → WIR + a    │
│ → automaton │                              │ 3-layer confidence  │
│             │                              │ certificate (V1/V2/ │
│             │                              │ V3)                 │
└──────┬──────┘                              └─────────┬────────┘
       │        specification automaton                │  verified WIR
       │                                                │
       └───────────────────┬────────────────────────────┘
                            ▼
                    ┌───────────────┐
                    │   Module 03    │
                    │  Equivalence   │
                    │     Engine     │
                    │                │
                    │ Divergence-    │
                    │ sensitive      │
                    │ stuttering     │
                    │ bisimulation   │
                    │ → PASS/FAIL +  │
                    │ counter-example│
                    └───────┬────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │   Module 04    │
                    │ Verification   │
                    │    Portal      │
                    │ (Streamlit UI) │
                    └───────────────┘
```

The key design decision is that **the specification track (Module 01) and the code track (Module 02) run completely independently of each other**. Module 01 never sees the generated code; Module 02 never sees the BPMN diagram. This isn't an oversight — it's deliberate: if the specification extraction had any knowledge of the code it would eventually be checked against, the whole verification would be circular (the "spec" could quietly bend to match whatever the code happens to do, and the check would prove nothing). The two tracks only meet at Module 03, where both sides are already-finished, independently-produced mathematical objects, and the comparison between them is what produces the actual verdict.

## The four modules, briefly

| Module | Name | Role | Wiki page |
|---|---|---|---|
| 01 | Specification Analysis | BPMN XML → temporal-logic properties (LTLf) → a specification automaton | [Module 01: Specification Analysis](Module-01-Specification-Analysis) |
| 02 | Verified IR Extraction | LLM-generated Python → Workflow Intermediate Representation (WIR) + a 3-layer (structural/symbolic/dynamic) correctness certificate | [Module 02: Verified IR Extraction](Module-02-Verified-IR-Extraction) |
| 03 | Equivalence Engine | Compares the spec automaton and the code's WIR via divergence-sensitive stuttering bisimulation → PASS/FAIL + counter-example | [Module 03: The Equivalence Engine](Module-03-Equivalence-Engine) |
| 04 | Verification Portal | Streamlit front end — paste code, see the certificate | [Module 04: Verification Portal](Module-04-Verification-Portal) |

For a single worked example tracing one input all the way from a BPMN diagram through to a pass/fail verdict, see **[Architecture and E2E Pipeline](Architecture-and-E2E-Pipeline)**.

## Running it

The whole system is a Docker Compose stack of four services (`spec-engine`, `extract-engine`, `equiv-engine`, `ui-engine`) that talk to each other over an internal Docker network — see the repository [README](https://github.com/FYP-Epsilon/Vibe-Check#readme) for setup instructions. `ui-engine` (Module 04) is the only one exposed on a host port (`8501`) — it's the entry point a person actually interacts with; the other three are internal services it and each other call over HTTP.

## Project status

This is an active final-year-project (FYP) research codebase. Module 02 is the most mature and heavily tested/measured module (see its page for concrete detection-rate numbers). Module 01's implementation (semantic extractor, LTLf synthesizer, mutation refiner — Phases 1–3, with Phase 4/SPOT integration still in progress) merged to `develop`/`main` in July 2026 via PR #37. Module 03 is further along: its Python pipeline (~1,900 lines — lifter, stuttering-bisimulation engine, clustering, model checker) is merged on `main`/`develop`; only its C++/SPOT production path (`lifter.cpp`/`lifter.hpp`) is still in development. Both modules' wiki pages are marked pending owner review and describe the documented design intent, which should be checked against the current state of their respective source before being treated as fully authoritative.

---

*Have a question this wiki doesn't answer, or spot something stale? Check the module's own `docs/` folder in the repository first (each module page links back to its source docs), then open an issue.*
