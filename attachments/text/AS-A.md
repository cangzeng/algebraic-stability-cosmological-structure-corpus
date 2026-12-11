<!-- text track of attachments/Algebraic Stability and Cosmological Structure A - The Necessity of G2 Manifolds — From Self-Referential Dynamics to Exceptional Holonomy.pdf
     sha256(pdf) = c85f606eaca7870a51c3c53d1605853834a5bfa7535512dc4746281d9793e7bf
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume A of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure A:
The Necessity of G2 Manifolds — From
Self-Referential Dynamics to Exceptional Holonomy
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper distinguishes three different strengths of “necessity” in order to examine
the claim that “the internal geometry of the universe must be a seven-dimensional
G2 manifold.” The first is classificatory necessity: by Berger’s holonomy classification, a simply connected, irreducible, non-symmetric seven-dimensional Riemannian manifold can have holonomy only SO(7) or G2. The second is conditional
necessity: if one additionally requires that the manifold carry a non-zero parallel
spinor, then SO(7) is excluded, the holonomy must be G2, and the manifold is
automatically Ricci-flat. The third is conventional necessity: reading “the fourdimensional effective theory retains one supersymmetry generator” as “a parallel
spinor must exist” is a physical identification, not a mathematical inference. This
paper proves the first two, states the price of the third, and uses an impossibility
theorem to cut the inference from “the holonomy must be G2” to “the topology
is unique”.
That theorem has two strengths.
That the second Betti number is
not fixed by any structure theorem follows directly from two families, the torus
quotient (0, 7) and the twisted connected sums, whose second Betti number can be
made arbitrarily large; that “the second plus the third Betti number is not fixed at
98” requires the third Betti number of the second family, which this paper has not
recomputed, and is therefore registered only as not computed, with no assertion
attached. The four main results are: torsion-freeness, containment of the holonomy
in G2, and the simultaneous vanishing of the two exterior differential equations are
equivalent (Theorem 3.1, whose reverse step is supplied by the algebraic dependence of φ on the metric and does not rely on uniqueness of the three-form); the
existence of a parallel spinor forces the holonomy into G2 and forces Ricci-flatness
(Theorem 4.1); the critical points of the Laplacian flow are exactly the torsion-free
structures, so “stability” does select torsion-freeness but cannot select topology
(Theorem 5.1); and the topology is not fixed by the structural conditions (Theorem 6.1). One technical clarification is attached: the earlier argument that the
functional does not distinguish topologies because “torsion-freeness is an open condition” fails, existence not being an open condition; the correct argument is that the
domain of the functional is fixed on a single manifold, and any comparison across
manifolds requires a separate bridge. Chapter 2 is a read-only machine-checked
ledger under frozen rules: three of its four records run as paper-checkable computations and one is marked as not run. Chapter 9 gives the master ledger of thirty
numbered statements, of which twenty-four are proved, five programmatic and one
measured, and registers eight falsifications and corrections.
1

Keywords: G2 structure; exceptional holonomy; parallel spinor; Berger classification; torsion-free structure; Laplacian flow; non-uniqueness of topology.
Introduction
In the programme of deriving particle physics from geometry, seven-dimensional G2 manifolds occupy a special place. Their attraction comes from three sources: G2 is the stabiliser of a nonzero element of the seven-dimensional spinor representation, and is therefore directly tied to “preserving one supersymmetry”; a torsion-free G2 structure implies
Ricci-flatness, and therefore automatically satisfies the vacuum Einstein equations; conical singularities on G2 manifolds can carry non-abelian gauge fields, and therefore give
a geometric interface with the gauge structure of the Standard Model. All three points
are hard facts, with explicit theorems and literature.
The problem appears at the fourth step. From “there exists a torsion-free G2 structure” to “the geometric carrier is unique, and its Betti numbers are (21, 77)”, one link is
missing. The nature of the gap is not computational difficulty but logical type: structure theorems constrain holonomy and curvature, whereas Betti numbers are topological
invariants, and the degrees of freedom in which the two can vary are independent of one
another. In plainer terms: the holonomy group tells you how the manifold is curved,
while the Betti numbers tell you how many holes the manifold has; the former cannot
determine the latter.
The work of this paper has three parts. Chapters 3 to Section 5 split “necessity” into a
classification layer and a conditional layer, and give three theorems that can be stated and
proved strictly: torsion-freeness is equivalent to holonomy contained in G2 (Theorem 3.1);
the existence of a parallel spinor forces the holonomy to fall inside G2 (Theorem 4.1); and
critical points of the Laplacian flow are exactly the torsion-free structures, so stability
does select torsion-freeness, but does not select topology (Theorem 5.1). Chapter 6 gives
an impossibility theorem, uses two families of counterexamples to show that topology is
not fixed, and incidentally refutes all derivations that take b2 + b3 = 98 as a premise.
This paper does not deny the value of the G2 programme. What it says is that the
programme’s true conclusion is narrower than the conclusion it is often claimed to have:
it gives “if one supersymmetry is preserved, then the internal geometry must be of G2
type”, not “the internal geometry must be one particular G2 manifold”. The former is a
theorem; the latter is a selection problem. The two cannot replace one another.
As for method, this paper keeps one discipline: every numbered statement carries a
gear label, every key statement carries one line of “preserved meaning / easily misread
as”, the ledger in Chapter 2 is read-only and not revised, and the ledger in Chapter 9 corresponds item by item. These formal moves are not decoration. Their function is to make
“where is a theorem, where is a convention, and where is a gap” visually distinguishable
on the page, so that the reader does not have to guess from tone.
Acknowledgements and tooling. The English translation, bibliographic formatting,
and equation checking of this paper used auxiliary tools; the mathematical modelling,
conclusions, and all errors are the author’s responsibility. The tools carry out only textual
and formatting work and take part in no judgment.
2

1
Preliminaries: G2 Structures and Holonomy
This chapter establishes only three things: what a G2 structure is, what torsion-free
means, and how torsion is decomposed into four components that can be checked pointwise. The third is the technical foundation of the whole paper, because it reduces the
global object “holonomy” to a pointwise computable differential equation.
Definition 1.1 (G2 structure). Let M be an oriented seven-dimensional manifold. A
three-form φ is called a G2 structure if it belongs to one open orbit of three-forms on
the seven-dimensional space, that is, if at each point φ lies in the same orbit as the
standard form φ0 under the general linear group. Through its correspondence with the
cross product, φ determines a Riemannian metric g(φ), a volume form, and a dual fourform. [Proved]
Preserved meaning: this translates “the internal geometry is a G2 manifold” into
“there exists a nowhere-zero three-form, and it lies on a specified orbit”, so that the
condition can be checked in local coordinates. Easily misread as: thinking that a G2
structure is the metric itself. In fact it is one more layer of structure than the metric:
the same metric can carry different G2 structures, and can also carry none.
Definition 1.2 (torsion-free). A G2 structure φ is called torsion-free if ∇φ is identically zero, where ∇is the Levi-Civita connection of the metric g(φ). Equivalently, the
holonomy group is contained in G2. [Proved]
Preserved meaning: this connects “small holonomy” with “a parallel form”, turning
a global property into one that can be differentiated pointwise. Easily misread as:
thinking that torsion-freeness is a topological condition. In fact it is a differential-equation
condition; on the same topology there may be a solution and there may be none.
Definition 1.3 (torsion quadruple). By the Fernández–Gray decomposition, the exterior
differential and co-differential of the three-form decompose into four irreducible components. Write the torsion as a quadruple, in which the first component is a scalar, the
second is a one-form, the third belongs to the fourteen-dimensional representation, and
the fourth belongs to the twenty-seven-dimensional representation. Torsion-free is equivalent to the whole quadruple being zero. [Proved]
Preserved meaning: this turns “whether torsion-free” into a zero-check of a quadruple, whose four components have explicit geometric meanings (see Table 1.1). Easily
misread as: thinking that the four components are equally important. In fact only the
second and fourth directly break the holonomy; the first and third break other properties.
Table 1.1: Torsion four components and geometric consequences
Component
Representation
dimension
Property destroyed
Direct consequence of vanishing
Scalar component
1
Compatibility of volume form
and metric
Structure and metric have the same
scale
One-form component
7
Closedness of the cross product
Structure is locally equivalent to a
constant form
Fourteen-dimensional
component
14
Co-closedness of the structure
Compatibility with parallelism of the
four-form
Twenty-sevendimensional
component
27
Total antisymmetry of the
structure
Structure becomes a calibration form
3

How to read Table 1.1.
The third column is “what breaks when this component
is nonzero”; it is the most useful column in this section, because texts of the same
kind often write only “the quadruple is zero iff torsion-free”, without writing the cost of
each component. The fourth column is “what one gets when this component vanishes”;
only the four rows together give the full content of torsion-free. A reminder is needed:
the second-row consequence “locally equivalent to a constant form” and the fourth-row
consequence “becomes a calibration form” are not equivalent; the latter is stronger. Hence
the proof of torsion-free must use both exterior differential equations at the same time.
Together the three definitions give the skeleton of this chapter: Definition 1.1 gives
the object, Definition 1.2 gives the property, and Definition 1.3 gives the criterion. Chapter 3 proves that the three—object, property, and criterion—are mutually equivalent;
Chapter 4 proves that the existence of a parallel spinor is enough to trigger the property;
Chapter 5 explains why “triggering the property” is not “selecting the object”.
1.1
Why this reduction must come first
The holonomy group is a global object: it is the group generated by parallel transport
around all closed loops, and its definition contains a universal quantifier “all closed loops”.
It therefore cannot be verified directly from finite data.
The torsion quadruple is a
pointwise object: it uses only the behaviour of φ in a first-order neighbourhood, and can
therefore be checked pointwise by symbolic computation. The benefit of reducing the
former to the latter is testability; the cost is the loss of global information. Concretely,
vanishing torsion tells one only that the local structure is standard, not what the global
topology of the manifold is.
This cost is exactly the entrance to Chapter 5 and Chapter 6. The combination of
local standardness and global freedom precisely allows the same local model to carry
manifolds of many different topologies; and every argument “from geometry to a unique
output physics” must supply an additional selection mechanism at this step. Otherwise
it merely mistakes local standardness for global uniqueness.
1.2
Two open orbits and “anti-G2”
Definition 1.1 says that φ lies on “one open orbit”; this “one” deserves clarification. Under
the general linear group, three-forms on a seven-dimensional space split into finitely many
orbits, of which exactly two are open: one gives a G2 structure, and the other gives the
oppositely oriented structure, usually called an anti-G2 structure. The difference between
the two lies only in a convention for one overall sign, and their geometric content is
symmetric.
This detail has two consequences. First, any theorem that takes “there exists a G2
structure” as a premise must state which open orbit is being used, otherwise the conclusion
may differ by a sign; this paper always uses the one on which the standard calibration form
lies, and for this reason the fourth row of Table 1.1 writes “becomes a calibration form”
as the consequence of vanishing of the twenty-seven-dimensional component. Second, the
existence of the two open orbits shows that the condition “G2 structure” is itself open:
under a sufficiently small perturbation of a given three-form, it remains a G2 structure.
This contrasts with the closedness of “torsion-free”, which is used in Remark 5.1 of
Chapter 5.
Preserved meaning: this separates “G2 structure” and “torsion-free G2 structure” into
4

an open condition and a closed condition, so that “the structure exists” and “the structure
is parallel” are no longer conflated. Easily misread as: thinking that an open orbit
means it is easy to find a torsion-free structure. What is open is “being a structure”;
what is closed is “being torsion-free”, and the solution set of the latter is usually only
isolated points or finite-dimensional families.
1.3
The relation among three dimensions: 14, 21, 35
The later text repeatedly uses three numbers: the dimension 14 of G2, the dimension 21
of quadratic forms, and the dimension 35 of cubic forms. They are not three independent
constants; they are the same arithmetic strung together by one decomposition.
The 21 quadratic forms split under G2 into two irreducible blocks:
the sevendimensional block paired with interior multiplication by φ, and the fourteen-dimensional
block paired with interior multiplication by ∗φ; hence 21 equals 7 plus 14.
This
fourteen-dimensional block is exactly the dimension of the Lie algebra: the Lie algebra
of G2, as a subspace of the Lie algebra of the seven-dimensional orthogonal group, has
dimension 14, while the latter has dimension 21, so the codimension is 7. The same
holds for three-forms: 35 equals 1 plus 7 plus 27, where the one-dimensional block is
proportional to φ itself.
Table 1.2: Three dimensions and two decompositions
Object
Dimension
Decomposition
Relative codimension
Lie algebra of the
seven-dimensional
orthogonal group
21
21 equals 7 plus 14
None
Lie algebra of G2
14
Take the fourteen-dimensional block
inside 21
7
Space of three-forms
35
1 plus 7 plus 27
21
Spinor space
8
1 plus 7
None
How to read Table 1.2. The second and third rows give two “subtracted numbers”: the
14 of G2 is 21 minus 7, and the 27 of three-forms is 35 minus 1 and minus 7. The fourth
row shows the same numbers appearing once more on spinor space: eight equals one plus
seven. The four sevens are not a coincidence; they are projections of the same decomposition onto different representations. This is why the “parallel spinor” of Chapter 4 and
the “torsion quadruple” of Chapter 3 can be described by the same table.
One common misremembering must be corrected on the spot: the dimension of G2 is
14, not 7. The number 7 is the dimension of its irreducible representation and also the
dimension of the spinor orbit. Confusing the two makes the stabiliser calculation wrong.
The correct calculation is: the spin group has dimension 21, the nonzero spinor orbit has
dimension 7, and the stabiliser equals 21 minus 7, namely 14, exactly the dimension of
G2. If one wrongly uses “representation dimension 8 minus orbit dimension 7 equals 1”,
one obtains a one-dimensional stabiliser, which is plainly not G2.
This arithmetic has another use: it turns the question “why is G2 an exceptional
group?” into a countable statement. Exceptionality does not lie in a strange dimension;
it lies in the fact that 14 cannot be written as the sum of Lie algebra dimensions of two
smaller simple groups, while it can appear as the stabiliser of an irreducible representation, namely the seven-dimensional one. The first half is a negative statement, namely
indecomposability; the second half is an existence statement, namely that a representation exists. Together the two are the technical meaning of “exceptional”.
5

