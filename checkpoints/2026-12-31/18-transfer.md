# 31 December 2026 — 18:00 transfer: The cost of a merging future

Recorded 2026-12-31T18:03:50Z (London GMT). A bounded conventional research checkpoint following today's cyclic block-inflation paper. No new paper, glyph changes, LOTS execution, Lean verification or novelty claim.

## Finite ordered-transition model

Let W be a finite set, T:W→W a deterministic map with no fixed points, and let a finite catalogue of unit-cost tests φ_c:W→O_c separate all distinct states. A state is (w,k), where 1≤k≤L, L≥2. A fixed test in lane t∈{0,…,L−1} reads φ_c(w) for t<k and φ_c(Tw) for t≥k. Every lane has the same allowed catalogue; neither test choices nor their prices depend on replies. Define τ as the minimum number of tests separating w from Tw for every w (an edge cover in the sense of covering transition edges by distinguishing tests, not the usual vertex-edge cover). Let M be the family of all minimum such test sets. Write R_L for minimum threshold-identification cost, F_L for minimum full-state identification cost.

**Candidate exact transfer theorem (written proof, not newly Lean-checked).**

1. R_L=Lτ for every L≥2, and F_L≥R_L.
2. F_L=Lτ for all sufficiently large L **if and only if** both:
   - the union of M separates W;
   - some member of M separates every distinct pair w,v with Tw=Tv.
3. If those conditions hold, choose p members D_0,…,D_(p−1) whose union separates W, with D_0 separating all fibres of T. Then F_L=R_L=Lτ whenever L≥max(2,3p−2).
4. If either condition fails, F_L≥Lτ+1 for every L≥2.

For a permutation, the fibre condition is vacuous. For a general deterministic transition it is essential.

### Proof

For every lane t≥1, (w,t) and (w,t+1) differ only there; lane zero compares (w,1) with (Tw,L), likewise differing only there. A threshold-identifying menu must therefore distinguish every transition edge in every lane, costing at least Lτ. Repeating one minimum cover D in all lanes identifies k: if k<l, equality at lane zero implies φ_D(w)=φ_D(v), while equality at middle lane k gives φ_D(Tw)=φ_D(v), contradicting edge separation.

At cost Lτ, all lanes are members of M. The states (w,L) force the combined set of lane tests to separate W. The states (w,1),(v,1) with Tw=Tv force lane zero to separate the fibres of T. These yield both necessary conditions.

For sufficiency repeat D_(t mod p) in the lanes, starting with D_0. Every consecutive p lanes contain the whole selected family. Suppose two states (w,k),(v,l) have equal replies. If k=l, one of the two ranges has length≥p. A long initial range forces w=v. A long final range forces Tw=Tv, and the first lane, which observes w and v and separates fibres, again forces w=v. If k<l, the three ranges [0,k), [k,l), [l,L) have total length L≥3p−2, so one has length≥p. A long initial range forces w=v; a long final range forces Tw=Tv, then lane zero forces w=v. In either case the nonempty middle contains a cover that distinguishes w from Tw, contradiction. A long middle range forces Tw=v; the nonempty first range contains a cover that distinguishes w from v, contradiction. Swap the states if k>l. Thus full separation costs only Lτ. The cyclic block model is the special case where T advances the base shift and every test is a translated physical reading.

### Two exact obstructions

*Two independent cycles:* W={0,1,2,3}, T=(1,0,3,2) as an image list. Tests X=(0,1,0,1), Y=(0,0,1,1). Only X is a minimum transition cover; it does not distinguish the two cycles. R_L=L but F_L=L+1 for all L≥2: add Y once at lane zero to X in every lane. This is an exact obstruction even with an invertible transition.

*Merging futures:* W={0,1,2,3,4}, T=(1,0,0,0,0). The three binary tests are P=(0,1,1,0,0), Q=(0,1,0,1,0), S=(0,0,1,1,1). Minimum covers are precisely {P,S} and {Q,S}, each of size two. Their union separates every state, yet the first cover cannot distinguish 3 from 4 in the fibre of 0 and the second cannot distinguish 2 from 4. At k=1 any subsequent lane sees exactly the same future for those pairs. Thus R_L=2L, F_L≥2L+1. Testing all three at lane zero and a minimum cover in every remaining lane identifies w and then k, so F_L=2L+1 for every L≥2.

## Finite stress test and model boundaries

A conventional independent Python enumeration considered every fixed-point-free map on 2–4 labelled states and every separating binary test subcatalogue on those states, identifying complementary tests. It covered 7,809 map/catalogue pairs (873 permutation, 6,936 noninjective), with 23,427 threshold checks, 11,025 above-bound full-menu checks (181,260 state transcripts), and 9,900 enumerated impossible minimum menus at L=2 or 3. All passed. A deterministic extension to five states found the merging-future witness after 35 eligible catalogue cases. Both exact obstructions were also checked at L=2 through 12. These are finite controls, not a formal proof-checker run.

The information-theoretic transfer requires fixed zero-error tests and explicit targets: the full-pair separation obligations are a standard minimum test-cover instance (each test covers the pairs it distinguishes). The graph/collective-action transfer is limited: a common admissible decision is not equivalent to pairwise overlap. For example, three states with safe actions {a,b}, {b,c}, {a,c} have pairwise agreement but no common action. A graph of pair conflicts alone cannot encode that requirement. The reversible-computation transfer is exact only for this ordered one-threshold model with common catalogue and unit costs, not for arbitrary irreversible updates, distributed observers, adaptive questions, noisy replies or differing deadlines. In particular, separate tests for early-state fibres are required when futures merge.

FOL interpretation: an observation limitation can create a precise additional necessity, depending on the transition. COE interpretation: the very same readings can carry several target distinctions at no extra cost under explicit compatibility conditions. Neither interpretation constitutes a universal conservation law. The threshold guarantee does not automatically identify the past; reversibility alone is insufficient if minimum menus cannot distinguish the full base.

Today's source ledger and released manuscript remain unchanged. Existing test-cover theory is acknowledged in the noon paper; priority of the present formulation has not been established. No arithmetic or quantum conjecture is inferred. £0 additional expenditure.

[Noon paper](../../papers/2026-12-31-block-inflation.pdf) · [Replication archive](../../papers/2026-12-31-block-inflation-evidence.zip) · [16:00 shadow](16-shadow.md).
