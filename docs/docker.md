# Running Hex with Docker

This page describes how to run the published image `layerd/hex`. For an overview, tags and options, see the [README](../README.md).

## Quick Start

```bash
# Scan with the published image
docker run --rm -v $(pwd):/scan:ro layerd/hex:5.1.0 /scan

# Refresh the vulnerability database into a volume (the only step that needs network)
docker run --rm -v hex-data:/home/hex/.layerd/hex layerd/hex:5.1.0 update
```

## Image details

- Multi-arch (`linux/amd64`, `linux/arm64`), Alpine runtime pinned by digest, static binary at `/usr/local/bin/hex`
- User `hex` (uid/gid 1000); `HOME=/home/hex`, `TMPDIR=/tmp/hex`, working directory `/scan`
- Includes `bash`, `git`, `curl`, `openssh-client` and `ca-certificates`
- `/usr/share/doc/hex/NOTICE` (vulnerability data attribution); labels `com.layerd.hex.vulndb.version` and `com.layerd.hex.vulndb.release` name the embedded database

## Security Features

### Build
- Multi-stage build; only the static binary, timezone data and NOTICE reach the final image
- Digest-pinned base images and an exact, verified Go toolchain and module set
- The embedded vulnerability database is verified before it is embedded

### Runtime
- Non-root user
- Works with a read-only root filesystem if `/tmp/hex` is a tmpfs (Hex spools decompressed data in `$TMPDIR`)
- Works with `--cap-drop=ALL` and `no-new-privileges`
- Health check: `hex --version`
- Scans never use the network; only `hex update` does

### Image scanning
Release images are scanned with Grype before they are pushed; a CRITICAL finding stops the release. To scan an image yourself:

```bash
grype layerd/hex:5.1.0
trivy image layerd/hex:5.1.0
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `HEX_TIMEOUT` | `300` | Scan timeout in seconds (positive integer); `--timeout` wins |
| `HEX_VULNDB_MAX_AGE` | `90` | Vulnerability DB expiry in days (1-3650) or `off` |
| `HEX_VULNDB_DIR` | `~/.layerd/hex` | Directory of the installed vulnerability DB (scans and `hex update`) |
| `HEX_VULNDB_URL` | GitHub releases of `Layerd-AI/layerd-hex-vulndb` | Base URL used by `hex update` (https only) |
| `NO_COLOR` | unset | Disable coloured output |

## Docker Compose Usage

[`examples/docker-compose.yml`](../examples/docker-compose.yml) defines two services: `hex` (scans `./models`) and `hex-updater` (profile `update`, runs `hex update` into the shared `hex-data` volume).

```bash
# Scan ./models
docker compose -f examples/docker-compose.yml up hex

# Scan another directory with the hex service's settings
docker compose -f examples/docker-compose.yml run --rm -v "$PWD/models:/scan:ro" hex /scan

# Install or refresh the vulnerability database in the hex-data volume
docker compose -f examples/docker-compose.yml --profile update run --rm hex-updater
```

A new database is published weekly, so a daily or weekly refresh is enough.

## Volumes and Persistence

| Path | Purpose | Mount |
|------|---------|-------|
| `/scan` | Directory to scan | read-only bind mount |
| `/home/hex/.layerd/hex` | Installed vulnerability DB (`vulndb-v1.bin`, written by `hex update`) | named volume, for example `hex-data` |
| `/home/hex/.layerd-hex` | Findings history (`findings.json`, used for "new/existing" counts and `--clear`) | optional |
| `/tmp/hex` | Temporary files (`$TMPDIR`) | tmpfs when the root filesystem is read-only |

Older files (`~/.layerd/hex/vulns.db`, `~/.layerd/hex/vulndb.db`, `~/.layeredhex/vulndb.db`) are no longer read and can be deleted.

```yaml
volumes:
  - ./my-models:/scan:ro             # read-only mount for security
  - hex-data:/home/hex/.layerd/hex   # persistent vulnerability DB
```

## Production Deployment

### Kubernetes Example (scan job)

Hex is a command-line scanner: it runs once and exits. Run it as a Job, not a Deployment.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: hex-scan
spec:
  backoffLimit: 0
  template:
    spec:
      restartPolicy: Never
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      containers:
      - name: hex
        image: layerd/hex:5.1.0
        args: ["/scan", "--json", "--output", "/output/report.json"]
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop:
              - ALL
        resources:
          limits:
            memory: "1Gi"
            cpu: "1"
          requests:
            memory: "256Mi"
            cpu: "250m"
        volumeMounts:
        - name: scan-data
          mountPath: /scan
          readOnly: true
        - name: hex-data
          mountPath: /home/hex/.layerd/hex
        - name: output
          mountPath: /output
        - name: tmp
          mountPath: /tmp/hex
      volumes:
      - name: scan-data
        persistentVolumeClaim:
          claimName: scan-data-pvc
      - name: hex-data
        persistentVolumeClaim:
          claimName: hex-data-pvc
      - name: output
        emptyDir: {}
      - name: tmp
        emptyDir: {}
```

A complete manifest is in [`examples/kubernetes-job.yaml`](../examples/kubernetes-job.yaml). Size the `tmp` volume for your models: decompressing a large compressed pickle can use up to 2 GiB of temporary space per file. Refresh `hex-data` with a separate Job that runs `args: ["update"]` with network access.

## Troubleshooting

### Permission issues
```bash
# The image runs as uid 1000: make a named volume writable for it
docker run --rm -v hex-data:/data alpine chown -R 1000:1000 /data
```

### Scans exit 3 with an expired database
Use a current image tag, refresh the `hex-data` volume with `hex update`, or see [vulnerability-database.md](vulnerability-database.md).

## Security Checklist

- [ ] Pin the image by version or digest
- [ ] Verify the cosign signature (see [verifying-images.md](verifying-images.md))
- [ ] Run as non-root (the default)
- [ ] Read-only root filesystem with a tmpfs on `/tmp/hex`
- [ ] Drop all capabilities, set `no-new-privileges`
- [ ] Mount the scan target read-only
- [ ] Refresh the vulnerability database regularly (`hex update`)

## License

Apache 2.0 with the Commons Clause. See [LICENSE](../LICENSE) and [NOTICE](../NOTICE).

## Support

For issues or questions:
- GitHub Issues: https://github.com/Layerd-AI/Hex/issues
- Email: support@layerd.com
