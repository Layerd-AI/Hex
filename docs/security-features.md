# Hex Security Features - CVE, CVSS, and CWE Support

## Overview

Hex reports findings with industry-standard identifiers where they apply: CVE and advisory IDs for vulnerable dependencies, CVSS v3.1 scores, and CWE weakness categories. This page describes what Hex v5.1.0 actually fills in.

## Security Metrics Provided

### 1. Advisory and CVE IDs (dependency findings)
- Python dependencies are matched against an offline, signed copy of the OSV PyPI advisories (GitHub Advisory Database, PyPA Advisory Database, OSS-Fuzz and OpenSSF Malicious Packages).
- Each finding names the advisory ID and, when the advisory has one, its CVE alias, for example `Vulnerable dependency: torch 2.5.1 (GHSA-53q9-r3pm-6pq6 / CVE-2025-32434)`.
- The `cve` field holds the CVE ID; `metadata.advisory_id` holds the advisory ID; `references` links to the advisory on osv.dev.

### 2. CVSS (Common Vulnerability Scoring System)
- **Version**: CVSS 3.1 (`cvss.version`, `cvss.vector_string`, `cvss.base_score`, `cvss.base_severity`).
- Dependency findings carry the advisory's CVSS v3 vector when it has one.
- Model-file findings (for example pickle findings) carry a CVSS vector that Hex assigns to that finding type.

### 3. CWE (Common Weakness Enumeration)
- Model-file findings carry CWE IDs, for example:
  - `CWE-502`: Deserialization of Untrusted Data (pickle imports)
  - `CWE-94`: Code Injection
  - `CWE-915`: Improperly Controlled Modification of Dynamically-Determined Object Attributes
- Dependency findings do not carry CWE IDs.

### 4. EPSS
- The `epss` field is set only by some heuristic scanners, as a fixed estimate per finding type. Hex does not download EPSS data from FIRST, and dependency findings have no EPSS value.

## Example Output

A dependency finding in the JSON report (abridged: `severity`, `description`, `confidence`, `remediation` and, when the advisory has a CVSS v3 vector, `cvss` are left out; `...` values depend on the advisory data):

```json
{
  "id": "dep-GHSA-53q9-r3pm-6pq6-torch-<file hash>",
  "type": "VULNERABILITY",
  "title": "Vulnerable dependency: torch 2.5.1 (GHSA-53q9-r3pm-6pq6 / CVE-2025-32434)",
  "file_path": "/work/requirements.txt",
  "cve": "CVE-2025-32434",
  "references": ["https://osv.dev/vulnerability/GHSA-53q9-r3pm-6pq6"],
  "metadata": {
    "category": "...",
    "package": "torch",
    "version": "2.5.1",
    "advisory_id": "GHSA-53q9-r3pm-6pq6",
    "fixed_versions": ["..."],
    "match": "..."
  }
}
```

For a real, complete report (a malicious pickle), see "Output Examples" in [README.md](../README.md).

## Vulnerability Database

### Coverage
Python dependencies are checked against an offline, signed copy of the OSV PyPI advisories
(GitHub Advisory Database, PyPA Advisory Database, OSS-Fuzz and OpenSSF Malicious Packages),
published weekly and refreshed with `hex update`. Scans never use the network. Hex no longer
uses the NVD API or an NVD API key. See
[vulnerability-database.md](vulnerability-database.md).

Model files are checked separately, for example for unsafe deserialization (CWE-502) in
pickle data, by static opcode analysis.

### Severity Mapping
Dependency findings use the advisory's severity. Where a CVSS score is used, the standard bands apply:

| CVSS Score | Severity Level |
|------------|---------------|
| 0.1 - 3.9  | LOW          |
| 4.0 - 6.9  | MEDIUM       |
| 7.0 - 8.9  | HIGH         |
| 9.0 - 10.0 | CRITICAL     |

Malicious packages are always CRITICAL `MALWARE` findings.

## Usage Examples

### Basic scan
```bash
hex /path/to/models -v
```

### JSON output for integration
```bash
hex /path/to/models --json > security-report.json
```

### Generate an SBOM with vulnerability data
```bash
hex /path/to/models --sbom model-sbom.cdx.json --sbom-format cyclonedx
```

With Docker, replace `hex` with `docker run --rm -v /path/to/models:/scan:ro layerd/hex:5.1.0` and scan `/scan`.

## Security Best Practices

### Based on CWE Analysis

1. **CWE-502 (Deserialization)**:
   - Never load pickle/joblib files from untrusted sources
   - Use `torch.load(weights_only=True)` for PyTorch
   - Prefer SafeTensors format

2. **CWE-94 (Code Injection)**:
   - Validate model sources
   - Use sandboxed environments
   - Verify signatures of what you download

## Integration with CI/CD

Hex exits `0` (complete, no CRITICAL/HIGH), `1` (CRITICAL/HIGH findings or a usage error), `2` (invalid `--vulndb-max-age`) or `3` (incomplete scan), in every output mode. A plain scan step therefore fails the job on findings.

### GitHub Actions example
```yaml
- name: Scan AI Models
  run: hex . --json --output scan-results.json
```

### Pre-commit hook
```bash
#!/bin/bash
hex . --json --output /tmp/hex-report.json > /dev/null
status=$?
if [ "$status" -ne 0 ]; then
  echo "Hex exited $status (1 = CRITICAL/HIGH findings, 3 = incomplete scan). Commit blocked."
  jq '.results[] | select(.severity == "CRITICAL" or .severity == "HIGH") | .title' /tmp/hex-report.json
  exit 1
fi
```

## Compliance and Reporting

### Supported Standards
- **CVE IDs**: in dependency findings; the CycloneDX SBOM links each CVE to its NVD page
- **MITRE CWE**: weakness categorisation of model-file findings
- **FIRST CVSS v3.1**: standardised scoring
- **CycloneDX 1.5 and SPDX 2.3**: SBOM generation

### Export Formats
- Scan reports: text, table, JSON
- SBOM: JSON, CycloneDX 1.5, SPDX 2.3 (SPDX output gets a CycloneDX-VEX companion file when there are findings)
