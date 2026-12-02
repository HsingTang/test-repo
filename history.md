# History

`test-repo` (`HsingTang/test-repo`) is a scratch repository for trying agent workflows. Every commit is by HsingTang. The list below is `main` through `7a9f83a` (2026-12-02).

## Commits

### 2026-11-11 — Initial commit (`04668fc`)

Added `README.md` with the title and the word "test".

### 2026-11-11 — Add hello world Python script (`83f34e1`, #1)

Added `hello_world.py` at the repository root. The script prints `Hello, World!`.

### 2026-11-11 — Add hello world script under cursor directory (`457b8b1`, #2)

Added `cursor/hello-world.sh`, a two-line shell hello-world. This file was removed in the next change.

### 2026-11-11 — Add NYC taxi average fare by hour Databricks analysis (`9ae475b`, #3)

Two changes landed in this pull request:

- Moved `hello_world.py` to `cursor/hello_world.py` and deleted `cursor/hello-world.sh`.
- Added `cursor/db-access-test/`:
  - `analyze_fare_by_hour.py` queries `samples.nyctaxi.trips` on the Databricks warehouse named `Serverless Starter Warehouse`, computes average fare by pickup hour, and writes a matplotlib bar chart.
  - `fare_by_hour.png` is that chart.
  - `README.md` documents the SQL and how to rerun the script.

### 2026-11-24 — Add hello_world.md for Nov 24 validation (`25ae0f9`, #5)

Added `nov-24-validate/hello_world.md`, a one-line file containing `Hello, world!`.

### 2026-12-02 — Add repository summary (`7a9f83a`, #6)

Added `summary.md`, a short description of the files and history. It was written before this file existed, so it still says the repository has 6 tracked files and 5 commits.

## Current tree

After #6, `main` has these tracked files:

- `README.md`
- `summary.md`
- `cursor/hello_world.py`
- `cursor/db-access-test/analyze_fare_by_hour.py`
- `cursor/db-access-test/fare_by_hour.png`
- `cursor/db-access-test/README.md`
- `nov-24-validate/hello_world.md`

There is no dependency file, test suite, or CI configuration. The Databricks script needs workspace authentication plus `databricks-sdk`, `pandas`, and `matplotlib`.
