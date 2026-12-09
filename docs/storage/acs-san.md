# Azure Container Storage with Elastic SAN

> Elastic SAN is remote iSCSI storage with its own association and network controls. It is not Azure Disk VM attachment.

**Section:** Storage · **State:** `deployed`

<p align="center"><a href="../../assets/diagrams/storage/acs-san.png"><img src="../../assets/diagrams/storage/acs-san.png" alt="Azure Container Storage with Elastic SAN" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/storage/acs-san.png) · [All guides](../README.md)

## How to read it

- **1** PVC/StorageClass/CSI (`san.csi.azure.com`, ACS 2.2.1) with dynamic `CreateVolume`.
- **2** Elastic SAN Azure API with a kubelet identity scoped to the SAN (Container Storage Operator).
- **3** `ControllerPublish` is a backend association, **not** a VM disk attach; the node then opens an iSCSI session.
- **4–6** Application filesystem → node iSCSI initiator → TCP 3260 to the SAN group target (Premium LRS).

## Key takeaways

- Data uses **iSCSI over TCP 3260**, not ARM HTTPS.
- The node subnet service endpoint and SAN ACL must be approved (service `Microsoft.Storage.Global`).
- The dynamic 10 GiB PVC is persistent with Retain. A static 64 GiB backend exists but was **not adopted** by a claim.
- LRS is not ZRS: no zone failover or RPO claim.

## Watch out for

- Control identity is explicit here, so scope the kubelet identity to the SAN.

## When it breaks: what to check

- Volume will not attach: check the SAN volume group ACL and the node subnet endpoint.
- iSCSI session fails: check TCP 3260 from the node.
- Provisioning fails: check the identity's scope on the SAN.

## Related diagrams

- [ACS Local NVMe: Fast, Node-Local, Explicitly Ephemeral](../storage/acs-nvme.md)
- [Azure Disk: Provision, Attach, Then Block I/O](../storage/disk.md)

---

← [ANF with Trident CSI: Optional Dynamic Provisioning](anf-trident.md) &nbsp;|&nbsp; [ACS Local NVMe: Fast, Node-Local, Explicitly Ephemeral](acs-nvme.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
