<!-- text track of attachments/Algebraic Stability and Cosmological Structure O - Arithmetic Obstruction to the Chiral Charge of a Conical Defect --- the p-adic Decomposition of the Discriminant and the Reality Threshold.pdf
     sha256(pdf) = a55cd1f1c241748dcb0278247e22b97e4598d9aa5a21865d5a0f600a334a79dd
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume O of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure O Arithmetic Obstruction to the Chiral Charge of a
Conical Defect — the p-adic Decomposition of the
Discriminant and the Reality Threshold
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 11, 2026
Abstract
Let Γ be a finite subgroup of SU(2), let the transverse section be the spherical
space form S3/Γ, and let the cone be flat. To every irreducible representation ρ of
Γ one attaches a group-theoretic quantity Q(Γ, ρ), the chiral charge of the conical
defect.
The main conclusion is an exclusion: apart from the two exceptional preimage
groups of orders 24 and 48, no finite subgroup admits a self-conjugate irreducible
representation with Q = 3.
The three stretches of the argument are mutually
independent: the cyclic stretch (any order) reduces to one quadratic equation, the
binary dihedral stretch to a parity contradiction and a second quadratic equation,
and the order-120 stretch to a finite computation that can be checked term by term.
The second layer concerns the obstruction itself: the discriminant appears twice,
as 5176 = 23 · 647 and 20728 = 23 · 2591, and neither is a perfect square; moreover
“not a square” has a locatable cause—the 2-adic valuation is 3, an odd number.
This is raised to a criterion (Proposition 8.3), and the obstruction is shown to
sit exactly on the constant term: delete the constant term and the discriminant
becomes a perfect square at once (Proposition 8.4).
The third layer is a quantitative critical phenomenon. The charge of a cyclic
group, as a function of j, is a strictly concave parabola whose vertex value is
(n2 + 2)/(24n), crossing 3 near n = 72. The equation n2 −72n + 2 = 0 is the
condition “vertex value equals 3”, and 72 = 24 · 3 is not an arbitrary number. The
order at which the vertex crosses 3 and the order at which 3 is attained exactly
differ by one: 3 is realised exactly at order 73, but only by a non-self-conjugate
complex representation.
A final section gives the index-theoretic reading: the spectral symmetry of the
Dirac operator on S3/Γ makes η vanish identically, so Q is not η but a discretisation
of the cone-angle variation; the factors 2 and 3 in the denominator 12N of Q
correspond to the 2π period of the cone angle and the 4π periodicity of the spin
structure.
Keywords: conical defect; chiral charge; self-conjugate representation; discriminant; padic valuation; exceptional preimage group
1

1
Introduction
In constructions of Kaluza–Klein type the number of chiral fermions usually reduces to
an index of the compact part. When the compact part carries singularities the index is
no longer a single topological quantity but depends on the geometry of a neighbourhood
of the singularity. The cleanest class of singularities is the cone: the transverse section
M is a three-manifold and the metric reads dr2 + r2gM in the radial direction.
If the spinor field on the cone is to be well defined and the cone tip is to produce no
extra boundary contribution, M must be a spherical space form S3/Γ. This is the only
geometric premise of the paper. It presses the index on a continuous manifold into a
sum over a finite group, so that the problem turns from a numerical search into an exact
decision.
What is decided here is the weakest and most decidable link: whether a single conical
defect can by itself give net chiral number 3. If this class of defects cannot, then “3
forced by a single geometric defect” fails within this setting, and one must change the
mechanism rather than enlarge the search.
Three threads run through the text. The first is the classification into three families
(cyclic, binary dihedral, three exceptional preimages); the first two are fully parametrised,
so a conclusion can be given for every order, while of the third only the order-120 group
falls inside the present computation, the groups of orders 24 and 48 being left unanswered.
The second is the arithmetic shape of the obstruction: a discriminant appears twice,
neither time a perfect square, and “not a square” can be pinned to an odd valuation at a
single prime. The third is the separation of reality from reachability: 3 is reachable, but
the representation reaching it is not self-conjugate.
One discipline: the geometric origin is never used as a theorem. The main theorem
(Chapter 7) uses only the explicit definition of Q; the geometric interpretation is given in
the last chapter as a reading and is irrelevant to its proof. The arrangement is deliberate:
a numerical decision should depend only on its own definition.
One methodological choice must also be stated.
Making Q = 3 is a Diophantine
condition, not an inequality; hence no stretch of the proof says “the bound is too small,
so 3 is out of reach”, every stretch says “the equation has no solution”. The difference
in strength is large: the former fails as parameters vary, the latter does not. Chapter 9
gives a concrete counterexample: relying on the intuition “the numbers are not large”
would conclude at m = 20000 that Q is far beyond 3 and hence wrongly suppose the
obstruction to be one of size.
The structure is as follows.
Chapter 2 gives the definition and four boundaries;
Chapter 3 gives the classification and three lemmas; Chapters 4 to 6 treat the three
families; Chapter 7 merges them into the main theorem; Chapter 8 gives the arithmetic
structure of the obstruction; Chapter 9 gives the reality dichotomy; Chapter 10 gives
the index-theoretic reading; Chapter 11 concludes; the appendices give the machinecheck protocol, the list of counterexamples, the symbol table, the criterion card, the
recomputation conventions, the dependency diagram and the master data tables.
The sources of the language and of a few facts are given here, with numbers matching the reference list. [1] McKay’s correspondence gives the dictionary between finite
subgroups and affine Dynkin diagrams; [2] Slodowy sets regular polyhedra, Kleinian
singularities and Lie groups side by side; [3] Du Val and [4] Coxeter are the classical
treatment of quaternions and rotation groups of regular polyhedra; [5] Conway and
Smith’s monograph on quaternions and octonions gives explicit multiplication; [6] Fulton
2

and Harris supply the language of representation theory; [7] Atiyah–Patodi–Singer and
[10] Bär are the source for the η invariant and the Dirac spectrum on space forms; [8]
Witten discusses Kaluza–Klein fermion quantum numbers; [9] Gradshteyn and Ryzhik’s
tables give the trigonometric sums used here; [11] Serre’s arithmetic course gives the
basic facts on discriminants and p-adic valuations; [12] Lam’s monograph on quadratic
forms treats discriminants and square classes; [13] Isaacs’ character theory supports the
criteria for self-conjugate representations. The thirteen places serve only for background
orientation; no assertion of this paper depends on the details of any of their proofs.
2
The Charge: Definition and Geometric Premise
2.1
Definition
Let Γ ⊂SU(2) be finite with N = |Γ|. For g ∈Γ write a(g) =
1
2 tr g ∈[−1, 1] and
a(g) = cos φg with φg ∈[0, π]. Then
1 −a(g) = 2 sin2(φg/2).
For an irreducible representation ρ with character χρ define
I(Γ, ρ) = 1
N
X
g̸=e
χρ(g)
1 −a(g),
Q(Γ, ρ) = −I(Γ, ρ)
2
,
and call Q the chiral charge of the conical defect.
Table 2.1: The four quantities
Quantity
Definition
Range
a(g)
1
2 tr g
[−1, 1]
1 −a
2 sin2(φ/2)
[0, 2]
I
weighted sum divided by N
real (χ real or in pairs)
Q
−I/2
real (as above)
The “real” of the third and fourth rows is evident only for self-conjugate representations; for a non-self-conjugate one, Q is in general complex, its conjugate being given by
the conjugate representation.
2.2
Four boundaries
Four boundaries must be drawn about the origin, or the quantity will be misread as a
physical theorem.
First, the geometric interpretation is conditional. Q is the normalised form of the
Dirac chiral index on the cone only under the setting: cone flat, M a standard spherical
space form, standard spin structure, and the APS-type boundary term set to zero. If any
condition fails, Q remains the group-theoretic quantity defined here but is no longer that
index.
Second, multiple defects and flux are outside the scope. Two defects cancelling, flux
terms and non-flat transverse geometry all change the summation structure and are not
touched.
Third, the origin is not used as a theorem. The main theorem holds for Q, and Q
is explicitly defined; even if a complete derivation of the geometric interpretation were
missing, the main theorem would be unaffected.
3

Fourth, the origin has two independent checks. One: for the trivial representation of
Zn, Q = −(n2 −1)/(12n), and for n = 2 to 16 this agrees term by term with the Dirac
spectrum solved directly on the lens space. Two: for the quaternion group of order 8,
computing element by element from the definition gives Q = 1/16 for the two-dimensional
representation and −13/32, 3/32, 3/32 for the one-dimensional ones, in agreement with
the formulas of Chapter 5 specialised to that group.
Table 2.2: The four boundaries
Boundary
Content
Effect on the main theorem
1
the four geometric conditions
none (the theorem uses only the definition)
2
multiple defects and flux
none
3
origin not used as theorem
none
4
two checks
support
The second column is the restriction, the third the statement that the restriction does
no damage to the conclusion.
2.3
Why this normalisation
The weight 1/(1 −a(g)) is not chosen at random. It diverges as g →e, and the leading
term of the divergence is 2/φ2, exactly the radial behaviour of the Green function on
a three-dimensional cone.
Putting it in the denominator amounts to subtracting the
singularity at the cone tip from the sum and keeping only the finite part.
Table 2.3: Three candidate weights
Weight
Behaviour near g = e
Geometric meaning
1/(1 −a)
∼2/φ2
radial derivative of the three-dimensional Green
function
constant
no singularity
unrelated to the cone
1/(1 −a)2
∼4/φ4
too strong, the divergence cannot be removed
The second row says why a constant weight cannot be used: the resulting quantity
would be independent of the cone angle. The third says why the power cannot be raised:
the sum would diverge.
2.4
Why only g̸ = e
The identity is excluded from the definition because 1 −a(e) = 0. After the exclusion Q
is finite, which Chapter 4 makes explicit (an n appears in the denominator, coming from
the average over n elements).
Table 2.4: Which terms enter
Term
Counted
Reason
g = e
no
the weight diverges
g̸ = e
yes
the weight is finite
the limit g →e
no
it would add an extra constant
The third row says why no limit is taken: taking the limit changes the normalisation
and the result would no longer equal the closed form of Chapter 4.
4

2.5
Why −I/2 and not −I
The factor 1/2 in the normalisation has two sources, and both give the same number;
this is half the reason the quantity deserves a name of its own.
The first source is the trace. In the two-dimensional representation of SU(2) the trace
of g is 2 cos φ, and a(g) uses half of it. Replacing a by the trace changes the denominator
to 2 −tr, shifts the weight by a factor 2, and makes Q four times larger.
The second source is the denominator. 1 −a = 2 sin2(φ/2); if that 2 is absorbed into
the numerator, the shape of Q is unchanged but the closed forms of Chapter 4 acquire a
factor 2, the denominator changing from 12n to 6n, and the arithmetic statement “the
denominator divides 12N” breaks—the denominator at 2I would be 720 rather than 1440,
and 720 divides no natural quantity of the shape 12N.
Table 2.5: Three normalisations
Normalisation
Shape of the denominator
Denominator at 2I
−I
6n, 12m, 720
720
−I/2
12n, 24m, 1440
1440
−I/4
24n, 48m, 2880
2880
The second row is the form adopted here; it agrees with the uniform denominator
12N: 12 · 120 = 1440, and 12 · (4m) = 48m is divisible by 24m (since 24m | 48m).
The advantage of a uniform denominator is decidability rather than elegance: once
every charge lies in (1/(12N))Z, “Q = 3” is equivalent to “a certain integer equals 36N”,
an integer equation rather than a real one. The discriminants of Chapters 4 and 5 are
exactly the discriminants of that integer equation.
2.6
The behaviour of Q on the representation ring
Q is a linear functional on the class-function space and therefore extends linearly in the
dimension to the representation ring: for a formal integer combination χ = P aρχρ, put
Q(χ) = P aρQ(ρ). But Q is not a ring homomorphism.
Table 2.6: Not a ring homomorphism
Operation
Behaviour of Q
direct sum χ ⊕ψ
additive
tensor χ ⊗ψ
not multiplicative
conjugate χ
takes the conjugate value
The non-multiplicativity is visible at once: Q(triv)̸ = 0 while triv ⊗triv = triv, and
a ring homomorphism would force Q(triv) ∈{0, 1}.
The property is useful: it shows that reasoning of the form “multiply two charges
to get a third” has no basis, and the arithmetic structure of Chapter 8 must be built
representation by representation, not transported through tensor products.
3
Three Families and Three Lemmas
3.1
Classification
Proposition 3.1 (Classification of finite subgroups). Let Γ ⊂SU(2) be finite. Then Γ
is isomorphic to one of: a cyclic group Zn; a binary dihedral group 2Dm of order 4m; or
5

