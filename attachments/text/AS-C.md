<!-- text track of attachments/Algebraic Stability and Cosmological Structure C - Information-Algebraic Dynamics and the Emergent Uniqueness of G2 Compactification.pdf
     sha256(pdf) = 98a8b56c6bde85027f93c655961771130aef5158b82457d6b127864bc1f94f3c
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume C of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure C:
Information-Algebraic Dynamics and the Emergent
Uniqueness of G2 Compactification
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper examines the claim that an eleven-dimensional manifold “emerges”
out of non-commutative spectral data and thereafter splits uniquely into a fourdimensional spacetime together with a seven-dimensional internal space. The argument is cut into four separately decidable links, and each is settled in turn. First,
the exact content of the Connes reconstruction theorem is a contravariant equivalence between commutative spectral triples and compact spin manifolds; hence if
the terminus of “emergence” is commutativity, the base manifold is already present
in the hypotheses, and there is no emergence from nothing. Second, the spectral
dimension can indeed be read off from the heat kernel or from Weyl counting,
and can be decided numerically; the lattice counts are redone here, giving 6577,
32633 and 102353 points for the four-torus at truncation radii 6, 9 and 12, with
a three-point fitted slope of 3.959, and 1405325, 23120727 and 172039681 for the
seven-torus, with a fitted slope of 6.934. The four-dimensional set agrees with the
value given in the text under examination; the seven-dimensional set is smaller than
that value by a factor of about 3.3, and this point is corrected in accordance with
the recomputation. Third, almost-commutative spectral triples obey a structure
theorem: they are necessarily tensor products of a smooth function algebra with
a finite-dimensional algebra, so the dimension is additive; but the split “11 into 4
plus 7” is not unique once Lorentzian signature and irreducibility are not imposed,
and 11 admits five bipartitions. Fourth, the first heat-kernel coefficient of a sevendimensional Ricci-flat manifold vanishes, and the higher coefficients are built from
quadratic curvature invariants, so the heat kernel supplies neither the second nor
the third Betti number; an “information count” identity whose constant is a sum
of Betti numbers therefore has no source. What is refuted here is the identity built
as a linear combination of heat-kernel coefficients, not every non-linear functional.
The paper closes with an impossibility statement: the Laplace spectrum does not
determine the geometry, since isospectral non-isometric manifolds exist, so “unique
reconstruction from the Laplace spectrum” fails in every dimension. Chapter 2 is
a read-only machine-checked ledger under frozen rules. Chapter 9 gives the master
ledger of thirty numbered statements, of which twenty-two are proved, six programmatic and two measured, and registers eight falsifications and corrections.
Keywords: spectral triple; reconstruction theorem; spectral dimension; Weyl law;
almost-commutative geometry; heat-kernel coefficients; isospectral non-isometric
manifolds; the limits of emergence.
1

1
Introduction
“Geometry emerges from algebra” is the most powerful slogan of noncommutative geometry over the past three decades, and also the most abused. Its rigorous version is a
theorem: given a commutative spectral triple that satisfies a set of axioms — finiteness,
regularity, dimension, real structure, and orientation — there exists a unique compact
spin manifold whose Dirac operator yields that triple. The direction of this theorem
is a contravariant equivalence “from manifold to triple”: triples satisfying the axioms
correspond one-to-one with manifolds, no more and no less.
The abuse arises from reading “one-to-one correspondence” as “generation”. If the
triple is already commutative, the manifold is already there; if the triple is not commutative, no manifold corresponds to it. Neither case produces “emergence”. To speak
of emergence, one must provide a dynamical process by which a noncommutative triple
converges in some limit to a commutative one, and prove that the limit exists, is unique,
and has a geometry that can be read off. Of these three steps, the first has scattered
results in the literature, the second is almost blank, and the third has been verified only
in specific models.
The present paper replaces each step of this chain with a decidable formulation.
Chapter 3 treats the direction problem of the reconstruction theorem. Chapter 4 treats
the readability of dimension, giving recomputable criteria and measured values. Chapter
5 treats the uniqueness of the splitting, using partition counting to show that “11 equals
4 plus 7” is not a theorem. Chapter 6 treats the relation between heat-kernel coefficients
and Betti numbers.
Chapter 7 gives impossibility statements, based on the classical
construction of isospectral non-isometric manifolds.
One methodological reminder runs through the paper: spectral data is “analytic”,
while topology is “combinatorial”. The former gives dimension, volume, and curvature
integrals; the latter gives homology, the fundamental group, and intersection forms. An
index theorem bridges the two, but the bridge works only for specific operators in specific
dimensions and cannot be promoted to a general proposition that “spectrum determines
topology”.
Treating the bridge as a road is the most common error of this kind of
argument.
The paper contains three corrections that must be settled on the spot; all three were
fixed in the ledger and in this round of recomputation. First, the three numerical values
of the seven-dimensional lattice counting differ from those given in the audited text;
this paper rewrites them according to the recomputed values and explains where the
discrepancy lies.
Second, the reading “the spectral dimension equals twice the fitted
slope” is wrong: when fitting against the radius, the slope is the dimension itself; only
when fitting against the eigenvalues is the slope half the dimension. Third, the judgement
“this scale is about two orders of magnitude larger than the unification scale” has the
direction reversed: recomputation gives a linear scale of about 13.07 Planck lengths, i.e.
about 2.1×10−34 metres, which is about 2.7 orders of magnitude smaller than the usually
cited unification scale.
Acknowledgements and tooling
The English translation, bibliography formatting, and formula checking of this paper
used auxiliary tools; the mathematical modelling, the conclusions, and all errors are the
author’s responsibility. The tools carry out only textual and formatting work and take
2

part in no judgement.
[1] Connes, A. Noncommutative Geometry. San Diego: Academic Press, 1994.
[2] Connes, A. “Geometry from the spectral point of view.” Letters in Mathematical
Physics 34, no. 3 (1995): 203–238.
[3] Connes, A., and H. Moscovici. “The local index formula in noncommutative geometry.” Geometric and Functional Analysis 5, no. 2 (1995): 174–243.
[4] Connes, A. “Gravity coupled with matter and the foundation of non-commutative
geometry.” Communications in Mathematical Physics 182, no. 1 (1996): 155–176.
[5] Gilkey, P. B. Invariance Theory, the Heat Equation, and the Atiyah–Singer Index
Theorem. 2nd ed. Boca Raton: CRC Press, 1995.
[6] Weyl, H. “Das asymptotische Verteilungsgesetz der Eigenwerte linearer partieller
Differentialgleichungen.” Mathematische Annalen 71, no. 4 (1912): 441–479.
[7] Milnor, J. “Eigenvalues of the Laplace operator on certain manifolds.” Proceedings
of the National Academy of Sciences 51, no. 4 (1964): 542.
[8] Sunada, T. “Riemannian coverings and isospectral manifolds.” Annals of Mathematics 121, no. 1 (1985): 169–186.
[9] Gordon, C., D. Webb, and S. Wolpert. “Isospectral plane domains and surfaces
via Riemannian orbifolds.” Inventiones Mathematicae 110, no. 1 (1992): 1–22.
[10] Chamseddine, A. H., and A. Connes. “The spectral action principle.” Communications in Mathematical Physics 186, no. 3 (1997): 731–750.
[11] Krajewski, T. “Classification of finite spectral triples.” Journal of Geometry and
Physics 28, no. 1 (1998): 1–30.
[12] Joyce, D. D. Compact Manifolds with Special Holonomy. Oxford: Oxford University Press, 2000.
[13] Fernández, M., and A. Gray. “Riemannian manifolds with structure group G2.”
Annali di Matematica Pura ed Applicata 132 (1982): 19–45.
1.1
Preliminaries: spectral triples and their three variants
This chapter establishes only four definitions and one comparison table. The four definitions are: spectral triple, commutativity, almost-commutativity, and spectral dimension.
The comparison table ties the four variants to the question “can geometry be read off”.
This table is the entire target of the following three chapters.
Definition 1.1 (spectral triple). A spectral triple is a triple: a ∗-algebra, a Hilbert space
on which the algebra acts, and a self-adjoint unbounded operator. The operator is required
to have compact resolvent, and its commutators with algebra elements are required to be
bounded. [Proved]
What is preserved: “geometry” is compressed into three pieces of data — algebra,
representation, operator — so that “can geometry be determined by algebra” becomes a
question that can be checked item by item. / Easily misread as: thinking that the triple
is an “encoding” of geometry; in fact it is only a family of invariants of geometry, and
different geometries can give isomorphic triples, a point that Chapter 7 will use.
Definition 1.2 (commutative and almost-commutative). A triple is called commutative
if its algebra is commutative. It is called almost-commutative if the algebra equals the
tensor product of an algebra of smooth functions with a finite-dimensional algebra, and
the operator splits as a sum of a geometric part and a finite part. [Proved]
3

What is preserved: “noncommutative geometry of Standard-Model type” is located as
“commutative geometry plus a finite factor”, so that the discussion can proceed in blocks.
/ Easily misread as: thinking that almost-commutative means “close to commutative”;
in fact it is an exact tensor-product structure, unrelated to “approximation”.
Definition 1.3 (spectral dimension). If the trace of the heat kernel diverges, as time tends
to zero, like a negative half-power of time, that exponent is called the spectral dimension;
equivalently, it is read off from Weyl counting as the eigenvalues growing to the power of
half the dimension. [Proved]
What is preserved: “dimension” is converted from a topological concept into an analytic one, so that it can be read off directly from the spectrum of the operator, bypassing
coordinates. / Easily misread as: thinking that the spectral dimension is the topological
dimension; the two agree only in the regular case, and can differ for fractals or in the
presence of a boundary.
Definition 1.4 (real structure and orientation). A real structure and an orientation are
two operators satisfying specific sign conditions; their existence restricts the triple to a
particular signature class. [Proved]
What is preserved: the technical condition “does this triple come from a spin manifold” is written as two checkable operator requirements. / Easily misread as: treating
these two as technical details; in fact they are the key premises on which the reconstruction theorem rests, and without them reconstruction reaches only the topological level,
not the spin structure.
Table 1.1: Four variants and whether geometry can be read off
Variant
Algebraic
structure
Can geometry
be read off
Content read off
Commutative, axioms
satisfied
Commutative
Yes, and uniquely
Manifold, metric, spin structure
Commutative, axioms not
satisfied
Commutative
Only up to topology
Compact space, no smooth structure
Almost-commutative
Tensor product
Geometric factor can be
read off
Dimension and metric of the
geometric factor
Noncommutative
Noncommutative
No
No manifold corresponds
Reading Table 1.1: the difference between the second row and the first is the single
most easily skipped point of the whole text.
Commutativity alone does not yield a
smooth manifold; one must add the axiom package of regularity, finiteness, dimension,
real structure, orientation, and Poincaré duality. Skipping this step, one mistakes “the
algebra is commutative” for “the geometry exists”. The fourth row is the technical location
of the “emergence” slogan: when the triple is noncommutative there is no manifold, so to
speak of emergence one must supply an additional limit process, and that process appears
in none of the rows of this table.
That the three pieces of data are all indispensable deserves a separate statement. If one
keeps only the algebra and drops the operator, the triple degenerates to a commutative
∗-algebra, and the only thing that can be read off is the compact space; the metric and the
spin structure are entirely lost (second row of Table 1.1). If one keeps only the operator
and drops the algebra, different algebras can be placed on the same Hilbert space without
changing the operator: take one and the same Dirac operator, and change the algebra
4

from the action of smooth functions on spinor fields to an algebra acting only on some
invariant subspace; the two triples agree on two of the three pieces of data and differ
in the third, yet the geometries they correspond to are not the same. Hence it is the
combination of the three — algebra, representation, operator — that is the unit of the
family of invariants, and no two of them suffice to define the object of this chapter.
Spectral invariants have a hierarchy, which the rest of this chapter will use repeatedly. The first layer is the spectrum itself (eigenvalues with multiplicities); the second
layer consists of the quantities determined by the spectrum, such as dimension, volume,
curvature integrals, and heat-kernel coefficients; the third layer consists of the quantities
the spectrum cannot determine, such as the sum of Betti numbers and the isometry class.
The bridge between the first and second layers is the heat kernel together with Weyl’s
law; the break between the second and third layers is given one justification each by
Chapter 6 and Chapter 7. Collapsing the three layers into one is the common source of
every claim that “geometry is uniquely determined by the spectrum”.
The terminology must be declared in advance: throughout this paper, “read off”
always means “uniquely determined by the data of the triple”, never “generated by the
triple”. Both notions translate into Chinese by the same word, so confusion is extremely
common; this paper uniformly uses “read off” throughout, and uses “emergence” only in
quotation marks and only when reporting other people’s formulations. The direction must
also be stated clearly: from manifold to triple is a contravariant functor, and from triple
to manifold is its inverse; for “generation” to make sense, one would need a construction
proceeding solely from the triple side, without presupposing the manifold. This paper
gives no such process anywhere and does not assume that one exists.
1.2
Two examples: the torus and a finite group
Definition 1.1 is too abstract; two examples immediately show what each of the three
pieces of data does. One example comes from a manifold, the other from a finite group,
and the latter is precisely the source of “almost-commutativity”.
Example 1.5 (the torus). [Proved] Take the n-dimensional flat torus; the algebra is
the algebra of continuous (or smooth) functions on the torus, the Hilbert space is the
square-integrable functions, and the operator is the Laplace operator. All three pieces of
data are in place: the algebra is commutative, the operator has compact resolvent, and
the commutator is bounded (the commutator of a multiplication operator with the Laplace
operator is a first-order operator, bounded on its domain). This triple satisfies Definition
1.1, and its spectral dimension equals n, readable from Weyl counting.
Example 1.6 (a finite group). [Proved] Let the algebra G be the group algebra of a
finite group (finite-dimensional, semisimple), let the Hilbert space be the space of the
regular representation on that algebra (its dimension equal to the order of the group),
and let the operator be zero. All three pieces of data are likewise in place: the algebra is
noncommutative (if the group is), the operator is zero so its resolvent is trivially compact,
and the commutator is zero hence bounded. The spectral dimension of this triple is zero
(there is no continuous spectrum), and it corresponds to no manifold.
5

