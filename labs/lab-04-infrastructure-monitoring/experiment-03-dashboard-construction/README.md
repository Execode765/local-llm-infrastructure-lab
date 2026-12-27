# Lab 04 — Experiment 03: Dashboard Construction

**Status:** Completed within approved VM scope — Grafana deployed, nine hand-built panels verified, native baseline qualitatively reconciled, dashboard persistence confirmed by operator, exports reviewed, recovery checkpoint created.  
**Last verified checkpoint:** December 26, 2026 (Indiana local time; guest logs use UTC).  
**Learning collaboration:** Kelli Love (EXEcode765), project owner and hands-on operator, with ChatGPT as an AI-assisted engineering tutor and documentation collaborator. The operator approves changes, executes commands, performs GUI actions and reports evidence; ChatGPT assists with planning, interpretation, troubleshooting and documentation. No claim of unaided execution or autonomous AI administration.

## Objective

Deploy Grafana, connect Prometheus, compare an existing Linux dashboard with a hand-built dashboard for CPU, RAM, disk, network, uptime and target availability. Preserve reproducible procedures and explanations that can be adapted to other environments.

## Deployment checkpoint — executed and observed

### 1. Readiness and recovery

Existing Ubuntu 24.04.5 LTS VirtualBox VM, 2 vCPUs, 4 GiB assigned RAM, 40 GiB virtual disk, SSH key access. Read-only checks: `hostnamectl`, `uptime`, `free -m`, `df -hT /`, `systemctl is-active prometheus prometheus-node-exporter`, `systemctl --failed`, socket inventory and Prometheus API `up`. Both monitoring services active after guest boot, both scrape targets 1, zero failed units, port 3000 unused, 3449 MiB available RAM, zero swap, 11 GiB root availability. Historical persistence across restart not verified.

Approved Grafana OSS on the existing Ubuntu VM, loopback-only access, existing SSH tunnel. Screenshots confirm `Lab04-Experiment03-PreDeployment` (5:25 PM) and `Lab04-Post Grafana Install` (8:37 PM) on December 25; restore not exercised. No new NAT rules, firewall changes or resource expansion.

### 2. Vendor repository trust and package inspection

