# Lab 04 — Experiment 01: Baseline Assessment & Monitoring Fundamentals

**Date:** December 24, 2026 (read-only baseline); readiness addendum December 25, 2026  
**Status:** Completed — initial guest baseline December 24; readiness gate resolved December 25.  
**Environment:** Existing Ubuntu Server VirtualBox VM (`lab03-ubuntu`) on the ASUS ROG Strix Windows host; previously documented Ubuntu 24.04.5 LTS and SSH hardening (not revalidated in this session).  
**Scope:** Read-only diagnostics. No configuration changes, package installations, storage expansion, or monitoring deployment.

## Objective

Measure pre-deployment guest resources, network connectivity, system load, service state, and socket availability. Establish repeatable measurements for comparison after monitoring services are introduced. Distinguish provisioned capacity from actual demand.

## Procedure and evidence

Commands were executed manually by the operator in the existing Ubuntu shell. The measurements below are transcribed from the actual terminal outputs during the session; they are point-in-time observations, not simulated results.

### 1. Network and connectivity

| Command | Observed result |
|---|---|
| `ip -br addr` | Loopback present; `enp0s3` UP; IPv4 `10.0.2.15/24`; IPv6 addresses present |
| `ip route` | Default via `10.0.2.2`, DHCP, metric 100; local subnet `10.0.2.0/24`; routes to `75.75.75.75` and `75.75.76.76` via gateway |
| `ping -c 4 10.0.2.2` | 4/4 replies, 0% loss; min/avg/max RTT 0.499/0.759/1.242 ms |
| `ping -c 4 1.1.1.1` | 4/4 replies, 0% loss; min/avg/max RTT 18.273/21.657/25.231 ms |
| `resolvectl query ubuntu.com` | Three IPv4 and three IPv6 records returned via DNS on `enp0s3` in 121.5 ms; reported unauthenticated and not acquired via local or encrypted transport |

Gateway, external IPv4 reachability, and DNS resolution were tested independently. DNS resolution of IPv6 records does not establish IPv6 reachability. The DHCP routes alone do not prove which upstream DNS resolver handled the query. NAT topology is consistent with the prior documented VirtualBox configuration; host-side forwarding was not re-inspected.

### 2. Filesystem and LVM capacity

`df -hT`:

| Mount | Filesystem | Size | Used | Available | Utilization |
|---|---|---:|---:|---:|---:|
| / | ext4 | 19G | 7.0G | 11G | 40% |
| /boot | ext4 | 2.0G | 201M | 1.6G | 11% |

Additional tmpfs mounts are memory-backed, not persistent disk capacity. Sizes are as displayed by the command (binary human-readable units).

`lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS`:

```text
sda                         40G disk
├─sda1                       1M part
├─sda2                       2G part ext4        /boot
└─sda3                      38G part LVM2_member
  └─ubuntu--vg-ubuntu--lv   19G lvm  ext4        /
sr0                       1024M rom
```

`sudo vgs`:

```text
VG        #PV #LV #SN Attr   VSize   VFree
ubuntu-vg   1   1   0 wz--n- <38.00g 19.00g
```

19 GiB of unallocated VG capacity is verified; this is not current filesystem free space. No resize or expansion was performed. The root filesystem's approximately 11 GiB available is the relevant immediate disk budget; metrics retention must be bounded and verified.

### 3. Memory and swap

`free -h` displayed 3.8 GiB total, 396 MiB used, 3.4 GiB free, 305 MiB buff/cache, 3.4 GiB available, and zero swap used. To investigate the identical rounded free/available values, the operator ran `free -m`:

```text
               total        used        free      shared  buff/cache   available
Mem:            3915         396        3430           1         305        3519
Swap:           3914           0        3914
```

Available exceeded free by 89 MiB; the human-readable output rounded away that difference. Available memory estimates the capacity usable without swapping and accounts for reclaimability and kernel reserves. About 89.9% of reported RAM was available. The VM uses host RAM, not its virtual disk, for provisioned memory; swap is disk-backed.

### 4. CPU inventory and system demand

`lscpu`: x86_64; reported Intel Core i9-13980HX; 2 online vCPUs (0,1); 1 virtual socket, 2 cores/socket, 1 thread/core; one NUMA node; AVX2 present; full virtualization; reported hypervisor vendor KVM. This vendor string is consistent with a KVM-compatible paravirtualization interface; it does not independently identify the host hypervisor. Virtual CPU topology does not establish dedicated physical cores.