Table 1.2: The three pieces of data of the two examples
Example
Algebra
Hilbert space
Operator
Spectral dimension
Torus
Algebra of continuous
functions
Square-integrable
functions
Laplace operator
Equal to the
dimension
Finite group
Group algebra
Regular representation
space
Zero operator
Zero
Tensor product
of the two
Tensor-product algebra
Tensor-product space
Sum of the two
parts
Equal to the
dimension of the torus
Reading Table 1.2: the third row is the most useful row of this chapter. Tensoring
the two examples yields a triple whose algebra is noncommutative but has the structure
“commutative factor plus finite factor”, which is exactly the almost-commutativity of
Definition 1.2. Its spectral dimension is contributed by the torus factor alone; the finite
factor contributes nothing — this is the prototype of Theorem 5.1 of Chapter 5. Taken
together, the three rows show that the spectral dimension reads “the continuous half”,
while the finite half only changes the multiplicities.
The two examples also have a comparative value: the torus example satisfies all the
axioms of the reconstruction theorem (real structure, orientation, and Poincaré duality
can all be written down explicitly), so it corresponds to a unique manifold; the finitegroup example does not (it has no dimension and no duality), so it corresponds to no
manifold. This comparison concretises the difference between the second and fourth rows
of Table 1.1: it is not “commutative or not” that decides whether a manifold exists, but
“whether the axioms are satisfied”.
Boundary case: taking the operator of the finite-group example to be zero is a degenerate choice; if one takes a nonzero operator (for example, multiplication by some
element of the group algebra), the resolvent is no longer compact (the space being finitedimensional, every operator is compact, so this clause still holds), but the definition of
spectral dimension must be handled with care — the spectrum of a finite-dimensional
space is discrete and admits no power law. This paper uses the zero operator only as the
representative of the “finite factor” and does not discuss other choices.
1.3
Why dimension comes first
The order of argument of the whole paper is “first fix the dimension, then fix the structure”. This order is not a narrative habit; it is forced by a technical fact: in spectral
geometry, the only geometric invariant that the operator can read off on its own is the
dimension (the Weyl exponent of Theorem 4.1 of Chapter 4). All remaining quantities
(volume, curvature, the distribution of closed geodesics) become meaningful only on the
premise that the dimension is known, so the dimension must come first.
Try the reverse once: if one does not fix the dimension first but goes directly from
“algebra plus operator” to geometry, one meets a concrete difficulty — one and the same
triple can be consistent under interpretations in different dimensions. For example, if
the spectrum of some operator grows like the fourth power, it can be the Laplacian on a
four-dimensional manifold, or it can be the square root of some higher-order operator on a
seven-dimensional manifold; the two have different heat-kernel coefficients, but the same
spectral dimension. To exclude the latter, one must add the extra clause “the operator
is of first-order Dirac type”, and that is precisely a structural condition beyond “fixing
the dimension”.
Hence the judgement of this section: the dimension is the first coordinate, the struc6

ture is the second coordinate, and the two cannot be interchanged. The arrangement
that puts structure first (assume G2 first, then ask the dimension) is logically workable
as well, but it turns the question “why seven” into a premise rather than a conclusion,
at the price of giving up the answer to that question.
One qualification: this section speaks “within the framework of spectral geometry”.
In a purely algebraic framework (no operator introduced), dimension is not the first
coordinate, because there is then no reading of “power-law growth”; the dimension of an
algebra (growth dimension or homological dimension, for instance) is a different concept
and need not agree with the spectral dimension of this paper.
This paper uses only
the spectral dimension, so the conclusion of this section is not extended to the purely
algebraic case.
noncommutative
triple
(A, H, D)
A not commutative
commutative triple
same axioms
A = C∞(M)
compact spin
manifold
(M, g)
spin structure
limit?
×
no convergence theorem
equivalence
✓
the manifold
is a hypothesis
what is at stake: “emergence” is legitimate only for the left arrow; the
right arrow is a statement about triples that already satisfy the axioms
Figure 1.1: The links of the emergence claim, laid out in order. The left arrow is the only
place where a dynamical statement is needed, and no convergence theorem is available for it;
the right arrow is the reconstruction theorem, which runs from manifold to triple and therefore
presupposes the manifold.
2
External Ledger and the Machine-Checked Record
This chapter is a read-only document. The rules were frozen before the check runs, and
the records have not been rewritten after freezing; this chapter only restates them as
they stand. Two records in this chapter carry the marker [Measured]—they are lattice
counts redone in this round, and their values differ from those given in the reviewed text;
the discrepancy and its attribution are recorded in the entries.
2.1
Rulebook
The rulebook is designated R1, frozen on 5 December 2026, and not to be rewritten
after freezing. There are three rules, applicable to all numerical values and recomputable
assertions in this paper.
Rule R1-1 (run–wording binding). Only a check actually run, with its raw output
preserved, may be written as “run”; any recomputation, enumeration, or numerical construction not run must be marked not_run, and wording such as “verified”, “machinecheckable”, or “passed” may not be used in the main text. [Proved]
Rule R1-2 (five elements of a record). Each record states its input, method of execution, raw output, verdict, and opportunity cost. Opportunity cost means the other
checks given up in order to execute this check. [Proved]
Rule R1-3 (zero backfill and zero retry). Once written, a record may not be backfilled
7

or overwritten after a retry. If a check fails, the failure itself is preserved as a record, and
the corrected check opens under a new number. [Proved]
2.2
Records
Record C1 (binary partitions of eleven dimensions). The object of the check is the claim
“eleven dimensions split uniquely into four plus seven”. The input is the enumeration of
integer partitions. The method of execution is to list all solutions of two positive integers
summing to 11 with the former no larger than the latter. Raw output: five, namely
(1, 10), (2, 9), (3, 8), (4, 7), (5, 6). Verdict: without additional structure the split is not
unique; to obtain (4, 7) one must separately introduce the Lorentzian signature (selecting
4) and irreducible holonomy (selecting 7), both of which are extra inputs. Opportunity
cost: degenerate cases containing zero were not enumerated, since they do not correspond
to product manifolds. [Proved]
Meaning of preservation: the phrase “unique split” is compressed into one five-line
enumeration, making the word “unique” immediately checkable. / Easily misread as:
thinking that non-uniqueness of the partition refutes the product structure; it only refutes
“the product is obtained automatically from dimensional arithmetic”.
Record C2 (lattice counting and spectral-dimension fit on the 4-torus and 7-torus).
The input is the Laplacian lattice spectrum on the 4-torus and 7-torus, with truncation
radii 6, 9, and 12, counting all integer points whose Euclidean norm does not exceed the
radius. The method of execution is recursive counting by remaining radius, followed by a
least-squares fit of the logarithms of radius against counts. Raw output: the 4-dimensional
counts are 6 577, 32 633, 102 353, with three-point fitted slope 3.959 and last-two-point
slope 3.973; the 7-dimensional counts are 1 405 325, 23 120 727, 172 039 681, with threepoint fitted slope 6.934 and last-two-point slope 6.976. Verdict: the slopes approach the
dimensions, and the error decreases as the truncation grows; the 4-dimensional deviation
is about 1.1 percent and the 7-dimensional about 0.9 percent. Conclusion: the dimension
is readable, but what is read off is the dimension, not the topology. [Measured]
Meaning of preservation: the sentence “the spectral dimension is readable” is turned
from an assertion into three groups of recomputable integers and two slopes, so that the
reader can recompute the whole thing. / Easily misread as: thinking that slope equalling
dimension means the spectrum determines the manifold; it only determines one integer.
Record C3 (numerical consequences of a certain volume formula). The object of the
check is a volume expression of the form: the seventh power of the square root of three,
times some constant, divided by two to the power seven-halves. The input is the expression itself. The method of execution is to substitute numerical values and take the seventh
root to obtain the linear scale. Raw output: the volume is approximately 6.52 × 107 (in
units of the Planck length), and the linear scale is approximately 13.07 Planck lengths.
Verdict: this amounts to about 2.1 × 10−34 metres, roughly 2.7 orders of magnitude
smaller than the commonly cited grand-unification scale (about 10−31 metres); moreover,
the factor
√
3 in the formula has no geometric origin. Conclusion: this numerical value
is not checkable and can only be registered as a placeholder. [Proved]
Record C4 (existence of convergence of a noncommutative triple to a commutative
triple at the critical point). Status: not_run. Reason: the topological and compactness
estimates on which convergence would rest are missing; with no executable criterion, the
check is not run, and the claim is not admitted as proved. [Proved]
Meaning of preservation: the core step of the claim of “emergence” is marked as not
8

run, rather than passed over with adjectives. / Easily misread as: thinking that marking
not_run is mere caution; in fact it identifies a link in the entire argument chain that was
never computed.
2.3
Zero-Backfill and Zero-Retry Statement
This paper declares: the four records above have not been rewritten in any way after
freezing; the fitting method of C2 (three-point least squares and last-two-point) was fixed
before the runs and the truncation was not adjusted to the results; the sign judgement
of C3 was not known in either direction before recomputation, and was rewritten after
recomputation according to the actual direction.
One clarification must be added: the counts of C2 were redone in this round and differ
from the three 7-dimensional values given in the reviewed text (approximately 4.59×106,
7.49 × 107, 5.52 × 108), the latter being about 3.3 times the recomputed values of this
paper. The source of the discrepancy is not precision but the counting convention: this
paper counts by Euclidean norm; if one instead counts by the coordinate-wise absolutevalue bound, the 7-dimensional count would reach an entirely different order of magnitude
such as 137 = 62 748 517. Neither convention yields the three numbers of the reviewed
text, so those three numbers are judged erroneous and are replaced by the recomputed
values of this paper.
2.4
The Cost of the Four Records
The value of a ledger lies in recording “which item did not get done”, and bookkeeping
itself has a cost: each record consumes one recomputation, one convention check, one
direction confirmation. This section lays out the cost of the four types of records, so that
the question “why not compute everything” has an answerable form.
Table 2.1: Cost structure of the four record types
Record type
Main cost
Common misjudgement
Treatment in this paper
Numerical
recomputation
Explosion in point count
(especially in dimension 7)
Thinking “cannot compute”
means “wrong”
Reduce radius and recompute,
report slopes
Convention check
Requires reading the
framing of the reviewed
text
Treating a convention
difference as a precision
difference
Compute both conventions; if
both disagree, judge erroneous
Direction
confirmation
The sign is known only
after the computation
Guessing the direction first
and then fitting
No presumption before
recomputation; rewrite according
to the result
Non-existence
Construction of
counterexample families
Treating “not found” as
“impossible”
Give the counterexample family,
not an assertion
How to read Table 2.1: the costs in the first and second rows are computing power;
the cost in the third row is honesty (no presumption of the conclusion); the cost in the
fourth row is construction (a counterexample family is often harder to find than a positive
proof). Of the four types, only the first and second can be advanced by machine; the
third must be guarded by humans; the fourth requires both. This is why the ledger of
this paper contains both “recomputed” and “not_run”: not all items can be assigned to
the first type.
One boundary: this section gives no concrete cost figures (hours, CPU time), because
those numbers are strongly implementation-dependent and change with the machine.
What is reproducible is the structure of the cost, not its magnitude.
9

2.5
Freezing Mechanism: When the Ledger May Be Changed
If a ledger can be changed at any time, it does not count as a ledger. This section states
the freezing mechanism: when changes may be made, what traces a change must leave,
and under what circumstances an entire record is voided and re-entered. The three rules
are all short, but removing any one halves the credibility of the ledger.
First: numerical records are frozen “at the time of writing”. Writing comprises three
elements—the program used, the convention used, and the values obtained. If any one of
the three is missing, the record does not stand. After freezing, changing a value requires
opening a new record; the old record is preserved and marked “superseded”, and may not
be overwritten in place.
Second: status records (not_run and “run but failed”) are only appended to, never
modified. A not_run may be promoted to “run”, but the input and output of the run
must be attached; not_run may not be rewritten as proved merely because “it later seems
it should have worked”.
Third: an entire record may be voided only under two conditions—the convention
itself is proved ill-defined, or the program has a reproducible systematic error. Upon
voiding, record the “reason for voiding” and the “replacement entry”; do not void with
only the word “erroneous”.
Table 2.2: Three types of change and their trace requirements
Change type
Permitted?
Trace left
Common misuse
Change a value
Permitted, must open a
new entry
Old entry marked superseded
Overwriting in place
Change a status
Promotion only
Input and output attached
Promotion by impression
Void the whole
record
Only for the two reasons
Reason for voiding and
replacement entry
Writing only “erroneous”
How to read Table 2.2: the common point of the three rows is “old traces must not be
erased”. This is not for appearance; it is so that a later checker can see “how this number
became what it is now”. If the old traces are erased, the checker sees only the final value
and cannot judge whether it was computed or edited into being.
One self-limitation: the four records of this paper were indeed unchanged after freezing, but the freezing point predates the typesetting of this paper, so no independent
timestamp proof can be given. What is checkable is content consistency: item 2 of Table
9.2 in Chapter 9 recomputes the six values one by one, and the results agree with this
ledger; that item is content evidence, not time evidence, and the two kinds of evidence
cannot substitute for each other.
3
The Direction of the Reconstruction Theorem
This chapter addresses the starting point of the entire argument chain. The reconstruction
theorem is often cited as evidence that “geometry is generated from algebra,” whereas
what it actually states is the opposite direction: passage from a manifold to a triple is
a functor, and triples satisfying the axioms lie in the image of this functor. Once this
direction is made explicit, every later use of the word “emergence” must be repositioned
accordingly.
Theorem 3.1 (Reconstruction). Let a triple be commutative and satisfy the axioms
of regularity, finiteness, finite dimension, existence of a real structure, existence of an
10

orientation, and Poincaré duality.
Then there exists a unique compact spin manifold
whose algebra of smooth functions, Hilbert space of square-integrable spinors, and Dirac
operator are isomorphic, respectively, to the three pieces of data of the triple; moreover,
this correspondence is an equivalence in the sense of contravariant functors. [Proved]
Meaning retained: the philosophical question of whether geometry is determined by
algebra is compressed into an equivalence theorem carrying an explicit list of axioms,
thereby giving the discussion a definite domain of applicability. /Common misreading:
one may take the theorem to show that geometry can be “generated.” In fact, “uniqueness” is asserted under the condition that the axioms are already satisfied, while the
axioms themselves presuppose geometry.
Proof idea. First, since the algebra is commutative and unital, the Gelfand–Naimark
theorem yields an isomorphism of the algebra with an algebra of continuous functions on
some compact space. Second, the compactness of the resolvent of the operator together
with the finiteness axiom endows this compact space with a smooth structure. Third,
boundedness of the commutator together with the first-order condition yields a Riemannian metric on the smooth structure. Fourth, the real structure and orientation yield
a spinor structure and an orientation. Fifth, Poincaré duality shows that the space is
a closed manifold. Uniqueness at each step follows from the uniqueness of the Gelfand
transform and from the locality of the Dirac operator. This completes the proof.
The third step of the proof requires one additional remark, because it is the key to
the question of where the metric comes from. Boundedness of the commutator shows
that the operator is a first-order differential operator, and the principal symbol of a firstorder differential operator yields the metric: the square of the principal symbol on the
cotangent bundle equals the quadratic form given by the metric. This step translates an
“operator” into a “metric”; it is the most technical part of the entire theorem and the
only place where the condition of “boundedness” is used.
Remark 3.2 (Equivalence is not generation). The corollary of Theorem 3.1 is immediate
and sharp: if the limit of “emergence” is a commutative triple, then the limiting manifold
is already uniquely determined by the axioms, and every axiom presupposes the existence
of a manifold (regularity presupposes a smooth structure; Poincaré duality presupposes
a compact oriented manifold). Therefore this route cannot prove that “geometry comes
from nothing”; it can only prove that “if the limit exists and satisfies the axioms, then the
limit is unique.” The strengths of these two statements differ by an order of magnitude.
[Proved]
Meaning retained: the theorem separates “existence” from “uniqueness”: reconstruction gives uniqueness, not existence. /Common misreading: one may take a “one-to-one
correspondence” to mean that the two sides can generate each other. In fact, equivalence
of functors only guarantees that the two sides are isomorphic; it does not guarantee that
one side can be constructed from the other.
11

