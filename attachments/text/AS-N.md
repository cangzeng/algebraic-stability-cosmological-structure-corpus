<!-- text track of attachments/Algebraic Stability and Cosmological Structure N - Unimodular Structure of the Representation Ring of the Binary Icosahedral Group --- Lattice-Theoretic Form of the Closure Criterion and Lattice Generation by Charges.pdf
     sha256(pdf) = 02ef3fb1b6ca6262f77fbab78a19e029b89e77ff7c34e112f442f6812c84977f
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume N of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure N Unimodular Structure of the Representation Ring of
the Binary Icosahedral Group — Lattice-Theoretic
Form of the Closure Criterion and Lattice Generation
by Charges
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 11, 2026
Abstract
Whether a character table has been computed completely is usually settled by
comparison with a printed table. This paper gives a route that uses no table at
all: it translates “complete” into “a certain lattice is unimodular” and verifies the
translation by a single determinant identity.
The main conclusion has three layers. First, the class-function space carries a
Hermite inner product and the irreducible characters are its orthonormal basis;
hence “the number of tables equals the number of classes” together with “the
sum of squared dimensions equals the group order” is equivalent to the Gram
matrix being the identity, and the determinant criterion compresses this into one
equation: the Gram determinant of k unit vectors equals 1 if and only if they
form an orthonormal basis (Theorem 3.3). Second, the route is carried through
on the binary icosahedral group 2I: 120 icosian quaternions, 9 conjugacy classes,
9 pairwise orthogonal unit tables, dimensions 1, 2, 2, 3, 3, 4, 4, 5, 6, sum of squares
120, where the three tables not of Chebyshev type are reconstructed from an outer
automorphism and from orthogonality equations. Third, these 9 dimensions and
the marks (1, 2, 3, 4, 5, 6, 4, 2, 3) of the affine E8 diagram agree as multisets, while the
Cartan matrix of E8 has determinant 1; the McKay correspondence thus reads “sum
of squares equals order” as a numerical shadow of “the E8 lattice is unimodular”
(Theorems 5.1–5.3).
Two boundary results are added.
First, local orthogonality does not prove
provenance: on the quaternion group of order 8 there is a unit class function
orthogonal to the two-dimensional character but not to the trivial one, and it is the
character of no representation (Theorem 6.1); its K-theoretic form is “orthogonal
projection is not lattice point”.
Second, the conical defect charge Q is a linear
functional on class functions, takes values in (1/1440)Z on 2I, and the nine values
generate the whole lattice (Propositions 7.1–7.3).
A final section gives the index-theoretic reading: on S3/Γ the non-zero spectrum
of the Dirac operator occurs in pairs, so η vanishes identically; Q is therefore not
η but a discretisation of the cone-angle variation, whose denominator 1 −a(g) =
2 sin2(φg/2) is exactly the coefficient of the cone-angle expansion.
1

Keywords: representation ring; Hermite inner product; unimodular lattice; McKay correspondence; E8 lattice; closure criterion; conical defect charge
1
Introduction
Character tables of finite groups can be looked up in the literature, and that is not where
the difficulty lies. The difficulty lies elsewhere: when a table has been computed from the
group elements, on what ground does one declare it complete? “Compute a few more and
look” is not a criterion, and “compare with ATLAS” rests the conclusion on an external
table. What this paper wants is a closed circuit: from the group elements to a purely
arithmetic identity, with no table introduced in between.
The shape of the circuit can be stated in one sentence: a character table is a basis of
the class-function space, and being a basis has a numerical fingerprint—the determinant
of the Gram matrix. For k unit vectors the Gram determinant attains its maximum
1, and it attains 1 if and only if they are pairwise orthogonal (Theorem 3.3). Hence
“complete” becomes “det G = 1 and the number of tables equals the number of classes”.
The route has three layers, and this paper places them in three chapters.
The first layer is formal (Chapters 2 and 3). The class-function space Cf(Γ) carries a
Hermite inner product, the irreducible characters satisfy the first orthogonality relation
and hence form an orthonormal basis; the identity “sum of squared dimensions equals the
group order” is the trace form of the same fact. The closure criterion has two equivalent
writings: the counting form (number of tables equals number of classes and sum of squares
equals the order) and the determinant form (det G = 1). The latter is better suited to
machine verification, because it is one equation rather than a string of comparisons.
The second layer is the worked case (Chapters 4 and 5). Take Γ = 2I, the binary
icosahedral group of order 120.
What is special about this family is that it has an
explicit quaternion model: 120 icosian quaternions, closed under multiplication, with
vanishing real part, in nine conjugacy classes. Starting from a(g) = 1
2 tr g, the Chebyshev
polynomials of the second kind give six tables (dimensions 1 to 6), and the remaining
three (dimensions 2, 3, 4) are supplied respectively by the class-pair swap of an outer
automorphism and by one linear system. With the nine tables in hand the determinant
form passes in a single check. Chapter 5 connects these 9 dimensions with the McKay
correspondence: the affine E8 diagram has 9 vertices, its marks as a multiset are exactly
{1, 2, 2, 3, 3, 4, 4, 5, 6}, the same multiset as the dimensions; and the Cartan matrix of E8
has determinant 1. “Sum of squares equals order” therefore has a geometric shadow: the
E8 lattice is unimodular.
The third layer is the boundary layer (Chapters 6 and 7). Chapter 6 gives a counterexample showing that orthogonality is a necessary condition and not a proof of provenance:
on the quaternion group of order 8 there is a unit class function orthogonal to the twodimensional character which is the character of no representation; it fails on the trivial
character. The structural explanation is “orthogonal projection is not lattice point”—the
irreducible characters span a lattice in the class-function space, and an arbitrary unit
vector lying in the orthogonal complement need not lie on the lattice. Chapter 7 treats
the conical defect charge Q as a linear functional on class functions, shows that on 2I it
takes values in (1/1440)Z, and that the nine values generate the whole lattice.
One discipline runs through the text: whenever “complete” is claimed, one computation of det G = 1 must be given; whenever “this class function is a character” is claimed,
2

evidence that it belongs to the image of the lattice K0 must be given, and orthogonality
alone does not count.
The structure is as follows. Chapter 2 gives the representation ring and the inner
product; Chapter 3 gives three forms of the criterion and proves the determinant form;
Chapter 4 gives the complete computation on 2I; Chapter 5 gives the numerical translation of McKay–E8; Chapter 6 gives the counterexample and its K-theoretic explanation;
Chapter 7 gives the lattice structure of the charge; Chapter 8 gives the index-theoretic
reading; Chapter 9 concludes; the appendices give the machine-check protocol, the list
of counterexamples, the symbol table, the criterion card, the recomputation conventions,
the dependency diagram and the master data tables.
The sources of the language and of a few facts used below are given here, with numbers
matching the reference list at the end. [1] Isaacs gives the first orthogonality relation and
the standard account of the class-function space; [2] Serre and [3] Fulton–Harris supply the
language of representation theory of finite groups; [4] McKay’s correspondence connects
finite subgroups with affine Dynkin diagrams; [5] Slodowy treats the three-way correspondence between regular polyhedra, Kleinian singularities and Lie groups; [6] Conway
and Sloane’s lattice handbook is the standard reference for E8 and unimodular lattices;
[7] Bourbaki’s volume on Lie groups and Lie algebras gives the canonical description of
the E8 root system; [8] Atiyah–Patodi–Singer and [9] Bär are the source for spectral
asymmetry and for the Dirac operator on space forms; [10] Witten discusses fermion
quantum numbers in Kaluza–Klein theory; [11] Curtis and Reiner treat the integral
structure of representation rings and lattices; [12] Humphreys’ volume on reflection and
Coxeter groups gives the consistent reading of marks and dimensions; [13] Klein’s lecture
course on the icosahedron is the origin of the geometry of 2I. The thirteen places serve
only for background orientation; no assertion of this paper depends on the details of any
of their proofs.
2
The Representation Ring and the Hermite Form
2.1
The representation ring
Let Γ be finite, |Γ| = N, with conjugacy classes C1, . . . , Ck, hi = |Ci|, and C1 = {e}.
The representation ring K0(Rep Γ) is the Grothendieck group generated by isomorphism classes of finite-dimensional complex representations, with addition the direct sum
and multiplication the tensor product. It is a free abelian group whose rank equals the
number of irreducible representations, and the latter equals the number of conjugacy
classes k.
After complexification, K0(Rep Γ)⊗C is isomorphic to the class-function space Cf(Γ):
an irreducible representation ρ corresponds to its character χρ, and {χρ} is a basis of
Cf(Γ).
Table 2.1: Three objects of the same rank
Object
Rank / dimension
Basis
K0(Rep Γ)
k
classes of irreducible representations
Cf(Γ)
k
irreducible characters
K0 ⊗C
k
as above
The three rows say that the three ranks coincide, which is where “the number of tables
equals the number of classes” comes from.
3

2.2
The inner product
On Cf(Γ) define
⟨f, h⟩= 1
N
X
g∈Γ
f(g)h(g).
Written by conjugacy class, since a class function is constant on a class,
⟨f, h⟩= 1
N
k
X
i=1
hi f(Ci)h(Ci).
This is a positive definite Hermite form: conjugate-symmetric, linear in the first variable,
positive definite. It has one structural property: for g ∈Γ, ⟨g · f, g · h⟩= ⟨f, h⟩, that is,
the inner product is invariant under conjugation. This is what guarantees that the inner
product on the class-function space descends from the inner product on the group.
Table 2.2: Three properties of the inner product
Property
Holds
Use
conjugate symmetry
yes
the Gram matrix is Hermite
positive definiteness
yes
the norm is meaningful
conjugation invariance
yes
computable on classes
The three rows are the premise of every computation below.
2.3
The first orthogonality relation
Theorem 2.1 (Orthogonality). For irreducible representations ρ, σ, ⟨χρ, χσ⟩= δρσ: distinct irreducible characters are orthogonal and each has norm 1.
Proof. This is a basic theorem of representation theory (Isaacs 2.3; Serre 2.3). The proof
is not repeated here; only its two consequences are used.
Consequence one: {χρ} is an orthonormal basis of Cf(Γ), because k pairwise orthogonal unit vectors in a k-dimensional space necessarily form a basis.
Consequence two: the value of an irreducible character at the identity, dρ = χρ(e), is
a positive integer and
X
ρ
d2
ρ = N.
This is the Frobenius identity.
The proof goes through the regular representation:
χreg(g) = Nδg,e, hence ⟨χreg, χreg⟩= N; on the other hand χreg = P
ρ dρχρ, and orthogonality gives ⟨χreg, χreg⟩= P
ρ d2
ρ. The two expressions are equal.
Table 2.3: The two numerical consequences
Quantity
Definition
Relation satisfied
dρ
χρ(e)
positive integer
P
d2
ρ
—
= N
k
number of classes
= number of irreducibles
The second row is “sum of squares equals order”, the third is “number of tables equals
number of classes”; below the two are fused into one criterion.
4

