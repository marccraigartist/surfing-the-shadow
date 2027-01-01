# 1 January 2027 — 06:00: The first encounter cannot be forgotten

Ordinary mathematical proof checkpoint (not a new released paper, not Lean-certified). The 02:00 model and 04:00 evidence motivate three statements under the exact same threshold contract. Each fixed lane, including lane zero, must be a transition cover separating every state w from Tw; T is a fixed-point-free map on n states. Binary tests share a separating finite catalogue. A hidden (w,k), 1≤k≤L, is observed at w before lane k and at Tw thereafter. Let τ be the minimum transition-cover size, E_L the optimum full identification cost minus Lτ, e* the least E_L over L≥2, and L* its first attaining length.

## 1. A bounded optimal witness

For each distinct base pair, retain the upward closure U of its still-possible equal-transcript stage flags in {00,01,10,11}, ordered coordinatewise. For the next lane, let M be the flags under which local readings agree. The update U'=up(U∩M) is exact for determining terminal collision absence and satisfies U'⊆U: stages can advance freely before the next equality filter but never reverse. Terminal emptiness is exactly separation, since a monotone path starting at 00 corresponds to two thresholds and equal-base distinct thresholds are separated by the mandatory covers.

A later lane that changes no U can be deleted, with nonnegative excess removed and full separation preserved. If only lane zero remains, it alone separates the bases; appending one minimum cover restores the legal L≥2 schedule. Initially each unresolved pair contributes four possible flags. Therefore if p pairs remain equal at the first lane of a shortest optimal witness,

    L* ≤ max(2, 1+4p).

In a successful witness the first lane separates adjacent pairs and pairs sharing a successor (the latter because two k=1 histories would otherwise collide at every later lane). Let a(T) count distinct unordered transition edges and b(T) count distinct unordered equal-successor pairs. These sets are disjoint for fixed-point-free T. Thus

    L* ≤ max(2,1+4[binom(n,2)−a(T)−b(T)]).

In particular the bound is quadratic in n. It bounds witness length, not search time.

## 2. Exact cost of the initial irreversible encounter

Let J be the union of all minimum transition covers. Let ρ be the least size of a transition cover that also distinguishes every pair of distinct states in each fibre T^{-1}(y). Always e*≥ρ−τ, and if J separates all base states,

    e* = ρ−τ,   L* ≤ 1+3(n−1).

Indeed the first lane must separate equal-successor pairs. If J separates W, at most n−1 minimum covers suffice together to refine the base partition to discrete. Start with a ρ-cover, then use three copies of that separating block. Initially unresolved distinct bases have distinct states in every one of the four stage comparisons (adjacency and shared successors excluded). Their stages change at most twice, so some complete block has a constant state pair; the separating block distinguishes it. No later excess is necessary. As a result e*=0 precisely when J separates W and a single minimum cover separates every successor fibre.

Concrete six-state example: T=(1,2,0,0,0,0), all 31 nonconstant complement-representative binary cuts. The triangle forces τ=2. Proper four-colour codes can separate any prescribed pair, so the union of minimum covers separates W. But four states map to 0, and two bits leave only three signatures differing from the signature of 0. Thus ρ=3 and e*=1. First-lane memory has a compulsory cost no later opportunity can erase. A three-bit full separator followed by a minimum cover gives L*=2.

## 3. Zero excess need not mean a short encounter

On r-bit states let T flip the first bit; take tests w_0 and w_0 XOR w_i for i=1,…,r−1. Each is a one-bit transition cover, and repeating the r tests twice separates all histories. Equality would require a repeated XOR difference xx to form a single interval of ones omitting lane zero; nonzero x cannot do this. Hence e*=0 and

    min{L≥2: 2^L≥2^r L} ≤ L* ≤ 2r.

The lower bound is simply counting nL distinct transcripts. It diverges, and yields exact L*=4 and 6 at r=2 and r=3. This family is not a single cyclic orbit for r>1.

## Additional conventional controls

Fresh deterministic enumeration, separate from the 04 LOTS execution:
- 7,809 catalogue/map combinations: every separating subset of the nonconstant complement-representative binary catalogue, and every fixed-point-free map, for n=2,3,4. Exact raw collision searches agreed with the zero-excess criterion in every case, yielding 3,675 zero-excess witnesses (all independently checked by direct transcripts). 23,067 discovered raw search states counted across instances.
- All 256 raw flag/filter combinations checked for the closure identities; the six-state fibre obstruction was checked by enumerating its 81 minimum covers, and a direct witness verified.
- Direct transcript checks of the reversible two-pass schedules for r=1,…,8, through 4,096 distinct histories.

The 04 evidence remains unchanged: 12 actual Node processes, 3,520 replies, 3,460 literal matches, 12 deliberate refusals and 48 literal WINDOW oracle-order mismatches (identical membership, independently audited). No new LOTS processes or Lean/kernel checker run at this hinge.

## Prior work and scope

Admitted K sources: [Cunha and Macedo, static distinguishing batches (2026 revision)](https://arxiv.org/abs/2511.19177v2); [Chakraborty et al., structural test cover, Theorem 1](https://arxiv.org/html/2411.17948v1); [Krötzsch, Masopust and Thomazo, partially ordered NFA universality (2017)](https://doi.org/10.1016/j.ic.2017.06.004). The latter's general PSPACE-completeness result does not conflict with this special free-advance/filter recurrence. Additional comparison: [Masopust and Krötzsch, partially ordered automata and piecewise testability (2021)](https://doi.org/10.23638/LMCS-17(2:14)2021). Monotone state arguments have established precedent. No novelty, general polynomial-time algorithm, homometric single-orbit unbounded ratio, or physical conservation law is claimed. The ordinary proofs and conventional finite controls are ready for falsification/priority checking at 08:00; formal verification remains unavailable.

Next question: can the exact excess formula be extended when minimum covers do not jointly separate the base, and can the witness ceiling be sharpened for one cyclic orbit? At 08:00, first attack the proof, assumptions and priority rather than expand the scope.