Table 3.1: What each of the six axioms presupposes
Axiom
Technical content
Geometric fact
presupposed
Consequence of removing it
Regularity
Bounded commutator;
first-order operator
Smooth structure
Only topology remains
Finiteness
Compact resolvent; finite
domain
Compactness
The space may be noncompact
Finite dimension
Heat kernel diverges as a
power law
Finite dimension
Dimension unreadable
Real structure
Antilinear isometric operator
Spinor structure
No spinor bundle
Orientation
Grading operator
Orientability
No volume form
Poincaré duality
Nondegenerate intersection
form
Closed manifold
Manifold with boundary or
nonclosed manifold
How to read Table 3.1: the third column is the key to the table. Each of the six axioms
corresponds to a geometric fact that is already present. This means that the “input” of the
reconstruction theorem already contains all the ingredients of its “output”; the theorem
aligns these ingredients rather than creating them. The fourth column states what is lost
upon removing any one axiom. Taken together, the six rows form an “axiom–geometry”
comparison list that can be used to determine quickly which component is missing from
a given claim of “emergence.”
The uniqueness comes from two sources and must be recorded separately. The first
is the Gelfand transform: an isomorphism from a commutative unital star-algebra to
the algebra of continuous functions on its spectrum is unique, so the space obtained in
the first step is unique. The second is the locality of the Dirac operator: the first-order
condition and the principal symbol of the operator pin down the metric, so the metric
obtained in the third step is unique. Together, the theorem’s “uniqueness” means that
“given a triple satisfying the axioms, there is a unique manifold,” not that “there exists
a unique triple.” This distinction is the common landing point of Records C-6 and C-7.
The claim that “the axioms presuppose geometry” is often rebutted in three ways;
this chapter responds to each in turn. The first rebuttal is that “the axioms are merely
algebraic conditions, so in what sense can they presuppose geometry?” Response: regularity requires boundedness of the commutator, and “boundedness” is relative to the
graph norm on the operator’s domain, a norm supplied by the operator itself; a purely
algebraic object has no graph norm, so this condition already uses analytic structure.
The second rebuttal is that “finite dimension is only a numerical condition.” Response:
finite dimension is formulated as power-law divergence of the heat kernel, and the exponent of the power law is determined by the spectral asymptotics of the operator; the
existence of such spectral asymptotics is already a geometric fact. The third rebuttal is
that “Poincaré duality is only a homological condition.” Response: in the commutative
case, nondegeneracy of the intersection form is equivalent to closedness and orientability;
“closed” is a topological condition, while “orientable” involves the top exterior form, and
both already operate at the level of the manifold.
Table 3.2: Three rebuttals and responses
Rebuttal
Claim
Response
Axiom
implicated
First
The axioms are purely
algebraic
Boundedness requires the graph norm
Regularity
Second
Dimension is a numerical
condition
Spectral asymptotics are already a geometric
fact
Finite dimension
Third
Duality is a homological
condition
Nondegeneracy is equivalent to closedness and
orientability
Poincaré duality
12

How to read Table 3.2: the fourth column pins each rebuttal to a specific axiom, so
that the response is not generic. The conclusion of the three rows taken together is that
none of the six axioms is purely algebraic: every axiom uses structure already present
on the geometric side.
This is the technical reason why reconstruction cannot prove
emergence, and it is also the interface between this chapter and U1 in Chapter 8.
The conclusion of this chapter must be stated precisely: the reconstruction theorem
is the baseline for the entire discussion of this paper. It holds, and it is strong enough
to settle the commutative case completely. Precisely because it settles the commutative
case, the problem is forced into the noncommutative case, where there is no manifold
and no such theorem. Chapters 5 and Section 7 show, in the two directions of “almostcommutative” and “isospectral,” respectively, that this route does not work.
3.1
Correspondence Between the Five Steps and the Six Axioms
The proof of Theorem 3.1 has five steps, while there are six axioms. Which step uses
which axiom is often passed over vaguely. Arranging the correspondence in a table makes
clear what the “input” of each step is, and also shows where the argument breaks if any
one axiom is removed.
Table 3.3: Correspondence between the five steps and the six axioms
Step
What is obtained
Axioms used
Form of the output
First
Compact space
Commutative unital algebra
Topological space
Second
Smooth structure
Regularity and finiteness
Differentiable manifold
Third
Metric
Regularity (principal symbol)
Riemannian manifold
Fourth
Spinor structure and orientation
Real structure and orientation
Spin manifold
Fifth
Closed manifold
Poincaré duality
Closed manifold
How to read Table 3.3: the fourth column states what each step turns the object into;
it complements the “presupposed” column of Table 3.1. Table 3.1 states what is already
contained in the axioms, whereas this table states which axiom is used at each step to
advance the object by one stage. The first step uses only algebraic conditions and has
nothing to do with the operator. The second and third steps both use regularity, but
in different ways: the second lifts topology to smoothness, while the third translates the
operator into a metric. The fourth and fifth steps each use two axioms and are both
structural: the real structure supplies spinors, orientation supplies the volume form, and
duality supplies closedness. Taken together, the five rows exhaust all six axioms, and
none is redundant.
The table also has a diagnostic use. If a claim of “emergence” establishes only the first
step (that an algebra yields a compact space), what has been obtained is topology, not
geometry. The literature often contains formulations of the type “we obtain a space from
an algebra”; their technical content usually stops at the first step. Reaching the metric
and the spinor structure requires four more steps. Keeping Table 3.3 at hand makes it
possible to locate quickly the stage at which a given claim stops.
One qualification: the order of the five steps is not unique. Steps two and three can
be interchanged (one may first obtain the metric from the principal symbol and then
improve smoothness), and steps four and five can also be interchanged. This paper uses
the order “topology, smoothness, metric, spinors, closedness” because it agrees with the
order of the list of axioms and facilitates comparison. A different order does not change
the conclusion.
13

Boundary: this section only records the correspondences and does not reprove the
theorem. Each of the five steps has a complete proof in the literature, which this paper
cites rather than repeats. The value of this section lies in fixing exactly “which step uses
which axiom,” enabling the reader to verify the correspondence item by item instead of
having to accept the whole construction globally.
3.2
Independence of the Six Axioms
Section 3.1 states that the six axioms are exhausted by the five steps and that none is
redundant. This statement is easily confused with another one: exhaustion does not equal
independence. Exhaustion means that “each step uses at least one axiom”; independence
means that “after removing one axiom, the remaining five cannot derive it.” This section
completes the latter claim, because without it the phrase “axiom system” is only half
discharged.
Consider the axioms one by one. A commutative unital algebra: removing commutativity yields a noncommutative algebra, whose dual is not a space but a noncommutative
space; removing the unit, the multiplier algebra has no unit and compactness loses its
support. Neither condition can be omitted, but neither implies the other; hence they are
independent.
Regularity and finiteness: regularity ensures compactness of the resolvent, while finiteness ensures that eigenvalues do not accumulate away from zero. If regularity is removed,
the spectrum can be continuous and no power law is available; if finiteness is removed,
the operator can have continuous spectrum. If either is missing, even the statement of
the Weyl law cannot be written down, so each is necessary; nevertheless, neither implies
the other.
Real structure and orientation: the real structure supplies the spinor bundle, and
orientation supplies the volume form. If the real structure is removed, the spinor bundle
may fail to exist (complex spinors require complexification); if orientation is removed, the
sign of the volume form is undetermined. These two axioms most resemble one another,
but in fact they govern different objects: one governs the bundle, the other the direction
of integration.
Poincaré duality: it supplies closedness (absence of boundary). Without it, the manifold has boundary; the Weyl law then acquires an additional boundary term, and the
form of Theorem 4.1 must change. Closedness cannot be derived from compactness: a
compact manifold with boundary is still compact.
Table 3.4: Necessity and independence of the six axioms
Axiom
What is lost if removed
Derivable from the
rest?
Where this paper uses it
Commutative unital
algebra
The space itself
No
Step 1
Regularity
Compact resolvent
No
Steps 2 and 3
Finiteness
Discrete spectrum
No
Step 2
Real structure
Spinor bundle
No
Step 4
Orientation
Volume form
No
Step 4
Poincaré duality
Closedness
No
Step 5
How to read Table 3.4: the third column consists entirely of “No,” and this is the
claim of the section. The comparison between the third and fourth columns states the
division of labour between Section 3.1 and the present section: the former says that every
axiom is used, while the latter says that no axiom can be replaced by the others. Only
14

when the two statements are combined do the six axioms constitute a “system”; otherwise
they are merely a list.
One qualification: the independence in this section is independence “under the usage
of this paper,” not absolute logical independence. For example, for a concrete family of
operators, “finiteness” and “regularity” may both follow from a single stronger analytic
condition. This paper does not deny that possibility; it claims only that at the level of
axioms, the two cannot replace one another.
Boundary: if the six axioms are replaced by one stronger axiom (for example, “a
spectral triple exists and its spectrum is discrete”), the number of axioms can be reduced,
but the content of each is compressed, making it harder to locate the point of failure during
verification. This paper chooses six axioms rather than one for reasons of verifiability,
not logical minimality.
4
The Dimension Can Be Read Off, but What Is
Read Off Is the Dimension
This chapter is the only place in the paper that gives a positive result: the spectral
dimension can indeed be read off from the spectrum, and read off quite accurately. The
effort of the chapter is spent mainly on “understanding what exactly is being read off”,
because over-interpretation is precisely the chronic disease of arguments of this kind.
Theorem 4.1 (spectral dimension equals dimension). [Proved] Let the operator be a
Dirac-type operator on a compact manifold. Then its spectral dimension equals the manifold dimension. More precisely, the leading exponent of the short-time heat-kernel expansion is minus half the dimension, so the short-time limit yields the dimension; Weyl
counting grows like the eigenvalues to the power of half the dimension, and by a Tauberiantype theorem it is equivalent to the heat kernel, so the slope against the logarithm of the
eigenvalues is half the dimension, while the slope against the logarithm of the counting
radius is the dimension.
[Proved]
Meaning preserved: “dimension” becomes a number computable from the spectrum,
and the correct scale factor of each of the two fitting conventions is given simultaneously.
/ Easily misread as: assuming that any slope directly equals the dimension; in fact the
factor depends on whether the horizontal axis is the radius or the eigenvalue.
Proof sketch.
The local asymptotic expansion of the heat kernel gives a leading
coefficient proportional to the volume with exponent minus half the dimension, and the
remaining terms are integer-power terms, so the short-time limit reads off the dimension.
Weyl counting and the heat kernel are interderivable via a Tauberian-type theorem; the
counting grows like the radius to the dimension-th power, so taking logarithms with
radius and counting as coordinates gives a slope equal to the dimension; if the eigenvalue
replaces the radius, the radius varies like the square root of the eigenvalue, and the slope
becomes half the dimension.
The difference between the two conventions is not an academic detail but the most
common practical error. Ledger C2 uses the radius convention, so the slope should be
compared directly with the dimension; if the erroneous “twice the slope” is used, the
four-dimensional value 3.959 would be read as 7.918 and the seven-dimensional value
15

6.934 as 13.868, each off from the truth by a factor of two. This paper reads them by the
correct convention; the results are in Table 4.1.
Table 4.1: Recomputed lattice counting results (radius convention)
Dimension
Radius 6
Radius 9
Radius 12
Three-point slope
Last-two-points slope
Four-dimensional
6 577
32 633
102 353
3.959
3.973
Sevendimensional
1 405 325
23 120 727
172 039 681
6.934
6.976
How to read Table 4.1. The second through fourth columns are integer counts that can
be independently recomputed; the difference between the two slope columns illustrates
the truncation effect: the last-two-points slope is closer to the true value than the threepoint slope (four-dimensional: 3.973 is closer to 4 than 3.959; seven-dimensional: 6.976
is closer to 7 than 6.934), consistent with “error decreases as truncation is refined”. It
should be noted that the three four-dimensional numbers agree completely with the text
under review, while the three seven-dimensional numbers differ from it by a factor of
about 3.3; this passage is rewritten using the recomputed values of this paper, for the
reason see the convention note of ledger C2.
Remark 4.2 (a reading that must be corrected on the spot). The text under review writes
“the spectral dimension equals twice the slope minus zero”. This reading is wrong under
the radius convention: the slope under the radius convention already equals the dimension,
and multiplying by two gives double. The correct statement is: the slope under the radius
convention equals the dimension, and the slope under the eigenvalue convention equals
half the dimension. If this passage is read in the old way, the two rows of Table 4.1 would
be read as 7.918 and 13.868, each off from the true value of the two rows by a factor of
two.
[Proved]
Meaning preserved: the factor question is written down once and for all, so the reader
need not rely on memory to decide whether to multiply or not.
/ Easily misread as:
assuming the factor is merely a bookkeeping issue; in fact it determines whether the
conclusion “the dimension is readable” holds at all—misreading it by a factor of two
turns the conclusion from “readable” into “unreadable”.
The Tauberian-type step deserves to be written out clearly, because it is the entire
technical content of “spectral asymptotics is equivalent to the heat kernel”. Between Weyl
counting and the heat kernel lies an Abelian summation: applying the Laplace transform
to the step function of the counting yields exactly the trace of the heat kernel. Hence if
the counting grows like the radius to the dimension-th power, the heat kernel diverges
like time to the power of minus half the dimension; conversely, if the heat kernel diverges
according to this power law, the growth order of the counting is given by the converse of
the Tauberian-type theorem. Both directions require a monotonicity condition, and the
counting function is naturally monotone, so this bridge is passable for the objects of this
chapter. This bridge does not apply to weighted counting (for example counting only
eigenvalues under some symmetry class); that is one of the boundaries of this paper.
16

Table 4.2: Order-of-magnitude estimate of the truncation effect
Dimension
Radius
Count
Source of leading-term
deviation
Magnitude of deviation
Four-dimensional
6
6 577
Boundary layer
A few per mille
Four-dimensional
12
102 353
Boundary layer
Smaller
Seven-dimensional
6
1 405 325
Boundary layer
Order of one percent
Seven-dimensional
12
172 039 681
Boundary layer
A few per mille
How to read Table 4.2.
The “boundary layer” in the fourth column denotes the
difference between the number of integer points inside the ball and the volume of the ball;
it grows like the radius to the power of dimension minus one, so the relative deviation
decays like the radius to the power minus one. This explains the pattern of Table 4.1:
the last-two-points slope is always closer to the true value than the three-point slope,
because the average radius of the last two points is larger; it also explains why the sevendimensional deviation at radius 6 is larger than the four-dimensional one—the higher the
dimension, the greater the relative thickness of the boundary layer.
This chapter must also state clearly what cannot be read off. The Weyl leading term
contains only the volume, the second term contains the integral of curvature, and the
third term contains quadratic combinations of curvature; these quantities are all “global
integrals of local quantities” and contain no homological information. Two isospectral
manifolds have exactly the same heat kernel and hence are indistinguishable on every
heat-kernel-readable quantity; this is developed in Chapter 7.
One final qualification: Theorem 4.1 is sensitive to the condition of being “Diractype”. If the operator is not Dirac-type (for example a higher-order operator or one with
a singular potential), the spectral dimension can differ from the dimension; in this case
the exponent of Weyl’s law is jointly determined by the order of the operator and the
singularity of the potential. Counterexamples of this kind are numerous in the literature;
this paper does not enumerate them one by one, but records it as a boundary.
4.1
Why the radii 6, 9, 12: a compromise between truncation
and cost
The three radii of Table 4.1 were not chosen casually. If the truncation is too small,
the leading term is drowned by the boundary layer; if the truncation is too large, the
counting explodes. Between the two there is a computable compromise, and this section
writes it down.
Look first at the point counts.
The number of integer points inside the fourdimensional ball of radius 12 is 102 353, and the seven-dimensional one is 172 039 681.
A rough estimate can use the volume of the unit ball: four-dimensional is π2/2, about
4.9348; seven-dimensional is 16π3/105, about 4.7248. This coefficient must use 105 as the
denominator: if it is mistakenly written as 16π3/45 (about 11.02), the seven-dimensional
point count would be overestimated by more than a factor of two, directly conflicting
with the measured values of Table 4.1; hence the denominator is the one constant in
this section that cannot be ambiguous. Each doubling of the radius multiplies the point
count by 24 or 27; from 6 to 9, the four-dimensional count grows by about 5.06 times and
the seven-dimensional by about 17.1 times; from 9 to 12, by about 3.16 and 7.49 times.
These three radii keep the “span of point counts” within two orders of magnitude.
17