one of the three exceptional preimage groups 2T, 2O, 2I of orders 24, 48, 120.
Proof. This is the classical conclusion of the McKay correspondence (McKay 1980; for the
geometric side Slodowy 1983). Only the conclusion is used; the proof is not repeated.
Table 3.1: Coverage of this paper
Family
Order
Answered here
Zn
n
yes (any n)
2Dm
4m
yes (any m)
2T
24
no
2O
48
no
2I
120
yes (finite computation)
The third column is the coverage; the last two rows are the gaps, marked explicitly
in Chapter 7.
3.2
The angle sum
Lemma 3.2 (Angle sum). For an integer n ≥2 and 0 ≤j ≤n −1, with ζ = e2πi/n,
Sj :=
n−1
X
k=1
ζjk
sin2(πk/n) = n2 −1
3
−2j(n −j).
Proof. Write P(j) = (n2 −1)/3 −2j(n −j) and gj = Sj −P(j). From 2 cos(2πk/n) −
2 = −4 sin2(πk/n) one gets Sj+1 −2Sj + Sj−1 =
P
k ζjk(ζk −2 + ζ−k)/ sin2(πk/n) =
−4 Pn−1
k=1 ζjk, and Pn−1
k=1 ζjk equals n −1 for j ≡0 and −1 otherwise. On the other hand
Pj+1 −2Pj + Pj−1 = 4 at interior points and also 4 −4n across the seam. Subtracting:
at interior points the second differences of S and P are both 4, and at the seam S is
−4(n −1) = 4 −4n while P is 4 −4n as well, so the second difference of g on the cycle
Z/n vanishes identically, that is gj = α + βj.
By symmetry: Sj = Sn−j (replacing k by n −k leaves sin2 unchanged and conjugates
ζjk, and the two terms have the same real part) and Pj = Pn−j. Hence gj = gn−j, and
substituting into the linear form gives β(2j −n) = 0 for all j, so β = 0. Finally the value
at j = 0, P sin−2(πk/n) = (n2 −1)/3, gives α = 0.
Table 3.2: Four numerical checks
n
j
Sj
(n2 −1)/3 −2j(n −j)
3
0
8/3
8/3
3
1
−4/3
−4/3
4
0
5
5
4
2
−3
−3
The second and fourth rows take symmetric points, the others check negative values.
3.3
The self-conjugacy criterion
Lemma 3.3 (Self-conjugacy for cyclic groups). Let Γ = Zn be embedded as diag(ω, ω−1),
ω = e2πi/n, with character χj(gk) = ωjk. Then χj is self-conjugate if and only if n | 2j.
Proof. Self-conjugacy means χj = χj; comparing element by element gives ω2jk = 1 for
all k, equivalent to n | 2j.
6

Table 3.3: How many self-conjugate characters
n
self-conjugate j
Count
odd
0
1
even
0, n/2
2
The two values of the second row give the two charges of Chapter 4.
3.4
The other criterion for self-conjugacy
For general Γ ⊂SU(2), self-conjugacy can be decided by the Frobenius–Schur indicator:
ν(ρ) = 1
N
X
g∈Γ
χρ(g2) ∈{1, 0, −1}.
ν = 1 is real type, ν = 0 complex type, ν = −1 quaternionic type. All three satisfy
χ = χ, but only the real type can be realised on a real vector space.
Table 3.4: The three types
ν
Type
χ real-valued
1
real
yes
0
complex
no (χ̸ = χ)
−1
quaternionic
yes
The third row is the one used here: most representations of SU(2) are quaternionic,
and their characters are still real-valued, so “χ real” is not “real type”.
3.5
Where the three families sit on one line
The three families can be placed on one diagram. Take the number of vertices of the
respective affine Dynkin diagram; it equals the number of irreducible representations.
Table 3.5: Vertex counts
Family
Affine diagram
Vertices (= classes)
Zn
˜
An−1
n
2Dm
ˆDm+2
m + 3
2T
ˆE6
7
2O
ˆE7
8
2I
ˆE8
9
The third column is the other face of the classification: the number of classes is given
by the number of vertices. The nine classes of Chapter 6 are the nine vertices of ˆE8.
This correspondence is not decoration.
It says the three families are not “three
arbitrary examples” but the two ends of one spectral line: the cyclic group is a chain, the
binary dihedral group a chain with one reflection, the three exceptional ones the three
ways of closing a chain. The nine classes of Chapter 6 are nine not because they were
counted but because ˆE8 has nine vertices.
Table 3.6: Degrees of freedom
Family
Parameter
Freedom
Zn
n ≥1
1
2Dm
m ≥2
1
2T, 2O, 2I
none
0
7

The third column explains why the first two families allow a conclusion “for any
order” while the third must be computed group by group: the former have a continuous
parameter, the latter are three isolated points.
3.6
Self-conjugate is not the same as real type
Three criteria must be kept apart: χ real-valued, χ self-conjugate (that is χ = χ), and ρ
realisable on a real space (ν = 1).
Table 3.7: Three criteria compared
Group
Representation
χ self-conj.
ν
Real
Zn
χj, n | 2j
yes
1 or −1
depends on
n, j
2Dm
two-dimensional ρj
yes
1
yes
2I
all nine
yes
1 or −1
partly
The second column notes that all nine representations of 2I are self-conjugate (all
its characters are real-valued), so all nine values of Chapter 6 are real and any one of
them might equal 3; this is why 2I needs a case-by-case check rather than one or two
computations.
The word “self-conjugate” is used here in the weakest sense: χ = χ, that is Q real.
This is the minimum requirement for “Q = 3” to make sense. The stronger “realisable
over R” would leave the conclusion of Chapter 9 unchanged but shrink the coverage, and
is therefore not used.
4
The Cyclic Groups
4.1
The closed form
Theorem 4.1 (Charge of a cyclic group). Let Γ = Zn and ρ = χj. Then
Q(Zn, χj) = 6j(n −j) −n2 + 1
12n
.
Proof. By Definition 2.1, a(gk) = cos(2πk/n) and 1 −a = 2 sin2(πk/n), so I = Sj/(2n).
Lemma 3.2 gives Q = −I/2 = −Sj/(4n) = −[(n2 −1)/3 −2j(n −j)]/(4n), which
rearranges to the stated form.
Table 4.1: Five values
n
j
Q
2
0
−1/8
2
1
1/8
3
0
−2/9
4
0
−5/16
4
2
3/16
The fourth and fifth rows take j = n/2, the second self-conjugate value.
The shape of the closed form deserves a look of its own. The numerator is quadratic
in j and has the form “j times n−j”. This is not an algebraic accident: it comes from the
term −2j(n −j) of Lemma 3.2, and that term comes from the degeneration of the linear
solution of the second-difference equation under symmetry. In other words concavity
(next section) is a direct consequence of Lemma 3.2.
8

4.2
The two self-conjugate values
Theorem 4.2 (The self-conjugate branch). Let ρ be self-conjugate. Then Q takes only
two values: for j = 0, Q = −(n2−1)/(12n); for n even and j = n/2, Q = (n2+2)/(24n).
Proof. By Lemma 3.3 self-conjugacy allows only j = 0 and, for even n, j = n/2. Substituting into Theorem 4.1: j = 0 gives −(n2 −1)/(12n); j = n/2 gives [6(n/2)(n/2) −n2 +
1]/(12n) = [3n2/2 −n2 + 1]/(12n) = (n2/2 + 1)/(12n) = (n2 + 2)/(24n).
Table 4.2: The two branches
Branch
Q
Sign
j = 0
−(n2 −1)/(12n)
always negative
j = n/2
(n2 + 2)/(24n)
always positive
The positive value grows linearly in n, which is used in Chapter 9.
4.3
Neither value equals 3
Theorem 4.3 (Exclusion for cyclic groups). For every n ≥2, neither of the two values
above equals 3.
Proof. The first branch Q = −(n2 −1)/(12n) < 0̸ = 3. For the second, set it equal to 3:
n2 + 2
24n
= 3
⇐⇒
n2 −72n + 2 = 0,
whose discriminant is 722 −8 = 5184 −8 = 5176 = 23 · 647, and 647 is prime, so 5176 is
not a perfect square and the equation has no integer solution.
Table 4.3: The equation of the second branch
Quantity
Value
equation
n2 −72n + 2 = 0
discriminant
5176
factorisation
23 · 647
a square
no
Here 647 is prime (
√
647 ≈25.4, and no prime below 26 divides it).
Note that there is no lower bound on the order: the first branch is always negative,
and the equation of the second has no integer solution for any n. A bound is not the tool
here.
4.4
Q is strictly concave as a function of j
Proposition 4.4 (Discrete concavity). Fix n and put Qj = Q(Zn, χj). Then
Qj+1 −2Qj + Qj−1 = −1/n < 0
at every interior point j. Hence Q is strictly concave in j and attains its maximum at
j = n/2 (n even) or j = (n ± 1)/2 (n odd).
9

Proof. The second difference of the quadratic 6j(n −j) is (j + 1)(n −j −1) −2j(n −j) +
(j −1)(n −j + 1) = −2. Hence the second difference of Q is 6 · (−2)/(12n) = −1/n. The
constant and n2 terms have zero second difference.
Table 4.4: The case n = 6
n
j
Qj
Distance to the vertex
6
1
−5/72
−1/3
6
3
19/72
0 (vertex)
6
5
−5/72
−1/3
For n = 6 the vertex is at j = 3: Q = [54 −35]/72 = 19/72 ≈0.2639. The two sides
j = 1 and j = 5 share the value −5/72, below the vertex by 24/72 = 1/3.
Table 4.5: The three positions
Position of j
Q
j = 0
−(n2 −1)/(12n)
j = n/2 (n even)
(n2 + 2)/(24n)
j = (n ± 1)/2 (n odd)
(n2 −1)/(24n)
The third row differs from the second by 3/(24n): for odd n there is no j = n/2, the
vertex falls between two integers and each takes (n2 −1)/(24n).
The proposition turns “where 3 is most likely attained” into a question with a location:
there is one vertex and everything else is smaller. Section 4.5 obtains the critical order
from this.
4.5
The critical order 72
By Proposition 4.4, for even n the largest charge is V (n) = (n2 + 2)/(24n).
Table 4.6: Crossing 3
n
V (n)
V −3
70
2.9185
−0.0815
71
2.9592
−0.0408
72
3.0012
+0.0012
73
3.0431
+0.0431
The exact values are: 70 gives 4902/1680; 71 gives (5041 + 2)/1704 = 5043/1704; 72
gives 5186/1728; 73 gives 5331/1752.
The fourth column shows the vertex still 0.041 short at n = 71 and already 0.0012
beyond at n = 72. The crossing lies between 71 and 72, and the switch point is given by
n2 + 2
24n
= 3
⇐⇒
n2 −72n + 2 = 0
⇐⇒
n = 36 ±
√
1294,
with
√
1294 ≈35.972, so the two roots are 0.028 and 71.972. The second root is the order
at which “the vertex value equals 3” exactly; it is not an integer, falling short by 0.028.
Table 4.7: The switch point
Quantity
Value
equation
n2 −72n + 2 = 0
roots
36 ±
√
1294
positive root
≈71.972
nearest integer
72
10

