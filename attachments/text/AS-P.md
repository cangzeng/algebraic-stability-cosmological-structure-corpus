<!-- text track of attachments/Algebraic Stability and Cosmological Structure P - The Real Reachable Charge Set and the KO Threshold of the Conical Index --- Closed Forms of the Frobenius-Schur Indicator and the Classification of Three Families.pdf
     sha256(pdf) = 6c67b2b8b6f7bb2fbfd42c57ac34d14332cad2070196882552eca73600fea97a
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume P of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure P The Real Reachable Charge Set and the KO
Threshold of the Conical Index — Closed Forms of
the Frobenius–Schur Indicator and the Classification
of Three Families
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 11, 2026
Abstract
Let Γ be a finite subgroup of SU(2), let the transverse section be the spherical
space form S3/Γ, and let the cone be flat. To every irreducible representation of
Γ one attaches a group-theoretic quantity Q(Γ, ρ), the chiral charge of the conical
defect.
The question studied here is not “whether Q can equal a given number” but the
finer question “which representation can carry that number”. To this end reality is
split into three layers: the character takes real values, the character is self-conjugate,
and the representation can be realised on a real vector space. The three layers are
separated by the Frobenius–Schur indicator ν: ν = 1 is real type, ν = 0 complex
type, ν = −1 quaternionic type. A conical-defect charge is eligible to be a real
geometric quantity only for a representation of real type, so the definable set is the
real reachable set R(Γ) = Q(RO(Γ)), not the set of all charges.
There are three main conclusions. First, the indicator has closed forms on all
three families: on a cyclic group ν(χj) = 1 exactly when n | 2j and 0 otherwise; on
a binary dihedral group the two-dimensional representations satisfy ν(ρj) = (−1)j
and all one-dimensional ones have ν = 1; the nine representations of the order120 exception satisfy ν(χk) = (−1)k for k = 0, . . . , 5 together with ν(χ6, χ7, χ8) =
(−1, 1, 1), that is, five real and four quaternionic types.
Second, the real reachable set is completely described. For a cyclic group it
is always one point or two; for a binary dihedral group the two-dimensional part
keeps only even j; for the exception it is five of the nine charges.
Third, 3 belongs to no real reachable set. This is stronger than “3 belongs to
no self-conjugate branch”, because real type is a proper subset of self-conjugate
type. The shape of the obstruction differs from family to family: on the cyclic
groups it is the discriminant 5176 = 23 ·647, on the binary dihedral groups a parity
contradiction, on the exception the bound 1079/1440 on five exact values.
The last chapter gives the KO reading: the correspondence between real representations and real vector bundles places R(Γ) inside the image of a KO group,
so the real reachability of Q is decided by ν and not by the numerical value. This
reading explains a phenomenon that is otherwise hard to understand: some charges
are attained exactly on complex representations and never on real ones.
1

Keywords: real reachable set; Frobenius–Schur indicator; self-conjugate representation;
quaternionic type; discriminant; conical defect charge
1
Introduction
There is a recurring divide in index theory: the numbers produced by a character table
and the numbers realisable geometrically are often not the same set. The divide does not
come from numerical precision but from the field of coefficients. A quantity computed
with complex coefficients and a quantity computed with real coefficients already separate
in group representation theory; only the manner of separation is not very visible.
Where it becomes visible is the Frobenius–Schur indicator. One and the same character χ may carry three different real structures: it may be realised on a real space (real
type, ν = 1), it may fail that yet possess a symmetry on a complex space (quaternionic
type, ν = −1), or it may not be self-conjugate at all (complex type, ν = 0). In all
three cases the character values may be real, so “look whether the value is real” cannot
distinguish the three.
This article pins that divide to one concrete quantity.
The chiral charge Q of a
conical defect is a weighted sum over the group with weight 1/(1 −cos φ). It is defined
for every irreducible representation ρ, but it corresponds to a real geometric quantity
only when ρ has real type—because in real geometry the chiral projector needs a real
complex structure, and the existence of that structure is precisely ν = 1.
The question therefore splits in two layers. The first, “can Q equal 3”, is a numerical
question. The second, “which representation can carry Q = 3”, is a structural question.
This article does only the second, at the price of redoing the first on the real-type subset.
The results differ widely across the three families, and that difference is itself part of
the content. The real reachable set of a cyclic group is tiny (one or two points), because
the self-conjugacy condition n | 2j already pins j to two values, and both of them turn out
to be real type. The real reachable set of a binary dihedral group is “half” of a parameter
family, because ν(ρj) = (−1)j keeps only even j. The exception has no parameter at all;
it must be computed term by term, and five of the nine come out real.
Three threads run through the text. The first is a closed form for ν: all three families
admit an explicit ν, and the three closed forms have different sources (roots of unity for
the cyclic case, the class of g2 for the dihedral case, the class map for the exception). The
second is a complete description of the real reachable set: each family yields an equality,
not an inclusion. The third is the exclusion of 3: three families, three tools, and no tool
can be exchanged for another.
One discipline applies throughout: real type is treated as a threshold, not as a conclusion. A threshold means that representations with ν̸ = 1 are excluded while those
with ν = 1 still have to be checked one by one. This differs from “self-conjugate means
excluded”, which excludes in one layer; the threshold filters part and then inspects the
rest.
The structure is as follows. Chapter 2 defines the three layers of reality and the FS
indicator; Chapters 3–5 treat the three families and give closed forms for ν; Chapter 6
states the main theorem; Chapter 7 gives the counts and the lattice structure; Chapter 8
gives the KO reading; Chapter 9 concludes; the appendices give the machine protocol,
the list of counterexamples, the symbol table, the criterion card, the recomputation
conventions, the dependency graph and the data tables.
2

This section closes with the language used below and the sources of a few facts; the
numbering agrees with the bibliography. [1] The original paper of Frobenius and Schur
is the source of the trichotomy of real representations; [2] Serre and [3] Isaacs give the
standard criteria for self-conjugacy, real type and quaternionic type; [4] the Cliffordmodule paper of Atiyah, Bott and Shapiro is the starting point of KO periodicity; [5] the
K-theory course of Karoubi treats real K-groups and indices; [6] McKay and [7] Slodowy
supply the correspondence between finite subgroups and Dynkin diagrams; [8] Fulton and
Harris are the language of representation theory; [9] Bär and [10] Atiyah–Patodi–Singer
give the spectral symmetry of the Dirac operator on space forms; [11] “K-theory and
Reality” of Atiyah gives KR theory; [12] the representation theory of compact Lie groups
by Bröcker and tom Dieck treats the classification of real structures; [13] the arithmetic
course of Serre gives discriminants and square classes. These thirteen items serve only to
locate the background; no assertion below depends on the proof details of any of them.
2
Three Layers of Reality and the Frobenius–Schur
Indicator
2.1
The three layers
Let Γ be finite, let ρ be an irreducible complex representation, χ = χρ, d = χ(e). Three
conditions strengthen one another.
Table 2.1: The three layers
Layer
Condition
Notation
one
χ takes real values
χ = χ pointwise
two
χ is self-conjugate
ρ ∼
= ρ∗
three
ρ is realisable on a real space
ν(ρ) = 1
Three rows. The first layer is a numerical condition, the second a representationtheoretic one, the third a geometric one.
The relation among them is strict inclusion:
third layer ⊂second layer ⊂first layer.
Table 2.2: One example for each layer
Example
Layer one
Layer two
Layer three
χ1 of Z4
no
no
no
the two-dimensional
representation of Q8
yes
yes
no (ν = −1)
the sign representation of Z2
yes
yes
yes (ν = 1)
Three rows. The second row is the class this article cares about most: the character
is everywhere real and self-conjugate, yet the representation cannot be realised on a real
space. Its existence shows that the first two layers do not suffice to decide the third.
3

layer one: χ real-valued
layer two: self-conjugate
layer three: ν = 1
real type
Z4: χ1, real-valued only
Q8: self-conjugate, not real
Z2: sign, real type
Figure 2.1: The three layers as nested sets. The outer box collects the representations whose
character is real-valued, the middle box the self-conjugate ones, the inner box the representations
of real type, those carrying ν = 1. The three examples sit where they belong: χ1 of Z4 only
in the outer band, the two-dimensional representation of Q8 in the middle band, the sign
representation of Z2 in the core. The picture is a set diagram, not a metric one: what it records
is the strictness of the two inclusions.
2.2
The FS indicator
Definition. ν(ρ) = 1
|Γ|
P
g∈Γ χρ(g2).
Proposition 2.1 (Frobenius–Schur). ν(ρ) ∈{1, 0, −1}, and ν = 1 exactly when ρ has a
real structure; ν = −1 exactly when ρ has a quaternionic structure; ν = 0 exactly when ρ
is not self-conjugate.
The content preserved: the two-way equivalence stated in “Frobenius–Schur”: both
directions hold on the given class, and dropping either leaves a one-sided implication.
Easily misread as: using one direction alone as a sufficient condition.
This is the conclusion of Frobenius and Schur (1896); for a modern statement see
Serre or Isaacs. Only the three-valued conclusion and its discriminating meaning are
used below; the proof is not repeated.
Table 2.3: The three values of ν
ν
Structure
Is χ real-valued
1
real
yes
0
complex
no
−1
quaternionic
yes
Three rows. The third row is “real-valued but not real structure”, and it is where the
threshold of this article sits.
2.3
Why three layers are necessary
With the first layer alone, χ1 of Z4 would be misjudged as usable (its values on g and g3
are conjugate in pairs, and some sums come out real). With the second layer alone, the
4

two-dimensional representation of Q8 would be misjudged as usable (it is self-conjugate
and Q = 1/16 is real).
Table 2.4: Misjudgements avoided by the layers
Used alone
Misjudged object
Consequence
layer one
χ1 of Z4
a complex value taken for a real one
layer two
the two-dimensional representation
of Q8
a quaternionic type taken for a real one
all three
none
the threshold is correct
Three rows.
The Q8 of the second row is the smallest example showing that the
stratification is necessary: 4m = 8, m = 2, the two-dimensional representation is unique
and ν = −1.
2.4
The real reachable set
Definition. R(Γ) = { Q(Γ, ρ) : ρ irreducible, ν(ρ) = 1 }.
R(Γ) is the real reachable set. Correspondingly, the set of all Q values with ν̸ = 1
together with R(Γ) is written Rall(Γ).
Table 2.5: Three reachable sets
Set
Definition
R(Γ)
only those ρ with ν = 1
Rsc(Γ)
only the self-conjugate ρ
Rall(Γ)
all ρ
Three rows. They satisfy R(Γ) ⊂Rsc(Γ) ⊂Rall(Γ), and the main conclusion of this
article concerns the smallest.
2.5
Relation to the complex reachable set
The complex case has no ν threshold, so Rall(Γ) is the complex reachable set. The main
theorem of Chapter 6 holds on R(Γ) and fails on Rall(Γ)—this is shown by the example
of Chapter 5: 3 is attained on a complex representation of the cyclic group of order 73.
Table 2.6: Whether 3 belongs
Set
Does 3 belong
R(Z73)
no
Rall(Z73)
yes
Two rows. Their difference is the motive of the whole article: the threshold keeps 3
outside, while the numbers themselves allow 3.
2.6
ν is linear; the trichotomy holds only on irreducibles
Regard ν as a functional on the space of class functions: ν(χ) = (1/N) P
g χ(g2). It is
linear.
5

Table 2.7: Values of ν
Object
Value of ν
irreducible χ
1, 0 or −1
general combination
any rational number
χ = triv ⊕ρ
1 + ν(ρ)
Three rows. The third row, 1 + ν(ρ), can equal 0, 1 or 2, so the trichotomy fails at
once on reducible objects.
Table 2.8: Combinations and their indicators
Combination
ν
Comment
triv ⊕ρ (ν = 1)
2
two real types added
triv ⊕ρ (ν = 0)
1
looks real but is not
triv ⊕ρ (ν = −1)
0
looks complex but is not
Three rows. The second row is the misreading this article guards against: ν = 1 does
not certify that the object is of real type, only that this layer is passed.
This linearity has one immediate use: ν can be summed class by class. The nine
values of Chapter 5 are computed exactly so—add the contribution of each class to g2
and divide by 120.
Table 2.9: Two linear functionals
Quantity
Definition
Linear
Q
(1/N)P
χ/(1 −a)
yes
ν
(1/N)P
χ(g2)
yes
Two rows. Both are “sum a character against a weight function”, one with 1/(1 −a)
and one with the pullback along g 7→g2. The difference is that the weight of Q is a real
function while the weight of ν is a self-map of the group.
2.7
Threshold and index
The difference between real and quaternionic type shows up at the level of indices as
integrality versus half-integrality.
Table 2.10: Indices and degeneracies
Structure
Index values
Degeneracy of the spectrum
real type
integers
no forced degeneracy
quaternionic type
half-integers (Kramers)
double degeneracy
Two rows. The “half-integers” of the second row come from the anti-self-adjoint real
operator J (J2 = −1) supplied by the quaternionic structure; it anticommutes with the
Dirac operator, so the spectrum is paired.
Table 2.11: What Kramers degeneracy does not change
Quantity
Affected by Kramers
η (signed sum of the spectrum)
no (pairs cancel to zero)
Q (weighted sum)
no (the weight is a class function)
6

