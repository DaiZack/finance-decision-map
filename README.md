# finance-decision-map

《Zack 金融数据科学：从零到专家》配套代码与 notebook。决策先于模型：每一讲先讲清要做的决策，再推导模型，最后用可运行的 notebook 复现片中的数字。

## 第一期：为什么做这个系列

- 中文：https://youtu.be/90A2mdum1so
- English: https://youtu.be/mJxSo6AvuOs

## 第一讲：WOE 与 IV

证据强度怎么量化：分箱、WOE（好/坏，ln[(Gi/G)/(Bi/B)]，正数偏安全）、IV。

- 中文：https://youtu.be/A4s5UiPlza4
- English: https://youtu.be/gYcjX3a65kc
- Notebook: `Lecture-01-WOE-IV-Demo.ipynb` / `Lecture-01-WOE-IV-Demo-EN.ipynb`
- Prompt: `Lecture-01-Prompt.md` / `Lecture-01-Prompt-EN.md`（自包含，粘贴给任意 AI 即可运行）

## 第二讲：逻辑回归评分卡

从 WOE 坐标出发：IV 筛选、逻辑回归找分界、sigmoid 变概率、评分卡把对数几率翻成分，阈值看代价。

- 中文：https://youtu.be/3gaIeCkPUy4
- English: https://youtu.be/XC65rK4zRo0
- Notebook: `Lecture-02-Logistic-Scorecard-Demo.ipynb`（种子 20261128 生成 240 只教学乌龟，输出与片中一致：安全龟 568.8 分、危险龟 415.8 分）
- Prompt: `Lecture-02-Prompt.md` / `Lecture-02-Prompt-EN.md`（自包含，粘贴给任意 AI 即可运行）

## 第三讲：分箱与单调性

箱子怎么切：等宽、等频两种尺子，卡方合并把分不开的相邻箱收回来，单调性是默认纪律不是自然律——真 U 形有证据时可以保留。

- 中文：https://youtu.be/_JLZbCSsHIc
- English: https://youtu.be/0q1hZ2HPuNM
- Notebook: `Lecture-03-Binning-Monotonicity-Demo.ipynb` / `Lecture-03-Binning-Monotonicity-Demo-EN.ipynb`
- Prompt: `Lecture-03-Prompt.md` / `Lecture-03-Prompt-EN.md`（自包含，粘贴给任意 AI 即可运行）（种子 20261130 生成 240 只教学乌龟，输出与片中一致：等频 IV 0.2474，五次卡方合并后单调 5 箱 IV 0.264）

## 第四讲：保险商业版图

风险最后落到谁手里：从 AIG 开场，沿风险链走一遍保险行业的玩家与连接。

- 中文：https://youtu.be/BicZaKz-U4I
- English: https://youtu.be/t2OdVNFpFyE
- 互动图谱（HTML，可点击高亮）：https://daizack.github.io/finance-decision-map/Lecture-04-Insurance-Graph.html（源文件 `Lecture-04-Insurance-Graph.html`）

## 特辑：悼念巴菲特

缅怀特辑：他的投资引擎，一半是保险的浮存金，一半是纪律。

- 中文：https://youtu.be/jrSyYCC3EGI
- English: https://youtu.be/-W02K1iZv_M

## 第五讲：模型评估——KS 与 AUC

评分卡好不好：ACC 会被分布不均骗，精确率与召回率各看一个分母，混淆矩阵四格账本读错救与错放；KS 是每一刀作差取最大，AUC 是整体排序。量尺只量排序，线由决策定。

- 中文：https://youtu.be/Z0ZiQdBExFI
- English: https://youtu.be/OdvPzPQltRs
- Notebook: `Lecture-05-KS-AUC-Notebook.ipynb` / `Lecture-05-KS-AUC-Notebook-EN.ipynb`（种子 20261128 生成 240 只教学乌龟，输出与片中一致：KS 0.4241、AUC 0.7719，留出验证 KS 0.4877）
- Prompt: `Lecture-05-Segment10-Prompt.md` / `Lecture-05-Segment10-Prompt-EN.md`（自包含，粘贴给任意 AI 即可运行）
## 第六讲：过拟合与验证集

训练集满分为什么到了新数据一塌糊涂：背名字是评价作弊，背特征细节是复杂度失控，海边的龟说明考卷必须像将来的考生；按年龄切会切偏分布，按时间乱切会偷看未来。兼听则明，随机切分，避免偏见，因时而变。

- 中文：https://youtu.be/Tldlpqt4FlU
- Prompt: `Lecture-06-Segment7-Prompt.md` / `Lecture-06-Segment7-Prompt-EN.md`（自包含，粘贴给任意 AI 即可运行；种子 20261128 生成 240 只教学乌龟，输出与片中一致：评分卡验证 KS 0.4877、AUC 0.7841，背细节 k=1 验证 AUC 0.5721）
- Notebook: `Lecture-06-Overfitting-Validation.ipynb` / `Lecture-06-Overfitting-Validation-EN.ipynb`

- 英文：https://youtu.be/oGTW_a4wyyc

## 第七讲：校准与阈值

分数准，概率为什么不准：分数排对了序，不等于概率说对了数；校准是把分数的含义对齐真实频率，阈值是按代价选的那一刀——验证集上同价（r=1）时唯一最优线四格 50/15/17/38，总代价 32，KS 点总代价 33；错放代价 3 倍（r=3）时两条线并列最优，总代价 51。

- 中文：https://youtu.be/JRQk_LwT7m0
- English: https://youtu.be/K8Vt4ZysR4k
- Prompt: `Lecture-07-Segment-Prompt.md` / `Lecture-07-Segment-Prompt-EN.md`（自包含，粘贴给任意 AI 即可运行；种子 20261128 生成 240 只教学乌龟，输出与片中一致：验证 AUC 0.7841、KS 0.4877）
- Notebook: `Lecture-07-Calibration-Thresholds.ipynb` / `Lecture-07-Calibration-Thresholds-EN.ipynb`

## 第八讲：标签、泄漏与特征选择

分数越漂亮，越该先怀疑：标签是人画的线，特征必须事前拿得到，挑特征不能偷看验证集。

- 中文：https://youtu.be/z-Da1qZIno0

- English: https://youtu.be/lmHpfKtbb1U

- Prompt: `Lecture-08-Code-Prompt.md` / `Lecture-08-Code-Prompt-EN.md`（自包含，粘贴给任意 AI 即可运行；输出与片中一致：训练 AUC 0.7691、验证 AUC 0.7841、KS 0.4877）

- Notebook: `Lecture-08-Labels-Leakage-Feature-Selection.ipynb` / `Lecture-08-Labels-Leakage-Feature-Selection-EN.ipynb`
