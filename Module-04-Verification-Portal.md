# Module 04: Verification Portal

> ⚠️ **Pending module-owner review.** This page was drafted from existing repository documentation (not first-hand implementation knowledge) and should be checked for accuracy by the module's owner before being treated as authoritative.

## Overview

Module 04 is the human-facing front end of VibeCheck: a multi-page **Streamlit** web application that lets a user drive each of the other three engines — Spec (Module 01), Extract (Module 02), Equiv (Module 03) — from a browser, paste in input (BPMN XML, Python workflow code, or a WIR-style JSON payload), and see the results rendered directly. It doesn't perform any verification itself — it's a client that calls the other modules' APIs (or, for Module 03, calls into a compiled C++ module directly) and renders whatever comes back. There is no separate prose design document for this module in the repository (unlike Modules 01–03); this page is written directly from its current source code, `module_04_ui/src/app.py` (565 lines), plus its `Dockerfile`/`requirements.txt`.

Its role in the pipeline is purely presentational: it's the "portal" a person would actually sit in front of to try VibeCheck out, as opposed to the other three modules, which are backend services that talk to each other (and, per the repo's `docker-compose.yml`, to the UI) over HTTP inside a Docker network.

## How it works

The app is a single Python file built with Streamlit (a framework for turning a plain Python script into an interactive web page, with no separate frontend code required), structured as four pages navigated via a sidebar and Streamlit's session state (`st.session_state.active_page`, flipped by a `navigate()` helper):

### Sidebar — live engine status, not a static label

Each of the three backend engines gets its own sidebar button (labelled by name and module number, e.g. "⚙️ Extract Engine · Module 02", not by the V1/V2/V3 verification-layer naming Module 02 uses internally — that naming only appears once you're actually on the Extract Engine page, describing Module 02's own three layers, so it no longer overlaps confusingly with the module-numbering scheme the way an earlier version of this UI did). Each button's online/idle status dot is a **live check**, not a static display, but the three engines are checked in two different ways:

- **Spec Engine and Extract Engine** (`_check_spec_engine`, `_check_extract_engine`): an HTTP `GET` to the service's own `/docs` endpoint (`http://spec-engine:8000/docs`, `http://extract-engine:8000/docs`) with a 2-second timeout — a real network health check against the running FastAPI containers.
- **Equiv Engine** (`_check_equiv_engine`): not a network call at all — it tries to `import vibecheck_lifter` (the compiled C++/Pybind11 module) directly inside the Streamlit process itself, and reports "online" only if that import succeeds. This means the check reflects whether the compiled module is available *to the UI container's own Python environment*, not whether `equiv-engine` (a separate container) is reachable — worth knowing if this status dot doesn't match what you'd expect from `equiv-engine`'s own container state.

### Dashboard (the landing page)

Three columns, one per engine, each with a short architecture blurb and its key class names (e.g. `CFGExtractor`, `BoundedConcolicEngine`, `MultiModalCertificateComposer` for Extract Engine), plus a button to jump straight to that engine's page. A "Quick Launch" radio also jumps to the Spec or Extract Engine page directly.

### Spec Engine page (Module 01)

- **Module Info tab**: an architecture summary (BPMN XML → semantic graph → LTLf property synthesis → mutation-based refinement), the three phases as metric tiles, a **Source Components** list of file names (`semantic_extractor.py`, `ltlf_synthesizer.py`, `mutation_refiner.py`, `api.py`, `main.py`) and key classes (`SemanticExtractionEngine`, `FLTLSynthesizer`, `MutationValidator`, `BPMNMutationEngine`) — these names describe what Module 01's own docs/source define; see [Module 01's page](Module-01-Specification-Analysis) for that module's own merge status, since this UI page's file list doesn't itself indicate whether those files are on `main`/`develop` versus an unmerged branch.
- **Run Verification tab**: a text area for pasting BPMN 2.0 XML, `POST`ed to `http://spec-engine:8000/verify` as `{"bpmn_xml": ...}` (120s timeout). On success it expects a response shaped as `phase_1`/`phase_2`/`phase_3` result objects and renders three metrics (node coverage, guard-resolution coverage, structural coefficient), a PASS/FAIL banner keyed off `phase_3_certificate.status`, three raw-JSON tabs (semantic graph, LTLf property suite, status), and a download button for the refined property suite.