Two rows. This says the threshold of this article is not spectral but representationtheoretic: Kramers degeneracy changes the multiplicities of the spectrum, not the value
of Q.
Table 2.12: Type of threshold per layer
Layer
Type of threshold
one (χ real-valued)
numerical
two (self-conjugate)
representation-theoretic
three (ν = 1)
representation-theoretic and geometric
Three rows. The third row is the layer used in this article.
3
Cyclic Groups
3.1
Closed form for ν
Theorem 3.1 (FS indicator of a cyclic group). Let Γ = Zn and let χj be the j-th onedimensional character. Then ν(χj) = 1 if n | 2j, and ν(χj) = 0 otherwise.
The content preserved: the branch that holds under the stated hypotheses of “closed
form for ν”. Easily misread as: an unconditional conclusion once the hypotheses are
dropped.
Proof. χj(g2
k) = ω2jk, hence P
k χj(g2
k) = P
k ω2jk, and this sum equals n when n | 2j and
0 otherwise (geometric series with ratio a root of unity different from 1). Dividing by n
gives the claim.
Table 3.1: Four instances of the cyclic indicator
n
j
n | 2j
ν
4
0
yes
1
4
1
no
0
4
2
yes
1
5
1
no
0
Four rows. The second and fourth rows show that an even n has two real types while
an odd n has only one (j = 0).
Table 3.2: Counts by parity
Parity of n
Number with ν = 1
Number with ν = 0
odd
1
n −1
even
2
n −2
Two rows. A one-dimensional representation takes only 1 and 0, never −1: its values
are roots of unity, and when self-conjugate they lie in {±1}, hence the type is real.
3.2
The real reachable set
Corollary 3.2 (Real reachable set of Zn). R(Zn) is exactly the following one or two
points: for odd n, R = {−(n2 −1)/(12n)}; for even n, R = {−(n2 −1)/(12n), (n2 +
2)/(24n)}.
7

The content preserved: the branch that holds under the stated hypotheses of “the
real reachable set”. Easily misread as: an unconditional conclusion once the hypotheses
are dropped.
Proof. By Theorem 3.1 and the layer inclusions of Section 2.1, the j with ν = 1 are
exactly j = 0 and (for even n) j = n/2. Substituting into the closed form of the charge
gives the claim.
Table 3.3: Small cyclic cases
n
R(Zn)
Cardinality
2
−1/8, 1/8
2
3
−2/9
1
4
−5/16, 3/16
2
5
−2/5
1
Four rows. The second row, n = 3, has a single value, consistent with “n odd”.
Table 3.4: Two orders side by side
Quantity
n = 5
n = 6
negative branch
−2/5
−35/72
positive branch
—
19/72
cardinality
1
2
Three rows. The positive branch at n = 6 comes from (36+2)/144 = 38/144 = 19/72.
3.3
Characterisation for general q
Proposition 3.3 (Real reachability of q). A rational number q belongs to R(Zn) exactly
when q = −(n2 −1)/(12n), or (n even and) q = (n2 + 2)/(24n).
The content preserved: the two-way equivalence of “real reachability of q”: both
directions hold on the given class, and dropping either leaves a one-sided implication.
Easily misread as: using one direction alone as a sufficient condition.
Proof. Read off directly from Corollary 3.2.
Table 3.5: When a given q is real reachable
q
Condition for q ∈R(Zn)
0
n = 1 (the trivial case)
1/4
n2 −6n + 2 = 0, discriminant 28, no integer solution
3
n2 −72n + 2 = 0, no integer solution
Three rows. The second row comes from the equation 6(n2 −1) = 12n · . . .: setting
(n2 + 2)/(24n) = 1/4 gives n2 + 2 = 6n, that is n2 −6n + 2 = 0, whose discriminant 28
is not a square. The third row is treated in Section 3.4.
This table shows how narrow the “nameability” of R(Zn) is: a given rational number
in general belongs to no R(Zn). This differs from Rall(Zn), which has n values for each n
and a much higher hit probability.
8

3.4
Excluding q = 3
Theorem 3.4 (Exclusion on cyclic groups). For every n ≥2, 3 /∈R(Zn).
The content preserved: the branch that holds under the stated hypotheses of “excluding q = 3”. Easily misread as: an unconditional conclusion once the hypotheses are
dropped.
Proof. The negative branch Q = −(n2 −1)/(12n) < 0̸ = 3. Set the positive branch equal
to 3:
n2 + 2
24n
= 3 ⇐⇒n2 −72n + 2 = 0.
The discriminant is 722 −8 = 5176 = 23 · 647 with 647 prime, hence not a perfect square
and there is no integer solution.
Table 3.6: The quadratic equation for 3
Quantity
Value
equation
n2 −72n + 2 = 0
discriminant
5176
factorisation
23 · 647
v2
3
Four rows. The 3 of the fourth row is odd, so 5176 is not a square (every valuation of
a square is even).
Table 3.7: Two independent criteria
Criterion
Result
v2(∆) = 3 odd
not a square
∆mod 16 = 8
not a square (squares mod 16 are 0, 1, 4, 9)
Two rows. Both criteria give the same conclusion and check each other independently.
3.5
Vertex and critical order
Proposition 3.5 (Concavity and vertex). Fix n. As a function of j, Q(Zn, χj) is strictly
concave with second difference −1/n; the vertex sits at j = n/2 (for even n) or j =
(n ± 1)/2 (for odd n), with value V (n) = (n2 + 2)/(24n) for even n and (n2 −1)/(24n)
for odd n.
The content preserved: the branch that holds under the stated hypotheses of “vertex
and critical order”. Easily misread as: an unconditional conclusion once the hypotheses
are dropped.
Proof. The quadratic 6j(n −j) has second difference −2; dividing by 12n gives −1/n.
The vertex value follows by substitution.
Table 3.8: The vertex near the level 3
n
V (n)
Relation to 3
71
5043/1704 ≈2.9592
below
72
5186/1728 ≈3.0012
just above
73
5331/1752 ≈3.0431
above
9

Three rows. The second and fourth rows are the two neighbouring orders at which
the vertex passes 3; the crossing happens between 71 and 72.
Table 3.9: The crossing point
Quantity
Value
equation V (n) = 3
n2 −72n + 2 = 0
roots
36 ±
√
1294
positive root
≈71.972
Three rows. The third row shows that an integer order can only fall short or overshoot;
the vertex itself never lands on an integer order.
The relation of this proposition to Section 3.4 is: that section says 3 is not a value of
the vertex (the equation has no integer solution), this section says the vertex crosses 3 at
71.97. Together: 3 is blocked by the fact that the vertex falls at a non-integer order, not
by any shortage of size.
Table 3.10: Two statements combined
Statement
Basis
the vertex crosses 3 at 71.97
Proposition 3.5
no integer order has vertex value 3
Theorem 3.4
hence 3 /∈R(Zn)
the two combined
Three rows. The reasoning of the third row uses the unsolvability of one equation
once; it does not check every n.
3.6
Reachability of the non-real branches
For comparison: Rall(Zn) has n values, of which n−1 or n−2 are of non-real type. Those
non-real branches can attain 3.
Table 3.11: Complex branches attaining 3
n
3 ∈Rall
if so, j
73
yes
34 and 39
72
no
—
71
no
—
Three rows. The first row is the example given in detail in Chapter 5; here it serves
only as a contrast.
Table 3.12: Cardinalities at order 73
Set
Cardinality at n = 73
Contains 3
R
2
no
Rall
73
yes
Two rows. The second column contrasts 2 with 73: the threshold cuts away 71 values.
This contrast is the most intuitive sentence of the article: at order 73 the reality
threshold removes 71 values, and among the removed ones there is exactly one equal to
3.
10

3.7
Prime order
For n = p an odd prime, ν = 1 only for j = 0 (Theorem 3.1: p | 2j requires p | j, and
inside 0 ≤j < p only j = 0).
Table 3.13: Prime orders
p
R(Zp)
Cardinality
3
−2/9
1
5
−2/5
1
7
−4/7
1
73
−444/73
1
Four rows. The third row comes from −(49 −1)/84 = −48/84 = −4/7. The fourth
comes from −(5329 −1)/876 = −5328/876, reduced by 12 to −444/73 ≈−6.082.
Table 3.14: The reduced values
p
−(p2 −1)/(12p)
3
−8/36 = −2/9
5
−24/60 = −2/5
73
−5328/876 = −444/73
Three rows. The reduction in the third row uses 12: 5328 = 12·444 and 876 = 12·73.
At prime order the real reachable set has a single negative value, so 3 cannot be
attained—this is more obvious at prime order than in general.
Table 3.15: All odd primes at once
p
Maximum of R(Zp)
Can it be 3
any odd prime
−(p2 −1)/(12p) < 0
no
One row. It covers all odd primes at once, with no case check.
3.8
The cyclotomic viewpoint
The one-dimensional characters of Zn take values in the cyclotomic field Q(ζn). The
self-conjugacy condition n | 2j is equivalent to “the values of χj lie in the real subfield
Q(ζn + ζ−1
n )”.
Table 3.16: Fields of definition
Object
Field
Dimension
values of χj
Q(ζn)
φ(n)
self-conjugate χj
Q(ζn)+
φ(n)/2
real-type χj
Q
1
Three rows. The “Q” of the third row is what the article uses: a real-type character
takes only ±1, hence lies in the rational field.
Table 3.17: Value sets
Case
Values of χ
ν
j = 0
{1}
1
j = n/2 (n even)
{±1}
1
other
contains a non-real root of
unity
0
11

Three rows. The value set {±1} of the second row is the signature of a one-dimensional
real type:
a one-dimensional representation has real type exactly when it is a sign
representation.
This viewpoint explains why the cyclic ν never takes −1:
the image of a onedimensional real type is {±1} ⊂R, and there is no room for a quaternionic structure.
Table 3.18: Which values occur per family
Family
Possible ν
Reason
Zn (one-dimensional)
1, 0
image cyclic, no quaternionic structure
2Dm (two-dimensional)
1, −1
a two-dimensional representation can carry
one
2I
1, −1
as above
Three rows. The difference between the second and third rows marks the border with
the preceding paper: only representations of dimension two and above can produce −1.
3.9
The integrality obstruction: one step beyond the discriminant
Section 3.4 excluded 3 with the discriminant 5176. This section gives a stronger statement: R(Zn) contains no integer at all.
Proposition 3.6 (Integrality obstruction). Let n ≥2. Then R(Zn) ∩Z = ∅.
The content preserved: the branch that holds under the stated hypotheses of “the integrality obstruction”. Easily misread as: an unconditional conclusion once the hypotheses
are dropped.
Proof. Two branches.
Negative branch: Q = −(n2 −1)/(12n).
Suppose it equals an integer m.
Then
12n | n2 −1, hence n | n2 −1. Since n | n2, we get n | 1, contradicting n ≥2.
Positive branch: Q = (n2 + 2)/(24n). Suppose it is an integer. Two cases.
n even: write n = 2k, then n2 + 2 = 4k2 + 2 ≡2 (mod 4), so 4 ∤(n2 + 2), while
4 | 24n; hence 24n ∤(n2 + 2).
n odd: n2 + 2 is odd, so 8 ∤(n2 + 2), while 8 | 24n; hence 24n ∤(n2 + 2).
Neither case can occur.
Table 3.19: Three shapes of the obstruction
Branch
Numerator
Minimal factor obstruction of the
denominator
negative
n2 −1
n and n2 −1 are coprime
positive (n even)
n2 + 2 ≡2 (mod 4)
4 | 24n
positive (n odd)
n2 + 2 odd
8 | 24n
Three rows. The three shapes in the second column are mutually different, which is
why the proof splits three ways.
Corollary 3.7. For n ≥2, 3 /∈R(Zn).
The content preserved: the branch that holds under the stated hypotheses of “the integrality obstruction”. Easily misread as: an unconditional conclusion once the hypotheses
are dropped.
12

