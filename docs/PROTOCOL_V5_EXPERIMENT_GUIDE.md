# Streamlined Experiment Runbook (Protocol-v5)

This document provides the streamlined experimental execution guide for **Intent- and Context-Aware Profile Recommendation for JupyterHub (Intent-Spawner)**.

The [graduation thesis](latex/main.pdf) reports held-out recommendation quality and robustness, local resource and container experiments, and a synthetic cluster simulation. The [results index](../results_v5/README.md) documents archived runs and their evidence scope.

---

## ⚡ Quick Command Cheat Sheet

| Task | Execution Command | Expected Output |
| :--- | :--- | :--- |
| **Interactive Experiment Menu (E1-E5)** | `make experiments` or `python scripts/run_experiments.py` | Interactive CLI menu for E1..E5, mode selection (`local`/`llm`), automatic API key prompt |
| **Core Logic Unit Tests** | `make test` | Runs the core recommender unit tests |
| **E1 Benchmark v1 Evaluation** | `make eval-offline-local` | Evaluates P1 and P2 on `data/benchmark/v1/test.jsonl`, saves to `results_v5/protocol-v5.0.0/E1/run-e1-local` |
| **E1 LLM Mode (Semantic extractor)** | `make eval-offline-llm` | Prompts for API key; saved to `results_v5/.../E1/run-e1-llm-<model-slug>` |
| **Large-Scale Cluster Simulation (E4)** | `make simulate-large-cluster` | 50-node discrete-event simulation with synthetic arrivals |
| **Cluster Trace FIFO Simulation (E4)** | `PYTHONPATH=. .venv/bin/python -m evaluation_v5.analysis.cluster_trace_simulator` | Separate Alibaba PAI batch-job timing proxy analysis |
| **Run with Custom Dataset** | `make eval-dataset DATASET=path/to/dataset.yaml` | Evaluation report on the specified benchmark dataset |
| **Natural Language Robustness Overview (E2)** | `make eval-robustness` | Summary of the development corpus. See the E2 section below for the held-out analysis. |
| **Synthetic User Study Smoke Test (E3)** | `make v5-user-study-smoke` | Verifies harness integrity and counterbalanced Latin square allocation flow |
| **Kubernetes Cluster Preflight Check (E4)** | `make v5-e4-preflight` | Confirms Kubernetes cluster readiness (OrbStack/Kind/K3s/Minikube) |
| **E5 Image Storage Measurement (Storage)** | `PYTHONPATH=. .venv/bin/python -m evaluation_v5.image_storage --experiment storage --mode docker --stage development` | OCI layer deduplication and storage footprint report |
| **E5 Image Functional Verification (Functional)** | `PYTHONPATH=. .venv/bin/python -m evaluation_v5.image_storage --experiment functional --recommendation-run results_v5/protocol-v5.0.0/E1/run-e1-local --mode docker --pull-policy missing` | Container startup and core library probe verification results |
| **Compile Graduation Thesis PDF** | `make pdf` | Compiles the graduation thesis to `docs/latex/main.pdf` with LuaLaTeX and BibTeX |

---

## 🔬 Experiment Details & Mode Selection (Local vs LLM)

The system supports two intent extraction modes for P2:
* **`local` (Default):** Deterministic parser based on cross-lingual rules and domain ontology. Operates completely offline, zero token cost, ultra-low latency (~1ms). Output saved under `run-*-local`.
* **`llm`:** Calls a large language model (OpenAI / Ollama / vLLM / LiteLLM) to extract semantic intent. If the environment variable lacks an API key, the script will **automatically prompt the user to paste the API key directly in the terminal**.
* **Isolated Storage Partitions by Model (`run-*-llm-<model-slug>`):** Results from different LLM models (e.g., `gpt-4o-mini`, `gpt-4o`, `llama3.1`, `qwen2.5-coder`) are stored in distinct directories (such as `run-e1-llm-gpt-4o-mini`, `run-e1-llm-llama3.1`) to prevent accidental overwrites and provenance hash collisions.
* **Real-time Progress Bar & Heartbeat:** All experiment runners display a real-time progress bar with Elapsed time, estimated completion (ETA), and periodic heartbeats every 30-60 seconds to ensure the terminal remains responsive during network requests.

### 1. Experiment E1 — Recommendation Quality (P1 vs P2)
Evaluates the capability of translating user intent into appropriate hardware sizing (Small, Medium, Large) and container environment images.

```bash
# Option 1: Use the master interactive CLI menu
python scripts/run_experiments.py --experiment e1

# Option 2: Run directly in Local Mode
make eval-offline-local
# (Results saved to: results_v5/protocol-v5.0.0/E1/run-e1-local)

# Option 3: Run directly in LLM Mode (prompts for API key and model config if unset)
make eval-offline-llm
# (Results saved to: results_v5/protocol-v5.0.0/E1/run-e1-llm-<model-slug>)
```

* **Evaluation Metrics:**
  * **Top-1 Profile Match:** Accuracy of recommending the correct compute tier.
  * **Image Match:** Accuracy of recommending the target notebook image (Data Science, PyTorch, SciPy...).
  * **Joint Match:** Accuracy of predicting both Profile and Image correctly simultaneously.
  * **Median Latency:** Algorithm response latency (ms).
  * **Language Breakdown (English vs Vietnamese):** Accuracy split across English and Vietnamese prompts.
* **Output:** Markdown summary table printed to stdout and saved at `results_v5/protocol-v5.0.0/E1/run-e1-local/SUMMARY.md` (or `run-e1-llm-<model>/SUMMARY.md`) along with `summary_metrics.json`.

---

### 2. Experiment E2 — Natural Language Robustness (NL Robustness)
Measures the stability of the Intent Extractor across paraphrases, colloquial phrasing, and cross-lingual Vietnamese/English queries.