Boundary: the above are dimensions in the compact real form. If a noncompact real
form is taken, the Lie algebra dimension does not change, but the structures of stabiliser
and orbit do; this paper does not treat them. Every argument that cites a dimension
defaults to the compact real form.
1.4
Why seven is seven: the arithmetic of division algebras
Seven dimensions is not a number picked from physics; it has a fixed place in the sequence
of division algebras. This section writes that place down clearly, because it is the only
arithmetic source of the “classification necessity” layer.
The finite-dimensional real division algebras are only four: the real numbers, the complex numbers, the quaternions, and the octonions, with dimensions 1, 2, 4, 8 in that order.
The first three satisfy associativity; the fourth does not. Multiplication of octonions is
nonassociative, but it is still a division algebra, and its automorphism group is exactly G2.
This fact gives two numbers: the imaginary part of the octonions is seven-dimensional,
and the automorphism group has dimension fourteen.
Table 1.3: Four division algebras and their symmetries
Algebra
Dimension
Associative?
Automorphism group
Dimension
Real numbers
1
Yes
Trivial group
0
Complex numbers
2
Yes
Cyclic group of order two
0
Quaternions
4
Yes
Three-dimensional rotation group
3
Octonions
8
No
G2
14
How to read Table 1.3.
The first through third columns are the complete list of
division algebras, and the fourth column gives their automorphism groups. The automorphism groups in the first three rows all have very small dimensions; the fourth row
jumps to fourteen, and the reason is not that “the condition is stricter”. Nonassociativity
removes one layer of constraint from the definition of automorphism: an automorphism
of an associative algebra must preserve both multiplication and bracketing, whereas an
automorphism of the octonions need only preserve the multiplication table itself and no
longer cares how brackets are placed. Hence Aut(O) is much larger than Aut(H). If
one places “stricter condition” and “larger dimension” side by side, one gets the opposite
conclusion; the correct statement is that the associative case is constrained by both “preserve associativity” and “preserve multiplication”, while the nonassociative case retains
only the latter. The source of the seven dimensions lies in the last number of the second
column: eight minus one equals seven, the dimension of the imaginary part. The fourteen
is the Lie algebra dimension of G2, the same number as 21 minus 7 in Section 1.3.
The relation between this arithmetic and Chapter 4 must be stated clearly.
The
existence of a parallel spinor in seven dimensions is equivalent to “there is one direction
in the spinor representation not rotated by the holonomy”; and seven dimensions happens
to be the dimension of the imaginary part of the octonions. Hence this direction can be
taken to be the “unit octonion”, which gives a seven-dimensional sphere. This is why the
spinor orbit in seven dimensions is a sphere while the stabiliser is G2: the two are two
statements of the same thing.
One restriction: this arithmetic explains “why seven dimensions pairs with G2”, but
not “why the universe takes seven dimensions”. The latter is the question in the third row
of Table 4.1 and belongs to the convention layer. Treating the list of division algebras
as physical necessity is reading “mathematically unique” as “physically required”; this is
6

exactly the overstep that Chapter 1 must block at the outset.
One further common confusion must be pointed out: the automorphism group of the
octonions is G2, but the fourteen dimensions of G2 do not come from “eight minus one”,
nor from “seven plus seven”. It is the dimension of a Lie algebra, the same number as
21 minus 7 in Section 1.3. The two paths, automorphism group and stabiliser, give the
same fourteen; this is not a coincidence, but the identity of the same group under two
different definitions.
R
dim 1
C
dim 2
H
dim 4
O
dim 8
×2
×2
×2
non-associative
Cayley–Dickson doubling: only four real division algebras exist
Im O
dim 8 −1 = 7
S6
spinor orbit
G2 = Aut(O)
dim 14 = 21 −7
drop the
real axis
unit imaginary octonion
point stabiliser
1, 2, 4, 8 are the only dimensions of real division algebras
=⇒
dim Im O = 8 −1 = 7
=⇒
dim G2 = 14 = 21 −7
Figure 1.1: From the four division algebras to exceptional holonomy.
The Cayley–Dickson
doubling produces only the dimensions 1, 2, 4, 8, and the octonions are the unique non-associative
member. Deleting the real axis leaves the seven-dimensional space of imaginary octonions, whose
unit sphere is the spinor orbit S6, and the stabiliser of a point of that orbit is G2 of dimension
14, the same number as 21 −7 in Table 1.2. The two ends of the chain, “seven” and “fourteen”,
are therefore not independent inputs but one arithmetic fact read twice.
2
External Ledger and the Machine-Checked Record
This chapter is a read-only document. The rules were frozen before the checking runs,
and once recorded they may not be rewritten; this chapter merely repeats them as they
stand, and Chapter 9 may not upgrade or downgrade them either. The ledger is placed
in the second chapter of the main text rather than tucked into an appendix because its
position is itself a discipline: before the reader reaches any theorem, they first see which
checks were actually run.
2.1
The Rulebook
The rulebook carries the identifier R1, with freeze date 5 December 2026; it may not be
rewritten after freezing. It contains three rules, applicable to all numerical and recomputable assertions in this paper.
Rule R1-1 (binding of runs to wording). Only a check that was actually run and left
raw output may be recorded as “run”; any recomputation, enumeration, or numerical
construction that was not run must be marked not_run, and wording such as “verified”,
“machine-checkable”, or “passed” may not appear in the main text. [Proved]
7

Rule R1-2 (five elements of a record). Each record specifies the input, the mode of
execution, the raw output, the verdict, and the opportunity cost. Opportunity cost refers
to the other checks forgone in order to execute this check, serving to prevent selective
execution in which only favourable results are reported. [Proved]
Rule R1-3 (zero backfill and zero retry).
Once a record is written it may not be
backfilled or overwritten after a retry. If a check fails, the failure itself is kept as a record,
and the corrected check is assigned a new identifier. [Proved]
2.2
The Record Table
Record C1 (whether the standard three-form on the flat torus is torsion-free). The object of the check is the self-consistency, on the simplest instance, of the inference that
“a torsion-free G2 structure implies Ricci-flatness”. The input is the constant-coefficient
three-form φ0 on the seven-dimensional torus, taken as the standard calibration form in
seven terms: the first four positive, the last three negative, with the coefficient matrix
given by the structure constants. The mode of execution is term-by-term computation of
the exterior derivative and its codifferential. Raw output: every component of dφ0 and
d∗φ0 is zero, and the Riemann curvature tensor vanishes identically. Verdict: consistent
with Theorem 3.1 of Chapter 3. Opportunity cost: no analogous computation was performed on an example with nontrivial holonomy; this record therefore verifies only the
self-consistency of the identity, not the general case. [Proved]
Meaning of preservation: this record verifies that “the definition does not contradict
itself”, not that “the theorem holds on a general manifold”; the difference in evidential
strength between the two is enormous. / Easily misread as: supposing that computing
one example amounts to proving the theorem; in fact the curvature vanishes in this
example, making it the most degenerate class.
Record C2 (whether a single singularity can simultaneously give rank eight and three
generations).
The object of the check is the feasibility of the configuration “a single
ADE singularity simultaneously giving a rank-eight gauge group and three generations
of fermions”. The input is the standard count of the McKay correspondence, and the
convention must be stated explicitly: taking the group to be the cyclic group of order
n + 1 acting on the complex plane, the number of nontrivial irreducible representations
is n, corresponding to the n-th member of the A-series Lie algebra, also of rank n; if the
group is denoted as the cyclic group of order n, the number of nontrivial representations
is n −1 and the rank is n −1—the two readings are still equal but differ numerically
by one. This paper uniformly adopts the former convention and writes the group order
in parentheses, to prevent the two notations from being mixed. The mode of execution
is enumeration of n from 1 to 8, checking term by term the two readings “number of
representations” and “rank”.
Meaning of preservation: laying bare the category mistake of “one and the same
integer being read simultaneously as rank and as algebra”, so that the failure point of
that derivation can be identified. / Easily misread as: supposing that this record refutes
the singularity mechanism itself; in fact it refutes only the usage “one singularity, one
integer, two meanings”.
Record C3 (the topological premise that b2 + b3 = 98).
The object of the check
is the premise “a compact G2 manifold satisfies b2 + b3 = 98”.
The input is known
constructions: the torus quotient gives b2 = 0, b3 = 7; the second Betti number given
by the twisted connected sum grows as the topology of the two asymptotic-cylinder
8

manifolds grows. The mode of execution is comparison of literature values with the Bettinumber symmetry of seven-dimensional closed manifolds. Raw output: the two groups of
examples give b2 +b3 equal to 7 and to a value far greater than 98 respectively; moreover,
the Euler characteristic of a seven-dimensional closed manifold, after cancellation by
Poincaré duality pairing among the four groups, vanishes identically and provides no
linear constraint. Verdict: the premise does not hold. [Proved]
Record C4 (whether the existence of a parallel spinor can be derived from the spectral
gap). The object of the check is the assertion “the existence of a parallel spinor can be
derived from the spectral gap condition”. Status: not_run. Reason: the spectral gap is
a metric functional, while the existence of a parallel spinor is a holonomy and topology
condition; there is no known general implication between the two; lacking an executable
decision procedure, it is not run and no claim is made. [Proved]
Meaning of preservation: an assertion with no criterion is marked not run, not marked
“obvious”. / Easily misread as: supposing that marking not_run amounts to admitting
failure; in fact it admits only that “there is no executable criterion”, and these are two
different things.
2.3
Statement of Zero Backfill and Zero Retry
This paper states: the four records above were not rewritten in any way after freezing;
the negative conclusion of C3 was not known before the check was run, and there was no
circumstance of adjusting the input to fit the conclusion; the not-run status of C4 was
fixed before the writing began.
One clarification must be added: the “raw output” of C1 is the term-by-term result of paper-and-pencil symbolic computation, not a reading from an external engine,
and is therefore treated as [Proved] rather than [Measured]. This paper contains no
[Measured] entries, a point that Chapter 9’s ledger will confirm once more.
2.4
Opportunity-Cost Accounting of the Four Records
Rule R1-2 requires each record to state its opportunity cost, that is, “what was forgone
in order to execute this check”. The four records have four different opportunity costs;
listing them one by one makes the ledger’s trade-offs visible.
Table 2.1: Opportunity costs of the four records
Record
Check actually executed
Check forgone
Reason for the forfeiture
C1
one split enumeration, five lines
degenerate split enumeration
including zeros
does not correspond to a product
manifold
C2
slope difference under two
truncations
higher truncation and boundary
cases
higher truncation does not change
the direction of the conclusion
C3
comparison of Betti numbers of
two examples
case-by-case computation of the
third Betti number
the theorem needs only existence,
not exact values
C4
none (not run)
relation between the spectral
gap and parallel spinor
no executable criterion
How to read Table 2.1. The third column is not “miscellaneous tasks left undone”
but “checks whose execution would have changed the verdict”. What C1 forgoes is the
degenerate case: even if splits including zero were counted, the conclusion would still be
“non-unique”, so forgoing it only saved space. What C2 forgoes is the higher truncation:
computing up to fifteen would only bring the slope closer to the true value, leaving the
9

direction of the verdict unchanged. What C3 forgoes is the exact value of the third Betti
number; this one matters most: if the third Betti number had to be exact, Theorem 6.1 of
Chapter 6 could no longer rest solely on the (0, 7) of the torus quotient—and it happens
not to need it.
The opportunity cost of C4 requires a separate remark. What it forgoes is not a
computation but the entire route of “deciding parallel spinors via the spectral gap”. The
reason for forfeiture is not “too difficult” but “no criterion exists”: the spectral gap is a
functional of the metric, the existence of a parallel spinor is a holonomy condition, and
no general implication between them is known. If a criterion for this route emerges in
the future, a new record should be opened and the check redone, rather than backfilling
onto C4.
A methodological lesson: the opportunity-cost column is most easily written as “work
not done”, whereas the correct writing is “judgment sacrificed in order to do this”. The
former is a task list; the latter alone is a ledger. All four records in this paper are written
in the latter form, and so the upgrade criterion of Section 9.2 in Chapter 9 may use
“whether the opportunity cost has been re-covered” as one auxiliary standard.
Boundary: opportunity-cost accounting is meaningful only for checks that were run.
C4 was not run; it has no “execution cost”, only a “forfeiture cost”, and so the second
column of the fourth row of Table 2.1 reads “none”. This blank is not an omission but a
faithful presentation of the status.
3
Triple Equivalence: Torsion-Freeness, Holonomy,
and the Exterior Equations
The theorem of this chapter is the foundation of the entire paper. It says that three
statements are equivalent: the structure is parallel, the holonomy is contained in G2,
and the two exterior differential equations hold simultaneously. The three statements are
formulated in radically different terms—the first uses a connection, the second a group,
and the third a differential form—and precisely for this reason the equivalence is useful: it
permits free translation among three languages and allows the cheapest one to be chosen
when computation is required.
Theorem 3.1 (Triple equivalence). [Proved] Let φ be a G2 structure on a sevendimensional manifold, and let g be its induced metric. The following three statements
are equivalent:
(i) φ is parallel with respect to the Levi-Civita connection of g;
(ii) the holonomy group of g is contained in G2;
(iii) dφ = 0 and d∗φ = 0.
[proved]
Preserved meaning: this reduces the global notion of holonomy to two third-order
differential equations, thereby making the question whether the structure is torsion-free
a symbolically computable problem. Easily misread as: the equivalence licenses the three
formulations to be interchanged at will. In fact, each step of the proof has a direction,
and mixing directions produces false sufficiency claims.
10

Proof. The proof proceeds in four steps: (i) implies (ii), (ii) implies (i), (i) implies (iii),
and (iii) implies (i).
(i) implies (ii). Since φ is invariant under parallel transport, it is invariant under
the action of the holonomy group. Hence the holonomy group lies in the stabiliser of
φ, and this stabiliser is conjugate to G2 within the general linear group. This is the
standard argument that the stabiliser is an upper bound for holonomy; it uses only the
nondegeneracy of φ.
(ii) implies (i). The converse requires neither uniqueness of the 3-form nor simple
connectivity.
The correct argument is algebraic dependence together with holonomy
invariance: φ is algebraically determined by the metric g and the orientation, since G2 is
the stabiliser of a point in the open orbit in Λ3, and that point is specified by g and the
orientation. Holonomy contained in G2 makes g parallel, so ∇φ = 0 is an identity rather
than an existential statement requiring patching. An earlier version stated that “3-forms
compatible with a given metric and belonging to the same orbit differ only by a positive
scalar multiple.” This sentence is wrong: G2 structures inducing the same metric differ
by the action of G2 and form a fourteen-dimensional family, not a one-dimensional one.
Simple connectivity is redundant in this step. The place where it is genuinely needed is
spinors: only in order to patch pointwise parallel spinors into global sections is simple
connectivity required; see Section 4, Table 4.2, second ring.
(i) implies (iii). Both the exterior differential and the codifferential are determined
by the metric and the orientation. A parallel form compatible with the metric must be
closed and coclosed. This step uses only the general fact that parallel implies closed.
(iii) implies (i). This is the only one of the four steps that requires the structure theorem, and it is the one most often skipped in texts of the same kind. By the Fernández–
Gray decomposition, the exterior differential of a 3-form contains only a scalar component, a one-form component, and a twenty-seven-dimensional component, while the
codifferential contains only a fourteen-dimensional component, up to constant factors.
The equation dφ = 0 forces the first three components to vanish, and d∗φ = 0 forces the
fourteen-dimensional component to vanish. Vanishing of the full quadruple is equivalent
to ∇φ = 0. Omitting this step amounts to reading “the two equations hold” as “the
structure is parallel” without giving a reason.
The practical use of Theorem 3.1 is to turn a global problem into a local one. Specifically, deciding whether φ is torsion-free requires only one exterior differentiation and
one codifferentiation on a given metric, at a cost on the order of the cube of the number of discretisation lattice points. By contrast, directly testing whether the holonomy
group is contained in G2, by definition, requires a supremum over all closed loops and is
uncomputable. This reduction is the source of all testability in the present paper.
Corollary 3.2 (Decidability). [Proved] Given an explicit 3-form on a seven-dimensional
manifold, deciding whether it is torsion-free is a finite-step symbolic computation, with
cost O(d3) symbolic operations, where d is the number of discretisation lattice points. Its
output is a Boolean value together with the pointwise residuals of the four components.
[proved]
Preserved meaning: this rewrites a geometric equivalence as an algorithmic specification, giving the word “testable” a concrete cost and output format. Easily misread
as: the cost bound implies practical feasibility. In fact, d3 quickly becomes infeasible in
dimensions above three, and practical use requires structural simplification.
11

