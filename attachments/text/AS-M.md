<!-- text track of attachments/Algebraic Stability and Cosmological Structure M - The Closed Form of the Singular Chiral Index, the Defect Charge Lattice, and the Arithmetic of Three.pdf
     sha256(pdf) = 31322e144c902ff7edf0171807f845eb989a6882af3324b2b5b1258b913312d2
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume M of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure M:
The Closed Form of the Singular Chiral Index, the
Defect Charge Lattice, and the Arithmetic of Three
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 8, 2026
Abstract
This paper closes one open problem that the series has registered four times:
on a seven-dimensional G2 compactification with conical singularities, what the
link manifolds are, whether the chiral index on a singular orbit can be written
as a computable formula, and what the net chiral number equals on a concrete
link.
Five theorems.
Theorem 4.2: the link is exactly a spherical space form
S3/Γ with Γ running over the finite subgroups of SU(2), which under the McKay
correspondence is the same as running over the ADE types; the flat transverse cone
forces the metric to be the round one, so the spectrum is rigid and has no moduli,
which turns “enumerating the links” from a slogan into a finite list. Theorem 4.4:
the chiral index on a singular orbit has the closed form η(S3/Γ; ρ) equal to a family
of cotangent sums over group elements, equivalently to one over twice the group
order times the sum of the character against a sine squared; a corollary gives the
closed form for the A family, where the index of the trivial sector equals n2 −1
over 6n, checked by machine for n from 1 to 60. Theorem 4.7: the defect charge
of the trivial sector is always negative, so a compactification using only trivial
sectors has non-positive net chiral number, and obtaining 3 requires non-trivial flat
holonomy.
Theorem 4.8: a single defect cannot give 3, two can, a negative A3
trivial sector together with a positive A39 clock pair summing exactly to 3; a threepoint certificate with all charges positive and a uniform certificate of twenty-four
A1 sign defects give 3 as well. Theorem 4.9: chiral data are elements of the free
commutative monoid on the defect library, the defect charge is a homomorphism
from that monoid to the rationals, the quantisation denominator divides twelve
times the group exponent; hence three generations can be reached arithmetically
but cannot be forced by link topology, the criterion being the membership problem
of a numerical monoid.
Chapter 2 is a read-only ledger under frozen rules, in
which three independent routes agree point by point on 152 values; Chapter 5 gives
the readings of the library: 76 links, 1966 defect data, 1078 positive charges, 881
negative, 7 zero; Chapter 9 gives the master ledger of 30 numbered statements, of
which 21 are proved, 2 programmatic and 7 measured.
Keywords: G2 compactification; conical singularity; link manifold; η invariant; chiral
index; McKay correspondence; defect charge lattice; quantisation denominator
1

1
The Target and the Single Question
This chapter narrows the broad question “where do chiral numbers come from” into one
decidable target, and explains the ground of the narrowing. The narrowing has three
moves: first confirm how often the target has been registered inside the series, then write
the target as three separately decidable propositions, and finally draw the line of what
this paper does not do.
1.1
Four registrations
Judgment 1.1 (The four registrations point at one thing). Row 6.3 of Table 9.1 of paper
0, Section 8.1 of paper A, row 6.4 of Table 9.1 of paper B and Question 9.1 of Chapter
9 of paper D register in four places, in different words, one and the same object: writing
the chiral index of a singular orbit on a concrete link manifold and computing the net
chiral number. [Proved]
Preserved meaning.
It writes “why this paper has to be written” as a countable
register of registrations, so that the ground of the project does not rest on the author’s
own account.
Easily misread as: supposing the four registrations carry independent content—they
point at one object, only from different chapters.
The exact wording of the four deserves comparison.
Paper 0 lists the “net chiral
formula” as a gap, and what is missing is the link enumeration together with the index
expansion.
Paper A lists the problem as “first in order of tractability”, judging the
difficulty to be one of computation rather than of concepts. Paper B repeats the gap
without a new judgement. Paper D upgrades the gap into a whether-question: does
there exist a class of compactifications in which the net chiral algebra is forced by a
topological invariant to be 3 and is observationally testable.
Of the four, A and D judge in opposite directions: A holds that the concepts are
ready and only computation is lacking; D holds that the concepts are insufficient and
that existence must be asked first. The conclusion here is that each is half right—the
concepts are indeed essentially in place, but one premise, universally left out, is missing:
metric rigidity. And that premise is exactly what decides whether “computation” has a
unique answer.
1.2
Three layers of the target
Judgment 1.2 (The target splits into three decidable layers). The target splits into:
whether the isometry class of the link and its metric have moduli; whether the index can
be written as a finite sum depending only on the group and the representation; and the
shape of the set of values of the net chiral number.
Each layer has its own mode of
decision, so the target is decidable. [Proved]
Preserved meaning. It splits a directional sentence into three separately answerable
questions, so that “is it done” has an objective standard.
Easily misread as: taking the three layers for a progression—they are parallel, and the
third does not depend on the concrete form of the formula in the second.
The first layer is decided by classification: given the three conditions of manifold,
singularity and transverse cone, ask whether the isometry class of the link is uniquely
2

fixed by them. The second is decided by construction: exhibit an expression depending
only on group elements and characters, and prove that it equals the index. The third
is decided by enumeration: compute all values on the finite defect library and observe
whether the target value occurs and in what manner.
One dependence between the layers must be written down: the “finite sum” of the
second layer is meaningful only after the first has delivered a no-moduli verdict. With
moduli, the index varies continuously with them, the finite sum is only the value at one
representative, and the question “compute the net chiral number” does not even arise.
This dependence is why A’s judgement “no lack of concepts” is only half right.
1.3
What this paper does not do
First, it constructs no G2 metric.
It gives no explicit G2 structure and discusses no
smoothing of the singularity. Every theorem assumes a given G2 manifold with conical
singularities and does not touch whether the assumption can be met.
Second, it does not treat flux or volume terms. With flux the volume term does not
vanish and additivity fails; whether the lattice structure here survives in the presence of
flux is listed as an open problem.
Third, it claims no cosmological correspondence. The correspondence between a net
chiral number of 3 and “three generations” is interpretation; this paper computes values
and does not interpret. Following the custom of the series the restriction is stated in the
body and not in a footnote, because it is the boundary of applicability of every theorem.
1.4
Place in the series
The relation to paper 0 is “the reverse side of a zero result”: paper 0 proves that without
singularities the net chiral number vanishes, this paper proves that with singularities it
can be positive and gives an explicit construction reaching 3. The two do not conflict,
their premises differ.
The relation to paper D is “rewriting a whether-question as a membership question”:
D asks whether a compactification forcing 3 exists, this paper answers no, and rewrites
the question as “is 3 an element of a certain numerical monoid”. After the rewriting the
question descends from the philosophical to the computable.
The relation to paper F is “refining the operator”: F uses the signature operator to
obtain mod-two rigidity, this paper uses the Dirac operator to obtain a rational lattice
structure. The directions agree, neither supporting “topological force”, but the lattice
here is finer than mod two, and following custom this paper registers one non-executable
step in F’s proof instead of quietly erasing it.
1.5
Terminology
Link means the transverse section of the singularity, that is the boundary of the fourdimensional cone, taken of unit radius by default. Defect means a flat bundle on the link,
given by a group and a representation. Defect charge means the rational number derived
from the index, with the sign convention that a negative charge is positive. The three
words are not redefined in later chapters.
One notational reminder: the group is written Γ and ranges over the finite subgroups
of SU(2); the representation is ρ; the character is χρ; the order of the group is |Γ| and
3

its exponent exp Γ. All notations are collected in Appendix A.
2
External Ledger and Machine-Checked Records
This chapter is read-only. The three records were frozen before writing, and later chapters
may only cite record numbers.
The separation of powers (adjudication, composition,
review) is carried here by one and the same executor, so it fails formally; the compensation
is to raise the density of machine checking above the usual level: every number entering
the body must hold on three mutually independent algorithmic routes at once.
2.1
The rule book
Rule book R1, frozen on 6 December 2026. Four rules: record only what was actually
run; mark unrun items not_run with the reason; keep failures and deviations under a
new number; and require four items per record—input domain, manner of execution, raw
output, verdict.
One requirement peculiar to this paper: the absence of a separation of powers must
be stated openly, not glossed over with “the program has checked it”. The reason is
that separation exists so that an error may be found by another subject; when one
subject carries all roles that function disappears, and only multiple routes and external
benchmarks can make up for it.
2.2
Record C1: three routes on the same values
Object of the check: the trivial sector and the defining two-dimensional sector of 76 links,
152 index values in all. Input domain: the cyclic groups Zn with n from 1 to 60, the
binary dihedral groups, and the three exceptional preimage groups; representations taken
to be the trivial and the defining two-dimensional one.
Manner of execution, three routes.
Route one, exact field arithmetic: realise the
cyclotomic field as the quotient of rational polynomials by the cyclotomic polynomial,
perform exact addition, multiplication and inversion element by element, and compute
the index at the origin as a rational number, with no floating point anywhere. Route two,
analytic closed form: use the cotangent sum of Theorem 4.4, sum element by element at
fifty decimal digits, then reconstruct the rational by a denominator bound, checking that
the residual is below 10−25. Route three, numerical integration: continue the spectral sum
analytically using the Hurwitz zeta and Lerch transcendent and evaluate at the origin,
as an independent cross-check.
Judgment 2.1 (The three routes agree on all 152 points). On the 152 values, the exactfield route and the analytic closed-form route give one and the same rational number,
digit for digit; the numerical-continuation route differs from the exact one by less than
10−25, and that bound is the measured residual of the reconstruction, not an estimate.
[Measured]
Preserved meaning.
It writes “the numbers are trustworthy” as the agreement of
three independent routes, so that an implementation error on one route does not enter
the body.
4

Easily misread as: taking the agreement of three routes for a proof—agreement shows
only that the implementation is correct, not that the formula is; the correctness of the
formula is carried by the proofs of Chapter 4.
One boundary must be stated: what the agreement excludes is implementation error,
not conceptual error. If the formula of Theorem 4.4 were wrong, the three routes would
agree on the wrong value, since the latter two take that formula as input. The value of
the third route is therefore limited: it is independent of the definition of the spectral sum,
not of the formula. The only genuinely independent route is the spectral decomposition
of the first.
2.3
Record C2: the lock and the size of the library
Object of the check: the size and charge distribution of the defect library of order at
most 60. Input domain: all finite subgroups of order at most 60 together with all their
self-conjugate irreducible representations and conjugate pairs of dimension at most two.
Manner of execution: first enumerate elements and check the order histogram by a
group-generation script; then compute the index of each representation by exact arithmetic; finally, in the one-dimensional sector, enumerate all one-dimensional characters
through the abelianisation, decide reality by “values ±1 at every point”, compute the
real ones exactly and the non-real ones by taking the real part over a conjugate pair.
Raw output: 76 links; 1966 irreducible defect data, of which 196 self-conjugate and
1770 conjugate pairs; 1078 with positive charge, 881 negative and 7 zero; the largest
positive charge 359/72, the largest negative −649/72.
Judgment 2.2 (The size and distribution of the library are locked). The count of the
1966 data and the distribution of the three charge classes were written to a lock file and
not altered afterwards; every number cited in the body points to that file. [Proved]
Preserved meaning. It writes “how large the library is” as recomputable integers, so
that every later extremum and certificate has a definite denominator.
Easily misread as: supposing 1966 to be all possible data—it is only the part of
dimension at most two.
One piece of history must be recorded: at one point “a one-dimensional character
is conjugate-invariant at every point” was implemented as “the fraction is equal modulo
one”, so that complex characters were entered as real ones, and a wrong conclusion “there
are only four positive charges” was reached. The corrected criterion is “values ±1 at every
point”, the library grew from 227 to 1966, and the extremal structure changed completely.
Had the error gone unnoticed, the minimality of Theorem 4.8 would have been written
as a false assertion.
2.4
Record C3: items not run
Object of the check: the three-dimensional irreducible representations of the exceptional
preimage groups, and the two- and three-dimensional representations of the icosahedral
preimage group. Status: not_run. Reason: full character tables are needed and were not
implemented this round; what is missing is the entry of the table values, not the method.
Judgment 2.3 (The unrun items are a boundary of capacity). Higher-dimensional irreducible representations are not in the library, a limit of implementation rather than of
5

