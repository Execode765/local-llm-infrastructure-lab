# Resource Test 01 — Controlled CPU workload and telemetry reconciliation

**Status:** Passed within the bounded VM scope; workload detection, automatic termination and recovery verified. CPU alert configuration/testing remains pending.  
**Date:** December 27, 2026 EST (December 28 UTC for guest commands).  
**Learning collaboration:** Kelli Love (EXEcode765), hands-on operator and approval authority; ChatGPT, AI-assisted engineering tutor and documentation collaborator.

## Objective and safeguards

Measure the response to one CPU worker in a two-vCPU Ubuntu guest, compare Linux native samples with Prometheus/Grafana, and verify recovery. No additional package, elevated privilege, network exposure, file-writing workload or physical-node changes. The foreground process was time-limited, with a forced termination safeguard and manual Ctrl+C available. Host CPU guardrails (average below 60%, no sustained readings above 80%) were conservative lab choices, not universal thresholds.

## Pre-test assessment (executed)

Windows PowerShell:

```powershell
Get-Date
Get-CimInstance Win32_Processor |
    Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, LoadPercentage
Get-CimInstance Win32_OperatingSystem |
    Select-Object @{
        Name='TotalRAM_GiB'
        Expression={[math]::Round($_.TotalVisibleMemorySize / 1MB, 2)}
    }, @{
        Name='AvailableRAM_GiB'
        Expression={[math]::Round($_.FreePhysicalMemory / 1MB, 2)}
    }
Get-PSDrive F | Select-Object Name, Used, Free
Get-Counter '\Processor(_Total)\% Processor Time' `
    -SampleInterval 2 -MaxSamples 5
```

Guest:

```bash
date
uptime
nproc
free -m
df -hT /
vmstat 1 6
systemctl is-active grafana-server prometheus prometheus-node-exporter
systemctl --failed
```

| Resource | Observed |
|---|---|
| Windows CPU | 4 cores / 8 logical processors, initial 41% snapshot |
| Windows follow-up | 18.0766, 9.5549, 10.9254, 26.2761, 0.9530%; mean 13.1572% |
| Windows RAM | 63.63 GiB total; 38.86 GiB free physical memory as reported by CIM |
| Windows F: | 30,883,930,112 bytes used; 469,220,270,080 bytes free (~437 GiB) |
| Guest | 2 vCPUs, uptime 26h19m; 3915 MiB RAM, 3209 MiB available; zero swap |
| Guest root | ext4 19G, 12G used, 5.9G free, 67% |
| Services | 3 active, zero failed systemd units |

## Workload command (executed)

```bash
date
timeout --kill-after=5s 120s yes > /dev/null
echo "Workload exit code: $?"
date
```

Start 2026-12-28 02:12:56 UTC; end 02:14:59 UTC (123 seconds between displayed timestamps, 120 seconds configured); exit 124 consistent with timeout. The output sink avoids file growth. One worker was expected to contribute up to approximately 50 percentage points in a two-vCPU guest, subject to scheduling and measurement windows.

Second SSH session: `date; uptime; vmstat 1 6` at 02:14:02 UTC. Post-test repeated the commands, memory check and service checks. Final verification:

```bash
date
uptime
pgrep -ax yes || echo "No yes workloads remaining"
vmstat 1 6
systemctl --failed
```

## Operational evaluation

| Observation | Before (01:27:33 UTC) | During (02:14:02 UTC) | Immediately after (02:15:00 UTC) | Final (02:32:32 UTC) |
|---|---:|---:|---:|---:|
| Native non-idle sample mean | 3.4% | 19.0% | 1.8% | 2.2% |
| Native non-idle samples | 3,6,4,2,2 | 21,1,36,20,17 | 3,3,1,1,1 | 3,1,4,2,1 |
| Load average (1/5/15 min) | 0.10/0.13/0.11 | 4.31/1.75/0.79 | 6.07/2.92/1.27 | 0.03/0.17/0.49 |
| Available memory | 3209 MiB | not measured directly | 3205 MiB | not measured |
| Swap | 0 | 0 | 0 | 0 |
| Failed units | 0 | not sampled | 0 | 0 |

Exclude first vmstat CPU report (since boot), then compute 100 minus idle for remaining reports; non-idle can include I/O wait and steal, not exclusively compute. The during-workload samples showed one report with 22 runnable and 2 blocked tasks; the source of that transient activity is not proven. Load average is not CPU percentage and does not instantly return to baseline after work ends. The final pgrep check printed "No yes workloads remaining"; final load and CPU settled. All three monitoring services confirmed active immediately after the workload. No host CPU measurement during the workload, so no claim about peak host utilization.

Grafana screenshot: Last 15 minutes, refresh 5s, approximately 8–10% pre-test baseline, rising to approximately 25% in the visible portion; right-hand settings obscured the rest of the graph. A complete dashboard recovery curve was not captured; native recovery verified. Native sampling times and Grafana rate windows are not identical.

## Historical PromQL window comparison — executed

Both requests evaluated the exact same target and timestamp, 2026-12-28T02:14:45Z (21:14:45 EST Dec 27), epoch 1798424085.

```bash
curl -fsS -G http://127.0.0.1:9090/api/v1/query \
  --data-urlencode 'query=100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{job="node",mode="idle"}[1m])))' \
  --data-urlencode 'time=2026-12-28T02:14:45Z' \
  | python3 -m json.tool

curl -fsS -G http://127.0.0.1:9090/api/v1/query \
  --data-urlencode 'query=100 * (1 - avg by(instance) (rate(node_cpu_seconds_total{job="node",mode="idle"}[5m])))' \
  --data-urlencode 'time=2026-12-28T02:14:45Z' \
  | python3 -m json.tool
```

| Window | Result (instance 127.0.0.1:9100) |
|---|---:|
| 1 minute | 51.54720925621851% |
| 5 minutes | 25.604589832791124% |

Difference: 25.942619423427386 percentage points. The shorter window returned a figure consistent with one busy vCPU; the longer window includes preceding idle time. Both are valid for their window. The native five-second sample average of 19% was collected earlier and is not synchronized with this retrospective evaluation. The evidence does not establish why every native reading was lower.

## Conclusion and next gate

Resource Test 01 passed: bounded workload, increased native/Grafana CPU activity, historical query comparison, automatic timeout, no lingering yes workload, healthy final native load and zero failed units. No claim of exact synchronized CPU agreement, complete Grafana recovery curve, host workload measurements or production saturation threshold. Next: configure and preview a lab-only Grafana CPU alert with a short rate window, then verify its behavior in a separately approved bounded test. Memory testing, acknowledgement/silencing and external delivery remain unverified. Recheck headroom before any additional load.

[Experiment 04](README.md) · [PromQL study guide](../promql-reference.md)
