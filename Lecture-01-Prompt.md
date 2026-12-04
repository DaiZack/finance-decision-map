# 第一讲 prompt（自包含版，2026-12-04 复测通过）

## 改写 prompt（自包含版）

请写一段能在 Colab 直接运行的 Python 代码（用 numpy 和 pandas），完成下面这件事，并运行后打印结果：

1. 写函数 woe_iv_table(counts)：输入 {箱名: (好数, 坏数)}。口径：WOE = ln[(Gi/G)/(Bi/B)]，好/坏方向，正数偏安全；G、B 是好、坏总数。某格计数为 0 时，只对该格加 0.5 平滑（分母仍用原始 G、B）。每箱 IV 贡献 = (Gi/G − Bi/B) × WOE，总 IV 为各箱贡献之和。返回每箱的好数、坏数、WOE、IV 贡献和总 IV。
2. 用十只乌龟验证：counts = {"生病0次": (5, 1), "生病1次及以上": (2, 2)}（好 = 明年活着，坏 = 明年死了）。打印表格和总 IV。
3. 公开数据试跑：用 pd.read_csv("https://www.kaggle.com/api/v1/datasets/download/laotse/credit-risk-dataset", compression="zip") 直接读 Kaggle 数据（地址不要改），打印数据形状。目标列 loan_status：0 = 未违约（好），1 = 违约（坏）。对每个特征算 IV：数值型用 pd.qcut 分 5 箱（duplicates="drop"），类别型按原类别分组，好坏计数后套用第 1 步的函数。打印 IV 排序表，并单独打印 loan_grade 的 IV。

## 改写 prompt（English）

Write Python code that runs directly in Colab (numpy and pandas), does the following, and prints the results:

1. Write woe_iv_table(counts): input {bin label: (good, bad)}. Convention: WOE = ln[(Gi/G)/(Bi/B)], good/bad orientation, positive = safer; G and B are the good/bad totals. If a cell count is 0, add 0.5 to that cell only (denominators stay the raw G and B). Per-bin IV contribution = (Gi/G − Bi/B) × WOE; total IV is the sum. Return each bin's good, bad, WOE, IV contribution, and the total IV.
2. Validate on ten turtles: counts = {"0 illnesses": (5, 1), "1+ illnesses": (2, 2)} (good = alive next year, bad = dead). Print the table and total IV.
3. Public-data run: read the data with pd.read_csv("https://www.kaggle.com/api/v1/datasets/download/laotse/credit-risk-dataset", compression="zip") (do not change the URL), print the shape. Target loan_status: 0 = no default (good), 1 = default (bad). Compute IV per feature: numeric features binned with pd.qcut into 5 bins (duplicates="drop"), categorical features grouped as-is, then apply step 1. Print the IV ranking and loan_grade's IV.
