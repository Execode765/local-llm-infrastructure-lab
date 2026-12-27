# Lab 04 — Experiment 04: Alerts & Troubleshooting

**Status:** Read-only readiness checks completed; controlled testing not started.  
**Last verified checkpoint:** December 27, 2026 (Indiana local time).  
**Learning collaboration:** Kelli Love (EXEcode765), project owner and hands-on operator; ChatGPT, AI-assisted engineering tutor and documentation collaborator.

## Objective

Run bounded, reversible resource experiments; distinguish workload spikes from problems; test exporter/target unavailability; configure, trigger, acknowledge, and resolve one basic alert.

## Expected deliverable

Timeline, initial symptoms, measurements, alert states, root-cause reasoning, recovery checks and incident report.

## Verification / success criteria

Verify service restoration, alert resolution, and no lingering load; document limits of the test.

## Read-only readiness — executed December 27

Operator kept the Ubuntu VirtualBox guest running overnight. See [extended operational baseline](../experiment-03-dashboard-construction/operational-evaluation.md#extended-operational-baseline--december-27-2026) for native/Grafana comparisons and CPU/network calculations. Guest uptime 18h 24m, 2 vCPUs, 3222 MiB available RAM, zero swap used, all three monitoring services active, zero failed units. Five one-second native CPU samples averaged 2% non-idle; network error/drop counters zero.

### Guest commands (executed)

```bash
sudo du -sh /var/lib/prometheus/metrics2
sudo du -sh /var/lib/grafana
df -hT /
sudo ss -ltnp 'sport = :3000 or sport = :9090 or sport = :9100'
curl -fsS http://127.0.0.1:9090/api/v1/rules | python3 -m json.tool
curl -fsS http://127.0.0.1:9090/api/v1/alertmanagers | python3 -m json.tool
```

### Windows host command (executed)

```powershell
Get-PSDrive F | Select-Object Name, Used, Free
```

| Check | Observed result | Interpretation |
|---|---|---|
| Prometheus metrics2 directory | 53M | Approximate allocated disk usage; not a storage growth projection |
| Grafana data directory | 671M | Includes application data and potentially bundled plugins, not telemetry alone |
| Root filesystem | ext4, 19G size, 12G used, 6.0G available, 67% Use% | Guest capacity sufficient for the proposed brief exporter interruption |
| Windows F: used | 30,630,174,720 bytes (~28.53 GiB) | Physical host volume |
| Windows F: free | 469,474,025,472 bytes (~437.23 GiB; 93.9% of reported used+free) | Host storage headroom, distinct from guest filesystem |
| Prometheus | 127.0.0.1:9090 LISTEN | Loopback only |
| Node Exporter | 127.0.0.1:9100 LISTEN | Loopback only |
| Grafana | 127.0.0.1:3000 LISTEN | Loopback only |
| Prometheus /api/v1/rules | success; groups: [] | No loaded Prometheus-managed rule groups |
| Prometheus /api/v1/alertmanagers | success; activeAlertmanagers: [], droppedAlertmanagers: [] | No discovered active or dropped Alertmanager endpoints |

Prometheus-managed rule inventory is not an inventory of Grafana-managed rules or its internal notification routing. Inspect Grafana Alert rules separately before creating anything. Dashboard mappings and gauge thresholds are visualizations, not notification rules. Host CPU/RAM headroom should be rechecked before any resource stress test; storage and guest baseline alone do not establish host compute capacity.

## Execution record

- **Date readiness begun:** December 27, 2026.
- **Environment / resource checks:** Guest baseline, host F: storage, loopback listeners and Prometheus alert inventory verified; Grafana alert inventory and pre-load host compute checks pending.
- **Controlled incident commands executed:** None.
- **Alert state transitions / delivery:** Not tested.
- **Completion status:** Readiness documented; experiment not complete.

## Resume here

[Experiment 03](../experiment-03-dashboard-construction/README.md) closed December 26; final recovery snapshot Lab04-Experiment03-PostDeployment verified (restore not tested). Next: inspect Grafana Alerting → Alert rules without editing, review existing rules and propose a single Grafana-managed Node Exporter scrape failure alert using the existing Prometheus data source; approval required before changing configuration or stopping any service.

Proposed controlled test (not executed): establish healthy state; create and verify an approved rule; temporarily stop only Node Exporter with a defined recovery deadline while retaining SSH, Prometheus and Grafana; observe the scrape failure and alert transition; restart Node Exporter; check service, scrape, dashboards and alert recovery. Do not interrupt networking, SSH or the entire VM. A missing series or data source error is distinct from a scrape value of zero; determine behavior before relying on the alert. No additional packages, external notification recipients or public exposure authorized. Reconfirm host CPU/RAM availability and explicitly approve a separate bounded load test later.

[Back to Lab 04 roadmap](../README.md)
