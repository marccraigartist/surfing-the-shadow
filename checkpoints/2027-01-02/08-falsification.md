# 2027-01-02 · 08:00 — falsification and scope audit

The exact singleton-minus-one-head family theorem from 06:00 survived the audit. **The broader two-head equality hypothesis is false.** A concrete sixteen-state faithful cyclic translate catalogue has static excess 1 and optimal ordered excess 2, even though at most two allowed bits change in any adjacent transition.

## Explicit disproof (conventional mathematics)

Use w=1110001110001000, Q={0,2,4,9,11}, with tests f_q(u)=w[(u+q) mod 16] and T(u)=u+1. A history (u,k) has state u before threshold k and T(u) from k onward; k=L means no switch in L observations. Menus are fixed, binary, noiseless and unit cost. Let τ be minimum transition-cover size, β the minimum excess of paid covers whose union with all minimum covers separates bases, e* the least ordered excess over all horizons L≥2, and α the least excess with nonminimum menus confined to stage zero.

In ascending head order, the sixteen catalogue rows are:

```
11000 10001 10100 00110
01100 01001 11001 10011
10110 00010 01000 00001
10101 00111 01110 01010
```

They are distinct and adjacent rows (including wraparound) differ in one or two positions. The local supports force heads 0 and 4, and require meeting {2,9} and {2,11}. The unique minimum cover G={0,2,4} has τ=3. Its union fails to distinguish bases 0 and 6, as does G∪{9}; G∪{11} fails on 1 and 7. The only excess-one cover whose union with G separates every base is D={0,4,9,11}. Hence β=1.

Any successful excess-one schedule would have D once, at position p, and G everywhere else. If p=0, histories (1,L) and (6,1) agree on D and on all later G readings. If 1≤p≤L−1, histories (0,p) and (6,p+1) agree throughout: G reads 110 before p, D reads 1001 at p, and G reads 100 afterwards (if any). Thus no placement succeeds at any horizon. The schedule (Q,G) succeeds with excess 2. Consequently β=1<e*=α=2. This lower bound is a direct collision proof, not a finite horizon extrapolation.

When at most one head changes per cyclic transition all heads are mandatory (each nonconstant translate changes somewhere); therefore the only cover is the full separating catalogue and β=e*=0. Multiplicity two suffices for strict inequality, and this boundary on the number of changed heads is sharp. No smallest-period claim.

## Attempts to falsify

- Independent singleton check generated original binary cyclic rows, reviewed all prior n=3–18 data, directly enumerated two-stage schedules through n=11 and 602 cost-bounded schedules at horizons 3 and 4 through n=10; 426 rotated/complemented stress cases, 249,180 complete history transcripts (up to n=513). No contradiction found.
- New deterministic restricted screen n=13–16 with at most seven heads, 776,162 candidates after the incidence bound, 790 eligible representatives: 787 static/ordered equalities, 3 strict gaps (all n=16). All three independently checked by full transcript collisions and two-stage witnesses with β=1, e*=2. The displayed counterexample additionally checked all 2,079 single-paid positions for L=2–64; proof covers every L. These are bounded computations, not statistical estimates or an unrestricted minimality result.

## Priority and scope

Checked primary-text definitions in [Schwartz–Etzion (1999)](https://etzion.net.technion.ac.il/files/2016/02/P54.pdf) (single-track Gray codes), [Delmas et al. (2011, v2 PDF)](https://arxiv.org/pdf/1004.4063) (radius-round identification), [de Bontridder et al. (2003)](https://bioinformatics.ru.is/papers/testcover-mp.pdf) (static test cover) and [Hierons–Türker](https://bura.brunel.ac.uk/bitstream/2438/9988/2/llncs_submitted.pdf) (input-driven FSM distinguishing sequences). None of the inspected statements gives the same restricted ordered-threshold result. In particular static test size two is not the same as transition support size two. Bounded search does not establish priority. No hardness, adaptive, multiple-switch or broader conjecture claim.

No fresh K or evaluator execution at this phase. Earlier genuine LOTS47 results are preserved. No Lean compilation/checkers, glyph changes, new paper or peer-review claim. Next: prepare a conventional manuscript with exact family theorem and explicit counterexample, further proof audit and actual formal verification only if available. The general equality conjecture is now refuted; next question is to characterize or amplify the strict gap under multiplicity two.

Zero additional expenditure.
