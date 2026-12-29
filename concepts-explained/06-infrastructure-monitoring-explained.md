# How Does a Computer Tell Us How Healthy It Is?

## 1. The Big Question

If we have to type commands to discover how much memory or disk space a server has left, how can we monitor it automatically? How do we know a dashboard can be trusted?

## 2. Think of It Like…

Imagine a recording studio. The audio signal exists whether you are looking at a meter or not. A meter makes the signal visible; a recorder preserves what happened; a mixer or meter display helps interpret levels. There is a similar separation in monitoring. Linux provides measurements, Node Exporter exposes them, Prometheus records samples, PromQL asks questions of the recorded information, and Grafana shows the answers. The analogy is about signal flow, not identical protocols.

## 3. What Makes It Work?

| Layer | Role |
|---|---|
| Linux | Maintains information about CPU time, RAM, filesystem capacity, uptime and network traffic. Native commands read and summarize it. |
| Node Exporter | A separate application that exposes machine metrics in a format Prometheus understands. It is not built into Linux. |
| Prometheus | Pulls metrics on a schedule (15s in this lab), stores timestamped numerical samples and exposes a query API. |
| PromQL | The query language; filters, aggregates and calculates from stored metrics. It is not a separate server. |
| Grafana | Requests query results from Prometheus and turns them into graphs, gauges and status panels. The browser is reached through our SSH tunnel. |

A **gauge** can rise and fall (available RAM). A **counter** usually increases until reset (received network bytes). A counter alone is not throughput. If a counter increases by 7080 bytes in roughly 15 seconds, the average received rate is about 472 bytes per second. PromQL rate does this over a window of timestamped samples, accounting for resets. The 30-second Grafana refresh is separate from the 15-second Prometheus scrape and five-minute query window.

CPU non-idle percentage measures time not classified as idle, including I/O wait and steal; load average measures runnable and uninterruptible tasks over time, not percent. Available RAM includes memory Linux can reclaim. A filesystem's total capacity, free space and unprivileged available space are different; reserved filesystem blocks can make two reasonable percentage calculations differ.

## 4. What Did We Actually Build or Test?

We installed Grafana on our existing Ubuntu VM and linked it to Prometheus, then Kelli manually constructed nine panels for scrape health, CPU, memory utilization/availability, root filesystem capacity, uptime, system load and network throughput. We compared the visualizations with Linux rather than merely trusting their appearance.

For example, free -m reported 3221 MiB available (~3.15 GiB); the recording displayed 3.16 GiB. The VM reported 1 h 41 min uptime, while the slightly earlier dashboard displayed 1.67 h. Both scrape targets displayed UP and services were independently active. Five one-second CPU reports averaged 4.6% non-idle; a 15-second network counter comparison yielded approximately 472 B/s RX and 320 B/s TX. CPU and network were qualitatively consistent with earlier graphs, not synchronized numerical comparisons.

## 5. Why Would Anyone Want This?

History lets operators compare normal behavior with later incidents, spot trends and plan capacity. Rather than constantly running commands, they can view the dashboard, then investigate surprising values directly at the source. Monitoring also has resource costs and blind spots: the guest cannot automatically report all physical host sensors; a stopped Prometheus cannot reliably report its own outage; and no graph can replace independent diagnosis. Alert rules are separate from dashboards; our first controlled alert exercise is now recorded below.

## 6. What Did We Learn?

The relationship works in both directions as a learning practice. Start with a Linux command, identify the underlying metric and write a query; or start with a Grafana panel, inspect its query and work back to the source. Match units, target labels, timestamps and sampling windows. An apparent mismatch is reason to investigate, not immediately assume a broken system.

## 7. Three Things to Remember

1. Linux measures; Node Exporter exposes; Prometheus stores and evaluates queries; Grafana displays.
2. A cumulative counter and its per-second rate are different things.
3. A useful dashboard is one you understand and can independently verify.

## 8. Explore the Actual Experiment

- [Experiment 03 engineering record](../labs/lab-04-infrastructure-monitoring/experiment-03-dashboard-construction/README.md)
- [Operational evaluation chart and native evidence](../labs/lab-04-infrastructure-monitoring/experiment-03-dashboard-construction/operational-evaluation.md)
- [PromQL reference and command study guide](../labs/lab-04-infrastructure-monitoring/promql-reference.md)

