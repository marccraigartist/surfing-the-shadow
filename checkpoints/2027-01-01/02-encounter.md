# 1 January 2027 — 02:00 encounter: the shortest encounter that remembers everything

Recorded 2027-01-01T02:04:09Z (London GMT). Read the six-page 31 December paper and its freeze/20:00 continuation, the current intake and the source ledger. This is a hypothesis and preregistered experiment, not a newly proved theorem or an evaluator result.

## Exact research problem

Retain the finite ordered single-threshold contract. Let W have n≥2 distinct states, T:W→W have no fixed points, and a common finite catalogue of binary unit-cost tests separate W. A hidden state is (w,k) with w∈W, 1≤k≤L, L≥2. At lane t=0,…,L−1 the response comes from w when t<k and from Tw otherwise. Each fixed lane menu must distinguish u from Tu for every u∈W: call this a transition cover. All tests are noiseless, static and nonadaptive. Write τ for the minimum cover size, F_L for full identification cost, E_L=F_L−Lτ, and e*=min_{L≥2} E_L. The earlier insertion result makes E_L nonincreasing. Define L* as the smallest L≥2 attaining e*.

**Question:** Is there a polynomial bound on L* depending only on n, without assuming that minimum local covers jointly separate W? Can a tighter bound exploit the actually unresolved base pairs or the physical translated-test geometry?

### Candidate route, to be falsified before promotion

For each unordered distinct pair w,v, track the stages 00,01,10,11, in the coordinatewise order 0≤1. A particular cover gives a matching M of compatible flags because both w,Tw and v,Tv have distinct local readings. The prior exact (raw) automaton retains possible live flags S. Lane zero allows 00 precisely when its two readings agree. Later transitions may advance either stage without reversal, allowing zero, one or two advances in a lane.

Consider replacing the raw set S by its upward closure U, the set of possible flags at the next lane before checking equality. A candidate recurrence is

    U_next = up(U ∩ M).

Test whether this state representation is exact for deciding the absence of any collision. If so, every update is a subset of its predecessor. A lane making no change to the entire closed state should be deletable after compulsory lane zero, without increasing excess. Initial pair debt can be charged at most four flags per unresolved pair. This suggests (not yet a formally admitted result)

    L* ≤ max(2, 1 + 4 binom(n,2)).

A finer candidate replaces binom(n,2) with the number of base pairs still equal at the first lane of a minimum-excess witness. A one-lane separator must be extended to meet L≥2 with a minimum transition cover. The bound concerns shortest *optimal-cost* witnesses, not running time of finding them. Explore whether it implies a polynomial certificate for an explicit finite catalogue; distinguish this from general automata universality. A proof, counterexample or corrected contract will be assessed at later phases.

## K connection and scope

- [Cunha and Macedo (arXiv v2, 2 Dec 2026)](https://arxiv.org/abs/2511.19177v2): static candidate-pair coverage with exact and tree-guided algorithms; motivates the direct transcript baseline, not a transfer theorem.
- [Chakraborty et al. (arXiv v1, 26 Nov 2024)](https://arxiv.org/html/2411.17948v1), Theorem 1 and §3: partition refinement as a separate established alternative to arbitrary pair subsets; motivates structured states.
- [Krötzsch, Masopust and Thomazo (arXiv v2, 23 Jun 2017)](https://arxiv.org/abs/1609.03460v2): general partially ordered NFAs have hard universality even for fixed alphabets. The candidate recurrence relies on *free monotone advance in two binary stages* before each lane filter, not partial order alone. No claim that this solves general automata universality, P versus NP, or any arithmetic conjecture.

The 31 December paper's single cyclic orbit is a restricted special case when T is the unit step and tests are its translated binary word. No general finite-map counterexample establishes an unbounded ratio for homometric cyclic words. That separate open question survives.

## Preregistered finite test design

12 distinct inputs and 48 fixed schedules, with 3,520 exact frozen R1 requests (3,508 expected legal replies and 12 deliberate budget refusals) prepared before execution. Cases include a two-cycle, three-cycle, four-cycle with singleton tests, the known strict timing countermodel and richer catalogue, a merging anchor, two reversible two-cycles, two copies of the timing obstruction, a translated singleton on five states, two three-cycles, a novel six-state nonbijective map, and a translated binary word of length eight. All selections are deterministic and explicitly declared, not random.

Actual registered operations: WINDOW, GATHER, DEBT, CAPACITY on direct transcript partitions and targets; ACT on local edge counts and four-stage reachability/closure counts; NAND and PORT/REFUSE on stage-mask filtering, with false-proposal controls; FOLD for one intentional violation of the registered bound per process. Host supplies inputs and independently calculated expected replies, so this does not establish autonomous theorem discovery. No glyph changes.

Separate conventional controls, not LOTS responses: exact cost-then-length search comparing raw masks and upward-closed masks on each main instance and 90 deterministic holdout maps (all fixed-point-free maps for n=2,3,4 with the full complementary-cut catalogue); direct hidden-state transcript enumeration, deletion checks, and fixed-length exhaustive menu words when ≤30,000. Per-search caps of 20,000 expanded states and 300,000 transitions, holdout time cap 120 s. Retain all mismatches, counterexamples, caps and refusals; never infer untested cases. The seven frozen evaluator files match their previous hashes and were retained privately with the requests, runner and independent baseline. No Node evaluator process was started at this hinge. Native Lean and both checkers are not currently on PATH; actual verification claims will require restoration or an explicit gap.

## Research lineage

FOL: compulsory local separation may make later collision information simpler, not merely enforce a cost. COE: an eliminated possible future stage might be a resource that cannot be restored within this observation contract. The candidate is a finite mathematical claim, not a universal physical law. Rooms 01/03/05/06/08/12/13/14/15 motivate distinguishing hidden histories, reversible versus irreversible transitions, recovery targets, and explicit restrictions on computation; their results transfer only when hypotheses match. LABYRINTH's retained path information is a conceptual prompt, not an imported lemma. SFVFS A→X: inherit the paper's threshold contract, attach the new monotone-state query plan; X→A awaits actual replies, independent baselines and proofs. The full private room corpus has not been reaudited at this hinge.

Current-day LOTS actual executions: 0/12. No fresh Lean result, no paper release, no priority claim. £0 extra. Next: 04:00 actual evaluator execution and independent controls.
