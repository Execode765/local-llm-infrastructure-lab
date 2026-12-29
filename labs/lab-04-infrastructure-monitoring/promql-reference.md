# PromQL Reference & Query Construction Guide

**Study guide — Lab 04 | December 26, 2026**  
**Learning collaboration:** Kelli Love (EXEcode765), hands-on operator and project owner; ChatGPT, AI-assisted engineering tutor and documentation collaborator.

## Purpose
Learn to trace telemetry in both directions: native Linux diagnostics → kernel interfaces → Node Exporter metric → Prometheus query → Grafana visualization; or start with a surprising dashboard value and work backward to independently corroborate it. This is a conceptual correspondence, not bidirectional network traffic or an exact one-to-one translation between every command and query.

**Build → Test → Understand → Document → Verify.** Do not memorize all metrics or blindly copy queries. Discover, interpret, adapt and verify. This guide is a learning reference, not evidence that every example has been executed.

## Discover locally (read-only, Ubuntu guest)
```bash
curl -fsS http://127.0.0.1:9100/metrics | grep '^# HELP node_'
curl -fsS http://127.0.0.1:9100/metrics | grep '^# TYPE node_'
curl -fsS http://127.0.0.1:9090/api/v1/label/__name__/values | python3 -m json.tool
```
Use HELP for meaning, TYPE for gauge/counter classification, sample lines for labels and actual values. The exporter endpoint describes current raw samples; Prometheus lists stored metric names, which may include series that are no longer active.

In Grafana, use Explore, Metrics browser, Builder mode or Code mode with Explain. Inspect queries in the existing Node Exporter Full dashboard (ID 1860) as examples, preserving attribution and adapting labels/windows to the environment. Use the Prometheus expression browser via the existing SSH tunnel to test expressions independently.

## Linux-to-PromQL quick reference
Examples assume Lab 04 job labels `node` and `prometheus`. Rediscover them when migrating. These commands are read-only; use the Ubuntu guest, not Windows PowerShell. Native measurements and scraped values may differ because of sampling time, units, rounding, definitions or permissions.

| Question | Native command/interface | PromQL | Output |
|---|---|---|---|
| Is the node scrape successful? | `systemctl is-active prometheus-node-exporter`; `curl -fsS http://127.0.0.1:9100/metrics` | `up{job="node"}` | 1 or 0 |
| Is Prometheus self-scraping? | `systemctl is-active prometheus`; `curl -fsS http://127.0.0.1:9090/-/ready` | `up{job="prometheus"}` | 1 or 0 |
| CPU non-idle time | `vmstat 1 6`; `top`; `cat /proc/stat` | `100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{job="node",mode="idle"}[5m])))` | percent, includes iowait and steal |
| Total memory | `free -b`; `cat /proc/meminfo` | `node_memory_MemTotal_bytes{job="node"}` | bytes |
| Available memory | `free -b` | `node_memory_MemAvailable_bytes{job="node"} / 1024^3` | GiB |
| Memory utilization (availability-based) | `free -b` | `100 * (1 - node_memory_MemAvailable_bytes{job="node"} / node_memory_MemTotal_bytes{job="node"})` | percent |
| Root filesystem capacity | `df -B1 /` | `node_filesystem_size_bytes{job="node",mountpoint="/"}` | bytes |
| Root filesystem available | `df -B1 /` | `node_filesystem_avail_bytes{job="node",mountpoint="/"}` | bytes available to unprivileged users |
| Root capacity unavailable | `df -B1 /` | `100 * (1 - node_filesystem_avail_bytes{job="node",mountpoint="/"} / node_filesystem_size_bytes{job="node",mountpoint="/"})` | percent; includes reserved blocks |
| Uptime | `uptime`; `cat /proc/uptime` | `time() - node_boot_time_seconds{job="node"}` | seconds |
| Load averages | `uptime`; `cat /proc/loadavg` | `node_load1{job="node"}`, `node_load5{job="node"}`, `node_load15{job="node"}` | load, not percent |
| Network receive rate | `ip -s link show enp0s3` twice, 15s nominal apart | `rate(node_network_receive_bytes_total{job="node",device="enp0s3"}[5m])` | B/s |
| Network transmit rate | `ip -s link show enp0s3` twice, 15s nominal apart | `rate(node_network_transmit_bytes_total{job="node",device="enp0s3"}[5m])` | B/s |

Notes: Linux `df` Use% generally uses used/(used+available), with used=size-free, not the capacity-unavailable expression above. For a df-like percentage before rounding, use:
```promql
100 * (node_filesystem_size_bytes{job="node",mountpoint="/"} - node_filesystem_free_bytes{job="node",mountpoint="/"})
/ (node_filesystem_size_bytes{job="node",mountpoint="/"} - node_filesystem_free_bytes{job="node",mountpoint="/"} + node_filesystem_avail_bytes{job="node",mountpoint="/"})
```
The 40 GiB virtual disk is not the same as the mounted root filesystem. Linux host metrics reflect the VM, not physical Windows host RAM, CPU or temperature.