Proof. 3 is an integer; apply Proposition 3.6.
Table 3.20: Two tools, two strengths
Statement
Tool
Strength
3 /∈R(Zn)
discriminant 5176
weak (one value only)
R(Zn) ∩Z = ∅
divisibility
strong (all integers)
Two rows. The “strong” of the second row is accurate: it excludes every integer, not
only 3.
This deserves separate emphasis because it changes the status of Section 3.4: 5176 is
no longer “the tool that excludes 3” but “the arithmetic location where 3 misses”. The
former is logical, the latter arithmetic.
Table 3.21: What 5176 is still good for
Role of 5176
Necessary
excluding 3
not necessary (integrality already excludes)
locating the obstruction
necessary (it shows v2 = 3)
Two rows. The second row is the reason Section 3.4 is kept: the factorisation of 5176
shows the obstruction sits on the constant term, information that Section 3.9 cannot give.
Table 3.22: Small cases against the obstruction
n
Elements of R(Zn)
Integer
2
−1/8, 1/8
no
3
−2/9
no
4
−5/16, 3/16
no
5
−2/5
no
Four rows. All four are compatible with Proposition 3.6.
One boundary remains: Proposition 3.6 does not apply to n = 1 (the trivial group),
where Q = 0 is an integer. So the hypothesis “contains no integer” needs n ≥2, not
n ≥1.
Table 3.23: The trivial group as the only exception
n
R(Zn)
Integrality
1
{0}
contains an integer (exception)
n ≥2
one or two points
no integer
Two rows. The first row is the only exception; the article assumes n ≥2 throughout.
4
The Binary Dihedral Groups
4.1
Structure
Let Γ = 2Dm of order 4m, generated by a (of order 2m) and b with b2 = am, bab−1 = a−1.
The elements fall into two kinds: ak (2m of them) and bak (2m of them).
13

Table 4.1: The a-values on 2Dm
Kind of element
Count
a(g)
ak (k̸ = 0, m)
2m −2
cos(πk/m)
a0 = e
1
1
am = −e
1
−1
bak
2m
0
Four rows.
The vanishing trace of the fourth row makes the b-classes contribute
nothing to the charge sum.
4.2
Closed form for ν
Theorem 4.1 (FS indicator of a binary dihedral group). For a two-dimensional representation ρj with 1 ≤j ≤m −1, ν(ρj) = (−1)j. For a one-dimensional representation,
ν = 1.
The content preserved: the branch that holds under the stated hypotheses of “closed
form for ν”. Easily misread as: an unconditional conclusion once the hypotheses are
dropped.
Proof. Two steps.
Step one, the class of g2. For g = ak, g2 = a2k. For g = bak, g2 = bakbak = b2a−kak =
b2 = am.
Step two, substitution.
χj(al) = 2 cos(2πjl/2m) = 2 cos(πjl/m), χj(bal) = 0,
χj(am) = 2 cos(πj) = 2(−1)j. Hence
X
g
χj(g2) =
2m−1
X
k=0
2 cos(2πjk/m) +
2m−1
X
k=0
2(−1)j.
The first sum equals 4m when m | j and 0 otherwise; since 1 ≤j ≤m −1 it is 0. The
second equals 4m(−1)j. Adding and dividing by 4m gives (−1)j.
Step three, the one-dimensional case. Let ψ(a) = ε, ψ(b) = β with ε2m = 1, β2 = εm.
Then ψ(g2) equals ε2k on ak and εm on bak, so
X
g
ψ(g2) =
X
k
ε2k + 2mεm.
For ε = 1 the two terms sum to 2m + 2m = 4m; for ε = −1 (with m even) ε2 = 1 gives
2m and εm = 1 gives 2m, again 4m. Dividing by 4m gives 1.
Table 4.2: Small dihedral cases
m
j
ν
Structure
2
1
−1
quaternionic
3
1
−1
quaternionic
3
2
1
real
4
2
1
real
Four rows. The first row is Q8: its only two-dimensional representation is quaternionic,
consistent with Section 2.3.
14

Table 4.3: The two shapes side by side
Group
ν for the two-dimensional ones
ν for the one-dimensional ones
2Dm
(−1)j
1
One row. The second column takes only ±1, never 0: every irreducible representation
of a binary dihedral group is self-conjugate (all characters are real).
4.3
The two-dimensional part of the real reachable set
Corollary 4.2. The two-dimensional part of the real reachable set is

[6j(2m −j) −4m2 + 1]/(24m) : 1 ≤j ≤m −1, j even

.
The content preserved: the two-way equivalence of “this item”: both directions hold
on the given class, and dropping either leaves a one-sided implication. Easily misread as:
using one direction alone as a sufficient condition.
Proof. By Theorem 4.1, ν = 1 exactly when j is even. Substitute into the closed form of
the charge.
Table 4.4: Even j and the values they give
m
Number of even j
Real reachable two-dimensional values
2
0
(empty)
3
1 (j = 2)
13/72
4
1 (j = 2)
3/32
5
2 (j = 2, 4)
see below
Four rows. For m = 2 the only allowed j is 1 (odd), so the two-dimensional part is
empty—the two-dimensional representation of Q8 is not real reachable.
Table 4.5: The two values at m = 5
m
j
Q
5
2
[6 · 2 · 8 −100 + 1]/120 = −3/120 = −1/40
5
4
[6 · 4 · 6 −100 + 1]/120 = 45/120 = 3/8
Two rows. Both values can be checked by the direct summation of Section 5.9.
A notable feature of this table: the two real reachable values at m = 5 are one negative
small number and one positive small number. So the real reachable set need not lie in a
short interval—it is selected by the parity of j, independently of magnitude.
4.4
The one-dimensional part
One-dimensional representations are all of real type (step three of Theorem 4.1), so all
one-dimensional charges enter the real reachable set.
Table 4.6: The three one-dimensional branches
Branch
Q
ε = 1, β = 1
−A(m) −1/4
ε = 1, β = −1
−A(m) + 1/4
ε = −1 (m even)
(2m2 + 1)/(48m)
15

Three rows, with A(m) = (4m2 −1)/(48m) > 0.
Table 4.7: The branches at three orders
m
First branch
Second branch
Third branch
3
−71/144
1/144
—
4
−37/64
−5/64
11/64
5
−53/80
−13/80
—
Three rows. The first and second branches always differ by 1/2.
4.5
Excluding 3
Theorem 4.3 (Exclusion on binary dihedral groups). For every m ≥2, 3 /∈R(2Dm).
The content preserved: the branch that holds under the stated hypotheses of “excluding 3”. Easily misread as: an unconditional conclusion once the hypotheses are dropped.
Proof. Split into the two-dimensional and the one-dimensional case.
Two-dimensional: by Corollary 4.2 only even j matter. Set Q = 3:
6j(2m −j) −4m2 + 1 = 72m ⇐⇒6j(2m −j) = 4m2 + 72m −1.
The left side is even, the right side is 4m2 + 72m (even) minus 1, hence odd. Even equals
odd, a contradiction.
One-dimensional: the first branch has Q < 0; setting the second equal to 3 gives
A(m) = −11/4 < 0, contradicting A > 0; setting the third equal to 3, (2m2+1)/(48m) =
3, gives 2m2 −144m + 1 = 0 with discriminant 20728 = 23 · 2591, and 2591 prime, so not
a square (v2 = 3 is odd).
Table 4.8: Tools per part
Part
Tool
Depends on ν
two-dimensional
parity
no (odd j already removed by ν)
first one-dimensional branch
sign
no
second one-dimensional
branch
sign
no
third one-dimensional branch
discriminant 20728
no
Four rows. The third column says something important: the parity contradiction
holds for every j and needs no prior ν filtering. So in this family ν does not help to
exclude; it only shrinks the real reachable set.
That distinction deserves to be stated plainly: in the cyclic family the ν threshold
compresses j from n values to one or two and is the main exclusion tool; in the dihedral
family ν removes only half, and exclusion still rests on parity and discriminants. The role
of ν differs between the two families.
4.6
Counting
Proposition 4.4 (Count for binary dihedral groups). Let m ≥2. Then |R(2Dm)| =
⌊(m −1)/2⌋+ 2 for odd m, m/2 + 2 for even m ≥4, and 2 for m = 2.
The content preserved: the branch that holds under the stated hypotheses of “counting”. Easily misread as: an unconditional conclusion once the hypotheses are dropped.
16

Proof. The number of even j in the two-dimensional part is ⌊(m−1)/2⌋(equal to (m−1)/2
for odd m and to m/2 −1 for even m).
One-dimensional part: for odd m the two
branches are distinct; for even m ≥4 the three branches are distinct (at m = 4 the
table of Section 4.4 gives the three different values −37/64, −5/64, 11/64). Adding gives
the first two formulas.
For m = 2 the two-dimensional part is empty and the three
one-dimensional branches merge into only −13/32 and 3/32, hence 2; both formulas fail
there.
Table 4.9: Counts for small m
m
Real reachable in dimension
two
Distinct one-dimensional values
Total
2
0
2
2
3
1
2
3
4
1
3
4
5
2
2
4
6
2
3
5
Five rows. The 0 of the second column is the Q8 case: no two-dimensional representation enters the real reachable set. The third column is 2 rather than 3 at m = 2 because
the second and third branches coincide there (both 3/32).
Table 4.10: The count formulas
Range of m
|R(2Dm)|
m odd
(m −1)/2 + 2
m even, m ≥4
m/2 + 2
m = 2
2
Three rows. Term by term: m = 3 gives 3, m = 4 gives 4, m = 5 gives 4, m = 6 gives
5, and m = 2 takes the special value 2, all consistent with the table above.
The point of the count is the sparsity it measures: |Rall(2Dm)| = (m −1) + 2 or
3, while |R(2Dm)| is about half of it. Sparsity costs hit probability, as already seen in
Section 3.3.
The exception m = 2 deserves a separate line, since it is the only member whose
two-dimensional part is completely empty. The only real reachable values of Q8 are two,
both from one-dimensional representations, and two mutually inverse ones give the same
3/32.
4.7
Consistency with the cyclic subgroup
2Dm contains Z2m = ⟨a⟩as a subgroup of index 2.
Restricting the two-dimensional
representation ρj to ⟨a⟩gives the sum of two one-dimensional characters, χj + χ−j (in
the notation of Z2m).
Table 4.11: Restriction and the indicator
Object
Restricted to ⟨a⟩
ν
ρj
χj ⊕χ−j
(−1)j
χj (on Z2m)
χj
1 if 2m | 2j
Two rows. The ν of the first row is (−1)j while that of the second is 1 or 0; they differ
because ν is not invariant under restriction.
17

Table 4.12: Operations and the indicator
Operation
Does it preserve ν
restriction to a subgroup
no
induction to a supergroup
no
tensor product
no
Three rows. All three say that ν is meaningful only on the original group and cannot
be transported along subgroups and supergroups the way the dimension can.
This has a concrete consequence: the (−1)j of Section 4.2 cannot be deduced from
the cyclic formula of Section 3.1. Looking only at the restriction yields “ν = 1 or 0”
and misses the quaternionic type. This is why Chapter 4 has to compute the class of g2
separately.
Table 4.13: Two routes to the indicator
Route
Conclusion
computing g2 directly (Section 4.2)
(−1)j
through the restriction to ⟨a⟩
at best 1 or 0
Two rows. The second row is the wrong route; it is listed so that “must be computed
separately” has concrete content.
5
The Exceptional Group 2.A5
5.1
Building the group and the data of the nine classes
Take the 120 unit quaternions: the 16 of the form (±1, ±1, ±1, ±1)/2; the 8 of the
form (±1, 0, 0, 0) together with their coordinate permutations; and the 96 obtained from
(±φ, ±1, ±1/φ, 0)/2 by even permutations with all sign choices, where φ = (1 +
√
5)/2.
Table 5.1: Six checks on the group
Check
Result
closure under multiplication
14400 products, 0 failures
sum of real parts
exactly 0
conjugacy classes
9, of sizes 1, 1, 20, 20, 12, 12, 12, 12, 30
orthonormality
9 tables pairwise orthogonal, norm 1
dimensions
1, 2, 2, 3, 3, 4, 4, 5, 6
sum of squares
120
Six rows. The size sequence of the third row matches “nine classes are the nine vertices
of ˆE8” as stated in Section 2.1.
Angle and a-value of the nine classes:
Table 5.2: The nine classes
Class
Order
Size
φ
a = cos φ
1A
1
1
0
1
2A
2
1
π
−1
3A
3
20
2π/3
−1/2
6A
6
20
π/3
1/2
4A
4
30
π/2
0
5A
5
12
2π/5
(
√
5 −1)/4
5B
5
12
4π/5
−(
√
5 + 1)/4
10A
10
12
π/5
(
√
5 + 1)/4
10B
10
12
3π/5
−(
√
5 −1)/4
18

