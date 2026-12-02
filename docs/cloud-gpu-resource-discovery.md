# Cloud GPU Resource Discovery and Validation

**Date:** December 1, 2026 (local time; GPU command output dated December 2 UTC)

**Scope:** Supplemental resource discovery, not a numbered lab or production deployment. Lab 04 remains the next planned milestone.

## Objective and method

Evaluate existing Google Colab access without purchasing additional compute or changing subscriptions. Establish a CPU baseline, isolate GPU provisioning failures, verify assigned hardware with native `nvidia-smi`, and record provider-reported compute metering. No third-party launcher, model installation, or inference benchmark was used.

## Provisioning observations

| Requested runtime | Observed outcome | Reported CU/hour |
|---|---|---:|
| G4 | Selectable; connection attempts terminated before successful provisioning | Unknown |
| CPU | Connected successfully (operator reported) | Unmeasured |
| T4 | Connected; Tesla T4 verified | 1.24 |
| A100 | Provider reported requested GPU unavailable and assigned L4 instead | A100 unknown |
| L4 (fallback) | Connected; NVIDIA L4 verified | 2.33 |

The CPU and T4 results narrow the failure domain but do not establish the root cause of the G4 failure. A100 unavailability was explicitly reported by the provider. Neither A100 nor Blackwell hardware was successfully provisioned.

## Hardware and resource evidence

Command executed in Colab notebook:

```python
!nvidia-smi
```

Selected readings transcribed from command output and Resources panel screenshots:

| Metric | T4 | L4 |
|---|---:|---:|
| GPU name | Tesla T4 | NVIDIA L4 |
| GPU memory reported (MiB) | 15360 | 23034 |
| Nominal GPU memory (GB) | 16 | 24 |
| System RAM (panel GB) | 12.7 | 53.0 |
| Disk capacity (panel GB) | 235.7 | 235.7 |
| Driver version | 580.82.07 | 580.82.07 |
| Driver CUDA compatibility | 13.0 | 13.0 |
| Temperature | 56 C | 57 C |
| Idle power / limit | 9 / 70 W | 13 / 72 W |
| GPU utilization | 0% | 0% |
| Performance state | P8 | P8 |
| Uncorrectable ECC errors | 0 | 0 |
| Running GPU processes | None | None |

T4 command timestamp: 2026-12-02 03:08:57. L4 command timestamp: 2026-12-02 03:23:29. CUDA compatibility does not establish the installed toolkit version. These are idle observations, not performance benchmarks.

## Operational implications

- Verify actual assigned hardware rather than assuming the requested accelerator was delivered.
- Distinguish hardware telemetry (`nvidia-smi`) from provider metering (Colab Resources panel).
- Compute units may be consumed while allocated hardware is idle. Rates are observed estimates, not guaranteed future prices.
- For planning, estimated hours = available compute units / reported units per hour. This does not guarantee continuous runtime or availability.
- Temporary cloud runtimes do not replace persistent local infrastructure. Credit replenishment, expiration, and independence of balances remain unverified. Personal subscription and account details are intentionally omitted.
- Disconnect and delete unused runtimes and verify zero active sessions; final teardown was recommended but not independently confirmed in the evidence available for this report.

## Resource inventory and future applicability

The existing local RTX 4070 laptop GPU (8 GB nominal VRAM) remains the primary local lab platform. Verified T4 and L4 access provides optional cloud resources for future inference, telemetry, and provisioning exercises, subject to availability and separate authorization. A100 and G4 remain unverified options, not established capabilities.

## Closure

Discovery and evidence documentation complete within the observed scope. No new project, purchase, subscription upgrade, or roadmap change is authorized by this report. Next planned milestone: [Lab 04 — Experiment 01: read-only VM baseline assessment](../labs/lab-04-infrastructure-monitoring/README.md).

Provider reference: [Google Colab FAQ](https://research.google.com/colaboratory/faq.html).
