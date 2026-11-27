## ADDED Requirements

### Requirement: Research status integrity
The manuscript SHALL explicitly distinguish proposed system design, planned evaluation protocols, and observed empirical results.

#### Scenario: No experimental data exist yet
- **WHEN** performance metrics or evaluation targets from DIC3 are discussed
- **THEN** they are identified as prospective objectives and not reported as completed experimental results

### Requirement: Core academic sections in IEEE format
The revised manuscript SHALL include an Abstract (A-F structure), an Introduction with explicit research questions (RQ1-RQ3), and a Related Work section featuring an Article Summary Table and verified citations.

#### Scenario: Closely related agent systems exist
- **WHEN** tool-use agents or procurement literature overlap with LabSteward
- **THEN** the manuscript cites those studies and scopes its contribution to university asset regulations, dual-track valuation, and inventory-first gating

### Requirement: Before and after provenance
The delivery SHALL preserve an initial baseline (v0) and a revised IEEE conference manuscript (v1) with truthful provenance and unified diff.

#### Scenario: Baseline is newly adapted
- **WHEN** a baseline draft is derived from the DIC3 proposal
- **THEN** it is labeled as newly adapted and not misrepresented as a historical Overleaf revision

### Requirement: Reproducible evaluation protocol
The manuscript SHALL define data sources, baseline systems, evaluation metrics, and ablation rules prior to experimental execution.

#### Scenario: System encounters ambiguous query
- **WHEN** the agent handles missing or uncertain parameters
- **THEN** bounded clarification and human review are triggered without silent hallucination

### Requirement: OpenSpec and professor deliverables
The repository SHALL include goal.md, design.md, task.md, OVERLEAF_GUIDE.md, revision-notes.md, AGENT_WORKFLOW.md, LaTeX sources, Overleaf zip packages, and OpenSpec change records for Hao-Wei Chang (NCHU).

#### Scenario: Reviewer inspects DIC4 repository
- **WHEN** the reviewer accesses the GitHub repository
- **THEN** all named artifacts exist, OpenSpec validation passes, and zip packages can be imported cleanly into Overleaf