The third row says “the vertex exactly equals 3” can happen only at a non-integer
order; at integer orders one is either slightly short or slightly beyond.
The observation explains two things. First, why 72 appears in the equation: because
72 = 24 · 3, and the slope coefficient of the condition “vertex value = 3” is 1/24. Second,
why the constant term is 2: because the 2 of the vertex formula (n2 + 2)/(24n) comes
from merging 3n2/2 (the value of 6j(n−j) at j = n/2) with −n2 +1, and the 1, doubled,
is the constant term 2.
Table 4.8: Where the numbers in the equation come from
Source
Expression
Role in the equation
the slope 1/24
(n2 + 2)/(24n) ∼n/24
gives 72 = 24 · 3
the vertex term 3n2/2
6j(n −j) at j = n/2
merges with −n2 into n2/2
the constant 1
the numerator 1 of +1/(12n)
doubled into 2
The third row is where this chapter joins Chapter 8: the constant term 2 is not a slip
of the pen, it has a definite source.
4.6
Prime order
For n = p prime, all j = 1, . . . , p −1 are non-self-conjugate (p odd), so there is no reality
constraint and all p −1 values may equal 3.
Table 4.9: Small primes
p
j giving 3
2
none (only ±1/8)
3
none (−2/9)
73
j = 34 and j = 39
5
none
The third row is supplied by Chapter 9: Q(73, 34) = Q(73, 39) = 3, the two values
being symmetric by concavity.
Table 4.10: Maximum against 3
Order
Largest value
Reaches 3
5
1/5
no
72 (composite control)
3.0012
no (no integer vertex)
73
3.0431
yes (at j = 34 and 39)
At p = 5: Q(5, 2) = [6 · 2 · 3 −24]/60 = 12/60 = 1/5, the largest of the five values.
At 73 the maximum is near the vertex, but 3 is attained exactly at two places, located
in Chapter 9.
11

n
V
1
2
3
4
20
40
60
80
100
level 3
V (n) = n2+2
24n
vertex value of the
cyclic charge
crosses 3 at
36 +
√
1294 ≈71.972
n = 72: 3.0012
n = 73: 3.0431
Figure 4.1: The vertex value V (n) = (n2 + 2)/(24n) of the cyclic charge against the level 3.
The curve crosses 3 at the non-integer order 36 +
√
1294 ≈71.972 (gold); the integer orders 72
(orange) and 73 (purple) lie just beyond. The shaded band above the level line marks where
the vertex exceeds 3—an inequality that is necessary but nowhere sufficient, since 3 is attained
only where a particular integer j makes the numerator divisible.
5
The Binary Dihedral Groups
5.1
Structure
Let Γ = 2Dm of order 4m, generated by a (of order 2m) and b with b2 = am, bab−1 = a−1.
The angle of a is 2πk/(2m), so a(g) = cos(2πk/(2m)); the trace of bak vanishes and its
a-value is 0.
Table 5.1: The a-values on 2Dm
Element type
Count
a-value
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
The two central elements of the second and third rows must be counted separately
from the rest.
5.2
The two-dimensional family
Theorem 5.1 (Charge of a two-dimensional representation). For j = 1, . . . , m −1 the
two-dimensional irreducible representation ρj has character χ(ak) = 2 cos(2πjk/(2m))
and χ(bak) = 0, with charge
Q(ρj) = 6j(2m −j) −4m2 + 1
24m
.
Proof. The bak terms have zero character and contribute nothing.
The ak terms are
cos(2πjk/(2m)) divided by sin2(πk/(2m)), and their sum over k = 1, . . . , 2m −1 equals
(Sj + S2m−j)/2 = Sj (by Lemma 3.2 and Sj = Sn−j with n = 2m). Hence I = Sj/(4m)
and Q = −Sj/(8m); substituting Lemma 3.2 and rearranging gives the stated form.
12

Table 5.2: Five values of the two-dimensional family
m
j
Q
2
1
1/16
3
1
−5/72
3
2
13/72
4
1
−1/8
4
2
3/32
For m = 2, 2D2 = Q8, and its single two-dimensional representation has charge 1/16,
in agreement with the check of Section 2.2.
5.3
Exclusion for the two-dimensional family
Theorem 5.2 (Exclusion for the two-dimensional family). For any m ≥2 and 1 ≤j ≤
m −1, Q(ρj)̸ = 3.
Proof. Set Q = 3:
6j(2m −j) −4m2 + 1 = 72m
⇐⇒
6j(2m −j) = 4m2 + 72m −1.
The left side is a multiple of 6, hence even (and divisible by 3); the right side is even
for 4m2 + 72m and odd after subtracting 1.
An even number equals an odd one, a
contradiction.
Table 5.3: The two sides
Side
Parity
Divisible by 3
left
even
yes
right
odd
no
Parity alone suffices; no discriminant is needed.
The proof is shorter than that of Chapter 4, not because the problem is easier but
because the denominators differ: the 24 in 24m leaves an odd constant 1 between the two
sides, whereas the 12 in 12n keeps that constant inside the numerator so that the two
sides have the same parity. For the same class of equations, the 2-adic valuation of the
denominator decides which tool applies.
5.4
The one-dimensional family
The one-dimensional representations of 2Dm are determined by the values (ε, β) on a, b,
subject to ε2m = 1, β2 = εm and β ∈{±1} (the image of a one-dimensional representation
is abelian, so β can only be ±1 when the representation is self-conjugate).
Theorem 5.3 (Charge of a one-dimensional representation). Put A(m) = (4m2 −
1)/(48m) > 0. Then the three self-conjugate branches have charges: for ε = 1, β = 1,
Q = −A(m) −1/4; for ε = 1, β = −1, Q = −A(m) + 1/4; for ε = −1 (only m even),
Q = (2m2 + 1)/(48m).
Proof. The ak part is 1
2
P
k εk/ sin2(πk/(2m)). For ε = 1, Lemma 3.2 with j = 0 and
n = 2m gives ((2m)2 −1)/6 = (4m2 −1)/6; for ε = −1, j = m gives −(2m2 + 1)/6. The
b part is β P
k εk: for ε = 1 it is β(2m −1), for ε = −1 the signs cancel and it is zero.
Adding and dividing by 4m gives I, and Q = −I/2 gives the three formulas.
13

Table 5.4: The three branches at m = 2
Branch
Q
Value at m = 2
ε = 1, β = 1
−A −1/4
−13/32
ε = 1, β = −1
−A + 1/4
3/32
ε = −1
(2m2 + 1)/(48m)
3/32
At m = 2 the third column gives the four one-dimensional representations of Q8 (one
from the first branch, one from the second, two from the third), in agreement with the
check of Section 2.2.
5.5
Exclusion for the one-dimensional family
Theorem 5.4 (Exclusion for the one-dimensional family). None of the three branch
charges equals 3.
Proof. Three branches. First: Q = −A −1/4 < 0̸ = 3. Second: setting −A + 1/4 = 3
gives A = −11/4 < 0, contradicting A > 0. Third: setting (2m2 + 1)/(48m) = 3 gives
2m2 −144m + 1 = 0, with discriminant 1442 −8 = 20736 −8 = 20728 = 23 · 2591, and
2591 is prime, so it is not a perfect square.
Table 5.5: Three different obstacles
Branch
Equation
Type of obstruction
one
Q < 0
sign
two
A = −11/4
sign (A > 0)
three
2m2 −144m + 1 = 0
discriminant 20728
The three types differ and cannot be merged. The two right sides differ by 1/2 because
the two charges themselves differ by 1/2; they are two independent equations and must
not be mixed.
5.6
Counting the branches
Two things must be kept apart: the number of one-dimensional representations, and the
number of charges.
Table 5.6: Representations and charges
Parity of m
One-dim. reps
Self-conjugate
Distinct charges
odd
2
2
2
even
4
4
2
The second and third columns agree (all one-dimensional representations of the
quaternion group are of real type); the fourth is the number of distinct charge values:
for even m the two ε = −1 branches merge into one value.
Table 5.7: The three branch values
m
A(m)
Branch one
Branch two
Branch three
3
35/144
−71/144
−1/144
—
4
63/192
−37/64
−5/64
11/128
5
99/240
−53/80
−13/80
—
14

For m = 3, A = (36 −1)/144 = 35/144 and the first branch is −35/144 −1/4 =
−71/144; for m = 4, A = 63/192 and the third branch is (32 + 1)/192 = 11/128; for
m = 5, A = 99/240 = 33/80.
The three rows are an independent check of A(m): the first and second branches differ
by 1/2, and 1/2 = 72/144 = 32/64 = 40/80 holds row by row; the third branch exists
only for even m and is always positive.
5.7
Relation to Chapter 4
2Dm contains Z2m = ⟨a⟩as a subgroup of index 2. The denominators of the two closed
forms are 24m and 12n with n = 2m, that is 24m and 24m, the same.
Table 5.8: The same denominator
Group
Order
Denominator
Zn (n = 2m)
2m
24m
2Dm
4m
24m
The denominators agree but the coefficients differ: the leading numerator term is
6j(2m −j) in both cases, and the difference sits in the second term, −4m2 against
−n2 + 1 = −4m2 + 1.
Table 5.9: Term by term
Term
Z2m
2Dm
leading
6j(2m −j)
6j(2m −j)
second
−4m2 + 1
−4m2 + 1
The two rows agree, which says the charge of the two-dimensional representation of
2Dm equals that of the corresponding character of Z2m.
This is no coincidence: the
restriction of the two-dimensional representation to ⟨a⟩is exactly the character of Z2m,
and the bak terms have zero character and contribute nothing.
The observation has a use: the two-dimensional family of Chapter 5 needs no separate
proof, being the case n = 2m of Chapter 4 plus a zero contribution. It is written out
separately here so that the “zero contribution” step is visible.
6
The Exceptional Group 2I
6.1
Building the group and checking it
Take the 120 unit quaternions: the 16 of the form (±1, ±1, ±1, ±1)/2; the 8 of the
form (±1, 0, 0, 0) together with their coordinate permutations; the 96 of the form
(±φ, ±1, ±1/φ, 0)/2 with even permutations and all signs, where φ = (1 +
√
5)/2.
Table 6.1: Six checks
Check
Result
multiplication closed
14400 products, 0 failures
sum of real parts
exactly 0
conjugacy classes
9, of sizes 1, 12, 20, 12, 30, 12, 20, 12, 1
orthonormality
9 tables pairwise orthogonal, norm 1
dimensions
1, 2, 2, 3, 3, 4, 4, 5, 6
sum of squares
120 = group order
15

Six items, all passed: the first two check the group, the last four check the tables.
6.2
The a-values of the nine classes
a(g) = Re(g) for a unit quaternion, so only the real part of the coordinates is read off.
Table 6.2: The nine classes
Class
Order
Size
a-value
1A
1
1
1
2A
2
1
−1
3A
3
20
−1/2
6A
6
20
1/2
4A
4
30
0
5A
5
12
(
√
5 −1)/4
5B
5
12
−(
√
5 + 1)/4
10A
10
12
(
√
5 + 1)/4
10B
10
12
−(
√
5 −1)/4
The fourth column holds the exact values of cos φ for φ = 2π/3, π/3, π/2, 2π/5, 4π/5,
π/5, 3π/5.
All nine a-values lie in Q(
√
5), which is the whole reason exact checking is possible
here: all eigenvalues and all weights 1/(1 −a) sit in the same quadratic field, so the
summation produces no rounding.
Table 6.3: Weights
Class
1 −a
Reciprocal
2A
2
1/2
3A
3/2
2/3
6A
1/2
2
4A
1
1
5A
(5 −
√
5)/4
(5 +
√
5)/5
5B
(5 +
√
5)/4
(5 −
√
5)/5
10A
(3 −
√
5)/4
3 +
√
5
10B
(3 +
√
5)/4
3 −
√
5
The sum of the four irrational reciprocals is rational: 12[(5 +
√
5)/5 + (5 −
√
5)/5] +
12[(3 +
√
5) + (3 −
√
5)] = 24 + 72 = 96.
This summation prepares Section 6.4: the irrational parts cancel when summed by
class, so all nine charges are rational and their denominators contain only 2, 3, 5.
6.3
The nine character tables
The first six are given by Chebyshev polynomials of the second kind, χk(g) = Uk(a(g)),
of dimensions 1 to 6, with the recursion U0 = 1, U1 = 2a, Uk = 2aUk−1 −Uk−2. The last
three are the Galois conjugates of the first two (
√
5 7→−
√
5) and their tensor product.
Write λ = (1 +
√
5)/2 and µ = (1 −
√
5)/2, so λ + µ = 1 and λµ = −1.
16

