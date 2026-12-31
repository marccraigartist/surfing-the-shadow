# 31 December 2026 — 04:00 London: LOTS47 execution and independent baseline

Recorded 2026-12-31T04:06:42Z (GMT). The frozen run actually began 04:04:00.676407 UTC and finished 04:04:04.066982 UTC. Only the 04:00 phase is completed here.

## Actual execution

The private 02:00 preregistration archive was recovered without alteration; all 66 manifest entries matched. Preregistration SHA-256 eace5c36caade1a41f885d27a5e00a6e5605ff783d4c495e164a21d20cee9503; unchanged runner SHA-256 7c93613a9d8db427c965a1e432885395df6a7fefe7f9146058e4fca1a069c423. All seven evaluator file hashes matched. Node v24.24.0 executed the frozen R1 browser evaluator as 12 distinct processes, each with a distinct PID and zero exit status. Actual results:

| Lane | Requests / replies | Accepted oracle matches | Intended refusals | Unanticipated mismatches |
|---:|---:|---:|---:|---:|
| 1 | 109 / 109 | 108 | 1 | 0 |
| 2 | 109 / 109 | 108 | 1 | 0 |
| 3 | 69 / 69 | 68 | 1 | 0 |
| 4 | 69 / 69 | 68 | 1 | 0 |
| 5 | 69 / 69 | 68 | 1 | 0 |
| 6 | 69 / 69 | 68 | 1 | 0 |
| 7 | 69 / 69 | 68 | 1 | 0 |
| 8 | 69 / 69 | 68 | 1 | 0 |
| 9 | 121 / 121 | 120 | 1 | 0 |
| 10 | 81 / 81 | 80 | 1 | 0 |
| 11 | 81 / 81 | 80 | 1 | 0 |
| 12 | 81 / 81 | 80 | 1 | 0 |
| **Total** | **996 / 996** | **984** | **12** | **0** |

All intended refusals were the preregistered FOLD menu-size limit (32^3 > 16,384). No stderr output, runtime errors, unexpected refusals or glyph changes. ACT, FOLD, WINDOW, GATHER, DEBT, CAPACITY were the six tested registered glyphs. 852 distinct payloads; 977 request records absent from the previous day's actual request log at preregistration; repeated regression tests remain part of the declared set. The host enumeration below is independent ordinary computation, not LOTS output. The glyph FOLD has a bounded 1–3-slot task here; it does not certify arbitrary larger covers. No native Lean evaluator endpoint, Lean/lake, or checker found on PATH or as an installed elan binary; no new native replay or Lean verification claimed.

## Main candidate: strict reversal of the exact translate-cover cost

For the previously published length-32 patterns
A = {0,1,2,6,7,9,10,11,12,13,14,15,19,20,21,24},
B = {0,1,2,4,5,6,7,10,11,12,13,14,15,19,24,25},
let E_d(S) = {x: 1_S(x) != 1_S(x+d)} and tau_d be the minimum number of translates of E_d covering the cycle. Each member is faithful and has equal labelled observations through order three. The independent direct baseline rechecked those conditions. The antipodal-complement condition makes E_d descend to Z/16, with the same cover minimum.

| Unit step modulo sign | Common disagreement size in Z/32 | tau_d(A) | tau_d(B) |
|---:|---:|---:|---:|
| 1 | 10 | 4 | 5 |
| 3 | 18 | 2 | 3 |
| 5 | 14 | 4 | 4 |
| 7 | 18 | 3 | 3 |
| 9 | 14 | 4 | 4 |
| 11 | 18 | 3 | 3 |
| 13 | 14 | 4 | 3 |
| 15 | 22 | 2 | 3 |

Thus the direction really reverses: at step 3, A needs 2 and B 3; at step 13, A needs 4 and B 3. At step 1 the separate costs remain 4 and 5. These are **exact finite translate-cover results by conventional enumeration**, with witnesses and complete exclusions, not yet Lean-certified or a proof of the proposed arbitrary-inflation target theorem.

Two explicit certificates on the quotient: at step 3, E(A)={0,1,2,3,4,8,13,14,15}, witness Q={0,8}; E(B)={0,3,5,6,8,9,13,14,15}, witness {0,1,4}, with every 2-menu excluded. At step 13, E(A)={8,9,10,12,13,14,15}, witness {0,1,5,8}, with every 3-menu excluded; E(B)={4,5,7,10,13,14,15}, witness {0,2,4}, volume lower bound 3. Witness convention union of E-q over q in Q.

Across all 19 main/control cases there were 38 member computations (37 exact finite minima, one impossible constant-pattern cover); 2,180 normalized candidate checks and 2,137 independently rechecked normalized exclusions, none skipped. An additional direct set-union audit rechecked 6,052 unnormalized lower-size menus for the 16 primary member-step results and all upper witnesses. All passed. Both original weight-five patterns maintain equal minima across the four tested units (4,4,3,3); four catalogue controls yielded three equal costs and one strict separation (Type G20 at step 3, 3 vs 4). Dihedral controls agreed, and periodic/constant cases were retained under their distinct assumptions. The periodic nonconstant case has a full adjacent disagreement set with cover minimum one; the constant pattern has none and is impossible for a nonconstant residue target. These are not homometric comparisons.

## Bounded secondary host-only sweep

All 48 eligible pair records retained from the previous bounded length-32 search were tested at eight unit representatives (384 pair-step records, 768 member-step records, 743 distinct quotient-cover computations). All completed within the preregistered bounds. Independent exact triple-deck and faithfulness checks passed for all 48; all member costs exact. 40 of the 48 recorded pairs exhibited opposite strict rankings at two steps, eight did not (six B no harder, two A no harder, each with some strict step). This catalogue is not an exhaustive population of all length-32 words or independent equivalence classes; do not infer a universal frequency or priority. These are host results, not additional LOTS replies.

## Continuation

A→X: the preceding paper and K's translate-cover literature generated the step-specific query schedule. X→A: actual legal bounded-menu and target-fibre replies agree with the independent oracle; the separate exact baseline supplies a finite ranking-reversal candidate for the next proof. The proposed residue-only cost under common block inflation is L*tau_d for L>=2, which would turn the strict reversed gaps into target-specific linear differences. This proposition still requires formulation and a rigorous proof (including target-only versus full identification, all assumptions and carry-conditioned joint laws) at 06:00 and formal certification where available later. No claim of a general unbounded ratio, autonomy of discovery, scientific priority or arithmetic implications.

Source ledger unchanged: [midnight K snapshot](00-intake.md), [02:00 preregistration](02-encounter.md), [previous paper](../../papers/2026-12-30-third-order-identification.pdf). Cover bounds credited to [Bollobás–Janson–Riordan](https://arxiv.org/abs/0910.3815v2); catalogue controls credited to [Erickson–Jones](https://arxiv.org/abs/2412.08997v4). Raw request/reply receipts and detailed evidence retained privately. No new manuscript or public raw corpus. Previous events/papers intact. Additional expenditure £0.
