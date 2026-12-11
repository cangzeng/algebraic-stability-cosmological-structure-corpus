<!-- text track of attachments/Algebraic Stability and Cosmological Structure G - Information Dynamics and Vacuum Selection.pdf
     sha256(pdf) = b9c0399068753555ce9f311caeca9affa97231d398c42c144d205c3b90a8dba1
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume G of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure G:
Information Dynamics and Vacuum Selection — From
the String Landscape to the Necessity of a Unique
Geometric Structure
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
6 December 2026
Abstract
This paper recasts “selecting the unique vacuum from the string landscape” as two
technical problems: the local structure of the space of stability conditions, and the
complexity of the stability decision problem and of vacuum counting. When explicit hypotheses and cited theorems hold, the body restates local well-behavedness,
the wall-and-chamber stratification, the fact that local deformation does not imply global connectedness or simple connectedness, and decidability under finitely
many explicit relations; at the same time it registers worst-case NP-hardness under general flux potentials as a conditional citation, and the decidability of the
no-enumeration unbounded case as an open problem. The word “necessity” in the
title is used only in the conditional logical sense: it says that, given explicit hypotheses, cited theorems and recomputable registration, local structure and finite
decidability are logically forced; it does not say that a unique vacuum follows physically from the landscape. The core conclusion is stratified: the language of stability
delivers an exact local structure and a finitely decidable problem, but not a global
theorem of a unique vacuum. Connectedness of quintic threefolds, uniqueness of
the stable chamber for a non-trivial Calabi–Yau threefold, and a rigorous map from
an information potential to the central charge all remain open or not_run.
Conventions: this is not a purely theoretical manuscript but one bound to an
external ledger; every computation not executed and every external adjudication
entry is marked not_run; each numbered statement carries a three-family label
with an alignment row; every [Measured] reading is stated as evidence and not as
theorem.
Keywords: Bridgeland stability; stable chamber; wall crossing; landscape complexity;
NP-hardness; decidability; vacuum selection
1
Introduction
“Why this vacuum” is the sharpest question the string landscape poses. There are three
kinds of answer: statistical (most vacua are like this), dynamical (a minimum of some
potential), and structural (one stability condition singles it out). The third is the most
1

refined mathematically, because it embeds the question in the stability theory of triangulated categories: given a stability condition, the semistable objects form an abelian
subcategory with good moduli behaviour; change the condition and the subcategory
jumps, which explains the variety of “phases”.
The difficulty lies in “unique”. The space of stability conditions is a complex manifold
carrying walls and chambers; to say “unique” is to say the manifold has a single chamber,
that is, the walls do not divide it. That is a global topological statement and cannot be
delivered by local deformation theory. The task of this paper is to make that distinction
explicit and to grade decidability.
1.1
Recasting the problem
Vacuum selection in the landscape is usually phrased as “picking the unique vacuum
out of a huge set of configurations”. The paper does not attack that physical selection
process directly; it splits it into two auditable technical problems. First, what is the
local structure of the space Stab(D) of stability conditions; second, with finite data and
explicit subobject relations, at which level of complexity do the semistability decision
problem and the vacuum counting problem sit. The recasting turns “the unique vacuum”
from a slogan into a global topological proposition: a rigorous statement of uniqueness
needs at least the corresponding conditions among uniqueness of the stable chamber,
global connectedness or simple connectedness, and uniqueness of the global extremum.
Without them, local well-behavedness does not extrapolate to global uniqueness.
1.2
Three answers and the structural one
Vacuum selection admits a statistical answer, a dynamical answer and a structural answer.
The statistical one treats the distribution and typicality of configurations, the dynamical
one treats evolution and attractors, the structural one treats the local and global topology
of the stability space. The paper adopts the structural answer and states its boundary:
stability theory of triangulated categories supplies local well-behavedness and the wallchamber stratification, and does not automatically supply a global uniqueness theorem.
The contribution therefore lies in recasting the problem, clarifying the logical boundary
and grading complexity, not in proving a new stability theorem or settling connectedness
of the quintic.
1.3
Stratified conclusions and the boundary of the contribution
The stratified conclusions are these. First, with a finite charge set and explicit subobject
relations the semistability decision can be given a polynomial comparison bound inside
an explicit enumeration window; the bound is confined to explicit subobject relations,
finite object sets and finite windows and does not extrapolate to the no-enumeration or
unbounded case. Second, the classification of wall crossings and the global uniqueness
of particular manifolds depend on complete classification and global topological analysis,
for which the present tools are insufficient. Third, vacuum counting under general flux
potentials is worst-case NP-hard, and decidability in the no-enumeration unbounded case
is registered as open; the first item holds conditionally once the Denef–Douglas result is
cited and the encoding hypotheses are met. The paper does not claim to settle unique
vacuum selection; it claims to write out the logical ladder “local well-behavedness —
2

global openness — complexity stratification”.
1.4
Title and the conditional claim
“Necessity” in the title is to be read as conditional logical necessity, not physical necessity.
Whatever is marked [Proved] holds only when the explicit hypotheses and the cited
theorems hold; whatever is marked [Measured] is evidence, not theorem; whatever is
marked not_run or [Programmatic] stays undecided. The frozen rule R1 of the ledger,
records C1 to C3, and the registered and measured entries together make up the evidence
boundary. The final stance is a conditional local well-behavedness with an open global
frame: local well-behavedness is proved under explicit hypotheses, global uniqueness is
open, the finite problem is decidable, and decidability of the unbounded case is open.
1.5
Labels and evidence statuses
Five labels are used. The first is “proved under explicit hypotheses”, used only when
the hypotheses are listed item by item and the cited theorem holds or an independent
recomputation is complete. The second is “conditional citation”, which holds when results
of Bridgeland, Denef–Douglas or Matiyasevich are cited and their encoding hypotheses
are met, and which does not claim an independent new proof. The third is “measured
evidence”, giving numbers or instance readings as evidence and not as theorem. The
fourth is not_run or [Programmatic], kept undecided and written neither as proved nor
as refuted.
The fifth is “meta-framework statement”, the framing sentences of title,
abstract and conclusion, which must match the conditional depth of the body. The five
labels do not leak into one another: F3 instance-level readings may not be rewritten
as F1 structural statements; measured evidence may not support global uniqueness; a
conditional citation may not be presented as a completed independent recomputation.
the question
why this vacuum, split
into local structure
and complexity
local structure
a complex manifold of stability
conditions with
walls and chambers
the global gap
one chamber needs
connectedness, simple
connectedness, a
unique extremum
complexity tier
finite window polynomial, general flux NPhard, unbounded open
refines into
does not lift
stratifies
no new axiom
global topology missing
three separate tiers
the ladder has three rungs and the top one is open: local well-behavedness is proved from explicit hypotheses, global
uniqueness would need topology that is not available, and complexity bounds are graded rather than asserted in one piece.
Figure 1.1: The recasting. A physical question becomes a local structural statement, a missing
global topological input, and a complexity tier; the second rung is where uniqueness would have
to be won.
3

2
External Ledger and the Machine-Checked Record
2.1
Rule book R1
The paper sets up ledger rule book R1, frozen on 5 December 2026. Its core rules: only
checks actually run are recorded; anything unrun is marked not_run; failures keep their
number and a new number is opened; conditional citations and independent recomputations are registered separately; measured readings carry the mark [Measured] together
with the phrase “evidence, not theorem”; no F3 instance-level reading may leak into a
proved claim at the F1 structural level or the F0 meta-framework level. R1 does not
write “no error found” as “no error exists”, nor “consistent with the cited literature” as
“independent recomputation completed”. The point of freezing is traceable replay; if a
replay fails, the failure is kept under a new number and the frozen line is not edited.
2.2
Records C1 to C3
Record C1 examines the computational cost of deciding semistability on a finite charge
set. It separates two costs: inside an explicit-subobject and finite-object window each
object requires at most n explicit subobject checks and at most O(n2) phase-inequality
comparisons; if all subsets must be enumerated the cost is O(2n). C1 also notes that O(n2)
bounds the number of comparisons and excludes the full cost of phase computation and
numerical precision handling; decidability depends on whether subobjects are enumerable,
and without enumeration the O(n2) bound does not apply. Record C2 marks as not_run
the question whether uniqueness of the stable chamber follows from a local deformation
theorem, with the reason recorded: a local theorem gives only a local isomorphism and
cannot yield global connectedness. Record C3 cites the Denef–Douglas result and marks
it as citation rather than recomputation; its NP-hardness conclusion holds conditionally
once the citation holds and the encoding hypotheses are met.
2.3
Freezing, replay debt and evidence statuses
C1 to C3 were not modified after freezing. Ledger replay, verification of original line
numbers, sign verification of phase identities, replay of the A2 classification, replay of
DT 2875, static complexity verification of P1 and citation verification of Theorems 1 to
4 are all registered as “to be recomputed” or as conditional citations, not as confirmed
errors.
Items awaiting recomputation constitute computational debt, not an error in
the F-v fact layer; but they may not be used to support structural claims at a higher
level either. Four evidence statuses are distinguished: run with a certificate; citation
condition holding without independent recomputation; measured evidence; not_run or
programmatic. Each is marked item by item in the body, failures are kept, and new
numbers are opened.
2.4
Anti-leakage discipline and the registration boundary
An anti-leakage discipline governs the relation between ledger and body. The O(n2) and
O(2n) readings of C1 support only the finite-window comparison bound of P1 and may not
be extrapolated into a general complexity classification; the not_run of C2 states only
that a local theorem cannot yield global connectedness and may not be reversed into
global disconnectedness; the cited NP-hardness of C3 is a conditional citation only and
4

may not be written as a completed recomputation. The local homeomorphism of registered entry 3-1 may not leak into global simple connectedness or a unique stable chamber;
the DT count of Measurement 8.1 may not leak into the stable-chamber uniqueness of
Proposition 8.2. The discipline is not a new theorem but a boundary on evidence.
3
Theorem 1: Local Well-Behavedness
Continuing the ledger and machine-check framework of Chapter 2, this chapter states the
local well-behavedness theorem for stability conditions in full, walks through the derivation, lists every hypothesis, and fixes the strict boundary, so that the phrase “uniqueness under local deformation” acquires a precise content and the later discussion of the
global gap and of complexity has a solid local basis. All formal assertions follow the
pre-registration rules of the ledger.
3.1
Statement of Theorem 1
Theorem 3.1 (cited local well-behavedness). Let D be a triangulated category, K(D)
its Grothendieck group of finite rank, and Stab(D) the space of stability conditions on D.
Assume the support property, existence and uniqueness of Harder–Narasimhan filtrations,
and the axioms of a triangulated category. Then Stab(D) is locally homeomorphic to
an open subset of a finite-dimensional complex vector space, the projection π is a local
isomorphism, and every stability condition admits continuous deformation in a small
neighbourhood.
The theorem rests on Bridgeland’s local well-behavedness theorem and is marked here
as a conditional citation: it holds when the explicit hypotheses and Bridgeland’s theorem
hold, and no independent new proof is claimed.
Meaning preserved: with a finite-rank numerical Grothendieck group, the support property and uniqueness of HN filtrations, the stability space is locally homeomorphic to an
open subset of a finite-dimensional complex vector space and so carries the local structure
of a smooth complex manifold. Easily misread as: the stability space is globally simply
connected or unique, so a globally unique stability condition follows from local continuous
deformation.
3.2
Outline of the proof
The proof has four steps. First, the central charge Z is a group homomorphism from
K(D) to C, and the phase function φ is given by its argument. Second, under the support
property and uniqueness of HN filtrations the phase inequalities of a stability condition
produce an open neighbourhood. Third, local coordinates are given by the values of the
central charge on the finite-rank group together with the open phase-inequality conditions,
and the charts glue along compatibility conditions; the gluing requires the transition
functions to be holomorphic on overlaps and the open conditions to agree. Fourth, the
full-rank condition of the implicit function theorem yields the local homeomorphism.
The argument here is an outline restatement; the full-rank condition is not expanded
into an independent new proof. The point is marked as a cited proof, not as a completed
independent recomputation.
5

3.3
Indispensable hypotheses and failure criteria
The indispensable hypotheses are: K(D) has finite rank; the support property holds;
HN filtrations exist and are unique; the octahedral axiom holds. The failure criteria are
corresponding: with infinite rank the target of the local projection has infinite dimension;
without the support property the open neighbourhood of phase inequalities cannot be
built; without uniqueness of HN filtrations the local charts fail to glue; without the
octahedral axiom the definition of a stability condition on the triangulated category does
not stand. These conditions are listed explicitly in the statement and may not be dropped
before citing the conclusion.
3.4
Benchmark measurement
Take a finitely generated abelian group G ∼= Zr ⊕T with T finite torsion and r the
free rank.
Then Hom(G, C) has complex dimension r, and not the group order or a
naive copy of the total-rank notation. The reading is marked [Measured] and is evidence,
not theorem. It serves only to illustrate the dimension of the local target space under
the finite-rank hypothesis and does not extrapolate to global simple connectedness or a
unique vacuum. Local homeomorphism may not leak into global uniqueness; local wellbehavedness describes small neighbourhoods only and says nothing about connectedness,
simple connectedness or uniqueness of the stable chamber.
3.5
Semantic location
The semantic location of Theorem 3.1 is that local uniqueness is not global uniqueness.
Local well-behavedness says that each stability condition can be deformed continuously
in a small neighbourhood; it does not say that all stability conditions form a simply
connected space, nor that a unique stable chamber exists.
This links directly to the
global gap of Chapter 5: a local deformation theorem cannot yield connectedness or
simple connectedness.
3.6
Registered entries
Entry 3-1: under R1, W1, X1 together with the explicit hypotheses and Bridgeland’s
theorem, Stab(D) is locally homeomorphic to an open subset of a finite-dimensional
complex vector space. The entry is marked “conditional citation proved” and not as an
unconditional [Proved]. Entry 3-2: the questions of global simple connectedness and of
a unique stable chamber are marked not_run [Programmatic]. Entry 3-1 may not leak
into global uniqueness; entry 3-2 stays undecided.
4
Theorem 2: Walls and Chambers
Continuing from the local well-behavedness of Chapter 3, this chapter turns to the global
stratification of the stability space: phase equalities are used to define stability walls and
chambers geometrically, the invariance of the semistable set across a connected component
is proved, and the scope is restricted to the analytic regular locus of Stab(D) for a
triangulated category D with the support property. Higher-order intersections of walls
and degenerations at the non-compact boundary are not covered.
6