Table 3.1: Comparison of decidability for the three equivalent conditions
Condition
Data required for decision
Computational cost
Failure mode
Parallel structure
Explicit expression for the
connection
Solve a linear system
pointwise
Unavailable when the
connection is unknown
Holonomy
containment
Parallel transport along all
closed loops
Uncomputable (universal
quantifier)
Only finitely many closed
loops can be checked
Two exterior
differential equations
Explicit expression for the
3-form
O(d3)
Requires discretisation and
derivative accuracy first
How to read Table 3.1: the difference in the second column is decisive. The first
two conditions require global data such as the connection or all closed loops, while the
third requires only the 3-form itself. This is why Theorem 3.1 is useful in practice: it
reduces the data required for decision from global to local. The fourth column gives the
respective failure modes, and the three rows differ. The first fails when the connection has
no explicit expression, the second is in principle uncompletable, and the third produces
false zeros when numerical accuracy is insufficient.
(i)
∇φ = 0
torsion-free structure
(ii)
Hol ⊆G2
holonomy containment
(iii)
dφ = 0 and d∗φ = 0
two exterior equations
Theorem 3.1
six implications
the three ways the triangle breaks
degenerate 3-form
(not one open orbit)
only one exterior
equation satisfied
non-compact
manifold
Figure 3.1: The triple equivalence of Theorem 3.1 and the three ways it can fail. Each vertex
of the triangle is one of the three equivalent conditions, and every one of the six implications is
proved; the reverse step from (ii) to (i) uses the algebraic dependence of φ on the metric rather
than uniqueness of the three-form. The lower strip lists the three failure modes of Table 3.2:
the form leaves the open orbit, only one of the two exterior equations holds, or the manifold
is non-compact, in which case integration by parts and the maximum principle are no longer
available.
12

3.1
Three Failure Modes
The three equivalences in Theorem 3.1 fail in three situations, each with a different mode
of failure. Listing them one by one is more useful than saying generally that the theorem
has conditions.
Table 3.2: Three failure modes of the triple equivalence
Situation
Step that fails
Manifestation
Handling
The 3-form degenerates
at some points
Premise of
Definition 1.1
The stabiliser becomes larger
and is no longer conjugate to
G2
First resolve the
singularities or excise the
degenerate set
Only one of the two
exterior differential
equations holds
Third step implies first
step
Part of the torsion quadruple
vanishes
Check component by
component according to
Table A.1
The manifold is
noncompact
Global part
The family of closed loops used
for parallel transport is
insufficient
Discuss in strata
according to decay
conditions
How to read Table 3.2: the first row is failure of a premise, not failure of the conclusion.
The second row is the most common practical error, and its trouble lies in the fact that
it “looks almost right.”
The third row is a global failure, because on a noncompact
manifold the very definition of the holonomy group requires additional conventions. Taken
together, the three rows show that the three equivalences in Theorem 3.1 must move
together: once the premise of any one of them has been altered, the other two must also
be redefined.
This chapter requires one qualification.
Theorem 3.1 is a mixture of a pointwise
and a global statement: its “global” part appears only in (ii), whereas (iii) is entirely
pointwise. It therefore cannot answer the existence question of which topologies admit
torsion-free structures.
That question is the subject of Chapter 6, and its answer is
negative—precisely because topology is not fixed by the structural condition.
3.2
Dimension Accounting for the Two Decompositions of the
Spaces of Forms
The decomposition used in the third step of Theorem 3.1 has two pieces, one on 3-forms
and one on 2- and 4-forms. Writing the dimension account explicitly turns the claim that
dφ has three graded components while d∗φ has only one from a citation into arithmetic
that can be checked item by item.
Table 3.3: Decomposition of the spaces of forms under G2 and its relation to the equations
Space
Dimension
G2
components
Relation to the equations
2-forms
21
7, 14
d∗φ lies in this space; setting it to zero gives the
fourteen-dimensional equation
3-forms
35
1, 7, 27
The space containing φ; its three components are given by interior
multiplication
4-forms
35
1, 7, 27
dφ lies in this space, and its three components are read from it
5-forms
21
7, 14
Dual to the space of 2-forms and used for pairing
How to read Table 3.3: the 21 in the first and fourth rows decomposes as 7 + 14, with
sum 21; the 35 in the second and third rows decomposes as 1 + 7 + 27, with sum 35.
13

The two decompositions are not independent of one another. The 7 in the 3-form row
is obtained by interior multiplication with φ, while the 7 in the 2-form row is obtained
by interior multiplication with ∗φ; the two are dual to each other. This is why the 7
appears in both places in the torsion-free quadruple. The four numbers 1, 7, 14, and 27
are not four independent equations but the residual dimensions obtained by pairing the
two decomposition tables according to degree.
This account also has a practical consequence: it gives the exact answer to what is
missed when only one equation is checked.
If only dφ = 0 is checked, the fourteendimensional component is missed. If only d∗φ = 0 is checked, the three components of
dimensions 1, 7, and 27 are missed, totalling 35 dimensions, namely the entire image
space of dφ. The former misses one component and the latter misses three, and neither
omission is small. The practice in the literature of claiming torsion-freeness after checking
only one equation misses exactly these dimensions.
Another consequence of the decomposition concerns counting. Among the thirty-five
dimensions of the space of 3-forms, only one direction is proportional to φ, constituting a
one-dimensional family. Multiplication by a positive scalar does not change the structure,
since the metric is scaled by the same factor. Hence the tangent degrees of freedom of
the moduli space of G2 structures at each point is 34. This 34 is not directly related to
the argument in Chapter 7 that topology is not fixed, but it is the arithmetic starting
point for the claim that the structure can be continuously deformed, and it is the general
reason why a structural condition cannot pin down a discrete invariant.
One boundary is essential: the decompositions above hold only when φ is nondegenerate. If φ degenerates at some points, the stabiliser becomes larger, and at those points
the 1, 7, and 27 decomposition no longer corresponds to irreducible components. The
reading of Table 3.3 then fails. This is exactly the situation recorded in the first row of
Table 3.2; the remedy is first to resolve or excise the degenerate set and then return to
the accounting in this section.
3.3
Three Error Sources in Numerical Zero Detection
Corollary 3.2 says that the decision is a finite-step symbolic computation. If numerical
discretisation is used instead, the cost falls and errors enter with it. Each of the three
error sources has a corresponding handling rule.
Writing these down avoids treating
“computed to be very small” as “equal to zero.”
Table 3.4: Three error sources and their handling rules
Error source
Origin
Manifestation
Handling rule
Truncation
Only derivatives up to a finite
order are computed
Higher-order terms are dropped
Scale the residual threshold
with the order of the step size
Finite
differencing
A stencil is used to
approximate derivatives
Phase error and dissipation
Switch to a higher-order
stencil or use a spectral
method
Rounding
Finite precision of
floating-point arithmetic
Spurious zeros of order 10−16
appear
The threshold must not be
lower than a fixed multiple of
machine precision
How to read Table 3.4: the first row is the most easily ignored. If the step size is h
and the stencil is of order p, then the truncation error scales as hp. Writing the threshold
as a fixed constant makes smaller h more likely to be judged as zero, and this is the
main source of false zeros. The differencing error in the second row does not decrease
14

monotonically with h: for a fixed stencil order, making h too small amplifies rounding, so
an optimal step size exists. The third row gives a lower bound: any residual below several
multiples of machine precision cannot be treated as “zero” and can only be treated as
“zero plus noise.”
Taken together, the three rules give an executable criterion. First estimate a theoretical residual according to hp, then compare it with machine precision, and take the larger
of the two as the threshold. A residual below the threshold is judged zero, a residual
above it is judged nonzero, and a residual between one and ten times the threshold is
judged “uncertain.” The third case must be reported and must not be rounded into either
of the first two. The ledger of the present paper applies the same discipline here: when
it is uncertain, it is written as uncertain.
One echo of Chapter 2: the reason C4 is marked not_run is precisely that it lacks an
executable criterion. The criterion in this section is available only when φ has an explicit
expression and can be discretised. The two are not contradictory. This section supplies
“if an expression exists, how to decide”; what C4 lacks is “when no expression exists, how
to infer the conclusion from the spectral gap.” The former is a numerical problem, the
latter a theoretical problem, and neither can replace the other.
Boundary: the discussion above concerns only the residuals of dφ and d∗φ, not the
numerical estimation of holonomy. Holonomy is a global object, and its numerical approximation requires parallel transport along closed loops, at a cost exponential in the
loop length. This paper does not address that problem.
4
Conditional Necessity of the Parallel Spinor
This chapter translates “preserving one supersymmetry” into a geometric condition and
proves that once this condition holds, the holonomy has no choice.
This is the only
positive rigidity conclusion in the entire paper, and it is also the one most easily read
as “the universe must be G2.” The final sections of this chapter address this reading
specifically.
Definition 4.1 (parallel spinor). Let M be a Riemannian spin manifold, let S be its
spinor bundle, and let ∇be the spin connection. A nonzero section ψ with ∇ψ ≡0 is
called a parallel spinor. [Proved]
Preserved content.
This translation renders “the four-dimensional effective theory
preserves one supersymmetry generator” as the existence of a solution to a first-order
partial differential equation; from this point on, the physical requirement has a mathematical form.
Common misreading.
A parallel spinor may appear to grow out of geometry by itself.
In fact, it is imposed: supersymmetry is an input.
Theorem 4.2 (holonomy rigidity of the parallel spinor). Let M be a seven-dimensional
connected compact Riemannian manifold. If there exists a nonzero parallel spinor on M,
then M admits a torsion-free G2 structure, is Ricci-flat, and has holonomy contained in
G2; if the holonomy is irreducible and M is non-flat, then the holonomy is exactly G2.
[Proved]
15

Preserved content.
This statement connects the “supersymmetry requirement” and
“G2 holonomy” into an implication chain in which every link can be checked.
Common misreading.
It may be read as saying that the holonomy of a sevendimensional manifold must be G2. The generic holonomy in dimension seven is SO(7),
and it is the premise of a parallel spinor that excludes this case.
Proof. First, a parallel spinor gives a holonomy-invariant element. For any element of the
holonomy group and any point, parallelism makes ψ invariant under parallel transport;
hence the spinor at that point is a nonzero fixed vector of the representation, and the
holonomy group lies in the stabiliser of that vector.
Second, identify the stabiliser. The spinor representation of seven-dimensional Euclidean space is an eight-dimensional real representation; the stabiliser of a nonzero vector
in the spin group is the fourteen-dimensional simply connected exceptional group, and
after projection to the special orthogonal group it remains the fourteen-dimensional G2.
Moreover, G2 is one of the maximal subgroups of SO(7). Hence Hol(M) ⊆G2.
Third, convert this into a torsion-free structure.
By the threefold equivalence of
Theorem 3.1 in Chapter 3, holonomy contained in G2 is equivalent to the existence of a
torsion-free G2 structure; the conclusions of the first two steps can therefore be written
as “a torsion-free structure exists.”
Fourth, Ricci-flatness follows. A torsion-free G2 structure makes the invariant threeform and its dual four-form parallel, so both are closed and coclosed. Substituting these
conditions into the Bianchi identity for the Riemann curvature tensor places the curvature
tensor in the second symmetric power of the holonomy algebra; after contraction, the Ricci
tensor is zero.
Fifth, consider the irreducible case. By Berger’s classification of holonomy, on a simply connected seven-dimensional manifold the only irreducible nonsymmetric holonomy
groups are the special orthogonal group and G2; the former has already been excluded,
so the holonomy is exactly G2.
The second and third steps each contain an easily overlooked detail. In the second
step, the maximality of G2 is unnecessary: even if G2 were not maximal, the identification
of the stabiliser would still hold; maximality is used only in the fifth step to exclude
intermediate groups. In the third step, the direction matters: Theorem 3.1 in Chapter 3
gives an equivalence, so “holonomy contained in G2” implies “a torsion-free structure
exists,” but the converse does not hold; the existence of a torsion-free structure does not
force the holonomy to be contained in G2 unless the structure is taken to consist of the
parallel forms of that holonomy.
Corollary 4.3 (conflict with a positive cosmological constant). If the internal space
carries a positive cosmological constant, it cannot simultaneously satisfy the premises of
Theorem 4.2. The reason is that Ricci-flatness directly contradicts the positive-curvature
assumption that the Ricci tensor is proportional to the metric. [Proved]
Preserved content.
This gives an immediately testable falsification port: any G2 variant premised on “the internal space has a positive cosmological constant” is incompatible
with this theorem.
16

Common misreading.
It may be read as excluding every compactification with a
positive cosmological constant. It excludes only the combination “the internal space is
Ricci-flat and carries a positive cosmological constant.”
Remark 4.4 (cyclic diagnosis). Writing the relation between “the dimension is seven”
and “G2 is needed” as a deduction is invalid.
The reasoning that actually occurs is:
first, “the four-dimensional effective theory preserves one supersymmetry generator” is
inserted into the criticality condition; then Theorem 4.2 is used to read G2 back. This is
not a logical error, but it must be explicitly acknowledged: the necessity of G2 is necessity
relative to “a parallel spinor exists,” not necessity relative to “a physical world exists.”
The two differ in strength by one premise. [Proved]
Preserved content.
This brings a hidden premise to the surface, allowing the reader
to judge for themselves the scope of the asserted “necessity.”
Common misreading.
Acknowledging the cycle may appear to amount to abandoning
the conclusion. The conclusion still stands, but it is restricted to an explicit premise.
Table 4.1: Comparison of the strengths of three kinds of necessity
Level
Statement
Basis
Testability
Classification
necessity
For an irreducible nonsymmetric
seven-dimensional holonomy, only
SO(7) or G2 is possible
Berger classification
A classification theorem; no
additional input is required
Conditional
necessity
If a parallel spinor exists, then the
holonomy lies in G2
Theorem 4.2
A first-order equation
criterion; a prescribed metric
is required
Conventional
necessity
Physics must preserve one
supersymmetry
None
Not testable; an identification
hypothesis
How to read Table 4.1.
The most important of the four columns is the last one. The
first row can be decided without any input; the second requires a prescribed metric and
the solution of one equation; the third has no mathematical basis, because it converts
the methodological preference “supersymmetry is good” into a necessity. A typical error
in texts of the same kind is to disguise the third row as the first, omitting the sentence
“supersymmetry is preserved” and jumping directly from “seven dimensions” to “G2.”
The conclusion of this chapter can be compressed into one sentence: seven dimensions
plus a parallel spinor uniquely yield G2, but this chapter answers neither “why seven
dimensions?” nor “why a parallel spinor?”. The former is registered in Corollary S1 of
Chapter 7 as a manual adjudication point; the latter is registered as a gap in Section 9.3
of Chapter 9.
4.1
The Bidirectional Chain of Three Consequences and Their
Respective Costs
The three consequences of Theorem 4.2 are often written side by side and read as three
independent facts. In fact, they are joined by one cycle; each link has a different direction and a different cost. Only separate bookkeeping can show where the strength of
“conditional necessity” lies.
17

