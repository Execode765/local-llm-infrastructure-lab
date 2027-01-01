# Future home-lab monitoring architecture — conceptual extension

**Status:** Conceptual design approved for documentation only, 2027-01-01. No deployment, procurement, network changes or new experiment authorized by this page.

## Rationale

Lab 04 demonstrated that one self-hosted Prometheus instance can collect both Linux and Windows metrics, and Grafana can visualize them separately. The same separation of collection, storage, query and visualization can scale into a broader physical home lab. This concept links the completed VM-based Windows/Linux monitoring exercise to future infrastructure and AI operations without claiming the physical rack is already monitored.

## Demonstrated baseline

```mermaid
flowchart LR
    subgraph Host["Windows laptop"]
        W["Windows Exporter<br/>loopback :9182"]
        O["Ollama API<br/>connectivity checked only"]
        subgraph VM["Ubuntu VM"]
            N["Node Exporter :9100"]
            P["Prometheus :9090<br/>local TSDB"]
            G["Grafana :3000"]
            N -->|metrics| P
            P -->|queries / results| G
        end
        W -->|"metrics via verified VirtualBox NAT gateway"| P
    end
```

Arrows show metric/result flow; Prometheus initiates scrape requests and Grafana initiates queries. The three Prometheus scrape targets (including self-monitoring) returned UP. Ollama is outside the implemented metric collection path.

## Proposed broader architecture

```mermaid
flowchart TB
    subgraph Sources["Potential monitored assets — not yet integrated"]
        W["ASUS ROG Windows laptop<br/>Windows Exporter"]
        H1["HP EliteDesk node 01<br/>Node Exporter if Linux"]
        H2["HP EliteDesk node 02<br/>Node Exporter if Linux"]
        Z["HP Z2 G5 workstation<br/>System exporter + optional GPU telemetry"]
        F["OPNsense firewall<br/>Compatible exporter or integration"]
        S["MikroTik CRS310 switch<br/>SNMP Exporter / compatible integration"]
    end
    W --> P
    H1 --> P
    H2 --> P
    Z --> P
    F --> P
    S --> P
    P["Central Prometheus<br/>scraping, labels, time-series storage"]
    P --> G["Central Grafana<br/>dashboards, queries, alerting"]
    G -.-> A["Optional controlled notification delivery"]
```

This is a logical metrics-flow diagram, not a physical cabling diagram, VLAN plan or confirmed inventory. Present placements, connectivity and availability of rack equipment must be individually verified. The central monitoring service placement is a design decision for a future approved experiment, not a requirement to migrate it now.

| Candidate | Potential metrics | Before deployment |
|---|---|---|
| Laptop | CPU, RAM, filesystem, network, uptime | Existing validated baseline; reassess reachability from new collector |
| HP EliteDesk nodes (two) | System capacity, availability, storage, VM/container metrics | Confirm hardware, OS, roles, reachable management paths and resource budget |
| HP Z2 G5 workstation | System metrics, optional accelerator utilization | Confirm hardware/driver support and appropriate exporter |
| OPNsense | Firewall/interface health | Evaluate supported metrics path and least-privilege access |
| MikroTik CRS310 | Port traffic, errors, link status | Verify SNMP support and secure read-only polling; no credentials published |
| AI workloads and optional power monitoring | Inference latency/throughput, GPU memory/utilization, UPS/PDU telemetry if supported | Select and validate an instrumentation path; no assumed native Ollama or power metrics |

## Engineering gates

1. Inventory assets and confirm OS/hypervisor/service roles, physical topology and addressing. Keep monitoring traffic on authorized paths, avoid new public exposure, and use least-privilege access (e.g., SNMPv3 where supported).
2. Baseline resources and choose collector placement. Assess single-node failure domain, availability and the separation of production-like workloads from monitoring.
3. Estimate active series/cardinality and scrape frequency, storage retention and available disk space. Set explicit resource thresholds and leave compaction headroom; avoid blindly increasing collection.
4. Integrate one target at a time, validating native telemetry, exporter endpoint, Prometheus target/queries and dashboard output.
5. Validate controlled alerting and recovery with temporary test conditions, then export portable configs and verify backups. Explicitly test restore as a separately approved operation.
6. Evaluate application-level and accelerator metrics only after their instrumentation and workloads are separately approved.

## Costs and scope

Self-hosted Prometheus and Grafana OSS have no vendor ingestion or per-dashboard software charges; hardware, power, storage, maintenance and optional commercial services remain real operating costs. No subscription or purchase is justified by this diagram alone.

- [Prometheus overview](https://prometheus.io/docs/introduction/overview/)
- [Prometheus storage and retention](https://prometheus.io/docs/prometheus/latest/storage/)
- [Grafana OSS](https://grafana.com/docs/learning-hub/which-grafana/02-understand-your-options/03-grafana-oss/)
- [Existing physical infrastructure lifecycle repository](https://github.com/Execode765/Infrastructure-Deployment-Lifecycle)

**Research does not constitute project authorization.** This concept records the broader direction of the project while preserving the existing lab roadmap and hands-on learning methodology.

[Experiment 05 technical record](experiment-05-windows-ollama/README.md) · [Lab 04 roadmap](README.md)