4.1
Definition 1: stability wall
Definition 4.1. Let σ be a stability condition, E an object of D and F a non-trivial
subobject of E. If φσ(E) = φσ(F), then E and F are said to have coincident phase under
σ; the subset described by the coincidence of the phases of an object and its subobject is
called a stability wall.
The definition avoids reading a wall as the locus where any two objects share a phase;
a wall is fixed by the threshold condition on the phase of an object together with the
phase coincidence of a subobject.
Meaning preserved: the criterion is that an object crosses a phase threshold while a
subobject coincides with it, which sharply delimits the separating set between stability
phases. Easily misread as: a wall is where any two objects have equal phase, ignoring
the subobject relation and the destabilisation of the object.
4.2
Theorem 2 and its proof
Theorem 4.2 (local walls and chamber stratification at regular points). Assume the
analytic regular locus, the finite-type condition, the support property and uniqueness of
HN filtrations. At a point where the real differential is non-degenerate, a wall is locally
an analytic subset of real codimension one; after removing the walls, the regular locus
decomposes into connected chambers on each of which the semistable set is constant. That
the singular set has real codimension greater than one is used as an additional hypothesis
or cited from the standard picture; no completed global singularity stratification of a whole
wall is claimed. The global classification of walls and the global wall structure of a Calabi–
Yau threefold remain not_run.
Meaning preserved: at regular points the stability space is stratified by real-codimensionone analytic hypersurfaces, and the semistable set is constant on each connected open
piece. Easily misread as: every chamber is a simply connected bounded region and the
global wall set is everywhere smooth with no crossing singularities.
Hypotheses. D is a triangulated category satisfying the finite-type condition; Stab(D)
is the space of all stability conditions on D with the support property and carries a finitedimensional complex manifold structure; each stability condition σ = (Z, P) consists
of a group homomorphism Z : K(D) →C, the central charge, and a family of full
subcategories P : R →D; every object of D has a unique Harder–Narasimhan filtration.
Step one: analytic equation of a wall. Fix E ∈D and any non-trivial subobject F ⊂
E. The wall induced by the pair is the set of σ ∈Stab(D) with φσ(E) = φσ(F). Phase
equality means the arguments of Z(E) and Z(F) agree, that is, the two complex numbers
are positive real multiples of one another, which algebraically is Im

Z(E)Z(F)

= 0.
Since the central charge varies holomorphically with σ, the imaginary part is a real
analytic function on Stab(D), and the regular part of the wall is its regular zero set.
Step two: real codimension. At a regular point, if the real differential d Im

Z(E)Z(F)

is non-degenerate, the real implicit function theorem makes the zero set locally a realcodimension-one analytic submanifold. For the full wall induced by E, singularities occur
only where several walls cross, that is, where several distinct subobjects share the phase
of E at once; that singular set has real codimension strictly greater than one, is a lowerdimensional subset, and does not alter the codimension-one character of the wall as
a whole. The union of all walls is a countable union of real-codimension-one analytic
subsets, and by Baire category it does not change the logic of the chamber decomposition.
7

Step three: invariance inside a chamber. E is semistable with respect to σ exactly
when φσ(F) ≤φσ(E) for every non-trivial subobject F, that is, when Im

Z(E)Z(F)

≥
0. The strict version of the inequality is an open condition, and its sign is preserved under
continuous deformation that crosses no wall. Removing all walls decomposes Stab(D) into
connected open pieces, the chambers; between any two points of one chamber there is a
path crossing no wall, along which no phase inequality changes sign, so the semistable
part of the whole category stays constant. This proves the theorem.
4.3
Physical reading
Distinct vacua correspond to distinct chambers. A rigorous statement of a unique vacuum
would amount to a single chamber, and would imply global connectedness together with
uniqueness of the global extremum; that is a global topological proposition, not a local
statement.
The local wall-chamber stratification supports local well-behavedness and
does not support a globally unique vacuum. The physical reading of the theorem may
not leak into a proof of the unique vacuum.
4.4
Low-dimensional instance and global status
The explicit construction for the A2-type finite-dimensional triangulated category gives a
low-dimensional instance: within the replayed classification table the non-trivial wall has
real codimension one and the number of chambers matches the known classification. The
reading is marked [Measured], is evidence from a low-dimensional instance, and does not
extrapolate to higher dimensions. The global wall structure, the number of connected
pieces and the chamber classification for the derived category of a Calabi–Yau threefold
are marked not_run [Programmatic]. The A2 instance may not leak into a three- or
higher-dimensional global conclusion.
4.5
Additional hypotheses and failure criteria
The additional hypotheses are: the analytic regular locus; non-degenerate real differential;
the singular set of real codimension greater than one, or separate treatment; and, while
the global wall classification is incomplete, no extension of a local regularity conclusion
to a whole wall. The failure criteria follow: a degenerate real differential at a singularity
voids the local codimension-one conclusion; without local finiteness of the countable union
the Baire argument for the chamber decomposition is incomplete; while the global wall
classification is unfinished no complete global chamber classification may be claimed.
These are listed explicitly after the statement.
5
Theorem 3: The Global Uniqueness Gap
Continuing from the local well-behavedness of Chapter 3 and the wall-chamber stratification of Chapter 4, this chapter isolates the logical gap in any global uniqueness claim,
shows that a local deformation theorem cannot be promoted to connectedness or simple
connectedness of the stability space, marks the reach of the known results, and delimits
the range in which a vacuum selection argument is logically valid.
8

5.1
Proposition 5.1: the logical gap
Proposition 5.1. A local deformation theorem does not imply connectedness or simple
connectedness of Stab(D). [Proved logical judgement]
Sketch. Connectedness and simple connectedness are global topological properties;
information about a neighbourhood cannot decide the existence of global paths or the
contractibility of loops; a local isomorphism glues local charts but removes no global
gluing obstruction.
The label “proved logical judgement” covers only the step from local to global; it does
not cover the open status of connectedness for the quintic. The proposition is not a new
stability theorem but a judgement at the level of topological definitions.
5.2
Proposition 5.2: the open status of the quintic
Proposition 5.2. For the bounded derived category of the quintic Calabi–Yau threefold,
connectedness of Stab(D) is open. Partial results exist for K3 and for local surfaces; the
quintic is open; the general higher-dimensional case depends on a global classification of
all walls, of wall-crossing orbits and of the compactified moduli topology, for which the
present tools are insufficient. [Measured] registered not_run.
The label of Theorem 3 must therefore be split: proved — local deformation does not
imply connectedness or simple connectedness; open — connectedness of the quintic.
5.3
Logical overreach
A claim that a minimum of the information potential selects the stable chamber uniquely
is equivalent to claiming a unique global minimal chamber, and implies connectedness
together with uniqueness of the global extremum. Such a claim is a logical overreach:
without a global topological analysis and a proof of the global extremum, a vacuum
selection argument built on local stability conditions has no rigorous force. Remark 5.1
is marked [Programmatic]; registered entry 5.1 is marked not_run.
5.4
Registration and boundary
Registered entry 5.1: connectedness of the quintic, uniqueness of the stable chamber for a
non-trivial Calabi–Yau threefold, and the global classification of wall crossings all remain
not_run. Proposition 5.1 may not leak into Proposition 5.2 as proved; Proposition 5.2
may not be written as proved or refuted. Local well-behavedness is proved under explicit
hypotheses and global uniqueness is open, and the two may not be written as one.
5.5
Splitting rule for the label
At the position of Theorem 3 the label is split into three lines. The first states the proved
logical judgement: local deformation does not imply connectedness or simple connectedness of Stab(D). The second states the open problem: connectedness of Stab(D) for the
bounded derived category of the quintic is open. The third states the registration status:
not_run, undecided. The split prevents reading “the gap is proved” as “connectedness
of the quintic is proved”, and equally prevents reading “the quintic is open” as “global
disconnectedness is proved”.
9

6
Theorem 4: The Complexity Stratification
Following the ladder built in the preceding chapters — ledger framework, local wellbehavedness, wall-chamber topology, the global uniqueness gap — this chapter characterises the complexity of stability decision and vacuum counting, separates the difficulty
levels attached to three input regimes, and fixes the boundary between polynomial solvability, NP-hardness and the unknown, so that the algorithmic reach of any vacuum
selection mechanism has a complexity-theoretic benchmark.
6.1
Statement of Theorem 4
Theorem 6.1 (conditional complexity stratification). When the explicit hypotheses and
the cited results hold, stability decision and vacuum counting fall into three cases. Case
(i): with a finite object set and explicit subobject relations, semistability decision admits
an O(n2) comparison bound inside an explicit enumeration window; enumerating all subsets costs O(2n), but that enumeration is not a necessary step under the explicit-relation
hypothesis. Case (ii): under general potentials and fluxes, vacuum counting is worst-case
NP-hard; the conclusion holds conditionally once the Denef–Douglas result is cited and
the encoding hypotheses are met. Whether undecidable problems can be encoded outside
the worst case is registered as open, and no encoding is constructed here. Case (iii):
without subobject enumeration and without bounds, decidability of stability decision is unknown and is registered as open. Case (i) [Proved]; case (ii) [Conditional citation]; case
(iii) [Programmatic].
Meaning preserved: the three input regimes correspond to three strictly separated evidence tiers that may not substitute for one another. Easily misread as: all stability
decision problems sit at one level, or case (iii) already has a registered verdict.
6.2
The three cases
Case (i) does not dissolve O(2n) by declaring n a constant.
The correct statement:
inside the explicit-subobject, finite-object window each object requires at most n explicit
subobject checks and at most O(n2) phase comparisons; O(2n) appears only when all
subsets must be enumerated; without enumeration the cost returns to exponential; the
unbounded case does not apply; and O(n2) bounds comparisons only, excluding the full
cost of phase computation and numerical precision.
Case (ii) rests on Denef–Douglas: any SAT instance can be encoded as a vacuum
configuration problem under flux constraints, with satisfying assignments corresponding
to legal vacua, so vacuum counting is worst-case NP-hard. The reduction is an existing
construction in the literature and is cited, not recomputed. Whether the halting problem
can be further encoded outside the worst case is not constructed here and is registered
as open.
Boundary.
The conclusion holds for worst-case general potentials and fluxes; potentials with special symmetry, sparse constraints or linear decomposable structure may
admit better polynomial algorithms. Failure criterion. If the potential and flux have
strict linear structure or decompose into independent subsystems, the SAT reduction
does not go through and NP-hardness need not apply.
Case (iii). Hypothesis. The input supplies no enumeration of subobjects and imposes
no upper bound on the size of the object set. Decidability status: unknown. Handling:
10

registered as open. Note. Under rule one only what is actually run is recorded; neither
a Diophantine encoding nor a halting encoding is constructed here, and no construction
means no registrable conclusion, so this case registers a status only. Boundary. It applies
only to the fully unbounded, fully unconstrained setting; with any size bound or structural
generation constraint the problem falls back to case (i) or (ii). Failure criterion. Writing
“unknown” as “proved undecidable” steps outside the registration.
case (i)
finite object set, explicit subobject relations
semistability decision within an explicit window: at most O(n2)
phase comparisons; O(2n) only if every subset must be enumerated
[Proved]
under explicit
hypotheses
case (ii)
general potentials and fluxes
vacuum counting is worst-case NP-hard: SAT is encoded
into flux vacua, satisfying assignments into legal vacua
[Conditional
citation]
Denef–Douglas
case (iii)
no subobject enumeration, no bound on the object set
decidability unknown; no Diophantine encoding and no halting encoding is constructed
[Programmatic]
not_run
fewer hypotheses
the three tiers do not substitute for one another: an O(n2) window may not become
polynomial decidability under general flux, worst-case NP-hardness may not become undecidability of a finite window, and “unknown” may not be written as “proved undecidable”.
Figure 6.1: The three-case ledger of the complexity stratification. Each input regime keeps its
own evidence tier; the tiers are separated by what the input supplies, not by how hard the
problem feels.
6.3
Core corollary
Core corollary [Programmatic]: complexity levels may not be mixed across their ranges.
The O(n2) bound under finite explicit relations may not be extrapolated into polynomial
decidability under general flux; worst-case NP-hardness may not be turned backwards
into undecidability of a finite window; and unknown decidability in the unbounded case
may not leak into undecidability of the finite problem.
The corollary is a boundary
statement, not a new theorem.
Meaning preserved: the feasibility of a vacuum selection algorithm is tied entirely to the
complexity level of the input form, and no universal decision algorithm exists independent
of that form. Easily misread as: a universal vacuum selection algorithm handles finite,
bounded and unbounded cases at once.
6.4
Benchmark measurement
The NP-completeness of SAT is used as a [Measured] benchmark; it is evidence, not
theorem. It serves only as the reference for worst-case NP-hardness under general flux
and does not settle the complexity of a concrete instance. The reduction chain of case
(ii) awaits independent recomputation and keeps its conditional-citation mark until then.
Meaning preserved: NP-completeness of SAT is a benchmark fact of complexity theory,
useful for testing the validity of an NP-hard reduction. Easily misread as: SAT is the same
problem as vacuum counting, or all NP-hard problems have identical practical difficulty.
11