Table 4.2: Three links among the parallel spinor, holonomy, and Ricci-flatness
Link
Direction
Representation-theoretic fact
Cost
First
Existence of a parallel spinor
implies that the holonomy lies in
G2
The spinor stabiliser is conjugate in the
spin group to G2
The spinor must be
nonzero everywhere
Second
Holonomy lying in G2 implies
the existence of a parallel spinor
The spinor representation decomposes
into the trivial representation and a
seven-dimensional representation
Simple connectivity is
needed for the trivial
component to be
integrable
Third
Holonomy lying in G2 implies
Ricci-flatness
Quadratic forms decompose into
seven-dimensional and
fourteen-dimensional pieces, with
curvature in the fourteen-dimensional
piece
The Bianchi identity is
required
How to read Table 4.2.
The first link is “the stabiliser is an upper bound”; it uses the
same method as item (i) implying item (ii) in Chapter 3 and requires only that the spinor
be nonzero. The second link is the only one requiring representation-theoretic input:
the eight-dimensional spinor representation decomposes under G2 into a one-dimensional
representation and a seven-dimensional representation. The one-dimensional component
corresponds to a holonomy-invariant spinor; it is unchanged under parallel transport
and is therefore integrable. But “integrable” requires simple connectivity to assemble
the local invariants into a global section; in the non-simply-connected case one obtains
only a multivalued section. The third link is purely algebraic: the fourteen-dimensional
component has no trace part, the Ricci tensor lies in the seven-dimensional component,
and that component is forced to vanish by the Bianchi identity.
The combined effect of the three links is that as soon as one parallel spinor exists,
all three conclusions are in place simultaneously. This explains why the single physical
requirement “preserve one supersymmetry” has such large geometric consequences: it
does not add one constraint but pins down three constraints at once. It also explains
why the third conclusion is so often quoted separately. Ricci-flatness is the easiest to
verify—it can be computed directly—and is therefore treated as the main property of a
G2 structure, although its source is actually the first and second links.
The costs must be stated clearly. The cost of the first link is “the spinor is nonzero
everywhere”; this condition fails at a degenerate conical point, so the singular case is
not covered.
The cost of the second link is simple connectivity, which explains why
constructions with discrete torsion must be treated separately. The cost of the third
link is the Bianchi identity; on a manifold with boundary it must be supplemented by
boundary terms, so the bounded case cannot be carried over directly. These three costs
correspond exactly to the three failure cases in Table 3.2 of Chapter 3. This is not a
coincidence: they are different manifestations of the removal of a global condition.
One self-imposed restriction: the chain in this section is cyclic and therefore cannot be
used to “derive” any one of the three statements as true. It shows only that the three are
logically equivalent to one common premise, namely the existence of a nonzero parallel
spinor. Whether this premise itself holds on a concrete seven-dimensional manifold must
be computed separately. The torus quotients and connected sums in Chapter 6 both
satisfy it, but this is given by construction, not derived from the condition.
18

4.2
Local Form of the Parallel Spinor: the Equation Reduces
to Constant Coefficients
The existence of a parallel spinor sounds like an existence problem for the solution of a
partial differential equation. In the torsion-free G2 case, this equation degenerates into
“the coefficients are constant,” turning the problem from “solve an equation” into “take
an algebraic object.” This section makes this degeneration explicit.
Torsion-freeness means that the structure is invariant under parallel transport, so the
tangent space at every point can be identified with the same algebraic model. On this
model, the parallel sections of the spinor space are constant vectors. In octonionic terms,
the model is the octonions, the spinors are its elements, and a parallel spinor is the unit
octonion, namely the element whose real part is one and whose imaginary part is zero. It
is nonzero at every point, so the premise of the first link in Section 4.1 is automatically
satisfied.
Table 4.3: The form of the equation on three levels
Level
Equation
Structure of solutions
Existence
General metric
First-order linear elliptic
equation
Finite-dimensional kernel
Uncertain; it must be
solved
Torsion-free
structure
The connection is compatible
with the structure
Parallel sections have
constant coefficients
At least one-dimensional
Flat model
Ordinary differential equation
Constant vectors
Exactly one-dimensional
after unit normalization
How to read Table 4.3.
The three rows are the forms of the same equation under
three geometries. The first row is the genuine case of solving an equation, so existence is
uncertain. The second is the case of compatibility with the structure, so parallel sections
are given by constants and form a space of dimension at least one. The third is the case
of constants on a model and gives dimension exactly one after unit normalization. The
present paper uses precisely the second and third rows: on a torsion-free G2 manifold, a
parallel spinor does not need to be solved for; it only needs to be taken. This is often
misread as “this paper proves that a parallel spinor exists.” It does not; the paper only
points out that a parallel spinor exists automatically under the torsion-free premise.
This degeneration also explains why “preserve one supersymmetry” is so easily satisfied in G2 compactifications. If the equation did not degenerate, the existence of supersymmetry would be a strong existence condition. After degeneration, it becomes an
accessory property of whether the structure is torsion-free. In other words, the fact that
a G2 compactification gives supersymmetry is not a miracle but a direct consequence of
torsion-freeness. This is also the technical content of the “conditional necessity” mentioned at the beginning of Chapter 4.
Boundary: the degeneration occurs only in the torsion-free case, or at least when
the holonomy is contained in G2. If the structure has torsion, the equation returns to
the first row, parallel sections may fail to exist, and supersymmetry may be broken. All
constructions in this paper are torsion-free and are therefore not subject to this limitation;
nevertheless, extending the conclusion of this section to an arbitrary G2 structure is
wrong.
19

5
Stability Selects Torsion-Freeness but Not Topology
This chapter fixes the exact meaning of the word “stability” in the geometric context.
The conclusion has two layers. The first layer is affirmative: the zero set of the energy
functional and the fixed point set of the Laplacian flow both coincide exactly with the
set of torsion-free structures. The second layer is negative: the functional is defined on
a single manifold, so it cannot compare across manifolds. The argument for the second
layer was corrected once in the course of this paper; Section 5.1 is devoted to it.
Definition 5.1 (Energy functional and Laplacian flow). For a G2 structure φ on a
compact seven-manifold, define the energy E(φ) as the integral over M of the sum of the
squared norm |dφ|2 and the squared norm |d ∗φ|2, where the volume element is induced
by φ itself. Define the Laplacian flow by ∂φ/∂t equal to the Hodge Laplacian acting on
φ. [Proved]
Remark 5.2. Preserved meaning: the question “how good is a structure” is quantified into
a non-negative functional, so that “stability” acquires three equivalent characterisations:
zero set, gradient, and flow. Easily misread as: thinking that E is an action. It is not a
physical action but a purely geometric defect measure; its zeros are exactly “defect-free”.
Theorem 5.3 (Coincidence of the zero set and the fixed point set). The global zero set
of E coincides exactly with the set of torsion-free G2 structures; the fixed point set of the
Laplacian flow also coincides exactly with the set of torsion-free G2 structures. [Proved]
Remark 5.4. Preserved meaning: the two independent criteria (the functional vanishing,
the flow being stationary) select the same set, which makes “stability selects torsionfreeness” a conclusion independent of the choice of criterion. Easily misread as: thinking
this shows “stability selects a unique geometry”. What it selects is a class of structures,
within which there are many manifolds of distinct topology.
Proof. Consider first the zero set. E is the integral of a sum of two non-negative functions,
so E = 0 if and only if both terms vanish everywhere, that is, dφ = 0 and d ∗φ = 0; by
the triple equivalence of Theorem 3.1, this is equivalent to torsion-freeness.
Now consider the fixed point set. Let φ be a constant solution of the flow, that is,
the Hodge Laplacian acting on φ is zero. On a compact manifold without boundary,
integration by parts gives the identity
Z
M⟨∆φ, φ⟩dV =
Z
M

|dφ|2 + |d ∗φ|2
dV,
where the boundary term vanishes because there is no boundary. The left side is zero
(since the Laplacian vanishes) and the right side is a sum of non-negative terms, so
each term vanishes separately: dφ and d ∗φ vanish simultaneously, and torsion-freeness
follows again by Theorem 3.1. Conversely, a torsion-free structure makes both terms
vanish, hence is a harmonic form, hence a constant solution of the flow.
This proof uses integration by parts once and non-negativity once, so it holds on any
compact manifold without boundary and requires no additional assumption. This point
deserves emphasis: the validity of Theorem 5.3 has nothing to do with holonomy; it is a
direct consequence of Hodge theory. What genuinely requires holonomy is the rigidity of
Chapter 4, not the stability of this chapter.
20

Corollary 5.5 (The functional does not distinguish topology). Both E and the Laplacian
flow are defined on the space of “G2 structures on some fixed manifold”, so they cannot
compare across manifolds of distinct topology. The claim “stability selects a unique geometry” is therefore undefined at the cross-manifold level, rather than “not yet proved”.
[Proved]
Remark 5.6. Preserved meaning: “cannot select” is converted from a technical difficulty
into a domain-of-definition fact, so that it is no longer a problem solvable by more computation. Easily misread as: thinking that extending the functional to all manifolds would
enable comparison. Such an extension requires a bridge (an embedding, a correspondence,
or a coarse-graining), and no canonical choice of such a bridge exists.
The argument for Corollary 5.5 needs to be written out in detail, or it will be read as an
empty slogan. Let M1 and M2 be two compact seven-manifolds of distinct topology, each
carrying a G2 structure. To compare the values of E, one must first have a map sending
the structure on M1 to a structure on M2, and this map must preserve the structure of
the three-form (otherwise what is sent across is no longer a G2 structure). Such a map is
either a diffeomorphism (which requires M1 and M2 to be homeomorphic, contradicting
the hypothesis), or a non-canonical correspondence (which requires an additional choice).
The comparison therefore lacks an ingredient at the level of definition; it is not a matter
of computational cost.
5.1
A necessary correction to one argument
Remark 5.7 (The “open condition” argument fails). An earlier version argued for Corollary 5.5 as follows: “the torsion-free condition is a second-order partial differential equation, and the existence of its solutions is an open condition with respect to topology rather
than an equation, so topology cannot be inverted from it”. This argument fails for two
reasons. First, on a fixed manifold, torsion-freeness is given by two equations; it is a
closed condition, not an open one. Second, the phrase “existence is open with respect to
topology” has no precise meaning, because there is no usable continuous structure on the
space of topologies for “open” to refer to. The correct argument is the domain-of-definition
argument: the functional is defined on a single manifold, and cross-manifold comparison
lacks a bridge. [Proved]
Remark 5.8. Preserved meaning: a professional-sounding but misdirected argument is
replaced by a plain and valid one, and the trace of the wrong turn is kept so that the
reader can recognise similar formulations. Easily misread as: thinking the two arguments
are equivalent. In fact the former breaks at the second step, while the latter reaches the
conclusion in one step.
Table 5.1: Comparison of the distinguishing power of the three stability criteria
Criterion
Selected set
Can distinguish
topology
Failure mode
Energy zero set
Torsion-free structures
No
Functional defined only on a fixed
manifold
Fixed point of
the flow
Torsion-free structures
No
Same as above
Minimal
volume
The minimiser within a
given topological class
Partially; the
topological class must
be fixed first
Depends on the normalisation convention
21

How to read Table 5.1. The third column of the first two rows is “No” in both cases,
and for the same reason: the domain of definition of the criterion contains no topological
variable. The third row differs: it takes the topological class as input, so it can select a
representative within the class, but this also means it does not answer “why this class”.
The lesson of the three rows together: any claim of the form “stability selects a unique
geometry” must first state whether its domain of definition includes topology; if not,
what it selects can only be a class of structures.
The division of labour between this chapter and Chapter 6: this chapter says “stability
cannot select topology”, and Chapter 6 says “structural conditions cannot fix topology
either”. Together the two close both ends of the road “from G2 to the Betti numbers
as unique output”—one end is the domain of definition of the criterion, the other is the
expressive power of the conditions.
5.2
Three time scales of the flow: known and unknown
Theorem 5.3 concerns critical points, not the behaviour of the flow. The two are often
conflated: between “critical points are torsion-free structures” and “the flow converges
to a torsion-free structure” lie three problems—existence, uniqueness, and long-time behaviour. This section lists the known and the unknown separately, because the testable
consequences of this paper rely only on the former.
Table 5.2: Status of the three time scales of the Laplacian flow
Scale
Statement
Status
Basis
Short time
A short-time solution exists for arbitrary
smooth initial data
Known
The equation is strictly parabolic;
standard short-time existence
Critical
The fixed points are exactly the torsion-free
structures
Known
Theorem 5.1
Long time
For arbitrary initial data, long-time
convergence to torsion-free
Unknown
Results available only in a
near-torsion-free neighbourhood
How to read Table 5.2. The “Known” of the second row is the entire content of this
chapter; it requires only variational calculation, not solving the equation. The “Known”
of the first row is the general theory of parabolic equations and does not involve the
special structure of G2. The “Unknown” of the third row is the real difficulty: long-time
behaviour requires a priori estimates, and in the G2 case a priori estimates are established
only for initial data sufficiently close to torsion-free. Reading the third row as a corollary
of the second row is the most common overreach in the literature of this kind.
This distinction has a direct bearing on the conclusions of this paper. Theorem 5.3 says
“stability cannot select topology”, and its argument uses only the domain of definition:
the functional is defined on a single manifold, so its zero set cannot carry cross-manifold
information. This step does not require long-time convergence. If someone objects that
“the flow might converge to a manifold of another topology”, that objection has already
left the domain of this chapter—the flow evolves on a fixed manifold and does not change
topology. Stating this point cleanly is what allows Chapter 6 to take over without residue.
One technical reminder: the “results available only in a near-torsion-free neighbourhood” in the third row of Table 5.2 refers to the coverage of the existing literature, not
to an impossibility. This paper does not claim that long-time convergence is false; it
claims only that long-time convergence has not been established, and therefore cannot
bear the claim “stability uniquely selects geometry”. This point agrees with the registra22

tion convention of S1 in Chapter 7: the unknown is written as unknown, not as “possible
in principle”.
6
Non-Uniqueness of the Topology
This chapter gives the paper’s negative conclusion. What it excludes is not one particular
family of constructions but an entire class of reasoning: every argument that starts from
the conditions “seven-dimensional, compact, holonomy exactly G2, and Ricci-flat” and
claims to determine the Betti-number pair fails in the face of this chapter’s counterexamples.
Theorem 6.1 (Topology is not fixed by the structural conditions). There is no second
Betti number determined by the conditions “seven-dimensional, simply connected, compact, holonomy exactly G2, and Ricci-flat”. In particular, b2+b3 = 98 is not a consequence
of these conditions: the equality is unsupported, and its full refutation requires the third
Betti number of the second family; see the record at the end of the proof. [Proved]
What is preserved: the question “can structural conditions fix the topology?”
is
compressed onto a concrete pair of counterexamples, so the negation can be identified
rather than merely asserted. Easily misread as: thinking that it negates the claim that
some selection principle can fix the topology; what it actually negates is only that the
topology is fixed without an additional principle.
Proof. Construct two families of objects.
The first family is obtained from the torus-quotient construction: take the quotient of
a seven-dimensional torus by the action of a finite group and then resolve the singularities.
This yields a compact, smooth manifold with holonomy exactly G2 and Ricci-flat metric,
whose Betti numbers are b2 = 0 and b3 = 7, so their sum is 7.
The second family is obtained from the twisted connected sum construction: glue two
asymptotically cylindrical seven-dimensional manifolds along their transverse tori. The
resulting manifold is likewise compact, smooth, with holonomy exactly G2, and Ricci-flat.
Its second Betti number satisfies an additive relation: it equals the sum of the second
Betti numbers of the positive and negative blocks, plus one. Within the range allowed by
the construction, the Betti numbers of the two transverse parts can be chosen large, so
the family contains members with arbitrarily large second Betti number; in particular, it
contains members whose sum is far greater than 98.
Verify the conditions.
Both families satisfy the five conditions of being sevendimensional, compact, simply connected, having holonomy exactly G2, and being
Ricci-flat.
Here holonomy exactly G2 is guaranteed by Berger’s classification, and
Ricci-flatness is guaranteed by the parallel form of a torsion-free structure. Since the
conditions are identical while the conclusions differ, there is no unique Betti-number
pair determined by these conditions.
Verify the conditions again. Both families satisfy the five conditions of being sevendimensional, compact, simply connected, having holonomy exactly G2, and being Ricciflat. Here holonomy exactly G2 is guaranteed by Berger’s classification, and Ricci-flatness
is guaranteed by the parallel form of a torsion-free structure. For the second family, the
second Betti number satisfies b2 = b2(positive block)+b2(negative block)+1, and the two
blocks can be chosen large enough that b2 has no upper bound; the third Betti number is
23

