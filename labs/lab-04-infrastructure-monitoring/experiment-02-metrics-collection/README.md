# Lab 04 — Experiment 02: Metrics Collection

**Status:** Completed — verified within the approved single-VM scope  
**Date:** December 24–25, 2026 (Indiana local time; Ubuntu logs in UTC)  
**Environment:** Ubuntu Server 24.04.5 LTS, kernel 6.8.0-163-generic, VirtualBox; Windows 11 Home host  
**Next experiment:** [Experiment 03 — Dashboard Construction](../experiment-03-dashboard-construction/README.md)

## Objective and outcome

Deploy Node Exporter and Prometheus on the existing Ubuntu VM, control startup and network exposure, validate metrics against native Linux commands, and demonstrate repeated collection and remote access to the expression browser using the existing SSH connection. Grafana is not installed in this experiment.

**Result:** Both services enabled and active, both bound to IPv4 loopback, both scrape targets returned `up=1`, eight samples per target over two minutes, and working PromQL queries via the API and browser. No new VirtualBox port forwards, firewall configuration changes, hardware purchases or storage expansion were required.

## 1. Deployment readiness and recovery

The [Experiment 01 baseline](../experiment-01-baseline/README.md) was used for comparison. Read-only readiness checks were completed before installation:

| Check | Observed result |
|---|---|
| Ubuntu identity (`hostnamectl`) | Ubuntu 24.04.5 LTS, kernel 6.8.0-163-generic, x86-64, Oracle virtualization |
| Windows physical RAM | 66,718,324 KiB visible (~63.63 GiB); 49,083,932 KiB free (~46.81 GiB) |
| Windows processor | Intel Core i9-13980HX; 4 cores and 8 logical processors visible; 5% load at sampling time |
| F: NTFS | 500,104,200,192 bytes total; 481,333,149,696 bytes free (~448.28 GiB) |
| VM allocation | 4096 MB RAM, 2 vCPUs, 100% CPU execution cap, 40 GiB virtual disk |
| Guest capacity | ~11 GiB root filesystem available; 19 GiB unallocated LVM VG (not counted as filesystem availability) |
| Network | NAT; existing host loopback TCP 2222 → guest TCP 22; existing SSH key authentication verified |

Host commands (PowerShell):

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, TotalVisibleMemorySize, FreePhysicalMemory
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, LoadPercentage
Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='F:'" | Select-Object DeviceID, FileSystem, Size, FreeSpace
& "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" list runningvms
& "$env:ProgramFiles\Oracle\VirtualBox\VBoxManage.exe" showvminfo "Local-LLM-Lab03-Ubuntu"
```

VirtualBox's configured guest OS profile reported Ubuntu 24.10; the installed guest is 24.04.5 LTS as independently verified. The effective KVM paravirtualization provider is not a separate KVM hypervisor. The active VDI was snapshot-backed on F:. Host resource readings are point-in-time; the VM uses physical host RAM, not F: drive space, for its assigned memory.

**Approved deployment:** co-locate Node Exporter, Prometheus and (in Experiment 03) Grafana on the VM. Use loopback listeners and authenticated SSH local forwarding. Prometheus scrape/evaluation interval 15 s; time retention 7 days, size retention threshold 1 GB (not a hard filesystem quota; WAL/head and deletion timing can increase actual disk usage). No public web exposure.

**Recovery checkpoint:** `Lab04-Experiment02-PreDeployment`, confirmed in VirtualBox Manager at 9:38 PM local time December 24 while VM was running. Snapshot restoration was not exercised. Preserve config backups; rollback would require explicit approval and may discard changes since the snapshot.

## 2. Package inspection and controlled deployment — Node Exporter

Candidate from Ubuntu Noble repositories: `1.7.0-1ubuntu0.3`. Default simulation proposed 18 new packages; `--no-install-recommends` reduced that to one, omitting optional hardware collectors unnecessary for initial guest OS telemetry.

```bash
apt-cache policy prometheus-node-exporter
apt-get -s install prometheus-node-exporter
apt-get -s --no-install-recommends install prometheus-node-exporter
mkdir -p ~/lab04-package-inspection
cd ~/lab04-package-inspection
apt download prometheus-node-exporter=1.7.0-1ubuntu0.3
dpkg-deb -R prometheus-node-exporter_1.7.0-1ubuntu0.3_amd64.deb extracted
find extracted -name '*.service'
cat extracted/usr/lib/systemd/system/prometheus-node-exporter.service
cat extracted/etc/default/prometheus-node-exporter
cat extracted/DEBIAN/postinst
```

Read-only inspection revealed the service runs as `prometheus`, reads `/etc/default/prometheus-node-exporter`, and is automatically enabled/started by the package maintainer script. Default arguments were empty. To avoid a service starting with a broader listener before configuration, the operator confirmed no existing `/usr/sbin/policy-rc.d`, then temporarily created a narrowly scoped package service-start policy using exclusive creation (`set -C`), mode 0755:

```sh
#!/bin/sh
case "$1" in
    prometheus-node-exporter|prometheus-node-exporter.service) exit 101 ;;
    *) exit 0 ;;
