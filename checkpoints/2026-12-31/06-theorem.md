# 31 December 2026 — 06:00 London: exact residue-cost theorem

Recorded 2026-12-31T06:02:21Z (London GMT). Ordinary mathematical proof and independent finite checks. This is a dated research checkpoint, not a new manuscript or Lean certificate.

## Theorem (block-inflation target costs)

Let n≥1, let f: Z/n → {0,1} be a known word, and let d be a unit modulo n (take the identity for n=1). Set g(x)=f(dx). For an integer L≥1 form the single cyclic word h on Z/(nL) by h(Lx+b)=g(x) for 0≤b<L. An unknown shift is u=La+r, 0≤r<L, with a in Z/n. A fixed set of physical query sites z returns the bits h(u+z). All shifts must be handled with zero error. No adaptation, pooled observations, noise or arbitrary encoding is permitted.

Define E_d(f)={x:f(x)≠f(x+d)} and τ_d(f)=min{|Q|: union of E_d(f)−q over q in Q equals Z/n}, with infinity when E_d is empty. Let R(h) denote the minimum fixed query count for recovering only r; F(f) is the analogous minimum for recovering the entire base shift (infinity if impossible).

For every L≥2,
 
**R(h)=L τ_d(f).**

If L=1 the residue is constant and its cost is zero, including constant words. For L≥2 constant words cannot reveal r.

### Lower bound

For a fixed r, compare the two allowed hidden shifts u=La+r and u+1, for every a (including the cyclic wrap). Their residues differ. Write a query z=Lq+b, 0≤b<L. The bits at u+z and u+1+z can differ only when r+b=L−1: all other locations stay within the same constant block. In that case the bits are g(a+q) and g(a+q+1). Thus the query quotients q with the one residue b=L−1−r must cover every a by translates of E_1(g). At least τ_1(g) such queries are necessary. The required query-residue classes for the L choices of r are disjoint, giving L τ_1(g). If E_1(g) is empty no menu works. Multiplication by d sends E_1(g) and its translates bijectively to E_d(f) and its translates; therefore τ_1(g)=τ_d(f).

### Upper bound

For a minimum translate cover C for E_1(g), query every site Lc+b with c in C and 0≤b<L. If r=0 all queried blocks are constant. If r>0, the cover guarantees at least one c with g(a+c)≠g(a+c+1). That queried block has exactly one change, between offsets L−r−1 and L−r, revealing r. No two distinct positive residues can have the same mixed-block signature, and residue zero cannot yield a mixed block. Hence this menu of size L|C| recovers r for every hidden shift. This does not require faithfulness of f.

### Base and whole-shift targets

Recovering only a costs exactly F(f). A separating base menu for g can be queried at multiples of L, independently of r. Conversely, restricting any proposed base decoder to r=0 yields a base separator: the query Lq+b then returns g(a+q), so repeated quotients need not be counted twice. Multiplication by a unit preserves F. If f is nonconstant and faithful (all n shifts distinct), h is faithful and, for L≥2, its full-shift minimum satisfies

**max{F(f), L τ_d(f)} ≤ F(h) ≤ F(f)+L τ_d(f).**

The upper bound combines the two nonadaptive menus. This is a bound, not an exact formula for F(h). For nonfaithful f with a nonzero translational stabilizer, h also has a nonzero stabilizer (shift by L times the corresponding stabilizer element of g); full recovery is impossible. The trivial n=1 case is covered by the residue statement, not by the nonconstant-faithful assertion.

### Preservation of labelled observation laws

Let the unknown shift be uniform. Suppose two base words f,f' on the same n have identical labelled joint bit laws through order t. After common unit relabelling and block inflation they still agree through order t. Indeed, condition on r, which is uniform and independent of a. For any list of at most t physical sites z_i=Lq_i+b_i, the observations are

h(u+z_i)=f(d(a+q_i+floor((r+b_i)/L))).

Since da is uniform modulo n, this is a base joint law at the labelled sites d(q_i+floor((r+b_i)/L)). The conditional laws agree for each r, hence so do their averages. Repeated sites and cyclic wrap are allowed. The result applies to the uniform-shift model, not arbitrary unrelated shift priors.

## Corollary: strict ranking reversal on a single cyclic group

Use the already published equal-third-order pair on Z/32:

- A={0,1,2,6,7,9,10,11,12,13,14,15,19,20,21,24}
- B={0,1,2,4,5,6,7,10,11,12,13,14,15,19,24,25}.

Both are faithful; their labelled observation laws agree through order three. Their base fixed-shift minima are 5 and 6. The 04:00 evidence supplies the following exact translate-cover computations, independently rechecked here. E_d is periodic with period 16; translating its projection to Z/16 and then lifting preserves cover minima. Entries Q use the E−q convention.

