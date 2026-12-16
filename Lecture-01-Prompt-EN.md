# Lecture 1 prompt (self-contained, English)

Write Python code that runs directly in Colab (numpy and pandas), does the following, and prints the results:

1. Write woe_iv_table(counts): input {bin label: (good, bad)}. Convention: WOE = ln[(Gi/G)/(Bi/B)], good/bad orientation, positive = safer; G and B are the good/bad totals. If a cell count is 0, add 0.5 to that cell only (denominators stay the raw G and B). Per-bin IV contribution = (Gi/G − Bi/B) × WOE; total IV is the sum. Return each bin's good, bad, WOE, IV contribution, and the total IV.
2. Validate on ten turtles: counts = {"0 illnesses": (5, 1), "1+ illnesses": (2, 2)} (good = alive next year, bad = dead). Print the table and total IV.
3. Public-data run: read the data with pd.read_csv("https://www.kaggle.com/api/v1/datasets/download/laotse/credit-risk-dataset", compression="zip") (do not change the URL), print the shape. Target loan_status: 0 = no default (good), 1 = default (bad). Compute IV per feature: numeric features binned with pd.qcut into 5 bins (duplicates="drop"), categorical features grouped as-is, then apply step 1. Print the IV ranking and loan_grade's IV.
