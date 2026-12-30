# 30 December 2026 — 06:00 theorem construction

Status: mathematical proof draft and executable finite certificate, not a new manuscript release. No fresh Lean compilation or native replay. This phase uses the 04:00 host-search witness and is distinct from the 04:00 LOTS47 executions.

## A third-order separation inside a single cyclic orbit

Let the known pattern be the indicator of a set S in Z/32Z, the hidden shift u be uniform in Z/32Z, and a coordinate query at z return 1_S(u+z). Write F(S) for the minimum number of fixed coordinates that uniquely determine u, and D(S) for the minimum worst-case adaptive depth. Consider:

- A = {0,1,2,6,7,9,10,11,12,13,14,15,19,20,21,24}.
- B = {0,1,2,4,5,6,7,10,11,12,13,14,15,19,24,25}.

**Proposition.** Both patterns are faithful; all labelled joint laws of at most three coordinate readings coincide; some fourth-order laws differ; F(A)=D(A)=D(B)=5 and F(B)=6. The adaptive strategy for B uses four fixed readings followed by a choice between only two final coordinates.

### Joint-law proof

Both satisfy f(u+16)=1-f(u). Thus every odd-order product moment of e=2f-1 vanishes by pairing u with u+16. The two autocorrelation arrays C(d)=sum_u f(u)f(u+d), in order d=0,...,31, agree:

    16,11,8,7,8,9,8,7,8,9,8,7,8,9,8,5,
    0,5,8,9,8,7,8,9,8,7,8,9,8,7,8,11

Pair sign moments are (4C(d)-32)/32, hence equal. For k<=3 the probability of any labelled sign vector s is the mean of the product of (1+s_i e(u+z_i))/2 over i. Expansion uses only the corresponding pair moments, zero odd moments, and the constant. This proves equality of every joint law, including repeated coordinates. At coordinates (0,2,4,6), the all-one event occurs on shifts 7 and 9 for A, but only shift 0 for B; probabilities 2/32 versus 1/32.

### Fixed cost certificate

A minimum of five bits is necessary to identify 32 shifts. For a query tuple Q, encode a signature as the sum of 2^i times the reply at Q[i], with i starting at zero. The following records list signatures for shifts 0 through 15; shifts 16 through 31 have bitwise complementary signatures.

| Pattern | Q | First-half signatures |
|---|---|---|
| A | (0,2,4,6,8) | 11,25,21,28,26,30,29,31,14,15,7,23,19,27,9,13 |
| B | (0,1,2,4,8,11) | 47,43,61,62,55,23,27,25,44,14,15,31,7,39,35,9 |

In each row the 32 signatures including complements are distinct. This also proves faithfulness.

If five fixed queries identify all 32 shifts of B, their signatures must exhaust the 32 possible five-bit words exactly once. Consequently each pair has all-one count 8 and each quartet has all-one count 2. The common C array shows that the pair condition requires every difference even and not 16. Thus the five sites have one parity and distinct residues modulo 16. Replacing a site by its antipode complements a column and preserves injectivity. Translation also preserves injectivity. The five-set may therefore be represented by five sites among 0,2,...,14, modulo translation by an even residue. There are seven translation classes: each orbit has length eight on the eight even residues (a nontrivial stabilizer would have order dividing both five and eight); choose the lexicographically least tuple per orbit. The 56 possible five-subsets are covered by the following seven representatives, each of which violates quartet uniformity in B.

| Representative | Quartet | B all-one count (must be 2) | Colliding shifts |
|---|---|---:|---|
| 0,2,4,6,8 | 0,2,4,6 | 1 | 2,11 |
| 0,2,4,6,10 | 0,2,4,6 | 1 | 4,5 |
| 0,2,4,6,12 | 0,2,4,6 | 1 | 1,7 |
| 0,2,4,8,10 | 0,2,8,10 | 3 | 1,15 |
| 0,2,4,8,12 | 0,2,8,12 | 1 | 3,30 |
| 0,2,4,10,12 | 0,4,10,12 | 3 | 0,2 |
| 0,2,6,8,12 | 0,2,8,12 | 1 | 0,13 |

This proves the lower bound F(B)>=6 using seven cases. Along with the witnesses, F(A)=5 and F(B)=6.

### Adaptive cost certificate (new during this phase)

On B ask the four fixed coordinates (0,2,4,8). All sixteen reply patterns occur exactly twice. Use the final query at site 3 if the reply pattern is one of 0001,0010,0011,1100,1101,1110; otherwise use site 1. The characters in each reply string are in coordinate order (0,2,4,8).

| First replies | Possible shifts | Final query |
|---|---|---:|
| 0000 | 18,27 | 1 |
| 0001 | 16,26 | 3 |
| 0010 | 20,21 | 3 |
| 0011 | 28,29 | 3 |
| 0100 | 22,23 | 1 |
| 0101 | 17,31 | 1 |
| 0110 | 8,9 | 1 |
| 0111 | 3,30 | 1 |
| 1000 | 14,19 | 1 |
| 1001 | 24,25 | 1 |
| 1010 | 1,15 | 1 |
| 1011 | 6,7 | 1 |
| 1100 | 12,13 | 3 |
| 1101 | 4,5 | 3 |
| 1110 | 0,10 | 3 |
| 1111 | 2,11 | 1 |

The listed final coordinate separates the two shifts in each row by direct membership in B. This gives D(B)<=5. The binary information lower bound gives D(B)>=5 and D(A)>=5; the fixed witness gives D(A)<=5.

### Evidence and scope

A fresh standalone Python standard-library check verified the two antipodal identities, full autocorrelations, 5,488 joint histograms through order three, both fixed witnesses, all seven reduced quartet obstructions and their collision witnesses, all 4,368 size-five subsets of the 16 reduced coordinates, the fourth-order distinction and the sixteen final adaptive splits. This is conventional computation, not a new LOTS result. Previous LOTS record remains 12 frozen evaluator processes, 1,008 requests, 996 matching accepted replies, 12 intentional refusals, zero mismatches; no glyph or policy changes. No claim of minimal cyclic size, scientific priority, or an unbounded single-orbit ratio.

## Known boundary and next step

Keleti and Kolountzakis, *On the determination of sets by their triple correlation in finite cyclic groups* (2006), Corollary 1.1 (https://arxiv.org/abs/math/0603415v1; full text https://eigen-space.org/ps/three.pdf), characterize the cyclic moduli where the 3-deck forces translation. Order 32 is outside those regimes; equality of 3-decks itself is established mathematics. Grünbaum and Moore, *The use of higher-order invariants in the determination of generalized Patterson cyclotomic sets*, Acta Cryst. A51 (1995), 310–323, https://doi.org/10.1107/S0108767394009827, establish a sixth-order reconstruction ceiling (also described in Keleti–Kolountzakis §1.1). For nonempty binary patterns, sixth-order equality forces translation, hence identical coordinate-query costs. This rules out a cost gap at arbitrary correlation order in the single-cycle binary model. No paid access used; cite the published abstract and the accessible secondary mathematical account for this bound.

Today's result concerns identification of an unknown shift of a **known** pattern, not recovery of an unknown pattern from its deck. The distinction between fixed and adaptive accessibility, even under common triple statistics, is the research contribution being tested, not a broad conservation law. Next: independently challenge the proof, check literature for equal-3-deck cost examples, test sharpness only within stated bounds, and audit the inherited 04 evidence. Formalisation remains outstanding.
