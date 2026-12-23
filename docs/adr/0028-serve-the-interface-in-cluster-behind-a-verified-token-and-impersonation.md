# 28. Serve the interface in-cluster behind a verified token and Kubernetes impersonation

Date: 2026-08-23

The interface never decides what a caller may do. On a workstation it uses the caller's own kubeconfig. In the cluster it verifies a signed token on every request and impersonates that user and their groups, so the cluster's RBAC allows or refuses each call. Signing keys are found through the issuer and cannot be set separately, because a second source could vouch for tokens the issuer never signed. The mode is off by default, since the endpoint can rent machines. The cost is that the interface account may impersonate others: unless its permission is narrowed to named users and groups, it can act as anyone in the cluster.

## Rejected

- Trust identity headers from a proxy: any workload that can reach the pod could write them.
- Verify tokens signed with a shared secret: whoever can check such a token can also create one.
- Give the interface its own permissions and check callers in code: a bug there would become a privilege escalation.
- Ask the API server for an access review first: the check and the action would be two calls, the second under horizon's own rights.
- Keep authentication settings in a custom resource: whoever can write it could choose the issuer.
- Create provider Secrets from the interface: users would need rights over Secrets beside the controller's own credentials.
