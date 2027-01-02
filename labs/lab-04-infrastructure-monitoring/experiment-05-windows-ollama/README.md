# Lab 04 — Experiment 05: Windows & Local LLM Monitoring

**Status:** Windows infrastructure monitoring completed and documented within approved scope; final VM checkpoint and post-capture health verified.  
**Execution:** 2027-01-01 EST (some guest logs are UTC).  
**Last verified checkpoint:** 2027-01-01 20:14:53 EST (2027-01-02 01:14:53 UTC) — final snapshot captured; three guest monitoring services active, zero failed units and three Prometheus targets UP.

## Objective and scope

Extend the existing VM-hosted Prometheus/Grafana stack to observe the Windows laptop, without replacing the Linux dashboard or introducing a paid service, additional hardware, or LAN-facing listeners. Evaluate Ollama connectivity separately from inference telemetry. All commands and GUI actions were performed by the operator, with AI-assisted planning, troubleshooting and documentation.

## Step 5.1 — Readiness, installation and metrics integration

### Baseline

- ASUS ROG Windows laptop: Intel i9-13980HX (4 cores / 8 logical processors visible to Windows), RTX 4070 laptop GPU (8,188 MiB reported VRAM), 63.63 GiB visible RAM, 42.26 GiB available; Ollama 0.40.26 with two local 4B models and none loaded.
- Ubuntu Server 24.04.5 VM: 2 vCPUs, 3,915 MiB RAM, ~3,110 MiB available, zero swap used, ~6.1 GiB root filesystem available; three monitoring services active; zero failed systemd units.
- Windows host endpoint `127.0.0.1:11434/api/version` and guest NAT endpoint `10.0.2.2:11434/api/version` both returned Ollama version 0.40.26. This establishes connectivity only, not Prometheus inference metrics or GPU collection.
- Existing Prometheus targets: `prometheus` and `node`, each UP. No Windows exporter installed before the change.

### Package verification and deployment

Windows Exporter v0.32.3 amd64 MSI obtained from the project release via GitHub API. Published digest matched calculated SHA-256:

```text
C620C62106B13BB857A1418AF7F0A876095B10C4F0562412AD7D6C32C8A6673E
```

Authenticode returned `UnknownError` because the certificate chain terminated in an untrusted root. The signer subject, thumbprint and exact certificate bytes matched the release-tagged project signing certificate. This corroborates the package identity but does not establish a trusted Windows certificate chain; no trust-store modification was required.

Initial silent installation returned MSI 1603. Event 11925 / Error 1925 and verbose installer logs identified insufficient privilege for machine-wide installation. No service, installation directory, listener or exporter firewall rule was observed after that attempt. A fresh elevated PowerShell session, package hash recheck and retry returned exit code 0. Preserve the initial and retry installer logs locally.

Approved collector set: `cpu,memory,logical_disk,physical_disk,net,os,system`. MSI arguments included `LISTEN_ADDR=127.0.0.1`, `LISTEN_PORT=9182`, `REMOVE=FirewallException`, `ENABLED_COLLECTORS=...`, quiet mode, no restart and verbose logging. The resulting service ran automatically as LocalSystem, PID 23236, bound to loopback only; no matching exporter firewall exception was observed.

```powershell
Get-Service -Name windows_exporter
Get-CimInstance Win32_Service -Filter "Name='windows_exporter'"
Get-NetTCPConnection -State Listen -LocalPort 9182
Get-NetFirewallRule -DisplayName '*windows_exporter*' -ErrorAction SilentlyContinue
(Invoke-WebRequest -Uri 'http://127.0.0.1:9182/metrics' -UseBasicParsing).StatusCode
```

Host HTTP result: 200. Guest NAT connectivity confirmed with no new firewall rule or forwarding configuration required:

```bash
curl --noproxy '*' -fsS --max-time 15 \
  http://10.0.2.2:9182/metrics -o /tmp/lab04-windows-metrics.txt
wc -l /tmp/lab04-windows-metrics.txt
grep -E '^windows_exporter_(build_info|collector_success)' /tmp/lab04-windows-metrics.txt
```

Observed 816 lines, build version 0.32.3, and all seven collector-success values equal to 1. NAT access to host loopback was verified in this environment; it must not be assumed for unrelated hypervisors or network configurations.

### Prometheus change control

Active configuration file confirmed via `/api/v1/status/flags`. Original `/etc/prometheus/prometheus.yml` copied with metadata into a dated backup (`.bak-20270101-071337`) and candidate file; all three SHA-256 hashes initially matched. Appended only the following job to the candidate:

```yaml
  - job_name: 'windows'
    static_configs:
      - targets: ['10.0.2.2:9182']
```

