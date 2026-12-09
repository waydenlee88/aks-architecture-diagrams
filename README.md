# 🗺️ AKS Architecture Diagrams

Visual guides to how traffic, platform services, and storage fit together on **Azure Kubernetes Service (AKS)**. Built from hands-on lab deployments, each diagram shows what was actually deployed and where the boundaries are.

> Every diagram is provided as **PNG** (quick view) and **SVG** (scales without losing text clarity).

---

## 🌐 Ingress and Traffic Flow — `ingress/`

How a request travels from a client to a pod, and how the options differ.

| # | Diagram | What it shows |
|---|---|---|
| 00 | [Lab 3 architecture](ingress/00-lab3-architecture.png) | Baseline lab environment |
| 01 | [Routing evolution](ingress/01-routing-evolution.png) | How AKS ingress options evolved |
| 02 | [Application Gateway for Containers (AGC)](ingress/02-agc.png) | Azure-managed L7 routing outside the cluster |
| 03 | [Regional WAF](ingress/03-regional-waf.png) | Application Gateway WAF in front of private AKS |
| 04 | [API Management](ingress/04-apim.png) | APIM fronting AKS APIs |
| 05 | [Front Door](ingress/05-front-door.png) | Front Door → regional WAF → private AKS |
| 06 | [Enterprise ingress](ingress/06-enterprise-ingress.png) | Combined enterprise pattern |
| 07 | [Enterprise platform](ingress/07-enterprise-platform.png) | The full platform picture |

🖱️ Open [`traffic-flow-atlas.html`](ingress/traffic-flow-atlas.html) locally in a browser for the interactive version.

## ⚙️ Platform Operations — `platform-ops/`

| Diagram | Focus |
|---|---|
| [Identity](platform-ops/identity-architecture.png) | How identities and access flow |
| [Monitoring](platform-ops/monitoring-architecture.png) | Where telemetry comes from and goes |
| [Policy](platform-ops/policy-architecture.png) | How governance is applied |

## 💾 Storage — `storage/`

Seven distinct storage paths into AKS, plus lifecycle.

| Diagram | Storage path |
|---|---|
| [Shared architecture](storage/shared-architecture.png) | The common foundation |
| [Azure Disk](storage/disk.png) | Block storage |
| [Files NFS](storage/files-nfs.png) / [Files SMB](storage/files-smb.png) | File shares |
| [Blob BlobFuse2](storage/blob-fuse2.png) / [Blob NFS3](storage/blob-nfs3.png) | Object storage |
| [ANF native](storage/anf-native.png) / [ANF Trident](storage/anf-trident.png) | Azure NetApp Files |
| [ACS NVMe](storage/acs-nvme.png) / [ACS SAN](storage/acs-san.png) | Elastic SAN / local NVMe |
| [Lifecycle](storage/lifecycle.png) | Provision → use → delete |

---

## 📖 How to read these

- Solid lines are data or requests; dashed lines are control, identity, or responses.
- PVC / PV / StorageClass objects are metadata, not packet relays. A CSI controller is not an application I/O proxy.
- Diagrams are **explanatory snapshots from lab environments**, not live monitoring or deployment instructions.
- Hostnames, IDs, and public IPs have been replaced with placeholders. Private ranges (10.x) are lab values.

## 👤 About

Created by **Wayden Lee** — Azure support engineer focused on AKS, containers, and cloud learning.
Follow along: [github.com/waydenlee88](https://github.com/waydenlee88)

## 📄 License

Diagrams are shared for learning. Attribution appreciated. Not an official Microsoft resource; views are my own.
