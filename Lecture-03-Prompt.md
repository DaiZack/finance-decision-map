# 第三讲 prompt（自包含版，2026-12-04 复测通过）

## 改写 prompt（自包含版）

请写一段能在 Colab 直接运行的 Python 代码（只用 numpy），完成下面这件事，并运行后打印结果：

1. 生成数据：rng = np.random.default_rng(20261130)，n = 240。先 u = rng.random(n)；年龄 age = round(where(u<0.58, uniform(1,8), where(u<0.88, uniform(8,18), uniform(18,34))), 1)（三个 uniform 都用 rng 生成 n 个数）。logodds = 1.7 − 0.085×age + rng.normal(0, 0.55, n)；p = 1/(1+exp(−logodds))；y = (rng.random(n) < p).astype(int)，y=1 表示存活（好）。打印好、坏只数。
2. WOE 口径：WOE = ln[(该箱好数/好总数)/(该箱坏数/坏总数)]，好/坏方向，正数偏安全；IV = Σ(好占比 − 坏占比) × WOE。分箱按年龄分位数/等宽边界用 np.digitize 落箱（边界取 np.quantile 或 np.linspace(age.min(), age.max(), 箱数+1)）。
3. 对比等宽 5 箱与等频 5 箱：打印每箱的区间、只数、好坏数、WOE，并打印等频 5 箱的 IV。
4. 卡方合并：从等频 10 箱出发。相邻两箱的 χ² 用 2×2 表公式 N(ad−bc)²/[(a+b)(c+d)(a+c)(b+d)]（a、b 为左箱好、坏数，c、d 为右箱好、坏数）。循环：若 WOE 已单调递减则停；否则只在 WOE 非单调（左 < 右）的相邻对中取 χ² 最小的一对合并，记录 χ²，重复。打印五次合并的 χ²、最终箱数和最终 IV。
5. 切太细演示：等宽 20 箱，找到坏=0、好>0 的箱；打印该箱，并算 +0.5 平滑后的 WOE = ln[((好+0.5)/(G+0.5×20)) / ((坏+0.5)/(B+0.5×20))]，以及假设这只好龟死了（好=0、坏=1）时的 WOE。