jointly determined by the two blocks and the gluing data and has not been recomputed
in this paper. The strict conclusion for this family is therefore that “b2 is not fixed by the
conditions”; it is not sufficient evidence that “b2 + b3 is not fixed at 98”: if b2 increases
while b3 decreases correspondingly, the sum may still be 98. To refute the equality, one
must supply the value of b3 or give a third family. Under the ledger rules of this paper, no
assertion is made without recomputation; Theorem 6.1 is therefore stated at two levels:
b2 is not fixed, which follows directly from the two families and is proved, while the sum
is not fixed, which requires b3 and is registered as uncomputed.
Proposition 6.2 (No linear Betti-number constraint on a seven-dimensional closed manifold). Let M be a seven-dimensional closed manifold. Its Euler characteristic is identically
zero, and this identity gives no nontrivial linear constraint between b2 and b3. [Proved]
What is preserved: the source of the number “98” is settled once and for all—it is
not a topological constraint, so every derivation starting from it fails. Easily misread as:
thinking that being identically zero means “saying nothing”; what it says is precisely that
no such linear constraint exists.
Proof. By Poincaré duality, a seven-dimensional closed manifold satisfies b0 = b7, b1 = b6,
b2 = b5, and b3 = b4. The Euler characteristic is an alternating sum; grouping it into
pairs gives the sum of four differences, each of which is zero, so the total is zero. The
identity holds for every integer vector satisfying these symmetries, so it defines the zero
equation on the (b2, b3)-plane and constitutes no constraint.
Remark 6.3 (Diagnosing the origin of (21, 77)). The pair (21, 77) is the unique solution,
at a specific choice of integer parameters, of the equation “the sum of the second and
third Betti numbers equals 98” together with another linear equation supplied by counting
constants. This uniqueness is real and verifiable: substitution of the parameters gives
11b2 = 3b3, so b2 is a multiple of 3 and b3 is a multiple of 11; within the interval there is
only one pair. But its uniqueness is uniqueness relative to two handwritten constants, not
uniqueness relative to G2 topology. Calling the former the latter is recording the input on
the output ledger. [Proved]
What is preserved: the number is admitted to have been computed correctly, while
what it computes is identified as “the solution under given constants”, not “the topologydetermined solution”. Easily misread as: thinking that admitting the uniqueness amounts
to admitting the derivation; uniqueness and the legitimacy of the derivation are two
different things.
Table 6.1: Comparison of the Betti numbers of the two counterexample families
Construction
b2
b3
Sum
Relation to 98
Torus quotient
0
7
7
Far below 98
Twisted connected
sum
Can be made
arbitrarily large
Not recomputed
Can exceed 98
No upper bound
How to read Table 6.1: the values in the first row are classical results that can be
checked; the second row gives only the trend that “the second Betti number can be made
arbitrarily large” and the judgment that “the sum can exceed 98”, not the exact value
of the third Betti number, because the exact value depends on the choice of the concrete
blocks and has not been recomputed in this paper. This blank is deliberate: under the
24

ledger rules, an unrecomputed number is not written as a definite value. The second row
is sufficient to support Theorem 6.1, because that theorem requires only existence.
This chapter must also clarify a common objection: “Since a twisted connected sum
can be made arbitrarily large, cannot it also yield 98?” This objection conflates two
things. The second family can indeed contain a member whose sum equals 98, provided
the parameters are suitable, but “can be attained” and “is forced by the conditions” are
not the same: the former says that 98 is reachable, whereas the latter requires that 98
be unique. Theorem 6.1 negates exactly the latter. In fact, every integer above a certain
lower bound is reachable, so the property of reachability has no selective power for 98.
The computation behind (21, 77) and why it is only the solution
of two constants
Remark 6.3 says that (21, 77) is the simultaneous solution of two handwritten equations.
Once the computation is written out, the source of its “uniqueness” becomes completely
transparent.
The two equations are: the second Betti number plus the third Betti number equals
98; and eleven times the second Betti number equals three times the third Betti number.
The second equation says that the second Betti number is a multiple of 3 and the third
Betti number is a multiple of 11, so it can be written as b2 = 3k and b3 = 11k with k an
integer. Substituting into the first equation gives 14k = 98, hence k = 7, and therefore
b2 = 21 and b3 = 77.
Table 6.2: Integer points near the simultaneous solution
k
Second Betti number
Third Betti number
Sum
Satisfies sum equal to 98?
1
3
11
14
No
3
9
33
42
No
5
15
55
70
No
7
21
77
98
Yes
9
27
99
126
No
How to read Table 6.2: the third column lays bare the “uniqueness”: among the
multiples of 14, only 98 is selected by the first equation, so k can only be 7. This step of
arithmetic contains no error; the problem lies in the premises. The first equation comes
from the handwritten constant “the total number of degrees of freedom equals 98”, and
the second comes from the handwritten constant “the ratio of eleven to three”; neither
constant is a consequence of the G2 conditions. The uniqueness of (21, 77) is therefore
uniqueness “given the two constants”, not uniqueness “given the geometry”.
There is an even harder objection: even without tracing the source of the two constants, Proposition 6.2 already shows that there is no nontrivial linear equation connecting
the second and third Betti numbers on any seven-dimensional closed manifold. Thus, if
“eleven times the second Betti number equals three times the third Betti number” is
treated as a topological identity, it directly conflicts with the pairwise cancellation in
the Euler characteristic. It can only be an additional assumption, and an additional
assumption does not produce “necessity”.
The significance of this section is to separate “numerical coincidence” from “structural
necessity”. The former is arithmetic, whereas the latter requires a derivation from geometry to the formula; the conclusion of this paper is that this derivation does not exist,
and (21, 77) happens to be the intersection of two handwritten constants. Admitting this
25

is more honest, and more useful, than continuing to seek a geometric explanation for it—
because it turns attention back to the question “which quantities are truly determined
by the structure?”, whose answer is given in rows 1 through 3 of Table 6.1.
Construction details of the torus-quotient family
The first family in Theorem 6.1 uses a torus quotient, and none of its four steps can
be omitted. Writing out the steps allows the reader to judge whether this family really
satisfies the two conditions “holonomy exactly G2” and “Ricci-flat”.
Table 6.3: The four steps of the torus quotient
Step
Operation
What is preserved
Cost
One
Take a flat seven-dimensional torus
Flat metric, trivial
holonomy
Holonomy is not G2
Two
Take a finite group action and
quotient by it
Flatness (at regular points)
Singularities appear
Three
Resolve the singularities
Holonomy is promoted to
G2
The metric is no longer flat
Four
Correct the metric to be Ricci-flat
Holonomy remains G2
A nonlinear equation must be solved
How to read Table 6.3: the first step produces flatness, but the holonomy is trivial
and the condition is not satisfied; in the second step, quotienting by the finite group
preserves flatness away from the singularities, and at regular points the holonomy becomes
a conjugacy class of finite subgroups of G2; in the third step, resolution replaces each
singularity with a family of collapsing spheres, and the holonomy genuinely lands in G2;
in the fourth step, the metric is corrected to make it Ricci-flat. The order of the four
steps cannot be reversed: resolution must precede correction because resolution changes
the metric, and correction must be carried out after the topology has been fixed.
The costs of the second and third steps need emphasis. Quotienting by the finite group
introduces singularities, and the G2 structure at a singularity is singular, so “resolution” is
not an optional step; after resolution, the metric is generally no longer flat, so “correction”
is likewise not an optional step. Taken together, these two steps make the rigor of this
family of constructions depend on conclusions from two references rather than on a onestep observation. This is why this paper lists it as a “checkable classical result” rather
than as a construction carried out in this paper.
The reading of the Betti numbers is correspondingly clear: the torus in the first step
is seven-dimensional and has Betti numbers (1, 7, 21, 35, 35, 21, 7, 1); after quotienting
by the finite group, the equivariant part is retained and the rest is collapsed, so the
second and third Betti numbers of the quotient space are generally not equal to 0 and 7,
respectively (some group actions give a nonzero b2). The (0, 7) in the known construction
comes from the third step: resolution replaces a neighborhood of each singularity with a
family of collapsing spheres, and the resolution is chosen according to the condition that
the holonomy is exactly G2; this step is a different matter from “the equivariant part
is retained”. Thus (0, 7) is the arithmetic result of the four-step chain, not the direct
result of the quotient operation; conflating the two hides the choice of resolution inside
the phrase “equivariant part”.
Boundary: the four steps above guarantee only that “a family of manifolds satisfying
the conditions exists”, not that “every topology is realized”. The latter question is exactly
what Theorem 6.1 negates: the structural conditions do not select a topology, so one
cannot conversely require that every topology be covered.
26

One extended diagnosis: the earlier derivation defined “information capacity” as the
sum plus one and claimed that its maximum over the moduli space gives a unique Bettinumber pair. The defect of this argument lies not in the extremum itself but in the moduli
space: no compactification of the moduli space of G2 manifolds is currently known, so the
maximum of a continuous functional on it is not even defined; moreover, that functional
depends only on the Betti numbers and is constant on every connected component of
the moduli space, so an “extremum” can only be compared across different components,
while the structure of the set of components is unknown. This point is elaborated in
Appendix 9.5.
Remark 6.4 (The arithmetic source of the number 98). The number 98 has two elementary arithmetic sources: it equals 14 × 7, and it also equals 2 × 49. The former can be
read as “the dimension of G2 multiplied by the dimension”, and the latter as “twice the
square of seven”. Neither source contains topological content: 14 is the dimension of the
Lie algebra of G2 and has nothing to do with Betti numbers; 49 is the square of a dimension and is likewise unrelated to homology. This shows that the number 98 has several
“natural-looking” expressions in geometry, and that none of them suffices to make it a
constraint. If a number has many natural expressions without an accompanying theorem,
its occurrence usually means that it has been selected, not derived.
What is preserved: the intuition “this number looks natural” is decomposed into concrete arithmetic, thereby dissolving its persuasive force. Easily misread as: thinking that
having many natural expressions shows that it has deep meaning; exactly the opposite
is true—the more expressions there are, the more clearly it shows that none of them is
backed by a theorem.
7
Pre-Registered Testable Corollaries
This chapter converts the conclusions of the preceding six chapters into five testable
statements. All are written in pre-registration form under rule R1, in the format: under
rule R1, within window W, index X will behave as Y. Statements that are machinedecidable are tagged P; those requiring one human adjudication are tagged S; those that
are undecidable, or that can only be registered, are tagged U. Pre-registration means
writing the criterion before the result, so that the operation of “selecting a criterion after
the fact” is formally impossible.
7.1
The two machine-decidable corollaries
Corollary 7.1 (P1: decidability of torsion-quadruple vanishing). Under R1, the window
W is any time after the submission of this paper; the index X is whether the torsion
quadruple of a given 3-form vanishes entirely; it will behave as a Boolean value decidable by one symbolic computation.
The input domain is all stable 3-forms on sevendimensional manifolds; the predicate is that dφ and d∗φ vanish simultaneously; the pass
criterion is that both exterior-differential identities vanish componentwise; the cost bound
is O(d3) symbolic operations, where d is the number of lattice points of the discretization;
the counterexample inputs that must be rejected include structures satisfying only dφ = 0
with d∗φ̸ = 0 (corresponding to a nonzero fourteen-dimensional component) and structures satisfying only d∗φ = 0; both are frequently misjudged as torsion-free. [Proved]
27

Preserved meaning. It turns “is this structure torsion-free?” into a question that can
be answered true or false in finitely many steps, with the two common misjudgements
attached. Easily misread as. Thinking that the vanishing judgement equals geometric
correctness; in fact it only decides local standardness, not global topology.
Corollary 7.2 (P2: energy monotonicity under Laplacian flow). Under R1, the window
W is twelve months; the index X is the energy E(t) of a closed G2 structure (dφ = 0) under
Laplacian flow; it will behave as monotonically non-increasing.
The input domain is
initial data of closed G2 structures on compact seven-dimensional manifolds; the predicate
is that E(t) is non-increasing in t; the pass criterion is that the three-step difference of
the numerical integration is non-positive; the cost bound is one heat-equation solve per
step; the counterexample inputs that must be rejected include non-compact manifolds,
initial data with singularities, and non-closed structures (dφ̸ = 0).
The exclusion of
the third class is necessary: monotonicity is supported by a theorem in the closed case
(the Shi-type estimate of [8]) and not for general G2 structures; an earlier version wrote
the input domain as “initial data of all G2 structures” and tagged it [proved], crossing
the hypotheses of the theorem; it is now demoted to [measured] and restricted to closed
structures. [Measured]
Preserved meaning. It equips “stability” with a quantity that can actually be observed
(energy non-increasing in time), rather than only with a definition. Easily misread as.
Thinking that monotone non-increase amounts to convergence to torsion-freeness; in fact
monotonicity only guarantees a lower bound, convergence requires compactness, and
compactness fails after long times.
7.2
The two corollaries requiring one human adjudication
Corollary 7.3 (S1: why seven dimensions). The step requiring one human adjudication is “why seven dimensions”. The classification theorem can exclude only the other
holonomies within dimension seven, not other dimensions. The adjudication is stuck at
the step of “the dimension choice of four-dimensional macroscopic spacetime plus thirdorder internal structure”; what the machine can prepare is the complete list of special
holonomies in each dimension, but it cannot replace the adjudication. [Programmatic]
Preserved meaning. It isolates the non-automatable step, making “where a human
is needed” a question with a definite location. Easily misread as. Thinking that the
adjudication is merely a matter of workload; in fact it is a matter of principle—within
the existing framework there is no quantity that selects the dimension.
Corollary 7.4 (S2: distinction between realizability and uniqueness). If within window W a publicly available construction produces a G2 manifold with Betti number pair
(21, 77), the original claim gains an example; but this only proves that the point is realizable, not that it is unique.
The adjudication is stuck at “the distinction between
realizability and uniqueness”. [Programmatic]
Preserved meaning. It states in advance that the evidential value of the event “an
example is found” is limited, preventing it from being taken as a uniqueness proof. Easily
misread as. Thinking that the existence of one example supports the selection principle;
in fact it supports only attainability.
28

7.3
The undecidable corollary
Corollary 7.5 (U1: decidability of the information-capacity extremum). Whether the
moduli space of G2 manifolds admits a compactification, and hence whether an extremum
point of the “information capacity” exists, is currently undecidable: there is neither a
construction nor a no-go theorem. This paper only registers the question and does not
write “in principle solvable”. [Programmatic]
Preserved meaning. It returns an extremum argument that was treated as solved
to the status of an open problem, and makes explicit which half is missing (both the
construction and the no-go are missing). Easily misread as. Thinking that undecidable
means meaningless; in fact it means that the question cannot be used as one step in a
derivation.
Table 7.1: Status and failure conditions of the five corollaries
No.
Type
Criterion
Failure condition
P1
Machine-decidable
[Proved]
Both exterior differentials vanish
componentwise
Testing only one of the two equations
P2
Machine-decidable
[Measured]
Three-step difference
non-positive
Non-compact manifold or singular initial data
S1
Human adjudication
[Programmatic]
Independent argument for the
choice of dimension
No selection quantity within the framework
S2
Human adjudication
[Programmatic]
Distinction between existence
and uniqueness
Mistaking an example for a uniqueness proof
U1
Undecidable
[Programmatic]
None
Lacking both the compactification
construction and the no-go theorem
How to read Table 7.1.
The third column is the criterion, the fourth the failure
condition; the two columns must be read together: an entry with a criterion but no failure
condition is as good as no criterion. Among the five, P1 is tagged [proved] because its
criterion is pure symbolic computation; P2 is tagged [measured] because its criterion is
a numerical difference and is supported by a theorem only in the closed case; S1 and S2
are tagged [programmatic] because they depend on one non-automatable human choice;
U1 is tagged [programmatic] because what it registers is an open problem lacking both
ends.
One self-limitation: none of these five corollaries constitutes a confirmation of the G2
programme. Their function is to attach every claim of the programme to an interface that
can be overturned. This point will be restated in a harder form in the delivery boundary
of Chapter 8.
7.4
What would overturn this paper at one stroke
The three negative conclusions differ in how they are falsified and in strength. Placed
side by side, they let the reader judge: if some result appears tomorrow, which part of
this paper becomes void wholesale.
29

