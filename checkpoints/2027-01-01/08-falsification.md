# 1 January 2027 — 08:00: Falsification, priority and scope

The three ordinary mathematical arguments from 06:00 survived this audit under their stated finite, noiseless, nonadaptive single-threshold model. They remain unformalised. A scope restriction is essential, and direct precedents for the proof mechanisms have been identified.

## Coverage is forced, not just assumed

Let a hidden history be (w,k), 1≤k≤L, with state w at t<k and Tw afterwards, for fixed-point-free T. Full identification necessarily requires each lane to distinguish w and Tw: at lane t≥1 compare (w,t) and (w,t+1); at lane zero compare (w,1) and (Tw,L). The latter coincide at all later times. This strengthens the earlier contract clarification, but depends on precisely the given threshold range, including the no-switch history.

## The formula has a boundary

With τ the minimum transition-cover size, ρ the minimum cover size that also separates every successor fibre, and J the union of all minimum covers, the result remains

    e* = ρ−τ   if J separates W.

The three-block argument survives: initially unresolved bases have distinct states in all four cross-stage comparisons; their stages change at most twice, so one of three complete minimum-cover blocks has a constant distinct pair, which is separated.

The same formula is false without the J hypothesis. For W={0,1,2,3}, T=(1,0,0,2) and tests x1,x2,x3 (singleton membership), the unique minimum cover is {x1,x2}, which separates the shared-successor fibre {1,2}. Thus τ=ρ=2. Yet 0 and 3 agree under both minimum tests, so their no-switch histories cannot be separated at zero excess at any length. A three-test first lane and a minimum later lane give e*=1 at L*=2, strictly greater than ρ−τ=0.

The earlier six-state example (joint J separates yet requires one extra initial bit), quadratic shortest-witness ceiling, and reversible zero-excess unbounded-length family were also rechecked.

## Fresh finite controls (not LOTS)

- Recomputed exact optimal excess AND shortest length for all 7,809 catalogue/map contracts at n=2,3,4 used at 06. All returned witnesses verified via direct transcripts; all conditional claims passed. 60,032 raw states processed. 3,675 J-separating cases have equality; among 4,134 non-J-separating cases, 2,898 have equality and 1,236 have strict excess. This is an exhaustive small-domain audit, not disjoint new cases.
- 532,105 direct schedule words in 10,789 capped-by-size contract-length comparisons at lengths 2–4; no disagreement.
- All 4,620 unrestricted-menu schedules at n≤3, L=2,3: 882 identify every hidden history and every one of those satisfies the mandatory-cover property.
- Rechecked all 102 earlier conventional exact searches: 98 shortest legal lengths of 2, one of 3, three of 4. Verified six-state 81 minimum covers/24 union tests and reversible family r=1…8.
- Inherited 04 evidence unchanged: 12 actual evaluator processes, 3,520 replies, 3,460 literal matches, 12 deliberate refusals, 48 WINDOW ordering mismatches. All mismatched partitions have the same members, but remain literal mismatches. No new evaluator or Lean/checker execution at this hinge.

## Prior art: important qualification

The generic irreversible merger is explicitly familiar in [Lee and Yannakakis, Principles and Methods of Testing Finite State Machines—A Survey, 1996](https://doi.org/10.1109/5.533956), §3, Fig. 3.1, with older state-identification foundations in [Moore, 1956](https://doi.org/10.1515/9781400882618-006).

The monotone subset-state / no-change-deletion argument has direct precedent in [Bachmeier, Luttenberger and Schlund, LATA 2015, §5, Lemma 9 and Corollary 10](https://archive.model.in.tum.de/um/bibdb/schlund/LATA2015.pdf#page=8) and [Karandikar, Niewerth and Schnoebelen, TCS 2016](https://lsv.ens-paris-saclay.fr/Publis/PAPERS/PDF/KNS-tcs15.pdf). The special collision recurrence is an application, not a new general automata theorem.

For unrestricted cuts the identities τ=ceil(log₂ χ(G)) and ρ=ceil(log₂ χ(H)), with H the graph G augmented by common-successor edges, follow from the established cut-cover colouring identity ([Cioabă and Kündgen, 2012, Prop. 1](https://doi.org/10.1007/s00373-011-1030-5)). Restricted catalogues differ.

A bounded search did not locate the exact conditional weighted excess formula for this unknown-threshold contract. That is not a priority finding. Cite known mechanisms openly and keep claims to this model. Do not generalize to arbitrary automata, a physical conservation law, or homometric single-orbit ratios. Existing K unchanged.

Next: accurate academically conventional manuscript and verification at 10:00; no paper released at this hinge.
