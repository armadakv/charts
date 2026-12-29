# armada-console

Helm chart for [Armada Console](https://github.com/armadakv/console), a web UI for browsing data and monitoring an
[Armada](https://github.com/armadakv/armada) cluster.

## Install

```bash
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
* `armada.token` and `armada.tls.ca` follow the `secretKind` convention of the other charts (`plaintext`,
  `sealedSecret`, `ref`, `none`). With `ref` the `value` is an existing secret name (keys `token` and `ca.crt`).
* Armada chart with `api.tls.mode=certificate`/`secret` stores the CA in the `<name>-api-cert` secret under `ca.crt`.
* All values are documented in [values.yaml](values.yaml); other console settings can be passed through `extraEnv`.
