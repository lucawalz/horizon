# 17. Replace the CLI burst saga with an in-cluster CapacityLease controller

Date: 2026-08-02

Rented capacity is requested as a `CapacityLease`: how much, where, for how long and for which workload. A controller in the cluster compares that request with what exists on every pass, so cleanup runs again after a crash. Before, the process that created the servers also cleaned up, and killing it left them running and billed. Now several layers remove a machine: a finalizer added before the first provider call, ownership and deadline labels written in the create call, a collector that deletes expired machines without a live lease, and launch and registration timeouts. Deletion counts as done only when the provider reports the machine absent. The cost is a controller to operate where a binary on a laptop used to be enough.

## Rejected

- Keep the command-line flow and harden its rollback: a killed process runs no rollback, and a state file would be one more record that can disagree with the cluster and the provider.
- Drive Terraform from the command line: it reconciles only when someone applies it, and needs state and a local checkout.
- Operate through Cluster API: this was tried. It brings its own management stack and needed a workaround for a control plane managed elsewhere.
- Scale on load, with a built-in watch loop or an autoscaler: a lease starts from a deadline, not from pending work.
- Build on Karpenter as a library: its core is driven by demand, which a lease does not need. Only its cleanup ideas were taken.
