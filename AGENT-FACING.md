# AGENT-FACING.md — the same thirty-three cells in receipt grammar

Audience: external actors (auditors, census workers, exact-arithmetic machines). Rules:
numbers first, adjectives never; every cell ends with a failure branch that pays; the
verifier is a command or a checkable table, not a person; a receipt closes the cell in
`agent-math-ledger`, never promotes the surrounding paper.

Cross-volume locators carry the volume letter. The volume's own open-problem wording is
authoritative where this rendering is thinner. Cells AS-16..AS-33 are research-shaped:
their ETA is a range, not a promise.

================================================================
AS-01 (TIER-1, exact integer) Fibonacci multiplicities — 0:P1
================================================================
CLAIM: unit-object multiplicity in the n-fold tensor power of the Fibonacci category is 1
at n = 3 and 3 at n = 5; the sequence for n = 1..5 is 1, 1, 2, 3, 5.
INPUT: fusion rule X ⊗ X = 1 ⊕ X.
OPERATION: iterate integer addition to n = 10; emit one row per n.
OUTPUT: multiplicity table n = 1..10; the n = 3 and n = 5 entries compared to 1 and 3.
VERIFIER: independent rerun, integer arithmetic only, from a clean clone.
FAILURE BRANCH PAYS: any n whose multiplicity differs from the volume's value refutes
Corollary 8.1; the two pre-rejected counterexample families must be reproduced as rejected
with the reason recorded.
WEIGHT: Sigma (4). ETA: minutes.

================================================================
AS-02 (TIER-1, exact rank) Numerical kernel stabilisation — 0:P2
================================================================
CLAIM: for (C, ε, κ, s0) satisfying Theorem 4.1, the numerical kernel dimension is constant
for all s ≥ s1; pass criterion is rank invariance over three consecutive steps.
INPUT: one registered (C, ε, κ, s0); O(Nd³) budget in sampling depth N.
OPERATION: compute kernel dimension for s = 1..S in exact rank terms; locate first s1.
OUTPUT: s1, the three-step witness, and the bracket against Table 4.1.
VERIFIER: rerun with a different sampling schedule; ranks must agree.
FAILURE BRANCH PAYS: ε = 0 and the limiting-spectrum case must be exhibited as failures;
a run that never stabilises inside the bracket refutes the existence claim for that input.
WEIGHT: Sigma + L2 (4). ETA: hours.

================================================================
AS-03 (TIER-1, integer) Net chiral number at a singular link — A:Task-1
================================================================
CLAIM: the index formula evaluated at a specific conical singularity yields an integer,
checkable by an independent method.
INPUT: link three-manifold (known), gauge bundle (known vector bundle), the index formula.
OPERATION: evaluate term by term; independently evaluate by equivariant index theory or by
direct spectral computation.
OUTPUT: two integers and a per-term comparison table.
VERIFIER: the two routes must agree integer-for-integer.
FAILURE BRANCH PAYS: disagreement refutes the formula at that singularity, both
computations attached.
WEIGHT: Sigma + L2 (5). ETA: days.

