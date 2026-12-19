# Security Policy

## Reporting a vulnerability

Please report security problems in Hex (the scanner or the `layerd/hex` image), including detection bypasses, privately by email to **support@layerd.com** with "SECURITY" in the subject. Do not open a public issue for them.

Include the Hex version (`docker run --rm layerd/hex:<tag> --version`), the image digest, and a minimal reproduction. Do not send live malware: describe how to build the sample, or send it in a password-protected archive and give the password separately.

## Supported versions

Only the latest release receives fixes. It is rebuilt weekly with the newest vulnerability database, so `docker pull layerd/hex:<latest version>` also refreshes the embedded data.

| Version | Supported |
|---------|-----------|
| 5.1.x   | yes       |
| < 5.1   | no        |

## Verifying what you run

Release images are signed keyless with cosign. See [docs/verifying-images.md](docs/verifying-images.md).
