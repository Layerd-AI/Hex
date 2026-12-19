# Changelog

All notable changes to Hex AI Model Security Scanner will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [5.1.0] - 2026-12-18

Minor release: a new `model-code-execution` scanner (Keras Lambda bytecode and unsafe modules, GGUF chat-template SSTI, malicious Python shipped with models; 31 scanners instead of 30) and false-positive fixes found by scanning 175 popular Hugging Face models. On those 175 trusted models, clean scans went from 148 to 167 and incomplete scans (exit 3) from 4 to 0. The 8 that still fail are expected: 5 rust-bert `__torch__.Module` archives (HIGH by design; allow with `--allow-import __torch__.Module`), 2 nvidia BigVGAN repositories with real `torch.load` calls without `weights_only`, and 1 pyannote checkpoint with its own classes.

### Behaviour changes for CI users
- **`.py` files that call `os.system`, `os.popen`, `os.exec*`/`spawn*`, `pty.spawn` or `subprocess` with `shell=True` are now HIGH `HEX-PY-SHELL-EXEC` and the scan exits 1.** Training or tooling repositories scanned with hex can start failing; see "Added" below.
- **Finding IDs now include the whole file path** (and the findings-history key the line number), so findings recorded by 5.0.0 in `~/.layerd-hex/findings.json` are reported as new once.
- Keyword-heuristic findings are dropped on README and documentation files and are LOW (no CVSS score) on code and configuration files; filters on their old severity or title counts change. See "Fixed".

### Added
- **New `model-code-execution` scanner: code execution outside pickles.** It runs in every default scan, including the pre-trained model gate, so the banner now reports 31 scanners (`11 active (20/31 skipped)` for a pre-trained model). Files are parsed as bytes only. Findings carry a stable rule ID in `metadata.rule_id`, the file path, line numbers for Python, CVE references where one applies, and a remediation. See "Code execution in Keras, GGUF and model Python files" in the README. **New CRITICAL/HIGH findings make scans that used to pass exit 1.**
  - **Keras:** a Lambda layer (or another layer argument) with marshalled Python bytecode in a `.keras` archive's `config.json`, a legacy HDF5 `.h5`/`.hdf5` model config, or a standalone Keras config JSON is CRITICAL `HEX-KERAS-LAMBDA-BYTECODE` (CVE-2024-3660 class). A config whose `module` or `registered_name` names `os`, `subprocess`, `sys`, `importlib`, `builtins.eval` and similar is CRITICAL `HEX-KERAS-UNSAFE-MODULE` (CVE-2025-1550 class). Safe-mode bypass gadgets (`keras.utils.get_file`, file-writing plot helpers, `TorchModuleWrapper`) are HIGH and `enable_unsafe_deserialization` is CRITICAL (`HEX-KERAS-UNSAFE-FUNCTION`). A Lambda that calls a named function is MEDIUM. Before, a `.keras` file with a Lambda layer produced no security finding.
  - **GGUF chat templates:** the GGUF header and metadata key/value section are parsed with bounded reads (v1-v3, little- and big-endian; at most 65536 keys, 512 MiB of metadata, a 16 MiB template; tensor data is never read). A `tokenizer.chat_template` (or `tokenizer.chat_template.<name>`) with Jinja sandbox-escape markers (`__class__`, `__mro__`, `__subclasses__`, `__globals__`, `__builtins__`, `__import__`, `os.popen`, `.system(`, `subprocess`, `eval(`, `exec(`, escaped or concatenated dunder names) is CRITICAL `HEX-GGUF-TEMPLATE-SSTI` (CVE-2024-34359 class). Metadata that exceeds a limit is HIGH, and malformed or truncated metadata is MEDIUM `HEX-GGUF-UNVERIFIED`. The same markers in `tokenizer_config.json`, `chat_template.json` or a `.jinja` template are HIGH `HEX-TEMPLATE-SSTI`. The chat templates of Qwen3, Llama 3.1, Gemma 3, Mistral v0.3, DeepSeek-V3/R1, Phi-3/4, Hermes 3, SmolLM3, Granite 3.3, InternLM 2.5 and gpt-oss are not flagged.
  - **Python files shipped with a model** (`modeling_*.py`, `configuration_*.py`, `handler.py`, any `.py`): a lightweight static check that ignores comments and docstrings. Download-and-execute (`curl|wget ... | sh` reaching a process call, fetched content passed to `exec`/`eval`) is CRITICAL `HEX-PY-DOWNLOAD-EXEC`; executing base64/hex/zlib/marshal-decoded data is CRITICAL `HEX-PY-ENCODED-EXEC`; `os.system`, `os.popen`, `os.exec*`/`spawn*`, `pty.spawn` and `subprocess` with `shell=True` (including aliased imports, `__import__('os')` and `getattr(os, ...)`) are HIGH `HEX-PY-SHELL-EXEC`; references to shell start-up files, `~/.ssh`, cron or launch agents are HIGH `HEX-PY-PERSISTENCE`; `subprocess` without a shell, `eval`/`exec` on non-literal values and download-and-run command strings that reach no process call are MEDIUM. Before, such a file only got MEDIUM "Provenance Tracking Issue". **A training or tooling repository whose scripts call `os.system` now exits 1.**
- **Weekly Docker image refresh.** After each vulnerability DB release, the latest `X.Y.Z` release is rebuilt with the new signed DB and pushed as `layerd/hex:X.Y.Z`, `latest` and the new tag `X.Y.Z-db<YYYYMMDD>` (the DB release date), signed with cosign like a release. `sha-<commit>` tags and GitHub Releases are not touched. A pinned image digest never changes.

### Changed
- **`__torch__.*` allow-list entries for TorchScript and rust-bert archives.** rust-bert / tch `.ot` files and TorchScript archives import their classes from the `__torch__` namespace (`rust_model.ot` in `sentence-transformers/all-MiniLM-L6-v2` imports `__torch__.Module`). These imports stay HIGH "Unrecognised import in pickle" by default, but they can now be allowed with `--allow-import __torch__.Module` / `--allow-imports-file`; they used to be refused as a private top-level module, so the only way to accept such a file was `--skip`. `__torch__` is the only private top-level module allowed (other private or dunder modules such as `_operator` and `__builtin__` are still refused), every other entry rule still applies, and the part after `__torch__.` is also checked against the deny-list on its own (`__torch__.os.system` is refused). The entry applies only to pickle records of a zip archive laid out like a TorchScript or `torch.save` archive (`<root>/data.pkl` with `<root>/data/` records, `<root>/constants.pkl` or `<root>/code/`); in a standalone pickle or any other archive the import stays HIGH and the finding says the entry was not applied. A deny-listed import in the same archive is still CRITICAL.