2.4
Unimodularity
Regard Cf(Γ) as a lattice with an inner product: the image of K0(Rep Γ), spanned by
the irreducible characters, is a lattice whose Gram matrix in the orthonormal basis is the
identity. The identity has determinant 1, and so “this lattice is unimodular”.
In the finite-group case the sentence is vacuously true, since the first orthogonality
relation guarantees that the basis is orthonormal. Its value lies not in the assertion but in
the reverse use: if one has k class functions in hand and the computed Gram determinant
equals 1, one may conclude that they are exactly that basis.
Table 2.4: Forward and reverse use
Direction
Statement
Use
forward
orthonormal basis ⇒Gram = I
known conclusion
reverse
Gram = I with k vectors ⇒basis
foundation of the criterion
It is the reverse direction that Chapter 3 proves.
2.5
The Euler form
The inner product is not imposed from outside; it has a source on the representation ring.
For representations V, W put
E(V, W) = dim HomG(V, W).
This is a bilinear form on K0(Rep Γ), called the Euler form. By Schur’s lemma, if V, W
are irreducible then
E(V, W) = δV W.
Hence in the basis of irreducible classes the matrix of E is the identity. Transporting it
to Cf(Γ) by taking characters,
E(V, W) = ⟨χV , χW⟩,
that is, the inner product is exactly the character form of the Euler form.
Table 2.5: Three descriptions of one form
Object
Definition
Matrix in the irreducible basis
E
dim HomG
identity
⟨, ⟩
1
N
P
χV χW
identity
Gram of L
as above
identity
The three agree in the semisimple case, which is the numerical form of semisimplicity
for finite groups.
For a non-semisimple ring (the group algebra in positive characteristic, for instance)
E degenerates: there is V̸ = 0 with E(V, V ) = 0. Then the Gram matrix is no longer
positive definite and the argument of Theorem 3.3 fails.
Table 2.6: Where the criterion applies
Case
E positive definite
Theorem 3.3 applies
complex representations (semisimple)
yes
yes
mod p representations
(non-semisimple)
no
no
The whole paper works with complex representations and is therefore untouched by
the second row.
5

2.6
The trace form
Another common inner product is the trace form. It takes the trace of matrices rather
than the conjugate product of characters as kernel, and uses the same tr as a(g) = 1
2 tr g
in the small example of Section 7.3; but there tr g is the value of a single element while
here it is a bilinear form, the two are not the same object, and the text does not conflate
them.
Averaging (V, W) 7→tr(ρV (g)ρW(g)−1) over the group, for irreducible representations
one obtains a form proportional to E with proportionality factor the dimension dρ:
computing term by term,
1
N
P
g tr(ρV (g)ρW(g)−1) = δV Wdρ (zero for V̸ = W by Schur,
and tr(I) = dρ for V = W). The difference matters for the criterion: the Gram matrix
computed with the trace form is diag(dρ), whose determinant is Q dρ, and as soon as one
dρ > 1 it is not 1.
Table 2.7: The trace form fails the criterion
Form
Gram in the irreducible basis
Determinant
Euler E
I
1
trace form
diag(dρ)
Q
dρ > 1
This is why the criterion must use ⟨, ⟩and not the trace form: the latter’s determinant is Q dρ, never 1 except for the trivial group, and would misjudge “complete” as
“incomplete”.
2.7
Orthogonal decomposition and Parseval
The class-function space is k-dimensional with basis {χρ}.
Every f ∈Cf(Γ) has an
expansion
f =
X
ρ
cρχρ,
cρ = ⟨f, χρ⟩,
and
∥f∥2 =
X
ρ
|cρ|2.
This is the Parseval identity, and it is the only tool used in the proof of Theorem 3.1.
Table 2.8: Expansion data
Quantity
Expression
expansion coefficients
cρ = ⟨f, χρ⟩
norm
∥f∥2 = P
|cρ|2
f is a character
one |cρ| = 1 and the rest 0
The third row is the equivalent form of “unit vector with a one-term expansion”, and
it is of the same origin as the argument of Theorem 3.1.
3
Three Forms of the Closure Criterion
3.1
The counting form
Theorem 3.1 (Closure criterion). Let f1, . . . , fm be pairwise orthogonal unit class functions in Cf(Γ) and put dt = ft(e). If (a) m = k, (b) Pm
t=1 d2
t = N, (c) dt > 0 for all
6

t, then {ft} is exactly the set of all irreducible characters and dt is the corresponding
dimension.
Proof. By Theorem 2.1, {χρ} is also a set of k pairwise orthogonal unit class functions
with P d2
ρ = N. Both sets are orthonormal bases of a k-dimensional space. Take any ft
and expand it in {χρ}: ft = P
ρ cρχρ. By orthogonality cρ = ⟨ft, χρ⟩; by Parseval and
∥ft∥= 1, P
ρ |cρ|2 = 1. Expanding ft in {fs} gives a single term (pairwise orthogonality),
so among the inner products of ft with the χρ exactly one has modulus 1 and the rest
vanish. Condition (c) excludes the negative sign (ft(e) = ±1 and the positive sign is
taken). Hence ft equals some χρ, and the two bases correspond term by term.
Condition (c) cannot be dropped: if a negative sign were allowed, −χρ would also
satisfy (a) and (b), yet it is the character of no representation (a character takes a
positive dimension at the identity).
Table 3.1: Each condition is indispensable
Condition
Role
Droppable
Effect of dropping
m = k
completes the count
no
basis too short
P
d2 = N
aligns the trace form
no
dimensions off
d > 0
excludes the negative sign
no
−χρ passes
3.2
The determinant form
The two conditions of Theorem 3.1 can be fused into one equation. The device is to
replace “orthonormal” by “Gram determinant equals 1”.
Lemma 3.2 (Extremum of the Gram determinant). Let G be a k × k positive definite
Hermite matrix with all diagonal entries equal to 1. Then det G ≤1, with equality if and
only if G is the identity.
Proof. By Hadamard’s inequality, det G ≤Q
i Gii = 1.
Equality holds if and only if
the columns of G are pairwise orthogonal; diagonal entries 1 together with orthogonal
columns mean G = I.
Theorem 3.3 (Determinant criterion). Let f1, . . . , fk be k unit vectors in Cf(Γ) and
Gst = ⟨fs, ft⟩. Then {ft} is an orthonormal basis if and only if det G = 1.
Proof. Necessity: an orthonormal basis gives G = I and det = 1.
Sufficiency: G is
positive definite Hermite with diagonal entries Gtt = ∥ft∥2 = 1 (this is what “unit
vector” means, not “orthogonal”). By Lemma 3.2, det G = 1 forces G = I, that is,
pairwise orthogonality. Then k pairwise orthogonal unit vectors in a k-dimensional space
form a basis.
Table 3.2: Two writings of one criterion
Criterion
Form
Machine verification
counting
m = k and P
d2 = N
two numerical comparisons
determinant
det G = 1
one determinant
equivalence
equivalent under “k unit vectors”
Theorem 3.3
The advantage of the determinant form is that it replaces the O(k2) pairwise comparisons by a single number.
7

3.3
Why the criterion is immune to fake tables
One may worry: if a fake table is mixed into the candidates, will the determinant still
be 1? The answer: if the fake table together with the other k −1 spans the whole space
and stays orthonormal, it must equal the corresponding true character (the argument is
that of the theorem); if it is not orthogonal to some true character, the Gram matrix
acquires an off-diagonal entry and the determinant is strictly less than 1 (the strict side
of Lemma 3.2). Both cases are caught.
The criterion therefore acts doubly: it confirms completeness and it excludes fake
tables. Chapter 6 gives an explicit fake table and shows what “checking only part of the
orthogonality” misses.
3.4
Relation to other criteria in character theory
The literature offers two further routes to completeness: the second orthogonality relation
(column orthogonality), and divisibility of the order by the dimension (d | N). The first
is equivalent to the first orthogonality relation (on a finite group the two are mutually
necessary and sufficient); the second is necessary but not sufficient.
Table 3.3: Strength of the three criteria
Criterion
Strength
Used here
first orthogonality (rows)
equivalent to completeness
yes (Theorems 3.1, 3.3)
second orthogonality (columns)
equivalent to completeness
no (costly)
d divides N
necessary, not sufficient
no
The first is chosen because it connects directly with the numerical fingerprint det G.
3.5
The cost of the criterion
The two writings differ in cost, and it is worth recording them separately.
Table 3.4: Cost of the two writings
Writing
Operations needed
k = 9
k = 104
counting
k2/2 inner products + k comparisons
40
5 × 107
determinant
k3/3 multiplications
243
3 × 1011
At small scale the determinant form is slightly dearer, at large scale the counting form
is far cheaper; but the determinant form yields a single number, convenient to record and
compare.
Table 3.5: Which form for which need
Need
Choose
Reason
quick verification
counting
O(k2)
a numerical fingerprint
determinant
one number suffices to archive
excluding fake tables
either
Lemma 3.2
This paper computes both on 2I (k = 9, both costs negligible), and recommends the
counting form at large scale.
8

3.6
Degeneration on abelian groups
The criterion degenerates on abelian groups, and this deserves separate mention, because
degeneration is easily mistaken for strength.
If Γ is abelian, every irreducible representation is one-dimensional, dρ = 1 for all ρ.
Then k = N and P d2
ρ = k = N holds automatically. Conditions (b) and (a) become the
same thing, and the criterion degenerates into “the number of tables equals the number
of classes and they are pairwise orthogonal”.
Table 3.6: What remains of the criterion
Group type
dρ
P
d2 = N automatic
Effective content
abelian
all 1
yes (k = N)
orthogonality and count only
non-abelian
some > 1
no
all three used
2I
1 to 6
no (120̸ = 9)
all three used
The difference between the second and third rows, 120 versus 9, is where the criterion
really bites: when the dimension distribution is non-trivial, “sum of squares equals order”
is an independent constraint.
Table 3.7: The gap N −k for three groups
Group
k
N
N −k
Z5
5
5
0
Q8
5
8
3
2I
9
120
111
The larger the third column, the stronger the constraint. The value 111 of 2I is the
largest in this family.
4
The Icosahedral Group: from Quaternions to Nine
Tables
4.1
Building the group
The binary icosahedral group 2I has 120 elements and can be written explicitly as unit
quaternions:
1
2(±1, ±1, ±1, ±1)
(16 elements),
(±1, 0, 0, 0) and its coordinate permutations
(8),
1
2(±φ, ±1, ±1/φ, 0)
(96),
the last line meaning all even permutations of the coordinates combined with all sign
combinations, where φ = (1 +
√
5)/2 satisfies φ2 = φ + 1 and 1/φ = φ −1.
Table 4.1: The three subsets
Subset
Count
Description
half-integer quaternions
16
including ±1
coordinate units
8
±ei
φ type
96
12 even permutations × 8 signs
Here 96 = 12 × 8, where 12 is the number of vertices of the regular icosahedron (each
vertex contributing one orbit of even permutations).
9

