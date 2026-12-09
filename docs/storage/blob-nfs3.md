# Blob NFS 3.0: A Separate, Creation-Time Architecture

> Blob NFS is a separate account architecture, not another authentication option for the BlobFuse mount.

**Section:** Storage · **State:** `optional, not deployed`

<p align="center"><a href="../../assets/diagrams/storage/blob-nfs3.png"><img src="../../assets/diagrams/storage/blob-nfs3.png" alt="Blob NFS 3.0: A Separate, Creation-Time Architecture" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/storage/blob-nfs3.png) · [All guides](../README.md)

## How to read it

- **1** Create a separate StorageV2 account with hierarchical namespace (HNS) and NFS 3 enabled at creation.
- **2** Configure a private Blob endpoint and DNS, authorize the node network scope, and set the export and POSIX identity rules.
- **3–6** PVC/PV + node NFS 3 mount → host NFS 3 client (TCP 111 and 2048) → separate Blob NFS endpoint.

## Key takeaways

- HNS and NFS are enabled **at account creation**, not toggled in place.
- NFS data access is network-scoped. Entra, SAS and account-key grants do **not** authorize the NFS data path.
- RWX does not erase NFS limitations.
- Ports are 111 and 2048 here. Do not substitute Azure Files 2049.

## Watch out for

- **Not deployed.** All resource boxes are illustrative. No deployment proof is claimed and no existing account is reused.

## When it breaks: what to check

- If you build it: verify the account was created with HNS and NFS 3 enabled.
- Mount failures: check TCP 111 and 2048 from the node to the endpoint.
- Permission problems: look at export rules and numeric UID/GID, not Entra roles.

## Related diagrams

- [BlobFuse2: FUSE Cache to Authenticated Object Storage](../storage/blob-fuse2.md)
- [Azure Files NFS 4.1: Private Shared File Path](../storage/files-nfs.md)

---

← [BlobFuse2: FUSE Cache to Authenticated Object Storage](blob-fuse2.md) &nbsp;|&nbsp; [Azure NetApp Files: Manual Backend, Native NFS PV](anf-native.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
