# Front Door → Regional WAF → Private AKS

> Azure Front Door Standard at the global edge, one East US 2 origin, a regional WAF, and a private AKS gateway: three L7 proxies in a row.

**Section:** Ingress and Traffic Flow

<p align="center"><a href="../../assets/diagrams/ingress/05-front-door.png"><img src="../../assets/diagrams/ingress/05-front-door.png" alt="Front Door → Regional WAF → Private AKS" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/ingress/05-front-door.png) · [All guides](../README.md)

## How to read it

- Client resolves DNS to the Front Door edge and connects over HTTPS :443. HTTP is redirected with a 307.
- **Front Door** terminates TLS, matches the route, selects the origin (caching off), and opens a separate HTTP connection to the origin.
- **Application Gateway** (WAF Prevention, DRS 2.1) inspects the request. Blocked requests get a 403. Allowed ones go to the ILB.
- **ILB + Envoy** pick `/app-a` or `/app-b` and connect to the ready pods.

## Key takeaways

- Only **client → Front Door** uses HTTPS. The origin and private AKS links are HTTP, so there is no end-to-end TLS claim.
- Each proxy terminates and creates a new connection. Client identity can travel in forwarding headers, but it is not preserved as the network source at every hop.
- The regional WAF is at Application Gateway, **not** Front Door.
- The public origin stays directly accessible. Clients can bypass Front Door, but not the regional WAF.
- One regional origin means **no cross-region failover**.

## Watch out for

- Front Door probes `/app-a` every 120 seconds and Application Gateway probes `/app-a` every 30 seconds. Neither separately proves app B is available.
- APIM and its private gateway are a separate traffic path.

## When it breaks: what to check

- Works via Application Gateway but not Front Door: check the origin host header and the route match.
- 403: the regional WAF blocked it. Front Door itself is not the WAF here.
- Intermittent 5xx: check each probe path, since they use different intervals and paths.
- Want to lock down the origin: restrict direct public access so Front Door is the only way in.

## Related diagrams

- [Regional WAF in Front of Private AKS](../ingress/03-regional-waf.md)
- [Enterprise Ingress: HTTPS End to Edge](../ingress/06-enterprise-ingress.md)

---

← [API Management in Front of Private AKS APIs](04-apim.md) &nbsp;|&nbsp; [Enterprise Ingress: HTTPS End to Edge](06-enterprise-ingress.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