Nine rows. The fourth column gives the angle attached to the group-theoretic order
inside (0, 2π); the fifth is its cosine, which lies in Q(
√
5).
5.2
The class map g 7→g2
The definition of ν requires χ(g2), so one must first know into which class g2 falls.
Doubling the angle gives it.
Table 5.3: Squares of the nine classes
Class of g
φ
2φ mod 2π
Class of g2
1A
0
0
1A
2A
π
0
1A
3A
2π/3
4π/3
3A
6A
π/3
2π/3
3A
4A
π/2
π
2A
5A
2π/5
4π/5
5B
5B
4π/5
8π/5
5A
10A
π/5
2π/5
5A
10B
3π/5
6π/5
5B
Nine rows. The third column stays inside (0, 2π); the fourth is read off from the
angle-to-class correspondence.
Three points can be checked. First, squaring sends an element of order 2m to one
of order m, so classes of order 10 go to classes of order 5, order 6 to order 3, order 4 to
order 2. Second, the two classes of order 5 are exchanged (5A2 lies in 5B). Third, the
two classes of order 10 go to the two classes of order 5 in the direction opposite to the
exchange of 5A and 5B.
Table 5.4: Structure of the squaring map
Sending
Image class
Multiplicity
1A, 2A →1A
1
2 classes
3A, 6A →3A
1
2 classes
4A →2A
1
1 class
5A →5B, 5B →5A
2
an exchange
10A →5A, 10B →5B
2
one each
Five rows. The third column is the number of image classes, the fourth the structure
of the map.
Hence
X
g
χ(g2) = 1 · χ(1A) + 1 · χ(1A) + 30 · χ(2A) + 20 · χ(3A)
+ 20 · χ(3A) + 12 · χ(5B) + 12 · χ(5A) + 12 · χ(5A) + 12 · χ(5B),
that is
X
g
χ(g2) = 2χ(1A) + 30χ(2A) + 40χ(3A) + 24χ(5A) + 24χ(5B).
19

Table 5.5: Weights of the squared classes
Class
Class of g2
Weight (size times multiplicity)
1A
1A
1
2A
1A
1
3A
3A
20
6A
3A
20
4A
2A
30
5A
5B
12
5B
5A
12
10A
5A
12
10B
5B
12
Nine rows. Merging by image class gives the displayed sum: 2χ(1A) + 30χ(2A) +
40χ(3A) + 24χ(5A) + 24χ(5B).
5.3
The nine character tables
Write λ = (1 +
√
5)/2, µ = (1 −
√
5)/2, so λ + µ = 1 and λµ = −1. The first six tables
come from Chebyshev polynomials: χk(g) = Uk(a(g)). The last three are the Galois
conjugates of χ1 and χ2 (interchanging λ and µ) and the tensor product χ1 ⊗χ6.
Table 5.6: The nine characters on the nine classes
Class
1A
2A
3A
6A
4A
5A
5B
10A
10B
χ0 (d = 1)
1
1
1
1
1
1
1
1
1
χ1 (d = 2)
2
−2
−1
1
0
−µ
−λ
λ
µ
χ2 (d = 3)
3
3
0
0
−1
µ
λ
λ
µ
χ3 (d = 4)
4
−4
1
−1
0
−1
−1
1
1
χ4 (d = 5)
5
5
−1
−1
1
0
0
0
0
χ5 (d = 6)
6
−6
0
0
0
1
1
−1
−1
χ6 (d = 2)
2
−2
−1
1
0
−λ
−µ
µ
λ
χ7 (d = 3)
3
3
0
0
−1
λ
µ
µ
λ
χ8 (d = 4)
4
4
1
1
0
−1
−1
−1
−1
Nine rows. Checked: all 81 equalities of ⟨χi, χj⟩= (1/120) P
t |Ct|χi(t)χj(t) hold, and
P
ρ dρχρ(g) = 0 holds for the eight non-identity classes.
5.4
The nine values of ν
Substituting the weights of Section 5.2:
Table 5.7: Nine indicators
ρ
2χ(1A)
30χ(2A)
40χ(3A)
24χ(5A) + 24χ(5B)
Sum
ν
χ0
2
30
40
24
120
1
χ1
4
−60
−40
−24
−120
−1
χ2
6
90
0
24
120
1
χ3
8
−120
40
−48
−120
−1
χ4
10
150
−40
0
120
1
χ5
12
−180
0
48
−120
−1
χ6
4
−60
−40
−24
−120
−1
χ7
6
90
0
24
120
1
χ8
8
120
40
−48
120
1
Nine rows. The fourth row uses 24(µ+λ) = 24·1 = 24 and the fifth 24(−λ−µ) = −24.
20

Table 5.8: Types of the nine
ρ
d
ν
Structure
χ0
1
1
real
χ1
2
−1
quaternionic
χ2
3
1
real
χ3
4
−1
quaternionic
χ4
5
1
real
χ5
6
−1
quaternionic
χ6
2
−1
quaternionic
χ7
3
1
real
χ8
4
1
real
Nine rows. Five real types, four quaternionic, none complex—every character of 2I is
real-valued.
5.5
Why the first six are (−1)k
That the first six give ν = (−1)k is not seven coincidences but a fact of SU(2) representation theory restricted to a finite subgroup.
Proposition 5.1. Let Vk be the irreducible representation of SU(2) of dimension k + 1.
Then Vk is of real type for even k and of quaternionic type for odd k.
The content preserved: the branch that holds under the stated hypotheses of “why the
first six are (−1)k”. Easily misread as: an unconditional conclusion once the hypotheses
are dropped.
Proof. The weights of Vk are −k, −k + 2, . . . , k. Vk is self-conjugate (the centre −1 acts
on Vk by (−1)k, consistent with the symmetry of the weight list). The existence of a real
structure is decided by whether the weight 0 occurs: for even k the weight 0 is present
and real pairings of weights build a real structure; for odd k there is no zero weight, and
any self-conjugate structure is incompatible with the centre of the weight lattice, leaving
only a quaternionic structure.
Table 5.9: Weight zero and the type
k
Dimension
Weight 0 present
Structure
0
1
yes
real
1
2
no
quaternionic
2
3
yes
real
3
4
no
quaternionic
4
5
yes
real
5
6
no
quaternionic
Six rows.
The third and fourth columns are perfectly synchronised, which is the
content of the proposition.
Table 5.10: The indicator under restriction
Restriction
Does it preserve ν
SU(2) →Γ
yes, because ν is a sum of χ(g2) independent of the group size
One row, explained in the second column: ν is defined by a self-map of the group
(g 7→g2), so any restriction to a subgroup preserves it.
21

This property lets the ν of the first six be read off without the weights of Section 5.2.
The last three are different: χ6 and χ7 are Galois conjugates and χ8 is a tensor product,
so none of them lies in the restricted image of SU(2) and all three must be computed
with the table.
Table 5.11: Two sources of ν
Table
Comes from SU(2)
Source of ν
χ0, . . . , χ5
yes
Proposition 5.1
χ6, χ7
no
weights of Section 5.4
χ8
no
weights of Section 5.4
Three rows. The second column is the border between “can skip the computation”
and “cannot”.
5.6
The five values of the real reachable set
Table 5.12: The five real reachable charges
ρ
d
Q (denominator 1440)
Numerical value
χ0
1
−1079
−0.7493
χ2
3
−405
−0.2813
χ4
5
125
0.0868
χ7
3
171
0.1188
χ8
4
244
0.1694
Five rows. These five values are R(2I).
Table 5.13: Size and range
Quantity
Value
|R(2I)|
5
max R(2I)
61/360 ≈0.1694
min R(2I)
−1079/1440 ≈−0.7493
max |Q|
1079/1440
Four rows. The third row is the largest absolute value among the negative ones, the
fourth the largest absolute value among all nine (equal, since the smallest is χ0).
Against the nine values of Rall(2I):
Table 5.14: Real versus all
Set
Cardinality
Largest absolute value
R(2I)
5
1079/1440
Rall(2I)
9
1079/1440
Two rows. The largest absolute value is the same (both given by χ0), but the cardinality drops from 9 to 5.
5.7
Exclusion
Theorem 5.2 (Exclusion on the exception). 3 /∈R(2I).
The content preserved: the branch that holds under the stated hypotheses of “exclusion”. Easily misread as: an unconditional conclusion once the hypotheses are dropped.
22

Proof. By Section 5.6, the five values of R(2I) all lie in [−1079/1440, 244/1440], and 3 is
not among them.
Table 5.15: The bounding interval
Lower bound
Upper bound
Is 3 inside
−1079/1440
244/1440
no
One row. The upper bound is 244/1440 rather than 171/1440 because the largest of
the five is χ8 with 244/1440.
Note that misusing the six quaternionic values would give the looser bound 306/1440;
the threshold tightens the upper bound from 306 to 244, though both are far below 3.
That is the actual work of the threshold in this family: it does not change the conclusion,
it tightens the bound.
Table 5.16: The bound before and after
Set
Upper bound (numerator)
Rall(2I)
306
R(2I)
244
Two rows. The difference of 62 in the second column is exactly the part removed by
the threshold.
5.8
What the four quaternionic values mean
The four quaternionic values are −730 for χ1, −116 for χ3, 306 for χ5 and 134 for χ6.
Table 5.17: The four quaternionic charges
ρ
d
ν
Q (denominator 1440)
χ1
2
−1
−730
χ3
4
−1
−116
χ5
6
−1
306
χ6
2
−1
134
Four rows. The absolute values of the four are spread widely: from 116 to 730.
Table 5.18: Real five against quaternionic four
Property
Real five
Quaternionic four
largest absolute value
1079
730
largest positive value
244
306
signs
three negative, two positive
two negative, two positive
Three rows. The 1079 of the second column comes from χ0 (real type), the 306 of the
third from χ5 (quaternionic type).
One fact deserves attention: the largest positive value among the nine, 306/1440,
belongs to a quaternionic type. A search of the form “find the largest positive value”
would mistake a representation that cannot be realised on a real space for the best carrier.
Table 5.19: Two search targets
Search target
Result
Inside R
largest positive value
χ5 (306)
no
largest absolute value
χ0 (−1079)
yes
23

Two rows. The first row is the error made by looking at values only; the second is the
case where looking at absolute values happens to be right.
This also shows the direction of the threshold: it does not delete extremes, it deletes
the class that cannot be realised. The 306 of χ5 and the −1079 of χ0 are of the same
order of magnitude, and the threshold does not delete the latter.
5.9
A complete class-by-class check
Take χ7 (d = 3, ν = 1) as an example and recompute −171/1440 from scratch.
Table 5.20: Class-by-class recomputation for χ7
Class
|C|
χ7
1 −a
Contribution |C|χ/(1 −a)
2A
1
3
2
3/2
3A
20
0
3/2
0
6A
20
0
1/2
0
4A
30
−1
1
−30
5A
12
λ
(5 −
√
5)/4
12λ(5 +
√
5)/5
5B
12
µ
(5 +
√
5)/4
12µ(5 −
√
5)/5
10A
12
µ
(3 −
√
5)/4
12µ(3 +
√
5)
10B
12
λ
(3 +
√
5)/4
12λ(3 −
√
5)
Eight rows. The identity class is omitted, the other eight are all listed.
The four irrational pairs simplify as follows:
5A :
λ(5 +
√
5) = (1+
√
5)(5+
√
5)
2
= 5 + 3
√
5,
×12
5 = 12 + 36
√
5
5 ;
5B :
µ(5 −
√
5) = (1−
√
5)(5−
√
5)
2
= 5 −3
√
5,
×12
5 = 12 −36
√
5
5 ;
10A :
12µ(3 +
√
5) = 6(1 −
√
5)(3 +
√
5) = −12 −12
√
5;
10B :
12λ(3 −
√
5) = 6(1 +
√
5)(3 −
√
5) = −12 + 12
√
5.
Table 5.21: The two pairs
Pair
Sum
5A + 5B
24
10A + 10B
−24
Two rows. The irrational parts of the two pairs cancel separately, consistent with the
preparation of Section 5.2.
Hence
S = 3/2+0+0−30+24−24 = −57/2,
Q = −S/240 = 57/480 = 19/160 = 171/1440,
in complete agreement with the table of Section 5.6.
Table 5.22: The intermediate quantities
Quantity
Value
S
−57/2
Q
19/160
numerator over 1440
171
Three rows. The third row uses 171 = 19 · 9 and 1440 = 160 · 9.
24

