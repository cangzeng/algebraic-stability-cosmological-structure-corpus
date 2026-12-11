# QUESTIONS.md — open items mined from the Algebraic Stability and Cosmological Structure series

Source rule: every cell below is lifted from the volume's OWN boundary, open-problem or
`not_run` registration. The volume's wording is authoritative; this file supplies
selection and tiering only. Cross-volume locators always carry the volume letter
(`A:AS-03`, `M:AS-22`, ...).

Nothing here is a claim that the surrounding paper is settled. The series states its own
claim ceilings; those ceilings are preserved. Volumes B, C, H, I, J, K, L, N, O, P and 0
carry no numbered open-problem list; where a cell comes from such a volume, its locator
names the section heading it was lifted from, and no question number is invented.

## TIER-1: receipt-shaped, attackable now

### AS-01 (0:P1) Fibonacci multiplicities, integer equality
- Source: volume 0 §8.1, Corollary 8.1 (P1).
- Currently decidable: the multiplicity of the unit object of the Fibonacci category in the n-fold tensor power is claimed to be 1 at n = 3 and 3 at n = 5, independent of the computing environment. The volume itself states the sequence for n = 1..5 as 1, 1, 2, 3, 5 and states that the genuine falsifier of "the multiplicity is constantly 3" is the value 1 at n = 3.
- Receipt: enumerate the fusion rule X ⊗ X = 1 ⊕ X by iterated integer addition, report the multiplicity sequence for n = 1..10, and compare element by element with the claimed 1 and 3. Cost bound as stated: O(n²) integer additions.
- Certificate class: Sigma (exact integer arithmetic).
- Failure branch pays: any n where the recomputed multiplicity differs from the volume's value refutes the corollary, not the rounding of it; the two "counterexample" families the volume pre-rejects (spectral radius taken without squaring; n = 2, 4 read as breaking monotonicity) must be reproduced as rejected, with the rejection reason recorded.

### AS-02 (0:P2) Stabilisation point of the numerical kernel dimension
- Source: volume 0 §8.1, Corollary 8.2 (P2).
- Currently decidable: for a given (C, ε, κ, s0) satisfying the hypotheses of Theorem 4.1, there exists s1 such that for all s ≥ s1 the numerical kernel dimension is constant; the pass criterion is numerical rank invariance over three consecutive steps; cost bound O(Nd³) in sampling depth N.
- Receipt: pick a registered (C, ε, κ, s0), compute the numerical kernel dimension over s = 1..S, report the first s1 with three consecutive equal ranks, and bracket it against the two bounds of the volume's Table 4.1. Report the value in exact rank terms, not as a floating-point spectrum plot.
- Certificate class: Sigma + L2 (exact rank; the bracket is a documented bound).
- Failure branch pays: the two cases the volume declares to invalidate the criterion — ε = 0 (infinitely many jumps, its Proposition 4.2) and the threshold falling on the limiting spectrum (its Remark 4.2) — must be exhibited as failures, not silently excluded. A run that never stabilises inside the bracket is a refutation of the corollary's existence claim for that input.

### AS-03 (A:Task-1) Net chiral number on a concrete singular link
- Source: volume A §8.2, Task 1.
- Currently decidable: the input is a specific conical singularity whose link is a known three-manifold and whose gauge bundle is a known vector bundle; the output is the integer value of the index formula at that singularity; the criterion is item-by-item comparison with an independent method (equivariant index theory or direct spectral computation).
- Receipt: one singularity, one integer, two independent routes, a comparison table with a row per term of the index formula. The volume states the difficulty is computational load, not a missing concept.
- Certificate class: Sigma (integer) + L2 (method comparison).
- Failure branch pays: two independent routes returning different integers refutes the index formula at that singularity, with both computations attached.

