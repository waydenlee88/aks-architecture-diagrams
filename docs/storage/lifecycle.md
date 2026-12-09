# Volume Lifecycle: Objects Orchestrate, Bytes Bypass Them

> PVC, PV, StorageClass and CSI calls orchestrate access. The application's bytes never travel through them.

**Section:** Storage · **State:** `conceptual`

<p align="center"><a href="../../assets/diagrams/storage/lifecycle.png"><img src="../../assets/diagrams/storage/lifecycle.png" alt="Volume Lifecycle: Objects Orchestrate, Bytes Bypass Them" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/storage/lifecycle.png) · [All guides](../README.md)

## How to read it

- **1 Resolve:** Pod → PVC → PV; the StorageClass selects the driver. Dynamic: provisioner `CreateVolume`. Static: an existing PV.
- **2 Publish (when required):** `ControllerPublish` only if needed, then `NodeStage` / `NodePublish` expose the Pod mount.
- **4–6 I/O:** the process reads/writes the mounted path → node filesystem or client → storage backend.
- **3 Teardown later:** `NodeUnpublish`, `NodeUnstage`, `ControllerUnpublish`, then Delete or Retain.

## Key takeaways

- There is **no API-server relay for I/O**. PVC and PV are logical references.
- Not every driver stages or attaches. Files and native NFS do not attach an Azure disk.
- Dynamic provisioning may wait for scheduling (WaitForFirstConsumer).
- Never infer data access from PVC binding. Data credentials differ by protocol: SMB keys, MSI, export UID/GID, and so on.

## Watch out for

- Retain means the backend needs manual handling later. Delete depends on driver support.

## When it breaks: what to check

- PVC `Pending`: check the StorageClass, provisioner events, and WaitForFirstConsumer.
- Pod `ContainerCreating`: check node-side mount events (`kubectl describe pod`).
- PVC is `Bound` but I/O fails: the problem is on the data path, not the PVC.
- Stuck on delete: check unpublish/detach and the reclaim policy.

## Related diagrams

- [Shared Foundation: Seven Storage Paths](../storage/shared-architecture.md)
- [Azure Disk: Provision, Attach, Then Block I/O](../storage/disk.md)

---

← [Shared Foundation: Seven Storage Paths](shared-architecture.md) &nbsp;|&nbsp; [Azure Disk: Provision, Attach, Then Block I/O](disk.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
