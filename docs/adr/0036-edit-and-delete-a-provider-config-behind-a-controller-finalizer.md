# 36. Hold a provider config behind a controller finalizer while a lease names it

Date: 2026-08-26

Every `ProviderConfig` carries a finalizer, and the controller releases it only when no lease names the configuration. horizon tears a lease down with the credentials the configuration points to, so deleting it early would leave machines running until their own watchdog fires. The finalizer covers every client, including `kubectl` and GitOps tools. A refused deletion shows as a condition that names the leases. Editing stays allowed while leases run, because rotating a credential during a long lease has to work, and a running machine keeps the maximum lifetime recorded for it. The cost is that configurations must be deleted before horizon is uninstalled; afterwards nothing releases the finalizer.

## Rejected

- Check only in the web interface: `kubectl` and every other client would bypass it. The interface still checks, but only to give a clear answer.
- Refuse the deletion with an admission webhook: it needs a server, a certificate and a failure policy, and breaks when horizon is down.
- Block only while a lease is active: a lease being torn down needs the credentials most.
- Block edits as well: a leaked or expired credential could not be replaced during a lease.
