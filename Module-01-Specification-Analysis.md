# Module 01: Specification Analysis & Formal Extraction

> ⚠️ **Pending module-owner review.** This page was drafted from existing repository documentation (not first-hand implementation knowledge) and should be checked for accuracy by the module's owner before being treated as authoritative.

## Overview

Module 01 is the **specification track** of VibeCheck's dual-track verification architecture. It takes a BPMN 2.0 XML business-process diagram — the kind exported from tools like Camunda, Bizagi, or Signavio — and turns it into a mathematically precise, machine-checkable statement of what that process is *supposed* to do. That statement becomes the trusted "ground truth" that the rest of the pipeline audits LLM-generated Python code against.

Concretely, Module 01 takes a BPMN XML file (plus, optionally, a plain-language description of the process) and produces three things: a cleaned-up graph of the process's states and transitions, a suite of formal logic properties describing the rules that graph must obey, and a compact automaton (a finite-state machine) representing all of that mathematically. This automaton is later compared, in Module 03, against an automaton derived from the actual generated code — that comparison is how VibeCheck decides whether the code is faithful to the diagram.

The module runs entirely independently of the code side of the pipeline (Modules 02–03) until the very end, by design: if the specification were built with any knowledge of the code being checked, the whole verification would be circular — the spec could quietly bend to match whatever the code happens to do.

## How it works

Module 01's documentation describes a four-phase pipeline, organized (like Module 02) into its own three-layer V3→V2→V1 validation structure:

1. **Phase 1 — Semantic Extraction.** The raw BPMN XML is parsed, and purely visual/rendering elements (diagram coordinates, shape metadata) are stripped out, leaving only the process logic. Every task in the diagram becomes two logical facts — "this task started" and "this task finished" — and every arrow between elements becomes a directed edge with strict ordering. A quality gate requires at least 95% of the diagram's elements to be successfully captured before continuing.

2. **Phase 2 — LTLf Synthesis.** The cleaned graph is translated into formal temporal-logic statements, using **LTLf** (Linear Temporal Logic on finite traces — a variant of the temporal logic used in hardware/software verification, adapted for processes that eventually end, unlike the infinite-trace logic it's based on). A notable piece of this phase is the **Implicit Else Inference Engine**: BPMN diagrams often only draw the "yes" branch of a decision explicitly and leave the "no" branch implicit; this engine automatically works out and writes down the logical negation for that missing branch, so there's no unlabeled gap in the logic. Properties are then sorted into three priority tiers — P0 (critical/safety), P1 (structural/ordering), and P2 (quality/best-practice) — and a template table maps common BPMN shapes to their LTLf form, e.g. a simple sequence A→B becomes `G(start(B) -> F(done(A)))` ("whenever B starts, A must eventually have finished").

3. **Phase 3 — Mutation-Based Validation.** This is the module's self-check. It generates 20 deliberately broken variants ("mutants") of the same diagram — swapping a gateway type, deleting a flow, flipping a condition, etc. — and checks whether the property suite from Phase 2 actually notices each broken variant ("kills" it). If some mutants survive undetected, the module automatically writes additional properties to catch them and re-checks, looping until every mutant is caught. The intent is to make sure the extracted rules are actually *sensitive* to the kinds of errors an LLM might introduce, not just present on paper.

4. **Phase 4 — Automata Lifting.** The validated property suite is compiled into a finite-state automaton using the **SPOT** library (a widely-used C++ model-checking toolkit), with BDD (Binary Decision Diagram) compression to keep the automaton's size manageable even for processes with many parallel branches. The result is exported for Module 03 to compare against the code-derived automaton.

**Example** (from the module's own documentation): given a sequence flow A→B, the synthesized property is `G(start(B) -> F(done(A)))`. For a diverging (XOR) decision with a stated condition `balance > 100` and no explicit "else" branch drawn, the Implicit Else engine infers the missing branch's guard as `NOT(balance > 100)` automatically.

### A note on implementation status

The source docs describe `semantic_extractor.py`, `ltlf_synthesizer.py`, and `mutation_refiner.py` as complete (Phases 1–3), with Phase 4 (SPOT integration) in progress. `module_01_spec/src/` on `develop`/`main` currently contains only `__init__.py` and a placeholder `main.py` — but those files do exist and are actively being worked on the unmerged branch `feat/mod1/xml-semantic-graph` (most recently updated 2026-07-08, alongside `api.py` and a Phase-4-in-progress `ltlf_synthesizer.py`). In other words, the implementation described below is real and in progress, just not yet merged into `develop`/`main` — check that branch, not `develop`, for the current state of this module's code.

## Novelties / research contributions

The module's own documentation claims five specific contributions:

1. **Self-Strengthening Formalization Framework** — using mutation testing (normally a code-testing technique) to validate the *specification itself*, not the code. The docs describe this as the first application of mutation-based sensitivity validation to BPMN property extraction for LLM code verification.
2. **Zero Dead-Zone Protocol** — the Implicit Else Inference Engine, which mathematically guarantees every decision branch (including unlabeled "else" branches) has an explicit, mutually-exclusive, exhaustive logical guard, closing gaps an LLM could otherwise exploit.
3. **Coverage-Quantified Property Extraction** — every property suite ships with an explicit certificate (structural coverage coefficient, guard resolution coverage, mutant kill ratio, per-tier property counts) so downstream modules can make trust decisions based on measured coverage rather than assumed completeness.
4. **Sentinel Property Synthesis** — beyond encoding what *should* happen, the module also synthesizes properties describing states that must *never* happen, creating an explicit "forbidden zone" against LLM shortcuts (e.g., approving a loan without a credit check). Described as the first systematic integration of negative-invariant synthesis into BPMN property extraction for generative code auditing.
5. **Hierarchical Property Classification (P0/P1/P2)** — separating safety-critical properties from structural and quality ones, so a violation can be reported as "catastrophic" vs. "stylistic" rather than a flat pass/fail.

These are the source docs' own framing of their novelty, not an independent assessment — worth treating as claims to verify (particularly against whatever `spot_compiler.py`/Phase 4 work has actually landed) rather than settled fact.
