# 2027-01-02 · 06:00 — exact horizon and placement costs

**Conventional theorem construction, not peer-reviewed or Lean-formalised.** A family-specific result in the existing single-switch ordered-observation model.

For n≥3, use the cyclic word consisting of one 1 and n−1 zeros, with all translate heads except one. Relabel base state as j mod n; the known transition becomes j→j−1. A menu C reports j when j is selected, otherwise blank. For L≥2, distinguish the nL histories (initial j, threshold k=1,…,L), with k=L signifying no switch. Tests are fixed, binary, noiseless and unit-cost. The catalogue is primitive and separates base states; each adjacent transition changes at most two allowed heads.

Let τ be the least local transition-cover cost, F_L the least total cost of a successful L-stage schedule, β the earlier static relaxation, e* the least excess F_L−Lτ over finite horizons, and α the least excess when nonminimum menus are confined to the first stage.

**Exact family result:**

- τ=ceil(n/2).
- F_2=floor(4n/3) for every n≥3.
- F_L=L ceil(n/2)+[n even] for every L≥3.
- β=e*=[n even]; α=m−1 for n=2m and α=0 for n odd.
- The even first-only placement gap α−e*=m−2 grows without bound. The shortest horizon attaining e* is 2 for n=3,4,5 and 3 thereafter.

The gap concerns *excess above unavoidable local cover cost*, not total savings across unequal horizons.

## Proof outline

Every successful stage must cover all adjacent transitions, by comparing histories that differ at just that stage. Thus hidden vertices form an independent set in the cycle containing the single unavailable head h. The minimum cover is ceil(n/2).

If two covers C,D have hidden sets S,R with S∩R={h}, (C,D,C) identifies every history: the first visible reading determines the base, while an initially blank base j has visible successor j−1 if switched. The final reading tells whether such a base switched; if not, D resolves its identity because h is the only shared hidden vertex. Intermediate covers distinguish distinct thresholds for a known base. Appending a minimum cover separates the newly split no-switch prefix and preserves all other distinctions.

For n=2m, h=n−1, the unique minimum cover G is the even heads. Its union fails to distinguish the m odd no-switch bases, so β≥1. D={0,n−2} together with the odd heads except h is a cover of cost m+1, with G∪D all permitted heads and hidden intersection {h}. Hence (G,D,G) achieves excess 1=β. When every later menu is G, omitting any allowed odd head initially yields two indistinguishable no-switch histories, and omitting an even head initially yields a switched history indistinguishable from the permanently blank h. Therefore the first menu must contain all n−1 allowed heads; that menu followed by G suffices, proving α=m−1.

For n=2m+1 rotate h to 0. Hidden sets {0,2,…,2m−2} and {0,3,5,…,2m−1} (empty nonzero parts for m=1) are maximum independent sets and intersect only at h. Their complements are both minimum covers. Three free stages suffice and all excesses vanish.

For two stages with hidden sets S,R, the initially blank possibilities for the second state are the disjoint union S∪(S−1), with a collision exactly when more than one of those states belongs to R. Thus success iff (S∪(S−1))∩R={h}. Rotating h to 0 leaves both neighbours unavailable in S and R. On the remaining n−3 positions, label S, R or unmarked. No overlaps; the only permitted adjacent marked pair is SR, so at most two marks in each triple, achieved by repeating SR(unmarked). Including h twice, the maximal hidden total is ceil(2n/3), and the exact cost is 2n−ceil(2n/3)=floor(4n/3).

## Evidence, precedence, limitation

Separate ordinary finite checks: 4,126,647 cover pairs for n=3–18, independently direct complete history transcripts on 87,840 pairs through n=14; 2,583 even first-only candidates, constructive stress checks up to n=513 over both parities and multiple horizons. All assertions passed. These are conventional computations supporting a proof, not new LOTS47 counts or Lean certification. The earlier 04-phase actual evaluator results are unchanged. No glyph or policy changes.

Primary precedents: [Schwartz and Etzion, The Structure of Single-Track Gray Codes (1999)](https://etzion.net.technion.ac.il/files/2016/02/P54.pdf), cyclic-column head representation with exactly one changed bit; here at most two changed allowed heads and unknown threshold identification. [Delmas et al., On two variations of identifying codes (2011)](https://arxiv.org/abs/1004.4063), memory/round and radius-based identification variants rather than a fixed exogenous single switch. These comparisons do not establish priority. No fresh K; the frozen intake remains unchanged.

**Open:** β=e* for general faithful restricted cyclic translate catalogues with at most two changed heads is still unresolved. Phase 08 will attempt falsification and priority/scope audit. No paper released at this hinge. Zero additional expenditure.
