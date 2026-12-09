# Azure Files NFS 4.1: Private Shared File Path

> A private, shared file path where access depends on the node network path, export rules and process UID/GID, not on Pod cloud identity.

**Section:** Storage · **State:** `deployed`

<p align="center"><a href="../../assets/diagrams/storage/files-nfs.png"><img src="../../assets/diagrams/storage/files-nfs.png" alt="Azure Files NFS 4.1: Private Shared File Path" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/storage/files-nfs.png) · [All guides](../README.md)

## How to read it

- **1–2** PVC/PV + file CSI creates or selects the NFS share over ARM. An admin creates the File private endpoint and DNS.
- **3** Kubelet's NFS client mounts the NFS 4.1 export.
- **4–6** Application processes on two nodes → host NFS 4.1 client → private endpoint, TCP 2049 → Azure Files NFS share (premium, 100 GiB).

## Key takeaways

- The canonical `.file` DNS name must resolve **privately**.
- NFS `sec=sys` uses POSIX numeric UID/GID. Pod OIDC identity does not grant NFS I/O.
- There is no VolumeAttachment and no Azure Disk step.
- Control-plane share creation is distinct from data access.

## Watch out for

- `NoRootSquash` and root-based permissions here are a **lab baseline, not a production recommendation**.
- Validated: two-node shared read/write and Pod-restart persistence.

## When it breaks: what to check

- Mount fails: check DNS resolution of the `.file` name and TCP 2049 to the private endpoint.
- Permission denied after mount: check the process UID/GID and export settings.
- Works on one node only: check that the private endpoint is reachable from all node subnets.

## Related diagrams

- [Azure Files SMB: Network Works, Session Auth Fails](../storage/files-smb.md)
- [Azure NetApp Files: Manual Backend, Native NFS PV](../storage/anf-native.md)

---

← [Azure Files SMB: Network Works, Session Auth Fails](files-smb.md) &nbsp;|&nbsp; [BlobFuse2: FUSE Cache to Authenticated Object Storage](blob-fuse2.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
