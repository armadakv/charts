# armada-console

![Version: 0.1.1](https://img.shields.io/badge/Version-0.1.1-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.1.0-rc.3](https://img.shields.io/badge/AppVersion-0.1.0--rc.3-informational?style=flat-square)

Armada Console is a web UI for browsing data and monitoring an Armada cluster: tables, key-value pairs,
cluster members and performance metrics.

**Homepage:** <https://armadakv.io>

## Install

```bash
helm repo add armada https://armadakv.github.io/charts
helm repo update
helm install armada-console armada/armada-console \
  --set armada.url=https://armada-api:8443 \
  --set armada.token.secretKind=ref \
  --set armada.token.value=armada-tables-token \
  --set armada.tls.ca.secretKind=ref \
  --set armada.tls.ca.value=armada-api-cert

kubectl port-forward svc/armada-console 8080:8080
```

The console has no authentication of its own: keep the Service `ClusterIP` and use `port-forward`, or protect the
Ingress before exposing it.

## Notes

* Runs as a single-replica StatefulSet. Scraped metrics are kept in a TSDB (1 day retention) on a PVC; set
  `persistence.enabled=false` to use an `emptyDir` instead.
* `armada.token` and `armada.tls.ca` follow the `secretKind` convention (`plaintext`, `sealedSecret`, `ref`, `none`).
  With `ref` the `value` is an existing secret name (keys `token` and `ca.crt`). Changes to chart-managed secrets roll
  the pod; secrets referenced with `ref` are not watched.
* The `armada-tables-token` secret exists when the `armada` chart has `tables.enabled=true`.
* With the `armada` chart, the `<name>-api-cert` secret holds `ca.crt` with `api.tls.mode=certificate` (when the
  issuer provides it), `plaintext` (`api.tls.ca`) or `none` (you create the secret). With `auto` it has no `ca.crt`.
* Other console settings can be passed through `extraEnv`.

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| coufalja |  |  |
| jsfpdn |  |  |

## Source Code

* <https://github.com/armadakv/console>
* <https://github.com/armadakv/charts>

## Requirements

Kubernetes: `>= 1.25.0-0`

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| additionalPodLabels | object | `{}` | additionalPodLabels: Optional map of additional pod labels |
| affinity | object | `{}` | affinity: The full content of the pod `affinity` |
| armada.discoveryInterval | string | `"30s"` | discoveryInterval: How often is the cluster membership re-read via the seed URL (`0` disables). |
| armada.tls.ca | object | `{"secretKind":"none","value":""}` | ca: Custom CA certificate used to verify the Armada API certificate. |
| armada.tls.ca.secretKind | string | `"none"` | secretKind:   May be one of:   - sealedSecret: Use if you have SealedSecrets support on your cluster. (https://sealed-secrets.netlify.app/)   - plaintext: Use to create Opaque Secret from the plaintext PEM.   - ref: Use to reference an existing secret, `value` is the secret name, the key is `ca.crt`.   - none: Use the system CA pool, nothing is mounted.      Secret example:         apiVersion: v1        kind: Secret        metadata:          name: armada-api-cert        data:          ca.crt: LS0tLS1CRUdJTi...  |
| armada.tls.ca.value | string | `""` | value: Based on the secretKind it may be the literal PEM, the SealedSecret to create or a reference to existing secret. |
| armada.tls.insecure | bool | `false` | insecure: Disable the server certificate verification (not recommended). |
| armada.tls.serverName | string | `""` | serverName: Override TLS SNI / certificate hostname. |
| armada.token | object | `{"secretKind":"none","value":""}` | token: Bearer token used to authenticate against the Armada API (tables/maintenance token). |
| armada.token.secretKind | string | `"none"` | secretKind:   May be one of:   - sealedSecret: Use if you have SealedSecrets support on your cluster. (https://sealed-secrets.netlify.app/)   - plaintext: Use to create Opaque Secret from the plaintext.   - ref: Use to reference token from existing secret, `value` is the secret name, the key is `token`.   - none: No token is used.      Secret example:         apiVersion: v1        kind: Secret        metadata:          name: armada-tables-token        data:          token: c2VjcmV0LXRva2Vu  |
| armada.token.value | string | `""` | value: Based on the secretKind it may be literal token, the SealedSecret to create or a reference to existing secret. |
| armada.url | string | `"https://armada-api:8443"` | url: Armada API address, the scheme decides whether TLS is used (`http://`, `https://`). |
| enableServiceLinks | bool | `false` | enableServiceLinks: Kubernetes service-link variables are not read by the console, disabled to keep the environment clean. |
| extraEnv | list | `[]` | extraEnv: Additional environment variables of the console container, e.g. `ARMADACONSOLE_METRICS__SCRAPEINTERVAL` |
| extraObjects | list | `[]` | extraObjects: Additional objects to render, each item is a YAML object (templated with `tpl`). |
| fullnameOverride | string | `""` | fullnameOverride: String to fully override `"armada-console.fullname"` |
| image.imagePullPolicy | string | `"IfNotPresent"` | imagePullPolicy: ref: https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy |
| image.repository | string | `"ghcr.io/armadakv/console"` | repository: Default image repository |
| image.tag | string | `""` | tag: Override to use different image version, defaults to the chart `appVersion` prefixed with `v` |
| imagePullSecrets | list | `[]` | imagePullSecrets: For the images. |
| ingress.annotations | object | `{}` | annotations: Ingress annotations |
| ingress.className | string | `""` | className: ingressClassName |
| ingress.enabled | bool | `false` | enabled: Create an Ingress |
| ingress.hosts | list | `[]` | hosts: Ingress hosts |
| ingress.tls | list | `[]` | tls: Ingress TLS configuration |
| nameOverride | string | `""` | nameOverride: Provide a name in place of `armada-console`. |
| nodeSelector | object | `{}` | nodeSelector: Map of nodeSelector labels for the console pod |
| persistence.accessModes | list | `["ReadWriteOnce"]` | accessModes: Access modes of the volume |
| persistence.enabled | bool | `true` | enabled: Keep the metrics in a PersistentVolumeClaim, otherwise an emptyDir is used and metrics are lost on restart. |
| persistence.size | string | `"1Gi"` | size: Size of the volume |
| persistence.storageClass | string | `""` | storageClass: StorageClass of the volume, empty uses the cluster default. |
| podAnnotations | object | `{}` | podAnnotations: Optional map of pod annotations |
| podSecurityContext | object | `{"fsGroup":65532,"runAsGroup":65532,"runAsNonRoot":true,"runAsUser":65532}` | podSecurityContext: The full content of the spec.securityContext |
| priorityClassName | string | `""` | priorityClassName: Defines the priorityClassName of the console pod. |
| resources | object | `{"limits":{"memory":"512Mi"},"requests":{"cpu":"100m","memory":"256Mi"}}` | resources: Define the resources of the container |
| securityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"privileged":false,"readOnlyRootFilesystem":true}` | securityContext: The full content of the container.securityContext |
| service.annotations | object | `{}` | annotations: Service annotations |
| service.port | int | `8080` | port: Service port |
| service.type | string | `"ClusterIP"` | type: Service type |
| serviceAccount.create | bool | `true` | create: Create the ServiceAccount for the console |
| serviceAccount.name | string | `""` | name: ServiceAccount name override, default: `"armada-console.fullname"` |
| tolerations | list | `[]` | tolerations: Defines tolerations for the console pod |
