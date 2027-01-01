# Incident 04 — Controlled alert notification lifecycle

**Status:** Passed within the approved local VM scope. Executed December 31, 2026 EST (December 31–January 1 UTC). Final operational checkpoint and recovery snapshot verified December 31, 2026.

**Learning collaboration:** Kelli Love (EXEcode765), project owner and hands-on operator; ChatGPT, AI-assisted engineering tutor and documentation collaborator.

## Objective and safeguards

Validate notification delivery, repeat timing, rule-specific maintenance silencing, continued evaluation, resumption after expiration, and automatic recovery notification using a synthetic alert rather than another infrastructure outage. Keep all three existing rules and services intact. Use the existing Ubuntu guest, Python 3.12.3 standard library, loopback only, no package installation or external notification destination. The temporary receiver ran in a foreground SSH terminal and could be stopped with Ctrl+C. Operator approved the webhook approach and subsequent removal of temporary components.

## Read-only readiness

At 22:26:42 UTC Dec 31: uptime 2d 21h 47m, load 0.23/0.13/0.10, 3915 MiB RAM (3091 available), zero swap used, root ext4 66% used (6.1G available), inode use 13%, all three monitoring services active, zero failed units. Prometheus and node targets both returned up=1. Prometheus metrics2 allocated size 172M, Grafana data 671M, journal usage 284.3M. These are sampled observations, not growth projections. Endpoint port 8085 was checked before deployment.

## Local receiver and connectivity

The operator ran a temporary Python HTTPServer bound to 127.0.0.1:8085 using BaseHTTPRequestHandler. The receiver accepted POST /webhook only, required a positive Content-Length no greater than 1 MiB, parsed JSON, printed UTC receipt time and payload, and returned HTTP 200 with OK on success. Invalid path or JSON returned an error. This is an unauthenticated local test receiver, not a hardened production notification service.

Commands executed (receiver process was started separately in foreground):

```bash
python3 --version
sudo ss -ltnp 'sport = :8085'
curl -i --max-time 5 -X POST http://127.0.0.1:8085/webhook \
  -H 'Content-Type: application/json' \
  -d '{"event":"Lab04WebhookConnectivityTest","status":"success","source":"manual-curl"}'
```

Listener verified as Python PID 15706 on loopback. Manual curl returned HTTP 200 at 23:13:25 UTC; the receiver printed the submitted JSON. Grafana built-in contact test delivered a firing TestAlert at 23:26:15 UTC, HTTP 200. Neither was proof of a real evaluated alert, which was tested separately.

## Synthetic alert configuration

| Field | Verified setting |
|---|---|
| Rule | Lab04SilenceValidationTest |
| Folder | EXEcode765 Infrastructure |
| Evaluation group | Infrastructure-Health |
| Query A (initial) | `vector(1)`, instant |
| Threshold C | A above 0 |
| Evaluation interval | 30s |
| Pending period | 30s |
| Keep firing for | 0s |
| Labels | component=synthetic, environment=lab, severity=warning |
| Contact point | Lab04-Webhook-Test (Webhook) |
| Destination | http://127.0.0.1:8085/webhook |
| Group wait / group interval / repeat interval | 10s / 30s / 1m |
| Resolved messages | Enabled (Disable resolved message unchecked before recovery test) |

The three existing rules remained routed to Lab04-Local-Only, with no delivery integration. The original synthetic alert began at 23:53:40 UTC; actual evaluated firing notifications were observed at 23:53:52 and 23:54:52 UTC, HTTP 200. Original alert instance fingerprint: bbfc7b2ec84afa59.

## Scheduled silence and resumption

Rule-specific silence matched the rule UID, exact alert name and synthetic/lab/warning labels; the creation preview showed one affected instance. Window: 19:40–19:45 EST Dec 31 (00:40–00:45 UTC Jan 1), duration 5m. Grafana subsequently showed the saved record as Expired, with zero currently silenced alerts. The expiration is not itself proof of delivery suppression.

| Evidence | Local EST Dec 31 | UTC Jan 1 |
|---|---|---|
| Last observed pre-window webhook | 19:39:53 | 00:39:53 |
| Scheduled silence start | 19:40:00 | 00:40:00 |
| Scheduled silence end | 19:45:00 | 00:45:00 |
| Earliest observed post-window webhook | 19:46:57 | 00:46:57 |
| Subsequent webhook | 19:47:57.664 | 00:47:57.664 |
| Subsequent webhook | 19:48:57.671 | 00:48:57.671 |
| Subsequent webhook | 19:49:57.683 | 00:49:57.683 |

The last three receipts average about 60.01s apart. Their original start time and fingerprint match the original synthetic firing episode. Screen recording samples show the alert remained displayed as Firing during the maintenance window; the receiver still showed 00:39:53 at approximately 19:41 local and later displayed 00:46:57. The recording is not a complete machine-readable receiver log, so absence of every possible intra-window delivery is not independently proven. Taken together with the scheduled/expired record and successful post-window deliveries, the evidence supports the controlled silence and resumption result. The earliest observed post-window receipt was 117s after scheduled expiration, not necessarily the first actual receipt.

## Controlled recovery notification

The operator confirmed resolved messages enabled and replaced only the temporary rule query with a time-dependent condition. The following shell commands were executed:

```bash
RECOVERY_TIME=$(date -u -d '+8 minutes' +%s)
date -u
echo "Scheduled recovery time:"
date -u -d "@$RECOVERY_TIME"
echo "PromQL expression:"
echo "vector(time() < bool $RECOVERY_TIME)"
```