### AS-04 (A:Task-2) Energy curve and singularity time of the Laplacian flow
- Source: volume A §8.2, Task 2.
- Currently decidable: the input is a family of explicit initial values; the output is the energy curve over finite time together with the singularity formation time; the criterion is agreement with the short-time estimates of the volume's reference [8] on the overlap interval, plus a numerical value for the energy lower bound.
- Receipt: energy-versus-time table on the overlap interval, the estimate of [8] evaluated at the same times, and the extrapolated singularity time with its bracket. The volume states the value of the task is to distinguish "energy is monotone" from "energy converges to zero".
- Certificate class: L2 (numerical, with a stated bracket).
- Failure branch pays: disagreement with [8] on the overlap interval falsifies the numerical scheme before it says anything about the flow; a monotone energy with a positive lower bound keeps "converges to zero" unproved, which is the volume's own Boundary 2.

### AS-05 (A:Task-3) Branch count of the torsion-free moduli space
- Source: volume A §8.2, Task 3.
- Currently decidable: the input is a family of torsion-free structures on a fixed topology; the output is the local dimension and the number of branches of the family; the criterion is comparison with known deformation-theory results.
- Receipt: local dimension per branch, branch count, and the deformation-theory prediction side by side. The volume states this supplies an instance for the constancy asserted in its Appendix E.
- Certificate class: Sigma + L2.
- Failure branch pays: a branch count that varies across the family refutes constancy of branching, which is the premise the "extremal selection picks topology" route needs.

### AS-06 (E:Record C1) Fifty solution families of the balance system
- Source: volume E §2.2, Record C1 (equations (r + N)b2 = N b3 and b2 + b3 = 98, ranges r, N ∈ [1, 30], b2 and b3 positive integers).
- Currently decidable: exhaustive enumeration with counting after a divisibility test; the raw output recorded in the volume is fifty solution families.
- Receipt: independent exact-integer enumeration; report the count and the full solution list (b2, b3, r, N) as a table. Divisibility test in integers, never in floats.
- Certificate class: Sigma.
- Failure branch pays: any count other than 50 refutes the record as printed; a count of 50 with a different solution set refutes the transcription of the record, which is a separate finding and must be reported as such.

### AS-07 (E:Record C2) Provenance of the count "seventy-three"
- Source: volume E §2.2, Record C2 (same equations, five window variants: degenerate b2 = 0 admitted; r, N ∈ [1, 35]; r, N ∈ [1, 40]; r ∈ [1, 30], N ∈ [1, 73]; r ∈ [1, 73], N ∈ [1, 30]).
- Currently decidable: the counts recorded in the volume for those five variants are, in order, 50, 60, 78, 82, 96, and none of them equals 73.
- Receipt: reproduce all five counts under exact enumeration and report the five integers plus the solution lists. The volume's own conclusion — that 73 matches no natural domain of this enumeration — stands or falls with the five numbers.
- Certificate class: Sigma.
- Failure branch pays: a window variant that does return 73 reopens the provenance question in the other direction; five matching counts that differ from these five refute the record, not the arithmetic. The cell may not be merged with AS-06 into "two legal counts of the same set": the volume explicitly forbids treating 73 and 50 as two counts of one set.

### AS-08 (M:Q9.1) Exceptional character tables wired into Theorem 4.4
- Source: volume M §9.4, Question 9.1.
- Currently decidable: the task is to write the full character tables of the three exceptional preimage groups into Theorem 4.4 and recompute the library and the extrema; the mode of decision is to produce the three tables, rerun the two sectors, and compare whether the extrema move. The volume states the expected effect: the charge distribution of the exceptional types becomes denser and might demote two-point minimality to one point.
- Receipt: three character tables with rows and columns explicit; the recomputed charge library; the extrema before and after; a verdict "moved / did not move" with the two-point-to-one-point demotion reported as a named outcome.
- Certificate class: Sigma (rational character values) + L2 (table transcription).
- Failure branch pays: an extremum that moves contradicts the minimality claim as stated in the volume's Theorem 4.4 sector; a table transcribed with a wrong normalisation is a refutation of the transcription, and the volume's own F.1.1-type warning about APS conventions applies to any normalisation decision here.

