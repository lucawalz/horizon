# 31. Identify what a lease owns by its UID

Date: 2026-08-25

Nodes and moved workloads carry two labels that look redundant. One marks the category: a node is burst capacity, or a workload is on it. The other holds the UID of the lease that owns the object. While only the category was checked, two leases running at once could use each other's nodes, and one lease's teardown could restore the other's workloads and evict its pods. Scheduling, restore and readiness now follow the UID. The category label keeps one fixed value because nodes join with it before any lease has claimed them, and the controller's node cache selects on it. A workload marked by an older version without an owner counts as unclaimed, so any lease can still restore it.

## Rejected

- Put the lease into the category label's value: a node sets that label at boot, before it is matched to a lease, and one join document serves every lease.
- Identify the owner by lease name: a name can be reused after a lease ends, a UID cannot. The burst taint and its toleration still use the name, which the taint already carried.
- Store the owner inside the saved placement data: a label selector could not find it, and ownership would be lost if the data were unreadable.
- Let leases check each other for overlap at teardown: that treats the symptom and leaves the shared marker in place.