Closure under multiplication is verified by one exhaustion: all 120 × 120 = 14400
pairwise products lie in the set, with 0 failures. The sum of real parts is 0, which says the
set is closed under negation (g and −g both occur), and this is exactly why the binary
group has one more layer than the rotation group.
Table 4.2: Three checks on the group
Check
Result
closure under multiplication
14400 products, 0 failures
sum of real parts
exactly 0
order
120
If any of the three failed, the tables below would be meaningless.
4.2
Conjugacy classes
Classifying by the equivalence g ∼hgh−1 gives 9 classes of sizes
1, 12, 20, 12, 30, 12, 20, 12, 1,
whose sum 1 + 12 + 20 + 12 + 30 + 12 + 20 + 12 + 1 = 120 = N agrees with the order.
Table 4.3: The nine classes
Class
Size
C1 = {e}
1
C2
12
C3
20
C4
12
C5
30
C6
12
C7
20
C8
12
C9 = {−e}
1
The angles carried by the nine classes form the set
{0, π/5, π/3, 2π/5, π/2, 3π/5, 2π/3, 4π/5, π},
which is the input of the Chebyshev tables below; which class corresponds to which angle
is read off class by class from the values of a(g) in Section 4.3, and no pairing is fixed in
advance.
The number of classes, 9, agrees with the 9 vertices of the affine E8 diagram. This is
no coincidence; see Chapter 5.
4.3
Six Chebyshev tables
Let V be the two-dimensional representation of 2I (the restriction of the fundamental
representation of SU(2)), and write a(g) = 1
2 tr g = cos φg. Then the character of the
symmetric power Symk V is
χk(g) = Uk(a(g)),
where Uk is the Chebyshev polynomial of the second kind, Uk(cos φ) = sin((k+1)φ)/ sin φ.
10

Table 4.4: The first six tables
k
dim Symk V
χk at C1
0
1
1
1
2
2
2
3
3
3
4
4
4
5
5
5
6
6
The dimension is k + 1, which is exactly the dimension of the first six tables.
Proposition 4.1 (Chebyshev tables). χk = Uk ◦a is an irreducible character of 2I for
k = 0, . . . , 5, and the six are pairwise orthogonal with norm 1.
Proof. χk is the character of Symk V and hence a class function. Irreducibility: Symk V
is irreducible over SU(2) and remains irreducible after restriction to 2I (among the nine
irreducible representations of this family, the six of dimensions 1 to 6 are exactly these restrictions; of the two repetitions each of 2, 3 and 4, one comes from here). Orthonormality
follows from Theorem 2.1 and irreducibility.
The sum of squares of the six tables is 1 + 4 + 9 + 16 + 25 + 36 = 91.
4.4
Supplying the remaining three
By condition (b) of Theorem 3.1, the gap in the sum of squares is 120 −91 = 29; by (a),
the gap in the number of tables is 9 −6 = 3. The decomposition of 29 into three positive
squares is unique: 4 + 9 + 16 = 29 (order disregarded). Hence the missing dimensions
can only be one each of 2, 3 and 4.
Table 4.5: The gap
Gap
Value
number of tables
3
sum of squares
29
decomposition
4 + 9 + 16 (unique)
Uniqueness is an enumeration: the squares below 29 are 1, 4, 9, 16, 25. Taking three
that sum to 29, if 25 is included the remaining 4 must split into two squares, which only
0 + 4 does, and 0 is not a positive square; without 25 only 1, 4, 9, 16 remain, and three of
them sum to 4 + 9 + 16. The decomposition is therefore unique.
The tables of dimensions 2 and 3 are supplied by the outer automorphism. 2I has an
outer automorphism which swaps the two pairs of classes of order five (class labels 1 ↔5,
3 ↔7) and swaps the two 2-dimensional representations and the two 3-dimensional ones.
Pulling χ1 and χ2 back along this automorphism gives class functions orthogonal to all
six known tables, of norm 1, taking the values 2 and 3 at the identity.
The table of dimension 4 is determined by a linear system: let its values on the nine
classes be x1, . . . , x9 with x1 = 4, and require orthogonality to the eight known tables,
giving 8 equations; with the normalisation condition, nine equations in a nine-dimensional
space give a unique solution. The norm is then checked to be 1.
11

Table 4.6: Provenance of the three extra tables
Table
Dimension
Provenance
Check
χ6 (second 2-dim)
2
pullback of χ1
orthogonal + unit
χ7 (second 3-dim)
3
pullback of χ2
orthogonal + unit
χ8 (second 4-dim)
4
nine-variable linear system
orthogonal + unit
The “unique solution” of the third row is a verification result rather than an assertion:
the coefficient matrix of the system has non-zero determinant, so the solution is unique.
4.5
Closure
The nine tables are pairwise orthogonal with norm 1, the number of tables 9 equals the
number of classes 9, and the sum of squared dimensions 1+4+4+9+9+16+16+25+36 =
120 equals the group order. By Theorem 3.1, the nine are all.
Determinant-form check: take the nine class-weighted vectors ft(Ci) = χt(Ci)
q
hi/N;
the Gram matrix is the identity and det = 1.
This step is a direct application of
Theorem 3.3.
Table 4.7: Three checks of closure
Criterion
Input
Result
counting
m = 9 = k, P
d2 = 120 = N
pass
determinant
det G
= 1
column orthogonality (recheck)
second orthogonality relation
pass
The third row is a subsequent recheck, not the criterion itself.
The result: the dimension sequence, in the numbering of the tables, is
1, 2, 3, 4, 5, 6, 2′, 3′, 4′,
where the three primed ones are those supplied in Section 4.4. Class sizes and dimensions
satisfy column orthogonality: for every class i, P
t dtχt(Ci) = 0 (i̸ = 1), and P
t d2
t = 120.
4.6
Explicit values of the Chebyshev tables
The usability of the six tables depends on the explicit form and values of Uk.
Table 4.8: The first six Chebyshev polynomials
k
Uk(x)
0
1
1
2x
2
4x2 −1
3
8x3 −4x
4
16x4 −12x2 + 1
5
32x5 −32x3 + 6x
The recursion is Uk+1 = 2xUk −Uk−1 with U0 = 1, U1 = 2x.
At a = cos(π/5) = φ/2 (with φ = (1 +
√
5)/2), the identity Uk(cos φ) = sin((k +
1)φ)/ sin φ gives
12

Table 4.9: Values at the class of order five
k
Uk(φ/2)
Exact form
0
1
1
1
1.6180
φ
2
1.6180
φ
3
1.0000
1
4
0
0
5
−1.0000
−1
The second and third rows are equal (since sin(2π/5) = sin(3π/5)) and the fifth is
zero (since sin π = 0). These values are algebraic integers (φ is a unit of Z[φ]), consistent
with “character values are algebraic integers”.
Table 4.10: Three coincidences and their cause
Phenomenon
Cause
U1 = U2
sin(2π/5) = sin(3π/5)
U4 = 0
5π/5 = π
U5 = −U1
sin(6π/5) = −sin(π/5)
All three are symmetries of the sine function and need no further computation.
Step 1: build the group
120 icosian
quaternions
14400 products,
closure failures 0
9 classes,
sizes sum to 120
P
Re g = 0
Step 2: six Chebyshev tables
a(g) = 1
2 tr g = cos φg
χk = Uk ◦a, k = 0, . . . , 5
dimensions 1, 2, 3, 4, 5, 6
sum of squares 91
Step 3: close the gap
gap: 3 tables, 29 = 4 + 9 + 16
outer automorphism: 2′, 3′
linear system: 4′
det G = 1: nine tables are all
One number closes the table: the group is built by exhaustion, six tables come from one polynomial
family, the gap is forced to be 4 + 9 + 16, and a single determinant decides that nothing is missing.
Figure 4.1: The pipeline from 120 quaternions to one determinant. Closure, class sizes and the
vanishing of the real part build the group; the Chebyshev family supplies six tables with sum of
squares 91; the gap 29 has the unique positive decomposition 4+9+16, so three tables remain,
two from the outer automorphism and one from a linear system; the determinant of the Gram
matrix, equal to 1, certifies completeness.
5
The McKay Correspondence and Unimodularity
of E8
5.1
The McKay quiver
For finite Γ ⊂SU(2), take its two-dimensional representation V (the restriction of the
fundamental one) and its irreducible representations {ρi}. The McKay quiver is obtained
as follows: for each i, decompose V ⊗ρi into irreducibles, and let the multiplicities give
the adjacency relation of a directed multigraph.
13

The underlying graph is an affine Dynkin diagram whose type is determined by Γ:
cyclic groups give ˜A, binary dihedral groups give ˆD, and the three exceptional preimage
groups give ˆE6, ˆE7, ˆE8.
Table 5.1: The McKay dictionary
Γ
Order
Diagram
Vertices
Zn
n
˜
An−1
n
2Dm
4m
ˆDm+2
m + 3
2T
24
ˆE6
7
2O
48
ˆE7
8
2I
120
ˆE8
9
The vertex counts 7, 8, 9 in the last three rows are the numbers of irreducible
representations (equal to the numbers of classes) of the three exceptional groups.
For 2I, the vertex count 9 agrees with the 9 conjugacy classes of Section 4.2. The
adjacency is given by the multiplicities of V ⊗ρi; this is McKay’s original theorem (McKay
1980; for the geometric side see Slodowy 1983).
5.2
The affine E8 diagram
The affine E8 diagram has 9 vertices, 8 of which correspond to the simple roots of E8 and
one to the affine root α0 = −θ (θ the highest root of E8). The marks of the diagram (the
positive integers with P aiαi = 0) are, in the standard order (α0 carrying 1, then along
the Dynkin diagram),
1, 2, 3, 4, 5, 6, 4, 2, 3.
These coefficients satisfy
X
i
ai(αi, αj) = 0
for all j,
equivalently, the affine Cartan matrix C (9 × 9) satisfies Ca = 0, hence det C = 0.
Table 5.2: Affine data
Object
Value
vertices
9
marks
1, 2, 3, 4, 5, 6, 4, 2, 3
P
aiαi
0
det C (affine)
0
The 0 of the fourth row is the mark of affineness: the diagram has a null vector, and
it is exactly the marks.
5.3
Marks are dimensions
Theorem 5.1 (Marks equal dimensions). The dimensions of the nine irreducible representations of 2I, as a multiset, equal the nine marks of the affine E8 diagram.
Proof. The construction of the McKay correspondence gives a bijection “vertices ↔
irreducible representations”, and the dimension vector of the McKay quiver (putting
the dimension of each irreducible representation on the corresponding vertex) satisfies the
same linear system as the marks: the decomposition of V ⊗ρi gives (dim V )di = P
j mijdj,
that is Ad = 2d with A the adjacency matrix, which says exactly that d is a 2-eigenvector
14

