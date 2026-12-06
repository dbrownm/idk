# Amazon Warehouse Optimization Engine

A capstone demonstrating multi-objective optimization and an explainable decision agent.

**Data integrity:** the 120 records are synthetic teaching data, not Amazon internal data. Constraints are illustrative assumptions, not Amazon policies.

## Objectives
- Minimize daily operating cost.
- Minimize average delivery time.
- Maximize throughput.

## Files
- `optimization_engine.ipynb`: Phase 1 Pareto analysis and Phase 2 decision agent.
- `data/warehouse_scenarios.csv`: 120 synthetic scenarios.
- `data/SOURCES.md`: data dictionary, sources, constraint rationale.
- `images/`: six diagrams.
- `FINAL_RECOMMENDATION.txt`: executive recommendation.
- `requirements.txt`: dependencies.

## Run
Install Python 3.10+, then run `python -m pip install -r requirements.txt` and `jupyter lab`. Open the notebook and select **Kernel → Restart Kernel and Run All Cells** from the repository root.

## Phase 1
Validate data, calculate a three-objective Pareto frontier, plot cost/delivery and delivery/throughput tradeoffs, and interpret non-dominated options.

## Phase 2
Apply daily budget, capital budget, capacity, on-time service, and safety checks. Filter infeasible options. DecisionAgent strategies: cost-priority, speed-priority, balanced, and equity. Test baseline, budget cuts, and demand surge; run what-if priority analysis.

| Constraint | Illustrative limit |
|---|---:|
| Daily operating cost | ≤ $180,000 |
| Capital budget | ≤ $3,500,000 |
| Capacity utilization | ≤ 90% |
| On-time service | ≥ 92% |
| Safety incidents | ≤ 2.0 per 100,000 hours |

These are project assumptions, not Amazon standards. Calibrate with validated facility data before operational use.

## Business context
Amazon's 2025 Form 10-K reports fulfillment expense of $109.074 billion in 2025 versus $98.505 billion in 2024. A September 2026 Amazon announcement describes a planned Indiana facility producing equipment for its fulfillment and robotics network. See `data/SOURCES.md`.

## Limitations
This model does not estimate actual Amazon savings or delivery performance. It omits geography, product mix, seasonality, labor agreements, transportation constraints, equipment downtime, and network effects. Treat recommendations as hypotheses for a controlled pilot.
