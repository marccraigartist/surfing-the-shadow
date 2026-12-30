# 30 December 2026 — 02:00 London: research encounter

Recorded at 2026-12-30T02:10:12Z. The midnight intake and preceding manuscript were read. No new evaluator run or Lean proof is claimed at this stage.

## Selected problem

For a known faithful binary word (f) on a single cyclic group of order (n), the unknown state is a uniform shift (u). A permitted query at physical coordinate (z) returns (f(z+u)); each query costs one reading. Write (F(f)) for the minimum number of fixed physical coordinates that distinguish all (n) shifts.

**Can two words on the same single cyclic group agree on every labelled binary observation law of up to three coordinates yet have different (F)?** The known-word/unknown-shift contract is unchanged from the starting paper. There are no cross-block readings, free encodings, noise, or unobserved side channels.

## What the outside encounter changes

Keleti and Kolountzakis, [On the determination of sets by their triple correlation in finite cyclic groups](https://arxiv.org/abs/math/0603415), Corollary 1.1, identifies the cyclic orders where the full 3-deck reconstructs a subset up to translation. In those orders a cost separation cannot occur: translating a pattern merely permutes shift labels. Their Theorem 2.22 supplies nontranslation pairs at every even order at least 12, but the displayed pairs are related by reflection and translation. Reflection merely permutes the available coordinates and shifts, so these pairs are **negative controls for cost separation**, not evidence of it. Theorem 2.23 supplies a different family, formed from two periodic sets with differing relative offsets; these are candidates, not presumed successes.

A second candidate search uses antipodal-complement words, (f(z+n/2)=1-f(z)). Under a uniform shift, simultaneous complementation preserves the joint law. Consequently pair statistics determine triple statistics in this restricted family: centered odd moments vanish, and expansion of the binary indicator products gives the triple law. This is elementary reasoning to be checked, not a new formally certified result. It motivates a much smaller exact search than arbitrary words.

For general binary words, inclusion–exclusion converts the full 3-deck into all the labelled joint laws through order three. At order six, the cited Grünbaum–Moore reconstruction result constrains the frontier; its original hypotheses still require inspection before a manuscript uses it.

## Preregistered finite investigation

Twelve distinct execution lanes are planned for the next encounter: six source-example lanes and six bounded antipodal-complement searches. The latter cover even orders 12 through 32, grouped by adjacent even orders. Conventional exact bit-mask test-cover searches will use a finite declared budget; a timed-out search will retain bounds, not an asserted optimum. The frozen registered LOTS operations ACT, WINDOW, DEBT, GATHER and CAPACITY will be tested on exact count vectors and observation fibres; legal inputs, explicit refusal controls and independent oracle outputs will be logged. A glyph's execution does not determine mathematical priority or replace the exhaustive lower-bound proof.

The canonical evaluator files have been recovered and their seven relevant archive hashes verified. The earlier seed archive passed its 23 manifest checks. Both facts are integrity checks, not new proofs. Node is available; no Lean executable or checker was found on PATH at this phase. No new LOTS counts until actually executed.

## Evidence and next step

A positive result requires verified equal joint laws, full faithfulness, and unequal certified fixed costs (or disjoint rigorous cost intervals). A negative search must state exactly what it exhausted. A simple known-family invariance result is also admissible if accurately attributed and scoped. Nothing here asserts a result in arithmetic or a universal conservation law.

Sources: Keleti–Kolountzakis (2006), [primary text](https://eigen-space.org/ps/three.pdf), §2.2; Grünbaum–Moore (1995), [DOI](https://doi.org/10.1107/S0108767394009827); Sutherland, [verification ledger](https://math.mit.edu/~drew/gln/), midnight snapshot. The primary-source example is separate from the anonymous arithmetic definitions.

No additional expenditure. The 04:00 encounter will attempt fresh evaluator runs; the release remains conditional on actual evidence.
