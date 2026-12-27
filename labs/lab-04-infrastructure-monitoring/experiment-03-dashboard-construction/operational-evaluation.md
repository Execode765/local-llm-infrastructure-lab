# Operational Evaluation — Native Linux to Grafana

**Checkpoint:** December 26, 2026, Indiana local time (December 27 UTC).  
**Operator:** Kelli Love (EXEcode765); **AI-assisted engineering tutor and documentation collaborator:** ChatGPT. Operator ran all commands and built the panels manually; assistant reconciled supplied terminal outputs and recordings.

## Scope and method

Ubuntu 24.04.5 LTS VirtualBox guest, two vCPUs, 3915 MiB visible memory, root filesystem approximately 19 GiB, interface enp0s3. Three loopback services: Node Exporter :9100, Prometheus :9090, Grafana :3000. Scrape interval 15 seconds; custom dashboard displayed Last 30 minutes with 30-second refresh. No configuration changes were needed for these native checks. Findings apply to the VM, not the physical host or future cluster.

Linux kernel counters and gauges → Node Exporter exposes metrics → Prometheus pulls and stores timestamped samples → PromQL calculates/selects values → Grafana queries and displays them → operator independently compares with Linux tools.

## Operational evaluation chart

Native baseline recorded 2026-12-27 00:49:03 UTC (December 26 19:49:03 EST), dashboard recording shortly beforehand; follow-up CPU/network samples were taken later, exact sample timestamps not captured. Comparisons are qualitative/approximate rather than synchronized benchmarks.

| Metric | Native command | Linux observation | Grafana observation | Evaluation |
|---|---|---|---|---|
| Prometheus status | `systemctl is-active prometheus` | active | UP | Consistent; self-scrape successful |
| Node Exporter status | `systemctl is-active prometheus-node-exporter` | active | UP | Consistent; scrape successful |
| Grafana service | `systemctl is-active grafana-server` | active | dashboard accessible | Pass for observed access/service |
| CPU non-idle | `vmstat 1 6` | 4.6% mean of five 1-second reports, 1–11% range | earlier graph roughly 10–12% for much of interval | Qualitatively consistent with low demand; differing windows, not exact |
| Memory utilization | `free -m` | (3915−3221)/3915 × 100 = 17.73% | ~17–18% | Consistent |
| Available memory | `free -m` | 3221 MiB = 3.1455 GiB | 3.16 GiB | Consistent within time/rounding differences |
| Root capacity unavailable | `df -hT /` | 19G size, 12G used, 6.0G available, 67% Use% | 67.94% | Broadly consistent, different denominator and reserved-block handling |
| Uptime | `uptime` | 1 h 41 min | 1.67 h (about 1 h 40 min) | Consistent with recording earlier |
| Load averages | `uptime`; `nproc` | 0.16, 0.12, 0.10; 2 vCPUs | low fluctuating 1/5/15-minute series; displayed peak ~0.6 | Qualitatively consistent; load is not CPU percentage |
| Network RX | `ip -s link show enp0s3` twice, 15s nominal apart | ~472 B/s | hundreds of B/s in recorded steady region | Same order of magnitude; different windows |
| Network TX | same | ~319.73 B/s | hundreds of B/s in recorded steady region | Same order of magnitude; different windows |
| Failed units | `systemctl --failed` | 0 | no corresponding custom panel | Native check verified |
| Swap | `free -m` | 0 of 3914 MiB | no corresponding custom panel | Native check verified |
| NIC errors/drops | `ip -s link show enp0s3` | zero RX/TX errors and drops in both follow-up samples | no corresponding custom panel | Native check verified |

The earlier graph showed a transient receive peak near 6.2 kB/s; cause not identified. Root gauge thresholds configured at 75 and 90 percent (absolute); these are visualization thresholds, not tested alert rules. The capacity-unavailable formula is not identical to df Use%; see [PromQL reference](../promql-reference.md). UP is a scrape result, not general application health; a Prometheus outage may make its own status unavailable.

## Executed command sequence (read-only, Ubuntu guest)

```bash
date
uptime
free -m
df -hT /
nproc
ip -s link show enp0s3
systemctl is-active grafana-server prometheus prometheus-node-exporter
systemctl --failed
vmstat 1 6
ip -s link show enp0s3
sleep 15
ip -s link show enp0s3
```

### Native evidence (selected outputs; omit login metadata and hardware identifiers)

```text
Sun Dec 27 12:49:03 AM UTC 2026
00:49:03 up 1:41, 2 users, load average: 0.16, 0.12, 0.10
Mem:  3915  694  2144  1  1297  3221
Swap: 3914    0  3914
/dev/mapper/ubuntu--vg-ubuntu--lv ext4 19G 12G 6.0G 67% /
2
active
active
active
0 loaded units listed.
```

Memory columns: total, used, free, shared, buff/cache, available (MiB). Swap columns: total, used, free. The df line is abbreviated from its original headers.

CPU fields from vmstat:

| Report | us | sy | id | wa | st | gu | 100−id |
|---|---:|---:|---:|---:|---:|---:|---:|
| Since boot | 0 | 2 | 98 | 0 | 0 | 0 | 2 |
| 1 | 4 | 7 | 89 | 0 | 0 | 0 | 11 |
| 2 | 1 | 2 | 97 | 0 | 0 | 0 | 3 |
| 3 | 0 | 3 | 97 | 0 | 0 | 0 | 3 |
| 4 | 0 | 1 | 99 | 0 | 0 | 0 | 1 |
| 5 | 0 | 3 | 95 | 2 | 0 | 0 | 5 |

