# 第二讲 prompt（自包含版，2026-12-04 复测通过）

## 改写 prompt（自包含版）

请写一段能在 Colab 直接运行的 Python 代码（用 numpy 和 matplotlib），完成下面这件事，并运行后打印结果：

1. 生成数据：rng = np.random.default_rng(20261128)，n = 240。依次生成：ill = rng.choice([0, 1], size=n, p=[0.62, 0.38])（旧病史）；app = rng.choice([0, 1, 2], size=n, p=[0.45, 0.35, 0.20])（食欲，0 好、2 差）；age = rng.choice([0, 1, 2], size=n, p=[0.30, 0.45, 0.25])（年龄段）。logodds = 1.1 − 1.15×ill − 0.55×app − 0.45×age；p = 1/(1+exp(−logodds))；y = (rng.random(n) < p).astype(int)，y=1 表示存活（好）。打印存活与死亡只数。
2. 算 WOE 和 IV：口径 WOE = ln[(该类好数/好总数)/(该类坏数/坏总数)]，好/坏方向，正数偏安全，不做平滑；IV = Σ(好占比 − 坏占比) × WOE。打印三列的 IV。
3. 拟合逻辑回归：把三列换成各自的 WOE（用第 2 步算出的 WOE 值），带截距，用 IRLS（牛顿法）迭代 100 次、步长变化小于 1e-10 停。打印截距 α 和三个 β。
4. 评分卡：B = 20/ln2，A = 600 − B×ln20，分数 = A + B×logodds。给两只龟打分并打印分数和存活概率：安全龟（无病史、食欲好、年轻，即 ill=0、app=0、age=0）和危险龟（有病史、食欲差、年老，即 ill=1、app=2、age=2）。
5. 画两特征象限图：横轴病史 WOE、纵轴食欲 WOE，活龟与死龟两种颜色散点，叠加逻辑回归分界线。

## 改写 prompt（English）

Write Python code that runs directly in Colab (numpy and matplotlib), does the following, and prints the results:

1. Generate data: rng = np.random.default_rng(20261128), n = 240. In this order: ill = rng.choice([0, 1], size=n, p=[0.62, 0.38]); app = rng.choice([0, 1, 2], size=n, p=[0.45, 0.35, 0.20]) (appetite, 0 good, 2 poor); age = rng.choice([0, 1, 2], size=n, p=[0.30, 0.45, 0.25]). logodds = 1.1 − 1.15×ill − 0.55×app − 0.45×age; p = 1/(1+exp(−logodds)); y = (rng.random(n) < p).astype(int), y=1 means alive (good). Print alive/dead counts.
2. WOE and IV: WOE = ln[(good share)/(bad share)] per category, good/bad orientation, positive = safer, no smoothing; IV = Σ(good share − bad share) × WOE. Print the three IVs.
3. Fit logistic regression on the three WOE-encoded features with intercept, IRLS (Newton), 100 iterations, stop when the step change is below 1e-10. Print α and the three βs.
4. Scorecard: B = 20/ln2, A = 600 − B×ln20, score = A + B×logodds. Score two turtles and print score and survival probability: safe (ill=0, app=0, age=0) and risky (ill=1, app=2, age=2).
5. Plot the two-feature WOE quadrant: illness WOE vs appetite WOE, alive/dead scatter, with the logistic boundary line.
