# DIC4 LabSteward Design — 中興大學 張皓崴

## Context
DIC3 source is the LabSteward IoT proposal (https://github.com/hiskdk/AIOT-Final.git). Author is Hao-Wei Chang (National Chung Hsing University). LabSteward addresses university laboratory asset management and procurement compliance via an AI Agent architecture integrating LLM reasoning, RAG, deterministic rule engines, and dual-track residual value estimation. This change produces the academic paper deliverables and OpenSpec tracking for DIC4.

## Goals and Non-Goals
### Goals
1. Produce an initial English baseline draft (paper/before/main.tex, v0) and a comprehensive IEEE conference revised manuscript (paper/after/main.tex, v1).
2. Explicitly formalize Abstract (A-F), Introduction (P1-P4, RQ1-RQ3), Related Work (summary table + gap), Proposed Scheme (architecture, dual-track valuation, Algorithms 1 & 2), and Evaluation Protocol.
3. Manage the revision requirements and acceptance criteria using OpenSpec.
4. Package standalone Overleaf ZIP archives for before and after versions.
5. Provide traceable evidence for OpenSpec validation, LaTeX compilation, and Overleaf MCP registration.

### Non-Goals
1. Fabricating experimental data or claiming that prospective evaluation metrics (e.g., 50 scenario tests, pass^4) are already achieved.
2. Replacing official university asset management systems or providing legal opinions.
3. Claiming unverified third-party authentication credentials.

## Decisions
1. **IEEE Conference Format:** Use standard `\documentclass[conference]{IEEEtran}` with two-column layout, formal tables, and IEEEtran bibliography style.
2. **Explicit Baseline Provenance:** The `before` version represents the raw translated baseline draft (v0) derived from DIC3, clearly labeled as a newly created baseline rather than historical Overleaf version.
3. **Research Questions (RQ1-RQ3):** Frame the study around:
   - RQ1: Separating LLM semantic parsing from deterministic rule checking vs. hallucination.
   - RQ2: Dual-track residual value estimation accuracy and confidence intervals under sparse data.
   - RQ3: Efficacy of the mandatory inventory-first verification gate.
4. **Dual-Track Formulation:** Rigorously define statutory linear depreciation $V_{\text{book}}(t)$ alongside economic market depreciation $V_{\text{mkt}}(t)$ with bootstrap 80% confidence intervals.
5. **Human-in-the-Loop Guardrail:** Encode statutory thresholds in `rules.yaml` with mandatory human sign-off for ledger state mutations.
6. **Delivery Artifacts:** Store core deliverables in root (`README.md`, `goal.md`, `design.md`, `task.md`, `OVERLEAF_GUIDE.md`, `revision-notes.md`, `AGENT_WORKFLOW.md`), LaTeX sources in `paper/`, zips in `overleaf/`, and CLI logs in `validation/`.