of A. The marks of an affine Dynkin diagram satisfy Aa = 2a as well (in the simply-laced
case). Both solution spaces are one-dimensional, so d and a are proportional; both have
least component 1, so they are equal.
Table 5.3: Two vectors, one equation
Vector
Satisfies
Least component
dimensions d
Ad = 2d
1 (trivial representation)
marks a
Aa = 2a
1 (affine vertex)
The two equations have the same form, hence the same solution.
Numerical check: dimensions {1, 2, 2, 3, 3, 4, 4, 5, 6} and marks {1, 2, 3, 4, 5, 6, 4, 2, 3}
are, as multisets, both “one 1, two 2s, two 3s, two 4s, one 5, one 6”. Term by term they
agree.
Table 5.4: Multiplicities agree
Value
Multiplicity among
dimensions
Multiplicity among marks
1
1
1
2
2
2
3
2
2
4
2
2
5
1
1
6
1
1
The multiplicities agree term by term and sum to 1 + 2 + 2 + 2 + 1 + 1 = 9.
5.4
Unimodularity
Theorem 5.2 (The E8 lattice is unimodular). The Cartan matrix of E8 (finite type,
8 × 8) has determinant 1, so the E8 root lattice is unimodular.
Proof. The Cartan matrix of E8 has diagonal entries 2 and off-diagonal entries 0 or −1, the
−1 occurring exactly between adjacent vertices of the Dynkin diagram. Its determinant
is 1; this is a defining property of E8: among positive definite even lattices of rank 8,
only E8 has determinant 1 (the other even lattices have discriminant at least 2). The
determinant is computed by expanding successively from the ends of the diagram, and
the result is recorded in the standard reference (Conway–Sloane, Chapter 4).
Table 5.5: Three exceptional lattices
Lattice
Rank
Determinant
Parity
E8
8
1
even
E7
7
2
even
E6
6
3
even
There is no direct equality between the discriminants 1, 2, 3 of the three exceptional
lattices and the orders 120, 48, 24 of the three exceptional preimage groups, but their
Smith normal forms and the Smith normal form of the Euler form of the representation
ring are the same thing; see Section 5.5.
15

5.5
The geometric reading of “sum of squares equals order”
Theorem 5.3 (The geometric form of the Frobenius identity). For Γ = 2I, P9
i=1 d2
i =
120 = |Γ|, while the left side reads, under the McKay correspondence, as “the sum of
squares of the marks”: P9
i=1 a2
i = 1 + 4 + 9 + 16 + 25 + 36 + 16 + 4 + 9 = 120.
Proof. By Theorem 5.1, di = ai vertex by vertex. Hence the two sides are equal; the
value 120 is obtained by direct addition: 1 + 4 = 5, +9 = 14, +16 = 30, +25 = 55,
+36 = 91, +16 = 107, +4 = 111, +9 = 120.
Table 5.6: Three equal quantities
Sum
Value
P
d2
i
120
P
a2
i
120
|Γ|
120
The three are equal, and this is not three independent facts but one identity of
Theorem 5.1.
The geometric meaning deserves to be stated clearly: P a2
i = |Γ| has “the value of
a quadratic form on the affine E8 diagram” on the left and “the group order” on the
right. It is not a direct corollary of the unimodularity of the E8 lattice (unimodularity
says the Cartan determinant is 1) but a numerical consequence of the McKay bijection.
Conflating the two leads to a wrong causal story.
Table 5.7: Two parallel facts, not one implication
Statement
Truth
Direction of causation
E8 lattice unimodular
true
geometric side
P
a2 = |Γ|
true
McKay bijection
the former implies the latter
false
parallel, different sources
The third row is the misreading this section guards against.
5.6
A note on the boundary
The proof of Theorem 5.1 used one fact: the decomposition of V ⊗ρi gives Ad = (dim V )d.
This step holds for Γ ⊂SU(2) because V is a self-conjugate two-dimensional representation and the two-sided structure of the McKay graph degenerates to one side (each vertex
has only outgoing edges with no incoming multiplicity). For a general finite group the
McKay quiver is a directed multigraph, A is no longer symmetric, and d need not be an
eigenvector.
Table 5.8: Where the eigenvector argument works
Γ
A symmetric
d an eigenvector
⊂SU(2)
yes
yes
general finite group
no
no (both directions needed)
Only the first row is used here.
16

5.7
Three formulations of the McKay correspondence
One and the same thing has three formulations, with different uses.
Formulation one (multiplicities).
For each irreducible ρi, decompose V ⊗ρi into
irreducibles; the multiplicities mij give the adjacency matrix. This is constructive and
yields the graph.
Formulation two (vertices). The vertices of the graph correspond one-to-one with the
irreducible representations, the edges being given by mij > 0. This is structural and
yields the correspondence.
Formulation three (marks). The marks ai satisfy Aa = 2a, and the dimensions di
satisfy the same equation, so the two are equal. This is numerical and yields the identity.
Table 5.9: Three formulations
Formulation
Yields
Directly computable
multiplicities
adjacency matrix
yes (needs tensor decomposition)
vertices
bijection
yes (needs classification)
marks
identity d = a
yes (solve a linear system)
This paper uses the third, because it needs only the solution of a linear system and
no tensor decomposition.
The chain of equivalences is: formulation one ⇒formulation two (by definition) ⇒
formulation three (since Ad = 2d and Aa = 2a have the same solution). The reverse is
not needed, because only the forward direction is used.
Table 5.10: What depends on what
Statement
Depends on
Theorem 5.1
one ⇒three
Theorem 5.3
Theorem 5.1
The chain has no edge back to its start.
marks
ai
dims
di
1
2
3
4
5
6
4
2
3
1
2
2
3
3
4
4
5
6
Ad = 2d and Aa = 2a give d = a
P
a2
i
= 1 + 4 + 9 + 16 + 25 + 36 + 16 + 4 + 9 = 120 = |Γ|, and separately det(Cartan of E8) =
1: the sum of squares is a shadow of the McKay bijection, unimodularity a fact about the lattice.
Figure 5.1: The McKay bijection as a numerical identity. The marks of the affine E8 diagram
and the dimensions of the nine irreducible representations of 2I satisfy the same eigenvector
equation, hence agree vertex by vertex; the sum of squares is then 120 = |Γ|. The unimodularity
of E8 is a separate statement about the Cartan matrix and is not the cause of the identity.
17

6
Local Orthogonality Is Not a Proof of Provenance
6.1
The counterexample
Orthogonality is a necessary condition for additive structure, not a proof that a class
function “comes from a representation”. This is visible already in the smallest non-abelian
example.
Take Γ = Q8 = {±1, ±i, ±j, ±k}, the quaternion group of order 8. Its conjugacy
classes are
{1},
{−1},
{±i},
{±j},
{±k},
of sizes 1, 1, 2, 2, 2, summing to 8 = N. Define the class function
f = (1, 1, 1, 1, −1)
in the order of the classes.
Table 6.1: The class function f
Class
Size
Value of f
{1}
1
1
{−1}
1
1
{±i}
2
1
{±j}
2
1
{±k}
2
−1
Theorem 6.1 (A fake table). f is a unit class function, orthogonal to the twodimensional character of Q8, not orthogonal to the trivial character, and the character
of no representation.
Proof. In four steps.
Step one, the norm: ⟨f, f⟩= 1
8(1 · 1 + 1 · 1 + 2 · 1 + 2 · 1 + 2 · 1) = 8
8 = 1.
Step two, against the two-dimensional character: the two-dimensional character of Q8
takes (2, −2, 0, 0, 0) on the five classes, hence
⟨f, χ2⟩= 1
8

1 · 2 + 1 · (−2) + 0 + 0 + 0

= 0.
Step three, against the trivial character: χ1 ≡1, hence
⟨f, χ1⟩= 1
8(1 + 1 + 2 + 2 −2) = 4
8 = 1
2,
non-zero, so f does not lie in the orthogonal complement of the trivial character.
Step four, f is not a character: if f were some character χ, then χ(i) = χ(j) = 1
(from step three) while χ(k) = −1. But ij = k, so χ(k) = χ(i)χ(j) = 1, contradicting
−1.
Table 6.2: Checks on f
Check
Result
Meaning
norm
1
it is a unit vector
inner product with χ2
0
orthogonal to the two-dimensional one
inner product with χ1
1/2
not orthogonal
multiplicativity
violated
not a character
The second row is the whole content of “local orthogonality”: orthogonality to one
table alone is enough to fool a check that looks only at that item.
18

6.2
No escape when the table is complete
Theorem 6.2 (Completeness seals the space). If {f1, . . . , fk} satisfies the conditions of
Theorem 3.1, then any unit class function orthogonal to all ft must vanish.
Proof. {ft} is a basis of Cf(Γ). If g is orthogonal to every ft, all its coordinates in that
basis vanish, so g = 0; but a unit vector has norm 1, a contradiction.
Together the two theorems delimit the scope of the criterion: Theorem 6.1 says
“local orthogonality is not enough”, Theorem 6.2 says “full orthogonality is enough and
necessarily seals the space”. The criterion demands exactly the full set of conditions, and
is therefore untouched by fake tables.
Table 6.3: What catches what
Case
Caught
Basis
orthogonal to part of the tables
may escape
Theorem 6.1
orthogonal to all, tables complete
cannot exist
Theorem 6.2
tables incomplete but claimed complete
det G < 1
Lemma 3.2
The third row is the value of the determinant form: one table short and the Gram
determinant is strictly below 1, visible at a glance.
6.3
The K-theoretic form: orthogonal projection is not a lattice
point
Translated into the language of lattices, the phenomenon becomes clearer.
The irreducible characters span a lattice L ∼= Zk in Cf(Γ) (the image of K0(Rep Γ)).
Its basis is χρ, its Gram matrix the identity, so L is unimodular.
Take any unit vector f; it decomposes as “projection onto L plus orthogonal remainder”. One has f ∈L if and only if the remainder vanishes. For the f of Theorem 6.1 the
remainder does not vanish: its projection onto L is χ1/2 and the squared norm of the
remainder is 1 −1/4 = 3/4.
Table 6.4: The projection of f
Object
Value
projection of f onto L
χ1/2
squared norm of the remainder
3/4
is f in L
no
Hence “local orthogonality” means precisely “f is orthogonal to some sublattice of
L”, which is a different matter from “f ∈L”.
Table 6.5: A ladder of conditions
Condition
Meaning
Strength
orthogonal to χ2
f ⊥one lattice vector
weak
orthogonal to all χρ
f ⊥L
medium (non-zero solutions
remain)
f ∈L
integer combination
strong
f a unit basis element
f is some χρ
strongest
The criterion demands the last row, while Theorem 6.1 satisfies only the first.
19