### AS-09 (M:Q9.2) Existence of a one-point solution
- Source: volume M §9.4, Question 9.2.
- Currently decidable: does there exist a subgroup of order above 60 together with an irreducible self-conjugate representation whose charge equals 3, equivalently an index equal to minus six? The volume states the mode of decision is a direct search with the closed form, no new theory, over a finite search space in bounded order and bounded dimension.
- Receipt: the search table — subgroup order, representation label, charge, index — over the stated bounded domain, plus the exhaustion argument that the domain is closed.
- Certificate class: Sigma.
- Failure branch pays: a hit refutes the volume's current two-point minimum; a complete exhaustion with no hit strengthens it to a finite verified statement over that domain only — it may not be written as "no such subgroup exists".

### AS-10 (G:Measurement 8.1) The DT invariant 2875
- Source: volume G §8.5, Measurement 8.1; status `[Measured]`, marked "to be recomputed".
- Currently decidable: the degree-one Donaldson–Thomas invariant of the quintic threefold is recorded as 2875; the volume notes that the number commonly appears in algebraic geometry as the degree-one Gromov–Witten invariant of the quintic hypersurface and that labelling it as a DT invariant requires checking the DT/GW correspondence and the degree convention.
- Receipt: the DT/GW correspondence check and the degree convention, written out; the recomputed integer with the convention named.
- Certificate class: L2 (literature/protocol alignment) + Sigma (the integer, once the convention is fixed).
- Failure branch pays: if 2875 is the GW value and not the DT value under the stated convention, the label is refuted while the number survives — and per the volume's blocking clause five, 2875 may not leak into stable-chamber uniqueness either way.

### AS-11 (G:Register item 6) Replay of the original A2 classification table
- Source: volume G §8.7, register items six; §8.6 blocking clauses.
- Currently decidable: the item is registered as "to be recomputed".
- Receipt: replay of the A2 classification table from the primary source, row by row, with the primary locator per row and every disagreement marked.
- Certificate class: L2.
- Failure branch pays: any row that cannot be reproduced from the primary source is a transcription finding with coordinates; a table reproduced with different labels reopens the terminology layer, which the volume's anti-leakage clauses keep separate from the theorem layer.

### AS-12 (G:Register item 7) Sign of the phase identity
- Source: volume G §8.7, register item seven; §8.6 blocking clause three.
- Currently decidable: the item is registered as "to be recomputed"; the blocking clause states that until the sign has been independently verified, the identity's support for the codimension-one wall structure is blocked.
- Receipt: the identity recomputed with sign tracked at every step, the convention for orientation written down, and a pass/fail per step. Independent of the earlier derivation.
- Certificate class: Sigma.
- Failure branch pays: a wrong sign refutes the wall-structure support while leaving the identity's magnitude untouched — exactly the separation the blocking clause was written to enforce.

### AS-13 (G:Register item 8) Independent static check of P1
- Source: volume G §8.7, register item eight; §8.6 blocking clause four.
- Currently decidable: the item is registered as "to be recomputed"; the finite-window O(n²) bound of P1 may not leak into the global chamber conclusion of P2.
- Receipt: the static check rerun on a clean clone, with the finite window stated and the O(n²) bound recomputed; the global conclusion left explicitly untouched.
- Certificate class: Sigma.
- Failure branch pays: a bound that does not reproduce at the stated window falsifies the finite-window claim; a bound that reproduces but is then used for the global conclusion violates the blocking clause and is a reporting defect even when the arithmetic is right.