Table 7.2: Falsification conditions of the three results
Result
What would overturn it
Cost of overturning
Response of this paper
Theorem 5.1
A functional that changes the
topology of a fixed manifold
High: the domain
argument must be
rewritten
Acknowledge and
withdraw that section
Theorem 6.1
A theorem determining the Betti
number pair from structural
conditions
Medium: withdraw the
corresponding one of the
two families of
counterexamples
Acknowledge and rewrite
Chapter 6
Programmatic
passage of
Section 7.1
A pair of seven-dimensional
isospectral G2 metrics
Low: only narrows the
scope of applicability
An interface is reserved in
Section 7.1
How to read Table 7.2. The second column states “the mathematical content required
for overturning”, not “disagreement”. The third column is the cost: if Theorem 5.1 is
overturned, the domain argument of Chapter 5 must be rewritten wholesale; if Theorem
6.1 is overturned, only the corresponding one of the two families of counterexamples need
be withdrawn; if the programmatic passage of Section 7.1 is overturned, only one sentence
narrowing the scope of applicability is affected, because this paper never claimed that
seven-dimensional isospectral pairs do not exist.
The table has a further use: it distinguishes “falsified” from “superseded”. Falsified
means a specific statement is overturned by a counterexample and this paper must withdraw it; superseded means a statement still holds but its proof is replaced by a stronger
theorem, and this paper can instead cite the new theorem. The former is failure, the
latter progress. The three results of this paper all put their falsification conditions first,
precisely so that the two cases can be distinguished.
One honest supplement: the place where this paper is most likely to fail is not in the
three rows of the table above but in the ledger of Chapter 2. If the construction of one
family is shown not to satisfy the condition “holonomy exactly G2” (for example, the
metric after resolution reaches only holonomy inclusion, not equality), then that family
of counterexamples in Chapter 6 must be redone. This point was already registered in
Section 2.3 as a convention dependence; it is not repeated here, only marked as the true
risk point.
8
Boundaries and Open Problems
This chapter records, item by item, the applicable boundaries of each theorem.
The
purpose of writing down boundaries is to prevent over-citation: if a theorem is cited
beyond the scope of its premises, the error occurs at the citing end, not at the proving
end.
Boundary 1 (simply connected).
Theorem 4.1 relies on simple connectedness. Without simple connectedness, the holonomy group can be a proper subgroup of G2 while a
parallel spinor is still present; in this case “necessarily G2” fails, and one must discuss
the matter stratified by the fundamental group. [proved]
Meaning preserved: a technical premise is written as an explicit applicable boundary,
so that the theorem cannot be cited in a context lacking that premise. / Easily misread
as: thinking that simple connectedness is merely a technical convenience, when in fact it
determines the form of the conclusion (exactly G2 versus lying inside G2).
30

Boundary 2 (long-term behaviour of the flow).
The flow equation of Theorem
5.1 admits a solution only for short time; the long-term behaviour involves singularity
formation. Whether every initial value converges to a torsion-free structure is an open
problem. Hence one cannot write “the attractor of the flow is necessarily torsion-free”.
[programmatic]
Meaning preserved: “the fixed point is torsion-free” and “the trajectory converges to
the fixed point” are separated; the latter requires compactness, and compactness is not
proved. / Easily misread as: thinking that the fixed-point analysis already gives complete
dynamical information, when in fact it gives only the stationary states.
Boundary 3 (only the structural-condition route is negated, not the variational
principle).
Theorem 6.1 negates only “topology determined by structural conditions”,
not “topology determined by some variational principle”. The latter remains an open
direction and requires new mathematical tools. [proved]
Meaning preserved: the negation is confined to the class of reasoning it actually covers,
without casually negating the adjacent class. / Easily misread as: thinking that Theorem
6.1 negates all selection mechanisms, when in fact it negates only the one that requires
no mechanism.
Boundary 4 (the singularity mechanism is not used).
The mechanism by which
a conical singularity carries gauge fields (reference [9]) is not used in this paper, because it
belongs to “adding structure” rather than “deriving from structure”. To address the threegeneration problem, one must engage this mechanism head-on and resolve the counting
conflict pointed out by ledger C2. [proved]
Meaning preserved: this states that the negative conclusions of this paper do not
cover the “adding structure” route, so that the reader does not set the two in opposition.
/ Easily misread as: thinking that this paper conflicts with the singularity route, when
in fact the two are complementary—one says the smooth case fails, the other says the
singular case can work.
Boundary 5 (dimensionality is not decided by this paper).
All theorems of this
paper are stated in seven dimensions. Why the dimension is seven is not answered here;
the classification theorems cannot exclude other dimensions, because other dimensions
have their own special holonomy lists. [programmatic]
Meaning preserved: “seven dimensions” is marked as an input, not a conclusion. /
Easily misread as: thinking that seven dimensions is forced by some deeper principle,
when in fact no such principle is given in this paper.
Beyond Boundaries 1 to 5, one further boundary concerning formulation deserves a
separate entry: the “necessity” in this paper always means “necessity relative to some
antecedent”. Any “necessity” without an antecedent does not appear in this paper. This
is not a mathematical restriction but a discipline of wording; its role is to carry the
three-layer distinction of Table 4.1 in Chapter 4 through the entire text.
8.1
Ordering of the three open problems
The three open problems are ordered by “advanceability”, not by “importance”. The
first is the most advanceable: write down the chiral index formula on singular orbits and
31

compute the net chiral number on a concrete link manifold; the difficulty here is computational load, not a missing concept. The second is intermediate: long-term convergence
of the Laplacian flow; this requires compactness estimates, partial results already exist
(reference [8]), but the behaviour after singularity formation is unknown. The third is
the hardest: the choice of dimension; there is not even a candidate mechanism, and it
can only be registered.
The meaning of the ordering lies in resource allocation: placing the “hardest but
entryless” problem first would stall the entire research line in place; placing it last allows
the first two problems to produce verifiable results first, before returning to it. This
judgement of the present paper is itself fallible, and is therefore written here for later
checking.
8.2
Three advanceable computational tasks
After the boundaries are written, executable next steps should be given. The three tasks
are ordered by verifiability; each states its input, output and criterion, so that “advancing”
is not a slogan.
Task 1 (net chiral number at a singularity). The input is a specific conical singularity:
the link manifold is a known three-manifold, and the gauge bundle is a known vector
bundle. The output is the integer value of the index formula at that singularity. The
criterion is item-by-item comparison with an independent method (for example, equivariant index theory or direct spectral computation). The difficulty of this task lies in
computational load, not in concepts; its value lies in turning “the three generations come
from singular orbits” from a claim into a checkable integer.
Task 2 (long-time behaviour of the Laplacian flow). The input is a family of explicit
initial values, and the output is the energy curve of the trajectory over finite time together
with the singularity formation time.
The criterion is agreement with the short-time
estimates of reference [8] on the overlap interval, together with a numerical value for the
energy lower bound. The value of this task lies in distinguishing “energy is monotone”
from “energy converges to zero”.
Task 3 (branches of the moduli space of torsion-free structures). The input is a family
of torsion-free structures on a fixed topology, and the output is the local dimension and the
number of branches of the family. The criterion is comparison with known deformationtheory results. The value of this task lies in providing an instance for the constancy of
the branching in Appendix E: once the branches are counted, the feasibility of the route
“extremal selection picks topology” can be judged concretely, instead of stopping at “no
one knows”.
The three tasks share one property: none requires new axioms, only computation.
This matches the way the boundaries are written—the boundaries say “there is no theorem here”, and the tasks say “what must be computed to supply it”.
8.3
Verifiability grading of the literature endpoints
This paper uses 13 references, which carry different argumentative weight. Grading them
into three levels by “whether they can be independently rechecked” helps the reader
judge which conclusions rest on checkable original theorems and which rest on secondhand accounts in surveys.
32

Table 8.1: Three levels of literature endpoints
Level
Criterion
Examples in this paper
Mode of use
Level 1
Original paper, containing a
complete proof
Refs. [1], [4], [5], [6], [8], [12]
Cite the conclusion
directly
Level 2
Textbook or monograph, giving a
proof or guidance
Refs. [2], [3], [10], [11], [13]
Cite and note the
chapter dependency
Level 3
Survey or conference report, stating
only conclusions
Refs. [7], [9]
Background only, not a
load-bearing point of
argument
How to read Table 8.1: the criterion in the second column is “whether it can be
rechecked without reading the author’s other work”. Level-1 conclusions can be found
with complete proofs in the original papers; Level-2 conclusions have proofs but spread
across multiple chapters, or require the arrangement of a textbook; Level-3 conclusions
give only directions, so this paper does not use them as the load-bearing point of any
theorem. The third column lists the specific reference numbers by citation position in
this paper, so that the assignment of each level can be checked item by item rather than
given only as a category.
This paper has one self-imposed constraint: any reference used as a load-bearing
point of a theorem must be Level 1 or Level 2; Level 3 appears only in the positions of
“background” and “comparison”. Theorem 6.1 in Chapter 6 relies on the Level-1 literature
of the isospectral construction, not on a second-hand account in some survey; Theorem
3.1 in Chapter 3 relies on the Level-1 literature of the decomposition theorem together
with a Level-2 textbook. This constraint is written here so that the reader can check
item by item whether any citation in this paper oversteps its level.
The grading has one further practical use: it explains why some places in this paper
say only “by reference” without re-proving.
Re-proving a Level-1 theorem takes the
length of an entire paper, and the contribution of this paper does not lie there; writing
the responsibility for re-proof clearly is more responsible than saying “see the literature”
vaguely.
Boundary: Level-3 references are not unusable; they are the main source of summaries
and directions. The use this paper makes of Level 3 is limited to “pointing out that a
direction exists”, not to “a conclusion being true”. The difference between these two
sentences is of the same kind as the difference between “reading out” and “generating”
in Section 3.1.
8.4
Failure modes and stop-loss points of the three tasks
The three computational tasks can all fail. There are two kinds of failure: one shows
that the method is wrong, and changing the method allows progress to continue; the
other shows that the problem itself is unsolvable with current tools, and one should stop.
Distinguishing the two requires a stop-loss point written down in advance.
Table 8.2: Failure modes of the three tasks
Task
Typical failure
Which kind
Stop-loss point
Net chiral number at
a singularity
The index formula yields
no integer
Wrong method
Change the bundle or the link and compute
once more
Long-time behaviour
of the flow
The trajectory blows up
in finite time
The problem
itself
Record the singularity time and stop
pursuing long time
Moduli-space
branches
The branch number is
numerically unstable
Wrong method
Refine the mesh and recompute with a
different initial value
33

How to read Table 8.2: the second column records “the symptom observed”, the third
records “the attribution”, and the fourth records “when to stop”. The attributions of the
three differ: the first failure is usually a poor choice of bundle or link, and changing it
allows progress, so the stop-loss point is “compute once more”; the second failure is the
equation itself forming a singularity in finite time, which is not a numerical problem, so
the stop-loss point is “record the time and stop”; the third failure is numerical instability,
a matter of precision, so the stop-loss point is “recompute with a different initial value”.
The common logic of these three stop-loss points is: translate “failure” into “what to
do next”. Without this step, failure is merely failure; with it, failure becomes information.
The treatment of C4 in the ledger of this paper follows exactly the same logic: C4 is not
“failed”, but “has no executable criterion, hence is not started”, and its stop-loss point
is written in the record.
One self-imposed restriction: the three entries in Table 8.2 all assume that “the task
can be started”. If a task cannot even assemble its input (for example, no explicit link
manifold can be found), then it belongs to “not started”, not to “failed”, and should be
registered the way C4 is, rather than handled by this table. The difference between the
two states is: failure has an output that can be analysed, while not-started has no output.
Boundary: this section gives no work-time estimates.
Work time depends on the
concrete computational instance and the machine; this paper has no measured data, so
no estimate is made; wherever ordering is needed, the principle “do the validator first”
of Section 8.2 is applied, rather than ordering by imagined workload.
9
Summary, Ledger, and Consistency Checks
This chapter consolidates the 30 numbered statements from the preceding eight chapters
into a single ledger, gives the criteria for the three tiers and for tier changes, lists the four
unfinished items, states the citation closure and delivery boundaries, and finally performs
six consistency checks. This chapter introduces no new conclusions; wherever it conflicts
with the earlier chapters, this chapter governs and the earlier chapters are to be corrected
retroactively.
9.1
Three Tiers and the Master Ledger
The definitions of the three tiers agree with Chapter 1: [Proved] means that the statement and its conditions are closed and recomputable within this paper; [Programmatic]
means that the direction is clear but one link is missing, and the missing link must be
stated item by item; [Measured] means a result depending on numerical evaluation or
manual reading and requiring its premises to be stated. This paper has one [Measured]
entry, namely the energy-monotonicity criterion in row 7.2 of Table 9.1: its criterion is
a numerical difference, and it is supported by a theorem only on closed structures, so it
cannot be placed in the same tier as symbolic computation. The symbolic computation
in ledger C1 is a result recomputable on paper item by item and is treated as [Proved];
C4 is marked as not run and does not enter the ledger.
34

Table 9.1: Master ledger of numbered statements (30 rows)
Number
Statement
Label
Basis or gap
1.1
A G2-structure is a three-form on a specific orbit
proved
Definition 1.1 and the orbit
description
1.2
Torsion-free is equivalent to holonomy being
contained in G2
proved
Definition 1.2 and Theorem 3.1
1.3
Each of the four torsion components has a distinct
geometric consequence
proved
Four-row comparison in Table
1.1
1.4
Why the dimension is seven is not answered by this
paper
programmatic
The classification theorem does
not exclude other dimensions
2.1
The three rules of R1 and zero backfill
proved
Rulebook text and freeze date
2.2
C1: both exterior derivatives vanish on the flat torus
proved
Term-by-term differentiation of
constant-coefficient forms
2.3
C2: one integer cannot simultaneously carry rank
and algebra
proved
McKay counting, with a cyclic
group of order n + 1
2.4
C3: the Betti numbers of the two families sum to 7
and can increase
proved
Literature values and paired
summation
2.5
C4: a parallel spinor cannot be inferred from a
spectral gap
programmatic
No known implication; marked
not_run
3.1
Parallelism, holonomy containment, and the two
equations are equivalent
proved
Four-step proof of Theorem 3.1
3.2
The third step implying the first requires the torsion
decomposition
proved
Fernández–Gray decomposition
3.3
The cost of the torsion-free criterion is O(d3)
proved
Corollary 3.1
3.4
The existence of torsion-free structures is a closed
condition
proved
The two equations hold
simultaneously; Remark 5.1
4.1
A parallel spinor implies that the holonomy lies in G2
proved
Stabiliser identification in
Theorem 4.1
4.2
In the irreducible non-flat case, the holonomy is
exactly G2
proved
Berger classification excludes
SO(7)
4.3
A Ricci-flat metric and a parallel three-form exist
proved
Bianchi identity and contraction
4.4
It conflicts with the positive-cosmological-constant
variant
proved
Corollary 4.1
5.1
The zero-energy set equals the set of torsion-free
structures
proved
First half of Theorem 5.1
5.2
The fixed-point set of the flow equals the set of
torsion-free structures
proved
Second half of Theorem 5.1;
integration by parts
5.3
The functional cannot compare topologies across
manifolds
proved
Domain argument of Corollary
5.1
5.4
The “open condition” argument fails
proved
Remark 5.1, for two reasons
5.5
Long-time convergence of the flow is unproved
programmatic
Missing compactness estimate
and singularity analysis
6.1
The structural conditions do not determine the
second Betti number
proved
Theorem 6.1, two families of
counterexamples; b2 unbounded
above
6.2
No linear constraint on Betti numbers exists for
closed seven-manifolds
proved
Four cancellation groups in
Proposition 6.1
6.3
(21, 77) is the unique solution for the given constants
proved
Divisibility substitution; ledger
C3
6.4
The information-capacity extremum is undefined
proved
No known compactification of
the moduli space; Appendix 9.5
6.5
A selection principle must be stated and tested
independently
programmatic
Definitions such as minimal
entropy are not unified
7.1
Torsion-vanishing is decidable in finitely many steps
proved
Cost bound of Corollary P1
7.2
Energy monotonicity has a testable criterion
measured
Three-step difference in
Corollary P2, restricted to
closed structures
7.3
Adjudication point for three-generation counting
programmatic
No quantity in the framework
selects the linking manifold
How to read Table 9.1: the four columns are, in order, number, statement, label,
and basis or gap. The number is the ledger’s serial number and does not belong to the
same system as the theorem, proposition, and remark numbers in the main text: for
35