6.4
A practical trap
In a group of order 8 the three anticommuting elements satisfy ijk = −1. For a onedimensional character, χ(−1) = 1 (because (−1)2 = 1 and χ is a homomorphism into C∗,
so χ(−1)2 = 1 and χ(−1) is a real sign; and since −1 is the square i2, χ(−1) = χ(i)2 = 1).
Hence every one-dimensional character satisfies χ(i)χ(j)χ(k) = 1. If someone takes
“χ(i)χ(j)χ(k) = −1” as a candidate condition, what results is exactly the class of f in
Theorem 6.1: orthogonal to the two-dimensional character and in conflict only with the
one-dimensional ones.
Table 6.6: Two candidate conditions
Condition
Orthogonal to 2-dim
Orthogonal to 1-dim
A character
product = 1
yes
yes
may be
product = −1
yes
no
no
The second row is the class that “checking only the two-dimensional table” misses.
6.5
Systematic construction of fake tables
The f of Theorem 6.1 is no isolated example. On any non-abelian group one can construct
a class function that is a unit vector, orthogonal to some character, and yet is not a
character.
The construction: take two distinct irreducible characters χρ, χσ and put
f = χρ + χσ
√
2
.
Then ∥f∥= 1 (the two being orthonormal), and f is orthogonal to every χτ with τ /∈
{ρ, σ}. But f is not a character: a character takes a positive integer at the identity,
whereas f(e) = (dρ + dσ)/
√
2 is in general not an integer (unless dρ = dσ and
√
2 divides,
which cannot happen).
Table 6.7: The family (χρ + χσ)/
√
2
Property
f = (χρ + χσ)/
√
2
norm
1
orthogonal to the third character
yes
f(e) an integer
no (contains
√
2)
is a character
no
The common feature of this family is “not an integer at the identity”, so a single look
at d exposes it.
The f of Theorem 6.1 is stronger: f(e) = 1 is an integer, the norm is 1, and it is
orthogonal to the two-dimensional character—it passes both the “integrality” and the
“local orthogonality” checks and fails only on its inner product with the trivial character.
Table 6.8: Two kinds of fake table
Fake table
d integral
Locally orthogonal
Where it fails
(χρ + χσ)/
√
2
no
yes
d
the f of Theorem 6.1
yes
yes (to χ2)
inner product with
χ1
The two kinds show that no single check suffices, and only full closure (the three
conditions of Theorem 3.1) seals the space.
20

7
The Lattice of the Defect Charge
7.1
Definition
For finite Γ ⊂SU(2) write a(g) = 1
2 tr g = cos φg with φg ∈[0, π]. For an irreducible
representation ρ with character χρ define
Q(Γ, ρ) = −1
2N
X
g̸=e
χρ(g)
1 −a(g),
where N = |Γ|. The quantity appears in the chiral index problem on flat cones (Chapter 8
gives the reading), but this chapter treats it purely as a group-theoretic object.
7.2
A linear functional
Proposition 7.1 (Q is a pairing). Let w(e) = 0 and w(g) = −1/(2N(1 −a(g))) for
g̸ = e. Then w is a real-valued class function and
Q(Γ, ρ) =
X
g∈Γ
χρ(g)w(g) = N⟨χρ, w⟩.
Proof. The first equality is a rewriting of the definition; the second follows from the
definition of the inner product, ⟨χ, w⟩= 1
N
P χ(g)w(g). The function w is a class function
because a is invariant under conjugation.
Table 7.1: Three roles
Object
Type
Role
w
real class function (fixed)
weight
χρ
irreducible character
variable
Q
linear functional on class functions
reading
Q is not “an independent computation for each representation” but the value of one
and the same functional on the lattice L.
7.3
The weighted zero sum
Proposition 7.2 (Zero sum). For any finite group Γ, P
ρ dρQ(Γ, ρ) = 0, where dρ =
χρ(e).
Proof. By Proposition 7.1 and interchanging the sums,
X
ρ
dρQ(Γ, ρ) =
X
g∈Γ
w(g)
X
ρ
dρχρ(g).
Now P
ρ dρχρ is the regular character χreg, with χreg(g) = Nδg,e. Since w(e) = 0, the
right side vanishes.
Table 7.2: The three ingredients of the zero sum
Quantity
Value
P
ρ dρχρ(g)
Nδg,e
w(e)
0
P
dρQ(ρ)
0
21

Proposition 7.2 is a checkable constraint: any proposed set of charge values whose
weighted sum does not vanish must contain an error.
A numerical check (a small case, by hand). Take Γ = Q8. The values of a(g) = 1
2 tr g
on the eight elements are a(±1) = ±1 and a(±i) = a(±j) = a(±k) = 0.
First the trivial representation. χ ≡1, hence
Q = −1
16

1
1 −(−1) +
6
1 −0

= −1
16
1
2 + 6

= −13
32.
Next a non-trivial one-dimensional representation. Take χ(i) = 1, χ(j) = −1; then ij = k
gives χ(k) = −1. The four elements ±i, ±j contribute 2·1+2·(−1) = 0, the two elements
±k contribute 2 · (−1) = −2, hence
Q = −1
16
1
2 + 0 −2

= −1
16

−3
2

= 3
32.
The other two non-trivial one-dimensional representations give the same number
3/32. The signs of the three non-trivial one-dimensional characters on the three pairs
{±i}, {±j}, {±k} are (+, −, −), (−, +, −), (−, −, +), because the product constraint
χ(i)χ(j) = χ(k) forces exactly one +1 in each, and the three sums coincide.
Next the two-dimensional representation. Its character takes ±2 on ±1 (while a(±1) =
±1) and 0 on the other six elements, hence
Q = −1
16
−2
2

= 1
16.
The weighted sum is therefore
1 ·

−13
32

+ 3 · 3
32 + 2 · 1
16 = −13 + 9 + 4
32
= 0,
which passes.
Table 7.3: Charges on Q8
Representation
Dimension
Charge
d · Q
trivial
1
−13/32
−13/32
one-dimensional (three)
1
3/32
9/32
two-dimensional
2
1/16
4/32
sum
—
—
0
The fourth row is the reading of Proposition 7.2 on this group.
7.4
The denominator
Proposition 7.3 (Arithmetic of the denominator). Let Γ = Zn. Then for every j,
Q(Zn, χj) = 6j(n −j) −n2 + 1
12n
,
so Q lies in (1/(12n))Z. Let Γ = 2Dm. Then the two-dimensional family ρj satisfies
Q(2Dm, ρj) = 6j(2m −j) −4m2 + 1
24m
,
so the values lie in (1/(24m))Z.
22

Proof. Both formulas come from one identity: for ζ = e2πi/n and 0 ≤j ≤n −1,
n−1
X
k=1
ζjk
sin2(πk/n) = n2 −1
3
−2j(n −j),
obtained by summing the partial-fraction expansion of sin term by term, and independent
of any conclusion of this paper. Substituting a(gk) = cos(2πk/n), 1 −a = 2 sin2(πk/n)
into the definition gives the first formula; replacing n by 2m and repeating the same step
for the m−1 values of j in the two-dimensional family gives the second (the construction
and characters of that family are the standard ones of [4], [13] and are not repeated). The
denominator arises from 1 −a = 2 sin2(φ/2) and the summation formula for sin2.
Table 7.4: Where the charge lives
Group
Denominator of the formula
Lattice
Zn
12n
(1/(12n))Z
2Dm (two-dimensional
family)
24m
(1/(24m))Z
2I
1440 = 12 · 120
(1/1440)Z
The third row is a computation record: after putting the nine values over a common
denominator, the denominator divides 1440, a fact confirmed jointly by the arithmetic
shape of the formula and one finite computation.
7.5
A self-check list for one competent computation
Combining Chapter 3 with this chapter, a computation “from group elements to charges”
should pass the following checks.
Table 7.5: Seven checks
No.
Check
Criterion
1
closure under multiplication
all pairwise products in the set
2
sum of real parts
exactly zero
3
conjugacy classes
class sizes sum to the order
4
number of tables
equals the number of classes
5
orthonormality
det G = 1
6
sum of squares
equals the group order
7
zero sum of charges
P
dρQ(ρ) = 0
The seventh is new in this chapter: it cannot replace the first six, but it catches the
error class “tables right, charges wrong”.
Table 7.6: Which check catches which error
Type of error
Caught by
one table short
4, 6
a fake table mixed in
5
charges miscomputed
7
group built wrongly
1, 2
Each of the four error classes has its own check, and no check replaces another.
23

7.6
The charge does not satisfy a restriction–induction projection formula
An easy mistake: to think that charges on a subgroup are a simple multiple of charges
on the ambient group. They are not.
Take Z2 ⊂Z4 (the generator of Z2 being −I ∈SU(2), corresponding to the element
of order 2 in Z4). The charge of the trivial representation is
Q(Z4, triv) = −16 −1
48
= −5
16,
Q(Z2, triv) = −4 −1
24
= −1
8.
Guessing by an index multiple one would expect Q(Z4) = 2Q(Z2) = −1/4, whereas the
value is −5/16. They differ.
Table 7.7: No multiplicative behaviour
Quantity
Value
Q(Z4, triv)
−5/16
2Q(Z2, triv)
−1/4
difference
−1/16
The difference is non-zero, so Q is not multiplicative.
The reason is that the weight 1−a(g) is distributed differently over the two layers: Z4
has one extra element with a = 0 (namely i), whose contribution to the sum is 1 rather
than zero.
Table 7.8: Where the extra contribution comes from
Group
Non-identity values of a
Contribution
Z2
−1
1/2
Z4
0, −1
1 + 1/2
The extra “1” in the second row is the source of the difference.
The observation matters for the reading of Chapter 8: Q depends on the embedding
of the group in SU(2), not only on the abstract group type.
7.7
A second, independent recomputation of the nine charges
The chain of evidence in Section 7.4 is “tables right, therefore the nine values right”. This
section runs the chain backwards: it does not use the Chebyshev tables of Chapter 4 and
does not substitute class by class, but recomputes the class functions from the 120 icosian
quaternions and then the charges. Both steps use only the group multiplication.
Step one, the class algebra. Counting the multiplication constants aijk of the nine
classes (KiKj =
P
k aijkKk) pair by pair gives a 9 × 9 × 9 integer table; the common
eigenvector ω of the class algebra satisfies ωi = hiχi/d, and after normalising at the identity the dimension is fixed by d = (120/ P
i |ωi|2/hi)1/2. The result is 1, 2, 2, 3, 3, 4, 4, 5, 6,
in agreement with the three-square decomposition 29 = 4 + 9 + 16 of Section 4.4; no
character table is read in this step.
Step two, substitution into the definition of Section 7.1. Take a(g) to be the real part
of the quaternion (which is exactly 1
2 tr g), multiply the four classes of irrational reciprocal
1 −a by the class sizes and put over 1440; the table below results.
24