### Fixed
- **`torch.load(...)` with `weights_only=True` on a continuation line is no longer HIGH.** The check for `.py` files only looked at the line that opened the call, so `torch.load(\n    path, map_location=device, weights_only=True\n)` (for example `lora.py` in `vikhyatk/moondream2`) was reported as HIGH "Unsafe deserialization in Python code". The call's arguments are now read until its parentheses close (up to 30 lines); comments are ignored, and `weights_only=False` or a missing argument is still HIGH.
- **No more HIGH "Pickle could not be fully verified" on CoreML weight files.** The `weight.bin` of a CoreML `.mlpackage` (`coreml/feature-extraction/float32_model.mlpackage/Data/com.apple.CoreML/weights/weight.bin` in `thenlper/gte-small`) was reported as "compressed with lzma; lzma stream could not be decoded". Its 64-byte storage header (blob count 199, version 2, zero padding) also reads as an lzma-alone header (properties byte `0xC7`, 32 MiB dictionary, uncompressed size 0), and an lzma-alone header the decoder refuses is HIGH whatever the file is called. Now: a CoreML MIL weight file (version 1 or 2 storage header followed by a blob record that starts with `0xDEADBEEF`) is not tried as lzma-alone or zlib, the weak codec signatures; it is still probed as a pickle, so a pickle hidden behind such a header is still found. An lzma-alone header must also declare a non-zero uncompressed size and `lc + lp <= 4` (liblzma, and so Python's `lzma`, refuses larger values). When the decoder refuses the header (for example a dictionary above 64 MiB), the first 64 KiB are decoded with a small dictionary: the finding stays HIGH if they decode to something that could start a pickle, or do not decode, and is dropped if they decode to data that is plainly not a pickle. gzip, bzip2, xz and lzma compressed malicious pickles are still CRITICAL.
- **`torch.torch_version.TorchVersion` is no longer HIGH "Unrecognised import in pickle".** `torch.save` stores `torch.__version__`, a `TorchVersion`, in checkpoints such as the `pytorch_model.bin` of `pyannote/wespeaker-voxceleb-resnet34-LM`. `TorchVersion` is a `str` subclass (`__slots__ = ()`) that only adds version comparisons, so it is now on the built-in allow-list. It is not on torch's own `weights_only` default allow-list (such checkpoints need `torch.serialization.add_safe_globals([TorchVersion])` there), but building it only makes a string. Third-party classes in the same files (`pyannote.audio.core.task.Specifications`, `Problem`, `Resolution`) stay HIGH unless allowed with `--allow-import`.
- **No more CRITICAL "PII in metadata: SSN" on dataset line counts.** Any bare 9-digit number in a `.json` / `.yaml` file counted as an SSN, so the `"lines": 135108166` entries of the `data_config.json` shipped with `sentence-transformers/all-MiniLM-L6-v2` made the scan exit 1. A bare 9-digit number now counts only when it is labelled as an SSN: the value of a key that names one (`"ssn"`, `"user_ssn"`, `"social_security_number"`), or after `SSN`, `social security` or `ss#` earlier on the same line (within 48 characters). The value of any other key never counts. The dashed form (`123-45-6789`) is still reported without context, and now also rejects group `00` and serial `0000`, besides areas `000`, `666` and `900`-`999`.
- **"Existing findings: N (from previous scans)" in a fresh scan.** Two occurrences of the same finding in one scan (for example several matches in one file) marked the finding as seen before, so a first scan in a new container reported "Existing findings: 1". Only findings restored from the findings history (`~/.layerd-hex/findings.json`) are now "existing"; the statistics count only the current scan's findings. Finding IDs and the history key now include the whole file path (and, for the history, the line number), so equally named files in different directories no longer share an ID. Findings recorded by an earlier version are therefore reported as new once.
- **The entropy analyzer no longer panics on model files whose first 1 KB contains the bytes `EB FE`, and no longer reports HIGH "Suspicious binary pattern detected" on model weights.** The finding ID sliced every shellcode signature to 3 bytes, so the 2-byte signature `EB FE` (`jmp $`) panicked; the scan was incomplete (exit 3) on `cross-encoder/ms-marco-MiniLM-L6-v2` and `sentence-transformers/all-MiniLM-L6-v2`. The short "shellcode" byte sequences also matched random weight data (`EB FE` alone is in about 1.5% of random 1 KB headers). They are now looked for only in files whose format is not recognised: not in safetensors, zip (`torch.save`), pickle, HDF5, GGUF, NumPy or TFLite files (identified by their header) or in `.safetensors`, `.onnx`, `.pb`, `.h5`, `.gguf`, `.npy`, `.npz`, `.msgpack`, `.tflite` and `.ot` files. `EB FE` is no longer a signature, and a match is now MEDIUM. New: a model file that starts with an ELF, PE or Mach-O executable header is HIGH "Native executable disguised as model file", whatever its extension.
- **An Apache-2.0 LICENSE is no longer reported as GPL-2.0 at random.** Licence identification checked a map in random order and took the first licence any of whose phrases occurred, and "version 2.0" in the Apache text matched the GPL-2.0 phrase "version 2". Scanning the Apache LICENSE of `google-bert/bert-base-uncased` therefore gave CRITICAL "Viral license detected - legal contamination risk" and HIGH "Restricted license detected: GNU General Public License v2.0" in about 1 scan in 5. Identification is now deterministic and needs a strong signal: an `SPDX-License-Identifier`, or the licence's title (AGPL and LGPL first, then "Apache License" with "Version 2.0", then "GNU General Public License" with version 2 or 3 in the same sentence, then MIT, ISC, BSD and Creative Commons NonCommercial). Bare words such as "agpl" or "version 2" no longer identify a licence. The `license:` declared in the YAML front matter of a top-level `README.md` / model card is used for the license files in the scan root when their text is not recognised; an identified licence text always wins, so a model card cannot hide a GPL LICENSE. A license file or dependency whose licence is unknown (a NOTICE file, a package not in the licence table) no longer produces "License incompatibility detected", and dependency findings are reported in a stable order.
- **No more CRITICAL "PII in metadata: CreditCard" on SentencePiece vocabularies and other float data.** The 15-16 fraction digits of scores such as `-12.345678901234567` matched the card pattern and passed the Luhn check about one time in ten, so the `unigram.json` of `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` (14.7 MB) was reported as holding card numbers. A digit run that is part of a decimal number (preceded by `.` or a digit, or followed by a digit, by `.` and a digit, or by an exponent such as `e-05`) no longer counts as a card number; a card number at the end of a sentence (`... 4111111111111111.`) still does. Tokenizer files are now recognised consistently by every scanner that skips them: besides `tokenizer.json`, `tokenizer_config.json`, `vocab.json`, `vocab.txt`, `merges.txt`, `special_tokens_map.json` and `added_tokens.json`, also `unigram.json`, any `tokenizer*.json`, `*.spm`, `spiece.model`, `sentencepiece*.model` and `tokenizer.model`. Pickle detection still analyses these files by content.
- **`hex update` now repairs an invalid installed vulnerability DB.** When `vulndb-v1.bin` was present but invalid (for example corrupted) and the published DB was the same release as the embedded snapshot, `hex update` printed "already up to date" and left the invalid file in place, so scans kept exiting 3; `hex update --check` said the DB was "not newer than the active embedded DB" although no DB was active. `hex update` and `hex update --offline-file` now verify and install the DB over the invalid file (status `ok`, origin `installed`), and `--check` reports "Update available: ...; the installed DB is invalid, so no DB is active". `--check --json` also reports `"installed_invalid": true`. The embedded snapshot remains the rollback baseline: an older DB is still refused, and `--check` then points to `hex update --reset`.
- **Tokenizer files are now skipped by every scanner that means to skip them.** In 13 scanners (automl, behavior, edge, explainability, extraction, federated, homomorphic, llm, provenance, quantization, rag, synthetic, watermark) the tokenizer-file check sat inside the directory branch of the walk, so it never applied to files; the drift, regulatory-compliance and zero-knowledge-proof scanners had no such check. The `unigram.json` of `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` was therefore searched for keywords and reported CRITICAL "Adversarial Explanation Attack" and "Bit-Flip Vulnerability", HIGH "Model Drift Monitoring Issue" and "Quantization Security Issue" and others. All 16 now skip tokenizer files (`tokenizer*.json`, `vocab.*`, `merges.txt`, `unigram.json`, SentencePiece models, ...).
- **Keyword heuristics no longer report on README files and model cards, and never fail a scan.** Thirteen scanners share one kind of rule: a line containing a topic word ("train", "deploy", "inference", "audio", "pip install", "interpret", "quantized", "query", ...) is reported as a missing mitigation ("Model deployment without drift detection mechanisms", "Training/querying without privacy accountant", "Media processing without deepfake detection", "Dependency installation without version locking") or as an attack ("Adversarial Explanation Attack"). The README of `pyannote/speaker-diarization-3.1` therefore got 3 HIGH and 8 MEDIUM findings and exit 1. These findings are now dropped on documentation, tokenizer, data and other non-source files (`README*`, `*.md`, `*.txt` including `requirements.txt`, `*.rst`, model cards, `*.jsonl`, `*.eval`, `*.rttm`, ...). In source code and configuration files (`.py`, `.ipynb`, `.sh`, `Dockerfile`, `.json`, `.yaml`, `.toml`, ...) they are kept as LOW recommendations without a CVSS score; `metadata.heuristic` is `"keyword"` and `metadata.original_severity` holds the old severity. Exception: the edge scanner's hard-coded credential rule (`password = "..."`) keeps its severity in code. Affected titles: drift "Model Drift Monitoring Issue", "Data Distribution Monitoring Issue"; differential privacy "Differential Privacy Implementation Issue", "Privacy Budget Management Issue", "Noise Addition Mechanism Issue", "Privacy Parameter Issue"; quantization "Quantization Security Issue", "Extreme Low Bit-Width Quantization", "Bit-Flip Vulnerability", "Compression Security Issue"; explainability "Explainability Manipulation Attack", "Adversarial Explanation Attack", "Explainability Security Issue"; synthetic data "Synthetic Data Generation Detected", "Deepfake Technology Detected", "Synthetic Data Validation Issue"; provenance "Supply Chain Security Issue", "Provenance Tracking Issue"; regulatory "GDPR Compliance Violation", "CCPA Compliance Violation", "EU AI Act Compliance Issue", "Algorithmic Bias and Fairness Issue"; watermark "Watermarking Implementation Detected", "Model Fingerprinting Technique Detected", "Copy Detection Mechanism"; edge "Edge Deployment Security Issue", "Side-Channel Attack Vulnerability", "Model Obfuscation Issue"; extraction "Model Extraction Attack Pattern", "Rate Limiting Issue", "Query Monitoring Issue"; multi-modal "Cross-Modal Injection Attack", "Alignment Manipulation Attack", "Multi-Modal Security Issue"; zero-knowledge "Zero-Knowledge Proof Implementation Detected", "Privacy-Preserving Audit Mechanism Detected", "ZK Proof Security Issue"; homomorphic "Homomorphic Encryption Compatibility Issue". Content detections are unchanged: secrets and PII in config files, pickle analysis, dependency vulnerabilities and pinning checks in `requirements.txt`, licences, model-file checks, epsilon/delta value checks and container checks in `Dockerfile`s.

## [5.0.0] - 2026-12-14

Major release: several changes below break CI pipelines that relied on the old behaviour (exit codes, JSON-mode exit status, default-deny pickle imports, dependency checks). Read the two "Breaking/behaviour changes" sections before upgrading. The Docker image embeds the signed vulnerability DB release named in its `com.layerd.hex.vulndb.release` label.

### Breaking/behaviour changes for CI users
- **Default-deny pickle import policy: some legitimate models now fail the scan (exit 1).** Any pickle import that is not on an exact `module.name` allow-list is now HIGH "Unrecognised import in pickle: `<module.name>`". This affects **scikit-learn models saved with `pickle` or `joblib`** (for example `sklearn.ensemble._forest.RandomForestClassifier`) and **full-model saves with custom classes** (for example `torch.save(model)` with `__main__.Net`). Both used to produce at most a MEDIUM finding and exit 0; they now exit 1. Plain PyTorch state dicts and checkpoints, HuggingFace `pytorch_model.bin` files and NumPy arrays are not affected. To accept classes you trust, list them with the new `--allow-import` / `--allow-imports-file` options (see Added).
- **More files are scanned.** Files are identified by content, not by a fixed list of extensions. Pickles inside gzip, bzip2, zlib, tar, `.npy`/`.npz`, joblib and any zip, and files with other extensions (`.joblib`, `.sav`, `.dill`, `.p`, no extension, ...), are now analysed. Repositories that passed before may now get findings. Large trees take longer to scan, because every file is sniffed.
- **Symlinks are followed** (files and directories, including links that point outside the scan path; those are reported as INFO "Symlink target outside scan root"), and **unreadable files or directories make the scan incomplete** (`filesystem` in `incomplete_scanners`). The pickle detector also reports each unreadable path as HIGH, so such scans normally exit 1. Before, they were skipped silently and could be graded SAFE.
- **FIFOs, sockets and device files make the scan incomplete (exit 3)** when there are no CRITICAL/HIGH findings. This includes a symlink to `/dev/zero`. They are never opened; before, a FIFO could hang the scan.
- **`--timeout` now also covers the file system walk.** A walk that has not finished by the timeout makes the scan incomplete (exit 3). On very large trees, scanners get only the time that is left.
- **`--json` / `-f json` now uses the same exit codes as text mode.** It used to exit 0 every time. Now: `0` = the scan completed with no CRITICAL/HIGH findings; `1` = CRITICAL/HIGH findings, or a usage/argument error; `3` = the scan was incomplete and had no CRITICAL/HIGH findings. An incomplete scan that also has CRITICAL/HIGH findings exits `1`. Pipelines that ran `hex --json` and relied on exit 0 will now fail when Hex finds problems or cannot finish. See "Exit Codes" in the README.
- **New exit code `3` (scan incomplete).** A scan where a scanner timed out, returned an error or panicked is no longer reported as clean.
- **Pickles that cannot be fully analysed now fail the scan.** They get a HIGH "Pickle could not be fully verified" finding (exit 1).
- **`--timeout` and `HEX_TIMEOUT` must be positive integers.** `--timeout 0` or a negative value is an error (exit 1). An invalid or non-positive `HEX_TIMEOUT` is an error unless `--timeout` is given explicitly. It used to be ignored silently.
- **Only one path argument is accepted.** `hex a b` is an error (exit 1). Extra paths used to be ignored silently.
- **PyTorch zip checkpoints get a MEDIUM "Pickle format detected" finding**, so benign `.bin` / `.pt` checkpoints show one more MEDIUM finding than before.
- **Compressed files are identified by content and decoded where possible.** gzip, bzip2, xz, lzma and zlib (including legacy joblib `ZF`) are decompressed whatever the file is called, and the content is analysed. A compressed file that does not contain a pickle (for example `data.csv.xz`) is not a finding. lz4 and zstd are not decoded. They are HIGH "Pickle could not be fully verified" (exit 1) when the name after the compression suffix suggests a model or pickle: a model or pickle extension, no extension (for example `logs.zst`), or a word such as `model` or `weights`. Otherwise they are INFO "Compressed file not analysed".
- **A decompression ratio above 4096:1, after more than 32 MiB of output, is HIGH "Pickle could not be fully verified"** (possible decompression bomb). A huge, almost-all-zero pickle compressed with bzip2 or xz can hit this.
- **A pickle analysis that a limit or read error cuts short is HIGH "Pickle could not be fully verified" whatever the file is called** and whether or not it has a pickle header. This covers the ratio guard, the per-stream and per-file decompression budgets, the opcode, stack, memo and concatenated-pickle caps, I/O errors, corrupt compressed data, and a `$TMPDIR` spool that cannot be written. Before, such a stream with an ordinary name and no protocol 2+ header could be dismissed. Possible new findings: a corrupt or oversized compressed file whose content parses as a pickle up to that point, or a scan run with a missing, read-only or full `$TMPDIR` on decompressed pickles larger than 8 MiB. Uncompressed text and raw weights are not affected.
- **xz and lzma streams that the decoder refuses are HIGH "Pickle could not be fully verified" whatever the name**, even `data.csv.xz` or `notes.txt`. This covers an lzma-alone header with a dictionary above 64 MiB, and xz files using the BCJ or delta filters. They used to be INFO or no finding for names that do not suggest a model. Possible new findings: benign `.lzma` files written with a custom dictionary above 64 MiB (the `xz --format=lzma -9e` default of 64 MiB is fine) and benign BCJ/delta `.xz` files. Ordinary LZMA2 `.xz` files are unchanged. The raw bytes of a refused lzma stream are still analysed as well.
- **About 30 more imports are CRITICAL**, so pickles that reference them now fail: see Security. No real PyTorch, HuggingFace, NumPy or scikit-learn fixture we tested references them, but a pickle that legitimately stores, for example, `numpy.memmap` or a `doctest` object will now be CRITICAL.
- **Stricter allow-list entries: existing allow-list files may now be refused (exit 1).** In addition to the earlier rules, Hex refuses entries with a private or dunder final name (`mymod._helper`), a private top-level module other than `__main__` (`_operator.itemgetter`), a dunder segment after the top-level module, a final name that is a deny-listed module (`posixpath.os`, `mypkg.numpy`; this also refuses lowercase names such as `mymod.trace`, `mymod.signal` or `mymod.code`), and non-ASCII characters. Private submodules such as `sklearn.tree._classes.DecisionTreeClassifier` and `__main__.Net` are still accepted.
- **More allow-list entries are refused (exit 1), and some are accepted again.** Hex now also refuses an entry whose final name is a dangerous function name in any module (re-exports such as `sklearn.utils._testing.check_output`; for example `run`, `call`, `load`, `loads`, `open`, `compile`, `evaluate`, `measure`, `decode`, `Command`, `Popen`, and names starting with `exec`, `spawn`, `fork` or `kill`; case-sensitive), and an entry with a test-helper module segment (`test`, `tests`, `testing`, `_testing`, `conftest`, `test_utils`, `testing_utils`, `test_*` and similar, any case). Existing allow-lists that list such names, including your own functions (`mymod.evaluate`) or classes defined in test modules, now refuse to start; rename the function or move the class and save the model again. Allow-lists that list names already on the built-in allow-list (for example `torch._utils._rebuild_tensor_v2`, `numpy.core.multiarray._reconstruct`) start again; those entries are a no-op.
- **More imports are CRITICAL:** test helpers and third-party command, code-evaluation and loader modules (see Security). A pickle that references, for example, `yaml.load`, `IPython` or `pexpect` is now CRITICAL instead of HIGH. The new top-level module names (`invoke`, `yaml`, `sh`, `fabric`, `commands`, `statsmodels` ...) are also refused as allow-list final names, for example `mylib.invoke`.
- **Re-exported loaders and standard-library launchers are CRITICAL, and more allow-list entries are refused (exit 1).** A pickle that references `torch.utils.model_zoo`, the `datasets` loaders, `mailcap`, `unittest.main` / `TestProgram`, `tkinter.Tk` / `Tcl`, `_tkinter` or `concurrent.futures.ProcessPoolExecutor` is now CRITICAL (see Security). Allow-list entries whose final name is `load_url`, `load_state_dict_from_url`, `load_dataset`, `load_dataset_builder`, `load_from_disk`, `main`, `TestProgram`, `Tk` or `Tcl` are refused in any module, so an existing entry such as `myproj.main` or `myproj.Tk` now makes Hex refuse to start. So are the module-object names `datasets`, `unittest`, `tkinter` and `mailcap` (`myproj.datasets`). Rename the function and save the model again.
- **Plain pandas `DataFrame`/`Series` pickles now pass without an allow-list** (exit 0). Scipy sparse matrices and other pandas types still need one.
- **A `GLOBAL`/`INST` module or name longer than 4096 bytes that looks like a dotted Python name is HIGH "Pickle could not be fully verified"**, whatever the file is called and even as the first opcode. Before, it was a parse error, so a file without a pickle header or extension could be dismissed. Other long lines (CSV headers, text, hex starting with a digit) are unaffected. Possible new findings: a file that starts with `c` or `i` followed by one 4 KiB+ line of identifier characters.
- **The pickle finding titles "Dangerous pattern detected in pickle" and "Unknown imports in pickle" are gone.** They are replaced by the titles listed under Security below. Update any tooling that matches on finding titles.

### Breaking/behaviour changes for CI users: dependency vulnerability checks
Python dependencies are now checked against an offline vulnerability database (the OSV PyPI advisories, signed by Layerd). Scans never use the network; `hex update` refreshes the database. See `docs/user/vulnerability-database.md`.
- **New exit-3 (incomplete) cases.** When nothing gates, a scan now exits 3 when:
  - the vulnerability database is missing or invalid and the repository has at least one Python dependency. A binary built from source has no embedded snapshot, so run `hex update` first;
  - the database has **expired**: its OSV snapshot is more than 90 days old (`--vulndb-max-age` / `HEX_VULNDB_MAX_AGE`) and the repository has at least one Python dependency. Release images that rely on their embedded snapshot reach this roughly 82 days or more after the release. Recovery: use a current image, refresh the data into a volume with `hex update`, import with `--offline-file`, or set `HEX_VULNDB_MAX_AGE=off`;
  - a requirements line cannot be parsed (a line pip would refuse, or `${VAR}` in a package name or version), unless `--allow-unparsed-requirements`;
  - a `-r` / `-c` include cannot be resolved (outside the scan root, a URL, missing, over the limits), unless `--allow-unparsed-requirements`. On Windows, a rooted (`\x`, `/x`) or drive-relative (`C:x`) include target counts as outside the scan root;
  - a requirements line that pip rejects carries `-r`, `-c` or `-e`. It is an unresolved include, and its target is never read: "requirements include not resolved: `<file>:<line>` -> `<target>` (line rejected by pip: `<cause>`)". With `--allow-unparsed-requirements` it is INFO (`include not resolved: ...`). Other pip-rejected lines stay INFO. (AC-96)
  - a manifest is unreadable or larger than the size cap. These used to be skipped silently.
- **New exit code 2:** an invalid `--vulndb-max-age` or `HEX_VULNDB_MAX_AGE` (not `off` and not a whole number from 1 to 3650). The scan does not start.
- **Real version ranges.** Before, any database hit flagged every advisory for the package whatever the version; unpinned packages counted as vulnerable; and a range such as `tensorflow>=2.0,<2.20` was checked as if version 2.0 were installed (CRITICAL, exit 1). Now:
  - pinned versions (`==`, `===`, lock files, wheel file names) are matched exactly;
  - constraints are matched by range. If every allowed version is affected, or the constraint excludes every fixed release (`Metadata.match` `constraint-fix-excluded`), the finding has the advisory's severity. If only some allowed versions are affected, there is one LOW "Dependency constraint allows vulnerable versions" finding per file and package, which never gates;
  - unpinned dependencies get one INFO "Unpinned dependencies" finding per file.
  Expect old CRITICAL findings on ranges and unpinned packages to disappear or become LOW, and new findings for advisories the old 8-entry fallback list never had.
- **New `MALWARE` findings.** OpenSSF malicious-package (`MAL-`) advisories give CRITICAL "Malicious dependency: ..." findings, including for unpinned requirements when every version is malicious. They **always gate** (exit 1), whatever `--fail-on-dependency-vulns` says. A constraint that only allows some malicious releases is MEDIUM.
- **Insecure dependency sources are HIGH and always gate:** an `http://` index, find-links or URL, `--trusted-host`, or Pipfile `verify_ssl = false`. Other non-PyPI sources are MEDIUM.
- **`-r` and `-c` includes are followed**, and constraint-file entries are matched as if they were requirements.
- **More files are read:** `pyproject.toml` (PEP 621, Poetry, PEP 735 groups, uv settings, `[build-system].requires`), `Pipfile`, `setup.cfg`, `poetry.lock`, `uv.lock` and `pylock*.toml`. Repositories that passed before may now get findings.
- **A stale database changes the verdict text.** After 30 days the verdict ends with "(vulnerability DB N days old)" and a warning goes to stderr. Exit codes do not change.
- **Dependency finding titles, IDs and metadata changed** (for example "Vulnerable dependency: torch 2.5.1 (GHSA-53q9-r3pm-6pq6 / CVE-2025-32434)", ID `dep-<advisory>-<package>-<file hash>`). The MEDIUM "High-risk package detected" finding is gone. Update any tooling that matches on them.
- **Recovering from a missing, invalid or expired database:**
  - missing (a source build with no embedded snapshot): run `hex update`, or `hex update --offline-file hexvulndb-v1.bin` without network;
  - invalid installed file: run `hex update` to replace it, or `hex update --reset` to go back to the embedded snapshot. Hex does not fall back to the snapshot on its own;
  - expired: (1) use a current image tag or release (recommended); (2) keep the pinned image and refresh its data into a volume, then scan with the same volume: `docker run --rm -v hex-data:/home/hex/.layerd/hex layerd/hex:<tag> update` (only this step needs network). This stops working for images older than a completed root-key rotation, which need option 1; (3) air-gapped: download `hexvulndb-v1.bin` from a [`Layerd-AI/layerd-hex-vulndb`](https://github.com/Layerd-AI/layerd-hex-vulndb/releases) release on a connected machine and run `hex update --offline-file` into the volume; (4) accept old data explicitly with `HEX_VULNDB_MAX_AGE=off` (or a larger number of days), which JSON records as `expiry_disabled: true`.
- **`hex update` is now a command.** It used to be treated as a scan path. To scan a directory called `update`, run `hex ./update`. Its old `--sources` flag is removed, and `--db` is a hidden, deprecated alias for `--dir`.

### Added
- `hex update`: download, verify and install the signed vulnerability database. `--offline-file PATH` (air-gapped, no network), `--check`, `--status`, `--reset`, `--notice`, `--dir`, `--url`, `--allow-stale-remote`, `--allow-shrink`, `--timeout` and `--json`. Exit 0 on success, 1 on any failure; on failure the installed database is untouched. Environment: `HEX_VULNDB_DIR`, `HEX_VULNDB_URL`, `HTTPS_PROXY` / `NO_PROXY`.
- Scan flags: `--fail-on-dependency-vulns` (default `true`), `--vulndb-max-age DAYS|off` (default 90; env `HEX_VULNDB_MAX_AGE`) and `--allow-unparsed-requirements` (default `false`).
- JSON summary: `vuln_db` (status, origin, version, dates, age, expiry setting, entry count, key ID, path, error, warnings), `dependency_vulns_gating` and `unparsed_requirements_allowed`. Text mode prints a `Vulnerability DB: ...` line after the security score.
- Release builds embed a signed snapshot of the database, and `hex update --notice` prints the attribution for the data (CC-BY-4.0 / Apache-2.0).
- Docker images carry the labels `com.layerd.hex.vulndb.version` and `com.layerd.hex.vulndb.release`, naming the embedded database snapshot. The distroless `Dockerfile.secure` builds again (it ran the test suite with a 30 s timeout) and embeds the same verified snapshot as `Dockerfile`.
- The database is published weekly (Monday 03:00 UTC) as a release of [`Layerd-AI/layerd-hex-vulndb`](https://github.com/Layerd-AI/layerd-hex-vulndb/releases); the first release is `vulndb-20261213-2145`. Each release carries `hexvulndb-v1.bin`, its manifest and signature, and `NOTICE`. Maintainer procedures: `docs/runbooks/vulndb.md`.
- `hex update --dir DIR` (and the deprecated `--db`) prints a note on stderr when scans will not read `DIR`: "Note: scans read the vulnerability DB from <scanDir>. To use <dir>, set HEX_VULNDB_DIR=<dir>.", or, with no home directory, "Note: scans cannot find an installed vulnerability DB (no home directory). To use <dir>, set HEX_VULNDB_DIR=<dir>." `HEX_VULNDB_DIR` is the one setting that both scans and `hex update` read; `--dir` applies to that one command only. Exit codes and JSON output are unchanged. (AC-95)
- `--allow-import module.name` (repeatable) and `--allow-imports-file <path>` to allow specific, exact pickle imports that are otherwise HIGH "Unrecognised import in pickle".
  - The file format is one `module.name` per line, with `#` comments.
  - Hex refuses to start (exit 1) if an entry has a wildcard, is not an exact `module.name`, names a dunder attribute, or is on the deny-list at any point of its dotted path (for example `posix.system`, `os.path.join`, `sys.modules`, `builtins.getattr`). An allow-list can never downgrade a deny-listed import.
  - Hex also refuses private or dunder final names, private top-level modules other than `__main__`, dunder segments after the top-level module, names that are deny-listed modules (module objects such as `posixpath.os`) and non-ASCII entries. A leading UTF-8 byte-order mark in the file is ignored.
  - Hex also refuses dangerous function names as the final name in any module (re-exports) and test-helper module segments. Entries already on the built-in allow-list are accepted as a no-op.
  - Hex also refuses to start if the allow-list file resolves (after symlinks) to a path inside the scan root. Allow-lists are never read from the scan target.
  - Allowed imports are reported as INFO "Allowed import in pickle: `<module.name>` (allowed by flag|file)".
  - The JSON summary gets `allow_list` with `source` (`flag`, `file` or `flag+file`), `path`, `sha256` and `entries`. Text mode prints `Allowed pickle imports: N (source)`.
  - The README has a worked scikit-learn example and guidance: keep the file outside the scanned artefact and under CODEOWNERS review; allowing a class means trusting its unpickling code; prefer SafeTensors and skops long term.

### Security
- Pickle detection now parses pickle opcodes statically for protocols 0 to 5 (`GLOBAL`, `INST`, `STACK_GLOBAL`). Before, it matched protocol 0-2 text substrings, so pickles written with Python's default protocol (4/5) that import `os.system` or `builtins.eval` were reported only as MEDIUM "Pickle format detected". Files are never unpickled or executed.
- Default-deny import policy with an exact `module.name` allow-list (no package wildcards) and a larger deny-list. Code execution, process creation, file writes and nested deserialization are CRITICAL; this now includes, for example, `builtins.open`, `shutil.*`, `pathlib` writes, `torch.load`, `torch.hub`, `torch.fx`, `torch.jit`, `numpy.load`, `pickle.loads`, and process-spawning gadgets in modules such as `pydoc`, `imaplib`, `setuptools` and `pip`. Imports reached through an attribute path (for example `threading._os.system`) are classified by their resolved target.
- More CRITICAL imports: `uuid` command helpers (`_get_command_stdout`, `_popen`, `_find_mac*`, the `*_getnode` helpers; `uuid.UUID` is still allowed), `_osx_support`, `_aix_support`, `doctest`, `idlelib`, `_pyrepl`, `rlcompleter`, the subinterpreter modules, `test.support`, `compileall`, `py_compile`, `zipapp`, `shelve`, `pandas.read_pickle` / `read_hdf` / `eval` and `pandas.io.pickle` / `pandas.io.pytables` / `pandas.core.computation`, `sklearn` re-exports of joblib's `load` / `load_compatibility` / `NumpyUnpickler` / `read_array`, `numpy.lib.format.read_array` / `open_memmap`, `numpy.save` / `savez` / `savez_compressed` / `savetxt` / `memmap` / `tofile`, `keras` / `tensorflow` `load_model`, `sympy` `sympify` / `parse_expr` / `lambdify` and `sympy.parsing`, `torch.ops` / `torch.classes` `load_library`, and the `torch._C` TorchScript loaders. C accelerator modules (`_operator`, `_functools`, `_codecs`, `_io`, `_pyio`, `_pickle`, `_frozen_importlib`, `_ssl`, `_multiprocessing`, `_asyncio`, `_posixshmem`) are classified as their public module, so `_operator.attrgetter` is CRITICAL like `operator.attrgetter`.
- Re-exported gadgets and test helpers can no longer be allow-listed: an entry whose final name is a dangerous function name (taken from the CRITICAL deny-list rules plus the functions of module-wide rules such as `subprocess`, `pickle`, `pdb` and `runpy`) is refused in any module, and so is an entry with a test-helper module segment. `numpy.testing`, `sklearn.utils._testing`, `transformers.dynamic_module_utils`, `transformers.testing_utils` and `torch.testing._internal` are CRITICAL module-wide (this replaces the narrower `numpy.testing._private.utils.runstring` rule).
- Third-party command, code-evaluation and nested-loader gadgets are CRITICAL, so they can never be allowed: `IPython`, `ipykernel`, `pexpect`, `ptyprocess`, `sh`, `invoke`, `fabric`, `plumbum`, `sarge`, `subprocess32`, `commands`, `paramiko`, `numexpr`, `jsonpickle`, `Cython`, `pyximport`, `statsmodels.iolib.smpickle`, `statsmodels` `load_pickle`, the `yaml` and `ruamel.yaml` loaders. The distinctive modules are also in the byte-level scan of unparsed data. The deny-list can never be complete; unknown imports stay HIGH.
- Re-exported loaders and standard-library launchers are CRITICAL, so they can never be allowed: `torch.utils.model_zoo` (module-wide; `load_url` is torch.hub's `load_state_dict_from_url`), `datasets.load` (module-wide) and `datasets.load_dataset` / `load_dataset_builder` / `load_from_disk`, `mailcap` (module-wide; `findmatch` runs a shell command), the `unittest.main` module and `unittest.main` / `unittest.TestProgram`, `tkinter.Tk` / `Tcl` (and Python 2 `Tkinter`), `_tkinter` (module-wide) and `concurrent.futures.ProcessPoolExecutor`. `load_url` and `load_state_dict_from_url` are added to the dangerous final names, so re-exports such as `mylib.load_url` are refused too. These modules are also in the byte-level scan of unparsed data.
- Documented residual risk: generic import-by-string, instantiate and launcher functions (`werkzeug` / `django` `import_string`, `kombu` `symbol_by_name`, `hydra` `get_method` / `instantiate`, `transformers.pipeline`, `omegaconf.OmegaConf` ...) are not deny-listed and are accepted if you allow-list them. Without an allow-list they stay HIGH. The README now says to review every allow-list entry like code.
- A `GLOBAL`/`INST` argument over 4096 bytes that is shaped like a dotted Python name is an analysis limit (HIGH "Pickle could not be fully verified"), so a header-less stream that starts with one is no longer dismissed as not-a-pickle.
- `EXT1`/`EXT2`/`EXT4` (copyreg extension registry) imports are HIGH "Dangerous import in pickle: <unresolved>", as are imports with non-literal, malformed or over-long (more than 256 bytes) names.
- Every pickle in a stream is analysed, including concatenated pickles and legacy (non-zip) PyTorch checkpoints. Before, a malicious pickle placed after a benign one could be missed.
- A `BUILD` opcode applied to an imported class or function is HIGH "Pickle modifies imported object: `<module.name>`". Allow-list entries must match the exact module/name split, so a dotted name such as module `torch` + name `nn.modules.linear.Linear` is no longer treated as allowed.
- Files are identified by content. Analysed containers and formats:
  - zip (PyTorch checkpoints: only `.pkl` records; other zips and `.npz`: every entry, by content, up to 4 nesting levels), with a tolerant parser for archives Go rejects but PyTorch or Python accept, such as a wrong end-of-archive comment length or entry count, trailing data, prepended data or zip64.
  - Zip members compressed with bzip2 or LZMA (methods 12 and 14) are decoded.
  - gzip, bzip2, xz, lzma and zlib (including legacy joblib `ZF`), detected by content. zlib, which has a short signature, is used only when the data decodes; an lzma stream with a valid header that does not decode is HIGH (see the behaviour changes).
  - tar (including `.pth.tar` and `.tgz`); contiguous-file (`CONTTYPE`), GNU sparse and unknown-type members are analysed.
  - `.npy` arrays with an object dtype. The header is parsed like numpy's `literal_eval`: the last duplicate key wins, and `'object'` counts as an object dtype.
  - joblib files, whose raw array buffers are walked as part of the joblib layout, using numpy's exact item sizes. Ambiguous dtypes are HIGH "Pickle could not be fully verified".
  - Any other file that parses as a pickle in a 1 MiB probe.
  - A zip that cannot be opened is HIGH "Pickle could not be fully verified".
- Analysis limits (each fails closed with HIGH "Pickle could not be fully verified"):
  - 1 GiB per compressed stream or archive entry, and 2 GiB of decompressed data per scanned file across all nesting levels (was 4 GiB across archive entries).
  - Decompression ratio above 4096:1 after 32 MiB of output; xz/lzma dictionaries up to 64 MiB.
  - 100,000 zip/tar entries, 1,024 analysed zip entries and 4 nesting levels. Nested zips are no longer buffered in memory (the 256 MiB buffer is gone); see the spool under Changed.
  - 256 million opcodes, a stack depth of 1 million, a 1 million entry memo (was 8 million) and a 64 MiB string budget per stream.
  - A read error or a `$TMPDIR` spool failure during analysis.
  - A 256 MiB byte-level scan of an unparsed remainder.
 
- On Windows, directory junctions are followed like symlinks: loop detection, the INFO "Symlink target outside scan root", and the confinement of requirements `-r`/`-c` includes all see through them. Before, a junction was treated as a special file, so its contents were not scanned and the scan was reported incomplete.
- File enumeration follows symlinks, with loop detection (each directory is visited once). A symlinked scan root is resolved, and its target must be a regular file or a directory. Broken symlinks with pickle-like names are HIGH.
- The scan path is walked once per scan and every scanner reuses the listing. The walk honours `--timeout` and stops at 1,000,000 files, 100,000 directories, 1 TiB of total size, 2,000,000 entries or 256 levels. Reaching a limit, an interrupted walk, any unreadable path, or a FIFO, socket or device file makes the scan incomplete. Followed symlinks whose targets are outside the scan root are reported as INFO "Symlink target outside scan root", with the resolved target. Files are opened only if they are regular files.
- New pickle findings:
  - "Dangerous import in pickle: `<module.name>`" (CRITICAL for code execution, such as `os.system`, `builtins.eval` or `subprocess.Popen`; HIGH for other dangerous imports).
  - "Unrecognised import in pickle: `<module.name>`" (HIGH): any import not on the allow-list, one finding per import. After 50 of these in one stream, a single HIGH "More unrecognised imports in pickle" is added.
  - "Pickle could not be fully verified" (HIGH): truncated or malformed pickles, analysis limits reached, unreadable files or archive limits reached. Hex fails closed.
  - "Dangerous import pattern in unverified pickle data: `<module.name>`" (CRITICAL or HIGH): deny-listed imports found by a byte-level scan of the part of a pickle that could not be parsed.
  - "Pickle modifies imported object: `<module.name>`" (HIGH).
  - "Allowed import in pickle: `<module.name>` (allowed by flag|file)" (INFO).
  - "Compressed file not analysed" (INFO): an lz4/zstd file, or an undecodable gzip/bzip2 file, whose name does not suggest a model.
  - "Symlink target outside scan root" (INFO).
- Pickle findings carry the metadata keys `detection` (`opcode-walker`, `token-scan` or `substring-fallback`), `import`, `module`, `name`, `target` (the resolved import), `opcode`, `offset`, `reason`, `codec` and `archive_entry` (nested archive entries are joined with ` > `). `detection` can also be `content-signature`.
- New dependency `github.com/ulikunitz/xz` v0.5.18 (BSD-3-Clause) for xz/lzma decoding, with the dictionary size capped at 64 MiB.
- Scans fail closed. A scanner that times out, is cancelled, returns an error or panics makes the scan incomplete, and an incomplete scan is never graded SAFE. Before, `--timeout 0` reported a malicious file as "SAFE A+ 100" with exit 0, and errors from failing scanners were dropped.

### Fixed
- Plain pandas `DataFrame` and `Series` pickles (including `.xz`, `.bz2` and `.gz`) no longer fail with HIGH "Unrecognised import". The pandas `DataFrame`, `Series`, `Index`, `RangeIndex`, `MultiIndex`, `DatetimeIndex`, `BlockManager`, `SingleBlockManager` and `DatetimeArray` classes and the `_new_Index`, `_new_DatetimeIndex`, `_unpickle_block` and `__pyx_unpickle_NDArrayBacked` reconstructors are on the built-in allow-list.
- Listing a name that is already on the built-in allow-list (for example `torch._utils._rebuild_tensor_v2`) no longer makes Hex refuse to start.
- `-o/--output` is now honoured in JSON mode. It writes the same JSON document that is printed to stdout. It used to be ignored silently.
- In JSON mode, stdout carries only the JSON document. "Results saved to", warnings and verbose diagnostics go to stderr.
- Scans of paths under /home, /tmp, /var and relative `..` paths are no longer refused.
- Requirements files reached through a symlink that points outside the scan root, such as `requirements.txt` in a Hugging Face cache snapshot (a link into `blobs/`), are read and matched again, as before 5.0.0, instead of making the scan incomplete with "manifest not read: ... (outside the scan root)". Their `-r`/`-c` includes are still confined to the scan root. (AC-97)
- The scan timeout is enforced. Scanners that ignore cancellation are abandoned about 2 seconds after the deadline and reported as incomplete.
- Running `hex` with no path argument scans the current directory instead of panicking.
- Scanner panics are recovered and reported as an incomplete scan instead of crashing the process.
- JSON mode now honours `--workers`. It used to run every scanner at once.

### Changed
- JSON summary has new fields: `scan_complete` (boolean), `incomplete_scanners` (array, always present) and `scan_errors` (object mapping scanner to reason, present only when the scan is incomplete).
- JSON `results` is `[]` instead of `null` when there are no findings.
- `incomplete_scanners` can contain the pseudo-scanner `filesystem`, for unreadable paths, FIFOs, sockets or device files, walk limits, or a walk interrupted by the timeout. Its `scan_errors` entry lists up to 5 unreadable paths.
- JSON summary field `allow_list` (only when an allow-list is used).
- Decompressed data is spooled once: in memory up to 8 MiB, then to an unlinked temporary file in `$TMPDIR`, which is removed after the file is analysed. This can use up to 2 GiB of temporary disk per scanned file.
- Heuristic scanners that read whole files into memory now skip files over 64 MiB instead of loading them. The pickle detector streams files and is unaffected.
- New grade `INCOMPLETE`, used for every incomplete scan. Its verdict starts with "INCOMPLETE - Scan did not finish; this is NOT a clean result (...)" and adds the partial verdict when it is not SAFE. Text mode also prints "SCAN INCOMPLETE - N scanner(s) did not complete:" with the reasons, and every mode prints "Error: scan incomplete: ..." to stderr.
- The pickle detector version is now 2.0.0.
- **Licence of the vulnerability data**: `LICENSE` gains a "Vulnerability data" addendum, and a new `NOTICE` file carries the attribution. The vulnerability data embedded in or published with Hex is not subject to the Commons Clause License Condition and remains under its original licences, CC-BY-4.0 and Apache-2.0, as listed in NOTICE (GitHub Advisory Database, PyPA Advisory Database and OSS-Fuzz under CC-BY-4.0; OpenSSF Malicious Packages under Apache-2.0; modified). The rest of Hex stays under Apache-2.0 with the Commons Clause. `NOTICE` ships in every database release, in the binary (`hex update --notice`) and in the Docker images at `/usr/share/doc/hex/NOTICE`.

### Removed
- **The legacy CVE database and its fetchers**: 8 hard-coded fallback advisories (some wrong, such as CVE-2023-4863 listed against transformers), the auto-update goroutine, the live NVD, GitHub Advisory, CISA and ATLAS sources, and the `vulnfetch` command.
- **`NVD_API_KEY` is no longer used** by hex. hex no longer reads `GITHUB_TOKEN`, `LAYEREDHEX_DB_PATH` or `~/.layeredhex`.
- **Legacy database files are no longer read:** `~/.layerd/hex/vulns.db`, `~/.layerd/hex/vulndb.db` and `~/.layeredhex/vulndb.db`. `hex update` reports any it finds ("legacy DB ... is no longer used and can be deleted") and never deletes them. The new file is `~/.layerd/hex/vulndb-v1.bin`, in the same directory, so existing Docker volume mounts at `/home/hex/.layerd/hex` keep working.
- The unsigned `vulnerability-db.tar.gz`, `vulnerability-db/` and `vuln-stats.txt` that were committed to the repository.

### Security
- Scans make no network requests: only `hex update` uses the network, and a test enforces which packages may import `net`.
- Every vulnerability database is verified on install and on every load: an Ed25519 signature by a CI key that a compiled-in Layerd root key has delegated to (at most 180 days), the content hash, the dates, a set of known advisories that must be present and match, and (when the binary embeds a snapshot) that at least 95% of the snapshot's advisories are retained. `hex update` also refuses rollbacks, large shrinks and a feed more than 14 days old. An installed database that fails verification is `invalid`; hex does not silently fall back to the embedded snapshot.
- `--vulndb-max-age off` (or `HEX_VULNDB_MAX_AGE=off`) removes the age bound on the database. Advisories published after the snapshot are then missed, and because a scan does not re-check the signing delegation, a database signed under a leaked or retired CI key is no longer limited to 180 + 90 days. `off` is an explicit opt-in, recorded as `expiry_disabled: true`; so are `hex update --allow-stale-remote` and `--allow-shrink`.
- The module's `go` directive is now 1.26 (was 1.21), so the binary uses Go 1.26's secure defaults instead of Go 1.21's: `hex update` no longer offers TLS RSA key exchange or 3DES cipher suites, or accepts SHA-1 TLS signatures or RSA keys under 1024 bits.

## [4.0.1] - 2026-04-21

### Added
- `--all-scanners` flag to bypass the pre-trained model scanner gate and run all 30 scanner modules.

### Changed
- The banner reports how many scanners were skipped for a pre-trained model, for example `Scanners: 10 active  (20/30 skipped — not applicable to pre-trained model; use --all-scanners to override)`.

## [4.0.0] - 2026-04-21

### Added
- SBOM inventory pass: walks the target directory, parses `README.md` YAML frontmatter and `config.json` / `generation_config.json`, and hashes artefacts in parallel (SHA-256; `--sbom-no-hashes` to skip, `--sbom-max-hash-mb` ceiling, default 2048).
- CycloneDX 1.5 output with the `machine-learning-model` component type, stable `pkg:huggingface/<name>@<rev>` bom-refs and vulnerabilities linked to package components via `affects[].ref`.
- SPDX 2.3 output with `CONTAINS` / `DEPENDS_ON` / `GENERATED_FROM` / `HAS_PREREQUISITE` relationships and purl external references, plus an automatic CycloneDX-VEX companion file.
- Framework dependency inference and a pinned `transformers@<version>` from `config.json`; git HEAD provenance as the model version.

### Changed
- False-positive reduction on pre-trained models (284 findings down to 2 on HuggingFace `gpt2`): the pre-trained scanner gate was expanded from 3 to 21 scanners, PII matches are validated, tokenizer/vocab files are skipped for PII scanning, and README.md YAML frontmatter is accepted as a model card / license declaration.
- The LLM scanner no longer treats `merges.txt` / `vocab.txt` as prompt files.

Releases 3.0.1 and 3.0.2 have no changelog entries. Tags `v4.0.2` and `v4.0.3` point to the same commit, which still reports version 4.0.1.

## [3.0.0] - 2026-04-04

### Added
- Model Poisoning Detection scanner with data poisoning, gradient poisoning, and label flipping detection
- Federated Learning Security scanner for Byzantine attacks and aggregation tampering
- Model Extraction Prevention scanner with API query pattern analysis
- RAG Security scanner for knowledge base and vector database security
- Differential Privacy Verification scanner with privacy budget analysis
- Explainability Attack Detection for SHAP/LIME manipulation
- Model Watermarking & Fingerprinting scanner for ownership verification
- Quantization & Compression Security scanner for bit-flip attacks
- Multi-Modal Security scanner for cross-modal injection attacks
- Model Drift & Degradation Monitoring for performance tracking
- Homomorphic Encryption Compatibility checker
- Zero-Knowledge Proof Integration validator
- Synthetic Data Detection for AI-generated content identification
- Model Behavior Anomaly Detection for runtime monitoring
- Supply Chain Provenance Tracking with blockchain support
- Regulatory Compliance scanner for GDPR/CCPA/EU AI Act
- Edge Deployment Security scanner for IoT/edge scenarios
- AutoML Security scanner for NAS poisoning detection
- Comprehensive test coverage for new scanners
- Enhanced documentation with architecture diagrams

### Changed
- Upgraded from 12 to 30 total security scanners
- Improved scanner registration system for better modularity
- Enhanced CLI output with better progress indication
- Optimized memory usage for large-scale scanning
- Updated vulnerability database format for faster lookups

### Fixed
- Memory leak in entropy analyzer for files > 1GB
- Race condition in parallel scanner execution
- False positives in backdoor detection for legitimate patterns
- SBOM generation for models with non-ASCII metadata

## [2.1.3] - 2026-02-01

### Fixed
- Critical security vulnerability in pickle detector
- Docker image versioning metadata
- Go module compatibility issues

### Security
- Patched CVE-2026-0001 in dependency chain
- Updated to Go 1.26.1 for security patches

## [2.1.0] - 2026-01-15

### Added
- Performance monitoring metrics
- Configurable scan depth controls
- Extended model format support (.ckpt, .pdiparams)

### Changed
- Optimized scanning algorithm for 40% speed improvement
- Reduced memory footprint by 25%
- Improved error messages with actionable remediation steps

### Fixed
- Timeout handling for network-based scans
- Unicode handling in model metadata
- Path traversal vulnerability in file operations

## [2.0.0] - 2025-12-15

### Added
- Adversarial Robustness Scanner with FGSM/PGD attack detection
- Backdoor Detector using Neural Cleanse algorithm
- LLM Security scanner for prompt injection and jailbreaks
- Privacy Leakage scanner for PII detection
- License Compliance checker for GPL compatibility
- Real-time CVE database integration (NVD/OSV)
- CVSS v3.1 scoring with EPSS metrics
- Multi-format SBOM generation (JSON, CycloneDX, SPDX)
- AI/ML metadata extraction for model cards
- Training provenance capture

### Changed
- Complete rewrite of scanner architecture for modularity
- Migrated from Python to Go for better performance
- Improved CLI interface with colored output
- Enhanced Docker security with distroless option
- Upgraded minimum Go version to 1.21

### Deprecated
- Legacy JSON output format (v1 schema)
- Python-based scanner modules

### Removed
- Experimental TensorFlow.js model support
- Beta features from v1.x branch

## [1.2.0] - 2025-11-01

### Added
- Support for HuggingFace model formats
- Batch processing capabilities
- CI/CD integration examples

### Changed
- Improved pickle detection accuracy by 30%
- Enhanced entropy analysis with better thresholds
- Optimized Docker image size (reduced by 20MB)

### Fixed
- False negatives in manifest scanner
- Incorrect severity ratings for certain CVEs
- Docker permission issues on SELinux systems

## [1.1.0] - 2025-10-01

### Added
- Docker Compose examples
- Kubernetes deployment manifests
- Prometheus metrics endpoint
- Health check endpoints

### Changed
- Improved Docker build process with multi-stage builds
- Enhanced logging with structured output
- Better error recovery mechanisms

### Fixed
- Container startup issues on ARM64
- Log rotation in long-running scans
- Signal handling for graceful shutdown

## [1.0.0] - 2025-09-01

### Added
- Initial release with 7 core scanners
- Model Discovery Engine for 15+ formats
- Pickle Security Scanner
- Entropy Analyzer
- Signature Verifier
- Manifest Scanner
- Metadata Inspector
- Basic CLI interface
- Docker container support
- Text, JSON, and Table output formats
- Recursive directory scanning
- Configurable timeouts
- Vulnerability database (offline)

### Known Issues
- Limited support for distributed model files
- No real-time vulnerability updates
- Basic remediation suggestions

---

## Legend

- `Added` for new features
- `Changed` for changes in existing functionality
- `Deprecated` for soon-to-be removed features
- `Removed` for now removed features
- `Fixed` for any bug fixes
- `Security` for vulnerability patches

---

For detailed upgrade instructions, see RELEASES.md
For security advisories, visit https://hex.layerd.com/security