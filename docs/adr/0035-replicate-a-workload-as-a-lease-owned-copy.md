# 35. Replicate a workload as a lease-owned copy

Date: 2026-08-25

A lease can add replicas of a running workload without touching it. In replicate mode it creates a second Deployment on the leased nodes and deletes it at teardown. The copy's pods keep the original's labels, so an existing Service sends traffic to both. Everything else that selects those labels also counts the copy's pods. Where that would harm the original, as with an autoscaler, the workload is skipped and the lease reports why. A disruption budget only causes a warning. The mode cannot be changed during a lease, and the lease records which mode it used, because moving and copying are undone in opposite ways.

## Rejected

- Raise the original's replica count: pods reach leased nodes only if their template tolerates the taint, and editing the template restarts every replica, at the start and again at the end.
- Give the copy its own labels: the existing Service would no longer reach it, which is the point of the mode.
- Leave cleanup to the owner reference: it acts when the lease object is deleted, and an expired lease can stay in the cluster.
- Copy autoscaled workloads with a warning: the autoscaler would count the extra pods and scale the original down.