| d | Word | E projected to Z/16 | Q | Minimum | Complete lower menus of size minimum−1 excluded |
|---:|:---:|---|---|---:|---:|
|3|A|0,1,2,3,4,8,13,14,15|0,8|2|16|
|3|B|0,3,5,6,8,9,13,14,15|0,1,4|3|120|
|13|A|8,9,10,12,13,14,15|0,1,5,8|4|560|
|13|B|4,5,7,10,13,14,15|0,2,4|3|120|

The exclusions can be reproduced by looping over every subset R of the stated size in range(16), computing {(x−q) mod 16 : x in E, q in R}, and checking its cardinality is below 16. Smaller sets cannot cover either, by extension. All four witness sets cover 16. Thus for every L≥2 the residue minima on Z/(32L) are:

| Common reindexing before inflation | A | B |
|---|---:|---:|
| d=3 | 2L | 3L |
| d=13 | 4L | 3L |

The expense ranking reverses. There is also a consequence for full shift identification: at d=3, F(h_B)−F(h_A)≥L−5; at d=13, F(h_A)−F(h_B)≥L−6. Consequently for L≥7 even the full-shift ranking strictly reverses between these two common reindexing choices, and its signed additive gaps diverge as L grows. Each inflated word is one faithful cyclic orbit, not an independent product. These are lower bounds on the signed gaps, not exact full-shift minima. The reindexing changes the arrangement *before* making the constant blocks; it does not change unrestricted base F, nor correspond to changing only query order on one unchanged inflated word. This does not establish unbounded ratios; the full ratios tend respectively to 3/2 and 4/3 by the sandwich bound.

## Independent finite checks at this phase

Conventional Python, no new LOTS executions. Checked all 186 residue contracts for every binary word of lengths 1–5 and L=1,2,3 by direct separation of cross-target pairs: 166 finite exact answers, 20 impossible, 544,742 candidate menus inspected, zero discrepancies. For 120 faithful nonconstant small-word contracts of total length ≤12, directly computed base and full minima as well: 48,882 further candidate menus, no violations. Independently found base separating witnesses A={0,2,4,6,8}, B={0,1,2,3,4,8}, after 9,458 and 36,461 normalized menu tests respectively; translations justify fixing site 0 for a full-shift separator. Rechecked all 816 lower menus in the table and every witness. Verified all 16 inflated constructive menus directly on every hidden shift for L=2,3,4,8; they separated residues. Direct bitset correlations confirmed all third-deck entries of the eight inflated pair comparisons (190,464 normalized triple offsets total), with matching first and second counts. For binary variables all outcomes through order three then follow by inclusion-exclusion. This finite testing is independent assistance to the written proof, not a proof by extrapolation.

## Established mathematics and claim scope

B. Bollobás, S. Janson and O. Riordan, *On covering by translates of a set*, Random Structures & Algorithms 38 (2011), 33–67, [arXiv:0910.3815v2](https://arxiv.org/abs/0910.3815v2), [DOI](https://doi.org/10.1002/rsa.20346), Corollary 3.2: for nonempty E of size k in a finite group of order n, n/k≤τ≤(n/k)H_k, using the elementary volume lower bound. Rechecked the primary text this phase. For homometric binary words the common k is 2(weight−autocorrelation(d)), hence either residue-cost ratio is at most H_k. This is a direct use of established translate-cover theory, not a new covering bound. In particular duplicating blocks cannot generate an unbounded ratio from fixed base words. Erickson and Jones, *Homometric subsets of Z_n with cardinality 5: classification and enumeration*, [arXiv:2412.08997v4](https://arxiv.org/abs/2412.08997v4), [DOI](https://doi.org/10.1016/j.disc.2026.115400), supply the sparse control family and unit-action context, not the residue proof. General minimum test cover is the standard interpretation of separating all cross-target pairs; the adjacent-pair argument here reduces the special block-inflated target exactly to a translate cover. Priority of this reduction and corollary remains unestablished; the 08:00 phase must search prior art and try to falsify the proof.

The result makes a model-specific connection to Functionality of Limitations (the same low-order laws permit different physical observation costs, depending on permitted geometry and target) and Conservation of Encounters (each adjacent pair carrying different residue information must have a distinguishing query). It does not assert a universal conservation law, solve an arithmetic conjecture, or certify originality.

## Continuation

A→X: the previous paper and K's known translate-cover bound motivate the step-dependent target. X→A: the 04:00 frozen LOTS replies and separate cover enumeration now support a conventional theorem and explicit single-orbit additive reversal consequence. No glyph or policy changes. No new LOTS process at 06:00; retain the 12 actual earlier processes and their separate receipts. No Lean executable/checkers found on PATH; no new formal certification. £0 additional expenditure.

Next 08:00: cold-audit especially the boundary carry, target-only versus full recovery, deck law under conditioning, and full gap inequalities; locate prior art on block replication/periodic test covers and higher-order homometry. Distinguish previously established facts from the new derivation. The unbounded full-cost ratio for a single faithful equal-third-order cyclic orbit remains open in this programme. Do not claim the noon paper has already been released.