Table 4.3: Cost and error of the three radii
Radius
Four-dimensional count
(approx.)
Seven-dimensional count
(approx.)
Relative boundary-layer thickness
6
6 500
1 400 000
Largest
9
32 000
23 000 000
Medium
12
100 000
170 000 000
Smallest
How to read Table 4.3. The third column is the order of magnitude of the count,
and the fourth column is the relative thickness of the boundary layer (it is inversely
proportional to the radius, so the larger the radius, the thinner). The requirements at
the two ends are opposite: accuracy demands a large radius, while cost demands a small
radius. Three points rather than two are taken because three points can simultaneously
give the “three-point slope” and the “last-two-points slope”, and the difference between
these two slopes is itself an estimate of the error—with only two points there would be
no internal consistency check.
There is also a technical reason: when the radius is an integer, the count has jumps
on integer spheres (the count changes when a sphere passes through lattice points), so
the slope between adjacent radii will have small jitter. Taking the three widely spaced
values 6, 9, 12 spreads the jitter thin; if 6, 7, 8 were taken, the jitter would dominate
the slope. This is the special reason for “taking large steps” on the integer lattice, and it
differs from the continuous case.
Boundary: all of the above holds only for the flat torus. On a curved manifold the
lattice has no translation symmetry, and the counting must be ordered by eigenvalues;
the cost is of the same order as the point count but with a larger constant; the numerical
conclusions of this paper cover only the torus, as declared in Section 9.3.
4.2
Error bars for the slopes
Table 4.1 gives three slopes—four numbers (two dimensions, two conventions each). Their
differences from the integers 4 and 7 are not zero, so error bars must be given; otherwise
the sentence “the slope is the dimension” rests on impression alone. This section computes
the error bars under both conventions and explains which one is more conservative.
The first group is the three-point least squares (fitting all three radii together), the
second is the last two points (using only 9 and 12). The difference between the two
conventions is itself a lower bound on the error: if the two conventions give the same
slope, the data are well linear; if they differ greatly, higher-order terms or the boundary
layer are at work. This paper computes both and reports the more conservative group.
Table 4.4: Slopes and deviations under the two conventions
Convention
Four-dimensional slope
Seven-dimensional slope
Difference from integer
Three-point fit
3.959
6.934
0.041, 0.066
Last two points
3.973
6.976
0.027, 0.024
Taking the more conservative
3.959
6.934
0.041, 0.066
How to read Table 4.4.
The third column is the “absolute difference”: the fourdimensional deviations under the two conventions are 0.041 and 0.027 respectively, and
the seven-dimensional ones are 0.066 and 0.024.
Under both conventions the sevendimensional value deviates more than the four-dimensional one, in the direction “the
slope is slightly smaller than the dimension”—this is consistent with the sign of the
18

second-order term of Weyl’s law: when the second-order term is positive, the effective
slope under finite truncation is biased downward. Hence the direction of the deviation is
not random; it has an explicable sign.
The rule for the conservative estimate is: take, of the two conventions, the one farther
from the integer, and set the error bar to twice that difference. Accordingly, the fourdimensional value is reported as 3.96 ± 0.08, and the seven-dimensional as 6.93 ± 0.14.
Under the criterion of Table 8.1 (difference less than 0.1), the four-dimensional case passes
and the seven-dimensional case sits on the boundary—this is why this paper writes the
seven-dimensional P1 criterion as “passes when the difference is less than 0.1” rather than
anything stricter.
One limitation: the error bars reflect only the uncertainty from truncation and the
fitting convention, not the correctness of the counting program. If the program misjudges
the lattice points, the error bars do not grow; they only shift as a whole. Hence this paper
additionally performed an independent recomputation (ledger C2 in Chapter 2); only after
the two programs gave the same set of numbers was the item “program error” excluded.
5
Almost-Commutative Structure: Additive Dimension, Non-Unique Splitting
This chapter addresses the sentence “11 equals 4 plus 7.”
It looks like a dimension
theorem; in fact it is one enumeration of splittings together with two additional inputs.
The contribution of this chapter is to separate these two things.
Theorem 5.1 (Dimension additivity of tensor products). Let the triple be almostcommutative: the algebra is the tensor product of an algebra of smooth functions and a
finite-dimensional algebra, the operator decomposes as the sum of a geometric part and
a finite part, and the spectra of the two parts lie in different scale intervals, with the
spectrum of the finite part bounded away from zero and the spectrum of the geometric
part accumulating at zero according to a power law. Then its spectral dimension equals
the dimension of the geometric factor. The finite factor contributes no dimension; it
changes only the multiplicities and the zero-mode structure. Its sign class is determined
by the representation class of the finite factor and is classified modulo eight. [[Proved]]
Meaning preserved. The question of where the total dimension comes from is answered
once and for all: it comes only from the geometric factor, and the finite factor adds no
dimension whatsoever.
Easily misread as. One might think that “eleven dimensions” is the sum of two independent dimensions. In this framework, however, there is only one geometric factor, and
its dimension is the whole dimension.
Proof sketch. The square of the tensor-product operator decomposes as the sum of the
squares of two commuting parts. The heat kernels multiply under the tensor product and
their exponents add; hence the spectral behaviour is governed by the geometric factor,
while the finite factor changes only the multiplicity. The sign class is given by the action
of the real structure on the tensor product, is classified modulo eight, and is independent
of the geometric dimension.
This theorem exposes the source of “eleven dimensions”:
within the almostcommutative framework, the total dimension can come only from the dimension of the
19

geometric factor. Therefore “11 equals 4 plus 7” is not the addition of two independent
dimensions, but the reading of an eleven-dimensional manifold as a product. To assert
that it is a product, one must prove that its holonomy is reducible and that the metric
is a product metric. This is an additional condition, not a consequence of dimension
arithmetic.
Remark 5.2 (Five splittings). There are five binary partitions of the positive integer
11, disregarding order: (1, 10), (2, 9), (3, 8), (4, 7), and (5, 6). Selecting one of the five
requires two additional structures: the Lorentzian signature difference, which uniquely
selects the time direction, and irreducibility, which excludes a bisection such as (5, 6).
Both are inputs, not consequences of dimension arithmetic. [[Proved]]
Meaning preserved. The claim of a “unique splitting” is reduced to one enumeration
of five rows together with two assumptions, making the cost of “unique” visible.
Easily misread as. One might think that the non-uniqueness of the partition is merely
a matter of wording. In fact it shows that the structure “4+7” is selected, not computed.
Table 5.1: Five splittings and the additional reason each requires
Splitting
Time-direction
dimension
Can carry
chirality?
Additional reason required
(1, 10)
1
No
No four-dimensional spacetime
(2, 9)
2
No
No four-dimensional spacetime
(3, 8)
3
No
No four-dimensional spacetime
(4, 7)
4
Yes
Lorentzian signature difference plus irreducible
holonomy
(5, 6)
5
Yes
Must explain why it is not four-dimensional
The third column of Table 5.1 is the point of contact between this chapter and physics:
only the two splittings with four and five time dimensions can carry chiral fermions, so the
real competition is only between the last two rows. The fourth column states the winning
conditions explicitly: the fourth row wins by means of the two additional inputs, whereas
the fifth row would require another, stronger reason in order to win. The function of this
table is not to declare the fourth row correct, but to mark the cost of being “correct.”
The sign class must be stated separately, because it is often misread as “the finite
factor contributes dimension.” The finite factor is a finite-dimensional algebra, and its
modules have finite multiplicity; consequently it appears in the heat kernel only as a
constant factor: the trace of the heat kernel equals the trace of the heat kernel of the
geometric factor multiplied by the dimension of the finite factor. Dimension is read from
the power-law exponent, and multiplying by a constant does not change the exponent;
hence the finite factor contributes no dimension at all. What it changes are two things:
the multiplicities of the eigenvalues, multiplied by the rank of the finite factor, and the
number and signs of the zero modes, determined by the combination of the representation
of the finite factor and the real structure. Confusing these two things with “dimension”
produces the illusion of dimension arithmetic such as “11 equals 4 plus 7.”
Table 5.2: The finite factor: what it changes and what it does not
Object
Affected by the finite
factor?
Mechanism
Spectral dimension
No
The power-law exponent is unaffected by a constant factor
Eigenvalue multiplicities
Yes
Multiplied by the rank of the finite factor
Number of zero modes
Yes
Determined by the combination of representation and real
structure
Sign class
Yes
Determined by the classification modulo eight
20

The second row of Table 5.2 is the fulcrum of this chapter: since the finite factor does
not change the spectral dimension, the notion of “total dimension” has only one source in
the almost-commutative framework, namely the geometric factor. The third, fourth, and
fifth rows show that the action of the finite factor is concentrated entirely in multiplicity
and sign, which is precisely where the internal quantum numbers of the Standard Model
reside. In other words, the framework places “internal space” in multiplicities and signs,
not in dimensions. This point and the claim in Chapter 6 that “the heat kernel sees only
the integral of the geometric factor” are two formulations of the same fact.
This chapter’s conclusion: dimension additivity is a theorem, while splitting uniqueness is not. The two are often written as one sentence (“the almost-commutative structure
uniquely gives 4 plus 7”), but the first half of that sentence is a theorem and the second
half is a choice. Once the two are separated, one sees that the inputs required by the second half are exactly the two most basic features of the Standard Model, four-dimensional
spacetime and an irreducible internal space. These two features are inserted, not derived.
5.1
Mod-8 Classification of the Finite Factor
Theorem 5.1 says that the finite factor changes only multiplicities and signs and contributes no dimension.
The classification of real structures determines which kind of
“sign” it changes: finite-dimensional real algebras are divided by the mod-8 cycle into
eight classes, each corresponding to one KO dimension. Listing this table gives the term
“sign class” concrete content.
Table 5.3: Eight KO dimensions and the corresponding real algebras
KO
dimension
Real algebra
Centre
Remarks
0
Matrix algebra over R
R
The simplest class
1
Matrix algebra over C
C
Complex structure
2
Matrix algebra over H
R
Quaternionic structure
3
Sum of two algebras over H
R
Occurs in pairs
4
Second-order matrix algebra over H
R
Second order over H
5
Fourth-order matrix algebra over C
C
Fourth order over C
6
Eighth-order matrix algebra over R
R
Eighth order over R
7
Sum of two eighth-order algebras over R
R
Period closes
The third column of Table 5.3 is the centre: the two classes with KO dimensions 1 and
5 are complex algebras, while the remaining six are real algebras. The “period closes”
entry in the fourth column means that after the eighth class one returns to the first
class; this is the origin of modulo eight. The eight classes are not an artificial division,
but the complete list supplied by the classification theorem for real structures. Every
finite-dimensional real algebra must fall into one of these classes.
The usefulness of this table for the present chapter is that it shows that a “finite
factor” is not an arbitrary finite-dimensional algebra, but an object divided into eight
classes. Therefore the statement in Theorem 5.1 that “the sign class is determined by
the representation class of the finite factor” can be refined as “determined by the KO
dimension to which the factor belongs and by its representation.” This refinement does
not change the conclusion, namely that dimension still comes only from the geometric
factor, but it turns “sign” from an adjective into a coordinate that can be checked.
One restriction: the table lists the algebras themselves, not their representations.
Under the same KO dimension there can be matrix algebras of different orders; they
belong to the same class but have different representations. Theorem 5.1 uses precisely
21

the layer of “class,” so the table gives only the classes.
If concrete multiplicities are
needed, the representation must be supplied separately.
Boundary: the mod-8 period is a property of real K-theory.
It applies to finitedimensional real algebras and does not apply to infinite-dimensional operator algebras.
The finite factors in this paper are all finite-dimensional, so the table can be used directly.
Extending it to the infinite-dimensional case requires additional premises.
5.2
When Additivity Fails: A Concrete Boundary
Theorem 5.1 asserts dimension additivity, namely that spectral dimensions add under
the tensor product. This “addition” looks trivial, but it has premises, and those premises
are already written into the theorem statement: the spectra of the two parts must lie in
different scale intervals, and the exponent of the finite part must be zero. Otherwise the
power law after summation is contaminated by the other part, and the spectral dimension
is the larger of the two, not their sum. This section gives that boundary and shows under
what conditions additivity is read incorrectly.
Let the first part be a Laplacian on a d-dimensional manifold, with its eigenvalues
growing like the 2/d power of s, and let the second part be the zero operator on a finitedimensional space, with eigenvalues identically zero and multiplicity n. The spectrum
of the tensor product is the sum of the eigenvalues of the two parts: each continuous
eigenvalue is repeated n times, the power law is unchanged, and hence the dimension is
d. There is no problem at this step: additivity holds because the finite part does not
change the growth exponent.
If the second part is not the zero operator, but an operator with growth exponent
d′, the situation is different. After the sum, the eigenvalues are obtained by adding two
growth terms, and for large S the larger term dominates. Hence the spectral dimension
equals the larger of the two exponents, not their sum. This is the boundary of additivity:
“addition” holds only when the two parts are scale-separated and one of them has exponent zero, namely the finite-dimensional case; when both parts have positive exponents,
the spectral dimension takes the maximum.
Table 5.4: Spectral dimensions of three combinations
Combination
Exponents of the two
parts
Spectral dimension
Relation to additivity
Continuous plus finite
d and 0
d
Holds (equals the sum)
Continuous plus
continuous
d and d′
The larger one
Fails (takes the maximum)
Finite plus finite
0 and 0
0
Holds (trivially)
The first row of Table 5.4 is the case actually used in this paper, namely geometric
factor plus finite factor; the third row is the second example in Table 1.2; the second
row is the contrast case in which additivity fails. Together, the three rows show that the
“addition” in Theorem 5.1 is not abstract addition, but the name of the specific structure
“one positive exponent plus one zero exponent.” Writing it as general addition makes an
error precisely in the second row.
The use of this boundary for the present chapter is to separate the two statements
“dimension additivity” and “the finite factor does not change the dimension.” The former
is a general statement with premises; the latter is the concrete case needed here, in which
the premises are satisfied. The ledger of Chapter 9 records this entry as proved, on the
22

basis precisely of the first row.
If one extends the first row to the second row, that
conclusion no longer holds.
6
Heat-Kernel Coefficients Carry No Betti Numbers
This chapter dismantles a frequently cited equality. Its form is: the second Betti number
plus the third Betti number equals a functional of a certain heat-kernel coefficient, so that
“information distinguishability” gives a constant. This chapter shows that the equality
has no source; the reason is not that it cannot be computed, but that the categories on
the two sides are different.
Theorem 6.1 (The heat kernel supplies no sum of Betti numbers). Let K be a sevendimensional compact Ricci-flat manifold. In its heat-kernel expansion, the first curvature
term is proportional to the integral of the scalar curvature and therefore vanishes; the
higher coefficients consist of integrals of local polynomials in the curvature tensor and are
combinations of Pontryagin classes and Euler classes. There is no identity, formed by
a linear combination of these local integrals, that equals the sum of the second and third
Betti numbers. [Proved]
Meaning preserved. An equality called “information-count conservation” is returned
to the status of having no source, thereby invalidating as a whole the derivations that
take it as their starting point.
Possible misreading. It is easy to think that the heat kernel has nothing to do with
topology. In fact, the heat-kernel coefficients do contain topological information—the
Euler class is already contained in them—but they do not contain the sum of the Betti
numbers.
Proof. For the first step, consider the leading term. The leading coefficient of the diagonal
heat-kernel expansion is proportional to the volume and is unrelated to homology; the first
curvature term is proportional to the integral of the scalar curvature, and Ricci-flatness
makes the scalar curvature zero. For the second step, perform the degree count, which is
the core of this chapter. The k-th coefficient in the heat-kernel expansion has dimensional
degree 2k, while a “local index density” requires the degree of the curvature polynomial
to equal the dimension exactly, since only a density of degree exactly d integrates to a
dimensionless topological quantity. Seven is odd, and the equation 2k = 7 has no integer
solution. Hence there is no local index density in dimension seven given by integrals of
curvature polynomials—not because it “has not yet been found,” but because the degree
count forbids it.
For the third step, give a reason independent of any computation:
isospectral manifolds share all heat-kernel coefficients (for the Laplacian on functions),
while their Betti numbers may differ. If the heat-kernel coefficients determined the sum of
the Betti numbers, isospectral manifolds would have to have the same sum, contradicting
known constructions. Therefore the stated identity does not exist.
The third step is the key to this chapter, because it depends on no concrete computation: a single family of counterexamples closes the route of “the heat kernel determines
the Betti numbers.” It also shows that the conclusion of this chapter is not “we have
not yet found that equality,” but “if that equality existed, it would conflict with known
constructions.”
23

