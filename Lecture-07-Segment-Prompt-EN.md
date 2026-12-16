# Lecture 7 prompt, English version (self-contained, 2026-12-16)

Produced at the same time as the Chinese version `Lecture-07-Segment-Prompt.md` and aligned with it line by line (same conventions, steps, numbers, and assertions). A local reference implementation following this prompt's specification — the companion notebook `Lecture-07-Calibration-Thresholds-EN.ipynb` — has been run and passes every assertion.

---

Write Python code that runs directly in Colab (numpy and matplotlib only) to do the following, then run it and print the results. **The code must generate the data from scratch, build its own scorecard, and compute calibration and thresholds itself, depending on no external files and no prior history, so it runs as-is when pasted into a fresh Colab session.**

## Conventions (fixed — do not change)

- The positive class y=1 is a healthy ("good") turtle; y=0 is a turtle with a problem ("bad").
- A higher score z means safer; the predicted probability of being healthy is p = sigmoid(z) = 1/(1+exp(-z)).
- Send a turtle to hospital when z ≤ threshold; **tied scores cross the line as a whole group** — never split turtles with the same score across the line.
- A false rescue = sending a healthy turtle to hospital (FP); a false release = releasing a sick turtle (FN). Total cost = FP×1 + FN×r.
- The teaching data has only a training set and a validation set — **there is no third, untouched test set**. At the end, the code must print a reminder: before any real deployment, do a final check on untouched future samples or a test set; repeatedly tuning calibration and thresholds on the same validation set will slowly memorize that validation set.

## Steps

