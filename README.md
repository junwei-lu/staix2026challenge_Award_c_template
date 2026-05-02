# Award C Template — STAI-X Challenge 2026

This repository is a **minimal template** for the Award C (Statistical Skill / Agent Module) submission. It includes one tiny example skill — `data-reproducibility-check` — to demonstrate the structure. Replace it with your real skill or agent module.

---

## Award C requirements (restated from `rules.md`)

Award C is a **community-voted** recognition of reusable statistical skills or agent modules contributed during the competition.

### What to submit

A **Kaggle Discussion post** describing **one (1)** statistical skill or agent module other participants can adopt. Examples:

- A reusable data-cleaning agent
- A data-visualization skill
- A statistical inferential agent for general data analysis with uncertainty assessment, robustness, and reproducibility checks
- An agent-orchestration module (planner / memory / observer pattern) tailored to statistical analysis tasks

### Required content

Use the post template (see `AWARD_C_POST_TEMPLATE.md` in this repo). Each post must include:

1. **Title prefix:** `[Award C]` followed by the skill/agent name.
2. **What it does** (1–3 sentences).
3. **Demo link** — required. Any one of:
   - Public GitHub repository for the agent or skill
   - Short screen-capture video (≤ 3 minutes) of the skill in action
   - Live web demo (HuggingFace Space, Streamlit Cloud, etc.)
4. **Architecture** — brief breakdown of the modules (brain/LLM, memory, planning, action, execution, observation, response, etc.). Diagrams welcome.
5. **Reproducibility** — link to the notebook or repo with reproduction instructions.
6. **Team** — names + affiliations.

### Deadline & evaluation

- Posts must be published by **2026-06-08 11:59pm UTC** (one week before Phase I ends) to allow meaningful community voting.
- Posts published after this date are ineligible.
- Community upvotes accumulate through Phase I; reviewers break ties by quality, reproducibility, and demo clarity.

---

## What is in this template

```
staix2026challenge_Award_c_template/
├── .claude/
│   └── skills/
│       └── data-reproducibility-check/
│           └── SKILL.md            # tiny example skill
├── AWARD_C_POST_TEMPLATE.md        # fill-in-the-blank Kaggle post
└── README.md                       # this file
```

## Example skill: `data-reproducibility-check`

A one-shot sanity check that confirms a data file loads deterministically: it computes the file's SHA-256, the row/column counts, and the column dtypes, and writes the result to `repro_check.json`. Re-running on the same file must produce a byte-identical JSON. See `.claude/skills/data-reproducibility-check/SKILL.md`.

## Reproducing the example skill

From the repo root, with Claude Code installed:

```bash
claude
# then in the session:
# > Use the data-reproducibility-check skill on data/my_table.csv
```

The skill writes `repro_check.json` next to the input file. Run it twice and `diff` the two outputs — they must be identical.