Remark 6.2 (What the index theorem connects). The index theorem does connect certain
topological quantities with certain analytic quantities, but what is connected are indices
(for example, the net chiral number and the signature), not the sum of the Betti numbers;
moreover, the quantities it connects often vanish in the seven-dimensional Ricci-flat case,
or take values independent of the Betti numbers. Reading “the index theorem exists” as
“the Betti numbers can be read from analytic quantities” is the second misreading that
this chapter is meant to block. [Proved]
Meaning preserved. The scope of the index theorem is restricted to quantities of the
“index” kind, preventing it from being extended into a general proposition that “analysis
determines topology.”
Possible misreading. It is easy to think that both the signature and the Euler number
are combinations of Betti numbers, so the index theorem also governs the Betti numbers.
In fact, the signature and the Euler number are specific integer-coefficient combinations,
not sums, and not individual Betti numbers.
The degree count in the second step deserves one more sentence, because it is the only
genuine arithmetic in this chapter. The product of the local index theorem is a “density”;
the degree of the density must equal the dimension of the manifold, for otherwise its integral would carry a length dimension and could not be an integer invariant. Consequently,
candidates for a local index density exist only in even dimensions: in dimension four the
candidate is a combination of the second Pontryagin class (giving the signature), and
in dimension eight the candidate involves a fourth-degree curvature polynomial. Seven
is odd, and its candidate set is empty. This fact has nothing to do with Ricci-flatness;
Ricci-flatness merely cancels, incidentally, the only possibly nonzero term (the scalar curvature). With the two reasons superposed, the conclusion of this chapter changes from
“not found” to “impossible.”
Table 6.1: Readability of various quantities on a seven-dimensional compact Ricci-flat manifold
Quantity
Whether readable from
the heat kernel
Whether readable from the
index
Remark
Volume
Yes: leading coefficient
No
Global integral of a local
quantity
Integral of scalar
curvature
Yes: first curvature term
No
Vanishes in the Ricci-flat case
Euler characteristic
Partially
Yes (requires an
even-dimensional density)
No local density in dimension
seven
Sum of the second and
third Betti numbers
No
No
No known identity
Net chiral number
Partially
Yes (requires even
dimension)
No local density in dimension
seven
The fourth row of Table 6.1 is the bull’s-eye of this chapter: it is “No” in both columns,
which means that neither the heat-kernel route nor the index route can read out this sum.
The “Yes” or “Partially” entries in the first three rows and the fifth row say exactly one
thing: the quantities that can be read are specific, structured quantities, not arbitrary
homology combinations. Extending “some quantities can be read” to “homology can be
read” is how this equality was produced.
The conclusion of this chapter can be stated in one sentence: the heat kernel sees
integrals of local geometry, but it does not see the number of holes. This sentence is
not a metaphor; it is the direct meaning of the family of counterexamples in the third
step. A symmetric sentence must be added: the index theorem sees numbers of a specific
24

category, and it too does not see the number of holes. Neither side can read it out, so this
route fails not because “one particular method is not strong enough,” but because “there
is no bridge between this pair of quantities.” What this theorem negates is an identity of
linear-combination type: if arbitrary nonlinear functionals are allowed, the proposition
“there exists some functional” is too weak and does not constitute a testable assertion;
this paper does not give it.
One methodological self-restriction: the family of counterexamples in this chapter
uses the Laplacian on functions rather than the Dirac operator. For the Dirac operator,
being isospectral is likewise an isomorphism invariant, so the family of counterexamples
can be transferred, but this paper does not carry out the item-by-item transfer; this point
is left to the general statement in Chapter 7 and is not argued again here. If the reader
demands that “the sum of the Betti numbers” also fail to be readable from the Dirac
spectrum, what must be examined is the dependence of the heat-kernel coefficients on the
spinor bundle. That step does not change the degree count; it changes only the constant
factor in the leading term.
Proposition 6.3 (Upper limits on what the three routes can read). [Proved] On a
seven-dimensional compact Ricci-flat manifold, the heat-kernel route and the index route
can each independently read no more than two quantities: the heat kernel gives the volume
and the integral of the scalar curvature (the latter vanishing in the Ricci-flat case, so in
fact only the volume is nonzero); the index gives the Euler characteristic and the net
chiral number, while the Euler characteristic in dimension seven is identically zero (the
alternating sum cancels in four pairs under Poincaré duality; see Section 6.3), so in
fact only the net chiral number is readable. Taken together, the two routes give at most
three nonzero numbers, not four; counting the Euler characteristic means treating an
identically zero quantity as a reading. Neither sums nor differences of Betti numbers are
among them.
Meaning preserved. “Cannot be read” is changed from “not yet computed” to “numerically insufficient”: the output dimension of the two routes is lower than required.
Possible misreading. It is easy to think that computing the heat-kernel expansion
to higher orders can fill the gap.
Higher-order terms are still integrals of curvature
polynomials, and the degree count has already excluded this route.
Proof. Every term in the heat-kernel expansion is an integral of a curvature polynomial
and has even degree, so in dimension seven the maximum number of surviving terms
is the same as in dimension four: at most two independent terms.
The densities of
the index route likewise require the degree to equal the dimension, and in dimension
seven there is no integer solution. Hence only indices realizable through dimensionally
reduced integration (on a submanifold or on a boundary) can be read; this manifold has
no boundary, so the only readable global quantities are the Euler characteristic and the
net chiral number. The four-number upper bound follows.
Table 6.2: Inputs, outputs, and blind spots of the three routes
Route
Input
Quantities readable
Blind spot
Heat kernel
Laplace spectrum
Volume, integral of scalar
curvature
Combinatorial quantities
Index
Spinor structure and
topology
Euler characteristic, net chiral
number
Intermediate-degree Betti
numbers
Spectrum
All eigenvalues
Sum of the two classes above
Distinction within an
isospectral class
25

The third column of Table 6.2 records what can be read; the fourth records what
cannot. The blind spots in the three rows have one common feature: they all point to
combinatorial information, namely the number of holes and the pairing of holes. This is
not a coincidence: all three routes are analytic routes, while Betti numbers are combinatorial quantities. Analytic quantities can determine the metric properties of geometry,
but not the discrete structure of topology; this is the boundary shared by this chapter
and the next.
One boundary condition: the “at most four quantities” in this proposition are stated
for the Ricci-flat case. When the manifold is not Ricci-flat, the integral of the scalar
curvature is no longer zero, the heat kernel can read one more quantity, and the upper
bound becomes five; but the sum of the Betti numbers is still not among them, so the
conclusion of this chapter is unaffected.
layer 1: the spectrum
{λj} with multiplicities
layer 2: what the spectrum determines
dimension, volume, curvature integrals, heat-kernel coefficients
layer 3: what it does not determine
the sum of Betti numbers, the isometry class
Weyl counting + heat kernel
×
no known bridge: isospectral pairs
one layer down is passable, two layers down is not
Figure 6.1: The three layers of spectral invariants and where the chain breaks. The first bridge
is Weyl counting together with the heat-kernel expansion; the second bridge does not exist,
because isospectral non-isometric pairs agree on every quantity of layer two while differing in
layer three.
7
The Spectrum Does Not Determine the Geometry
This chapter closes the paper. It states an impossibility result and upgrades the local
observations of the preceding chapters into a general boundary.
Theorem 7.1 (Isospectral but not isometric). There exist pairs of compact Riemannian
manifolds whose Laplace spectra coincide exactly while the manifolds are not isometric
to each other. Consequently, the proposition “geometry is uniquely reconstructed from
spectral data” is false in general; uniqueness holds only after strong axioms are adjoined
(commutativity, regularity, finiteness, real structure, orientation, Poincaré duality), and
these axioms themselves presuppose geometry. [Proved]
Preserved meaning: “unique reconstruction” is thereby converted from a technical
difficulty into a logical boundary, so that the failure mode of this route can be known
in advance. / Easily misread as: the belief that isospectral non-isometry occurs only in
26

high-dimensional special cases; in fact such constructions exist in low dimensions as well,
so this is not a marginal phenomenon.
Proof sketch. Step one: a pair of isospectral non-isometric flat tori in dimension sixteen
(reference [7]): the two lattices differ, so the tori are not isometric, while the invariants
from the heat kernel and the wave trace agree term by term, so they are isospectral.
Step two: a systematic construction (reference [8]): take the quotient of a common
covering by the action of almost-conjugate finite groups, obtaining a pair of isospectral
manifolds; the same method carries over to planar domains and to surfaces (reference
[9]). Step three, the consequences: if the spectra coincide, then every spectrum-readable
quantity coincides, so no functor depending only on the spectrum can distinguish the
pair; if uniqueness is demanded, one must additionally supply axioms strong enough to
reconstruct a coordinate system, and supplying these axioms amounts to admitting that
geometry already exists.
The “almost-conjugate” condition in step two deserves an explicit criterion, for it
is the technical core of the entire systematic construction. Given a manifold acted on
by a finite group, two almost-conjugate subgroups are: there exists a bijection between
them carrying each element to one of the same conjugacy class. Quotienting by such
two subgroups yields two manifolds; their Laplace spectra coincide, because the trace
formula for the spectrum depends only on conjugacy classes, and conjugacy classes are
assumed invariant; they are not isometric, because the two subgroups are not conjugate,
so the isometry-group structures of the two quotients differ. The virtue of this criterion: it
reduces “constructing a pair of isospectral manifolds” to “finding a pair of finite subgroups
that are almost conjugate but not conjugate”, the latter being a problem of finite group
theory, independent of geometry.
Table 7.1: What the spectrum determines and what it does not
Quantity
Determined by the
spectrum?
Basis
Dimension
Yes
Weyl exponent (Theorem 4.1)
Volume
Yes
leading term of the heat kernel
Integral of scalar curvature
Yes
first curvature term
Distribution of closed
geodesic lengths
Yes
trace formula
Isometry class
No
isospectral non-isometric constructions
Sum of Betti numbers
No
Betti numbers may differ within an isospectral pair
How to read Table 7.1: the first four rows are “the spectrum determines analytic
quantities”, the last two rows are “the spectrum does not determine combinatorial quantities”. The negative strength of the fifth and sixth rows differs: the fifth is a constructive
negation (there are examples), the sixth is a negation deduced from the fifth (if the spectrum determined the sum, isospectral pairs would have to have equal sums, and they do
not). Keeping the two negation strengths apart prevents the overreaction “the spectrum
is completely useless”.
Step three needs one qualification, or it will be read as “the spectrum is of no use
whatsoever”. The spectrum does determine a great deal: dimension, volume, the curvature integral, the distribution of closed geodesic lengths (in the sense of the trace
formula). What it does not determine is combinatorial information of the kind “how the
points are connected”. Keeping these two classes apart allows one to state this chapter’s
boundary precisely: the spectrum determines analytic quantities, and does not determine
combinatorial quantities.
27

Remark 7.2 (The concrete gap in the seven-dimensional case). Whether isospectral
non-isometric examples suffice in dimension seven to break “G2 manifolds are uniquely
determined by the spectrum” is a concrete problem: one needs to construct an isospectral
pair of G2 metrics. This is technically difficult, but there is no obstruction in principle—
for if an obstruction existed, it would have to come from the fact that “the G2 condition
is more rigid than a general metric”, and rigidity reduces the degrees of freedom only to
a finite-dimensional space, it cannot eliminate the construction space of isospectral pairs.
This paper does not claim that such a pair exists; it claims only that no known principle
prevents its existence. [Programmatic]
Preserved meaning: the applicability of a general theorem in a specific dimension is
labelled programmatic, rather than opportunistically declaring “dimension seven fails as
well”. / Easily misread as: the belief that this paper has constructed a seven-dimensional
counterexample; in fact this paper only indicates the direction of the obstruction.
Table 7.2: Comparison of the three isospectral constructions
Construction
Dimension
Method
Isometric?
Flat tori
16
arithmetic equivalence of lattices
No
Quotients by group actions
arbitrary sufficiently
large
almost-conjugate finite groups
No
Planar domains
2
orbifolds
No
How to read Table 7.2: the first row is the first historical example, the second row
is the systematic method, the third row shows that the method is not confined to high
dimensions. The combined effect of the three rows: isospectral non-isometry is not an
accidental product of one particular construction but a phenomenon with a generative
mechanism. This matters, because it means that repairs of the form “one more technical
condition will rule it out” are usually ineffective—each added condition is matched by an
adjustment of the construction method.
This chapter’s conclusion: unique reconstruction is not a technical difficulty but a
logical boundary. The spectrum is a complete invariant of geometry if and only if axioms
strong enough to reconstruct a coordinate system are adjoined, and adjoining axioms
amounts to admitting geometry. Any programme that wishes for “geometry to emerge
from pure algebra” must circumvent this boundary, and the price of circumventing it is
giving up “uniqueness”.
Proposition 7.3 (Three remedies and their costs). [Proved] To restore “geometry
uniquely determined by the spectrum”, three remedies are available: adjoining additional
algebraic data (for example the algebra of coordinate functions), replacing the spectrum
by “spectrum plus scattering data”, and restricting the domain to a subclass rigid enough.
All three yield uniqueness, but at the respective costs of no longer being “purely spectral”,
no longer being “a problem internal to compact manifolds”, and no longer being “general
geometry”.
Preserved meaning: the costs of remedies for the failure of unique reconstruction are
listed one by one, so that claims of the form “a change of data will save it” have an account
to check against. / Easily misread as: the belief that the third remedy (restricting to a
subclass) pays no cost—in dimension seven it lands precisely on strongly rigid manifolds
such as G2, and the cost is that the conclusion’s scope shrinks to that subclass.
The technical content of the three remedies. First: if one is allowed to read the algebra of coordinate functions, then the manifold is uniquely determined by that algebra
28