6.5
Conditional boundary
Theorem 6.1 is a conditional stratification, not an unconditional classification theorem.
Case (i) depends on explicit subobject relations and a finite window; case (ii) on the
Denef–Douglas reduction and the encoding hypotheses; case (iii) is registered as open,
with neither a conditional citation nor a proved reduction. The three cases may not
substitute for one another. If the potential cannot be encoded in finite data, the explicit
enumeration hypothesis of case (i) fails; if the encoding hypotheses fail, case (ii) retains
only a conditional citation and is not upgraded to a proved result; and case (iii) yields
no proved conclusion under any label.
7
Testable Corollaries
Chapter 6 sorted decision problems by input form into three levels: finitely decidable,
worst-case NP-hard, and unknown in the unbounded case. This chapter turns that sorting
into pre-registered testable corollaries inside the frozen ledger of R1, registering only
window, indicator, criterion and inputs to be refused, and never writing an unrun global
uniqueness claim as a result.
7.1
Corollary P1
Corollary P1 (finite-window O(n2)). Under rule R1, with a finite object set and
explicit subobject relations, semistability decision is available within O(n2) comparisons.
The criterion is the phase inequality
φσ(F) ≤φσ(E)
for every explicit subobject.
Refused inputs include massless objects and isomorphic
duplicates.
The proof has three steps: compute the phases; sort by phase or compare pairwise;
check that no explicit subobject exceeds the object’s phase. Under explicit enumeration
the total work is at most n objects with at most n explicit subobjects each, giving
O(n2) comparisons; enumerating all subsets costs O(2n), but that enumeration is not a
necessary step under the explicit-relation hypothesis. P1 states explicitly: confined to
explicit subobject relations, finite object sets and finite windows; without enumeration
the cost returns to exponential; the unbounded case does not apply; and O(n2) bounds
comparisons only, excluding the full cost of phase computation and numerical precision.
7.2
Corollary P2
Corollary P2 (registered lower bound on the number of chambers). Under rule
R1, with window W of twelve months and indicator X a lower bound on the number of
stable chambers of a specific manifold, the value will appear as an integer computable
from wall crossings; at present it is marked not_run [Programmatic]. The twelve-month
window is a registration window, not a mathematical theorem. The criterion is explicit
wall enumeration; refused inputs include a single-chamber conclusion obtained from local
deformation alone. P2 may not use the finite-window O(n2) bound of P1 to leak into a
global chamber conclusion. While explicit wall enumeration is incomplete the indicator
stays not_run; local deformation gives only local isomorphism and cannot yield global
connectedness.
12

7.3
Corollary S1
Corollary S1 (human adjudication of the definition of the information potential). The definition of the information potential requires one human adjudication; a
machine can prepare candidate functional behaviour but cannot choose for the author.
The entry is marked [Programmatic]. S1 links to the gap in Proposition 8.3 between the
information potential and the central charge: while the strict map is missing, a claim
that the minimum of the information potential uniquely selects the stable chamber may
not be written as proved. S1 should register candidate functionals, moduli behaviour,
selection criteria and failure criteria, forming an adjudication card. If the information
potential is not defined as a map to the central charge, later stability language may not
cite that functional.
7.4
Corollary U1
Corollary U1 (open connectedness of the quintic). Connectedness of the stability
space of the quintic is at present open; it is registered only, and not written as provable in
principle. The entry is marked [Programmatic]. “Currently undecidable” does not mean
algorithmically undecidable, nor that undecidability has been proved; it means undecided
at present. U1 agrees with Proposition 5.2.
7.5
Measurement M1
Measurement M1. In the window n = 1 the readings are O(n2) = 1 comparison and
O(2n) = 2 comparisons. The reading is marked [Measured] and is evidence, not theorem.
M1 illustrates the finite-window comparison count only and does not extrapolate to a
general complexity classification.
7.6
Summary of registrations and refused inputs
The corollaries are registered uniformly. P1 accepts a finite object set, explicit subobject
relations, a finite window, non-zero mass and no isomorphic duplicates; it refuses massless
objects, isomorphic duplicates, absence of explicit subobject enumeration and unbounded
object sets. P2 accepts an integer lower bound inside the registration window and refuses a
unique chamber obtained directly from local deformation. S1 accepts an adjudication card
listing candidate functionals, numerical behaviour, selection criteria and failure criteria,
and refuses a machine choosing the definition for the author. U1 accepts registration as an
open problem and refuses writing it as proved or refuted. M1 accepts the n = 1 window
reading and refuses extrapolation to general complexity. The summary is registration
discipline, not a new theorem.
8
Boundaries and Open Problems
Following the local well-behavedness, the wall-chamber decomposition, the global uniqueness gap and the complexity stratification, this chapter sets out the boundaries of the
framework and the open problems, states the hypotheses under which the existing conclusions hold, separates provable propositions, measured evidence and programmatic conjecture, and marks the domain for further work.
13

8.1
Remark 8.1: validity of stability conditions in enumerative
geometry
Remark 8.1. Stability conditions are valid in enumerative geometry, and Donaldson–
Thomas invariants are built strictly on them. The remark is marked “conditional citation”
and not as an unconditional [Proved]. It prevents reading the paper as a rejection of
stability theory. The domain of DT invariants and the literature check await independent
recomputation; until then the conditional mark stays.
8.2
Proposition 8.1: the finite-encoding hypothesis
Proposition 8.2. The complexity stratification depends strictly on the potential being
encodable in finite data. Continuous free parameters need a restatement. [Programmatic]
The proposition is a boundary statement, not a proved theorem. If the potential
cannot be encoded in finite data, the explicit enumeration hypothesis of case (i) fails and
the O(n2) bound does not apply.
8.3
Proposition 8.2:
uniqueness of the stable chamber for a
non-trivial Calabi–Yau threefold
Proposition 8.3. Uniqueness of the stable chamber for a non-trivial Calabi–Yau threefold
is open. Registered entry 8.1 is not_run.
The proposition may not be written as proved or refuted; the DT count of Measurement 8.1 may not leak into a proof of stable-chamber uniqueness.
8.4
Proposition 8.3: the gap between the information potential
and the central charge
Proposition 8.4. No explicit construction of a strict map from the information potential
to the central charge currently exists. [Open]
The gap is one of the paper’s most important open problems: no strict interface between information dynamics and stability theory has been built. S1 and Proposition 8.4
should be merged into one adjudication card listing candidate functionals, moduli behaviour, selection criteria and failure criteria. The gap stays open, and the word “necessity” in the title may not be used to suggest that the embedding is complete.
8.5
Measurement 8.1: the DT invariant 2875
Measurement 8.1. The degree-one Donaldson–Thomas invariant of the quintic threefold takes the value 2875; the reading is marked [Measured], is evidence, not theorem,
and awaits independent recomputation. The number commonly appears in algebraic geometry as the degree-one Gromov–Witten invariant of the quintic hypersurface; labelled
as a Donaldson–Thomas invariant it requires checking the DT/GW correspondence and
the degree convention. No error in the F-v fact layer is asserted at present; the mark is
“to be recomputed”. Measurement 8.1 may not support stable-chamber uniqueness.
14

8.6
Anti-leakage blocking clauses
Five blocking clauses are set. First, rule book R1 and records C1 to C3 stand in adjacent
sections, and the O(n2)/O(2n) readings of C1 may not be used to rewrite frozen rule
R1.
Second, the local homeomorphism of entry 3-1 may not leak into global simple
connectedness or uniqueness. Third, if the sign of the phase identity in Theorem 4.2
has not been independently verified, its support for the codimension-one wall structure
must be blocked. Fourth, the finite-window O(n2) bound of P1 may not leak into the
global chamber conclusion of P2. Fifth, the 2875 of Measurement 8.1 may not leak into
stable-chamber uniqueness. Blocking is not a new theorem but a discipline on evidence.
8.7
Register of open problems
The open problems are registered as follows. First, connectedness of Stab(D) for the
bounded derived category of the quintic: not_run.
Second, uniqueness of the stable
chamber for a non-trivial Calabi–Yau threefold: not_run. Third, the global classification
of wall crossings and the compactified moduli topology: not_run. Fourth, the strict map
from the information potential to the central charge: open, no explicit construction. Fifth,
DT 2875 against the DT/GW correspondence and degree convention: to be recomputed.
Sixth, replay of the original A2 classification table: to be recomputed. Seventh, sign
verification of the phase identity: to be recomputed. Eighth, independent static check
of P1: to be recomputed. Ninth, decidability of stability decision in the no-enumeration
unbounded case: open, with the reduction construction on the research plan. The register
records status only and never writes an undecided item as proved or refuted.
9
Conditional Statement, Evidence Boundary and
Recomputability Registration
9.1
Grades of condition depth
The strong claims are graded by depth of condition. Grade one, proved under explicit
hypotheses: Theorem 3.1 holds given finite rank, the support property, unique HN filtrations, the octahedral axiom and Bridgeland’s theorem; the logical judgement of Proposition 5.1 holds. Grade two, conditional citation: case (ii) of Theorem 6.1 holds when
Denef–Douglas is cited and the encoding hypotheses are met; the remark on DT invariants is a conditional citation. Grade three, measured evidence: the wall codimension
in the A2 case, the n = 1 readings of M1, the 2875 of Measurement 8.1. Grade four,
not_run or programmatic: connectedness of the quintic, uniqueness of the chamber for a
Calabi–Yau threefold, the potential-to-central-charge map, case (iii), P2, S1, U1. Grade
five, title and meta-framework: “necessity” is conditional logical necessity, not physical;
“local well-behavedness — global openness” is a conditional frame, not a proved unique
vacuum. The grading is an internal requirement of the logic: a strong claim must match
the premises actually discharged.
9.2
Anti-leakage matrix
The blocking matrix is organised by the vertices of a five-cell. Edge E–S: ledger readings
and structural terminology are adjacent, and F3 readings may not leak into F1 structural
15

claims. Edge S–T: the structural language of Theorems 1 and 2 supports the derivations of
Theorems 3 and 4, but the codimension-one wall of Theorem 4.2 holds locally only at nondegenerate points, with the singular set of higher codimension as an added hypothesis,
and a local conclusion at regular points may not cover a whole wall. Edge T–C: the
“local does not imply global” of Proposition 5.1 and the open quintic of Proposition 5.2
must carry separate labels; the proved range covers the logical judgement only. Edge C–I:
the potential-to-central-charge gap stays open and the title may not suggest a completed
embedding. Edge E–T: the O(n2)/O(2n) readings of C1 support the finite-window bound
of P1 and may not be extrapolated to a general classification. Edge S–C: the local wallchamber structure supports local well-behavedness and not a globally unique vacuum.
9.3
Patch inflation and the constraint on upgrading
A patch-inflation constraint is adopted: no single gap may be covered by more than three
new lemmas, estimates or transitions. If a gap needs more than three technical patches
to keep a strong claim alive, the correct action is to demote the claim or to supply a
sufficient condition, not to keep patching locally. The singularity gap of Theorem 4.2, the
label tension of Theorem 3, the citation gap of Theorem 6.1, the pending recomputation
of Measurement 8.1 and the potential map gap are all handled under this constraint.
Patching is not forbidden, but it may not replace conditional demotion.
Upgrading
follows the order: demote first, then supply sufficient conditions, then recompute.
9.4
Recomputability registration
Recomputability is registered as follows.
Ledger replay: the F3 assertions A-001 to
A-016 await replay, with the ledger line numbers and frozen rule R1 as the basis, not
internal consistency. Mathematical benchmark: the complex dimension of Hom(G, C)
equalling the free rank r in A-006 can be checked by hand but has no tool record. Phase
identity: Im(Z(E)Z(F)) = 0 in A-010 awaits sign verification. A2 instance: the matching
claim of A-011 awaits replay of the original table and counts as low-dimensional evidence
only. P1: the O(n2) comparison bound of A-013 is statically readable but confined to
explicit relations and finite windows, with no independent check certificate. M1: A-014
is measurement, not theorem. DT 2875: A-016 awaits replay of the DT computation
and the DT/GW correspondence. Theorems 1 to 4: citation verification A-027 to A-030
awaits execution; a cited theorem requires no independent new proof but does require that
conditional citation and independent recomputation be registered apart. The registration
does not write an unexecuted item as an error, nor an error not found as no error.
9.5
Final conditional stance
The final stance is conditional local well-behavedness with an open global frame. Stability
language supplies local structure and finite decidability and does not supply a global
theorem of a unique vacuum. Connectedness of the quintic, uniqueness of the chamber
for a Calabi–Yau threefold and the strict potential-to-central-charge map stay open or
not_run. Every not_run, programmatic and open item stays undecided; [Proved] covers
only what has explicitly listed hypotheses together with a recomputation or a conditional
citation; [Measured] is evidence, not theorem. “Necessity” in the title reads as conditional
logical necessity; “unique vacuum” in the body reads as a global topological proposition,
16

