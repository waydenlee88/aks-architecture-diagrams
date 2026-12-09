# Regional WAF in Front of Private AKS

> A public security boundary (Application Gateway WAF_v2) in front of a private AKS ingress built on managed Istio and the Gateway API.

**Section:** Ingress and Traffic Flow

<p align="center"><a href="../../assets/diagrams/ingress/03-regional-waf.png"><img src="../../assets/diagrams/ingress/03-regional-waf.png" alt="Regional WAF in Front of Private AKS" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/ingress/03-regional-waf.png) · [All guides](../README.md)

## How to read it

- Browser resolves the public hostname and sends HTTP :80 for `/app-a` or `/app-b`.
- **Application Gateway** (WAF Prevention, DRS 2.1) inspects the request. Allowed requests go to the internal load balancer. Blocked requests get a 403 and never reach AKS.
- The L4 internal load balancer (10.216.1.10) hands traffic to managed **Envoy** pods.
- Envoy applies HTTPRoute prefixes `/app-a` and `/app-b` and forwards to the ready pods on port 5678.

## Key takeaways

- There are **two independent L7 proxies**: Application Gateway and Envoy.
- Application Gateway's basic rule forwards **both paths** to the same ILB. It does not choose app A versus app B. Envoy does.
- The L4 load balancer does not inspect paths.
- Azure-assigned cloudapp DNS points at the public gateway IP, so ExternalDNS is not needed for this hostname.
- The private API server and Istio controller update configuration, outside the request path.

## Watch out for

- Every application hop is HTTP. Private networking is not encryption.
- This path uses neither AGC, AGIC nor APIM.
- The Application Gateway probe checks `/app-a` every 30 seconds. It does not separately prove app B is healthy.

## When it breaks: what to check

- 403 from the gateway: it is the WAF. Check which rule matched before changing anything.
- 502 from Application Gateway: check backend health, then the ILB and Envoy pods.
- Wrong app served: check the HTTPRoute (`/app-a` vs `/app-b`), not Application Gateway.
- Works internally, fails publicly: check the Application Gateway subnet and NSG.

## Related diagrams

- [API Management in Front of Private AKS APIs](../ingress/04-apim.md)
- [Front Door → Regional WAF → Private AKS](../ingress/05-front-door.md)

---

← [Application Gateway for Containers (AGC)](02-agc.md) &nbsp;|&nbsp; [API Management in Front of Private AKS APIs](04-apim.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
