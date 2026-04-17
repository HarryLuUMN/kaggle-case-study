# Reproducibility Checklist

The notebook is not done until a reader can reproduce the experiment from the attached raw data alone.

## Required Checks

- No absolute local paths.
- No dependency on hidden cache directories.
- No required pre-generated manifests, split files, or artifacts outside the notebook.
- Random seeds are fixed where needed.
- Split logic is defined inside the notebook.
- Feature inclusion and exclusion rules are defined inside the notebook.
- Candidate model definitions are visible inside the notebook.
- Final evaluation is run from the same notebook session.

## Good Practice

- Auto-discover input files from the notebook environment when possible.
- Show the environment package versions used for the run.
- Keep critical constants in one configuration block near the top.
- Use untouched hold-out data only for final reporting.
- If tiny metric drift is possible across environments, say so clearly and narrowly.

## Red Flags

If any of these are true, the notebook is not yet publishable:

- Results depend on files under a user home directory.
- The notebook silently reuses a saved split from elsewhere.
- Model winner is described in prose but not reproducibly selected in code.
- The final scorecard depends on an artifact that the reader cannot rebuild.
