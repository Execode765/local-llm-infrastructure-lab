# Local LLM Infrastructure Lab

**Project owner and hands-on operator:** Kelli Love | EXEcode765  
**AI-assisted engineering tutor and documentation collaborator:** ChatGPT

This repository reflects a collaborative learning process: Kelli directs the project, approves changes, runs commands and GUI actions, and supplies observed evidence; ChatGPT helps plan, explain, troubleshoot, review evidence and maintain documentation. The aim is progressively independent, repeatable administration, not a claim that the exercises were completed without assistance.

Hands-on portfolio documenting local LLM deployment, GPU inference testing, Linux server virtualization, remote administration, and infrastructure troubleshooting. The goal is to develop practical skills for systems administration, data center operations, and AI infrastructure.

**Progress snapshot: January 1, 2027 EST** — Labs 01–03 completed within documented scopes. Lab 04 Experiments 01–04 completed within approved VM scope; Experiment 05 Windows infrastructure monitoring completed, including Windows Exporter integration, nine-panel dashboard and seven integrity-verified exports. Final VM checkpoint captured and post-snapshot health verified; optional Ollama inference/GPU telemetry and physical rack monitoring deferred.

## Lab progress

| Lab | Focus | Status | Documentation |
|---|---|---|---|
| 01 | Ollama deployment, GPU verification, storage and benchmarking | Completed | [Lab 01](labs/lab-01-ollama-setup/) |
| 02 | Qwen inference and performance testing | Completed within available hardware limits | [Lab 02](labs/lab-02-qwen-inference/lab-02-qwen-inference.md) |
| 03 | Ubuntu Server VM, SSH administration, controlled failure and recovery, security fundamentals | Completed within documented scope — Phase 1 and Phase 2 Experiments 01–02 verified and documented; additional optional troubleshooting exercises not claimed complete | [Phase 1](labs/lab-03-ubuntu-server/lab-03-phase-1.md) · [Phase 2 — Experiment 01: SSH Recovery](labs/lab-03-ubuntu-server/lab-03-phase-2-experiment-01-ssh-recovery.md) · [Phase 2 — Experiment 02: SSH Hardening](labs/lab-03-ubuntu-server/lab-03-phase-2-experiment-02-ssh-hardening.md) · [Command reference](labs/lab-03-ubuntu-server/lab-03-command-reference.md) |
| 04 | Infrastructure monitoring, dashboard-building, alerting, and optional Windows/Ollama telemetry | Completed within approved scope; final VM checkpoint and health verified | [Lab 04 roadmap](labs/lab-04-infrastructure-monitoring/README.md) · [Experiment 01 baseline](labs/lab-04-infrastructure-monitoring/experiment-01-baseline/README.md) · [Experiment 02 metrics collection](labs/lab-04-infrastructure-monitoring/experiment-02-metrics-collection/README.md) · [Experiment 03 dashboard construction](labs/lab-04-infrastructure-monitoring/experiment-03-dashboard-construction/README.md) · [Experiment 04 alerts and troubleshooting](labs/lab-04-infrastructure-monitoring/experiment-04-alerts-troubleshooting/README.md) · [Experiment 05 Windows monitoring](labs/lab-04-infrastructure-monitoring/experiment-05-windows-ollama/README.md) · [Future rack concept](labs/lab-04-infrastructure-monitoring/future-rack-monitoring-architecture.md) |

## Supplemental maintenance — December 23, 2026