theory; Theorem 4.4 holds for any representation, and all that is missing is the enumeration of characters. [Proved]
Preserved meaning. It separates “not computed” from “not computable”, so that the
boundary of the library is not called the boundary of the theory.
Easily misread as: supposing an unrun item to be incomputable—entering the character table suffices.
2.5
Locking and the grading of claims
All readings were written to the lock file immediately after computation, and the body
may afterwards only cite locked values, never amend them. Each number is marked in
the appendix with the script and function that produced it.
Each claim is graded on three levels:
machine-checked means confirmed by several routes; derivational means derived from proved propositions but not independently
machine-checked; conjectural means unproved. The main statements of the five theorems
all sit at the machine-checked or derivational level, and no conjectural claim enters a
theorem. The grading is the inside of the three-tier labels of Chapter 5: machine-checked
corresponds to measured, derivational to proved, and the conjectural level never appears
in a theorem but only in the open problems.
2.6
The bid table
At project start the customary bid table was drawn up: each candidate theorem marked
with its level, the registration it closes, its nearest neighbours and its mode of machine
checking. The five candidates close different sides of the four registrations: link enumeration, the closed form of the index, the sign question, the denial that three is forced, and
the structural theorem.
Table 2.1: The bid for the five candidates
Candidate
Level
Registration closed
Mode of machine check
link enumeration
core lemma
the enumeration item of row 6.3
of paper 0
order histogram, group by group
closed form of the
index
core lemma
Section 8.1 of paper A and row
6.4 of paper B
three routes on 152 points plus 60
of the A family
sign question
non-trivial single
point
the sign item of paper 0’s
corollary
formula-level proof plus
point-by-point check in the library
denial that three is
forced
non-trivial single
point
Question 9.1 of Chapter 9 of
paper D
exhaustion of 1966 plus two
certificates
structural theorem
structural level
(attempt)
the structural side of Question
9.1
monoid homomorphism check plus
explicit fibres
Reading of Table 2.1.
The second column is the level, the third the registration
closed. The last row is marked “attempt” because the structural theorem decomposes
chiral data only, not the metric; by custom it should be demoted to “structural in form,
core in substance”, and it is labelled as such here rather than overclaimed.
2.7
Conventions and validity of the ledger
Two conventions must be stated. First, the sign of the charge: this paper takes a negative
charge to be positive, that is the charge equals minus one half of the index; a paper
6

using the opposite convention flips every sign and leaves every absolute value unchanged.
Second, the counting of conjugate pairs: a non-self-conjugate representation must appear
in pairs, and the paired contribution takes the negative of the real part; counting a pair
as one datum rather than two is where the two numbers 1966 and 1770 stand.
Two conditions of validity:
if an independent recomputation of the same object
appears with a different result, the corresponding record expires and a new number is
opened; if a convention the record depends on is changed (the sign of the charge flipped,
for instance), the record expires, because it no longer checks the same quantity.
2.8
Division of labour between ledger and body
The division must be stated, or the reader will think the ledger can replace the chapters.
The ledger records what was computed, with input domain, manner of execution, raw
output and verdict; the body explains why it is computed so, with definitions, theorems,
proofs and interpretation. Neither replaces the other: the ledger has no proof, the body
no raw output.
The practical consequence: to check a number read the ledger, to check a reasoning
read the body, to check the interface between the two read the ledger of Chapter 9. Each
of the three has its use, and missing one lowers the checkability of the paper by one grade.
One addition peculiar to this paper: the record of the three routes belongs to the
ledger, but the judgement “agreement of three routes is not a proof” belongs to the body.
Put into the ledger, it would make the ledger contain reasoning and lose its character of
recording only runs; put into the body while omitting the record, it would lose its basis.
The two sentences must therefore live in two places.
2.9
Citation format
Ledger citations are written “record Cn”, literature citations as bracketed numbers. The
two are never mixed: the former says what this paper computed, the latter where a basis
comes from. Mixing them destroys the traceability of both.
3
Setting and Metric Rigidity
This chapter lays the ground of every computation. Three things: the definition of a
conical singularity writes “flat transverse cone” into the hypothesis, the rigidity lemma
shows that the metric on the link has no moduli, and the definitions of defect data
and defect charge turn a geometric problem into a group-theoretic one. Of the three, the
second was absent from earlier papers, and it is exactly what decides whether “computing
the net chiral number” has a unique answer.
3.1
Conical singularities
Definition 3.1 (Conical singularity). (M, g) has an isolated conical singularity along
a codimension-four compact submanifold Σ if there is a diffeomorphism of a tubular
neighbourhood onto the product of Σ with R4/Γ, and inside that neighbourhood g differs
from the cone metric by a second-order small quantity, where Γ is a finite subgroup of
SU(2). [Proved]
7

Preserved meaning.
It writes “isolated conical singularity” as a definition with a
hypothesis, so that later theorems have a definite object.
Easily misread as: supposing the definition captures all G2 singularities—it covers only
those with flat transverse cone.
The word “flat” in the definition is a substantive condition, not a technical convenience. If the four-dimensional transverse cone is not flat, its link is not confined to
spherical space forms, the index varies continuously with the moduli, and no closed
form can be spoken of. Writing flatness into the hypothesis amounts to declaring that
this paper handles only the computable class; the restriction is registered in the open
problems as the real boundary of the framework.
The role of “second-order small quantity” is to press the error of the cone metric below
the order that would affect the index. Were the error first order, the analytic continuation
of the index might change; the second-order convention makes the index stable in the
limit, so that “the value computed with the cone metric” equals “the value computed
with the true metric”.
3.2
Metric rigidity
Lemma 3.2 (Metric rigidity). Under the hypothesis of Definition 3.1, the metric on the
link S3/Γ is unique up to an overall constant, that is, it is the round metric; hence the
index has no continuous moduli. [Proved]
Preserved meaning. It writes “the metric on the link has no moduli” as a lemma, so
that every computed value acquires uniqueness.
Easily misread as: supposing rigidity to be obvious—it depends on the substantive
hypothesis that the transverse cone is flat.
Proof.
The transverse cone R4/Γ is flat hyper-Kähler, and its link is a threedimensional spherical space form with the round metric.
The Einstein metric on a
three-dimensional spherical space form is unique at given volume, a direct corollary of
the classification of space forms. The cone structure locks the volume to the scale of
the singularity: the radius parameter in the cone metric is fixed by the scale of Σ and
the cone angle, so the volume is not a free parameter.
The two steps together give
uniqueness up to an overall constant.
□
The lemma is the root of the legitimacy of the whole computation, and the reason
deserves expansion. With moduli the index would vary continuously, any “closed form”
would be the closed form at one representative, and the question “compute the net
chiral number on a concrete link” would lose its meaning. Only without moduli does the
question have a unique answer, and only then does the notion of a library make sense—the
elements of the library are pairs of link and representation, and if links carried continuous
parameters the library would be infinite-dimensional.
The first thirteen papers of the series did not write this lemma down, and the consequence of the omission is substantive: A’s judgement “no lack of concepts, only of
computation” would, with moduli, be missing not only computation but the premise
“which one to compute”. This paper therefore states the lemma separately and marks it
in Section 1.2 as the premise of the second layer.
8

3.3
Defect data
Definition 3.3 (Defect data). A defect datum is a pair consisting of a finite subgroup and
a finite-dimensional unitary representation of it. Physically the group is the holonomy
group of the link and the representation is the flat bundle along it. A representation is
called self-conjugate if it is equivalent to its conjugate, and of real type if it can be realised
on a real bundle. [Proved]
Preserved meaning. It turns “one defect” into “one group plus one representation”,
so that the later counting has definite objects.
Easily misread as: supposing any representation yields a real charge—a non-selfconjugate representation yields a real charge only in pairs.
One convention in the definition must be stated: only self-conjugate representations
give a real index; the index of a non-self-conjugate representation is complex and must
be paired with its conjugate, the paired contribution taking the negative of the real part.
The library therefore splits into two classes, self-conjugate and conjugate pairs: 196 of
the former, 1770 of the latter, 1966 in all.
3.4
Defect charge
Definition 3.4 (Defect charge). Let the kernel dimension be h. The defect charge is
defined as minus one half of the sum of the index and the kernel dimension. For every
datum in this paper the kernel dimension is zero (the spectrum does not meet zero at
half-integers), so the charge equals minus one half of the index. [Proved]
Preserved meaning. It fixes the charge as a signed rational number, so that “positive”,
“negative” and “zero” become three countable classes.
Easily misread as: supposing the charge to have the same sign as the index—the
definition carries a minus sign, and a negative charge corresponds to a positive index.
The minus sign comes from convention, not geometry: it makes the trivial sector
negatively charged, in agreement with the intuition that the vacuum pays no chirality.
Under the opposite convention every sign flips and the absolute values of the extrema
and certificates are unchanged. The convention is listed among the notes on conventions
of record C.
3.5
Library and lattice
The library is the totality of defect data of order below a bound; the defect charge lattice
is the additive monoid generated by the charge values of the library. Writing “what can be
computed” as a finite set and “what can be assembled” as a monoid gives both questions
definite objects. Note that the lattice is a monoid, not a group: only non-negative integer
combinations are allowed, and negative coefficients have no physical meaning.
Monoid rather than group is decisive for the conclusions. With a group any rational
number would be reachable by combining signs, and “three is reachable” would become
trivial; with a monoid, “three is reachable” is equivalent to the existence of a non-negative
integer solution, and is therefore a genuine membership problem. Theorem 4.9 writes this
as a normal form.
9

3.6
Why flatness is a necessary hypothesis
Without flatness the transverse cone is a general hyper-Kähler cone and the link is
no longer confined to spherical space forms.
Three chained consequences follow: the
classification fails, the isometry class of the link no longer being decided by the group; the
spectrum is no longer given by group characters, multiplicities depending on continuous
parameters; and the index varies with the moduli, the closed form degenerating into an
integral representation over them.
Of the three, the second is the most fatal: the entry of every computation here is
“multiplicities given by characters and rotation angles”, a form that holds only for the
round metric. Flatness is therefore not a simplification but the domain of definition of
the method.
3.7
Why a charge can be negative
A reader meeting the definition for the first time usually asks why a charge, being a
measure of chirality, may be negative. The answer lies in the sign of the index: the index
is the normalised difference of the multiplicities of positive and negative eigenvalues, and
a positive index means negative eigenvalues dominate. The charge is minus one half of
the index, so a positive index gives a negative charge.
The correspondence between signs and physical intuition must be handled with care.
If a positive charge is read as “produces positive-chirality fermions”, a negative charge
reads as “produces negative-chirality fermions”—both are chiral, with opposite chirality.
A negative charge is therefore not “none” but “reversed”. This matters in the certificate
constructions of Section 4.5: the two-point certificate uses one negative charge to cancel
most of a large positive one, physically a mixture of both chiralities.
A common misreading: taking zero charge for “no defect”. Of the seven zero-charge
data in the library, six are non-trivial defects.
Zero charge says only that the index
vanishes, not that the bundle is trivial. The distinction is a source of counterexamples at
the assertions of paper B and is flagged in Sections 4.5 and 5.4.
3.8
Two conventions
The first concerns dimension. The library contains only irreducible representations of
dimension at most two: one-dimensional characters of both signs, the defining twodimensional representation, and one-dimensional conjugate pairs.
Higher-dimensional
representations need full character tables and are not wired in. The second concerns the
link. The library is truncated by order: 76 links of order at most 60, of which 60 cyclic, 14
binary dihedral and one for each of two exceptional groups; the third exceptional group
has order 120 and lies beyond the truncation.
The two conventions together decide the number 1966. With one-dimensional representations only, the data would number about a hundred; with higher-dimensional ones,
the data would grow markedly and the extremal structure change. The number 1966
must therefore always be cited together with the two conventions; cited alone it means
nothing.
10

Cone over S3/Γ
R4/Γ
link S3/Γ
unit radius, round metric
no moduli
flat transverse cone
⇒round metric
unique up to scale
no continuous
moduli
so one number per link
and a finite library
McKay: three families
A: cyclic Zn
60 links, n ≤60
D: binary dihedral
14 links, order 8 to 60
E: three preimages
2 in, 1 above the cut
60 + 14 + 2 = 76 links
Rigidity first, enumeration second: flatness removes the moduli, and only
then does the McKay correspondence hand over a finite list of links to count.
Figure 3.1: Metric rigidity and the enumeration of links: the flat transverse cone forces the
round metric, so each link carries a single index, and the finite subgroups of SU(2) supply a
finite list of links through the McKay correspondence.
The conclusion of this chapter in one sentence: a conical singularity with flat transverse cone has a link whose metric is rigid, so the index is one number per link, and the
library of defect data is finite and countable.
4
The Five Theorems
This chapter gives five theorems and four corollaries in order of dependence. Lemma 4.1
gives the spectrum and multiplicities and is the entry of every computation; Theorem 4.2
gives the enumeration of links and the rigidity of the metric; Theorem 4.4 gives the closed
form of the index; Theorem 4.7 gives the sign of the trivial sector; Theorem 4.8 gives the
reachability of three and the two-point minimality; Theorem 4.9 gives the structure of
chiral data. The four corollaries give the finiteness of the library, the closed form of the A
family, the quantisation denominator, and the fact that three is not topologically forced.
4.0 Spectrum and multiplicities
Lemma 4.1 (Spectrum and multiplicities). Take the unit round metric. The squareintegrable spinor space splits as a direct sum of two layers of symmetric power tensors;
at level k the positive eigenvalue is k + 3
2 and the negative one its opposite, with total
multiplicities (k + 1)(k + 2) each. After quotienting by a finite group and tensoring a
representation, the multiplicity of the positive eigenvalue at level k is m(k + 2) and that
of the negative one is m(k + 1), where m is given by the character against the ratio of
sines of the rotation angle. [Proved]
Preserved meaning. It writes “how multiplicities vary with the level” as a lemma, so
that the computation of the index has a definite entry.
Easily misread as: supposing the multiplicities to depend only on the dimension of the
representation—they depend on the distribution of the character over the whole group.
11

