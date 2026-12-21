# ADR 0002 · One Authoring Console, multiple hosts

**Proposed · 2026-12-21.** This record supersedes the [Operational Console one-pager](2026-10-29-operational-console-one-pager.md) and amends the frontend composition in [ADR 0001](0001-authoring-console.md#frontend-composition). The connection, identity, storage and publishing decisions in ADR 0001 still apply.

## Context

The October proposals described two consoles. A read-only Operational Console would run as an OpenShift dynamic plugin and show topology, definitions and instance history. A separate Authoring Console would handle setup, authoring, publishing, execution and instance lifecycle. Shared read-only views would connect the two.

We will build one console instead. Users in every environment need the same journey, from an installed operator to a running workflow. Maintaining a reduced plugin alongside the full application would mean two feature sets, two test matrices and a growing list of actions that work in one place but not the other.

## Decision

Build a single Authoring Console with the full feature set and embed it in several hosts. A host decides where the console runs and how it connects. It does not decide what the console can do. In every host, the connected user's permissions determine which actions are available.

| Host | Status | Shell and navigation | Kubernetes identity | Gateway access | Delivery |
| --- | --- | --- | --- | --- | --- |
| Local launcher | Accepted in ADR 0001 | The console's own shell | Selected kubeconfig context, held by the loopback launcher process | Launcher calls the discovered gateway address | Node.js single executable with the bundled web assets |
| Standalone web app | Accepted in ADR 0001 as direct browser mode | The console's own shell | URL and short-lived token held in session memory | Browser calls the gateway Route directly | The same static assets on a web host |
| OpenShift Console plugin | Proposed | OpenShift Console navigation, project selector and theme | The logged-in OpenShift user | Console service proxy to the gateway Service | Dynamic plugin registered by a `ConsolePlugin` resource, with assets served by a cluster workload |


### Host contract

The console core is host-independent. It must not import the OpenShift Console SDK, launcher modules or any other host-specific API. Each host provides an adapter that supplies:

- **Session and identity:** the active cluster, the user's display identity and what ends a session. A context change, logout or cluster switch clears in-memory credentials, pending requests, cached results and write confirmations, as ADR 0001 requires.
- **Kubernetes transport:** discovery, read, dry-run, write and watch/refetch against the active cluster, using that host's identity.
- **Gateway transport:** gateway discovery and calls for topology, definitions, history, execution and instance lifecycle.
- **Navigation:** route registration, deep links and namespace selection. In OpenShift, the console follows the Console's project selector. In its own shell, the console owns the namespace picker.
- **Shell and theme:** the frame around the console's screens and the active light or dark theme. In OpenShift, both come from the Console. In its own shell, the console provides the frame and the theme switch. Core screens and editors follow the theme they are given.
- **Storage:** where UI preferences and workflow drafts are kept. The storage rules in ADR 0001 apply in every host, including keeping credentials and execution payloads out of storage.

The core owns every screen: setup, workflow editing, publishing, topology, history, execution and instance actions. A host adapter contains no product screens. Connecting to a cluster is host setup, not a product screen: the launcher and the standalone web app each provide their own connection step, and the OpenShift plugin needs none because the user is already logged in. The core receives a session once the host has connected. If a screen is hidden in one host, that is a capability or permission result shown with a reason, not a separate build.

### Build outputs

One codebase produces each host's artifact. The web bundle serves both the launcher and the standalone web app, as it does today. The plugin bundle packages the same core with the OpenShift adapter, in the module federation format that OpenShift dynamic plugins require. The host's shared modules, such as React and PatternFly, must satisfy the console's own dependency ranges. A host can't introduce its own copy of a screen.

## Carried over from the Operational Console one-pager

- Topology comes from the gateway's `GET /v1/topology`, tracked by [logic-operator#79](https://github.com/kubesmarts/logic-operator/issues/79). Its response must not include secret values, credentials or connection strings, and it marks optional infrastructure that can't be verified as unknown or unavailable.
- The plugin follows OpenShift and PatternFly design conventions, and it shows useful loading, empty, forbidden and partial-topology states.
- Installing Logic Operator deploys and registers the plugin. The documentation covers any Console enablement step.

## References

- [OpenShift dynamic plugins](https://docs.redhat.com/en/documentation/openshift_container_platform/4.22/html/web_console/dynamic-plugins): `ConsolePlugin`, service proxy and `consoleFetch`.
- [OpenShift Console dynamic plugin SDK](https://github.com/openshift/console/tree/main/frontend/packages/console-dynamic-plugin-sdk): plugin APIs, shared modules and compatibility guidance.
- [ADR 0001](0001-authoring-console.md): connection, identity, storage, publishing and release contract.
