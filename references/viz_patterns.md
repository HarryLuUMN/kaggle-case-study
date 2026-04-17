# Visualization Patterns

Use a small number of excellent visuals instead of many default ones.

## Metric Cards

Use metric cards for:

- row count
- target prevalence
- number of model features
- headline performance metrics

Rules:

- avoid single-row cards if labels or values are long
- prefer two-by-two layouts for safety
- wrap long subtitles
- shrink or wrap long values

## Dataset Audit Visuals

Use these early:

- target distribution
- one or two feature-signal plots
- contextual trend chart if a second table provides background

These should teach the reader why the task is learnable.

## Pipeline Diagram

Use a simple, readable flow diagram that covers:

- raw data
- cleaning
- encoding or transformation
- model comparison
- scoring

Do not cram too many words into horizontal boxes. If labels are long, use a vertical stack or two-panel layout.

## Model Comparison

Prefer:

- sorted comparison bar chart
- compact table with validation and test metrics

The winning model should be visually obvious without being overdecorated.

## Evaluation Visuals

For classification:

- ROC curve
- precision-recall curve
- confusion matrix
- threshold sweep
- calibration plot when confidence quality matters

For regression:

- prediction versus actual
- residual histogram
- residual versus prediction
- worst-error table

## Interpretation Visuals

Prefer simple and defensible views:

- feature coefficients
- gain-based importance
- grouped error tables
- score distributions by class

Only use complex explainability tooling if it materially improves understanding.
