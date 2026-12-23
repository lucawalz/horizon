# 22. Generate cloud-init rather than build a node image

Date: 2026-08-05

horizon renders the cloud-init document that turns a stock image into a cluster node, and builds no machine images. The operator stores the rendered document in a Secret, and the image is chosen separately in the `ProviderConfig`, so either can change without the other. The document finds the processor architecture on the booted server, because one configuration can boot several. It pins the Kubernetes version it installs, because an unpinned install could put a node ahead of its control plane. The cost is that a stored document is never rendered again automatically: after a control plane upgrade the operator has to replace it. Images that already carry Kubernetes or have a read-only `/etc/systemd/system` are handled by options of the generator.

## Rejected

- Build an image with Kubernetes and the agent installed: every architecture and Kubernetes distribution would need its own build, and images age while leases last hours.
- Let each operator write the join step by hand: the documented placeholders alone did not say how to join a cluster, and no server built from them ever joined one.
- Send unusual images to a fully hand-written document: that path carries no agent, so it loses the teardown guarantee.
