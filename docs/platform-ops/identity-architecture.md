# Identity: Human Access vs Pod Service Access

> Two separate identity stories: how a person reaches the Kubernetes API, and how a Pod reaches an Azure service with workload identity.

**Section:** Platform Operations

<p align="center"><a href="../../assets/diagrams/platform-ops/identity-architecture.png"><img src="../../assets/diagrams/platform-ops/identity-architecture.png" alt="Identity: Human Access vs Pod Service Access" width="100%"></a></p>

[Open full-size PNG](../../assets/diagrams/platform-ops/identity-architecture.png) · [All guides](../README.md)

## How to read it

- **Human access (1–3):** choose authentication (Microsoft Entra sign-in or a local certificate) → the AKS API verifies the credential → Kubernetes authorizes through native RBAC or Azure RBAC for Kubernetes.
- **Pod access (4–6):** projected ServiceAccount JWT → Entra federated identity credential (FIC) token exchange → Pod SDK calls Azure Blob with the resulting token.

## Key takeaways

- **Authentication identifies a caller. Authorization decides what that caller may do.**
- A federated credential is not a role grant. The Pod still needs a role such as *Storage Blob Data Reader*, scoped to the container it needs.
- Federation must match **exactly**: issuer (the cluster OIDC issuer), subject (`system:serviceaccount:<ns>:<sa>`) and audience (`api://AzureADTokenExchange`).
- Identities are distinct: the control-plane managed identity provisions via ARM, the kubelet identity pulls images, and CSI drivers use only the identity configured for them.
- This is a Pod SDK route, not a Blob CSI mount or a PVC route.

## Watch out for

- Conceptual diagram. It illustrates the pattern and was not enabled by a real request. The original resource group and cluster were not found on 2026-11-06.
- Never display JWT values.
- DNS, TCP or TLS can fail before HTTP even starts.

## When it breaks: what to check

- HTTP 401: inspect the token and authentication (issuer, subject, audience).
- HTTP 403: inspect the role assignment, its scope, and service network rules.
- Neither status code alone proves root cause. Locate the failed boundary first.
- Token exchange fails: re-check the FIC values character by character.

## Related diagrams

- [Monitoring: Logs and Metrics Take Different Paths](../platform-ops/monitoring-architecture.md)
- [Policy: Azure Resource Governance vs Kubernetes Admission](../platform-ops/policy-architecture.md)

---

[Monitoring: Logs and Metrics Take Different Paths](monitoring-architecture.md) →

<sub>Learning notes from lab environments. Not official Microsoft guidance; views are my own. Hostnames, IDs and public IPs are replaced with placeholders.</sub>
