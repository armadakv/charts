# Changelog
---
## v0.5.4

### Improvements
* Fix the Helm repository URL in the README (`https://armadakv.github.io/charts`), refresh the install example and notes, and fix the chart icon URL. Add `sources`.

### Bugfixes
* `api.tls.clientCertAuth` had no CA to verify client certificates against: `api.tls.ca` was never written and `--api.ca-filename` was never set. With `mode: plaintext` the API certificate secret now holds `ca.crt` from `api.tls.ca`, and with `clientCertAuth` enabled the server reads `ca.crt` from that secret.

---
## v0.5.3

### Bugfixes
* Fix rendering with `api.tls.mode: certificate`, which failed on the undefined `api.externalLoadBalancer` value. The value is now defined and documented.
* With `serviceAccount.create: false` the StatefulSet now uses the ServiceAccount named by `serviceAccount.name` instead of ignoring it.

---
## v0.5.2

### Improvements
* Bump to v0.5.2 armada server version, which renames all metrics to the `armada_` prefix (`regatta_*` becomes `armada_*`, `raftnode_*` becomes `armada_raftnode_*`, `transport_*` becomes `armada_transport_*`). Update dashboards and alerting rules.
* The example `prometheusRules` use the new metric names; they previously queried `dragonboat_raftnode_*` and `dragonboat_transport_*`, which Armada never exposed.

---
## v0.5.1

### Improvements
* Bump to v0.5.1 armada server version, which fixes a QUIC connection leak in cluster gossip (memory and goroutines grew with uptime) and builds the image with cgo on `distroless/base-debian13`. Finish rolling upgrades from v0.5.0 promptly: after one to two hours of mixed versions, gossip push-pulls to v0.5.0 peers start timing out.

---
## v0.5.0

### Improvements
* Bump to v0.5.0 armada server version, which adds the Watch API. Watches are served on the existing API port; the server's `--watch.*` flags keep their defaults and can be set through `extraArgs`.

---
## v0.4.0

### Improvements
* Bump to v0.4.0 armada server version (fixes GC on follower clusters and writes after a restore from backup).

### Breaking changes
* Remove the `raft.snapshotRecoveryType` value and the `--raft.snapshot-recovery-type` flag, which the armada server no longer supports: replicas always exchange checkpoint snapshots. A cluster still using the `snapshot` type must switch to `checkpoint` before upgrading.

---
## v0.3.2

### Improvements
* Bump to v0.3.1 armada server version (fixes follower recovery without a shared snapshot store).
* Add `serviceAccount.annotations`, e.g. for IRSA access to an S3 shared store.

---
## v0.3.1

### Improvements
* Remove the `replication.maxSnapshotRecvBytesPerSecond` value and the `--replication.max-snapshot-recv-bytes-per-second` flag, which is no longer supported by the armada server (follower mode failed to start).

---
## v0.3.0

### Improvements
* Bump to v0.3.0 armada server version.
* Allow installation on Kubernetes versions with a pre-release suffix (e.g. EKS `v1.32.x-eks-...`).
* Only render `externalTrafficPolicy` on the replication service for `LoadBalancer`/`NodePort` types, allowing `ClusterIP` service type without clearing the policy.

### Breaking changes
* Remove the `replication.logCacheSize` value and the `--replication.log-cache-size` flag, which is no longer supported by the armada server.

---
## v0.5.0

### Improvements
* Bump to v0.5.1 armada server version.
* Remove the dragonboat settings.
* Add additional options to API service.

---
## v0.4.3

### Improvements
* Add support for extra templated manifests.
* Remove the "external" loadbalancer.
* Add additional options to Replication and Api service.

---
## v0.4.2

### Improvements
* Add support for NetworkPolicy.

---
## v0.4.1

### Improvements
* Bump to release image version.

---
## v0.4.0

### Improvements
* Compatibility with `v0.4.x` Armada series.
* Extracted the backup cron into standalone chart.

---
## v0.3.2

### Improvements
* Add ability to specify different types of workdir for backup CronJob.

### Bugfixes
* Fix backup in rootless mode.

---
## v0.3.1

### Improvements
* Default to `v0.3.2` armada.
* Fixed replication leader address parameter.

---
## v0.3.0

### Improvements
* Compatibility with `v0.3.x` Armada series.
* Added ability to specify `podSecurityContext`.
* The container now start as rootless by default.

---
## v0.2.4

### Improvements
* When the replication is turned off on the leader its configuration is completely removed from the statefulset.

---
## v0.2.3

### Improvements
* Default image version changed to `v0.2.1`.
* Fix `replication.logCacheSize` parameter.

---
## v0.2.2

### Improvements
* Default image version changed to released version.
* Support for `raft.port` and `raft.snapshotRecoveryType` added.

---
## v0.2.1

### Improvements
* Added kubeVersion to Chart.yaml
* Added icon to Chart.yaml
* Added auto-generation of TLS certificates for better quickstart experience.

---
## v0.3.0

### Improvements
* Support of v0.2.x series of Armada
* Support for securityContext settings
* Support for constraining temp usage

### Bugfixes
* Fixes the initialMembers setting when installing into namespace different from armada.

---
## v0.1.5

### Improvements
* Added CHANGELOG.md.
* Added support for PodDisruptionBudget policy/v1

---
## v0.1.4

### Improvements
* Added auto-generated documentation.
* Exposed flags `raft.maxInMemLogSize`, `raft.maxRecvQueueSize`, and `raft.maxSendQueueSize`.

### Bugfixes
* Fixed default image tag.

---
## v0.1.3

### Bugfixes
* Fixed the `spec.jobLabel` and `spec.selector.matchLabels` in the service monitor object.

---
## v0.1.2

### Breaking changes
* Removed `Values.kafka.*` values and flags.

---
## v0.1.1

### Bugfixes
* Changed the type of `Values.api.externalLoadBalancer.loadBalancerSourceRanges` to a list.

---
## v0.1.0

This is the initial release of Armada Helm Chart.
