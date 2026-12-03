# Protocol-v5 Evaluation Results and Artifacts

This directory contains the experimental evidence, raw execution traces, derived metrics, and synthesis reports for the **Protocol-v5** evaluation of the Intent-Spawner framework.

## Structure

```text
results_v5/
└── protocol-v5.0.0/
    ├── E1/                 # Recommendation Quality (P1 vs P2)
    │   ├── run-e1-local/   # Deterministic Regex / Local Extractor
    │   └── run-e1-llm-*/   # LLM Extractor (e.g., gemini-3.5-flash-lite)
    ├── E2/                 # Natural Language Robustness
    │   ├── run-e2-local/   # Robustness report across linguistic variants
    │   └── run-e2-llm-*/   # LLM Robustness evaluation
    ├── E3/                 # Human Usability Study (B0 vs P2)
    │   ├── staging/        # Intermediate study event streams and sessions
    │   ├── run-e3-smoke/   # Synthetic harness validation & smoke checks
    │   ├── run-e3-pilot/   # Incomplete development pilot with one participant
    │   └── run-e3-observed/# Archived copy of the incomplete pilot
    ├── E4/                 # Kubernetes Resource Sizing & Pod Outcomes
    │   ├── run-e4-observed-local/      # Pod trials with local recommendations
    │   ├── run-e4-observed-llm-*/      # Pod trials with LLM recommendations
    │   └── *-analysis/                 # Derived resource efficiency packages
    ├── E5/                 # Container Image Storage & Functionality
    │   ├── run-e5-storage-orbstack/    # Image layer sharing & deduplication
    │   └── run-e5-functional-orbstack/ # Library probe validation in containers
    └── research-analysis/  # Cross-Experiment Thesis Claims & Adjudication
        ├── research-analysis-local-*/  # Local extractor thesis claim matrix
        └── research-analysis-llm-*/    # LLM extractor thesis claim matrix
```

## Internship Evidence

| Stream | Evidence scope | Artifacts |
| --- | --- | --- |
| E1 | Development benchmark with 18 workload families and 83 prompt variants. Paired estimates use 11 families with effective outcomes. | [Local results](protocol-v5.0.0/E1/run-e1-local/SUMMARY.md) |
| E2 | Wording robustness on the 18 development families. | [Robustness reports](protocol-v5.0.0/E2/) |
| E4 | 800 local Pod trials on one OrbStack node across 20 families and four policies. | [Local analysis](protocol-v5.0.0/E4/run-e4-observed-local-analysis/) |
| E5 | Functional checks on 166 recommendations and compressed OCI layer accounting for four images. | [Functional probes](protocol-v5.0.0/E5/run-e5-functional-orbstack/), [storage results](protocol-v5.0.0/E5/run-e5-storage-orbstack/) |

The confirmatory E3 study has status `NOT_EXECUTED` in the [internship report’s
evidence table](../docs/latex/tables/evidence_status.csv). The archive includes
a [synthetic smoke test](protocol-v5.0.0/E3/run-e3-smoke/report/USER_STUDY_REPORT.md)
and an [incomplete development pilot with one participant](protocol-v5.0.0/E3/run-e3-pilot/report/USER_STUDY_REPORT.md).

## Execution & Reproduction

To reproduce or inspect these experiments, use the unified runner:

```bash
# Interactive menu:
make experiments
# or: python scripts/run_experiments.py

# Offline evaluation:
make eval-offline-local
make eval-offline-llm

# Synthesis & Research Analysis:
make research-analysis
```

See [`docs/PROTOCOL_V5_EXPERIMENT_GUIDE.md`](../docs/PROTOCOL_V5_EXPERIMENT_GUIDE.md) for full execution instructions.
