# Hex Release Notes

## Version 5.1.0 (2026-12-18)
### Minor Release - Code Execution Outside Pickles and Fewer False Positives

**Read the behaviour changes for CI users** in [CHANGELOG.md](./CHANGELOG.md#510---2026-12-18) before upgrading.

- **New `model-code-execution` scanner** (31 scanners, up from 30): Keras Lambda bytecode (CVE-2024-3660 class) and unsafe Keras modules (CVE-2025-1550 class), GGUF chat-template Jinja SSTI (CVE-2024-34359 class), and malicious Python shipped with models. It runs in every default scan, including the pre-trained model gate.
- **False-positive fixes** found by scanning 175 popular Hugging Face models: SSN on bare 9-digit numbers; credit-card numbers inside decimals and tokenizer vocabularies; random GPL detection on Apache licences; keyword heuristics on README and documentation files (now dropped there, and LOW on code); the tokenizer-file skip that never ran; the entropy-analyzer panic (exit 3); CoreML weights reported as lzma; `TorchVersion`; multi-line `torch.load(..., weights_only=True)`.
- **`__torch__.*` can be allow-listed** with `--allow-import`, for TorchScript and rust-bert archives only.
- **The findings-history "Existing findings" count is fixed.**
- **Result on 175 trusted models:** clean scans went from 148 to 167 and incomplete scans from 4 to 0. The 8 that still fail are expected: 5 rust-bert `__torch__.Module` archives (HIGH by design), 2 nvidia BigVGAN repositories with real `torch.load` calls without `weights_only`, and 1 pyannote checkpoint with its own classes.
- **Weekly image refresh:** after each vulnerability DB release, the latest release image is rebuilt with the new DB and pushed as `X.Y.Z`, `latest` and `X.Y.Z-db<YYYYMMDD>`.

**Distribution:** Docker image only, `layerd/hex:5.1.0` and `latest` (`linux/amd64`, `linux/arm64`), signed keyless with cosign. Digest: `sha256:29d49c72251a50f7041f6d2886a45976af6ce849217cdbd7d35f3b8b76909c4a`. Embedded vulnerability DB release: `vulndb-20261218-2112` (db_version `2026.12.18.2110`). [GitHub Release](https://github.com/Layerd-AI/Hex/releases/tag/v5.1.0). No binaries or packages are published.

---

## Version 5.0.0 (2026-12-14)
### Major Release - Fail-Closed Scanning and Offline Signed Vulnerability DB

**Breaking for CI users.** Read the "Breaking/behaviour changes" sections of [CHANGELOG.md](./CHANGELOG.md#500---2026-12-14) before upgrading.

- **Fail-closed scanning:** an incomplete scan is never graded clean; new exit code `3`; `--json` uses the same exit codes as text mode.
- **Static pickle analysis with a default-deny import policy:** unrecognised imports are HIGH and fail the scan; trusted classes can be allowed with `--allow-import` / `--allow-imports-file`.
- **Offline, signed vulnerability database** for Python dependencies (OSV PyPI, Ed25519-signed by Layerd, PEP 440 range-aware). Scans never use the network; `hex update` refreshes it. Release images embed a verified snapshot. The legacy CVE database and the NVD API key are gone. See [docs/vulnerability-database.md](./docs/vulnerability-database.md).
- **Malicious packages** are CRITICAL `MALWARE` findings that always gate.

**Distribution:** Docker image only, `layerd/hex:5.0.0` and `latest` (`linux/amd64`, `linux/arm64`), digest `sha256:e02f1a3c08540941f963e978e667750c4e02b25d7419ae3755cc55c5d35fea1f`, signed keyless with cosign. It embeds the signed vulnerability DB release `vulndb-20261213-2145` (db_version `2026.12.13.2130`). [GitHub Release](https://github.com/Layerd-AI/Hex/releases/tag/v5.0.0). No binaries or packages are published.

---

## Earlier versions (historical)

The sections below describe each version as it was released. They are kept as history and do not describe the current release (v5.1.0) or v5.0.0.

## Version 4.0.1 / 4.0.0 (2026-04-21)
### SBOM generation and false-positive reduction

- Model-card-aware SBOM inventory; CycloneDX 1.5 with `machine-learning-model` components; SPDX 2.3 with a CycloneDX-VEX companion; `--sbom-no-hashes` and `--sbom-max-hash-mb`.
- Pre-trained scanner gate expanded; 284 findings down to 2 on a clean HuggingFace `gpt2` directory.
- 4.0.1: banner shows skipped scanners; new `--all-scanners` flag.

Images `4.0.2` and `4.0.3` still report version 4.0.1; they have no separate release notes. Releases 3.0.1 and 3.0.2 have no changelog entries. See [CHANGELOG.md](./CHANGELOG.md).

## Version 3.0.0 (2026-04-04)
### 🚀 Major Release - Advanced AI Security Suite

#### New Features (18 Advanced Security Scanners)
- **Model Poisoning Detection**: Comprehensive detection of data poisoning, gradient poisoning, and label flipping attacks in training datasets with statistical outlier analysis
- **Federated Learning Security**: Byzantine attack detection, aggregation tampering prevention, and client authentication verification for distributed learning systems
- **Model Extraction Prevention**: API query pattern analysis and rate limiting recommendations to prevent model stealing attempts
- **RAG Security**: Complete security suite for Retrieval Augmented Generation systems including knowledge base poisoning detection, vector database manipulation, and context injection prevention
- **Differential Privacy Verification**: Privacy budget analysis, noise calibration verification, and membership inference attack resistance testing
- **Explainability Attack Detection**: SHAP/LIME manipulation detection, saliency map poisoning identification, and feature attribution tampering prevention
- **Model Watermarking & Fingerprinting**: Embedded watermark detection, model ownership verification, and unauthorized copy identification
- **Quantization & Compression Security**: Bit-flip attack detection, compression-induced vulnerability scanning, and pruning attack identification
- **Multi-Modal Security**: Cross-modal injection attack prevention, image-text alignment manipulation detection, and audio-visual desync attack identification
- **Model Drift & Degradation Monitoring**: Performance degradation detection, distribution shift analysis, and concept drift identification
- **Homomorphic Encryption Compatibility**: FHE-ready model verification, encrypted inference support checking, and secure computation readiness assessment
- **Zero-Knowledge Proof Integration**: Model prediction verification without model disclosure, training data integrity proofs, and privacy-preserving audit trails
- **Synthetic Data Detection**: AI-generated training data identification, deepfake detection in datasets, and data authenticity verification
- **Model Behavior Anomaly Detection**: Runtime behavior monitoring, unexpected output pattern detection, and decision boundary manipulation identification
- **Supply Chain Provenance Tracking**: Blockchain-based model lineage, tamper-evident history tracking, and dependency trust scoring
- **Regulatory Compliance Scanner**: GDPR/CCPA compliance checking, EU AI Act readiness assessment, and bias/fairness auditing
- **Edge Deployment Security**: Model obfuscation verification, side-channel attack resistance testing, and hardware-specific vulnerability detection
- **AutoML Security**: Neural Architecture Search (NAS) poisoning detection, hyperparameter manipulation identification, and automated pipeline vulnerability scanning

#### Enhancements
- Increased total scanner count from 12 to 30 modules
- Enhanced architecture for parallel scanning of multiple security dimensions
- Improved vulnerability detection accuracy with advanced heuristics
- Expanded support for emerging AI/ML attack vectors

#### Breaking Changes
- Scanner registry now requires explicit module registration
- Some CLI flags have been reorganized for better grouping

---

## Version 2.0.0 (2025-12-15)
### 🎯 Enterprise Security Features

#### New Features
- **Adversarial Robustness Scanner**: Analyzes model resilience against FGSM, PGD attacks, and Lipschitz continuity
- **Backdoor Detection**: Neural Cleanse algorithm implementation, activation distribution analysis, and known backdoor signature detection
- **LLM Security**: Comprehensive prompt injection detection, jailbreak prevention, system prompt leakage protection, and excessive agency detection
- **Privacy Leakage Scanner**: PII detection in model weights, model inversion attack resistance, and memorization vulnerability assessment
- **License Compliance**: GPL compliance verification, license compatibility checking, and dependency license analysis

#### Enhancements
- **Real-time CVE Database**: Integration with NVD and OSV databases for live vulnerability feeds
- **CVSS v3.1 Scoring**: Industry-standard vulnerability scoring with EPSS integration
- **SBOM Generation**: Multi-format support (JSON, CycloneDX, SPDX 2.3) with AI/ML metadata
- **Model Card Extraction**: Automatic parsing of README.md, config.json, and model_card.md files
- **Training Metadata Capture**: Framework versions, hyperparameters, and architecture details extraction

#### Performance Improvements
- Parallel scanning with configurable worker pools (default: 4 workers)
- Intelligent file deduplication to prevent redundant scanning
- Memory-efficient streaming for large model files
- Optimized entropy analysis with sliding window approach

#### Bug Fixes
- Fixed false positives in pickle detector for legitimate NumPy arrays
- Resolved memory leak in large file processing
- Corrected SBOM generation for models with special characters in metadata

---

## Version 1.0.0 (2025-09-01)
### 🎉 Initial Public Release

#### Core Features
- **Model Discovery Engine**: Automatic identification of 15+ ML model formats
  - Supported formats: .safetensors, .pth, .onnx, .bin, .h5, .pkl, .joblib, .tf, .tflite, .mlmodel, .pt, .model, .weights, .caffemodel, .pb
- **Pickle Security Scanner**: Deep inspection of pickle files for arbitrary code execution risks
- **Entropy Analyzer**: Statistical analysis to detect hidden malicious payloads
- **Signature Verifier**: Cryptographic verification of model integrity
- **Manifest Scanner**: Dependency vulnerability checking for ML frameworks
- **Metadata Inspector**: Extraction of model training information and parameters

#### Security Capabilities
- **Supply Chain Security**: Detection of vulnerable dependencies and malicious packages
- **CVE Detection**: Basic vulnerability database with known ML framework vulnerabilities
- **Suspicious Pattern Detection**: Identification of common malware indicators in model files
- **Code Execution Prevention**: Detection of unsafe deserialization patterns

#### Output Formats
- Text (human-readable CLI output)
- JSON (machine-readable format)
- Table (formatted vulnerability summary)

#### CLI Features
- Recursive directory scanning
- File and directory support
- Configurable timeout (default: 300 seconds)
- Verbose mode for detailed output
- Skip modules functionality

#### Docker Support
- Alpine-based lightweight container (~64MB)
- Non-root execution (UID 1000)
- Read-only filesystem support
- Security-hardened configuration

#### Initial Compliance
- CWE mapping for detected vulnerabilities
- Basic OWASP Top 10 coverage for AI/ML risks
- Foundation for future compliance features

---

## Upgrade Guide

### From v5.0.0 to v5.1.0
1. Read "Behaviour changes for CI users" in [CHANGELOG.md](./CHANGELOG.md#510---2026-12-18).
2. Update the image and pin it: `docker pull layerd/hex:5.1.0` (or by the digest in the v5.1.0 GitHub Release notes), and verify the signature (see [docs/verifying-images.md](./docs/verifying-images.md)).
3. Expect new findings from the `model-code-execution` scanner. `.py` files that call `os.system`, `os.popen` or `subprocess` with `shell=True` are now HIGH, so a training or tooling repository can start exiting 1. Review the code, or skip the scanner for such repositories with `--skip model-code-execution`.
4. Finding IDs now include the whole file path, so findings recorded by 5.0.0 in the findings history (`~/.layerd-hex/findings.json`) are reported as new once.
5. Keyword-heuristic findings are now LOW (no CVSS score) on code and configuration files and are dropped on documentation files. Update tooling that counts them or filters on their old severity.
6. If you used `--skip` to accept rust-bert or TorchScript archives that import `__torch__.Module`, you can use `--allow-import __torch__.Module` instead.

### From v4.x (or earlier) to v5.0.0
1. Read the two "Breaking/behaviour changes" sections of [CHANGELOG.md](./CHANGELOG.md#500---2026-12-14).
2. Update the image and pin it: `docker pull layerd/hex:5.0.0` (or by digest), and verify the signature (see [docs/verifying-images.md](./docs/verifying-images.md)).
3. Check your CI gating: `--json` now exits 1 on CRITICAL/HIGH findings and 3 on an incomplete scan; exit 2 means an invalid `--vulndb-max-age`. See "Exit Codes" in the README.
4. If you scan scikit-learn/joblib models or full-model saves with custom classes, add an allow-list (`--allow-imports-file`), kept outside the scanned directory.
5. Plan vulnerability DB refreshes: the embedded DB expires 90 days after its snapshot (scans of repositories with Python dependencies then exit 3). Refresh it with `hex update` into a volume, or move to a newer image.
6. Remove what is no longer used: the NVD API key setting, and the files `~/.layerd/hex/vulns.db`, `~/.layerd/hex/vulndb.db` and `~/.layeredhex/vulndb.db`.
7. Update tooling that matches finding titles: the pickle and dependency finding titles changed.

### From v2.x to v3.0.0 (historical)
1. Update Docker image: `docker pull layerd/hex:3.0.0`
2. New scanners are automatically enabled - use `--skip` flag to disable specific modules if needed
3. Review new findings as v3.0.0 detects many additional vulnerability types

### From v1.x to v2.0.0 (historical)
1. Update Docker image: `docker pull layerd/hex:2.0.0`
2. SBOM format has been enhanced - regenerate existing SBOMs for full AI/ML metadata
3. Some CVE IDs have been updated to latest NVD format

### From v1.0.0
- First installation - follow README.md for setup instructions

---

## Version History Summary

| Version | Release Date | Scanners | Major Focus |
|---------|-------------|----------|-------------|
| 5.1.0 | 2026-12-18 | 31 | `model-code-execution` scanner (Keras, GGUF, model Python), false-positive fixes on Hugging Face models |
| 5.0.0 | 2026-12-14 | 30 | Fail-closed scanning, offline signed vulnerability DB, default-deny pickle imports |
| 4.0.1 | 2026-04-21 | 30 | Banner transparency, `--all-scanners` |
| 4.0.0 | 2026-04-21 | 30 | SBOM generation, false-positive reduction |
| 3.0.0 | 2026-04-04 | 30 | Advanced AI Security Suite |
| 2.1.3 | 2026-02-01 | 12 | Bug fixes and stability |
| 2.1.0 | 2026-01-15 | 12 | Performance optimizations |
| 2.0.0 | 2025-12-15 | 12 | Enterprise Security Features |
| 1.2.0 | 2025-11-01 | 7 | Enhanced detection accuracy |
| 1.1.0 | 2025-10-01 | 7 | Docker improvements |
| 1.0.0 | 2025-09-01 | 7 | Initial Public Release |

---

## Roadmap

There is no published roadmap after v5.1.0. The roadmap written in April 2026 (versions 3.1, 3.2 and 4.0: RAG monitoring, a GUI dashboard, MLOps integrations, automated remediation, an enterprise API) was not delivered in that form and has been withdrawn. Planned work is tracked in [GitHub Issues](https://github.com/Layerd-AI/Hex/issues).

---

## Support

For questions, bug reports, or feature requests:
- GitHub Issues: https://github.com/Layerd-AI/Hex/issues
- Enterprise Support: support@layerd.com
- Documentation: https://hex.layerd.com/docs

---

Copyright © 2026 Layerd AI. All rights reserved.