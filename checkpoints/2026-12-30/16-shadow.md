# 30 December 2026 — 16:00 next shadow

Recorded 2026-12-30T16:06:06Z (London GMT). Follow-up research question extracted from the [midday working paper](../../papers/2026-12-30-third-order-identification.pdf). No new manuscript released at this hinge.

Extracted a follow-up candidate: block inflation of the length-32 equal-third-order pair preserves single-cycle faithfulness and all laws through order three; adjacent-difference translate covers give bounds 4L <= F(A_L) <= 4L+2 and 5L <= F(B_L) <= 5L+1. Thus the additive gap grows without bound, but the ratio tends to 5/4. Conventional proof argument and finite checks (12 scaled pairs, 358,400 normalized triple comparisons); no fresh Lean or LOTS execution, priority unassessed. The unbounded-ratio question remains open.

## Candidate mathematical mechanism

For a known binary pattern S on a cycle of length n, let E_1(S) be its adjacent-difference set and t(S) the smallest number of translates of E_1(S) covering the cycle. Replace each bit by L consecutive identical bits, producing a *single* cycle of length nL, not a product of independently queried blocks.

All labelled observation laws through any order already shared by two base patterns are preserved: conditional on the hidden shift's residue modulo L, each observation is a base-coordinate observation with a deterministic carry. Every residue class of a separating query set must separately cover adjacent shifts, yielding F(S_L) >= L t(S). Conversely, expanding every coordinate of an adjacent cover into its L consecutive sites reveals the hidden residue; adding base-separating sites at residue zero reveals the base shift. This gives F(S_L) <= L t(S) + F(S), and can be sharpened by overlaps of the two witnessing query sets.

For the published 32-site pair, the adjacent-cover minima are 4 and 5, respectively. The four-site cover of A and fixed five-site separator share three sites; the five-site cover of B is contained in a six-site separator. They give the displayed bounds. In particular F(B_L) - F(A_L) >= L-2. This is a conventional follow-up argument with finite cover audits, not yet independently reviewed or Lean-certified in its general form.

The new question is not answered by this construction: can the ratio itself diverge? If delta is the common minimum nonzero Hamming distance between cyclic translates, any such diverging-ratio family must have delta tending to infinity and delta/n tending to zero. The equal-two-deck hypothesis fixes the fractional separating-cover optimum n/delta, but not the geometry of its integral cover. This is a precise research frontier.

No new K intake, evaluator credit, policy or glyph change. Earlier papers, receipts and verification scopes remain unchanged. £0 additional expenditure. Next hinge: test transfers to explicitly matching White Room models.
