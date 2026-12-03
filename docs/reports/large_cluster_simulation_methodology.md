# Thesis Cluster Simulation Methodology (E4)

The [graduation thesis](../latex/main.pdf) reports a discrete-event simulation
of session admission on a cluster of 50 homogeneous nodes. Each node has 20
vCPU, 40 GiB of memory, and two GPUs. A simplified best-fit placement rule
places each session on the feasible node with the smallest sum of remaining
normalized CPU, memory, and GPU fractions. Sessions wait when capacity is full.

The run generates arrivals over eight hours using a time-varying Poisson
process with two demand peaks. Session durations follow a log-normal
distribution with an untruncated median of 45 minutes, clipped to 300–7,200
seconds. The 30 seeds (42–71) cap arrivals at 800 per seed and produce 23,732
sessions in total. The simulation samples workload families uniformly and uses
archived family-level memory peaks where available. The [Alibaba PAI proxy
analysis](cluster_simulation_assumptions.md) is a separate run.

## Allocation Policies

- **B0** reserves 4 vCPU, 8 GiB, and one GPU per session to model static large allocation.
- **P1** selects fixed tiers using simulated GPU demand, workload category, and family identifiers for two memory-heavy cases.
- **P2** receives the family-level memory peak and GPU-demand flag directly. It requests 1 vCPU and 120% of peak memory, rounded up to 64 MiB with a 256 MiB minimum. The memory limit is 125% of the request.

Policies receive the same arrivals within each seed. Access to workload-family
measurements gives the simulated P2 information that may be unavailable
before a real notebook launch.

## Results

| Metric | B0 | P1 | P2 |
| --- | ---: | ---: | ---: |
| Mean peak concurrent sessions | 100.0 | 131.1 | 143.5 |
| Mean share of arrivals delayed | 60.0% | 0.0% | 0.0% |
| Mean wait among delayed sessions | 13.99 min | — | — |

The simulator assigns OOM outcomes through its policy logic. The comparison
estimates admission and concurrency under the modeled policies. Physical
resource evidence comes from a separate set of 800 Pod trials on one
OrbStack node.

## Reproduction and Artifacts

Run `make simulate-large-cluster` from the repository root to regenerate the simulation.

- [Simulation runner](../../scripts/simulate_large_cluster.py)
- [Per-seed simulation results](../../results_v5/cluster_simulation_results.json)
- [Aggregate metrics](../latex/figures/large_cluster_simulation_metrics.json)
- [Thesis figure](../latex/figures/figure_large_cluster_simulation.pdf) and [table source](../latex/tables/table_4_cluster_simulation.tex)
