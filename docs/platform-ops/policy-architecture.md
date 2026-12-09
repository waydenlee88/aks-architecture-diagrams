# Policy: Azure Resource Governance vs Kubernetes Admission

> Two policy layers that are easy to confuse: Azure Policy on ARM resources, and admission control on Kubernetes objects.

**Section:** Platform Operations

<p align="center"><a href="../../assets/diagrams/platform-ops/policy-architecture.png"><img src="../../assets/diagrams/platform-ops/policy-architecture.png" alt="Policy: Azure Resource Governance vs Kubernetes Admission" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/platform-ops/policy-architecture.png) · [All guides](../README.md)

## How to read it

- **Azure resources (1–3):** ARM request → RBAC authorizes the operation → applicable Azure Policy (definition + assignment + effect) → resource provider processes permitted changes.
- **Kubernetes objects (4–6):** `kubectl` request → AKS API authenticates and authorizes → admission (Azure Policy add-on / Gatekeeper constraints) → allow or deny.

## Key takeaways

- Keep the boundaries separate: **RBAC** is who may act, **Azure Policy** governs resource state, **Kubernetes admission** constrains objects, and **NetworkPolicy** controls Pod traffic.
- Policy effects (Audit, Deny, Modify, DeployIfNotExists) are not interchangeable, and not all four run in the Kubernetes webhook.
- Modify and DeployIfNotExists need identity and role prerequisites.
- A Deny is **not retroactive eviction**. Existing objects are audited or remediated.
- Exemptions should be approved, justified and scoped, with an owner and review date.

## Watch out for

- Conceptual diagram. It illustrates the pattern and was not enabled by a real request.
- Compliance reporting is asynchronous, so signals can arrive later.
- No add-on installation is claimed.

## When it breaks: what to check

- Request denied: find which layer denied it (RBAC, Azure Policy, or admission) before changing anything.
- Object rejected at `kubectl apply`: read the Gatekeeper/Azure Policy constraint message.
- Resource created but flagged: that is audit and compliance, not a block.
- Policy not applying: check assignment scope and inheritance.

## Related diagrams

- [Identity: Human Access vs Pod Service Access](../platform-ops/identity-architecture.md)
- [Monitoring: Logs and Metrics Take Different Paths](../platform-ops/monitoring-architecture.md)

---

← [Monitoring: Logs and Metrics Take Different Paths](monitoring-architecture.md)

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
