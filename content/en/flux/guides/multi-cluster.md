---
title: "Multi-cluster deployments"
linkTitle: "Multi-cluster deployments"
description: "How to run Flux across multiple clusters, covering topologies, environment layout, promotion and observability."
weight: 15
---

Flux has no single custom resource for managing multiple clusters.
A multi-cluster setup is built from a few building blocks: a sync path per cluster in Git,
sources shared by several clusters, and remote apply through `.spec.kubeConfig`
when one cluster manages others.

This guide covers the common topologies, environment layout in Git, promotion, phased rollouts,
and telling clusters apart in alerts and metrics.

## Topologies

The two topologies differ in where Flux runs.

```mermaid
flowchart LR
  subgraph Hub["Hub and spoke"]
    direction TB
    G2[(Git repository)]
    H["Management cluster<br>runs Flux"]
    S1["Staging cluster<br>Flux not required"]
    S2["Production cluster<br>Flux not required"]
    G2 -->|"pulled by"| H
    H -->|"applies via kubeConfig"| S1
    H -->|"applies via kubeConfig"| S2
  end
  subgraph Standalone["Flux per cluster"]
    direction TB
    G1[(Git repository)]
    A["Staging cluster<br>runs Flux"]
    B["Production cluster<br>runs Flux"]
    G1 -->|"pulled by"| A
    G1 -->|"pulled by"| B
  end
```

### Flux per cluster

In the standalone topology, each cluster runs its own Flux installation and pulls its
desired state from Git. Bootstrap each cluster against the same repository, using a
different path for each one:

```sh
flux bootstrap github \
    --context=<cluster-context> \
    --owner=<org> \
    --repository=<fleet-repo> \
    --branch=main \
    --path=clusters/<cluster-name>
```

No cluster depends on another cluster's Flux, and each syncs from its own `clusters/<name>`
entry point. The Git repository is still shared, so an outage there stops updates to every
cluster. The trade-off is operational: every cluster has its own Flux installation to upgrade,
monitor and troubleshoot.

### Hub and spoke

In the hub-and-spoke topology, Flux runs on a management cluster (the hub) and
reconciles Kustomizations and HelmReleases that target other clusters (the spokes).
The spokes do not need Flux installed. All Flux objects, including sources, stay on the hub.
A Kustomization applies plain Kubernetes objects to a spoke, and a HelmRelease installs its
chart there. The spoke does not need the Flux CRDs, but it does need the CRDs of the objects
applied to it. A Kustomization or HelmRelease applies to a spoke through `.spec.kubeConfig`,
which supports two authentication methods:

- `.spec.kubeConfig.configMapRef` builds the kubeconfig at reconciliation time from
  parameters in a ConfigMap, using workload identity. This is the recommended method, see
  [secret-less authentication](/flux/components/kustomize/kustomizations/#secret-less-authentication).
- `.spec.kubeConfig.secretRef` reads a static kubeconfig from a Secret, in the `value`
  or `value.yaml` key. Use it for clusters without workload identity, such as clusters
  created with Cluster API, which creates a `<cluster>-kubeconfig` Secret.

The Secret or ConfigMap must be in the same namespace as the Kustomization or HelmRelease.
A Kustomization that applies `apps/production-eu` to a spoke with a static kubeconfig
looks like this. Its `fleet` source reads the repository with the deploy key in the
`flux-system` Secret that `flux bootstrap` creates on the hub:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: fleet
  namespace: flux-system
spec:
  interval: 10m
  url: ssh://git@github.com/<org>/<fleet-repo>
  secretRef:
    name: flux-system
  ref:
    branch: main
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: apps-prod-eu
  namespace: flux-system
spec:
  interval: 10m
  path: ./apps/production-eu
  prune: true
  wait: true
  serviceAccountName: apps-deployer
  sourceRef:
    kind: GitRepository
    name: fleet
  kubeConfig:
    secretRef:
      name: prod-eu-kubeconfig
```

Names are unique per namespace, and all hub objects in this example are in `flux-system`,
so each spoke needs its own Kustomization name, as above. On the spoke, in each namespace the
Kustomization writes to, bind a role to the `apps-deployer` ServiceAccount of `flux-system`; the
target namespaces must exist. Create the ServiceAccount and its namespace there too if you restrict
impersonation as described below. With `wait: true`, the spoke role also needs read access to child
resources such as ReplicaSets. Without `list` on `replicasets`, the health check of a Deployment does
not complete, and no forbidden error is reported.
Also create a ServiceAccount named `apps-deployer` in the Kustomization's namespace on the hub,
without a RoleBinding. On deletion, kustomize-controller looks it up with the hub client, even
though the objects are applied to the spoke. If it is missing, the controller skips pruning and
removes the finalizer, leaving the workloads on the spoke despite `prune: true`.
A HelmRelease keeps its own `spec.kubeConfig` and stays on the hub, so place it in a path that
a Kustomization without `kubeConfig` applies. Its release state is stored on the spoke in
`spec.storageNamespace`, which defaults to the HelmRelease namespace and must exist there.

For the details, see the
[Kustomization remote clusters](/flux/components/kustomize/kustomizations/#kubeconfig-remote-clusters)
and [HelmRelease remote clusters](/flux/components/helm/helmreleases/#kubeconfig-remote-clusters)
sections, the [Cluster API](/flux/components/kustomize/kustomizations/#remote-cluster-api-clusters)
notes, and the [cross-cloud support](/flux/integrations/cross-cloud/) matrix for workload identity.

A hub can also install Flux on a spoke by applying the output of `flux install --export` through
a Kustomization with `.spec.kubeConfig`, after which the spoke runs its own Flux controllers.
If that Kustomization has `prune: true`, deleting it removes what it applied, including the controllers.
Flux objects still on the spoke then have no controller to remove their finalizers, so their CRDs and the
`flux-system` namespace can stay in `Terminating`, and what those objects applied stays on the cluster.
Set `deletionPolicy: Orphan` before deleting it to keep the installation.

The hub topology has trade-offs to plan for:

- The hub is a single point of failure for reconciliation of every spoke.
  If it is down, the spokes keep running their last applied state but are not reconciled.
- The hub must have network access to each spoke API server.
- Deleting a Kustomization with `prune: true`, or a HelmRelease, removes its workloads from
  the spoke. To keep them, set `.spec.deletionPolicy: Orphan` on the Kustomization, or
  `.spec.suspend: true` on either kind, before deleting it. For the controller to remove the
  workloads, the kubeconfig Secret or ConfigMap must still exist when the object is deleted, and for
  a Kustomization with `serviceAccountName`, so must the hub ServiceAccount. Without the Secret,
  a Kustomization stays in deletion and retries, while a HelmRelease is deleted and its release
  remains on the spoke.
- Kubeconfig Secrets give access to the spoke clusters. Restrict who can read them
  and rotate the credentials. Kubeconfigs must embed credentials inline, since references
  to local files are rejected. Exec-based auth plugins and `insecure-skip-tls-verify` are
  dropped silently unless the controller runs with `--insecure-kubeconfig-exec` or
  `--insecure-kubeconfig-tls`. Keep these flags off. See the
  [security best practices](/flux/security/best-practices/).
- `.spec.serviceAccountName` limits only what that object applies to the spoke, not what
  the hub can do. The controller impersonates `system:serviceaccount:<namespace>:<name>` on
  the spoke, in the object's own namespace. The kubeconfig identity needs only the `impersonate`
  verb on `serviceaccounts`. Restrict it with `resourceNames`. This limits names only; to also limit
  the namespace, bind the role with a RoleBinding in the object's namespace, which must then exist on
  the spoke. See the
  [user impersonation](https://kubernetes.io/docs/reference/access-authn-authz/user-impersonation/)
  and [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) docs. The
  `--default-service-account` flag sets a fallback for objects without one, across every
  object the controller reconciles.

## Environments and repository layout

Each cluster has a `clusters/<name>` directory that references the environment overlays for
infrastructure and applications. The [repository structure guide](/flux/guides/repository-structure/)
describes the monorepo and repository-per-environment layouts.

## Promotion strategies

Flux reconciles the revision that each cluster's source points to. Path-based promotion changes
the content under a path on a shared branch. Release pinning and the production branch instead
point the source at a tag, SemVer range or separate branch. The strategies below can be combined.

The `flux-system` GitRepository that bootstrap creates tracks `main`, and the `flux-system`
Kustomization applies the cluster directory from it. Do not edit its `ref` to pin a release or
a production branch: `flux bootstrap`
regenerates `gotk-sync.yaml` and overwrites the change on re-run. Instead, the cluster
directory defines a second source with a different name, `fleet-prod-eu` here, and the workload
Kustomizations reference it. Like the bootstrap source, it reads the repository with the
`flux-system` Secret:

```yaml
# In clusters/prod-eu, pins the release that this cluster runs
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: fleet-prod-eu
  namespace: flux-system
spec:
  interval: 10m
  url: ssh://git@github.com/<org>/<fleet-repo>
  secretRef:
    name: flux-system
  ref:
    tag: v1.4.2
```

The tag, branch or range that the second source points to must exist before the source is
applied, otherwise the source does not become ready.

### Path-based promotion on a single branch

All environments read from `main`. Each has its own overlay, such as `apps/staging` and
`apps/production`, and a change is promoted by a pull request that updates the production
overlay. Changes to a shared base, such as `apps/base`, reach every environment on merge, so
move them into an overlay first, or split the base so that production can be updated separately.

### Release pinning with tags or semver

Production clusters read an artifact that does not change between releases, instead of a branch.
Pin a tag or a SemVer range with `ref.tag` or `ref.semver` on a GitRepository or an
OCIRepository. The OCIRepository below tracks a range:

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: fleet-prod-eu
  namespace: flux-system
spec:
  interval: 10m
  url: oci://ghcr.io/<org>/fleet
  ref:
    semver: ">=1.4.0 <1.5.0"
```

For a private registry, add `spec.secretRef`, see the
[OCIRepository secret reference](/flux/components/source/ocirepositories/#secret-reference).
A workload Kustomization that uses an OCIRepository sets `sourceRef.kind: OCIRepository`.

With an OCIRepository that has `ref.tag: production`, promotion moves that tag. Push the
release, then tag it. The `--path` directory becomes the artifact root:

```sh
flux push artifact oci://ghcr.io/<org>/fleet:1.4.2 \
    --path=./manifests \
    --source="$(git config --get remote.origin.url)" \
    --revision="main@sha1:$(git rev-parse HEAD)"
flux tag artifact oci://ghcr.io/<org>/fleet:1.4.2 --tag production
```

With `ref.semver`, each release is pushed under its version tag, such as `1.4.2`, and the
range selects the highest match. A GitRepository `ref.semver` selects the highest matching Git
tag, such as `v1.4.2`. Staging can use a broader range or a pre-release range.

Ranges skip pre-release versions unless they include a pre-release comparator, such as
`>=1.4.0-0`, for both GitRepository and OCIRepository. For an OCIRepository, `semverFilter` is
a regex that narrows the tags a range considers, for example to release candidates in staging,
see the [SemverFilter example](/flux/components/source/ocirepositories/#semverfilter-example).
The [GitRepository](/flux/components/source/gitrepositories/#reference) and
[OCIRepository](/flux/components/source/ocirepositories/#reference) references list the
other `ref` options.

### Production branch

Production clusters sync a `production` branch with `ref.branch: production`, and a promotion
is merging `main` into it. Development happens on `main` in trunk-based fashion, and the branch
only marks what is released to production. Avoid committing directly to the production branch,
since that makes it diverge from `main`.

### Application version promotion

To promote application versions rather than fleet configuration, use
[image updates to Git](/flux/guides/image-update/) to bump image tags in Git, or the
[GitHub Actions Helm promotion](/flux/use-cases/gh-actions-helm-promotion/) workflow,
which opens a pull request to upgrade the production HelmRelease after staging succeeds.
For progressive delivery inside a cluster, use [Flagger](/flagger/) to shift traffic in
canary steps and roll back when metrics fail.

## Phased rollout across clusters

For a large fleet, group clusters into waves, for example a canary wave and then regional
waves. Each wave pins its own release in its source manifest, and advancing a wave is a pull
request that changes that pin, as in [release pinning](#release-pinning-with-tags-or-semver).
In one hub namespace, each wave's source needs a distinct name, such as `fleet-canary` and `fleet-eu`.

On a hub, `dependsOn` can hold a wave, even across spokes. Set `wait: true` on the gating
Kustomization so that its Ready condition reflects the health of what it applied. For a shared
`sourceRef`, the controller also requires the dependency's last applied revision to match the
current one. With different sources, the built-in check covers the Ready condition and observed
generation only. To also require a version match, set `readyExpr` on the `dependsOn` entry, a
CEL expression over `self` and `dep`. It replaces all of the built-in checks unless the
`AdditiveCELDependencyCheck` feature gate is enabled, so the expression must also check the
Ready condition and `observedGeneration`, and a version check must compare against
`dep.status.lastAppliedRevision`. The [readyExpr example](/flux/components/kustomize/kustomizations/#dependency-ready-expression)
shows the syntax and readiness checks, and compares labels rather than the applied revision.

Across separate Flux instances, Flux does not gate rollouts, so CI holds the next wave. Set
`wait: true` or `healthChecks` on the gating Kustomization, then forward its events to CI with
an Alert that uses a [`githubdispatch` Provider](/flux/components/notification/providers/#github-dispatch)
and an `inclusionList` matching `Health check passed`. Do not wait for "Reconciliation
finished": it carries commit status metadata, which the `githubdispatch` provider drops. The
health check event is emitted only when a previously unhealthy Kustomization recovers or when a
new revision creates or updates objects in the cluster, so a revision that creates or updates
nothing produces no event. The dispatch event type, `Kustomization/<name>.<namespace>`, is the
same in every cluster, so filter on `client_payload.metadata.cluster` and
`client_payload.metadata.revision`, which come from the Alert's `eventMetadata` and the event.
Have CI open the next wave's pull request only after every cluster in the current
wave has reported the revision. Handle duplicate events.

The separate-instance rollout looks like this, with CI as the gate between waves.

```mermaid
flowchart TB
  subgraph W1["Wave 1: canary"]
    C1["canary-1<br>runs Flux"]
    C2["canary-2<br>runs Flux"]
  end
  subgraph W2["Wave 2: EU"]
    C3["prod-eu-1<br>runs Flux"]
    C4["prod-eu-2<br>runs Flux"]
  end
  P1(["PR: pin wave 1 to v1.4.2"]) -->|merged| C1
  P1 -->|merged| C2
  C1 -->|"Health check passed"| CI{{"CI, outside Flux<br>waits for all of wave 1"}}
  C2 -->|"Health check passed"| CI
  CI -->|opens| P2(["PR: pin wave 2 to v1.4.2"])
  P2 -->|merged| C3
  P2 -->|merged| C4
```

## Observability across clusters

Alerts from many clusters need to identify the cluster they come from. In a standalone setup,
each cluster's Alert sets [`.spec.eventMetadata`](/flux/components/notification/alerts/#event-metadata)
to add a cluster identifier to its events. The `slack` Provider is defined separately, see the
[Provider reference](/flux/components/notification/providers/).

```yaml
apiVersion: notification.toolkit.fluxcd.io/v1
kind: Alert
metadata:
  name: fleet-errors
  namespace: flux-system
spec:
  providerRef:
    name: slack
  eventSeverity: error
  eventSources:
    - kind: Kustomization
      name: '*'
    - kind: HelmRelease
      name: '*'
  eventMetadata:
    cluster: prod-eu-1
```

On a hub, one Alert can cover every spoke if its `eventSources` list each kind (Kustomization
and HelmRelease) and each hub namespace. The events for spoke objects come from the hub's
controllers. A fixed `eventMetadata.cluster` would label every spoke's events with the same name.
Instead, annotate each Kustomization or HelmRelease with
`event.toolkit.fluxcd.io/cluster: prod-eu-1`, which the Alert copies into event metadata. Leave
`cluster` out of `eventMetadata` in that case, since `eventMetadata` takes precedence over the
annotation. See
[event metadata from object annotations](/flux/components/notification/alerts/#event-metadata-from-object-annotations).

For metrics, each cluster's Flux controllers expose Prometheus metrics. Prometheus adds
`externalLabels` only to data it sends out, on remote write, federation and alerts. For a
per-cluster Prometheus that remote writes or federates to a central one, set `externalLabels`
(for example `cluster: prod-eu-1`) on each instance. A central Prometheus that scrapes several
clusters adds the label in each scrape job instead, with `relabel_configs` that set
`target_label: cluster` and `replacement: prod-eu-1`. On a hub, the controllers run only there,
so the metrics for spoke objects come from the hub, labelled with the object's `name` and
namespace (`exported_namespace` when scraped with the PodMonitor from the monitoring example
below). Use those labels to tell spokes apart.

See the [monitoring guide](/flux/monitoring/) for the metrics and dashboards. The
[flux2-monitoring-example](https://github.com/fluxcd/flux2-monitoring-example) repository
shows a Prometheus and Grafana stack set up with Flux.

## Reference examples

- [flux2-kustomize-helm-example](https://github.com/fluxcd/flux2-kustomize-helm-example):
  staging and production clusters from one repository, using Kustomize and Helm.
- [flux2-multi-tenancy](https://github.com/fluxcd/flux2-multi-tenancy): a multi-tenant
  cluster layout with tenant-scoped service accounts.
- [flux2-hub-spoke-example](https://github.com/fluxcd/flux2-hub-spoke-example): a management
  cluster reconciling workloads on spoke clusters through `.spec.kubeConfig`.
- [d1-fleet](https://github.com/controlplaneio-fluxcd/d1-fleet) and
  [d2-fleet](https://github.com/controlplaneio-fluxcd/d2-fleet): ControlPlane reference fleets
  for cluster fleet management, built on Flux Operator.
