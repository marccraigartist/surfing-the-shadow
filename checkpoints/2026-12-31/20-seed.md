# 31 December 2026 — 20:00 seed: The price of the order of remembering

Recorded 2026-12-31T20:14:35Z (London GMT). Bounded conventional research checkpoint. The 18:00 ordered-transition model is retained, with no new K, LOTS execution, Lean certificate, paper release or priority claim.

## Model and exact eventual excess

Let W be finite, T:W→W have no fixed points, and a finite common catalogue of unit-cost tests separate W. For 1≤k≤L (L≥2), a lane t observes w if t<k, and Tw otherwise. All tests are fixed, noiseless and nonadaptive. Write τ for the minimum cardinality of a test set separating every pair (w,Tw); call such a set a transition cover. The preceding checkpoint establishes R_L=Lτ for threshold-only identification. Let F_L identify both w and k, and let E_L=F_L−Lτ.

Every full separating menu has a transition cover in every lane. Define α as the smallest size of a transition cover that also separates each fibre of T, and σ as the minimum test count separating all of W. Then

    α−τ ≤ E_L ≤ σ−τ.

The lower bound is the k=1 fibre obligation at lane zero; the upper bound places a σ-test full separator in lane zero and any minimum cover in all other lanes.

**Any** minimum cover can be inserted after lane zero, not only a duplicate of an existing lane. Deleting the new lane maps the new thresholds to old thresholds by decrementing those strictly after the new lane. Equality of new replies first forces the same old state; the only possible distinct thresholds mapping to it lie on opposite sides of the new lane. Its transition cover then distinguishes them. Thus E_(L+1)≤E_L for L≥2, and the nonnegative integer excess is eventually constant.

Let U be the union of all minimum transition covers. If U separates W, select p minimum covers with that property and repeat them cyclically in lanes 1,…,L−1, after an α-test cover in lane zero. For L≥max(2,3p−1), any equal replies for two states have at least one of the at most three pre/middle/post ranges (excluding lane zero) of length p. A long pre-range forces w=v; a long post-range forces Tw=Tv and lane zero then forces w=v by fibre separation; a long middle range forces Tw=v, which contradicts lane zero's transition cover. In the equal-threshold case only pre/post ranges are needed; with unequal thresholds a nonempty middle range distinguishes w from Tw once w=v. Hence the candidate exact eventual formula is

    E_L = α−τ   when U separates W and L≥max(2,3p−1).

This extends the 18:00 zero-excess criterion. General formal verification remains open.

## Two families with arbitrarily large excess

**Irreversible merging, even though U separates W.** For r≥1 take one anchor o and 2^r binary vectors x. Define T(x)=o and T(o)=the all-zero vector (not the anchor). For each coordinate i admit two binary tests P_i(x)=x_i, Q_i(x)=1−x_i, both zero at o. No singleton covers all edges; each pair {P_i,Q_i} is a transition cover, so τ=2 and U is the complete, separating catalogue. At k=1 the 2^r vectors have identical later states. Lane zero's signatures must be distinct and nonzero for all these vectors (edge separation from o). Thus it needs at least r+1 tests, since r binary tests offer only 2^r−1 nonzero signatures. All r tests P_i plus Q_1 suffice. Remaining lanes use {P_1,Q_1}. Therefore for every L≥2,

    R_L=2L,   F_L=2L+r−1.

**Reversible disjoint cycles.** Take 2^r labelled two-cycles with the binary parity test X that flips along each edge and r binary orbit-identity tests invariant under T. X is compulsory in every lane and determines the threshold; the r orbit tests must each be used at least once, as two orbit labels differing in one bit otherwise remain indistinguishable. They can all be placed at lane zero. Hence R_L=L and F_L=L+r for every L≥2.

Both resolve the unbounded additive-excess question in the expanded finite-transition contract. At fixed L the ratios also grow without bound, but these are not single cyclic orbits with translated physical tests or matching third-order decks.

## A negative result: ignoring timing underestimates necessity

Define γ as the minimum total excess ∑(|D|−τ) over a finite ordered list of transition covers whose first cover separates every fibre and whose union together with U separates W. This deliberately relaxes the actual lane-order identification requirement. Every full menu satisfies these conditions, so γ≤E_L. The following four-state example shows strict inequality for every L≥2.

T=(1,0,0,1); tests P=(0,1,0,0), Q=(0,1,1,0), S=(0,1,1,1). Only Q is a singleton transition cover, τ=1. The fibres are {0,3} and {1,2}; lane zero must include S and P respectively. {P,S} covers all edges, and with U={Q} separates W, so γ=1. If the total excess were one, lane zero would have {P,S} and every later lane solely Q. The states (2,1) and (3,L) would have identical replies: P,S agree on 2 and 3; later lanes see Q(0)=Q(3)=0. Yet their thresholds are different. With all three tests at lane zero the original identity is known and the threshold is then identifiable by Q, so E_L=2 for every L≥2.

