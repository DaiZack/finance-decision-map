# 第五讲第 10 段 prompt（自包含版，2026-12-04）

请写一段能在 Colab 直接运行的 Python 代码（只用 numpy 和 matplotlib），完成下面这件事，并运行后打印结果：

1. 生成数据：rng = np.random.default_rng(20261128)，n = 240。依次生成：ill = rng.choice([0, 1], size=n, p=[0.62, 0.38])；app = rng.choice([0, 1, 2], size=n, p=[0.45, 0.35, 0.20])；age = rng.choice([0, 1, 2], size=n, p=[0.30, 0.45, 0.25])。logodds = 1.1 - 1.15*ill - 0.55*app - 0.45*age；p = 1/(1+exp(-logodds))；y = (rng.random(n) < p).astype(int)，y=1 表示健康。打印健康和有问题的只数。
2. 建评分卡：对 ill、app、age 分别算 WOE = ln[(该类健康数/健康总数)/(该类有问题数/有问题总数)]，不做平滑；把三个变量换成 WOE 后，用 IRLS（牛顿法）拟合逻辑回归（带截距，迭代 100 次，步长变化小于 1e-10 停），分数 s = 线性预测值，分数越高越安全。
3. 评估：阳性 = 有问题。分数不高于阈值 t 判为有问题。TP = 真有问题且判有问题，FP = 真健康却判有问题，FN = 真有问题却判健康，TN = 真健康且判健康；精确率 = TP/(TP+FP)，召回率 = TP/(TP+FN)。KS：在所有不同分数阈值上算 TPR-FPR，取最大值，同分整组过线；AUC：配对公式，坏龟分数更低算 1 分、打平算 0.5 分，除以坏龟数×好龟数。打印 KS、AUC 和 KS 点的 TP/FP/FN/TN、ACC、精确率、召回率。
4. 画 ROC 曲线：横轴 FPR、纵轴 TPR，带对角线。
5. 留出验证：rng2 = np.random.default_rng(7)，perm = rng2.permutation(n)，前 120 只建卡、后 120 只验证，打印验证集 KS 和 AUC。
6. 检查：所有龟同分（s 全为 0）时打印 KS 和 AUC。
