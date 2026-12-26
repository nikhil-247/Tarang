# Contributing to Tarang

Thank you for considering a contribution to Tarang. The project is an open-source defensive network-security analytics prototype. Contributions that improve correctness, reproducibility, documentation, accessibility, and safe use are welcome.

## Before you start

- Read the [README](README.md), [architecture](docs/ARCHITECTURE.md), [benchmark protocol](docs/BENCHMARK.md), and [threat model](docs/THREAT_MODEL.md).
- For a substantial change, open an issue first so the scope and intended behavior can be discussed.
- For a security vulnerability, do not open a public issue. Follow [SECURITY.md](SECURITY.md).

## Development setup

Tarang supports Python 3.11 and newer.

```bash
git clone https://github.com/nikhil-247/Tarang.git
cd Tarang
python -m venv .venv
```

Activate the virtual environment:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install the package and test dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -e ".[test]"
```

Run the test suite:

```bash
pytest -q
```

The standard CI workflow also runs the synthetic-data training smoke test:

```bash
python scripts/generate_dataset.py --rows 1200 --output /tmp/network_events.csv
python scripts/train.py --input /tmp/network_events.csv --model-dir /tmp/tarang-models
```

## Running the NSL-KDD benchmark

The benchmark is separate from the quick test suite. It downloads the pinned NSL-KDD files, verifies their checksums, trains the benchmark pipeline, and evaluates against the untouched test set.

```bash
python scripts/download_nsl_kdd.py
python scripts/benchmark_nsl_kdd.py
```

The benchmark can take longer than unit tests and requires a network connection for the initial dataset download. Do not run it merely to validate a documentation-only change.

Read [docs/BENCHMARK.md](docs/BENCHMARK.md) before changing data preparation, training, threshold selection, or metric reporting. Keep the final test set out of training and threshold selection.

## Contribution guidelines

- Keep pull requests focused and explain the problem they solve.
- Add or update tests for behavior changes and bug fixes.
- Preserve deterministic behavior where practical.
- Validate input schemas and handle invalid or missing values explicitly.
- Keep synthetic demonstration results separate from public-benchmark results.
- Do not describe benchmark performance as production detection performance.
- Update documentation when commands, APIs, model behavior, limitations, or outputs change.
- Avoid adding large datasets, generated reports, model binaries, credentials, or personal data to the repository.
- Do not add dependencies unless they are needed; explain new runtime or development dependencies in the pull request.
- Use clear commit messages and describe any breaking changes.

## Pull request checklist

Before requesting review:

1. Run `pytest -q`.
2. Run the relevant smoke test or benchmark when your change affects that path.
3. Update documentation and tests where appropriate.
4. Confirm that no secrets, private traffic captures, personal data, or generated artifacts are included.
5. Explain what was tested and identify any remaining limitations.

By submitting a contribution, you agree that it will be distributed under the repository's [MIT License](LICENSE).