esac
```

Direct tests returned 101 for the exporter and 0 for SSH. This was a temporary installation-control hook, not a firewall or general runtime service restriction. An existing system policy must not be overwritten.

```bash
sudo apt-get install --no-install-recommends prometheus-node-exporter=1.7.0-1ubuntu0.3
systemctl is-enabled prometheus-node-exporter
systemctl is-active prometheus-node-exporter
sudo ss -ltnp 'sport = :9100'
```

Installation succeeded (one package, 14.1 MB additional disk space), auto-start was denied as intended, service enabled but inactive, and no listener present. The operator backed up the default file and edited only the argument line:

```ini
ARGS="--web.listen-address=127.0.0.1:9100"
```

```bash
sudo diff -u /etc/default/prometheus-node-exporter.bak /etc/default/prometheus-node-exporter
sudo rm /usr/sbin/policy-rc.d
ls -l /usr/sbin/policy-rc.d
sudo systemctl start prometheus-node-exporter
systemctl status prometheus-node-exporter --no-pager
sudo ss -ltnp 'sport = :9100'
```

Verified active at 05:49:12 UTC December 25, enabled, PID 2249, ~2.7 MiB at startup; listening only on `127.0.0.1:9100`. Temporary policy absent after removal.

### Native baseline cross-check

```bash
curl -fsS http://127.0.0.1:9100/metrics | grep -E '^node_(memory_Mem(Total|Available)_bytes|load(1|5|15)|cpu_seconds_total.*mode="idle"|filesystem_(size|avail)_bytes.*mountpoint="/")'
free -b
df -B1 /
uptime
```

| Metric | Node Exporter (bytes unless noted) | Native command |
|---|---:|---:|
| Total guest RAM | 4,106,145,792 | 4,106,145,792 |
| Available RAM | 3,669,475,328 | 3,666,935,808 |
| Root filesystem size | 19,896,352,768 | 19,896,352,768 |
| Root filesystem available | 11,415,846,912 | 11,415,846,912 |
| Load (1/5/15 min) | 0 / 0 / 0 | 0.02 / 0.02 / 0.00 |

Available memory differed by ~2.42 MiB between sequential measurements; small timing-dependent variations are expected. CPU idle counters were returned for CPUs 0 and 1; these are cumulative seconds, not instantaneous percentages. The initial `curl ... | head -n 30` returned metrics then curl error 23 when the downstream pipe closed; full filtering succeeded. This was not an exporter outage.

## 3. Package inspection and deployment — Prometheus

Candidate: `2.45.3+ds-2ubuntu0.3`. Default simulation proposed 16 packages; minimal installation proposed 14 (required web UI dependencies retained).

```bash
apt-cache policy prometheus
apt-get -s install prometheus
apt-get -s --no-install-recommends install prometheus
apt download prometheus=2.45.3+ds-2ubuntu0.3
dpkg-deb -R prometheus_2.45.3+ds-2ubuntu0.3_amd64.deb extracted-prometheus
find extracted-prometheus -name '*.service'
cat extracted-prometheus/usr/lib/systemd/system/prometheus.service
cat extracted-prometheus/etc/default/prometheus
cat extracted-prometheus/DEBIAN/postinst
```

The unit runs as `prometheus`, reads `/etc/default/prometheus`, includes systemd hardening settings, and is enabled/started by maintainer scripts. The initial test of the temporary startup policy failed with command not found (exit 1) because the earlier hook had been removed; the operator recreated it with case targets `prometheus|prometheus.service`, tested 101 for Prometheus and 0 for Node Exporter, then installed:

```bash
sudo apt-get install --no-install-recommends prometheus=2.45.3+ds-2ubuntu0.3
systemctl is-enabled prometheus
systemctl is-active prometheus
sudo ss -ltnp 'sport = :9090'
```

14 packages installed, 331 MB additional disk space; auto-start rejected by policy, enabled but inactive, no listener on 9090. Package output reported deferred dbus and unattended-upgrades restarts; no claim that those restarts were subsequently performed. One outstanding upgrade was reported by APT, not investigated in this experiment.

### Configuration troubleshooting (YAML)

Original config saved at `/etc/prometheus/prometheus.yml.bak`. The first manual edit appended new jobs alongside the existing sample configuration, creating inconsistent indentation and duplicate job definitions. Validation failed:

```text
FAILED: parsing YAML file /etc/prometheus/prometheus.yml: yaml: line 27: did not find expected key
```

The service had not been started, so the bad configuration never entered service. Inspection with `sudo cat -n /etc/prometheus/prometheus.yml` exposed the duplicate sections and indentation. The operator replaced the file using a quoted here-document and `sudo tee`, producing this 12-line configuration:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['127.0.0.1:9090']

  - job_name: 'node'
    static_configs:
      - targets: ['127.0.0.1:9100']
```