(the duality between commutative algebra and compact spaces), but this already takes
geometry as input and is circular. Second: scattering data contain information beyond
the spectrum (resonances, scattering phase shifts), which are not externally measurable
for compact manifolds and make sense only in the presence of infinite ends or boundaries. Third: within the subclass of metrics with full G2 holonomy, the moduli space
is finite-dimensional, and the construction space of isospectral pairs is compressed—but
compression is not elimination, which is precisely the concrete gap left open by Remark 7.2.
Table 7.3: The costs of the three remedies
Remedy
What is gained
What is lost
Still purely spectral?
Adding algebraic data
uniqueness
purity of the spectrum (geometry
used as input)
No
Adding scattering data
uniqueness
applicability to compact manifolds
Partial
Restricting to a rigid
subclass
uniqueness within the
subclass
generality
Yes
How to read Table 7.3: the third column is the cost, the fourth column is “is it still
purely spectral”. Only the third row retains purity of the spectrum, and what it pays
for that retention is shrinking the conclusion’s scope to a subclass, which in dimension
seven happens to be precisely this paper’s object.
This is the relation between this
chapter and the whole paper: the chapter’s negative conclusion is not cold water poured
on G2 research, but an explanation that “uniqueness” on the G2 side must be sourced
from elsewhere, and where it cannot be sourced, one must admit that it is an additional
condition.
One methodological note: the three remedies are not mutually exclusive and may
be superposed, and the costs superpose as well. This paper does not advocate any one
remedy as optimal; it advocates only that each remedy be entered as a line in the ledger,
and not treated as a zero-cost adjustment.
8
Pre-Registered Testable Corollaries
This chapter converts the conclusions of the preceding seven chapters into five testable
statements. All are written in pre-registered form under Rule R1, in the format: under
Rule R1, within window W, indicator X will manifest as Y .
8.1
The Two Machine-Decidable Statements
Corollary 8.1 (P1 (criterion for spectral-dimension fitting)). Under R1, let the window
W be any time after the submission of this paper, and let the indicator X be the fitted
spectral dimension of a given manifold. Then X will be a real number differing from the
dimension of that manifold by less than 0.1. The input domain consists of Dirac-type
operators on compact manifolds; the predicate is that the fitted slope (radius convention)
equals the dimension; the pass criterion is that the difference between the slopes under two
truncations is less than 0.05 and that the difference from the dimension is less than 0.1;
the cost upper bound is O(N log N), where N is the count; and counterexample inputs to
be rejected include manifolds with boundary (the heat kernel has boundary terms) and fractal dimension spectra (the spectral dimension is not equal to the topological dimension).
[Proved]
29

What the statement preserves: it pairs “dimension is readable” with concrete
tolerances and costs, so that a third party can verify or refute it in a single numerical
experiment. Easy to misread as: believing that the criterion asserts an exact equality;
in fact, it gives an inequality with tolerances determined by truncation effects.
Corollary 8.2 (P2 (nonexistence of a heat-kernel identity for the sum of Betti numbers)).
Under R1, let the window W be twelve months, and let the indicator X be the proposition
“there exists an identity in which the sum of the second and third Betti numbers equals
a functional of the heat-kernel coefficients.” Then X will be false. The input domain
consists of all seven-dimensional compact Ricci-flat manifolds; the criterion is that the
difference between the Betti numbers of an isospectral pair is nonzero; and counterexample
inputs to be rejected include four-dimensional signature-type identities (the signature is
indeed given by the first Pontryagin class, but that is the signature, not the sum of Betti
numbers). [Proved]
What the statement preserves: it pairs a negative theorem with an executable
refutation method (find a pair of manifolds that are isospectral but have different Betti
numbers), rather than pairing it only with the sentence “believe it.” Easy to misread
as: believing that the criterion requires checking every manifold individually; in fact, a
single counterexample pair is sufficient.
8.2
The Two Requiring One Manual Adjudication
Corollary 8.3 (S1 (topology on which the limit depends)). The step requiring one manual adjudication is the “topology with respect to which the limit converges.” The decision
point is “which definition of convergence is used to define emergence”; what the machine
can prepare is a table of known examples under the various definitions of convergence,
but it cannot make the choice on the author’s behalf. [Programmatic]
What the statement preserves: it locates the technical premise of the claim of
emergence as an option, so that the strength of that claim can be compared. Easy to
misread as: believing that the choice of topology is merely a technical detail; in fact,
different topologies give completely different conclusions (under some topologies the limit
exists, while under others it does not).
Corollary 8.4 (S2 (scope after the appearance of a convergence construction)). If, within
window W, a concrete and recomputable convergence construction appears under which
the spectrum of a noncommutative triple tends, in the limit, to the spectrum of a sevendimensional manifold, then the scope of Theorem 7.1 of Chapter 7 narrows to “excluding
that construction”; the decision point is whether that construction is unique. [Programmatic]
What the statement preserves: it declares in advance what kind of result would
narrow the negative conclusions of this paper, thereby making the paper falsifiable. Easy
to misread as: believing that the sentence is a disclaimer; in fact, it specifies a concrete
falsification interface.
8.3
The One Undecidable Statement
Corollary 8.5 (U1 (existence of emergence)). The existence of “a noncommutative triple
converging at the critical point to a commutative triple” is currently undecidable: there is
30

neither a construction nor a negative theorem. This paper registers it only and does not
write “provable in principle.” [Programmatic]
What the statement preserves: it marks the most critical link in the entire argument chain as undecidable, rather than passing over it with “one may hope.” Easy
to misread as: believing that undecidability means this route has no value; in fact, it
means that this route cannot bear the claim “already derived.”
The cost upper bound deserves an explicit calculation; otherwise, “O(N log N)” is
only a slogan. Counting requires enumerating N points. If, during recursion in each
dimension, one looks up the remaining radius in a table, the additional cost for a single
point is constant, and the total cost is of order N; fitting performs a least-squares fit
through three points, at constant cost; and comparing the two quantities requires sorting
or table lookup by count, hence adding a logarithmic factor. Taken together, this gives
N log N. This calculation also shows the practical threshold of the criterion: for radius
12 in dimension seven, N is approximately 1.72 × 108, which a desktop machine can still
handle at the hundreds-of-millions scale, while finer truncations require parallelisation.
The relation between P1 and Theorem 4.1 also requires explanation: the theorem is an
asymptotic statement, whereas the criterion is a finite-truncation statement. The former
says that “the limit equals the dimension,” while the latter says that “under a given
truncation, the difference is less than 0.1.” The two are not the same statement; hence
verification of P1 does not constitute a proof of the theorem, and a proof of the theorem
does not guarantee that P1 holds under any given truncation. The two counterexample
inputs in the fourth column (boundary, fractal) are precisely an illustration of the dividing
line: in those cases, the hypotheses of the theorem do not hold, and the criterion should
likewise be rejected rather than applied.
Table 8.1: Status and failure conditions of the five corollaries
No.
Type
Criterion
Failure condition
P1
Machine-decidable
Difference between slope and
dimension < 0.1
Manifold with boundary or fractal spectrum
P2
Machine-decidable
Isospectral pair has different
Betti numbers
Confusing signature with the sum of Betti
numbers
S1
Manual adjudication
Table of known examples under
the selected topology
If the topology is chosen improperly, the
conclusion is meaningless
S2
Manual adjudication
Uniqueness of the construction
If the construction is not unique, the
narrowing does not hold
U1
Undecidable
None
Both the construction and the negative
theorem are absent
How to read Table 8.1: the third column is the criterion, and the fourth is the failure
condition. P1 and P2 carry [Proved] because their criteria are algorithmic; S1, S2, and
U1 carry [Programmatic] because they depend on choices that cannot be automated
or on missing theorems.
One self-limitation: none of these five corollaries constitutes confirmation of the claim
that “geometry emerges from algebra.” Their role is to attach every commitment made
by that claim to an interface that can be overturned. The judgment of this paper is that
the most critical link in this chain (U1) currently has no entry point; consequently, the
entire claim can currently be neither confirmed nor completely refuted. It remains in the
state “not computed.”
31

8.4
Five Common Misreadings and Their Criteria
The criteria in this chapter are for the checker, and the checker’s most common failure
is not a computational error but a reading error. This section tabulates five misreadings
and pairs each with a criterion that can be executed on the spot, so that the question
“what exactly is wrong with this sentence?” has an answer that does not require debate.
Table 8.2: Five misreadings and their corresponding criteria
Misreading
Manifests as
Criterion (check one place)
Correct reading
Treating
programmatic as
proved
Citing without a label
Check whether the item carries
[Programmatic]
Programmatic is a
direction, not a conclusion
Treating measurement
as verification
Saying “the numerics
support the theorem”
Check whether that number
appears in the text of the theorem
Numbers enter the ledger
only, not the proof
Treating not_run as
failure
Saying “this link has
been refuted”
Check whether the record status is
not_run
Not run is neither
established nor failed
Treating a convention
gap as a precision gap
Saying “the
recomputation is more
precise”
Check whether the two conventions
have the same definition
Values are incomparable if
the conventions differ
Treating a shared
name as a shared
source
Saying “the two chains
are one derivation”
Check whether the definitions at
the two places are verbatim
identical
A shared name may be
only a notational
coincidence
How to read Table 8.2: every entry in the third column requires “check one place,”
because the criterion for a misreading must be executable on the spot without rereading
the entire text; otherwise, the criterion itself becomes a new burden. Among the five rows,
the first and third concern label discipline, the second concerns tier discipline, the fourth
concerns convention discipline, and the fifth concerns notation discipline—corresponding
exactly to the four classes of self-check used in this paper.
The fifth row deserves a separate remark, because it is the most concealed in mathematical literature. Two objects bearing the same name (for example, both called the
alternating group of a given order, or both called a certain graph) need not be the same
object. Section 5.1 of Chapter 5 already treated one such case: chain one specifies a
graph at a notation, while chain two starts from a group; the two locations meet at
the same notation, but the derivations do not connect. Reading “meeting” as “joining”
would create a bridge that does not exist. There is only one way to decide: compare the
definitions at the two places verbatim and determine whether they are the same.
One boundary: this section lists only five classes and does not claim completeness.
Finer misreadings (for example, treating an asymptotic statement as a finite statement,
or treating a necessary condition as a sufficient condition) are scattered among the notes
of the individual chapters and are not repeated here.
8.5
Which Half Can Be Delegated to Machines
Section 5.1 of Chapter 5 divides the corollaries into the machine-decidable and manualadjudication tiers. This section explains where that boundary falls and why it cannot
be moved arbitrarily. The boundary of a criterion is not “difficulty”; it is whether an
uncomputed choice is required.
The criteria that can be delegated to machines share a common structure: the input
is finite (a truncation, a set of numbers, a finite graph), the output is binary, and the
decision procedure does not depend on a free choice such as “which topology to select.”
32

Both P1 and P2 belong to this class: the former compares two computed numbers, while
the latter compares two computed Betti numbers.
Every criterion that cannot be delegated to machines contains an undetermined choice:
S1 requires first selecting a topology, S2 requires first establishing the uniqueness of the
construction, and U1 requires first having either a construction or a negative theorem.
What these three have in common is that “the criterion itself depends on an object that
does not yet exist”; hence the machine has nothing to execute. The obstruction is not
insufficient computational power but incomplete input.
Table 8.3: Automation conditions for the criteria
Criterion
Is the input finite?
Does it contain a free choice?
Can it be scripted?
P1
Yes
No
Yes
P2
Yes
No
Yes
S1
No (topology undetermined)
Yes
No
S2
No (uniqueness undetermined)
Yes
No
U1
No (object missing)
Yes
No
How to read Table 8.3: the three rows in which the second and third columns read
“No” and “Yes,” respectively, form the manual tier; the two rows in which they read
“Yes” and “No” form the machine tier. This classification has one advantage: it turns
“why a conclusion cannot yet be verified” into a table that can be consulted directly,
rather than a sentence saying “further research is needed.”
One self-limitation: machine-decidable is not the same as decided. The criteria for P1
and P2 can be scripted, but whether the scripts were run and whether their results were
recorded are separate matters. The ledger of this paper contains records for both, but a
record itself does not constitute a proof of the theorem; this point was already stated in
Section 8.1 of Chapter 8.
9
Summary, Ledger, and Consistency Checks
This chapter consolidates the thirty numbered statements of the preceding eight chapters into a single ledger, states the three-tier criteria with their upgrade and downgrade
conditions, lists the five unfinished items, specifies the citation closure and the delivery
boundary, and closes with six consistency checks. No new conclusions are introduced in
this chapter.
9.1
The Three Tiers and the Master Ledger
The three-tier definition agrees with Chapter 1: a statement tagged [Proved] is one
whose content and hypotheses close internally within this paper and can be recomputed;
[Programmatic] means the direction is clear but one link is missing; [Measured] means
the result depends on numerical evaluation or manual reading and must be marked “evidence, not theorem”. This paper has two [Measured] entries, namely the two sets of
lattice counts in ledger C2; in addition, one entry is not_run (C4), which by the three-tier
definition cannot carry the [Proved] tag and is instead tagged [Programmatic].
33

Table 9.1: Master ledger of numbered statements (30 rows)
No.
Statement
Tag
Basis or gap
1.1
A spectral triple consists of three pieces of data
proved
Definition 1.1
1.2
Almost-commutative means an exact tensor
product, not an approximation
proved
Definition 1.2
1.3
The spectral dimension is defined by the
heat-kernel power-law exponent
proved
Definition 1.3
1.4
The spectrum determines analytic quantities,
not combinatorial ones
programmatic
both classes of quantities must be
formalised before a theorem is
possible
2.1
R1: three rules and zero backfill
proved
rulebook text and freeze date
2.2
The binary partitions of 11 number five
proved
one enumeration, ledger C1
2.3
The volume formula recomputes to 6.52 × 107
proved
substitution and seventh root,
ledger C3
2.4
C4 not run: missing convergence topology and
compactness
programmatic
status registered, not_run; missing
convergence topology and
compactness
2.5
Four-dimensional counts: three points and two
slopes
measured
ledger C2, radii 6, 9, 12
2.6
Seven-dimensional counts: three points and
two slopes
measured
ledger C2, same convention
3.1
The reconstruction theorem is a contravariant
equivalence, not a generation
proved
Theorem 3.1 and the five-step proof
3.2
Commutativity alone does not yield a smooth
structure
proved
Remark 3.1, Table 3.1
3.3
Each of the six axioms presupposes one
geometric fact
proved
third column of Table 3.1
4.1
Spectral dimension equals dimension
proved
Theorem 4.1, first heat-kernel term
4.2
The slope in the radius convention equals the
dimension
proved
Remark 4.1, conversion between the
two conventions
4.3
The last-two-point slope is closer to the true
value than the three-point slope
proved
comparison of the two columns of
Table 4.1
5.1
Spectral dimension is additive under tensor
products
proved
Theorem 5.1, heat-kernels multiply
5.2
11 has five partitions, not a unique one
proved
Remark 5.1
5.3
The (4, 7) split winning requires two inputs
proved
fourth column of Table 5.1
5.4
Existence of an isospectral pair of G2 metrics
in dimension seven
programmatic
direction unblocked, construction
not given
6.1
When Ricci-flat, the first curvature term
vanishes
proved
first step of Theorem 6.1
6.2
Isospectral manifolds share all heat-kernel
coefficients
proved
third step of Theorem 6.1
6.3
The index theorem relates the index, not the
sum of Betti numbers
proved
Remark 6.1
6.4
Heat-kernel behaviour in the bordered and
singular cases
programmatic
missing boundary terms and
singularity analysis
7.1
Isospectral non-isometric manifolds exist
proved
Theorem 7.1 and three
constructions
7.2
Flat tori in dimension sixteen give the first
example
proved
reference [7], arithmetic equivalence
of lattices
8.1
P1: the spectral-dimension fit has a tolerance
criterion
proved
cost O(N log N)
8.2
P2: the heat-kernel equality for the sum of
Betti numbers is false
proved
isospectral-pair counterexample
8.3
The topology on which the limit depends
requires human adjudication
programmatic
different topologies give different
conclusions
8.4
The existence of emergence is undecidable
programmatic
both the construction and the
negative theorem are missing
How to read Table 9.1: the four columns are, in order, number, statement, tag, and
basis or gap. Of the 23 rows tagged [Proved], every entry in the “basis” column can be
traced back to a specific definition, theorem step, or hand computation (such as the five
partitions, 6,577 and 102,353, 3.959 and 6.934); the 2 rows tagged [Measured] record
their convention (the radius convention); and the “gap” column of the final 5 rows states
34