### AS-14 (H:Boundary record) Full fit of the neutrino mass matrix
- Source: volume H, the measured record on the neutrino ratio (squared mass differences about 7.4e-5 over 2.5e-3, i.e. about 0.030; the predicted value is about 2.5 times the observation and outside the usual error band). The volume states the opportunity cost explicitly: a full fit of the neutrino mass matrix was not done, so the record refutes that single ratio only, not the whole mass mechanism.
- Currently decidable: the full fit, as a registered and unperformed task.
- Receipt: the mass-matrix fit with its parameter count, the predicted-versus-observed table, and a verdict stated per ratio rather than per mechanism.
- Certificate class: L2 + numerical.
- Failure branch pays: a fit that reproduces 0.030 would narrow the refuted record to the single ratio as already stated; a fit that reproduces all ratios but one keeps the mechanism alive and the record as narrow as the volume says it is. Writing "the mass mechanism is refuted" from this record is a reportable overreach.

### AS-15 (E:Remark 9.3) The Betti census against the claim b2 ≥ 9
- Source: volume E §9.4.2, Remark 9.3, status `[Measured]`.
- Currently decidable: within the census window of currently published literature on compact G2 manifolds, explicitly constructed instances cover the integer interval b2 = 0 to 5; compact G2 manifolds with b2 = 0 include the class with b3 = 215; twisted connected sum constructions and the barely G2 series give infinitely many examples inside that interval. The volume states this directly falsifies the class-wide assertion b2 ≥ 9.
- Receipt: a census table of published (b2, b3) pairs with one row per construction and a source per row; the falsifying instance (b2 = 0, b3 = 215) checked against its primary source; the interval of realised b2 reported as an observation, not as a bound on all manifolds.
- Certificate class: L2 (census) + Sigma (the pair values).
- Failure branch pays: if the b2 = 0 instance cannot be confirmed in its primary source, the falsification of b2 ≥ 9 loses its witness and reverts to unproved; if it can, then any later use of b2 ≥ 9 as a class-wide fact is a citation beyond the boundary.

## TIER-2: theorem-level, bounded research

### AS-16 (A:Boundary-2) Long-term behaviour of the Laplacian flow
- Source: volume A §8, Boundary 2, marked `[programmatic]`.
- Status in the volume: the flow equation of Theorem 5.1 admits a solution only for short time; long-term behaviour involves singularity formation; whether every initial value converges to a torsion-free structure is stated as an open problem.
- Why it is not Tier-1: the missing ingredient is a compactness estimate, not a computation; partial results exist in the volume's reference [8], but the behaviour after singularity formation is unknown.
- Bounded attack: extend the short-time estimate past the first singularity time on a family where the singularity type is classified, and report either a compactness estimate or the exact obstruction that prevents one. The volume's own Task 2 is the numerical half of this.
- Failure branch pays: a family that provably does not converge to a torsion-free structure refutes the attractor reading outright; failing that, the cell stays open and "the attractor is necessarily torsion-free" stays forbidden.

### AS-17 (A:Boundary-3) The variational route to topology selection
- Source: volume A §8, Boundary 3.
- Status in the volume: Theorem 6.1 negates only "topology determined by structural conditions", not "topology determined by some variational principle"; the latter remains an open direction and requires new mathematical tools.
- Why it is not Tier-1: no functional is nominated in the volume, so there is nothing to evaluate yet.
- Bounded attack: nominate one functional, state its domain and its critical-point condition, and test on the volume's own examples whether the selected topology is the one observed; report the functional's failure mode if it is not.
- Failure branch pays: a functional that selects a topology other than the constructed ones falsifies that candidate, not the route; the route stays open and the volume's negation stays confined to the structural-condition class.

### AS-18 (A:Boundary-4) Conical singularities carrying gauge fields
- Source: volume A §8, Boundary 4.
- Status in the volume: the mechanism by which a conical singularity carries gauge fields (its reference [9]) is not used, because it belongs to "adding structure" rather than "deriving from structure"; to address three generations one must engage it head-on and resolve the counting conflict pointed out by ledger C2.
- Why it is not Tier-1: the obstruction is a counting conflict registered in another ledger, not a missing number.
- Bounded attack: state the counting conflict exactly as ledger C2 registers it, then check whether the singularity mechanism's count and the algebraic count are counts of the same object; report the verdict per object.
- Failure branch pays: if the two counts are counts of different objects, the conflict dissolves and the volume's "complementary routes" reading is confirmed; if they are counts of the same object, one of the two counts is wrong and the finding is a refutation with the object named.