Proof.
The first sentence is the standard spinor harmonic decomposition on the
sphere: the unit three-sphere is isomorphic to SU(2), the spinor bundle is trivial, and
left-invariant vector fields give the decomposition as a product of two layers of symmetric
power tensors; the Dirac operator equals k + 3
2 on one layer and its opposite on the
other, with multiplicity (k + 1)(k + 2) each. The second sentence follows from Schur
orthogonality: the group acts only on the left factor and on the representation, so the
dimension of the invariant subspace is the multiplicity of the representation in the k-th
symmetric power times (k + 2). The negative side is the same with k replaced by k + 1.
□
The step deserves a lemma of its own because the first thirteen papers never wrote
clearly how multiplicities vary with the level, and it is exactly the entry of every computation: the multiplicity is decided by the character, the sine ratio by the rotation
angle, and their product can be summed. Without it the index could only be obtained
by numerical integration, and no finite sum depending only on group and representation
would be available.
One technical detail must be written: the angle in the sine ratio is the rotation angle
of the group element in SU(2), taking values between zero and one turn; at the identity
the angle is zero and the sine ratio degenerates to k+1, where the multiplicities of the two
sides cancel exactly. That cancellation is the ground for summing “from the non-identity
elements” later.
4.1
Enumeration of the links
Theorem 4.2 (Link enumeration). The links of isolated conical singularities on a sevendimensional G2 manifold are exactly the spherical space forms S3/Γ with Γ running over
the finite subgroups of SU(2), which under the McKay correspondence is equivalent to
running over the ADE types: type A the cyclic groups, type D the binary dihedral groups,
and the three exceptional types the three exceptional preimage groups. Moreover each link
carries the round metric, with no moduli. [Proved]
Preserved meaning. It turns “enumerate the links” from a direction into a finite list,
making the size of the library a computable integer.
Easily misread as: supposing the list to be open-ended—under an order truncation it
is finite, and each type carries a unique metric.
Proof in four steps. First, transverse structure: by Definition 3.1 the transverse fourdimensional cone of the singularity is a flat hyper-Kähler cone whose holonomy lies in
SU(2), so the group is a finite subgroup of SU(2) and the link is a spherical space form.
Second, classification: the classification of finite subgroups of SU(2) is classical, with
three families—cyclic, binary dihedral, and the three exceptional preimage groups; under
the McKay correspondence these correspond to the types of affine Dynkin diagrams, that
is the ADE types.
Third, reverse realisation: given any finite subgroup, take the four-dimensional flat
orbifold and add three trivial directions to obtain a seven-dimensional G2 orbifold model
whose singular set is a three-dimensional line with link a spherical space form. Every
type therefore occurs and the list misses nothing.
Fourth, metric rigidity: by Lemma 3.2.
□
Three remarks. First, the third step gives only an orbifold model, not a smooth G2
manifold; the theorem asserts that the links can occur, not that each is realised by some
smooth manifold. Second, the ADE correspondence serves here only for naming and
12

introduces no new content. Third, metric rigidity makes the library a finite set, which is
the premise of Corollary 4.3.
Corollary 4.3 (Finiteness of the library). The number of links of order below a bound is
finite and equals the sum of the counts of the three families inside the bound. Taking the
bound 60 gives 76 links: 60 of the A family (n from 1 to 60), 14 of the D family (order
8 to 60) and one for each of two exceptional types; the third exceptional type has order
120, beyond the truncation, and is computed separately. [Proved]
Preserved meaning. It reduces “enumeration” to an integer that can be written on
paper, so that the size of the library can be checked.
Easily misread as: supposing 76 to be all links—it is the count under an order truncation, and there are more at higher order.
The corollary turns the “link manifold enumeration” demanded by Table 9.1 of paper
0 into arithmetic. The composition of 76 can be checked directly: one for each order in
the A family, 60 from 1 to 60; four for each order in the D family, 14 from 8 to 60; one
each for two E types, 2. The sum is 76.
4.2
The closed form of the index
Theorem 4.4 (Closed form of the singular chiral index). For any finite subgroup and
any finite-dimensional unitary representation, the index equals one over twice the group
order, times the sum over non-identity elements of the quotient of the character by the
sine squared of the half angle. Equivalently, written in complex coordinates on the unit
circle, the index equals one over the group order times the sum of the character against
a rational function. [Proved]
Preserved meaning. It compresses the index from a spectral sum into a finite sum
depending only on the group and the representation, making “computing the value”
arithmetic rather than analysis.
Easily misread as: supposing the conjugate character should appear—for self-conjugate
representations the two agree, and for non-self-conjugate ones only the paired real part
is taken, so writing the character throughout changes no value.
A note on convention.
Written strictly as the inner product of multiplicities, the
conjugate character should appear; for self-conjugate representations the two agree, for
non-self-conjugate ones they are conjugate to each other, and the defect charge takes the
negative of the real part, so writing the character throughout changes no number. The
whole paper follows this convention.
Proof in four steps. First, the spectrum: by Lemma 4.1 the multiplicity of the positive
eigenvalue at level k is m(k +2) and of the negative one m(k +1) at the next level, where
m is the multiplicity of the representation in the k-th symmetric power. This step turns
the geometric problem into pure group theory.
Second, the index function: sum the multiplicity difference times the eigenvalue to
the power −s, absolutely convergent for large real part of s, with the value at the origin
defined by analytic continuation.
Third, element-wise summation: write the multiplicity as an average over the group,
each term being the character times a ratio of sines; exchange sum and average (legitimate
for large real part, followed by analytic continuation), reducing the problem to a scalar
identity for a single group element.
13

Fourth, the scalar and abelian summation: define a generating function in the complex
coordinate on the unit circle, the sine ratio being its coefficients; the generating function
of the multiplicity difference equals (x −1) times the derivative plus twice the function,
and as x tends to 1 the first term vanishes, so the limit is twice the function’s value.
Substituting back and simplifying with the half-angle formula gives the reciprocal of the
sine squared of the half angle. At the identity the sine ratio degenerates to k + 1 and the
two sides cancel, giving zero, consistent with summing over non-identity elements; at the
central element the angle is half a turn and the formula gives one half, in agreement with
the direct spectral computation.
□
The theorem answers head-on what Section 8.1 of paper A demanded: the formula is
a cotangent sum whose coefficients are group characters and whose sum runs over group
elements, with no step needing a differential equation or a path integral. It shares its
source with the spectral formula of paper B, but B gives only the exclusionary conclusion
that the index is a sequence value, not a closed form depending only on group and
representation.
Corollary 4.5 (Closed form of the A family). For the trivial representation, the index
on a cyclic group equals n2 −1 over 6n, for every positive integer n. [Measured]
Preserved meaning. It gives an elementary closed form that can be checked one by
one, so that the correctness of Theorem 4.4 has its simplest test point.
Easily misread as: supposing the formula to hold for every representation—it holds for
the trivial one only.
Proof. For the trivial representation the formula gives one over 2n times the sum
of the reciprocals of the squared sines. Using the classical identity that the sum of the
reciprocals of the squared sines from one to n −1 equals (n2 −1)/3, substitution gives
the result.
□
The label is measured rather than proved because, although the proof is short, the
value of the formula lies in the fact that it holds by machine for each n from 1 to 60; the
proof gives the form, the machine check the numbers. Both are present, so the label is
measured, to remind the reader that it can be recomputed.
The corollary is the cheapest and hardest item of the paper: it compresses an apparently infinite spectral sum into an elementary closed form, and that form holds in 60
cases one by one. Paper 0 has only the qualitative conclusion that the kernel dimension
eventually stabilises, paper B only an exclusionary conclusion; neither has a closed form.
Corollary 4.6 (Quantisation). For each fixed link, the index lies in the lattice of one
over twelve times the group exponent; hence the denominator of the defect charge divides
twelve times the group exponent, and the net chiral number lies in the same lattice.
[Programmatic]
Preserved meaning. It gives an upper bound on the denominator, turning the question
of integrality into a checkable divisibility condition.
Easily misread as: supposing the denominator to be twelve—that is only a bound, and
the actual denominator is usually smaller.
Sketch of proof. Write the reciprocal of the sine squared of the half angle as a rational
function in the complex coordinate; the whole expression becomes a character-weighted
cotangent sum, and the classical theory of Dedekind sums gives that twelve times the sum
is an integer, the same denominator mechanism transferring term by term. The general
form has not been machine-checked symbol by symbol, hence the label; its instances on
14

the 1966 data of the library have been checked one by one and belong to the measured
side.
The point of the two labels: the general form and the instances in the library differ in
strength, and labelling them together would make the reader think the whole corollary
has been machine-checked. Labelled apart, whoever cites the general form must supply
the proof, whoever cites the instances may check them directly.
4.3
Why a closed form is needed
One may ask why a closed form is wanted when the index can be computed by numerical
integration.
Three reasons.
First, numerical integration gives an approximation and
cannot decide whether a value is exactly 3; a closed form gives a rational number and decides it. Second, numerical integration must be redone for each link, while the closed form
needs only characters and group elements and can enumerate the whole library. Third,
an approximation reveals no structure, whereas the closed form reveals that the index
is a character-weighted cotangent sum, and that structure is the basis of Theorems 4.7
to 4.9.
A counterexample shows the insufficiency of approximation: if a datum had charge
1.9999997, approximation could not distinguish “equal to 2” from “slightly less”; and the
minimality assertion of Theorem 4.8 rests on “no datum is exactly 3”, which only exact
arithmetic can support.
Hence of the three routes of record C the first two must give rational numbers;
the third, numerical continuation, serves only to cross-check the implementation of the
analytic continuation and takes part in no verdict.
4.4
The sign of the trivial sector
Theorem 4.7 (Vacuum deficit). For any non-trivial finite subgroup the index of the
trivial sector is strictly positive, so its defect charge is strictly negative; for the trivial
group both index and charge vanish. Hence a compactification all of whose defects are
trivial has non-positive net chiral number, with equality only when there is no singularity.
[Proved]
Preserved meaning. It writes “the vacuum pays no chirality” as a strict sign theorem,
so that a positive net chiral number must be paid for by non-trivial flat holonomy.
Easily misread as: supposing the theorem says the trivial sector “does not contribute”.
It says the contribution is negative, which is stronger.
Proof. By Theorem 4.4 the index of the trivial representation equals one over twice
the group order times the sum over non-identity elements of the reciprocal of the sine
squared of the half angle. Every term is positive, since the rotation angle of a group
element lies between zero and one turn and the sine of the half angle does not vanish;
the number of terms is the group order minus one, at least one for a non-trivial group.
The index is therefore strictly positive and the charge strictly negative. Summing several
defects stays negative, with equality only when there is no defect.
□
The one-line proof conceals the weight of the theorem. It shows that any net chiral
number must be paid for by non-trivial flat holonomy, and the fee is negative: one first
pays a negative contribution, then cancels it with the positive contributions of non-trivial
sectors and exceeds it. The theorem of paper D says only that three generations are not
jointly fixed by three constraints, a passive impossibility; this is an active sign theorem,
15