Validated the diff and ran `sudo -u prometheus promtool check config "$CANDIDATE"`. Verified the original still matched the backup before atomically replacing the live configuration with the candidate in the same directory. Validated live file and ran `sudo systemctl reload prometheus` (SIGHUP via the service unit). Journal confirmed completed loading at 07:16:17 UTC; PID 688 and active-enter timestamp unchanged, zero failed units. Existing 15-second scrape/evaluation intervals unchanged. Reload metric 1; successful reload timestamp independently queried.

```bash
curl -fsS -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=up'
curl -fsS -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=windows_exporter_collector_success{job="windows"}'
```

| Job | Target | Post-reload verification |
|---|---|---|
| prometheus | 127.0.0.1:9090 | 1 |
| node | 127.0.0.1:9100 | 1 |
| windows | 10.0.2.2:9182 | 1 |

All seven Windows collectors returned 1 from Prometheus. Metric inventory confirmed CPU time counters (40 series), physical RAM available/total, logical disk free/size/read/write, network bytes received/sent, system boot timestamp and other OS/system metrics. Rollback procedure if needed: validate the preserved backup, restore it to the configuration path, reload and verify original two targets; rollback was not required or executed.

Intermediate snapshot `Lab04-Experiment05-PostPrometheusIntegration` verified in VirtualBox at 02:46 EST on January 1. It covers guest state, not the Windows host service or external drive exports; restore was not tested.

## Step 5.2 — Windows infrastructure dashboard

Created a separate `EXECode765 Windows Infrastructure Overview` dashboard, built and tested nine panels individually, saved and starred it. Default display range Last 30 minutes; 30-second refresh; three-by-three layout matching the Linux overview. The temporary L: model-vault drive was deliberately excluded from dashboard disk utilization and disk I/O (C: and F: only); this is a display/query scope decision, not exporter-side filtering.

| Panel | PromQL / metric | Validation |
|---|---|---|
| Exporter status | `up{job="windows"}` | UP |
| CPU utilization | `100 * (1 - avg(rate(windows_cpu_time_seconds_total{job="windows",mode="idle"}[5m])))` | Compared with native Processor % Processor Time samples; rolling window differs |
| Available memory | `windows_memory_available_bytes{job="windows"}` | Grafana 42.27 GiB vs native 42.28 GiB |
| Memory utilization | `100 * (1 - windows_memory_available_bytes{job="windows"} / windows_memory_physical_total_bytes{job="windows"})` | Native 33.96%, chart near 34% |
| C: utilization | `100 * (1 - windows_logical_disk_free_bytes{job="windows",volume="C:"} / windows_logical_disk_size_bytes{job="windows",volume="C:"})` | Both 28.22% |
| F: utilization | Same expression, `volume="F:"` | Both 7.95% |
| System uptime | `time() - windows_system_boot_time_timestamp{job="windows"}` (seconds converted/displayed as days) | Both 3.85 days |
| Disk throughput | `sum(rate(windows_logical_disk_read_bytes_total{job="windows",volume=~"C:\|F:"}[1m]))` and corresponding write counter | C:/F: native read/write activity confirmed; B/s, KiB/s, MiB/s |
| Network throughput | `rate(windows_net_bytes_received_total{job="windows"}[1m])` and sent counter | Realtek Ethernet traffic, Intel Wi-Fi zero; per-NIC RX/TX legends |

Disk and network graph rates were compared against five-second Windows counter samples; functional behavior agreed, not an exact time-aligned numerical reconciliation. Native examples: `Get-Counter` for CPU, memory available bytes, logical disk read/write and network RX/TX; `Get-CimInstance Win32_OperatingSystem` and `Win32_LogicalDisk` supplied capacity and boot time. At 16:19:50 EST, native Ethernet RX ~4.72 KiB/s and TX ~1.47 KiB/s, Wi-Fi zero. No portable JSON import was tested.

Troubleshooting and lessons:
- A query preview required explicitly running the query.
- A fixed dashboard time range ending in the future produced No data in instant panels; restoring Last 30 minutes returned live data. No exporter restart was required.
- Throughput units corrected to bytes/sec (IEC), not bytes.
- Display name / custom legend clarified metric meaning without changing expressions.

## Step 5.3 — Final operational health and portability

Verification at approximately 16:32 EST (21:32 UTC), January 1:

