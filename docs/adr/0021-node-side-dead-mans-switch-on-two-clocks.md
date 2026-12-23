# 21. Guarantee teardown with a node-side dead man's switch on two clocks

Date: 2026-08-03

The generated cloud-init starts an agent on each leased server that deletes the server through the provider API. Every other cleanup path needs the controller, the API server and the network at once, and those can fail together. The agent fires at the earlier of two clocks: a deadline the controller renews on the server's own `Node` object, and a maximum lifetime counted from the agent's start on a clock that changes to the system time cannot move. The renewed deadline can therefore shorten a machine's life but never extend it past the maximum. A node that loses the cluster destroys itself once its last known deadline passes, even if it is healthy. The price is a token that can delete servers, stored on a machine that also runs workloads.

## Rejected

- Clean up from the cluster only: one failure can disable every layer at once.
- Push the deadline to the node: it needs the controller alive at the moment it may not be, and inbound access to the machine.
- Use one clock: a wall clock can be changed, and a fixed lifetime alone cannot follow a lease.
- Power the server off: Hetzner bills a server until it is deleted.
- Rely on a deadline at the provider: Hetzner, the only provider so far, offers none.
- Ship a separate agent binary: a second artifact to release and keep in step.
