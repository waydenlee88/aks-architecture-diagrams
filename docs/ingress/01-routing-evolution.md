# Routing Evolution: LoadBalancer → NGINX → Gateway API

> How one AKS lab moved from a plain LoadBalancer Service, to managed NGINX, to the Gateway API with managed Istio/Envoy.

**Section:** Ingress and Traffic Flow

<p align="center"><a href="../../assets/diagrams/ingress/01-routing-evolution.png"><img src="../../assets/diagrams/ingress/01-routing-evolution.png" alt="Routing Evolution: LoadBalancer → NGINX → Gateway API" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/ingress/01-routing-evolution.png) · [All guides](../README.md)

## How to read it

- **Stage 1:** Client → Azure public L4 load balancer → LoadBalancer Service → pod. No L7 gateway and no path rules.
- **Stage 2:** Client → public L4 LB → managed **NGINX** pods (Ingress API) → application pods. NGINX picks `/app-a` or `/app-b`.
- **Stage 3:** Client → public L4 LB → **Envoy** gateway pods (Gateway + HTTPRoute, class `approuting-istio`) → the same application pods.
- DNS and configuration are separate traffic. They are not request hops.

## Key takeaways

- The rows are **alternatives in time**. Never chain NGINX, Envoy and AGC into one request path.
- The application pods stayed the same across all three migrations.
- Ingress, Gateway and HTTPRoute objects configure a controller and proxy. They are not packet-processing hops.
- A ClusterIP Service is not always an extra hop. The proxy can dial discovered pod endpoints directly.
- Azure public DNS resolves the cloudapp.azure.com name to the stage's public IP. DNS does not carry HTTP.

## Watch out for

- All three stages were HTTP-only.
- NGINX was a migration stage, not the final design. Managed NGINX support ends November 2026 (per the diagram).
- The `.test` DNS zone used for ExternalDNS was undelegated, so normal public resolvers cannot find it. Use an explicit authoritative lookup or a local DNS override.
- Azure LB probes are separate from application requests. Readiness removes unready endpoints and liveness restarts failing containers.

## When it breaks: what to check

- Name does not resolve: check whether you are using the Azure-assigned hostname or an undelegated lab zone.
- 404 after migrating: confirm the new Gateway and HTTPRoute exist and reference the right Services.
- Traffic reaches the LB but not the app: look at proxy pod readiness, then Service endpoints.
- Old ingress still answering: confirm the previous controller was actually removed.

## Related diagrams

- [Application Gateway for Containers (AGC)](../ingress/02-agc.md)
- [Regional WAF in Front of Private AKS](../ingress/03-regional-waf.md)

---

← [Advanced Private AKS Platform (Lab 3)](00-lab3-architecture.md) &nbsp;|&nbsp; [Application Gateway for Containers (AGC)](02-agc.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
