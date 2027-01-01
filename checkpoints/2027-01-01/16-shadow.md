# 1 January 2027 — 16:00 next shadow

**The price of placing an encounter.**

Starting from today's ordered-threshold paper, define beta as the static minimum excess needed to jointly separate the base states using the union of minimum transition covers and paid covers, with the initial fibre condition; e* is the actual optimal temporal excess; alpha is the optimal excess if every stage after the first uses a minimum cover. The inequalities beta <= e* <= alpha hold by the respective relaxation and restriction.

A candidate reduction for further investigation is to saturate all minimum-cover actions between paid stages in the upward-closed collision representation. The common fixed point is predicted by intersecting with the union-menu equality mask and taking upward closure; this is a virtual saturation, not a single free simultaneous reading. All 762 local partial-matching-family/upset checks agreed. A single pass need not suffice (75 of 1,524 ordered single-sweep checks failed).

The saturated search matched the original exact excess in all 7,809 archived contracts on 2–4 states and 600 additional deterministic sparse five-state contracts, checked against separate raw searches. All expanded witnesses passed direct labelled transcript validation. Static beta underestimated e* in 186 and 30 cases respectively; alpha equalled e* in these 8,409 cases. A targeted larger example, however, refutes the first-only conjecture:

Ten states, five transpositions T(w)=w XOR 1, binary tests in state order:
- f0 = 0101010101
- f1 = 0100111001
- f2 = 0001011010
- f3 = 0001111001
- f4 = 0110010111

Here tau=1, the only minimum cover is {0}, and beta=2, e*=3, alpha=4. The fixed schedule ({1,4},{0},{2,3,4},{0}) costs seven readings over four stages, distinguishes all forty labelled histories, and pays excess three. A second optimum starts with the free cover. Every four-test subset has a base collision, and the unique free cover allows such a collision to persist with suitable thresholds; putting all excess in the first stage instead requires five first readings, excess four. Independent finite raw search exhausted 372 states under excess budget at most two without success; the static union requirement alone can be met with excess two.

This is a bounded, conventional counterexample in the precise model, not a fresh formal certificate or a priority claim. The involution is not one cyclic orbit. No fresh LOTS calls, no Lean/checker claim, no new K input, no glyph or policy changes. Next question: characterize the paid-stage skeleton and investigate whether the two strict gaps can grow without bound, with particular care about the single-orbit and actual permitted-test assumptions. At 18:00 test transfer only to models with matching assumptions. £0 extra.

[Noon paper](../../papers/2027-01-01-ordered-threshold.pdf) and [14:00 policy](14-feedback.md).
