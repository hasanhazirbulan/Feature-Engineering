# Feature Engineering Experiments

## Project retrospective

**Problem.** Missing values can distort features or discard useful rows.

**Engineering decision & trade-off.** Compare dropping, mean/median age imputation and categorical mode imputation in Titanic notebook.

**What changed / evidence.** The code illustrates preprocessing alternatives; model impact not established. See [project source](titanic-feature-engineering.ipynb).

**What I would do differently today.** Fit preprocessing only on training folds and compare distribution shift and downstream metrics.