Table 6.4: The nine characters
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
The 5A value of χ1 is −µ = (
√
5 −1)/2 ≈0.618, that is 2 cos(2π/5); the 5B value is
−λ ≈−1.618, that is 2 cos(4π/5).
Table 6.5: Where each table comes from
Table
Dimension
Source
χ0 to χ5
1, 2, 3, 4, 5, 6
Uk(a)
χ6
2
Galois conjugate of χ1
χ7
3
Galois conjugate of χ2
χ8
4
χ1 ⊗χ6
The dimensions in the second column sum to 24 and their squares to 120.
Check: ⟨χi, χj⟩= (1/120) P
t |Ct|χi(t)χj(t) holds for all nine tables (1 on the diagonal,
0 off it), which is 81 identities. All characters are real-valued, so the inner product needs
no conjugation; this was settled in Section 3.4.
Table 6.6: Orthogonality checks
Check
Range
Result
orthonormality
81 inner products
all pass
regular character
8 non-unit classes
P
dχ = 0
sum of squared dimensions
1+4+4+9+9+16+16+25+36
120
The eight identities of the second row are the class-by-class check of
P
ρ dρχρ(g) = 0
for g̸ = e; they yield the weighted zero sum of Section 6.5 directly.
6.4
The nine charges
Substituting the a-values of Section 6.2 and the tables of Section 6.3 into the definition
and summing by class (excluding 1A):
Table 6.7: The nine charges
ρ
d
P
t |Ct|χ(t)/(1 −a(t))
Q
χ0
1
1079/6
−1079/1440
χ1
2
730/6
−73/144
χ2
3
405/6
−9/32
χ3
4
116/6
−29/360
χ4
5
−125/6
25/288
χ5
6
−306/6
17/80
χ6
2
−134/6
67/720
χ7
3
−171/6
19/160
χ8
4
−244/6
61/360
The third column is the raw sum S =
P |Ct|χ(t)/(1 −a(t)), the fourth Q = −S/240.
17

Over the common denominator 1440:
Table 6.8: Common denominator 1440
ρ
Numerator (denominator
1440)
Value
χ0
−1079
−0.7493
χ1
−730
−0.5069
χ2
−405
−0.2813
χ3
−116
−0.0806
χ4
125
0.0868
χ5
306
0.2125
χ6
134
0.0931
χ7
171
0.1188
χ8
244
0.1694
The largest absolute value is that of χ0, 1079/1440 ≈0.7493.
6.5
Three self-checks
Table 6.9: Self-checks
Check
Content
Result
denominators
all nine values over 1440 = 12 · 120
pass
weighted zero sum
P
ρ dρQ(ρ) = 0
pass
bound
max |Q| = 1079/1440 < 1
pass
Each of the three can be checked independently. The weighted zero sum, term by term:
1(−1079) + 2(−730) + 3(−405) + 4(−116) + 5(125) + 6(306) + 2(134) + 3(171) + 4(244)
= −1079 −1460 −1215 −464 + 625 + 1836 + 268 + 513 + 976 = 0.
The nine summands cancel, and this cannot be explained by numerical coincidence:
it comes from the second row of Section 6.3 (P dχ = 0 class by class), hence holds for
any nine values satisfying that one constraint, of which there happens to be exactly one
solution here.
Table 6.10: The two halves
Term
Value
sum of negative terms
−4218
sum of positive terms
+4218
total
0
The second and third rows are two independent numbers; their equality is a conclusion,
not an assumption.
The divisibility by 1440 has a structural reason as well: the sum of the four irrational
reciprocals gives powers of 2, 3, 5 for each class, and multiplying by the class sizes
(1, 12, 20, 30) leaves only factors of 2, 3, 5; 1440 = 25 · 32 · 5 is the upper bound of those
factors.
6.6
Why 2I has no discriminant obstruction
The obstructions of Chapters 4 and 5 both take the form “a quadratic equation has no
integer solution”. At 2I there is no equation, because 2I has only nine discrete points.
18

Table 6.11: Shape of the obstruction
Family
Number of parameters
Shape of the obstruction
Zn
1 (n) plus j
quadratic discriminant
2Dm
1 (m) plus j
parity plus quadratic discriminant
2I
0
comparison of nine numbers one by one
The second column explains why the third row has no equation: with no free parameter there is no equation “as the parameter varies”, only finitely many numbers.
The bound 1079/1440 < 1 has an expectable source. For any finite group
|Q(ρ)| ≤dρ
2N
X
g̸=e
1
1 −a(g),
and for 2I one has P
g̸=e 1/(1 −a(g)) = 1079/6 ≈179.83, hence |Q(ρ)| ≤dρ · 0.7493.
Table 6.12: Crude bound against actual value
ρ
d
Crude bound d · 0.7493
Actual |Q|
χ0
1
0.7493
0.7493
χ5
6
4.496
0.2125
The first row attains equality (χ0 ≡1 makes the inequality an equality); the second
is far from the bound because χ5 vanishes or is negative on several classes.
The table shows the crude bound can exclude only dimensions 1, 2, 3 (since d·0.7493 <
3 requires d ≤4), and is insufficient for d = 5, 6. Hence excluding 3 cannot rest on the
crude bound alone and must compare the numbers one by one—which is exactly what
the finite computation does.
6.7
Exclusion
Theorem 6.1 (Exclusion for the order-120 group). For every irreducible representation
ρ of 2I, Q(2I, ρ)̸ = 3.
Proof. The nine rows of Section 6.4 give nine exact rational numbers; comparing each
with 3, the largest is 1079/1440 and the smallest −1079/1440, all lying in [−0.75, 0.22],
none equal to 3.
Table 6.13: The range
Group
Range of the nine values
Equal to 3
2I
[−1079/1440, 306/1440]
no
The right end of the range is 306/1440 = 0.2125, not 244/1440: the largest positive
value belongs to χ5.
Compared with Chapters 4 and 5, the reliability of this proof rests on two things: the
tables are right, and no class was omitted from the sum. The former is guaranteed by
the 81 inner-product checks of Section 6.3, the latter by the class sizes summing to 120
in Section 6.2 (1+1+20+20+30+12+12+12+12 = 120). Both are checkable integer
facts.
19

6.8
A second independent recomputation
The nine values of Section 6.4 come from the tables of Section 6.3. This section takes
another route: it reads neither the five Chebyshev tables nor substitutes class by class,
but recomputes the class functions from the 120 icosian quaternions and then sums by
definition. The only common input of the two routes is the multiplication of the group.
First step, the class algebra. Counting the multiplication constants aijk of the nine
classes pairwise (KiKj = P
k aijkKk) gives a 9×9×9 integer table. A common eigenvector
ω of the class algebra satisfies ωi = hiχi/d; normalising at the unit class gives the dimensions from d = (120/ P
i |ωi|2/hi)1/2, which come out as 1, 2, 2, 3, 3, 4, 4, 5, 6, matching the
nine tables of Section 6.3 term by term—and this step reads no table entry at all.
Second step, substitution into the definition. Take a(g) as the real part of the quaternion (that is 1
2 tr g), multiply the four kinds of irrational reciprocals of 1 −a by the class
sizes, and put everything over 1440.
Table 6.14: Independent recomputation of the nine charges (denominator 1440)
Representation
Dimension
Numerator of Q
Value of Q
χ0
1
−1079
−0.7493
χ1
2
−730
−0.5069
χ2
3
−405
−0.2813
χ3
4
−116
−0.0806
χ4
5
125
0.0868
χ5
6
306
0.2125
χ6
2
134
0.0931
χ7
3
171
0.1188
χ8
4
244
0.1694
The third column agrees with Section 6.4 entry by entry, and the fourth is the decimal
of the same number; the two routes coincide numerically, so if the tables of Section 6.3 had
a global misalignment (for instance two classes of order 3 interchanged), the inner-product
checks could still all pass while this recomputation would separate them at once—this is
the increment of an independent recomputation over the inner-product check.
Three readings. First, all nine denominators divide 1440 (1440, 720, 144, 160, 32,
360, 360, 288, 80). Second, the weighted zero sum holds exactly:
P
ρ dρ · numeratorρ =
−1079 −1460 −1215 −464 + 625 + 1836 + 268 + 513 + 976 = 0. Third, the sum of the
four negative terms −4218 equals the sum of the five positive terms +4218, which is the
second number of the two-column table of Section 6.5.
The difference from Section 6.5 lies in the use: that section treats the zero sum as
a self-check of the tables, this one as a crossing point of two independent routes. The
former subtracts inside one route, the latter between two routes; for the same error the
latter has the wider detection range.
7
The Main Theorem
7.1
Statement
Theorem 7.1 (Exclusion). Let Γ ⊂SU(2) be finite and not isomorphic to 2T (order
24) or 2O (order 48). Then for every self-conjugate irreducible representation ρ of Γ,
Q(Γ, ρ)̸ = 3, where “self-conjugate” is taken in the weakest sense of Section 3.6: χρ = χρ,
equivalently Q real-valued.
20

7.2
Proof
Proof. By Proposition 3.1, Γ is one of five families; after removing 2T and 2O only Zn,
2Dm and 2I remain. The three stretches are treated separately, each closed in itself.
First, Zn. By Theorem 4.2 the self-conjugate branch has only two values; by Theorem 4.3 neither equals 3. The order n is arbitrary, with no lower bound. Shape of the
obstruction: the discriminant 5176 = 23 · 647 of a quadratic equation.
Second, 2Dm.
The irreducible representations split into a two-dimensional and a
one-dimensional family. The two-dimensional family is excluded by Theorem 5.2 (parity
contradiction); the three branches of the one-dimensional family are excluded by Theorem 5.4 (two by sign, one by the discriminant 20728 = 23 · 2591).
The order m is
arbitrary.
Third, 2I. By the nine exact values of Section 6.4 and the comparison of Section 6.7,
all nine values lie in [−1079/1440, 306/1440], none equal to 3.
The three stretches are mutually independent: the first uses only Lemmas 3.2 and 3.3
and a discriminant; the second only Lemma 3.2 and parity; the third only the 81 innerproduct checks of Section 6.3 and the class sizes of Section 6.2.
Table 7.1: Four tools, no dependence
Family
Tool of exclusion
Depends on another stretch
Zn
discriminant 5176
no
2Dm (two-dimensional)
parity
no
2Dm (one-dimensional)
sign + discriminant 20728
no
2I
comparison of nine exact values
no
The third column is what “mutually independent” means concretely: four rows, four
different tools.
7.3
The two groups not covered
2T (order 24, the 8 elements (±1, 0, 0, 0) and the 16 elements (±1, ±1, ±1, ±1)/2) and
2O (order 48) are outside the scope of this paper.
They are not answered because their tables require another computation (same
method as Chapter 6: six Chebyshev tables plus a supplemental table plus closure),
and no unfinished computation is reported here. Their tables exist in the literature; the
route of this paper is merely another path and does not presuppose them.
Table 7.2: The two gaps
Group
Order
Classes
Affine diagram
Status here
2T
24
7
ˆE6
not computed
2O
48
8
ˆE7
not computed
2I
120
9
ˆE8
nine values given
The gap is stated, not hidden: the theorem is a statement about three families, and
the two rows marked “not computed” are where the statement stops.
7.4
Unequal strength of the three stretches
The three stretches differ in strength, and this should be said plainly.
21

Table 7.3: Strength of the three stretches
Stretch
Type of argument
Range of validity
Reproducible by hand
Zn
closed form +
discriminant
all n
yes
2Dm
closed form + parity
all m
yes
2I
finite computation
one group
with a table
The first two rows are uniform in the parameter and their conclusions hold for every
order; the third is a single group and its conclusion holds for that group only. The third
column is the honest statement of this difference; the fourth says the third row is still
checkable, given the table.
7.5
Correspondence with the classification
The three stretches also correspond to three ways of presenting a finite subgroup.
Table 7.4: Three presentations
Family
Presentation
What the charge sees
Zn
one generator, one angle
the angle sum Sj
2Dm
two generators, a reflection
the vanishing of χ on bak
2I
120 quaternions
nine exact numbers
The third column explains why the methods differ: each family presents its elements
differently, and the charge reads only what the presentation exposes.
8
The Arithmetic Structure of the Obstruction
The three preceding chapters each used one tool, and two of them a discriminant. This
chapter shows that the two discriminants are not two accidental numbers but one structure realised twice, on two equations.
8.1
Integer solutions of a quadratic
Proposition 8.1 (Discriminant criterion). Let a, b, c ∈Z, a̸ = 0. If ax2 + bx + c = 0 has
an integer solution, then ∆= b2 −4ac is a perfect square.
Proof. By the root formula an integer solution x satisfies 2ax = −b±
√
∆, so
√
∆= 2ax+b
is an integer.
Table 8.1: The three quantities
Quantity
Expression
Nature
∆
b2 −4ac
integer
√
∆
2ax + b
integer (if a solution exists)
the shape of ∆
a square
necessary
The third row says necessary, not sufficient: when ∆is a square the solutions may
still fail to be integers (the denominator 2a may not divide).
22