## Common syntax and query construction
- Metric selector: `node_load1`. Label filter: `node_load1{job="node"}`.
- A gauge describes a measured value; a counter normally increases until reset. Use `rate(counter[5m])` for per-second change, not the raw cumulative counter as a utilization sample.
- `avg by (instance)` combines matching CPU series into a per-instance average; `sum by (...)` aggregates where addition is meaningful.
- `[5m]` selects a lookback window for rate. The lab scrapes every 15 seconds. Ensure enough samples exist; adapt window under different scrape intervals. A range query evaluates the expression repeatedly; an instant query evaluates once at its evaluation time.
- Byte conversions: divide by 1024^2 for MiB or 1024^3 for GiB; bytes × 8 = bits. For Grafana binary byte units, alternatively return raw bytes and select the corresponding unit; do not convert twice.
- Percentage: divide part/whole and multiply by 100. Use Grafana Percent (0-100) for already scaled values, not Percent (0.0-1.0).
- Memory example: select total and available separately; calculate available/total, subtract from 1, then multiply by 100. Inspect each stage and verify with `free -b`.

## Grafana panel reference
For target status: Stat, Instant, Code, `up{job="node"}` or `up{job="prometheus"}`, map 1→UP green, 0→Down red, Null→Unknown and set No value to UNKNOWN. A missing series may show No data. A Prometheus outage can cause a data source error, not a reliable DOWN status from its own database; use independent monitoring if needed. UP confirms successful scrape, not application health in general.

For CPU/memory percentage graphs: Time series, Range, Code, Standard options Unit Percent (0-100), Min 0, Max 100, Decimals 2 if desired. Do not create value mappings for Unit/Min/Max; those are separate standard options. Check Axis options for explicit limits if needed. For available RAM, return GiB and label GiB (or use raw bytes and binary unit). For uptime, return seconds and use duration formatting.

## Reconciliation exercise
1. Choose one dashboard metric; open its panel editor and identify query, job/instance/device labels, time range, unit and aggregation.
2. Test its raw metric in the expression browser and inspect HELP/TYPE at the exporter.
3. Run the corresponding native command and record timestamp, units, sample window and exact target.
4. Explain any difference; do not treat a five-minute CPU average as a one-second snapshot or load as CPU percent.
5. In the reverse direction choose a native command, locate its analogous metric and build a panel; verify expected healthy and missing-data behaviors.
6. Save the dashboard and export a sanitized configuration when the lab reaches that gate. No passwords, SSH private keys, or sensitive host details in public documentation.

## Evidence vs reference
By December 26, operator screenshots and recordings showed all nine custom panels populated. Native comparison was completed as a qualitative baseline: see [Operational Evaluation — Native Linux to Grafana](experiment-03-dashboard-construction/operational-evaluation.md) for the full **command / Linux output / Grafana output / evaluation** matrix, raw observed values and limitations.

### Worked CPU and network examples (executed)
```bash
vmstat 1 6
ip -s link show enp0s3
sleep 15
ip -s link show enp0s3
```

- CPU: skip the first report (average since boot for CPU fields), calculate 100 minus id for each remaining report: 11, 3, 3, 1, 5%; mean 4.6%. Non-idle includes I/O wait and steal.
- RX: (5064740 − 5057660) / 15 = approximately 472 B/s.
- TX: (2943847 − 2939051) / 15 = approximately 319.73 B/s.
- Native CPU sampling and two-point network calculations are not the same window or algorithm as five-minute PromQL rate. Exact synchronized equivalence not established.
- For root gauge use Percent (0-100), min 0, max 100, absolute threshold 75 yellow and 90 red (visual only). For load and networking, Time series / Range, min 0, max automatic; load unit none, network bytes/sec. Use custom legends for the three load averages and RX/TX.
- Save persistence confirmed by operator, JSON export reviewed, final snapshot verified; see [engineering record](experiment-03-dashboard-construction/README.md). Import, restore and failure tests not performed. See [plain-English concepts](../../concepts-explained/06-infrastructure-monitoring-explained.md).

### Extended baseline and alert inventory (December 27, executed)

