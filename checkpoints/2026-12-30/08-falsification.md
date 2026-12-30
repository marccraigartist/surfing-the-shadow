# 30 December 2026 — 08:00 falsification and priority audit

**Status:** independent conventional finite-audit pass; no new Lean compilation, native replay, or manuscript release. The 06:00 theorem is retained without strengthening its novelty claim.

## Cold audit

Use the two explicitly specified known binary patterns on Z/32Z from the [06:00 checkpoint](06-theorem.md); the unknown is the uniform cyclic translation, and only individual coordinate queries are permitted. An independently written standard-library Python verifier represented each query as the set of unordered pairs of shifts that it separates. A family of queries identifies exactly when its union covers all 496 pairs. This avoids the earlier normalized-set enumeration and does not import the previous verifier.

| Fixed query count | All coordinate subsets tested per pattern | Separating A sets | Separating B sets |
|---:|---:|---:|---:|
| 1 | 32 | 0 | 0 |
| 2 | 496 | 0 | 0 |
| 3 | 4,960 | 0 | 0 |
| 4 | 35,960 | 0 | 0 |
| 5 | 201,376 | 1,024 | 0 |

All 32,768 ordered coordinate triples, including repetitions, have identical full outcome histograms (so the lower orders agree as well). Both complete coordinate systems are faithful. The six-coordinate witness for B and every one of the seven reduced lower-bound classes pass. The two fourth-order histograms at (0,2,4,6) differ: their all-ones counts are 2 and 1. The adaptive depth-five policy for B separates every one of the 32 states; A's fixed witness gives the same depth. Thus F(A)=5, F(B)=6, D(A)=D(B)=5.

The exact count 1,024 successful five-sets for A is specific to this instance. No global minimal-modulus claim follows. The 04:00 archived receipts were also audited: 12 distinct recorded process IDs, 1,008 requests and replies, 996 matching accepted outputs and 12 expected refusals, zero discrepancies; request and reply hashes matched. These are historical results, not repeat executions.

## Prior work changes the research boundary

1. P. Jaming and M. N. Kolountzakis, *Reconstruction of functions from their triple correlations*, New York Journal of Mathematics 9 (2003), 149–164, [full text](https://nyjm.albany.edu/j/2003/9-12.pdf), Theorem 3.1 and following remark, p.161. For power-of-two cyclic moduli, the fourth deck determines a binary pattern up to translation. Translation merely relabels the hidden shifts and leaves the same fixed and adaptive strategies valid. Our example therefore reaches the highest possible order of agreement for a cost separation **in the power-of-two family**. This is sharpness in order, not in cyclic length, size of gap, or priority.
2. T. Keleti and M. N. Kolountzakis, *On the determination of sets by their triple correlation in finite cyclic groups*, [arXiv:math/0603415v1](https://arxiv.org/abs/math/0603415v1), 16 March 2006, [full text](https://eigen-space.org/ps/three.pdf), Corollary 1.1 and §1.1. The authors characterize triple-deck reconstructibility, explicitly confirm the power-of-two fourth-deck statement, and correct earlier attribution/errors. Order 32 is outside the universal triple-reconstruction regimes.
3. F. A. Grünbaum and C. C. Moore, *The use of higher-order invariants in the determination of generalized Patterson cyclotomic sets*, Acta Cryst. A51 (1995), 310–323, [DOI](https://doi.org/10.1107/S0108767394009827), Theorem 4, p.318, directly inspected in an accessible scan. Sixth-order invariants suffice for rational cyclic sequences in the stated setting. For nonempty binary patterns the nonzero zero-frequency condition applies; empty patterns are trivial. Odd moduli admit a fourth-order ceiling. Their Theorem 5 has additional hypotheses and is not a general binary fourth-deck theorem. Hence arbitrarily high-order agreement with unequal costs is impossible in this model.
4. B. M. E. Moret and H. D. Shapiro, *On Minimizing a Set of Tests*, [DOI and publisher abstract](https://doi.org/10.1137/0906067). Minimum test cover is established terminology and mathematics. The general computational hardness result is not a hardness theorem for the special cyclic instances here.
5. L. Pebody, *Reconstructing Odd Necklaces*, Combinatorics, Probability and Computing 16 (2007), [DOI](https://doi.org/10.1017/S0963548306007875). The general fourth-deck reconstruction question should be treated separately from the verified power-of-two result. A 29 October 2026 candidate proof by O. Babanskyy, hexagon:2610.00616v1, is listed [here](https://hexagonmath.org/users/user_d648a286-e70c-40f6-a07f-cfa776e78dcc). Its mathematical chain has not been audited and it is not used as a theorem. No claim is made here about the current resolution of the general conjecture.

Searches for cyclic identification, minimum tests, homometric sets, equal third decks, separating shifted words and decision-tree query costs did not locate this exact 32-position cost separation. This limited search is not a priority certificate. Reconstruction of an *unknown pattern* from its deck is not the same problem as identifying the shift of a *known pattern*.

## Scope check: standard logarithmic ratio bound

For faithful homometric binary patterns on the same cyclic group of size n, if F(A)=k, then each nonzero shift difference d has a disagreement set D_d with at least n/k elements: the k translated disagreement sets from the separating menu cover the entire group. Equality of pairwise laws gives B the same disagreement cardinalities. With k>1, independent uniformly selected coordinates fail to distinguish any particular pair with probability at most (1−1/k)^t after t selections. A union bound over the n(n−1)/2 pairs gives a separating set of at most t distinct coordinates whenever

    binom(n,2) (1−1/k)^t < 1.

Thus F(B) ≤ floor(log(binom(n,2))/(-log(1−1/k)))+1, in particular an O(log n) ratio ceiling. For k=1, n≤2 and the cases are immediate. Repeated samples may be discarded. This is an elementary application of a standard covering argument, not a novelty claim; no Lean verification has been performed. It does not settle whether a growing ratio is achievable.

## Next phase

Prepare a concise note centered on the certified finite separation, precisely distinguish sharpness in order from novelty and minimality, and cite the established reconstruction theorems. Attempt Lean verification only if actually available. The remaining single-orbit ratio problem is meaningful, but a fourth-order gap in the power-of-two family is ruled out. No policy/glyph change, no additional expenditure, no external peer review.