8.2
The valuation criterion
Proposition 8.2 (Even valuations). A positive integer ∆is a perfect square if and only
if vp(∆) is even for every prime p.
Proof. If ∆= m2 then vp(∆) = 2vp(m) is even. Conversely, if all vp are even, m = Q pvp/2
gives ∆= m2.
Table 8.2: Two cases
Case
Verdict
some vp odd
not a square
all even
a square
The proposition turns “is it a square” into a local condition testable prime by prime.
For a single quadratic equation the local-global principle is trivial here (there is no
“locally solvable everywhere but not globally” phenomenon), and that is precisely why
the obstruction can be located at one prime.
8.3
The two discriminants
Table 8.3: The two discriminants
Equation
∆
Factorisation
v2(∆)
n2 −72n + 2 = 0
5176
23 · 647
3
2m2 −144m + 1 = 0
20728
23 · 2591
3
In both factorisations the odd factor is prime:
√
647 ≈25.4 and
√
2591 ≈50.9, and no
prime below each divides it.
Table 8.4: Primality
Prime
Range tested
Conclusion
647
p ≤25
prime
2591
p ≤50
prime
Both obstructions therefore share one shape: v2(∆) = 3 is odd, so ∆is not a square.
This is not two independent coincidences.
Table 8.5: The same shape
∆
v2
Odd or even
Conclusion
5176
3
odd
not a square
20728
3
odd
not a square
The equality in the second column is not designed: the coefficients of the two equations
come from 24n and 48m, and both denominators carry a factor 23.
8.4
The uniform criterion
Proposition 8.3 (2-adic obstruction). Let a, b, c ∈Z, a̸ = 0, with
v2(4ac) = 3,
v2(b2) > 3.
23

Then ∆= b2 −4ac satisfies v2(∆) = 3, so ∆is not a perfect square and the equation has
no integer solution.
Proof. For integers x, y with v2(x)̸ = v2(y) one has v2(x −y) = min(v2(x), v2(y)). Take
x = b2, y = 4ac, whose valuations are > 3 and 3, unequal, so v2(∆) = 3. By Proposition 8.2, v2(∆) odd means ∆is not a square. By Proposition 8.1 the equation has no
integer solution.
∆= 5176
= 23 · 647
∆′ = 20728
= 23 · 2591
v2(∆) = 3
odd
∆≡8 (mod 16)
Prop. 8.6
not a
perfect square
ax2 + bx + c = 0
no integer root
c = 2, from the vertex
(n2 + 2)/(24n), n ≈71.97
v2 = 3
v2 = 3
equivalent
delete it
Figure 8.1: The anatomy of the obstruction. Both discriminants enter with 2-adic valuation
3 (blue, teal), an odd number; the valuation statement is equivalent to the congruence ∆≡8
(mod 16) (magenta); hence neither discriminant is a square, and neither quadratic has an integer
root (crimson). The gold box locates the obstruction: the constant term is 2, coming from the
vertex formula, and deleting it restores the perfect square at once.
Table 8.6: Two examples
Example
a
b
c
v2(4ac)
v2(b2)
one
1
−72
2
3
6
two
2
−144
1
3
8
The pairs 3 and 6, 3 and 8 satisfy “3 and greater than 3”, so both examples fall under
Proposition 8.3.
The proof of Proposition 8.3 uses only the valuation inequality v2(x −y)
=
min(v2x, v2y) (when the two differ), a purely local fact that needs no local-global
principle. This is the methodological point of the chapter: an obstruction need not be
lifted to the global level to be located.
Table 8.7: A three-step chain
Hypothesis
Role
v2(4ac) = 3
gives the smaller side
v2(b2) > 3
makes the two sides unequal
the min rule
gives v2(∆) = 3
The three rows form one chain; if any step fails the criterion fails.
24

8.5
The obstruction sits on the constant term
Proposition 8.4 (Deleting the constant term gives a square). Under the hypotheses of
Proposition 8.3, replace c by 0. The equation becomes ax2 + bx = 0, whose discriminant
is b2, a perfect square, with solutions x = 0 and x = −b/a.
Proof. With c = 0, ∆= b2, all of whose valuations are even by Proposition 8.2. The
solutions come from the factorisation x(ax + b) = 0.
Table 8.8: The control
Setting
∆
A square
c̸ = 0, v2(4ac) = 3
v2 = 3
no
c = 0
b2
yes
The second row is the control: with the same b, only the vanishing of the constant
term changes the discriminant from valuation 3 to a perfect square.
This is the precise meaning of “the obstruction sits on the constant term”. For the
two equations of Chapters 4 and 5 the constant terms are 2 and 1 (with a = 2 giving
4ac = 8); each contributes one factor 2 of the gap.
Table 8.9: Where the gap comes from
Equation
Constant term
4ac
Source of the gap
n2 −72n + 2
2
8
one 2 from the constant term
2m2 −144m + 1
1
8
product of the coefficient 2 and the 4
The second row looks as if its constant term were 1, yet multiplied by the leading
coefficient 2 it again gives 4ac = 8, the same gap.
Section 4.5 already gave the provenance of the constant term 2: the 2 in the vertex
formula (n2 + 2)/(24n) comes from merging 3n2/2 (6j(n −j) at j = n/2) with −n2 + 1.
Hence “the obstruction sits on the constant term” is here equivalent to “the obstruction
sits on the gap between the vertex and 3”.
Table 8.10: Two readings of one fact
Reading
Meaning
arithmetic
v2(∆) = 3 is odd, not a square
geometric
the vertex touches 3 only at n ≈71.97
the same thing
the constant term 2 is the source of that 0.028
The third row is where this chapter joins Chapter 4.
8.6
The criterion modulo 16
Besides the valuation criterion there is one that uses a single division, and works without
factoring.
Proposition 8.5 (Modulo 8). A perfect square is congruent modulo 8 to one of 0, 1, 4.
Proof. An even square is 0 or 4 modulo 8 (according as it is a multiple of 4), an odd
square is always 1 modulo 8.
25

Table 8.11: Modulo 8 on the two examples
∆
mod 8
Could be a square
5176
0
possibly (not excluded)
20728
0
possibly (not excluded)
Both rows give 0, so the modulo 8 criterion is useless on these two examples.
Table 8.12: Three moduli
Modulus
Value on the two
examples
Values of squares
Useful
4
0
0, 1
no
8
0
0, 1, 4
no
16
8
0, 1, 4, 9
yes
The third row is the decisive one: 5176 mod 16 = 5176 −323 · 16 = 8 and 20728 mod
16 = 20728 −1295 · 16 = 8. A perfect square is 0, 1, 4 or 9 modulo 16, and 8 is none of
them.
Proposition 8.6 (v2 = 3 equals mod 16). For a positive integer ∆, v2(∆) = 3 if and
only if ∆≡8 (mod 16).
Proof. v2(∆) = 3 means ∆= 8u with u odd, so ∆= 8(2k + 1) = 16k + 8. Conversely
∆≡8 (mod 16) gives ∆= 8(2k + 1) and v2 = 3.
Table 8.13: Two languages
Statement
Form
v2(∆) = 3
2-adic valuation
∆≡8 (mod 16)
congruence
the two are equivalent
Proposition 8.6
The equivalence translates the valuation language of Proposition 8.3 into congruence
language, at the cost of generality (only the case v2 = 3) and with the gain of hand
computation.
8.7
Local-global is unnecessary
One point deserves to be stated: all the obstructions of this paper are local.
Table 8.14: Four local criteria
Criterion
Type
Needs global information
Proposition 8.1
discriminant necessary
no
Proposition 8.2
valuation parity
no
Proposition 8.3
valuation gap
no
Proposition 8.6
modulo 16
no
All four rows are checks prime by prime or modulus by modulus; none uses the
phenomenon “locally solvable everywhere but globally not”.
There is a methodological consequence: the conclusions are friendly to algorithms that
test only finitely many moduli. Given a candidate equation, testing modulo 16 decides
it, without solving the equation.
26

Table 8.15: A sufficient test for each equation
Equation
A sufficient criterion
n2 −72n + 2 = 0
∆≡8 (mod 16)
2m2 −144m + 1 = 0
∆≡8 (mod 16)
Both rows read one congruence class only.
8.8
The local criterion for general q
Extending the structure to a general q gives a table that can be looked up.
Proposition 8.7 (General criterion on cyclic groups). A rational number q is realised by
some irreducible representation of Zn if and only if there is an integer j with 0 ≤j ≤n−1
such that
6j(n −j) = 12nq + n2 −1.
Proof. Immediate by rearranging Theorem 4.1; sufficiency follows by substitution.
Table 8.16: Three values of q
q
Equation
Obstruction
3
6j(n −j) = 36n + n2 −1
discriminant 5176
0
6j(n −j) = n2 −1
solvable (n = 5, j = 1)
1
6j(n −j) = 12n + n2 −1
depends on n
The example of the second row is checkable: [6 · 1 · 4 −25 + 1]/60 = 0, so n = 5, j = 1
gives Q = 0. The third row says that besides q = 3 other values need to be tested order
by order.
Table 8.17: Shape of the answer
Question
Form of the answer
is q realisable
integer solutions of a quadratic
where is the obstruction
the 2-adic valuation of the discriminant
can it be decided order by order
yes (finitely many steps)
The second row is the main conclusion of the chapter: the obstruction has a location.
9
The Dichotomy of Reality and Reachability
9.1
3 is realisable
Theorem 9.1 (Realisation at order 73). Take n = 73 and j = 34. Then
Q = 6 · 34 · 39 −5329 + 1
12 · 73
= 7956 −5328
876
= 2628
876 = 3,
while 2j = 68̸ ≡0 (mod 73), so χj is not self-conjugate.
Proof. The first identity is Theorem 4.1 substituted; the second follows from 68 mod 73 =
68̸ = 0 and Lemma 3.3.
27

Table 9.1: The data
Quantity
Value
n
73
j
34
2j mod 73
68
Q
3
The 68 of the third row is not 0, and that is the whole content of “not self-conjugate”.
Enumerating all integer pairs (n, j) with n ≤200000 by discriminant, there are 28
pairs with Q = 3, of which 0 are self-conjugate.
Table 9.2: Enumeration
Search range
Total solutions
Self-conjugate
n ≤200000
28
0
The second column is a count, the third is everything that reality blocks.
9.2
The shape of the 28 solutions
By the concavity of Proposition 4.4, for fixed n there are at most two j with Q = 3. The
28 solutions are spread over 14 orders.
Table 9.3: Which orders have solutions
Order
Solutions
n ≤71
none (vertex below 3)
72
none (vertex 3.0012, but no integer j)
n ≥73
14 orders, two solutions each
The “none” of the first row comes from the vertex computation of Section 4.5: V (n) <
3 for n ≤71.
Table 9.4: Near the vertex
n
j
Q(n, j)
72
36
2593/864 ≈3.0012
73
37
2664/876 ≈3.0411
73
34
2628/876 = 3
The first two rows are the points near the vertex, neither equal to 3; the third is the
realisation. As n = 73 is odd the vertex falls at j = 36.5, and the neighbours 36 and 37
are not symmetric.
The table shows that “the vertex passes 3” and “some point equals 3” are two different
things. The former needs only n ≥72; the latter needs 876 | 2628, that is 73 | 219, and
219 = 3 · 73, so 73 divides exactly.
Table 9.5: The cancellation
Item
Content
Q(73, 34) = 3
2628/876
reduction
2628 = 36 · 73, 876 = 12 · 73
conclusion
Q = 36/12 = 3
The third row is the key: 73 appears in numerator and denominator and cancels,
because both 6j(n −j) and 12n contain the factor n to the first power.
28