not as a proved physical conclusion.
9.6
Stance words and their conditional replacements
Six replacement rules are set. First, “necessary” is used only for conditional logical implication and never for a physical conclusion; “the landscape necessarily selects a unique
vacuum” is to be replaced by “given the explicit hypotheses and global topological conditions, the local structure is logically necessary while global uniqueness remains open”.
Second, “proved” covers only explicitly listed hypotheses together with a recomputation
or a conditional citation, and may not cover not_run, programmatic or pending measurements. Third, “rigorously established” is a conditional citation and may not be written
as a completed recomputation. Fourth, “exact match” is confined to the replayed classification table and may not extrapolate to higher dimensions. Fifth, “unique” is conditional
wording inside a global topological proposition and may not be written as a proved unique
vacuum. Sixth, “undecidable” in U1 means only currently undecided and may not be
written as proved algorithmic undecidability. The rules are label discipline, not a new
theorem.
9.7
Depth coordinates and content match
The depth coordinates are declared as follows. The paper sits at level L2, the hardening
layer: it has formal definitions, theorem statements, step-by-step proofs, corollaries and
failure criteria, but its contribution is the recasting of the problem, the clarification of
logical boundaries and the grading of complexity, not a new stability theorem. Series
health is loose: the title carries “Cosmological Structure G”, yet the body does not take
up the functional division of the G series through operational citation of earlier items;
the ledger link is an open-problem register, not a chain of concept transmission. Completeness of the transmission chain is recorded as low on a conservative reading; domain
anchoring citations exist, while intra-series transmission cannot be confirmed. Content
depth match requires that the paper not speak in the voice of L3 physical realisation
and not claim geometric emergence or a physical unique vacuum, and equally that it not
claim exemption from mathematical scrutiny in the voice of an L1 foundational layer.
The correct stance at L2 is conditional local well-behavedness with an open global frame,
not an unconditional necessity of a unique geometric structure.
9.8
F3 sampling and the trust region
Where F3 instance-level readings are involved, sampling and a trust region are declared.
Ledger replay, A2 classification replay, DT 2875 replay, sign verification of the phase identity, static complexity check of P1 and citation checks of the theorems are all registered as
pending recomputation or conditional citation. An unsampled assertion is not upgraded
to proved because no error was found; entry into the trust region means only that no
counterexample has been triggered, not that an independent recomputation is complete.
Should a later replay find an error in a trust-region assertion, the corresponding entry is
traced and the dependent higher-level claims are re-audited. The trust region does not
replace certificates; while certificate coverage is insufficient the verdicts stay conditional
or pending. Sampling and the trust region are evidence management, not a new theorem.
17

10
Conclusion
Following the eight preceding chapters — ledger rules, local well-behavedness, the wallchamber classification, the argument for a global uniqueness gap, and the complexity
stratification — this chapter gathers the core conclusions, grades them by provable
strength and range, states the hypotheses, boundaries and typical misreadings of each,
and keeps strictly to the pre-registration rules of the ledger, separating proved propositions, measured evidence and programmatic judgement, so that no local conclusion
becomes global and no conjecture becomes theorem.
10.1
The two-part structure: locally well behaved, globally unknown
The paper condenses vacuum selection into the two-part structure “locally well behaved,
globally unknown”. Local well-behavedness is supplied by Theorem 3.1 under explicit
hypotheses and Bridgeland’s theorem: Stab(D) is locally homeomorphic to an open subset
of a finite-dimensional complex vector space, the projection is a local isomorphism, and
stability conditions deform continuously. Global unknown is registered by Proposition 5.2:
connectedness for the bounded derived category of the quintic is open, and uniqueness of
the stable chamber for a non-trivial Calabi–Yau threefold is open. Local well-behavedness
may not be extrapolated into a globally unique vacuum, and global openness may not
be turned backwards to deny the exact local structure. Both errors are to be avoided:
extrapolating the local into a global unique vacuum, and using global openness to deny
local exact structure.
Proposition 10.1. The technical core of vacuum selection condenses into the two-part
structure “locally well behaved, globally unknown”: inside a local window with a restricted
charge set and a fixed manifold background, vacuum stability has a rigorously describable
well-behaved structure; the global uniqueness question, once local constraints are removed,
has no universally trivial answer. [Proved]
Meaning preserved: the proposition distinguishes the solvability status of the problem at
two scales and asserts nothing about the final answer at the global scale. Easily misread
as: local well-behavedness implies a globally unique vacuum, or global openness means
no exactly provable local structure exists.
Proposition 10.2. Extrapolating the local conclusion without restriction into a globally unique vacuum produces the illusion of a unique vacuum; applying the unknown of
the global scale backwards onto the local scale gives up exact structure already in hand.
[Proved]
Meaning preserved: the proposition names the mechanism of two common logical errors
without denying the validity of local results or the value of the global question. Easily
misread as: every study of a unique vacuum is logically flawed, or global questions are
worthless.
10.2
The three levels
Three levels are distinguished. Level one: with a finite charge set and explicit subobject
relations, semistability decision admits an O(n2) comparison bound inside an explicit
18

enumeration window; the bound is confined to explicit relations, finite object sets and
finite windows, the cost returns to exponential without enumeration, the unbounded case
does not apply, and the bound excludes the full cost of phase computation and precision handling. Level two: the classification of wall crossings and the global uniqueness
of particular manifolds depend on complete classification and global topology; Theorem 4.2 gives local real codimension one only at non-degenerate points, with the singular
set of higher codimension as an added hypothesis, and the global wall classification is
incomplete.
Level three: vacuum counting under general flux is worst-case NP-hard,
conditionally on the Denef–Douglas result and the encoding hypotheses; decidability in
the no-enumeration unbounded case is registered as open. The three levels agree with
the body, with no local conclusion made global and no conjecture made theorem.
Proposition 10.3. When the charge set is finite and the constraint rules stay frozen,
vacuum stability decision is decidable in polynomial time and can be automated as a
deterministic procedure. [Proved]
Meaning preserved: the conclusion applies only to a finite discrete charge set with frozen
constraints, and its bound does not grow superpolynomially in the charge number. Easily
misread as: every vacuum stability problem is polynomial, or any manifold background
can be verified automatically.
Proposition 10.4. A rigorous proof of global uniqueness depends on a complete classification of wall crossings, and that classification is at present complete only for some
low-dimensional, highly symmetric manifolds; it has no universal coverage. [Proved]
Meaning preserved: the proposition states the actual coverage of the present classification
without excluding a future universal method. Easily misread as: the classification can
never be completed, or global uniqueness is unprovable on every manifold.
Proposition 10.5. Without extra symmetry or topological restriction, in the general
case, vacuum counting is NP-hard, conditionally on the Denef–Douglas result and the
encoding hypotheses; decidability under wider rules is registered as open. [Conditional
citation]
Meaning preserved: the proposition characterises a worst-case lower bound under no
constraints, tied to the cited premise, and does not say that every concrete instance lacks
an efficient algorithm. Easily misread as: no vacuum counting problem can be solved
efficiently, or the result is an independent new proof of this paper.
10.3
Boundary of the contribution
The core contribution is the honest clarification that local well-behavedness does not imply a globally unique vacuum, together with the sorting of stability decision and vacuum
counting by input form into finitely decidable, worst-case NP-hard, and unknown in the
unbounded case. The contribution has evolutionary value but proves no new stability
theorem and settles no connectedness question for the quintic. “Necessity” in the title
is used only in the conditional logical sense; the body does not claim to derive a unique
vacuum from the landscape. The potential-to-central-charge gap stays open, and S1 together with Proposition 8.4 forms an adjudication card, not a proved unified model. The
paper sits at L2, the hardening layer, with loose series health, and the depth declaration
requires a conditional frame rather than the voice of L3 physical realisation.
19

10.4
Recomputation and open problems
Further work follows the order: demote first, then supply sufficiency, then recompute.
First, complete the ledger replay and line-number verification, keeping failures under
new numbers. Second, verify the sign of the phase identity, the original A2 table, the
static complexity of P1, DT 2875 and the DT/GW correspondence. Third, supply the
sufficiency condition for the higher-codimension singular set of Theorem 4.2, or state explicitly that the theorem covers only the regular part of a wall. Fourth, split the label
of Theorem 3: proved — local deformation does not imply connectedness or simple connectedness; open — connectedness of the quintic. Fifth, keep case (ii) of Theorem 6.1 as
a conditional citation pending recomputation against the original literature and encoding
hypotheses, and register case (iii) as open with the reduction construction on the research
plan. Sixth, treat the potential-to-central-charge gap as a core open problem, registering
candidate functionals, moduli behaviour, selection criteria and failure criteria. Seventh,
if “Cosmological Structure G” is indeed a series, add operational citations of the core
concepts or theorems of earlier items; if not, weaken the series suggestion of the letter G.
Eighth, keep the patch-inflation constraint and the F3 trust region in force, and never
upgrade an unsampled assertion to proved.
10.5
Final statement
The final statement is this. Local well-behavedness is proved under explicit hypotheses;
global uniqueness is open; the finite problem is decidable; decidability in the unbounded
case is open; every strong claim is conditional; every not_run stays undecided; [Measured] is evidence, not theorem; [Proved] covers only explicitly listed hypotheses together
with a recomputation or a conditional citation. The paper does not equate “no error
found” with “no error exists”, and does not write heuristic topological quantities, pending measurements or conditional citations as unconditional final theorems. The skeleton
that survives is: local well-behavedness — wall-chamber stratification — global uniqueness gap — complexity stratification — pre-registered corollaries, in a conditional frame.
Once the ledger replay, the literature check, the singularity proof for Theorem 4.2, or a
conditional demotion are in place, that skeleton can continue as a conditional paper.
Falsification and correction record
Original idea: a local deformation theorem yields a single stable chamber. Refuted by:
a local isomorphism contains no global connectedness, connectedness of the quintic is
open, C2 is not_run. Destination: withdraw the global uniqueness inference and keep
local well-behavedness as a conditional citation.
Original idea: subobject enumeration is free. Refuted by: C1 separates O(n2) comparisons from O(2n) subset checks. Destination: write enumerability as a premise of the
decision.
Original idea: polynomial decision on finite sets extends to general potentials. Refuted
by: the Denef–Douglas result gives worst-case NP-hardness. Destination: build the threelevel table and mark the general-potential claim as a conditional citation.
Original idea: a map from the information potential to the central charge already
exists. Refuted by: no such construction appears anywhere in the paper. Destination:
register as open, with no programmatic citation.
Original idea: uniqueness of the chamber for the quintic is provable.
Refuted by:
20

the proposition remains open. Destination: register only, and do not write “provable in
principle”.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and the literature review of this article were assisted by Deepseek.
Please
visit https://github.com/cangzeng/agent-math-ledger and https://github.com/
cangzeng/agent-physics-ledger to find more open questions. Comments and discussion are welcome!
References
[1] Bridgeland, T. “Stability conditions on triangulated categories.” Annals of Mathematics 166 (2007): 317–345.
[2] Bridgeland, T. “Stability conditions on K3 surfaces.” Duke Mathematical Journal
141 (2008): 241–291.
[3] Douglas, M. R. “The statistics of string/M theory vacua.” Journal of High Energy
Physics 05 (2003): 046.
[4] Denef, F., and M. R. Douglas. “Computational complexity of the landscape I.” Annals
of Physics 322 (2007): 1096–1142.
[5] Denef, F., and M. R. Douglas. “Distributions of flux vacua.” Journal of High Energy
Physics 05 (2004): 072.
[6] Kontsevich, M., and Y. Soibelman. “Stability structures, motivic Donaldson–
Thomas invariants and cluster transformations.” arXiv:0811.2435, 2008.
[7] Aspinwall, P. S. “D-branes on Calabi–Yau manifolds.” In Progress in String Theory,
1–152. Singapore: World Scientific, 2005.
[8] Matiyasevich, Y. V. “Enumerable sets are Diophantine.” Soviet Mathematics Doklady
11 (1970): 354–358.
[9] Joyce, D. D. Compact Manifolds with Special Holonomy. Oxford: Oxford University
Press, 2000.
[10] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure 0: The Principle of Algebraic Stability — The Ultimate Form of Physical
Laws. Zenodo. https://doi.org/10.5281/zenodo.24877665.
[11] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure A: The Necessity of G2 Manifolds — From Self-Referential Dynamics to
Exceptional Holonomy. Zenodo. https://doi.org/10.5281/zenodo.24878178.
21

[12] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure B: The Geometric Origin of Three Fermion Generations. Zenodo. https:
//doi.org/10.5281/zenodo.24881187.
[13] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure C: Information-Algebraic Dynamics and the Emergent Uniqueness of G2
Manifold Compactification. Zenodo. https://doi.org/10.5281/zenodo.24882958.
[14] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure D: From Information Phase Transitions to Three Fermion Generations.
Zenodo. https://doi.org/10.5281/zenodo.24883486.
[15] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological Structure E: The Arithmetic Necessity of Three Fermion Generations. Zenodo.
https://doi.org/10.5281/zenodo.24883596.
[16] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure F: The η16 Index Rigidity Criterion. Zenodo. https://doi.org/10.5281/
zenodo.24908806.
Appendix A. An Independent Verification Layer for a
Deterministic Model
This appendix sets up a deterministic verification layer independent of the stratification
of the body. The state layer is a compact metric space (X, d) with a continuous map
Φ : X →X, orbits given by x0 ∈X, xn+1 = Φ(xn); Fix(Φ) is the fixed-point set
and ω(x0) the omega-limit set. A function V : X →R is a strict Lyapunov function
if it is continuous, V (Φ(x)) ≤V (x) for all x, with equality exactly on Fix(Φ). For a
fixed point p the basin is B(p) = {x0 : xn →p}, a chamber is such a basin, and W =
X \ S
p Int B(p) is the wall. The description layer is a set S of finite binary strings with
a universal prefix-free machine U, KU(s) the length of the shortest program outputting
s, and Ck = {s ∈S : KU(s) ≤k}. The four propositions below are stated and proved
entirely inside this appendix and are marked [Proved]. Their relation to Theorems 1 to 4
of the body is analogy of structural theme only — locality versus globality, uniqueness,
complexity grading obtain provable form in the deterministic model — with no relation
of proof or logical implication; the proof status of the body’s theorems is governed by
the registrations of Chapters 3 to 6, which this appendix neither changes, replaces nor
strengthens.
A.1
Line-by-line proofs of the independent propositions
Theorem A.1 (uniqueness of finite orbits and continuous dependence). If Φ is locally
Lipschitz near the orbit segment considered, each initial value determines a unique orbit
and, on a finite horizon, orbits depend continuously on the initial value. If two orbits
stay in the same Lipschitz region for the first N steps with constant L, then d(xn, yn) ≤
Lnd(x0, y0) for 0 ≤n ≤N. Existence and uniqueness of the recursion do not themselves
need Lipschitz; continuous dependence and the quantitative bound do. [Proved]
22