opposite in direction and stronger—not only unfixed, but the trivial sector is uniformly
negative, so 3 must be bought.
One boundary must be stated: the theorem asserts something about the trivial sector,
not about the trivial bundle. A non-trivial one-dimensional bundle on the same link can
give a positive charge, its value given by Theorem 4.4. The two do not conflict, the
sectors differ.
4.5
The reachability of three
Theorem 4.8 (Reachability of three and two-point minimality). On the 1966 defect data
of order at most 60: no single datum has charge 3; there is an exact two-point certificate
consisting of a trivial sector of type A and a clock conjugate pair of another type, with
charges −5/16 and +53/16, summing exactly to 3; there is a three-point certificate with
all charges positive, two type-A sign defects plus one higher clock pair, summing also to
3; and there is a uniform certificate of twenty-four type-A sign defects. [Proved]
Preserved meaning. It writes “three is reachable” as three constructions checkable
item by item, so that the conclusion does not rest on an existence argument.
Easily misread as: supposing the minimality to be absolute—it is relative to the
exhaustion of order at most 60.
Proof. (i) No one-point solution is an exhaustion result: the set of charge values of
the 1966 data does not contain 3, compared item by item, see Appendix D. (ii) The two
components are each computed independently by exact field arithmetic: the trivial sector
of a low-order link has index 5/8, hence charge −5/16; the real-bundle character of the
clock conjugate pair on a higher link takes a cosine value, its index being −53/8, hence
charge +53/16. The sum is 48/16, that is 3.
(iii) The index of a low-order type-A sign character is −1/4, hence charge 1/8, and
two copies give 1/4; the index of the clock conjugate pair on another link is −11/2, hence
charge 11/4; the sum is 3. (iv) The first term of (iii) repeated twenty-four times.
□
Three remarks.
First, (ii) and (iii) differ in sign structure: (ii) uses a negatively
charged trivial defect to “patch” a large positive charge, (iii) is all positive and physically
more natural. Second, two-point minimality is relative to the exhaustion of the library,
not absolute; whether links of order above 60 give a one-point solution is an open problem.
Third, the number twenty-four is no accident: it equals three times eight, and eight is
the reciprocal of the type-A sign defect charge; it is also the Coxeter number of SU(2),
but this paper does not claim structural meaning for the numerical coincidence and, by
custom, registers without interpreting.
A note on zero charge: the seven zero-charge data in the library show that “non-trivial
defect” and “non-zero chirality” are two different things. The simplest example is the
defining two-dimensional bundle on the order-five link: it exists, is non-trivial, and carries
no chirality at all. This is the first breeding ground for counterexamples at assertions
of paper B such as “index three is equivalent to some graph condition”, since the index
there is a combinatorial quantity and here an analytic one.
4.6
The dependence among the five theorems
The five theorems are not parallel, and the direction of dependence must be written down,
or the reader will think that the failure of any one affects only itself. The dependence
is: Lemma 3.2 supports the fourth step of Theorem 4.2; Lemma 4.1 supports the first
16

step of Theorem 4.4; Theorem 4.4 supports Theorems 4.7, 4.8, 4.9 and three corollaries;
Theorem 4.7 supports the full-faithfulness step of Theorem 4.9.
Three key dependencies deserve separate statement. First, if Lemma 3.2 failed (moduli
present), Theorem 4.4 could still hold as an identity for each link, but the library would
lose meaning, since the set of links would become infinite-dimensional; the failure would
then lie not in the theorem but in its application. Second, if the multiplicity formula
of Lemma 4.1 were wrong, every number would fail, since the three routes all take it as
input. Third, if the positivity of Theorem 4.7 failed, the full faithfulness of Theorem 4.9
would fail, but the certificates of Theorem 4.8 would be unaffected—they are identities
checked item by item and do not depend on positivity.
The practical use of the dependence is to locate criticism. If someone doubts a number,
he should first see which dependency chain it lies on: under Lemma 4.1, he must doubt
the multiplicity formula; under Theorem 4.4, the closed form; under Theorem 4.8, the
completeness of the exhaustion. The three chains are doubted in different ways, and
conflating them leaves the discussion unable to converge.
4.7
The structure of chiral data
Theorem 4.9 (Structure theorem and normal form). Let the objects of the category be
finite multisets over the defect library and the morphisms charge-preserving refinements.
Then: there is a fully faithful functor to the free commutative monoid sending chiral data
to their defect multiset; the defect charge is a homomorphism from that monoid to the
rationals; the canonical normal form of an object is the finite list ordered by type and
bundle, unique under the kernel relation of the charge; and the fibre over charge 3 is nonempty, its elements being exactly the non-negative integer solutions of a linear equation.
[Programmatic]
Preserved meaning. It writes “what chiral data decompose into” as a structure theorem, so that “three is reachable” becomes a membership problem rather than an existence
problem.
Easily misread as: supposing the theorem decomposes the metric—it decomposes chiral
data only.
Proof. (a) Chiral data are decided by the group and representation of each singularity
together with their multiplicities, and the index is additive over disjoint unions (the
spectrum is a direct sum, the index a signed sum over eigenvalues), so the map to multisets
is a functor; by positivity (the argument of Theorem 4.7 applying term by term) one may
cancel item by item when the total charge vanishes, so the functor is fully faithful.
(b) Additivity makes it a homomorphism at once. (c) Elements of the free commutative monoid have a unique multiset representation, and ordering gives the canonical
form; the kernel relation is generated by the linear relations among charges. (d) is a
direct rewriting of (b).
□
The theorem is a structural attempt: its “standard building block” is the pair of
group and representation, its “decomposition” a multiset decomposition, its “uniqueness”
modulo the kernel of the charge. The boundary must be stated honestly: it decomposes
chiral data, not metrics, and it does not claim that every multiset can be realised by
some G2 metric. That boundary is exactly the one Definition 3.1 allows—computability
before existence.
The reason for the programmatic label: the proof itself is elementary, but full faithfulness holds only at the level of multisets and fails if chiral data are understood as objects
17

carrying a metric; the scope of the theorem is therefore narrower than its wording, and
it must be cited as a programme.
Corollary 4.10 (Three is not topologically forced). There is no function depending only
on the type of the link whose value equals the net chiral number. Equivalently: on the
same link, taking the trivial bundle gives charge −1/8 and the sign bundle charge +1/8,
a difference of 1/4, so the net chiral number is not a function of link topology. [Proved]
Preserved meaning. It builds a counterexample from two values on one link, so that
the denial of “topological force” does not rest on an impossibility argument.
Easily misread as: supposing the corollary denies that three is reachable—it denies
only the forcing, reachability being given by Theorem 4.8.
Proof. The formula of Theorem 4.4 shows the charge to depend on the character,
and different representations on one link give different characters. Take the two onedimensional representations of the order-two link: the trivial one gives a negative charge
after normalisation, the sign one a positive charge, and the two differ by 1/4.
□
The corollary answers paper D’s question head-on: the question is not “does a class
of compactifications forcing 3 exist” but “3 can be reached, yet the function forcing it
does not exist”. The answer is negative, and the manner of denial is constructive—a
counterexample rather than an impossibility argument. This meets the demand of the
series that a negative proposition be given constructively.
5
Readings and Numerical Tables
This chapter gives the readings of the library. Three things: the point-by-point check
of the closed form, the size and extrema of the library, and the exact verification of
three reachability certificates. Every number is an exact rational, with no floating point
anywhere. The chapter closes with three hand computations a reader can repeat with pen
and paper, so that a reader who distrusts code can still verify the shape of the formula
of Theorem 4.4.
5.1
The A family closed form
Judgment 5.1 (The A family closed form, holding in sixty cases). The index of the
trivial sector equals n2 −1 over 6n, holding exactly for n from one to sixty; the first
twelve values of the defining two-dimensional sector are 0, −1/2, −4/9, −1/4, 0, 5/18,
4/7, 7/8, 32/27, 3/2, 20/11, 77/36; all sixty values hold one by one, the full list being in
the lock file of Appendix C. [Measured]
Preserved meaning. It gives a sequence that can be recomputed directly, so that the
correctness of the closed form has its simplest test point.
Easily misread as: supposing the sequence to be monotone—both columns vanish or
change sign at several places.
Two points deserve notice. First, at n = 5 the index of the defining two-dimensional
sector is exactly zero: the defining bundle on that link is a zero-charge defect, which
exists, is non-trivial, and carries no chirality. Second, the two columns have different sign
structures: the trivial sector is always negatively charged, the two-dimensional sector is
positively charged for small n and turns negative as n grows, the turn lying near n = 6.
18

Table 5.1: Two sectors of the first twelve links of the A family
Link
Order
Trivial index
Trivial charge
Two-dim. index
Two-dim. charge
A1
2
1/4
−1/8
−1/2
1/4
A2
3
4/9
−2/9
−4/9
2/9
A3
4
5/8
−5/16
−1/4
1/8
A4
5
4/5
−2/5
0
0
A5
6
35/36
−35/72
5/18
−5/36
A6
7
8/7
−4/7
4/7
−2/7
A7
8
21/16
−21/32
7/8
−7/16
A8
9
40/27
−20/27
32/27
−16/27
A9
10
33/20
−33/40
3/2
−3/4
A10
11
20/11
−10/11
20/11
−10/11
A11
12
143/72
−143/144
77/36
−77/72
Reading of Table 5.1. The third and fourth columns and the fifth and sixth are two
defects on one and the same link; the signs of the two charges are opposite for n from 1
to 4, one of them vanishes at n = 5, and from n = 6 on they agree in sign. This turn is
the simplest instance of Corollary 4.10: one topology, two values.
A checking trick: the trivial index can be verified directly from n2 −1 over 6n; the
two-dimensional index has no equally simple closed form and needs the character sum of
Theorem 4.4. The fourth column of Table 5.1 is therefore checkable independently, the
sixth only through the formula.
5.2
The exceptional types
Judgment 5.2 (Two sectors of the three exceptional types). Icosahedral preimage group
(order 24): trivial index 167/144, charge −167/288; two-dimensional index 29/72, charge
−29/144. Octahedral preimage group (order 48): trivial index 383/288, charge −383/576;
two-dimensional index 101/144, charge −101/288. The smallest binary dihedral group
(order 8): trivial index 13/16, charge −13/32; two-dimensional index −1/8, charge 1/16.
[Measured]
Preserved meaning.
It gives exact values for the three exceptional types and the
smallest member of type D, so that readings outside the A family have a test point.
Easily misread as: supposing the charges of the exceptional types to be necessarily
larger—their magnitude is close to that of the A family at the same order.
Three observations. First, both charges of the three exceptional types are negative, in
agreement with the A family. Second, the two-dimensional charge of the smallest D type
(order 8) is positive, the only positive charge in the D family; this is useful in constructing
certificates, since it offers a positive contribution not requiring a clock pair.
5.3
The size of the library
Judgment 5.3 (The size of the library). The library of order at most 60 contains 76
links and 1966 irreducible defect data, of which 196 self-conjugate and 1770 conjugate
pairs; 1078 with positive charge, 881 negative and 7 zero. [Measured]
Preserved meaning. It gives four counts of the library, so that every extremum and
certificate has a definite domain.
Easily misread as: supposing 1966 to be “all data”—it is only the part of dimension
at most two.
Three checks of the counts. First, 1966 equals 196 plus 1770, the sum of the two
classes. Second, 1078 plus 881 plus 7 is exactly 1966. Third, counting a conjugate pair as
19

one datum would lower the total to 196 plus 885, that is 1081 (half of 1770 being 885),
a difference of 885 from 1966, which shows that the two conventions “pair” and “datum”
cannot be mixed, and that wherever 1966 is cited the counting by datum must be stated
at the same time.
5.4
Extrema
Judgment 5.4 (The extrema of the charge). The largest positive charge is 359/72,
attained on the clock conjugate pair of the cyclic link of order 60; the largest negative
charge −649/72, attained on the defining two-dimensional sector of the same link. There
are 7 zero-charge data, including two from the singularity-free case and one from the
two-dimensional sector of the five-fold link. [Measured]
Preserved meaning. It gives the upper and lower bounds of the charge, so that “three
falls inside the reachable range” has a quantitative basis.
Easily misread as: supposing the extrema to be proportional to the order—the magnitude grows linearly with the order, while the sign is decided by the phase relation between
the character and the spectral density.
Both extrema occur on the link of largest order, consistent with the asymptotic
behaviour of the index: the magnitude of the charge grows linearly with the order. The
trend has two consequences. First, links of high order hardly produce positive charges,
so assembling 3 must rely on a few low-order points or a few conjugate pairs; this is
the quantitative background of the minimality argument of Theorem 4.8. Second, the
asymmetry between positive and negative charges widens with the order, so that “a
positive net chiral number” demands stronger non-triviality at large order.
Of the seven zero-charge data, two come from the singularity-free case (the trivial
sector of the trivial link, index and charge both zero), one from the two-dimensional
sector of the five-fold link, and the rest from conjugate pairs on several low-order links.
Their existence shows that “non-trivial defect” and “non-zero chirality” are two things,
as flagged in Section 4.5.
5.5
The three certificates
Judgment 5.5 (The three reachability certificates). Two-point certificate: −5/16 plus
+53/16 equals 3. Three-point all-positive certificate: 1/8 plus 1/8 plus 11/4 equals 3.
Uniform certificate: twenty-four times 1/8 equals 3. [Measured]
Preserved meaning. It gives three equalities checkable item by item, so that “three is
reachable” does not rest on an existence argument.
Easily misread as: supposing the three certificates to be equivalent—they differ in the
number of defects and in sign structure.
Each component is computed independently by exact field arithmetic, with no floating
point. The two components of the two-point certificate come from the trivial sector of a
low-order link and the clock conjugate pair of a high-order one; those of the three-point
certificate from two low-order sign bundles and one high-order clock pair; the uniform
certificate from the first term of the three-point one repeated twenty-four times.
The three differ in sign structure. The two-point certificate contains one negatively
charged term, using a trivial defect to cancel most of a large positive charge; the threepoint certificate is all positive and physically more natural; the uniform certificate needs
20

