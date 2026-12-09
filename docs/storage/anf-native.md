# Azure NetApp Files: Manual Backend, Native NFS PV

> A native NFS PV references a manually provisioned ANF export. Its data path is node to delegated target over NFS.

**Section:** Storage · **State:** `deployed`

<p align="center"><a href="../../assets/diagrams/storage/anf-native.png"><img src="../../assets/diagrams/storage/anf-native.png" alt="Azure NetApp Files: Manual Backend, Native NFS PV" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/storage/anf-native.png) · [All guides](../README.md)

## How to read it

- **1** Manual ARM provisioning: ANF account → Standard capacity pool (1 TiB) → NFS 4.1 volume (128 GiB).
- **2** Static PV stores the server and export path. The PVC binds to it. No CSI controller and no VolumeAttachment.
- **3–6** Kubelet's NFS client mounts → NFS 4.1 over TCP 2049 → ANF delegated mount target.

## Key takeaways

- ANF lives in a **delegated subnet** (`Microsoft.Netapp/volumes`). It is not a storage-account private endpoint.
- The export must allow the node subnet.
- AutoQoS allocated 2 MiB/s for this small volume. That is **not** an ANF performance ceiling.
- Manual ARM creates the backend. The PV only contains an existing export.

## Watch out for

- Validated: multi-node RWX and restart persistence.
- Root permissions are a lab baseline only.

## When it breaks: what to check

- Mount fails: check the export policy against the node subnet and TCP 2049 to the mount target.
- Slow I/O: check the volume's QoS allocation before blaming the service tier.
- PVC does not bind: check that the PV name, capacity and access modes match.

## Related diagrams

- [ANF with Trident CSI: Optional Dynamic Provisioning](../storage/anf-trident.md)
- [Azure Files NFS 4.1: Private Shared File Path](../storage/files-nfs.md)

---

← [Blob NFS 3.0: A Separate, Creation-Time Architecture](blob-nfs3.md) &nbsp;|&nbsp; [ANF with Trident CSI: Optional Dynamic Provisioning](anf-trident.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