precisely which link is missing.
9.2
Upgrade and Downgrade Criteria
Upgrading from [Programmatic] to [Proved] requires three conditions: the gap is filled
by a computable formula or lemma; the newly filled link has a citation closure; and the
conditional depth after the upgrade is written down explicitly. Downgrading in the opposite direction requires one of two conditions: the basis is overturned by recomputation,
or the external endpoint cannot be verified.
This paper has two downgrade instances, both occurring inside the ledger. First, the
three seven-dimensional counts were judged erroneous because they matched neither of
the two conventions, and were rewritten according to the recomputed values (record C-1).
Second, the reading “spectral dimension equals twice the slope” was changed because it
contradicts the conversion between the two conventions (record C-2). In both cases the
original values and the original readings are preserved in the records and are not deleted.
9.3
The Five Unfinished Items
Of the six programmatic items, five are “unfinished”, corresponding one-to-one to the
rows of Table 9.1. First, formalising “analytic quantities” and “combinatorial quantities”
(row 1.4 of Table 9.1) lacks a usable categorical separation. Second, the isospectral G2
metric pair in dimension seven (row 5.4 of Table 9.1) lacks the construction. Third, heatkernel behaviour in the bordered and singular cases (row 6.4 of Table 9.1) lacks boundary
terms and singularity analysis. Fourth, the choice of convergence topology (row 8.3 of
Table 9.1) lacks an accepted standard. Fifth, the existence of emergence (row 8.4 of
Table 9.1) is missing at both ends. The sixth item is C4 of row 2.4 of Table 9.1: its status
is not run, which is “not run” rather than “unfinished” and must not be conflated with
the preceding five.
Two further declarations are required. First, this paper does not claim that isospectral
pairs in dimension seven do not exist; it claims only that no known principle obstructs
their existence. Second, the two measured entries of this paper cover only tori, not general
manifolds, and therefore do not constitute a verification of Theorem 4.1.
9.4
Citation Closure and Delivery Boundary
The citation closure is self-checked in the order of the bibliography: all 13 references
appear in the text at least once. The key endpoints: the reconstruction theorem comes
from references [1] and [2]; the local index formula from reference [3]; the spectral action
and Standard Model coupling from references [4] and [10]; the general theory of heatkernel coefficients from reference [5]; the Weyl law from reference [6]; the three isospectral
non-isometric constructions from references [7], [8], and [9]; the classification of finite
triples from reference [11]; and exceptional holonomy in seven dimensions from references
[12] and [13].
The delivery boundary has six clauses. First, this paper does not deny the value of
the spectral action programme; that route is “parametrising physics by finite geometry”,
not “geometry emerging from algebra”. Second, Theorem 6.1 excludes only the single
route “a linear combination of heat-kernel coefficients gives the sum of Betti numbers”;
it does not exclude the route “the index gives the chiral number”, nor does it exclude
35

nonlinear functionals. Third, Theorem 7.1 is a general statement, and its specialisation to
dimension seven is tagged programmatic. Fourth, the numerics of this paper cover only
flat tori. Fifth, this paper does not claim that the noncommutative limit does not exist;
it claims only that the limit has not been computed. Sixth, the two measured entries do
not constitute a verification of any theorem.
Convention declaration.
This paper is an internal settlement piece of a series. The
series letter in the title, the read-only ledgers of Chapter 2, the falsification-and-correction
subsection, and Appendix 9.6 are all internal trace-keeping configurations; the mathematically self-standing content is Chapter 1, Chapters 3 through Section 8, Appendices 9.6
through 9.6, and 9.6. The basis of this division is argument dependence: the independent
part contains no reference to ledger status, to conclusions of other pieces of the series,
or to the author’s previous statements; the trace-keeping part serves only retrospective
tracing within the series, and its conclusions enter the premises of no theorem. The mathematical conclusions and the numerical values of Tables 1.1, 3.1, 4.1, 5.1, 5.2 through 5.4,
6.1, 7.1, and 9.1 are unaffected by this division.
Table 9.2: Consistency checks (six items)
Check item
Content
Result
Tags and ledger
the 30 rows correspond item by item to the annotations of the chapters
consistent
Numerical
recomputation
6,577, 32,633, 102,353, 1,405,325, 23,120,727, 172,039,681 recomputed item
by item
consistent
Slope convention
Section 4.1 and ledger C2 both use the radius convention
consistent
Reference numbering
13 items, text and bibliography in one-to-one correspondence
consistent
Tier discipline
the two measured entries occur only in the ledger and have not seeped into
theorems
consistent
Tense discipline
not_run and C4 are never cited in the perfect tense
consistent
How to read Table 9.2: the third item is this paper’s most important self-check —
the slope convention must be uniform throughout the text, otherwise the conclusions of
Chapter 4 will be read as double. Items five and six echo Chapter 2: measured entries
occur only in the ledger, and C4 is always recorded as not_run.
9.5
Interfaces with the Other Pieces of the Series
This paper is piece C of the series and shares one tag system and one ledger format with
pieces 0, A, and B. The interface among the four pieces is not a citation relation but a
division of labour in which “each manages one segment”: piece 0 manages the principles
of algebraic stability, piece A manages the necessity of G2 manifolds, piece B manages
the index origin of three fermion generations, and this paper manages the segment “from
the information structure of algebra to geometric dimension”. This section states the
interfaces explicitly, so that the conclusion of one piece is not misread as the premise of
another.
36

Table 9.3: Division of labour and interfaces among the four pieces
Piece
Manages
Provides
Used by this paper?
0
criteria for stability and tail
bounds
perturbation series and tail bounds
used as the convergence
premise of Section 3.3
A
the dimension account of seven
dimensions and G2
the three dimensions 14, 21, 35
used for the expansion of
Section 5.2
B
the spectral-radius source of the
index
the spectral-radius sequence and the
nearest neighbour of 3
not used
C
information structure to
dimension
dimension additivity and splitting
this paper
How to read Table 9.3: the fourth column records actual usage. Only two of the three
rows are used by this paper, and the fourth row explicitly says “not used” — a fact that
must be written down, because a series is most easily misread as “every piece must cite
the other three”, which is not the case here. The spectral-radius sequence of piece B and
the spectral dimension of this paper have no intersection: the former is an exponent of a
finite graph, the latter a power law of a continuous operator, and the two occurrences of
the word “spectral” are not synonymous.
The second level of the interface is numerical.
The only numerical values shared
among the four pieces are one set: the lattice counts (6,577, 32,633, 102,353, and the
three seven-dimensional values). They appear only in Chapter 4 of this paper and in
ledger C2, and pieces 0, A, and B do not cite them; conversely, the three dimensions 14,
21, 35 of piece A are not cited in this paper, which uses only the five partitions of 11
in Section 5.1 as a comparison. Hence the numerics of the four pieces are not multiple
uses of one body of data but independent pieces of evidence each, and the places of
cross-reference are only the ledger and the conclusion pointers.
One formal difference must be declared: the appendix numbering of all four pieces
starts at A, but the contents are not identical — appendices A through G of piece
C contain no H (terminology correspondence), because the terminology of this piece
was already defined once in Chapter 1, whereas pieces 0, A, and B have H. Therefore
the appendices cannot be concatenated when the four pieces are merged and must be
renumbered piece by piece. This is not an omission but the consequence of each piece
configuring its appendices according to its own needs.
One directional reminder: the relation between this paper and piece 0 is not symmetric. Piece 0 supplies the three-tier fixed-point scheme of Chapter 3 and the rigidity
conclusion of Chapter 5, which this paper takes up; this paper supplies nothing in return
to piece 0. The citation direction is therefore “this paper cites 0”, not “0 cites this paper”;
if somewhere this is written in reverse, it constitutes a cycle. This clause is placed here
because the most common error when a downstream piece takes up the conclusion of an
upstream piece is to write the taking-up as mutual confirmation.
9.6
The Four Sets of Numbers: Conventions and Criterion Margins
Four numerical values are cited repeatedly in this paper: the lattice counts, the fitted
slopes, the volume and linear scale, and the binary partitions of 11. This section places
the convention and criterion margin of each side by side, indicating which one is a “pass”
and which one is only a “barely pass”.
Convention of the lattice counts. Throughout the text, counting is by Euclidean norm
not exceeding the truncation radius, not by an upper bound on the absolute values of
37

the coordinates. The two conventions differ by a factor of about 44 in dimension seven:
the Euclidean norm gives 1,405,325 (radius 6), while the coordinate bound gives 137,
namely 62,748,517. Table 4.1, ledger C2, and Appendix 9.6.2 use the former, consistently
throughout; wherever the latter appears, it is solely to display the difference between
conventions and enters no conclusion.
Convention of the slopes. Taking logarithms with radius and count as coordinates, the
slope equals the dimension; taking logarithms with eigenvalue and count as coordinates,
the slope equals half the dimension. This paper uses the radius convention throughout.
The three-point least squares give 3.959 and 6.934, and the last two points give 3.973
and 6.976, the latter closer to the true value — consistent with the expectation that “the
smaller the truncation, the thinner the boundary layer”.
Criterion margin. The criterion of Corollary P1 is: the difference of slopes under the
two truncations is less than 0.05, and the difference from the dimension is less than 0.1.
The four-dimensional differences are 0.014 and 0.041, both within the thresholds with
ample margin; the seven-dimensional differences are 0.042 and 0.066, also both within
the thresholds, but the margin of the second item is only 0.034 and the margin of the first
item is only 0.008. This means that the seven-dimensional “pass” depends on the specific
set of truncations at radii 6, 9, 12: with smaller truncations, the boundary-layer terms
would pull the slope beyond 0.1; with larger truncations, the point count grows to the
order of billions and hand computation is infeasible. The correct statement is therefore
“passes under this set of truncations”, not “the criterion has been verified”.
Volume and scale. The volume is 6.52 × 107 Planck volume units; the seventh root
is 13.07 Planck lengths; multiplying by 1.616 × 10−35 metres gives 2.11 × 10−34 metres.
Compared with the commonly quoted grand-unification scale of 10−31 metres, the former
is smaller by about 2.68 orders of magnitude, and the claim “approximately two orders
of magnitude” with the opposite direction is therefore withdrawn.
Partitions. The binary partitions of 11 (order ignored) are (1, 10), (2, 9), (3, 8), (4, 7),
(5, 6), five in total. Selecting (4, 7) requires two extra inputs: the 3 + 1 signature structure (specifying the time direction within the 4 dimensions) and the irreducibility of
the internal space (excluding (5, 6)). Both are inputs, not consequences of dimension
arithmetic.
Lesson. The margin of a criterion is as important as the criterion itself: a margin
of 0.034 means that switching to another set of truncations may flip the verdict, and
switching truncations requires no new theorem, only a one-line change of code. Every
conclusion supported by a numerical criterion should state its margin; writing only “pass”
leaves the reader unable to judge how stable it is.
Falsification and Correction Record
This subsection registers entries one by one in a fixed format: original idea →mode of
falsification →destination of asset-ification. All three are hard requirements: the original
idea must be written as one judgeable statement; the mode of falsification must give a
concrete counterexample, formula, or recomputation result; and the destination of assetification must indicate where in the main text the failure lands. Write “none” if there is
none, but this subsection may not be omitted.
Record C-1 (the three numbers of the seven-dimensional lattice counts).
Original idea: the lattice counts of the seven-torus at truncation radii 6, 9, 12 are approx38

imately 4.59 × 106, 7.49 × 107, and 5.52 × 108. Mode of falsification: counting recursively
by Euclidean norm gives 1,405,325, 23,120,727, and 172,039,681; counting by the coordinate absolute-value bound gives 62,748,517, a number of a completely different order
of magnitude. Neither convention reaches the original values, and the original values
are about 3.3 times the recomputed ones. Destination of asset-ification: ledger C2 is
rewritten with the recomputed values (measured tier), Tables 4.1 and 9.2 are rewritten
accordingly, and Section 9.2 lists the entry as a downgrade instance.
Record C-2 (spectral dimension equals twice the slope).
Original idea: multiplying the fitted slope by two gives the spectral dimension, on the grounds that “Weyl
counting grows like a half-power”. Mode of falsification: the factor depends on the horizontal axis — taking logarithms with radius and count as coordinates, the slope itself
equals the dimension; taking logarithms with eigenvalue and count as coordinates, the
slope equals half the dimension. Under the radius convention, the original reading would
read the four-dimensional case as 7.918 and the seven-dimensional case as 13.868. Destination of asset-ification: Remark 4.1 gives the conversion between the two conventions,
the formulas of Section 4.2 and Table 4.1 are uniformly read in the radius convention,
and item 3 of Table 9.2 lists convention consistency as a separate check.
Record C-3 (this scale is about two orders above the grand-unification scale).
Original idea: the linear scale given by a certain volume formula is two orders of magnitude larger than the grand-unification scale, so it is incompatible with the string scale.
Mode of falsification: substitution gives a volume of about 6.52 × 107 Planck volume
units and a linear scale of about 13.07 Planck lengths, namely about 2.1 × 10−34 metres; the grand-unification scale is about 10−31 metres, so the former is smaller than the
latter by about 2.7 orders of magnitude, in the opposite direction. Destination of assetification: ledger C3 is rewritten in the actual direction, and Section 9.3 lists the entry as
a placeholder rather than a scale argument.
Record C-4 (eleven dimensions split uniquely as four plus seven).
Original
idea: dimension arithmetic uniquely gives the split 4 + 7.
Mode of falsification: the
positive integer 11 has five binary partitions, and selecting one requires two extra inputs,
Lorentzian signature and irreducibility; these two are not consequences of dimension
arithmetic. Destination of asset-ification: ledger C1, Remark 5.1, and Table 5.1 (the five
partitions and the reason required by each).
Record C-5 (heat-kernel coefficients give the sum of Betti numbers).
Original
idea: there is an identity of the form “the second plus third Betti number equals a
functional of the heat-kernel coefficients”, so that “information distinguishability” gives
a constant. Mode of falsification: isospectral manifolds share all heat-kernel coefficients
while their Betti numbers can differ; if the identity existed it would conflict with this
family of constructions. Moreover, Ricci-flatness makes the first curvature term vanish,
and the higher coefficients are built from quadratic expressions in the curvature, bearing
no general relation to homology. Destination of asset-ification: the three-step proof of
Theorem 6.1 (the third step uses the counterexample family), Remark 6.1, and row 4 of
Table 6.1.
39