`uptime`: 1 hour 14 minutes, one user, load averages 0.00 / 0.00 / 0.00.

`top -b -n 1` (22:08:25 guest-displayed time, timezone not checked):

| Metric | Measured |
|---|---:|
| Uptime | 1 h 18 min |
| Load averages (1/5/15 min) | 0.08 / 0.02 / 0.01 |
| Tasks | 114 total; 1 running; 113 sleeping; 0 stopped; 0 zombie |
| CPU idle | 95.5% |
| CPU software interrupts | 4.5% |
| CPU user/system/nice/I/O wait/hardware interrupt/steal | 0.0% each |
| RAM total / free / used / buff-cache | 3915.9 / 3403.4 / 421.4 / 307.4 MiB |
| Available RAM | 3494.5 MiB (~89.2%) |
| Swap total / used | 3915.0 / 0.0 MiB |

`top` itself was the listed running task. The sample provides no observed CPU or memory saturation; it is not a sustained benchmark. Linux load includes runnable and uninterruptible tasks, not CPU percentage.

### 5. Services, sockets and firewall

`systemctl --failed`: `0 loaded units listed.` No failed systemd units at inspection time; not a test of every application's health.

`sudo ss -tulnp`:

| Protocol | Local binding | Process |
|---|---|---|
| TCP and UDP | 127.0.0.53:53 and 127.0.0.54:53 | systemd-resolved |
| UDP | 10.0.2.15:68 | systemd-networkd (DHCP) |
| TCP | 0.0.0.0:22 and [::]:22 | sshd/systemd |

No listener was observed on TCP 3000 (Grafana), 9090 (Prometheus), or 9100 (Node Exporter). This is a point-in-time conflict check, not external reachability or authorization to expose ports.

`sudo ufw status verbose`: `Status: inactive`. Other firewall mechanisms and host-side access controls were not assessed. This observation is not an endorsement of disabling firewalls. No firewall or SSH changes made.

## Verification and resource budget (initial December 24 checkpoint)

- Guest network, filesystem/LVM inventory, CPU allocation, memory/swap, idle demand, failed-unit check, socket inventory and UFW status observed and recorded.
- Baseline suggests sufficient guest headroom for a lightweight, bounded monitoring experiment: 2 vCPUs, ~3.4 GiB available RAM at idle, ~11 GiB currently available on root. No capacity upgrade demonstrated necessary.
- 19 GiB unallocated VG storage is a future option only; not counted as usable root filesystem space.
- Proposed candidate: Node Exporter on the Ubuntu guest, with Prometheus and Grafana placement to be decided after Windows host capacity and VM allocation checks. No deployment or retention setting has been approved or tested.
- Host CPU/RAM availability and host drive free space were not measured in this session. The roadmap's planned `hostnamectl` output was also not captured. Guest release/kernel and current SSH authentication policy were not independently revalidated. Full deployment authorization therefore remains pending.
- No software installed, no config changed, no public dashboard exposure, and no workload or monitoring overhead test conducted.

## Operational lessons

- Isolate interface, route, gateway, external IP and DNS tests to locate failures by dependency.
- Distinguish virtual disk size, LVM allocation, filesystem availability and memory; discover existing capacity before expanding.
- Prefer available memory over free memory alone for interpreting Linux memory pressure and use precise units when rounding obscures differences.
- Compare load to available vCPUs; assess I/O wait, steal and swap trends rather than interpreting an isolated idle sample as a guarantee.
- Inventory ports and current security posture before deployment; binding and reachability are separate questions.

## Readiness gate addendum — December 25, 2026

The subsequent read-only checks confirmed guest identity (Ubuntu 24.04.5 LTS, kernel 6.8.0-163-generic), Windows host memory (~63.63 GiB visible, ~46.81 GiB free), host CPU (4 cores/8 logical processors visible, 5% load), F: drive (~448.28 GiB free), and VM allocation (4096 MB RAM, two vCPUs, NAT, existing SSH forwarding). The operator approved co-locating all three monitoring components on the VM, with loopback-only access, a 15-second scrape interval and bounded Prometheus retention (7 days and 1 GB size threshold, not a hard quota). The pre-deployment snapshot was created and verified. These observations resolve the pending readiness gate described in the original baseline above; no baseline measurements were overwritten.

**Next:** [Experiment 02 — Metrics Collection](../experiment-02-metrics-collection/README.md) has since been completed and verified. For current status, see the [Lab 04 roadmap](../README.md).