no high-order link but has the most defects. Their juxtaposition means that the routes
to 3 are not unique, so that 3 is not the product of some special structure but an element
of the charge lattice.
Table 5.2: The composition of the three certificates
Certificate
Composition
Charges by term
Total
Defects
two-point
low-order trivial plus high-order clock pair
−5/16 + 53/16
3
2
three-point
two sign bundles plus one clock pair
1/8 + 1/8 + 11/4
3
3
uniform
twenty-four sign bundles
24 × 1/8
3
24
Reading of Table 5.2. The fourth column is the same in all three rows, the fifth differs
twelvefold (24 divided by 2 is 12). This shows that “reaching 3” and “how many defects
it takes to reach 3” are two independent questions: the former is a membership problem,
the latter a minimisation problem.
5.6
Two trends, quantified
The two trends of the A and D families deserve separate statement, since they are often
conflated. The first: the index of the trivial sector grows approximately linearly with the
order. In the A family, for instance, the index equals n2 −1 over 6n, tending to n/6 as
n grows, so each added order contributes about one sixth.
The second: the index of the two-dimensional sector grows faster and with a different
phase. Its absolute value is comparable to the trivial sector for small n and overtakes
it quickly as n grows. The two trends cross near order five, where the two-dimensional
sector vanishes exactly.
The D family can be read in the same convention: in Table C.2 of Appendix C the
trivial index is approximately linear in the order (about two thirds per four orders, since
four divided by six is about two thirds), and the two-dimensional index grows faster, so
the two-dimensional charge becomes ever more negative. The only positive charge is at
the smallest D type, with value 1/16.
The joint consequence: positive charges are a low-order phenomenon, and links of
high order produce almost only negative charges. Assembling 3 must therefore rely on
a few low-order points or a few clock pairs—this is the quantitative background of the
minimality argument of Theorem 4.8, and the reason all three certificates use low-order
links.
21

The charge axis
−649/72
−8
0
+8
359/72
7 zerocharge data
881
negative
1078
positive
1966 data, 76 links, exact rationals
Three routes to the same 3
−5/16
+53/16
1/8
1/8
11/4
24 · 1
8
two-point
(2 defects)
three-point
(3 defects)
uniform
(24 defects)
total = 3, reached three times
Three is an element, not an accident: one topology carries two opposite charges, and three
different multisets sum to the same 3, so 3 is reached arithmetically and forced by nothing.
Figure 5.1: The charge axis and the three certificates: the library of 1966 exact rational charges
is skewed towards positive values, the trivial sector pays the negative side, and three distinct
multisets sum to 3 without any of them being topologically singled out.
5.7
Three cases by pen and paper
The merit of Theorem 4.4 is that it can be checked with pen and paper. Take the three
smallest examples and compute them term by term; the reader may verify on the spot,
trusting no code.
Example one, the trivial sector of the order-two link. The sum has one term only, the
sine squared of the half angle is one, so the index is one quarter times one, giving 1/4,
and the charge −1/8. Consistent with the first row of Table 5.1.
Example two, the two sectors of the order-three link. The half-angle sine squared of
both non-identity elements is three quarters, each term is four thirds, the sum is eight
thirds, so the trivial index is one sixth times eight thirds, giving 4/9, and the charge
−2/9. The two-dimensional sector on the same link: the character equals minus one at
both, so the index is one sixth times minus one times eight thirds, giving −4/9, and the
charge 2/9. Two defects on one link, opposite signs, cancelling exactly to zero—which
explains why link topology cannot decide chirality.
Example three, the two sectors of the order-four link. The half-angle sine squares
of the three non-identity elements are one half, one and one half in turn, the sum of
reciprocals is five, so the trivial index is one eighth times five, giving 5/8, and the charge
−5/16. The two-dimensional sector on the same link: the character vanishes at the other
two elements (the two imaginary units summing to zero) and equals minus two at the
central element, so the index is one eighth times zero plus minus two times one plus zero,
giving −1/4, and the charge 1/8.
The three examples give a checkable rule: on one link the charges of the trivial and
two-dimensional sectors have opposite signs, both magnitudes growing with the order
but with different phases, meeting at zero at order five. This is no accident but a direct
consequence of Theorem 4.4: both charges are the pairing of one and the same weight
function against two different characters.
22

5.8
How far the library could grow
If higher-dimensional representations were wired in, how would the size change? A rough
count.
The numbers of irreducible representations of the three exceptional preimage
groups are seven, eight and nine (counting both one- and higher-dimensional ones), of
which those of dimension at most two are already in. Wiring in everything of dimension
three and above would add three to five data per affected link.
But higher-dimensional representations affect only the two exceptional types and part
of the D family; the A family is entirely one- and two-dimensional and is untouched. The
growth of the total is therefore limited: taking four added data per affected link, the
twenty-four links of the exceptional and D types add about a hundred, and the total rises
from 1966 to a little over two thousand, an increase of about five per cent.
The estimate shows that the boundary of the library, though real, has a small reach.
What would really change the extremal structure is a relaxation of the order, not of the
dimension: raising the order from 60 to 120 adds at least one exceptional type and several
D-family links, and links of high order are exactly the region where positive charges are
scarce and negative ones concentrated.
Hence the two open problems have different priorities: Question 9.2 (existence of a
one-point solution) is more likely to need a relaxation of the order, Question 9.1 (higher
representations) more likely to change the distribution of signs than the extrema. The
judgement is an estimate, not a conclusion, so it carries no label.
5.9
Catalogue of near misses
By custom all candidates that come close but fail are listed, so that later chapters or
later authors do not miscite them. Near miss one: 1/4 plus 11/4 equals 3. This twopoint combination holds numerically, but its first term is the defining two-dimensional
representation on the order-two link, which equals twice the sign representation and is
reducible. If only irreducible data are allowed, the certificate must be written in threepoint form; this paper takes the three-point form as the main certificate.
Near miss two: twelve times 1/4 equals 3. This uniform twelve-point certificate is
mathematically correct but relies on treating the two-dimensional representation of the
order-two link as a single datum; with irreducible data of charge 1/8 it becomes twentyfour and the number of defects doubles. This paper takes twenty-four as the official form
and twelve as shorthand when double degeneracy is allowed.
Near miss three: an integral construction with the signature operator.
Taking a
link of index minus two and connected-summing along it, a path shown non-executable
in Chapter 8: the equation becomes quadratic, its discriminant is seventy-three, not
a perfect square, and there is no integer solution. Forcing an approximate value and
summing instead yields a rational, with an error accumulating in the number of terms,
which cannot prove that every positive integer is reachable.
Near miss four: APS integrality. Recorded in Chapter 8, the difference between the
exponent after resolution and half the index is a Dedekind sum, generally not an integer,
so integrality of the exponent cannot be used to infer integrality of the index. This near
miss is the most instructive: it shows that the intuition “it must be integral physically”
cannot replace computation.
The four together take less than five per cent of the paper, yet carry its most important
credibility function: the reader can check examples one to three with pen and paper, and
so trust the shape of the formula without trusting code; and can use near misses one and
23

two to see why the paper chooses the more elaborate certificate forms.
6
Differences from the Five Nearest Neighbours
This chapter compares the conclusions of five nearest neighbours one by one, stating where
the increment of this paper lies and where it does not. The purpose of the comparison
is location: the reader can judge which item of which paper is advanced here and which
is untouched. Every comparison is made “same object, same convention”, and where
conventions differ this is stated explicitly.
6.1
Against paper 0
The theorem of paper 0 says only that without singularities and without flux the net
chiral algebra vanishes. That is a zero result. This paper gives on its reverse side the
exact construction of a non-zero result (Theorem 4.8), and a quantitative strengthening
of the zero result (Theorem 4.7): the trivial sector is strictly negative, not merely zero.
The direction of the strengthening deserves remark. The zero result of paper 0 can be
read as “chirality needs singularities” or as “in the trivial case things happen to cancel”.
Theorem 4.7 excludes the second reading: the trivial sector is not accidentally zero but
strictly negative, so positive chirality must be paid for by non-trivial flat holonomy. Together the conclusion moves from “no singularity, no chirality” to “trivial means negative,
only non-trivial can be positive”.
Row 6.3 of Table 9.1 of paper 0 lists “link enumeration plus index expansion” as the
gap, and Theorems 4.2 and 4.4 fill it item by item. The difference may be summed up as
“from zero to non-zero, from qualitative to closed form”.
6.2
Against paper A
Paper A lists the problem as “first in order of tractability” and judges that “the difficulty
is one of computation, not of missing concepts”. This paper shows the judgement half
right: conceptually little is indeed missing (cotangent sums are a standard tool), but
computation is not the main obstacle; the real obstacle is that metric rigidity had never
been written down—without it the index varies with the moduli and nothing “computed”
holds.
The substance of the difference is “supplying a left-out premise”. Were A’s judgement
right, this paper would only have to compute a great deal; in fact its first task is to prove
that the computation has a unique object. The distribution of work is entirely different:
the former is a question of computing power, the latter of concepts.
6.3
Against paper B
The core assertion of paper B is that the index can only be a sequence value or at least
four, and that index three is equivalent to some graph condition. This paper does not
deny that the assertion holds within its own setting, but points out that it speaks of a
combinatorial index on a graph, not of an analytic index on a manifold.
Once one descends to the analytic index, different flat bundles on one link give different
values (Corollary 4.10), so “index three” is no longer equivalent to any single graph
condition. The difference is that “the combinatorial index and the analytic index are not
24

the same quantity”: the former is decided by the data of a graph, the latter by group
and representation; they may share a name, they cannot share a value.
One boundary must be stated: this paper does not assert that B’s assertion is wrong,
only that its scope has been overestimated.
If some paper cites it to exclude “three
generations”, that is out of bounds—what is excluded is a combinatorial quantity, while
the physical correspondent is an analytic one.
6.4
Against paper D
Paper D asks “whether there exists a class of compactifications in which the net chiral
algebra is forced by a topological invariant to be 3 and is observationally testable”, and
registers it at programme level. This paper gives a negative answer, constructive in manner (Corollary 4.10), together with a positive replacement: 3 is reachable (Theorem 4.8),
and reachability is a membership problem of a numerical monoid (Theorem 4.9).
The value of the rewriting lies in decidability. The question “does a compactification
forcing 3 exist”, in its original wording, would require traversing all compactifications and
is undecidable; rewritten as “is 3 an element of some monoid”, it becomes a question of
non-negative integer solutions of a linear equation, computable case by case.
6.5
Against paper F
Paper F argues with the signature operator that “mod-two rigidity is the only rigidity”.
This paper switches to the Dirac operator and obtains the exact structure of a rational
lattice (Corollary 4.6), far finer than mod two; at the same time it records, by custom,
one defective construction in F’s theorem (see Chapter 8) without quietly erasing it.
The directions agree:
neither supports “topological force”.
The difference is in
strength:
mod-two rigidity excludes only that parity is fixed, the rational lattice
structure excludes any function depending only on the link.
The latter is stronger
because it exhibits the exact difference of a counterexample, one quarter.
6.6
Summary of the differences
Judgment 6.1 (The five differences agree in direction and differ in position). Each of
the five differences lies in one of “premise, convention, quantity”, and none is a direct
conflict at the level of conclusions. [Proved]
Preserved meaning. It groups the five differences into three classes, so that the reader
need not memorise them paper by paper.
Easily misread as: supposing that no conflict means no difference—the differences lie
in premises and conventions, and their consequences are just as substantive.
Table 6.1: The types of the five differences
Paper
Where the difference lies
Type
Increment here
0
zero result against sign theorem
premise
the trivial sector is strictly negative
A
absence of metric rigidity
premise
Lemma 3.2 supplied
B
combinatorial against analytic
quantity
convention
two values on one link
D
whether-question against
membership question
quantity
rewritten as monoid membership
F
mod two against rational lattice
quantity
difference of one quarter
25

