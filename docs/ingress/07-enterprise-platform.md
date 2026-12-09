# Enterprise Platform: Network, DNS, Identity, Operations

> The supporting flows behind the enterprise HTTPS diagram: hub/spoke isolation, DNS, private images and secrets, workload identity, and egress.

**Section:** Ingress and Traffic Flow

<p align="center"><a href="../../assets/diagrams/ingress/07-enterprise-platform.png"><img src="../../assets/diagrams/ingress/07-enterprise-platform.png" alt="Enterprise Platform: Network, DNS, Identity, Operations" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/ingress/07-enterprise-platform.png) · [All guides](../README.md)

## How to read it

- **Admin path:** Browser → Azure Bastion → management VM (no public IP) → kubectl/Azure CLI → private AKS API.
- **DNS:** pod → CoreDNS (VIP 10.33.0.10). `*.svc.cluster.local` resolves from Kubernetes data. Other names go through VNet DNS → Firewall DNS proxy → Azure resolver.
- **Images and secrets:** kubelet pulls from private ACR (AcrPull). Pods use a projected service-account token → Entra token exchange → private Key Vault.
- **Egress:** pod outbound → node SNAT → UDR → hub Azure Firewall → permitted endpoint.

## Key takeaways

- **Management is not application ingress.** Bastion, the API and Entra authentication are separate flows.
- The hub Firewall is **not an ingress hop**.
- ACR and Key Vault have public network access disabled and are reached over private endpoints with private DNS zones linked to hub and spoke.
- Private endpoint access stays private through more-specific VNet routes. Do not draw ACR or Key Vault as public internet destinations.
- The Application Gateway subnet intentionally has no default Firewall route, because it needs direct infrastructure egress and a symmetric return path.

## Watch out for

- No LocalDNS deployment or on-prem DNS resolver was evidenced, so neither is shown.
- NetworkPolicy, DNS, Azure routes and Firewall rules must **all** permit a flow for it to work.

## When it breaks: what to check

- Pod cannot resolve a name: check CoreDNS, then the VNet DNS → Firewall DNS proxy chain.
- ACR pull times out: check the private DNS zone link and the private endpoint.
- Outbound blocked: check the Firewall application/network rules and the node UDR.
- Key Vault access denied: check the workload identity federation and role scope.

## Related diagrams

- [Enterprise Ingress: HTTPS End to Edge](../ingress/06-enterprise-ingress.md)
- [Advanced Private AKS Platform (Lab 3)](../ingress/00-lab3-architecture.md)

---

← [Enterprise Ingress: HTTPS End to Edge](06-enterprise-ingress.md)

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
