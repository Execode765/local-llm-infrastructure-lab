# Incident 02 — Controlled CPU alert and recovery

**Status:** Passed within VM scope — trigger, pending period, alerting and automatic resolution independently confirmed.  
**Date:** December 28, 2026 EST (December 29 UTC in terminal).  
**Learning collaboration:** Kelli Love (EXEcode765), hands-on operator and approval authority; ChatGPT, AI-assisted engineering tutor and documentation collaborator.

## Objective and prerequisites

Verify resource-based alert detection, distinguish frontend display from backend evaluation, and correlate historical time-series values with actual alert history. One approved bounded CPU worker, no privileged commands or service interruption. Lab-only 30% threshold, not a production recommendation.

Post-restart pre-check (01:42:42 UTC): guest uptime 1h03m, load 0.27/0.24/0.21, 3239 MiB available RAM, no swap, root 67% used / 5.9G free. Native non-idle mean 3.0% (five interval samples), monitoring services active and zero failed units. Both Prometheus targets returned 1. Windows five two-second CPU readings 12.6328, 7.6897, 22.3497, 0, 9.8735%; mean 10.51%; CIM free physical memory 44.68 GiB. Operator explicitly confirmed saved rule Normal and approved the two-minute test.

## Alert configuration verified

| Setting | Value |
|---|---|
| Name | Lab04CPUUtilizationTest |
| Folder / group | EXEcode765 Infrastructure / Infrastructure-Health |
| Data source | prometheus |
| Query | Instant, one-minute CPU non-idle rate by instance |
| Condition | Above 30 |
| Evaluation / pending | 30s / 30s |
| Keep firing | 0s |
| Labels | component=cpu; environment=lab; severity=warning |
| Contact point | Lab04-Local-Only |
| No data | NoData observed; error behavior not independently exercised |

Initial preview 9.24444%, condition Normal. Component corrected from node-exporter to cpu; History shows Normal (Updated) for the old label at 20:53:40 EST, not a workload event.

## Commands executed

```powershell
Get-Counter '\Processor(_Total)\% Processor Time' `
    -SampleInterval 2 -MaxSamples 5
Get-CimInstance Win32_OperatingSystem |
    Select-Object @{
        Name='AvailableRAM_GiB'
        Expression={[math]::Round($_.FreePhysicalMemory / 1MB, 2)}
    }
```

```bash
date
uptime
free -m
df -hT /
vmstat 1 6
systemctl is-active grafana-server prometheus prometheus-node-exporter
systemctl --failed
curl -fsS -G http://127.0.0.1:9090/api/v1/query \
  --data-urlencode 'query=up' | python3 -m json.tool

# Approved workload
date
timeout --kill-after=5s 120s yes > /dev/null
echo "Workload exit code: $?"
date

# Current CPU query (executed after workload ended)
curl -fsS -G http://127.0.0.1:9090/api/v1/query \
  --data-urlencode 'query=100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{job="node",mode="idle"}[1m])))' \
  | python3 -m json.tool

# Post-workload
date
uptime
pgrep -ax yes || echo "No yes workloads remaining"
vmstat 1 6
free -m
systemctl is-active grafana-server prometheus prometheus-node-exporter
systemctl --failed
```

## Verified alert lifecycle

| EST Dec 28 | UTC Dec 29 | Event | Query A / threshold C |
|---|---|---|---|
| 21:06:42 | 02:06:42 | Workload started | — |
| 21:07:10 | 02:07:10 | Pending | 31.222222 / 1 |
| 21:07:40 | 02:07:40 | Alerting | 54.266667 / 1 |
| 21:08:48 | 02:08:48 | Workload ended, exit 124 | — |
| 21:09:40 | 02:09:40 | Normal | 10.822646 / 0 |

126 seconds between displayed terminal timestamps (120 seconds configured). Pending began 28 seconds after start; alerting 58 seconds after start. Pending lasted 30 seconds, Alerting lasted 120 seconds, Normal was recorded 52 seconds after workload ended. These are observed timestamps, not guaranteed future latencies. Evidence: operator recording and Grafana History screenshot. During-workload native sample was not captured; vmstat and current API query in recording were after timeout.

## Troubleshooting: stale page versus underlying alert evaluation

The sampled screen recording displayed Normal and an old graph from approximately 20:45–20:53 EST during the 21:06–21:09 test. This initially made the result look unsuccessful. Rather than rerun the workload, the operator retrieved historical data and refreshed Grafana History. Actual recorded Pending, Alerting and Normal states established successful backend evaluation; the old display was not evidence of alert failure. Exact frontend refresh mechanism not diagnosed.

Executed historical query:

```bash
curl -fsS -G http://127.0.0.1:9090/api/v1/query_range \
  --data-urlencode 'query=100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{job="node",mode="idle"}[1m])))' \
  --data-urlencode 'start=2026-12-29T02:06:00Z' \
  --data-urlencode 'end=2026-12-29T02:10:30Z' \
  --data-urlencode 'step=15s' |
python3 -m json.tool
```

Prometheus returned success, matrix, instance 127.0.0.1:9100. Numeric threshold comparison below is derived from returned data; it is not Grafana's actual state at those timestamps.

| UTC Dec 29 | CPU non-idle percent | Above 30 |
|---|---:|---|
| 02:06:00 | 10.422222222222356 | false |
| 02:06:15 | 10.474624477823246 | false |
| 02:06:30 | 10.298301769361684 | false |
| 02:06:45 | 9.888888888888491 | false |
| 02:07:00 | 16.451813655761715 | false |
| 02:07:15 | 31.22222222222264 | true |
| 02:07:30 | 46.08888888888942 | true |
| 02:07:45 | 54.26666666666684 | true |
| 02:08:00 | 54.29999999999988 | true |
| 02:08:15 | 54.37072260243565 | true |
| 02:08:30 | 68.5442066057861 | true |
| 02:08:45 | 52.47074122236608 | true |
| 02:09:00 | 51.28535561134894 | true |
| 02:09:15 | 44.24282721606658 | true |
| 02:09:30 | 23.210214318285814 | false |
| 02:09:45 | 10.822645535574594 | false |
| 02:10:00 | 11.093819475322842 | false |
| 02:10:15 | 11.024199462233252 | false |
| 02:10:30 | 10.955555555556218 | false |

Peak **sampled** CPU 68.5442% at 02:08:30 UTC; nine consecutive query evaluations above 30 from 02:07:15 to 02:09:15. These discrete samples do not establish the exact continuous threshold-crossing times. Grafana evaluates on its own 30s cadence, distinct from 15s query steps and the 15s scrape interval. CPU non-idle is not isolated workload CPU consumption; peak cause not independently attributed.

## Recovery evidence

At 02:09:53 UTC, load 2.86/1.62/0.72, no remaining yes processes, native CPU non-idle interval samples 4,7,3,1,2% (mean 3.4%, excluding since-boot report), 3242 MiB available RAM, zero swap, three services active, zero failed units. Load averages retain earlier activity; further decay not measured yet. Post-workload direct API returned 10.822645535574605%. Final historical sample 10.9556%, and refreshed rule Normal. External delivery and silencing/acknowledgement not verified. No synchronized native during-load comparison, no claim of host peak CPU, no public exposure or physical-node changes.

## Conclusion and next gate

CPU alert test passed. Recheck guest/host headroom and load average after recovery before proposing the bounded memory exercise; obtain approval before additional load. Silencing/acknowledgement and external delivery remain unverified. Experiment 04 remains in progress.

[Experiment 04](README.md) · [CPU resource test](resource-test-01-cpu.md) · [PromQL reference](../promql-reference.md)