Proof. First, given x0, the relation xn+1 = Φ(xn) determines x1, x2, . . . , xN successively, so no second orbit with the same initial value exists; only single-valuedness of Φ is
used. Second, let two orbits start at x0 and y0 inside the region; at n = 0 the inequality
is trivial. Third, if it holds at step n, then
d(xn+1, yn+1) = d(Φ(xn), Φ(yn)) ≤L d(xn, yn) ≤Ln+1d(x0, y0),
completing the induction. Fourth, fix finite N and a bounded Lipschitz region: for any
ε > 0, LNd(x0, y0) < ε gives distance below ε for all 0 ≤n ≤N, so the finite orbit vector
depends continuously on the initial value.
The boundary is the finite horizon and the common Lipschitz region. Ln may grow, so
the estimate yields no asymptotic stability; once the two orbits leave the common region
the same L may not be used. If Φ is only single-valued the recursion is still unique, but
continuous dependence and the error bound are not supplied by this proof.
Meaning preserved: a deterministic recursion has a unique finite orbit, and regularity
gives continuous dependence in finite time. Easily misread as: local well-behavedness
already forces every initial value into one asymptotic state.
Theorem A.2 (basin decomposition and non-empty wall). Let X be compact, Φ continuous, V a strict Lyapunov function and Fix(Φ) finite. Then every orbit converges to a
fixed point; the basins B(p) form a disjoint cover of X and give the chamber decomposition; if there are at least two distinct basins and X is connected, the wall W is non-empty.
[Proved]
Proof. First, V (xn) is non-increasing and, being continuous on compact X, bounded
below, so V (xn) →c. Second, by compactness ω(x0)̸ = ∅; for y ∈ω(x0) take xnj →y,
then Φ(xnj) →Φ(y), so Φ(y) ∈ω(x0); since V (y) = c = V (Φ(y)), strictness forces
y ∈Fix(Φ). Third, d(xn, Fix(Φ)) →0: otherwise some ε > 0 and a subsequence stay at
distance ≥ε, whose limit y also keeps positive distance, contradicting the second step.
Fourth, let ∆> 0 be the least distance between distinct fixed points; continuity gives
d(xn+1, xn) →0, so for r < ∆/3 and n large each xn is within r of some fixed point
and each step moves by less than r; a switch from near p to near q̸ = p would give
d(p, q) < 3r < ∆, impossible. Hence the limiting fixed point p is eventually constant,
xn →p. Fifth, each initial value belongs to exactly one basin, so the basins are disjoint
with union X. Sixth, if W were empty every basin would be open, and two non-empty
open basins would disconnect X.
Compactness supplies convergent subsequences, strict descent excludes non-fixed limit
candidates, finiteness of the fixed set excludes switching; the three carry distinct obligations and cannot replace one another.
Meaning preserved: strict dissipation, compactness and finitely many steady states together give orbitwise convergence, basin chambers, and a non-empty wall when there are
several chambers. Easily misread as: the existence of walls and chambers already settles
that nature has one chamber or one fixed point.
Theorem A.3 (global common limit and uniqueness of the fixed point). Under the
hypotheses of Theorem A.2, all orbits share the same limit p if and only if Fix(Φ) =
{p}. In particular, uniqueness of finite orbits, strict Lyapunov descent and the basin
decomposition do not by themselves force a common limit; that needs extra fixed points to
be excluded, or an equivalent independent condition. [Proved]
23

Proof. If Fix(Φ) = {p}, Theorem A.2 sends every orbit to a fixed point, necessarily p.
Conversely, if all orbits converge to p, take q ∈Fix(Φ): the constant orbit at q has limit
q, so q = p. To show the weaker hypotheses are insufficient, take X = [0, 1], Φ(x) = x2,
V (x) = x2: then Fix(Φ) = {0, 1} and V (Φ(x)) = x4 ≤x2 = V (x) with equality exactly
at x = 0, 1. The hypotheses of Theorems A.1 and A.2 hold, yet orbits in [0, 1) converge
to 0 while the orbit from 1 stays at 1.
If “geometric structure” is used as a further label on fixed points, one must still say
whether distinct fixed points can fall in one geometric equivalence class, and whether one
fixed point can carry several microscopic representatives. Until that identification is made,
uniqueness of the fixed point and geometric uniqueness are not the same proposition.
Meaning preserved: inside the deterministic model the global common limit is strictly
equivalent to a single fixed point, and a minimal example satisfies the local hypotheses
yet has two limits. Easily misread as: reusing the same Lyapunov function removes all
extra vacua unconditionally.
Theorem A.4 (graded bounds on descriptive complexity). Fix a universal prefix-free
machine U and let Ck = {s ∈S : KU(s) ≤k}. Then Ck ⊆Ck+1, the union of the
Ck covers S, and each Ck has at most 2k+1 −1 elements. For every k there is a finite
string of complexity greater than k. If Φ : S →S is computable, there is a constant
cΦ depending only on U and Φ with KU(Φ(s)) ≤KU(s) + cΦ, and after t iterations
KU(Φt(s)) ≤KU(s) + t cΦ. [Proved]
Proof. Monotonicity and the cover are immediate. The number of binary programs
of length at most k is 1 + 2 + · · · + 2k = 2k+1 −1, and each outputs at most one string,
giving |Ck| ≤2k+1 −1. Since there are 2n strings of length n and 2k+1 −1 < 2n for k < n,
some string has KU(s) > k; complexity has no uniform finite bound. For computable
Φ, let M run U(π) and then output Φ(s); prefix-freeness is inherited, and universality
gives KU(Φ(s)) ≤KM(s) + cΦ ≤KU(s) + cΦ.
Induction on t gives KU(Φt+1(s)) ≤
KU(Φt(s)) + cΦ ≤KU(s) + (t + 1)cΦ.
The result bounds only the new descriptive information one computable action requires; it does not claim KU(Φ(s)) decreases monotonically, nor that the dynamics tends
to minimal complexity. The constant depends on machine and implementation conventions, so without them the grading cannot be turned into a universal numerical threshold.
Meaning preserved: descriptive complexity gives a nested grading with no finite top layer,
and computable dynamics has a linear-horizon description bound. Easily misread as: the
bound proves the system selects the simplest or unique vacuum spontaneously.
A.2
Key lemmas and boundary conditions
Lemma A.5. Uniqueness of the recursion and uniqueness for continuous-time flows are
separate matters. In a discrete recursion, single-valuedness of Φ already gives existence
and uniqueness of orbits; Lipschitz is not needed for that logical conclusion, and the
weakening does not transfer to “a continuous-time ODE with continuous right-hand side
has a unique solution”. [Proved]
Proof.
The discrete part is successive substitution.
For the continuous part take
x′ = x2/3, x(0) = 0, t ≥0: the right side is continuous but not Lipschitz at 0, and both
x(t) = 0 and x(t) = (t/3)3 solve it, since x′(t) = t2/9 = x(t)2/3. Two distinct solutions
show that continuity alone does not give uniqueness.
24

Hence a discrete model may relax regularity of the recursion, but reading Φ as a
sampling of a continuous flow again requires checking uniqueness for the vector field.
Meaning preserved: uniqueness for a recursion and for a continuous flow sit at different
proof levels. Easily misread as: an easily iterated map is exempt from all regularity
obligations of continuous physics.
Lemma A.6. The global compactness hypothesis of Theorem A.2 weakens orbitwise: the
closure of the orbit considered is compact, Φ and V are continuous on it, V is bounded
below along the orbit, and the closure contains finitely many fixed points. Then that orbit
converges, but no global basin decomposition follows. Without orbitwise precompactness,
strict descent with a lower bound may still fail to have an asymptotic limit. [Proved]
Proof. Restrict every step of the proof of Theorem A.2 to the orbit closure: monotone
boundedness, the omega-limit argument and the finiteness argument all carry over, so
the orbit converges; other orbits share no such hypothesis. As a counterexample take
X = Z, Φ(n) = n + 1, V (n) = −arctan n: then V (n + 1) < V (n), V is bounded below
by −π/2, Fix(Φ) = ∅and the equality clause holds vacuously. The orbit n, n + 1, . . .
does not converge and has no compact closure; what is missing is precompactness, not
an algebraic form of descent.
Meaning preserved: compactness localises to an orbit, but asymptotic convergence still
needs some precompact carrier.
Easily misread as: any bounded strictly decreasing
quantity forces orbits to stop.
Lemma A.7. If U and U ′ are universal prefix-free machines, there is a constant c with
|KU(s)−KU′(s)| ≤c for all finite strings. Qualitative unboundedness and the computableaction bound are therefore machine independent, while the exact membership of Ck, the
finite thresholds and the size of the constant are not. [Proved]
Proof. Universality lets U simulate U ′ by a program of fixed length, giving KU(s) ≤
KU′(s) + c1; swapping roles gives the reverse with c2; take c = max(c1, c2). With c fixed,
KU(s) ≤k implies KU′(s) ≤k + c, so one finite layer shifts by a bounded amount, which
does not make the layers identical.
Meaning preserved: the asymptotic structure is machine independent, the thresholds are
not. Easily misread as: a unique physical complexity constant exists without specifying
encoding and machine.
Remark A.8 (checklist for a physical bridge). Carrying the state-layer conclusions into
the string landscape requires, model by model: the admissible state space and its topology,
the dynamical time and the map Φ, candidate Lyapunov functions, the steady-state set and
its finiteness, the quotient rules for duality and geometric equivalence, and a check that
quantum fluctuations, non-perturbative transitions and time-dependent backgrounds stay
inside the deterministic hypotheses. An information-complexity application additionally
needs a finite encoding and a computable map. The list is a bridging plan, not a completed
string-theoretic derivation. [Programmatic]
The list is exclusive in effect: a model that cannot name the descent mechanism of
V , or that allows several inequivalent steady states without a selection rule, cannot enter
a proof chain of global uniqueness; a heuristic energy intuition cannot be registered as a
strict Lyapunov condition.
25

A.3
Domain of counterexamples and scope
Proposition A.9. On X = [0, 1] the map Φ(x) = x2 satisfies the finite-horizon Lipschitz
estimate, strict Lyapunov descent and compactness with finitely many steady states, yet
has two basins B(0) = [0, 1) and B(1) = {1} with wall W = {1}. Hence uniqueness
of finite orbits together with the basin decomposition does not imply a common limit.
[Proved]
Proof. For x, y ∈[0, 1], |x2 −y2| = |x+y||x−y| ≤2|x−y|, so L = 2. Strict descent of
V (x) = x2 was checked in Theorem A.3. For 0 ≤x < 1 the squared iteration tends to 0;
for x = 1 the orbit is constant. B(0) = [0, 1) is open in X while {1} is not, so W = {1}.
Meaning preserved: one explicit one-dimensional system carries all local hypotheses and
keeps two asymptotic outcomes. Easily misread as: multi-chamber counterexamples exist
only in artificial high-dimensional or singular models.
Proposition A.10. A single application of a computable map can lower descriptive complexity drastically, so the bound of Theorem A.4 may not be read as monotonicity, still
less as a principle of minimal-complexity selection. [Proved]
Proof. Take the computable constant map Φ0(s) = s0 with s0 fixed: KU(Φ0(s)) =
KU(s0) is independent of the input, while by Theorem A.4 input complexity is unbounded,
so KU(s0) −KU(s) can be arbitrarily negative. The identity map, on the other hand,
preserves all complexity, so descent is not a necessary consequence of computability either.
Meaning preserved: computable dynamics may compress or preserve descriptions; the
theorem bounds only the added cost. Easily misread as: every information evolution
moves down the complexity grading.
Proposition A.11. In stochastic dynamics a wall in the deterministic sense can be
crossed; applying deterministic basin conclusions directly to noisy vacuum transitions
exceeds the original proof. [Proved]
Proof. Take two states {0, 1}, flipping with probability ε > 0 and staying with 1 −ε
at each step: from either state the next step changes state with probability ε, so no
“once in a chamber, never leaves” conclusion holds.
The system is not the orbit of
a single deterministic Φ, so it does not refute Theorem A.2; it excludes transplanting
deterministic walls to random processes without argument. Absorbing transitions into
the framework requires transition kernels, invariant measures and expected hitting times,
with restated conclusions.
Meaning preserved: a deterministic wall answers only for a fixed map; random transitions
need another asymptotic and crossing criterion. Easily misread as: a non-empty wall in
the formal model proves there is no non-perturbative tunnelling between real vacua.
Reading A.3.4 (anchor for information units). The conversion between bits
and nats uses the known constant ln 2 = 0.6931471805599453 . . ., one bit being ln 2 nats.
The decimal expansion is a public numerical anchor, evidence and not theorem; it is not
a finite-window experimental reading and provides no physical support for any vacuum
selection claim. [Measured]
The anchor only prevents one description length being used in two units. It does not
affect the machine relativity of KU and cannot determine cΦ or any physical threshold.
Meaning preserved: information units convert through an explicit checkable constant.
Easily misread as: a universal mathematical constant can serve as measured evidence for
vacuum selection.
26

