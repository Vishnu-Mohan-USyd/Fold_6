# Ablation Study: Summary Table

| ID | Component | Category | OSI (mean) | Wt Ratio (fwd/rev) | Spike Ratio | Omission | OSI post | Verdict |
|:---|:----------|:---------|:-----------|:--------------------|:-----------|:---------|:---------|:--------|
| BL | Full model (baseline) | A | 0.753 | 1.363 | 1.363 | 34.260 | 0.731 | **Baseline** |
| A1 | PV inhibition OFF | A | 0.741 | 1.250 | 1.418 | 34.030 | 0.718 | **Namesake** |
| A2 | SOM inhibition OFF | A | 0.729 | 1.463 | 1.291 | 34.380 | 0.710 | **Namesake** |
| A3 | Push-Pull OFF | A | 0.753 | 1.363 | 1.363 | 34.260 | 0.731 | **Namesake** |
| A4 | STP OFF | A | 0.656 | 1.285 | 1.265 | 35.726 | 0.629 | **Matters** |
| A5 | Heterosynaptic OFF | A | 0.590 | 1.216 | 1.254 | 36.626 | 0.555 | **Matters** |
| A6 | ON/OFF split OFF | A | 0.031 | 1.248 | 1.043 | 59.919 | 0.226 | **Matters** |
| A7 | Triplet→Pair STDP | A | 0.738 | 1.267 | 1.441 | 34.131 | 0.717 | **Namesake** |
| A8 | Retinotopy OFF | A | 0.239 | 1.189 | 1.009 | 42.319 | 0.227 | **Matters** |
| B9 | E→E OFF (Phase B) | B | 0.753 | 0.000 | 1.251 | 32.930 | 0.754 | **Matters** |
| B10 | E→E STDP OFF (Phase B) | B | 0.753 | 1.000 | 1.924 | 40.967 | 0.738 | **Matters** |
| B11 | SOM OFF (Phase B only) | B | 0.753 | 1.349 | 1.377 | 34.398 | 0.729 | **Harmful** |
| B12 | PV OFF (Phase B only) | B | 0.753 | 1.363 | 1.363 | 34.260 | 0.731 | **Namesake** |
| C13 | PV + SOM both OFF | C | 0.734 | 1.400 | 1.555 | 34.303 | 0.713 | **Namesake** |
| C14 | PP + PV both OFF | C | 0.741 | 1.250 | 1.418 | 34.030 | 0.718 | **Namesake** |

Seeds: [1, 2, 3, 4, 5], M=32, N=8
Phase A: 300 segments, Phase B: 600 presentations
STDP: additive (A+=0.002, A-=0.0024)
