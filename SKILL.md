---
name: kaggle-case-study
description: Upgrade an existing modeling result or rough notebook into a Kaggle Master-grade, fully reproducible case-study notebook with strong pipeline storytelling, polished visualizations, and publish-ready structure. Use when the goal is to package a model, experiment output, or analysis into a high-end notebook rather than invent a new model.
---

# Kaggle Case Study

Use this skill when the user already has a model result, experiment output, or a rough notebook and wants a polished, reproducible, publication-grade notebook. The notebook should read like a strong applied ML case study, not a development log and not an AI-generated artifact.

## Outcome

Produce a notebook that:

- runs from raw attached data without hidden local state
- explains the full pipeline from data audit to evaluation
- uses polished, information-dense visuals
- makes the winning model feel credible, understandable, and useful
- is strong enough to publish on Kaggle as a finished artifact

## Inputs To Gather

Before editing, identify:

- the main prediction task
- the winning model and its metrics
- the available raw data files
- whether a notebook already exists
- whether the current notebook is a draft, a presentation deck, or a reproducible artifact

If the notebook relies on local paths, cached manifests, precomputed splits, or hidden helper outputs, treat reproducibility as the first blocker.

## Workflow

### 1. Audit the current artifact

Classify the notebook's current state:

- `draft`: code works but the story is weak
- `showcase`: visuals are strong but the pipeline is incomplete
- `analysis`: good technical depth but weak presentation
- `publishable`: only final polish remains

Write down the main gaps before editing. Common gaps:

- local absolute paths
- cached artifacts required to reproduce results
- missing split logic or experiment protocol
- result-heavy notebook with no preprocessing story
- pretty visuals with overlapping text or low information density
- no baseline comparison
- no hold-out evaluation or error analysis

### 2. Lock the experiment protocol

Extract or reconstruct the exact experiment recipe inside the notebook:

- raw input files and discovery logic
- target column
- excluded columns
- split strategy and seed
- candidate models
- model-selection rule
- hold-out evaluation rule

The notebook must be able to recreate this protocol from raw data alone.

For reproducibility criteria, read `references/reproducibility_checklist.md`.

### 3. Rebuild the notebook structure

Reshape the notebook into a case-study narrative with a clear arc:

1. title and executive summary
2. problem framing
3. dataset audit
4. leakage-safe preprocessing and split protocol
5. candidate model comparison
6. final evaluation on untouched hold-out data
7. interpretation and error analysis
8. deployment or usage takeaway

For structure expectations, read `references/notebook_structure.md`.

### 4. Upgrade the visuals

Replace default plotting and cramped layouts with presentation-grade figures. Use visuals that clarify the modeling logic, not decorative filler.

Prioritize:

- metric cards
- target distribution views
- feature-signal plots
- leakage-safe pipeline diagram
- baseline versus winner comparison
- ROC and precision-recall curves for classification
- residual or calibration views when relevant
- threshold tradeoff analysis
- feature importance or coefficient interpretation
- error audit tables with readable formatting

Visual rules:

- no text overlap
- no default tiny fonts
- no unexplained abbreviations
- strong color hierarchy with restrained palette
- charts should answer a question, not just look good

For patterns, read `references/viz_patterns.md`.

### 5. Preserve the right story

Keep the notebook focused on the model and the pipeline. Do not foreground hidden automation, agent workflows, or repository internals unless the user explicitly wants that.

The reader should come away believing:

- the task is important and well-defined
- the data pipeline is careful and leakage-safe
- the winning model clearly beats reasonable baselines
- the evaluation protocol is trustworthy
- the resulting system is usable in practice

### 6. Validate end to end

Before finishing:

- execute notebook cells in order from raw data
- confirm there are no local-path dependencies
- confirm model selection and final test metrics reproduce
- inspect visuals for clipping, overlap, or unreadable text
- verify titles, captions, and section transitions feel intentional

For final publish checks, read `references/kaggle_quality_bar.md`.

## Editing Guidance

- Prefer direct notebook edits when the current notebook is close to the target.
- If the notebook is unsalvageable, rebuild it in place with a cleaner structure.
- Keep prose confident and clear, but avoid hype that exceeds the evidence.
- Use the strongest correct metric in headlines. Do not say `accuracy 0.99` if the real headline is `ROC AUC above 0.99`.
- Do not turn the notebook into a repo walkthrough.
- Do not hide critical assumptions; surface them cleanly.

## Definition Of Done

The skill is complete only when the notebook:

- can be rerun from raw data without hidden artifacts
- contains the full modeling pipeline
- demonstrates why the final model won
- includes interpretation and error analysis
- has polished visuals with no layout defects
- reads like a publication-ready Kaggle case study