### AS-19 (F:Proposition 8.1) Additivity under non-zero flux
- Source: volume F §8.1, Proposition 8.1, marked `[Programmatic]`.
- Status in the volume: the additivity of Theorem 5.1 and the no-rigidity conclusion drawn from it rest on the background being flux-free; with flux the volume term does not vanish, the chiral count is no longer an affine function of ρ, and the additive conclusion no longer applies. The volume also warns against the over-reading that no additive structure of any kind survives.
- Why it is not Tier-1: the corrected decomposition is not given.
- Bounded attack: write the flux-carrying chiral count as affine plus a volume term on a family with computable flux, and test additivity on that family only; report the defect term explicitly.
- Failure branch pays: a family where the defect term vanishes restores additivity beyond the flux-free class and narrows the proposition; a family where the defect term is not additive as a function of ρ refutes any hope of a naive repair.

### AS-20 (F:Conjecture A.9) A filling-independent mod-two class
- Source: volume F, Conjecture A.9.
- Status in the volume: when the filling X is replaceable, the collar is not a product, and ρ is only rational, it is unknown whether a mod-two non-trivial class independent of the filling exists; the volume states that no conclusion of the paper depends on this conjecture.
- Why it is not Tier-1: the object to be constructed does not exist yet.
- Bounded attack: construct a candidate invariant on one replaceable filling, then test independence under a second filling; report both evaluations and the difference.
- Failure branch pays: a pair of fillings giving different mod-two values refutes independence for that pair and localises the obstruction; identical values on one pair is support, not proof, and may not be written as a theorem.

### AS-21 (D:Question 9.1, Remark 9.5) Topologically enforced three generations, with an observational test
- Source: volume D §9.4, Remark 9.5 (Question 9.1), marked `[Programmatic]`; the companion Remark 9.6 registers rule R9, window W9, indicator X9 and expectation Y9 with status `not_run`.
- Status in the volume: the question is whether a class of compactifications exists whose four-dimensional effective theory has the net chiral generation number forced by a topological invariant to 3, and whose topological condition can be tested through independent cosmological or particle-physics observations. The volume states its references provide existence and structural background only, and do not constitute an answer.
- Why it is not Tier-1: both halves — the topological forcing and the observability — are unbuilt.
- Bounded attack: fix one compactification class, exhibit the invariant, and state the observational channel with its sensitivity; then check whether the invariant is actually forced or merely correlated.
- Failure branch pays: a class where the chiral number varies while the invariant is fixed refutes the forcing; a condition with no observational channel is not a test and must be reported as such, per the volume's own double-necessity wording.

### AS-22 (M:Question 9.3) Removal of the moduli assumption
- Source: volume M §9.4, Question 9.3. The volume names this "the true boundary of the framework and the hardest question".
- Status in the volume: without the flat transverse cone, allowing a general hyper-Kähler cone, the link is no longer confined to spherical space forms and the index varies continuously with the moduli; the closed form must become an integral representation over the moduli, and a measure on the moduli space must first be defined.
- Why it is not Tier-1: the required object — a measure on the moduli space — is not defined, so there is no finite computation to run.
- Bounded attack: on the lowest-dimensional hyper-Kähler cone family where the link is not a spherical space form, write the index as an integral over the moduli with an explicitly normalised measure, and check the result against the flat-cone value in the degenerate limit.
- Failure branch pays: if the degenerate limit does not reproduce the flat-cone index, the integral representation is wrong; if it does, the framework gains exactly one worked non-flat case and no more.