The cancellation is not peculiar to this order: at every order with n | 6j(n −j)
the n cancels and Q becomes a rational independent of n. Order 73 is special because
6 · 34 · 39/73 = 7956/73 = 109.0, an exact division.
Table 9.6: Divisibility
Quantity
Value
Divisibility
6j(n −j)
7956
73 | 7956 (= 109 · 73)
12n
876
= 12 · 73
Q
109/12?
no: Q = 2628/876, 5328 subtracted first
The third row indicates the order of operations: first 6j(n−j)−n2+1 = 7956−5328 =
2628, then reduce; 2628/73 = 36, so Q = 36/12 = 3.
9.3
The dichotomy
Theorem 9.1 and Theorem 7.1 together give a dichotomy: 3 is realisable, but only by
complex representations (conjugate pairs); self-conjugate representations are blocked by
the discriminant.
Table 9.7: Four statements
Statement
Truth
Basis
3 is realisable
yes
order 73
3 by a self-conjugate representation
no
Theorem 7.1
the obstruction is size
no
one-dimensional Dm unbounded
the obstruction is the discriminant
yes
Proposition 8.3
The third row is a misreading that must be denied: the one-dimensional charge grows
linearly in m (Chapter 5), reaching 833.33 at m = 20000, so “the number is too large to
be attained” is false.
9.4
Why the complex route is necessary
Let ρ be non-self-conjugate; then ρ is another irreducible representation with Q(ρ) =
Q(ρ). If Q(ρ) = 3 is real, then Q(ρ) = 3.
Table 9.8: The two branches
Case
Values of Q
self-conjugate
real, only two values (Zn)
non-self-conjugate
complex, conjugate pair with equal value (if real)
The self-conjugate branch is pressed down to two points, the non-self-conjugate branch
has n −1 points; this is the structural reason why “3 can only be realised by a complex
representation”.
Table 9.9: Counting the points
Branch
Number of points
Can it give 3
self-conjugate (Zn)
1 or 2
no
non-self-conjugate (Zn)
n −1 or n −2
yes (at n = 73)
The second column counts after removing j = 0 and (for even n) j = n/2, and pairing
j with n −j.
29

The structural reason deserves one more layer: the small number of points on the selfconjugate branch is no accident but a direct consequence of Lemma 3.3. The condition
n | 2j has at most two solutions in j ∈[0, n), and the remaining j are all non-selfconjugate. Reality thus presses the reachable set from a parabola down to one or two
points, and 3 happens to lie on none of them.
9.5
The unified shape of the discriminant
What locks Chapters 4 and 9 together is one fact: for fixed n, the discriminant of the
quadratic in j is exactly twelve times the polynomial P(n) = n2 −72n + 2 of Chapter 4.
Proposition 9.2 (Criterion for the existence of j). For fixed n ≥2 and 0 ≤j ≤n −1,
one has Q(Zn, χj) = 3 if and only if 3(n2 −72n + 2) is a perfect square, in which case
j =
3n ±
q
3(n2 −72n + 2)
6
.
Proof. Q = 3 is equivalent to 6j(n −j) −n2 + 1 = 36n, that is
6j2 −6nj + (n2 + 36n −1) = 0,
whose discriminant is 36n2 −24(n2 + 36n −1) = 12n2 −864n + 24 = 12(n2 −72n + 2).
The root formula gives j = [6n ±
√
∆]/12 with
√
∆= 2
q
3(n2 −72n + 2), hence j =
(3n±
q
3P(n))/6. Since 6j is an integer, 3P(n) must be a perfect square and 3n±
q
3P(n)
divisible by 6.
Table 9.10: The quadratic in j
Quantity
Expression
quadratic
6j2 −6nj + (n2 + 36n −1) = 0
discriminant ∆
12(n2 −72n + 2)
√
∆
2
p
3P(n)
j
(3n ±
p
3P(n))/6
The third row is the step where the 4 is pulled out of 12; it makes the squareness of
∆equivalent to that of 3P(n).
Two seemingly different questions thus become one:
Table 9.11: Two questions, one condition
Question
Condition
can the self-conjugate branch give 3
P(n) = 0 has an integer solution
can some j give 3
3P(n) is a perfect square
The first row is Chapter 4, the second this section. The stronger condition of the first
(equality to zero) is refuted; the weaker one of the second (being a square) holds at some
n.
30

9.6
The arithmetic at 73
P(73) = 732 −72 · 73 + 2 = 5329 −5256 + 2 = 75.
Table 9.12: At n = 73
Quantity
Value
P(73)
75
3P(73)
225 = 152
j
(219 ± 15)/6
the two j
39 and 34
The third row has 219 = 3 · 73; ±15 gives 234/6 = 39 and 204/6 = 34, both integers.
This is the whole arithmetic content of realising 3 at order 73: P(73) takes a value
making 3P a square, and 3n ± √is divisible by 6.
Table 9.13: Four consecutive orders
n
P(n)
3P(n)
A square
j
71
5041 −5112 + 2 = −69
−207
no (negative)
—
72
5184 −5184 + 2 = 2
6
no
—
73
75
225
yes (152)
34, 39
74
5476 −5328 + 2 = 150
450
no
—
The third row is the first success; 450 in the fourth is not a square (
√
450 ≈21.2).
Table 9.14: Three reference orders
n
P(n)
Comment
2
4 −144 + 2 = −138
negative, no real root
72
2
one of the smallest positive values
73
75
the first value making 3P a square
The second row says P is almost zero at n = 72 (another way of saying that the vertex
touches 3 exactly at 71.97).
A duality is worth pointing out: the roots of P(n) = 0 are 36 ±
√
1294, while the
existence condition for j is that 3P(n) be a square. The former is an irrational point, the
latter a family of integer points. 73 lies in the latter family, and is the first.
9.7
Division of labour between two routes
The equation of Chapter 4 is a quadratic in n (assuming j takes the conjugate value and
eliminating it); the equation of this section is a quadratic in j (fixed n, solve for j). The
conclusions do not conflict, because they answer different questions.
Table 9.15: Two routes
Route
Equation
Question answered
eliminate j
n2 −72n + 2 = 0
can the self-conjugate branch give 3
fix n
3(n2 −72n + 2) a square
can some j give 3
The answer to the first question is no (Theorem 4.3), the answer to the second is
“yes at n = 73 and elsewhere” (Theorem 9.1). Together they give the dichotomy of
Section 9.3.
31

Table 9.16: Two chapters
Chapter
Objects covered
Conclusion
4
the two self-conjugate j
never 3
9
all j
3 at n = 73
The division also explains why the theorem of Chapter 7 cannot be strengthened by
“checking j once more”: the objects it excludes and the objects this chapter realises are
two different classes of representations.
10
The Index-Theoretic Reading
10.1
Setting
Let M = S3/Γ carry the standard round metric and the standard spin structure. Let D
be its Dirac operator, essentially self-adjoint with discrete spectrum.
Table 10.1: The objects
Object
Property
M
compact, boundaryless, positive curvature
D
self-adjoint, elliptic
spectrum
discrete real set, |λ| →∞
The Dirac spectrum on spherical space forms has an explicit formula (Bär 1996),
which is why the closed forms of Chapter 4 can be checked term by term on lens spaces
(the fourth boundary of Section 2.2).
10.2
η vanishes identically
Proposition 10.1 (Spectral symmetry). The non-zero spectrum of D is invariant under
λ 7→−λ, with equal multiplicities.
Proof. Take the volume element ω = e1e2e3 of Cl(3); then ω2 = −1 and ω anticommutes
with every ei, so ωD = −Dω. As ω is skew-adjoint and unitary, it maps ker(D −λ)
isomorphically onto ker(D + λ).
Theorem 10.2 (Vanishing of η). η(M) = 0.
Proof. η(s) = P
λ̸=0 sign(λ)|λ|−s; by Proposition 10.1 each pair ±λ cancels, and after
analytic continuation η(0) = 0.
Table 10.2: Two numbers
Quantity
Value
η(0)
0
dimension of the zero
modes
0 (Γ̸ = 1)
The second row is independent: even with zero modes they would not enter η.
The meaning of the theorem is negative: it excludes an identity of the form Q = η. The
right side vanishes identically, the left side generally does not (the tables of Chapter 4).
32

Table 10.3: Three candidate identities
Identity
Holds
Reason
Q = η(M)
no
η ≡0, Q̸ ≡0
Q = const · η
no
as above
Q = discretisation of the
cone-angle variation
reading
see §10.3
10.3
Q and the cone angle
The definition of Q contains 1/(1 −a) = 1/(2 sin2(φ/2)). This factor is the coefficient of
the cone-angle expansion: on the cone C(M) = (0, ∞) × M the Dirac operator separates
radially as
DC = γt

∂t + 1
tDM

,
where γt is radial Clifford multiplication. The coefficient 1/t makes the spectrum degenerate as t →0, and in the second-order expansion in the cone angle sin2(θ/2) appears in
the denominator.
Table 10.4: Two factors
Quantity
Factor in the definition
Geometric source
η
sign(λ)
the sign of the spectrum
Q
1/(2 sin2(φ/2))
second-order expansion in the cone angle
The difference between the two is not normalisation but “reading the sign of the
spectrum” against “reading the response of the spectrum to the cone angle”.
The correct statement is: Q is the discrete reading of the cone-angle variation at
some θ, not the η of a manifold.
No theorem is given on this point, because a selfadjoint extension of the Dirac operator on the cone needs an extra choice (APS boundary
condition or Friedrichs extension), and different choices give different quantities.
10.4
The index formula on a cone (quoted)
For manifolds with cone singularities the index formula has a standard shape: the cone
tip contributes an η term from the boundary. For the Dirac operator on C(M) with an
APS-type extension,
ind DC = −

η(M) + h(M)

/2,
where h(M) is the dimension of the kernel of DM. This is the cone version of APS 1975;
Bär 1996 gives the explicit spectrum on spherical space forms as a check.
Table 10.5: Status of each term
Term
Source
Status here
η(M)
APS 1975
quoted, not proved
h(M)
APS 1975
quoted, not proved
Q
defined here
explicit, computable
The second column says the geometric input is limited: one formula quoted, not its
proof.
The use of the formula is again negative: by η(M) = 0 from Section 10.2 and h(M) = 0
(Γ̸ = 1), ind DC = 0. Hence “3 from the chiral index of a single cone” is impossible
33

under the APS extension, unless flux or several defects are added—exactly the situation
excluded by the second boundary of Section 2.2.
Table 10.6: Three extensions
Extension
ind DC
Can it give 3
APS (η = 0)
0
no
Friedrichs
another value
outside the scope
with flux
possibly non-zero
outside the scope
The first row is the reading range of this paper; the second and third mark what lies
beyond it.
10.5
Spectral flow and half-integers
As the cone angle runs from 0 to 2π the spectrum of DC crosses zero an integer number
of times (the spectral flow). For spherical space forms this integer is related to η by
sf = −η/2 + integer.
Table 10.7: Ranges
Quantity
Range
spectral flow sf
Z
η/2
half-integers
Q
(1/(12N))Z
The denominator 12N of the third row differs from “half-integer”: it contains 3 and
N, not merely 2. The distinction prevents reading the fractional nature of Q as the
half-integrality of a spectral flow.
10.6
Relation to 16-fold periodicity
Witten’s SU(2) anomaly gives 16-fold periodicity: the generator of π4(SU(2)) = Z/2
disappears after 16 copies, so η-type indices are constrained by divisibility by 16. The
constraint acts on integer-valued indices, not on Q: Q is rational, its denominator 12N
has no necessary relation to 16 (120 and 16 are coprime).
Table 10.8: What the constraint acts on
Quantity
Range
Constrained by 16
η-type index
Z or Z/16
yes
Q
(1/(12N))Z
no
The distinction prevents reading the fractional nature of Q as an “anomaly”.
10.7
The boundary of the reading
The chapter gives only three usable things: spectral symmetry (Proposition 10.1), vanishing of η (Theorem 10.2), and the index formula on the cone (§10.4, quoted). The rest
is reading. Stating this keeps the arithmetic conclusions of Chapters 7 and 8 independent
of the geometric interpretation.
34

