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

4. **Phase 4 — Automata Lifting.** The validated property suite is compiled into a finite-state automaton using the **SPOT** library (a widely-used C++ model-checking toolkit), with BDD (Binary Decision Diagram) compression to keep the automaton's size manageable even for processes with many parallel branches. The result is exported for Module 03 to compare against the code-derived automaton. Phase 4 orchestrates an ironclad round-trip isomorphism proof, and it translates the SPOT monitor automaton into a NetworkX directed graph and executes a dual validation engine:
* Trace Language Inclusion (Mathematical Proof): It exhaustively proves that the language of the source graph exactly matches the language of the automaton ($L(G_{BPMN}) = L(A_{SPOT})$), validating both Soundness (no valid path is rejected) and Completeness (no invalid path is invented).  
* Structural Similarity Assessment (Diagnostics): It maps structural alignment via Graph Edit Distance (GED) and Subgraph Homomorphism to generate highly detailed, human-readable error tracking reports if a specification leak occurs.

The Core Research Narrative"
These four contributions connect directly to tell a cohesive, self-contained research story:
NC-4 (ΔH)isolates exactly WHERE information is leaking or inflating[cite:4]
NC-1 (SFI) calculates exactly HOW MUCH total fidelity has been compromised[cite:4]
NC-3 (PWBE) determines HOW CRITICAL that compromise is to system safety [cite:4]
NC-2 (CGSR) fires automated repair operations to stabilize the rule suite [cite: 4]

Validation of the Validation Infrastructure (TCB Analysis): The execution framework divides the environment into trusted pillars and untrusted code modules that must be independently verified:  
* The Trusted Computing Base: The core LTL-to-automaton engine (the C++ SPOT library) and the graph manipulation utility (NetworkX) are trusted by authority as peer-reviewed, battle-tested components.
* The Untrusted Code Base: The custom syntax-mapping logic (Formula Normalizer) and the object parsing layer (Automaton-to-NetworkX Converter) are treated as untrusted and audited via three defensive strategies:
1. Formula Normalization Invertibility Proof (Strategy 1): The normalizer transforms Module 01 FLTL syntax into SPOT-compatible strings (e.g., converting parentheses and underscores). The engine enforces a strict mathematical bijection, running an assertion test across the entire property suite to confirm that denormalize(normalize(φ)) == φ. 
2. N-Version Cross-Validation (Strategy 2): For every normalized formula, the engine generates an alternative automaton using ltlf2dfa (an independent Python compiler developed by Sapienza University). It then uses an on-the-fly spot equivalence check (spot.are_equivalent) to assert language identity between the two distinct compiler outputs, driving the probability of shared compilation errors to zero.
3. Canonical Test Vectors (Strategy 3): The test suite maintains a library of 10+ rigid baseline process maps sourced directly from prominent verification literature (such as the bpmn2constraints papers). The validation script must compile these canonical examples into perfectly isomorphic structural topologies before it is certified for active production deployment.

### A note on implementation status

The source docs describe `semantic_extractor.py`, `ltlf_synthesizer.py`, and `mutation_refiner.py` as complete (Phases 1–3), with Phase 4 (SPOT integration) in progress. As of July 2026 this code is merged: `module_01_spec/src/` on `develop`/`main` now contains `api.py`, `ltlf_synthesizer.py`, `mutation_refiner.py`, and `semantic_extractor.py` (landed via PR #37, "XML semantic graph"). Phase 4 — the SPOT compilation of the validated property suite into the M_spec automaton — remains in progress; the module's described Phases 1–3 should now be checked against `develop` itself.

## Novelties / research contributions

The module's own documentation claims five specific contributions:

I. Core Extraction Pipeline Novelties: These are the foundational innovations in how Module 01 translates visual BPMN diagrams into logical rules, actively preventing LLM loopholes.

1. **Self-Strengthening Formalization Framework** — using mutation testing (normally a code-testing technique) to validate the *specification itself*, not the code. The docs describe this as the first application of mutation-based sensitivity validation to BPMN property extraction for LLM code verification.
2. **Zero Dead-Zone Protocol** — the Implicit Else Inference Engine, which mathematically guarantees every decision branch (including unlabeled "else" branches) has an explicit, mutually-exclusive, exhaustive logical guard, closing gaps an LLM could otherwise exploit.
3. **Coverage-Quantified Property Extraction** — every property suite ships with an explicit certificate (structural coverage coefficient, guard resolution coverage, mutant kill ratio, per-tier property counts) so downstream modules can make trust decisions based on measured coverage rather than assumed completeness.
4. **Sentinel Property Synthesis** — beyond encoding what *should* happen, the module also synthesizes properties describing states that must *never* happen, creating an explicit "forbidden zone" against LLM shortcuts (e.g., approving a loan without a credit check). Described as the first systematic integration of negative-invariant synthesis into BPMN property extraction for generative code auditing.
5. **Hierarchical Property Classification (P0/P1/P2)** — separating safety-critical properties from structural and quality ones, so a violation can be reported as "catastrophic" vs. "stylistic" rather than a flat pass/fail.

II. Extended Validation Layer Novelties (The "NC" Series): These are the heavy-hitting formal methods contributions from your Round-Trip Isomorphism Proof that elevate the module into defensible research.

1. NC-1: Specification Fidelity Index (SFI): A novel composite metric, $\mathcal{F} \in [0, 1]$, that replaces binary pass/fail checks. It unifies trace-level Jaccard indexing, normalized Graph Edit Distance (GED), and propositional coverage into a single score with a formally proven monotonicity theorem.
2. NC-2: Counterexample-Guided Specification Refinement (CGSR): A self-healing loop inspired by CEGAR. Instead of just failing when a trace mismatches, the system uses the failed trace as a diagnostic tool to automatically trigger three operators (ISOLATE, WEAKEN, SYNTHESIZE) to repair the LTLf rules on the fly.
3. NC-3: Priority-Weighted Behavioral Equivalence (PWBE): The first equivalence relation to output a vector verdict, $\langle \mathcal{E}_{P0}, \mathcal{E}_{P1}, \mathcal{E}_{P2} \rangle$, rather than a simple boolean. It evaluates execution traces against per-tier automata and includes a hard P0 safety veto, enabling risk-aware auditing.
4. NC-4: Specification Entropy Delta ($\Delta H$): The first application of Shannon entropy ($H = \log_2 \vert{}L\vert{}$) to measure information preservation across a formal specification transformation. Using conditional entropy, it pinpoints exactly which BPMN elements suffered information loss or inflation during the translation to LTLf.

III. Algorithmic Novelty: 
Parallel Gateway Super-Node Abstraction: A direct solution to the "state explosion problem" in model checking. This algorithmic abstraction programmatically collapses concurrent execution branches (AND-splits and AND-joins) into a single super-node containing the union of all internal propositions, keeping the mathematical comparison highly tractable.

These are the source docs' own framing of their novelty, not an independent assessment — worth treating as claims to verify (particularly against whatever `spot_compiler.py`/Phase 4 work has actually landed) rather than settled fact.