Initial `apt-cache policy grafana grafana-enterprise` returned no packages; existing Grafana sources not found; `/etc/apt/keyrings` existed and was empty; curl, wget and GPG available. Official references: [Grafana APT repository](https://apt.grafana.com/) and [Debian/Ubuntu installation](https://grafana.com/docs/grafana/latest/setup-grafana/installation/debian/).

```bash
cd ~/lab04-package-inspection
curl -fsSL https://apt.grafana.com/gpg.key -o grafana-signing-key.asc
gpg --show-keys --with-fingerprint grafana-signing-key.asc
sudo install -m 0644 grafana-signing-key.asc /etc/apt/keyrings/grafana.asc
sha256sum grafana-signing-key.asc /etc/apt/keyrings/grafana.asc
echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
cat /etc/apt/sources.list.d/grafana.list
sudo apt-get update
apt-cache policy grafana grafana-enterprise
```

Key fingerprint matched the vendor-published `B53AE77BADB630A683046005963FA27710458545`; RSA 3072, created 2023-08-24, expires 2027-08-22 at inspection. Copied key hash identical, root-owned mode 0644; APT update succeeded without reported errors. Scoped trust applies to the Grafana repository. Recheck current official fingerprints/expiry when reproducing, rather than assuming these are permanent.

Both editions had candidate 13.4.1; OSS chosen. Metadata: amd64, AGPLv3, dependency adduser (satisfied), download 410,418,444 bytes, installed size 1,404,663 KiB. Standard and minimal simulations each proposed only Grafana, no upgrades/removals.

```bash
apt-cache show grafana=13.4.1 | head -n 40
apt-get -s install grafana=13.4.1
apt-get -s --no-install-recommends install grafana=13.4.1
apt download grafana=13.4.1
sha256sum grafana_13.4.1_amd64.deb
dpkg-deb -R grafana_13.4.1_amd64.deb extracted-grafana
du -sh extracted-grafana
find extracted-grafana -name '*.service'
cat extracted-grafana/DEBIAN/postinst
cat extracted-grafana/DEBIAN/prerm
cat extracted-grafana/usr/lib/systemd/system/grafana-server.service
cat extracted-grafana/etc/default/grafana-server
sed -n '/^\[server\]/,/^\[/p' extracted-grafana/usr/share/grafana/conf/defaults.ini
sed -n '/^\[server\]/,/^\[/p' extracted-grafana/usr/share/grafana/conf/sample.ini
```

Observed SHA-256 matched authenticated metadata: `df7525dc6bb7b971cc2fda58c25b9ad1823daf71954e8c2f2a57f1b2c1529850`. Initial hash command used upstream filename rather than APT's local filename and failed with file not found; corrected without re-downloading. Extracted package ~1.4 GiB. Postinst creates grafana user/group, data/log directories and configuration from sample.ini; initial install explicitly does not start the service. Upgrade behavior differs; prerm stops/disables on removal. Unit runs as grafana with systemd hardening settings. No temporary policy-rc.d required for this inspected fresh install.

### 3. Controlled installation and configuration

```bash
df -hT /
apt-get -s --no-install-recommends install ./grafana_13.4.1_amd64.deb
sudo apt-get install --no-install-recommends ./grafana_13.4.1_amd64.deb
dpkg-query -W grafana
systemctl is-enabled grafana-server
systemctl is-active grafana-server
sudo ss -ltnp 'sport = :3000'
sudo ls -l /etc/grafana/
getent passwd grafana
sudo cp -a --no-clobber /etc/grafana/grafana.ini /etc/grafana/grafana.ini.bak
sudo nano /etc/grafana/grafana.ini
sudo diff -u /etc/grafana/grafana.ini.bak /etc/grafana/grafana.ini
```

Local-path installation unexpectedly fetched the same repository package again (410 MB); installation succeeded, one package, version 13.4.1, service disabled/inactive, no listener. Service account UID 111, shell /bin/false. Backup created despite cp warning about non-portable no-clobber behavior (future GNU cp alternative suggested: --update=none; not tested in this session). Only the following two settings in the existing server section were uncommented/edited, with leading whitespace corrected and diff verified:

```ini
[server]
http_addr = 127.0.0.1
http_port = 3000
```

```bash
sudo -u grafana test -r /etc/grafana/grafana.ini && echo "Configuration is readable"
sudo -u grafana test -w /var/lib/grafana && echo "Data directory is writable"
sudo systemctl daemon-reload
sudo systemctl start grafana-server
systemctl status grafana-server --no-pager -l
sudo ss -ltnp 'sport = :3000'
curl -fsS http://127.0.0.1:3000/api/health | python3 -m json.tool
sudo ss -ltnp 'sport = :3000 or sport = :9090 or sport = :9100'
sudo systemctl enable grafana-server
systemctl is-enabled grafana-server prometheus prometheus-node-exporter
systemctl is-active grafana-server prometheus prometheus-node-exporter
systemctl --failed
```

Startup logged database migrations; first listener inspection was empty, subsequent health endpoint reported database ok/version 13.4.1, repeat socket inspection found all three loopback listeners (3000, 9090, 9100). All enabled and active, zero failed units. Grafana boot after restart not yet tested. Service state is not equivalent to application readiness.

### 4. Post-installation resource checks

```bash
free -m
uptime
df -hT /
systemctl show grafana-server prometheus prometheus-node-exporter --property=Id,MemoryCurrent,CPUUsageNSec,TasksCurrent
```

| Observation | Before | After |
|---|---:|---:|
| Available RAM (MiB) | 3449 | 3188 |
| Used RAM (MiB) | 466 | 727 |
| Swap used | 0 | 0 |
| Root filesystem used | 43% | 67% |
| Root available (rounded) | 11 GiB | 6.0 GiB |
| Load (1 min) | 0.14 | 0.01 |

Service cgroup memory after deployment: Grafana 309506048 bytes (~295.2 MiB), Prometheus 81043456 (~77.3 MiB), Node Exporter 23728128 (~22.6 MiB), ~395.1 MiB combined. Point-in-time, not sustained benchmark. Disk delta includes package downloads/extraction and other data. No allocation changes; monitor disk headroom.

### 5. Browser access and data source

In Windows PowerShell, separate tunnel session:

```powershell
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:3000:127.0.0.1:3000 labadmin
```

Browser at `http://127.0.0.1:3000`; Grafana home screen confirmed. Default credential change recommended immediately; do not publish secrets (password-change completion not independently confirmed). The connection settings were verified in the recording and screenshot; Data source name prometheus (default), URL `http://127.0.0.1:9090`, no authentication (local lab only), scrape interval 15s, Prometheus type and version 2.45.x, low cache. Save & test: "Successfully queried the Prometheus API."

Explore query results:
- `up`: two series (jobs prometheus and node), both 1.
- `node_memory_MemAvailable_bytes / 1024^3`: approximately 3.08 GiB in recorded graph.
- `100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)`: approximately 19.3% observed, based on available RAM.

### 6. Community dashboard

Imported [Node Exporter Full (ID 1860)](https://grafana.com/grafana/dashboards/1860-node-exporter-full/) as **Lab04 - Node Exporter Full**, using data source prometheus, job node, nodename lab03-ubuntu and instance 127.0.0.1:9100. Recordings show one-hour history, 30-second refresh and populated CPU, memory, filesystem, network and disk I/O/pressure panels; observed swap 0%, root FS 67.8%, RAM used 20.9%, 2 vCPUs, root size ~19 GiB, uptime ~5.9 hours. Figures are approximate point-in-time readings, not simultaneous native-command comparisons. Optional collectors and physical sensors are not assumed available. Do not enable more collectors merely to eliminate no-data panels. Source dashboard attribution retained; user-built dashboard will be exported separately.

## Custom dashboard checkpoint — December 26, 2026
Operator-built **EXEcode765 Infrastructure Overview**. Screenshots/recordings confirm two Stat panels (Node Exporter Status and Prometheus Status), both green UP; Instant, Prometheus data source, value mappings and UNKNOWN fallback configured. CPU Utilization Time series panel uses `100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{job="node",mode="idle"}[5m])))`, Range query, Percent (0-100), and displayed 0–100% scale. Initial accidental value mappings for Unit/Min/Max produced incorrect axis labels; corrected using Standard options. Rough visual CPU estimates: 10–12% through much of the displayed six-hour interval, peak near 40%. Subsequent recordings show all nine custom panels with live data; dashboard was initially observed in edit mode; operator subsequently confirmed save/reopen persistence at final checkpoint.

| Panel | Visualization | Query mode and metric/interpretation | Display settings |
|---|---|---|---|
| Prometheus Status | Stat | Instant, `up{job="prometheus"}` | 1 UP green, 0 Down red; unknown fallback |
| Node Exporter Status | Stat | Instant, `up{job="node"}` | Same status mappings |
| CPU Utilization | Time series | Range, non-idle fraction via rate over 5m | Percent 0–100 |
| Memory Utilization | Time series | Range, 100 × (1 − available/total) | Percent 0–100 |
| Available Memory | Stat | Instant, available bytes / 1024^3 | GiB |
| Root Filesystem Utilization | Gauge | Instant, 100 × (1 − available/size), mountpoint / | Percent 0–100, absolute thresholds 75 yellow/90 red |
| System Uptime | Stat | Instant, time() − boot time | Duration (seconds input) |
| System Load Average | Time series | Range, node_load1, node_load5, node_load15 | 1-, 5-, 15-minute legends; nonnegative load |
| Network Throughput | Time series | Range, receive and transmit bytes counters via rate over 5m; enp0s3 | B/s, Receive (RX) and Transmit (TX) legends |

Final recording shows last 30 minutes and 30-second refresh; Prometheus scrape interval 15s. [Operational evaluation](operational-evaluation.md) preserves the native commands, comparison chart, CPU and network calculations, and timing/definition limitations. Native verification shows three active services, zero failed units, 3221 MiB available memory, 67% df utilization, 1:41 uptime, 0.16/0.12/0.10 load and zero NIC errors/drops. Follow-up native CPU mean 4.6% non-idle (five one-second reports); nominal network RX/TX 472/319.73 B/s. These support qualitative consistency with Grafana, not synchronized numerical equivalence. [PromQL study guide](../promql-reference.md) holds exact expressions and [concepts explained](../../../concepts-explained/06-infrastructure-monitoring-explained.md) provides plain-English context.

## Dashboard export and static configuration review — December 26, 2026

Operator exported two files to the Windows F: drive (Grafana Export Files folder). Both passed PowerShell ConvertFrom-Json and had SHA-256 fingerprints recorded. The portable file was uploaded and independently matched in size and hash; the native file was not uploaded or independently inspected.

| Original export | Model | Bytes | SHA-256 |
|---|---|---:|---|
| EXEcode765-Infrastructure-Overview-v1.0-native.json | V2 Resource | 38300 | a5230cfd706228a8ebf8afb14a4ff8e561f3723003a557163302c5138f2459b9 |
| EXEcode765-Infrastructure-Overview-v1.0-portable.json | Classic, share with another instance | 23359 | 363c59363aa2522ac13983cdf2407a4bc2960273e5914d37f01dcfb80303db1c |

Executed on Windows PowerShell:

```powershell
Get-ChildItem "F:\Grafana Export Files" -Filter *.json
Get-ChildItem "F:\Grafana Export Files" -Filter *.json |
    Get-FileHash -Algorithm SHA256
Get-ChildItem "F:\Grafana Export Files" -Filter *.json |
    ForEach-Object {
        try {
            $null = Get-Content -LiteralPath $_.FullName -Raw |
                ConvertFrom-Json -ErrorAction Stop
            Write-Host "$($_.Name): VALID JSON" -ForegroundColor Green
        }
        catch {
            Write-Host "$($_.Name): INVALID JSON" -ForegroundColor Red
        }
    }
```

Portable export inspection: all nine panels and **12** PromQL expressions (seven single-query panels, one three-query panel, one two-query panel), schemaVersion 42, Grafana 13.4.1, refresh 30s, range now-30m to now, status value mappings, root gauge thresholds 75/90, and query labels/units preserved. No credentials, keys, tokens, or private URLs observed in the inspected file. One stale Node Exporter legend override contained a loopback instance label; the Prometheus status panel lacked an explicit data source reference.

The [reviewed Classic JSON](dashboards/EXEcode765-Infrastructure-Overview-v1.0-portable-reviewed.json) is a derived repository copy, not the byte-identical original. Changes: explicitly bind Prometheus Status and its query to the existing `${DS_PROMETHEUS}` input; remove the stale instance-specific Node Exporter series-visibility override (empty properties); omit source dashboard UID and reset version to 0 to avoid carrying the original identity into a new installation. No panel titles, queries, grid positions, units or thresholds changed. Reviewed copy parsed successfully, 23088 bytes, SHA-256 `d7d78b341299faf25e8890340516f06696e281ece9d59548c3725591fd8a7194`. Original files unchanged.

For future authorized import, use a separate test folder/name, choose the intended Prometheus data source, avoid overwriting an existing dashboard, and confirm each panel populates before relying on it. Network queries still filter device enp0s3, and queries depend on job labels node/prometheus and root mountpoint /. Discover the destination environment's labels and interface names and adapt as needed. Multiple-node selection is not implemented. Classic export is intended for portability, not guaranteed cross-version compatibility. Actual import/reconstruction has **not** been tested. JSON contains configuration rather than historical samples or service credentials. Keep a second backup on another physical medium when available; the current copies share the VM's storage drive.

## Completion gate and next action

- [x] Deployment readiness, recovery snapshot, repository trust and package integrity.
- [x] Controlled installation, loopback bind, health, resource measurements and boot enablement.
- [x] SSH browser access, Prometheus data source and Explore query verification.
- [x] Existing community dashboard imported and populated.
- [x] Hand-build EXEcode765 Infrastructure Overview (nine panels observed).
- [x] Native baseline and qualitative dashboard reconciliation documented, including units, timing limitations and CPU/network counter arithmetic.
- [x] Save, exit edit mode and reopen to verify dashboard persistence and settings (operator confirmation).
- [x] Export both dashboard models, record sizes/hashes and validate JSON; static review and repository copy of Classic export complete (import not tested).
- [x] Create and verify final recovery snapshot (VirtualBox Manager screenshot).

## Final recovery checkpoint — December 26, 2026

Operator confirmed dashboard save/reopen persistence and supplied a VirtualBox Manager screenshot showing the running VM **Local-LLM-Lab03-Ubuntu** and new snapshot **Lab04-Experiment03-PostDeployment**, taken December 26, 2026 at 9:46 PM EST (December 27 02:46 UTC, minute precision). Snapshot tree shows the new checkpoint following Lab04-Post Grafana Install, with the current state beneath it. Snapshot creation is verified; restore not exercised. The host-side JSON exports are separate files outside the VM snapshot.

**Closure:** Experiment 03 completed within its approved VM scope. Export and static review complete; cross-instance import, snapshot restore, historical persistence across reboot and exact synchronized CPU/network comparison not tested. Failure-state and alert testing belong to [Experiment 04](../experiment-04-alerts-troubleshooting/README.md), not started. No scope expansion or physical-node changes authorized.

**Next action:** Review Experiment 04 plan and perform a read-only host/VM readiness check before any separately approved alert configuration or controlled failure test.

[Back to Lab 04 roadmap](../README.md)