```bash
cat -n /etc/prometheus/prometheus.yml
sudo -u prometheus promtool check config /etc/prometheus/prometheus.yml
```

Observed: `SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax`. Removing the unused Alertmanager example and duplicate jobs made the scope explicit. Configuration validation is separate from successful startup and scraping.

### Runtime arguments and storage

```bash
prometheus --help 2>&1 | grep -A 2 -E -- '--(config.file|web.listen-address|storage.tsdb.path|storage.tsdb.retention.time|storage.tsdb.retention.size)'
ls -ld /var/lib/prometheus/metrics2
sudo -u prometheus test -w /var/lib/prometheus/metrics2 && echo "Database directory is writable"
sudo cp -a /etc/default/prometheus /etc/default/prometheus.bak
```

Confirmed default listener would be `0.0.0.0:9090`, database directory owned by prometheus and writable. Final `/etc/default/prometheus` argument line:

```ini
ARGS="--config.file=/etc/prometheus/prometheus.yml --web.listen-address=127.0.0.1:9090 --storage.tsdb.path=/var/lib/prometheus/metrics2/ --storage.tsdb.retention.time=7d --storage.tsdb.retention.size=1GB"
```

```bash
sudo diff -u /etc/default/prometheus.bak /etc/default/prometheus
sudo rm /usr/sbin/policy-rc.d
ls -l /usr/sbin/policy-rc.d
sudo systemctl start prometheus
systemctl status prometheus --no-pager -l
sudo ss -ltnp 'sport = :9090 or sport = :9100'
```

Both services verified running and bound to `127.0.0.1` only. Prometheus started at 07:42:17 UTC December 25, PID 3190, ~17.5 MiB initially; WAL replay, TSDB startup, YAML loading and server readiness logged. Both temporary policies were removed.

## 4. Collection and query verification

```bash
curl -fsS http://127.0.0.1:9090/-/ready
curl -fsS -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=up' | python3 -m json.tool
curl -fsS -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=count_over_time(up[2m])' | python3 -m json.tool
curl -fsS -G http://127.0.0.1:9090/api/v1/query --data-urlencode 'query=node_memory_MemAvailable_bytes / 1024^3' | python3 -m json.tool
```

| Test | Observed |
|---|---|
| Readiness endpoint | Prometheus Server is Ready. |
| `up{job="prometheus"}` | 1 |
| `up{job="node"}` | 1 |
| `count_over_time(up[2m])` | 8 samples for each job |
| `node_memory_MemAvailable_bytes / 1024^3` | 3.3768577575683594 GiB |

Eight samples per target over two minutes are consistent with the configured 15-second interval; this establishes repeated time-series collection rather than a single successful request. `up` indicates scrape success, not complete system/application health. No claim of long-duration retention testing or historical persistence across a restart.

