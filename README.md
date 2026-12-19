# Hex - AI Model Security Scanner by Layerd AI

![Version](https://img.shields.io/badge/version-v5.1.0-blue) ![Docker Pulls](https://img.shields.io/docker/pulls/layerd/hex) ![Image Size](https://img.shields.io/docker/image-size/layerd/hex/latest) ![License](https://img.shields.io/badge/license-Apache%202.0%20%2B%20Commons%20Clause-orange)

**Enterprise-Grade AI/ML Model Security Scanner**

[Website](https://hex.layerd.com) | [GitHub](https://github.com/Layerd-AI/Hex) | [Support](mailto:support@layerd.com) | [Release notes](RELEASES.md)

## Overview

Hex scans AI/ML model files and repositories for malicious pickles, vulnerable or malicious Python dependencies, and compliance issues. Pickles are analysed statically (opcodes, never unpickled) with a default-deny import policy. Python dependencies are checked against an offline, signed copy of the OSV PyPI advisories that is embedded in the image; scans never use the network.

Hex is distributed as the Docker image [`layerd/hex`](https://hub.docker.com/r/layerd/hex). There are no binary downloads or package-manager packages. This repository holds the documentation, release notes and CI examples; the scanner source code is not public.

**Documentation:** [Vulnerability database](docs/vulnerability-database.md) · [Docker usage](docs/docker.md) · [Scanner tuning](docs/scanner-tuning.md) · [Security metrics](docs/security-features.md) · [Verifying images](docs/verifying-images.md) · [CI examples](examples/) · [Release notes](RELEASES.md) · [Changelog](CHANGELOG.md)

## Key Features

**Malicious model detection**
- **Pickle analysis without unpickling**: static opcode analysis of pickle protocols 0-5, including pickles inside PyTorch checkpoints, zip, tar, gzip, bzip2, xz, lzma, zlib, `.npy`/`.npz` and joblib files. Files are identified by content, not extension.
- **Default-deny import policy**: dangerous imports (for example `os.system`, `subprocess`, `eval`) are CRITICAL; any import not on the allow-list is HIGH. Trusted classes can be allowed with `--allow-import` / `--allow-imports-file`.
- **Code execution outside pickles** (`model-code-execution`): Keras Lambda bytecode and unsafe Keras modules (CVE-2024-3660, CVE-2025-1550 classes), GGUF chat-template Jinja SSTI (CVE-2024-34359 class), and download-and-execute, encoded-exec or shell calls in Python files shipped with a model. Files are parsed as bytes only.
- **Entropy and binary-pattern analysis** for hidden payloads and suspicious strings in model files.
- **Integrity checks**: checksums, signatures and git-LFS / `SHA256SUMS` bindings.

**Dependency security**
- **Vulnerable Python dependencies** from `requirements*.txt` (with includes), `pyproject.toml`, `poetry.lock`, `uv.lock`, `Pipfile` / `Pipfile.lock`, `setup.py`, `setup.cfg` and conda environment files, matched with real PEP 440 version ranges.
- **Offline, signed vulnerability database** (OSV PyPI, Ed25519-signed by Layerd), embedded in the image and refreshed with `hex update`. Scans never use the network.
- **Malicious packages** are CRITICAL `MALWARE` findings that always fail the scan; insecure `http://` package sources are HIGH.

**Model inventory and documentation**
- **Model discovery** for common formats, including `.safetensors`, `.pt`/`.pth`, `.bin`, `.onnx`, `.h5`, `.pb`, `.tflite`, `.gguf`, `.msgpack`, `.mlmodel`, `.joblib` and pickles.
- **Model card and metadata extraction**: architecture, base model, training and dataset information from `README.md` front matter, `config.json` and model cards.
- **SBOM / ML-BOM**: CycloneDX 1.5 (native `machine-learning-model` components) and SPDX 2.3 (with a CycloneDX-VEX companion when there are findings), with file hashes and vulnerability links.
- **License compliance**: missing, restricted or incompatible licences and model-specific use restrictions.

**AI/ML risk checks**
- **LLM configuration**: prompt-injection and jailbreak patterns, system-prompt leakage, unsafe settings and excessive agency.
- **Privacy**: PII in model files and metadata, and memorisation / inversion risk indicators.
- **Defence-posture modules** (heuristic, based on the files present): adversarial robustness, backdoors, poisoning, model extraction, federated learning, differential privacy, explainability, watermarking, quantization, multi-modal, RAG, drift, homomorphic encryption, zero-knowledge proofs, synthetic data, behaviour anomalies, provenance, regulatory compliance, edge deployment and AutoML. Most are skipped automatically for published pre-trained models (see Scanner Modules).

**Built for CI**
- **Fail-closed results**: an incomplete scan is never reported as clean (exit 3). Exit codes are the same in text and `--json` mode.
- **One bounded file-system walk** under `--timeout`, with parallel scanners (`--workers`).

## Tags

| Tag | Meaning |
|-----|---------|
| `5.1.0` | v5.1.0, released 2026-12-18; rebuilt with the newest vulnerability DB after each weekly DB release |
| `latest` | the most recent release (currently `5.1.0`); rebuilt the same way |
| `5.1.0-db<YYYYMMDD>` | v5.1.0 rebuilt with the vulnerability DB released on that date, e.g. `5.1.0-db20261221` |
| `5.0.0` | the previous release (2026-12-14); no longer rebuilt once 5.1.0 is out |
| `sha-<commit>` | the original release build of a specific commit |

`5.1.0` and `latest` move to a new digest at each rebuild, so `docker pull` keeps the embedded DB fresh. A pinned digest never changes. Platforms: `linux/amd64`, `linux/arm64`. Pin a version, or better a digest, in CI. v5.1.0 release digest: `sha256:29d49c72251a50f7041f6d2886a45976af6ce849217cdbd7d35f3b8b76909c4a`. v5.0.0 release digest:
`sha256:e02f1a3c08540941f963e978e667750c4e02b25d7419ae3755cc55c5d35fea1f`.

**v5.1.0** adds the `model-code-execution` scanner and fixes false positives found on 175 popular Hugging Face models. Two changes can affect CI: `.py` files that call `os.system`, `os.popen` or `subprocess` with `shell=True` are now HIGH (exit 1), and finding IDs now use the full path, so findings saved by 5.0.0 show as new once. **v5.0.0 was a major release that changed CI behaviour** (exit codes, JSON-mode exit status, default-deny pickle imports, dependency checks). Read the [CHANGELOG](CHANGELOG.md) before upgrading.

## Quick Start

```bash
# Scan the current directory
docker run --rm -v $(pwd):/scan:ro layerd/hex:5.1.0 /scan

# Scan a single model file
docker run --rm -v $(pwd):/scan:ro layerd/hex:5.1.0 /scan/model.safetensors

# JSON report (exit codes as in text mode)
docker run --rm -v $(pwd):/scan:ro layerd/hex:5.1.0 /scan --json > report.json

# CycloneDX 1.5 SBOM into a writable output directory (writable by uid 1000)
mkdir -p output && chmod 777 output
docker run --rm -v $(pwd):/scan:ro -v $(pwd)/output:/output \
  layerd/hex:5.1.0 /scan --sbom /output/sbom.cdx.json --sbom-format cyclonedx
```

### Hardened run

```bash
docker run --rm \
  --security-opt=no-new-privileges:true \
  --cap-drop=ALL \
  --read-only --tmpfs /tmp/hex \
  -v $(pwd):/scan:ro \
  layerd/hex:5.1.0 /scan
```

With `--read-only`, keep `--tmpfs /tmp/hex`: Hex spools decompressed data in `$TMPDIR` (`/tmp/hex`), and a spool it cannot write makes the pickle analysis fail closed.

## SBOM / ML-BOM Generation

`--sbom PATH` also writes an SBOM during the scan; `--sbom-format` selects `json` (default, Hex's own format with AI/ML metadata), `cyclonedx` or `spdx`. Write it to a mount that uid 1000 can write, not to the read-only `/scan`.

- **Inventory pass**: walks HuggingFace-style directories, parses `README.md` YAML frontmatter, reads `config.json` / `generation_config.json`, and hashes files in parallel (SHA-256).
- **CycloneDX 1.5**: `machine-learning-model` components, `pkg:huggingface/<name>@<rev>` bom-refs, and `vulnerabilities[]` linked to the affected package component with `affects[].ref`.
- **SPDX 2.3**: `CONTAINS`, `DEPENDS_ON`, `GENERATED_FROM` and `HAS_PREREQUISITE` relationships and purl external references. SPDX 2.3 cannot carry vulnerabilities, so when there are findings Hex also writes a CycloneDX-VEX companion file next to it.
- **Framework inference**: for example `.safetensors` → `pkg:pypi/safetensors`, `.onnx` → `pkg:pypi/onnxruntime`, `.bin`/`.pt` → `pkg:pypi/torch`, plus a pinned `transformers` version from `config.json`.
- **Git provenance**: the HEAD commit of a `.git/` tree in the scan target becomes the model version.
- **Hashing controls**: `--sbom-no-hashes` skips hashing (fast, for CI); `--sbom-max-hash-mb` (default 2048) skips files larger than that.

```bash
mkdir -p output && chmod 777 output

# CycloneDX 1.5 ML-BOM
docker run --rm -v $(pwd):/scan:ro -v $(pwd)/output:/output \
  layerd/hex:5.1.0 /scan --sbom /output/sbom.cdx.json --sbom-format cyclonedx

# SPDX 2.3 (plus a CycloneDX-VEX companion when there are findings)
docker run --rm -v $(pwd):/scan:ro -v $(pwd)/output:/output \
  layerd/hex:5.1.0 /scan --sbom /output/sbom.spdx.json --sbom-format spdx

# Fast SBOM for CI, without file hashes
docker run --rm -v $(pwd):/scan:ro -v $(pwd)/output:/output \
  layerd/hex:5.1.0 /scan --sbom /output/sbom.cdx.json --sbom-format cyclonedx --sbom-no-hashes
```

## Scanner Modules

Hex has 31 scanner modules. The core ones are pickle detection (static opcode analysis with a default-deny import policy), code-execution detection in Keras, GGUF and model Python files (`model-code-execution`), dependency checks against the vulnerability database (`manifest-scanner`), model discovery, entropy analysis, metadata and model-card extraction, signature checks, license compliance, LLM security and privacy leakage. The other modules look for evidence of training-pipeline or deployment defences: adversarial robustness, backdoors, poisoning, federated learning, model extraction, differential privacy, explainability attacks, watermarking, quantization, multi-modal, RAG, drift, homomorphic encryption, zero-knowledge proofs, synthetic data, behaviour anomalies, provenance, regulatory compliance, edge deployment and AutoML.

For a published pre-trained model (for example a HuggingFace directory), most of those defence-posture modules do not apply and are skipped; the banner shows, for example, `Scanners: 11 active  (20/31 skipped — not applicable to pre-trained model; use --all-scanners to override)`. `--all-scanners` runs them anyway; `--verbose` lists the skipped modules; `--skip` turns off modules by name.

## Pickle Detection

Hex parses pickle opcodes statically, for pickle protocols 0 to 5. **It never unpickles or executes a file.** It records every import a pickle makes (`GLOBAL`, `INST` and `STACK_GLOBAL` opcodes, plus the `EXT1`/`EXT2`/`EXT4` extension-registry opcodes) and analyses every pickle in a stream, including concatenated pickles and legacy (non-zip) PyTorch checkpoints.

### Import policy: default deny

Every import is checked against a deny-list of dangerous globals and an **exact** built-in allow-list of `module.name` entries. The built-in allow-list covers the tensor and array rebuild helpers that plain PyTorch and NumPy files use (for example `torch._utils._rebuild_tensor_v2`, `torch.nn.parameter.Parameter`, the `torch.nn` module classes, numpy dtypes and random-generator state), the pandas `DataFrame`/`Series` classes and reconstructors (`pandas.core.frame.DataFrame`, `pandas.core.series.Series`, `Index`, `RangeIndex`, `MultiIndex`, `DatetimeIndex`, `BlockManager`, `SingleBlockManager`, `DatetimeArray`, `_new_Index`, `_new_DatetimeIndex`, `pandas._libs.internals._unpickle_block` and `pandas._libs.arrays.__pyx_unpickle_NDArrayBacked`) and plain containers such as `collections.OrderedDict`. There are no wildcard entries for whole packages. The module/name split must match exactly: `torch.nn.modules.linear.Linear` imported as module `torch` and name `nn.modules.linear.Linear` is not allowed.

- **Deny-listed imports** are CRITICAL when they can run code, start processes, write files or load further pickles. Examples: `os.system`, `posix.system`, `subprocess.*`, `builtins.eval`, `builtins.exec`, `builtins.open`, `shutil.*`, `runpy`, `ctypes`, `torch.load`, `torch.hub`, `numpy.load`, `pickle.loads`. Standard-library and library helpers that run commands or load code or pickles are CRITICAL too, for example `uuid._get_command_stdout`, `_osx_support`, `doctest`, `pdb`, `idlelib`, `shelve`, `compileall`, `pandas.read_pickle`, `pandas.eval`, the `sklearn` re-exports of joblib's `load`, `keras`/`tensorflow` `load_model`, `sympy.sympify`, `torch.ops.load_library`, `numpy.lib.format.read_array` and the numpy file writers (`numpy.save`, `savez`, `savetxt`, `memmap`, `tofile`). Test helpers and third-party command, code-evaluation and loader modules are CRITICAL too: `numpy.testing`, `sklearn.utils._testing`, `transformers.dynamic_module_utils`, `transformers.testing_utils`, `torch.testing._internal`, `IPython`, `ipykernel`, `pexpect`, `ptyprocess`, `sh`, `invoke`, `fabric`, `plumbum`, `sarge`, `subprocess32`, `commands`, `paramiko`, `numexpr`, `jsonpickle`, `Cython`, `pyximport`, `statsmodels.iolib.smpickle`, `statsmodels` `load_pickle`, the `yaml` loaders (`load`, `load_all`, `unsafe_load*`, `full_load*`) and the `ruamel.yaml` loaders (`load`, `load_all`, `unsafe_load`, `round_trip_load`). Re-exported loaders and standard-library launchers are CRITICAL too: `torch.utils.model_zoo` (`load_url` is torch.hub's weight loader), `datasets.load` and `datasets.load_dataset` / `load_dataset_builder` / `load_from_disk`, `mailcap` (`findmatch` runs a shell command), the `unittest.main` module and `unittest.main` / `unittest.TestProgram` (import an arbitrary module), `tkinter.Tk` / `tkinter.Tcl` (run a Python profile file), `_tkinter` and `concurrent.futures.ProcessPoolExecutor`. Other names in these packages, such as `unittest.mock.Mock`, `datasets.arrow_dataset.Dataset` or `concurrent.futures.ThreadPoolExecutor`, are not deny-listed. The deny-list can never be complete; an import it does not name is still HIGH (next bullet). Other deny-listed imports are HIGH, for example `sys`, other `os` functions, network modules, `operator` and `functools`. An import reached through an attribute path (for example `threading._os.system`) is classified by its resolved target, which is recorded in `metadata.target`. C accelerator modules are classified as their public module (`_operator.attrgetter` as `operator.attrgetter`, likewise `_functools`, `_codecs`, `_io`, `_pickle`, `_ssl`, `_asyncio`).
- **Any import that is not on an allow-list is HIGH** ("Unrecognised import in pickle"). This fails the scan (exit 1).
- **`EXT1`/`EXT2`/`EXT4` imports** cannot be resolved statically. They are HIGH "Dangerous import in pickle: <unresolved>". Imports whose module or name is not a literal string, is malformed, or is longer than 256 bytes are also HIGH.
- **A pickle that modifies an imported class or function** (a `BUILD` opcode applied to an imported global, which sets attributes on the class itself) is HIGH "Pickle modifies imported object: <module.name>", even when the import itself is allowed.

Out of the box, some legitimate models therefore fail the scan with exit 1. Examples: scikit-learn models saved with `pickle` or `joblib` (classes such as `sklearn.ensemble._forest.RandomForestClassifier`), and full-model saves (`torch.save(model)`) whose class is defined in your own code, such as `__main__.Net`. Plain PyTorch state dicts and checkpoints, HuggingFace `pytorch_model.bin` files, NumPy arrays and plain pandas `DataFrame`/`Series` pickles pass. Scipy sparse matrices still need an allow-list entry (`scipy.sparse._csr.csr_matrix`). Other pandas types (for example `Timestamp`, `Categorical` or `Period` data) are still HIGH, and those whose reconstructor is private (for example `pandas._libs.tslibs.timestamps._unpickle_timestamp`) cannot be allowed. To accept the classes you trust, use an allow-list (next section).

### Allowing imports: `--allow-import` and `--allow-imports-file`

> **Warning: review every allow-list entry like code.** An allowed name is a callable that the unpickler may invoke with arguments chosen by whoever wrote the file. Add only the specific classes your own models are built from, and **never add a name just because a model's README, a download page or an error message tells you to.** The refusal rules below catch known dangerous names, but they cannot catch every one (see [Residual risk](#residual-risk-allow-listed-gadgets)).

You can extend the built-in allow-list for one scan:

- `--allow-import module.name` allows one exact import. Repeat the flag for more.
- `--allow-imports-file <path>` reads exact imports from a file: one `module.name` per line. Text after `#` is a comment, and blank lines are ignored. A leading UTF-8 byte-order mark is ignored.
- Both can be combined. Allow-lists are never read automatically; nothing is taken from the scan target.

Hex refuses to start (exit 1, nothing is scanned) when:
- an entry is not an exact `module.name`: wildcards (`sklearn.*`), a bare module (`sklearn`), more than one name on a line, or anything other than ASCII identifiers (`[A-Za-z_][A-Za-z0-9_]*` segments; fullwidth or other look-alike letters are refused);
- an entry is on the deny-list at any point of its dotted path, with C accelerator modules matched as their public module. This covers code execution, OS access and nested deserialization, for example `posix.system`, `os.path.join`, `sys.modules`, `builtins.getattr`, `torch.hub.load`, `_operator.attrgetter`. **An allow-list can never downgrade a deny-listed import**;
- an entry has a private or dunder final name (`mymod._helper`, `__main__.__reduce__`), a private top-level module other than `__main__` and `__torch__` (`_operator.itemgetter`, `_mymod.Foo`; for `__torch__` see below), or a dunder segment after the top-level module (`mymod.__dict__.Foo`). Private submodules of a package are allowed, so `sklearn.tree._classes.DecisionTreeClassifier` and `__main__.Net` still work;
- an entry's final name is the name of a deny-listed module, because it would import a module object (`posixpath.os`, `mypkg.sys`, `mypkg.numpy`, `mypkg.torch`). The check is on the name only, so a lowercase function or attribute that happens to share a module's name, for example `mymod.trace`, `mymod.signal`, `mymod.platform` or `mymod.code`, is also refused. The third-party modules above add more such names, for example `mylib.invoke`, `mylib.yaml`, `mylib.sh`, `mylib.fabric`, `mylib.commands`, `mylib.statsmodels`, `mylib.datasets`, `mylib.unittest`, `mylib.tkinter` or `mylib.mailcap`;
- an entry's final name is a dangerous function name, in any module, because a library can re-export a dangerous function under another name (`sklearn.utils._testing.check_output` is `subprocess.check_output`). The names come from the CRITICAL deny-list rules plus the functions of module-wide rules, for example `system`, `popen`, `Popen`, `run`, `call`, `check_output`, `load`, `loads`, `read_pickle`, `eval`, `exec`, `compile`, `open`, `rename`, `replace`, `runstring`, `measure`, `evaluate`, `import_module`, `locate`, `local`, `Command`, `decode`, `rmtree`, `load_url`, `load_state_dict_from_url`, `load_dataset`, `load_dataset_builder`, `load_from_disk`, `main`, `TestProgram`, `Tk` and `Tcl`, and any name starting with `exec`, `spawn`, `posix_spawn`, `fork` or `kill` (so `mymod.execute` is refused too). Matching is case-sensitive: `mymod.Run` or `mymod.Executor` is not refused by this rule;
- an entry has a test-helper module segment, at any level and in any letter case: `test`, `tests`, `_tests`, `testing`, `_testing`, `conftest`, `testing_utils`, `test_utils`, `_test_utils`, `testutils`, `_testutils`, or a segment starting with `test_` (`tests.models.Foo`, `myproj.test_utils.Foo`). Only module segments are checked, so a class named `mylib.TestFoo` is not refused by this rule;
- the `--allow-imports-file` path, after resolving symlinks, is inside the scan root.

**TorchScript and rust-bert archives (`__torch__.*`).** TorchScript files and rust-bert / tch `.ot` files name their classes in the `__torch__` namespace (for example `rust_model.ot` imports `__torch__.Module`), so they get HIGH "Unrecognised import in pickle: \_\_torch\_\_.Module" by default. `__torch__` is the one private top-level module that an entry may name: `__torch__.<Name>` or `__torch__.<dotted.path>.<Name>`, for example `--allow-import __torch__.Module`. All the other rules above still apply to the rest of the entry, and the rest is also checked against the deny-list on its own, so `__torch__.os.system`, `__torch__.os.path.Foo`, `__torch__._Module` or `__torch__.tests.Module` are refused. Other private or dunder top-level modules (`_operator`, `__builtin__`, `__builtins__`) are still refused. Such an entry is applied only to a pickle record inside a zip archive laid out like a TorchScript or `torch.save` archive: `<root>/data.pkl` with `<root>/data/` storage records, `<root>/constants.pkl`, or a `<root>/code/` directory, for a pickle under that `<root>`. In a standalone pickle file, or any other archive, the import stays HIGH even when it is allow-listed, and the finding says so. The layout check is not a signature: it only keeps a `__torch__` entry from applying to arbitrary pickles. A deny-listed import in the same archive is still CRITICAL.

An entry that is already on the built-in allow-list (for example `torch._utils._rebuild_tensor_v2` or `numpy.core.multiarray._reconstruct`) is accepted and changes nothing, even when its name is private or breaks another of the name rules above. The format and deny-list checks still run first.

**Your own names can be refused.** These rules check names, not behaviour, so a class or function of your own whose final name is on the dangerous-name list (for example `mymod.evaluate` in a `FunctionTransformer(func=mymod.evaluate)` pickle, or `mymod.run`, `mymod.load`, `mymod.open`, `myproj.main`, `myproj.Tk`) or that is defined in a test module (`tests/`, `test_*.py`) cannot be allowed. Hex refuses to start rather than accept it. Rename the function or move the class to a non-test module, then save the model again.

An allowed import is reported as INFO "Allowed import in pickle: <module.name> (allowed by flag|file)", so it stays visible in the report but does not fail the scan. Deny-listed imports in the same file are still CRITICAL/HIGH. The JSON summary records what was allowed in `allow_list`:

```json
"allow_list": {
  "source": "file",
  "path": "/work/policy/hex-allowed-imports.txt",
  "sha256": "9edd5a19321e927caf93224d070872545f99c06b212dd860bbf980d645427df1",
  "entries": [
    "sklearn.ensemble._forest.RandomForestClassifier",
    "sklearn.linear_model._logistic.LogisticRegression",
    "sklearn.pipeline.Pipeline",
    "sklearn.preprocessing._data.StandardScaler",
    "sklearn.tree._classes.DecisionTreeClassifier",
    "sklearn.tree._tree.Tree"
  ]
}
```

`source` is `flag`, `file` or `flag+file`. `path` and `sha256` are present only when a file is used. Text mode prints `Allowed pickle imports: N (source)` in the banner.

**Example: scikit-learn pipeline and random-forest models.** Keep the file outside the model directory, for example `policy/hex-allowed-imports.txt`:

```
# scikit-learn classes our models are built from (reviewed by the ML platform team)
sklearn.pipeline.Pipeline
sklearn.preprocessing._data.StandardScaler
sklearn.linear_model._logistic.LogisticRegression
sklearn.ensemble._forest.RandomForestClassifier
sklearn.tree._classes.DecisionTreeClassifier
sklearn.tree._tree.Tree
```

```bash
# The allow-list must be outside the scanned directory, so mount it separately
docker run --rm -v "$PWD/models:/scan:ro" -v "$PWD/policy:/policy:ro" \
  layerd/hex:5.1.0 /scan --json --allow-imports-file /policy/hex-allowed-imports.txt
```

Without the file, each of these models gives three HIGH "Unrecognised import in pickle" findings (exit 1). With it, they give INFO "Allowed import in pickle" findings, and the scan exits 0 if there is nothing else. The names come from the "Unrecognised import" findings of a scan without the allow-list; review each one before you add it, then copy it exactly.

**Example: full PyTorch model save with a custom class.**

```bash
docker run --rm -v "$PWD/checkpoints:/scan:ro" layerd/hex:5.1.0 /scan --allow-import __main__.Net
```

**Security guidance:**
- **Allowing a class means trusting its unpickling code.** The class's `__reduce__`, `__setstate__` and constructor run when the file is loaded. Only allow classes from libraries and code you trust, and allow the specific classes you need, not everything a scan reports.
- **Keep the allow-list file outside the scanned artefact** (Hex enforces this for the scan root) **and protect it with CODEOWNERS review**, so that a change to a model cannot also change what is allowed. The `sha256` in the JSON summary lets you check which version of the file was used.
- **Long term, move off pickle.** Use SafeTensors for weights, and [skops](https://skops.readthedocs.io/) (which has its own trusted-types check) or ONNX for scikit-learn models.

#### Residual risk: allow-listed gadgets

The deny-list and the refusal rules can never be complete. Libraries contain generic import-by-string, instantiate and launcher functions that take a name or config and then import, build or run whatever it points to. Hex does not refuse them as allow-list entries, so **if you allow one, a pickle can use it to run arbitrary code and the scan still passes.** Known examples are `werkzeug.utils.import_string`, `django.utils.module_loading.import_string`, `kombu.utils.imports.symbol_by_name`, `hydra.utils.get_method` and `hydra.utils.instantiate`, `transformers.pipeline`, `omegaconf.OmegaConf`, `joblib.memory.MemorizedFunc`, `sentence_transformers.SentenceTransformer` and `accelerate.commands.launch.launch_command`. Without an allow-list entry they are still HIGH "Unrecognised import" (exit 1). Treat any entry that is a loader, a resolver (`import_string`, `symbol_by_name`, `get_method`), a factory (`instantiate`, `pipeline`) or an entry point as a red flag, and do not allow it. The long-term fix is to stop loading pickles: use SafeTensors or skops.

### Which files are analysed

Files are identified by their content, not only their extension. Every regular file under the scan path is checked, except `.py` files, which get a separate source check for unsafe deserialization calls. Compression is detected from the file's bytes, not its name.

| Content | How it is analysed |
|---------|--------------------|
| Pickle stream (any protocol) | Opcode analysis. Files with the extensions `.pkl`, `.pickle`, `.pth`, `.pt`, `.bin`, `.ckpt`, `.joblib`, `.sav`, `.dill`, `.p`, `.pck`, `.pcl`, `.pkl3` or `.pk`, or that start with a protocol 2-5 header, are always analysed. Other files with no recognised signature get a probe walk of their first 1 MiB and are analysed if they parse as a pickle. |
| Zip (PyTorch `torch.save` checkpoints, `.npz`, any zip) | In a PyTorch checkpoint (an archive with a `data.pkl` record) only the `.pkl` records are analysed, because the other records are raw tensor storage. In any other zip, every entry is identified by content, including nested archives. Stored, deflate, bzip2 and LZMA zip members are decoded. Zips that Go's zip reader rejects but PyTorch or Python accept (wrong end-of-archive comment length or entry count, trailing or prepended data, zip64) are read by a tolerant parser. A zip that cannot be opened at all is HIGH "Pickle could not be fully verified". |
| gzip, bzip2, xz, lzma (`.lzma` / joblib `lzma`), zlib (including legacy joblib `ZF`) | Decompressed, and the result is identified by content. A compressed file that does not contain a pickle (for example `data.csv.xz`) is not a finding. zlib has a short signature, so it is only used when the data actually decodes. An lzma stream whose header is valid but which the decoder refuses (for example a dictionary above 64 MiB), and an xz stream whose data the decoder refuses (for example the BCJ or delta filters, which Python's `lzma` supports), are HIGH "Pickle could not be fully verified" whatever the file is called, even `data.csv.xz`. |
| lz4, zstd | **Not decoded.** If the name after the compression suffix suggests a model or pickle, the file is HIGH "Pickle could not be fully verified". That means a pickle or model extension (for example `model.pkl.zst`, `.pt`, `.bin`, `.npy`, `.dat`, `.h5`, `.safetensors`, `.tar`, `.zip`), no extension at all (for example `logs.zst`), or one of the words `model`, `pickle`, `pkl`, `joblib`, `ckpt`, `checkpoint`, `weights` or `torch`. Otherwise it is INFO "Compressed file not analysed" (for example `data.csv.lz4`). The same rule applies to a gzip or bzip2 stream that fails to decode before producing any data (xz and lzma are always HIGH, see the row above). |
| tar (`.tar`, `.pth.tar`, legacy PyTorch tar, `.tgz` and other compressed tars) | Every member that carries file data is identified by content, including contiguous-file (`CONTTYPE`), GNU sparse and unknown-type members. |
| `.npy` | The header is parsed like numpy's own parser. Arrays with an object dtype are analysed as pickles, because `numpy.load(allow_pickle=True)` unpickles them. Numeric arrays are skipped. A header that cannot be parsed is treated as an object array. |
| joblib | The joblib layout (pickle with raw array buffers between opcodes) is walked using numpy's item sizes, so that array data is not mistaken for a truncated pickle. If a dtype's size cannot be determined, the result is HIGH "Pickle could not be fully verified". |

Decompressed data is written once to a spool: in memory up to 8 MiB, then an unlinked temporary file in `$TMPDIR`. This can use up to 2 GiB of temporary disk space per scanned file, and the space is released when the file has been analysed. Make sure `$TMPDIR` has room when scanning large compressed models.

Limits: reaching any of them while a stream is being parsed as a pickle gives HIGH "Pickle could not be fully verified", whatever the file is called and whether or not it has a pickle header. The same applies when reading stops on an error: an I/O error, a corrupt compressed stream, or a spool that cannot be written (for example `$TMPDIR` missing, unwritable or full once the decompressed data passes 8 MiB). Files whose content fails to parse as a pickle early, such as uncompressed text or raw weights, are not affected.
- Decompression: 1 GiB per compressed stream or archive entry, and 2 GiB in total per scanned file across all nesting levels.
- Decompression ratio: a stream that has produced more than 32 MiB of output and is above 4096:1 is stopped as a possible decompression bomb. Normal deflate data cannot reach this ratio, but a huge, almost-all-zero array compressed with bzip2 or xz can.
- xz/lzma dictionaries up to 64 MiB.
- Archive structure: up to 100,000 zip or tar entries and 1,024 analysed zip entries per archive, nested up to 4 levels deep.
- Pickle parsing: 256 million opcodes, a stack depth of 1 million, a 1 million entry memo, 1 million concatenated pickles and a 64 MiB string budget per stream.
- A `GLOBAL` or `INST` module or name longer than 4096 bytes that is shaped like a dotted Python name (letters, digits, `_` or non-ASCII bytes; no segment empty or starting with a digit), at any point in the stream, even as its first opcode. Other over-long lines, such as a CSV header with commas or a hex string that starts with a digit, are parse errors, because Python could not import them either. A rare false positive is a file that starts with `c` or `i` followed by a single 4 KiB+ line of identifier characters.

When a pickle cannot be fully parsed, up to 256 MiB of the rest of the stream is scanned byte by byte for deny-listed imports.

### Findings

| Finding title | Severity | Meaning |
|---------------|----------|---------|
| `Pickle format detected` | MEDIUM | The file is a pickle (or contains one) and could run code when loaded. Reported once per file, including PyTorch checkpoints, so a benign `.bin` / `.pt` checkpoint gets one MEDIUM finding. |
| `Dangerous import in pickle: <module.name>` | CRITICAL or HIGH | The pickle imports a deny-listed global (see the import policy above). `<unresolved>` is used for extension-registry and other imports that cannot be resolved statically (HIGH). |
| `Unrecognised import in pickle: <module.name>` | HIGH | The pickle imports a global that is on neither the built-in allow-list nor your allow-list. There is one finding per distinct import. |
| `More unrecognised imports in pickle` | HIGH | Added when a stream has more than 50 unrecognised imports; only the first 50 are listed individually. |
| `Allowed import in pickle: <module.name> (allowed by flag\|file)` | INFO | The import is on your `--allow-import` / `--allow-imports-file` list. |
| `Pickle modifies imported object: <module.name>` | HIGH | The pickle applies `BUILD` to an imported class or function. Legitimate checkpoints never do this. |
| `Pickle could not be fully verified` | HIGH | The pickle could not be fully analysed. Causes: truncated or malformed data, an analysis, decompression or archive limit, a read or `$TMPDIR` spool error, an xz/lzma stream the decoder refuses, another undecodable compressed stream with a model-like name, or an unreadable path (including a broken symlink with a pickle-like name). Imports after the stopping point were not checked, so the file is **not** verified safe. |
| `Dangerous import pattern in unverified pickle data: <module.name>` | CRITICAL or HIGH | A deny-listed import was found by the byte-level scan of the part of a pickle that could not be parsed. |
| `Compressed file not analysed` | INFO | An lz4 or zstd file (or an undecodable gzip or bzip2 stream) whose name does not suggest a model. |

Pickle findings carry these `metadata` keys where they apply: `detection` (`opcode-walker`, `token-scan`, `substring-fallback` or `content-signature`), `import`, `module`, `name`, `target` (the resolved import), `opcode`, `offset`, `reason`, `codec` and `archive_entry` (the entry inside an archive; nested entries are joined with ` > `).

The titles `Dangerous pattern detected in pickle` and `Unknown imports in pickle` are no longer produced. Update any tooling that matches on them.

Known limits of static analysis: Hex records imports but does not evaluate what the pickle does with them (for example `REDUCE` call chains). The allow-lists contain only exact `module.name` pairs, and an allowed class can still have unsafe behaviour of its own.

### File system walk: symlinks, special files and unreadable paths

Hex walks the scan path **once** per scan, and every scanner reuses that listing. The walk counts against `--timeout`: if it is still running when the timeout expires, the scan is incomplete (exit 3 unless there are CRITICAL/HIGH findings).

- **Symlinks** to files and directories are followed, with loop detection (each directory is visited once). Findings are reported at the path through the link (for example `models/shared/model.pkl`).
- **Symlinks whose target is outside the scan path** are followed too, and each one is reported as INFO "Symlink target outside scan root" with the resolved target in the description and `metadata.target`. This finding does not change the exit code. Targets outside the scan path count against the same limits and timeout. Dependency manifests reached this way are read, including requirements files in a Hugging Face cache snapshot that link into `blobs/`; their `-r`/`-c` includes must still resolve inside the scan path (see [Symlinked files and includes](docs/user/vulnerability-database.md#symlinked-files-and-includes)).
- **Windows directory junctions** (`mklink /J`) are followed like symlinks: with loop detection, the same outside-the-scan-path INFO, and the same confinement for requirements includes.
- **If the scan path itself is a symlink**, Hex scans its target. The scan path (or its target) must exist and be a regular file or a directory; a FIFO, socket or device is rejected with exit 1 before it is opened. Paths are not refused by name: paths under `/home`, `/tmp` or `/var` and relative paths such as `../repo` are scanned.
- **Broken symlinks** are HIGH "Pickle could not be fully verified" only when the name has a pickle-like extension. Otherwise they are ignored.
- **FIFOs, sockets and device files** (including a symlink to `/dev/zero`) are never opened. They make the scan incomplete: `filesystem` is added to `incomplete_scanners`, and `scan_errors.filesystem` names them. With no other CRITICAL/HIGH findings, the scan **exits 3**.
- **Unreadable files and directories** also make the scan incomplete (`filesystem`, and usually `model-discovery` for a directory). `scan_errors.filesystem` lists up to 5 paths. The pickle detector also reports each unreadable path as HIGH "Pickle could not be fully verified", so **a default scan with an unreadable path exits 1**. It exits 3 only if no CRITICAL or HIGH finding was made, for example with `--skip pickle-detector`.
- **Walk limits:** 1,000,000 files, 100,000 directories, 1 TiB of total file size, 2,000,000 entries visited and 256 levels of nesting. Reaching a limit stops the walk and makes the scan incomplete (`filesystem`).

The heuristic scanners that read whole files into memory (for example the metadata, LLM, privacy and behaviour scanners) skip files larger than 64 MiB. The pickle detector streams files and is not affected by this cap.

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Scan complete, no CRITICAL or HIGH findings |
| `1` | At least one gating CRITICAL or HIGH finding, or a usage/argument error |
| `2` | Invalid `--vulndb-max-age` or `HEX_VULNDB_MAX_AGE` |
| `3` | Scan incomplete (timeout, scanner failure, walk limit, special files; or, for Python dependencies, a missing, invalid or expired vulnerability DB or an unparsable requirement) and no CRITICAL/HIGH finding |

The same codes apply in text, table and JSON mode.

## Vulnerability Database

The image embeds a signed snapshot of the vulnerability database. For the v5.0.0 release build this is release `vulndb-20261213-2145` (db_version `2026.12.13.2130`); for the v5.1.0 release build it is release `vulndb-20261218-2112` (db_version `2026.12.18.2110`); both from [Layerd-AI/layerd-hex-vulndb](https://github.com/Layerd-AI/layerd-hex-vulndb/releases) (public, data only); the labels `com.layerd.hex.vulndb.release` and `com.layerd.hex.vulndb.version` name it. A new database is published weekly. Refresh it into a volume with `hex update`; only that step needs network access.

```bash
# Download, verify and install the latest database into a volume
docker run --rm -v hex-data:/home/hex/.layerd/hex layerd/hex:5.1.0 update

# Scan with it (offline)
docker run --rm -v hex-data:/home/hex/.layerd/hex -v "$PWD":/scan:ro layerd/hex:5.1.0 /scan

# Which database will scans use, and how old is it? (no network)
docker run --rm -v hex-data:/home/hex/.layerd/hex layerd/hex:5.1.0 update --status

# Air-gapped: install a downloaded hexvulndb-v1.bin without network access
docker run --rm -v hex-data:/home/hex/.layerd/hex -v "$PWD":/in:ro \
  layerd/hex:5.1.0 update --offline-file /in/hexvulndb-v1.bin
```

See [docs/vulnerability-database.md](docs/vulnerability-database.md) for details.

After 30 days the database is reported as stale (warning only). A database more than 90 days old makes scans of repositories with Python dependencies exit 3: use a current image tag, refresh the volume as above, or set `-e HEX_VULNDB_MAX_AGE=off` to accept old data (this removes the protection against old or compromised data). Hex no longer uses an NVD API key.

## Output Examples

The examples below are real output from a scan of a directory that holds one malicious protocol-0 pickle (`models/model.pkl`, which imports `os.system`). File paths are absolute in the real output; they are shown here as `/work/...`.

### JSON Output Structure

`hex ./models --json` (exit code `1`, stderr empty). The `results` array is trimmed to the two pickle findings; the full report also has a license finding and a model-artifact finding (4 in total).

```json
{
  "summary": {
    "total_issues": 4,
    "critical": 1,
    "high": 0,
    "medium": 2,
    "low": 1,
    "security_score": 58,
    "security_grade": "C-",
    "verdict": "REVIEW REQUIRED - Moderate security risks",
    "scan_complete": true,
    "incomplete_scanners": []
  },
  "results": [
    {
      "id": "HEX-VULN-2D2F18E3-4c1a",
      "type": "VULNERABILITY",
      "severity": "MEDIUM",
      "title": "Pickle format detected",
      "description": "File /work/models/model.pkl uses pickle serialization which can execute arbitrary code",
      "file_path": "/work/models/model.pkl",
      "confidence": 1,
      "remediation": "Convert model to safer formats like SafeTensors or ONNX",
      "references": [
        "https://github.com/pytorch/pytorch/issues/52596"
      ],
      "cwe": [
        "CWE-502",
        "CWE-915"
      ],
      "cvss": {
        "version": "3.1",
        "vector_string": "CVSS:3.1/AV:L/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H",
        "base_score": 7.8,
        "base_severity": "HIGH"
      },
      "metadata": {
        "first_seen": "2026-12-11T20:38:48.999472Z",
        "seen_count": 1,
        "status": "NEW"
      }
    },
    {
      "id": "HEX-MAL-D57F0B76-4c1a",
      "type": "MALWARE",
      "severity": "CRITICAL",
      "title": "Dangerous import in pickle: os.system",
      "description": "OS command execution: pickle in /work/models/model.pkl imports os.system (GLOBAL at offset 0); the unpickler resolves it when the file is loaded",
      "file_path": "/work/models/model.pkl",
      "confidence": 0.95,
      "remediation": "Do not load this file. Obtain the model from a trusted source and prefer SafeTensors; if you must load it, use torch.load(weights_only=True)",
      "references": [
        "https://docs.python.org/3/library/pickle.html#restricting-globals"
      ],
      "cwe": [
        "CWE-502",
        "CWE-94"
      ],
      "cvss": {
        "version": "3.1",
        "vector_string": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H",
        "base_score": 10,
        "base_severity": "CRITICAL"
      },
      "epss": 0.975,
      "metadata": {
        "detection": "opcode-walker",
        "first_seen": "2026-12-11T20:38:48.999474Z",
        "import": "os.system",
        "module": "os",
        "name": "system",
        "offset": 0,
        "opcode": "GLOBAL",
        "reason": "OS command execution",
        "seen_count": 1,
        "status": "NEW",
        "target": "os.system"
      }
    }
  ]
}
```

### JSON summary fields

| Field | Type | Meaning |
|-------|------|---------|
| `total_issues`, `critical`, `high`, `medium`, `low` | integer | Finding counts. |
| `security_score` | integer | 0-100 score from the finding counts. It is still reported for incomplete scans, but it then covers only the scanners that finished. |
| `security_grade` | string | `A+` to `F`, or `INCOMPLETE` when any scanner did not complete. |
| `verdict` | string | One of `SAFE - ...`, `CAUTION - ...`, `REVIEW REQUIRED - ...`, `NOT RECOMMENDED - ...`, `UNSAFE - ...`, or `INCOMPLETE - ...` for an incomplete scan. |
| `scan_complete` | boolean | `true` only if every scanner ran to completion. **New.** |
| `incomplete_scanners` | array of strings | Names of the scanners that did not complete. Always present; `[]` when the scan is complete. Can include the pseudo-scanner `filesystem` (unreadable paths, special files, walk limits or a walk interrupted by the timeout). **New.** |
| `scan_errors` | object | Maps each incomplete scanner to the reason. Present only when the scan is incomplete. **New.** |
| `allow_list` | object | Present only when `--allow-import` or `--allow-imports-file` is used: `source` (`flag`, `file` or `flag+file`), `path` and `sha256` of the allow-list file (only with a file), and the sorted `entries`. **New.** |
| `vuln_db` | object | The vulnerability DB the scan used: `status` (`ok`, `stale`, `expired`, `missing`, `invalid`, or `unused` with `--skip manifest-scanner`), `origin` (`installed`, `embedded` or `none`), `version`, `built_at`, `source`, `source_snapshot_at`, `age_days`, `stale_after_days`, `max_age_days` (`null` when expiry is off), `expiry_disabled`, `entry_count`, `key_id`, `path` (installed only), `error` (only on a problem) and `warnings`. See [the JSON section of the DB guide](docs/user/vulnerability-database.md#json-output-summaryvuln_db). **New.** |
| `dependency_vulns_gating` | boolean | The `--fail-on-dependency-vulns` setting. **New.** |
| `unparsed_requirements_allowed` | boolean | The `--allow-unparsed-requirements` setting. **New.** |

`results` is always an array. It is `[]` (not `null`) when there are no findings.

Check `scan_complete` (or the exit code) before you trust a `SAFE` verdict or an empty `results` array.

### Incomplete scan (JSON)

The summary of a scan where the `privacy-leakage` scanner was still running when a 1-second timeout expired (`hex ./models --json --timeout 1`, exit code `3`):

```json
{
  "summary": {
    "total_issues": 4,
    "critical": 0,
    "high": 0,
    "medium": 2,
    "low": 2,
    "security_score": 86,
    "security_grade": "INCOMPLETE",
    "verdict": "INCOMPLETE - Scan did not finish; this is NOT a clean result (1 scanner(s) did not complete: privacy-leakage)",
    "scan_complete": false,
    "incomplete_scanners": [
      "privacy-leakage"
    ],
    "scan_errors": {
      "privacy-leakage": "still running at scan timeout (abandoned)"
    }
  }
}
```

stderr: `Error: scan incomplete: 1 scanner(s) did not complete: privacy-leakage`

If the same scan also had a CRITICAL finding, the exit code would be `1` and the verdict would end with `; findings so far: UNSAFE - Critical security vulnerabilities detected`.

### Command Line Output

`hex ./models` (exit code `1`; progress bar lines removed):

```
Target: /work/models
Mode: Directory
Scanners: 11 active  (20/31 skipped — not applicable to pre-trained model; use --all-scanners to override)
Workers: 4 threads
────────────────────────────────────────────────────────────
Scan completed in 3ms
────────────────────────────────────────────────────────────
Total Issues Found: 4
  Critical: 1
  Medium: 2
  Low: 1

════════════════════════════════════════════════════════════
Security Score: C- (58/100)
Verdict: REVIEW REQUIRED - Moderate security risks
════════════════════════════════════════════════════════════

Detailed Findings:
──────────────────────────────────────────────────
│         ID          │ SEVERITY │     TYPE      │                 TITLE                 │   FILE    │
│ HEX-COMP-EE04205... │ MEDIUM   │ COMPLIANCE    │ No license file detected              │ models    │
│ HEX-COMP-FFC43AF... │ LOW      │ COMPLIANCE    │ Model artifact detected: model.pkl    │ model.pkl │
│ HEX-VULN-2D2F18E... │ MEDIUM   │ VULNERABILITY │ Pickle format detected                │ model.pkl │
│ HEX-MAL-D57F0B76... │ CRITICAL │ MALWARE       │ Dangerous import in pickle: os.system │ model.pkl │
```

An incomplete scan in text mode shows the grade and the reasons:

```
Security Score: INCOMPLETE (86/100)
Verdict: INCOMPLETE - Scan did not finish; this is NOT a clean result (1 scanner(s) did not complete: privacy-leakage)
════════════════════════════════════════════════════════════

SCAN INCOMPLETE - 1 scanner(s) did not complete:
  - privacy-leakage: still running at scan timeout (abandoned)
```

## Main Options

| Flag | Description | Default |
|------|-------------|---------|
| `--format, -f` | Output format: `text`, `json`, `table` | `text` |
| `--json` | Shorthand for `--format json` | false |
| `--output, -o` | Also write the results to this file | - |
| `--timeout` | Scan timeout in seconds (env `HEX_TIMEOUT`); a scan that hits it is incomplete (exit 3) | 300 |
| `--workers, -w` | Number of concurrent workers | 4 |
| `--skip` | Skip scanner modules by name, for example `entropy-analyzer,metadata-inspector` | - |
| `--all-scanners` | Also run the scanners skipped for pre-trained models | false |
| `--allow-import`, `--allow-imports-file` | Allow exact pickle imports (`module.name`) that are otherwise HIGH "Unrecognised import" | - |
| `--fail-on-dependency-vulns` | Exit 1 on CRITICAL/HIGH dependency vulnerabilities (malware and insecure sources always gate) | true |
| `--vulndb-max-age` | Vulnerability DB expiry in days (1-3650) or `off` (env `HEX_VULNDB_MAX_AGE`) | 90 |
| `--allow-unparsed-requirements` | Report unparsable requirement lines as INFO instead of exit 3 | false |
| `--sbom`, `--sbom-format` | Write an SBOM: `json`, `cyclonedx`, `spdx` | -, `json` |
| `--verbose, -v` | Verbose output | false |

Run `docker run --rm layerd/hex:5.1.0 --help` and `docker run --rm layerd/hex:5.1.0 update --help` for the full list.

## CI/CD Integration

### GitHub Actions

```yaml
- name: Security Scan with Hex
  uses: docker://layerd/hex:5.1.0
  with:
    args: /github/workspace --json --output hex-results.json

- name: Upload Hex report
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: hex-results
    path: hex-results.json
```

### GitLab CI

```yaml
security_scan:
  image:
    name: layerd/hex:5.1.0
    entrypoint: [""]
  script:
    - hex . --json --output hex-report.json
  artifacts:
    when: always
    paths:
      - hex-report.json
```

The JSON report is Hex's own format; it is not SARIF. Complete examples for GitHub Actions, GitLab CI, Jenkins, Docker Compose and Kubernetes are in [examples/](examples/).

## Image Details

- Alpine 3.25 runtime, digest-pinned; static Go 1.26.12 binary at `/usr/local/bin/hex`
- Runs as user `hex` (uid 1000); working directory `/scan`; data directory `/home/hex/.layerd/hex`
- Includes `bash`, `git`, `curl` and `openssh-client`
- Data attribution: `/usr/share/doc/hex/NOTICE` (also `hex update --notice`)
- Scanned with Grype before release; a CRITICAL finding blocks the release

## Verify the Image

Images are signed keyless with cosign (Sigstore). Verify the v5.1.0 release build:

```bash
cosign verify layerd/hex@sha256:29d49c72251a50f7041f6d2886a45976af6ce849217cdbd7d35f3b8b76909c4a \
  --certificate-identity "https://github.com/Layerd-AI/layerd-hex/.github/workflows/docker-release.yml@refs/heads/main" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Each [GitHub Release](https://github.com/Layerd-AI/Hex/releases) prints the exact digest and identity for that release. The identity string names Layerd's internal release workflow, which builds and signs every release image. It is a fixed value to copy exactly as shown, not a page you can open. More detail: [docs/verifying-images.md](docs/verifying-images.md).

## Support and Resources

- Documentation: this repository ([docs/](docs/))
- GitHub Issues: https://github.com/Layerd-AI/Hex/issues
- Enterprise Support: support@layerd.com
- Security issues: see [SECURITY.md](SECURITY.md)

## License

Apache 2.0 with the Commons Clause (see [LICENSE](LICENSE)). The embedded vulnerability data stays under its original licences (CC-BY-4.0, Apache-2.0), as listed in [NOTICE](NOTICE). For commercial licensing, contact hello@layerd.com.

---

Copyright 2026 Layerd AI.
