# Supply Chain Attestation for Hex Docker Images

## Overview

Release images of `layerd/hex` are built, scanned, pushed and signed by one GitHub Actions workflow in Layerd's internal build repository. This page describes what each release image carries and how to verify it. It describes v5.1.0; earlier versions of this page described attestations that were never produced (cosign CycloneDX and SLSA attestations, SLSA Level 3 claims), and those claims have been removed.

## What a release image carries

### 1. Cosign signature (keyless)

- The pushed multi-arch digest is signed with cosign v3, keyless: the signing certificate is issued by Sigstore's Fulcio to the GitHub Actions OIDC identity of the release workflow, and the signature is recorded in the Rekor transparency log.
- The Sigstore bundle is stored in the registry as an OCI referrer of the image.
- The `X.Y.Z`, `latest` and `sha-<commit>` tags all point to the signed digest.
- The workflow runs `cosign verify` with the pinned identity right after signing; any failure fails the release.

### 2. BuildKit provenance and SBOM attestations

- The image is pushed with `provenance: true` and `sbom: true` (docker/build-push-action), so BuildKit attaches a provenance attestation and an SBOM attestation to the image index.
- These are BuildKit attestations, not cosign attestations: they are not signed with cosign, and `cosign verify-attestation` does not apply to them.

### 3. Embedded, verified vulnerability database

- The image embeds a signed vulnerability database release from [Layerd-AI/layerd-hex-vulndb](https://github.com/Layerd-AI/layerd-hex-vulndb/releases). The Dockerfile verifies its Ed25519 signature against the keyring compiled from the same source tree before embedding it; an unsigned or tampered file fails the build.
- The labels `com.layerd.hex.vulndb.release` and `com.layerd.hex.vulndb.version` name it (v5.0.0: `vulndb-20261213-2145`, `2026.12.13.2130`; v5.1.0: `vulndb-20261218-2112`, `2026.12.18.2110`).

### 4. Pre-release checks

- Base images (`alpine:3.25`, `golang:1.26.12-alpine3.25`) are pinned by digest; every action in the workflow is pinned to a commit SHA.
- Before pushing, the workflow checks the embedded database, the NOTICE file and the licence label, and scans the image with Grype; a CRITICAL finding stops the release.

## Verification Instructions

### Prerequisites

Install [cosign](https://github.com/sigstore/cosign) v3, the version the workflow signs with (older versions may not find a bundle stored as an OCI referrer), and Docker with Buildx.

### Verify the image signature

```bash
# v5.1.0 (v5.0.0 was sha256:e02f1a3c08540941f963e978e667750c4e02b25d7419ae3755cc55c5d35fea1f)
cosign verify layerd/hex@sha256:29d49c72251a50f7041f6d2886a45976af6ce849217cdbd7d35f3b8b76909c4a \
  --certificate-identity "https://github.com/Layerd-AI/layerd-hex/.github/workflows/docker-release.yml@refs/heads/main" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

- Verify by **digest**, and pull or deploy by the same digest.
- The identity string names Layerd's internal release workflow, which builds and signs every release image. It is a fixed value to copy exactly as shown, not a page you can open.
- The identity is exact: the workflow file at the ref the release was dispatched from. v5.1.0 and v5.0.0 were dispatched from `main` (`@refs/heads/main`); a release dispatched from a tag ends in `@refs/tags/vX.Y.Z`. The notes of each [GitHub Release](https://github.com/Layerd-AI/Hex/releases) print the digest and the exact identity.
- Do not use `--certificate-identity-regexp` with the bare repository URL: it accepts a signature from any workflow on any branch of the repository.

### Inspect the BuildKit attestations

```bash
# Digest and platforms
docker buildx imagetools inspect layerd/hex:5.1.0

# Provenance and SBOM
docker buildx imagetools inspect layerd/hex:5.1.0 --format '{{ json .Provenance }}'
docker buildx imagetools inspect layerd/hex:5.1.0 --format '{{ json .SBOM }}'
```

### Inspect the embedded vulnerability database

```bash
docker inspect --format '{{ index .Config.Labels "com.layerd.hex.vulndb.release" }}' layerd/hex:5.1.0
docker run --rm --network none layerd/hex:5.1.0 update --status
```

## Automation example

```bash
#!/bin/bash
# verify-deployment.sh: verify before deploying
set -euo pipefail

DIGEST="sha256:29d49c72251a50f7041f6d2886a45976af6ce849217cdbd7d35f3b8b76909c4a"
IDENTITY="https://github.com/Layerd-AI/layerd-hex/.github/workflows/docker-release.yml@refs/heads/main"

cosign verify "layerd/hex@${DIGEST}" \
  --certificate-identity "${IDENTITY}" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com > /dev/null

docker pull "layerd/hex@${DIGEST}"
echo "Signature verified for layerd/hex@${DIGEST}"
```

## Troubleshooting

### Signature verification fails
- Check that you verify the digest the release notes name, not a locally built image.
- Check the identity: `@refs/heads/main` vs `@refs/tags/vX.Y.Z` must match how the release was dispatched.
- Check that the OIDC issuer is `https://token.actions.githubusercontent.com`.

### Certificate identity mismatch
Copy the identity from the release notes; do not guess it.

## Tools and Resources

- cosign: https://github.com/sigstore/cosign
- Sigstore: https://sigstore.dev
- Docker Buildx attestations: https://docs.docker.com/build/metadata/attestations/
- SLSA: https://slsa.dev

## Support

- GitHub Issues: https://github.com/Layerd-AI/Hex/issues
- Email: support@layerd.com
