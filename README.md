# `kaggle-case-study`

`kaggle-case-study` is a Codex skill for turning an existing model result, experiment notebook, or rough analysis into a polished, reproducible, Kaggle-grade case study.

The skill is designed for the stage after modeling. It does not try to invent a new model from scratch. Instead, it takes an already promising result and upgrades the artifact around it so the final notebook is:

- reproducible from raw data
- clear about preprocessing, modeling, and evaluation
- visually polished
- structured like a publishable Kaggle notebook

## What It Does

The workflow focuses on six things:

1. Audit the current notebook or experiment artifact.
2. Reconstruct the exact experiment protocol inside the notebook.
3. Reshape the notebook into a strong case-study narrative.
4. Upgrade charts and layout into presentation-grade visuals.
5. Keep the story centered on the model and pipeline, not hidden automation.
6. Re-run the notebook end to end and check it against a Kaggle-quality bar.

## Repository Layout

```text
.
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── kaggle_quality_bar.md
    ├── notebook_structure.md
    ├── reproducibility_checklist.md
    └── viz_patterns.md
```

## When To Use It

Use this skill when you already have one of the following:

- a trained model with good metrics
- a rough exploratory notebook
- a notebook that works locally but is not portable
- a notebook with good results but weak presentation

Typical use cases:

- packaging a competition solution into a public write-up
- converting internal experiment output into a reader-friendly case study
- making a notebook self-contained for Kaggle publication
- improving notebook structure, visuals, and trustworthiness without changing the core task

## What “Good” Looks Like

A finished notebook produced with this skill should:

- run from raw attached data without hidden local state
- explain the full path from data audit to final evaluation
- compare reasonable baselines against the winning model
- include interpretation and error analysis
- avoid layout bugs like text overlap or unreadable charts
- read like a finished artifact rather than a working draft

## Install Or Copy

If you use a local Codex skills directory, copy this folder into your skills root so the repo name becomes the skill name:

```bash
cp -R kaggle-case-study ~/.codex/skills/
```

After that, you can invoke it with:

```text
Use $kaggle-case-study to turn this experiment notebook into a fully reproducible, publish-ready Kaggle case study.
```

## Notes

- The skill is intentionally model-agnostic. It works for classification, regression, and other structured modeling notebooks as long as there is a clear experiment result to package.
- The quality bar assumes the reader should judge the notebook on modeling clarity and credibility, not on whether an AI system was involved.