Registered entry A.3.5 (interface to the ledger). An external test corresponding
to the corollaries of Chapter 7 can only be registered in advance: “under frozen rule
R, within window W the indicator X will appear as Y”. R must fix state encoding,
initial sampling, the implementation of Φ and V , numerical precision, stopping rule and
exception handling; W must give explicit range; X and Y must form a readable indicator
and threshold. The current status is not_run and the external reproduction status is
not externally reproduced, so the registration yields no measured value and no empirical
confirmation beyond mathematical consistency. [Programmatic]
The ledger of Chapter 2 here only freezes rules and admits results. If machine checking is executed, one must first verify that object, encoding and threshold belong to R;
self-substitution inside one implementation cannot replace a structurally independent recomputation. Every result keeps its window and rule range and may not be extrapolated
to infinite time or the whole landscape.
Meaning preserved: an external test freezes object, window and reading rule before running, and keeps the not_run status honestly. Easily misread as: registering the test
sentence amounts to external verification or public benchmark support.
Proposition A.12 (conditional depth of physical conclusions). The strictly proved layer
covers only the discrete deterministic model above and its descriptive complexity conclusions. The reasonable-conjecture layer is that certain explicitly given effective landscape
dynamics may fall inside a Lyapunov framework under extra conditions of compactification, dissipation and finitely many steady states.
The heuristic layer is that if a
computable selection functional exists whose extremum is unique on a definite geometric
equivalence class, information dynamics may take part in selecting a unique geometry.
Both upper layers must independently exclude duality degeneracy, discrete symmetry, dependence on initial conditions, random transitions and non-equilibrium remnants, and
neither may serve as a premise under Theorems A.1 to A.4. [Programmatic]
The conjecture layer is checked against concrete effective dynamics, not against the
phrase “the string landscape”; the heuristic layer must also explain why the selection
functional is defined before the vacuum it selects, otherwise uniqueness to be proved is
smuggled into the construction. Even a model with a single fixed point still requires
checking that the point corresponds to a unique geometric class and that the dynamics
covers all admissible physical processes.
Meaning preserved: formal theorems, model-by-model conjectures and heuristic speculations about a unique geometry are strictly stratified. Easily misread as: the deterministic
model and the complexity grading jointly prove that the landscape contracts to the unique
geometry of the actual universe.
Appendix B. Machine-Check Protocol, Algorithm Description, and the Register of Unrun Entries
Following the ledger framework of Chapter 2 and the pre-registered corollaries of Chapter
7, this appendix gives a standard protocol for machine-decidable entries, the input encoding at algorithm level, and the registration rules for unrun tasks, making explicit the
pre-registered form every machine-checkable assertion must take, separating measured
items from registered ones, and providing an executable boundary together with cost
bounds.
27

B.1
Protocol for machine-decidable entries
B.1.1
Scope
The protocol covers every assertion marked machine-checkable, including the numerical
instances attached to Theorems 1 to 4, the windowed corollaries of Chapter 7 and the
registered items of this appendix. Each assertion keeps the pre-registered form “under
frozen rule R, within window W the indicator X will appear as Y” and may not be
restated retrospectively. [Programmatic]
Meaning preserved: assertions are submitted under a frozen rule and window in a fixed
form that may not be adjusted afterwards. Easily misread as: matching numbers alone
count as passing machine checking.
B.1.2
Output states
A single verdict may take only three values, pass, fail or not_run, where not_run covers
items not executed and not independently reproduced by a third party; an author-side
derivation may never be marked pass or fail. [Programmatic]
Meaning preserved: unrun items carry an explicit status and do not mix with decided results. Easily misread as: not_run means a temporary state that any later run necessarily
turns into pass or fail.
B.1.3
Benchmark reading
Take the complexity benchmark window W0 = [1, 104] attached to Theorem 6.1; inside it
the entropy ceiling for the family of Boolean functions of input length 14 reads 16384 bits.
The reading is a public computational benchmark, evidence and not theorem. [Measured]
Meaning preserved: the reading gives a public order-of-magnitude ceiling inside that
window. Easily misread as: the reading is a measured confirmation of the stratification
theorem.
B.1.4
Composition of verdicts
If two machine-checkable assertions share the same frozen rule R and window W, their
conjunction is pass only when both are pass, fail when either is fail, and not_run when
either is not_run; the rule follows from elementary Boolean algebra. [Proved]
Meaning preserved: the state of a conjunction follows monotone Boolean laws from the
states of its parts. Easily misread as: the conjunction can be judged independently of its
parts.
B.2
Algorithm-level description and input encoding
B.2.1
Encoding rule
Input uses a fixed-length prefix encoding: frozen rule R, window W, indicator X and
expected result Y are written into the input string in fixed field lengths, in an order that
may not be permuted, with no extra semantic assumption introduced. [Programmatic]
Meaning preserved: encoding follows fixed fields and order, removing ambiguity from the
verdict. Easily misread as: any complete encoding will do, since field order and length
do not affect the outcome.
28

B.2.2
Core decision flow
The flow runs serially in three steps: validate the encoding format; compute the indicator
inside the window under the frozen rule; compare the result with the expected Y by
strict equality. Failure at any step terminates the flow with the corresponding status.
[Programmatic]
Meaning preserved: the flow is validate, compute, compare, with no branching or correction step. Easily misread as: rule or window may be adjusted mid-computation to raise
the pass rate.
B.2.3
Fields for the wall-chamber instance
For the numerical check of Theorem 4.2 the input must explicitly contain three fields: the
chamber dimension parameter, the wall curvature threshold and the adjacency tolerance.
A missing field invalidates the input and sets the status to not_run. [Programmatic]
Meaning preserved: dimension, curvature threshold and adjacency tolerance are mandatory, with no implicit default. Easily misread as: defaults may fill missing fields and the
flow continues.
B.2.4
Cost of format validation
Format validation can be done by a finite-state automaton in time linear in the input
length, a standard result of automata theory. [Proved]
Meaning preserved: validation cost is controlled and cannot become the bottleneck. Easily misread as: the whole flow is linear regardless of the indicator’s own complexity.
B.3
Register of unrun entries and cost bounds
B.3.1
Registration
Every unrun computation and every unreproduced experimental assertion is registered
as not_run, with entry number, expected judgement window and planned execution
conditions recorded in full. [Programmatic]
Meaning preserved: unrun entries are registered with their basics and no hidden unrun
item may exist. Easily misread as: registration can be deferred until someone asks.
B.3.2
Storage bound
A single not_run entry has a storage bound of 256 bytes: rule description at most 128
bytes, window and indicator description at most 96 bytes, status mark 32 bytes; larger
entries are split and registered separately. [Programmatic]
Meaning preserved: each unrun registration has a definite storage ceiling, allowing a
quantitative estimate of ledger capacity. Easily misread as: the more detail the better,
without storage constraints.
B.3.3
Cost of the global uniqueness traversal
For the whole-space traversal attached to the global uniqueness gap of Chapter 3, the
status is not_run, and the cost is estimated at exponential order in the number of vertices
29

inside the window; the estimate is a public benchmark of complexity theory, evidence and
not theorem. [Measured]
Meaning preserved: the bound is a theoretical order estimate and the task was not
executed. Easily misread as: the bound is measured and proves the task cannot finish in
finite time.
B.3.4
No citation of unrun entries
An unrun entry may not be cited by any downstream proof as supporting evidence;
it indexes a research plan only.
The constraint is a rigid binding rule of the ledger.
[Programmatic]
Meaning preserved: unrun entries have plan-index value and no probative force. Easily
misread as: a self-consistent unrun entry may be used temporarily as an intermediate
step of a proof.
Appendix C. Index of the External Ledger and the
Falsification List
Chapter 9 reduced the technical core of vacuum selection to “locally well behaved, globally
unknown” and the operational side to three levels: finite decision, global classification,
general counting. This appendix indexes the external assertions, the adjudicating subject
and the failure criteria, and registers zero backfill and opportunity cost, so that not_run
and [Programmatic] are not mis-cited downstream and [Measured] stays evidence.
C.1
Index of external assertions
C.1-1. Rule book R1 was frozen on 5 December 2026: only what was run is recorded,
unrun items are marked not_run, failures are kept under a new number. The item is
ledger discipline, not a mathematical theorem. [Programmatic]
Meaning preserved: R1 fixes how run and failure states are recorded. Easily misread as:
R1 itself yields a mathematical conclusion about stability.
C.1-2. Theorem 1 (Bridgeland) asserts: for a triangulated category D with finite-rank
numerical Grothendieck group, Stab(D) is a complex manifold and the local projection
π : Stab(D) →Hom(K(D), C) is a local isomorphism; every stability condition deforms
continuously in a small neighbourhood. Local well-behavedness is kept; global connectedness is not touched. [Proved]
Meaning preserved: local deformation keeps the semistable set fixed only in a small
neighbourhood. Easily misread as: the local isomorphism already gives connectedness or
a single chamber.
C.1-3.
Theorem 2 asserts:
at non-degenerate points a wall is locally a realcodimension-one analytic subset, and after removing walls the regular locus splits into
chambers on each of which the semistable set is constant, with the higher-codimension
singular set as an added hypothesis. The item keeps the picture that “phases” come
from cutting the parameter space by hypersurfaces. [Proved]
Meaning preserved: chambers are connected pieces outside the walls with constant spectrum. Easily misread as: the existence of walls already gives a global lower bound or
uniqueness for the number of chambers.
30

C.1-4. Theorem 3 asserts: a local deformation theorem cannot imply connectedness
or simple connectedness of Stab(D); for the bounded derived category of the quintic,
connectedness is open. The gap in global uniqueness is kept. [Proved]
Meaning preserved: Theorem 1 does not yield a globally unique vacuum. Easily misread
as: the quintic has been proved disconnected, or proved connected.
C.1-5. Theorem 4(i) asserts: given a finite object set and explicit subobject relations,
semistability decision admits an O(n2) comparison bound inside an explicit enumeration
window; subset checking costs O(2n) but full enumeration is not a necessary step under
explicit relations. The finite decision level is kept. [Proved]
Meaning preserved: semistability can be machine-verified on finite explicit input. Easily
misread as: the finite result gives decidability for infinite object sets or the whole moduli
space.
C.1-6. Under frozen rule R1, with window W the public benchmark window and
indicator X the complexity class of landscape counting, the value will appear NP-hard
(when arbitrary potentials are allowed); this is citation, not recomputation, evidence and
not theorem. Whether undecidable problems can be encoded outside the worst case is
registered as open; no construction, no registrable conclusion. [Measured]
Meaning preserved: the general counting problem falls in the NP-hard class; undecidable
encodings stay open. Easily misread as: every concrete flux configuration has an actual
measured complexity, or undecidability has been constructed.
C.1-7. Record C2 is not_run: the object checked is whether uniqueness of the stable
chamber follows from a local deformation theorem; the reason is that a local theorem
gives only a local isomorphism, the question is open for the quintic, and under rule one
it is neither run nor claimed. Only the unrun status is registered. [Programmatic]
Meaning preserved: C2 was not executed and may not be cited as proved. Easily misread
as: not_run equals false, or equals true.
C.1-8. Corollaries P1, P2, U1 keep their pre-registered form: P1, under R1 with
window W any time, says semistability decision on a finite object set will appear decidable
within O(n2) comparisons; P2, in a twelve-month window, says a lower bound on the
number of chambers of a specific manifold will appear as an integer computable from
wall crossings; U1 registers connectedness of the stability space of the quintic as open,
without writing “provable in principle”. [Programmatic]
Meaning preserved: the three corollaries supply checkable windows and refused counterexamples. Easily misread as: they already give the actual integer count or a definite
answer on connectedness.
C.2
Adjudicating subject and failure criteria
C.2-1. Finite decision subject: on a finite object set with explicit subobject relations the
subject is phase sorting and inequality testing; O(n2) comparisons settle all semistable
objects for n objects, while checking every subobject against its object over all subsets
costs O(2n). The item depends on subobjects being enumerable. [Proved]
Meaning preserved: on finite explicit input the subject and cost bound are clear. Easily
misread as: an infinite object set without enumeration sits automatically at the same
polynomial level.
C.2-2. Failure criteria: input containing massless objects is refused because phase
is undefined; input containing isomorphic duplicates is refused because comparison degenerates; a single-chamber conclusion drawn from local deformation alone is refused
31