Table 10.9: What depends on this chapter
Chapter
Depends on this chapter
4 to 6
no
7
no
8
no
9
no
this chapter
yes (itself)
The first four rows are all the quantitative conclusions of the paper, and none depends
on geometry.
11
Conclusion
The conclusion has five parts:
two negative, one about arithmetic structure, one a
dichotomy of reality, and one a boundary of reading.
First, apart from the two exceptional preimage groups of orders 24 and 48, no finite
subgroup admits a self-conjugate irreducible representation whose conical defect charge
equals 3 (Theorem 7.1). The three stretches of the proof use a discriminant, a parity,
and nine exact values, and are mutually independent.
Second, the discriminants that appear twice, 5176 and 20728, share one shape: v2 = 3,
an odd number. This is not a coincidence but a uniform criterion (Proposition 8.3): when
v2(4ac) = 3 and v2(b2) > 3, the 2-adic valuation of the discriminant is 3 and the equation
has no integer solution.
Third, the obstruction sits on the constant term: deleting it turns the discriminant
into a perfect square at once (Proposition 8.4). The constant term 2 comes from the
vertex formula (n2 + 2)/(24n), so “arithmetic obstruction” and “the vertex touches 3
only at n ≈71.97” are the same fact.
Fourth, 3 is realisable, the smallest example being the cyclic group of order 73,
but only by complex representations; self-conjugate representations are blocked by the
discriminant, not by size (the dichotomy of Theorem 9.1 and Theorem 7.1).
Fifth, Q is not η: spectral symmetry of the Dirac operator on S3/Γ makes η vanish
identically while Q generally does not; Q is a discretisation of the cone-angle variation,
its denominator 12N matching the period of the cone angle and the 4π periodicity of the
spin structure.
The recomputation scripts, the readings ledger and the hashes are collected in Appendix I: each row of Table I.1 corresponds to one numbered statement above, and
Table I.2 gives the first twelve digits of the SHA256 of the two files.
Assertions not
in the table are outside the scope of recomputation and are not supported by its results.
Ledger and Consistency Check
The ledger is ordered as the text, and the label column takes only three values: proved,
measured, programme. The number of rows of Table 11.1 equals the number of numbered
theorems, propositions, lemmas and corollaries in the text; a row without a statement,
or a statement without a row, counts as a defect.
35

Table 11.1: The ledger
Number
Statement
Label
Section
Scope
Prop. 3.1
Γ ⊂SU(2) finite
proved
Three families
fixes the isomorphism class
only
Lem. 3.2
angle sum Sj
proved
Angle sum
holds under its hypotheses
Lem. 3.3
n | 2j
proved
Self-conjugacy
two directions both hold
Thm. 4.1
closed form for Zn
proved
Cyclic groups
holds under its hypotheses
Thm. 4.2
two self-conjugate
values
proved
Two branches
holds under its hypotheses
Thm. 4.3
neither value is 3
proved
Exclusion
holds under its hypotheses
Prop. 4.4
concavity in j
proved
Concavity
holds under its hypotheses
Thm. 5.1
two-dimensional
charge
proved
Two-dimensional family
holds under its hypotheses
Thm. 5.2
exclusion,
two-dimensional
proved
Exclusion
holds under its hypotheses
Thm. 5.3
one-dimensional
branches
proved
One-dimensional family
holds under its hypotheses
Thm. 5.4
exclusion,
one-dimensional
proved
Exclusion
holds under its hypotheses
Thm. 6.1
exclusion for 2I
proved
Exclusion
holds under its hypotheses
Thm. 7.1
main theorem
proved
Main theorem
isomorphism class only
Prop. 8.1
discriminant necessary
proved
Quadratic
holds under its hypotheses
Prop. 8.2
even valuations
proved
Valuation
two directions both hold
Prop. 8.3
2-adic obstruction
proved
Uniform criterion
holds under its hypotheses
Prop. 8.4
constant term
proved
Constant term
holds under its hypotheses
Prop. 8.5
squares mod 8
proved
Mod 16
holds under its hypotheses
Prop. 8.6
v2 = 3 equals mod 16
proved
Mod 16
two directions both hold
Prop. 8.7
general q
proved
General q
two directions both hold
Thm. 9.1
realisation at 73
proved
Realisation
holds under its hypotheses
Prop. 9.2
criterion for j
proved
Unified shape
two directions both hold
Prop. 10.1
spectral symmetry
proved
η vanishes
holds under its hypotheses
Thm. 10.2
η(M) = 0
proved
η vanishes
holds under its hypotheses
Table 11.2: Consistency check
Item
How it is checked
Criterion
Result
terminology
full-text search for proper names
defined once, or in
Appendix C
pass
labels
extract the last token of each numbered
statement
exactly one label
pass
scope lines
compare each statement with the line
after it
one line each
pass
ledger coverage
count of statements against rows of
Table 11.1
the two counts equal
pass
reference
reachability
extract references to appendices
each has an entry
pass
forbidden
phrasing
search for unlabelled theorem-like claims
zero hits
pass
Table 11.3: Recomputation files
File
Content
First twelve of SHA256
recheck-O.py
recomputation script
767ed83de5cd
readings-O.csv
readings ledger
eb8d6ac0c2eb
Table 11.1 has 24 rows: 24 proved, 0 measured, 0 programme.
The six items of
Table 11.2 were checked item by item on the final files, the result column recording pass
or fail only, never a degree. The two files of Table 11.3 accompany the manuscript, are
pure standard library, and print ALL PASS on the last line when passing.
36

Falsification and Correction Record
Each entry occupies one line, arranged as original idea, mode of falsification, and where
the asset went. Only ideas actually overturned or narrowed are registered; established
conclusions are not listed.
Original idea: the charge Q on self-conjugate representations can take any rational
value. Mode of falsification: Theorem 4.2 shows the self-conjugate branch of a cyclic
group takes only the two values −(n2 −1)/(12n) and (n2 + 2)/(24n). Where the asset
went: “any value” was narrowed to “two points”, in Chapter 4.
Original idea: Q = 3 can be realised by an explicit parametrisation of one family.
Mode of falsification: Theorems 5.2, 5.4, 6.1 and 7.1 exclude the three families one by
one, the coverage falling short of exactly the two families 2T and 2O. Where the asset
went: the main theorem of Chapter 7 is stated for three families only, and the gap is
written in the comparison of Proposition 3.1, not passed off as a global conclusion.
Original idea: the discriminant obstruction needs a local-global principle. Mode of
falsification: the proof of Proposition 8.3 uses only the valuation inequality v2(x −y) =
min(v2x, v2y), a purely local fact. Where the asset went: Chapter 8 states explicitly that
no Hasse principle is needed, and gives two equivalent criteria, 2-adic and modulo 8.
Remark. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger, https://github.com/cangzeng/agent-p
hysics-ledger and https://github.com/cangzeng/falsification-ledger to find more open
questions. Comments and discussion are welcome!
References
[1] McKay, John. 1980. “Graphs, Singularities, and Finite Groups.” In Proceedings of
Symposia in Pure Mathematics 37: 183–186. Providence: American Mathematical
Society.
[2] Slodowy, Peter. 1983. “Platonic Solids, Kleinian Singularities and Lie Groups.” In
Algebraic Geometry, Lecture Notes in Mathematics 1008, 102–146. Berlin: Springer.
[3] Du Val, Patrick. 1964. Homographies, Quaternions and Rotations. Oxford: Oxford
University Press.
[4] Coxeter, H. S. M. 1973. Regular Polytopes. 3rd ed. New York: Dover.
[5] Conway, John H., and Derek A. Smith. 2003. On Quaternions and Octonions. Natick,
MA: A K Peters.
[6] Fulton, William, and Joe Harris. 1991. Representation Theory: A First Course.
Graduate Texts in Mathematics 129. New York: Springer.
[7] Atiyah, Michael F., Vijay K. Patodi, and Isadore M. Singer. 1975. “Spectral Asymmetry and Riemannian Geometry I.” Mathematical Proceedings of the Cambridge
Philosophical Society 77 (1): 43–69.
[8] Witten, Edward. 1985. “Fermion Quantum Numbers in Kaluza–Klein Theory.” In
Shelter Island II, 227–277. Cambridge, MA: MIT Press.
37

[9] Gradshteyn, Izrail S., and Iosif M. Ryzhik. 2007. Table of Integrals, Series, and
Products. 7th ed. Amsterdam: Academic Press.
[10] Bär, Christian. 1996. “The Dirac Operator on Space Forms of Positive Curvature.”
Journal of the Mathematical Society of Japan 48 (1): 69–83.
[11] Serre, Jean-Pierre. 1973. A Course in Arithmetic. Graduate Texts in Mathematics
7. New York: Springer.
[12] Lam, Tsit-Yuen. 2005. Introduction to Quadratic Forms over Fields. Graduate Studies in Mathematics 67. Providence: American Mathematical Society.
[13] Isaacs, I. M. 1976. Character Theory of Finite Groups. New York: Academic Press.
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
38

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
A
Machine-Check Protocol
A.1 Angle sums. Input range: n ≤200, 0 ≤j ≤n −1. Predicate: the difference between
Sj and (n2 −1)/3 −2j(n −j) vanishes. Criterion: all pass. Cost: 200 × 200 complex
operations. Counterexamples that must be rejected: j = n (out of range); writing sin2
as sin.
A.2 Cyclic charges. Input range: n ≤500, j ≤n −1. Predicate: the closed form
agrees with the direct sum. Criterion: all pass. Cost: 500 × 500. Counterexamples that
must be rejected: writing 1 −a as 1 + a; omitting the exclusion of g = e (divergence).
A.3 Self-conjugacy. Input range: n ≤500. Predicate: n | 2j agrees with χj = χj.
Criterion: all pass. Cost: 500 × 500. Counterexample that must be rejected: writing the
condition as n | j (missing j = n/2 for even n).
A.4 The two-dimensional dihedral family. Input range: m ≤100, 1 ≤j ≤m −1.
Predicate: the formula agrees with the direct sum. Criterion: all pass. Cost: 100 × 100.
Counterexamples that must be rejected: writing χ(bak) = 0 as 1; taking N = 2m instead
of 4m.
A.5 The one-dimensional dihedral family. Input range: m ≤100. Predicate: the
three branch formulas agree with the direct sum. Criterion: all pass. Cost: 100 × 100.
Counterexamples that must be rejected: using the third branch for odd m; writing ε2m =
1 as εm = 1.
A.6 Discriminant factorisation.
Input range:
the two discriminants.
Predicate:
5176 = 23 ·647, 20728 = 23 ·2591, and both odd factors prime. Criterion: pass (primality
39

by trial division to the square root). Cost: constant. Counterexamples that must be
rejected: treating 647 as composite; dropping the exponent 3 of 23.
A.7 Realisation at order 73. Input range: n = 73, j = 34. Predicate: Q = 3 and
2j mod 73̸ = 0. Criterion: pass. Cost: constant. Counterexamples that must be rejected:
j = 36 (the vertex, giving 3.0411 not 3); n = 72 (Q̸ = 3).
A.8 Six checks for 2I. Input range: the 120 icosians. Predicate: closure, sum of real
parts, number of classes, orthogonality, dimensions, sum of squares. Criterion: all six
pass. Cost: 1.44 × 104 multiplications.
A.9 The nine charges of 2I. Input range: nine tables times nine classes. Predicate: the
nine rationals have denominators dividing 1440, the weighted sum vanishes, max |Q| =
1079/1440. Criterion: all three pass. Cost: 81 inner products plus 81 weighted sums.
Counterexamples that must be rejected: taking χ8 as χ1 ⊗χ7 (dimension 6 instead of 4);
taking the a-value of 5B for 5A.
B
List of Counterexamples
B1 Treating the realisation of 3 as “realisable by a self-conjugate representation” (§9.1).
B2 Using “the charge is small” as the reason for “not equal to 3” (§9.3: the onedimensional Dm charge is unbounded).
B3 Treating the two discriminants as two independent coincidences (§8.3: the same
v2).
B4 Treating a square discriminant as sufficient (Proposition 8.1 uses necessity only).
B5 Treating j and n −j as two different solutions (symmetric repetition).
B6 Writing 1 −a as 1 + a (Appendix A.2).
B7 Writing the self-conjugacy condition as n | j (Appendix A.3).
B8 Writing the order of 2Dm as 2m (it is 4m).
B9 Treating Q as η (η = 0 in §10.2).
B10 Using the crude bound for 2I as an exclusion tool (§6.6: for d = 5, 6 the crude
bound exceeds 3).
B11 Treating “the vertex passes 3” as “some point equals 3” (§9.2: the vertex at
n = 72 is 3.0012, but no integer j gives 3).
B12 Treating the modulo 8 criterion as a general tool (§8.6: both examples are 0
modulo 8, so modulo 16 is needed).
40

