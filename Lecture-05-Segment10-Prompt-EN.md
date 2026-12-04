# Lecture 5 segment 10 prompt (English, self-contained)

Write Python code that runs directly in Colab (numpy and matplotlib only) to do the following, then run it and print the results:

1. Generate the data: rng = np.random.default_rng(20261128), n = 240. In this order: ill = rng.choice([0, 1], size=n, p=[0.62, 0.38]); app = rng.choice([0, 1, 2], size=n, p=[0.45, 0.35, 0.20]); age = rng.choice([0, 1, 2], size=n, p=[0.30, 0.45, 0.25]). logodds = 1.1 - 1.15*ill - 0.55*app - 0.45*age; p = 1/(1+exp(-logodds)); y = (rng.random(n) < p).astype(int), where y=1 means healthy. Print the healthy and problem counts.
2. Build the scorecard: for ill, app and age compute WOE = ln[(healthy count in category / total healthy) / (problem count in category / total problem)], with no smoothing; replace the three variables with their WOE values, fit logistic regression by IRLS (Newton's method, with intercept, 100 iterations, stop when the step change is below 1e-10), and set the score s to the linear predictor; higher score means safer.
3. Evaluate: positive = has a problem. A score at or below threshold t is classified as a problem. TP = truly sick and classified sick, FP = truly healthy but classified sick, FN = truly sick but classified healthy, TN = truly healthy and classified healthy; precision = TP/(TP+FP), recall = TP/(TP+FN). KS: over all distinct score thresholds compute TPR-FPR and take the maximum, with tied scores crossing as one group; AUC: pairing formula, a sick turtle scoring lower counts 1, a tie counts 0.5, divided by (number of sick x number of healthy). Print KS, AUC, and at the KS point TP/FP/FN/TN, ACC, precision and recall.
4. Plot the ROC curve: horizontal axis FPR, vertical axis TPR, with the diagonal.
5. Holdout validation: rng2 = np.random.default_rng(7), perm = rng2.permutation(n); build the card on the first 120, validate on the last 120; print the validation KS and AUC.
6. Check: print KS and AUC when every turtle has the same score (s all zero).
