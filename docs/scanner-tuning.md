# Scanner Tuning Guide - Reducing False Positives

This guide describes the options Hex v5.1.0 has for reducing noise and handling legitimate models that fail the scan. Hex has no configuration file (there is no `hex-config.yaml`) and no confidence or severity threshold option: tuning is done with command-line flags and by filtering the JSON report.

> History: an earlier version of this page (before v4.0) analysed a ~90% false-positive rate on pre-trained models such as GPT-2 and proposed code changes. Those changes were made in v4.0.0 (context-aware scanner gating, PII validation, tokenizer/vocabulary file handling; 284 findings down to 2 on a clean `gpt2` directory). The proposals are no longer listed here; see the v4.0.0 entry in [CHANGELOG.md](../CHANGELOG.md).

## 1. Pre-trained model gate (automatic)

When Hex detects a published pre-trained model (for example a HuggingFace directory with `config.json`, tokenizer files and weights) and no training artefacts, it skips scanners whose checks describe training-pipeline or deployment-runtime defences. The banner shows it:

```
Scanners: 11 active  (20/31 skipped — not applicable to pre-trained model; use --all-scanners to override)
```

Skipped for pre-trained models: `adversarial-robustness`, `backdoor-detector`, `model-poisoning-detector`, `edge-deployment-security`, `model-drift-degradation`, `model-watermark-fingerprint`, `quantization-compression-security`, `supply-chain-provenance`, `regulatory-compliance`, `synthetic-data-detection`, `model-extraction-prevention`, `explainability-attack-detection`, `model-behavior-anomaly`, `homomorphic-encryption-compatibility`, and, unless the model shows the matching indicators, `differential-privacy-verification`, `zero-knowledge-proof-integration`, `rag-security`, `federated-learning-security`, `automl-security` and `multi-modal-security`.

- `--verbose` lists each skipped scanner.
- `--all-scanners` runs all of them anyway (more findings, many of them inherent ML properties).
- If you scan your own training pipeline, keep training artefacts (optimizer state, training logs) in the target; Hex then treats it as training and runs these scanners.

## 2. Skip scanners by name

```bash
docker run --rm -v /models:/scan:ro layerd/hex:5.1.0 /scan \
  --skip zero-knowledge-proof-integration,differential-privacy-verification,homomorphic-encryption-compatibility
```

Names are the ones Hex prints (for example `entropy-analyzer`, `metadata-inspector`, `privacy-leakage`, `llm-security`). Do not skip `pickle-detector` or `manifest-scanner` unless you mean to: they carry the malicious-pickle and dependency checks. With `--skip manifest-scanner`, `vuln_db.status` is `unused` and no dependency is checked.

## 3. Legitimate pickles: allow exact imports

Pickle imports are default-deny. scikit-learn/joblib models and full-model saves with custom classes fail with HIGH "Unrecognised import in pickle: `<module.name>`" (exit 1). Allow the classes you trust, exactly:

```bash
hex ./models --allow-import sklearn.ensemble._forest.RandomForestClassifier
hex ./models --allow-imports-file policy/hex-allowed-imports.txt
```

- One `module.name` per line in the file, `#` comments; the file must be outside the scan path.
- Deny-listed imports (code execution, process creation, file writes, nested loaders) can never be allowed, and wildcards are refused.
- Allowed imports are reported as INFO "Allowed import in pickle".
- Review every entry like code. See "Allowing imports" in [README.md](../README.md).

## 4. Dependency findings

| Situation | Option |
|---|---|
| Report CRITICAL/HIGH dependency vulnerabilities without failing the build | `--fail-on-dependency-vulns=false` (malware and insecure sources still gate) |
| Unparsable requirement lines or unresolved `-r`/`-c` includes make the scan incomplete (exit 3) | `--allow-unparsed-requirements` (reports them as INFO) |
| Old vulnerability database (exit 3 after 90 days) | refresh with `hex update`; or `--vulndb-max-age DAYS` / `off` (weakens protection) |

Constraint ranges where only some allowed versions are affected give one LOW finding that never gates; unpinned dependencies give one INFO finding per file.

## 5. Timeouts and incomplete scans

An incomplete scan exits 3 and is never reported as clean. On large models raise the timeout instead of skipping scanners:

```bash
hex ./models --timeout 1800        # or HEX_TIMEOUT=1800
hex ./models --workers 8           # more concurrent scanners
```

## 6. Filter the JSON report

There is no severity or confidence filter flag; filter the report. The exit code still reflects the whole scan.

```bash
# CRITICAL and HIGH only
hex ./models --json | jq '.results[] | select(.severity == "CRITICAL" or .severity == "HIGH")'

# Findings with confidence above 0.7
hex ./models --json | jq '.results[] | select(.confidence > 0.7)'

# Drop specific (file, title) combinations you have reviewed
hex ./models --json | jq '.results[] | select((.file_path | endswith("tokenizer.json")) and (.title | test("GDPR")) | not)'
```

## 7. Findings history

Hex keeps a findings history in `~/.layerd-hex/findings.json` and reports new and existing findings separately. `--clear` starts from an empty history.

## Validating changes

When you tune a pipeline, check it against:

1. Known clean pre-trained models (for example GPT-2, BERT): expect few findings and exit 0.
2. A known malicious pickle (for example one importing `os.system`): it must still be CRITICAL and exit 1.
3. Your own models with your allow-list: exit 0, with INFO "Allowed import" findings.
