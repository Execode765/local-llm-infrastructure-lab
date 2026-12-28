# Incident 01 — Controlled Node Exporter interruption and recovery

**Date:** December 27, 2026 (Indiana local time; terminal timestamps below UTC)  
**Status:** Controlled interruption, detection and recovery verified; external notification and acknowledgement not tested.  
**Scope:** Existing Ubuntu VirtualBox guest only.  
**Learning collaboration:** Kelli Love (EXEcode765), hands-on operator and approval authority; ChatGPT, AI-assisted engineering tutor and documentation collaborator.

## Objective and safeguards

Prove that a stopped exporter is detected by Prometheus and Grafana without interrupting SSH, Prometheus or Grafana. Operator approved stopping only Node Exporter. A three-minute automatic restart was armed and verified **before** stopping the service. No public listener, additional package, external notification recipient or physical node was introduced. A telemetry gap was expected.

## Grafana-managed rule (configured and observed)

| Setting | Value |
|---|---|
| Rule | NodeExporterDown |
| Folder / evaluation group | EXEcode765 Infrastructure / Infrastructure-Health |
| Data source / query type | prometheus / Instant |
| PromQL | `up{job="node"}` |
| Condition | Below 1 |
| Evaluation interval / pending period | 30s / 1m |
| Keep firing | 0s |
| No data / execution error | No Data / Error |
| Missing series evaluations to resolve | Default 2 |
| Labels | severity=warning; environment=lab; component=node-exporter |
| Contact point | Lab04-Local-Only |
| Summary | Node Exporter scrape failure detected. |

The local alert state is not proof of notification delivery. External notifications were not tested. Prometheus-managed rule and external Alertmanager lists were empty at readiness; Grafana manages this rule separately.

## Executed commands and observations

Healthy pre-check, repeated during/after the interruption as appropriate:

```bash
date
systemctl is-active grafana-server prometheus prometheus-node-exporter
systemctl --failed
sudo ss -ltnp 'sport = :3000 or sport = :9090 or sport = :9100'
curl -fsS -G http://127.0.0.1:9090/api/v1/query \
  --data-urlencode 'query=up' | python3 -m json.tool
```

Approved bounded interruption (do not rerun without fresh approval and a healthy pre-check):

```bash
sudo systemd-run \
  --unit=lab04-node-exporter-recovery \
  --on-active=3min \
  --timer-property=AccuracySec=1s \
  /usr/bin/systemctl start prometheus-node-exporter.service &&
systemctl is-active lab04-node-exporter-recovery.timer &&
systemctl list-timers --all lab04-node-exporter-recovery.timer &&
date &&
sudo systemctl stop prometheus-node-exporter.service
```

Recovery journal checked:

```bash
sudo journalctl -u lab04-node-exporter-recovery.service --no-pager -n 30
sudo journalctl -u prometheus-node-exporter --since "2026-12-27 23:25:00" --no-pager
```

Manual rollback if the timer fails (reference only; automatic recovery succeeded):

```bash
sudo systemctl start prometheus-node-exporter.service
```

## Operational evaluation

| Check | Before | During | After |
|---|---|---|---|
| systemctl is-active (exporter) | active | inactive | active |
| systemctl --failed | 0 units | 0 units | 0 units |
| Port 9100 | 127.0.0.1 LISTEN | absent | 127.0.0.1 LISTEN |
| Prometheus self-scrape | 1 | 1 | 1 |
| Node scrape `up` | 1 | 0 | 1 |
| Grafana dashboard | UP | Down | UP |
| Grafana alert | Normal | Firing/Alerting observed | Normal confirmed |
| Grafana and Prometheus | active | active | active |

### Timeline (UTC, except final UI confirmation)

- 23:13:18: all three services active, zero failed units; API returned both targets 1.
- 23:25:59: restart timer active, scheduled for 23:28:59; approved stop initiated.
- 23:26:13: exporter inactive and port 9100 absent, Grafana/Prometheus still active; next API query returned node 0 and Prometheus 1.
- During interruption: operator observed alert firing and dashboard Down after refresh. Pending state was not independently captured; exact transition time not established.
- 23:28:47: exporter still inactive and zero failed units.
- 23:29:00: recovery service started and deactivated successfully according to journal; subsequent API query returned both targets 1.
- 23:56:03: final terminal checks showed all three services active, no failed units and all three listeners on loopback.
- Approximately 18:57 EST: dashboard showed both statuses green UP.
- Approximately 19:07 EST: Grafana alert list showed green Normal; operator confirmed. Exact alert resolution time was not recorded.

## Interpretation and limits

Root cause was intentionally stopping Node Exporter, not host failure or a Prometheus outage. A cleanly stopped systemd service can be inactive without being failed. Prometheus generates the `up` metric from scrape success; an unsuccessful scrape of a configured target is zero, while absent series and query errors are distinct. Grafana evaluates the rule on its own schedule, so scrape, evaluation, pending duration and UI refresh are separate. CPU spikes visible near the interruption do not establish causation; rate windows and missing samples can affect plots.

Verified: recovery timer, target loss, alert firing, target recovery, dashboard recovery, final Normal, isolation of remaining services. Not verified: acknowledgement/silence behavior, external notification delivery, precise state transition latency, total monitoring-host failure, separate resource/load test or multi-node behavior. No claim of full Experiment 04 completion.

## Follow-up

Preserve this record and continue the remaining approved lab objectives separately. Recheck host resource headroom and obtain approval before a bounded resource/load test. Migration to stationary physical infrastructure may be evaluated after hardware commissioning, but is not authorized or executed here.

[Experiment 04](README.md) · [PromQL study guide](../promql-reference.md)