C
Symbol Table
Table C.1: Symbols
Symbol
Meaning
Γ
finite subgroup of SU(2)
N
order of the group
a(g)
1
2 tr g = cos φg
χρ
irreducible character
Q
chiral charge of the conical defect
Sj
angle sum
∆
discriminant
vp
p-adic valuation
2Dm
binary dihedral group, order 4m
2T, 2O, 2I
the three exceptional preimage groups
λ, µ
(1 ±
√
5)/2
V (n)
vertex value (n2 + 2)/(24n)
D
Criterion Card
Table D.1: The card
Question
What to look at
What to decide
Q = 3 for Zn?
the equation n2 −72n + 2
no integer solution
Q = 3 for 2D two-dimensional?
parity
contradiction
Q = 3 for 2D one-dimensional?
three branches
sign plus discriminant
Q = 3 for 2I?
nine exact values
none equals 3
where is the obstruction?
v2(∆) or ∆mod 16
odd, or equal to 8
where is the vertex?
j = n/2 or (n ± 1)/2
Proposition 4.4
E
Recomputation Conventions
E.1 Sums. Angle sums use complex double precision; for n ≤500 the error is below 10−10;
closed forms are compared exactly in the rationals.
E.2 Charges. For Zn and 2Dm the closed forms are used (exact rationals); for 2I
arithmetic is exact in Q(
√
5), with the denominators checked to divide 1440 after rational
reconstruction.
E.3 Primality. The primality of 647 and 2591 is verified by trial division to the square
root.
E.4 Discriminants. The factorisations of the two discriminants use integer arithmetic,
never floating point.
E.5 Inner products.
The 81 inner products of 2I are divided in Q(
√
5) and then
rounded to integers, avoiding floating-point comparison.
E.6 Items not run. All nine items of Appendix A were actually run; there is no entry
“passed but not run”.
E.7 What was not done. No computation is made for 2T or 2O, hence no assertion is
made about them.
E.8 Rounding. The decimals of Sections 4.5 and 9.2 are for display only; every decision
uses exact rationals.
41

F
Dependency Diagram of the Proofs
Table F.1: Dependencies
Statement
Depends on
Lemma 3.2
difference equation + symmetry + endpoint value
Lemma 3.3
element-by-element comparison
Theorem 4.1
Lemma 3.2
Theorem 4.2
Theorem 4.1, Lemma 3.3
Theorem 4.3
Theorem 4.2, Proposition 8.2
Proposition 4.4
Theorem 4.1 (second difference)
Theorem 5.1
Lemma 3.2
Theorem 5.2
Theorem 5.1 (parity)
Theorem 5.3
Lemma 3.2 (j = 0 and j = m)
Theorem 5.4
Theorem 5.3, Proposition 8.2
Theorem 6.1
the a-values of §6.2 + nine tables + summation
Theorem 7.1
Theorems 4.3, 5.2, 5.4, 6.1
Proposition 8.1
root formula
Proposition 8.2
fundamental theorem of arithmetic
Proposition 8.3
Proposition 8.2 + valuation inequality
Proposition 8.4
Proposition 8.3
Proposition 8.5
the table of squares modulo 8
Proposition 8.6
the definition of v2
Proposition 8.7
Theorem 4.1 (rearrangement)
Theorem 9.1
Theorem 4.1, Lemma 3.3
Proposition 10.1
the Clifford volume element
Theorem 10.2
Proposition 10.1
Twenty-two rows. Four external references: McKay’s classification, the Clifford volume
element, the fundamental theorem of arithmetic, the root formula.
Table F.2: External references
External reference
Position
Use
McKay classification
Proposition 3.1
the five families
Clifford volume element
Proposition 10.1
spectral symmetry
fundamental theorem of
arithmetic
Proposition 8.2
valuation criterion
root formula
Proposition 8.1
necessity of the discriminant
No cycle: Theorem 7.1 depends on four theorems, each depending only on Lemmas 3.2,
3.3 or one computation, never returning to the main theorem.
G
Master Data Tables
G.1 Cyclic charges.
Table G.1: Two self-conjugate charges
n
j = 0
j = n/2
2
−1/8
1/8
3
−2/9
—
4
−5/16
3/16
6
−35/72
19/72
The blank of the third row means there is no second branch for odd n. Fourth row:
−(36 −1)/72 = −35/72; (36 + 2)/144 = 38/144 = 19/72.
G.2 Vertices of cyclic groups.
42

Table G.2: Vertices
n
Vertex j
V (n)
5
2
1/5
6
3
19/72
72
36
3.0012
73
36 or 37
3.0431
The decimals of the third and fourth rows are for display; decisions use exact fractions.
G.3 The two-dimensional dihedral family.
Table G.3: Dihedral charges
m
j = 1
j = 2 (m ≥3)
2
1/16
—
3
−5/72
13/72
4
−1/8
3/32
For m = 2 only j = 1 exists. For m = 4, j = 2: Q = [6·2·6−64+1]/96 = 9/96 = 3/32.
G.4 The one-dimensional dihedral family.
Table G.4: One-dimensional branches
m
Branch one
Branch two
Branch three
3
−71/144
−1/144
—
4
−37/64
−5/64
11/128
5
−53/80
−13/80
—
The same table as Section 5.6, repeated here as part of the master data.
G.5 The nine charges of 2I.
Table G.5: Nine charges
ρ
d
Q (denominator 1440)
Value
χ0
1
−1079
−0.7493
χ1
2
−730
−0.5069
χ2
3
−405
−0.2813
χ3
4
−116
−0.0806
χ4
5
125
0.0868
χ5
6
306
0.2125
χ6
2
134
0.0931
χ7
3
171
0.1188
χ8
4
244
0.1694
Nine rows. The weighted sum P d · numerator = 0.
G.6 The two discriminants.
Table G.6: The two discriminants again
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
The 8 of the fifth column is consistent with Proposition 8.6.
G.7 The three families compared.
Table G.7: Comparison
Family
Self-conjugate reps
Tool of exclusion
Zn
1 or 2
discriminant
2Dm
m + 1
parity + discriminant
2I
9
nine exact values
43

The second column counts the self-conjugate representations: 1 for odd n and 2 for
even n in Zn; m −1 in the two-dimensional family plus 2 in the one-dimensional family
for 2Dm.
H
Operational Procedure
Given a concrete Γ and ρ, deciding whether Q = 3 takes seven steps.
Step one, identify the family. Is Γ a Zn, a 2Dm, or one of the three exceptional groups
(Proposition 3.1)?
Step two, write the a-values. For Zn use cos(2πk/n); for 2Dm use cos(πk/m) and 0;
for 2I read the table of Section 6.2.
Step three, write the characters. For Zn use χj(gk) = ωjk; for 2Dm use 2 cos(2πjk/2m)
and 0; for 2I read the table of Section 6.3.
Step four, sum. Use 1 −a = 2 sin2(φ/2) and exclude g = e.
Step five, decide reality. For Zn use n | 2j; otherwise look up ν or check whether the
character is real-valued.
Step six, compare.
For a family with a parameter solve the quadratic (Proposition 8.7); without a parameter compare term by term.
Step seven, locate the obstruction. If the equation has no solution, compute v2(∆)
or ∆mod 16 (Propositions 8.3, 8.6); if all nine values are below 3, the obstruction is a
bound, not an equation.
Table H.1: The seven steps
Step
Output
How to check it
one
name of the family
against the five families of Proposition 3.1
two
table of a-values
against §6.2 or a closed form
three
character table
81 inner products (2I) or orthogonality
four
expression for Q
closed form or exact fraction
five
reality verdict
n | 2j or χ = χ
six
equal to 3 or not
integer equation or term-by-term comparison
seven
type of obstruction
v2, mod 16, or a bound
If any of the seven steps fails, the later steps need not be done.
Troubleshooting: if the denominator obtained at step four does not divide 12N, the
characters of step three are almost certainly wrong (most often a Galois conjugate taken
for a complex conjugate); if the verdicts of steps five and six conflict (for instance selfconjugate but complex-valued), the a-values of step two are almost certainly wrong (most
often the a-value of 5B taken for 5A).
I
Recomputation Files, Readings and Hashes
Three recomputable materials accompany the manuscript: the script recheck-O.py, the
readings ledger readings-O.csv, and the reading-to-theorem correspondence of Table I.1.
All three are pure standard library; the script prints ALL PASS on its last line when
passing; every row of the ledger names the theorem it corresponds to, and a reading with
no theorem does not enter the ledger.
44

Table I.1: Readings and theorems
Reading
Value
Theorem
Reading
T-01
3239 pairs, 0 mismatches
Theorem 4.1
closed form agrees pointwise
T-02
1.77e-11
Lemma 3.2
largest deviation of the identity
T-03
all agree for n ≤119
Theorem 4.2
only two self-conjugate values
T-04
3
Theorem 9.1
Q = 3 at n = 73, j = 34, non-self-conjugate
T-05
holds for ∆< 5001
Propositions 8.5
and 8.6
v2 = 3 equals mod 16
Table I.2: Hashes
File
Content
First twelve of SHA256
recheck-O.py
recomputation script
767ed83de5cd
readings-O.csv
readings ledger
eb8d6ac0c2eb
The hash is the first twelve digits of SHA256; one changed character changes it, so
it can check whether the delivered file and the recomputation file are the same version.
The values of Table I.1 are printed by an actual run, not filled in by hand; assertions the
script does not cover never appear in that table.
J
Revision Record of This Version
This record is arranged as position, former state, and disposition; only places changed
relative to the semi-final draft are listed.
(i) The statement and proof of Lemma 3.2 were in one paragraph. Former state: the
last sentence of the statement ran straight into “Proof.”, with the label and the scope line
after the proof. Disposition: split into statement, label, scope line and proof.
(ii) Theorem 4.1, same.
Disposition: same split, statement and proof each in a
paragraph.
(iii) Theorem 4.2, same. Disposition: same split.
(iv) Theorem 5.1, same. Disposition: same split.
(v) Theorem 5.3, same. Disposition: same split.
(vi) Proposition 8.7, same. Disposition: same split.
(vii) Proposition 9.2, same. Disposition: same split. The seven places above are one
kind of typesetting accident: statement and proof were written as one paragraph by a
single replacement, and the label fell after the proof.
(viii) The first sentence of the conclusion was a placeholder. Former state: it began
with “Five sentences.” with no predicate. Disposition: replaced by a substantive lead.
(ix) The opening sentence of the main proof called five families three. Former state:
“By Proposition 3.1, Γ can only be Zn, 2Dm or 2I”, while Proposition 3.1 lists five families,
2T and 2O being excluded by hypothesis rather than by classification.
Disposition:
changed to “Γ is one of five families; after removing 2T and 2O only three remain”,
matching the hypothesis of §7.1.
(x) The seam values in the proof of Lemma 3.2 were vague. Former state: “satisfy
the same equation at the two seams (the right side being 4 −4n at the seam) . . . hence
the second difference of g vanishes identically”, leaving the reader to match 4 −4n with
the −4(n−1) of S. Disposition: the two sentences are written out explicitly, “both equal
to 4 at interior points, and at the seam S is −4(n −1) = 4 −4n and P is also 4 −4n”,
the conclusion unchanged.
45

(xi) Section 6.8 and Table 6.14 were added.
Disposition: a second independent
recomputation of the nine charges (class algebra, then characters, then charges), with
the two zero-sum readings of Section 6.5 as a third cross-check.
Beyond these eleven items, the numbering of theorems, the order of sections, the
tables and the reference list are unchanged; Section 6.8 contains no numbered statement,
and the ledger still has 24 rows.
46