The value of this check is that it tests four things at once: the values of χ7, the four
1 −a factors, the class sizes, and the normalising constant 240. An error in any one of
them would prevent 19/160 from appearing.
Table 5.23: What an error would do
If the error is here
The result would
5A and 5B of χ7 interchanged
the irrational parts of S would not cancel
class size 12 written as 20
S would differ from −57/2
240 written as 120
Q would double
1 −a taken as 1 + a
a negative denominator would appear
Four rows. All four are detectable: the first three change the final rational number,
the fourth flips the sign of some contributions.
5.10
Quick checks of the other four real values
The same algorithm gives the other four real values.
Table 5.24: Sums and charges
ρ
S
Q
χ0
1079/6
−1079/1440
χ2
405/6
−405/1440
χ4
−125/6
125/1440
χ8
−244/6
244/1440
Four rows. χ0 has the largest S because its character is identically 1, so every term
attains the maximal value of 1/(1 −a).
Table 5.25: Why the signs are what they are
ρ
d
Sign of Q
Reason
χ0
1
negative
character everywhere positive
χ2
3
negative
the 5B and 10A terms are large
χ4
5
positive
the four terms 5A, 5B, 10A, 10B vanish
χ8
4
positive
the 2A term is positive and amplified by 30
Four rows. The vanishing terms of the third row are a structural feature of χ4: it is
0 on all four classes of order 5 and 10.
5.11
A second independent recomputation of ν
The nine values of Section 5.4 come from the class map, and Section 5.5 used the restriction from SU(2) to avoid the first six. This section closes both shortcuts: it recomputes
the nine tables from the class algebra and then sums ν(χ) = (1/120) P
g χ(g2) directly.
Step one, the class algebra.
Counting the integer structure constants KiKj =
P
k aijkKk of the nine classes gives a common eigenvector ω (with ωi = hiχi/d), normalised
at the identity class to d = (120/ P
i |ωi|2/hi)1/2; the result is 1, 2, 2, 3, 3, 4, 4, 5, 6.
Step two, the squaring map. Replace every element by its square (quaternion multiplication), sum weighted by the multiplicity of its class, and divide by 120. The results
for the nine tables are listed in Table 5.26.
25

Table 5.26: Independent recomputation of the nine indicators
Representation
Dimension
P
g χ(g2)
ν
Structure
χ0
1
120
+1
real
χ1
2
−120
−1
quaternionic
χ2
3
120
+1
real
χ3
4
−120
−1
quaternionic
χ4
5
120
+1
real
χ5
6
−120
−1
quaternionic
χ6
2
−120
−1
quaternionic
χ7
3
120
+1
real
χ8
4
120
+1
real
Nine rows. Every absolute value in the third column equals 120 and the sign is decided
by the values of χ on the classes; this is exactly why ν can only take ±1 and 0—and
the row of zeros is empty, so 2I has no complex type, consistent with the criterion of
Section 2.2 (ν = 0 exactly when χ differs from χ).
Three readings. First, five +1, four −1 and zero 0, term by term the same as the
count of Section 5.4 (five real, four quaternionic). Second, the five real types are exactly
χ0, χ2, χ4, χ7, χ8 with charge numerators −1079, −405, 125, 171, 244, and both the upper
bound 244/1440 and the lower bound −1079/1440 are read from this column, in agreement with Section 5.6. Third, χ6 shares ν = −1 with χ1 while χ8 has the opposite sign to
χ3 (+1 against −1), which shows that “the last three must each be computed separately”
is not a formality: Galois conjugation preserves ν, the tensor product changes it.
The relation of this recomputation to Section 5.5 deserves a sentence: that section
reads the first six off the weights of SU(2), which is structural; this section sums over every
element, which is computational. A structural argument explains why, a computational
one only says how much; the two meet on the same table, and the meeting point is the
third column above.
6
The Main Theorem
6.1
Statement
Theorem 6.1 (Exclusion of 3 from the real reachable set). Let Γ ⊂SU(2) be finite and
not isomorphic to 2T (order 24) or 2O (order 48). Then 3 /∈R(Γ).
The content preserved: the isomorphism type at the level of groups or modules: only
the isomorphism class is fixed, not the isomorphism map itself. Easily misread as: reading
it as a layer-by-layer isomorphism, a natural isomorphism, or an isomorphism that can
be written explicitly.
6.2
Proof
By the classification of finite subgroups, Γ is Zn, 2Dm or 2I.
Zn: by Corollary 3.2 and Theorem 3.4, R(Zn) is one or two points and none of them
equals 3.
2Dm: by Corollary 4.2 and Theorem 4.3, the two-dimensional part keeps only even j
while all j are excluded by the parity contradiction; the three one-dimensional branches
are excluded by sign and by the discriminant 20728.
2I: by Theorem 5.2, the five values of R(2I) are all below 0.17.
26

The three stretches are mutually independent: the first uses the discriminant 5176,
the second parity and the discriminant 20728, the third the nine indicators and five exact
values.
Table 6.1: The three families at a glance
Family
Shape of ν
Exclusion tool
Zn
1 or 0
discriminant 5176
2Dm
(−1)j and 1
parity and discriminant 20728
2I
(−1)k and (−1, 1, 1)
bound on five exact values
Three rows. The second column marks the difference from the preceding paper: that
paper needed only “self-conjugate or not”, this one needs the explicit shape of ν.
6.3
Strength of the theorem
Theorem 6.1 is stronger than “3 belongs to no self-conjugate branch”, because real type
is a proper subset of self-conjugate type.
Table 6.2: Two strengths
Statement
Set covered
Strength
3 /∈Rsc(Γ)
self-conjugate
weaker
3 /∈R(Γ)
real type
stronger
Two rows. The set of the second row is smaller, so “does not belong” is harder to
prove and the conclusion is stronger.
But strength is not free: proving Theorem 6.1 requires computing ν.
The extra
computation differs across families.
Table 6.3: The price per family
Family
Extra computation
Price
Zn
one divisibility condition
constant
2Dm
the class of g2
constant
2I
nine rows of weights
81 multiplications and additions
Three rows. The second column explains why Chapter 5 is the longest: a family
without parameters can only be computed item by item.
6.4
The two groups not covered
2T and 2O are not covered, for the same reason as in the preceding paper: their tables
are not computed here.
Table 6.4: The gap
Group
Order
Classes
Distribution of ν
(literature)
Status here
2T
24
7
unchecked
not computed
2O
48
8
unchecked
not computed
Two rows. The “unchecked” of the fourth column is deliberate: no unverified number
is quoted in this article.
27

Table 6.5: What could still be done
Group
If the number of ν = 1 is
Worst-case bound
2T
≤7
computable by the method of Section 6.2
2O
≤8
as above
Two rows. Both say “computable but not computed”, not “not computable”.
6.5
Why the threshold cannot be dropped
One may ask: since 3 is already excluded by the self-conjugacy layer, why compute ν at
all? The answer is in Section 2.5: the purpose of the threshold is not to exclude 3 but to
describe which representation can carry what.
Table 6.6: Which question needs ν
Question
Needs ν
can some representation attain 3
no (self-conjugacy suffices)
can a real representation attain 3
yes
the cardinality of R(Γ)
yes
Three rows. The third row is the real goal of this article: not to deny a number but
to describe a set.
Table 6.7: Which use needs the threshold
Use
Needs the threshold
excluding a single value
no
describing the reachable set
yes
matching with KO (Chapter 8)
yes
Three rows. The third row is the premise of the next chapter.
6.6
Where the three threads meet
Placing this article beside the two neighbouring ones in a single table shows where it sits.
Table 6.8: Three threads
Thread
Question asked
Tool
numerical
can Q equal 3
closed form of the charge
self-conjugate
can 3 come from a self-conjugate
representation
χ = χ
real type (here)
can 3 come from a real representation
ν = 1
Three rows. The sets of the three threads shrink in order: Rall ⊃Rsc ⊃R.
Table 6.9: Do the three threads hold on all families
Thread
Holds on all three families
Strongest obstruction
numerical
no (attainable at order 73)
none (3 is attainable)
self-conjugate
yes (except the two exceptional
groups)
discriminant 5176
real type
yes (except the two exceptional
groups)
discriminant 5176
Three rows. The second row of the second column says the numerical thread cannot
answer “no”; the third row says the self-conjugate thread can answer “yes”.
28

The difference between this article and the self-conjugate thread lies in the set covered,
not in the shape of the obstruction: both threads use the same discriminant 5176 on cyclic
groups, the same parity contradiction on binary dihedral groups, and the same table on
the exception. The only difference is whether the ν filter is placed in front.
Table 6.10: Two filters
Family
Filter of the self-conjugate thread
Filter of the real-type thread
Zn
n | 2j
n | 2j (the same condition)
2Dm
all self-conjugate
further ν = (−1)j = 1
2I
all self-conjugate
further ν = 1
Three rows. The first row says the two threads coincide completely on cyclic groups;
the second and third say the difference appears only where representations of dimension
two or more exist.
This observation has a methodological payoff: if only “can 3 be attained” matters, the
self-conjugate thread is enough; if “can real geometry carry 3” matters, ν must be added.
The difference between the two answers is exactly the counting difference of Chapter 7.
7
Counting and Lattice Structure
7.1
Counts for the three families
Table 7.1: Counts and sparsity
Family
|R(Γ)|
|Rall(Γ)|
Ratio
Zn (odd)
1
n
1/n
Zn (even)
2
n
2/n
2Dm (odd)
(m −1)/2 + 2
m + 1
about 1/2
2Dm (even, m ≥4)
m/2 + 2
m + 2
about 1/2
2I
5
9
5/9
Five rows. The fourth column is the sparsity: cyclic groups are sparsest, binary dihedral
about one half, the exception a bit more than half.
Table 7.2: Proportion of ν = 1
Family
Proportion with ν = 1
Zn
1/n or 2/n
2Dm
about 1/2
2I
5/9
Three rows. The second column depends on the group only, not on the values of
Q—so the threshold is a representation-theoretic threshold, unrelated to the geometric
quantity.
This table explains a phenomenon: if one picks a representation at random, the
probability of landing in the real reachable set falls with the order of the family. The
larger the cyclic order, the sparser the real reachable set; hence large cyclic groups have
very few real reachable values, consistent with “prime order gives one value” of Section 3.7.
29

7.2
The rank of RO(Γ)
The real representation ring RO(Γ) is a free abelian group whose rank equals the number
of real-type irreducible representations.
Table 7.3: Rank against cardinality
Family
rank RO(Γ)
|R(Γ)|
Difference (collisions)
Zn (odd)
1
1
0
Zn (even)
2
2
0
2Dm (odd)
(m −1)/2 + 2
same
0
2Dm (even, m ≥4)
m/2 + 3
m/2 + 2
1
2D2
4
2
2
2I
5
5
0
Six rows.
The difference of the fourth column comes from “two one-dimensional
representations giving the same charge”: for even m the second and third branches always
coincide, and for 2D2 three one-dimensional representations share 3/32.
Table 7.4: Representations against charges
Family
Number of real types
Number of distinct charges
2Dm (odd)
(m −1)/2 + 2
(m −1)/2 + 2
2Dm (even)
m/2 + 3
m/2 + 2
2D2
4
2
Three rows. The second column is the rank, the third is |R|; they differ only for even
m.
The case 2D2 deserves a separate line: four one-dimensional representations give two
values (−13/32 once, 3/32 three times), so rank RO = 4 while |R| = 2. This is the only
place in the article where a threefold coincidence survives the threshold.
Table 7.5: The four representations of 2D2
Representation
Q
ε = 1, β = 1
−13/32
ε = 1, β = −1
3/32
ε = −1 (two branches)
3/32
Three rows. The second and third rows share a value, and the third row corresponds
to two representations.
7.3
The linear extension of Q on RO
Q is defined on irreducible representations; extending linearly by dimension to RO(Γ)⊗Q
gives a linear functional.
Table 7.6: Values on the extension
Object
Value of Q
irreducible ρ (ν = 1)
a point of R(Γ)
integer combinations
rational numbers
Q-combinations
arbitrary real numbers
Three rows. The third row says that after extension the image of Q is no longer
discrete, so “reachable set” makes sense only for integer combinations.
30

