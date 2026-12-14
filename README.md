# SRE Platform Demo

<p align="center">
  <img src="docs/images/banner.png" alt="SRE Platform Demo" width="100%">
</p>

A reproducible, production-inspired Platform Engineering lab on Kubernetes — and the testbed for an experimental tool that assesses the risk of a change **before** it reaches production, using real observability evidence.

<p align="center">
<img alt="CI" src="https://github.com/flacks-cel/sre-platform-demo/actions/workflows/ci.yml/badge.svg">
<img alt="License" src="https://img.shields.io/github/license/flacks-cel/sre-platform-demo">
<img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-v1.35-blue">
<img alt="Terraform" src="https://img.shields.io/badge/Terraform-IaC-623CE4">
<img alt="ArgoCD" src="https://img.shields.io/badge/GitOps-ArgoCD-EF7B4D">
<img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-Metrics-E6522C">
</p>

---

## Contents

- [Highlight: evidence-based change risk analysis](#highlight-evidence-based-change-risk-analysis)
- [The platform](#the-platform)
- [Quick start](#quick-start)
- [Screenshots](#screenshots)
- [Load test results](#load-test-results)
- [Operations documentation](#operations-documentation)
- [Repository structure](#repository-structure)
- [Roadmap](#roadmap)
- [About the author](#about-the-author)

---

## Highlight: evidence-based change risk analysis

> Experimental. It evaluates proposed changes; it does **not** deploy anything or guarantee that a change is safe.

### The problem

Lowering a CPU limit looks like a small change. In practice it is often decided by looking at a dashboard: *"the pod uses about 150m, so 500m → 250m is fine"*. But what a pod uses is not always what it needs. If the pod is already being **throttled** by its current limit, the graph shows the ceiling, not the real demand — and the cut becomes an incident.

### What it does

Given the current and the proposed Kubernetes manifests, the analyzer:

1. **Identifies exactly what changes** — a pure, explicit diff of the declared CPU requests and limits for one container of one Deployment. No heuristic discovery.
2. **Collects historical evidence from Prometheus** — CPU usage, effective limits and CFS throttling, per pod and per time window, with full query provenance.
3. **Classifies the risk** of the change as `LOW`, `MEDIUM`, `HIGH` or `CRITICAL` — or returns **`UNKNOWN`** with the reason, when the evidence does not support a conclusion.

### A real case from this lab

Proposed change: `jobs-api` CPU limit **500m → 250m**.

The analyzer did not answer "safe" or "dangerous". It answered **`UNKNOWN`**, pointing at the evidence: the pod was being throttled during the observed window, so the observed CPU was censored by the current limit and could not prove that 250m is enough.

```json
"classification_status": "UNKNOWN",
"hazard_id": "cpu_limit_insufficiency",
"unknown_reasons": [
  { "code": "censored_evidence", "precondition": "uncensored_evidence_for_noncontradiction" },
  ...
]
```

A well-founded "I don't know" is worth more than a wrong `LOW`.

### Design principles

- **Deterministic, no AI inventing facts.** Every verdict comes from explicit rules over collected evidence.
- **Missing evidence is `UNKNOWN`, never `LOW`.** Risk and evidence quality are separate concepts; evidence quality gates a conclusion, it never weights it.
- **Contracts before code.** Each slice is pre-registered as a written contract, then implemented test-first (RED → GREEN).
- **Decisions are recorded** as ADRs ([docs/decisions.md](docs/decisions.md)).
- **Reproducible.** Raw Prometheus responses from a live run are versioned; replaying them through the real adapter reproduces the live result byte for byte.

### Try it without a cluster

The real case above is versioned as a replay fixture, so you can verify it in seconds:

```bash
git clone https://github.com/flacks-cel/sre-platform-demo
cd sre-platform-demo
pip install -r praeva/requirements.txt -r app/api/requirements.txt -r app/api/requirements-dev.txt

# Replays the live jobs-api run (500m -> 250m) through the real Prometheus adapter
python -m pytest praeva/analyze/tests/test_live_replay_fixture.py -v

# Full suite (contracts, rules, adapters, replay)
python -m pytest
```

Code lives under [`praeva/`](praeva/) (working name of the tool): `change/` (manifest diff), `verify/` (Prometheus evidence), `risk/` and `rules/` (risk vocabulary and rules), `ownership/` (historical pod → Deployment ownership), `analyze/` (end-to-end CLI). Each folder contains its contract documents. Earlier spikes are in [`experiments/`](experiments/).

---

## The platform

The lab that the analyzer is developed and validated against: a local Kubernetes environment that combines Infrastructure as Code, GitOps, observability and autoscaling, started with a single command.

**Demo video:** https://youtu.be/lmrJW9o-V2E

<p align="center">
  <img src="docs/images/architecture.png" alt="Architecture" width="100%">
</p>

| Component | Purpose |
|-----------|---------|
| Kubernetes (Kind) | Local cluster |
| Terraform | Provisions the local infrastructure, namespaces and base RBAC |
| Helm | Packages the application and platform components |
| Argo CD | GitOps delivery with automated sync, prune and self-heal |
| FastAPI | Demo application exposing metrics and failure-simulation endpoints |
| Prometheus | Metrics collection |
| Grafana | Dashboards |
| Loki + Promtail | Centralized logs |
| Metrics Server + HPA | Horizontal Pod Autoscaling |
| k6 | Load, smoke and stress testing |
| GitHub Actions | CI: Ruff + Pytest, image build, Trivy scan (blocks on fixable HIGH/CRITICAL), then push to GHCR tagged by commit SHA; `main` is protected |

---

## Quick start

Requirements: Docker Desktop, Git, kubectl, Kind, Helm and Terraform.

```bash
git clone https://github.com/flacks-cel/sre-platform-demo
cd sre-platform-demo
./demo.sh
```

The launcher creates the cluster, deploys the application through Argo CD, configures Prometheus, Grafana and Loki, starts the port-forwards and runs platform checks. From its menu you can open the dashboards, run the HPA load test and watch the autoscaling.

Component versions are pinned and documented in [docs/lab-versions.md](docs/lab-versions.md).

---

## Screenshots

**Main dashboard** — request rate, latency, error percentage and logs.

<p align="center"><img src="docs/images/grafana-overview.png" alt="Grafana overview dashboard" width="100%"></p>

**Autoscaling under load** — HPA behavior during a k6 test.

<p align="center"><img src="docs/images/grafana-hpa.png" alt="Grafana HPA dashboard" width="100%"></p>

**GitOps** — Argo CD synchronizing the workload from Git.

<p align="center"><img src="docs/images/argocd.png" alt="Argo CD" width="100%"></p>

<details>
<summary>More: API documentation and demo launcher</summary>

<p align="center"><img src="docs/images/swagger.png" alt="Swagger UI" width="100%"></p>
<p align="center"><img src="docs/images/demo-menu.png" alt="Interactive demo menu" width="100%"></p>

</details>

---

## Load test results

A k6 run against the lab, ramping from 2 to 25 virtual users over ~6 minutes. Each request asks the API for **1 second** of CPU work.

<p align="center"><img src="docs/images/load-test-hpa.png" alt="HPA scaling from 1 to 5 replicas during a k6 load test" width="100%"></p>

| Metric | Result |
|---|---|
| Requests | 2,836 (0 interrupted iterations) |
| HTTP failures | **0.00%** |
| Latency p95 / p99 | 2.74 s / 4.36 s |
| Replicas | 1 → **5** (HPA max) → 1 after the 5-minute stabilization window |
| Pod restarts during the test | 0 |

All k6 thresholds passed (`http_req_failed < 5%`, `p95 < 5s`, `p99 < 8s`). Kind on a local machine, run on 2026-12-14 — a behavior demonstration, not a production benchmark.

**What the dashboard shows**

- **Two plateaus, two different causes.** At 11:01 the HPA scaled to 5 replicas with **no users at all**: a pod restart produced a CPU startup spike above the 70% target. At 11:11 it scaled to 5 again, this time under real k6 load. CPU utilization alone cannot tell these two apart.
- **Throttling hides demand.** Under load, every pod sat at ~0.5 cores — exactly its CPU limit — and the HPA was already at its maximum. Requests that need 1 s of CPU took a median of 1.27 s, 2.74 s at p95 and up to 10.4 s, waiting for CPU. The CPU graph shows the ceiling, not the demand.

Both effects are the reason the [change risk analyzer](#highlight-evidence-based-change-risk-analysis) refuses to call a CPU limit reduction safe when the evidence is censored by throttling.

---

## Operations documentation

- [Runbook](docs/runbook.md) and incident runbooks: [high error rate](docs/runbooks/high-error-rate.md), [high latency](docs/runbooks/high-latency.md), [CrashLoopBackOff](docs/runbooks/pod-crashloopbackoff.md), [rollback](docs/runbooks/rollback.md)
- [SRE practices](docs/sre-practices.md)
- [Architecture](docs/architecture.md)
- [Project status](docs/project-status.md)

---

## Repository structure

```text
.
├── app/              FastAPI demo application
├── infra/            Terraform and Helm charts
├── observability/    Prometheus, Grafana and Loki configuration
├── load-testing/     k6 scenarios
├── local/            Local bootstrap scripts
├── praeva/           Change risk analyzer (contracts, code and tests)
├── experiments/      Earlier spikes of the analyzer
├── docs/             Architecture, decisions, runbooks and roadmap
└── demo.sh           One-command launcher
```

---

## Roadmap

**Platform:** complete — Kubernetes, Terraform, Helm, GitOps, metrics, logs, HPA, load testing, demo launcher and video.

**Change risk analyzer:** in active development. Current focus is wiring historical ownership and population evidence into the end-to-end analysis, then packaging an installable first version. Scope, phases and release gates: [product roadmap](docs/praeva-product-roadmap.md) (in Portuguese).

---

## About the author

**Flavio Lacks** — Senior Platform Engineer / SRE with 15+ years in technology, most of it in mission-critical banking environments.

- LinkedIn: https://www.linkedin.com/in/flaviolacks/
- GitHub: https://github.com/flacks-cel

---

## License

MIT — see [LICENSE](LICENSE).
