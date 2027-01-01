# 1 January 2027 — 04:00 LOTS47 encounter: ordered collision states

Recorded 2027-01-01T04:01:10Z (London GMT). The frozen 02:00 experiment executed from 04:00:00.109 to 04:00:05.552 UTC. All 81 files in the inherited private checkpoint matched their SHA-256 manifest before execution, including the seven canonical evaluator files and the 12 preregistered request streams. No canonical meaning or preregistered input was changed.

## Actual evaluator receipts

- 12 distinct Node v24.24.0 processes ran the frozen R1 browser evaluator; all exited normally.
- 3,520 exact requests, 3,520 actual replies; 3,460 literal oracle matches; 12 intentional FOLD budget refusals; **48 literal mismatches**.
- The post-run audit identifies all 48 mismatches as WINDOW group-order discrepancies. The preregistered host oracle ordered groups by labels, whereas the frozen implementation and registry example order them by the first admitted history index. A second independent grouping of the original masks and labels reproduced each actual reply, and every mismatched partition had exactly the same member indices. No substantive partition or other value disagreement was found. The original expected outputs and mismatch receipts remain unchanged. This is an oracle-order error, not a change in the canonical glyph or a retrospective claim of 3,508 literal matches.
- The 12 refusal messages were precisely the FOLD rectangular cost-matrix/1–8-slot/16,384-menu bound refusals. Registered false-proposal observations also matched.

| Registered operation | Literal matches | Intentional refusals | Literal mismatches |
|---|---:|---:|---:|
| ACT | 1,616 | 0 | 0 |
| NAND | 700 | 0 | 0 |
| PORT / REFUSE | 712 | 0 | 0 |
| DEBT | 144 | 0 | 0 |
| GATHER | 144 | 0 | 0 |
| CAPACITY | 144 | 0 | 0 |
| WINDOW | 0 | 0 | 48 (ordering only) |
| FOLD | 0 | 12 | 0 |

The experiment is a host-designed finite test of registered operations, not an autonomous theorem discovery. The native Lean executable, both checkers and an independent native replay endpoint were unavailable in this phase; no fresh Lean or native replay is claimed.

## Separate conventional baseline (not LOTS replies)

All 12 main instances and all 90 deterministic holdout maps completed exact lexicographic minimum-excess/minimum-length searches in both the raw and upward-closed collision automata. The two agreed on both quantities in all **102** instances; no cap was reached in these exact searches. Raw search popped 1,632 states and evaluated 97,899 transitions; closed search popped 1,494 states and evaluated 92,863 transitions across the same instances. These are finite work counts, not a general complexity theorem or a timing benchmark.

Direct fixed-length exhaustive comparisons covered 42,922 lane words in 16 main instance/length checks; eight further main checks exceeded the preregistered 30,000-word cap and were skipped, as planned. A separate audit of 48 selected schedules inspected 168 later lanes and removed 141 no-change lanes. Every compressed schedule preserved whether it separated the full history (23 positive, 25 negative controls). One-lane compressed witnesses are interpreted as intermediate certificates; the original contract requires L≥2.

| Earliest length L* attaining eventual optimal excess | Instances |
|---|---:|
| 2 | 98 |
| 3 | 1 |
| 4 | 3 |

The four-state one-hot cycle has eventual excess 0 attained at L*=3 (its minimum excess at L=2 is 1). For the three labelled fixed-point-free involutions on four states, with the complete complement-representative binary test catalogue, τ=1, e*=0 and L*=4. These three maps are isomorphic, not three structurally independent discoveries. A post-run supplemental direct transcript check enumerated all minimum-cover words for these three cases at lengths 2, 3 and 4: 4, 8 and 16 words per case respectively, with 0, 0 and 2 separating words. A length-four alternating schedule is a witness. The extra 84 words are separate from the preregistered 42,922-word total.

## What the encounter supports, and what it does not

The finite data support the 02:00 candidate that the upward closure U of reachable flags can replace S for detecting eventual collisions, with U_next=up(U∩M) and monotone removal of alternatives. The proposed bound L*≤max(2,1+4 binom(n,2)) survived all finite controls, but this phase does not establish its general proof, sharpness, originality, or an efficient algorithm. The cyclic homometric unbounded-ratio question remains unresolved.

A→X: the inherited ordered model and admitted K sources determined the fresh glyph requests. X→A: actual receipts and the separate baseline now supply the evidence for the 06:00 construction; they also expose a concrete oracle-order failure to preserve for the later 14:00 policy review. Current canonical glyphs and policy remain unchanged. No outside source was newly admitted or paper released in this phase. All raw receipts, timestamps, expected outputs, mismatches, and independent controls preserved privately. £0 additional expenditure.

Next: construct and rigorously check the candidate monotone closure argument, seek sharper bounds and explicit assumptions, compare with the attributed K literature. [Research encounter](02-encounter.md).