Table 7.7: Properties of the functional
Question
Answer
is Q injective
no (collisions)
is Q surjective onto R
no
what is the kernel of Q
contains σ −ρ whenever the values agree
Three rows. The third row gives a known element of the kernel: the difference of the
two one-dimensional representations of Q8.
7.4
The real reachable set is not a lattice
An easy mistake: to assume that R(Γ) is closed under addition.
Table 7.8: Two sums that fall outside
Two values
Sum
Inside R(Γ)
−37/64 and −5/64 of 2D4
−42/64 = −21/32
no
−1079/1440 and 244/1440 of 2I
−835/1440
no
Two rows. Neither sum lies in R(Γ), so R(Γ) is not closed under addition and hence
is not a lattice.
Table 7.9: Which sets are lattices
Set
Lattice
Rall(Γ)
no
R(Γ)
no
Q(RO(Γ) ⊗Q)
yes (a linear subspace of R)
Three rows. The “lattice” of the third row means a linear space, not a set of lattice
points.
This echoes Section 2.6: both Q and ν are linear, but the condition “ν = 1” is discrete,
so linearity and discreteness cannot hold together.
7.5
Asymptotics of the sparsity
The ratios of Section 7.1 can be read as functions of n or m.
Table 7.10: Limits
Family
Ratio
Limit as n or m →∞
Zn (odd)
1/n
0
Zn (even)
2/n
0
2Dm (odd)
((m −1)/2 + 2)/(m + 1)
1/2
2Dm (even)
(m/2 + 2)/(m + 2)
1/2
2I
5/9
(no parameter)
Five rows.
The limits in the second column show that the two families behave
completely differently: cyclic groups go to zero, binary dihedral groups to one half.
Table 7.11: Where the sparsity comes from
Family
Source of the sparsity
Zn
the self-conjugacy condition n | 2j leaves only 1 or 2 values of j
2Dm
ν = (−1)j leaves only half
31

Two rows. The condition of the second row is a divisibility, that of the third a parity,
and the difference in strength is the difference in limits.
This has a testable consequence: at large order, a randomly chosen representation
has real reachable probability tending to zero for cyclic groups and to one half for binary
dihedral groups. If someone reports “a special real reachable charge found on a large cyclic
group”, the report itself deserves suspicion—not because it is impossible, but because the
probability is so low that a computational error usually comes first.
Table 7.12: Two orders compared
Family
n or m
Ratio
Zn (even)
100
0.02
Zn (even)
1000
0.002
2Dm (odd)
101
0.5
Three rows. The second and third rows compare the same order of magnitude: 0.002
and 0.5 differ by two and a half orders of magnitude.
8
The KO Reading
8.1
RO and KO
There is a natural map from the real representation ring RO(Γ) to real K-theory
KO(BΓ): read a representation as a real vector bundle over Γ. Atiyah–Bott–Shapiro
relate this map to indices.
Table 8.1: The two rings
Object
Group
Rank
RO(Γ)
real representation ring
number of real-type irreducibles
KO(pt)
real K-theory
period 8
KO−n(pt)
the n-th
Z, Z/2, 0, Z, . . .
Three rows. The third column gives the concrete values of the eightfold period.
Table 8.2: The layers in KO terms
Layer
Corresponding KO class
χ real-valued
not guaranteed
χ self-conjugate
rationality in KO
ν = 1
integrality in KO
Three rows. The third row is the KO phrasing of the threshold of this article: real
type corresponds to integrality, quaternionic type to half-integrality (Kramers).
8.2
A KO reading of Q
As a weighted sum over the group, Q takes values in (1/(12N))Z. This denominator has
no necessary relation to the eightfold period of KO: the least common multiple of 12 and
8 is 24, and in the three families of this article the relation of N to 24 differs.
32

Table 8.3: Denominators and 24
Family
N
12N
Relation to 24
Zn
n
12n
contains 24 when 2 | n
2Dm
4m
48m
contains 24
2I
120
1440
contains 24
Three rows. The first row says that for odd cyclic order 12n does not contain 8, so
there is no direct correspondence with the KO period.
Table 8.4: Which quantities KO explains
Quantity
Denominator
Explains by KO
η-type index
1 or 2
yes (period 8)
Q
12N
no (denominator contains 3)
Two rows. The “no” of the second row is the boundary of this chapter: the fractional
nature of Q comes from the variation of the cone angle, not from the KO period.
8.3
The threshold in KO terms
Rewriting the three layers of Section 2.1 in KO language:
Table 8.5: The three layers again
Layer
KO statement
χ real-valued
the image of χ in KO0 is definable
χ self-conjugate
the image lies in the invertible part of KO0
ν = 1
the image lies in the integral part of KO0
Three rows. The third row is the layer used here.
Table 8.6: Two statements in KO language
Statement
In KO language
3 /∈R(Γ)
3 is not in the image of the integral part
3 ∈Rall(Γ)
3 lies in the image after complexification
Two rows.
Their difference is exactly the difference between “integral part” and
“complexification”.
The value of this phrasing is that it replaces “can the number be attained” by “in
which subgroup does the image lie”. The former needs a case-by-case check of numbers;
the latter only needs ν.
8.4
The boundary of the reading
This chapter offers a correspondence, not a theorem. The reason: Q is not an index of
KO; it merely shares the same threshold (ν) with the integrality condition of KO. Stating
this keeps the arithmetic conclusions of Chapter 6 independent of the KO reading.
Table 8.7: What depends on this chapter
Chapter
Depends on this chapter
Chapters 3–5
no
Chapter 6
no
Chapter 7
no
this chapter
yes (on itself)
33

Four rows. The first three rows are the entire quantitative content of the article.
Table 8.8: What a wrong reading would break
If the KO reading is wrong
Consequence
Chapter 6
none
Chapter 7
none
this chapter
fails
Three rows. The third row confines the risk of the reading to this chapter.
8.5
A spectral reading of the threshold
Why is real type the layer that “real geometry can carry”? The answer lies in Kramers
degeneracy.
Table 8.9: Two structures, two operators
Structure
Anti-self-adjoint operator
J2
Relation to D
real type
a real structure C exists
C2 = 1
CDC−1 = D
quaternionic type
J exists
J2 = −1
JDJ−1 = D
Two rows. The C of the second row is a conjugation-type real structure, the J of the
third a quaternionic unit.
For real type the chiral projectors P± = (1 ± γ)/2 commute with C, so P± maps real
sections to real sections and the trace of the index can be taken on real sections. For
quaternionic type J anticommutes with γ (since γ comes from the volume element and
its commutation with J is decided by the dimension), so P± does not commute with J
and there is no P±-invariant subspace of real sections.
Table 8.10: Traces on real sections
Structure
Does P± preserve real sections
Can the trace be taken there
real type
yes
yes
quaternionic type
no
no
Two rows. The second row is the spectral reading of the threshold: without a trace
there is no “real chiral charge”.
Table 8.11: Definition against meaning
Quantity
Real type
Quaternionic type
definition of Q
yes (real sum)
yes (complex sum)
geometric meaning
of Q
yes
no
Two rows. The first says Q is defined for both structures, the second that only real
type gives it a geometric meaning.
This reading echoes Section 2.7: Kramers degeneracy changes the multiplicities of the
spectrum without changing the value of Q; but it changes whether a trace can be taken
on real sections, and hence the status of Q. That is why the threshold is representationtheoretic rather than spectral.
34

8.6
Relation to the period 16
The SU(2) anomaly of Witten gives period 16: the generator of π4(SU(2)) = Z/2
disappears after 16 copies. This period acts on integer-valued indices.
Table 8.12: Three quantities and period 16
Quantity
Range
Constrained by 16
η-type index
Z or Z/16
yes
ν
{1, 0, −1}
no (no period)
Q
(1/(12N))Z
no
Four rows. The denominator 12N of the fourth row has no necessary relation to 16:
120 = 23 · 15 and 16 = 24 are not coprime; 12N = 1440 = 25 · 32 · 5 and 16 happens to
divide 1440 (1440/16 = 90), but that is an arithmetic coincidence rather than a structure,
and the values of Q are given by the rational denominator 12N and are not constrained
to multiples of 16.
Table 8.13: The 2-adic side
Family
12N
v2(12N)
Is 16 a divisor
Zn (n odd)
12n
2
no
Zn (n even)
12n
≥3
sometimes
2Dm
48m
4 + v2(m)
yes for even m
2I
1440
5
yes (1440/16 = 90)
Three rows of data. They answer in turn whether Q, ν and η are constrained by the
period of 16. The “yes” of the last row concerns the integrality of the index, not the value
of Q.
Table 8.14: Which statements hold
Statement
Correct
Reason
Q is constrained by 16
no
the denominator of Q contains 3
ν is constrained by 16
no
ν takes only three values
η is constrained by 16
yes
integrality of the index
Three rows. The “no” of the second and third rows says the quantities of this article
do not fall inside Witten’s framework.
8.7
The eightfold image of the three families
The eightfold period of KO groups the classification of real vector bundles by dimension
mod 8. The three families sit at different places in that period.
Table 8.15: Positions in the eightfold period
Family
Order of Γ
Order mod 8
KO type (if read by order)
Z1
1
1
KO0 = Z
Z2
2
2
KO1
2D2 = Q8
8
0
KO7
2I
120
0
KO7
Four rows. The third column is only the position “read by order”, not a strict KO
class; the column is offered as a reading, not as a conclusion.
35

KO0
KO1
KO2
KO3
KO4
KO5
KO6
KO7
period 8
of KO
order
mod 8
Z1
Z2
Q8
2I
Figure 8.1: The eightfold period of KO and the three families. The disc is cut into the eight
classes KO0, . . . , KO7; the inner ring fixes which class is read off from the order of Γ modulo 8.
The cyclic groups of order 1 and 2 sit in KO0 and KO1; the quaternion group Q8 = 2D2 and
the exceptional group 2I both have order divisible by 8 and land in KO7. The picture records
positions, not an isomorphism: it is the reading of Section 8.7, not a theorem.
Table 8.16: Counting the quaternionic types
Family
Number with ν = −1
Reading in KO
Zn
0
no non-real type (all one-dimensional are real)
2Dm
⌊(m −1)/2⌋
the number of quaternionic types
2I
4
the number of quaternionic types
Three rows. The second column is a direct count from Chapters 3–5.
Table 8.17: Formulas for ν = −1
Family
Number with ν = −1
Zn
0
2Dm
⌊(m −1)/2⌋(the number of odd j)
2I
4
36

Three rows.
The second row comes from counting the odd integers among j =
1, . . . , m −1: (m −1)/2 for odd m and m/2 for even m, written ⌊(m −1)/2⌋or m/2 as
the case may be.
This count and the |R| of Chapter 7 are complementary: |R| + #{ν = −1} equals
the total number of representations of the family (in the absence of collisions). For 2I:
5 + 4 = 9, correct. For 2D4: rank 5, of which ν = −1 holds for j = 1, 3 and ν = 1 for
j = 2 plus the four one-dimensional ones, again 5, correct.
Table 8.18: The check at m = 4
m
rank RO
Number with
ν = −1
Total
4
5
2
7 = all representations
One row. 7 = (m −1) two-dimensional plus 4 one-dimensional = 3 + 4, correct.
9
Conclusion
The conclusions fall into five items: one threshold, two closed forms, one count, and one
boundary of reading.
First, the three layers of reality must be kept apart: χ real-valued, χ self-conjugate,
ν = 1. The third is the only layer compatible with real geometry, and it is a proper subset
of the first two (Chapter 2). The two-dimensional representation of Q8 is the smallest
example that is real-valued, self-conjugate and not real type.
Second, the three families have closed forms for ν: on Zn, ν = 1 exactly when n | 2j
(Theorem 3.1); on 2Dm the two-dimensional representations have ν = (−1)j and all onedimensional ones have ν = 1 (Theorem 4.1); the nine values of 2I satisfy ν(χk) = (−1)k
for k ≤5 and (−1, 1, 1) (Proposition 5.1 and Section 5.4), that is, five real and four
quaternionic types.
Third, the real reachable sets are completely described: R(Zn) is one point or two
(Corollary 3.2); R(2Dm) keeps only even j and all one-dimensional representations (Corollary 4.2 and Section 4.4); R(2I) is five of the nine charges (Section 5.6).
Fourth, 3 belongs to no real reachable set (Theorem 6.1). The shapes of the obstruction differ: the discriminant 5176, parity together with the discriminant 20728, and the
bound 1079/1440 on five exact values.
Fifth, the threshold cannot be replaced by a numerical test: |R(Γ)| falls with the order
(Section 7.1), so “more representations means more chances” is false; real reachability is
decided by ν, independently of the size of Q.
The recomputation files, the readings ledger and the hashes of this paper are collected
in Appendix H: every row of Table H.1 corresponds to one numbered statement above,
and Table H.2 gives the first twelve digits of the SHA256 of the two files. Assertions that
do not enter the tables are outside the scope of recomputation and are not supported by
its results.
Ledger and consistency check
The ledger follows the order of the text, and its label takes only the three values proved,
measured and programme. The number of rows of Table 9.1 equals the number of numbered theorems, propositions, lemmas, corollaries, conjectures, problems and observations
37