Reading of Table 6.1. The third column is the type of difference: two in premise, one
in convention, two in the fineness of the quantity. None is “some paper’s conclusion is
wrong”, so the wording throughout is “advance”, “refine”, “rewrite”, never “overturn”.
6.7
How to use the list of differences
Table 6.1 is not only a survey; it serves as a checklist before citation. Three steps: first
confirm that the premise of the cited paper agrees with this one; second confirm that the
convention agrees (combinatorial or analytic, mod two or rational); third, if either step
shows a difference, add a qualification at the point of citation.
The second step is the most often skipped, because a difference of convention is
not written in a title. Take paper B: its “index” means the combinatorial index on a
graph, while the “index” here means the analytic index on a manifold; same name, and
a reader citing without qualification takes two different quantities for one and draws a
false corollary.
A practical recommendation: whenever a number is cited across papers, state the
convention and the location in that paper (section or table number). Location makes the
check possible, convention makes it meaningful. A citation lacking both is in substance
only a paraphrase.
6.8
Methodological import
Taken together the five differences show one thing: within a field, most disagreements
lie not in conclusions but in premises and conventions. An unwritten premise leaves the
conclusion uncheckable; an unmarked convention leaves two numbers seemingly contradictory yet in fact unrelated. The comparison table is therefore not merely a literature
survey but a list of “what must be confirmed before citing anyone”.
A practical recommendation: before citing any of the five, confirm that its premises
and conventions agree with those here. If not, the citation must carry a qualification, for
instance “in the sense of the combinatorial index” or “in the sense of mod-two rigidity”.
A qualified citation does not weaken persuasion; it makes it checkable.
7
External Hard Benchmarks
The conclusions here rest on three benchmarks external to the series.
All three are
published results; this paper does not reprove them but checks whether they cover the
inputs it needs. The standard of the check: whether the input falls inside the framework
of that literature, and whether there is an item this paper needs that the literature does
not supply.
7.1
The three benchmarks
Judgment 7.1 (Three external benchmarks cover every input). The spectrum and multiplicity formula falls inside the systematic computation for space forms of positive curvature; the analytic continuation and additivity of the index fall inside the APS framework;
the classification of groups and the correspondence fall inside the McKay correspondence.
Together they cover every non-self-proved input. [Proved]
26

Preserved meaning. It lists what is not proved here, so that the scope of the contribution can be delimited.
Easily misread as: supposing citation to mean dependence—this paper uses none of
the integrality theorems of APS, only its definitions and additivity.
First, spectrum and multiplicities. The spectrum and eigenvalue multiplicities of the
Dirac operator on the round sphere, and the multiplicity formula after quotienting by
a finite group, are in the systematic computation for space forms of positive curvature.
Every spectral input here falls inside that framework, with no generalisation.
Second, the index framework. The analytic continuation of the index, its additivity
over disjoint unions, and its relation to the index theorem are in the three APS papers.
This paper uses only the definition and additivity, not the integrality theorem—the reason
is in Chapter 8: integrality fails after resolution, and misusing it would turn a rationallattice conclusion into an integral-lattice one.
Third, classification and correspondence.
The classification of finite subgroups of
SU(2) is classical; its correspondence with affine Dynkin diagrams is in McKay’s short
note, its geometric realisation in Kronheimer’s construction. The enumeration theorem
here is a direct corollary of that correspondence, with no new content, only the work of
“landing in the library”.
7.2
Where the twelve comes from
The twelve in Corollary 4.6 is not fitted; it comes from the classical denominator mechanism of Dedekind sums: for coprime integer pairs, twelve times a Dedekind sum is always
an integer. Once the reciprocal of the half-angle sine squared is written as a rational
function in the complex coordinate, the index becomes a character-weighted Dedekind
sum and the same denominator mechanism transfers term by term.
This gives the quantisation theorem a checkable external correspondent: if the denominator of some datum’s charge contains no factor of twelve at all, the datum cannot belong
to this framework. The criterion is usable: it turns “denominator” from a bookkeeping
detail into a filter.
One qualification: twelve is a bound, not a value. Actual denominators are often
smaller, for instance eight for the order-two link. The citation must therefore read “divides
twelve times the group exponent”, never “equals twelve times the group exponent”.
7.3
What is not used
This paper does not use the APS integrality theorem.
The reason deserves separate
statement, since it is an active self-limitation and not an oversight: integrality holds
before resolution and fails after it, and the framework here does not resolve (it constructs
no ALE space). To cite integrality one would first have to resolve, and resolution would
introduce metric problems this paper does not handle.
Nor does this paper use any theorem on the existence of G2 metrics. Every conclusion
assumes a given G2 manifold with conical singularities and does not touch whether the
assumption can be met. The restriction narrows the scope of the conclusions but makes
them independent of any unsolved existence problem of compactification.
27

7.4
Independence among the benchmarks
Whether the three benchmarks are independent bears on the robustness of the conclusions. They come from spectral analysis, index theory and group theory; the methods,
authors and periods differ, so they are mutually independent. That independence makes
the probability of “three failures at once” very small.
One overlap deserves notice: the spectral formula and the index framework meet
at the step “how multiplicities enter the index”.
If conventions differ there (whether
the multiplicity includes the dimension factor of the representation, for instance), the
interface of the two benchmarks is misaligned. The device here is to fix the convention
once and for all inside Lemma 4.1 and not to rely on the two benchmarks agreeing at the
interface.
The device has a price: Lemma 4.1 becomes the single source of convention for the
whole paper, and if it were wrong every number would fail. Hence the three pen-andpaper examples of Chapter 5, whose purpose is precisely to let the reader bypass the
lemma and test the formula directly—if the three examples can be reproduced by hand,
the lemma and the theorem agree at least at small order.
7.5
Requirements on the anchors
Citations of the three benchmarks must carry a precise location (volume, issue, pages),
never a vague “some reference proves”. The reason: the theorems here depend on the
concrete form of these benchmarks, and a difference of form (a different convention for
the multiplicity formula, say) would change the conclusions.
This paper cites no unverified digital object identifier and treats no preprint as a
published reference. The two preprints (on chiral fermions from G2 manifolds and on
anomaly cancellation) are marked as preprints in the reference list, without year or
volume, because their role is to supply the background of the problem, not a citable
theorem.
8
Boundaries, Outstanding Items, Self-Correction
This chapter registers three kinds of content: two designs falsified during the work, one
non-executable step in a neighbouring paper, and three real boundaries of the method.
The purpose is to leave the abandoned paths and the admitted limits in the text instead
of letting a tidy conclusion cover them.
8.1
Two self-corrections
Judgment 8.1 (The APS integrality route is refuted by computation). At project start
it was supposed that resolving the singularity into an ALE space and applying the APS
theorem would give an “integral exponent after resolution”, thereby raising mod-two rigidity to integral rigidity. The computation refutes the supposition: after resolution, the
difference between the exponent and half the index is a Dedekind sum, generally not an
integer. [Proved]
Preserved meaning. It writes a refuted route into the body, so that later readers need
not walk it again, and so that the rational-lattice conclusion has a visible origin.
28

Easily misread as: supposing the paper thereby refutes the APS theorem—what is
refuted is the inference “integrality holds after resolution”, not the theorem.
Concretely, in the A family the difference between the ˆA genus of the resolved space
and half the index is a certain Dedekind sum, equal to one eighteenth at n = 3, not an
integer. So “the exponent after resolution is integral” fails; the paper withdraws that
route and builds the lattice structure directly on the index.
The withdrawal explains something easily misread: the theorem here gives a rational
lattice, not an integral one. Had the integrality route worked, the conclusion would have
been stronger, but the route fails, so only the rational lattice is available. Reading the
rational lattice as “a weakened integral lattice” is a mistake; it is the only version that
holds.
Judgment 8.2 (An implementation error in the reality test has been corrected). At
one point “a one-dimensional character is conjugate-invariant at every point” was implemented as “the fraction is equal modulo one”, so that complex characters entered as real
ones and a conclusion “there are only four positive charges” was reached. The corrected
criterion is “values ±1 at every point”, and the library grew from 227 to 1966. [Proved]
Preserved meaning. It registers publicly an implementation error that affected conclusions, so that the size and extrema of the library have a credible provenance.
Easily misread as: supposing the error to be only at the implementation level—it once
changed the extremal structure, and is therefore substantive.
Had the error gone unnoticed, the minimality of Theorem 4.8 would have been written
as a false assertion: with only four positive charges the scope of the exhaustion “no onepoint solution” would be far smaller and two-point minimality might fail.
With the
library grown to 1966 the exhaustion becomes a genuine exhaustion.
8.2
A non-executable step in a neighbouring paper
Judgment 8.3 (One construction in paper F’s theorem is non-executable). Paper F’s
proof contains the construction “take a link manifold of signature index minus two”. Under the formula given there, the condition becomes a quadratic equation with discriminant
seventy-three, not a perfect square, so there is no integer solution and the step cannot be
executed. [Proved]
Preserved meaning. It records a non-executable step of a neighbouring paper, so that
the argument for “every positive integer is reachable” is not taken for completed.
Easily misread as: supposing the paper thereby refutes F’s conclusion—its conclusion
points the same way as this one, and what is recorded is the path of proof.
In detail: under the signature index formula of paper F the condition becomes the
quadratic p2 −9p + 2 = 0, whose discriminant is 81 −8, that is seventy-three, not a
perfect square, so p has no integer solution. The construction “take any integer and
connected-sum” therefore cannot start.
This paper does not claim that F’s final conclusion is wrong. Its conclusion “rigid
locking is impossible” points the same way as Corollary 4.10; what is recorded is one
non-executable step in the proof. The set of reachable integers for the signature index is
listed as an outstanding item.
One numerical coincidence must be cut explicitly: the seventy-three here and the
seventy-three in the neighbouring paper where a candidate count is recomputed from
seventy-three to fifty are the same number but unrelated—the former is the discriminant
29

of a quadratic, the latter a combinatorial count. The same value recurs throughout the
series and the risk of miscitation is high, so the absence of connection is declared here.
8.3
Interfaces with other papers of the series
This paper has interfaces with three papers of the series, in different directions. With
paper 0 the interface is “supplying the reverse side”: its zero result answers the smooth
case, this paper the singular case, and together they cover both.
With paper D the interface is “rewriting”: its whether-question is rewritten here as
a membership question. The legitimacy of the rewriting rests on the structure theorem,
which is labelled programmatic, so the rewriting holds in form and is limited in strength—
a reader accepting only the proved part may use Theorem 4.8 and Corollary 4.10 and
decline the structural rewriting.
With paper L the interface is “audit”: the audit protocol of paper L requires every
assertion to carry a type and a strength, and this paper follows that protocol in its threetier labels and ledger records. The interface is one-way: this paper uses L’s format and
cites none of its theorems; L cites none of the numbers here.
8.4
The real boundaries of the library
The first boundary is the dimension of representations. The library contains only irreducible representations of dimension at most two: one-dimensional characters of both
signs, the defining two-dimensional representation, and one-dimensional conjugate pairs.
Higher-dimensional ones (the three-dimensional representations of the exceptional preimage groups, the two- and three-dimensional of the icosahedral preimage group) need full
character tables and were not implemented this round.
This is a boundary of capacity, not of theory: Theorem 4.4 holds for any representation, and what is missing is only the enumeration of characters. Entering the character
tables extends the library without restating any theorem. The distinction is registered in
record C3.
The second boundary is the order of the links. The library is truncated at order 60,
and the third exceptional type, of order 120, is outside it. By the count of Corollary 4.3,
a bound of 120 would add at least one link and several D-family items.
Whether data with a one-point charge of exactly 3 appear at higher order this paper
does not answer. That is the real limit of the minimality of Theorem 4.8: two-point
minimality is relative to the exhaustion of the library, not absolute.
8.5
The priority of the boundaries
If the three boundaries must be ordered, they should be ordered by “how much they would
change the conclusions”, not by “how easily they can be repaired”. By that standard the
first is the flatness hypothesis, the second the order of the links, the third the dimension
of representations.
The reason: flatness decides whether the method applies at all (abandoning it requires
a whole new toolbox), the order decides whether the exhaustion is complete (relaxing it
requires only more computing), the dimension decides the distribution of signs (relaxing
it requires only character tables). The threat to the conclusions decreases in that order.
The ordering has a practical consequence. A reader wishing to advance one thing
30

should choose the relaxation of the order—cheapest, and it might directly overturn
“two-point minimal”. One wishing to advance the framework must handle flatness, an
undertaking of another order of magnitude.
A reminder: high priority does not mean importance. Flatness threatens the conclusions most, but it is also the domain of definition this paper declares explicitly;
inside that domain the conclusions are complete. Calling a conclusion inside its domain
“conditionally true” is right; calling it “not really proved” is not.
8.6
Three outstanding items
Item one, the set of reachable integers for the signature index. Since the construction of
paper F cannot be executed, the shape of that set is undecided; the charge lattice here
is the lattice of the Dirac index, not of the signature index, and the two differ.
Item two, the lattice structure in the presence of flux. With flux the volume term does
not vanish and additivity fails; the monoid argument depends on additivity and therefore
does not cover that case. The item was listed as a boundary in the introduction and is
repeated here.
Item three, non-flat transverse cones. Without flatness the link is no longer confined
to spherical space forms, the index varies continuously with the moduli, and the closed
form degenerates into an integral representation over them. This is the true boundary of
the domain of the method, and the item this paper least wishes to be misread: it does
not claim that only spherical space forms occur, only that under flatness only they do.
Table 8.1: The nature and handling of the three boundaries
Boundary
Nature
Extendable
Handling
dimension of
representations
capacity
yes, by character tables
registered as not run
order of the links
scope
yes, by relaxing the cut
registered as an open problem
flatness hypothesis
domain
no, needs a new method
registered as a framework boundary
Reading of Table 8.1. The third column is the crux: the first two are extendable, the
third is not. Mistaking the third for extendable leads to the false expectation that “a
little more computing would cover the general case”.
9
Summary, Ledger and Consistency Checks
This chapter gives the summary of the paper and four open problems. Section 1 is the
ledger of 30 numbered statements; Section 2 six consistency checks; Section 3 the place
of the paper in the series; Section 4 four open problems, each with its mode of decision
rather than only a direction.
31