example, row 4.2 corresponds to the second step of Theorem 4.1, row 5.4 corresponds
to Remark 5.1, and row 6.3 corresponds to the formula in Remark 6.1. For the 24 rows
marked [Proved], every entry in the “Basis” column can be traced back to a specific
definition, lemma, formula, or table row, such as the enumeration with n from 1 to 8,
the four groups of paired cancellations, or the O(d3) cost bound. The one row marked
[Measured] states its premise, namely closed structures. The “Gap” column of the final
five rows states which link is missing, not an empty formula such as “remains to be
completed”.
9.2
Upgrade and Downgrade Criteria
Upgrading from [Programmatic] to [Proved] requires three conditions, all indispensable. First, the gap must be filled by a recomputable formula or lemma, not by a rewording. Second, the newly supplied link must itself have citation closure. Third, after the
upgrade, the conditional depth of the original entry must be stated; if it depends on an
unproved assumption, it may not be upgraded.
A reverse downgrade requires one of two conditions: its basis is overturned by recomputation, or an external endpoint on which it depends cannot be verified. This paper has
one instance of downgrade: the original argument of Remark 5.1, claiming that torsionfreeness is an open condition, was replaced by the domain argument. Under rule R1-3,
the original argument is retained as a trace and is not deleted.
9.3
The Four Unfinished Items
Of the five [Programmatic] entries, four are “unfinished”, corresponding item by item
as follows. First, the choice of dimension, in row 1.4 of Table 9.1, lacks an independent
argument. Second, the long-time convergence of the flow, in row 5.5, lacks compactness
and singularity analysis. Third, the selection principle, in row 6.5, lacks an accepted
definition. Fourth, the adjudication point for three-generation counting, in row 7.3, lacks
a selection quantity for the linking manifold. The fifth entry is C4 in row 2.5: it is marked
not_run and belongs to “not run” rather than “unfinished”. The two cannot be counted
together, so this section says four rather than five. The numbering is always written
“Table 9.1, row X”, distinct from section numbers.
Two further items must be declared. First, the second family of counterexamples
in Theorem 6.1 gives only the judgements “can increase” and “can exceed 98”, without
recomputing the specific Betti numbers; hence this paper claims no specific large value.
Second, the simply connected premise of Theorem 4.1 is not discussed in other cases;
in the non-simply-connected case, the conclusion weakens to “lies in G2”. This point is
recorded in Boundary 1.
9.4
Citation Closure and Delivery Boundaries
The citation closure is self-checked in the order of the bibliography: all 13 references
appear at least once in the main text, and none appears only in the bibliography. Five
key endpoints must be stated here: the holonomy classification comes from Reference
[1]; the torsion decomposition comes from References [2] and [3]; the correspondence between parallel spinors and parallel forms comes from Reference [4]; the two constructions
come respectively from References [5] and [6]; the partial results on the Laplacian flow
36

come from Reference [8]; the singularity mechanism comes from Reference [9]; the general
framework of stable forms comes from References [10] and [11]; the construction of complete exceptional holonomy metrics comes from Reference [12]; and the general theory of
Einstein manifolds comes from Reference [13].
There are six delivery boundaries. First, this paper does not claim that G2 is the
internal geometry of the universe.
Second, this paper does not claim that the three
generations have been explained. Third, the conclusion of Theorem 5.1 is “selects torsionfreeness”, not “selects a unique geometry”. Fourth, the premise of Theorem 4.1, “a parallel
spinor exists”, is an input. Fifth, Theorem 6.1 negates only the determination of b2 and
of topology by the structural conditions; it does not negate the variational principle. Its
second-level strength, namely that the sum is not fixed, requires b3, which this paper
has not computed. Sixth, this paper has only one [Measured] entry, namely row 7.2 of
Table 9.1; it is a numerical criterion, not an engine reading, so this paper provides no
statistical output from any external engine.
Statement of scope.
This paper is an internal settlement paper of the series. The
series letter in the title, the read-only ledgers in Chapter 2, the subsection Falsification
and Correction Record, and Appendix 9.5 are internal trace configurations. The independently readable mathematical content is Chapter 1, Chapters 3 through Section 8, Appendices 9.5 through 9.5, and Appendix 9.5. The basis for this division is the dependence
of the argument: the independent parts contain no citation to ledger state, to conclusions
of other installments, or to the author’s previous statements. The trace-bearing parts
serve only a retrospective function within the series, and their conclusions do not enter
the premises of any theorem. The mathematical conclusions and the numerical values in
Tables 1.1, 3.1, 4.1, 5.1, 6.1, 7.1, and 9.1 are unaffected by this division.
Table 9.2: Consistency checks (six items)
Check item
Content
Result
Labels and ledger
The 30 rows correspond item by item to the labels in each chapter
Consistent
Numerical
recomputation
7, 98, 21, 77, 8, 1 checked by hand item by item
Consistent
Terminology
unification
Torsion-free, torsion quadruple, parallel spinor, functional domain
Consistent
Bibliography
numbering
13 entries, with one-to-one correspondence between the text and the
bibliography
Consistent
Tier discipline
Axioms and boundaries are each assigned a tier according to the facts,
without mixing
Consistent
Tense discipline
not_run and C4 are never cited in the perfect tense
Consistent
How to read Table 9.2: the six items are self-checked one by one. The fifth item echoes
Chapter 1: the three definitions are assigned [Proved], and the five boundary statements
are assigned tiers according to the facts; the two cannot be interchanged. The sixth item
echoes Chapter 2: C4 is always recorded as not_run, so no position in the main text may
say that it “has been run” or that a value “has been measured”.
9.5
The Two Strength Levels of Theorem 6.1 and One Uncomputed Quantity
Theorem 6.1 is often quoted as a single sentence, but it actually has two levels of strength,
and the evidence for the two levels is different. This section separates the two levels and
registers the missing side as uncomputed.
37

First level.
The second Betti number is not determined by this family of conditions.
The evidence is that two families simultaneously satisfy all five premises while b2 differs:
a torus quotient gives b2 = 0, while a twisted connected sum gives
b2 = b2(positive block) + b2(negative block) + 1,
and the two blocks may be chosen large enough to make this sum arbitrarily large. This
level requires only existence and an addition formula; it is proved.
Second level.
The sum of the second and third Betti numbers is not fixed at 98. To
refute an equality between two quantities, one must give a pair satisfying the conditions
whose sum is not 98.
The second family gives only the increase of b2, not b3.
If b3
decreases correspondingly as b2 increases, the sum may still remain 98, in which case the
second family does not constitute a counterexample. Therefore this level currently lacks
one side, and this paper makes no assertion.
The supplementary computation.
The plan for the supplementary computation is
explicit: apply the Mayer–Vietoris sequence to the Kovalev construction, connect the
homology of the two blocks with that of the matching tori, and obtain
b3 = b3(positive block) + b3(negative block) + d2,
where d2 is the dimension of the cokernel induced by the gluing map on second homology.
This step requires the gluing map to be written explicitly; this paper has not done so.
Hence it registers only the shape of the formula, not a numerical value.
Accounting.
The basis column of row 6.1 in Table 9.1 is rewritten as “two families of
counterexamples, b2 unbounded above”, and the phrase “Betti-number pair” is no longer
used. The statement of Theorem 6.1 is correspondingly split into two levels: the first
level is assigned [Proved], the second level is assigned “uncomputed”, and it is registered
in Appendix 9.5.6. The effect of this change is to retract the strength of the theorem
from “the sum is also not fixed” to “b2 is not fixed”, while retaining the half needed to
refute “topological uniqueness”.
Lesson.
Negative theorems slide most easily between “existence” and “universality”:
giving one example with a different b2 refutes only “b2 is fixed”; to refute “the sum equals
98”, one must give an example whose sum is not 98. A single quantity on one side cannot
refute an equality between two quantities. This rule belongs to the same class of discipline
as “the domain determines whether a comparison can hold” in Chapter 5; here what is
missing is data rather than a domain.
Falsification and Correction Record
This subsection registers the items one by one in a fixed format: original idea →falsification method →asset destination. All three are hard requirements: the original idea
must be written as a decidable statement; the falsification method must give a concrete
counterexample, formula, or recomputation result; and the asset destination must identify where the failure lands in the main text. Where there is none, write “none”, but this
subsection may not be omitted.
38

Record A-1 (torsion-freeness is an open condition, so topology cannot be
inverted).
Original idea. The torsion-free condition is a second-order partial differential equation, and the existence of its solutions is “an open condition on topology rather
than an equation”; hence the functional cannot invert topology. Falsification method.
On a fixed manifold, torsion-freeness is given by two equations and is a closed condition; moreover, “existence is open with respect to topology” has no precise meaning on a
topological space. Asset destination. Remark 5.1 is changed to the domain argument:
the functional is defined on a single manifold, and comparison across manifolds lacks a
bridge. Corollary 5.1 is correspondingly rewritten; the original argument is retained as a
trace in the downgrade note of Section 9.2.
Record A-2 (structural conditions fix the Betti numbers).
Original idea. The
conditions of seven dimensions, compactness, holonomy exactly G2, and Ricci-flatness
suffice to determine the Betti-number pair, or at least the sum. Falsification method.
The torus quotient gives sum 7, while the twisted connected sum gives a sum that can
be arbitrarily large, and both families satisfy all the conditions. Asset destination.
Theorem 6.1, Table 6.1, and ledger C3.
Record A-3 (a single singularity gives both rank eight and three generations).
Original idea. One ADE singularity can simultaneously produce a rank-eight gauge
group and three generations of fermions, so one integer carries two meanings. Falsification method. In McKay counting, the same integer n is read as both the number of
nontrivial irreducible representations and the Lie-algebra rank; for the cyclic type these
two are equal. But “fermion algebra” is neither of these two quantities, so using that
integer to carry “three generations” is a category mistake. Asset destination. Ledger
C2, row 2.3 of Section 9.1, and Boundary 4.
Record A-4 (existence of a parallel spinor can be derived from the spectral
gap).
Original idea. The spectral-gap condition is strong enough to imply the existence of a parallel spinor. Falsification method. The spectral gap is a metric functional,
while the existence of a parallel spinor is a holonomy and topology condition; there is
no known general implication between them, and no executable criterion exists. Asset
destination. Ledger C4 is marked not_run, and row 2.5 of Table 9.1 is assigned the
programmatic tier.
Record A-5 (b2 +b3 = 98 is a topological constraint).
Original idea. The sum of
the Betti numbers of a G2 manifold is constrained to be 98. Falsification method. For
a closed seven-manifold, the Euler characteristic cancels identically in four groups under
dual pairing and is zero, yielding no linear constraint. Asset destination. Proposition
6.1, Remark 6.1, and ledger C3.
Record A-6 (G2 is a maximal subgroup, hence must be G2).
Original idea.
Since G2 is a maximal subgroup of the special orthogonal group, irreducible sevendimensional holonomy contained in G2 should “exactly” be G2. Falsification method.
Maximality can exclude only intermediate groups, not the special orthogonal group itself; excluding the latter uses the premise of a parallel spinor. Asset destination. The
detailed explanations of steps two and five of Theorem 4.1, and the three-tier distinction
in Table 4.1.
39

Record A-7 (the energy identity holds equally on noncompact manifolds).
Original idea.
The integration-by-parts identity is independent of compactness, so
Theorem 5.1 can be extended to the noncompact case. Falsification method. In the
noncompact case the boundary term need not vanish, and even short-time existence of
the flow is problematic; the identity relies on the condition of having no boundary. Asset
destination. The premise of Theorem 5.1 states “closed”, Corollary P2 lists noncompact
manifolds and initial data with singularities among its failure conditions.
Record A-8 (invariance implies parallelism in one sentence).
Original idea.
Holonomy containment in G2 directly gives parallelism of the structure, with no additional
argument required. Falsification method. “Invariance under the holonomy group” and
“parallel along every curve” differ by a simple-connectedness condition; one must use the
uniqueness of the three-form at each point to pin down the structure before the gap
can be filled. Asset destination. The second paragraph of the proof of Theorem 3.1,
namely (ii) implying (i), with the technical condition of this step stated at the end of
that paragraph.
The self-imposed restriction of this subsection is as follows. Among the eight records,
A-1 and A-7 belong to “argument error”, A-2, A-5, and A-6 to “proposition overturned
by a counterexample”, A-3 and A-4 to “category mistake”, and A-8 to “step skipping”.
The four types of failure are converted into assets differently: the asset of an argument
error is the replacement argument, namely the domain argument and the compactness
premise; the asset of an overturned proposition is the counterexample together with the
downgraded conditional proposition; the asset of a category mistake is the ledger record
itself, because it displays the misplacement; and the asset of step skipping is the technical
condition that fills the gap. Only by writing them separately does the record become an
asset list.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. All numerical figures
quoted in this paper are recomputed locally and registered in the external ledger of
Chapter 2.
References
[1] Berger, M. “Sur les groupes d’holonomie homogène des variétés à connexion affine
et des variétés riemanniennes.” Bulletin de la Société Mathématique de France 83
(1955): 279–330.
[2] Fernández, M., and A. Gray. “Riemannian manifolds with structure group G2.” Annali di Matematica Pura ed Applicata 132 (1982): 19–45.
40

