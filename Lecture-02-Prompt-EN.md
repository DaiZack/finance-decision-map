# Lecture 2 prompt (self-contained, English)

Write Python code that runs directly in Colab (numpy and matplotlib), does the following, and prints the results:

1. Generate data: rng = np.random.default_rng(20261128), n = 240. In this order: ill = rng.choice([0, 1], size=n, p=[0.62, 0.38]); app = rng.choice([0, 1, 2], size=n, p=[0.45, 0.35, 0.20]) (appetite, 0 good, 2 poor); age = rng.choice([0, 1, 2], size=n, p=[0.30, 0.45, 0.25]). logodds = 1.1 − 1.15×ill − 0.55×app − 0.45×age; p = 1/(1+exp(−logodds)); y = (rng.random(n) < p).astype(int), y=1 means alive (good). Print alive/dead counts.
2. WOE and IV: WOE = ln[(good share)/(bad share)] per category, good/bad orientation, positive = safer, no smoothing; IV = Σ(good share − bad share) × WOE. Print the three IVs.
3. Fit logistic regression on the three WOE-encoded features with intercept, IRLS (Newton), 100 iterations, stop when the step change is below 1e-10. Print α and the three βs.
4. Scorecard: B = 20/ln2, A = 600 − B×ln20, score = A + B×logodds. Score two turtles and print score and survival probability: safe (ill=0, app=0, age=0) and risky (ill=1, app=2, age=2).
5. Plot the two-feature WOE quadrant: illness WOE vs appetite WOE, alive/dead scatter, with the logistic boundary line.