| Verification | Result |
|---|---|
| Windows Exporter | Running, Automatic; 127.0.0.1:9182 |
| Ollama | Listening on 127.0.0.1:11434, no models loaded |
| Grafana / Prometheus / Node Exporter | All active; loopback ports 3000 / 9090 / 9100 |
| Prometheus targets | 3/3 UP |
| Windows collectors | 7/7 successful |
| Failed Linux systemd units | 0 |
| VM uptime | 3 days 20h 52m |
| VM available RAM / swap | 3,056 MiB / 0 used |
| VM load (1/5/15 min) | 0.10 / 0.13 / 0.10 |
| VM root filesystem | 66% used, 6.1 GiB available (df); inode use 13% |
| Dashboard status | Both custom nine-panel dashboards populated |
| Linux labels | CPU and memory legends standardized to Linux CPU / Linux Memory |

### Dashboard recovery artifacts

Preserved prior Export 1; created Export 2 on the external F: drive under `Grafana Export Files`. Windows v1.0, revised Linux v1.1, and Node Exporter Full v1.0 (local export version) each saved in Classic portable (share with another instance enabled) and Native V2 (instance-specific) JSON. Linux Native V2 pre-change checkpoint also saved. Seven files were nonempty and parsed successfully in Windows PowerShell 5.1. A SHA-256 manifest was written to `Lab04-Grafana-Export02-SHA256-Manifest.csv` and all seven recomputed hashes matched after rereading it.

| Export | Bytes | SHA-256 |
|---|---:|---|
| Linux Classic v1.1 | 23438 | `2FA517AE4B8ADE66402567C29C6631F2A4951139A67E52A801B2E1127521C4E6` |
| Windows Classic v1.0 | 22756 | `68807329319F22D3045132FBCE3D57D02F55289ED36CF920A164B626627CBC4D` |
| Node Exporter Full Classic | 508340 | `FD43E2527E6A2EBDE0E8B4F104433545C164488D516C4FB7CF2CDCC6C40C57D3` |
| Linux Native V2 v1.1 | 38395 | `59D5FDE8400E9E9AADF812440068BDB0E6ABFA9EDAF1E4A4B943EEE1488DD512` |
| Windows Native V2 v1.0 | 36975 | `BCD04F4C26482DAAE9D469F7A8032FCE3CCD88CF61E2991021DFE941DED073B2` |
| Node Exporter Full Native V2 | 757305 | `A816F2592E1DCB0F155B357CA66B158A214B48BBA1573C2F3914EB6BE16D9421` |
| Linux pre-change | 38300 | `A5230CFD706228A8EBF8AFB14A4FF8E561F3723003A557163302C5138F2459B9` |

Interactive PowerShell parsed a standalone `else` as a command after the successful `if` block. Manifest creation had already succeeded; no rerun or deletion was needed. Final independent verification returned `True 7`. These checks establish readability and consistency against the manifest, not a restore test, authenticity proof or a backup of Grafana's full database or Prometheus history. The JSON files/manifest remain on local storage; actual exports were not supplied for repository publication.

## Result, limitations and resume point

Windows monitoring is operational and its approved acceptance criteria are met. Ollama API connectivity and idle state verified, but dedicated inference latency/token throughput, GPU metrics, workload comparison and physical rack monitoring were **not implemented or tested**. The conditional broader telemetry objectives are deferred; no claims of completion for them. Existing Linux alert rules retain local-only configuration; no permanent external delivery was added. No new paid service or hardware was necessary.

## Final VirtualBox checkpoint and post-capture verification

- VM: Local-LLM-Lab03-Ubuntu.
- Snapshot: `Lab04-Final-PostInfrastructureMonitoringValidation`.
- Captured January 1, 2027 at 20:12 EST (January 2, 01:12 UTC to minute precision), confirmed by VirtualBox Manager screenshot; VM displayed Running.
- Post-capture check at 20:14:53 EST (January 2, 01:14:53 UTC):

```bash
date -u
systemctl is-active grafana-server prometheus prometheus-node-exporter
systemctl --failed
curl -fsS -G http://127.0.0.1:9090/api/v1/query \
  --data-urlencode 'query=up' | python3 -m json.tool
```

| Check | Observed |
|---|---|
| Grafana, Prometheus, Node Exporter | active / active / active |
| Failed systemd units | 0 |
| Windows exporter scrape (10.0.2.2:9182) | up=1 |
| Prometheus self-scrape (127.0.0.1:9090) | up=1 |
| Node Exporter scrape (127.0.0.1:9100) | up=1 |

The post-capture check confirms service and scrape continuity at that checkpoint; the seven Windows collector-success values were verified earlier at final operational acceptance, not separately rechecked after capture. Snapshot creation was verified, not snapshot restoration. The snapshot covers guest state only, not host Windows configuration or external-drive files.

**Closeout:** Lab 04 is complete within approved scope. See [future rack monitoring concept](../future-rack-monitoring-architecture.md) for proposed extension; this is not deployment authorization. No further work is required for the approved lab.

[Back to Lab 04 roadmap](../README.md)
