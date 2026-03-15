# AGENTS.md

## Cursor Cloud specific instructions

This is a skeleton repository named **scRNAseq** (single-cell RNA sequencing). As of the initial setup, it contains only a `README.md` — no source code, dependencies, build system, or tests.

### Environment

- Python 3.12 is available on the system.
- R is **not** installed by default.
- No package manager config (e.g. `requirements.txt`, `pyproject.toml`, `environment.yml`) exists yet.

### When code is added

Once the repository has actual code and dependency files, update the VM update script (via `SetupVmEnvironment`) accordingly (e.g. `pip install -r requirements.txt` or `pip install -e .`). Also update this section with lint/test/build/run commands.