9.1
The master ledger
Table 9.1: The ledger of the 30 numbered statements
No.
Statement
Type
Label
1.1
the four registrations point at one object
judgment
proved
1.2
the target splits into three decidable layers
judgment
proved
2.1
three routes agree on 152 points
reading
measured
2.2
the size and distribution are locked
judgment
proved
2.3
unrun items are a boundary of capacity
judgment
proved
3.1
definition of a conical singularity
definition
proved
3.2
metric rigidity, no moduli
lemma
proved
3.3
definition of defect data
definition
proved
3.4
definition of the defect charge
definition
proved
4.1
spectrum and multiplicities
lemma
proved
4.2
links are exactly spherical space forms
theorem
proved
4.3
finiteness of the library and the composition of 76
corollary
proved
4.4
the closed form of the index
theorem
proved
4.5
the A family closed form holds in sixty cases
corollary
measured
4.6
the denominator divides twelve times the exponent
corollary
programmatic
4.7
the trivial sector is strictly negative
theorem
proved
4.8
three is reachable, two-point minimal
theorem
proved
4.9
the structure theorem for chiral data
theorem
programmatic
4.10
three is not forced by link topology
corollary
proved
5.1
the first twelve values of the two A-family sectors
reading
measured
5.2
the three exceptional types and the smallest D type
reading
measured
5.3
the library size 1966 and its decomposition
reading
measured
5.4
the extrema and the seven zero charges
reading
measured
5.5
the three reachability certificates
reading
measured
6.1
the five differences agree in direction, differ in position
judgment
proved
7.1
three external benchmarks cover every input
judgment
proved
8.1
the APS integrality route is refuted by computation
judgment
proved
8.2
the reality test error has been corrected
judgment
proved
8.3
one construction of paper F cannot be executed
judgment
proved
9.1
the paper closes computational items, not existence
judgment
proved
Reading of Table 9.1. Of the thirty rows, 21 are proved, 2 programmatic and 7 measured.
The measured ones concentrate in Chapters 2, 4 and 5; the programmatic ones are the
quantisation corollary and the structure theorem, both in Chapter 4. Few programmatic
and many measured reflects the computational character of the paper: three of the five
theorems rest directly on exhaustion or exact identities.
9.2
Consistency checks
Table 9.2: The six consistency checks
Item
Content of the check
Result
one
number of statements in the abstract
against ledger rows
30 and 30, agree
two
the three-tier counts against the
last-row labels
21 + 2 + 7, agree
three
continuity of table numbers
2.1 to 9.4, no gap
four
mutual corroboration of values
196 + 1770 = 1966; 1078 + 881 + 7 = 1966; 60 + 14 + 2 = 76;
48/16 = 3
five
agreement of conventions
charge negative-positive throughout; pairs counted by datum
six
forbidden words and glyphs
zero violations
Reading of Table 9.2. The fourth item is four mutually corroborating values: the sum
of the two data classes, the sum of the three charge classes, the sum of the three group
counts, and the denominator of the certificate. An error in any one would show as a
contradiction in the other three.
32

9.3
The place of the paper in the series
Judgment 9.1 (The paper closes a registration, not an existence problem). What is
closed here is the computational item “compute the net chiral number”, not the existence
item “does a G2 metric exist”; the two cannot be conflated. [Proved]
Preserved meaning. It states what has been closed, so that the conclusions are not
cited as existence results.
Easily misread as: supposing that closing the computational item closes the whole
problem—the existence item is registered separately.
Table 9.3: Relations with the five neighbouring papers
Paper
Item closed
Relation
Theorems mutually citable
0
link enumeration and index
expansion
the reverse side of its zero result
yes, one way
A
the first open problem
supplying its left-out premise
yes, one way
B
index expansion
convention differs
no
D
the whether-question of forcing
three
rewritten as a membership
question
yes, one way
F
mod-two rigidity
refined into a rational lattice
yes, one way
Reading of Table 9.3. Only paper B is marked “no” in the fourth column, because
its index is a combinatorial quantity, differing in name and value from the analytic one
here. The other four may be cited one way, that is this paper cites their conclusions and
not conversely.
9.4
Four open problems
Question 9.1: higher-dimensional irreducible representations.
Wire the full character
tables of the three exceptional preimage groups into Theorem 4.4 and recompute the
library and the extrema.
Mode of decision: produce the three tables, rerun the two
sectors, compare whether the extrema move. Expected effect: the charge distribution
of the exceptional types becomes denser and might demote two-point minimality to one
point.
Question 9.2: existence of a one-point solution. Is there a subgroup of order above
60 and an irreducible self-conjugate representation whose charge equals 3? Equivalently,
does the index take the value minus six? Mode of decision: search directly with the closed
form, no new theory required; the search space is finite in bounded order and bounded
dimension.
Question 9.3: removal of the moduli. Without the flat transverse cone, allowing a
general hyper-Kähler cone, the link is no longer confined to spherical space forms and
the index varies continuously with the moduli.
Mode of decision: the “closed form”
must become an integral representation over the moduli, and a measure on the moduli
space must first be defined. This is the true boundary of the framework and the hardest
question.
Question 9.4: flux. With flux the volume term does not vanish and additivity fails.
Mode of decision: first give the decomposition of the index with flux, then test whether
the monoid homomorphism still holds. This paper does not answer and only registers.
33

9.5
One homonym with paper J
Another paper of the series centres on the symbol η, where η denotes the conversion
constant of information units, about 0.693, with units in natural units, bits and trits. Here
η denotes spectral asymmetry, a rational number varying with link and representation.
Same name, entirely different referent.
The homonym must be cut explicitly, since a cross-paper miscitation would be numerically absurd: reading the index of some datum here as the conversion constant puts
it orders of magnitude away from 0.693; conversely reading the constant as an index here
makes the sum of Theorem 4.4 meaningless.
The cut is simple: every citation carries a qualifier, “spectral asymmetry index” or
“information constant”, never the bare symbol. When one symbol occurs in different
contexts inside a series, this should become a custom rather than a device for this paper
alone.
9.6
Conclusion
The conclusion of the paper compresses into one sentence: three is reachable, three is not
forced. The first half is carried by three certificates, checkable item by item; the second
by two values on one link, verifiable on the spot. Together they do not mean “three
generations are impossible” but “if three generations occur, they occur arithmetically,
not by topological compulsion”.
One limit must be repeated: none of the five theorems claims the existence of a G2
metric, only the structure of chiral defect data. Any reading of these theorems as “the
universe necessarily has three generations” goes beyond the range of the proofs.
9.7
Falsification and correction record
This subsection registers designs falsified or narrowed during the work, one line each, in
three columns: the original design, the manner of refutation, where it was turned into an
asset. The purpose is that abandoned paths not disappear—they are usually the errors
later authors are most likely to repeat.
Resolving to an ALE space and applying APS to get an integral exponent, raising
mod-two rigidity to integral rigidity →after resolution the difference between exponent
and half the index is a Dedekind sum, generally not an integer (one eighteenth at order
three) →turned into Judgment 8.1 and the rational-lattice conclusion (Corollary 4.6).
The criterion for a real one-dimensional character is “the fraction is equal modulo one”
→the criterion entered complex characters as real, leaving only four positive charges and
a wholly wrong extremal structure →turned into the historical note of record C2 and
Judgment 8.2, the library going from 227 to 1966.
The metric on the link may have continuous moduli, so that a “closed form” holds only
at one representative →the flat transverse cone together with the cone structure locks
the volume, and the metric is unique →turned into Lemma 3.2, and into the premise of
the second layer in Section 1.2.
The minimal construction of a net chiral number 3 is a single defect →no datum
among the 1966 has charge 3; the minimum needs two points, one of them a negatively
charged trivial sector →turned into the two-point minimality of Theorem 4.8 and the
three certificates of Table 5.2.
Chiral data can be realised by some G2 metric →the structure theorem decomposes
34

chiral data only and guarantees no realisability →narrowed into the boundary statement
of Theorem 4.9 and Judgment 9.1.
9.8
Three checks on numbering, duplication and the size of the
library
Three structural blemishes appeared during the work; they change no mathematics but
make the reader unable to match the table of contents against the numbers. They are
recorded here with their modes of checking.
The first is the numbering of a chapter-opening section. The first section of Chapter 4
is written 4.0, followed by 4.1 to 4.5. This is not a skipped number: 4.0 is the opening
survey, holding only the setting of spectrum and multiplicities, with no numbered entry.
How to check: read the number of each chapter’s first heading together with the following
ones; a leading zero confirms the convention of an opening section rather than a missing
number. The heading carries a note to that effect, so the reader need not guess.
The second is the reappearance of a reference. The entry [2] appeared twice in the
reference list, word for word, because two pastes were never merged. How to check: deduplicate the list by first word, and the duplicate surfaces at once. It has been merged
into one entry, the number unchanged, and later citations are unaffected.
The third is the multiplication chain of the library size. The number 1966 was earlier
given only as a result, without its composition. The completed chain has two branches:
196 self-conjugate data and 1770 conjugate pairs, whose sum is 1966; the self-conjugate
branch already contains the 152 main data of the trivial and defining two-dimensional
sectors of the 76 links, so the main data are not added again, to avoid double counting.
And 1078 + 881 + 7 also equals 1966, the two totals checking each other. The earlier
wording put 152 alongside the two classes, added them and subtracted 152, one step too
many and easily read as “the two-dimensional sector duplicating the one-dimensional”,
and is now rewritten in terms of inclusion.
The three together give a rule of work: before delivery perform three roll calls—of
numbers, of entries, of totals. None requires understanding the content, only a list and
arithmetic, and should therefore be given to a machine.
One boundary: this section does not claim that structural blemishes leave the content
untouched. Non-standard numbering of an opening section makes retrieval fail, a duplicated reference makes a referee suspect the text was never read through; neither changes
the mathematics, both change credibility.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.Please visit
https://github.com/cangzeng/agent-math-ledger,
https://github.com/cangzeng/agent-physics-ledger, and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
35

References
[1] Atiyah, M. F., V. K. Patodi, and I. M. Singer. “Spectral Asymmetry and Riemannian
Geometry I.” Mathematical Proceedings of the Cambridge Philosophical Society 77, no. 1
(1975): 43–69.
[2] Atiyah, M. F., V. K. Patodi, and I. M. Singer. “Spectral Asymmetry and Riemannian
Geometry II.” Mathematical Proceedings of the Cambridge Philosophical Society 78, no. 3
(1975): 405–432.
[3] Bär, C. “The Dirac Operator on Space Forms of Positive Curvature.” Journal of the
Mathematical Society of Japan 48, no. 1 (1996): 69–83.
[4] McKay, J. “Graphs, Singularities, and Finite Groups.” Proceedings of Symposia in Pure
Mathematics 37 (1980): 183–186.
[5] Kronheimer, P. B. “The Construction of ALE Spaces as Hyper-Kähler Quotients.”
Journal of Differential Geometry 29, no. 3 (1989): 665–683.
[6] Joyce, D. “Compact Riemannian 7-Manifolds with Holonomy G2 I.” Journal of
Differential Geometry 43, no. 2 (1996): 291–328.
[7] Joyce, D. Compact Manifolds with Special Holonomy. Oxford: Oxford University Press,
2000.
[8] Acharya, B. S., and E. Witten. “Chiral Fermions from Manifolds of G2 Holonomy.”
arXiv:hep-th/0109152 (preprint).
[9] Witten, E. “Anomaly Cancellation on G2 Manifolds.” arXiv:hep-th/0108165 (preprint).
[10] Zagier, D. “Higher Dimensional Dedekind Sums.” Mathematische Annalen 202, no. 2
(1973): 149–172.
[11] Hirzebruch, F., and D. Zagier. The Atiyah-Singer Theorem and Elementary Number
Theory. Boston: Publish or Perish, 1974.
[12] Wolf, J. A. Spaces of Constant Curvature. 5th ed. Wilmington: Publish or Perish, 1984.
[13] Lawson, H. B., and M.-L. Michelsohn. Spin Geometry. Princeton: Princeton University
Press, 1989.
[14] Eguchi, T., and A. J. Hanson. “Asymptotically Flat Selfdual Solutions to Euclidean
Gravity.” Physics Letters B 74, no. 3 (1978): 249–251.
[15] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure 0; The Principle of Algebraic Stability– The Ultimate Form of Physical Laws.
Zenodo. https://doi.org/10.5281/zenodo.24877665
[16] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure A, The Necessity of G2 Manifolds: From Self-Referential Dynamics to
Exceptional Holonomy. Zenodo. https://doi.org/10.5281/zenodo.24878178
[17] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure B, The Geometric Origin of Three Generations of Fermions. Zenodo.
https://doi.org/10.5281/zenodo.24881187
36

