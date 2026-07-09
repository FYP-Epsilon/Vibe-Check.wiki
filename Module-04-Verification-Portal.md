# Module 04: Verification Portal

> ⚠️ **Pending module-owner review.** This page was drafted from existing repository documentation (not first-hand implementation knowledge) and should be checked for accuracy by the module's owner before being treated as authoritative.

## Overview

Module 04 is the human-facing front end of VibeCheck: a small **Streamlit** web application that lets a user paste in a piece of LLM-generated Python workflow code and immediately see whether it passes verification, and why. It doesn't do any verification itself — it's a thin client that sends the pasted code to Module 02's `/verify` HTTP endpoint and renders whatever certificate comes back. There is no separate prose design document for this module in the repository (unlike Modules 01–03); this page is written directly from its source code, `module_04_ui/src/app.py` (108 lines), plus its `Dockerfile`/`requirements.txt`.

Its role in the pipeline is purely presentational: it's the "portal" a person would actually sit in front of to try VibeCheck out, as opposed to the other three modules, which are backend services that talk to each other (and, per the repo's `docker-compose.yml`, to the UI) over HTTP inside a Docker network.

## How it works

The app is a single Python file built with Streamlit (a framework for turning a plain Python script into an interactive web page, with no separate frontend code required):

1. **Input.** A text area lets the user paste raw Python source for an LLM-generated workflow function.
2. **Submit.** Clicking "Run Verification Pipeline" sends the pasted code as JSON (`{"source_code": ...}`) via an HTTP POST to `http://extract-engine:8000/verify` — `extract-engine` being Module 02's service name inside the Docker Compose network defined in the repo's `docker-compose.yml`. The request has a 120-second timeout; a failed request (backend down, timeout, bad response) is caught and shown as an error rather than crashing the page.
3. **Headline results.** The four top-line numbers from Module 02's certificate are shown as metric tiles: V3 (structural) coverage, V2 (symbolic) confidence, V1 (dynamic) confidence, and the combined confidence — each as a percentage — followed by a clear PASSED/FAILED banner with the certificate's own message text.
4. **Telemetry deep-dive.** Below the headline, three tabs break down each verification layer's own detail object (`v3_details`, `v2_details`, `v1_details`) — e.g. the V3 tab shows node/edge counts and node coverage; V2 shows solver iterations, feasible paths, and solver success rate; V1 shows matching traces, total runs, and input coverage. Each tab also dumps the full raw JSON for that layer via Streamlit's `st.json`, so nothing in the certificate is hidden even if it isn't surfaced as a metric tile.
5. **WIR output.** The compiled Workflow Intermediate Representation (the JSON control-flow graph Module 02 produced from the pasted code) is shown in a collapsible raw-JSON viewer, with a download button to save it to a file.
6. **Sidebar status.** A static sidebar currently shows all three backend engines (V1 spec, V2 extract, V3 equiv — note the labeling here mixes the module numbering with the V1/V2/V3 *verification-layer* naming used inside Module 02; these are two different numbering schemes that happen to overlap) marked with a checkmark, i.e. this is a status label, not a live health check against the actual services.

The app is containerized (`python:3.11-slim` base image, `streamlit` + `requests` as its only two dependencies) and exposed on port 8501; `docker-compose.yml` wires it up as the `ui-engine` service alongside `spec-engine` (Module 01), `extract-engine` (Module 02), and `equiv-engine` (Module 03).

**Example**: pasting a Python function like the sample `loan_approval.py` workflow referenced elsewhere in this repo and clicking "Run Verification Pipeline" would show, on success, four percentage tiles (e.g. V3 Coverage 98.0%, V2 Confidence 85.0%, V1 Confidence 92.0%, Combined Confidence 99.97%) followed by a green "PASSED" banner — these exact figures are illustrative, taken from an example response documented in `docs/module02/00_overview.md`, not a live run.

## Novelties / research contributions

Module 04 is a UI/integration layer, not a research contribution in itself, and the source code doesn't claim any — there's no accompanying `docs/module_summery/` write-up for it the way there is for Modules 01–03, and nothing in `app.py` frames any part of it as novel. Its value in the project is enabling the other three modules' actual novelties (the LTLf/mutation validation approach, the three-layer WIR certificate, the divergence-sensitive equivalence engine) to be demonstrated interactively rather than only through scripts and test suites — but the novelty claims themselves belong to those other modules' pages, not this one.
