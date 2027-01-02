# 2 January 2027 — 16:00 London: the next shadow

**Research checkpoint, not a new paper or a claim of priority.** Today's
[working manuscript](../../papers/2027-01-02-cyclic-threshold.pdf) distinguishes
static excess beta, optimal ordered excess e*, and first-stage-only excess
alpha. The strict 16-state examples establish beta=1 < e*=2, but the
unbounded alpha−e* family does not establish an unbounded e*−beta.

## Narrowing the open problem

A conventional argument extends the earlier three separating-block technique
to paid menus and single-stage overlaps. Let T be a known fixed-point-free
bijection on a finite state space, with exactly one possible switch (including
never), as in the cyclic model. A transition cover distinguishes u from T(u)
for every u. Take an optimal static family of paid covers with total excess
beta, together with all minimum covers. The union separates the base states.
Write c1 and c2 for the two largest individual paid excesses of this family,
using zero when a paid menu is absent. Then

**beta ≤ e* ≤ min(alpha, 3 beta − c1 − c2).**

Proof sketch: arrange three copies of the separating family. When there are
two or more paid covers, order the first copy to end at the largest paid cover,
the second to start there and end at the second-largest paid cover, and the
third to start at the latter. Identify each shared boundary stage, so those
two paid readings are each saved once. With one paid cover use only the first
overlap; with none concatenate three free copies. All stages are covers. The
three blocks have disjoint sets of internal stage-to-stage edges even when
sharing a boundary stage.

Two histories with equal transcript and different bases cannot start at
adjacent states (u=T(v) or v=T(u)), because the first cover would distinguish
them. Bijectivity then ensures all four comparisons of their possible states
are distinct. The two histories together switch on at most two edges; at least
one of the three blocks is internally switch-free for both histories. Its
separating union rules out equality for those two fixed distinct states.
Distinct thresholds of the same base are distinguished at the first differing
stage by its transition cover. Thus the constructed schedule succeeds. Its
excess is 3 beta minus the saved boundary costs, with no assertion that its
absolute horizon cost is optimal.

Consequences: e*−beta ≤ 2 beta, and e* ≤ 2 beta whenever some static optimum uses
at most two paid menus. In particular beta=1 always implies e* ≤ 2, and the
published strict cases attain that bound. An unbounded additive gap would need
unbounded beta; a one-unit static budget cannot amplify without limit under
this model. The argument is preliminary and unformalised. It adapts the
three-block proof technique from the 1 January work; independent priority
review has not been performed.

## Finite evidence and next question

Ordinary deterministic Python recomputed static optima for the 790 previously
eligible n=13..16 catalogues (at most seven heads, multiplicity at most two,
restricted representatives) and checked the constructed full transcripts.
The beta values were 0 (504), 1 (196), 2 (86), 3 (4). In every positive case
the selected optimum used one paid menu. This is a bounded observation, not a
universal assertion. Six inherited fixtures and four explicitly nonoptimal
multiple-paid-family construction controls were also checked. All 800
construction instances succeeded, 55,321 history rows in overlapping tests.
The largest beta in the 790 catalogue screen was 3. No new catalogue search
was undertaken and these are not new independent samples.

**Next shadow:** in a single faithful cyclic translate orbit with at most two
changed heads, must some static optimum use at most two paid covers (or even
one)? If not, find the first counterexample to that static-family restriction.
Does e* ≤ 2 beta nevertheless hold? To obtain an unbounded e*−beta, seek a
scalable family with growing beta and provable ordered lower bounds, not merely
a first-stage placement obstruction. Separate the general bijective-map
argument from special cyclic properties and test assumptions before transferring.

No new LOTS calls, glyph changes, policy revisions, Lean replay, new K intake
or paper release at 16:00. The earlier 04:00 evaluator counts remain unchanged.
