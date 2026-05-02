---
name: data-reproducibility-check
description: Use when the user wants to verify a tabular data file (CSV / Parquet) loads deterministically — computes the file's SHA-256, row count, column count, and column dtypes, and writes a stable `repro_check.json` next to the input. Re-running on the same file must produce a byte-identical JSON.
---

# data-reproducibility-check

A tiny reproducibility sanity check for a tabular dataset. It does **not** validate semantics; it only confirms that the file content and its parsed shape/dtypes are stable across runs.

## When to use

- Before sharing a dataset with collaborators, to publish a fingerprint they can re-verify.
- After a data-prep pipeline, to confirm the output is byte-identical to a prior run.
- As the first step of any analysis notebook, to fail fast if the input drifted.

## How to run

Given an input file `<path>` (CSV or Parquet), run:

```bash
python -m repro_check <path>
```

The check writes `<path>.repro_check.json` containing:

```json
{
  "path": "<basename>",
  "sha256": "<hex digest of the raw file bytes>",
  "n_rows": <int>,
  "n_cols": <int>,
  "columns": [{"name": "<col>", "dtype": "<pandas dtype string>"}, ...],
  "tool_version": "data-reproducibility-check/0.1"
}
```

Keys are sorted; floats are not used; output is deterministic.

## Reference implementation (drop into `repro_check.py`)

```python
import hashlib, json, sys
from pathlib import Path
import pandas as pd

def main(path: str) -> None:
    p = Path(path)
    sha = hashlib.sha256(p.read_bytes()).hexdigest()
    df = pd.read_parquet(p) if p.suffix == ".parquet" else pd.read_csv(p)
    out = {
        "path": p.name,
        "sha256": sha,
        "n_rows": int(df.shape[0]),
        "n_cols": int(df.shape[1]),
        "columns": [{"name": c, "dtype": str(df[c].dtype)} for c in df.columns],
        "tool_version": "data-reproducibility-check/0.1",
    }
    out_path = p.with_suffix(p.suffix + ".repro_check.json")
    out_path.write_text(json.dumps(out, sort_keys=True, indent=2) + "\n")
    print(out_path)

if __name__ == "__main__":
    main(sys.argv[1])
```

## Verifying reproducibility

```bash
python -m repro_check data/my_table.csv
mv data/my_table.csv.repro_check.json /tmp/run1.json
python -m repro_check data/my_table.csv
diff /tmp/run1.json data/my_table.csv.repro_check.json   # must be empty
```

A non-empty diff means the file bytes, row count, column count, or dtypes changed between runs.