[Lab-Admin preventative maintenance](labs/lab-03-ubuntu-server/lab-admin-maintenance-2026-12-23.md) records routine package/security updates, kernel 6.8.0-163, a successful controlled reboot, working SSH and network access, package/service checks and verified pre/post-upgrade snapshots. A guest firewall observation remains a separate review. [Stryker physical Ubuntu maintenance](https://github.com/Execode765/Infrastructure-Deployment-Lifecycle/blob/main/08-maintenance-and-troubleshooting/2026-12-23-stryker-ubuntu-maintenance.md) is documented in the companion lifecycle repository. These are operational checkpoints, not numbered experiments or changes to the Lab 04 roadmap.

## Lab 04 — Experiment 01 guest baseline checkpoint (December 24, 2026)

[Read-only baseline report](labs/lab-04-infrastructure-monitoring/experiment-01-baseline/README.md) documents verified network connectivity and DNS, CPU and memory utilization, filesystem/LVM capacity, process and systemd status, socket inventory, and UFW status. Observed 2 vCPUs, 95.5% CPU idle in one sample, ~89% available RAM, ~11 GiB root filesystem availability, 19 GiB unallocated VG capacity, zero failed systemd units, and no listeners on the intended monitoring ports. No guest configuration changes or installations were made. Guest identity, Windows host resource checks and placement approval were subsequently completed and recorded in the readiness addendum.

## Lab 04 — Experiment 02 metrics collection (December 25, 2026)

[Verified deployment report](labs/lab-04-infrastructure-monitoring/experiment-02-metrics-collection/README.md) documents package inspection, controlled service startup, Node Exporter metric reconciliation with native Linux commands, Prometheus YAML validation/troubleshooting, 15-second scraping, 7-day/1 GB retention thresholds, and SSH local forwarding to the expression browser. Both loopback targets returned `up=1`, eight samples each over two minutes, and ~3.376 GiB available RAM in browser results. Combined service memory was ~31.82 MiB in one sampled idle checkpoint. At that checkpoint, Grafana, alerting and physical/Windows/Ollama telemetry were not deployed.

## Lab 04 — Experiment 03 Grafana deployment checkpoint (December 25, 2026)

[Completed technical record](labs/lab-04-infrastructure-monitoring/experiment-03-dashboard-construction/README.md) documents third-party APT trust, package verification, controlled Grafana installation, loopback-only access, Prometheus integration, Explore queries and Node Exporter Full dashboard import. All nine custom panels observed on December 26; [operational evaluation chart and native evidence](labs/lab-04-infrastructure-monitoring/experiment-03-dashboard-construction/operational-evaluation.md) record the CPU, RAM, disk, uptime, load, network and service checks with timing limitations. Both exports passed JSON parsing; the portable export matched the recorded SHA-256 and a [reviewed dashboard JSON](labs/lab-04-infrastructure-monitoring/experiment-03-dashboard-construction/dashboards/EXEcode765-Infrastructure-Overview-v1.0-portable-reviewed.json) is published. Import and restore not tested; save/reopen confirmed by operator and final snapshot Lab04-Experiment03-PostDeployment verified December 26, 2026, 9:46 PM EST. [Plain-English monitoring lesson](concepts-explained/06-infrastructure-monitoring-explained.md) explains the full telemetry chain. [PromQL Reference & Query Construction Guide](labs/lab-04-infrastructure-monitoring/promql-reference.md) links native Linux diagnostics and PromQL.

## Lab 04 — Experiment 04 alerts and troubleshooting checkpoint (December 31, 2026)

[Experiment 04 technical record](labs/lab-04-infrastructure-monitoring/experiment-04-alerts-troubleshooting/README.md) documents controlled Node Exporter interruption/recovery, bounded CPU and memory workloads and Grafana alert state transitions. [Incident 04](labs/lab-04-infrastructure-monitoring/experiment-04-alerts-troubleshooting/incident-04-alert-notification-lifecycle.md) documents local Python webhook delivery, recurring notifications, scheduled five-minute silence and resumption, and automatic time-based alert recovery with HTTP 200. Recovery receipt arrived about 40.21s after the scheduled condition cutoff. Temporary rule/contact point/listener removed; three services active, zero failed units, both scrape targets up, all three original rules Normal and all nine dashboard panels populated. Snapshot `Lab04-Experiment04-PostAlertingValidation` captured December 31 at 20:34 EST; restore not tested. External delivery and a separate acknowledgement/escalation workflow not tested. Experiment 04 completed within approved VM scope.

## Lab 04 — Experiment 05 cross-platform monitoring checkpoint (January 1, 2027)

[Experiment 05 technical record](labs/lab-04-infrastructure-monitoring/experiment-05-windows-ollama/README.md) documents Windows Exporter v0.32.3 package hash/certificate checks, MSI 1603/1925 privilege diagnosis and elevated retry, loopback listener with verified VirtualBox NAT connectivity, validated Prometheus configuration backup and reload with unchanged PID, three UP scrape targets and seven successful Windows collectors. Built a separate nine-panel Windows dashboard and validated behavior against native PowerShell metrics; corrected Linux dashboard legends. Seven Classic/Native V2 JSON exports (including a pre-change checkpoint) parsed successfully and matched their SHA-256 manifest. Intermediate snapshot verified; final snapshot `Lab04-Final-PostInfrastructureMonitoringValidation` captured January 1 at 20:12 EST. Post-snapshot verification at 20:14:53 EST confirmed three active guest monitoring services, zero failed systemd units and all three targets UP. Snapshot restore not tested. Dedicated Ollama inference/GPU telemetry, workload comparison, dashboard restore and physical rack monitoring remain untested.

[Future rack monitoring model](labs/lab-04-infrastructure-monitoring/future-rack-monitoring-architecture.md) includes a Mermaid diagram for potential centralized monitoring of the laptop, two EliteDesk nodes, Z2 workstation, OPNsense and MikroTik switch. This is a conceptual extension, not deployment or procurement authorization.

## Prior completed numbered activity: Lab 03 — Phase 2, Experiment 02: SSH Hardening

**Completed and documented:**
- Installed Ubuntu Server 24.04.5 LTS in VirtualBox, configured storage and NAT networking, and established SSH access from Windows PowerShell.
- Captured a clean-install VM snapshot for recovery.
- Performed a controlled SSH connectivity failure-and-recovery exercise, preserving the troubleshooting commands and observed results.

**SSH hardening verified:** Created a pre-hardening snapshot and configuration backups; configured ED25519 key login; added a dedicated early-loading SSH server hardening snippet; passed syntax and effective-policy checks; reloaded the service; confirmed a fresh key-based login and rejection of password-only SSH access; reviewed service logs. Rollback steps are documented but were not executed. See the [technical report](labs/lab-03-ubuntu-server/lab-03-phase-2-experiment-02-ssh-hardening.md) and [plain-English lesson](concepts-explained/05-ssh-hardening-explained.md).

**Next work:** Lab 04 closed within approved scope. Optional application/GPU telemetry and physical rack integration remain deferred and require separate approval and validation.

**Command study guide:** [Lab 03 Command Reference](labs/lab-03-ubuntu-server/lab-03-command-reference.md) now includes a categorized index for diagnostics, configuration, verification, troubleshooting, recovery, and security commands, with Windows/Ubuntu context and safety labels.

## Supplemental infrastructure discovery — December 1, 2026

[Cloud GPU Resource Discovery and Validation](docs/cloud-gpu-resource-discovery.md) records successful T4 and L4 provisioning, observed compute metering, and A100-to-L4 fallback. A100 and G4 access remain unverified. This is supplemental evidence, not a numbered lab or roadmap change. This earlier discovery is separate from the current Lab 04 baseline checkpoint.

## Physical hardware lifecycle documentation

Physical equipment planning, restoration and asset management are maintained in the separate [Infrastructure Deployment Lifecycle](https://github.com/Execode765/Infrastructure-Deployment-Lifecycle) repository. The [Striker legacy desktop recovery report](https://github.com/Execode765/Infrastructure-Deployment-Lifecycle/blob/main/04-physical-deployment/striker-rebuild/striker-hardware-recovery.md) preserves the December 5, 2026 evidence of POST and Windows boot, with root cause and stability still unverified. The [hardware salvage research](https://github.com/Execode765/Infrastructure-Deployment-Lifecycle/blob/main/01-planning/hardware-salvage-and-repurposing.md) also lives there. These administrative changes do not alter the Lab 04 roadmap.

## Concepts explained

Beginner-friendly explanations accompany the technical labs. See the [Concepts Explained](concepts-explained/) section for the published lessons and index.

## Technologies

Windows, PowerShell, Ollama, local LLMs, NVIDIA GPU acceleration, Oracle VirtualBox, Ubuntu Server, Linux CLI, SSH, LVM, Prometheus, Node Exporter, PromQL, Grafana, Windows Exporter, Git and GitHub.

## Working principles

**Build → Test → Understand → Document → Verify**

**Identify → Explain → Recommend → Document**

**Let diagnostic evidence drive component replacement, rather than using component replacement as the default diagnostic method.**

**Never delegate the competency being actively developed.** AI assistance supports deliberate hands-on practice; the documentation is designed for future independent reproduction, with environment-specific values discovered and verified rather than blindly copied.

Each lab records its objectives, environment, commands, actual observations, troubleshooting, operational implications, and lessons learned. This repository documents hands-on experiments, not claimed production deployments. Planned work is clearly distinguished from completed results.
