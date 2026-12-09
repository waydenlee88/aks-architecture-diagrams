<p align="center"><img src="assets/banner.png" alt="AKS Architecture Diagrams" width="100%"></p>

<p align="center">
  <a href="https://waydenlee88.github.io/aks-architecture-diagrams/"><img src="https://img.shields.io/badge/Live%20gallery-open-0078D4?logo=githubpages&logoColor=white" alt="Live gallery"></a>
  <img src="https://img.shields.io/badge/Azure-AKS-0078D4?logo=microsoftazure&logoColor=white" alt="Azure AKS">
  <img src="https://img.shields.io/badge/Diagrams-22-blue" alt="22 diagrams">
  <img src="https://img.shields.io/badge/Guides-22-success" alt="22 guides">
  <a href="https://github.com/waydenlee88"><img src="https://img.shields.io/github/followers/waydenlee88?style=flat&logo=github&label=Follow" alt="Follow"></a>
</p>

<p align="center"><b>See how traffic, platform services, and storage fit together on Azure Kubernetes Service.</b><br>
Each diagram comes with a guide: how to read it, the key takeaways, and what to check when it breaks.</p>

<p align="center">
  <a href="https://waydenlee88.github.io/aks-architecture-diagrams/"><b>🖼️ Browse the gallery</b></a> ·
  <a href="docs/README.md"><b>📚 Read the guides</b></a> ·
  <a href="https://waydenlee88.github.io/aks-architecture-diagrams/assets/atlas/traffic-flow-atlas.html"><b>🧭 Interactive traffic atlas</b></a>
</p>

---

## 🔭 The big picture

```mermaid
graph LR
    A([Client]) --> B[Front Door<br/>global edge]
    B --> C[Regional WAF<br/>Application Gateway]
    C --> D[Internal Gateway<br/>private AKS]
    D --> E[App pods]
    E --> F[(Storage<br/>Disk · Files · Blob · ANF · SAN)]
    G[APIM] -.-> D
    H[Entra ID · Monitor · Policy] -.-> D
```

---

## 🌐 Ingress and Traffic Flow

How a request travels from a client to a pod, and how the options differ.

<table>
<tr><td width="33%" valign="top"><a href="docs/ingress/00-lab3-architecture.md"><img src="assets/thumbs/00-lab3-architecture.png" alt="Advanced Private AKS Platform (Lab 3)"></a><br><b><a href="docs/ingress/00-lab3-architecture.md">Advanced Private AKS Platform (Lab 3)</a></b><br><sub>Hub-and-spoke private AKS with WAF, private API, firewall egress.</sub></td><td width="33%" valign="top"><a href="docs/ingress/01-routing-evolution.md"><img src="assets/thumbs/01-routing-evolution.png" alt="Routing Evolution: LoadBalancer → NGINX → Gateway API"></a><br><b><a href="docs/ingress/01-routing-evolution.md">Routing Evolution: LoadBalancer → NGINX → Gateway API</a></b><br><sub>Three ingress stages on one AKS lab, shown as alternatives in time.</sub></td><td width="33%" valign="top"><a href="docs/ingress/02-agc.md"><img src="assets/thumbs/02-agc.png" alt="Application Gateway for Containers (AGC)"></a><br><b><a href="docs/ingress/02-agc.md">Application Gateway for Containers (AGC)</a></b><br><sub>Azure-managed L7 routing that runs outside the cluster.</sub></td></tr>
<tr><td width="33%" valign="top"><a href="docs/ingress/03-regional-waf.md"><img src="assets/thumbs/03-regional-waf.png" alt="Regional WAF in Front of Private AKS"></a><br><b><a href="docs/ingress/03-regional-waf.md">Regional WAF in Front of Private AKS</a></b><br><sub>Application Gateway WAF_v2 as a public boundary to a private gateway.</sub></td><td width="33%" valign="top"><a href="docs/ingress/04-apim.md"><img src="assets/thumbs/04-apim.png" alt="API Management in Front of Private AKS APIs"></a><br><b><a href="docs/ingress/04-apim.md">API Management in Front of Private AKS APIs</a></b><br><sub>APIM policies, keys and rate limits governing private APIs.</sub></td><td width="33%" valign="top"><a href="docs/ingress/05-front-door.md"><img src="assets/thumbs/05-front-door.png" alt="Front Door → Regional WAF → Private AKS"></a><br><b><a href="docs/ingress/05-front-door.md">Front Door → Regional WAF → Private AKS</a></b><br><sub>Global edge in front of a regional WAF and private cluster.</sub></td></tr>
<tr><td width="33%" valign="top"><a href="docs/ingress/06-enterprise-ingress.md"><img src="assets/thumbs/06-enterprise-ingress.png" alt="Enterprise Ingress: HTTPS End to Edge"></a><br><b><a href="docs/ingress/06-enterprise-ingress.md">Enterprise Ingress: HTTPS End to Edge</a></b><br><sub>TLS at the WAF and again at the internal gateway.</sub></td><td width="33%" valign="top"><a href="docs/ingress/07-enterprise-platform.md"><img src="assets/thumbs/07-enterprise-platform.png" alt="Enterprise Platform: Network, DNS, Identity, Operations"></a><br><b><a href="docs/ingress/07-enterprise-platform.md">Enterprise Platform: Network, DNS, Identity, Operations</a></b><br><sub>Everything around the ingress: DNS, firewall, private endpoints, identity.</sub></td><td width="33%"></td></tr>
</table>

