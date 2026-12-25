# Lab 04 — Infrastructure Monitoring & Dashboard Building

**Status:** In progress — Experiments 01 and 02 completed; Experiment 03 pending  
**Plan approved:** 2026-11-22  
**Next action:** Review Experiment 02 closeout; approve Grafana deployment in Experiment 03  
**Last verified checkpoint:** 2026-12-25 — Node Exporter and Prometheus installed, loopback-bound, scraping and queried through SSH-forwarded expression browser; Grafana not installed.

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
| 03 | [Dashboard Construction](experiment-03-dashboard-construction/README.md) | Not started | Grafana not deployed |
| 04 | [Alerts & Troubleshooting](experiment-04-alerts-troubleshooting/README.md) | Not started | No controlled incidents or alerts tested |
| 05 | [Windows & Local LLM Monitoring](experiment-05-windows-ollama/README.md) | Not started; conditional on resources | No exporter or AI telemetry integration verified |

## Current architecture (partially deployed)

Ubuntu VM → Node Exporter (127.0.0.1:9100) → Prometheus (127.0.0.1:9090) → Grafana dashboard (planned).

Prometheus uses a 15-second scrape interval and 7-day/1 GB size retention thresholds. The Windows expression browser reaches Prometheus through the existing SSH local tunnel; no monitoring ports exposed via new VirtualBox NAT forwards.

Node Exporter exposes host metrics; Prometheus scrapes and stores time-series data; Grafana queries and displays them. Placement on the Ubuntu VM was approved after the host capacity assessment; Node Exporter and Prometheus are operational. Grafana deployment and verification remain Experiment 03 work. Other collectors may be evaluated for Windows or Ollama in Experiment 05. Ollama API inference timings are not automatically Prometheus metrics; integration must be tested rather than assumed.

## Resume here

**Current checkpoint: Metrics collection verified (2026-12-25).** See [Experiment 02 results](experiment-02-metrics-collection/README.md). Both targets returned `up=1`; eight samples per target over two minutes; available memory query returned ~3.376 GiB via the Windows browser. Combined service cgroup memory observed ~31.82 MiB, zero swap use and ~11 GiB root availability. Config backups and recovery checkpoint retained; snapshot restoration not tested. Grafana is not installed.

Before starting Experiment 03:

1. Review the Experiment 02 completion evidence and recheck guest resource headroom.
2. Obtain approval for Grafana deployment; inspect package source and startup behavior before installing.
3. Configure loopback-only access and authenticated SSH forwarding; a dedicated alias remains proposed, not configured.
4. Connect Grafana to the existing Prometheus data source and verify dashboard metrics independently according to the [Experiment 03 plan](experiment-03-dashboard-construction/README.md).

After every work session, update: (1) experiment status, (2) commands executed and observed outcomes, (3) unresolved issues, (4) next exact action, (5) date of last verified checkpoint. Keep this file as the authoritative navigation and resumption index.

## Completion and documentation policy

For each experiment record objective, prerequisites, safety/rollback considerations, procedure/command reference, observations, verification criteria, troubleshooting, operational interpretation, and lessons learned. Supporting screenshots/configurations are added only when produced. Plain-English lessons may be added to `concepts-explained/` after technical verification.

**Working principles:** Build → Test → Understand → Document → Verify; Identify → Explain → Recommend → Document.

*Experiments 01–02 are complete within their documented VM scope; Experiments 03–05 remain unstarted.*
