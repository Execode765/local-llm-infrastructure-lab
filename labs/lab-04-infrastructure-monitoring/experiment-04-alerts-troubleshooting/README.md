# Lab 04 — Experiment 04: Alerts & Troubleshooting

**Status:** Completed within approved local VM scope — Incidents 01–04 and Resource Test 01 verified; temporary notification test cleaned up.  
**Last verified checkpoint:** December 31, 2026 EST (January 1, 2027 UTC) — final dashboard, post-cleanup service checks and recovery snapshot verified.  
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

Prometheus-managed rule inventory is not an inventory of Grafana-managed rules or its internal notification routing. Grafana Alert rules were subsequently inspected and one approved rule was created. Dashboard mappings and gauge thresholds are visualizations, not notification rules. Host CPU/RAM headroom should be rechecked before any resource stress test; storage and guest baseline alone do not establish host compute capacity.

## Execution record

- Readiness recorded December 27, 2026.
- Grafana-managed NodeExporterDown configured and healthy pre-check verified.
- Operator approved bounded interruption; automatic three-minute restart timer confirmed before stopping Node Exporter.
- Prometheus scrape changed 1 → 0 → 1; Grafana alert firing and final Normal observed; dashboards recovered; no failed units and all three loopback listeners restored.
- [Incident 01 engineering record, commands and operational evaluation](incident-01-node-exporter-interruption.md).
- [Resource Test 01 — bounded CPU workload and telemetry reconciliation](resource-test-01-cpu.md): timeout and recovery verified; historical one-minute CPU 51.55%, five-minute CPU 25.60% at the same timestamp. Native and dashboard comparisons not synchronized.
- [Incident 02 — controlled CPU alert](incident-02-cpu-alert.md): Pending, Alerting and Normal independently verified in Grafana History; historical Prometheus peak 68.54%, timeout and zero remaining test processes verified. Old browser display was misleading; no rerun needed.
- [Incident 03 — controlled memory alert](incident-03-memory-alert.md): 768 MiB allocation, 120s hold, native Linux/Prometheus agreement before/during/after; Pending 30s, Alerting 90s, automatic Normal, exit 0, zero failed units.
- [Incident 04 — controlled alert notification lifecycle](incident-04-alert-notification-lifecycle.md): local webhook test and actual firing notifications delivered, one-minute repeats verified, scheduled five-minute rule-specific silence and resumption supported by sampled evidence, fresh firing episode automatically resolved and recovery webhook returned HTTP 200. Temporary rule/contact point removed, receiver no longer listening; original services, rules and dashboard intact. Separate human acknowledgement/escalation and external delivery remain untested.

## Resume here

Experiment 04 complete within local VM scope. Final snapshot `Lab04-Experiment04-PostAlertingValidation` captured December 31, 2026 at 20:34 EST; restore not tested. Three monitoring services active, zero failed systemd units, two targets up, three original rules Normal, nine dashboard panels populated. Next: [Experiment 05 — Windows & Local LLM Monitoring](../experiment-05-windows-ollama/README.md), beginning with a read-only host/guest capacity assessment and separate approval before integration. No physical monitoring, migration, public exposure or package installation authorized by this closeout.

[Back to Lab 04 roadmap](../README.md)