Exclude first report (CPU average since boot); arithmetic mean of rounded non-idle readings = (11+3+3+1+5)/5 = 4.6%. This includes I/O wait; not strictly execution time. The PromQL CPU formula averages non-idle fraction across both CPU series over five minutes.

| Counter | First | Second | Delta | Approximate rate (delta / 15s) |
|---|---:|---:|---:|---:|
| RX bytes | 5057660 | 5064740 | 7080 | 472 B/s |
| TX bytes | 2939051 | 2943847 | 4796 | 319.73 B/s |
| RX packets | 36778 | 36873 | 95 | 6.33 packets/s |
| TX packets | 19523 | 19572 | 49 | 3.27 packets/s |

RX and TX errors/drops remained zero. The denominator is nominal sleep duration; actual elapsed time includes command overhead. Prometheus rate uses multiple timestamps, adjusts for resets and extrapolates to the range boundaries; it is not simply a literal two-point subtraction.

## Command-to-panel study links

Use the [PromQL reference](../promql-reference.md) for exact corresponding expressions, labels, units and panel options; see the [plain-English companion](../../../concepts-explained/06-infrastructure-monitoring-explained.md) for concepts.

## Interpretation and remaining gates

Nine custom panels are visible and populated. Native checks and dashboard observations support a healthy low-demand VM checkpoint, not a sustained performance benchmark or a fault-injection test. Exact synchronized CPU/network equivalence, historical persistence after reboot, failure-state behavior and alert delivery remain unverified. Subsequent operator confirmation of save/reopen, reviewed JSON export and final snapshot verification closed Experiment 03 within its VM scope; see [engineering record](README.md) for the closure evidence. Cross-instance import and restore not tested. No physical-node instrumentation or alerting changes authorized here.

## Extended operational baseline — December 27, 2026

Operator left the VM running overnight. Native checkpoint: 2026-12-27 17:32:27 UTC (12:32:27 EST); operator recording approximately 12:35 EST, dashboard Last 30 minutes, refresh 30 seconds. Follow-up samples are not precisely time-aligned. No fault injection or configuration changes.

| Metric / native command | Previous checkpoint | Extended checkpoint | Dashboard / interpretation |
|---|---:|---:|---|
| Uptime — `uptime` | 1h 41m | 18h 24m | 18.45 h (~18h 27m) in later recording, consistent |
| Load — `uptime` | 0.16/0.12/0.10 | 0.09/0.09/0.09 | Low 1/5/15-minute load, not CPU percent |
| RAM total — `free -m` | 3915 MiB | 3915 MiB | Two checkpoints, same guest capacity |
| RAM used — `free -m` | 694 MiB | 693 MiB | Stable at checkpoints |
| RAM free — `free -m` | 2144 MiB | 1706 MiB | Free decreased as cache grew |
| RAM buff/cache — `free -m` | 1297 MiB | 1746 MiB | +449 MiB |
| RAM available — `free -m` | 3221 MiB | 3222 MiB (~3.15 GiB) | Availability-based utilization ~17.7%, graph roughly 18% |
| Swap — `free -m` | 0 MiB | 0 of 3914 MiB | No swap use observed |
| Root — `df -hT /` | 67% | 67%; 19G size, 12G used, 6.0G available | Rounded values; not proof zero growth |
| vCPUs — `nproc` | 2 | 2 | VM scope |
| CPU non-idle — `vmstat 1 6` | 4.6% mean | 2.0% mean | Grafana roughly 8–10% across recent graph; different windows, exact difference unresolved |
| Network RX — two `ip -s link show enp0s3` readings | 472 B/s | 866.93 B/s | Graph end roughly 800 B/s; similar magnitude, not synchronized |
| Network TX — same | 319.73 B/s | 559.73 B/s | Graph end roughly 450 B/s; similar magnitude, not synchronized |
| NIC RX/TX errors/drops | 0 | 0 | Native observations |
| `systemctl is-active grafana-server prometheus prometheus-node-exporter` | 3 active | 3 active | Prometheus and Node Exporter UP; Grafana accessible |
| `systemctl --failed` | 0 | 0 | Native check |

Executed same read-only command sequence as above. Selected CPU idle values: first (since boot) 98%; five one-second intervals 97, 98, 98, 99, 98%; non-idle 3, 2, 2, 1, 2%, arithmetic mean 2.0%. All five intervals had zero reported I/O wait, steal, swap-in/out.

| Counter | First | Second | Delta | Nominal 15-second rate |
|---|---:|---:|---:|---:|
| RX bytes | 31730701 | 31743705 | 13004 | 866.93 B/s |
| TX bytes | 18493414 | 18501810 | 8396 | 559.73 B/s |
| RX packets | 353388 | 353561 | 173 | 11.53 packets/s |
| TX packets | 182522 | 182611 | 89 | 5.93 packets/s |

The recording confirms a populated 30-minute history, both target indicators UP, uptime, CPU/memory/load and network telemetry. Uptime confirms elapsed guest runtime, not uninterrupted scrape success throughout 18 hours. Two baseline checkpoints do not prove long-term stability, absence of leaks, or synchronized metric equality. For exact comparison, align native sampling and PromQL evaluation windows and confirm panel query/unit. See [Experiment 04 readiness](../experiment-04-alerts-troubleshooting/README.md) for subsequent storage, listeners and alerting inventory.
