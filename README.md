# Rice Salt Stress RNA-seq

**Question:** Which rice genes change under salt stress?

**Data:** GEO GSE331221, N4 samples (3 control, 3 salt)

**Method:** PyDESeq2, PCA, volcano plot. Significant: adjusted p < 0.05 and at least two-fold change.

**Result:** 2309 genes increased and 3190 decreased under salt.

**Quality check:** Control sample N4_C_3 was an outlier. Without it, 6965 genes were significant, including 5090 of the original 5499 (about 93%).

**Limitation:** Small sample size. No laboratory validation or gene function analysis yet.