[18] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure C, Information-Algebraic Dynamics and the Emergent Uniqueness of G2
Manifold Compactification. Zenodo. https://doi.org/10.5281/zenodo.24882958
[19] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure D: From Information Phase Transition to Three Generations of Fermions.
Zenodo. https://doi.org/10.5281/zenodo.24883486
[20] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure E: The Arithmetic Necessity of Three Generations of Fermions. Zenodo.
https://doi.org/10.5281/zenodo.24883596
[21] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure F: The eta-16 Index Rigidity Criterion. Zenodo.
https://doi.org/10.5281/zenodo.24908806
[22] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure G: Information Dynamics and Vacuum Selection – From the String Landscape
to the Necessity of a Unique Geometric Structure. Zenodo.
https://doi.org/10.5281/zenodo.24909032
[23] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure H: Constraint-Network Phase-Transition Dynamics and the Emergence of the
Mass Spectrum. Zenodo. https://doi.org/10.5281/zenodo.24909460
[24] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure I: Axiomatic Derivation of the Information Potential and the Topological
Necessity of Causal Priority. Zenodo. https://doi.org/10.5281/zenodo.24910068
[25] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure J: Information Quantization and the Necessity of eta = ln 2 – From Logical
Emergence to Zero Axioms. Zenodo. https://doi.org/10.5281/zenodo.24910514
[26] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure K: The Topological Necessity of Classical Logic – From the Paraconsistent
Ghost to Self-Referential Closure. Zenodo. https://doi.org/10.5281/zenodo.24957942
[27] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and Cosmological
Structure L: The Constraint-Network Deduction Method – A General Methodological
Template from Logical Force to Theoretical Physics. Zenodo.
https://doi.org/10.5281/zenodo.24958268
37

A
Symbols and Conventions
Table A.1: Principal notations
Symbol
Meaning
Range
Remark
Γ
holonomy group of the link
finite subgroup of SU(2)
classification in
Theorem 4.2
ρ
representation of the flat bundle
finite-dimensional unitary
self-conjugate or paired
χρ
character of the representation
complex class function
its value is summed
|Γ|
order, the number of elements
positive integer
distinct from the
exponent
exp Γ
exponent, lcm of element orders
positive integer
decides the quantisation
denominator
charge
minus one half of the index
rational
negative values count as
positive
Reading of Table A.1. Rows four and five are easily confused: the order is the number
of elements, the exponent the least common multiple of element orders. For the group
of order two the two agree, and for the cyclic group of order six they agree, but the
binary dihedral group of order eight has exponent four, so they differ.
B
Scripts and Reproduction
The computation uses four scripts, in pure Python. The group-generation script
enumerates elements, represents them by two-by-two complex matrices, closes under
multiplication with de-duplication, and checks the order histogram. The
exact-arithmetic script realises the cyclotomic field as a quotient ring of rational
polynomials, provides addition, multiplication, inversion and powers, and evaluates the
closed form of the index at the origin. The main-table script computes the trivial and
two-dimensional sectors for the 76 links point by point and writes the lock file. The
one-dimensional script enumerates all one-dimensional characters through the
abelianisation, decides reality by “values ±1 at every point”, computes the real ones
exactly and the non-real ones by the real part over a conjugate pair.
Order of reproduction: the main table first, then the one-dimensional sector, then the
three certificate checks. The output should agree with Appendix C item by item; any
disagreement voids the corresponding reading. This sentence is a hard constraint, not a
courtesy.
38

C
The Library Tables
Table C.1: The first twelve links of the A family
Link
Order
Trivial index
Trivial charge
Two-dim. index
Two-dim. charge
Z1
1
0
0
0
0
Z2
2
1/4
−1/8
−1/2
1/4
Z3
3
4/9
−2/9
−4/9
2/9
Z4
4
5/8
−5/16
−1/4
1/8
Z5
5
4/5
−2/5
0
0
Z6
6
35/36
−35/72
5/18
−5/36
Z7
7
8/7
−4/7
4/7
−2/7
Z8
8
21/16
−21/32
7/8
−7/16
Z9
9
40/27
−20/27
32/27
−16/27
Z10
10
33/20
−33/40
3/2
−3/4
Z11
11
20/11
−10/11
20/11
−10/11
Z12
12
143/72
−143/144
77/36
−77/72
Reading of Table C.1. The first row is the trivial group, index and charge both zero, the
equality case of Theorem 4.7. The sign changes of the fourth and sixth columns are
explained in Section 5.1.
Table C.2: All fourteen links of the D family
Link
Order
Trivial index
Trivial charge
Two-dim. index
Two-dim. charge
Q8
8
13/16
−13/32
−1/8
1/16
BD(12)
12
71/72
−71/144
5/36
−5/72
BD(16)
16
37/32
−37/64
7/16
−7/32
BD(20)
20
53/40
−53/80
3/4
−3/8
BD(24)
24
215/144
−215/288
77/72
−77/144
BD(28)
28
93/56
−93/112
39/28
−39/56
BD(32)
32
117/64
−117/128
55/32
−55/64
BD(36)
36
431/216
−431/432
221/108
−221/216
BD(40)
40
173/80
−173/160
19/8
−19/16
BD(44)
44
205/88
−205/176
119/44
−119/88
BD(48)
48
719/288
−719/576
437/144
−437/288
BD(52)
52
277/104
−277/208
175/52
−175/104
BD(56)
56
317/112
−317/224
207/56
−207/112
BD(60)
60
1079/360
−1079/720
145/36
−145/72
Reading of Table C.2. The second column is the order, the third grows approximately
linearly with it (about two thirds per four orders), the fifth grows faster, so the
two-dimensional charge becomes ever more negative. The only positive charge is in the
first row, with value one sixteenth.
Table C.3: The three exceptional types
Link
Order
Trivial index
Trivial charge
Two-dim. index
Two-dim. charge
2T
24
167/144
−167/288
29/72
−29/144
2O
48
383/288
−383/576
101/144
−101/288
2I
120
not in L60
not in
not in
not in
Reading of Table C.3. The third row lies beyond the order truncation and is not in the
library; its existence is guaranteed by Theorem 4.2 and its values are raised by
Question 9.1.
39

D
The Exhaustion behind Two-Point Minimality
The first item of Theorem 4.8 is an exhaustion result. Range: the 76 links of order at
most 60, and for each link all self-conjugate irreducible representations and conjugate
pairs of dimension at most two, 1966 in all. Manner: compute the charge of each
datum, write it to the lock file, then search the set of values for 3.
Result: the set of values contains neither 3 nor any integer. The smallest positive
charge is one eighth (the two-dimensional sector of the order-two and order-four links),
the largest positive charge 359/72. So an integral charge requires several data to be
summed, and three requires at least two—which is the meaning of “two-point minimal”.
One remark: the completeness of the exhaustion depends on that of the library. If the
library missed a class of representations, “no one-point solution” might fail. Hence
Section 8.4 states the boundaries of the library, and Questions 9.1 and 9.2 are the paths
to filling them.
E
Dedekind Sums and the Twelve
The source of the quantisation denominator deserves separate statement, since it is the
only non-elementary external input of the paper. The classical Dedekind sum is defined
as a sum of two terms: one the quotient of Bernoulli polynomial values after reduction
of an integer pair modulo the modulus, the other the quotient of the remainders of the
division.
This paper writes the reciprocal of the half-angle sine squared as a rational function in
the complex coordinate on the unit circle, turning the index into a character-weighted
Dedekind sum. The same denominator mechanism transfers term by term, giving “the
denominator divides twelve times the group exponent”. The twelve is therefore no fitted
parameter but the intrinsic denominator of the Dedekind sum.
One checkable consequence: if the denominator of some datum’s charge contains no
factor of twelve at all, that datum cannot belong to this framework. The criterion
serves as a coarse filter, but it is necessary and not sufficient.
F
The Three Hand Computations in Full
Example one. Order-two link, trivial sector: there is one non-identity element, its
rotation angle is half a turn, the sine squared of the half angle is one, so the index is one
quarter and the charge minus one eighth.
Example two. Order-three link, trivial sector: the two non-identity elements have
rotation angles two thirds and four thirds of a turn, the sine squared of the half angle is
three quarters for both, the reciprocals are four thirds each, the sum is eight thirds,
times one sixth gives four ninths, and the charge minus two ninths. The two-dimensional
sector on the same link: the character equals minus one at both, so the index is the
opposite of four ninths, and the charge plus two ninths. The two sum to zero.
Example three. Order-four link, trivial sector: the sine squares of the half angles of the
three non-identity elements are one half, one and one half in turn, the sum of
reciprocals is five, times one eighth gives five eighths, and the charge minus five
sixteenths. The two-dimensional sector on the same link: the character vanishes at the
other two elements and equals minus two at the central one, so the index is one eighth
40

times minus two, giving minus one quarter, and the charge plus one eighth.
The common structure of the three: on one link the charges of the two sectors differ in
magnitude and are opposite in sign. That structure is the simplest form of
Corollary 4.10 and the one sentence, checkable by arithmetic, that link topology cannot
decide chirality.
G
Glossary
Conical singularity: a neighbourhood of the singularity is diffeomorphic to the product
of a codimension-four submanifold with a four-dimensional cone, the metric differing
from the cone metric by a second-order small quantity. Flat transverse cone: the
four-dimensional cone has holonomy in SU(2) and vanishing curvature. Spherical space
form: the unit sphere quotiented by a finite group. Defect data: a pair of group and
representation. Defect charge: minus one half of the index. Library: the totality of
defect data with bounded order and dimension. Defect charge lattice: the additive
monoid generated by the charge values of the library.
H
Claim Grading and Referee Questions
Every theorem is asked at least one counterexample-style question, and the answer must
be “holds” or “counterexample”, never “essentially holds”.
Question one: does every finite subgroup really occur on some G2 manifold? Answer: it
holds, the third step gives the orbifold construction; the search for a counterexample
failed. Note that the construction does not give a smooth manifold.
Question two: the formula gives one half at the central element; is that consistent with
the direct spectral computation? Answer: it is. For the two-dimensional sector of the
order-two link the character at the central element is minus two and the sine squared of
the half angle is one, so the formula gives one quarter times minus two, that is minus
one half, agreeing digit for digit with the exact engine.
Question three: is there a group for which the trivial sector’s index is not positive?
Answer: no. The number of terms is the group order minus one, at least one for a
non-trivial group, and every term is strictly positive; for the trivial group the number of
terms is zero and the index zero. The two are consistent.
Question four: does minus five sixteenths plus fifty-three sixteenths really equal 3 rather
than approximately? Answer: forty-eight over sixteen is 3, an exact rational identity;
both components are computed exactly in the cyclotomic field, with no floating point.
Question five: is the full faithfulness of the structure theorem too strong? Answer: not
too strong, but it must be limited to the level of multisets; understood as objects
carrying a metric, it fails. The limitation is written into the statement.
Question six: is the twelve in the denominator merely fitted? Answer: no, it comes from
Dedekind sums, and it has a checkable consequence (data whose denominator contains
no factor of twelve cannot belong to this framework).
41

I
Table of Values
Table I.1: The principal numbers of the paper and their sources
Quantity
Value
Source
Location
number of links
76
computation
Corollary 4.3
defect data
1966
computation
Judgment 5.3
self-conjugate data
196
computation
Judgment 5.3
conjugate pairs
1770
computation
Judgment 5.3
positive charges
1078
computation
Judgment 5.3
negative charges
881
computation
Judgment 5.3
zero charges
7
computation
Judgment 5.4
largest positive charge
359/72
computation
Judgment 5.4
largest negative charge
−649/72
computation
Judgment 5.4
points of the three
routes
152
computation
record C1
Reading of Table I.1. The third column is computation throughout, with no literature
value: every number here comes from a ledger record, and the literature supplies
formulas and frameworks only. This differs from papers whose numbers are mostly
literature values.
Acknowledgements
The writing of this paper received continuous correction from discussions inside the
series; wherever it conflicts with the ledger, Chapter 2 prevails, and narrative
convenience does not.
Author’s Statement
All numbers in the text were produced by exact-arithmetic scripts and can be
reproduced item by item; the higher-dimensional representations not wired in are stated
in the conventions of the library.
42
