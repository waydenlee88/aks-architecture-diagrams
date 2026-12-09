# Azure Disk: Provision, Attach, Then Block I/O

> Azure Disk is block storage attached to a node. Kubernetes objects and ARM calls orchestrate it, but they do not carry the bytes.

**Section:** Storage · **State:** `deployed`

<p align="center"><a href="../../assets/diagrams/storage/disk.png"><img src="../../assets/diagrams/storage/disk.png" alt="Azure Disk: Provision, Attach, Then Block I/O" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/storage/disk.png) · [All guides](../README.md)

## How to read it

- **1** PVC/PV/StorageClass (WaitForFirstConsumer); the scheduler picks a usable zone.
- **2** CSI controller → ARM: `CreateVolume` (managed disk) then `ControllerPublish` (attach to the VM) over HTTPS 443.
- **3** Kubelet/node CSI: `NodeStage` formats and mounts, `NodePublish` mounts into the Pod.
- **4–6** Application → ext4 on the attached block device → Azure managed disk (Premium LRS).

## Key takeaways

- Normal RWO means one **node**, not one Pod. Several Pods on that node can use the volume.
- Zonal LRS requires a matching zone. ZRS is feature and region gated. Do not promise zone failover.
- A static PV points at an existing disk and skips `CreateVolume`.
- Reclaim policy controls Delete vs Retain.
- No TCP 445/2049 and no private endpoint for disk data.

## Watch out for

- The tested disks were 32 GiB Premium (P4): one static zone-1 volume and one dynamic volume.

## When it breaks: what to check

- Pod stuck `ContainerCreating` with an attach error: check whether the disk is still attached to another node.
- Zone mismatch: confirm the disk zone matches the node's zone.
- Dynamic PVC `Pending`: WaitForFirstConsumer is waiting for a Pod to schedule.
- Control calls fail: check the CSI control identity and ARM reachability.

## Related diagrams

- [Volume Lifecycle: Objects Orchestrate, Bytes Bypass Them](../storage/lifecycle.md)
- [Azure Files NFS 4.1: Private Shared File Path](../storage/files-nfs.md)

---

← [Volume Lifecycle: Objects Orchestrate, Bytes Bypass Them](lifecycle.md) &nbsp;|&nbsp; [Azure Files SMB: Network Works, Session Auth Fails](files-smb.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
