# Lecture 3 prompt (self-contained, English)

Write Python code that runs directly in Colab (numpy only), does the following, and prints the results:

1. Generate data: rng = np.random.default_rng(20261130), n = 240. First u = rng.random(n); age = round(where(u<0.58, uniform(1,8), where(u<0.88, uniform(8,18), uniform(18,34))), 1) (all three uniforms drawn with rng, n values each). logodds = 1.7 − 0.085×age + rng.normal(0, 0.55, n); p = 1/(1+exp(−logodds)); y = (rng.random(n) < p).astype(int), y=1 means alive (good). Print good/bad counts.
2. WOE convention: WOE = ln[(good in bin / total good)/(bad in bin / total bad)], good/bad orientation, positive = safer; IV = Σ(good share − bad share) × WOE. Assign bins with np.digitize on quantile or equal-width edges (np.quantile, or np.linspace(age.min(), age.max(), bins+1)).
3. Compare 5 equal-width bins vs 5 equal-frequency bins: print each bin's range, count, good/bad counts and WOE, and the equal-frequency IV.
4. Chi-square merging: start from 10 equal-frequency bins. Adjacent-bin χ² uses the 2×2 formula N(ad−bc)²/[(a+b)(c+d)(a+c)(b+d)] (a, b = left bin good/bad; c, d = right bin good/bad). Loop: stop when WOE is monotone decreasing; otherwise merge the non-monotone adjacent pair (left < right) with the smallest χ², record χ², repeat. Print the five merge χ² values, final bin count and final IV.
5. Too-fine demo: 20 equal-width bins; find a bin with bad=0 and good>0; print it, compute the +0.5-smoothed WOE = ln[((good+0.5)/(G+0.5×20)) / ((bad+0.5)/(B+0.5×20))], and the WOE if that good turtle had died (good=0, bad=1).

Expected output: good 166 / bad 74; equal-frequency 5-bin IV 0.2474; five merge χ² [0.006, 0.213, 0.333, 0.497, 0.192], final monotone 5-bin IV 0.264; zero-bad bin [25.8–27.4], smoothed WOE 0.359, flipped −1.838.
