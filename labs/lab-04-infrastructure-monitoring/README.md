# Lab 04 — Infrastructure Monitoring & Dashboard Building

**Status:** In progress — Experiments 01–03 completed within VM scope; Experiment 04 in progress; Incidents 01–03 and Resource Test 01 verified; Experiment 05 not started  
**Plan approved:** 2026-11-22  
**Next action:** Recheck resource headroom and propose a bounded memory test for separate approval  
**Last verified checkpoint:** 2026-12-28 EST — Incident 02 CPU alert Pending → Alerting → Normal verified in Grafana History and correlated with historical Prometheus data. Workload terminated; all services active and zero failed units.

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
| 01 | [Baseline Assessment & Monitoring Fundamentals](experiment-01-baseline/README.md) | Completed | [Verified baseline and readiness addendum](experiment-01-baseline/README.md) |
| 02 | [Metrics Collection](experiment-02-metrics-collection/README.md) | Completed | Both services active; two targets up, eight samples per target over two minutes, SSH browser access verified |
| 03 | [Dashboard Construction](experiment-03-dashboard-construction/README.md) | Completed | Nine panels, 12 queries, [operational evaluation](experiment-03-dashboard-construction/operational-evaluation.md), exports reviewed, snapshot verified |
| 04 | [Alerts & Troubleshooting](experiment-04-alerts-troubleshooting/README.md) | In progress; Incidents 01–03 and CPU resource test verified | [Controlled interruption and recovery](experiment-04-alerts-troubleshooting/incident-01-node-exporter-interruption.md), [CPU test](experiment-04-alerts-troubleshooting/resource-test-01-cpu.md), [CPU alert](experiment-04-alerts-troubleshooting/incident-02-cpu-alert.md), [memory alert](experiment-04-alerts-troubleshooting/incident-03-memory-alert.md); remaining objectives pending |
| 05 | [Windows & Local LLM Monitoring](experiment-05-windows-ollama/README.md) | Not started; conditional on resources | No exporter or AI telemetry integration verified |

## Current architecture (VM monitoring deployed)

Ubuntu VM → Node Exporter (127.0.0.1:9100) → Prometheus (127.0.0.1:9090) → Grafana (127.0.0.1:3000; community dashboard verified).

Prometheus uses a 15-second scrape interval and 7-day/1 GB size retention thresholds. The Windows expression browser reaches Prometheus through the existing SSH local tunnel; no monitoring ports exposed via new VirtualBox NAT forwards.

Node Exporter exposes host metrics; Prometheus scrapes and stores time-series data; Grafana queries and displays them. Placement on the Ubuntu VM was approved after the host capacity assessment; Node Exporter and Prometheus are operational. Grafana is operational and querying Prometheus; nine custom panels are constructed; dashboard exports and static review complete, save/reopen confirmed and final snapshot verified. Other collectors may be evaluated for Windows or Ollama in Experiment 05. Ollama API inference timings are not automatically Prometheus metrics; integration must be tested rather than assumed.

## Resume here

**Current checkpoint: Experiment 03 complete (2026-12-26); Experiment 04 Incidents 01–03 and Resource Test 01 verified (2026-12-28 EST).** See [Experiment 03 checkpoint](experiment-03-dashboard-construction/README.md), [operational evaluation](experiment-03-dashboard-construction/operational-evaluation.md), [PromQL study guide](promql-reference.md) and [concepts explained](../../concepts-explained/06-infrastructure-monitoring-explained.md). Three services active, zero failed units; native CPU and network samples broadly consistent with dashboard observations, not synchronized.

Next action: [Experiment 04](experiment-04-alerts-troubleshooting/README.md) — review [Incident 01](experiment-04-alerts-troubleshooting/incident-01-node-exporter-interruption.md); review [Resource Test 01](experiment-04-alerts-troubleshooting/resource-test-01-cpu.md); review [Incident 02](experiment-04-alerts-troubleshooting/incident-02-cpu-alert.md); review [Incident 03](experiment-04-alerts-troubleshooting/incident-03-memory-alert.md); assess remaining acknowledgement/silence objectives and propose separate approval before testing. Memory native/Prometheus comparison and alert resolution verified. Acknowledgement/silence and external delivery not tested. Final recovery snapshot Lab04-Experiment03-PostDeployment verified; restore not tested. [Reviewed dashboard JSON](experiment-03-dashboard-construction/dashboards/EXEcode765-Infrastructure-Overview-v1.0-portable-reviewed.json) published after static review; import not tested. Dedicated SSH alias remains proposed. No changes to physical nodes or additional monitoring scope authorized.

After every work session, update: (1) experiment status, (2) commands executed and observed outcomes, (3) unresolved issues, (4) next exact action, (5) date of last verified checkpoint. Keep this file as the authoritative navigation and resumption index.

## Completion and documentation policy

For each experiment record objective, prerequisites, safety/rollback considerations, procedure/command reference, observations, verification criteria, troubleshooting, operational interpretation, and lessons learned. Supporting screenshots/configurations are added only when produced. Plain-English lessons may be added to `concepts-explained/` after technical verification.

**Working principles:** Build → Test → Understand → Document → Verify; Identify → Explain → Recommend → Document.

*Experiments 01–03 complete within VM scope; Experiment 04 in progress, Incidents 01–03 and Resource Test 01 verified; Experiment 05 unstarted.*