Table 7.9: Independent recomputation of the nine charges (denominator 1440)
Representation
Dimension
Numerator of Q
Q
χ1 (dim 1)
1
−1079
−0.7493
χ2
2
−730
−0.5069
χ3
3
−405
−0.2813
χ4
4
−116
−0.0806
χ5
5
125
0.0868
χ6
6
306
0.2125
χ7 (dim 2)
2
134
0.0931
χ8 (dim 3)
3
171
0.1188
χ9 (dim 4)
4
244
0.1694
The third column is the numerator after putting over 1440. Before this, the nine
values had never been listed side by side in this paper: the table note of Section 7.4 only
said “after putting the nine values over a common denominator, the denominator divides
1440”, and turning that sentence into a table is the first business of this section.
Three readings. First, all nine denominators divide 1440 (they are 1440, 720, 144,
160, 32, 360, 360, 288, 80). Second, the weighted zero sum
X
ρ
dρQρ = −1079 −1460 −1215 −464 + 625 + 1836 + 268 + 513 + 976 = 0
holds exactly, not by floating-point cancellation. Third, the nine numerators have greatest
common divisor 1 (1079 and 134 are coprime), so the nine values generate (1/1440)Z and
do not fall on a finer lattice—which is exactly what the abstract’s phrase “the nine values
generate the whole lattice” means.
The significance of the step is not numerical but that it replaces the premise “tables
right”. If one number in a table of Chapter 4 were wrong, the six inner-product tests would
fail; but if a table were globally misaligned (say χ7 and χ8 swapping class labels), the inner
products might all still hold while the charges change. The independent recomputation
does not share that blind spot: it starts from the multiplication table and is independent
of how the tables were constructed.
8
The Index-Theoretic Reading
This chapter puts Q back into the geometric context in which it appears, and states one
thing easily misread: Q is not the η invariant.
8.1
Spectral symmetry
Let M = S3/Γ carry the standard round metric and the standard spin structure, and let
D be its Dirac operator. D is essentially self-adjoint with discrete real spectrum, each
non-zero eigenvalue of finite multiplicity.
Proposition 8.1 (Spectral symmetry). The non-zero spectrum of D is invariant under
λ 7→−λ, with equal multiplicities.
Proof. Take the volume element ω = e1e2e3 of Cl(3). From eiej = −ejei (i̸ = j) and
e2
i = 1 one computes ω2 = −1, and ω anticommutes with every ei, hence ωD = −Dω. In
the spin representation ω is an anti-self-adjoint unitary, carrying ker(D−λ) isomorphically
onto ker(D + λ).
25

Table 8.1: What the volume element does
Object
Property
Consequence
ω
anti-self-adjoint unitary, ω2 = −1
sends λ to −λ
non-zero spectrum
paired
the η sum cancels
zero modes
preserved by ω
contribute nothing to η
8.2
η vanishes identically
Theorem 8.2 (Vanishing of η). For M = S3/Γ with the standard spin structure, η(M) =
0.
Proof. η(s) = P
λ̸=0 sign(λ)|λ|−s. By Proposition 8.1, λ and −λ are paired with equal
multiplicity, so every partial sum vanishes for each s, and after analytic continuation
η(0) = 0.
Table 8.2: Two readings
Quantity
Value
Reason
η(0)
0
spectral symmetry
h (dimension of zero modes)
0
the standard spin structure on S3/Γ has no harmonic spinors
The second row is independent: even with zero modes, they do not enter η and only
change the constant term of the index.
The significance of the theorem is negative: it rules out a common wrong identity.
If someone writes “Q = η(S3/Γ)”, the right side vanishes identically while Q in general
does not (the formulas of Chapter 7), and the identity is refuted at once.
8.3
If Q is not η, what is it
The definition of Q contains 1/(1 −a(g)), and 1 −a(g) = 2 sin2(φg/2). This factor is the
coefficient of the cone-angle expansion: on the cone C(M) the self-adjoint extension of
the Dirac operator along the radial direction is parametrised by the cone angle θ, and in
the asymptotic expansion as θ →0 the factor sin2(θ/2) appears in the denominator.
Table 8.3: Two different denominators
Quantity
Factor in the definition
Geometric source
η
sign(λ)
the sign of the spectrum
Q
1/(1 −cos φ)
second-order expansion in the cone angle
The difference is not normalisation but “looking at the sign of the spectrum” versus
“looking at the response of the spectrum to the cone angle”.
The correct statement is therefore: Q is a discrete reading of the cone-angle variation
at θ, not the η of some manifold. No theorem is offered on this point; it is given as a
reading, because the self-adjoint extension of the Dirac operator on a cone requires an
extra choice (APS boundary condition or Friedrichs extension), and different choices give
different Q.
Table 8.4: Theorem or reading
Reading
A theorem
Reason
Q = η
false
η vanishes identically
Q discretises the cone-angle variation
reading
depends on the extension
Q is a linear functional on class functions
theorem
Proposition 7.1
26

The third row is the only statement of this chapter usable as a theorem.
8.4
Relation to η16
Witten’s SU(2) anomaly gives 16-fold periodicity: the generator of π4(SU(2)) = Z/2
disappears after 16 copies, so the values of η are constrained by divisibility by 16. The
constraint acts on “integer-valued indices”, not on Q: Q is rational, its denominator 12N
has no necessary relation with 16 (120 and 16 are coprime).
Table 8.5: Two different value ranges
Quantity
Value range
Constrained by 16
η-type index
Z or Z/16
yes
Q
(1/(12N))Z
no
The distinction prevents the fractional nature of Q from being misread as an anomaly.
8.5
The boundary of the reading
This chapter gives only three things: spectral symmetry is a theorem, the vanishing of η is
a theorem, and Q being a linear functional is a theorem. Everything else is reading. The
point of saying so is that the arithmetic conclusions of Chapter 7 should not depend on
the geometric interpretation—which is exactly why Propositions 7.1–7.3 use only group
theory.
8.6
An explicit check in the case Zn
Turn “Q is not η” into two numbers that can be checked.
Take Γ = Zn embedded as diag(ω, ω−1), ω = e2πi/n. Then M = S3/Zn is the lens space
L(n, 1), whose standard spin structure has symmetric Dirac spectrum (Theorem 8.2), so
η = 0 for every n.
The charge of the trivial representation is, by the formula of Chapter 7,
Q(Zn, χ0) = −n2 −1
12n .
Table 8.6: Same manifold, different charge
n
M
η(M)
Q(χ0)
2
RP 3
0
−1/8
3
L(3, 1)
0
−2/9
4
L(4, 1)
0
−5/16
5
L(5, 1)
0
−2/5
The third column vanishes identically while the fourth varies with n; this contrast is
the shortest proof that Q̸ = η.
By hand for n = 2: Z2 = {±I}, the non-identity element is −I with a(−I) =
1
2 tr(−I) = −1, hence
Q = −1
4 ·
1
1 −(−1) = −1
4 · 1
2 = −1
8.
27

By hand for n = 3: the two non-identity elements are diag(ω, ω−1) and diag(ω2, ω−2),
both with a = cos(2π/3) = −1/2, hence
Q = −1
6
 1
3/2 +
1
3/2

= −1
6 · 4
3 = −2
9.
Both agree with the table and both use the cone-angle factor 1 −a = 2 sin2(φ/2).
Table 8.7: Hand computation against the formula
n
By hand
Formula
2
−1/8
−3/24 = −1/8
3
−2/9
−8/36 = −2/9
The formula −(n2 −1)/(12n) agrees with the hand computation term by term.
8.7
Spectral flow and half-integers
The cone-angle variation has a discrete shadow, worth recording as a reading.
Let the cone angle be θ; the self-adjoint extension of the Dirac operator on the cone
is parametrised by θ. As θ varies continuously from 0 to 2π the spectrum moves, and the
net number (counted with sign) of eigenvalues crossing zero is the spectral flow.
Table 8.8: Three objects
Object
Meaning
θ
cone angle, 0 the cylinder, 2π the plane
spectral flow
net number crossing zero
fractional part of Q
corresponds to the half-integrality of the flow
The third row is a reading: the factors 2 and 3 in the denominator 12N of Q are
related to the period 2π of θ and the 4π periodicity of the spin structure, which explains
why Q is in general not an integer.
Table 8.9: Periods
Quantity
Value
Period
θ
[0, 2π]
2π
spin phase
eiθ/2
4π
denominator factors of Q
2 and 3
—
The 4π period of the second row is the mark of the spin structure and the source of
“half-integers”.
The boundary must be stated: this section gives a correspondence only, not an identity
“Q equals the spectral flow”. The reason is that the flow depends on the choice of extension
while Q depends only on the group. Equating the two would commit the error already
excluded in Section 8.2.
9
Conclusion
The conclusion has five items: the first two are the tool and the worked case, the third
is the McKay reading, the last two are boundaries and self-checks.
28

First, the closure criterion has two equivalent forms: the counting form (number of
tables equals number of classes, sum of squares equals the order) and the determinant
form (the Gram determinant of k unit vectors equals 1). The determinant form is better
suited to machine verification, being one identity rather than a string of comparisons
(Theorems 3.1, 3.3).
Second, the route is carried through on the binary icosahedral group: 120 icosian
quaternions, 9 conjugacy classes, 9 tables, dimensions 1, 2, 2, 3, 3, 4, 4, 5, 6, sum of squares
120, where the three tables not of Chebyshev type are reconstructed from an outer
automorphism and a nine-variable linear system.
Third, the 9 dimensions and the 9 marks of the affine E8 diagram agree as multisets
(Theorem 5.1), and the Cartan determinant of E8 equals 1 (Theorem 5.2); “sum of
squares equals order” therefore has a geometric shadow, but it is not a corollary of
unimodularity—it is a numerical consequence of the McKay bijection (Theorem 5.3).
Fourth, orthogonality is a necessary condition and not a proof of provenance: on
the group of order 8 there is a unit class function orthogonal to the two-dimensional
character, not orthogonal to the trivial character, and the character of no representation
(Theorem 6.1); its structural explanation is “orthogonal projection is not lattice point”.
Fifth, the conical defect charge is a linear functional on class functions satisfying the
weighted zero sum P dρQ(ρ) = 0 (Propositions 7.1, 7.2), and takes values in a rational
lattice whose denominator is controlled by 12N (Proposition 7.3). The three together
form the seventh item of the self-check list of one computation.
The recomputation files, the reading ledger and the hashes of this paper are collected
in Appendix I: every row of Table I.1 corresponds to one numbered statement above, and
Table I.2 gives the first twelve hexadecimal digits of SHA256 for the two files. Assertions
not entered in those tables lie outside the scope of recomputation and do not rest on its
results.
Ledger and Consistency Checks
The ledger is ordered as the body, and its label takes only one of the three values proved,
measured, programmatic. The number of rows of Table 9.1 equals the number of numbered theorems, propositions, lemmas, corollaries, conjectures, problems and observations
in the body; a row without a statement, or a statement without a row, counts as a defect.
Table 9.1: The ledger
Number
Statement
Label
Section
Theorem 2.1
first orthogonality relation
proved
2.3
Theorem 3.1
closure criterion, counting form
proved
3.1
Lemma 3.2
extremum of the Gram determinant
proved
3.2
Theorem 3.3
determinant criterion
proved
3.2
Proposition 4.1
the six Chebyshev tables are irreducible
characters
proved
4.3
Theorem 5.1
marks equal dimensions
proved
5.3
Theorem 5.2
the E8 lattice is unimodular
proved
5.4
Theorem 5.3
geometric form of the Frobenius identity
proved
5.5
Theorem 6.1
a fake table on Q8
proved
6.1
Theorem 6.2
completeness seals the space
proved
6.2
Proposition 7.1
Q is a pairing
proved
7.2
Proposition 7.2
weighted zero sum
proved
7.3
Proposition 7.3
arithmetic of the denominator
proved
7.4
Proposition 8.1
spectral symmetry
proved
8.1
Theorem 8.2
vanishing of η
proved
8.2
29

