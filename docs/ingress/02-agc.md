# Application Gateway for Containers (AGC)

> AGC is an Azure-hosted Layer 7 proxy configured from Gateway API objects. It is not traditional Application Gateway.

**Section:** Ingress and Traffic Flow

<p align="center"><a href="../../assets/diagrams/ingress/02-agc.png"><img src="../../assets/diagrams/ingress/02-agc.png" alt="Application Gateway for Containers (AGC)" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/ingress/02-agc.png) · [All guides](../README.md)

## How to read it

- Client resolves the AGC frontend hostname and sends HTTP :80 for `/app-a` or `/app-b`.
- The **AGC public frontend** matches the Gateway HTTP listener and applies HTTPRoute path rules.
- AGC sends traffic to the ready endpoints behind Service `test-app-a` or `test-app-b` (pod port 5678).
- The response returns over the same proxied connections: pod → AGC → client.

## Key takeaways

- Traffic is processed by AGC **outside the AKS worker nodes**.
- The in-cluster **ALB controller** and ExternalDNS do not receive the application request. They only handle configuration and DNS.
- Gateway + HTTPRoute + Services/EndpointSlices → ALB controller → Azure AGC configuration.
- The ApplicationLoadBalancer resource associates AGC with a dedicated subnet.
- Services give stable backend references and ready-pod discovery. Do not assume traffic passes through the Service ClusterIP.

## Watch out for

- Do **not** infer HTTPS or WAF protection from the product name. This lab was HTTP-only, and the recorded security rule was adjusted to permit the lab path.
- Exact AGC health-probe settings were not recovered.
- A `.test` DNS name needs a lab resolver override. The Azure frontend hostname uses normal DNS.

## When it breaks: what to check

- No response: check that the Gateway and HTTPRoute are accepted and that the ALB controller is healthy.
- Wrong backend: check HTTPRoute path rules and the Services they reference.
- 502/503: confirm pods are ready so EndpointSlices contain endpoints.
- DNS mismatch: check what ExternalDNS wrote (CNAME plus ownership TXT).

## Related diagrams

- [Routing Evolution: LoadBalancer → NGINX → Gateway API](../ingress/01-routing-evolution.md)
- [Regional WAF in Front of Private AKS](../ingress/03-regional-waf.md)

---

← [Routing Evolution: LoadBalancer → NGINX → Gateway API](01-routing-evolution.md) &nbsp;|&nbsp; [Regional WAF in Front of Private AKS](03-regional-waf.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