in the text; any row without a statement, or any statement without a row, counts as a
defect.
Table 9.1: The ledger
Number
Statement
Label
Section
Scope of reading
Prop. 2.1
ν(ρ) ∈{1, 0, −1} and
ν = 1 iff ρ admits a
real structure
proved
FS indicator
the two-way equivalence of
Frobenius–Schur; both
directions hold
Thm. 3.1
ν(χj) = 1 iff n | 2j on
Zn
proved
closed form for ν
holds under the stated
hypotheses
Cor. 3.2
R(Zn) is one point or
two
proved
cyclic groups
holds under the stated
hypotheses
Prop. 3.3
q ∈R(Zn) iff
q = −(n2 −1)/(12n)
or (n2 + 2)/(24n)
proved
characterisation for
general q
two-way equivalence; both
directions hold
Thm. 3.4
for n ≥2, 3 /∈R(Zn)
proved
excluding q = 3
holds under the stated
hypotheses
Prop. 3.5
concavity in j, second
difference −1/n,
vertex value V (n)
proved
vertex and critical order
holds under the stated
hypotheses
Prop. 3.6
for n ≥2,
R(Zn) ∩Z = ∅
proved
integrality obstruction
holds under the stated
hypotheses
Cor. 3.7
for n ≥2, 3 /∈R(Zn)
proved
integrality obstruction
holds under the stated
hypotheses
Thm. 4.1
ν(ρj) = (−1)j and
ν = 1 in dimension one
proved
closed form for ν
holds under the stated
hypotheses
Cor. 4.2
two-dimensional real
reachable set [6j(2m −
j) −4m2 + 1]/(24m), j
even
proved
two-dimensional part
two-way equivalence; both
directions hold
Thm. 4.3
for m ≥2,
3 /∈R(2Dm)
proved
excluding 3
holds under the stated
hypotheses
Prop. 4.4
|R(2Dm)| =
⌊(m −1)/2⌋+ 2,
m/2 + 2, or 2
proved
counting
holds under the stated
hypotheses
Prop. 5.1
Vk of SU(2) is real for
even k, quaternionic
for odd k
proved
why the first six are
(−1)k
holds under the stated
hypotheses
Thm. 5.2
3 /∈R(2I)
proved
exceptional group
holds under the stated
hypotheses
Thm. 6.1
Γ finite, not 2T or 2O,
then 3 /∈R(Γ)
proved
main theorem
isomorphism type only, not
the map
Table 9.2: Consistency check
Item
How it is checked
Criterion
Result
uniform terminology
full-text search for proper names
each name defined once, or in the
symbol table of Appendix C
pass
complete labels
extract the last token of every
numbered statement
exactly one label each
pass
scope lines
compare each statement with the line
after it
one line each
pass
ledger coverage
count statements against rows of
Table 9.1
the two counts are equal
pass
reference reachability
extract references to appendix
numbers
each has an entry
pass
forbidden phrasing
search for unlabelled theorem-like
claims
zero hits
pass
38

Table 9.3: Recomputation files
File
Content
First twelve of SHA256
recheck-P.py
recomputation script of this paper
4baaed50e3a5
readings-P.csv
readings ledger of this paper
686ec81a41e5
Table 9.1 has 15 rows: 15 proved, 0 measured, 0 programme. The six items of Table 9.2
were checked item by item on the final files, the result column recording pass or fail only,
never a degree. The two files of Table 9.3 accompany the manuscript, are pure standard
library, and print ALL PASS on the last line when passing.
Falsification and correction record
Each entry occupies one line, arranged as original idea, mode of falsification, and where
the asset went. Only ideas actually overturned or narrowed are registered; established
conclusions are not listed.
Original idea: real reachability is described by the sign or the size of Q. Mode of
falsification: Theorems 3.4 and 4.3 show that on Zn and 2Dm all values of Q avoid
3, independently of sign, which is an arithmetic exclusion. Where the asset went: the
criterion moved from “estimating the value” to “the arithmetic obstruction of integrality
and discriminants”, in Chapters 3 and 4.
Original idea: self-conjugate equals real type. Mode of falsification: Proposition 2.1
and Proposition 5.1 separate real type (ν = +1) from quaternionic type (ν = −1); both
are self-conjugate and differ in real reachability. Where the asset went: Chapter 2 writes
reality in three layers, and the main theorem is stated only for the real-type branch.
Original idea: the exceptional group 2I can be excluded from a dimension list. Mode
of falsification: the exclusion of Theorem 5.2 needs the values of the nine irreducible
characters on the nine classes; a list of dimensions cannot determine Q. Where the asset
went: Chapter 5 treats 2I in a section of its own, branch by branch.
Remark. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and https://github.com/cangzeng/
agent-physics-ledger and https://github.com/cangzeng/falsification-ledger to find more
open questions. Comments and discussion are welcome!
References
[1] Frobenius, Georg, and Issai Schur. 1906. “Über die reellen Darstellungen der
endlichen Gruppen.” Sitzungsberichte der Königlich Preußischen Akademie der Wissenschaften zu Berlin, 186–208.
[2] Serre, Jean-Pierre. 1977. Linear Representations of Finite Groups. Graduate Texts
in Mathematics 42. New York: Springer.
[3] Isaacs, I. M. 1976. Character Theory of Finite Groups. New York: Academic Press.
[4] Atiyah, Michael F., Raoul Bott, and Arnold Shapiro. 1964. “Clifford Modules.”
Topology 3 (Supplement 1): 3–38.
39

