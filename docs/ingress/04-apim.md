# API Management in Front of Private AKS APIs

> API Management governs API consumers, then forwards to private AKS APIs over a separate gateway from the web/WAF path.

**Section:** Ingress and Traffic Flow

<p align="center"><a href="../../assets/diagrams/ingress/04-apim.png"><img src="../../assets/diagrams/ingress/04-apim.png" alt="API Management in Front of Private AKS APIs" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/ingress/04-apim.png) · [All guides](../README.md)

## How to read it

- API client calls `https://<apim>.azure-api.net/lab/api-a` with a subscription key (HTTPS :443).
- The **APIM policy pipeline** validates the key (401 if invalid), applies a rate limit (429 if exceeded), strips the key, rewrites `/lab/api-a` to `/api-a`, and adds a header.
- APIM, in its own subnet, calls the private gateway at 10.216.1.20 over HTTP.
- Envoy routes `/api-a` and `/api-b` to the private API Services and pods.

## Key takeaways

- A missing or invalid key returns **401 at APIM**. Exceeding the rate window returns **429 at APIM**. Neither reaches AKS.
- `api-a` and `api-b` **share the same quota** in this lab.
- TLS terminates at APIM using the Azure-managed azure-api.net certificate. APIM to application traffic is private HTTP.
- The gateway Service only allows the APIM subnet (`loadBalancerSourceRanges`). Private reachability and API-key governance are separate controls.
- This API path does not pass through Application Gateway/WAF or Front Door.

## Watch out for

- Subscription keys identify API subscriptions. This lab does **not** use Entra ID/JWT end-user authentication.
- The Developer tier is for testing, not a production availability design.
- No extra APIM backend health-probe cadence was recovered.

## When it breaks: what to check

- 401: check the subscription key and that it is attached to the right product/API.
- 429: you hit the rate limit. Remember both APIs share one quota.
- Backend timeout: check that the APIM subnet can reach the private gateway and that the source-range allow-list includes it.
- 404 from the backend: check the URL rewrite and the HTTPRoute prefix.

## Related diagrams

- [Regional WAF in Front of Private AKS](../ingress/03-regional-waf.md)
- [Front Door → Regional WAF → Private AKS](../ingress/05-front-door.md)

---

← [Regional WAF in Front of Private AKS](03-regional-waf.md) &nbsp;|&nbsp; [Front Door → Regional WAF → Private AKS](05-front-door.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