* **Held-out analysis:** Compare the three wording groups across 157 families.
  ```bash
  python scripts/run_experiments.py --experiment e2 --mode local \
    --dataset-version benchmark-v1 --base-dir "$(mktemp -d)"
  ```
* **Development corpus summary:**
  ```bash
  make eval-robustness
  ```

---

### 3. Experiment E3 — Human Usability Protocol and Smoke Check

The archived development pilot involved one participant and has status
`INCOMPLETE`. A controlled B0-versus-P2 study remains future work. For the
study design and readiness criteria, see the [E3 protocol](evaluation/PROTOCOL_V5_USER_STUDY.md).

```bash
make v5-user-study-smoke
```

This command runs a synthetic harness check.

---

### 4. Experiment E4 — Empirical Kubernetes Resource Evaluation
Measures physical KubeSpawner resource utilization on a local Kubernetes cluster (OrbStack, Kind, Docker Desktop, Minikube, K3s):

1. **Preflight Cluster Connectivity Check:**
   ```bash
   make v5-e4-preflight
   ```
2. **Simulation Validation (Dry-run):**
   ```bash
   make v5-resource-dry-run
   # or check allocation efficiency:
   make v5-resource-efficiency-dry-run
   ```
3. **Execute Physical Pod Measurements on Kubernetes:**
   With the cluster running (`status: READY`), execute the workload benchmarks. The archived thesis run compares Static Large, P1 Catalog, P2 Catalog, and P2 Dynamic on one OrbStack node.
   ```bash
   PYTHONPATH=. .venv/bin/python -m evaluation_v5.resource execute \
     --result-dir results_v5/protocol-v5.0.0/E4/run-e4-observed \
     --run-id run-e4-observed \
     --image intent-spawner-resource-v5:latest \
     --readiness-attestation benchmarks_v5/protocol-v5-e4-readiness-attestation-orbstack.json
   ```

---

### 5. Experiment E5 — Image Storage Footprint & Container Functional Validation
Measures compressed OCI layer sharing and tests selected software capabilities in digest-pinned images. Run `make e5-storage` to compare the 4-, 8-, and 16-image catalogs.
* **Storage Optimization:** Evaluates OCI layer deduplication and layer-sharing ratios across notebook images (`scipy-data-science`, `pytorch-deep-learning`, `tensorflow-deep-learning`, `minimal-python`).
* **Functional Compatibility:** Verifies container startup health and library capability fulfillment (Python, PyTorch, CUDA/GPU, TensorFlow).

* **Evaluation Metrics:**
  * **Layer Deduplication Ratio:** Storage savings achieved by sharing shared base layers.
  * **Probe Success Rate:** Passing rate of in-container library health checks.
* **Runtime Integration (Docker / OrbStack):**
  The runner automatically detects and binds to the Docker daemon or **OrbStack** Kubernetes cluster on macOS.

* **Detailed Execution Workflow:**

  1. **Storage Deduplication & Layer Sharing:**
     * *Dry-run Mode (No Docker daemon required):*
       ```bash
       PYTHONPATH=. .venv/bin/python -m evaluation_v5.image_storage \
         --experiment storage \
         --mode dry-run \
         --stage development \
         --output-dir results_v5/protocol-v5.0.0/E5/run-e5-storage-dry-run
       ```
     * *Docker Physical Mode (OrbStack):*
       ```bash
       PYTHONPATH=. .venv/bin/python -m evaluation_v5.image_storage \
         --experiment storage \
         --mode docker \
         --stage development \
         --arch arm64 \
         --output-dir results_v5/protocol-v5.0.0/E5/run-e5-storage-orbstack
       ```

  2. **In-Container Functional Validation:**
     *(Requires prior E1 recommendation run output as input)*
     * *Dry-run Mode:*
       ```bash
       PYTHONPATH=. .venv/bin/python -m evaluation_v5.image_storage \
         --experiment functional \
         --recommendation-run results_v5/protocol-v5.0.0/E1/run-e1-local \
         --mode dry-run \
         --output-dir results_v5/protocol-v5.0.0/E5/run-e5-functional-dry-run
       ```
     * *Docker Physical Mode (OrbStack - spawns ephemeral containers and executes validation probes):*
       ```bash
       PYTHONPATH=. .venv/bin/python -m evaluation_v5.image_storage \
         --experiment functional \
         --recommendation-run results_v5/protocol-v5.0.0/E1/run-e1-local \
         --mode docker \
         --pull-policy missing \
         --output-dir results_v5/protocol-v5.0.0/E5/run-e5-functional-orbstack
       ```
       *(The `--pull-policy missing` flag ensures OrbStack pulls missing images on demand).*

---

## Thesis Evidence Scope

- **E1 and E2** use 471 held-out requests from 157 Benchmark v1 families.
- **E4** covers 800 physical Pod trials on one OrbStack node. The 50-node simulation uses synthetic demand and simplified admission policies.
- **E5** covers functional checks on development cases and compressed OCI layer accounting across catalogs of 4, 8, and 16 images.

## 📁 Results Directory Layout

* `results_v5/protocol-v5.0.0/E1/`: Contains `SUMMARY.md` (thesis results table), `summary_metrics.json` (machine-readable metrics), and `raw/` directory (individual trial provenance logs).
* `results_v5/protocol-v5.0.0/E3/`: Contains the synthetic smoke test and incomplete development pilot.
* `results_v5/protocol-v5.0.0/E4/`: Contains resource allocation telemetry and cgroup metrics captured from physical Kubernetes pods.
* `results_v5/protocol-v5.0.0/E5/`: Contains layer size deduplication profiles and container functional probe validation reports.
