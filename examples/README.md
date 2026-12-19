# CI and deployment examples

| File | What it does |
|------|--------------|
| [`github-actions.yml`](github-actions.yml) | GitHub Actions job: scans the checkout offline and uploads the JSON report |
| [`gitlab-ci.yml`](gitlab-ci.yml) | GitLab CI job using the image directly |
| [`Jenkinsfile`](Jenkinsfile) | Jenkins declarative pipeline stage with a Docker agent |
| [`docker-compose.yml`](docker-compose.yml) | Hardened scan service plus a `hex-updater` service that refreshes the vulnerability DB |
| [`kubernetes-job.yaml`](kubernetes-job.yaml) | Kubernetes Job with a read-only root filesystem and a DB volume |

All examples use `layerd/hex:5.1.0`. In CI, pin the image by digest (printed in each [release](https://github.com/Layerd-AI/Hex/releases)) and verify it first; see [docs/verifying-images.md](../docs/verifying-images.md).

Exit codes are the same in every output mode: `0` clean, `1` a gating CRITICAL/HIGH finding (or a usage error), `2` an invalid `--vulndb-max-age`, `3` an incomplete scan. The JSON report is Hex's own format, not SARIF.
