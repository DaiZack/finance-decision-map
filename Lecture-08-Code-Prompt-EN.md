# Lecture 8 Code Prompt (self-contained, 2026-12-13)

Write Python code that runs directly in Colab (numpy only — no pandas, no
sklearn) to do the following, then run it and print the results. **The code
must generate the teaching data from scratch, split it itself, select
features itself, compute the binning table and WOE itself, and fit logistic
regression itself. It must not depend on any external file or prior history:
pasted into a fresh Colab session, it runs as is.**

## Conventions (fixed — do not change)

- Labels use Lecture 8's new convention: **y=1 means problem (positive),
  y=0 means good**.
- WOE keeps Lecture 1's good/bad direction: **WOE (good/bad) =
  ln[(Gi/G)/(Bi/B)], positive = safer**. Gi is the number of good turtles
  (y=0) in bin i, Bi the number of problem turtles (y=1) in bin i, and G, B
  are the totals of good and problem turtles in the training set. In the
  actual computation, add 0.5 smoothing to each cell and keep the original
  totals in the denominator: WOE_i = ln[((Gi+0.5)/G)/((Bi+0.5)/B)]. State
  this convention in both code comments and printed output.
- IV = Σ (Gi/G − Bi/B) × WOE_i, computed on the training set only.
- The risk score is the logistic regression linear predictor: **higher means
  more likely to have a problem**. Because positive WOE means safer, the WOE
  coefficients are expected to be negative. That is not a sign error.
- Call it "binning" only, no other name.
- Some candidate columns are teaching simulations; label them "teaching
  simulation" when printing. Every candidate column here is assumed to be
  available at prediction time; leakage columns that only exist after the
  outcome must be excluded by timing before they enter the table — the code
  cannot judge that, so print a reminder at the end.

## Steps

1. Generate the base data: rng = np.random.default_rng(20261128), n = 240.
   In order: ill = rng.choice([0, 1], size=n, p=[0.62, 0.38]);
   app = rng.choice([0, 1, 2], size=n, p=[0.45, 0.35, 0.20]);
   age = rng.choice([0, 1, 2], size=n, p=[0.30, 0.45, 0.25]).
   logodds_good = 1.1 - 1.15*ill - 0.55*app - 0.45*age;
   p_good = 1/(1+exp(-logodds_good));
   y_good = (rng.random(n) < p_good).astype(int); then flip to the new
   convention y = 1 - y_good. Print the total counts of good and problem
   turtles. **Expected: 106 good, 134 problem.**
2. Generate candidate columns (teaching simulation, independent random
   source — must not disturb the base data):
   rng_junk = np.random.default_rng(20261212), in order:
   unrelated = rng_junk.choice([0, 1], size=n, p=[0.5, 0.5]) (binary column
   unrelated to the outcome); continuous_noise = rng_junk.normal(20, 3, n)
   (continuous noise column); rare_values = rng_junk.normal(0, 1, n);
   observed = rng_junk.random(n) < 0.15;
   high_missing = np.where(observed, rare_values, np.nan) (high-missing
   column). Add two more: constant = np.ones(n, dtype=int) (single-value
   column); near_unique = np.arange(n) (near-unique categorical column, one
   value per turtle). Eight candidate columns in total: ill, app, age,
   constant, near_unique, high_missing, unrelated, continuous_noise. Mark
   each as categorical or continuous.
3. **Split first, before any statistics.** turtle_id = np.arange(n);
   group_id = turtle_id (in this base data, one row per turtle). Split by
   group_id, not by row: unique_groups = np.unique(group_id);
   perm = np.random.default_rng(7).permutation(unique_groups); the first
   120 groups are the training set, the rest the validation set. Print both
   sizes and good/problem counts, and assert the two group_id sets do not
   overlap. **Expected: training 120 (53 good, 67 problem), validation 120
   (53 good, 67 problem).** State in a code comment: in real data, if one
   turtle has several records, or several turtles share a nest, first give
   the same turtle / same nest the same group_id, then split by group_id.
