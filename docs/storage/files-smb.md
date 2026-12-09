# Azure Files SMB: Network Works, Session Auth Fails

> An observed failure. The private endpoint resolves and TCP 445 connects, but SMB session setup is denied.

**Section:** Storage · **State:** `deployed, blocked`

<p align="center"><a href="../../assets/diagrams/storage/files-smb.png"><img src="../../assets/diagrams/storage/files-smb.png" alt="Azure Files SMB: Network Works, Session Auth Fails" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/storage/files-smb.png) · [All guides](../README.md)

## How to read it

- **1–2** PVC + file CSI controller → ARM creates the share and gets a key → a Kubernetes Secret reference is stored.
- **3** Kubelet CIFS mount: host DNS resolves the private IP, TCP 445 is reachable, SMB 3.1.1 with encryption was tried.
- **4–6** Pods stay in `ContainerCreating` (error 13). The node's SMB client reaches the File private endpoint and fails with `STATUS_ACCESS_DENIED` during `SessSetup`.

## Key takeaways

- This is **not a network outage**. DNS and TCP 445 were proved, and the current Secret matches the account key.
- The failure is at SMB **session authentication**.
- `allowSharedKeyAccess=false` was observed, but it is **not a proven cause**. Do not assert a root cause or a bypass.
- No healthy application I/O is claimed for this path.

## Watch out for

- This is an observed failure, not an intentionally injected or solved fault.
- Do not reclassify proved DNS and TCP connectivity as broken while chasing auth.

## When it breaks: what to check

- Check from the node: private DNS resolves to the endpoint IP, and TCP 445 connects.
- Confirm the Secret key matches the storage account key.
- Compare storage account settings that affect Shared Key and SMB authentication.
- Read the kernel/CIFS messages on the node for the exact SMB status.

## Related diagrams

- [Azure Files NFS 4.1: Private Shared File Path](../storage/files-nfs.md)
- [BlobFuse2: FUSE Cache to Authenticated Object Storage](../storage/blob-fuse2.md)

---

← [Azure Disk: Provision, Attach, Then Block I/O](disk.md) &nbsp;|&nbsp; [Azure Files NFS 4.1: Private Shared File Path](files-nfs.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
