# SCOPE-X

**Learn, verify and update the operating limits of a microservice system as its infrastructure changes.**

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Z3](https://img.shields.io/badge/Z3-SMT_verification-5C2D91)
![BoTorch](https://img.shields.io/badge/BoTorch-Bayesian_search-EE4C2C?logo=pytorch&logoColor=white)
![OR-Tools](https://img.shields.io/badge/OR--Tools-CP--SAT-4285F4)
![Kubernetes](https://img.shields.io/badge/Kubernetes-manifests-326CE5?logo=kubernetes&logoColor=white)

A rule such as "checkout stays under 500 ms below 490 requests per second" stops being true once you change replicas, CPU limits, the cache or a downstream dependency. Re-testing every combination is expensive. SCOPE-X asks:

> Can we discover and update accurate operational constraints with fewer experiments than rediscovering them after every infrastructure change?

It runs on a Shopify-inspired testbed of six services (product, cart, checkout, payment, inventory, order) with a demo storefront and an interactive Constraint Lab.

**Contents:** [Highlights](#highlights) · [Architecture](#architecture) · [Pipeline](#pipeline) · [Results](#results) · [Flash-sale shield](#flash-sale-shield) · [Screenshots](#screenshots) · [Setup](#getting-started) · [Testing](#running-tests) · [Limitations](#scope-and-limitations)

![Boundary map: relearning the safe region after a payment API slowdown](docs/screenshots/01-boundary-map.png)

## Highlights

- **Active boundary search.** A Gaussian process (BoTorch/GPyTorch) picks the next experiment near the SLO boundary, where the model is least certain.
- **Readable constraints.** Decision trees and sparse Lasso turn measurements into rules a person can check.
- **Verification with counterexamples.** A CEGIS loop asks Z3 for a configuration that a rule allows but that breaks the SLO, then tightens the rule.
- **Constraint evolution.** Rules are classified as unchanged, shifted, disappeared or new when moving to more replicas, autoscaling (HPA) or larger CPU and memory limits.
- **Cost-aware decisions.** OR-Tools CP-SAT chooses the cheapest configuration that satisfies the validated constraints.
- **Flash-sale protection.** Waiting room, stock reservation with expiry, and bot defence, tested with the shield off and on.
- **Honest labelling.** Results measured on the local testbed are kept separate from results produced by the simulator.

## Architecture

```mermaid
flowchart LR
    UI["Storefront + Constraint Lab<br/>FastAPI · :8010"] --> P["Product"]
    UI --> C["Cart"]
    UI --> CO["Checkout"]
    CO --> C
    CO --> I["Inventory"]
    CO --> PAY["Payment"]
    CO --> O["Order"]
    I --> DB[("PostgreSQL<br/>SQLite locally")]
    O --> DB
    P --> R[("Redis<br/>in-memory locally")]
    LAB["scopex package<br/>discover · verify · optimise"] --- UI
```

## Pipeline

```mermaid
flowchart LR
    A["Run experiments"] --> B["Fit surrogate<br/>Gaussian process"]
    B --> C["Extract rules<br/>CART + Lasso"]
    C --> D["Verify<br/>Z3 + CEGIS"]
    D --> E["Optimise<br/>CP-SAT"]
    E --> F["Infrastructure changes"]
    F --> G["Classify and update rules"]
    G --> A
```

## Results

### Scaling strategies (simulated)

Mean over 4 workload profiles with 10 repeats each, peak 700 requests per second, SLO p95 ≤ 500 ms and errors ≤ 1%. All strategies admitted 100% of traffic. Details: [findings_summary.md](results/findings_summary.md).

| Strategy | Mean p95 (ms) | Time in SLO violation | Cost ($/hr, modelled) |
|---|---|---|---|
| Fixed resources | 913.6 | 62.3% | 0.280 |
| CPU autoscaler (HPA) | 382.0 | 56.8% | 0.542 |
| Queue-based scaling | 417.7 | 58.4% | 0.596 |
| **SCOPE-X** | **348.7** | **0.6%** | **0.296** |

These come from a queueing simulator, so they show how the strategies behave under that model, not on a production cluster.

### Does old knowledge save experiments after a change? (simulated)

25 seeds, 30 new experiments each, scored on 348 held-out points.

| Change | Effect of reusing the old model |
|---|---|
| Payment API becomes slow | **Helps:** median 15 experiments to 95% accuracy, against 24 from scratch |
| CPU limit 0.5 → 1 core | No clear difference |
| Cache switched off | **Hurts** |
| Replicas 10 → 6 | **Hurts** |

The answer to the research question is therefore "sometimes", depending on the kind of change.

### Capacity vs CPU limit (simulated)

Per-replica capacity fits `119.2 × cores^0.733` (R² = 0.991), so doubling CPU gives less than double the throughput. See the [vertical transfer report](data/vertical_transfer_report.md).

## Flash-sale shield

| Layer | What it does |
|---|---|
| Waiting room | Queues shoppers first in, first out when purchase traffic passes a threshold |
| Stock reservation | A single conditional `UPDATE` creates a hold with a time limit, so concurrent buyers cannot oversell |
| Bot defence | Per-IP and per-device rate limits, an explainable 0–100 behaviour score and SHA-256 proof-of-work |

One drop test on a local machine: 50 units, 200 simulated shoppers, 10 bots at 8 requests per second.

| Metric | Shield off | Shield on |
|---|---|---|
| Units sold / stock | 100 / 50 | 40 / 50 |
| Oversold units | 50 | 0 |
| Units bought by bots | 100% | 0% |
| Human checkout p95 | no human got one | 1.9 s |

The shield stopped overselling and the bots, but in this run checkout latency missed the 500 ms target and 10 units went unsold. Latency varies between runs and machines because the load generator shares the host.

## Screenshots

**Drop test:** stock, queue length and checkout latency over time.

![Drop test charts](docs/screenshots/02-drop-test-charts.png)

**CEGIS with Z3:** each counterexample tightens the rule until none remains in the model.

![CEGIS verification loop](docs/screenshots/05-cegis.png)

<details>
<summary><b>Live boundary sweep (measured)</b></summary>

![Per-second latency as offered load rises](docs/screenshots/04-live-sweep.png)

</details>

<details>
<summary><b>Drop test result table</b></summary>

![Drop test results with the shield off and on](docs/screenshots/03-drop-test-result.png)

</details>

<details>
<summary><b>Relearning study</b></summary>

![Comparison of reuse and from-scratch learning](docs/screenshots/06-relearn-study.png)

</details>

<details>
<summary><b>Constraint repository</b></summary>

![Constraints measured on the local testbed](docs/screenshots/07-constraint-repository.png)

</details>

## Tech stack

| Layer | Technologies |
|---|---|
| Services | Python, FastAPI, SQLAlchemy, PostgreSQL / SQLite, Redis, RabbitMQ |
| Learning | BoTorch, GPyTorch, scikit-learn |
| Verification and optimisation | Z3, OR-Tools CP-SAT |
| Load and observability | Locust, Prometheus, Grafana, OpenTelemetry |
| Interface | Vanilla JavaScript Constraint Lab, React dashboard |
| Deployment | Docker Compose, Kubernetes manifests, Helm chart |

## Getting started

**Prerequisite:** Python 3.11 or newer. Docker is not needed for the local demo.

```bash
git clone https://github.com/kanav-rvce/ScopeX.git
cd ScopeX

python3 -m venv .venv
.venv/bin/pip install -e ".[dev,bayesian]"    # the bayesian extra (PyTorch) is required
.venv/bin/python -m storefront --port 8010
```

Open <http://127.0.0.1:8010>. The app starts the six services on ports 8001–8006.

| Page | Try |
|---|---|
| Live tests | Run a boundary sweep and watch where the SLO breaks |
| Flash-sale shield | Run the drop test with the shield off and on |
| How it works | Run the CEGIS loop live |
| Relearn after change / Boundary map | Compare reuse with learning from scratch |

## Running tests

```bash
.venv/bin/pytest
```

Last run on macOS with Python 3.13: **341 passed, 6 failed, 1 skipped**. The failures need the external Flutterzon app, which is not part of this repository. Some tests rewrite files under `data/` and `infra/`, so check `git status` afterwards.

## Project structure

```
scopex/        Core package: discovery, verification, optimisation, decision, storage
services/      Six microservices and shared code
storefront/    Demo store, Constraint Lab and flash-sale shield
livelab/       Control, load generation and monitoring for external demo sites
experiments/   Experiment definitions
scripts/       Runners for each study
data/, results/  Saved measurements, summaries and figures
infra/         Kubernetes, Helm, Prometheus and Grafana
dashboard/     React + FastAPI dashboard
tests/         Test suite
```

## Documentation

[Formal models](MODELS.md) · [Evaluation findings](results/findings_summary.md) · [HPA transfer table](data/hpa_transfer_table.md) · [Vertical transfer report](data/vertical_transfer_report.md)

## Scope and limitations

This is an academic research prototype.

- **Most headline results are simulated.** The strategy comparison, relearning study and capacity fit use a queueing model.
- **"Verified" means verified in the model.** Z3 proves properties of the encoded rules, not of a running system.
- **Local measurements are noisy.** Replicas are processes on one machine, shared with the load generator, and the measured bound has differed widely between repeated sweeps.
- **Local mode substitutes components.** SQLite replaces PostgreSQL and an in-memory cache replaces Redis.
- **Deployment files were not exercised for this README.** Docker Compose, Kubernetes and Helm files are included.
- **Live Lab pages need extra apps.** Inject, Monitored sites and Cross-app transfer rely on external demo sites that are not included.

## Contributors

Built as a team project. See the [commit history](https://github.com/kanav-rvce/ScopeX/commits/main). The original repository is [AaravJagga7/scope-x](https://github.com/AaravJagga7/scope-x).