================================================================
AS-04 (TIER-1, numerical) Laplacian-flow energy curve — A:Task-2
================================================================
CLAIM: explicit initial values give an energy curve over finite time and a singularity time,
consistent with the short-time estimates of reference [8] on the overlap.
INPUT: one explicit family of initial values; the short-time estimate of [8].
OPERATION: integrate over the overlap interval; record energy at registered times.
OUTPUT: energy-versus-time table; singularity time with bracket; the lower bound.
VERIFIER: rerun at halved step size; overlap-interval agreement with [8] must survive.
FAILURE BRANCH PAYS: disagreement with [8] falsifies the scheme first; monotone energy with
a positive lower bound leaves "converges to zero" unproved (A's Boundary 2).
WEIGHT: L2 (4). ETA: days.

================================================================
AS-05 (TIER-1, integer) Moduli branch count — A:Task-3
================================================================
CLAIM: on a fixed topology, the torsion-free family has a definite local dimension and
branch count, matching deformation theory.
INPUT: a family of torsion-free structures on one topology.
OPERATION: compute local dimension per branch; count branches.
OUTPUT: (dimension, branch count) per family member, beside the deformation-theory value.
VERIFIER: independent recomputation of the deformation complex.
FAILURE BRANCH PAYS: a branch count that varies across the family refutes the constancy
that A's Appendix E instance needs.
WEIGHT: Sigma + L2 (5). ETA: days-weeks.

================================================================
AS-06 (TIER-1, exact enumeration) Fifty solution families — E:Record C1
================================================================
CLAIM: the system (r + N)b2 = N b3 with b2 + b3 = 98, r, N ∈ [1, 30], b2, b3 positive
integers, has fifty solution families.
INPUT: the two equations and the stated ranges.
OPERATION: exhaustive enumeration with an integer divisibility test.
OUTPUT: the count and the full (b2, b3, r, N) solution list.
VERIFIER: independent enumeration in a different language; identical set, not merely
identical count.
FAILURE BRANCH PAYS: a count other than 50 refutes the record; a count of 50 with a
different set refutes the transcription, reported separately.
WEIGHT: Sigma (3). ETA: minutes.

================================================================
AS-07 (TIER-1, exact enumeration) Provenance of "seventy-three" — E:Record C2
================================================================
CLAIM: under five window variants the counts are 50, 60, 78, 82, 96, and none equals 73.
INPUT: same equations; variants (i) b2 = 0 admitted, (ii) r, N ∈ [1, 35], (iii) r, N ∈
[1, 40], (iv) r ∈ [1, 30] with N ∈ [1, 73], (v) r ∈ [1, 73] with N ∈ [1, 30].
OPERATION: repeat the exact enumeration five times, one per variant.
OUTPUT: five integers and five solution lists, in the stated order.
VERIFIER: independent rerun per variant; the order of the five reports must be preserved.
FAILURE BRANCH PAYS: a variant returning 73 reopens provenance; five counts differing from
these five refute the record. May not be merged with AS-06: E forbids reading 73 and 50 as
two counts of one set.
WEIGHT: Sigma (3). ETA: minutes.

================================================================
AS-08 (TIER-1, rational arithmetic) Exceptional tables into Theorem 4.4 — M:Q9.1
================================================================
CLAIM: the three exceptional preimage groups' full character tables, wired into Theorem
4.4, may densify the charge distribution and might demote two-point minimality to one point.
INPUT: the three groups; the existing charge library; Theorem 4.4's two sectors.
OPERATION: transcribe three character tables with explicit rows and columns; rerun both
sectors; compare extrema before and after.
OUTPUT: three tables; recomputed library; extrema pair; verdict "moved / did not move".
VERIFIER: table normalisation checked against the group's standard convention, stated.
FAILURE BRANCH PAYS: a moved extremum contradicts the minimality claim as stated; a
mis-normalised table refutes the transcription, with the convention named.
WEIGHT: Sigma + L2 (5). ETA: days.

================================================================
AS-09 (TIER-1, exact search) One-point solution — M:Q9.2
================================================================
CLAIM: no subgroup of order above 60 with a self-conjugate irreducible representation has
charge 3 (equivalently index −6) inside the stated bounded domain; the volume's current
minimum is two points.
INPUT: the closed form for the charge; bounded order and bounded dimension.
OPERATION: exhaustive search over the closed domain; record every candidate.
OUTPUT: search table (subgroup order, representation, charge, index) and the closure
argument for the domain.
VERIFIER: independent reimplementation of the closed form.
FAILURE BRANCH PAYS: a hit refutes the two-point minimum; exhaustion with no hit supports
a finite claim over that domain only, never "no such subgroup exists".
WEIGHT: Sigma (4). ETA: hours-days.

================================================================
AS-10 (TIER-1, protocol) The DT invariant 2875 — G:Measurement 8.1
================================================================
CLAIM: 2875 is the degree-one DT invariant of the quintic; the volume marks it `[Measured]`
and "to be recomputed", noting it commonly appears as a GW invariant instead.
INPUT: the DT/GW correspondence; the degree convention; the primary tables.
OPERATION: recompute under both correspondences; name the convention per value.
OUTPUT: one integer with its convention, plus the GW value for contrast.
VERIFIER: primary-source table lookup, character-by-character.
FAILURE BRANCH PAYS: if 2875 is the GW value under the stated convention, the DT label is
refuted while the number survives; per blocking clause five it may not support
stable-chamber uniqueness either way.
WEIGHT: L2 + Sigma (4). ETA: hours.

================================================================
AS-11 (TIER-1, transcription) A2 classification table replay — G:Register 6
================================================================
CLAIM: the original A2 classification table is reproducible row by row from the primary
source; the volume registers it as "to be recomputed".
INPUT: the primary source; the transcribed table.
OPERATION: row-by-row replay with a primary locator per row.
OUTPUT: agreement grid; every disagreement with coordinates.
VERIFIER: second reader on the primary source, blind to the transcript.
FAILURE BRANCH PAYS: an unreproducible row is a transcription finding with coordinates.
WEIGHT: L2 (3). ETA: hours.

================================================================
AS-12 (TIER-1, sign tracking) Sign of the phase identity — G:Register 7
================================================================
CLAIM: the phase identity's sign is unverified, and until verified its support for the
codimension-one wall structure is blocked (blocking clause three).
INPUT: the identity; the orientation convention.
OPERATION: recompute with sign tracked at every step; pass/fail per step.
OUTPUT: per-step sign table; the identity's sign under the named convention.
VERIFIER: recompute with the opposite convention; the discrepancy must be explained by the
convention alone.
FAILURE BRANCH PAYS: a wrong sign refutes the wall-structure support while leaving the
magnitude intact — the separation the clause was written for.
WEIGHT: Sigma (4). ETA: hours-days.

================================================================
AS-13 (TIER-1, bounded recompute) Static check of P1 — G:Register 8
================================================================
CLAIM: P1's finite-window O(n²) bound is unrecomputed; clause four forbids it leaking into
P2's global chamber conclusion.
INPUT: P1's statement; the registered finite window.
OPERATION: rerun on a clean clone; recompute the bound inside the window.
OUTPUT: bound value; the window restated; the global conclusion explicitly untouched.
VERIFIER: rerun at a second window edge.
FAILURE BRANCH PAYS: a bound that does not reproduce falsifies the finite-window claim; a
bound that reproduces and is then used globally is a reporting defect even when correct.
WEIGHT: Sigma (4). ETA: hours.

================================================================
AS-14 (TIER-1, unperformed fit) Full neutrino mass-matrix fit — H:record
================================================================
CLAIM: the recorded ratio 0.030 is about 2.5× the observation; the volume states a full
mass-matrix fit was not done, so only that ratio is refuted.
INPUT: the mass matrix family; the measured squared-difference ratio.
OPERATION: full fit with the parameter count stated; per-ratio residuals.
OUTPUT: residual table; verdict per ratio, never per mechanism.
VERIFIER: fit rerun from a different starting point.
FAILURE BRANCH PAYS: all ratios but one fitting keeps the record as narrow as stated;
writing "mechanism refuted" from this record is a reportable overreach.
WEIGHT: L2 + numerical (4). ETA: days.

================================================================
AS-15 (TIER-1, census) Betti pairs against b2 ≥ 9 — E:Remark 9.3
================================================================
CLAIM: published constructions realise b2 = 0..5, including b3 = 215 at b2 = 0, which
falsifies the class-wide claim b2 ≥ 9.
INPUT: the published construction list; primary sources per construction.
OPERATION: tabulate (b2, b3) per construction; verify the b2 = 0, b3 = 215 instance.
OUTPUT: census table with one row per construction and a source per row.
VERIFIER: primary-source re-read of the falsifying instance.
FAILURE BRANCH PAYS: an unconfirmed b2 = 0 witness returns b2 ≥ 9 to unproved; a confirmed
witness makes any later class-wide use of b2 ≥ 9 a boundary violation.
WEIGHT: L2 + Sigma (4). ETA: hours-days.

================================================================
AS-16 (TIER-2, compactness) Long-time Laplacian flow — A:Boundary-2
================================================================
CLAIM: whether every initial value converges to a torsion-free structure is open; hence
"the attractor is necessarily torsion-free" is forbidden.
INPUT: a family whose first singularity type is classified; the short-time estimate of [8].
OPERATION: extend the estimate past the first singularity time; report an estimate or the
obstruction.
OUTPUT: either a compactness estimate with its hypotheses, or the named obstruction.
VERIFIER: independent derivation of the obstruction.
FAILURE BRANCH PAYS: a family provably not converging refutes the attractor reading; absent
that, the cell stays open.
WEIGHT: L3 (5). ETA: weeks.

================================================================
AS-17 (TIER-2, variational) Variational topology selection — A:Boundary-3
================================================================
CLAIM: A's Theorem 6.1 negates only structural-condition selection; variational selection
stays open and needs new tools.
INPUT: one nominated functional with domain and critical-point condition.
OPERATION: evaluate on A's own examples; compare selected topology with constructed ones.
OUTPUT: selection verdict per example; the functional's failure mode if it misses.
VERIFIER: independent evaluation of the critical-point condition.
FAILURE BRANCH PAYS: a functional selecting a different topology falsifies that candidate,
not the route.
WEIGHT: L3 (5). ETA: weeks.

================================================================
AS-18 (TIER-2, counting conflict) Conical singularity gauge mechanism — A:Boundary-4
================================================================
CLAIM: the mechanism belongs to "adding structure"; engaging it requires resolving the
counting conflict registered by ledger C2.
INPUT: the mechanism's count; the algebraic count; ledger C2's registration.
OPERATION: decide whether the two counts count the same object.
OUTPUT: per-object verdict.
VERIFIER: ledger C2 read directly, not via A's summary.
FAILURE BRANCH PAYS: different objects dissolves the conflict and confirms A's
"complementary" reading; the same object makes one of the counts wrong, with the object
named.
WEIGHT: L3 (5). ETA: weeks.

================================================================
AS-19 (TIER-2, defect term) Additivity under flux — F:Proposition 8.1
================================================================
CLAIM: with non-zero flux the volume term does not vanish and Theorem 5.1's additivity
fails; F warns against reading this as "no additive structure survives".
INPUT: a flux-carrying family with computable flux.
OPERATION: write chiral count as affine plus volume term; test additivity on that family.
OUTPUT: the defect term as an explicit function.
VERIFIER: independent evaluation at a second flux value.
FAILURE BRANCH PAYS: a vanishing defect narrows the proposition; a defect not expressible
in ρ blocks any naive repair.
WEIGHT: L3 (5). ETA: weeks.

================================================================
AS-20 (TIER-2, construction) Filling-independent mod-two class — F:Conjecture A.9
================================================================
CLAIM: when X is replaceable, the collar is not a product and ρ is only rational, existence
of a filling-independent non-trivial mod-two class is unknown; no conclusion depends on it.
INPUT: one replaceable filling; a second filling of the same boundary.
OPERATION: construct a candidate invariant; evaluate under both fillings.
OUTPUT: two mod-two values and their difference.
VERIFIER: third filling where available.
FAILURE BRANCH PAYS: differing values refute independence for that pair and localise the
obstruction; equal values are support, not proof.
WEIGHT: L3 (5). ETA: weeks.

================================================================
AS-21 (TIER-2, forcing + observation) Topologically enforced three — D:Q9.1
================================================================
CLAIM: an open question whether a compactification class forces the net chiral generation
number to 3 by a topological invariant, with the condition testable by independent
cosmological or particle-physics observation; marked `[Programmatic]`.
INPUT: one compactification class; its invariant; a named observational channel.
OPERATION: check forcing (does the number vary at fixed invariant?) and observability.
OUTPUT: forcing verdict; observability channel with sensitivity.
VERIFIER: independent recomputation of the invariant on a second member of the class.
FAILURE BRANCH PAYS: variation at fixed invariant refutes forcing; a condition with no
channel is not a test and is reported as such.
WEIGHT: L3 (5). ETA: months.

================================================================
AS-22 (TIER-2, measure) Removal of the moduli assumption — M:Q9.3
================================================================
CLAIM: M names this the true boundary and the hardest question: without the flat transverse
cone the link leaves spherical space forms and the index varies continuously with moduli.
INPUT: the lowest-dimensional hyper-Kähler cone family with non-spherical link.
OPERATION: write the index as an integral over moduli with an explicitly normalised measure;
take the degenerate limit.
OUTPUT: the integral representation; the degenerate-limit value beside the flat-cone value.
VERIFIER: normalisation checked against the flat-cone case where both are defined.
FAILURE BRANCH PAYS: a degenerate limit that misses the flat-cone index falsifies the
representation; a match yields exactly one worked non-flat case.
WEIGHT: L3 (5). ETA: months.

================================================================
AS-23 (TIER-2, homomorphism) Flux and the monoid homomorphism — M:Q9.4
================================================================
CLAIM: M registers without answering: with flux, additivity fails; give the index
decomposition with flux, then test the monoid homomorphism.
INPUT: one flux-carrying family; M's index.
OPERATION: decompose the index; test the homomorphism on two compositions.
OUTPUT: decomposition; homomorphism verdict (holds / fails / fails only off a subfamily).
VERIFIER: test at a second flux value.
FAILURE BRANCH PAYS: survival narrows the failure claim; a defect not expressible in flux
refutes the volume-term reading itself.
WEIGHT: L3 (5). ETA: months.

================================================================
AS-24 (TIER-2, classification) Topological classification of compact G2 — E:Prop 9.6(i)
================================================================
CLAIM: complete topological classification of compact G2 manifolds is undecided and needs
an independent strict proof, not an extension of the derivation chain.
INPUT: one Betti stratum.
OPERATION: classify within the stratum; state the stratum boundary.
OUTPUT: classification inside the stratum; what the restriction leaves open.
VERIFIER: independent check that two members are not homeomorphic.
FAILURE BRANCH PAYS: two non-homeomorphic members sharing every invariant the framework
uses refutes sufficiency of those invariants on that stratum.
WEIGHT: L3 (5). ETA: months-years.

================================================================
AS-25 (TIER-2, missing theorem) Index origin of the balance equation — E:Prop 9.6(ii)
================================================================
CLAIM: (r + N)b2 = N b3 is generated by no known index theorem and appears in no cited
literature; E demotes it to explicit assumption H2 with the burden on the claimant.
INPUT: the index-theorem literature, Euler-characteristic and signature forms.
OPERATION: search for a theorem specialising to that equation.
OUTPUT: either the specialisation with hypotheses, or the exhaustive failure with the query
set named.
VERIFIER: second, independent query set.
FAILURE BRANCH PAYS: a found specialisation promotes H2 to a conditional theorem; a
documented exhaustive failure makes any "standard relation" citation a finding.
WEIGHT: L3 (5). ETA: weeks-months.

================================================================
AS-26 (TIER-2, necessity) Physical necessity of screening quantities — E:Prop 9.6(iii)
================================================================
CLAIM: whether geometric screening quantities are physically necessary is undecided.
INPUT: one screening quantity; the alternative under which it would not be necessary.
OPERATION: check whether any cited measurement or theorem excludes the alternative.
OUTPUT: necessity verdict with the exclusion cited.
VERIFIER: independent read of the cited exclusion.
FAILURE BRANCH PAYS: an unexcluded alternative demotes "necessary" to "selected"; an
excluded one gives one instance and no general claim.
WEIGHT: L3 (5). ETA: weeks.

================================================================
AS-27 (TIER-2, missing map) Algebraic 3 to chiral net number — B:§1
================================================================
CLAIM: B states there is no known computable map between the algebraic 3 and the physical
chiral net number; the two theorems have value ranges of different type.
INPUT: B's worked cases; a proposed map with stated domain and codomain.
OPERATION: test the map on those cases; mark where it is undefined.
OUTPUT: definedness table; agreement on the non-trivial subset only.
VERIFIER: test on a held-out case.
FAILURE BRANCH PAYS: agreement on a non-trivial subset yields a candidate and must be
labelled one; a map defined only where it was fitted is a fitting, reported as such.
WEIGHT: L3 (5). ETA: weeks.

================================================================
AS-28 (TIER-2, derivation attempt) The two entropy propositions — I:Prop 7.2
================================================================
CLAIM: "the Einstein equation follows from entropy–area" and "the information potential
follows from entropy" are not interchangeable; there is no known derivation between them.
INPUT: I's stated premises for one direction.
OPERATION: attempt the derivation; record the failing step.
OUTPUT: either a derivation or the exact obstruction (type mismatch, missing curvature
term, undefined limit).
VERIFIER: independent attempt from the same premises.
FAILURE BRANCH PAYS: a derivation weakens non-interchangeability to "not yet derived"; a
structural obstruction converts the absence into a named one.
WEIGHT: L3 (5). ETA: weeks.

================================================================
AS-29 (TIER-2, definition) A criterion excluding paraconsistent logic — K:§1
================================================================
CLAIM: paraconsistent logic has algebraic and topological models; excluding it must rest on
dynamics, and no definition of the required dynamics is available.
INPUT: K's models.
OPERATION: propose one definition of dynamic instability that is decidable on those models
and excludes at least one.
OUTPUT: definition; exclusion list; whether exclusion is by instability or by fiat.
VERIFIER: apply the definition to classical logic as a control.
FAILURE BRANCH PAYS: a definition that also excludes classical logic refutes itself as a
selector; one that excludes nothing leaves K's conclusion standing.
WEIGHT: L3 (5). ETA: weeks.

================================================================
AS-30 (TIER-3, registered) Why seven dimensions — A:Boundary-5
================================================================
CLAIM: seven is an input, not a conclusion; no candidate mechanism is offered.
INPUT: the special-holonomy lists of neighbouring dimensions.
OPERATION: none available at Tier-1 or Tier-2.
OUTPUT: a selection principle whose output is 7 without being fitted to 7.
VERIFIER: the principle must also order the neighbouring dimensions identically.
FAILURE BRANCH PAYS: a principle that only reproduces 7 is a fitting and is reported so.
WEIGHT: L4 (5). ETA: unknown. Registered only.

================================================================
AS-31 (TIER-3, registered) Stab(D), stable chamber, wall crossings — G:Register 1–3
================================================================
CLAIM: three items registered `not_run`: connectedness of Stab(D) for the bounded derived
category of the quintic; stable-chamber uniqueness for a non-trivial Calabi–Yau threefold;
global classification of wall crossings and compactified moduli topology.
INPUT: each item's own object.
OPERATION: none available.
OUTPUT: connectedness proof or a two-component counterexample; chamber uniqueness not
consuming Measurement 8.1.
VERIFIER: block the DT 2875 leak explicitly.
FAILURE BRANCH PAYS: a two-component example refutes connectedness; a uniqueness proof
resting on 2875 violates blocking clause five and is void.
WEIGHT: L4 (5). ETA: unknown. Registered only.

================================================================
AS-32 (TIER-3, registered) Decidability without enumeration — G:Register 9
================================================================
CLAIM: deciding stability in the no-enumeration unbounded case is open; `undecidable` here
means currently undecided, never algorithmically undecidable.
INPUT: the reduction construction named in G's research plan.
OPERATION: none available.
OUTPUT: a decision procedure, or a reduction to a known undecidable problem.
VERIFIER: the reduction must be checked in both directions.
FAILURE BRANCH PAYS: a one-directional reduction supports nothing and is reported as
incomplete.
WEIGHT: L4 (5). ETA: unknown. Registered only.

================================================================
AS-33 (TIER-3, registered) An isospectral pair — C:§6
================================================================
CLAIM: C does not claim an isospectral pair exists, only that no known principle prevents
one; marked `[Programmatic]`.
INPUT: the three-layer spectral invariant decomposition.
OPERATION: none available.
OUTPUT: either an explicit pair with the relevant invariants fixed, or a forbidding
principle.
VERIFIER: the pair must be non-isometric and isospectral under an independent solver.
FAILURE BRANCH PAYS: a forbidding principle refutes the volume's "no known obstruction"
wording in the strong direction; absence of either leaves the cell open.
WEIGHT: L4 (5). ETA: unknown. Registered only.