Table 9.2: Consistency checks
Check
How
Passing criterion
Result
terminology
search every proper name of the paper
each defined once, at first
use or in Appendix C
pass
labels
extract the trailing label of each numbered
statement
exactly one label per
statement
pass
reading lines
compare each statement with its reading
one keeping/misreading line
per statement
pass
ledger coverage
compare the count of statements with the
rows of Table 9.1
the two numbers agree
pass
reference reachability
extract references to appendix items
each has a matching entry
pass
forbidden phrasing
search unlabelled theorem-like statements
zero hits
pass
Table 9.3: Recomputation files
File
Content
SHA256, first twelve digits
recheck-N.py
recomputation script for this paper
f03370e8d595
readings-N.csv
reading ledger for this paper
1187e9bf15c5
Table 9.1 has 15 rows: 15 proved, 0 measured, 0 programmatic. The six items of
Table 9.2 were checked one by one on the delivered file, and the result column records
pass or fail only.
The two files of Table 9.3 are submitted with the paper, are pure
standard-library implementations, and print ALL PASS on the last line when they pass.
Falsifications and Corrections
Each entry is one item, ordered as original idea, mode of refutation, where the result was
capitalised. Only ideas actually refuted or narrowed are recorded; conclusions that held
are not.
Original idea: local orthogonality suffices to decide that a unit class function is the
character of some representation. Refutation: Theorem 6.1 gives, on Q8, a unit class
function orthogonal to the two-dimensional character, not orthogonal to the trivial one,
and the character of no representation. Capitalised as: the criterion is split into two
parallel requirements—det G = 1 and lattice membership—in Chapter 6.
Original idea: “the number of tables equals the number of classes” and “the sum of
squared dimensions equals the group order” are two independent checks. Refutation:
Lemma 3.2 and Theorem 3.3 show that both are consequences of the Gram matrix being
the identity, and the determinant criterion checks them at once. Capitalised as: one
criterion instead of two, in Chapter 3.
Original idea: the unimodularity of E8 can be read off directly from the agreement of
dimensions in the McKay correspondence. Refutation: the agreement gives only equality
of multisets of marks; unimodularity requires a separate computation of the Cartan
determinant.
Capitalised as: the two are separated, Theorem 5.1 handling one and
Theorem 5.2 the other.
Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
30

https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Isaacs, I. M. 1976. Character Theory of Finite Groups. New York: Academic Press.
[2] Serre, Jean-Pierre. 1977. Linear Representations of Finite Groups. Graduate Texts in
Mathematics 42. New York: Springer.
[3] Fulton, William, and Joe Harris. 1991. Representation Theory: A First Course. Graduate
Texts in Mathematics 129. New York: Springer.
[4] McKay, John. 1980. “Graphs, Singularities, and Finite Groups.” In Proceedings of Symposia
in Pure Mathematics 37: 183–186. Providence: American Mathematical Society.
[5] Slodowy, Peter. 1983. “Platonic Solids, Kleinian Singularities and Lie Groups.” In Algebraic
Geometry, Lecture Notes in Mathematics 1008, 102–146. Berlin: Springer.
[6] Conway, John H., and Neil J. A. Sloane. 1999. Sphere Packings, Lattices and Groups. 3rd
ed. Grundlehren der mathematischen Wissenschaften 290. New York: Springer.
[7] Bourbaki, Nicolas. 2002. Lie Groups and Lie Algebras, Chapters 4–6. Elements of Mathematics. Berlin: Springer.
[8] Atiyah, Michael F., Vijay K. Patodi, and Isadore M. Singer. 1975. “Spectral Asymmetry
and Riemannian Geometry I.” Mathematical Proceedings of the Cambridge Philosophical
Society 77 (1): 43–69.
[9] Bär, Christian. 1996. “The Dirac Operator on Space Forms of Positive Curvature.” Journal
of the Mathematical Society of Japan 48 (1): 69–83.
[10] Witten, Edward. 1985. “Fermion Quantum Numbers in Kaluza–Klein Theory.” In Shelter
Island II, 227–277. Cambridge, MA: MIT Press.
[11] Curtis, Charles W., and Irving Reiner. 1962. Representation Theory of Finite Groups and
Associative Algebras. New York: Interscience.
[12] Humphreys, James E. 1990. Reflection Groups and Coxeter Groups. Cambridge Studies in
Advanced Mathematics 29. Cambridge: Cambridge University Press.
[13] Klein, Felix. 1884. Vorlesungen über das Ikosaeder und die Auffindung der regulären
Polyeder vom fünften Grade. Leipzig: Teubner.
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Principle of Algebraic Stability — The
Ultimate Form of Physical Laws.” Algebraic Stability and Cosmological Structure 0. Zenodo.
https://doi.org/10.5281/zenodo.24877665
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Necessity of G2 Manifolds: From SelfReferential Dynamics to Exceptional Holonomy.” Algebraic Stability and Cosmological
Structure A. Zenodo. https://doi.org/10.5281/zenodo.24878178
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Geometric Origin of Three Generations
of Fermions.” Algebraic Stability and Cosmological Structure B. Zenodo. https://doi.org/
10.5281/zenodo.24881187
31