Dashboard construction and baseline reconciliation observed; save/reopen confirmed by operator, exports reviewed and final recovery snapshot verified. Experiment 03 complete within VM scope; import and restore not tested. No claim of production deployment or full alerting experiment completion.

## 9. AI-Assisted Educational Documentation

Kelli Love (EXEcode765) directed the project, authorized changes, ran the commands, built the panels and supplied observations. ChatGPT assisted with engineering instruction, interpretation and documentation. The goal is independent reproduction and understanding through deliberate practice.

## 10. From observation to alerting — controlled incident

On December 27, Kelli approved a short Node Exporter interruption. We armed an automatic three-minute restart timer before stopping the service. Linux reported the exporter inactive and its port disappeared; Prometheus continued running and reported `up{job="node"}` as 0. Grafana displayed Down and fired its own NodeExporterDown alert. The timer restarted the exporter; Prometheus reported 1 again and the dashboard and alert returned to healthy states.

A monitoring system is not the same thing as its notification channel: alert evaluation worked, but external notification delivery and acknowledgement were not tested. A cleanly stopped service can be inactive while systemctl --failed lists no failures. An unsuccessful scrape, no returned series and a query error are distinct problems. Scraping, alert evaluation, pending duration and dashboard refresh each run on their own schedule.

See [Incident 01 technical record and operational evaluation](../labs/lab-04-infrastructure-monitoring/experiment-04-alerts-troubleshooting/incident-01-node-exporter-interruption.md). Experiment 04 remains in progress.

## 11. Controlled CPU utilization and measurement windows

Kelli ran one CPU worker for a configured 120 seconds in the two-vCPU guest. The workload timed out as expected; Linux CPU activity rose and returned toward baseline. Prometheus historical queries at the same timestamp produced 51.55% using a one-minute rate window and 25.60% using five minutes. Both are valid: the longer window incorporates earlier idle activity. Native one-second readings were captured earlier and are not exact numerical equivalents. Linux load average stayed elevated immediately after the workload but settled at final verification; transient runnable/blocked task causes were not established. See [Resource Test 01](../labs/lab-04-infrastructure-monitoring/experiment-04-alerts-troubleshooting/resource-test-01-cpu.md) for the complete engineering and command record. CPU alert testing was subsequently verified in Incident 02.

## 12. Resource alerts and historical evidence

On December 28, the local CPU alert evaluated a one-minute rate against a deliberately low 30% lab threshold. A bounded workload caused Pending, Alerting and automatic Normal after recovery. The open rule page displayed older telemetry and appeared Normal throughout the sampled recording. Instead of repeating the workload, Kelli retrieved historical Prometheus data using the range API and inspected Grafana History. The two sources confirmed successful evaluation: peak sampled 68.54%, Pending 30 seconds, Alerting 120 seconds, recovery 52 seconds after workload ended. A live-looking frontend can display stale information; verify timestamps, historical metrics and alert state before diagnosing a monitoring failure. External notification and silencing were not tested. [Incident 02 technical record](../labs/lab-04-infrastructure-monitoring/experiment-04-alerts-troubleshooting/incident-02-cpu-alert.md).

## 13. Memory utilization: gauges, allocation and recovery

A gauge is a value that can rise or fall; available memory can be queried directly. The CPU seconds counter instead accumulates time and requires a rate and aggregation for utilization. On December 28 Kelli ran a bounded 768 MiB Python allocation (120-second hold), touched memory pages, and collected `free -m`, `vmstat` and Prometheus instant queries in a separate SSH session. The same-loop readings during workload were 37.19% native vs 37.20% API; after recovery 17.88% vs 17.87%. Grafana History confirmed Pending, Alerting and Normal; no observed swap use, workload exit 0 and healthy services afterward. This closes the during-workload measurement gap for the memory case, not retrospectively for the CPU case. The 30% lab threshold is not a production limit; this was not an OOM or notification delivery test. [Incident 03 technical record](../labs/lab-04-infrastructure-monitoring/experiment-04-alerts-troubleshooting/incident-03-memory-alert.md).