Generated at 00:58:48 UTC Jan 1. Cutoff 01:06:48 UTC (20:06:48 EST Dec 31). Exact executed query:

```promql
vector(time() < bool 1798765608)
```

The bool comparison returns 1 before cutoff and 0 afterward; vector provides a single unlabeled sample. Instant query and threshold above 0 retained. Preview returned A=1, C=1. Saving the query reset the existing instance; a fresh firing episode was then observed. No additional rule edit or infrastructure interruption was needed to cause recovery.

### Grafana History observations

| State | EST Dec 31 | UTC Jan 1 | A | C |
|---|---|---|---|---|
| Normal (Updated) | 20:02:30 | 01:02:30 | — | — |
| Pending | 20:02:43 | 01:02:43 | 1 | 1 |
| Alerting | 20:03:12 | 01:03:12 | 1 | 1 |
| Normal | 20:07:12 | 01:07:12 | 0 | 0 |

### Receiver evidence (selected actual evaluated notifications)

| Field | Firing | Resolved |
|---|---|---|
| Receipt (UTC Jan 1) | 01:06:58.120155 | 01:07:28.206011 |
| Alert start (UTC) | 01:03:10 | 01:03:10 |
| Alert end (UTC) | Unset sentinel | 01:07:10 |
| Status (group and alert) | firing | resolved |
| State | alerting | ok |
| A / C | 1 / 1 | 0 / 0 |
| Fingerprint | bbfc7b2ec84afa59 | bbfc7b2ec84afa59 |
| HTTP response | 200 | 200 |

The matching start time and fingerprint identify the same fresh firing episode. Payload-defined firing duration: 240s; cutoff to payload end: 22s; payload end to receipt: 18.206s; cutoff to receipt: 40.206s. Grafana History displays Alerting and Normal two seconds later than corresponding payload start/end; timestamps from the two components are preserved separately. The late firing receipt at 01:06:58 preceded the next recovery evaluation. The timings are consistent with the configured evaluation and notification intervals, not a latency SLA.

## Operational review and cleanup

At 01:24:43 UTC Jan 1: uptime 3d 45m, load 0.09/0.18/0.20, 3061 MiB available from 3915 MiB (78.2%), zero swap used, root ext4 66% used with 6.1G available, inode use 13%, three services active, zero failed units, both targets up=1. Compared with session readiness, available memory was 30 MiB lower; filesystem/inode percentage unchanged. No significant residual pressure apparent in sampled measures.

After preserving alert history and receiver evidence, operator approved deleting only the synthetic rule and its temporary contact point, stopping the temporary receiver, retaining the expired silence without recreating it, and preserving all original monitoring configuration. Post-cleanup commands:

```bash
date
systemctl is-active grafana-server prometheus prometheus-node-exporter
systemctl --failed
sudo ss -ltnp 'sport = :3000 or sport = :9090 or sport = :9100 or sport = :8085'
curl -fsS -G http://127.0.0.1:9090/api/v1/query \
  --data-urlencode 'query=up' | python3 -m json.tool
```

At 01:30:37 UTC Jan 1: all three services active, zero failed units; loopback ports 3000/9090/9100 present with same observed PIDs (835/688/687); port 8085 absent from listening socket output. Both Prometheus targets returned 1. Grafana screenshots show three original rules Normal, synthetic rule absent from active rules, Infrastructure-Health group retained, and two original contact points (empty and Lab04-Local-Only) retained without integrations. The temporary receiver is no longer listening; its graceful terminal exit was not separately captured. There was no evidence of a monitoring restart during cleanup.

Final dashboard screenshot about 20:33 EST Dec 31: all nine panels populated, both status panels UP, available memory 3.01 GiB, root utilization 67.11%, uptime 3.04 days, CPU/memory/load/network series visible; 30-minute range, 30s refresh. Native and dashboard filesystem percentages use potentially different accounting and sample times and are not asserted identical.

VirtualBox screenshot confirms snapshot **Lab04-Experiment04-PostAlertingValidation**, captured Dec 31 at 20:34 EST (Jan 1 01:34 UTC), guest Running. Snapshot restoration not tested; a snapshot is not an independently verified backup.

## Lessons and limitations

- Alert evaluation and notification delivery are distinct. A silence does not resolve a firing condition; expiration permits subsequent notifications.
- Synthetic conditions safely exercise the notification path without another service interruption or resource workload.
- A rule update can reset the alert instance; validate a fresh firing episode and a subsequent actual condition recovery. A fixed boolean result is different from a missing data series.
- HTTP 200 verifies acceptance at the local test endpoint, not human acknowledgement, escalation, email delivery or downstream processing. Silencing was validated as a maintenance operation, not a separate acknowledgement workflow.
- Temporary integration removed; permanent external delivery not configured or tested. Existing 30% resource thresholds are laboratory test settings, not production recommendations.
- Evidence comes from supplied terminal transcripts, screenshots and sampled recording observations; raw recordings/screenshots are not published with this report. No claim of physical node monitoring, Windows/Ollama metric integration, long-term delivery reliability or production readiness.

**Result:** Experiment 04 functional scope completed; safe cleanup and dashboard/snapshot checkpoint verified. Next experiment requires a separate read-only host/guest readiness assessment and approval.

[Return to Experiment 04](README.md)