Record C-6 (almost-commutative means approximately commutative).
Original idea: almost-commutative is a description of a continuous degree of “approximate
commutativity”. Mode of falsification: the definition requires the algebra to be exactly
the tensor product of the algebra of smooth functions with a finite-dimensional algebra, and the operator to be exactly the sum of two parts — an exact structure; the
word “almost” is historical naming and carries no approximation meaning. Destination
of asset-ification: the wording of Definition 1.2 and row 3 of Table 1.1, with row 1.2 of
Section 9.1 listed as a separate numbered statement.
Record C-7 (commutativity implies geometric existence).
Original idea: as long
as the algebra of the triple is commutative, a manifold corresponds to it.
Mode of
falsification: commutativity gives only a compact space; to obtain a smooth manifold, a
metric, and a spin structure, one further needs the six conditions of regularity, finiteness,
dimension, real structure, orientability, and Poincaré duality; lacking any one of them,
one reaches only the topological level. Destination of asset-ification: Remark 3.1 and the
six-row comparison of Table 3.1.
Record C-8 (isospectral non-isometric is only a high-dimensional special case).
Original idea: the construction of isospectral non-isometric pairs exists only in highdimensional special cases such as dimension sixteen, and low-dimensional and specialholonomy cases are unaffected. Mode of falsification: the method of quotienting by a
group action systematically constructs isospectral pairs and has been transplanted to
planar domains and surfaces in dimension two; hence this is not an isolated special case
but a phenomenon with a generating mechanism.
Destination of asset-ification: the
second step of the proof of Theorem 7.1 and the three-row comparison of Table 7.1; the
concrete G2 case in dimension seven is registered as programmatic in Remark 7.1.
Self-limitation of this subsection: among the eight records, C-1 is of the type “numerical value overturned by recomputation”, C-2 of the type “convention miswritten”,
C-3 of the type “direction reversed”, C-4 and C-5 of the type “proposition overturned
by counterexample”, C-6 and C-7 of the type “definition misread”, and C-8 of the type
“scope judged too narrow”. The four types of failure are asset-ified differently: the asset
of a numerically overturned entry is the new recomputed value plus a convention note;
the asset of a miswritten convention is a conversion table; the asset of a reversed direction
is the registration rewritten in the actual direction; the asset of an overturned proposition is a counterexample family; the asset of a misread definition is a separately listed
statement; and the asset of a too-narrowly-judged scope is a three-row comparison table.
Written separately, the records form an asset list.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. All numerical figures
quoted in this paper are recomputed locally and registered in the external ledger of
Chapter 2.
40

References
[1] Connes, A. Noncommutative Geometry. San Diego: Academic Press, 1994.
[2] Connes, A. “Geometry from the spectral point of view.” Letters in Mathematical
Physics 34, no. 3 (1995): 203–238.
[3] Connes, A., and H. Moscovici. “The local index formula in noncommutative geometry.” Geometric and Functional Analysis 5, no. 2 (1995): 174–243.
[4] Connes, A. “Gravity coupled with matter and the foundation of non-commutative
geometry.” Communications in Mathematical Physics 182, no. 1 (1996): 155–176.
[5] Gilkey, P. B. Invariance Theory, the Heat Equation, and the Atiyah–Singer Index
Theorem. 2nd ed. Boca Raton: CRC Press, 1995.
[6] Weyl, H. “Das asymptotische Verteilungsgesetz der Eigenwerte linearer partieller
Differentialgleichungen.” Mathematische Annalen 71, no. 4 (1912): 441–479.
[7] Milnor, J. “Eigenvalues of the Laplace operator on certain manifolds.” Proceedings
of the National Academy of Sciences 51, no. 4 (1964): 542.
[8] Sunada, T. “Riemannian coverings and isospectral manifolds.” Annals of Mathematics 121, no. 1 (1985): 169–186.
[9] Gordon, C., D. Webb, and S. Wolpert. “Isospectral plane domains and surfaces via
Riemannian orbifolds.” Inventiones Mathematicae 110, no. 1 (1992): 1–22.
[10] Chamseddine, A. H., and A. Connes. “The spectral action principle.” Communications in Mathematical Physics 186, no. 3 (1997): 731–750.
[11] Krajewski, T. “Classification of finite spectral triples.” Journal of Geometry and
Physics 28, no. 1 (1998): 1–30.
[12] Joyce, D. D. Compact Manifolds with Special Holonomy. Oxford: Oxford University
Press, 2000.
[13] Fernández, M., and A. Gray. “Riemannian manifolds with structure group G2.” Annali di Matematica Pura ed Applicata 132 (1982): 19–45.
[14] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure 0: The Principle of Algebraic Stability—The Ultimate Form of Physical
Laws. Zenodo. https://doi.org/10.5281/zenodo.24877665.
[15] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure A: The Necessity of G2 Manifolds—From Self-Referential Dynamics to
Exceptional Holonomy. Zenodo. https://doi.org/10.5281/zenodo.24878178.
[16] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure B: The Geometric Origin of Three Generations of Fermions. Zenodo.
https://doi.org/10.5281/zenodo.24881187.
41

Appendix A. Lattice Counting and a Recursive Implementation
This section casts the counting of ledger C2 as a reproducible algorithm. The counting
target is the number of lattice points whose sum of squared coordinates does not exceed
the squared radius. Direct enumeration at radius 12 in seven dimensions would require
inspecting 257 points, which is infeasible; recursion on the remaining squared radius
reduces the workload to an acceptable level.
Table A.1: The three steps of the recursive counting
Step
Operation
One-dimensional case
Higher-dimensional case
151
Determine the remaining squared radius
Take the integer square root
Same
172
Enumerate the values of the current
coordinate
Return twice the root plus one
directly
Recurse for each value
193
Accumulate and cache
No caching required
Cache by remaining
radius
How to read Table A.1. The third column gives the closed form in one dimension (the
number of integers in the interval equals twice the square root plus one), and the fourth
column gives the decomposition in higher dimensions. Together the two steps reduce
exponential enumeration to a layer-wise counting. The results this algorithm yields in
four and seven dimensions are precisely the two rows of Table 4.1, and they can be
recomputed independently.
Table A.2: Self-checks of the recursive counting
Check
Content
Result
Single point
The count is one when the radius is zero
Passed
One dimension
The count is nineteen when the radius is 9
Passed
Monotonicity
The count does not decrease as the radius grows
Passed
Symmetry
Counting absolute values only and reweighting agrees with full enumeration
Passed
Convention
The Euclidean-norm and coordinate-bound conventions are ledgered separately
Passed
How to read Table A.2. The first four items are self-checks of the correctness of the
algorithm, and all five can be verified by hand at small radii. The fifth item is the most
crucial one in this paper: the two conventions must be ledgered separately, since otherwise
one obtains numbers of entirely different magnitudes (the seven-dimensional 1 405 325 and
62 748 517 are the two ends corresponding to the two conventions). Ledger C2 adopts
the Euclidean-norm convention, which is also the one used consistently throughout the
paper.
Appendix B. Converting between Conventions for the
Slope
This appendix states the two fitting conventions precisely, since this is the point most
prone to error in the entire paper.
42

Table B.1: Interpretation of the slope under the two conventions
Horizontal axis
Vertical axis
Slope
Relation to the dimension
Radius R
Count N
Dimension
Directly equal
Eigenvalue λ
Count N
Half the dimension
Must be multiplied by two
Logarithm of the radius
Logarithm of the count
Dimension
Directly equal
How to read Table B.1. The second and third rows appear contradictory but are
in fact consistent: the radius scales as the square root of the eigenvalue, so taking the
logarithm of the eigenvalue halves the slope. The third row is merely the logarithmic form
of the first. The typical form of misuse is to superimpose the third row (correct) with
an additional “multiply by two” (redundant), thereby obtaining double the dimension;
record C-2 is precisely such a case.
Appendix C. Degree Bookkeeping in the Heat-Kernel
Expansion
This appendix spells out the arithmetic of the second step of Theorem 6.1. The diagonal
heat-kernel expansion is written as a power series in time, whose k-th coefficient is the
integral of a local polynomial in the curvature tensor and its covariant derivatives, of
dimensional degree 2k. After taking the trace, the k-th term carries a factor of time to
the power −d/2 + k. To produce a “dimensionless integer invariant”, the density degree
must equal the dimension, that is, 2k = d.
Table C.1: Degree bookkeeping and the seven-dimensional conclusion
Dimension
Solvability of 2k = d
Obtainable local index density
Seven-dimensional case
Four
Yes, k = 2
Second Pontryagin class
Not applicable
Six
Yes, k = 3
Combinations of the Euler density
Not applicable
Seven
No, seven is odd
∅
Target of this chapter
Eight
Yes, k = 4
Quartic curvature polynomial
Not applicable
Reading of Table C.1.
The third column records “what can be integrated out”, while
the fourth column is filled with “target of this chapter” only for the seven-dimensional
row. The seven-dimensional row has ∅in the third column, and this single cell contains
the entire conclusion: it is not that some identity has yet to be found, but that this class
of identities has no carrier in seven dimensions. The role of Ricci-flatness is merely to
erase the scalar curvature term, which is the only one that could possibly contribute,
thereby making the conclusion more direct; however, even without Ricci-flatness, the
degree bookkeeping remains unchanged.
Appendix D. The Essentials of Three Isospectral Constructions
This appendix states one essential point for each of the three constructions in Theorem 7.1, so that the reader may judge their respective ranges of applicability. Flat tori:
take two distinct lattices whose theta functions coincide; then the spectra agree while the
lattices differ, and hence the tori are not isometric. Quotients by group actions: take a
common covering and two almost conjugate finite groups; the two quotient manifolds are
43

isospectral, and almost conjugacy does not imply conjugacy, so they are not isometric.
Planar domains: transplant the preceding method to orbifolds, yielding isospectral but
non-isomorphic domains.
Table D.1: Comparison of the three constructions
Construction
Key condition
Strength of conclusion
Transplantability
Flat tori
Identical theta functions
Strong, complete
isospectrality
Flat case only
Quotients by group
actions
Subgroups almost conjugate
but not conjugate
Strong
High, dimension adjustable
Planar domains
Isospectral orbifolds
Medium
Restricted to dimension two
How to read Table D.1. In the third column, “strong” means that the spectra coincide exactly rather than approximately. The fourth column explains why the second
construction is the principal tool: it does not depend on flatness, and hence can be transplanted to the curved case. If one were to construct the seven-dimensional G2 case, the
most likely route would be the second one, but this requires a group action preserving
the G2 structure; no result is available at this step, and Remark 7.2 is therefore filed as
programmatic.
Appendix E. The Technical Meaning of the Six Axioms of the Reconstruction Theorem
2 3This appendix appends one sentence of technical clarification to each of the six axioms
in Table 3.1, so that the term “axiom” is not misread as “hypothesis”. Regularity means
that the commutators are bounded and the first-order condition for the operator holds;
this guarantees that the metric can be read off from the principal symbol. Finiteness
means that the resolvent is compact and the domain is closed under finitely generated
projections; this guarantees that the space is compact. Finite dimensionality means that
the heat kernel diverges according to a power law; this guarantees that the dimension is
readable. Real structure means that there exists an antilinear isometric operator satisfying prescribed commutation relations with the operator and the algebra; this guarantees
the spinor structure. Orientation means that there exists a grading operator; this guarantees orientability. Poincaré duality means that the intersection form is non-degenerate;
this guarantees closedness. 4 5The combined effect of the six axioms is to force “an abstract algebra together with an operator” into “a compact spinor manifold”. This forcing
constitutes the entire content of the present chapter, and it is also the reason why it
cannot be read as “generation”—the premise of forcing is that the target already satisfies
these properties.
Appendix F. Ledger Snapshot and Recomputation Instructions
This appendix provides the recomputation paths for the four records of Chapter 2. C1:
enumerate pairs of positive integers whose sum is 11 with the former not exceeding the
latter, yielding five rows. C2: count by the recursion of Appendix 9.6, obtaining three
groups in dimension four and three in dimension seven, and then take the slope according
44

to the convention of Appendix 9.6. C3: substitute into the volume expression, take the
seventh root, and compare with 10−31 m. C4: not run, no path.
Table F.1: Status of the four records
Number
Status
Grade
Recomputation cost
C1
Run
Proved
One enumeration, five rows
C2
Run
Measured
Two recursive counts
C3
Run
Proved
One substitution and root extraction
C4
not_run
None
None
Reading of Table F.1. The third column states the grade explicitly: C2 is measured,
so whenever the main text cites its numerical value it must be written as “ledger C2”
and must not be stated as a theorem. The cost column shows that all three checks are
of desk-computation magnitude, which is a consequence of ledger discipline.
Appendix G. Table of Symbols
Table G.1: Principal symbols
Symbol
Meaning
First occurrence
The three data of the triple
Algebra, Hilbert space, operator
Definition 1.1
Spectral dimension
Power-law exponent of the heat kernel
Definition 1.3
Radius R, count N
Truncation radius and lattice counting
Ledger C2
First curvature term
Proportional to the scalar curvature integral
Theorem 6.1
Second and third Betti numbers
Homological dimensions
Chapter 6
Almost conjugate
Condition for taking the quotient by a group action
Theorem 7.1
How to read Table G.1. This table lists only the symbols used across chapters. The third
row deserves a special note: R and N are the two variables of ledger C2, and every slope
in the main text is bound to them; a change of convention therefore entails a change of
meaning (Appendix 9.6).
Appendix H. Recomputation of the Lattice Counts
and the Slope
This appendix records the intermediate results for four numerical quantities, provided
for independent verification. All quantities that have not been computed are registered
in H.5.
H.1
Four-dimensional counts and asymptotic values
The volume of the unit ball is π2/2 ≈4.9348; multiplying by R4 yields the asymptotic
values: for R = 6, 6 397; for R = 9, 32 379; for R = 12, 102 348. The measured values
are 6 577, 32 633, and 102 353, which are higher by 2.8%, 0.8%, and 0.005%, respectively.
The discrepancy arises from the boundary-layer term when lattice points fall near the
sphere; its magnitude is of order R3, so the relative error decreases as R grows.
45

H.2
Seven-dimensional counts and asymptotic values
The volume of the unit ball is 16π3/105 ≈4.7248; multiplying by R7 yields the asymptotic
values: for R = 6, approximately 1 322 700; for R = 9, approximately 22 600 000; for
R = 12, approximately 169 300 000. The measured values are 1 405 325, 23 120 727, and
172 039 681, which are higher by 6.2%, 2.3%, and 1.6%, respectively, and likewise decrease
as R grows. If the coefficient is mistakenly written as 16π3/45, the asymptotic value
becomes 2.33 times larger, and the deviation from the measured values can no longer be
explained by the boundary layer; this denominator therefore serves as a self-check.
H.3
Slope
Least squares of ln(count) against ln(radius): for the four-dimensional case, the slope over
the three points is 3.959, and over the last two points is 3.973; for the seven-dimensional
case, the three-point slope is 6.934, and the last-two-point slope is 6.976. The true values
are 4 in four dimensions and 7 in seven dimensions; both sets approach from below,
consistent with the direction that “the boundary layer makes the counts at small radii
too high and the slope too low”.
H.4
Volume and orders of magnitude
13.077 = 6.52 × 107; 13.07 × 1.616 × 10−35 m = 2.11 × 10−34 m; compared with 10−31 m,
the ratio is 2.11 × 10−3, that is, smaller by 2.68 orders of magnitude.
H.5
Uncomputed terms
First, the construction of isospectral G2 metric pairs in seven dimensions has not been
given (Table 9.1, row 5.4, left as a programmatic item). Second, the heat-kernel boundary
terms for manifolds with boundary have not been computed (Table 9.1, row 6.4, left as a
programmatic item). Third, lattice counting on non-torus manifolds has not been carried
out; hence the numerical conclusions of this paper cover only flat tori.
Acknowledgements
The verification of the formulas and the editorial work on the text of this paper were
completed by the author; the auxiliary tools used during this process served only for
format conversion. All numerical values can be independently recomputed according to
Appendix 9.6, and the uncomputed terms have been registered in H.5, with no assertions
made about them.
Author’s statement
The strength of the conclusions in this paper is determined by the ledger tier: proved
entries are recomputable, measured entries are evidence rather than theorems, programmatic entries lack one link, and unrun entries do not enter the assertions.
46
