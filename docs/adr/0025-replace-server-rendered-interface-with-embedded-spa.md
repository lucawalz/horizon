# 25. Replace the server-rendered web interface with an embedded single-page application

Date: 2026-08-21

The web interface is a React application built ahead of time and embedded in the horizon binary. Its build output is committed to the repository. That looks wrong but is deliberate: `go build` from a plain checkout, the container image and the release all produce the full binary without a JavaScript toolchain. CI rebuilds the output and fails when it differs from the committed files. The cost falls on interface changes, which need the toolchain and produce large diffs. A build tag leaves the interface out. `kubectl` stays a complete client, because the lease resource is the API and its printer columns show the state that matters.

## Rejected

- A terminal interface: it was built and removed. It changed infrastructure by prompt beside a declarative API, and k9s already shows the printer columns to terminal users.
- Printer columns alone: too little for a tool built around a countdown, where seeing the remaining time at a glance is most of the value.
- Server-rendered templates with htmx: this shipped first, but offered no component set, so every new view built its own controls.
- Build the interface during the image build and the release: both would need Node, and a plain `go build` would no longer give a working binary.
- Serve the interface as a separate artifact: that means a second thing to deploy for a tool that promises one.
