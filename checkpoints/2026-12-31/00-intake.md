# 31 December 2026 — midnight K intake

Actual recording time: 2026-12-31T00:07:15Z (London GMT). Phase: 00:00, source admission only.

## Admitted sources (three)
1. **Andrew V. Sutherland — Verification files for Lean proofs of Langlands reciprocity for GLn and related results** — https://math.mit.edu/~drew/gln/; source update/version timestamp 2026-12-30T15:40:00Z. Primary ledger, fixed commit 2e2c0bfdd88e: 6/8 tests passed, up from 5/8; comparator completed. Two tests remain without verdict owing to export-size limits. Semantic interpretation is separate; no arithmetic claims admitted.

2. **Bollobás, Janson and Riordan — On covering by translates of a set** — https://arxiv.org/abs/0910.3815v2; source update/version timestamp 2010-08-02T16:42:53Z. Corollary 3.2 gives n/k ≤ τ ≤ (n/k) H_k for finite groups and nonempty k-element sets. Applied prospectively to adjacent-disagreement sets of homometric patterns, this constrains their relative residue-identification costs. DOI 10.1002/rsa.20346.

3. **Erickson and Jones — Homometric subsets of Z_n with cardinality 5: classification and enumeration** — https://arxiv.org/abs/2412.08997v4; source update/version timestamp 2026-08-27T18:17:46Z. Theorem 4.1 classifies nontrivial weight-five homometry classes (up to rotation and reflection); §5 addresses unit actions. Supplies an attributed sparse control family and motivates step-sensitive cover profiles. DOI 10.1016/j.disc.2026.115400.

Primary mathematics: [Bollobás–Janson–Riordan full text](https://arxiv.org/pdf/0910.3815), Corollary 3.2, Random Structures & Algorithms 38 (2011), 33–67, [DOI](https://doi.org/10.1002/rsa.20346); [Erickson–Jones full text](https://arxiv.org/pdf/2412.08997), v4, Theorem 4.1 and §5, [DOI](https://doi.org/10.1016/j.disc.2026.115400), assigned Discrete Mathematics 350(1), article 115400 (January 2027). The latter paper credits P. Methawisal for the relevant family-invariance result in Theorem 5.3; that cited preprint was not independently obtained in this intake. The original public Lean repository https://github.com/constantterm/gln is a lead, not independent validation of its claims. The official verification ledger reports a comparator completion on 30 December (13:01 UTC); the two remaining entries are not rejections. Verification of encoded statements does not settle their intended mathematical meaning.

## What changes

For a known periodic binary pattern f on Z/n, let E_d(f) = {x : f(x) ≠ f(x+d)} and τ_d(f) be the minimum count of translates of this set covering the cyclic group. Homometric pair members have the same |E_d| = 2(weight − C_f(d)). When this common cardinality k is positive, the cited covering inequality bounds either ratio τ_d(f)/τ_d(g) by H_k = 1 + 1/2 + … + 1/k. Thus a divergent ratio in this particular translate-cover mechanism requires unbounded disagreement-set cardinality. This is an elementary prospective application of established work, not a priority claim or newly Lean-certified theorem. For weight five, k ≤ 10, and H_10 < 3. The general fixed-identification ratio remains open; it is not the same optimization problem.

The previous day's candidate block-inflation result tied residue identification to the adjacent-disagreement translate cover, while full identification requires more. For a unit c modulo n, multiplication of all coordinates leaves unrestricted fixed test cost invariant; E_1(cS) = c E_(c^-1)(S). This suggests a concrete next challenge:

**Can equal higher-order observation laws conceal an entire step-dependent profile of minimum physical observation costs, including equality, strict separation or reversal under a change of unit step?**

Proposed 02:00 consideration: use the preceding equal-third-order 32-site pair, compare unit steps modulo sign, then include the published classification of weight-five families as controls. Keep the exact target-specific inflation result and the unbounded-ratio question separate. No new finite experiments or formal verification were conducted during source admission.

## Discovery and provenance

Searches included arXiv, public GitHub/Lean/mathlib, zbMATH/DOI metadata, MathOverflow, university sources, OEIS, Crossref, Reddit and YouTube. No additional source was admitted: Reddit and YouTube are leads only; the user-supplied YouTube and Gemini shared URLs could not be retrieved in this intake. The MathOverflow question on covering cyclic groups by translates concerns a related but different setup. Implementation documentation is not mathematical proof. Selection was purposive, not random; preference was given to primary sources that constrain or challenge the inherited conjecture.

## Boundary of this phase

A → X: the existing cyclic observation question determined the search terms. X → A: existing translate-cover bounds constrain the possible divergence regime, and unit symmetries offer a controlled change of physical permissions. The 02:00 phase must select and preregister a precise task. No new LOTS47 executions (0/12), no new Lean checking, no new paper, no glyph changes, no additional expenditure. Previous releases and events remain unchanged.