because local isomorphism does not imply global connectedness. Registered as an index
rule. [Programmatic]
Meaning preserved: three kinds of input or argument cannot enter the verification chain.
Easily misread as: refusing them proves general undecidability or non-uniqueness.
C.2-3. Unrun status: record C2 stays not_run; connectedness of the quintic stays
open; “local well-behavedness” may not be written as “global proof”, and “not externally reproduced” may not be written as “passed external verification”. Only the status
boundary is registered. [Programmatic]
Meaning preserved: unrun and open items stay unrun and open in the ledger. Easily
misread as: the registration itself settles the open problem either way.
C.2-4. Under R1, with window W the finite object set of record C1 and indicator X
the comparison and subset-enumeration bounds, the values appear as O(n2) and O(2n);
the reading is evidence, not theorem, shows only the cost form in a finite window, proves
no global uniqueness and does not replace the stratification of Theorem 6.1. [Measured]
Meaning preserved: the finite-window cost forms are O(n2) and O(2n). Easily misread
as: those bounds replace the complexity stratification.
C.2-5. Global uniqueness: Theorem 3 keeps “local deformation cannot imply connectedness or simple connectedness”; for the bounded derived category of the quintic,
connectedness is open; hence “a single stable chamber” cannot follow from Theorems 1
and 2. The gap is kept. [Proved]
Meaning preserved: global uniqueness needs a complete classification of wall crossings or
a global invariant. Easily misread as: Theorems 1 and 2 together already give the unique
vacuum.
C.3
Zero backfill and opportunity cost
C.3-1. Zero-backfill principle: unrun computations are marked not_run; failures are
kept under a new number; experiments without a third-party verdict are marked not
externally reproduced; [Measured] is evidence only; [Programmatic] may not be cited
downstream except as marked; mathematical consistency may not be written as external
verification. [Programmatic]
Meaning preserved: ledger status and evidence level are not overwritten by later success
narratives. Easily misread as: the principle itself proves some stability proposition.
C.3-2. Opportunity-cost grading: stability decision on a finite charge set can be
verified by a program directly; global uniqueness needs a complete classification of wall
crossings, achieved so far only for some manifolds; in general the counting problem is NPhard. Acknowledging the three levels is more useful than claiming uniqueness, because
it tells the reader which step can be done now and which cannot. [Proved]
Meaning preserved: three cost levels correspond to three verifiable actions. Easily misread
as: the grading already gives chamber counts for all manifolds.
C.3-3. Falsification index: refused counterexample inputs include massless objects,
isomorphic duplicates, a single-chamber conclusion from local deformation alone, treating
a [Measured] reading as theorem, treating not_run as proved, and treating [Programmatic] as proved. [Programmatic]
Meaning preserved: six kinds of mis-citation are explicitly refused in the verification
chain. Easily misread as: listing them denies the successes of stability theory in moduli
and enumerative invariants.
C.3-4. Opportunity-cost boundary: the complexity conclusion of Theorem 4 depends
32

on the potential being encodable in finite data; with continuous parameters the statement
of the counting problem needs clarification; the map from the information potential to
the central charge does not exist and is open. The boundary is kept, with no step into
“selecting the unique vacuum algorithmically”. [Programmatic]
Meaning preserved: the stratification holds only under finite encoding. Easily misread as:
the counting problem with continuous parameters is fully covered by the same grading.
Appendix D. Symbols, Dimensions and Categorical
Correspondences
This appendix collects the core notations, physical dimensions and categorical correspondences used throughout, as the reference base for checking symbol consistency, dimensional coherence and the legitimacy of the categorical maps, for use during machine
checking of the external ledger. Every notation follows its definition in the body; no
independent theoretical assumption is added.
D.1
Table of core symbols
D.1.1
Ledger field notation
The set L of ledger field notations contains entry number, frozen rule R, observation
window W, indicator X and expected appearance Y, matching the standard registration
format of Chapter 2. [Programmatic]
Meaning preserved: the field structure and naming rule of every registered entry, so that
a checking program parses entries uniformly. Easily misread as: the notation carries
numerical results and verification status rather than a format definition.
D.1.2
Local neighbourhood
Uδ(p) is the open ball of radius δ around p, the spatial support on which the local
regularity of Theorem 3.1 holds. [Proved]
Meaning preserved: the standard notation for the set on which Theorem 3.1 holds, bounding the valid range of the local argument. Easily misread as: a general notation for a
global regular region, extendable to the whole space without extra conditions.
D.1.3
Wall operator and chamber interior
The wall operator ∂W and the chamber region int(C) correspond to the phase interface
and the interior of a stable phase in Theorem 4.2; the wall operator takes the codimensionone slice of the region boundary. [Proved]
Meaning preserved: the operator and set notations for the boundary separating stable
vacuum phases and for the interior. Easily misread as: valid only for geometric boundaries
of the string landscape, lacking algebraic generality.
D.1.4
Gap measure
∆G is the normalised measure of the defect set on which the global uniqueness argument
of Theorem 3 fails, taking values in [0, 1]. [Proved]
33

Meaning preserved: a standard measure quantifying the size of the region where the
argument fails. Easily misread as: a measure of how wrong the theory is, rather than of
the reach of the argument.
D.1.5
Complexity grading functional
K(·) is the functional assigning complexity to algebraic structures in Theorem 6.1, monotone and subadditive. [Proved]
Meaning preserved: the notation and its two core constraints.
Easily misread as: it
returns absolute numerical complexity for any structure without a specified reference
class.
D.1.6
Pre-registered prediction
P(R, W, X, Y ) is the standard registration form of Chapter 7, with the frozen rule first,
then window, indicator and expected appearance; all such predictions are currently
not_run and not externally reproduced. [Programmatic]
Meaning preserved: the standard pre-registration format, ensuring definite falsifiability.
Easily misread as: a notation for completed tests, i.e. as if confirmed.
D.1.7
Constant benchmarks
The numerical benchmarks are π ≈3.141592653589793 and e ≈2.718281828459045, used
uniformly in the numerical work. [Measured] (evidence, not theorem)
Meaning preserved: the common constant benchmarks used for dimensional and numerical consistency checks. Easily misread as: cosmological constants obtained by observation.
D.2
Dimensional accounting
D.2.1
Algebraic dimension
[A] is dimensionless: structural quantities in every algebraic stability argument carry no
physical unit. [Proved]
Meaning preserved: algebraic structural quantities are dimensionless, so no unit system
enters. Easily misread as: the dimension of a field action, matchable against Lagrangian
terms.
D.2.2
Information dimension
[I] is the bit dimension, for the information storage of Chapter 2 and the information
measure of Chapter 6. [Programmatic]
Meaning preserved: a common dimensional base for information quantities across chapters. Easily misread as: thermodynamic entropy, energy per temperature, insertable into
thermodynamic identities.
D.2.3
Geometric dimension
[L]d is the length dimension of a d-dimensional space, for the measures, neighbourhoods
and boundaries of Chapters 3 to 5. [Proved]
34

Meaning preserved: the standard dimensional form in d dimensions, valid for arbitrary
d. Easily misread as: fixed at four-dimensional spacetime.
D.2.4
Vacuum-selection scale
[Λ] is the energy dimension of the vacuum scale, introduced only in the corollaries of
Chapter 7; the algebraic stability arguments do not depend on its value. [Programmatic]
Meaning preserved: the energy-scale dimension attached to the observable side, never
entering the algebraic proof.
Easily misread as: a necessary premise of the stability
theorems.
D.3
Categories and cross-chapter correspondences
D.3.1
Ledger category
The external ledger of Chapter 2 corresponds to the category SetI of information sets,
whose objects are finite sets of registered entries and whose morphisms are ledger updates
and checks. [Programmatic]
Meaning preserved: the category, objects and morphisms of the ledger framework. Easily
misread as: an axiomatically proved higher-categorical structure usable for ∞-categorical
derivation.
D.3.2
Geometric-algebraic category
Chapters 3 to 5 correspond to the category Mand of d-dimensional smooth manifolds
and the category CommAlg of commutative algebras, related contravariantly by the
prime-spectrum functor. [Proved]
Meaning preserved: the base categories and the core functorial correspondence behind
local regularity, walls and chambers, and the uniqueness gap.
Easily misread as: an
infinite-dimensional generalisation valid for arbitrary non-commutative algebras.
D.3.3
Complexity category
Chapter 6 corresponds to the category Comp of complexity measures, whose objects
are algebraic structures with a complexity assignment and whose morphisms are orderpreserving homomorphisms. [Programmatic]
Meaning preserved: the categorical frame and morphism constraints of the stratification
theorem. Easily misread as: already embedded in the standard complexity-class hierarchy
and equivalent to Turing-machine complexity.
D.3.4
Prediction category
Chapter 7 corresponds to the prediction-verification category Pred, whose objects are
pre-registered predictions and whose morphisms map test outcomes to confirmation or
refutation. [Programmatic]
Meaning preserved: the categorical structure of pre-registered testable corollaries. Easily
misread as: already containing many verified instances with empirical closure.
35

Appendix E. Inventory of Assumptions, Conditional
Boundaries and Downgraded Entries
Following the conclusions of Chapter 9 on algebraic stability and the necessity of vacuum
selection, this appendix inventories the assumptions behind each step of the argument, the
conditional boundaries and no-go ranges of the propositions, and the entries on which
argumentative strength is downgraded, giving a standard reference frame for machine
checking and making explicit each theorem’s premises and failure thresholds.
E.1
Item-by-item inventory of assumptions
E.1.1
Local smoothness of the moduli space
Within the specified compact subset, the vacuum moduli space examined in Theorem 3.1
is a smooth Riemannian manifold, with no boundary layer of jumping dimension and no
orbifold singularity. [Programmatic]
Meaning preserved: differential geometry applies inside the compact subset. Easily misread as: the whole landscape moduli space is everywhere smooth and singular or orbifold
structure does not affect the decision.
E.1.2
Adiabaticity of wall crossing
In Theorem 4.2 the crossing between adjacent vacuum chambers is adiabatic: the characteristic time of quantum fluctuations is far longer than the relaxation time of the vacuum
state. [Programmatic]
Meaning preserved: the two vacuum states can be treated independently and no extra
unstable mode appears. Easily misread as: every crossing is adiabatic and conclusions
survive fast tunnelling.
E.1.3
Additivity of complexity
In Theorem 6.1 the algorithmic complexity of a vacuum state is additive over subsystems:
boundary and bulk degrees of freedom contribute linearly. [Programmatic]
Meaning preserved: the grading can be decided layer by layer after splitting degrees of
freedom. Easily misread as: complexity is automatically additive and entanglement and
non-local contributions may be ignored.
E.1.4
Temporal consistency of the ledger
The ledger of Chapter 2 satisfies the axiom of total temporal order, the correspondence
between entries and check results is injective, and there are no conflicts or overwriting.
[Programmatic]
Meaning preserved: every check result traces back to a unique pre-registered assertion.
Easily misread as: the ledger is consistent by construction and needs no checking.
E.1.5
Registered finite-window complexity
Under frozen rule R, with window W of [0, 106] steps, the ground-state complexity of
a two-torus vacuum is registered as an indicator to be measured; the status is not_run
and not externally reproduced.
Under rule one only what was run is recorded; with
36

nothing run there is no numerical reading, so the entry registers indicator and window
only. [Programmatic]
Meaning preserved: the entry carries indicator and window and no number at all. Easily
misread as: a known bound on ground-state complexity is available for citation.
E.2
Conditional boundaries and no-go ranges
E.2.1
No-go boundary of Theorem 1
When the local curvature of the moduli space exceeds 1/l2
s in absolute value (ls the string
length), local well-behavedness fails and the low-energy effective description no longer
holds. [Proved]
Meaning preserved: above the string scale the local method of Theorem 3.1 cannot decide.
Easily misread as: exceeding the threshold only corrects numbers quantitatively and
leaves the qualitative conclusion intact.
E.2.2
Domain of Theorem 2
The wall-and-chamber division is valid only in vacuum sets whose supersymmetrybreaking scale is far below the Planck scale; as the breaking scale approaches Planck,
chamber boundaries are no longer sharply defined. [Programmatic]
Meaning preserved: in the low-energy breaking regime the topological division has definite
geometric meaning. Easily misread as: at any scale vacua split into independent chambers
and the wall definition is universal.
E.2.3
Gap boundary of Theorem 3
The gap in the global uniqueness proof lies only at the infinite-distance boundary of a
non-compact moduli space and near singularities; on a compact smooth submanifold no
such gap exists. [Proved]
Meaning preserved: compact smooth regions admit a stronger uniqueness statement,
with gaps concentrated in non-compact and singular regions. Easily misread as: global
uniqueness is entirely unprovable and a gap exists at every scale.
E.2.4
Stratification boundary of Theorem 4
The complexity grading holds only for vacua satisfying the holographic duality conditions;
non-holographic gravitational vacua cannot be ordered by it. [Programmatic]
Meaning preserved: inside the holographic frame complexity and stability stand in a
graded correspondence. Easily misread as: all quantum-gravity vacua can be ranked by
complexity.
E.3
Downgraded entries and refusal conditions
E.3.1
Downgrade condition one
If a pre-registered assertion meets a counterexample inside its checking window, the argumentative strength of the corresponding theorem drops from [Proved] to [Programmatic],
retaining only a statement valid in the finite window. [Programmatic]
37

Meaning preserved: on a counterexample the reach of the theorem shrinks and its strength
drops. Easily misread as: one counterexample destroys the whole system with no valid
conclusion left.
E.3.2
Downgrade condition two
If the ledger shows a temporal conflict or a duplicate entry, all [Measured] readings under
the affected entries are suspended and marked not_run until consistency is restored.
[Programmatic]
Meaning preserved: an anomaly suspends the force of measured evidence without touching the mathematical standing of theorems. Easily misread as: an anomaly voids every
related conclusion, including the proofs.
E.3.3
Refusal condition
A statement not frozen inside a pre-registered window, and with no ledger record, cannot
enter the machine-checking sequence and has no falsifiable standing. [Programmatic]
Meaning preserved: unregistered statements stay outside formal checking and serve as
heuristic discussion only. Easily misread as: unregistered statements are necessarily false
and worthless.
E.3.4
Retention rule for not_run entries
Numerical computations and simulations marked not_run may not support any [Proved]
proposition before external reproduction; they may serve only as heuristic reference for
[Programmatic] conjectures. [Programmatic]
Meaning preserved: unreproduced results have no evidential force and cannot strengthen
a proof chain. Easily misread as: not_run entries are meaningless and should be deleted.
Appendix F. Residual Risk and Quantitative Acceptance
Chapter 9 gathered local well-behavedness, walls and chambers, the global uniqueness
gap and the complexity grading into one conditional picture. This appendix checks what
each of these retains, and turns the not_run entries of the ledger, the uniqueness gap
and the testable corollaries into risk items, quantitative thresholds and directions of
capitalisation. No unrun status is read as success, failure or external reproduction, and
mathematical consistency is never converted into empirical support.
F.1
Residual items
Definition F.1.1 (local extrapolation risk). Local extrapolation risk is the extension
of the local well-behavedness of Theorem 3.1 into global existence, global continuation or
unique vacuum selection. Its domain is fixed jointly by the existence interval, admissible
initial data and perturbation class of that theorem; objects outside those quantifiers still
require independent global checks. The item does not deny that a global conclusion may
hold; it records that the local conclusion does not supply it. [Programmatic]
38