[3] Salamon, S. M. Riemannian Geometry and Holonomy Groups. Harlow: Longman
Scientific and Technical, 1989.
[4] Wang, M. Y. “Parallel spinors and parallel forms.” Annals of Global Analysis and
Geometry 7, no. 1 (1989): 59–68.
[5] Joyce, D. D. Compact Manifolds with Special Holonomy. Oxford: Oxford University
Press, 2000.
[6] Kovalev, A. “Twisted connected sums and special Riemannian holonomy.” Journal
für die reine und angewandte Mathematik 565 (2003): 125–160.
[7] Bryant, R. L. “Some remarks on G2-structures.” In Proceedings of the Gökova
Geometry-Topology Conference 2005, 75–109. Somerville, MA: International Press,
2006.
[8] Lotay, J. D., and Y. Wei. “Laplacian flow for closed G2 structures: Shi-type estimates, uniqueness and compactness.” Geometric and Functional Analysis 27, no. 1
(2017): 165–233.
[9] Acharya, B. S., and S. Gukov. “M theory and singularities of exceptional holonomy
manifolds.” Physics Reports 392, no. 3 (2004): 121–189.
[10] Hitchin, N. J. “Stable forms and special metrics.” In Global Differential Geometry:
The Mathematical Legacy of Alfred Gray, edited by M. Fernández and J. A. Wolf, 70–
89. Contemporary Mathematics 288. Providence: American Mathematical Society,
2001.
[11] Karigiannis, S. “Flows of G2-structures, I.” Quarterly Journal of Mathematics 60,
no. 4 (2009): 487–522.
[12] Bryant, R. L., and S. M. Salamon. “On the construction of some complete metrics
with exceptional holonomy.” Duke Mathematical Journal 58, no. 3 (1989): 829–850.
[13] Besse, A. L. Einstein Manifolds. Berlin: Springer, 1987.
[14] Zhou, C., and Z. Zhou. “Algebraic Stability and Cosmological Structure 0: The
Principle of Algebraic Stability—The Ultimate Form of Physical Laws.” Zenodo,
2026. https://doi.org/10.5281/zenodo.24877665.
Appendix A. Component-by-Component Accounting
of the Four Torsion Components
This section records the decomposition of Definition 1.3 as a checkable table. The degrees
of the four components and the exterior derivative in which each appears constitute the
sole accounting basis for the determination; a single misrecording will lead one to misjudge
a configuration satisfying only one equation as torsion-free.
41

Table A.1: Appearance of the four components in the exterior derivatives
Component
Degree
Appears in dφ
Appears in d∗φ
Scalar component
0
Yes, with a constant multiple
No
One-form component
1
Yes, entering via the wedge product
No
Fourteen-dimensional
component
2
No
Yes, with a constant multiple
Twenty-seven-dimensional
component
3
Yes, entering via the Hodge star
No
Reading of Table A.1. The third and fourth columns together yield the correct procedure for the determination: dφ = 0 excludes three components at once, while d∗φ = 0
excludes the remaining one. Any determination that tests only one of these equations
will overlook more than half of the components, among which overlooking the fourteendimensional component is the most common, since it appears only in the second equation.
Appendix B. Dimension Count for the Spinor Stabiliser
This appendix verifies the arithmetic of the second step of Theorem 4.1. The spinor group
in dimension seven has dimension 21, which is the dimension of the seven-dimensional orthogonal group; in the eight-dimensional real spinor representation, the orbit of a nonzero
vector under the action of the spinor group is the entire unit sphere, of dimension 7. By
the dimension relation between an orbit and its stabiliser, the dimension of the stabiliser
equals 21 minus 7, namely 14, and 14 is precisely the dimension of G2.
This is the
arithmetic basis for the identification “the stabiliser is G2”.
One common confusion must be pointed out: if one takes the dimension of the spinor
representation, 8, and subtracts the orbit dimension 7, one obtains 1, which differs greatly
from 14. The error lies in mistaking “the dimension of the representation space” for “the
dimension of the group”—the term on one side of the subtraction must be the group
dimension 21. This error is extremely common in texts of this kind, because the two
numbers 8 and 7 recur throughout the discussion and are easily subtracted by habit.
Table B.1: Dimension count
Quantity
Value
Description
Dimension of the spinor group
21
Dimension of the seven-dimensional orthogonal group
Dimension of the spinor
representation
8
Real representation; does not enter the subtraction
Dimension of the orbit of a nonzero
vector
7
Unit sphere
Dimension of the stabiliser
14
21 minus 7, equal to the dimension of G2
Reading of Table B.1. The annotation “does not enter the subtraction” on the second
row is intended to block the habitual subtraction described above.
The value 14 in
the fourth row agrees with the dimension of G2, showing that the stabiliser and G2
are compatible in dimension; dimensional compatibility is only a necessary condition.
Stability further requires the structural fact that “this stabiliser is a simply connected
exceptional group”, which is furnished by the representation theory of the spinor group
and is not reproved here.
42

Appendix C. The Energy Identity and the Boundary
Term
This appendix writes out in full the identity used in Theorem 5.3. For a 3-form φ on
a compact seven-dimensional manifold without boundary, the integral over the whole
manifold of the inner product of the Hodge Laplacian acting on φ with φ equals the
integral of the sum of the squared norm of dφ and the squared norm of d∗φ. If the manifold
has boundary, a boundary term must be added on the right-hand side, whose sign depends
on the orientation of the boundary; when this term is nonzero, “the Laplacian vanishes”
no longer forces the two exterior derivatives to vanish.
Table C.1: Forms of the identity on three types of manifold
Manifold type
Boundary term
Does the
conclusion hold
Additional cost
Compact without
boundary
None
Holds
None
Compact with boundary
Present, sign depends on
orientation
Fails
Boundary conditions required
Non-compact complete
Limit taken after
truncation
Conditionally
valid
Decay estimates required
Reading Table C.1. The second row is the arithmetic form of record A-7: when the
boundary term is nonzero, the identity yields only an inequality. The “conditionally valid”
in the third row means that the limit may be taken when the structure has sufficient decay,
while the decay estimates themselves require an additional proof, which is not addressed
in this paper.
Appendix D. Betti-Number Additivity for the Two
Families of Constructions
This appendix explains the arithmetic origin of the second family in Theorem 6.1. The
twisted connected sum glues two asymptotically cylindrical seven-manifolds along a transverse torus; the Mayer–Vietoris sequence connects the homology of the two pieces. Since
the first homology of the transverse torus has dimension 7, and both the intersection
and the union of the two pieces are connected, the relevant terms in the sequence cancel,
yielding that the second Betti number equals the second Betti number of the positive
piece plus the second Betti number of the negative piece plus one. The third Betti number is determined jointly by the third Betti numbers of the two pieces and the gluing
map, and must be computed case by case; we do not recompute it here.
Table D.1: Additive relations and comparison with 98
Construction
b2
Sum
Remarks
Torus quotient
0
7
Classical result, verifiable
Twisted connected sum, both pieces
with b2 = 0
1
Not recomputed
Additive relation gives 0 + 0 + 1
Twisted connected sum, one piece
with large b2
Large
Can exceed 98
Additive relation grows with the
parameter
Reading Table D.1. The 1 in the second row is a direct consequence of the additive
relation and can be computed by hand; the third row only indicates a trend. The purpose
43

of this table is not to provide specific numerical values, but to show that the quantity
“sum” has no upper bound in the second family, and therefore cannot serve as a constraint.
Appendix E. Why the Information-Capacity Functional Is Undefined
This section spells out in detail the criterion stated in row 6.4 of Section 9. Let the
information capacity be the second Betti number plus the third Betti number plus one,
and suppose it is claimed to attain a maximum on the moduli space of G2 manifolds. For
this assertion to be meaningful, three ingredients are required in advance: the underlying
set of the moduli space, a topology on it, and the continuity of the functional with respect
to that topology. At present, none of the three is complete.
Proposition E.1 (Constant within a branch). [Proved] On a branch of the moduli
space of G2 manifolds sharing the same topological type, the information capacity is identically constant. Consequently, its extremal problem is meaningful only at the level of
“comparison between branches,” while the structure of the set of branches is unknown.
Remark E.2 (What is preserved). The content preserved here is the reduction of an extremal argument to a “branch comparison” problem, which makes the locus of its difficulty
transparent. It is easily misread as the claim that a sufficiently large moduli space suffices
to single out a maximal point; in fact, the constancy within a branch makes “maximality”
depend entirely on an ordering between branches, and no such ordering has been defined.
Proof. The Betti numbers are topological invariants. Since the topological type is unchanged within a single branch, the Betti numbers are unchanged, and hence the functional is unchanged.
The consequence of this proposition is as follows: even if a compactification of the
moduli space were constructed, the extremum of the functional could only lie on the
closure of a branch, and the topological structure of the closure of a branch is less clear
than that of the original moduli space. Therefore, the route of “selecting the topology
by an extremum” falls short not of a single technical lemma, but of an entire geometry
of the branches of the moduli space.
Appendix F. Ledger Snapshot and Recomputation Instructions
This appendix gives the minimal recomputation path for the four records of Section 2.
C1: take constant-coefficient three-forms and compute the exterior derivative and the coexterior derivative term by term; since the coefficients are constant, both terms vanish,
and the curvature is zero at the same time. C2: enumerate the number of non-trivial
irreducible representations separately for the cyclic and exceptional cases, and compare
with the rank of the Lie algebra; for the cyclic case the two coincide, while for the exceptional case the number of representations is 8 and the rank is also 8, but the “algebra”
is not the number of representations, and hence cannot carry “three generations”. C3:
group by duality pairing, so that the four groups cancel pairwise; then compare the sums
of the two families of known examples. C4: not run, no recomputation path.
44

Table F.1: Status of the four records
Number
Status
Recomputation cost
Output form
C1
run
one term-by-term differentiation
all zero
C2
run
one enumeration
rank 1 to 8
C3
run
one paired summation
identically zero
C4
not_run
none
no output
How to read Table F.1. The costs in the third column are all of the order of “one
hand computation”. This is no coincidence but the result of ledger discipline: any check
whose cost exceeds the order of a hand computation is marked not_run throughout this
paper, and is never written as run.
Appendix G. Table of Symbols
Table G.1: Main symbols
Symbol
Meaning
First appearance
φ, φ0
G2 three-form, standard form
Definition 1.1
∇, g
Levi-Civita connection, induced metric
Definition 1.2
τ
torsion quadruple
Definition 1.3
ψ
parallel spinor
Definition 4.1
E
energy functional
Definition 5.1
b2, b3
second and third Betti numbers
Theorem 6.1
P1, P2, S1, S2, U1
five pre-registered corollaries
Chapter 7
How to read Table G.1. This table lists only those symbols used across chapters; local
notation within a chapter (such as the component expansion of φ or the gluing maps)
is defined in place at each point of use. The identifiers in the seventh row are the preregistered corollary numbers, in one-to-one correspondence with the main text of Chapter
7.
Appendix H. A Comparison of Six Pairs of NearSynonymous Terms
Several pairs of terms in this paper are frequently conflated in the literature, and such
conflation leads directly to erroneous arguments. This section compares them one by one,
specifying the usage adopted here and the consequences of confusion.
45

Table H.1: Six pairs of near-synonymous terms
Term pair
Usage in this paper
Consequence of conflation
Locus
Holonomy and
stabiliser
Holonomy is the group generated
along closed loops; the stabiliser is the
group fixing a form
Reading “holonomy
containment” as “existence of
the form”
Chapter 3
Parallel and closed
Parallel implies closed; closed does
not imply parallel
Verifying only one equation and
then claiming torsion-freeness
Table 3.1
Structural existence
and structural
torsion-freeness
The former is an open condition; the
latter is a closed condition
Treating “existence” as
“uniqueness”
Remark 5.1
Reading off and
generating
The former is uniquely determined by
the data; the latter constructs from
nothing
Reading equivalence as
emergence
Theorem 3.1
Reachable and forced
The former holds for some example;
the latter holds in all cases
Treating an example as a proof
of uniqueness
Section 6.3
Net difference and
total count
The former subtracts positive from
negative; the latter counts directly
Reading “zero” as “none”
Section 6.1
How to read Table H.1. The third column gives the direct consequence of conflating each pair, and the fourth column indicates where this paper handles that pair.
The six pairs fall into three classes: the first class is “global versus local” (holonomy
versus stabiliser, parallel versus closed); the second class is “existence versus uniqueness”
(structural existence versus torsion-freeness, reachable versus forced); the third class is
“direction versus magnitude” (reading off versus generating, net difference versus total
count). What the three classes share is that both sides are correct, but they answer
different questions; substituting one question for the other produces error.
A practical suggestion: when reading this paper, if one encounters a sentence of the
form “hence unique”, return first to the second and third classes of this table to check
whether the question at issue is “existence” or “uniqueness”. Among the six pairs, the two
involving uniqueness (structural existence versus torsion-freeness, reachable versus forced)
form the linguistic foundation of all negative conclusions in this paper; the remaining four
are technical clarifications.
Appendix I. Recomputation Record for the Dimension
Counts and the Counts
This appendix lists, item by item, the four groups of arithmetic repeatedly cited in the
main text, so that they may be checked independently. Any quantity that has not been
computed is explicitly registered in I.6, and is never written as “computable”.
I.1
The five dimension accounts of Section 1.3
The dimension of Λ2(R7) is 21, which decomposes under G2 into two blocks, 7 and 14,
with 21 = 7 + 14; the dimension of Λ3(R7) is 35, which decomposes into three blocks,
1, 7 and 27, with 35 = 1 + 7 + 27; the dimension of G2 equals 21 −7, namely 14; the
dimension 8 of the spinor representation equals 1 + 7; the tangential degrees of freedom
of a G2-structure equal 35 −1, namely 34. All five accounts can be verified by summing
term by term.
46

I.2
The automorphism-group dimensions of Table 1.3
The automorphisms of the real algebras are as follows: for the real numbers, 1-dimensional
(the identity); for the complex numbers, regarded as a real algebra, the group of order two
(the identity and conjugation), of dimension 0; for the quaternions, SO(3), of dimension
3; for the octonions, G2, of dimension 14. The numerical values in these four rows are
not the same quantity as “the dimension of the imaginary part 1, 1, 3, 7”, and the two
must not be listed together.
I.3
The four rows of the McKay count
The cyclic group of order n + 1 corresponds to the n-th entry of the A series, and the
number of non-trivial irreducible representations coincides with the rank, namely n: the
cyclic group of order two gives rank 1, that of order three gives rank 2, and that of order
four gives rank 3; the binary tetrahedral group gives E6, with 6 non-trivial representations
and rank 6; the binary octahedral group gives E7, with 7 non-trivial representations and
rank 7; the binary icosahedral group gives E8, with 8 non-trivial representations and rank
8. Hence the reading of “one integer simultaneously as the number of representations and
as the rank” holds throughout the ADE table, but in the cyclic case the order of the group
must be stated explicitly, otherwise the two differ by one.
I.4
(21, 77)
From 11×21 = 3×77 the proportion holds; substituting 21+77 = 98 gives 98 = 98. The
uniqueness comes from the fact that the equation 14k = 98 has only one integer solution,
and is independent of the geometry.
I.5
The Betti numbers of the torus quotient
The seven-dimensional torus has (1, 7, 21, 35, 35, 21, 7, 1); the known construction, after
resolution, gives (0, 7), whose sum is 7. The twisted connected sum family yields only an
addition formula for b2, not for b3, so its “sum” enters no assertion.
I.6
Registration of the uncomputed terms
First, the b3 of the Kovalev construction and the dimension of the cokernel of the gluing
map have not been computed. Second, whether the flat metric of A3 on the torus-quotient
family satisfies the uniformisation “for all s ≥s0” has not been computed. Third, an
explicit example in which the holonomy is properly contained in G2 in the non-simplyconnected case has not been computed, and is registered only according to boundary
1.
Acknowledgements
The verification of the arithmetic and the editorial revision of the text of this paper
were carried out by the author; the auxiliary tools used in the process served only for
format conversion. All dimension accounts and counts can be recomputed independently
according to Appendix I, and the uncomputed terms have been registered in I.6 and are
not asserted.
47

Author’s declaration
The strength of the conclusions of this paper is governed by the ledger tiers: entries
marked as proved are recomputable, measured entries must state their hypotheses, programmatic entries lack one link, and uncomputed entries do not enter any theorem.
48