## 5. Resource overhead

```bash
free -m
uptime
df -hT /
systemctl show prometheus prometheus-node-exporter --property=Id,MemoryCurrent,CPUUsageNSec,TasksCurrent
sudo du -sh /var/lib/prometheus/metrics2/
```

| Guest metric | Pre-deployment baseline | Post-deployment at 07:52 UTC |
|---|---:|---:|
| Total RAM (MiB) | 3915 | 3915 |
| Used RAM (MiB) | 396 | 462 |
| Available RAM (MiB) | 3519 | 3453 |
| Buff/cache (MiB) | 305 | 1205 |
| Swap used (MiB) | 0 | 0 |
| Load averages | 0.00 / 0.00 / 0.00 | 0.00 / 0.00 / 0.00 |
| Root filesystem usage | 40% | 43% |
| Root available (rounded) | 11 GiB | 11 GiB |

Prometheus `MemoryCurrent=24686592` (~23.54 MiB), Node Exporter `8683520` (~8.28 MiB), combined ~31.82 MiB in the observed service cgroups. Tasks 8 and 5 respectively. Cumulative CPU times 1,107,034,000 and 4,090,575,000 ns reflect different elapsed service lifetimes and cannot be directly compared as utilization percentages. Database directory: 456 KiB. No observed saturation; these are idle snapshots, not a sustained load benchmark. Disk delta also includes package downloads/extractions and other activity, not only the TSDB.

## 6. Secure browser access over existing SSH tunnel

Guest-side effective policy checked without changes:

```bash
sudo sshd -T -C user=labadmin,host=localhost,addr=10.0.2.2 | grep -E '^(allowtcpforwarding|disableforwarding|permitopen)'
```

Observed `allowtcpforwarding yes`, `disableforwarding no`, `permitopen any`. From a separate Windows PowerShell session, using the existing authenticated `labadmin` SSH alias:

```powershell
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:9090:127.0.0.1:9090 labadmin
```

While the tunnel remains connected, open `http://127.0.0.1:9090/graph` on Windows (classic expression browser also accessible). Local listener is Windows loopback; remote destination is Ubuntu loopback. `-N` requests no remote shell; `-L` defines local forwarding; the flag requests failure on unsuccessful forwarding setup. Ctrl+C in the tunnel session closes it; Prometheus continues collecting on the VM independently.

Browser screenshots verified:
- `up`: two time series, both value 1 (Prometheus and Node Exporter).
- `node_memory_MemAvailable_bytes / 1024^3`: one series, value 3.3760948181152344 GiB.
- Console output matched the API query behavior. Graph/history display was not required for the collection gate.

No new NAT forwards, SSH server settings, or guest firewall changes were applied. Loopback binding limits network exposure but does not authenticate local processes; this is the single-VM lab design, not a production security review. A dedicated tunnel alias was discussed but not configured or tested. Browser evidence is transcribed here; screenshots are not published.

## 7. Learning and verification checklist

- [x] Host and guest readiness assessed; placement and pre-deployment snapshot approved.
- [x] Package dependencies and automatic service-start behavior inspected.
- [x] Node Exporter installed and raw metrics compared with native commands.
- [x] Prometheus YAML troubleshooting resolved and syntax validated before start.
- [x] Loopback listeners, readiness, two healthy scrape targets and repeated collection verified.
- [x] Resource overhead checked and SSH-forwarded expression browser verified.
- [x] Documentation recorded, including issues, scope and limitations.

The operator performed the commands manually. The expression browser uses PromQL to query recorded time-series metrics, rather than executing commands such as `free` or `df` remotely. Grafana will consume those same Prometheus results, not replace metric collection. The distinction between cumulative counters, current gauges, raw bytes and GiB conversions will inform dashboard design.

## Resume here

Experiment 02 completed within scope. Before Experiment 03, review the documentation and confirm approval for Grafana deployment, package/source inspection, safe startup and loopback-only access. Recheck resource headroom; dedicated SSH tunnel alias and Grafana port forwarding are proposed, not implemented. No alerting, Windows telemetry, physical nodes, GPU monitoring, or Ollama telemetry was deployed in this experiment.

[Back to Lab 04 roadmap](../README.md)