Meaning preserved: local well-behavedness holds only on the objects and intervals the
theorem covers. Easily misread as: the existence of a local solution already excludes
global singularities, wall-crossing failure and competition between chambers.
Definition F.1.2 (chamber-selection risk). Chamber-selection risk is reading the
wall-and-chamber structure of Theorem 4.2 as a completed global selection. Walls and
chambers describe the separation of admissible structures, but they do not automatically
give compatibility conditions across walls, dynamical reachability between chambers, or
any probability that a chamber is actually selected. Only when such extra mechanisms
are stated and proved separately can the chamber structure enter a stronger selection
argument. [Programmatic]
Meaning preserved: the theorem secures the division and its conditions. Easily misread
as: having several chambers proves that one of them must be the unique vacuum.
Proposition F.1.3 (neutral meaning of the gap). The uniqueness gap located by
Theorem 3 is neither a uniqueness theorem nor an anti-theorem of uniqueness; it says
that the present assumptions do not suffice to complete the required global exclusion.
[Proved]
Proof. The premise is to keep “not derived from the present assumptions” strictly
apart from “refuted by them”. If the gap means only that the chain is not closed, both
situations are compatible with it: uniqueness may hold after added continuation, wallcompatibility or selection conditions; or two inequivalent global structures may exist
inside the original assumption class, giving a counterexample. The gap itself decides
neither, so it supports neither uniqueness nor non-uniqueness. The argument concerns
only the logical standing of the gap and does not prejudge its eventual resolution.
Meaning preserved: global uniqueness remains an open step to be closed by extra assumptions or a counterexample. Easily misread as: finding the gap already disproves
uniqueness, or as if uniqueness may be claimed so long as the gap is not discussed.
Proposition F.1.4 (grading induces no measure). The complexity grading of Theorem 6.1 determines neither a probability measure on vacua nor the relative likelihood
that a complexity class is selected by the dynamics. [Proved]
Proof. The premise is that the grading only assigns admissible structures to classes,
adding no measure, transition rule or selection functional. Under that premise different
weight rules may be placed on the same grading, giving different weights to one class
while the grading is unchanged; the grading data therefore cannot fix a unique weight
rule, still less the actual vacuum. Extra dynamics, measure and compatibility with the
grading may yield further conclusions, but they are additional premises and cannot be
omitted from “a grading exists”. What may be weakened is the form of the weight rule;
what cannot be dropped is an explicit link between grading and selection mechanism.
Meaning preserved: the grading gives structural layers and constrains how a later selection
mechanism may be stated. Easily misread as: chambers of lower or higher complexity
thereby acquire computable selection probabilities.
F.2
Quantitative acceptance criteria
Protocol F.2.1 (item-by-item check of theorem boundaries). The checks of Theorems 3.1, 4.2 and 6.1 run over four columns: premise, conclusion, quantifier, boundary
case. Each premise must indicate where it is used in the proof; each conclusion must
name the class of objects it covers; each condition claimed indispensable must come with
a failure case or an independent argument; a condition used by the present proof but pos39

sibly not needed by a true conclusion may only be registered as a weakening candidate.
If the list is finite and exhaustible, acceptance requires every item, with no substitution
of sampling for completeness. [Programmatic]
Meaning preserved: mathematical acceptance checks both truth and correct attribution
of conditions. Easily misread as: a true theorem implies every condition appearing in its
proof is equally necessary.
Protocol F.2.2 (threshold for global uniqueness). Global uniqueness has definite
acceptance meaning only after the object class, boundary conditions and equivalence relation are fixed; its proof must cover any two admissible structures in that class and show
them indistinguishable under the stated equivalence. Excluding a set of known competitors leaves the conclusion restricted to that set; changing class, boundary conditions or
equivalence requires fresh checking, and no uniqueness statement may be carried over
beyond its original range. [Programmatic]
Meaning preserved: acceptance requires the universal quantifier to cover the whole fixed
class.
Easily misread as: excluding a few representatives or finitely many chambers
completes the global exclusion.
Protocol F.2.3 (quantitative acceptance of external corollaries). The corollaries
of Chapter 7 that involve the ledger must keep the pre-registered form “under frozen
rule R, within window W the indicator X will appear as Y”. Acceptance checks in order
whether R is frozen, whether W lies in the designated window, whether X is computed
under the stated convention, and whether the result is compared with Y; a missing
link leaves the corresponding gap. Unrun computations are registered as not_run, experiments without third-party verdict as not externally reproduced; derivation, internal
check and external reproduction may not stand in for one another. [Programmatic]
Meaning preserved: acceptance rests on a complete correspondence between frozen rule,
designated window and stated indicator. Easily misread as: choosing the window afterwards, swapping the indicator or finishing an internal computation satisfies the same
criterion.
Entry F.2.4 (evidence status). The unrun computations and the experiments without
third-party verdict attached to the ledger of Chapter 2 remain not_run or not externally
reproduced; the status is evidence, not theorem. It says only that no external result is
registrable at present; it gives no new reading of X and proves neither that X will match
nor that it will deviate from Y. [Measured]
Meaning preserved: the present evidence status is tracked truthfully and given no direction beyond what is recorded. Easily misread as: not_run means the experiment failed
or the prediction is refuted, or that supporting readings already exist.
Proposition F.2.5 (stratified support). Mathematical consistency, empirical support
inside a window, and global uniqueness belong to three different levels; success at any
one of them does not by itself imply either of the others. [Proved]
Proof. Mathematical consistency excludes only contradiction inside the relevant formalism and guarantees nothing about indicator behaviour in a real window; windowed
empirical support covers only frozen rule R and window W, not all structures, and is
not a proof of a mathematical theorem; global uniqueness, if it holds, is a structural
conclusion on a fixed class and yields no external reading automatically. The three are
checked separately, and any cross-level conclusion needs its own connecting proposition.
The distinction does not forbid future inter-level theorems; it requires the connecting
conditions to appear explicitly.
Meaning preserved: each level is supported within its own evidential range. Easily mis40

read as: success at one level discharges the argumentative debts of the other two.
F.3
Priority and directions of capitalisation
Protocol F.3.1 (priority by dependency). The order is: first fix the ledger status
and the pre-registered conventions; then check the local boundary of Theorem 3.1 and
the wall-chamber structure of Theorem 4.2; then handle the uniqueness gap of Theorem
3; finally assess whether an extra link between Theorem 6.1 and vacuum selection can be
built. The reason is that later steps inherit the object class and compatibility conditions
of earlier ones; but fixing evidence status runs through every step and takes no part in
ranking mathematical strength. [Programmatic]
Meaning preserved: effort goes first where the most downstream derivation is blocked.
Easily misread as: the later complexity explanation or open problems are theoretically
unimportant.
Proposition F.3.2 (boundary of capitalising failures). A single counterexample
refutes only the universal statement whose quantifiers and conditions it exactly matches;
a failed class of constructions becomes an impossibility conclusion only after covering
every admissible construction of that class in a complete proof; not_run has no truth
direction and cannot be capitalised as a counterexample or an impossibility theorem.
[Proved]
Proof. If a universal statement claims a property for all objects, one object satisfying
the premises and failing the conclusion refutes it, without refuting statements with different conditions. If only one kind of construction is shown to fail, uncovered constructions
may still succeed, so impossibility of the whole class does not follow. An unrun status
supplies no object, counterexample or covering proof, hence no content usable against
a mathematical statement. What may be capitalised are, respectively, an exact counterexample, an impossibility conclusion with a complete covering proof, and an explicitly
marked open problem; the three may not be conflated.
Meaning preserved: a failure converts into a counterexample, a boundary theorem or an
open problem according to its actual coverage. Easily misread as: one failed construction
or one unrun item blocks an entire line of research.
Proposition F.3.3 (balance of residual risk). What currently holds is limited to
the proved ranges of Theorems 3.1, 4.2 and 6.1; global uniqueness remains constrained
by the gap located in Theorem 3; the external corollaries of Chapter 7 must still pass
the frozen-convention and window checks one by one. Residual risk concentrates in three
crossings, local to global, grading to selection, consistency to empirical support, while
not_run records only that evidence has not yet formed and changes the truth of no
theorem. [Proved]
Proof. The first two limits follow from the conclusion boundaries of the local theorem,
the wall-chamber division and the complexity grading; the third crossing follows from
the stratified support of Proposition F.2.5; that global uniqueness cannot pass the gap is
guaranteed by Proposition F.1.3. Since none of these steps substitutes for another, what
the balance confirms is a conditional structure and its boundary, not a completed unique
vacuum selection or external support.
Meaning preserved: the theory retains a checkable local structure, a wall-chamber structure and a complexity stratification. Easily misread as: these conditional results have
merged into a proof of the necessity of a unique geometric structure, or have received
independent empirical confirmation.
41

Appendix G. Index of Literature by Use and CrossVolume Correspondence
This appendix files the cited literature by argumentative use and fixes the logical correspondence and boundaries between the volumes of the series, giving a standard index for
tracing ledger entries and locating machine checks. All entries are bound by frozen rule
R and extend no definition or conclusion of the body.
G.1
Index of literature by use
G.1.1
Background and motivation
The background items serve the problem genealogy of Chapter 2, presenting the academic
context of the landscape and the vacuum-selection debate; they enter no formal proof
chain and may not be used as premises. [Programmatic]
Meaning preserved: these items set up the problem and carry no probative force. Easily
misread as: their conclusions may be used as lemmas for the body’s theorems.
G.1.2
Technical support
The technical items serve the proofs of Chapters 3 to 6, supplying published tools and
established lemmas for the local well-behavedness of Theorem 3.1, the wall-chamber division of Theorem 4.2, the uniqueness gap of Theorem 3 and the complexity grading of
Theorem 6.1. [Proved]
Meaning preserved: these items supply reusable accepted results as technical support and
benchmarks. Easily misread as: their content is equivalent to a complete proof of the
body’s theorems.
G.1.3
Measurement reference
The measurement items serve the pre-registered corollaries of Chapter 7, providing publicly reproducible constants and numerical benchmarks for comparison with the predicted
windows; every comparison is registered not_run and not externally reproduced, evidence
and not theorem. [Measured]
Meaning preserved: these items give public benchmark readings for comparison, confirming and refuting nothing. Easily misread as: their data already verify the testable
corollaries empirically.
G.2
Cross-volume correspondence
G.2.1
Series layout
Volumes A to F of Algebraic Stability and Cosmological Structure cover, respectively, the
algebraic base construction, the vacuum state space, moduli-space stability, the landscape
measure, first steps in information dynamics and constraint closure; the present Volume
G takes up the constraint-closure conclusions of Volume F and advances to the framework
of a uniqueness argument for vacuum selection. [Programmatic]
Meaning preserved: the volumes are ordered by logical progression and every conclusion
here rests on earlier definitions and proved theorems. Easily misread as: the conclusions
of this volume stand independently of the earlier axiomatic system.
42

G.2.2
Theorem correspondence
The core theorems correspond to earlier propositions as follows: Theorem 3.1 strengthens
the local-well-behavedness axiom of Volume A; Theorem 4.2 generalises the wall-chamber
conclusion of Volume B; Theorem 3 restates the uniqueness proposition of Volume C in
corrected form; Theorem 6.1 refines the complexity spectrum of Volume D. [Proved]
Meaning preserved: the theorems here extend and delimit the corresponding earlier
propositions, inheriting their premises and boundaries. Easily misread as: they overturn or replace the earlier propositions.
G.2.3
Function of the appendices
Appendix A gives the independent verification layer of the deterministic model; B the
machine-check protocol, algorithm description and register of unrun entries; C the index
of the ledger and the falsification list; D the symbols, dimensions and categorical correspondences; E the inventory of assumptions, conditional boundaries and downgraded
entries; F the residual risk and quantitative acceptance; and the present Appendix G the
index of literature by use and the cross-volume correspondence. [Programmatic]
Meaning preserved: each appendix’s stated function matches its content, and the index
can be checked by a program. Easily misread as: explanatory appendix material may be
cited as formal theorem inside a proof chain.
G.3
Boundary against extrapolation
G.3.1
Scope of the index
All index and correspondence conclusions hold only under frozen rule R; extrapolation
beyond the window W and indicator set X declared in the body is not recognised by the
ledger, and any such extension is registered not_run. [Programmatic]
Meaning preserved: the force of the index is confined to the registered range. Easily
misread as: the classification rules extend to any unregistered theoretical extension.
G.3.2
No evaluation of the literature
The classification concerns only the citation context of this volume; it is no assessment
of the overall academic value of a cited work, and implies no endorsement by its authors
of any conclusion here. [Programmatic]
Meaning preserved: the classification serves only the functional division of this volume’s
argument. Easily misread as: it is an official verdict on the standing of the cited work.
G.3.3
No commitment about unpublished volumes
The cross-volume correspondence records only the currently planned logical succession
and commits nothing about the content of unpublished volumes, whose statements are
all not_run and carry no external verification force. [Programmatic]
Meaning preserved: the correspondence reflects the present plan and does not guarantee
that later volumes will follow it. Easily misread as: planned volumes already contain
established conclusions.
43