### AS-23 (M:Question 9.4) Flux and the failure of additivity
- Source: volume M §9.4, Question 9.4. The volume states it does not answer and only registers.
- Status in the volume: with flux the volume term does not vanish and additivity fails; the mode of decision is first to give the decomposition of the index with flux, then to test whether the monoid homomorphism still holds.
- Why it is not Tier-1: the decomposition is the missing object.
- Bounded attack: same shape as AS-19 but on M's index rather than F's chiral count, and with the monoid homomorphism tested explicitly rather than additivity alone; one family is enough for a verdict.
- Failure branch pays: a homomorphism that survives on a flux-carrying family narrows the failure claim; a defect that cannot be written as a function of the flux refutes the "volume term" reading itself.

### AS-24 (E:Proposition 9.6, item i) Complete topological classification of compact G2 manifolds
- Source: volume E §9.4.4, Proposition 9.6, first undecided item.
- Status in the volume: listed as currently undecided; the volume states that solving it requires an independent strict proof and cannot be obtained by extending the existing derivation chain.
- Why it is not Tier-1: it is a classification theorem, and no finite search exhausts it.
- Bounded attack: restrict to one Betti-number stratum and classify within it; report the stratum's boundary and what the restriction leaves open.
- Failure branch pays: a stratum with two non-homeomorphic manifolds sharing all invariants used by the framework refutes the sufficiency of those invariants on that stratum.

### AS-25 (E:Proposition 9.6, item ii) Index-theorem interpretation of the gauge–matter balance equations
- Source: volume E §9.4.4, Proposition 9.6, second undecided item; cross-referenced with E §5.3.2 and Proposition 7.3, which state that (r + N)b2 = N b3 is generated by no known index theorem and appears in none of the cited literature, and that it is therefore demoted to explicit assumption H2 with the burden of proof on the claimant.
- Status in the volume: undecided, and the equation's status is an explicit assumption rather than a derived relation.
- Why it is not Tier-1: it asks for a missing theorem, not a missing computation.
- Bounded attack: search the index-theorem literature for any theorem whose Euler-characteristic or signature form specialises to (r + N)b2 = N b3; report either the specialisation with its hypotheses or the exhaustive failure of the search with the query set named.
- Failure branch pays: a found specialisation promotes H2 to a conditional theorem and must state its hypotheses; a documented exhaustive failure keeps H2 an assumption and makes any citation of it as "standard" a literature-attribution finding.

### AS-26 (E:Proposition 9.6, item iii) Physical necessity of geometric screening quantities
- Source: volume E §9.4.4, Proposition 9.6, third undecided item.
- Status in the volume: undecided; the volume states that a breakthrough on any one of the three may change the current boundary of conclusions.
- Why it is not Tier-1: "physical necessity" has no operational criterion in the volume.
- Bounded attack: state one screening quantity, state the alternative under which it would not be necessary, and check whether the alternative is excluded by any measurement or theorem already cited.
- Failure branch pays: an alternative that is not excluded demotes "necessary" to "selected"; an alternative that is excluded gives one instance of necessity and no general claim.

### AS-27 (B:§1, delivery boundary) No known map from the algebraic 3 to the chiral net number
- Source: volume B, first chapter, the statement that between the algebraic 3 and the physical chiral net number "there is no known computable map", the two theorems having value ranges of different type, so they cannot jointly force "the universe took 3"; reinforced by B's six-clause delivery boundary, which opens by stating that the text does not claim three generations have been derived.
- Status in the volume: a stated absence, not an open problem with a number.
- Why it is not Tier-1: the map does not exist.
- Bounded attack: propose one computable map, state its domain and codomain, and test it on the volume's own worked cases; report where it is undefined.
- Failure branch pays: a map that reproduces the volume's cases on a non-trivial subset turns the absence into a candidate and must be labelled a candidate; a map defined only on the cases it was fitted to is a fitting, not a map, and must be reported as such.