### Extract Engine page (Module 02)

- **Module Info tab**: the V3 (AST/CFG) → V2 (Z3 symbolic) → V1 (dynamic tracer) architecture, source components (`ast_extractor.py`, `z3_sym_engine.py`, `dynamic_tracer.py`, `main.py` — matching the top-level module names; the actual current source is split into packages under each), key classes (`CFGExtractor`, `BoundedConcolicEngine`, `MultiModalCertificateComposer`), the `POST /verify` endpoint, and the Docker service line.
- **Run Verification tab**: a text area for pasting Python workflow source, `POST`ed to `http://extract-engine:8000/verify` as `{"source_code": ...}` (120s timeout; a failed request shows an error with a hint to check the backend rather than crashing). On success, four metric tiles (V3 coverage, V2 confidence, V1 confidence, combined confidence) and a PASSED/FAILED banner with the certificate's own message. Below that, three telemetry tabs (V3/V2/V1) each show a few headline sub-metrics (e.g. V1's matching traces / total runs / input coverage) plus the full raw JSON for that layer via `st.json`, so nothing in the certificate is hidden even if it isn't surfaced as a tile. Finally, the compiled WIR is shown in a collapsible raw-JSON viewer with a download button.

### Equiv Engine page (Module 03)

- **Module Info tab**: describes the C++/Pybind11 core (`vibecheck_lifter`) built on the SPOT library, WIR type-map lifting into a BDD variable registry, and tiered semantic action matching (lexical → Levenshtein edit-distance → NLP/Sentence-BERT) — consistent with what [Module 03's own page](Module-03-Equivalence-Engine) describes as the lifter's matching strategy. Source components listed: `lifter.cpp`, `lifter.hpp`, `main.py`, `nlp_utils.py`, `CMakeLists.txt`.
- **Run Demo tab**: this is the one page that talks to Module 03 *directly in-process* rather than over HTTP — it tries `import vibecheck_lifter` and, if that succeeds, lets you paste a small WIR-style JSON payload (control/data variables and their types) plus a comma-separated list of BPMN task names and a single action name to match. Clicking "Run Equiv Engine" calls `AdvancedLifter().parse_wir_types(...)` and `.get_variable_map()` to show the resulting BDD variable registry, then `.semantic_match(...)` to show whether the given action matched one of the given task names. If the module can't be imported, it shows a clear error explaining that the C++ module must be compiled inside the `equiv-engine` container first, rather than failing silently.

### Containerization

`python:3.11-slim` base image; `requirements.txt` currently lists three dependencies — `streamlit`, `requests`, and `networkx` (the last of these isn't actually imported anywhere in `app.py` as of this writing, so its presence is unexplained by the current source — noted rather than silently assumed to be dead weight or omitted). Exposed on port 8501; `docker-compose.yml` wires it up as the `ui-engine` service alongside `spec-engine` (Module 01), `extract-engine` (Module 02), and `equiv-engine` (Module 03).

**Example**: pasting a Python function like the sample `loan_approval.py` workflow (see the [Architecture and E2E Pipeline](Architecture-and-E2E-Pipeline) page) into the Extract Engine page's verify tab and clicking "Run Verification Pipeline" would show four percentage tiles and a PASSED/FAILED banner. Illustrative figures, computed from the *current* certificate formula (`combined = 1 - (1 - v1)(1 - v2)`, not the older three-term version some other docs still show): V3 Coverage 98.0%, V2 Confidence 85.0%, V1 Confidence 92.0% → Combined Confidence **98.8%** (`1 - (1 - 0.85)(1 - 0.92) = 0.988`) — these are illustrative inputs, not a live run.

## Novelties / research contributions

Module 04 is a UI/integration layer, not a research contribution in itself, and the source code doesn't claim any — there's no accompanying `docs/module_summery/` write-up for it the way there is for Modules 01–03, and nothing in `app.py` frames any part of it as novel. Its value in the project is enabling the other three modules' actual novelties (the LTLf/mutation validation approach, the three-layer WIR certificate, the divergence-sensitive equivalence engine) to be demonstrated interactively rather than only through scripts and test suites — but the novelty claims themselves belong to those other modules' pages, not this one.
