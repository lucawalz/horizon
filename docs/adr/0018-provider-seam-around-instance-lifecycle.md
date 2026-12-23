# 18. Redesign the provider seam around instance lifecycle and capabilities

Date: 2026-08-02

The provider interface creates, reads, lists and deletes single named instances, and reports what the provider can guarantee. Leases need this because ownership and deadlines belong to individual machines. The capability report drives a decision: some providers keep billing a machine until an API call deletes it, so a lease is refused when the provider cannot stop billing by itself and no node credential is configured. The refusal applies only to new leases, so it never blocks the removal of existing machines. A shared conformance suite defines the contract, and an implementation refuses to delete anything without horizon's label. All providers share one `ProviderConfig` kind with one typed block each, and credentials are always references to Secrets.

## Rejected

- Scale a count of servers: a count cannot be owned, adopted or expired, and it hid a create that failed halfway.
- Keep the narrow interface and special-case providers in the controller: the controller would need the provider knowledge the interface exists to hide.
- Document capabilities instead of reporting them: nothing would enforce them, and the difference decides whether a machine stops costing money.
- Follow Cluster API's infrastructure contract: it assumes the rest of the Cluster API objects.
- One resource kind per provider: useful for providers shipped by others, which horizon does not have.