### AS-28 (I:Proposition 7.2) The two "follows from entropy" propositions are not interchangeable
- Source: volume I, Proposition 7.2 and the surrounding discussion, which states that "the Einstein equation follows from the entropy–area relation" and "the information potential follows from entropy" replace an equation for the metric by the construction of a scalar function, with no known derivation between them.
- Status in the volume: the non-interchangeability is asserted; the derivation is absent.
- Why it is not Tier-1: no derivation exists to check.
- Bounded attack: attempt one direction of the derivation under the volume's own stated premises and report the exact step where it fails.
- Failure branch pays: a derivation that goes through weakens the non-interchangeability claim to "not yet derived"; a step that fails for a structural reason (type mismatch, missing curvature term) converts the absence into a named obstruction.

### AS-29 (K:§1, the dynamical claim) A criterion that would exclude paraconsistent logic
- Source: volume K, first chapter: paraconsistent logic has explicit algebraic and topological models, so "it is topologically unstable" is not a theorem but a dynamical claim for which no definition is yet available; the chapter's conclusion is "the four-valued implementation has models", not "paraconsistent logic requires four values".
- Status in the volume: the dynamics is named as the only remaining route and as undefined.
- Why it is not Tier-1: there is no definition to instantiate.
- Bounded attack: propose one definition of "dynamically unstable" that (a) is decidable on the volume's own models and (b) excludes at least one of them; report whether the exclusion is by instability or by fiat.
- Failure branch pays: a definition that excludes classical logic too refutes itself as a selector; a definition that excludes nothing leaves the volume's conclusion standing, that exclusion must rest on dynamics and the dynamics is missing.

## TIER-3: deep, registered only

### AS-30 (A:Boundary-5) Why the dimension is seven
- Source: volume A §8, Boundary 5, marked `[programmatic]`.
- Status in the volume: all theorems are stated in seven dimensions; why seven is not answered; the classification theorems cannot exclude other dimensions, because other dimensions have their own special holonomy lists.
- What a breakthrough would have to supply: a selection principle whose output is 7 without being fitted to 7, plus the exclusion of the neighbouring special-holonomy dimensions on the same principle.
- Registered only. The volume's own ordering places this third of three by advanceability, with the note that there is not even a candidate mechanism.

### AS-31 (G:Register items 1–3) Stability manifold, stable chamber, wall crossings
- Source: volume G §8.7, register items one to three: connectedness of Stab(D) for the bounded derived category of the quintic (`not_run`); uniqueness of the stable chamber for a non-trivial Calabi–Yau threefold (`not_run`); global classification of wall crossings and the compactified moduli topology (`not_run`).
- Status in the volume: all three registered `not_run`; §8.3 states the proposition on chamber uniqueness may not be written as proved or refuted.
- What a breakthrough would have to supply: a connectedness proof or a counterexample pair of components; a chamber-uniqueness proof that does not consume the DT count of Measurement 8.1 (blocking clause five forbids that leak).
- Registered only.

### AS-32 (G:Register item 9) Decidability in the no-enumeration, unbounded case
- Source: volume G §8.7, register item nine, status open, "with the reduction construction on the research plan".
- Status in the volume: open; the bounded case is handled by explicit enumeration, the unbounded case is not.
- What a breakthrough would have to supply: either a decision procedure for the unbounded case or a reduction showing the question inherits an undecidable problem; the volume itself warns that `undecidable` means "currently undecided" and may not be written as algorithmic undecidability.
- Registered only.

### AS-33 (C:§6) Existence of an isospectral pair
- Source: volume C, the discussion of the three layers of spectral invariants and the break in the chain: Weyl counting and the heat kernel are passable one layer down; isospectral pairs sit two layers down. The volume states it does not claim such a pair exists, only that no known principle prevents its existence, and marks the claim `[Programmatic]`.
- Status in the volume: an absence of an obstruction, not an existence claim.
- What a breakthrough would have to supply: either an explicit pair with the G2-relevant invariants held fixed, or a principle that forbids one.
- Registered only. Any reading of the volume as claiming existence is a citation beyond its boundary.