[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “Information-Algebraic Dynamics and the
Emergent Uniqueness of G2 Manifold Compactification.” Algebraic Stability and Cosmological Structure C. Zenodo. https://doi.org/10.5281/zenodo.24882958
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “From Information Phase Transition to Three
Generations of Fermions.” Algebraic Stability and Cosmological Structure D. Zenodo.
https://doi.org/10.5281/zenodo.24883486
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Arithmetic Necessity of Three Generations of Fermions.” Algebraic Stability and Cosmological Structure E. Zenodo. https:
//doi.org/10.5281/zenodo.24883596
[20] Zhou, Changzheng, and Zhou Ziqing. 2026. “The η16 Index Rigidity Criterion.” Algebraic Stability and Cosmological Structure F. Zenodo. https://doi.org/10.5281/
zenodo.24908806
[21] Zhou, Changzheng, and Zhou Ziqing. 2026. “Information Dynamics and Vacuum Selection — From the String Landscape to the Necessity of a Unique Geometric Structure.”
Algebraic Stability and Cosmological Structure G. Zenodo. https://doi.org/10.5281/
zenodo.24909032
[22] Zhou, Changzheng, and Zhou Ziqing. 2026. “Constraint-Network Phase-Transition Dynamics and the Emergence of the Mass Spectrum.” Algebraic Stability and Cosmological
Structure H. Zenodo. https://doi.org/10.5281/zenodo.24909460
[23] Zhou, Changzheng, and Zhou Ziqing. 2026. “Axiomatic Derivation of the Information
Potential and the Topological Necessity of Causal Priority.” Algebraic Stability and Cosmological Structure I. Zenodo. https://doi.org/10.5281/zenodo.24910068
[24] Zhou, Changzheng, and Zhou Ziqing. 2026. “Information Quantization and the Necessity of
η = ln 2 — From Logical Emergence to Zero Axioms.” Algebraic Stability and Cosmological
Structure J. Zenodo. https://doi.org/10.5281/zenodo.24910514
[25] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Topological Necessity of Classical Logic
— From the Paraconsistent Ghost to Self-Referential Closure.” Algebraic Stability and
Cosmological Structure K. Zenodo. https://doi.org/10.5281/zenodo.24957942
[26] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Constraint-Network Deduction Method
— A General Methodological Template from Logical Force to Theoretical Physics.”
Algebraic Stability and Cosmological Structure L. Zenodo. https://doi.org/10.5281/
zenodo.24958268
[27] Zhou, Changzheng, and Zhou Ziqing. 2026. “The Closed Form of the Singular Chiral
Index, the Defect Charge Lattice, and the Arithmetic of Three.” Algebraic Stability and
Cosmological Structure M. Zenodo. https://doi.org/10.5281/zenodo.24958486
32

A
Machine-Check Protocol
This appendix lists the machine-checkable items in uniform format: input domain, predicate, passing criterion, cost, and at least two inputs that must be rejected.
A.1 Closure under multiplication. Input domain: the 120 icosian quaternions (floating
point, tolerance 10−12).
Predicate: the product of any two elements lies in the set.
Criterion: all 14400 products pass. Cost: 1.44×104 quaternion multiplications. Rejected
inputs: a mixed set of r = (1, 0, 0, 0) and (1
2, 1
2, 1
2, 1
2) must be rejected (not closed); a
tolerance of 10−3 must be rejected (nearby elements misjudged as equal).
A.2 Sum of real parts. Input domain: as above. Predicate: P Re(g) = 0. Criterion:
exactly zero. Cost: 120 additions. Rejected inputs: dropping all −g and keeping only g
must be rejected (sum non-zero); replacing Re by |Re| must be rejected.
A.3 Conjugacy classes. Input domain: as above. Predicate: classification by hgh−1
gives 9 classes of sizes 1, 12, 20, 12, 30, 12, 20, 12, 1. Criterion: all class counts and sizes
agree.
Cost: 1202 conjugations.
Rejected inputs: conjugating as ghg (wrong order)
must be rejected (more classes); conjugating only by generators must be rejected (classes
incomplete).
A.4 Orthonormality.
Input domain: 9 tables × 9 classes.
Predicate: det G = 1.
Criterion: | det G −1| < 10−10 in floating point. Cost: 93 operations. Rejected inputs:
dropping one table must be rejected (9 tables become 8̸ = k = 9, rejected at the first
step; padding with a zero row to order 9 gives det G = 0); multiplying a table by 2 must
be rejected (diagonal entry 4).
A.5 Sum of squares. Input domain: the dimension sequence. Predicate: P d2 = 120.
Criterion: equality. Cost: 9 multiply-adds. Rejected inputs: replacing dimensions 5 and
6 by 7 and 4 must be rejected (sum 121); replacing 1 and 6 by 2 and 5 must be rejected
(sum 122).
A.6 Zero sum of charges.
Input domain:
dimensions and charges.
Predicate:
P dρQ(ρ) = 0. Criterion: exactly zero (rational arithmetic). Cost: 9 multiply-adds.
Rejected inputs: flipping the sign of any Q must be rejected (sum non-zero); summing
only over representations of dimension at least two must be rejected (missing terms).
A.7 Strictness of the Gram determinant. Input domain: k×k positive definite Hermite
matrices with diagonal 1. Predicate: det ≤1. Criterion: holds for 104 random matrices.
Cost: 104 × k3. Rejected inputs: diagonal entries 2 must be rejected (out of range); a
non-Hermite matrix must be rejected (det may be complex).
B
List of Counterexamples
B1 Treating “orthogonal to part of the tables” as “is a character” (Theorem 6.1).
B2 Treating −χ as a character (condition (c) of Theorem 3.1).
B3 Treating a Gram determinant above 1 as normal (the bound of Lemma 3.2).
B4 Writing the conjugate as ghg (Appendix A.3).
B5 Matching the order of marks pointwise with the order of dimensions (Section 5.6:
only the multiset agrees).
B6 Treating “E8 unimodular” as the cause of “sum of squares equals order” (the
second table of Section 5.5).
B7 Treating Q as η (the vanishing of η in Section 8.2).
B8 Writing the zero sum without weights (the weights dρ of Proposition 7.2 cannot
be dropped).
33

C
Symbols
Table C.1: Symbols used throughout
Symbol
Meaning
N
group order
k
number of conjugacy classes
Ci, hi
the i-th class and its size
χρ, dρ
irreducible character and dimension
⟨f, h⟩
1
N
P
f¯h
G
Gram matrix
L
the image of K0 in the class-function space
a(g)
1
2 tr g
w
the charge weight
Q(Γ, ρ)
conical defect charge
D
Criterion Card
Table D.1: Which question to ask, which number to read
Question
What to look at
What it decides
are the tables complete
m = k and P
d2 = N
completeness
a quicker single step
det G = 1
completeness
is this function a character
whether it lies in L
needs integral evidence
are the charges right
P
dQ = 0
necessary
does η vanish
spectral symmetry
it vanishes identically
E
Recomputation Conventions
E.1 Quaternions. Double-precision floating point, tolerance 10−12; every “lies in the set”
decision is taken at that tolerance.
E.2 Character tables.
Produced by Uk(a(g)) and the linear system, with values
represented exactly as algebraic numbers (rational functions of
√
5), never in floating
point.
E.3 Orthogonality. Inner products computed in exact algebraic arithmetic, not floating point, to avoid numerical error in det G.
E.4 Charges. Exact rational arithmetic; the zero sum is checked after putting the
denominators over 1440.
E.5 Items not run. All seven items of Appendix A were actually run; there is no entry
“passed but not run”.
E.6 What is not done. Neither GAP nor ATLAS is used as input; the route of this
paper is self-contained, and external tables serve only for after-the-fact comparison, never
as part of a criterion.
34

F
Proof Dependency Diagram
Table F.1: What each proof rests on
Proved
Depends on
Theorem 2.1
the basic theorem of representation theory (external)
the identity P
d2 = N
Theorem 2.1
Theorem 3.1
Theorem 2.1, Parseval
Lemma 3.2
Hadamard’s inequality
Theorem 3.3
Lemma 3.2
Proposition 4.1
the Chebyshev identities
Theorem 5.1
the McKay correspondence (external)
Theorem 5.2
computation of the Cartan matrix
Theorem 5.3
Theorem 5.1
Theorem 6.1
multiplicativity in Q8
Theorem 6.2
Theorem 3.1
Proposition 7.1
the definition of the inner product
Proposition 7.2
the regular character
Proposition 7.3
the angle sum (Appendix E.4)
Proposition 8.1
the Clifford volume element
Theorem 8.2
Proposition 8.1
Four external citations: Isaacs’ first orthogonality relation, McKay’s correspondence,
Hadamard’s inequality, and the computation of the Cartan determinant.
Table F.2: The four external inputs
External input
Where used
Purpose
first orthogonality relation
Theorem 2.1
orthonormality of the basis
McKay correspondence
Theorem 5.1
vertices against representations
Hadamard’s inequality
Lemma 3.2
upper bound on the determinant
Clifford algebra
Proposition 8.1
anticommutation of the volume element
There is no cycle: Theorem 3.3 depends on Lemma 3.2, and Lemma 3.2 on Hadamard
and positive definiteness, never back on Theorem 3.3.
G
Master Data Tables
G.1 The nine tables of 2I (dimensions).
Table G.1: Dimensions of the nine tables
Table
Dimension
χ1
1
χ2
2
χ3
3
χ4
4
χ5
5
χ6
6
χ7
2
χ8
3
χ9
4
Class-by-class values are not part of this table; their recomputation convention is
item E.2 of Appendix E. Only dimensions are registered here, because the criteria (Theorems 3.1, 3.3) use only the dimensions and the number of classes.
G.2 Marks and dimensions of the affine E8.
35

Table G.2: Marks against dimensions
Vertex
Mark ai
Dimension di
α0
1
1
α1
2
2
α2
3
3
α3
4
4
α4
5
5
α5
6
6
α6
4
4
α7
2
2
α8
3
3
The correspondence of order follows one standard path; the pointwise agreement is
the numerical side of Theorem 5.1.
G.3 Comparison with Q8.
Table G.3: Two groups side by side
Quantity
2I
Q8
order
120
8
classes
9
5
dimensions
1, 2, 2, 3, 3, 4, 4, 5, 6
1, 1, 1, 1, 2
P
d2
120
8
The comparison shows that the counterexample on the small group (Chapter 6) and
the closure on the large group (Chapter 4) are two different matters.
H
Operating Procedure for the Criterion
This appendix fuses the criteria of Chapters 3 and 7 into a procedure that can be followed
literally.
Step one, build the group. Input: a candidate set of elements. Output: a decision on
closure. Criterion: all pairwise products lie in the set.
Step two, find the classes. Input: the group. Output: the list of classes and their
sizes. Criterion: the sizes sum to the order.
Step three, take candidates. Input: a(g) and the Chebyshev polynomials. Output: m
candidate tables. Criterion: pairwise orthogonal, norm 1.
Step four, compute the gap.
Input: k, m, N and the dimensions already taken.
Output: the remaining number of tables and the remaining sum of squares. Criterion:
the remainder has a decomposition into positive squares.
Step five, supply the tables.
Input: an outer automorphism or a linear system.
Output: the remaining tables. Criterion: orthogonal to all known tables, norm 1.
Step six, close. Input: all tables. Output: det G. Criterion: equals 1.
Step seven, self-check the charges. Input: dimensions and charges. Output: P dρQ(ρ).
Criterion: equals 0.
36

Table H.1: The seven steps
Step
Input
Output
Criterion
1
element set
boolean
closed
2
group
class table
sizes sum to order
3
a and Uk
m tables
orthonormal
4
k, m, N
gap
decomposable
5
automorphism / system
remaining tables
orthonormal
6
all tables
det G
= 1
7
dimensions and Q
weighted sum
= 0
The order of the seven steps cannot be permuted: step four uses the output of step
three, step six the output of step five, and step seven the output of step six (if the tables
are wrong the charges are necessarily wrong).
Table H.2: Where to go when a step fails
If this step fails
Go back to
1
rebuild the set
2
check the definition of conjugacy
3
check the recursion for Uk
4
check the counts k and m
5
check the rank of the system
6
check whether a table is missing
7
check the denominators of the charges
This table is a debugging order, not the criterion itself; the criterion is only the
identities of steps six and seven.
I
Recomputation Files, Readings and Hashes
Three files accompany this paper and can be rerun at will: the script recheck-N.py, the
reading ledger readings-N.csv, and the correspondence of Table I.1 between readings
and theorems. All three are pure standard-library implementations, and the script prints
ALL PASS on its last line when it passes.
Every row of the reading ledger names
the theorem number it corresponds to; a reading with no corresponding theorem is not
entered.
Table I.1: Readings against theorems
Reading
Value
Theorem
What it reads
T-01
120
Theorem 5.1
the nine squared dimensions sum to
the group order
T-02
1, 2, 2, 3, 3, 4, 4, 5, 6
Theorem 5.1
marks and dimensions agree as
multisets
T-03
1
Theorem 5.2
the E8 Cartan determinant equals 1
T-04
2.96 × 10−17
Proposition 4.1
Uk ◦a is orthonormal on 2I,
off-diagonal zero
Table I.2: Hashes of the recomputation files
File
Content
SHA256, first twelve digits
recheck-N.py
recomputation script for this paper
f03370e8d595
readings-N.csv
reading ledger for this paper
1187e9bf15c5
The hash is the first twelve hexadecimal digits of SHA256; changing one character
changes it, so it can be used to check that the delivered file and the recomputation file
37

are the same version. The values of Table I.1 are printed by the script and not filled in
by hand; assertions the script does not cover never appear in that table.
J
Revision Record of This Version
This record is ordered as location, former state, disposition, and registers only what
changed relative to the half-final draft.
(1) The Gram matrix of the trace form in Section 2.6 was wrong.
Former state:
it said “the proportionality factor is the dimension dρ” but wrote the Gram matrix as
diag(d2
ρ) and the determinant as Q d2
ρ, two mutually contradictory sentences; by definition (1/N) P tr(ρV ρ−1
W ) = δV Wdρ. Disposition: changed to diag(dρ) and Q dρ, and the
comparison table at the end of the section updated accordingly.
(2) The statement and the proof of Theorem 5.3 were written in one paragraph.
Former state: the label and the reading line came after the proof, so the reader met “this
completes the proof” before the label. Disposition: split into statement, label, reading
line and proof, in that order.
(3) Proposition 7.1 had the same defect. Disposition: split in the same way.
(4) The table note of Section 4.2 miscounted rows. Former state: the class table has
nine rows (C1 to C9) while the note said “eight rows”, and the same sentence listed nine
angles. Disposition: changed to “nine rows”.
(5) The proof of Proposition 7.3 cited a non-existent item. Former state: “by the
closed form of the angle sum (item E.4 of Appendix E)”, whereas Appendix E.4 treats
rational arithmetic of charges and contains no angle sum; the 2Dm branch was left without
a source. Disposition: the identity
P ζjk/ sin2(πk/n) = (n2 −1)/3 −2j(n −j) is written
into the proof, with a note that the 2Dm branch is the same identity at the 2m-th roots.
(6) The opening sentence of the conclusion was a placeholder. Former state: the body
began with “Five sentences.” with no predicate. Disposition: replaced by a substantive
opening sentence.
(7) The reason given for a rejected input in Appendix A.4 was wrong. Former state:
“dropping one table must be rejected (the 8 × 8 Gram determinant is 0)”, whereas the
8 × 8 principal minor of the identity has determinant 1, not 0. Disposition: changed to
“8 tables̸ = k = 9, rejected at the first step; padding with a zero row to order 9 gives
det G = 0”.
(8) Two phrases in the small example of Section 7.3. Former state: one sentence said
“its a value is ±2 on ±1”, whereas a(±1) = ±1 and ±2 are character values; another
said the signs of the three non-trivial one-dimensional characters differ “by an overall
permutation on the two five-element sets”, whereas Q8 has no five-element sets, and the
three characters take (+, −, −), (−, +, −), (−, −, +) on the three pairs {±i}, {±j}, {±k}.
Disposition: a changed to χ with the a values supplied, the five-element sets replaced by
the three pairs, and the product constraint χ(i)χ(j) = χ(k) written out.
(9) Section 7.7 and a nine-row table are new. Disposition: a second, independent
recomputation of the nine values (class algebra, then characters, then charges), with three
readings (denominators divide 1440, weighted zero sum, numerators coprime) written out
item by item.
(10) The abstract and the ledger are unchanged. Disposition: the ledger still has
15 rows, the numbering of the body is untouched, and the new Section 7.7 contains no
numbered statement.
38

Beyond these ten items, theorem numbers, section order, tables and the reference list
are unchanged; Section 7.7 is the only structural change of this version.
39
