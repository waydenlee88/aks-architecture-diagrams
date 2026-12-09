# Monitoring: Logs and Metrics Take Different Paths

> Logs and metrics use different collectors and different destinations. Alerts are a separate design again.

**Section:** Platform Operations

<p align="center"><a href="../../assets/diagrams/platform-ops/monitoring-architecture.png"><img src="../../assets/diagrams/platform-ops/monitoring-architecture.png" alt="Monitoring: Logs and Metrics Take Different Paths" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/platform-ops/monitoring-architecture.png) · [All guides](../README.md)

## How to read it

- **Logs (1–3):** kubelet, CSI and app logs and Kubernetes events → **Azure Monitor Agent + data collection rule (DCR)** → **Log Analytics workspace** (KQL, tables like ContainerLogV2 and KubeEvents).
- **Metrics (4–6):** node, Pod and PVC metrics → **ama-metrics + scrape DCR** (Managed Prometheus) → **Azure Monitor workspace** (PromQL). Grafana reads from it but does not store anything.

## Key takeaways

- A Log Analytics workspace existing is **not proof of collection**. Collection needs configuration.
- Grafana is a view, not a metric store.
- The Activity Log (control-plane changes) and AKS control-plane resource logs (opt-in diagnostic settings) are separate signal paths.
- Alerts are their own design: query/threshold → alert rule → action group → notifications.
- The identity that collects data is not the identity that queries it.

## Watch out for

- Conceptual diagram. It illustrates the pattern and was not enabled by a real request. Nothing was created or sent by the original request.
- Retention cannot recreate logs that were never collected.
- Gate volume, retention and query costs.

## When it breaks: what to check

- Missing logs: check the DCR namespace/stream filters first, then agent health.
- Empty Grafana panel: check the viewer's query access and the data source.
- No metrics: check the scrape configuration and target labels/intervals.
- Private setups: validate private DNS and HTTPS 443 paths to the ingestion endpoints.

## Related diagrams

- [Identity: Human Access vs Pod Service Access](../platform-ops/identity-architecture.md)
- [Policy: Azure Resource Governance vs Kubernetes Admission](../platform-ops/policy-architecture.md)

---

← [Identity: Human Access vs Pod Service Access](identity-architecture.md) &nbsp;|&nbsp; [Policy: Azure Resource Governance vs Kubernetes Admission](policy-architecture.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