[5] Karoubi, Max. 1978. K-Theory: An Introduction. Grundlehren der mathematischen
Wissenschaften 226. Berlin: Springer.
[6] McKay, John. 1980. “Graphs, Singularities, and Finite Groups.” In Proceedings of
Symposia in Pure Mathematics 37: 183–186. Providence: American Mathematical
Society.
[7] Slodowy, Peter. 1983. “Platonic Solids, Kleinian Singularities and Lie Groups.” In
Algebraic Geometry, Lecture Notes in Mathematics 1008, 102–146. Berlin: Springer.
[8] Fulton, William, and Joe Harris. 1991. Representation Theory: A First Course.
Graduate Texts in Mathematics 129. New York: Springer.
[9] Bär, Christian. 1996. “The Dirac Operator on Space Forms of Positive Curvature.”
Journal of the Mathematical Society of Japan 48 (1): 69–83.
[10] Atiyah, Michael F., Vijay K. Patodi, and Isadore M. Singer. 1975. “Spectral Asymmetry and Riemannian Geometry I.” Mathematical Proceedings of the Cambridge
Philosophical Society 77 (1): 43–69.
[11] Atiyah, Michael F. 1966. “K-theory and Reality.” Quarterly Journal of Mathematics
17 (1): 367–386.
[12] Bröcker, Theodor, and Tammo tom Dieck. 1985. Representations of Compact Lie
Groups. Graduate Texts in Mathematics 98. New York: Springer.
[13] Serre, Jean-Pierre. 1973. A Course in Arithmetic. Graduate Texts in Mathematics
7. New York: Springer.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Principle of Algebraic Stability —
The Ultimate Form of Physical Laws.” Algebraic Stability and Cosmological Structure
0. Zenodo. https://doi.org/10.5281/zenodo.24877665
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Necessity of G2 Manifolds: From
Self-Referential Dynamics to Exceptional Holonomy.” Algebraic Stability and Cosmological Structure A. Zenodo. https://doi.org/10.5281/zenodo.24878178
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Geometric Origin of Three Generations of Fermions.” Algebraic Stability and Cosmological Structure B. Zenodo.
https://doi.org/10.5281/zenodo.24881187
[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “Information-Algebraic Dynamics and
the Emergent Uniqueness of G2 Manifold Compactification.” Algebraic Stability and
Cosmological Structure C. Zenodo. https://doi.org/10.5281/zenodo.24882958
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “From Information Phase Transition to
Three Generations of Fermions.” Algebraic Stability and Cosmological Structure D.
Zenodo. https://doi.org/10.5281/zenodo.24883486
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Arithmetic Necessity of Three
Generations of Fermions.” Algebraic Stability and Cosmological Structure E. Zenodo.
https://doi.org/10.5281/zenodo.24883596
40

[20] Zhou, Changzheng, and Zhou Ziqing. 2026. “The η16 Index Rigidity Criterion.” Algebraic Stability and Cosmological Structure F. Zenodo. https://doi.org/10.5281/
zenodo.24908806
[21] Zhou, Changzheng, and Zhou Ziqing. 2026. “Information Dynamics and Vacuum
Selection — From the String Landscape to the Necessity of a Unique Geometric Structure.” Algebraic Stability and Cosmological Structure G. Zenodo. https:
//doi.org/10.5281/zenodo.24909032
[22] Zhou, Changzheng, and Zhou Ziqing. 2026. “Constraint-Network Phase-Transition
Dynamics and the Emergence of the Mass Spectrum.” Algebraic Stability and Cosmological Structure H. Zenodo. https://doi.org/10.5281/zenodo.24909460
[23] Zhou, Changzheng, and Zhou Ziqing. 2026. “Axiomatic Derivation of the Information
Potential and the Topological Necessity of Causal Priority.” Algebraic Stability and
Cosmological Structure I. Zenodo. https://doi.org/10.5281/zenodo.24910068
[24] Zhou, Changzheng, and Zhou Ziqing. 2026. “Information Quantization and the Necessity of η = ln 2 — From Logical Emergence to Zero Axioms.” Algebraic Stability
and Cosmological Structure J. Zenodo. https://doi.org/10.5281/zenodo.24910514
[25] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Topological Necessity of Classical Logic — From the Paraconsistent Ghost to Self-Referential Closure.” Algebraic Stability and Cosmological Structure K. Zenodo. https://doi.org/10.5281/
zenodo.24957942
[26] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Constraint-Network Deduction
Method — A General Methodological Template from Logical Force to Theoretical Physics.” Algebraic Stability and Cosmological Structure L. Zenodo. https:
//doi.org/10.5281/zenodo.24958268
[27] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Closed Form of the Singular
Chiral Index, the Defect Charge Lattice, and the Arithmetic of Three.” Algebraic Stability and Cosmological Structure M. Zenodo. https://doi.org/10.5281/
zenodo.24958486
[28] Zhou, Changzheng, and Zhou Ziqing. 2026. “Unimodular Structure of the Representation Ring of the Binary Icosahedral Group — Lattice-Theoretic Form of the
Closure Criterion and Lattice Generation by Charges.” Algebraic Stability and Cosmological Structure N. Zenodo. https://doi.org/10.5281/zenodo.25079688
[29] Zhou, Changzheng, and Zhou Ziqing. 2026. “Arithmetic Obstruction to the Chiral
Charge of a Conical Defect — the p-adic Decomposition of the Discriminant and
the Reality Threshold.” Algebraic Stability and Cosmological Structure O. Zenodo.
https://doi.org/10.5281/zenodo.25079805
41

A
Machine-check protocol
A.1 Cyclic closed form of ν. Input domain: n ≤300, j ≤n −1. Predicate: the direct
sum (1/n) P ω2jk agrees with the test “n | 2j”. Criterion: all pass. Cost: 300 × 300.
Counterexample that must be rejected: writing the condition as n | j (for even n it
misses j = n/2).
A.2 Dihedral closed form of ν. Input domain: m ≤80, j ≤m −1. Predicate: the
direct sum agrees with (−1)j. Criterion: all pass. Cost: 80 × 80. Counterexamples that
must be rejected: writing g2 as g−1 (the inverse of 5A stays in 5A while the square lies
in 5B); dropping the 2m terms of the b-classes.
A.3 One-dimensional closed form. Input domain: m ≤80. Predicate: the direct
sum agrees with 1. Criterion: all pass. Cost: constant. Counterexamples that must be
rejected: writing ε2m = 1 as εm = 1; using ε = −1 for odd m.
A.4 The class map of 2I. Input domain: nine classes. Predicate: the class of the
doubled angle agrees with the table of Section 5.2. Criterion: all nine rows pass. Cost:
constant. Counterexamples that must be rejected: sending the square of 10A to 5B (it
must go to 5A); keeping the square of 5A in 5A.
A.5 The nine indicators of 2I. Input domain: nine tables × nine rows of weights.
Predicate: P = ±120 and ν = ±1. Criterion: all pass. Cost: 81 multiplications and
additions. Counterexamples that must be rejected: taking the weight 24 as 12 (this drops
the two classes of order 10); interchanging χ(5A) and χ(5B) (this affects only the four
tables containing
√
5, but it changes the distribution of real and quaternionic types).
A.6 The five values of the real reachable set. Input domain: the five representations
with ν = 1. Predicate: Q ∈[−1079/1440, 244/1440]. Criterion: pass. Cost: constant.
Counterexamples that must be rejected: including χ1 (ν = −1); including χ6 (ν = −1).
A.7 The count formulas. Input domain: 2 ≤m ≤100. Predicate: |R(2Dm)| agrees
with the two formulas of Section 4.6, with m = 2 counted by the special value 2. Criterion:
all 99 orders pass (the formula for m ≥3, the special case for m = 2).
Cost: 99
evaluations. Counterexamples that must be rejected: applying m/2 + 2 at m = 2 (gives
3 instead of 2); writing the even branch as m/2 + 1 (m = 4 gives 3, while the counting
table of this section, the table of Section 7.2 and Appendix G all give 4).
A.8 The three discriminant criteria. Input domain: the two discriminants. Predicate:
v2 = 3, mod 16 equals 8, not a square. Criterion: all pass. Cost: constant. Counterexample that must be rejected: factoring 5176 as 22 · 1294 (v2 must be 3).
B
List of counterexamples
B1 Treating “χ real-valued” as “real type” (Section 2.1).
B2 Treating “self-conjugate” as “real type” (Section 2.3: the two-dimensional representation of Q8).
B3 Applying the trichotomy of ν to reducible objects (Section 2.6).
B4 Assuming that ν is preserved under restriction to a subgroup (Section 4.7).
B5 Writing g2 as g−1 on 2Dm (Appendix A, A.2).
B6 Sending the square of 10A to 5B (Appendix A, A.4).
B7 Taking the weight 24 of 2I as 12 (Appendix A, A.5).
B8 Assuming |R(2D2)| = rank RO(2D2) (Section 7.2: collisions).
B9 Assuming that R(Γ) is closed under addition (Section 7.4).
B10 Assuming that the fractional nature of Q comes from the eightfold period of KO
42

(Section 8.2: the denominator contains 3).
C
Symbol table
Table C.1: Symbols
Symbol
Meaning
Γ
finite subgroup of SU(2)
N
order of the group
a(g)
(1/2) tr g
χρ
irreducible character
Q
chiral charge of the conical defect
ν
Frobenius–Schur indicator
R(Γ)
real reachable set
Rsc(Γ)
self-conjugate reachable set
Rall(Γ)
full reachable set
RO(Γ)
real representation ring
λ, µ
(1 ±
√
5)/2
Eleven rows.
D
Criterion card
Table D.1: The card
Question
What to look at
What to decide
is ρ self-conjugate
χ = χ
necessary
is ρ of real type
ν = 1
the threshold
R of Zn
parity of n
1 or 2 points
R of 2Dm
parity of j
only even j
R of 2I
the nine values of ν
five points
is 3 reachable
test the three families separately
no
Six rows.
E
Recomputation conventions
E.1 Summation. All sums use exact fractions over Q(
√
5), never floating point.
E.2 ν. The numerator of ν is an integer sum; after division by 120 or 4m, exact
division verifies whether it is ±1.
E.3 Class map. Doubling of angles is computed with rational numbers over Q (fractions of 2π), never with floating-point angles.
E.4 Inner products. The 81 inner products of 2I are divided over Q(
√
5) and then
rounded to integers.
E.5 Items run. All eight items of Appendix A were actually run.
E.6 Items not done. 2T and 2O are not computed.
E.7 Collisions. The coincidence of the two branches of 2D2 is confirmed by comparing
exact fractions (both 9/96).
43

F
Dependency graph of the proofs
Table F.1: Dependencies
Statement
Depends on
Proposition 2.1
Frobenius–Schur (cited)
Theorem 3.1
sums of roots of unity
Corollary 3.2
Theorem 3.1 + closed form of the charge
Proposition 3.3
Corollary 3.2
Theorem 3.4
Corollary 3.2 + discriminant
Proposition 3.5
second difference of the closed form
Theorem 4.1
class of g2 + character values
Corollary 4.2
Theorem 4.1
Theorem 4.3
Corollary 4.2 + parity + discriminant
Proposition 4.4
Corollary 4.2 + Section 4.4
Proposition 5.1
weights of SU(2)
Theorem 5.2
nine indicators + five exact values
Theorem 6.1
Corollaries 3.2, Theorems 3.4, 4.3, 5.2
Thirteen rows. Three external citations: Frobenius–Schur, the weight theory of SU(2),
and the discriminant criterion.
Table F.2: External citations
External citation
Where
Used for
Frobenius–Schur
Proposition 2.1
the three-valued criterion
weight theory of SU(2)
Proposition 5.1
(−1)k
discriminant criterion
Theorems 3.4, 4.3
no integer solution
Three rows. There are no cycles: Theorem 6.1 depends on five partial conclusions,
and the partial conclusions depend only on lemmas and finite computations.
G
Collected data
G.1 Real reachable sets of cyclic groups.
Table G.1: R(Zn) for small n
n
R(Zn)
Cardinality
2
−1/8, 1/8
2
3
−2/9
1
4
−5/16, 3/16
2
5
−2/5
1
6
−35/72, 19/72
2
Five rows.
G.2 Indicators and charges of binary dihedral groups.
Table G.2: Dihedral samples
m
j
ν
Q
2
1
−1
1/16
3
1
−1
−5/72
3
2
1
13/72
5
2
1
−1/40
5
4
1
3/8
44

Five rows. The first and second have ν = −1 and hence lie outside the real reachable
set.
G.3 The nine indicators and nine charges of 2I.
Table G.3: The nine of 2I
ρ
d
ν
Q (denominator 1440)
In R
χ0
1
1
−1079
yes
χ1
2
−1
−730
no
χ2
3
1
−405
yes
χ3
4
−1
−116
no
χ4
5
1
125
yes
χ5
6
−1
306
no
χ6
2
−1
134
no
χ7
3
1
171
yes
χ8
4
1
244
yes
Nine rows. The fifth column has five “yes”.
G.4 Counts of the three families.
Table G.4: Counts
Family
|R|
rank RO
Zn (odd)
1
1
Zn (even)
2
2
2Dm (odd)
(m −1)/2 + 2
same
2Dm (even, m ≥4)
m/2 + 2
m/2 + 3
2D2
2
4
2I
5
5
Six rows. The fifth and sixth rows are the two where |R| is smaller than rank RO, by
1 and by 2.
G.5 The two discriminants.
Table G.5: The discriminants
Equation
∆
Factorisation
v2
mod 16
n2 −72n + 2
5176
23 · 647
3
8
2m2 −144m + 1
20728
23 · 2591
3
8
Two rows.
G.6 Vertex and critical order.
Table G.6: The vertex values
n
V (n)
Difference from 3
71
5043/1704
−0.0408
72
5186/1728
+0.0012
73
5331/1752
+0.0431
Three rows.
H
Recomputation files, readings and hashes
The three recomputable materials of this paper accompany the manuscript: the script
recheck-P.py, the readings ledger readings-P.csv, and the readings-to-theorem correspondence of Table H.1. All three are pure standard library; the last line of the script
45

prints ALL PASS when passing; every row of the readings ledger names the theorem it
corresponds to, and a reading without a corresponding theorem does not enter the ledger.
Table H.1: Readings against theorems
Reading
Value
Corresponding theorem
How to read it
T-01
299 branches, 0 hits
Theorem 3.4
on Zn, 3 lies outside the real
reachable set
T-02
4950 branches, 0 hits
Theorem 4.3
on 2Dm, 3 lies outside the real
reachable set
T-03
{0, 1}
Proposition 2.1,
Theorem 3.1
the FS indicator of a one-dimensional
character falls in the three-valued set
T-04
0
Proposition 3.6
no self-conjugate branch takes an
integral value
Table H.2: Hashes of the recomputation files
File
Content
First twelve of SHA256
recheck-P.py
recomputation script of this paper
4baaed50e3a5
readings-P.csv
readings ledger of this paper
686ec81a41e5
The hash is the first twelve digits of SHA256; a single changed character changes it,
so it can be used to check whether a delivered file and the recomputation file are the
same version. The values of Table H.1 are produced by actually running the script, not
filled in by hand; any assertion the script does not cover never appears in this table.
I
Revision record of this version
This record is arranged as place, former state, disposition, and registers only the places
changed relative to the semifinal draft; unchanged places are not listed.
(i) The statement and the proof of Theorem 3.1 shared one paragraph. Former state:
the last sentence of the statement ran directly into “Proof.”, and the label and the scope
line fell after the proof. Disposition: split into statement, label, scope line and proof.
(ii) Corollary 3.2 likewise. Disposition: split in the same way.
(iii) Proposition 3.3 likewise. Disposition: split in the same way.
(iv) Proposition 3.5 likewise. Disposition: split in the same way.
(v) Corollary 4.2 likewise. Disposition: split in the same way.
(vi) Proposition 4.4 likewise. Disposition: split in the same way. The six above are
six copies of one typesetting accident.
(vii) The heading of Section 5.1 gave the wrong number of classes. Former state:
“building the group and the data of eight classes”, while 2I has nine conjugacy classes,
the table of the section has nine rows, and later in the same section one reads “the nine
classes are the nine vertices of ˆE8”. Disposition: changed to “nine classes”.
(viii) In the first table of Section 8.6 (family, 12N, v2, whether 16 divides) the caption
gave the wrong number of rows and the arithmetic was wrong. Former state: “120 and 16
are coprime, so 1440 contains only one 25 while 16 = 24 divides 32 and not the quotient of
1440”, both sentences untenable: 120 = 23·15 and 16 are not coprime, and 1440 = 25·32·5
is indeed divisible by 16 (quotient 90); the table has four rows of data while the caption
said “three rows”. Disposition: changed to “four rows”, and the arithmetic rewritten as
“the two are not coprime; divisibility of 1440 by 16 is an arithmetic coincidence, and Q
is not constrained to multiples of 16”.
46

(ix) In the second table of Section 8.6 (statement, correct, reason) the caption gave
the wrong number of rows and the rows were misaligned.
Former state: “five rows.
The fourth row’s yes: 1440 = 16 · 90. . . ”, while the table has only three rows of data
and 1440 = 16 · 90 concerns the 2I row of the previous table. Disposition: changed to
“three rows”, the text now says what each of the three rows answers, and the sentence
1440 = 16 · 90 was merged into the previous item.
(x) In the family table of Section 8.6 the cell of the 2I row under “whether 16 divides”
contradicted itself. Former state: “no (needs 24, but 1440/16 = 90 is an integer, so
yes)”, answering no and then yes in one cell. Disposition: changed to “yes (needs 24,
1440/16 = 90)”.
(xi) The caption of the summary table of Section 4.2 gave the wrong number of rows.
Former state: the table has a single row of data for 2Dm while the caption said “two
rows”. Disposition: changed to “one row”.
(xii) The caption of Section 5.2 contained a typo. Former state: “the third column is
the number of image classes” misspelled. Disposition: corrected.
(xiii) The first sentence of the conclusion was a placeholder. Former state: it began
with “Five sentences.” Disposition: replaced by a substantive opening.
(xiv) Section 5.11 and its table were added. Disposition: give a second independent
recomputation of the nine indicators (class algebra, squaring map, summation) and state
its relation to the structural argument of Section 5.5.
(xv) The even branch of Proposition 4.4 was wrong and two numbers in the threebranch table of Section 4.4 were wrong. Former state: |R(2Dm)| = m/2 + 1 for even m,
in conflict with the formula table of the same section (m/2 + 2), the table of Section 7.2
(m/2 + 2) and Appendix G (m/2 + 2), with m = 4 giving 3 where all three tables give
4; in the table of Section 4.4 the second branch at m = 3 was written −1/144 (should
be −A + 1/4 = 1/144) and the third branch at m = 4 was written 11/128 (should be
(2m2 + 1)/(48m) = 11/64); the check sentence of the same section mislabelled its row
numbers, while Appendix A, A.7 still said “all pass”. Disposition: the proposition now
reads m/2 + 2 for m ≥4 with |R(2D2)| = 2 listed separately, the proof supplies the
two-dimensional count and the number of one-dimensional branches, the two table values
are corrected, the check sentence now lists the values one by one, and the reading of A.7
was rewritten over all 99 orders.
Beyond these fifteen items, theorem numbers, section order, tables and the bibliography are untouched; Section 5.11 carries no numbered statement, and the ledger still has
15 rows.
47
