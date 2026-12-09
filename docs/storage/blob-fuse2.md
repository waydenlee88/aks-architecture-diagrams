# BlobFuse2: FUSE Cache to Authenticated Object Storage

> A mounted Blob path is a translation layer. Authenticate it explicitly and respect its cache and overwrite semantics.

**Section:** Storage · **State:** `deployed`

<p align="center"><a href="../../assets/diagrams/storage/blob-fuse2.png"><img src="../../assets/diagrams/storage/blob-fuse2.png" alt="BlobFuse2: FUSE Cache to Authenticated Object Storage" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/storage/blob-fuse2.png) · [All guides](../README.md)

## How to read it

- **1–2** PVC/PV + Blob CSI. ARM and the cluster identity create containers on the dynamic path. The kubelet MSI client ID is configured for data I/O.
- **3** The node's BlobFuse2 mount sets up a local cache.
- **4–6** Application filesystem view → BlobFuse2 client (explicit MSI bearer token) → Blob private endpoint over HTTPS 443.

## Key takeaways

- Shared Key was rejected (`KeyBasedAuthenticationNotPermitted`) while keys stayed disabled. **MSI works** with keys disabled.
- **Provisioning identity ≠ data identity.**
- FUSE plus cache translates file calls to object I/O. It is not a general POSIX filesystem or database storage.
- This is not Blob NFS 3.0.

## Watch out for

- Validated: unique-file RWX on two nodes and a restart proof.
- This does **not** prove coherent concurrent overwrites of one object.

## When it breaks: what to check

- Mount fails with an auth error: confirm MSI data-role assignment on the storage account.
- Cannot reach the endpoint: check private Blob DNS and the private endpoint on 443.
- Odd file contents: remember cache behavior and avoid concurrent overwrites of the same blob.

## Related diagrams

- [Blob NFS 3.0: A Separate, Creation-Time Architecture](../storage/blob-nfs3.md)
- [Azure Files NFS 4.1: Private Shared File Path](../storage/files-nfs.md)

---

← [Azure Files NFS 4.1: Private Shared File Path](files-nfs.md) &nbsp;|&nbsp; [Blob NFS 3.0: A Separate, Creation-Time Architecture](blob-nfs3.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
