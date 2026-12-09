# ACS Local NVMe: Fast, Node-Local, Explicitly Ephemeral

> Keep only rebuildable data on this ephemeral local-NVMe path. A persistent claim lifecycle cannot make a node-local disk durable.

**Section:** Storage · **State:** `deployed, ephemeral`

<p align="center"><a href="../../assets/diagrams/storage/acs-nvme.png"><img src="../../assets/diagrams/storage/acs-nvme.png" alt="ACS Local NVMe: Fast, Node-Local, Explicitly Ephemeral" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/storage/acs-nvme.png) · [All guides](../README.md)

## How to read it

- **1** Pod generic ephemeral PVC (10 GiB, `localdisk.csi.acstor.io`, `attachRequired=false`), owned by the Pod.
- **2** Scheduler uses WaitForFirstConsumer and node affinity to pick the NVMe node. Local CSI allocates capacity. No ARM managed-disk create.
- **3–6** Kubelet/local CSI publishes a node filesystem/LVM path → application reads and writes locally → local physical NVMe on one node.

## Key takeaways

- The claim is **deleted with its owning Pod**. This is not durable remote storage.
- No replication, no snapshots, and **no node-loss durability**.
- Scheduling and node affinity are essential.
- The managed OS disk is not the NVMe data path.

## Watch out for

- A persistent-PVC annotation can decouple the claim lifecycle from the Pod, but it **does not protect against node loss**. That variant was not tested.

## When it breaks: what to check

- Pod `Pending`: check that a node with local NVMe capacity exists.
- Data gone after rescheduling: expected on a different node or after node loss.
- Wrong expectations: use remote SAN or another backend when you need durability.

## Related diagrams

- [Azure Container Storage with Elastic SAN](../storage/acs-san.md)
- [Azure Disk: Provision, Attach, Then Block I/O](../storage/disk.md)

---

← [Azure Container Storage with Elastic SAN](acs-san.md)

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
