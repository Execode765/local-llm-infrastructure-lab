# Incident 03 — Controlled memory utilization alert

**Status:** Passed within the bounded local VM scope. Executed December 28, 2026 EST (December 29 UTC). Evidence reviewed from the operator's screen recording (5m 44s); selected visible samples transcribed, not a complete machine-readable export. Recording not published.

## Objective and safeguards

Trigger a Grafana-managed resource alert above a deliberately low 30% memory utilization threshold, hold a fixed allocation, observe Pending/Alerting/Normal and independently validate native Linux and Prometheus before, during and after. Ubuntu guest: 3915 MiB RAM, 2 vCPUs; prior baseline 3201 MiB available, zero swap used and all three services active. Operator approved 768 MiB, 120-second hold. Earlier host checks showed 44.68 GiB available RAM; no new simultaneous host measurement captured in this recording. No packages installed, no root privilege or persistent workload configuration needed. Guard requires 2500 MiB available; timeout 135s with 5s kill grace; Ctrl+C is manual abort. This is not an exhaustion/pressure or OOM test.

## Rule configuration (verified)

- Grafana-managed `Lab04MemoryUtilizationTest`, folder EXEcode765 Infrastructure, group Infrastructure-Health.
- Query A: `100 * (1 - node_memory_MemAvailable_bytes{job="node"} / node_memory_MemTotal_bytes{job="node"})`.
- Threshold C: A above 30; evaluation every 30s; pending 30s; keep firing 0s.
- Labels component=memory, environment=lab, severity=warning; contact point Lab04-Local-Only; no data and error distinct. Initial Normal and scheduled evaluation verified before execution.

## Commands executed

Telemetry session started first:

```bash
for i in $(seq 1 14); do
    echo "========== Sample $i =========="
    date -u
    free -m
    vmstat 1 2
    curl -fsS --max-time 5 -G http://127.0.0.1:9090/api/v1/query \
      --data-urlencode 'query=100 * (1 - node_memory_MemAvailable_bytes{job="node"} / node_memory_MemTotal_bytes{job="node"})'
    echo
    sleep 15
done
```

Workload in another SSH session (command reference from approved procedure; video verifies allocation and exit):

```bash
date -u
timeout --kill-after=5s 135s python3 -u - <<'PY'
import os
import time
size_mib = 768
duration = 120
size = size_mib * 1024 * 1024
with open("/proc/meminfo") as f:
    available = next(int(line.split()[1]) for line in f
                     if line.startswith("MemAvailable:"))
if available < 2500 * 1024:
    raise SystemExit("ABORT: Insufficient available memory.")
print(f"Workload PID: {os.getpid()}")
print(f"Allocating {size_mib} MiB of memory")
memory = bytearray(size)
page_size = os.sysconf("SC_PAGE_SIZE")
for offset in range(0, size, page_size):
    memory[offset] = 1
print(f"Memory allocated. Holding for {duration} seconds.")
time.sleep(duration)
del memory
print("Memory released. Workload complete.")
PY
echo "Workload exit code: $?"
date -u
```

Workload PID 1724, allocation/hold reported, memory released, exit 0. Start timestamp 03:12:08 UTC, completion 03:14:12 UTC (124s wall time includes allocation/initialization/cleanup; hold configured 120s).

## Operational evaluation (selected video-visible samples)

All times UTC December 29. Linux percentage calculated from rounded MiB using 100 × (1 − available / 3915); API query follows Linux diagnostics within the same sampling loop and may use an earlier scrape. Not strictly simultaneous.

| Phase / sample | Linux time | Used MiB | Available MiB | Linux calculated % | Prometheus % |
|---|---|---:|---:|---:|---:|
| Baseline 4 | 03:11:54 | 707 | 3208 | 18.0587 | 18.0493 |
| Workload 7 | 03:12:47 | 1456 | 2459 | 37.1903 | 37.2034 |
| Workload 11 | 03:13:52 | 1448 | 2467 | 36.9860 | 36.9785 |
| Workload 12 | 03:14:08 | 1448 | 2467 | 36.9860 | 36.9766 |
| Recovery 13 | 03:14:24 | 707 | 3208 | 18.0587 | 18.0496 |
| Recovery 14 | 03:14:40 | 700 | 3215 | 17.8799 | 17.8656 |

Visible samples show swap used 0 and si/so 0. Sample 4 to 7 available fell 749 MiB (not exactly the allocation due to other concurrent memory changes). At sample 7, Linux and Prometheus difference approximately 0.013 percentage points. Sample 14 recovery differs by approximately 0.014 percentage points. Rounded native counters and scrape/evaluation offsets explain why equality is not required. The observed 37.20% is an alert/sample value, not a proven whole-test peak.

## Grafana History (local EST Dec 28; UTC Dec 29)

| Event | EST | UTC | Query A % | Condition C |
|---|---|---|---:|---:|
| Workload start | 22:12:08 | 03:12:08 | — | — |
| Pending | 22:12:46 | 03:12:46 | 37.203447 | 1 |
| Alerting | 22:13:16 | 03:13:16 | 37.154269 | 1 |
| Workload exit 0 | 22:14:12 | 03:14:12 | — | — |
| Normal | 22:14:46 | 03:14:46 | 17.865647 | 0 |

Pending 30s; firing 90s; resolution 34s after exit. The initially open rule page remained visually stale during the test; later refreshed/viewed History and graph confirm successful evaluation and a step-like rise near 37%, then return near 18%. Browser freshness is separate from alert engine health.

## Final verification

```bash
date -u
uptime
free -m
vmstat 1 6
systemctl is-active grafana-server prometheus prometheus-node-exporter
systemctl --failed
```

At 03:15:12 UTC: uptime 2h36m, load 0.22/0.08/0.07; memory total 3915 MiB, used 692 MiB, free 2091 MiB, buff/cache 1353 MiB, available 3223 MiB, swap 0/3914 MiB. Recent vmstat idle 96,94,98,98,93%; si/so 0. All three services active, zero failed units. Grafana rule Normal; Python exit 0.

## Lessons and limitations

Memory availability is a gauge; CPU seconds is a counter requiring rate for utilization. The fixed allocation touched pages to avoid relying on virtual reservation alone; release confirmed by native and API samples and normal exit. No evidence of swapping or sustained load in visible samples. This demonstrates alert lifecycle, not low-memory failure, application latency, notification delivery, or a production threshold recommendation. External notification delivery and acknowledgement/silence still untested; do not mark Experiment 04 complete. Future tests separately approved. Consider timestamped text exports in later experiments to avoid relying on screen recording for exact sample transcription.

[Return to Experiment 04](README.md)