4. Whole-column judgement and feature selection, **training set only**. For
   each column, compute the missing rate and number of distinct values on
   the training set, and judge in this order (the thresholds are teaching
   thresholds for this example, not universal laws — say so when printing):
   - Missing rate > 0.50: exclude, do not compute IV (usable proportion too
     low). The missing rate is computed on the training set only:
     missing count in the training set divided by the training size (120),
     never by the full 240.
   - Categorical column with exactly 1 distinct value: exclude (single-value
     column, cannot separate good from problem).
   - Categorical column with distinct values / training size > 0.20:
     exclude (too many categories — it memorises each turtle; IV is inflated
     for such columns and must not let them through).
   - Continuous columns are binned before judging: bin edges from training
     quartiles only, np.quantile(x_train, [0.25, 0.5, 0.75]); use
     np.digitize to map both training and validation sets into bins 0–3.
     The validation set only looks up these edges; it takes no part in
     setting them.
   - For the remaining columns compute IV (training set): IV < 0.02 exclude
     (hardly related to having a problem); IV > 0.50 is not kept
     automatically — check for leakage first.
   Compute and store an IV value for every candidate column except the
   high-missing column — including constant and near_unique, even though
   they are excluded by granularity: their IVs (0.0000 and 2.1972) are
   printed in the table and checked in the assertions, so the IV results
   must contain an entry for them. Only high_missing has no IV.
   Print a whole-column judgement table: column name, type, training missing
   rate, number of distinct values (for continuous columns, the number of
   bins after binning; for the high-missing column, which is not binned,
   print "—"), IV (for the high-missing column print "not computed"),
   keep/exclude and the reason. **Expected: ill IV 0.2957 keep, app IV
   0.4051 keep, age IV 0.3195 keep; constant excluded as single-value
   (IV 0.0000); near_unique excluded for too many categories (IV 2.1972,
   inflated); high_missing excluded, missing rate 0.8333; unrelated IV
   0.0118 excluded; continuous_noise bin edges about
   [17.9597, 20.2075, 22.3833], IV 0.0122 excluded. Only ill, app, age
   remain.**
5. Fit the binning table on the training set only. For each kept column,
   compute Gi, Bi and WOE per category from the training set and print the
   binning table (category, good count, problem count, WOE). Both training
   and validation sets only look up this table to replace categories with
   WOE; a validation category never seen in training gets WOE 0 and is
   counted and printed (expected count here: 0). **The validation set takes
   no part in computing the binning table and must not change any edge or
   WOE value.**
6. Fit the model on the training set only: replace the three kept columns
   with WOE, then fit logistic regression for y by IRLS (Newton's method)
   with an intercept, 100 iterations, stop when the step change is below
   1e-10. Print the intercept and the three coefficients. **Expected:
   intercept about 0.2870, ill coefficient -1.1678, app coefficient
   -1.2431, age coefficient -1.1449 (negative because positive WOE means
   safer).**
7. Score only at the end. Compute training AUC first, then score the
   validation set once and compute validation AUC and KS. AUC by the
   pairwise formula: for every "problem turtle vs good turtle" pair, score
   1 if the problem turtle's risk score is higher, 0.5 if tied, 0 if lower;
   divide by problem count × good count. KS: over all distinct risk-score
   thresholds t, compute TPR − FPR (score ≥ t judged problem; TPR = problem
   turtles caught / total problem, FPR = good turtles wrongly flagged /
   total good), take the maximum, with tied scores crossing the line as a
   whole group. **Expected: training AUC 0.7691, validation AUC 0.7841,
   validation KS 0.4877.**
8. Finally print three reminders: first, feature selection, binning and WOE
   are all part of training and may use the training set only — the
   validation set is scored once, at the end; second, leakage columns that
   only exist after the outcome must be excluded by timing before entering
   the table, however high their IV; third, this code does not check
   collinearity or proxy features and has no third, untouched test set —
   before real deployment, do a final check on untouched future samples.

## Self-check assertions (must be at the end of the code; any mismatch stops with an error)

- Overall: n=240, 106 good, 134 problem; training and validation 120 each,
  each 53 good and 67 problem; the two group_id sets do not overlap.
- Whole-column judgement (training set, 4 decimal places): ill IV 0.2957,
  app IV 0.4051, age IV 0.3195, constant IV 0.0000, near_unique IV 2.1972,
  high_missing missing rate 0.8333, unrelated IV 0.0118, continuous_noise
  IV 0.0122; the kept columns are exactly ill, app, age.
- Unseen validation category count = 0.
- Coefficients (4 decimal places): intercept 0.2870, ill -1.1678,
  app -1.2431, age -1.1449.
- Training AUC = 0.7691, validation AUC = 0.7841, validation KS = 0.4877
  (all 4 decimal places).

## What this prompt does not include

- No real data, no freMTPL2; base data and candidate columns are teaching
  simulations and are labelled as such when printed.
- No wrong-method comparison; the correct procedure only, once through.
- No collinearity, proxy-feature or cross-environment stability checks; no
  calibration fitting, no threshold selection.