## 🔧 Platform Operations

Identity, monitoring, and policy around the cluster.

<table>
<tr><td width="33%" valign="top"><a href="docs/platform-ops/identity-architecture.md"><img src="assets/thumbs/identity-architecture.png" alt="Identity: Human Access vs Pod Service Access"></a><br><b><a href="docs/platform-ops/identity-architecture.md">Identity: Human Access vs Pod Service Access</a></b><br><sub>Authentication, authorization, and workload identity.</sub></td><td width="33%" valign="top"><a href="docs/platform-ops/monitoring-architecture.md"><img src="assets/thumbs/monitoring-architecture.png" alt="Monitoring: Logs and Metrics Take Different Paths"></a><br><b><a href="docs/platform-ops/monitoring-architecture.md">Monitoring: Logs and Metrics Take Different Paths</a></b><br><sub>Container Insights, Managed Prometheus, Grafana and alerts.</sub></td><td width="33%" valign="top"><a href="docs/platform-ops/policy-architecture.md"><img src="assets/thumbs/policy-architecture.png" alt="Policy: Azure Resource Governance vs Kubernetes Admission"></a><br><b><a href="docs/platform-ops/policy-architecture.md">Policy: Azure Resource Governance vs Kubernetes Admission</a></b><br><sub>RBAC, Azure Policy, Gatekeeper, and NetworkPolicy boundaries.</sub></td></tr>
</table>

## 💾 Storage

Seven storage paths into AKS, plus the volume lifecycle.

