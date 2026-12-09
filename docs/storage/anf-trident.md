# ANF with Trident CSI: Optional Dynamic Provisioning

> Trident adds a vendor CSI provisioning plane. The application data path is still NFS to a delegated ANF target.

**Section:** Storage · **State:** `optional, not deployed`

<p align="center"><a href="../../assets/diagrams/storage/anf-trident.png"><img src="../../assets/diagrams/storage/anf-trident.png" alt="ANF with Trident CSI: Optional Dynamic Provisioning" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/storage/anf-trident.png) · [All guides](../README.md)

## How to read it

- **1** PVC + external-provisioner → `csi.trident.netapp.io` (vendor Trident CSI).
- **2** Trident controller authenticates to the Azure API with an authorized identity and scoped role.
- **3** Azure API creates a new ANF volume (dynamic `CreateVolume`).
- **4–6** Node Trident plugin publishes the NFS mount → NFS 4.1 over TCP 2049 → new ANF delegated target.

## Key takeaways

- Trident is **not** an AKS-bundled CSI driver. It is installed and version-pinned.
- Backend authentication is a configuration gate. Check vendor-version support and do not invent a managed-identity mode.
- The controller does dynamic API work. The node plugin publishes mounts.
- Native static PV is a separate scenario.

## Watch out for

- **Not installed.** Version shown: Trident 26.10.1, chart 100.2610.1, compatible with AKS 1.34. No backend was created and no capacity reserved.

## When it breaks: what to check

- Provisioning fails: check Trident controller logs and the backend's Azure API identity and role.
- Mount fails: check the export against the worker nodes and UID/GID.
- Compatibility: confirm the Trident version supports your AKS version.

## Related diagrams

- [Azure NetApp Files: Manual Backend, Native NFS PV](../storage/anf-native.md)
- [Azure Container Storage with Elastic SAN](../storage/acs-san.md)

---

← [Azure NetApp Files: Manual Backend, Native NFS PV](anf-native.md) &nbsp;|&nbsp; [Azure Container Storage with Elastic SAN](acs-san.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
