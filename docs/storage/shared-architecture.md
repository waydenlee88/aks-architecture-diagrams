# Shared Foundation: Seven Storage Paths

> One AKS 1.34 foundation with seven distinct paths from the worker nodes to storage. Storage data does not traverse the Kubernetes API.

**Section:** Storage · **State:** `deployed`

<p align="center"><a href="../../assets/diagrams/storage/shared-architecture.png"><img src="../../assets/diagrams/storage/shared-architecture.png" alt="Shared Foundation: Seven Storage Paths" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/storage/shared-architecture.png) · [All guides](../README.md)

## How to read it

- **Control (1–3):** operator/admin → AKS API + controllers → seven worker nodes (3 system, 3 storage, 1 NVMe).
- **Data (4–6+):** worker-node storage clients reach Azure Disk (block), Azure Files SMB (445), Azure Files NFS (2049), BlobFuse2 (HTTPS 443), Azure NetApp Files (2049) and ACS Elastic SAN (iSCSI 3260). ACS local NVMe is node-local.

## Key takeaways

- The Pod overlay range (10.244.0.0/16) is **not** the private endpoint subnet (10.230.4.0/24). Node clients reach storage, not pods.
- Each path has its own protocol, port, network gate and identity model.
- ANF uses a **delegated subnet**, not a storage-account private endpoint.
- Azure Disk uses no SMB/NFS port and no private endpoint for disk I/O.

## Watch out for

- Clients are host-side CSI, NFS, CIFS, FUSE, block and iSCSI clients on the nodes.
- Cloud services are reached through these paths. They are not all deployed inside the VNet.

## When it breaks: what to check

- Start by naming the path (Disk, SMB, NFS, Blob, ANF, SAN, NVMe). Each fails differently.
- Then find which port and DNS name the path uses and test those from a node.
- Separate control-plane failures (create/attach) from data-plane failures (mount/I/O).

## Related diagrams

- [Volume Lifecycle: Objects Orchestrate, Bytes Bypass Them](../storage/lifecycle.md)
- [Azure Disk: Provision, Attach, Then Block I/O](../storage/disk.md)

---

[Volume Lifecycle: Objects Orchestrate, Bytes Bypass Them](lifecycle.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
