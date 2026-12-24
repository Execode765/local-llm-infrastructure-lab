# Lab 04 — Infrastructure Monitoring & Dashboard Building

**Status:** In progress — Experiment 01 guest baseline completed; deployment gate pending  
**Plan approved:** 2026-11-22  
**Next action:** Finish host capacity and guest identity checks; approve deployment placement and resource budget before Experiment 02  
**Last verified checkpoint:** 2026-12-24 — Ubuntu guest baseline collected and documented; no monitoring services installed or dashboard built.

## Purpose

Learn to observe, measure, troubleshoot, and explain the health of existing infrastructure with established tools rather than develop a monitoring product. Distinguish a running service from a healthy system, degraded performance, and impending resource exhaustion.

## Environment and constraints

- Available: ASUS ROG Strix Windows laptop (Ollama and VirtualBox host), existing Ubuntu Server 24.04.5 LTS VirtualBox VM with hardened SSH.
- Physical lab hardware is **not a dependency** for this approved VM-based scope; no physical node measurements are included here.
- No hardware purchases, paid cloud services, unnecessary host load, unapproved changes to SSH configuration, or public dashboard exposure.
- Evaluate CPU, RAM, disk, and network capacity **before** choosing where each monitoring component runs.
- Commands and observations must be independently verified; do not present proposed steps as tested.

## Progress tracker

| Order | Experiment | Status | Evidence / notes |
|---|---|---|---|
| 01 | [Baseline Assessment & Monitoring Fundamentals](experiment-01-baseline/README.md) | Guest baseline complete; deployment gate pending | [Verified results](experiment-01-baseline/README.md); host capacity/placement not yet verified |
| 02 | [Metrics Collection](experiment-02-metrics-collection/README.md) | Not started | Node Exporter/Prometheus not deployed |
| 03 | [Dashboard Construction](experiment-03-dashboard-construction/README.md) | Not started | Grafana not deployed |
| 04 | [Alerts & Troubleshooting](experiment-04-alerts-troubleshooting/README.md) | Not started | No controlled incidents or alerts tested |
| 05 | [Windows & Local LLM Monitoring](experiment-05-windows-ollama/README.md) | Not started; conditional on resources | No exporter or AI telemetry integration verified |

## Proposed architecture (not deployed)

Ubuntu VM → Node Exporter → Prometheus → Grafana dashboard.

Node Exporter exposes host metrics; Prometheus scrapes and stores time-series data; Grafana queries and displays them. Node Exporter on Ubuntu is the proposed candidate; Prometheus and Grafana placement is **pending host capacity assessment and approval**. Other collectors may be evaluated for Windows or Ollama in Experiment 05. Ollama API inference timings are not automatically Prometheus metrics; integration must be tested rather than assumed.

## Resume here

**Current checkpoint: Guest baseline complete (2026-12-24).** See [Experiment 01 results](experiment-01-baseline/README.md). Two vCPUs, ~3.4 GiB available RAM at idle, ~11 GiB root filesystem available, 19 GiB unallocated VG capacity, working IPv4/DNS, no failed systemd units, intended monitoring ports without listeners, and UFW inactive were observed.

Before starting Experiment 02:

1. Obtain remaining read-only guest identity evidence (`hostnamectl`).
2. On the Windows host, verify current CPU/RAM headroom, VM allocation, and free space on the VM's storage drive using read-only checks.
3. Decide where Prometheus/Grafana run, bound storage/retention, and confirm access/security safeguards.
4. Approve the deployment decision; only then begin Experiment 02. No installation or configuration changes are authorized by this baseline.

After every work session, update: (1) experiment status, (2) commands executed and observed outcomes, (3) unresolved issues, (4) next exact action, (5) date of last verified checkpoint. Keep this file as the authoritative navigation and resumption index.

## Completion and documentation policy

For each experiment record objective, prerequisites, safety/rollback considerations, procedure/command reference, observations, verification criteria, troubleshooting, operational interpretation, and lessons learned. Supporting screenshots/configurations are added only when produced. Plain-English lessons may be added to `concepts-explained/` after technical verification.

**Working principles:** Build → Test → Understand → Document → Verify; Identify → Explain → Recommend → Document.

*Guest baseline evidence is recorded; deployment and Experiments 02–05 remain unstarted.*