**Amplification.** Take m disjoint copies of this four-state system. Each copy i has P_i,S_i,Q_i supported on that copy, zero outside, and an additional Q_i^+ agreeing with Q_i inside and constant one outside (omit a duplicate when m=1). Other-copy tests are constant within each copy, and tests distinguish transition edges only in their own copy. Thus τ=m. The first lane has to contain P_i and S_i for every i. Their union with all minimum covers separates W: Q_i,Q_i^+ together distinguish membership in copy i, and P_i,Q_i,S_i distinguish the four local states. Consequently γ=m. In any copy with only one extra test beyond its L obligatory local tests, the same collision persists regardless of which Q variant is used and of all other-copy readings. Thus at least two extra tests per copy are necessary. Placing P_i,S_i,Q_i^+ in lane zero for every i separates W (nonzero P/S signatures identify the copy, and the Q^+ indicators distinguish different copies' state-zero signatures), and any minimum cover in later lanes suffices. This proves

    R_L=mL,   F_L=mL+2m,   γ=m,   E_L−γ=m    (L≥2).

The timing surcharge is itself unbounded. Even simultaneous satisfaction of the fibre and union conditions with an allotted extra budget does not guarantee that budget is sufficient.

## Finite exact characterization for arbitrary catalogues

A collision automaton yields an exact, finite but potentially exponential characterization of the eventual excess e* and of the cost at any fixed L≥2. All complete lane menus are transition covers. For each unordered distinct base pair w,v, retain four possible flags (before/after for each state), initially both before. The first cover retains those pairs whose first replies agree. At each subsequent cover, flags can independently stay or advance from before to after, never reverse; retain only resulting quadruples with equal replies at that lane. A surviving quadruple at the end corresponds to two admissible thresholds, allowing a never-advanced flag to mean k=L. Conversely any collision of distinct base states follows such a path. Two equal base states with different thresholds cannot collide because the earlier switching lane is a transition cover.

Therefore the subset of surviving quadruples is empty exactly when the menu identifies the full state. Give each cover transition weight |D|−τ; include the first cover's weight. The least weight of any path to the empty subset is e*. A one-lane path, if present, is extended by inserting a minimum cover after lane zero. Paths may be extended thereafter by minimum covers, proving that this least weight is exactly the eventual excess. Minimum weight at exactly L lanes gives E_L; finite-state shortest-path or dynamic programming algorithms suffice. With n=|W|, at most 2^(4 binom(n,2)) subsets exist; a minimum-weight shortest witness never repeats a subset. This bound is not an efficient algorithm claim.

## Conventional regression

All 7,809 fixed-point-free map/separating binary subcatalogue combinations on 2–4 labelled states (complementary tests identified) were analysed by the finite collision automaton. 26,295 states were expanded in total; 16,614 minimum-cover insertion witnesses passed direct transcript verification. 146 independent fixed-length exhaustive cost checks passed on all n≤3 cases plus 40 selected n=4 cases, at L=2,3. Exact eventual excess distribution: 0 in 3,675 cases, 1 in 3,438, 2 in 696. In 186 cases γ underestimated the true eventual excess by one; the other 7,623 attained γ. 3,675 cases with separating U satisfied the α−τ formula. Larger family controls: 80 merging-family and 70 reversible-family menu checks, 857 small first-lane exclusion cases, 80 amplified timing-family menu checks and 180 explicit timing collisions. Zero discrepancies against the stated formulas. These are finite computations and conventional written arguments, not new Lean theorems or LOTS responses.

## Next seed

Use fresh K before choosing tomorrow's central question. Candidate question: characterize the *least* inflation length at which the eventual excess is attained (the minimum-weight shortest collision-automaton path), and find bounds substantially stronger than the subset-state ceiling; seek algebraic/translated-test restrictions keeping γ exact or forcing timing costs. The original single-cycle homometric unbounded ratio and sharp inflation threshold remain separate open problems. Existing test-cover and covering by translates literature is already acknowledged in the earlier manuscript; search priority before admission to a new paper. The finite collision automaton is an elementary modelling reduction, not a claim of novel automata theory. No new source claims, arithmetic implications or universal conservation laws.

[18:00 transfer](18-transfer.md) · [Today's paper](../../papers/2026-12-31-block-inflation.pdf) · [Today's replication archive](../../papers/2026-12-31-block-inflation-evidence.zip). £0 additional expenditure.
