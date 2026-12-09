# 📚 Guides

One guide per diagram: the image, how to read it, key takeaways, what to watch out for, and what to check when it breaks.

## 🌐 Ingress and Traffic Flow

How a request travels from a client to a pod.

| Guide | What it covers |
|---|---|
| [Advanced Private AKS Platform (Lab 3)](ingress/00-lab3-architecture.md) | Hub-and-spoke private AKS with WAF, private API, firewall egress. |
| [Routing Evolution: LoadBalancer → NGINX → Gateway API](ingress/01-routing-evolution.md) | Three ingress stages on one AKS lab, shown as alternatives in time. |
| [Application Gateway for Containers (AGC)](ingress/02-agc.md) | Azure-managed L7 routing that runs outside the cluster. |
| [Regional WAF in Front of Private AKS](ingress/03-regional-waf.md) | Application Gateway WAF_v2 as a public boundary to a private gateway. |
| [API Management in Front of Private AKS APIs](ingress/04-apim.md) | APIM policies, keys and rate limits governing private APIs. |
| [Front Door → Regional WAF → Private AKS](ingress/05-front-door.md) | Global edge in front of a regional WAF and private cluster. |
| [Enterprise Ingress: HTTPS End to Edge](ingress/06-enterprise-ingress.md) | TLS at the WAF and again at the internal gateway. |
| [Enterprise Platform: Network, DNS, Identity, Operations](ingress/07-enterprise-platform.md) | Everything around the ingress: DNS, firewall, private endpoints, identity. |

## 🔧 Platform Operations

Identity, monitoring, and policy around the cluster.

| Guide | What it covers |
|---|---|
| [Identity: Human Access vs Pod Service Access](platform-ops/identity-architecture.md) | Authentication, authorization, and workload identity. |
| [Monitoring: Logs and Metrics Take Different Paths](platform-ops/monitoring-architecture.md) | Container Insights, Managed Prometheus, Grafana and alerts. |
| [Policy: Azure Resource Governance vs Kubernetes Admission](platform-ops/policy-architecture.md) | RBAC, Azure Policy, Gatekeeper, and NetworkPolicy boundaries. |

## 💾 Storage

Seven storage paths into AKS, plus the volume lifecycle.

| Guide | What it covers |
|---|---|
| [Shared Foundation: Seven Storage Paths](storage/shared-architecture.md) | The common foundation all seven storage paths hang off. |
| [Volume Lifecycle: Objects Orchestrate, Bytes Bypass Them](storage/lifecycle.md) | PVC, PV and StorageClass vs the real data path. |
| [Azure Disk: Provision, Attach, Then Block I/O](storage/disk.md) | Node-attached block storage for single-node access. |
| [Azure Files SMB: Network Works, Session Auth Fails](storage/files-smb.md) | A real failure: DNS and TCP fine, SMB session denied. |
| [Azure Files NFS 4.1: Private Shared File Path](storage/files-nfs.md) | RWX over NFS with private endpoint and UID/GID permissions. |
| [BlobFuse2: FUSE Cache to Authenticated Object Storage](storage/blob-fuse2.md) | A mounted Blob path is an object-storage translation layer. |
| [Blob NFS 3.0: A Separate, Creation-Time Architecture](storage/blob-nfs3.md) | Illustrative only. Needs its own account with HNS + NFS 3. |
| [Azure NetApp Files: Manual Backend, Native NFS PV](storage/anf-native.md) | A static PV pointing at a manually created ANF export. |
| [ANF with Trident CSI: Optional Dynamic Provisioning](storage/anf-trident.md) | Illustrative. Adds a vendor CSI provisioning plane. |
| [Azure Container Storage with Elastic SAN](storage/acs-san.md) | Remote iSCSI block storage with its own association and network controls. |
| [ACS Local NVMe: Fast, Node-Local, Explicitly Ephemeral](storage/acs-nvme.md) | Fast local storage that is lost with the node. |

[← Back to the repo home](../README.md)
