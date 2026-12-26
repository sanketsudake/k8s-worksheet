# Research notes — Kubernetes v1.38

This edition uses **Kubernetes v1.38.0**, released 2026-12-16.
Checked 2026-12-26 against the [release announcement](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/),
[release notes](https://github.com/kubernetes/kubernetes/blob/release-1.38/CHANGELOG/CHANGELOG-1.38.md)
and [feature gates](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/).
Defaults refer to upstream v1.38.
A distribution can change beta settings.

## Changes for this edition

- **API reads and watches (Chapters 2, 5, 6 and 10).**
  WatchList and its client are stable.
  Compatible [reflectors](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/client-go/tools/cache/reflector.go) can stream the initial snapshot and continue on the same watch.
  The API server can serve consistent GETs from a sufficiently fresh watch cache (`ConsistentGetFromCache`, beta, enabled).
  Compare versions numerically only within one API group and resource type when orderable.
  See [API concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/).
- **[Group scheduling](https://kubernetes.io/blog/2026/12/17/kubernetes-v1-38-workload-aware-scheduling/) (Chapters 3, 11 and 12).**
  Topology-aware placement, CompositePodGroup and Job integration join gang scheduling at beta.
  The gates and `scheduling.k8s.io/v1beta1` API remain disabled by default.
  `GenericWorkload` now also controls workload-aware preemption.
  Deployment integration remains opt-in alpha.
- **Node (Chapter 4).**
  [Pod QoS](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/apis/core/v1/helper/qos/qos.go) uses pod-level CPU or memory settings when present, otherwise app and init containers.
  With LimitedSwap on cgroup v2, equal pod memory requests and limits leave the entire pod without swap.
  Container stop signals are beta and enabled.
  `lifecycle.stopSignal` requires `spec.os.name` and overrides the image stop signal.
  Probes can use cleartext HTTP/2 with `httpGet.protocol: HTTP2` (beta).
  WebSockets are stable and kubectl no longer supports the opt-out variables.
  See [pod lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) and [EndpointSlice conditions](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/#conditions).
- **Controllers (Chapters 5–6).**
  StatefulSet Recreate is available by default at beta, but requires choosing the strategy.
  The [HPA resource client](https://github.com/kubernetes/kubernetes/blob/v1.38.0/pkg/controller/podautoscaler/metrics/client.go) still imports v1beta1.
  See the [metrics pipeline](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/) and [HPA algorithm](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/).
- **Networking (Chapter 7).**
  Strict IP and CIDR validation is stable.
  Existing invalid values may survive, but recreation can fail.
  Check templates as well as live objects.
- **Storage (Chapter 8).**
  The default [six-minute force-detach timeout](https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/) on an unhealthy node can expire while the old writer is still running.
  Verify shutdown before marking the node out of service.
- **Devices and runtime (Chapter 9).**
  Partitionable devices, consumable capacity and device binding conditions are stable.
  `DRAOptionalNodeOperations` and `CRIListStreaming` are beta and enabled.
  A driver can skip node preparation and cleanup.
  A runtime needs streaming RPC support for the kubelet to stream inventory.
- **Upgrade (Chapter 10).**
  The v1.37 → v1.38 example follows the [skew policy](https://kubernetes.io/releases/version-skew-policy/).
  Removed APIs include `metrics.k8s.io/v1alpha1` and `apidiscovery.k8s.io/v2beta1`.
  Removing the `DynamicResourceAllocation` gate leaves DRA available.
  For disaster recovery see [etcd revision bumps and compaction](https://etcd.io/docs/v3.7/op-guide/recovery/).

## Version history

Facts to state correctly (with the version where they became true):

- **DRA (Dynamic Resource Allocation)** became stable in v1.34 with structured parameters.
  The v1.37 extended resource bridge lets DeviceClass map legacy requests to a driver.
  Device taints, claim device status and pod resource health are also available.
  See the v1.38 additions above.
- **kube-proxy nftables mode** became stable in v1.33.
  Linux defaults to iptables.
  SIG Network now [plans to remove IPVS in v1.40](https://kubernetes.io/blog/2026/11/16/ipvs-removal/).
  The kube-dns add-on was deprecated in v1.37.
  CoreDNS still uses the `kube-dns` Service name.
- **Native sidecar containers** (init containers with `restartPolicy: Always`): introduced v1.28, **stable in v1.33**.
- **In-place resize** of container CPU and memory became stable in v1.35.
  Linux pod-level resource budgets and in-place pod-level CPU and memory resize became stable in v1.38.
  In-place resize preserves pod identity but may restart containers depending on resize policy.
- **Server-Side Apply**: GA since v1.22 — safe to describe as the standard mechanism.
- **API Priority and Fairness (APF)**: GA since v1.29.
- **ValidatingAdmissionPolicy (CEL, in-process admission)**: GA since v1.30; **MutatingAdmissionPolicy: GA in v1.36** (beta since ~v1.34). Webhooks remain widely used.
- **[Gateway API v1.6](https://kubernetes.io/blog/2026/08/03/gateway-api-v1-6-release/)** moved TCPRoute and UDPRoute to Standard.
  Ingress remains frozen.
- **User namespaces: GA in v1.36.**
- **Declarative validation for K8s APIs: GA in v1.36** (internal API-machinery improvement — mention only if useful).
- **Server-side sharded list/watch** moved from alpha in v1.36 to beta and enabled in v1.38.
  A controller replica requests a hash range over UID or namespace with `shardSelector`.
  The API server filters its list and watch, including for custom resources.
  This does not partition etcd or assign shards automatically.
- **In-place Pod restart / container restart improvements**: v1.35 work.
- **Extended toleration operators (numeric comparisons): alpha in v1.35** — do not present as usable default.
- **EndpointSlices** replaced Endpoints as the scalable mechanism (Endpoints API deprecated ~v1.33).
- **Decoupled taint manager: stable in v1.34** (node lifecycle controller split — relevant to taint-eviction flow).
- **cgroup v2** is the node baseline: `failCgroupV1` defaults to true since v1.35, so the kubelet refuses to start on a cgroup v1 host without an explicit `failCgroupV1: false` override (KEP-5573). **Memory QoS: beta and on by default in v1.37** — `memory.min` from requests protects requested memory from reclaim; `memory.high` throttling applies only when `memoryThrottlingFactor` is set (default nil).
- etcd: v3 API, revisions/watch/lease model; watch cache in API server serves most watches.

Facts added for the principal's-lens pass (verified Aug 2026):

- **Service mesh** — Istio ambient mode reached GA in Istio 1.24.
  Treat deployment choices as trade-offs, without assuming a market-wide default.
- **AI training schedulers**: Slurm-class schedulers still common for large dedicated training fleets (native gang/topology/fabric scheduling); Kubernetes closes the gap via DRA plus queueing/gang layers (Kueue, Volcano — quota/admission and gang scheduling respectively, often layered). HPC-style features are arriving in production Kubernetes through 2026. Treat "who wins training" as an open bet, not a settled fact.
- **Lineage citations (stable)**: "Large-scale cluster management at Google with Borg" (EuroSys 2015); "Borg, Omega, and Kubernetes" (ACM Queue, 2016).
- **Frontier project status (for Ch 12)**: Crossplane CNCF **Graduated** (Oct 2025) — the "control plane for everything" pattern is mainstream. SpinKube (WASM workloads on K8s): CNCF Sandbox (Jan 2025), active but early — never present WASM as a default. KCP: active project, multi-tenant Kubernetes-like control planes for platform engineering. Karpenter-class node provisioning: name the pattern, make no version claims. Sources: cncf.io project pages, 2026 KubeCon EU coverage.
- The when-not-Kubernetes / tenancy / managed-vs-self-hosted content is judgment framing, not version-sensitive fact.

Facts added for the coverage-additions pass (verified Aug 2026):

- **HPA defaults**: control loop every 15s (`--horizontal-pod-autoscaler-sync-period`); tolerance 0.1 (no scale when current/target is within 10% of 1); downscale stabilization window 300s, upscale 0s; per-HPA `behavior` policies override these; per-HPA configurable `tolerance` (in `behavior`) is GA since v1.37 (alpha v1.33, beta v1.35). **Scale to zero: beta and on by default in v1.37** — `minReplicas: 0` works only with object or external metrics; the HPA records a `ScaledToZero` condition while it holds a workload at zero. The `metrics.k8s.io` API is v1 (stable) since v1.37; the HPA controller still reads v1beta1 in v1.37. Formula: `desired = ceil(current × currentMetric/targetMetric)`; HPA writes only the scale subresource.
- **Version skew** — HA API servers may differ by one minor.
  Scheduler and KCM can lag by one minor, kubelet and kube-proxy by three.
  None may lead the API servers they use.
  kubectl supports one minor either way.
- **ServiceAccount tokens**: projected, audience- and pod-bound tokens via the TokenRequest API; default lifetime 1h, kubelet refreshes before expiry. Auto-created Secret-based tokens are gone since v1.24 (LegacyServiceAccountTokenNoAutoGeneration).
- **[CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)** — more than 100 missed schedules produce a warning.
  The controller still considers the most recent eligible run.
  `startingDeadlineSeconds` bounds the window.
- **ConfigMap and Secret propagation** depends on kubelet sync and cache propagation (watch by default).
  Environment variables and `subPath` mounts do not refresh in place.

Facts added for the v1.37 pass (verified 2026-09-04):

- **Pod certificates and ClusterTrustBundles: GA in v1.37** (KEP-4317, KEP-3257; `certificates.k8s.io/v1` PodCertificateRequest). Mechanism: a `podCertificate` projected volume names a signer; the kubelet generates the private key, creates a PodCertificateRequest, a signer controller fills `status.certificateChain` and `status.beginRefreshAt`, the kubelet writes key and chain into the volume (single credential-bundle file supported) and repeats at refresh time. NodeRestriction lets a node request only for pods it runs that mount that signer. A `clusterTrustBundle` projected volume delivers CA bundles by signer name or label selector. In-core signers cap lifetime at 24h; others at 91 days. No signer ships in core yet.
- **StorageVersionMigration: GA in v1.37**, `storagemigration.k8s.io/v1`, on by default; the built-in migrator controller in kube-controller-manager rewrites stored objects to the current storage version (or encryption key) and reports progress in conditions. Replaces the out-of-tree kube-storage-version-migrator.
- **Resilient watch-cache initialization: GA and locked in v1.37** (KEP-4568): while a cache warms, bounded requests are served and the rest get 429 with Retry-After instead of hitting etcd. **Concurrent watch object decode: beta, on by default in v1.37** (10 workers, ordering preserved; a CRD conversion webhook may see up to 10 concurrent calls during cache init). **etcd RangeStream: beta, on by default in v1.37** — the watch cache fills from etcd as a stream at one pinned revision; needs etcd 3.7, falls back to unary Range on older etcd.
- **Manifest-based admission control config: beta in v1.37** — webhooks and CEL policies loaded from `staticManifestsDir`, enforced from API-server startup, working while etcd is unavailable, and able to protect the in-API admission objects from modification.
- **Stale controller mitigation: beta since v1.36, extended to the HPA controller in v1.37** — a controller records the resourceVersion of its own write and requeues until its informer has caught up (read-your-writes); a circuit-breaking variant does a live GET before disruptive decisions (node lifecycle).
- **Gang scheduling / workload-aware scheduling: beta in v1.37** — Workload and PodGroup APIs in `scheduling.k8s.io/v1beta1`, workload-aware preemption, PodGroups as queue entities. The `GenericWorkload` gate is **off by default** — describe as in-tree direction, not default behavior. CompositePodGroup, Job `spec.scheduling`, and the WAS controller framework are alpha.
- **Node declared features: GA in v1.37** — `.status.declaredFeatures` on Nodes lets the control plane handle version skew per feature.
- **Container restart rules** (per-container `restartPolicy` with exit-code rules for regular containers): beta and on by default since v1.35.
- **Static pods cannot reference Secrets or ConfigMaps** (`configMapRef`, `secretRef`, and similar); the `PreventStaticPodAPIReferences` opt-out gate is removed in v1.37, so the rejection is unconditional.
- **`PodReadyToStartContainers` pod condition: GA in v1.37** (true once the sandbox and network are ready).
- **SELinuxMount and SELinuxChangePolicy: GA and on by default in v1.37** — volumes mount with `-o context=` instead of a recursive relabel when the CSIDriver sets `seLinuxMount: true`; one mount carries one context, so pods with different labels sharing a volume on one node can fail to start; `seLinuxChangePolicy: Recursive` on the pod restores the old behavior. No effect without SELinux.
- **Storage capacity scoring for dynamic provisioning: beta in v1.37** behind `StorageCapacityScoring` (on by default). **PVC `Unused` condition: beta, on by default in v1.37.** **Volume health monitor: alpha again in v1.37** (four new CSI RPCs). CSI attach limits in the cluster autoscaler: beta, opt-in.
- **StatefulSet `maxUnavailable`: on by default again in v1.37** (switched off in v1.36.x after a bug). StatefulSet `Recreate` update strategy: alpha in v1.37.
- **`metrics.k8s.io/v1`: stable in v1.37**; same schema as v1beta1; `kubectl top` prefers v1; HPA controller still uses v1beta1.
- **KYAML: stable in v1.37** — a strict YAML subset; `kubectl get -o kyaml`.
- **cAdvisor-less CRI stats: beta in v1.37 but off by default** — the kubelet summary API is still fed by cAdvisor unless `PodAndContainerStatsFromCRI` is enabled.
- **kubectl** deprecated `run --filename` in v1.37.

Writing rule: give the version only when it matters for correctness or is likely to come up in interview ("GA since v1.34"), otherwise describe behavior as current. Never describe alpha features as default behavior.

Sources: kubernetes.io release blogs for v1.34 (2025-08-27), v1.35 (2025-12-17), v1.36 (2026-04-22), v1.37 (2026-08-26) and its sneak peek (2026-07-31); v1.37 feature blogs (metrics API GA 08-27, pod certificates 08-28, storage version migration 08-31, etcd RangeStream 09-01, HPA scale to zero 09-02, DRA updates 09-03); the v1.36 server-side sharded list/watch blog (2026-05-06); kubernetes/kubernetes CHANGELOG-1.37.md; the feature-gates reference page; kubernetes.io DRA updates posts (v1.33, v1.34); nftables kube-proxy blog (2025-02). For the coverage-additions facts (verified 2026-08): kubernetes.io HPA walkthrough and algorithm docs, releases/version-skew-policy, cron-jobs concepts page, security/service-accounts, configure-pod-configmap tasks page.