<table>
<tr><td width="33%" valign="top"><a href="docs/storage/shared-architecture.md"><img src="assets/thumbs/shared-architecture.png" alt="Shared Foundation: Seven Storage Paths"></a><br><b><a href="docs/storage/shared-architecture.md">Shared Foundation: Seven Storage Paths</a></b> <sub><code>deployed</code></sub><br><sub>The common foundation all seven storage paths hang off.</sub></td><td width="33%" valign="top"><a href="docs/storage/lifecycle.md"><img src="assets/thumbs/lifecycle.png" alt="Volume Lifecycle: Objects Orchestrate, Bytes Bypass Them"></a><br><b><a href="docs/storage/lifecycle.md">Volume Lifecycle: Objects Orchestrate, Bytes Bypass Them</a></b> <sub><code>conceptual</code></sub><br><sub>PVC, PV and StorageClass vs the real data path.</sub></td><td width="33%" valign="top"><a href="docs/storage/disk.md"><img src="assets/thumbs/disk.png" alt="Azure Disk: Provision, Attach, Then Block I/O"></a><br><b><a href="docs/storage/disk.md">Azure Disk: Provision, Attach, Then Block I/O</a></b> <sub><code>deployed</code></sub><br><sub>Node-attached block storage for single-node access.</sub></td></tr>
<tr><td width="33%" valign="top"><a href="docs/storage/files-smb.md"><img src="assets/thumbs/files-smb.png" alt="Azure Files SMB: Network Works, Session Auth Fails"></a><br><b><a href="docs/storage/files-smb.md">Azure Files SMB: Network Works, Session Auth Fails</a></b> <sub><code>deployed, blocked</code></sub><br><sub>A real failure: DNS and TCP fine, SMB session denied.</sub></td><td width="33%" valign="top"><a href="docs/storage/files-nfs.md"><img src="assets/thumbs/files-nfs.png" alt="Azure Files NFS 4.1: Private Shared File Path"></a><br><b><a href="docs/storage/files-nfs.md">Azure Files NFS 4.1: Private Shared File Path</a></b> <sub><code>deployed</code></sub><br><sub>RWX over NFS with private endpoint and UID/GID permissions.</sub></td><td width="33%" valign="top"><a href="docs/storage/blob-fuse2.md"><img src="assets/thumbs/blob-fuse2.png" alt="BlobFuse2: FUSE Cache to Authenticated Object Storage"></a><br><b><a href="docs/storage/blob-fuse2.md">BlobFuse2: FUSE Cache to Authenticated Object Storage</a></b> <sub><code>deployed</code></sub><br><sub>A mounted Blob path is an object-storage translation layer.</sub></td></tr>
<tr><td width="33%" valign="top"><a href="docs/storage/blob-nfs3.md"><img src="assets/thumbs/blob-nfs3.png" alt="Blob NFS 3.0: A Separate, Creation-Time Architecture"></a><br><b><a href="docs/storage/blob-nfs3.md">Blob NFS 3.0: A Separate, Creation-Time Architecture</a></b> <sub><code>optional, not deployed</code></sub><br><sub>Illustrative only. Needs its own account with HNS + NFS 3.</sub></td><td width="33%" valign="top"><a href="docs/storage/anf-native.md"><img src="assets/thumbs/anf-native.png" alt="Azure NetApp Files: Manual Backend, Native NFS PV"></a><br><b><a href="docs/storage/anf-native.md">Azure NetApp Files: Manual Backend, Native NFS PV</a></b> <sub><code>deployed</code></sub><br><sub>A static PV pointing at a manually created ANF export.</sub></td><td width="33%" valign="top"><a href="docs/storage/anf-trident.md"><img src="assets/thumbs/anf-trident.png" alt="ANF with Trident CSI: Optional Dynamic Provisioning"></a><br><b><a href="docs/storage/anf-trident.md">ANF with Trident CSI: Optional Dynamic Provisioning</a></b> <sub><code>optional, not deployed</code></sub><br><sub>Illustrative. Adds a vendor CSI provisioning plane.</sub></td></tr>
<tr><td width="33%" valign="top"><a href="docs/storage/acs-san.md"><img src="assets/thumbs/acs-san.png" alt="Azure Container Storage with Elastic SAN"></a><br><b><a href="docs/storage/acs-san.md">Azure Container Storage with Elastic SAN</a></b> <sub><code>deployed</code></sub><br><sub>Remote iSCSI block storage with its own association and network controls.</sub></td><td width="33%" valign="top"><a href="docs/storage/acs-nvme.md"><img src="assets/thumbs/acs-nvme.png" alt="ACS Local NVMe: Fast, Node-Local, Explicitly Ephemeral"></a><br><b><a href="docs/storage/acs-nvme.md">ACS Local NVMe: Fast, Node-Local, Explicitly Ephemeral</a></b> <sub><code>deployed, ephemeral</code></sub><br><sub>Fast local storage that is lost with the node.</sub></td><td width="33%"></td></tr>
</table>

---

## 🗂️ Repository layout

```
├── README.md          you are here
├── index.html         the gallery website (GitHub Pages)
├── docs/              one guide per diagram
│   ├── ingress/
│   ├── platform-ops/
│   └── storage/
└── assets/
    ├── diagrams/      one PNG per diagram
    ├── thumbs/        small previews
    └── atlas/         interactive traffic-flow atlas (HTML)
```

## 📖 How to read the diagrams

- Solid lines are data or requests. Dashed lines are control, identity, or responses.
- PVC, PV, and StorageClass objects are metadata, not packet relays. A CSI controller is not an application I/O proxy.
- Diagrams are **explanatory snapshots from lab environments**, not live monitoring or deployment instructions.
- Hostnames, IDs, and public IPs are replaced with placeholders. Private ranges (10.x) are lab values.

## 👤 About

Created by **Wayden Lee**, Azure support engineer focused on AKS, containers, and cloud learning.
Follow along: [github.com/waydenlee88](https://github.com/waydenlee88)

## 📄 License

Shared for learning. Attribution appreciated. Not an official Microsoft resource; views are my own.