- CPU: five one-second non-idle reports 3, 2, 2, 1, 2%; mean 2.0%, excluding since-boot report.
- RX: (31743705 − 31730701) / 15 ≈ 866.93 B/s; TX: (18501810 − 18493414) / 15 ≈ 559.73 B/s. Nominal interval, not exact PromQL rate equivalence.
- See [extended operational baseline](experiment-03-dashboard-construction/operational-evaluation.md#extended-operational-baseline--december-27-2026) for raw values and comparison.
- Read-only alert inventory: `curl -fsS http://127.0.0.1:9090/api/v1/rules` and `curl -fsS http://127.0.0.1:9090/api/v1/alertmanagers` (pipe to `python3 -m json.tool`). Both returned success with empty group/endpoint lists. These APIs do not inventory Grafana-managed rules. See [readiness record](experiment-04-alerts-troubleshooting/README.md).
- A scrape status of zero, an absent series, and a data source error have distinct meanings. A Grafana-managed rule and controlled exporter interruption were subsequently verified; see below.

### Incident 01 — scrape failure and recovery (December 27, executed)

| Linux check | PromQL / Grafana | Verified interpretation |
|---|---|---|
| `systemctl is-active prometheus-node-exporter` | `up{job="node"}` | active / 1 → inactive / 0 → active / 1 |
| `sudo ss -ltnp 'sport = :9100'` | Node Exporter Status | listener disappeared and returned (combined port check executed) |
| `systemctl --failed` | NodeExporterDown | zero failed units does not rule out an intentionally stopped service |
| `sudo journalctl -u lab04-node-exporter-recovery.service --no-pager -n 30` | final UP / Normal | scheduled recovery journal and final alert check independently agree |

The Grafana alert evaluated an instant query below 1 every 30 seconds with a one-minute pending period. A configured target returning `up=0` means a scrape was unsuccessful; an absent target series and a failed query are different states. Do not apply dashboard value mappings as alert conditions or equate the scrape metric with systemd process status in every possible failure. See [full commands and incident report](experiment-04-alerts-troubleshooting/incident-01-node-exporter-interruption.md). External delivery and acknowledgement were not tested.

### Resource Test 01 — query window comparison (executed December 27 EST)

At a fixed timestamp (2026-12-28T02:14:45Z), an instant Prometheus API query returned 51.5472% for the one-minute window and 25.6046% for the five-minute window. Same metric, instance and evaluation timestamp; only the lookback changed. Use the native command `vmstat 1 6` (skip first CPU report, use 100 minus idle), `uptime` for load average and `pgrep -ax yes` to verify workload clearance. These checks are not interchangeable or necessarily synchronized. See [full commands, measurements and limitations](experiment-04-alerts-troubleshooting/resource-test-01-cpu.md). The CPU alert was subsequently configured and verified in Incident 02.

### Incident 02 — historical range queries and alert history (December 28 EST)

Use the Prometheus `/api/v1/query_range` endpoint with explicit `start`, `end` and `step` to reconstruct a historical event. A 15-second query step is not an alert evaluation interval or a guarantee that samples were collected at those exact times. The same one-minute CPU rate query returned a peak sampled 68.54%; Grafana History independently recorded Pending (31.22%), Alerting (54.27%), then Normal (10.82%). An open browser page displayed older data; it was not evidence of failed alert evaluation. See [Incident 02 — commands, raw values and timeline](experiment-04-alerts-troubleshooting/incident-02-cpu-alert.md).

### Incident 03 — memory gauge and native reconciliation (December 28 EST)

`100 * (1 - node_memory_MemAvailable_bytes{job="node"} / node_memory_MemTotal_bytes{job="node"})` gives utilization relative to available memory. These are gauges; no `rate()` needed. Use `free -m` and compute 100 × (1 − available / total). In a controlled 768 MiB workload, 2459/3915 MiB available yielded 37.1903% native versus 37.2034% from the Prometheus API; after recovery 3215 MiB available gave 17.8799% versus 17.8656%. Readings in the same diagnostic loop are near-contemporaneous, not strictly simultaneous; scrape timing and rounded MiB matter. Alert Pending → Alerting → Normal independently verified. [Incident 03 commands, selected samples and alert history](experiment-04-alerts-troubleshooting/incident-03-memory-alert.md).

## Resources
- [Prometheus query examples](https://prometheus.io/docs/prometheus/latest/querying/examples/)
- [Prometheus Node Exporter guide](https://prometheus.io/docs/guides/node-exporter/)
- [Grafana Prometheus query editor](https://grafana.com/docs/grafana/latest/datasources/prometheus/query-editor/)
- [Grafana standard options](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-standard-options/)
- [Node Exporter Full, dashboard 1860](https://grafana.com/grafana/dashboards/1860-node-exporter-full/)
- [Experiment 03 engineering record](experiment-03-dashboard-construction/README.md)
- [Experiment 01 native baseline](experiment-01-baseline/README.md)
- [Experiment 02 metric collection](experiment-02-metrics-collection/README.md)
