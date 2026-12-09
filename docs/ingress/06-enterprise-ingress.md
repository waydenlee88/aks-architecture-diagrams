# Enterprise Ingress: HTTPS End to Edge

> HTTPS through Application Gateway WAF_v2 and an internal Envoy gateway on a separate enterprise private AKS cluster.

**Section:** Ingress and Traffic Flow

<p align="center"><a href="../../assets/diagrams/ingress/06-enterprise-ingress.png"><img src="../../assets/diagrams/ingress/06-enterprise-ingress.png" alt="Enterprise Ingress: HTTPS End to Edge" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/ingress/06-enterprise-ingress.png) · [All guides](../README.md)

## How to read it

- Browser resolves the cloudapp hostname and connects over HTTPS :443 (HTTP :80 gets a 301 to HTTPS). The browser must trust the lab CA.
- **Application Gateway WAF_v2** terminates TLS, applies WAF Prevention (Microsoft Default Rule Set 2.1), and reads its certificate from **Key Vault**.
- It opens a **new backend TLS session** to the ILB (10.221.8.10:443) using Host/SNI `gateway.enterprise.internal`, validating the chain, SNI and expiry.
- The **Envoy gateway** terminates TLS and routes `/app-a` and `/app-b` over HTTP :8080 to the application pods.

## Key takeaways

- Two TLS links (client → AppGateway, AppGateway → Envoy) but **Envoy → application is HTTP**. This is not end-to-end pod TLS and not a demonstrated mTLS mesh.
- The gateway Service allows only the Application Gateway subnet and uses `externalTrafficPolicy: Local`. Cilium NetworkPolicy permits gateway → app on TCP 8080.
- Default-deny pod ingress/egress plus explicit exceptions protect the enterprise namespaces.
- Frontend cert comes from Key Vault via the AppGateway managed identity. The internal gateway cert uses its own workload identity.
- Each app runs two replicas with an HPA (2–4 at 70% CPU) and a PodDisruptionBudget.

## Watch out for

- Recorded certificates expire after 30 days.
- The backend health probe is HTTPS `/healthz`, targeting app A. It does not give independent app B health.
- Controllers are not application packet hops.

## When it breaks: what to check

- Browser warning: the lab CA is not trusted, or the cert expired.
- Application Gateway backend unhealthy: check the SNI/Host name, CA chain, and certificate expiry.
- Gateway reachable but app denied: check the NetworkPolicy for gateway → app on 8080.
- Cert not loading: check the managed identity's access to the Key Vault secret.

## Related diagrams

- [Enterprise Platform: Network, DNS, Identity, Operations](../ingress/07-enterprise-platform.md)
- [Advanced Private AKS Platform (Lab 3)](../ingress/00-lab3-architecture.md)

---

← [Front Door → Regional WAF → Private AKS](05-front-door.md) &nbsp;|&nbsp; [Enterprise Platform: Network, DNS, Identity, Operations](07-enterprise-platform.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
