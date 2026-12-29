# Armada Helm Charts

Helm charts for the distributed key-value store [**Armada**](https://github.com/armadakv/armada).

```bash
helm repo add armada https://armadakv.github.io/charts
helm repo update
```

| Chart | Description | Docs |
|-------|-------------|------|
| [armada](charts/armada) | Armada cluster (leader or follower) | [README](charts/armada/README.md), [CHANGELOG](charts/armada/CHANGELOG.md) |
| [armada-backup](charts/armada-backup) | CronJob backing up an Armada cluster to S3 | [README](charts/armada-backup/README.md), [CHANGELOG](charts/armada-backup/CHANGELOG.md) |
| [armada-console](charts/armada-console) | [Armada Console](https://github.com/armadakv/console) web UI | [README](charts/armada-console/README.md), [CHANGELOG](charts/armada-console/CHANGELOG.md) |

See the [Armada documentation](https://armadakv.io/docs) for more information about Armada.

## Development

* `make test` renders every chart with its default values.
* `make docs` regenerates the chart READMEs with [helm-docs](https://github.com/norwoodj/helm-docs) from
  `README.md.gotmpl` and the `# --` comments in `values.yaml`. Commit the generated READMEs.
* Every change to a chart needs a `version` bump in its `Chart.yaml` and a `CHANGELOG.md` entry; CI runs
  [chart-testing](https://github.com/helm/chart-testing) lint and install on the changed charts.
* Merging to `master` publishes new chart versions with [chart-releaser](https://github.com/helm/chart-releaser).
