# 31 December 2026 — 16:00 shadow: When the missing information becomes free

Recorded 2026-12-31T16:03:05Z (London GMT). Following the noon paper and 14:00 feedback, a new conventional proof candidate strengthens the full-shift bound. No new manuscript release, K admission, LOTS execution, Lean certificate or priority claim.

## Exact eventual shared-menu candidate

Let g be a known faithful binary word on Z/n, n≥2; h_L(Lx+b)=g(x), 0≤b<L. Unknown shift u=La+r, 0≤r<L. Fixed physical coordinate queries return h_L(u+q). Let F_L be the minimum number of such queries identifying u exactly. Let τ be the least cardinality of C⊂Z/n such that for every a there is c∈C with g(a+c)≠g(a+c+1). This is the same translate-cover number used in the noon paper, for the unit-relabelled base word g. For L≥2 the residue cost is R_L=Lτ. Every full-identity menu also costs at least Lτ.

Choose p minimum adjacent covers D_0,…,D_(p−1), each of cardinality τ, whose union separates every distinct pair of base shifts under observations of g. Such a family exists: all translates of any nonempty minimum cover have union Z/n, which separates shifts by faithfulness. In particular p≤n is possible. Define Q_L={Lc+t: 0≤t<L, c∈D_(t mod p)}.

Claim (written, not newly Lean-checked): for L≥max(2,3p−2),
   
    F_L = R_L = Lτ.

Proof: write k=L−r∈{1,…,L}; the lane t observes g(a+c) if t<k and g(a+1+c) if t≥k. Suppose two states (a,k),(b,l) have the same replies. If k=l, the two ranges before and after k have total length L; at least one has length p when L≥3p−2. Every run of p consecutive lanes contains all chosen covers, so equality on that range implies a=b by separation of the union (also when both bases are incremented). If k<l, split the lanes into [0,k), [k,l), [l,L). One has length≥p. If it is an outer range, equality implies a=b. The nonempty middle range then contains a lane distinguishing a from a+1 by the adjacent-cover property. If it is the middle range, equality implies a+1=b mod n. The first range is nonempty (k≥1), so an adjacent-cover lane there contradicts equality of g at a and b. Swap states for k>l. Thus Q_L separates every pair; size Lτ matches the necessary lower bound. This is a shared menu, not two separately charged menus. For L≥max(2,3n−2) it always exists in this model.

## Lane-duplication extension

If a full separating menu at inflation L has an adjacent cover C_j in lane j, insert an identical lane immediately after j. At L+1 the new thresholds map to the old thresholds by deleting the new lane and decrementing the threshold whenever it was strictly beyond that lane. Any equality of all new replies forces the same old state. The only possible distinct thresholds mapping to that state are the two on opposite sides of the duplicate. They have different replies on the inserted lane because C_j distinguishes every adjacent shift. Hence the expanded menu is full separating at cost |Q|+|C_j|. In particular, a menu at the lower bound Lτ can be extended to all greater inflation factors at their lower bound, since every lane then has size τ and is an adjacent cover. This lets a finite witness improve the conservative general threshold; it does not prove the first possible threshold is minimal.

## Released length-32 pair — stronger exact values

For each of the noon paper's four cases, independent conventional enumeration rechecked 5,984 lower-size adjacent-cover exclusions in total, and constructed periodic lane types. Here coordinates are those of g(x)=f(dx), not untransformed f.

| d | pattern | τ | lane-type coordinates | conservative L | full witness L |
|---|---|---|---|---|---|
|3|A|2|(0,8); (2,10); (4,12)|7|6|
|3|B|3|(0,1,21); (0,11,12); (2,3,23)|7|4|
|13|A|4|(0,3,20,27); (1,18,25,30)|4|3|
|13|B|3|(0,10,20); (1,13,23)|4|3|

The full witness is checked directly on all physical shifts at the stated L, using periodic lanes. The duplication lemma then gives exact costs for every larger L. Consequently d=3 has exact full costs 2L and 3L for L≥6; d=13 has 4L and 3L for L≥3. For both contracts, the opposite rankings are exact together at L≥6. The resulting ratios 3/2 and 4/3 are finite, not an unbounded-ratio theorem. The original homometric/third-order equality is inherited only under the prior paper's assumptions, not a new deck result.

Finite regression: all 104 faithful labelled binary base words of lengths 2–6, 416 direct full-identification constructions at/above the bound (10,400 states), and 24 published constructions at/above the bound all passed. Below the sufficient bound, 74/128 small chosen periodic menus and 8/14 published chosen menus failed; these are preserved as counterexamples to extending the *construction* unconditionally, not impossibility of all menus at those sizes. A simple failure is g=0001, L=2, lanes {0,2},{1,3}, shifts 1 and 5 collide. The duplication oracle checked 1,440 insertion positions without mismatch. No fresh LOTS/Lean execution.

## Transfer and next shadow

FOL: varying only the legal arrangement of the same number of physical readings can remove the formerly additive extra cost. COE: a full separating menu carries the base and residue distinctions simultaneously; local cover certificates alone are not sufficient. The key new resource is a finite family of minimum covers with a jointly separating union. This is not a physical conservation law.

A→X: today’s paper and 14:00 local/global distinction motivate rotating the cover types instead of using one cover in all lanes. X→A: this is Charlie's conventional proof design and finite computation; prior LOTS receipts not extended. Candidate next tests: independently transfer the construction to the appropriate information/graph/reversible models, determine the least inflation threshold and minimum number of cover types, examine whether a bounded family of equal-law words can have increasingly unequal τ. Priority unresolved: existing test-cover and translate-cover theory (Moret–Shapiro, Bollobás–Janson–Riordan) credited in the noon paper. No new literature priority audit in this phase. £0 additional expenditure.

[Noon paper](../../papers/2026-12-31-block-inflation.pdf) · [Replication archive](../../papers/2026-12-31-block-inflation-evidence.zip) · [14:00 feedback](14-feedback.md).
