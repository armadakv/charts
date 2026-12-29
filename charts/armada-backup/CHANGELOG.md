# Changelog
---
## v0.1.3

### Improvements
* Fix the Helm repository URL in the README (`https://armadakv.github.io/charts`), refresh the install example and notes, and fix the chart icon URL. Rewrite the chart description and add `sources`.

---
## v0.1.2

### Bugfixes
* With `serviceAccount.create: false` the CronJob now uses the ServiceAccount named by `serviceAccount.name` instead of ignoring it.
* Mount only `ca.crt` from the CA secret; a referenced Armada API TLS secret also holds the server private key.
* Fix `source.ca.secretKind: sealedSecret`: the sealed CA secret was created from `source.token` (whenever the token was sealed) instead of `source.ca`.

### Improvements
* Add `serviceAccount.annotations`, e.g. for IRSA access to the S3 bucket.

---
## v0.5.0

### Improvements
* Bump to release image version.

---
## v0.4.2

### Improvements
* Bump to release image version.

---
## v0.4.1

### Bugfixes
* Fixed creation of serviceaccount.

---
## v0.4.0

This is the initial release of Armada Backup Helm Chart.
