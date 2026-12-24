# Lab-Admin — Ubuntu preventative maintenance

**Session:** December 23, 2026 (Indiana local time; guest logs use December 24 UTC after local evening)  
**Disposition:** Maintenance, controlled reboot, post-upgrade validation and snapshot complete. Supplemental activity, not a new numbered experiment.

## Engineering record

The existing VirtualBox Ubuntu 24.04.5 LTS guest was maintained within the current release. Lab 03's previous experiments remain unchanged; Lab 04 Experiment 01 (read-only baseline) remains the next planned milestone. See the [SSH hardening record](lab-03-phase-2-experiment-02-ssh-hardening.md) for the original policy tests.

| Check | Observed evidence |
| --- | --- |
| Initial kernel | 6.8.0-149-generic |
| Preflight | 11 GB root and 1.7 GB /boot available; 3.4 GiB memory available; 0 failed units; dpkg audit silent |
| Refresh and simulation | 140 upgrades, 7 new kernel-related packages, 0 removals, 0 not upgraded; 106 standard LTS security updates |
| Installation | Owner confirmed completion |
| Controlled reboot | Successful; Ubuntu 24.04.5 LTS retained |
| Running kernel | 6.8.0-163-generic |
| Secure access | Fresh SSH alias connection using the existing passphrase-protected ED25519 key |
| Failed units | 0 |
| Package integrity | dpkg --audit: no output |
| Outstanding package upgrades | apt list --upgradable: no entries |
| Connectivity | Existing NAT network configuration retained; DHCP, routing, DNS and external IPv4 test operational |
| Network sample | 4 transmitted, 4 received; 0% loss; mean RTT 20.627 ms |
| Post-reboot resources | Root usage 37.3% of 18.53 GB, memory 6%, swap 0% at login |

The original login banner's cached update count was stale. Refreshing indexes exposed the larger actual transaction. No distribution upgrade was performed.

## Recovery checkpoints

Verified in the VirtualBox snapshot manager (local times):

| Snapshot | Time | Purpose |
| --- | --- | --- |
| Lab-Admin-preupgrade-20261223 | 7:01 PM | Pre-maintenance recovery checkpoint |
| Lab-Admin-postupgrade-20261223 | 7:44 PM | Updated, reboot-validated operational checkpoint |

All earlier snapshots remained visible. No restore was performed. Snapshots are not independent off-host backups; loss of the underlying VM disk or snapshot chain could affect recovery.

## Command reference

Run one stage at a time in the appropriate environment.

**Ubuntu — preflight (read-only)**

```bash
hostnamectl
uname -r
df -h
free -h
systemctl --failed
sudo dpkg --audit
apt list --upgradable
```

**Ubuntu — refresh, simulate, install and reboot**

```bash
sudo apt update
sudo apt -s upgrade
sudo apt upgrade
sudo dpkg --audit
sudo reboot
```

Refresh changes the local package index; simulation previews the transaction; upgrade installs the reviewed packages. A reboot disrupts the current SSH connection. Before accepting an upgrade, check the proposed removals, available guest and host disk space, and recovery checkpoint.

**Windows PowerShell — fresh login**

```powershell
ssh labadmin
```

A misspelled alias initially failed to resolve; the correct alias connected immediately. This was not a network fault.

**Ubuntu — post-reboot validation (executed)**

```bash
hostnamectl
uname -r
uptime
systemctl --failed
sudo dpkg --audit
sudo ufw status verbose
ip -br addr
ip route
ping -4 -c 4 google.com
apt list --upgradable
```

**Ubuntu — additional read-only firewall and service review (executed)**

```bash
sudo systemctl status ufw --no-pager
sudo ufw show added
sudo ss -tulnp
```

The firewall initialization service completed successfully, but guest UFW filtering was inactive with no user rules. A successful systemd unit does not establish that packet filtering is enabled. The listening-service review found SSH and expected local DNS/DHCP functions, with no unexpected listener observed. No firewall configuration was changed. The pre-upgrade firewall state was not captured, so the finding cannot be attributed to the package upgrade; existing NAT is not equivalent to guest firewall protection.

A separate security review should verify host-side NAT port-forwarding exposure, appropriate guest firewall policy and effective SSH settings, with console access and a fresh positive login test before closing the current session. Full negative authentication or firewall rejection testing was not repeated during maintenance.

## Plain-English summary

The administrative VM received routine operating-system and security fixes without changing Ubuntu versions. A rehearsal showed what would be installed before work began. The VM restarted, its existing remote login and Internet connection worked, and its package and service checks were clean. Recovery checkpoints were retained before and after the work. The guest firewall observation is tracked separately instead of changing network security during routine patching.

## Disposition

Package maintenance and snapshot creation verified. Firewall review remains a separate follow-up; comprehensive security validation and snapshot restore testing are not claimed. No new experiment, distribution migration or roadmap expansion.

See the [Stryker physical maintenance companion](https://github.com/Execode765/Infrastructure-Deployment-Lifecycle/blob/main/08-maintenance-and-troubleshooting/2026-12-23-stryker-ubuntu-maintenance.md) for the bare-metal endpoint.

*AI-assisted documentation based on human-executed commands, terminal observations and snapshot confirmation. Private recovery data and network identifiers omitted.*
