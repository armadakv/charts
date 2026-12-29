# Changelog
---
## v0.1.2

### Bugfixes
* With `serviceAccount.create: false` the CronJob now uses the ServiceAccount named by `serviceAccount.name` instead of ignoring it.
* Mount only `ca.crt` from the CA secret; a referenced Armada API TLS secret also holds the server private key.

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
