# Advanced Private AKS Platform (Lab 3)

> A hub-and-spoke private AKS platform: WAF in front, no public API server, controlled egress, and Bastion-based administration.

**Section:** Ingress and Traffic Flow

<p align="center"><a href="../../assets/diagrams/ingress/00-lab3-architecture.png"><img src="../../assets/diagrams/ingress/00-lab3-architecture.png" alt="Advanced Private AKS Platform (Lab 3)" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/ingress/00-lab3-architecture.png) · [All guides](../README.md)

## How to read it

- Client sends public HTTPS (443) to **Application Gateway**, which does WAF inspection.
- Application Gateway forwards HTTPS to the **internal Gateway API** at a private VIP (10.221.8.10).
- The gateway routes `/app-a` or `/app-b` through Services to Deployments and Pods.
- Separate flows: admins reach the cluster through **Bastion → management VM → kubectl → private Kubernetes API**; egress goes through **Azure Firewall**; images and secrets come from **private ACR and Key Vault**; logs go to **Azure Monitor**.

## Key takeaways

- Administration never uses the application ingress. It is a different path.
- The Kubernetes API has **no public access**. You need a private route (here, Bastion and a management VM).
- Private endpoint traffic stays private. Other outbound traffic is policy-controlled by the firewall.
- Cilium enforces network policy around the application pods.
- Microsoft Entra ID is the identity plane. It is not an application ingress.

## Watch out for

- Lab certificates come from a lab CA and expire after 30 days, so browsers need to trust that CA.
- The diagram notes a running cost of roughly $85–110 per day for this lab.
- It is a schematic from the lab description, not a live Azure inventory. Subnet placement and backend pod TLS are not asserted.

## When it breaks: what to check

- App unreachable: walk the path left to right. Check DNS and TLS at Application Gateway, then backend health, the internal gateway, the HTTPRoute, and finally Service endpoints.
- `kubectl` fails from your laptop: expected with a private API. Use the management VM through Bastion.
- Image pull fails: check private ACR DNS and private endpoint, and that the kubelet identity has AcrPull.
- Outbound call blocked: check Azure Firewall rules and the node route table.

## Related diagrams

- [Enterprise Ingress: HTTPS End to Edge](../ingress/06-enterprise-ingress.md)
- [Enterprise Platform: Network, DNS, Identity, Operations](../ingress/07-enterprise-platform.md)

---

[Routing Evolution: LoadBalancer → NGINX → Gateway API](01-routing-evolution.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
