# Protocol-v5 Evaluation Results and Artifacts

This directory contains the experimental evidence, raw execution traces, derived metrics, confusion matrices, and synthesis reports for the **Protocol-v5** evaluation of the Intent-Spawner framework.

## Directory Structure

```text
results_v5/
├── baseline_benchmark_v1/             # E1 Benchmark v1 Evaluation Results (Prompt 3.2)
│   ├── SUMMARY.md                     # Markdown summary table with stratified breakdown
│   ├── metrics.json                   # Comprehensive metrics (Acc@1, Acc@3, Acceptability, Under/Over)
│   ├── predictions.jsonl              # Per-test-case predictions for P1 and P2
│   ├── confusion_p1.png               # Confusion matrix plot for P1 (Rule-Based)
│   └── confusion_p2.png               # Confusion matrix plot for P2 (Intent-Spawner)
├── cluster_simulation_summary.csv     # E4 Large-scale cluster simulation aggregate metrics
├── cluster_simulation_results.json    # E4 Detailed multi-seed cluster simulation telemetry
└── protocol-v5.0.0/
    ├── E1/                            # Recommendation Quality (P1 vs P2)
    │   ├── run-e1-local/              # Deterministic Local NLP Extractor (confusion, metrics, predictions)
    │   └── run-e1-llm-*/              # LLM Extractor partitions (e.g. gemini-3.5-flash-lite)
    ├── E2/                            # Natural Language Robustness
    │   ├── run-e2-local/              # Held-out Benchmark v1 robustness report
    │   └── run-e2-llm-*/              # LLM Robustness evaluation
    ├── E3/                            # Human Usability Study (B0 vs P2)
    │   ├── staging/                   # Intermediate study event streams and sessions
    │   ├── run-e3-smoke/              # Synthetic harness validation & smoke checks
    │   ├── run-e3-pilot/              # Incomplete development pilot with one participant
    │   └── run-e3-observed/           # Archived copy of the incomplete pilot
    ├── E4/                            # Kubernetes Resource Sizing & Pod Outcomes
    │   ├── run-e4-observed-local/     # Physical pod trials with local recommendations
    │   ├── run-e4-observed-llm-*/     # Physical pod trials with LLM recommendations
    │   └── *-analysis/                # Derived resource efficiency packages
    ├── E5/                            # Container Image Storage & Functionality
    │   ├── run-e5-storage-orbstack/   # Four-image layer accounting
    │   ├── run-e5-storage-orbstack-scale16/ # Layer accounting at 4, 8, and 16 images
    │   ├── run-e5-functional/         # Archived functional run used in the thesis
    │   └── run-e5-functional-orbstack/# Library probe validation in containers
    └── research-analysis/             # Cross-Experiment Thesis Claims & Adjudication
        ├── research-analysis-local-*/ # Local extractor thesis claim matrix & LaTeX tables
        └── research-analysis-llm-*/   # LLM extractor thesis claim matrix & LaTeX tables
```

## Thesis Evidence

| Stream | Evidence scope | Artifacts |
| --- | --- | --- |
| E1 | Recommendation quality on 471 held-out requests from 157 Benchmark v1 families. | [Local results](protocol-v5.0.0/E1/run-e1-local/SUMMARY.md), [LLM results](protocol-v5.0.0/E1/run-e1-llm-gemini-3.5-flash-lite/SUMMARY.md) |
| E2 | Canonical English, noisy English, and Vietnamese variants of the same held-out families. | [Local robustness report](protocol-v5.0.0/E2/run-e2-local/ROBUSTNESS_REPORT.md) |
| E4 | 800 Pod trials on one OrbStack node across four allocation policies. | [Resource efficiency analysis](protocol-v5.0.0/E4/run-e4-observed-local-analysis/) |
| E5 | Functional probes on 166 recommendations across 83 development cases. OCI layer accounting for catalogs of 4, 8, and 16 images. | [Functional run](protocol-v5.0.0/E5/run-e5-functional/), [storage report](protocol-v5.0.0/E5/run-e5-storage-orbstack-scale16/report/E5_IMAGE_STORAGE_REPORT.md) |
| Cluster simulation | 50 modeled nodes and 23,732 synthetic sessions over 30 seeds. | [Per-seed results](cluster_simulation_results.json), [simulation methodology](../docs/reports/large_cluster_simulation_methodology.md) |

The E3 archive contains a [synthetic smoke test](protocol-v5.0.0/E3/run-e3-smoke/report/USER_STUDY_REPORT.md)
and an [incomplete development pilot with one participant](protocol-v5.0.0/E3/run-e3-pilot/report/USER_STUDY_REPORT.md).
The controlled usability study remains future work in the [thesis](../docs/latex/main.pdf).

## Execution & Reproduction

```bash
# Interactive menu:
make experiments
# or: python scripts/run_experiments.py

# Offline Benchmark v1 evaluation:
make eval-offline-local
make eval-offline-llm

# Large-scale cluster simulation:
make simulate-large-cluster

# Synthesis & Research Analysis:
make report
make research-analysis
```

See [`docs/PROTOCOL_V5_EXPERIMENT_GUIDE.md`](../docs/PROTOCOL_V5_EXPERIMENT_GUIDE.md) for full execution instructions.
