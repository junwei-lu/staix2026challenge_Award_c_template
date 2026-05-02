# [Award C] data-reproducibility-check

> **Team info**
> | Legal name | Affiliation | Institutional email | Kaggle username |
> |---|---|---|---|
> | [Name 1] | [University / Company / Independent] | [email] | [kaggle_user] |
> | [Name 2] | [University / Company / Independent] | [email] | [kaggle_user] |
>
> **Registered team name:** [TeamName]

---

## What it does

A one-shot sanity check for a tabular dataset: it computes the file's SHA-256, row count, column count, and column dtypes, and writes the result to a deterministic `*.repro_check.json` sidecar. Run it twice on the same file — if the JSONs aren't byte-identical, your data drifted.

## Demo link

GitHub repository: https://github.com/junwei-lu/staix2026challenge_Award_c_template

## Agent Design and Architecture

| Component | What it does |
|---|---|
| Brain / LLM | `claude-sonnet-4.6` — selects the skill when the user asks to verify or fingerprint a dataset |
| Memory | None across runs; the JSON sidecar acts as the persistent fingerprint |
| Planning | Single-step: hash bytes → load with pandas → emit canonical JSON |
| Action | Invokes `python -m repro_check <path>` via Bash |
| Execution | Standard Claude Code environment; no GPU, no network |
| Observation | Diff two sidecars to detect drift; non-empty diff = reproducibility failure |
| Response | Prints the sidecar path and surfaces any diff to the user |

## Reproducibility

Clone the repo and follow the README:

```bash
git clone https://github.com/junwei-lu/staix2026challenge_Award_c_template
cd staix2026challenge_Award_c_template
claude
# > Use the data-reproducibility-check skill on data/my_table.csv
```

Reference implementation and exact JSON schema live in `.claude/skills/data-reproducibility-check/SKILL.md`.
