# Benchmark Datasets Directory (`data/`)

This directory houses the standardized benchmark datasets used to evaluate the Intent-Spawner framework.

## Structure

```text
data/
└── benchmark/
    └── v1/
        ├── SCHEMA.md        # Detailed JSON schema specification for benchmark records
        ├── manifest.json    # Cryptographic SHA-256 checksums and split distributions
        ├── train.jsonl      # Formative training split (70% stratified clusters)
        ├── dev.jsonl        # Validation split (15% stratified clusters)
        └── test.jsonl       # Confirmatory evaluation split (15% stratified clusters)
```

## Benchmark v1 Sources

- **DS-1000** ([arXiv:2211.11501](https://arxiv.org/abs/2211.11501)): Code generation problems across Pandas, NumPy, Scipy, Matplotlib, Scikit-learn, PyTorch, and TensorFlow.
- **ARCADE** ([arXiv:2212.09248](https://arxiv.org/abs/2212.09248)): Multi-turn Jupyter notebook natural language intents, extended with conversational Vietnamese variants.

The supplementary vocabulary audit and cluster simulations use separate inputs.

## Labeling Methodology

Reference profiles (`small`, `medium`, `large`) use Linux cgroups v2 measurements from isolated workload execution. The benchmark starts with the smallest tier that completes the workload and allows one tier of headroom when peak memory exceeds 85% of its limit. Benchmark v1 contains 1,051 families. The held-out split contains 471 requests from 157 families.

## Split Isolation

All splits are generated using connected-component disjoint-set clustering (`evaluation_v5/dataset_pipeline/split_unified_benchmark.py`). All variants originating from the same problem family or identical prompts are strictly partitioned into the same split. Cross-split duplicate count: **0**.