1. Generate the data: rng = np.random.default_rng(20261128), n = 240. Generate in this order: ill = rng.choice([0, 1], size=n, p=[0.62, 0.38]); app = rng.choice([0, 1, 2], size=n, p=[0.45, 0.35, 0.20]); age = rng.choice([0, 1, 2], size=n, p=[0.30, 0.45, 0.25]). logodds = 1.1 - 1.15*ill - 0.55*app - 0.45*age; p_true = 1/(1+exp(-logodds)); y = (rng.random(n) < p_true).astype(int), with y=1 meaning healthy. Print how many turtles are healthy and how many have a problem, overall.
2. Split the data: rng2 = np.random.default_rng(7), perm = rng2.permutation(n); the first 120 turtles are the training set, the last 120 the validation set. Print the healthy / with-a-problem counts on both sides. **The validation set should have 53 healthy and 67 with a problem.**
3. Scorecard (built on the training set only): for every category of ill, app, and age, compute WOE = ln[((healthy in category + 0.5)/total healthy in training)/((sick in category + 0.5)/total sick in training)] using the training set only, and apply it to both the training and validation sets. With features replaced by their WOE values, fit logistic regression by IRLS (Newton's method, with intercept, up to 100 iterations, stop when the step change is below 1e-10). The score z is the linear predictor; higher means safer. Do steps 4–6 below on the validation set only.
4. Ranking performance: compute AUC and KS on the validation set. AUC by the pairwise formula: for every healthy–sick pair, score 1 if the healthy turtle has the higher score, 0.5 for a tie, 0 otherwise; divide the total by (number healthy × number sick). KS: over all distinct score thresholds, compute TPR−FPR (TPR=TP/number sick, FPR=FP/number healthy) and take the maximum, with tied scores crossing as a group. Print AUC, KS, and the KS point's four cells TP/FP/FN/TN. **Expected: AUC 0.7841, KS 0.4877, KS point TP/FP/FN/TN = 39/5/28/48.**
5. Calibration in five bins: sort the validation set by predicted probability of being healthy, lowest to highest, **without splitting tied scores**: first group by distinct score value, recording each group's count, number healthy, and mean predicted probability; then choose cut points so the cumulative counts come closest to 24, 48, 72, 96 (cuts may only fall on group boundaries), giving five bins. For each bin, print the count, the mean predicted probability of being healthy, and the actual healthy rate. **Expected five bins (count: mean predicted / actual healthy rate) — 23: 0.1137/0.0870; 21: 0.2497/0.1429; 27: 0.3700/0.5185; 24: 0.5299/0.7083; 25: 0.6980/0.6800.** Draw the calibration plot: x-axis mean predicted probability, y-axis actual healthy rate, the five bin points plus the y=x diagonal.
6. Counterexample: change the scale, not the ranking. Multiply the log-odds by 0.5, i.e. z_half = 0.5*z and p_half = sigmoid(z_half). Recompute the mean predicted probability of being healthy in the most dangerous bin (bin 1), and the Brier score mean((p−y)^2) under the original and the halved-log-odds probabilities. **Expected: bin 1's mean predicted probability of being healthy goes from 0.1137 to 0.2582, while the actual rate is still 0.0870; the Brier score worsens from 0.1925 to 0.2024.** Print a one-line conclusion: the ranking, KS, and AUC are unchanged, but the scale is wrong — calibration governs the scale, not the ranking.
7. Cost-optimal thresholds: over all distinct score thresholds (ties crossing as a group), for r=1, 3, 5 compute the total cost = FP + r×FN, find the threshold(s) with the minimum total cost, and print each optimal line's four cells TP/FP/FN/TN, the number sent to hospital, and the total cost. **Expected: at r=1 a unique optimum, TP/FP/FN/TN = 50/15/17/38, total cost 32; at r=3 two lines tied for optimal, total cost 51 — 64/42/3/11 (106 sent) and 66/48/1/5 (114 sent); at r=5 two lines tied for optimal, total cost 53 — 66/48/1/5 and send-everyone 67/53/0/0.** Also print the KS point's total cost (at r=1 it should be 33), and a one-line conclusion: the KS maximum-separation point is not the cost-optimal point.
8. The theoretical threshold formula: if the probabilities are calibrated, the expected cost of sending to hospital is p×C_FP and of releasing is (1−p)×C_FN; setting them equal, derive the healthy-probability threshold p* = C_FN/(C_FP+C_FN) = r/(1+r), and print p* for r=1, 3, 5. **Expected: 0.5000, 0.7500, 0.8333.** Then print a reminder: the empirical optimum found by scanning lines on the validation set need not land exactly on the theoretical threshold, because the sample is finite and the probabilities may not be perfectly calibrated; this is exactly where calibration and thresholds connect.

## Self-check assertions (must be included at the end of the code; any mismatch raises an error and stops)

- Validation set: n=120, 53 healthy, 67 with a problem.
- AUC (4 decimal places) = 0.7841, KS = 0.4877, KS point four cells = 39/5/28/48.
- Five bin counts = [23, 21, 27, 24, 25]; mean predicted probabilities (4 decimal places) = [0.1137, 0.2497, 0.3700, 0.5299, 0.6980]; actual healthy rates = [0.0870, 0.1429, 0.5185, 0.7083, 0.6800].
- Halved-log-odds bin 1 mean predicted probability = 0.2582; Brier score 0.1925 originally, 0.2024 with halved log-odds.
- r=1: unique optimum, four cells 50/15/17/38, total cost 32; KS point total cost at r=1 is 33.
- r=3: exactly two optimal lines, total cost 51, four cells 64/42/3/11 (106 sent) and 66/48/1/5 (114 sent).
- r=5: exactly two optimal lines, total cost 53, four cells 66/48/1/5 and 67/53/0/0 (all 120 sent).
- Theoretical threshold p* (4 decimal places): 0.5000 at r=1, 0.7500 at r=3, 0.8333 at r=5.

## What this prompt does not include

- Do not fit Platt scaling, isotonic regression, or any other calibration method; cover only the calibration concept, the calibration plot, and the counterexample. How far to go with calibration methods is for later lectures or Zhengang to decide.
- Use no real data and touch no test set; do not generate or cite any numbers other than those from Lecture 6.
