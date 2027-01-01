# Lab 04 — Infrastructure Monitoring & Dashboard Building

**Status:** Experiments 01–04 complete within approved VM scope; Experiment 05 Windows scope completed and documented; final VM checkpoint pending  
**Plan approved:** 2026-11-22  
**Next action:** capture and verify final Lab 04 VM snapshot; record exact name/time and post-capture health  
**Last verified checkpoint:** 2027-01-01 EST — Windows dashboard completed; all three scrape targets UP, seven Windows collectors successful, seven dashboard exports passed JSON syntax and SHA-256 verification.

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
| 04 | [Alerts & Troubleshooting](experiment-04-alerts-troubleshooting/README.md) | Completed within VM scope | [Controlled interruption and recovery](experiment-04-alerts-troubleshooting/incident-01-node-exporter-interruption.md), [CPU test](experiment-04-alerts-troubleshooting/resource-test-01-cpu.md), [CPU alert](experiment-04-alerts-troubleshooting/incident-02-cpu-alert.md), [memory alert](experiment-04-alerts-troubleshooting/incident-03-memory-alert.md), [notification lifecycle and cleanup](experiment-04-alerts-troubleshooting/incident-04-alert-notification-lifecycle.md) |
| 05 | [Windows & Local LLM Monitoring](experiment-05-windows-ollama/README.md) | Windows scope complete; final VM snapshot pending | Windows Exporter, three targets UP, seven collectors successful, nine-panel dashboard, seven verified JSON exports. Ollama API reachable; inference/GPU telemetry and workload comparison deferred. |

## Current architecture (Windows and VM monitoring deployed)

- Ubuntu VM: Node Exporter (127.0.0.1:9100), Prometheus (127.0.0.1:9090), Grafana (127.0.0.1:3000).
- Windows host: Windows Exporter (127.0.0.1:9182) scraped by the guest through verified VirtualBox NAT gateway 10.0.2.2:9182. No new LAN-facing binding or firewall exception.
- Prometheus: 15-second scrape/evaluation intervals; 7-day/1 GB retention thresholds previously configured in Experiment 02, not changed during Experiment 05. Existing SSH local forwarding provides browser access.
- Grafana: dedicated nine-panel Linux and Windows dashboards plus Node Exporter Full. Dashboard configuration exports verified locally; import and restore not tested.
- Ollama API connectivity verified over host loopback and guest NAT; no inference/GPU metric integration or workload benchmark claimed.

## Future rack architecture (conceptual)

[Future home-lab monitoring architecture](future-rack-monitoring-architecture.md) captures the proposed extension to the laptop, two EliteDesk nodes, HP Z2 workstation, OPNsense and MikroTik switch. This is documentation of intent only, not an approved deployment or change to the current lab roadmap.

## Resume here

**Current checkpoint: Experiment 05 Windows scope verified (2027-01-01 EST).** See [Experiment 05 technical record](experiment-05-windows-ollama/README.md) for MSI privilege troubleshooting, configuration change control, dashboards, native metric validation, export hashes and limitations. Intermediate snapshot `Lab04-Experiment05-PostPrometheusIntegration` verified January 1 at 02:46 EST; final snapshot still pending.

Next action: capture final Lab 04 VM snapshot, record exact name/time, verify monitoring remains healthy. VM snapshot does not include Windows host state or external-drive JSON exports. Physical node monitoring, inference/GPU instrumentation, full restoration, permanent external alert delivery and dedicated acknowledgement/escalation remain untested.

After every work session, update: (1) experiment status, (2) commands executed and observed outcomes, (3) unresolved issues, (4) next exact action, (5) date of last verified checkpoint. Keep this file as the authoritative navigation and resumption index.

## Completion and documentation policy

For each experiment record objective, prerequisites, safety/rollback considerations, procedure/command reference, observations, verification criteria, troubleshooting, operational interpretation, and lessons learned. Supporting screenshots/configurations are added only when produced. Plain-English lessons may be added to `concepts-explained/` after technical verification.

**Working principles:** Build → Test → Understand → Document → Verify; Identify → Explain → Recommend → Document.

*Experiments 01–04 complete within approved VM scope; Experiment 05 Windows monitoring completed; final VM checkpoint pending. Optional broader AI telemetry deferred.*
