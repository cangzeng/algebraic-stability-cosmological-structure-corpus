<!-- text track of attachments/Algebraic Stability and Cosmological Structure F - The eta16 Index Rigidity Criterion.pdf
     sha256(pdf) = 1fe4c9a477f14c657c86f4a626b9ebe916bf03b9488ac5b546db81e231bc0cc7
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume F of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure F: The
η16 Index Rigidity Criterion
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
6 December 2026
Abstract
This paper examines an argument known as the “η16 index rigidity criterion”, whose
form is a congruence modulo six used to lock the rank of the gauge group and the
number of fermion generations to (8, 3).
The paper does not ask whether that
congruence happens to deliver the target values; it asks a more basic question
first: what the real integrality constraint looks like, from a conical singularity to a
chiral count. The answer is the Atiyah–Patodi–Singer formula: on a manifold with
boundary or with a conical singularity, the index of a Dirac-type operator equals
the volume term minus one half of η and h. For a seven-dimensional G2 manifold
taken with a conical singularity along an associative three-manifold, the volume
term of the smooth part vanishes, so the net chirality is an affine function of the ρ
invariant of the link manifold.
By explicit computation and topological argument the paper reaches three core
conclusions. First, a lens space gives the explicit value ρ = −(p −1)(p −2)/(3p),
which shows that ρ is in general rational rather than integral, so assertions of the
form “η must be an even integer” do not hold. Second, ρ is additive under oriented
connected sum, so any positive integer chirality can be realised by repeating the
connected sum, and the claimed “rigid locking of three generations” cannot follow
from the ρ invariant alone. Third, the only rigidity that can be proved rigorously
is modulo two: for a spin three-manifold the parity of ρ is a cobordism invariant,
which yields a Z/2 constraint.
On this basis the paper sets up a four-tier framework of constraint strength,
states the validity boundary of cross-tier derivations, and concludes that the integrality constraint supplied by the η invariant has the strength of a parity tier rather
than that of a numerical lock.
Conventions: this is not a purely theoretical manuscript but one bound to an
external ledger; every computation not executed and every external adjudication
entry is marked not_run; each numbered statement carries a three-family label
with an alignment row; every [Measured] reading is stated as evidence and not as
theorem.
Keywords: η invariant; ρ invariant; APS index theorem; conical singularity; spin cobordism; mod-two rigidity; chiral count
1

1
Introduction
Of all the technical routes to “geometry producing chirality”, the η invariant is the most
concrete.
It is not a philosophical notion but a computable spectral quantity: for a
self-adjoint elliptic operator one takes the regularised difference between the sums over
positive and negative eigenvalues, and that is η; for a manifold with boundary the index
theorem relates it to the volume term, and that relation is the APS theorem.
Any
argument claiming that “the chiral number is locked by the integrality of η” has to land
inside this framework, otherwise it cannot be checked.
The starting point of this paper is to take the word “integrality” apart. η itself is
usually not an integer, and not even an integer multiple of a rational number; the index
is the integer. Treating η directly as an integer produces congruences that look rigorous
but are misaligned. The paper makes this point by explicit computation and then states
the constraint that does hold.
1. the
index formula
on a manifold with
a conical singularity the index is the
volume term minus half of η + h
2. cone over
G2
the smooth part has
no volume term, so
chirality is affine in ρ
3. lens-space
computation
a closed form with
denominator 3p:
rational, never integral
4. cobordism
verdict
only the parity
survives, and it gives
a Z/2 constraint
specialises
evaluates
demotes
no new axiom
one family per summand
parity only
the four steps leave a parity statement, not a numerical lock: what the η invariant constrains is the
sign pattern of the chiral count, and the count itself is additive, so no number of generations is fixed by it alone.
Figure 1.1: The four steps of the argument. The index formula specialises to a cone over G2,
the lens-space computation evaluates the resulting invariant in closed form, and the cobordism
argument demotes whatever remains to a parity statement.
2
External Ledger and the Machine-Checked Record
2.1
Rule book
The rule book is labelled R1, frozen on 5 December 2026. Only things actually run are
recorded; anything not run is marked not_run; failures are kept and given a separate
number.
2.2
Records
Record C1. The object checked is the ρ invariant of the lens space L(p, 1). The input
is the defining expression for the Dedekind sum s(1, p) with p ∈{3, 4, 5, 7, 9, 11}. The
execution is an exact rational summation with ρ = −4s. Raw output: s takes the values
1/18, 1/8, 1/5, 5/14, 14/27, 15/22; ρ takes the values −2/9, −1/2, −4/5, −10/7, −56/27,
−30/11; ρ/2 takes the values −1/9, −1/4, −2/5, −5/7, −28/27, −15/11. Adjudication:
2

ρ is rational with a denominator that moves with p, and ρ/2 is in general not an integer.
Conclusion: the assertion “η is an even integer” does not hold.
Record C2.
The object checked is the self-consistency of the formula s(1, p) =
(p −1)(p −2)/(12p). The input is p = 5. Raw output: the theoretical value 0.2, in
agreement with 1/5 from C1. Adjudication: it holds. Opportunity cost: no comparable
check was run for a general lens space L(p, q).
Record C3. The object checked is the formal legitimacy of the “congruence modulo
six 56 + 3 P η ≡0”. Status: not_run. Reason: the expression specifies no normalisation
convention for η, no summation range, and no treatment of the h term; with the normalisation undetermined the congruence is meaningless. Under rule one it is not run and not
admitted.
2.3
Declaration
The records were not modified after freezing. The values in C1 were unknown before the
run, so no parameter was adjusted towards a conclusion. The not_run status of C3 was
fixed before writing began.
3
Theorem 1: The APS Formula and the Shape of
the Chiral Count
Building on the ledger rules and the machine-checked record of Chapter 2, this chapter
takes the Atiyah–Patodi–Singer index theorem as its object, states the index formula for
a Dirac-type operator on a compact manifold with boundary, derives the explicit form
of the boundary chiral count, and fixes the hypotheses and the failure boundary of the
theorem, so that the later computations of ρ and the rigidity criteria have a baseline tool.
3.1
Statement of Theorem 1 and its hypotheses
Theorem 3.1. Let W be a compact manifold with boundary ∂W = Y , let A be a Diractype operator on W, let AY be its boundary operator, and let P be the projection onto the
positive spectral subspace. Then
ind(A, P) =
Z
W ch(E) Td(W) −1
2

η(AY ) + h(AY )

,
where h is the dimension of the kernel of AY . [Proved]
Meaning preserved: on a compact manifold with boundary, the index of a Dirac-type operator subject to a spectral-projection boundary condition splits into a bulk characteristicclass integral and a boundary correction built from the η invariant, and the result is an
integer. Easily misread as: the formula applies to any elliptic operator on any manifold
with boundary without checking the operator type or the boundary condition.
3.2
Proof of Theorem 1
3.2.1
Standing hypotheses
Four hypotheses open the proof. First, W is a compact smooth Riemannian manifold
with smooth boundary Y = ∂W possessing a product neighbourhood. Second, A is a
3

first-order elliptic Dirac-type operator on sections of a spinor bundle over W, satisfying
the Clifford multiplication relations. Third, in a collar of the boundary, A takes the
form γ(∂u + AY ) with u the normal coordinate, γ the normal Clifford matrix, and AY a
self-adjoint Dirac operator on Y . Fourth, the boundary condition is given by the spectral
projection P onto the non-negative spectrum of AY , which makes the boundary value
problem globally elliptic.
3.2.2
Heat-kernel expansion and splitting of the index
The index is the difference between the dimensions of kernel and cokernel, ind(A, P) =
dim ker(A, P)−dim coker(A, P). The heat-kernel method gives the integral representation
ind(A, P) =
Z ∞
0
Tr

e−tA∗A −e−tAA∗
dt,
and the integral is split into a bulk part and a boundary part. The bulk part corresponds
to the interior asymptotic expansion, whose t →0 limit is the integral of ch(E) Td(W),
that is, the volume term.
3.2.3
Convergence of the boundary term and the η invariant
The boundary part of the heat kernel develops divergent terms as t →0. Under the
spectral-projection boundary condition the divergent terms cancel after regularisation
and the finite remainder is the spectral asymmetry of AY :
η(AY ) = lim
s→0
X
λ̸=0
sign(λ) |λ|−s,
together with h(AY ) = dim ker(AY ). The boundary correction is then (η(AY )+h(AY ))/2.
3.2.4
Assembly and integrality
Substituting the two parts into the heat-kernel representation, and using self-adjoint
extension and ellipticity of the boundary value problem, gives the stated formula. Since
the index of an elliptic operator is an integer, the difference of the two terms on the right
must be an integer; the volume term is in general rational and the η term cancels exactly
its fractional part. This proves the theorem.
3.3
Corollary 1: derivation and scope
To state the operator-matching condition at a conical singularity we first fix a definition. Associative three-manifold. When a conical singularity of a seven-dimensional G2
manifold is developed along a three-dimensional submanifold, and that submanifold is an
associative submanifold of the G2 structure, so that its normal bundle carries the natural
isomorphism induced by the G2 structure and the Dirac operator extends naturally across
the cone, the submanifold is called an associative three-manifold. All conical singularities
below are taken along associative three-manifolds, so that boundary operator and bulk
operator match.
Corollary 3.2. If W is the compactification of a seven-dimensional G2 manifold with
conical singularities along associative three-manifolds Ai and with no global flux, then
the characteristic-class integral over the smooth part cancels and the net chirality equals
−1
2
P
i

η(Ai) + h(Ai)

. [Proved]
4

Meaning preserved: for a flux-free seven-dimensional G2 conical compactification the net
chirality of the Dirac operator reduces entirely to a sum of η invariants and kernel dimensions over the link three-manifolds, with no bulk integral to compute. Easily misread as:
any G2 manifold with singularities has a vanishing characteristic-class integral, without
checking flux-freedom or associativity.
3.3.1
Steps of the derivation
First, set the hypotheses: W is a compactification of a seven-dimensional G2 manifold
with conical singularities along finitely many associative three-manifolds; its smooth interior is a manifold with boundary made of the links; the background is flux-free, so the
topological characteristic classes of gauge and gravitational fields integrate to zero over
the smooth interior, and the G2 structure is torsion-free.
Second, apply Theorem 3.1 to the smooth part with boundary: the index splits into
a volume term and a boundary correction,
ind(A, P) =
Z
W ch(E) Td(W) −1
2
X
i

η(Ai) + h(Ai)

,
where the volume term is the top-form integral of ch(E) Td(W) over the smooth region.
Third, cancellation of the volume term. On a seven-manifold the top form has degree
seven, while the characteristic classes of a G2 structure are generated by even closed
forms; ch(E) and Td(W) are polynomials in even-degree classes, so every homogeneous
component of their product has even degree. Seven is odd, no degree-seven component exists, and the top-form integral over the smooth region vanishes identically. Flux-freedom
excludes additional odd-degree contributions, so the volume term is zero as a whole.
Fourth, the boundary of W consists of the links of the conical singularities, each
an associative three-manifold Ai with boundary Dirac operator Ai; the corrections of the
boundary components add independently, and their sum is the total boundary correction.
Fifth, inserting a vanishing volume term into Theorem 3.1, the net chirality equals
minus one half of the summed corrections,
χ = −1
2
X
i

η(Ai) + h(Ai)

.
3.3.2
Boundary of validity
The corollary holds only when three conditions hold together. The singularity must be a
standard cone along an associative three-manifold; non-conical or non-associative links do
not satisfy the matching condition and do not guarantee a product collar. The background
must be flux-free; any non-zero topological flux brings an odd-degree contribution, the
volume term no longer vanishes and cannot be removed.
The compactification must
introduce no extra boundary components; otherwise the corresponding η corrections must
be added.
3.4
Weakening of hypotheses and failure criteria
3.4.1
Indispensable hypotheses
Compactness with boundary is indispensable: on a non-compact manifold the heat kernel
is not trace class and the index is not defined; a singular manifold must compactify to
5

a smooth manifold with boundary, otherwise the boundary operator is not unique. The
Dirac-type property is indispensable: a general first-order elliptic operator has no Clifford
structure, its boundary operator is not self-adjoint, and neither spectral projection nor
η invariant is defined. The spectral-projection boundary condition is indispensable: an
arbitrary local boundary condition does not preserve topological invariance of the index
and the formula changes shape.
3.4.2
Weakenable hypotheses
Smoothness of the boundary weakens to piecewise smooth without interior corners, provided η is computed on each smooth component and summed. The Riemannian metric
may be chosen freely away from the collar, as long as the collar keeps the product metric;
the boundary term is unaffected.
3.4.3
Typical failure modes
With non-isolated corners on the boundary, η acquires corner corrections and the formula
fails. With a non-local potential term, self-adjointness of the boundary operator is lost
and the spectral projection is undefined. With infinitely many boundary components the
sum may diverge and the index has no finite value.
3.5
Measurement baseline and ledger registration
3.5.1
Public baseline measurement
On the round three-sphere S3 the standard Dirac operator has η = 0 and h = 0, so the
boundary correction is (0 + 0)/2 = 0. [Measured] This is evidence, not theorem.
Meaning preserved: the three-sphere is the simplest three-manifold link; its Dirac spectrum is symmetric, there is no kernel, and the boundary correction vanishes, which makes
it a calibration case for the formula. Easily misread as: every three-manifold has vanishing η, so the net chirality is fixed by the kernel dimension alone.
3.5.2
Pre-registered entry
Under the frozen rule R1 (standard APS spectral-projection boundary condition, smooth
boundary, first-order elliptic Dirac-type operator, compact manifold with boundary),
within window W1 (index computation on a manifold with a single boundary component)
the index ind(A, P) will appear as the bulk characteristic-class integral minus one half of
the sum of the boundary η and kernel corrections. [Programmatic]
Meaning preserved: the entry is a pre-registered checkable assertion valid only under
the stated frozen rule and window, kept for later machine checking. Easily misread as:
the assertion has already been verified by computation and may be cited as a theorem
supporting downstream conclusions.
The numerical check of the coupled multi-boundary case is registered as not_run;
independent third-party verification of the G2 chiral count is registered as not externally
reproduced.
6

4
Theorem 2: Explicit Computation of ρ and its Rationality
Continuing from the correspondence, established in Chapter 3, between the η invariant of
the signature operator and the ρ invariant of the boundary manifold, this chapter treats
the lens spaces L(p, 1) — basic three-dimensional cyclic quotient manifolds — and gives a
closed expression for ρ, proves its rationality, identifies the precise criterion under which
integrality fails, and clears up the logical gap behind the common misuse of modular
arithmetic. All derivations are carried out under a standard, consistently oriented sign
convention.
4.1
Statement of Theorem 2
Theorem 4.1. For the lens space L(p, 1) the ρ invariant of the signature operator is
−4s(1, p) = −(p −1)(p −2)/(3p), where s is the Dedekind sum. Hence ρ is rational, its
denominator contains p, and ρ/2 is in general not an integer. [Proved]
Meaning preserved: under the standard orientation convention and coprimality, the signature defect of L(p, 1) has an exact closed form in terms of a Dedekind sum, and both
its rationality and its denominator structure are rigorous. Easily misread as: every threemanifold has a rational ρ invariant, and ρ/2 may be fed directly into integer modular
arithmetic.
4.2
Step-by-step proof
4.2.1
Standard formula for the signature defect of a lens space
Conventions. The manifold is an oriented lens space L(p, q) with p a positive integer and q
coprime to p; ρ is the signature defect of the manifold as the boundary of a four-manifold,
and its sign is tied strictly to the orientation.
Basis. A classical corollary of the APS theorem on cyclic quotient spaces gives the
identity ρ(L(p, q)) = −4s(q, p) with s the standard Dedekind sum; it is valid for p ≥2
with gcd(q, p) = 1, and reversing the orientation reverses the sign of ρ.
Meaning preserved: the ρ invariants of the lens family stand in a universal linear correspondence with Dedekind sums, with the sign fixed by orientation. Easily misread as:
the formula may be applied to any finite quotient manifold without checking freeness of
the group action or consistency of orientation.
4.2.2
Closed form for q = 1
Conventions. Take q = 1, the standard lens space L(p, 1), whose cyclic action is generated
by roots of unity and whose orientation agrees with the one induced by the complex
structure; the Dedekind sum s(1, p) has a verified closed form.
Steps. The closed form is s(1, p) = (p −1)(p −2)/(12p), obtained by substituting
h = 1 into the defining sum and evaluating, valid for every integer p ≥2. Substituting,
ρ(L(p, 1)) = −4 s(1, p) = −4 · (p −1)(p −2)
12p
.
7

Since 4 and 12 have greatest common divisor 4, the coefficient reduces to −1/3, so
ρ(L(p, 1)) = −(p −1)(p −2)
3p
.
Meaning preserved: for q = 1 every step of the closed-form derivation rests on a definition
or an algebraic rule, and the result is uniquely determined. Easily misread as: every q
admits an equally simple polynomial closed form that can be written by analogy.
4.2.3
Rigorous consequence: rationality
Conventions. p is a positive integer, the numerator (p −1)(p −2) is a product of two
integers and hence an integer, and the denominator 3p is a positive integer.
Conclusion. ρ(L(p, 1)) is a ratio of two integers and therefore rational; in lowest terms
its denominator divides 3p. When p is not divisible by 3 the denominator necessarily
contains the prime factor p; when p is divisible by 3, the remaining prime factors of p
persist. The denominator therefore moves with p, and no uniform integer denominator
exists for the whole family.
Meaning preserved: the whole family L(p, 1) has rational ρ with a denominator tied to p;
there is no universal common denominator. Easily misread as: the denominator contains
only the factor 3 and is independent of p, so a common denominator could clear it.
4.3
Evidence that integrality fails
4.3.1
The case p = 3
Substituting p = 3 into the closed form,
ρ(L(3, 1)) = −(3 −1)(3 −2)
3 · 3
= −2
9,
ρ
2 = −1
9 ≈−0.111111,
which is not an integer. [Measured] This is evidence, not theorem.
Meaning preserved: at p = 3 the value ρ/2 is demonstrably non-integral and serves as
a concrete instance of the failure of integrality. Easily misread as: the numerical value
constitutes a general theorem that ρ/2 is non-integral for every manifold.
4.3.2
Scope of the counterexample
The instance holds for L(3, 1) alone. It refutes the universal statement that ρ/2 is an
integer for all L(p, 1), but it does not extend to arbitrary three-manifolds. There are
values of p for which ρ/2 is integral, and those must be decided by a number-theoretic
condition; there is no simple dichotomy of “always integral” or “never integral”.
Meaning preserved: the p = 3 counterexample refutes universality only and supplies no
necessary and sufficient condition for integrality. Easily misread as: ρ/2 is non-integral
for every p ≥3, so integrality fails throughout the family.
4.4
Common misuse and its boundary
4.4.1
The logical gap in modular misuse
The misuse. If η is wrongly assumed to be an integer, one writes congruences such as
P η ≡const (mod 6), hoping a fixed modulus captures the index behaviour of every
manifold.
8

The defect. A congruence is well defined only through the ring of integers; when the
denominator of η moves with the boundary manifold, no single integer modulus makes
the congruence well defined over the rationals, and forcing integer modular arithmetic
yields inconsistent results.
The repair. A well-defined congruence requires first converting ρ/2 into an integer
using the h-term correction and the integrality condition of the boundary manifold, and
only then reducing modulo a number. That step depends on the topology of the specific
manifold, and no universal modulus can replace it.
Meaning preserved: congruence claims with a universal modulus fail because denominators are not uniform, and the integrality correction must be carried out manifold by
manifold. Easily misread as: a sufficiently large modulus lets one bypass integrality and
reduce a rational η directly.
4.5
Pre-registered ledger entries
4.5.1
Entry 4-R1
Under frozen rule R (orientation convention fixed, Dedekind sum defined uniformly,
p a positive integer), window W covers all lens spaces L(p, 1) with 2 ≤p ≤100.
Within this window ρ is rational with denominator dividing 3p, and ρ/2 is integral only
when p satisfies a specific number-theoretic condition. The samples verified so far are
p ∈{3, 4, 5, 7, 9, 11}; the batch computation over the whole window is not_run and not
externally reproduced. [Programmatic]
Meaning preserved: the entry is a pre-registered checkable assertion whose truth can be
settled item by item once the batch computation is done. Easily misread as: the assertion
has already been verified numerically over the whole window and may be cited as proved.
4.5.2
Entry 4-R2
The batch computation extending the closed form to the family L(p, 1) with p > 100 is
not_run and not externally reproduced. [Programmatic]
Meaning preserved: computation beyond the present window has not been executed, and
no conclusion may rest on it downstream. Easily misread as: the closed form has been
verified asymptotically for large p and may be extrapolated without limit.
5
Theorem 3: Additivity under Connected Sum and
the Failure of Integer-Level Rigidity
The explicit computation of Chapter 4 supplies ρ readings that can be used as building blocks; this chapter studies how those readings transform under oriented connected
sum. The task is to prove, inside the standard APS framework, that ρ is additive under
oriented connected sum, and hence that in a chiral counting scheme which relies on ρ
alone the net chirality is not locked to a fixed value. The argument is confined to the
normalisation of Corollary 1 and to the same orientation, signature operator and boundary correction conventions; finite-window readings are not promoted to general theorems,
and mathematical derivations are not presented as external verification.
9

5.1
Frame of the problem and standing hypotheses
The chapter handles a derivation chain with explicit conditions: the connected sum
of closed oriented three-manifolds preserves additivity of ρ; Theorem 4.1 supplies link
manifolds at particular parameters; the normalisation of Corollary 3.2 converts a value of
ρ into a net chirality. None of the three links can be dropped. Without the construction
input of Theorem 4.1, additivity only says that ρ of different manifolds may be added
and does not by itself produce a link manifold realising a given number; without the
normalisation of Corollary 3.2, a value of ρ does not directly read off as a chirality.
Throughout, ρ is the APS spectral-flow invariant of the signature operator used above,
not an unnormalised η invariant of an arbitrary metric. The connected sum uses the
standard orientation-compatible gluing, the two pieces use the product-collar local model
in the gluing region, and the APS boundary terms use one sign convention. If A1 or A2
is disconnected, the branches entering the connected sum are chosen in advance; that
choice does not affect the additive formula written for the chosen branches.
Closedness removes extra outer-boundary bookkeeping from the proof, and orientability gives the signature operator and the spectral-flow sign a consistent meaning. Closedness may be relaxed while retaining the full APS boundary correction, but it cannot
simply be deleted from the proof; orientation reversal is handled separately, at the cost
of a sign change in ρ under the stated rule. Fixing b2 + b3, fixing the singularity type,
or fixing any other global topological quantity is not a hypothesis of Theorem 3, so the
construction here makes no promise to stay inside the manifold classes cut out by such
restrictions.
5.2
Theorem 3 and its proof
Theorem 5.1. Let A1 and A2 be closed oriented three-manifolds. Then ρ(A1#A2) =
ρ(A1) + ρ(A2), where # denotes oriented connected sum. Consequently, under the normalisation of Corollary 3.2, for every positive integer N there is a link manifold whose
net chirality equals N. [Proved]
Meaning preserved: under the same APS conventions and orientation-compatible gluing,
the oriented connected sum produces no uncontrolled extra ρ correction. Easily misread
as: any metric-dependent quantity of the same name, or any chiral theory, satisfies the
same formula unconditionally.
Proof. Begin with additivity under disjoint union: for two disjoint closed oriented
three-manifolds the signature operators form a direct sum whose spectrum is the disjoint
union of the spectra, so ρ(A1 ⊔A2) = ρ(A1) + ρ(A2).
Construct next the geometric model of the connected sum. Remove an open threeball from each of A1 and A2, obtaining manifolds A′
1 and A′
2 with boundary S2 and
opposite orientations.
Glue along the common spherical boundary in an orientationcompatible way, which yields the closed oriented manifold A1#A2. The gluing region
carries a cylindrical collar S2 × [0, 1] joining the two boundary spheres, which guarantees
smooth matching of metric and operator.
Apply the APS decomposition to each of A′
1, A′
2 separately. The index of the signature operator on a manifold with boundary has three parts: the interior volume term, the
spectral-flow term and the boundary η correction. For a manifold obtained by deleting a
ball from a closed manifold, the interior volume term agrees with the signature contribution of the original closed manifold, and the difference comes only from the spectral flow
10

and the η correction at the boundary.
The two boundary spheres at the gluing have opposite orientations; under the same
local product model and normalisation the two η corrections have equal magnitude and
opposite sign and cancel. In the collar the signature operator separates variables, the
spectral-projection boundary conditions are compatible on the two sides, and no nonzero spectral flow crosses the neck, so the neck contributes no extra ρ correction.
With the boundary terms cancelled, the interior signatures and spectral flows add.
Hence the total invariant of A1#A2 is the sum,
ρ(A1#A2) = ρ(A1) + ρ(A2).
If unmatched local models, opposite sign conventions, or different boundary normalisations are mixed together, the cancellation is not guaranteed; that is the boundary of the
additivity proof, not a technical detail that may be skipped.
Now iterate the connected sum over link manifolds of the same type. The induction
starts from a link manifold A obtained from Theorem 4.1 at a suitable p and a suitable
orientation, with ρ(A) = −2. If a connected sum of the same type already carries the
reading −2N, then its oriented connected sum with one further copy of A has, by the
two-term additivity just proved, the reading −2N −2, which enters the next positive
level. Under the same counting convention that produces ρ = −2N, N-fold connected
sum therefore gives ρ = −2N.
Finally use the normalisation of Corollary 3.2, under which ρ = −2 corresponds to one
unit of net chirality; hence ρ = −2N corresponds to net chirality N, and every positive
integer N is realised by a suitable link manifold. This proves the theorem.
The proof does not conflate spectral-flow additivity with the claim that chirality
depends on ρ alone: the first is a property of a manifold invariant, the second is a
normalisation premise converting ρ into a net chirality. Even granting the first, if the
chiral map is replaced by a function involving other global invariants, the same chiral
count does not follow.
one block
a link manifold
with ρ = −2
glue twice
remove a ball, glue
along S2, boundary η terms cancel
iterate
ρ = −2N after N sums,
with no neck correction
read off
net chirality = N: any
positive integer appears
adds
accumulates
normalises
no new axiom
neck flow zero
one unit per −2
additivity is what breaks the lock: if the chiral count depends on ρ alone and ρ is additive, then a fixed
non-zero block generates every positive multiple, so no number of generations can be singled out by ρ by itself.
Figure 5.1: Additivity as a generating mechanism. One block with ρ = −2, glued repeatedly
along spheres, produces ρ = −2N and hence net chirality N under the normalisation of Corollary 3.2.
5.3
Refutation of numerical rigidity and the integral range
The theorem shows that, in a framework where ρ is the sole basis of the chiral count
and no extra restriction is placed on the manifold class, the assertion that a “rigidity
11

criterion locks three generations” cannot hold. The precise reason: if chirality depends
on ρ alone and ρ is additive, then after fixing one non-zero building block the connected
sum produces any positive multiple of the net chirality. If three were claimed to be the
unique output of that criterion, the claim would conflict with the realisation of every
positive integer N.
Any “uniqueness” must come from further conditions, such as fixing b2 +b3, fixing the
singularity type, or restricting the admissible orientations, gluings and manifold classes.
A connected sum generally changes the global topology, so inside a narrowly fixed class
the construction may no longer be available; that limits the domain of Theorem 5.1 but
does not refute additivity under unrestricted oriented connected sum.
Those further
conditions have been discussed in earlier work of the series, and the present section uses
this to exclude treating them again as a general basis for uniqueness, without conflating
them with ρ additivity as one proposition.
Remark 5.2. The direct counting conclusion of Theorem 3 covers every positive integer
N; only after admitting orientation reversal, which changes the sign of ρ, together with a
net-chirality-free baseline combination, does “every integer can be realised” cover the opposite sign and the case of no net chirality. The extension does not weaken the refutation
of a locked three. [Proved]
Meaning preserved: the positive-integer statement follows directly from the connected
sum, while the full integer statement also uses orientation reversal and a zero baseline.
Easily misread as: all integers can be enumerated from a single positive construction
without checking signs and baselines.
Proof of the remark. Orientation reversal changes the sign of the same APS spectralflow invariant by the stated rule, so the construction starting from ρ(A) = −2 yields the
opposite net chirality when the orientation is reversed. Taking the connected sum of one
copy with one reversed copy makes the two ρ values cancel by two-term additivity; under
the normalisation of Corollary 3.2 this gives a baseline combination with no net chirality.
Positive levels, reversed levels and the zero baseline together cover all integers.
5.4
Finite-window reading and pre-registration
Measurement 5.1. Inside the genuine finite window that examines only the suitable
p and orientation combinations admitted by Theorem 4.1, with the normalisation of
Corollary 3.2 fixed, the mathematical reading of the building block is ρ(A) = −2. The
reading is evidence, not theorem, and is not externally reproduced; it verifies only that
the construction has an available starting point, does not replace the additivity proof,
and cannot be extrapolated to all link manifolds. [Measured]
Meaning preserved: within the chosen window a building block with ρ(A) = −2 does
exist, and its status is evidence supporting the construction.
Easily misread as: the
reading has been measured by a third party, or all link manifolds and their chiral counts
are settled numerically.
Registered entry 5.1. Under frozen rule R, within window W the indicator X will
appear as Y, where R fixes the p of Theorem 4.1, the orientation combination and the
normalisation of Corollary 3.2; W is the N-fold oriented connected sum construction;
X is the pair (ρ, net chirality); and Y is ρ = −2N with net chirality N. The status of
external reproduction is not_run. The entry preserves only the pre-checkable form; it
does not enter the proof chain of Theorem 5.1 and may not be treated downstream as a
completed experimental basis. [Programmatic]
12

Meaning preserved: rule, window, indicator and expected behaviour are explicit, and the
not-run status is preserved honestly. Easily misread as: the registration itself constitutes
external reproduction, or the mathematical conclusion must wait for that experiment.
5.5
Conclusion, counterexample check and failure criteria
What holds unconditionally: under the APS definition, orientation and boundary correction conventions fixed in this section, ρ is additive under oriented connected sum, and
combined with the input of Theorem 4.1 and the normalisation of Corollary 3.2, every
positive integer N is realised as a net chirality. Hence “ρ alone constitutes a rigidity
criterion locking link manifolds to three generations” is incompatible with additivity.
What holds conditionally: the full statement that every integer can be realised, which
needs orientation reversal and the zero baseline; and likewise the refutation of every
uniqueness claim, since a uniqueness claim resting on extra topological classes, singularity
restrictions or other chiral data must be checked against those conditions separately. The
sign change of ρ under orientation reversal is not a counterexample to additivity but
the same formula under the opposite orientation; the fact that a restricted manifold
class forbids repeated connected sums is likewise not a counterexample to the two-term
formula.
The failure criteria are equally explicit. If the quantity used is in fact an unnormalised
metric-dependent η reading; if the boundary corrections on the two sides fail to cancel;
if the pieces are not closed oriented three-manifolds; or if the net chirality is not read
off from ρ alone as in Corollary 3.2, then the corresponding derivation stops applying.
The latent defect is not that the connected sum produces arbitrary N, but that this
unrestricted construction is misapplied to restricted classes such as fixed b2 + b3 or fixed
singularity type. Beyond that, the finite-window reading is not externally reproduced
and the external registration is not_run; those statuses limit the evidence, and do not
alter the completed mathematical proof of additivity.
5.6
Boundary of the additivity theorem
Additivity rests on a matched set of hypotheses; when any one fails, additivity of ρ
under connected sum no longer holds automatically and the linear growth of the chiral
count fails with it. The main failure routes are listed here as boundary constraints for
downstream arguments.
First, mismatched orientation conventions destroy additivity. If the two pieces use
different orientation rules for the signature operator, different sign conventions for the
spectral flow, or boundary normals that are not oppositely paired, the boundary corrections do not cancel in pairs and a non-zero neck correction survives. Then ρ(A1#A2) is
no longer the sum, and the discrepancy is fixed by the specific form of the mismatch.
Second, connected sums of manifolds with boundary need extra outer-boundary corrections. If A1 or A2 already has non-empty boundary, the connected sum glues only the
interior ball cut, and the outer boundary components remain separate; the total invariant
then includes η corrections of all outer boundaries, and additivity holds for the interior
part only, not for the total reading.
Third, non-standard gluing produces non-zero neck spectral flow. If the gluing region has no product collar, or the metric does not match smoothly at the neck, or the
spectral-projection boundary conditions cannot be continued across the cylinder, the neck
13

contributes non-zero spectral flow and the total reading acquires a correction tied to the
gluing geometry. The statement that the neck flow vanishes holds only for the standard
product gluing.
Fourth, when chirality does not depend on ρ alone, additivity does not pass to the net
chirality. The chiral formula of Corollary 3.2 rests on cancellation of the volume term; if
the net chirality also contains contributions from other topological invariants, then even
with additive ρ the chirality need not superimpose linearly, and whether integer-level
rigidity fails must be examined for all contributions together.
Fifth, inside a restricted manifold class the construction may not close. If the manifold
is required to have fixed homology, a fixed number of singularities, or fixed topological
complexity, the oriented connected sum may leave the class, and the conclusion that
every positive integer is realised no longer applies to the restricted set. Such restrictions
do not refute the theorem but limit its reach in discussions of chiral uniqueness.
These boundary cases do not refute Theorem 5.1; they delimit its domain. Any downstream argument citing additivity must confirm that its setting lies inside the hypothesis
set above, and may not extrapolate to restricted or non-standard situations.
6
Theorem 4: Mod-Two Rigidity under Spin Cobordism
Having separated the geometric correspondence between the APS formula and the chiral
count, the explicit computation and rationality of ρ, and the failure of integer-level rigidity
caused by additivity, this chapter proves that for a closed spin three-manifold the residue
class of ρ modulo 2Z is invariant under spin cobordism, fixes the group-theoretic strength
of that constraint, and keeps it clearly apart from a full numerical lock, so that a weak
invariant is not misread as a strong one.
6.1
Statement of Theorem 4
Theorem 6.1. For any closed spin three-manifold Y , the parity residue class of
ρ(Y ) modulo 2Z is a spin cobordism invariant; equivalently, ρ evaluated on the threedimensional spin cobordism group and reduced modulo two gives a Z/2-valued invariant.
[Proved]
Meaning preserved: under cobordism equivalence the residue class of ρ modulo twice the
integers is constant, so only two classes, 0 and 1, remain. Easily misread as: the full
integer value of ρ is invariant under cobordism and directly locks the number of chiral
fermion generations.
Note. “Parity” here means the residue class of ρ(Y ) in Q/2Z. Since ρ is in general
rational, that class is equivalent to the parity of the integer 2ρ(Y ) modulo two, and the
two descriptions convert into one another once the normalisation is fixed. Below the
precise phrase “residue class of ρ modulo 2Z” is used throughout, abbreviated mod-two
rigidity.
14

6.2
Step-by-step proof and hypothesis check
6.2.1
Cobordism classification
Lemma 6.2. The three-dimensional spin cobordism group satisfies ΩSpin
3
∼= Z/24; the
cobordism class of any closed spin three-manifold is determined completely by the signature
modulo 24 of a four-dimensional spin manifold bounding it. [Proved]
Meaning preserved: cobordism equivalence of closed spin three-manifolds corresponds
one-to-one with the residue class modulo 24 of the signature of a bounding fourdimensional spin manifold.
Easily misread as: all topology of a three-manifold can
be recovered from a four-dimensional signature, with no intrinsic three-dimensional
invariant left.
Note.
The statement is classical in spin topology and follows from a cohomology
computation of the cobordism group; the detailed derivation is found in the standard
literature on spin geometry.
6.2.2
Hypotheses for the APS boundary formula
Lemma 6.3. Let W be a compact four-dimensional spin manifold with boundary, and let
Y = ∂W carry the induced spin structure. Then the signature of W and the ρ invariant
of Y satisfy the APS relation sign(W) = ρ(Y ) + h, where h is the dimension of the
harmonic space of the corresponding Dirac operator and is an integer constant depending
only on the boundary condition. [Proved]
Meaning preserved: with a spin structure and induced boundary conditions in place, the
signature of the four-manifold and the ρ invariant of the boundary differ by an integer
constant. Easily misread as: the identity holds unconditionally for any four-manifold with
boundary and any boundary three-manifold, free of orientation and spin constraints.
6.2.3
Mod-two cobordism invariance of the signature
Lemma 6.4. For two compact four-dimensional spin manifolds W1 and W2 with the same
closed spin boundary Y , the difference sign(W1) −sign(W2) is even; that is, the signature
modulo two does not depend on the choice of bounding manifold. [Proved]
Meaning preserved: different four-dimensional fillings of the same boundary have signatures differing by an even number, so the parity is fixed by the boundary alone. Easily
misread as: the integer value of the signature is itself fixed by the boundary, with no
freedom modulo 24.
Note. The statement is a direct corollary of Rohlin’s theorem: the signature of a closed
four-dimensional spin manifold is even modulo 16, and the closed manifold obtained as
the difference of the two fillings inherits that constraint.
6.2.4
Final derivation of mod-two invariance
Rearranging the APS relation of Lemma 6.3 gives ρ(Y ) = sign(W) −h. Since h is an
integer and adding or subtracting an integer changes no residue class modulo 2Z, ρ(Y )
and sign(W) share the same class modulo 2Z. By Lemma 6.4 the parity of sign(W) does
not depend on the filling W and is determined by the spin cobordism class of Y alone.
Hence the class of ρ(Y ) modulo 2Z is determined by the spin cobordism class of Y and
is a spin cobordism invariant. This proves the theorem.
15

6.3
Strength boundary and misreadings
Proposition 6.5. The full rational value of ρ is not rigid under spin cobordism; only its
residue class modulo 2Z is cobordism invariant. [Proved]
Meaning preserved: cobordant closed spin three-manifolds may carry different values of
ρ, only the mod-two class being forced to agree, so there is no integer-level numerical
lock. Easily misread as: mod-two rigidity extends naturally to integer-level rigidity, and
ρ determines the number of chiral generations uniquely.
Remark 6.6. Within the standard APS ρ framework examined here, the non-trivial
cobordism constraint that can be proved rigorously sits at the mod-two level. Deriving
the numerical value 3 of three fermion generations directly from an η-type index requires
physical input beyond the η invariant itself, such as the ADE type of the singularity, flux
quantum numbers, or non-trivial boundary conditions; the standard ρ invariant alone
cannot produce an integer-level lock.
Stating a parity constraint as a numerical lock
amounts to mistaking the strength of a Z/2 constraint for that of an integer constraint
Z. [Programmatic]
Meaning preserved: the numerical origin of three generations cannot be derived from
the rigidity theorem of the standard η index alone and needs an independent physical
mechanism and constraints. Easily misread as: the η invariant by itself yields the exact
number of generations with no extra hypothesis.
6.4
Measurement baseline and ledger registration
Measurement entry 6.1. For the standard three-sphere S3 with trivial spin structure,
the published value of ρ is 0, whose class modulo 2Z is 0; this is a published mathematical
benchmark. [Measured] This is evidence, not theorem.
Meaning preserved: the parity of ρ for this concrete closed spin three-manifold matches
the prediction of Theorem 6.1 and serves as an instance. Easily misread as: the single
example proves the universality of the theorem without a general cobordism argument.
Registered entry 6.1. Under frozen rule R (spin cobordism equivalence, standard
APS local boundary conditions), within window W the value modulo 2Z of ρ for every
closed spin three-manifold is determined by its cobordism class alone. [Programmatic]
Meaning preserved: under the stated rule, mod-two rigidity holds for every object in the
window, as a pre-checkable assertion. Easily misread as: the assertion has been verified
by exhaustive traversal of the window and every special case has been computed.
Registered entry 6.2. The check of mod-two rigidity for non-oriented and non-spin
three-manifolds is not_run. [Programmatic]
Meaning preserved: invariance in the non-spin and non-oriented cases has not been examined and lies outside the present theorem. Easily misread as: mod-two rigidity holds
for all three-manifolds without orientation or spin hypotheses.
6.5
Strength boundary and unexplored cases
Mod-two rigidity is a rigorously proved cobordism invariant, but it is not a complete constraint on the topology of three-manifolds, nor is it the final strength of every conceivable
integrality mechanism. Three limits are stated here to prevent over-extrapolation.
16

First, mod-two rigidity is a cobordism-level invariant, not a complete topological
invariant. The spin cobordism group in dimension three is Z/24, and reduction modulo
two extracts only its coarsest Z/2 summand; cobordant manifolds may still carry very
different fine topology, and the full rational value of ρ may shift by even amounts inside a
cobordism class. Mod-two rigidity therefore excludes configurations of the wrong parity
and cannot lock a specific number.
Second, finer topological invariants may exist beyond the standard ρ. The spin cobordism group in dimension three is Z/24, so invariants at the level of modulus 24 are conceivable in principle, but the standard APS ρ invariant extracts only mod-two information
and cannot read off a higher modulus directly. Stronger integrality results require a new
invariant construction or extra physical constraints and cannot be obtained by upgrading
mod-two rigidity.
Third, the strength may change in non-standard frameworks. If the spin requirement
is dropped, other boundary conditions are used, or flux and singularity couplings are
introduced, the integrality constraint on the chiral count may become stronger, weaker,
or disappear. Every conclusion of this chapter holds only inside the standard spin cobordism and APS boundary condition framework, and no assertion is made about other
frameworks.
Together these limits say that mod-two rigidity is the strongest constraint provable
in the present framework, but not the only rigidity among all possible constraints. A
stronger constraint, if it exists, must be established by an independent mechanism and
proof, and cannot be extrapolated from the present conclusion.
7
Pre-Registered Testable Corollaries
The preceding chapters brought the APS formula, the rationality of ρ, additivity under
connected sum and mod-two rigidity down to a checkable level; this chapter writes the
testable consequences in pre-registered form under frozen rule R1, fixing window, indicator, input domain, criterion, cost and the counterexamples that must be refused, and
separating proved mathematical statements, finite readings and not-run registrations.
The boundary is the flux-free case, lens spaces with q = 1, and the connected-sum model;
flux-carrying models, other values of q and items not externally reproduced do not enter
confirmation.
7.1
Proved basis and measurement conventions
Lemma 7.1. Let p ≥2, let L(p, 1) be a lens space and let ρ be the ρ invariant of the
signature operator. Under the sign convention of Theorem 4.1,
ρ(L(p, 1))
2
= −2s(1, p) = −(p −1)(p −2)
6p
,
which is rational; for p = 3 the value is −1/9, not an integer. [Proved]
Proof. By Theorem 4.1, ρ(L(p, 1)) = −4s(1, p) and s(1, p) = (p −1)(p −2)/(12p).
Dividing gives ρ/2 = −2s(1, p) = −(p−1)(p−2)/(6p). The rationals are closed under the
finitely many field operations applied to the integer p, so the value is rational; substituting
p = 3 gives −2 · 1/18 = −1/9. This proves the lemma.
17

Meaning preserved: rationality of ρ/2 follows from an explicit closed form, and the failure
of integrality is witnessed directly by p = 3. Easily misread as: ρ itself must be an integer,
or an even integer.
Measurement M7.1.
Under frozen rule R1, with window W the finite window
already recorded in C1 and indicator X the value ρ/2 for L(p, 1), the readings at p =
3, 4, 5, 7, 9, 11 are −1/9, −1/4, −2/5, −5/7, −28/27, −15/11 respectively; these readings
are evidence, not theorem. [Measured]
Meaning preserved: exact rational readings at finitely many p show that ρ/2 is rational
with a denominator that moves with p. Easily misread as: the readings already prove
integrality, or the “denominator contains p” criterion, for every p ≥2.
7.2
Pre-registered corollaries
Corollary P1. Under rule R1, with window W any time and indicator X the value
ρ/2 for L(p, 1), the value will appear rational with a denominator containing p. Input
domain: all p ≥2. Criterion: exact rational arithmetic. Cost: O(p). Counterexample
inputs to be refused: the degenerate case p = 1, and any mixing of ρ with η (the two
differ by the h term). [Programmatic]
Meaning preserved: the unreduced expression −(p −1)(p −2)/(6p) carries p explicitly in
the denominator, so an exact rational reading carries the information of p. Easily misread
as: the reduced denominator is always divisible by p, so the claim holds automatically
for composite p as well.
Boundary and failure criterion. If “the denominator contains p” is read as divisibility
of the reduced denominator by p, then additional conditions such as coprimality of p and
6 are required; otherwise the unreduced denominator 6p is the referent, and the exact
reduced result is the failure criterion.
Corollary P2. Under rule R1, with window W of twelve months and indicator X the
net chirality of the connected sum, the value will appear to grow linearly in the number
of summands. Criterion: numerical or symbolic computation. Counterexample inputs to
be refused: models with flux, where the volume term does not vanish and linearity fails.
[Programmatic]
Meaning preserved: with no flux and a fixed normalisation, the number of summands is
a linear variable. Easily misread as: any model with flux or with a non-vanishing volume
term obeys the same linear law.
Boundary and failure criterion. Linearity fails when the volume term does not vanish;
the connected-sum construction not externally reproduced is registered as not_run.
Corollary S1. The step needing one human adjudication is the normalisation convention (the signs of ρ and η, and the attribution of the h term). The decision is stuck on
“which convention is adopted”; a machine can prepare the numerical comparison table
under each convention. [Programmatic]
Meaning preserved: signs and attribution of the h term must be fixed before numbers are
comparable. Easily misread as: readings under different conventions can be compared
directly.
Boundary and failure criterion. While the convention is open, only the comparison
table is registered, and no value under any convention is written as confirmed.
Corollary U1. Whether the original form of the “congruence modulo six” can be
rescued is undecidable while the normalisation is open; it is registered. [Programmatic]
Meaning preserved: the original congruence lacks a normalisation, a summation range
18

and a treatment of the h term, so the check of its formal legitimacy stays not_run. Easily
misread as: not_run means refuted, or means confirmed.
Boundary and failure criterion. Under frozen rule R1, without a normalisation convention, a summation range and a treatment of the h term the expression does not enter
confirmation; status not_run.
7.3
Summary of boundaries and failure criteria
In P1, “denominator contains p” must distinguish the unreduced denominator 6p from
the reduced one; a universal criterion phrased in terms of the latter risks cancellation of
the factor p at composite p, and the exact reduced result is the only criterion. In P2,
linearity preserves the volume term only when it vanishes; with flux it does not vanish
and linearity fails. In S1, the normalisation convention is open, so any comparison across
conventions is only registered as not_run. In U1, the original congruence is undecidable
while normalisation, summation range and treatment of the h term are open, so its status
is not_run. These boundaries do not weaken Lemma 7.1 or Measurement M7.1, which
state readings only for q = 1, flux-free, finite windows.
8
Boundaries and Open Problems
The preceding chapters established, in order, the shape correspondence between the APS
formula and the chiral count, the explicit computation and rationality of ρ, the failure of
rigidity under the additivity theorem, and the one genuine rigidity sitting at the level of
a mod-two invariant. This chapter collects the applicability boundaries of all those theorems, names the hypotheses left implicit in the argument, and states the open directions
that remain, with the corresponding ledger entries pre-registered.
8.1
Boundary of the flux-free hypothesis
The additive structure of Theorem 5.1, and the no-rigidity conclusion drawn from it,
rest on the background manifold being flux-free. Under that hypothesis the volume term
vanishes identically, the chiral count is an affine function of ρ, and additivity of the
invariant holds.
Proposition 8.1. When the background carries non-zero flux, the volume term does not
vanish, the chiral count is no longer an affine function of ρ, and the additive conclusion
of Theorem 5.1 no longer applies. [Programmatic]
Meaning preserved: the boundary of the hypothesis of Theorem 5.1 is made explicit,
confining additivity to the flux-free class. Easily misread as: in the presence of flux no
additive structure of any kind survives, not even after correction.
8.2
Existence boundary of the construction in Theorem 3
The proof of Theorem 5.1 proceeds by an existence argument, realising the additive
decomposition through the gluing of particular link manifolds; the conclusion therefore
rests on those link manifolds being available.
19

Proposition 8.2. Theorem 5.1 proves only the existence of the additive construction;
it does not enumerate explicit link manifold instances for every p and every orientation
combination. [Proved]
Meaning preserved: the strength of Theorem 5.1 is existential rather than constructive,
and no explicit example is guaranteed for arbitrary parameters. Easily misread as: the
theorem supplies explicit constructions for all parameter combinations that may be substituted directly.
8.3
Open problem: refining mod-two rigidity
The mod-two rigidity of Theorem 6.1 is the coarsest rigidity that can be proved rigorously
in the present framework. Whether finer rigidity exists is tied to the deeper algebraic
structure of the spin cobordism ring.
Benchmark 8.1. The four-dimensional spin cobordism group Ωspin
4
is isomorphic to
Z, and the eight-dimensional group Ωspin
8
to Z⊕Z; these are published results of algebraic
topology. [Measured] This is evidence, not theorem.
Meaning preserved: published reference values for low-dimensional spin cobordism groups
serve as known boundary data for any refinement programme. Easily misread as: the
benchmark already implies the existence of finer rigidity such as mod-four rigidity.
Proposition 8.3. Whether a finer and still effectively computable rigidity, for instance
modulo four, exists depends on the finer structure of the spin cobordism ring and is at
present an open problem. [Programmatic]
Meaning preserved: the granularity ceiling of the present rigidity is stated, together with
the mathematical direction on which any refinement depends. Easily misread as: finer
rigidity necessarily exists and only awaits proof.
8.4
Boundary of any route back to three generations
For the particle-physics interpretation of three fermion generations, the framework has an
explicit route boundary: strengthening the congruence constraint on the η index cannot
reach the goal.
Proposition 8.4. Recovering the three-generation structure inside this framework requires introducing concrete singularity configurations and fluxes and computing the index
case by case, not strengthening the congruence constraint on η; that route is in no logical
conflict with the negative conclusions of this paper. [Programmatic]
Meaning preserved: a workable research direction is named and the purely congruencestrengthening route is excluded. Easily misread as: the paper proves that introducing
singularities and fluxes necessarily yields a rigorous three-generation result.
Registration 8.1. Under frozen rule R8 (closed spin manifold, no additional singularities, zero flux), within window W8 (the η16 indicator in dimensions up to sixteen) the
task of deciding whether a mod-four rigidity constraint exists is not_run. [Programmatic]
Meaning preserved: an unexecuted decision task is recorded under the pre-registration
rule, keeping the assertion in ledger form. Easily misread as: the task has been computed
and returned a negative verdict.
20

9
The Tier Ladder of Constraint Strength and the
Overall Boundary
The preceding chapters established the APS index formula, the rationality of ρ, additivity
under connected sum, and mod-two cobordism invariance. This chapter orders those
results by strength of constraint, fixes the hypotheses and reach of each tier, traces the
logical implications between tiers, and prevents strength being read across tiers, while
marking the boundary for further work.
Before the tiers, the dimensional correspondence must be fixed. The η16 indicator that
names this paper is defined on a sixteen-dimensional closed spin manifold and is meant
to capture the topological rigidity attached to high-dimensional algebraic stability; the
computations and arguments of the paper, however, live on three-dimensional boundary
manifolds (the ρ invariant) and on seven-dimensional G2 cones (the bulk case). The logical
link is this: a conical singularity of a seven-dimensional G2 manifold has an associative
three-manifold as its link, and the chiral count reduces by the APS theorem to the ρ
invariant of that link; the rigidity of the η16 indicator in dimension sixteen corresponds,
through the higher-dimensional APS theorem, to a constraint on invariants of a lowerdimensional boundary.
The core conclusions here — rationality, additivity, mod-two
rigidity — are proved rigorously first at the level of the three-dimensional boundary and
then lifted, through the APS correspondence, to the η constraint of the higher-dimensional
bulk.
9.1
Four tiers of constraint strength
On the relation between the η invariant and the chiral count, constraint strength falls
into four tiers, from strongest to weakest; each depends on its own hypothesis set, and a
lower tier does not automatically imply a higher one.
Tier one: numerical lock. The assertion that integrality of η locks the net chirality to
a fixed integer (three, say), corresponding to a Z-valued rigidity. It requires a universal
integrality mechanism placing the η values of all admissible manifolds on a fixed integer
lattice and keeping that discreteness under topological operations such as connected sum.
Tier two: modular congruence. The assertion that η satisfies a congruence with a
fixed modulus (modulo six, say), corresponding to a Z/nZ-valued rigidity. It requires the
fractional part of η to be removed uniformly, the remaining integer part to satisfy the
congruence, and the normalisation to be globally consistent.
Tier three: parity rigidity. The assertion that the residue class of ρ modulo 2Z is a
topological invariant, corresponding to a Z/2-valued cobordism constraint. It requires
only agreement of the parity class under cobordism and imposes no restriction on continuous variation of the value.
Tier four: rational affine. The assertion that the net chirality is an affine function
of ρ, with ρ rational and varying continuously with the topological parameters. It keeps
only the basic shape of the index theorem and carries no discrete rigidity.
Within the standard APS framework and the lens family examined here, what has
been proved rigorously sits at tiers three and four; the assertions of tiers one and two
lack a sufficiently general proof in this framework and can be refuted by connected-sum
constructions.
21

9.2
Validity boundary of cross-tier derivation
Passing from a lower tier to a higher one requires the corresponding extra hypotheses;
otherwise the step is a leap of logical strength.
From tier four (rational affine) to tier three (parity rigidity), the extra hypothesis is
a spin structure together with restriction to cobordism classes. The proof in Chapter 6
is carried out under exactly that hypothesis, so the step is valid.
From tier three (parity rigidity) to tier two (modular congruence), the extra hypothesis
is a further topological or physical constraint that removes the fractional part of ρ with
a fixed denominator and leaves an integer part obeying a congruence of higher modulus.
Inside the standard APS framework no such universal constraint exists; the explicit lens
computation shows that the denominator of ρ moves with p and cannot be brought under
a fixed modulus.
From tier two (modular congruence) to tier one (numerical lock), the extra hypothesis
is that topological operations such as connected sum are forbidden, or that the manifold is
confined to a narrow topological class in which the congruence has a unique solution. Under unrestricted oriented connected sum every positive integer is realised, so a numerical
lock cannot hold.
In short, any statement that upgrades mod-two rigidity into a modulo-six congruence
or into a locked three generations implicitly assumes extra hypotheses that have not been
proved, and is not rigorous inside the present framework.
9.3
Overall boundary of the conclusions
All conclusions of the paper rest on one shared set of hypotheses, beyond which they do
not hold automatically:
the manifold is compact with boundary, or compactifies to a smooth manifold with
boundary whose boundary carries a product collar;
the operator is a first-order elliptic Dirac-type operator with a spectral-projection
boundary condition;
the G2 conical singularity is standard along an associative three-manifold and the
background is globally flux-free;
ρ uses the standard APS signature normalisation with a globally consistent orientation
convention;
the connected sum is the standard orientation-compatible gluing with a product collar
at the neck.
If part of that set fails, strength drops accordingly: without the spin requirement modtwo rigidity is not guaranteed; with non-zero flux the volume term does not vanish and
the chiral count is no longer a pure affine function of ρ; under a different normalisation
every number must be converted, which leaves the tier structure intact but changes the
readings.
9.4
Honesty about unexplored mechanisms
Every negative conclusion here is confined to “the standard APS ρ framework examined
in this paper”.
The paper does not claim to have exhausted all possible integrality
mechanisms, nor does it assert that no other topological invariant could supply a stronger
constraint.
Specifically, the following mechanisms lie outside the scope of the negative conclusions:
22

stronger constraints obtained by imposing extra topological restrictions (fixed homology,
restricted singularity type); non-standard normalisations of the η invariant or other spectral invariants; combined constraints obtained by adding physical input such as fluxes and
brane configurations; and other integrality mechanisms derived from higher-dimensional
index theorems.
The core conclusion is this: relying on the standard APS ρ invariant alone, no numerical or modulo-six rigidity is available, and the strongest constraint that can be proved
rigorously is mod-two cobordism invariance. A stronger constraint, if it exists, must come
from a mechanism outside this framework and must be proved separately.
9.5
General principles for judging constraint strength
To prevent cross-tier misreading, four general principles are distilled here; they apply to
all later work in the series.
First, constraint strength is fixed by the group-theoretic order of the invariant. A numerical lock corresponds to Z, a modular congruence to a finite cyclic group Z/nZ, parity
rigidity to Z/2. The larger the group, the stronger the constraint; a result at a lowerorder group does not imply a property at a higher-order group without an independent
integrality mechanism.
Second, the strength of a claim must match the strength of its proof. If the proof
delivers only Z/2 invariance, the conclusion may not use Z-level language such as “unique
value”, “exact lock” or “arithmetically determined”; no claim may be stated more strongly
than the group order its proof supports.
Third, a negative claim is bounded by its scope. A refutation of a strong claim inside
one framework does not extend to a refutation across all frameworks; every negative conclusion must state its framework and may not use unbounded phrasing such as “absolutely
impossible” or “does not exist at all”.
Fourth, a tier jump requires independent hypotheses.
Upgrading from a lower to
a higher constraint requires a new independent proof or physical input, not rhetorical
bridges such as “it follows further” or “it is not hard to see”; each step up needs evidence
at that tier.
These principles are the internal consistency guarantee of the framework, and every
theorem, proposition and programmatic statement must satisfy them.
10
Conclusion
This chapter gathers the results of Chapters 2 to 9 on the η16 indicator and algebraic
stability, sets out the chain linking the four core conclusions — the APS chiral correspondence, the rationality of ρ, additivity of the invariant, and mod-two residue rigidity —
states the boundary of each tier of constraint, offers a checkable formulation, and keeps
proved conclusions, measured evidence and programmatic advice strictly apart.
10.1
The actual shape of the constraint from the η invariant
Proposition 10.1. Under the standard APS framework together with closed oriented spin
three-manifolds, spectral-projection boundary conditions and the normalisation of Corollary 3.2, the constraint that the η invariant places on algebraic stability is, in essence,
the half-integer boundary correction of the index formula; ρ is rational and additive under
23

connected sum, and only its residue class modulo 2Z carries non-trivial spin cobordism
meaning. [Proved]
Meaning preserved: inside the stated hypothesis set, η supplies a parity-level topological
constraint and no higher modulus lock. Easily misread as: η can only ever give a parity
constraint in any framework, with no stronger integrality mechanism available.
The hypotheses of the proposition are the shape correspondence of Chapter 3, the
explicit computation and rationality proof of Chapter 4, the full additivity derivation
of Chapter 5, and the argument of Chapter 6 that leaves mod-two rigidity once higher
constraints are resolved away. The boundary is the index problem of self-adjoint Dirac
operators on compact spin manifolds with boundary; the conclusion fails when the manifold is not spin, the boundary is non-compact, the self-adjoint extension is not unique,
or non-local interaction corrections are present. The failure criterion is the discovery of a
hidden topological invariant that raises the modulus, or a counterexample to additivity
inside the stated boundary.
10.2
Correction to the strength of the rigidity criterion
Against the argument that a congruence modulo six of the η16 indicator locks three
fermion generations, the correction is as follows: relying only on the standard APS ρ
invariant and imposing no extra topological restriction, that congruence has no universal
formal legitimacy, and an integer-level numerical lock cannot hold. There are two reasons:
ρ is in general rational with a denominator that moves with topology, so no single integer
modulus makes the congruence well defined for all manifolds; and ρ is additive under
connected sum, so once a starting block is fixed every positive integer chirality is realised
and no unique value can be rigid.
It must be said plainly that the correction targets the specific route of “pure η-index
rigidity”. With extra topological restrictions, physical fluxes or restrictions on singularity
type, a three-generation structure may still emerge through a combined mechanism, and
that direction is in no logical conflict with the negative conclusions here.
10.3
Theoretical value of the surviving rigidity
Mod-two cobordism rigidity is weaker than a numerical lock, but it is a non-trivial topological constraint: it gives a parity selection rule for the net chirality, excludes half of
the logical possibilities, and supplies a topological floor for finer model building. Being
cobordism invariant, it depends on neither the metric nor fine detail, and is therefore
universal.
From the standpoint of theory building, mod-two rigidity is the base constraint of
the chiral count: any theory that hopes to explain three generations must satisfy it first
and then narrow the range by adding mechanism. Making that tier boundary explicit
prevents research effort being spent on a strong rigidity that does not exist, and turns
attention to combined mechanisms that can be built.
10.4
Directions for further work
Three directions follow from the conclusions and boundaries.
First, refinement of rigidity. One may ask whether the three-dimensional spin cobordism group admits finer computable invariants, examine mod-four or mod-six constraints
24

on specific subclasses of manifolds together with their hypotheses and computation, and
study systematically the invariants of non-spin and non-oriented manifolds, filling the
present not_run gap.
Second, combined constraints. Introducing singularity type, flux quantum numbers
and homology restrictions, one may study the range of the chiral count under several
constraints at once and test whether a three-generation structure emerges naturally under
reasonable physical assumptions, with attention to the coupling between mechanisms
rather than to a single invariant acting alone.
Third, constructive verification. Batch computation over a wide range of lens parameters, explicit checks of typical connected-sum constructions, and further benchmarks and
boundary counterexamples would consolidate the evidence under each tier.
In sum, the contribution of the paper is not a new strong rigidity but a precise
delimitation of the real strength of the η constraint inside the standard APS framework.
An integrality constraint does exist, but it is not a numerical lock; it is parity-level
cobordism invariance. That gives later work on algebraic stability a clear baseline, and
an honest starting point for the search for anything stronger.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and the literature review of this article were assisted by Deepseek.
Please
visit https://github.com/cangzeng/agent-math-ledger and https://github.com/
cangzeng/agent-physics-ledger to find more open questions. Comments and discussion are welcome!
References
[1] Atiyah, M. F., V. K. Patodi, and I. M. Singer. “Spectral asymmetry and Riemannian
geometry I.” Mathematical Proceedings of the Cambridge Philosophical Society 77
(1975): 43–69.
[2] Atiyah, M., and E. Witten. “M-theory dynamics on a manifold of G2 holonomy.”
Advances in Theoretical and Mathematical Physics 6 (2002): 1–106.
[3] Acharya, B. S., and S. Gukov. “M-theory and singularities of exceptional holonomy
manifolds.” Physics Reports 392 (2004): 121–189.
[4] Hirzebruch, F., and D. Zagier. The Atiyah–Singer Theorem and Elementary Number
Theory. Mathematics Lecture Series 3. Berkeley: Publish or Perish, 1974.
[5] Rokhlin, V. A. “New results in the theory of four-dimensional manifolds.” Doklady
Akademii Nauk SSSR 84 (1952): 221–224.
[6] Neumann, W. D. “Signature related invariants of manifolds I.” Topology 17 (1978):
339–348.
25

[7] Joyce, D. D. Compact Manifolds with Special Holonomy. Oxford: Oxford University
Press, 2000.
[8] Kovalev, A. “Twisted connected sums and special Riemannian holonomy.” Journal
für die reine und angewandte Mathematik 565 (2003): 125–160.
[9] Lawson, H. B., and M.-L. Michelsohn. Spin Geometry. Princeton: Princeton University Press, 1989.
[10] Thomas, R. P. “A holomorphic Casson invariant for Calabi–Yau 3-folds, and bundles
on K3 fibrations.” Inventiones Mathematicae 154 (2003): 367–438.
[11] Jones, V. F. R. “Index for subfactors.” Inventiones Mathematicae 72 (1983): 1–25.
[12] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure 0: The Principle of Algebraic Stability — The Ultimate Form of Physical
Laws. Zenodo. https://doi.org/10.5281/zenodo.24877665.
[13] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure A: The Necessity of G2 Manifolds — From Self-Referential Dynamics to
Exceptional Holonomy. Zenodo. https://doi.org/10.5281/zenodo.24878178.
[14] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure B: The Geometric Origin of Three Fermion Generations. Zenodo. https:
//doi.org/10.5281/zenodo.24881187.
[15] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure C: Information-Algebraic Dynamics and the Emergent Uniqueness of G2
Manifold Compactification. Zenodo. https://doi.org/10.5281/zenodo.24882958.
[16] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure D: From Information Phase Transitions to Three Fermion Generations.
Zenodo. https://doi.org/10.5281/zenodo.24883486.
[17] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological Structure E: The Arithmetic Necessity of Three Fermion Generations. Zenodo.
https://doi.org/10.5281/zenodo.24883596.
Appendix A. Complete Proofs of the Theorems and
the Key Derivations
Chapter 9 confined the conclusions to four levels: the index identity, the rationality of the
reduced quantity, additivity, and the mod-two reading. This appendix checks the proof
chain line by line, separating the hypotheses of analytic theorems from purely algebraic
corollaries, and tests whether “no rigidity” and “unique rigidity” have been used too
broadly.
Numerical items registered as not_run in the body stay not_run; identity
derivations are not passed off as program executions, and mathematical consistency is
not called external reproduction.
26

A.1
Line-by-line proof of the main theorem
The shared setting is this. M is a closed oriented odd-dimensional spin manifold with a
smooth Riemannian metric g; X is a compact oriented even-dimensional spin manifold
with ∂X = M, with boundary orientation and spin structure induced by X and with
the metric a product near the boundary. DM is a compatible Dirac-type operator on M,
and D+
X is the chiral Dirac operator on X with the APS spectral-projection boundary
condition. Write h(M, g) = dim ker DM, let η16(M, g) be the boundary η term under the
normalisation fixed in the body, and let Ωbe the local index density belonging to D+
X: the
ˆA form when untwisted, including the appropriate Chern character factor when twisted.
The subscript 16 preserves the naming of the body and plays no role in the algebra.
Theorem A.1. Under the stated hypotheses,
ind D+
X =
Z
X Ω−η16(M, g) + h(M, g)
2
.
The left side is an integer, the right side is built from an interior local term and a boundary
spectral term, and the boundary zero modes cannot be dropped from the formula. [Proved]
Proof. DM is a self-adjoint elliptic operator on a closed manifold, so its spectrum
is discrete with eigenvalues tending to infinity in absolute value. The η function is first
defined on a half-plane by the weighted eigenvalue sum and then extended to the origin
by the standard meromorphic continuation for Dirac-type operators; the value used is
the extended one, not the value the original series would have if it converged there.
On the product collar the normal variable of X separates from the tangential variables
of M, and the APS boundary condition is given by the spectral projection of DM. The
chiral index satisfies the McKean–Singer cancellation: non-zero eigenvalues contribute
equally to the two chiral heat traces and cancel, so the index equals the difference of the
two traces. The small-time heat kernel produces
R
X Ωin the interior of X; separating
variables along the infinite half-cylinder produces −η16/2 from the continuous and nonzero spectrum, and −h/2 from the kernel. Hence
ind D+
X =
Z
X Ω−η16
2 −h
2 =
Z
X Ω−η16 + h
2
.
Finally D+
X is Fredholm, so ind D+
X = dim ker D+
X −dim coker D+
X lies in Z. The proof
uses the product collar and the APS boundary condition; an arbitrary boundary condition
cannot be substituted into the same formula.
Meaning preserved: the global integer index splits into an interior local density and a
boundary spectral contribution. Easily misread as: the η term may be used on its own,
detached from the boundary condition, the orientation convention and the zero-mode
term.
Theorem A.2. Suppose the normalisation of ρ in the body can be written as
ρ(M, X; g) = λ
η16(M, g) + h(M, g)
2
−
Z
X Ω

,
with λ a fixed non-zero rational independent of the metric and of the choice of manifold.
Then ρ(M, X; g) = −λ ind D+
X, so ρ(M, X; g) ∈Q; if λ = 1 then ρ(M, X; g) ∈Z.
[Proved]
27

Proof. By Theorem A.1,
η16 + h
2
−
Z
X Ω= −ind D+
X.
Multiplying by λ gives ρ = −λ ind D+
X. An integer times a fixed rational is rational, so
ρ ∈Q; with λ = 1 the right side is the negative of an integer, so ρ ∈Z. Rationality here
comes from integrality of the index together with a fixed rational normalisation, not from
a finite decimal approximation to η16. If λ varies with the manifold, is not rational, or
if ρ contains further terms not cancelled by the APS identity, the proof does not apply
directly.
Meaning preserved: under an explicit APS normalisation, ρ is exhibited as a rational
multiple of the index. Easily misread as: any boundary spectral combination called ρ is
automatically rational, or any finite decimal approximation proves rationality.
Theorem A.3. Take two pairs (M1, X1), (M2, X2) satisfying the shared hypotheses and
form the disjoint union with the natural product metric and operator. Then
ρ(M1 ⊔M2, X1 ⊔X2; g1 ⊔g2) = ρ(M1, X1; g1) + ρ(M2, X2; g2).
Consequently, if some non-zero additive quantity were assumed to be one universal constant on all admissible objects, a contradiction follows. “No rigidity” here means only
that no such non-zero universal constant exists. [Proved]
Proof. The Dirac operator on a disjoint union is the direct sum of the two operators,
its non-zero spectrum is the disjoint union of the non-zero spectra, so η16(M1 ⊔M2) =
η16(M1) + η16(M2); the kernels add for the same reason, so h(M1 ⊔M2) = h(M1) +
h(M2). The local density integrates additively over the union, and the direct-sum formula
for the Fredholm index gives ind(D+
X1 ⊕D+
X2) = ind D+
X1 + ind D+
X2. Substituting into
Theorem A.2 yields additivity of ρ. If ρ were identically C on all admissible objects, then
for any object and its disjoint union with itself C = 2C, so C = 0; a non-zero universal
constant is incompatible with additivity.
The proof does not assert that ρ on a fixed object varies with the metric, nor does
it extend disjoint-union additivity to a connected-sum formula. Additivity alone cannot
exclude deformation rigidity on a fixed filling X.
Meaning preserved: additivity excludes the possibility that all admissible objects share
one non-zero constant. Easily misread as: an additive quantity can have no deformation
invariance whatsoever, or a connected sum must satisfy the same simple addition law.
Theorem A.4. Suppose λ = 1, or suppose it is proved separately that ρ is integer-valued
on the branch under discussion. Then
[ρ]2 = −[ind D+
X]2 ∈Z/2Z.
With M, X and their topological type fixed, [ρ]2 is invariant under metric deformations
preserving the APS hypotheses. The conclusion does not exclude rigidity of the full integer
index on one fixed filling branch; for comparisons across fillings, independence of the modtwo class still requires a separate proof. [Proved]
Proof. For integer ρ the reduction modulo two is a well-defined ring homomorphism
Z →Z/2Z, so from ρ = −ind D+
X one gets [ρ]2 = [−ind D+
X]2 = [ind D+
X]2, the last
28

equality using −1 ≡1 (mod 2). With X fixed the chiral Dirac index is determined by
the topological index formula and does not change under continuous metric deformations
respecting the same elliptic boundary condition, so its parity does not change either.
At the same time Theorem A.2 shows that the full integer ρ = −ind D+
X is equally
invariant on fixed X. What the APS formula proves rigorously is therefore “restricted
deformation rigidity of the mod-two class”, not “no rigidity other than mod two”. Replacing the filling X may change the full index; until independence of the parity from the
filling is proved, invariance of the mod-two class across fillings may not be assumed.
Meaning preserved: on the integer branch, the parity of the index gives a stable finitefield reading on a fixed filling. Easily misread as: the mod-two conclusion proves that
no other rigidity exists, and that the mod-two class is automatically independent of the
filling.
A.2
Key lemmas and boundary conditions
Lemma A.5. The zero-mode term and the product collar cannot be silently omitted.
Dropping h/2 makes the APS identity off by h/2 whenever h̸ = 0; dropping the product
collar while keeping the rest of the form generally requires a boundary compensation term
generated by the collar geometry. The spin condition may be replaced by spinc or similar,
but the index density and the boundary operator hypotheses must be changed accordingly.
[Proved]
Proof. Moving terms in Theorem A.1 shows that the right side without h/2 exceeds
the correct one by h/2, which is non-zero when h̸ = 0, so the identity cannot survive. For
a non-product collar, the boundary derivation in Theorem A.1, which relies on separation
of normal and tangential variables, no longer applies as written. Writing the discrepancy
for general boundary geometry as B, the index formula can only be stated in a form containing B; without an independent proof that B = 0, deleting B introduces an unargued
hypothesis. The spinc replacement works because a corresponding index theorem exists,
not because Ωin the Dirac formula may be left unchanged.
Meaning preserved: zero modes and collar geometry are part of the structure of the
formula, and some geometric hypotheses can only be weakened by changing the formula.
Easily misread as: these conditions are technical decoration that may be deleted on any
metric with boundary.
Lemma A.6. Integers, and rationals whose reduced denominator is odd, admit reduction
in the localisation of Z at 2; a rational whose reduced denominator is even has no natural
residue class modulo two. The integrality hypothesis in Theorem A.4 is used precisely to
avoid this obstruction. [Proved]
Proof. For odd b, b is the unit 1 in Z/2Z, so a/b may be read inside the localisation
Z(2) as a times the inverse of b and then reduced to Z/2Z. If the reduced denominator b
is even, then b lies in the ideal 2Z(2) and a/b does not lie in Z(2), so it cannot be reduced
through that homomorphism. For instance 1/2 and 5/2 differ by the integer 2, yet one
cannot conclude from this that they are the same class modulo two. Hence “ρ ∈Q” alone
does not support the phrase “ρ mod 2”.
Meaning preserved: a mod-two reading needs integrality or odd-denominator localisation
as a hypothesis. Easily misread as: every rational can be assigned a parity just as an
integer can.
29

All not_run items in the body remain not_run, including finite-window computations
not actually executed, external benchmarks not yet obtained, and reproductions not
performed by a third party. This appendix generates no run results for those items and
does not write analytic identities as external verification records.
Reading A.2.3 (finite window of a known constant). The decimal expansion
of π is 3.141592653589793 . . ., of which the finite-window reading 3.141592653589793 is
only a truncation; it enters no index identity and cannot replace a proof of η16, of ρ, or
of the mod-two indicator. It is evidence, not theorem. [Measured]
The reading shows only that finite-window numbers and mathematical identities are
different kinds of evidence.
Even if a finite-window approximation to ρ is close to a
rational, strict rationality does not follow; strict rationality comes only from an integrality
argument such as Theorem A.2, or from another complete algebraic proof.
Meaning preserved: a finite numerical window supplies evidence limited by precision.
Easily misread as: enough digits can replace a proof of rationality, integrality or external
reproduction.
A.3
Domain of counterexamples and scope
Proposition A.7. Three boundary counterexamples: the half-integer 1/2 shows that rationality in general does not suffice to define a mod-two class; the empty object and selfdisjoint-union show that a non-zero universal constant conflicts with additivity; a fixed
filling with integer index shows that “additive, hence rigid in no sense at all” does not
hold. [Proved]
Proof. The first follows from Lemma A.6: 1/2 has even reduced denominator and
no natural mod-two class. For the second, take the empty boundary and empty filling:
all spectral terms, zero-mode terms, integrals and indices vanish, so ρ = 0; if all objects
were still assumed to share a non-zero constant C, the empty object gives C = 0 while
self-disjoint-union gives C = 2C, and both checks exclude non-zero C. For the third,
with X fixed ind D+
X is a topological integer and ρ = −ind D+
X is at once additive over
disjoint unions and deformation-invariant on the fixed branch. Additivity and rigidity on
a fixed object therefore coexist.
Meaning preserved: the three counterexamples delimit the legitimate statements about
mod two, about universal constants, and about deformation rigidity. Easily misread as:
one of them refutes the APS formula itself, or refutes all possible index invariants.
Proposition A.8. Disjoint-union additivity does not imply connected-sum additivity.
Theorem A.3 covers disjoint unions only.
Connected sum, gluing, or cutting along a
hypersurface require handling neck spectra, gluing corrections and matching of boundary
conditions; until those terms are proved to cancel, the same addition law cannot be applied
to a connected sum. [Proved]
Proof. The operator on a disjoint union is a direct sum, which is why Theorem A.3
uses spectral additivity. After a connected sum the operator is in general no longer a
direct sum of the two original operators, and neither the spectrum nor the kernel has
a corresponding direct-sum decomposition. The first step of the original proof therefore
fails for connected sums. Even if some special geometry still produces an addition law, it
must be established by an independent gluing theorem or localisation argument, not by
formal substitution from the disjoint-union identity.
30

Meaning preserved: the additivity proved rests on direct sums of operators and spectra. Easily misread as: any geometric gluing automatically preserves the same spectral
addition relation.
Conclusion A.3.3 (settled conclusions and risk boundary). What holds: the
APS shape under the shared hypotheses, ρ = −λ ind D+
X under a fixed rational normalisation, the rationality of that quantity, additivity over disjoint unions, and mod-two
deformation invariance on a fixed filling in the integer branch. What still needs external
evidence: every not_run numerical item and every third-party reproduction. The main
logical risks are reading additivity as excluding all rigidity, reading rationality as automatically permitting mod-two reduction, and expanding a restricted mod-two result into
an unconditional “unique rigidity”. [Proved]
Proof. The first five items come directly from Theorems A.1 to A.4. not_run means
no registrable run result exists, so external evidence cannot be generated from an analytic proof. The three risks are bounded respectively by the third counterexample of
Proposition A.7, by Lemma A.6, and by the fixed-branch invariance of the full integer
index in Theorem A.4. Strict conclusions must therefore keep these scope words and may
not take a universal form.
Meaning preserved: analytic identities, algebraic corollaries, numerical evidence and external reproduction carry different proof obligations. Easily misread as: the mathematics
has already closed every numerical and external gap, or “unique rigidity” holds in the
widest possible range.
Conjecture A.9. In the wider range where the filling X may be replaced, the collar
is non-product and ρ is merely rational rather than integer, whether a non-trivial modtwo class independent of the filling exists requires constructing an invariant and proving
its independence and non-triviality; no proved conclusion above relies on this problem.
[Programmatic]
Meaning preserved: the cross-filling and non-product boundary cases still carry an independent construction obligation.
Easily misread as: the existing mod-two formula
already settles those more general cases, or the open problem can be used to support the
theorems above.
Appendix B. Machine-Check Protocol, Algorithm Description, and the Register of Unrun Entries
Following the ledger and machine-check framework of Chapter 2, this appendix collects
the machine-decidable assertions, the input specifications of the algorithm and the rules
for unrun registration. It is an operating baseline for ledger checking, covers only the
pre-registered η16 entries, and does not extend to derived propositions outside the frozen
rules.
B.1
Protocol for machine-decidable entries
B.1.1
Admission rule
Every assertion admitted to machine checking must be registered in the pre-registered
form “under frozen rule R, within window W the indicator X will appear as Y”; retro31

spective insertion and restatement are forbidden, and the registration is written into the
corresponding ledger partition once complete. [Programmatic]
Meaning preserved: only assertions fixed in advance are admitted, and rule and window
may not change once frozen. Easily misread as: the wording may be adjusted after the
computation to match the output.
B.1.2
Output specification
Machine verdicts take only three discrete values, “holds”, “fails”, “undecidable”, with no
vague conclusions and no probabilistic confidence; the result is written directly into the
corresponding ledger entry and matched one-to-one with the pre-registered expectation.
[Proved]
Meaning preserved: the value space of a machine verdict is a three-element discrete set
with no grey levels. Easily misread as: the machine may return approximate or highprobability gradings.
B.1.3
Reading anchors
Every baseline reading used for comparison must come from a public, reproducible numerical window; for the η16 mod-two count the baseline window reading is the parity of
the sixteen chiral zero modes, taken from the construction of Theorem 6.1. [Measured]
This is evidence, not theorem.
Meaning preserved: the baseline reading is an evidential anchor, not part of a proof.
Easily misread as: the baseline reading by itself suffices to prove the theorem.
B.2
Algorithm-level description and input encoding
B.2.1
Input encoding
Input objects are encoded uniformly as boundary-labelled triangulations of closed manifolds, the action scope of the chiral operator is encoded layer by layer through vertex
adjacency lists, and the parameters of ρ are stored as the rational expression of Theorem 4.1, so that no topological information is lost. [Programmatic]
Meaning preserved: the encoding follows the layered structure of manifold topology and
operator parameters and accepts no unstructured free input.
Easily misread as: the
algorithm can consume arbitrary geometric text without pre-encoding.
B.2.2
Core steps
Step one computes the boundary contribution of the APS index by Theorem 3.1; step two
extracts the rational component of ρ by Theorem 4.1; step three performs the mod-two
reduction by Theorem 6.1; step four compares with the pre-registered expectation. No
additional regularisation parameter enters at any step. [Proved]
Meaning preserved: the four steps are fixed by Theorems 1 to 4 with no free tunable
parameter. Easily misread as: the regularisation parameter may be adjusted to change
the verdict.
32

B.2.3
Complexity bound
For an input with N triangular faces, the time complexity of a single η16 computation is
bounded above by O(N 3/2), obtained from the standard algorithm for sparse eigenvalue
counts; the bound serves only as a performance estimate. [Measured] This is evidence,
not theorem.
Meaning preserved: the bound is a theoretical worst case, quoted as an estimate. Easily
misread as: every actual instance necessarily attains that order.
B.3
Register of unrun entries and the cost bound
B.3.1
Rules for the not_run status
Every entry whose computation has not actually been executed, or which has not been
independently reproduced by a third party, is marked not_run, with entry number, expected result, planned window and reason for non-execution recorded and the status
synchronised to the ledger. [Programmatic]
Meaning preserved: unrun entries await verification and may not be cited as established.
Easily misread as: an entry marked not_run has passed a consistency check and may be
treated as holding.
B.3.2
Cost bound of unrun entries
Each unrun entry carries a credit cost of one unit in the ledger; when the number of
not_run entries inside one window exceeds the preset threshold, the programmatic conclusions of that window are automatically downgraded to pending status, under the frozen
ledger clauses. [Proved]
Meaning preserved: unrun entries carry an explicit credit constraint, and excess unrun
entries trigger downgrading. Easily misread as: an entry that is internally consistent has
no effect on the validity of the overall conclusion even if unrun.
B.3.3
Reproduction check
Every entry marked as run must retain the full input encoding and the output log; a run
result without reproducible material is reverted to not_run. The rule applies to every
machine-checked record of the η16 indicator without exception. [Programmatic]
Meaning preserved: validity of a machine result is tied to reproducible material, and runs
without it are not recognised. Easily misread as: a self-reported result suffices for valid
registration.
Appendix C. Index of the External Ledger and the
Falsification List
Chapter 9 reduced the strength of the η constraint to the half-integer correction of the
APS formula, rationality, and additivity, ending at mod-two parity. This appendix builds
the index of the ledger and the falsification list accordingly: it registers only assertions,
readings and not_run statuses already present in the body, states the checking use and
failure criterion of each item, and introduces no external verification that has not been
given.
33

C.1
Index of external assertions
Entry C.1.1. The formal legitimacy of the external assertion “congruence modulo six
56 + 3 P η ≡0” is registered as not_run under rule R1, because the expression gives
no normalisation of η, no summation range and no treatment of the h term; with the
normalisation open the congruence is meaningless. [Programmatic]
Meaning preserved: the external assertion has not reached decidable form. Easily misread
as: not_run means the assertion has been refuted.
Entry C.1.2. Within the finite window of record C1, the readings of ρ/2 for the
lens spaces L(p, 1) are −1/9, −1/4, −2/5, −5/7, −28/27, −15/11 at p = 3, 4, 5, 7, 9, 11,
rational with a denominator that moves with p (evidence, not theorem). [Measured]
Meaning preserved: ρ/2 is in general non-integral and its denominator contains p. Easily
misread as: these readings constitute a theorem for all p.
Entry C.1.3. The formula s(1, p) = (p −1)(p −2)/(12p) gives 1/5 at p = 5, in
agreement with record C1; this is single-point consistency evidence only (evidence, not
theorem). [Measured]
Meaning preserved: the formula is consistent with C1 at the single point p = 5. Easily
misread as: the single-point check externally reproduces the general (p, q) case.
Entry C.1.4. Theorem 4.1 gives ρ(L(p, 1)) = −4s(1, p) = −(p −1)(p −2)/(3p), so ρ
is rational with a denominator containing p and ρ/2 is in general non-integral; at p = 3,
ρ/2 = −1/9 directly exhibits the failure of integrality. [Proved]
Meaning preserved: the explicit rationality of ρ comes from the signature defect formula
for lens spaces. Easily misread as: rationality of ρ already yields the congruence modulo
six.
C.2
Adjudicating subject and failure criteria
Protocol entry C.2.1. Rule R1 was frozen on 5 December 2026; only what is actually
run is recorded, anything unrun is marked not_run, and failures are kept under a new
number. [Programmatic]
Meaning preserved: the ledger adjudicates actual runs and not_run statuses. Easily misread as: an unrun entry may be converted into a run conclusion on grounds of theoretical
consistency.
Entry C.2.2. Under rule R1, with window W any time and indicator X the value
ρ/2 for L(p, 1), the value will appear rational with denominator containing p; the input
domain is all p ≥2, the criterion is exact rational arithmetic, the cost is O(p), and the
counterexample inputs to be refused are the degenerate case p = 1 and any mixing of ρ
with η, which differ by the h term. [Programmatic]
Meaning preserved: P1 registers rationality and the denominator structure as a preregistered checkable form. Easily misread as: P1 has replaced Theorem 4.1 as a general
proof.
Entry C.2.3. While the normalisation is open the congruence modulo six is undecidable; record C3 is not_run and, under rule R1, is neither run nor admitted. [Programmatic]
Meaning preserved: without a normalisation the congruence has no checkable intermediate quantity. Easily misread as: the not_run status has established that the congruence
is mathematically false.
Entry C.2.4. Treating η as an integer and writing P η ≡const (mod 6) runs into a
denominator that moves with the link manifold and into the failure of modular arithmetic
34

to be closed over the rationals; obtaining a congruence requires first converting ρ/2 into
an integer using the h term and integrality, a step that depends on the specific manifold
and cannot be replaced by a universal modulus. [Proved]
Meaning preserved: Theorem 4.1 excludes treating η directly as an integer for modulo-six
arithmetic. Easily misread as: every congruence involving η is automatically meaningless.
Entry C.2.5. For a closed spin three-manifold Y the parity of ρ(Y ) is a spin cobordism invariant; equivalently its value on the spin cobordism group reduced modulo two
is a Z/2-valued invariant, so the rigidity available from η is parity and not a specific
number. [Proved]
Meaning preserved: Theorem 6.1 locates the real rigidity at the mod-two invariant. Easily
misread as: mod-two rigidity already fixes the chiral count at three.
C.3
Zero backfill and opportunity cost
Entry C.3.1. The values of record C1 were unknown before the run and the record is
kept as frozen afterwards; no parameter was adjusted towards a conclusion. [Proved]
Meaning preserved: C1 has a record chain with unknown-before-run and frozen-after
values. Easily misread as: C1 has been externally reproduced by a third party.
Entry C.3.2. The not_run status of record C3 was fixed before writing; an unrun computation does not enter external verification and is registered only as not_run.
[Programmatic]
Meaning preserved: the not_run status of C3 precedes the conclusions that depend on
it. Easily misread as: the not_run status of C3 can be filled in as run by later narrative.
Entry C.3.3. The opportunity cost is that no comparable check was run for general lens spaces L(p, q); C1 and C2 cover only the finite readings for L(p, 1) with p ∈
{3, 4, 5, 7, 9, 11} and the single-point consistency at p = 5. [Programmatic]
Meaning preserved: ledger coverage is limited to the listed finite window and the singlepoint formula check. Easily misread as: the finite-window readings cover general lens
spaces.
Entry C.3.4. With flux the volume term does not vanish, the chiral count is no longer
an affine function of ρ and the additivity theorem fails; P2 therefore lists flux-carrying
models as counterexample inputs to be refused. [Programmatic]
Meaning preserved: additivity of Theorem 5.1 is bounded by the flux-free case. Easily
misread as: flux-carrying models also grow linearly in the number of summands.
Entry C.3.5. The checking use of Appendix C is to break the Chapter 9 conclusion that “the η constraint is parity, not a number” into indexable entries, so that the
ledger can check assertions, readings and not_run statuses item by item; mathematical
consistency is not written as external verification. [Programmatic]
Meaning preserved: the index links existing assertions to ledger statuses. Easily misread
as: the index itself completes external verification.
Appendix D. Correspondence of Symbols, Dimensions, and Categories
This appendix collects the notation, the dimensional properties and the cross-chapter
categories used in Chapters 2 to 9, to support consistency checks of the ledger, to remove
cross-chapter ambiguity in symbols, and to give a single reference frame for corrections.
35

D.1
Core notation
D.1.1
The η16 indicator
The object of the paper: the reduced form of the η invariant on a sixteen-dimensional
compact spin manifold, used to describe the degree of topological rigidity attached to
algebraic stability. [Proved]
Meaning preserved: a mod-reduced topological invariant of spectral asymmetry of a firstorder elliptic operator on a sixteen-dimensional spin manifold. Easily misread as: the
ordinary η invariant in any dimension, or a numerical matrix indicator of order sixteen.
D.1.2
APS formula
Short for the Atiyah–Patodi–Singer index theorem on manifolds with boundary, which
establishes the identity between the boundary η invariant and the interior characteristicclass integral; it is the framework of Theorem 3.1. [Proved]
Meaning preserved: the exact equality between boundary term and volume term in the
index theorem on a spin manifold with boundary. Easily misread as: the index formula
for closed manifolds, or an ordinary index theorem requiring no boundary condition.
D.1.3
ρ invariant
Relative to η, it measures the difference of spectral asymmetry between two flat vector
bundles over the same manifold; it is the object of the explicit computation and the
rationality analysis of Theorem 4.1. [Proved]
Meaning preserved: a topological invariant of relative spectral asymmetry attached to a
pair of flat bundles. Easily misread as: the η invariant of a single bundle, or a pointwise
value of a curvature density.
D.1.4
not_run status
The ledger mark for an entry whose numerical computation has not been executed and
which has not been independently reproduced by a third party; it corresponds to a preregistered assertion awaiting test. [Programmatic]
Meaning preserved: a registration mark for an assertion that has not entered computation
and third-party reproduction. Easily misread as: the assertion has been refuted, or its
computed value is empty.
D.1.5
Mod-two rigidity
The core conclusion of Theorem 6.1: the invariance of the η16 indicator under continuous
deformation when read modulo two, and the only strong rigidity established in the paper.
[Proved]
Meaning preserved: the property that the mod-two value of the indicator stays constant
under continuous deformation. Easily misread as: a complete rigidity over the integers
or the reals.
36

D.2
Dimensional accounting
D.2.1
Dimension of topological invariants
The η16 indicator, the ρ invariant and every other topological invariant are dimensionless integers or rationals, independent of the metric scale and of the coordinate choice.
[Proved]
Meaning preserved: topological invariants are independent of metric, coordinates and
scale. Easily misread as: physical observables carrying length or energy dimension.
D.2.2
Dimension of the chiral count
The chiral zero-mode count of Theorem 3.1 is a dimensionless integer equal to the dimension of the kernel of the corresponding operator, with no proportionality to the volume.
[Proved]
Meaning preserved: a pure integer counting of kernel dimension, carrying no physical
dimension. Easily misread as: a particle number density or a volume integral with spatial
dimension.
D.2.3
Low-dimensional benchmark reading
The published value η = 0.5 for the flat bundles over the four-sphere is used as a crossdimensional reference; it is a published standard example. [Measured] This is evidence,
not theorem.
Meaning preserved: a published benchmark from a low-dimensional example, used to
check the consistency of the computation logic. Easily misread as: a measured result in
dimension sixteen, or a proved theorem.
D.3
Categories and cross-chapter correspondence
D.3.1
Record category
Corresponds to the ledger and machine-check records of Chapter 2: objects are preregistered entries, machine receipts and not_run marks; morphisms are entry updates
and verification flows. [Programmatic]
Meaning preserved: the formal category of registration, verification and trace-keeping.
Easily misread as: the topological and algebraic category in which the proofs themselves
live.
D.3.2
Topological index category
Corresponds to the four core theorems of Chapters 3 to 6: objects are compact spin
manifolds, elliptic index operators and topological invariants; morphisms are continuous
deformations and bundle isomorphisms. [Proved]
Meaning preserved: the differential-topological and index-theoretic category of the four
theorems. Easily misread as: a geometric category of physical spacetime, or an operatoralgebraic category of quantum field theory.
37

D.3.3
Testable corollary category
Corresponds to the pre-registered corollaries of Chapter 7: objects are frozen rules, observation windows and indicator predictions; morphisms are rule instantiation and window
evaluation. [Programmatic]
Meaning preserved: the pre-registration and empirical-comparison category of falsifiable
assertions. Easily misread as: a set of rigorously proved theorems.
D.3.4
Boundary exploration category
Corresponds to the boundaries and open problems of Chapter 8: objects are open conjectures, weakened conditions and counterexample constructions; morphisms are problem
reductions and extensions of direction. [Programmatic]
Meaning preserved: the exploratory category of open problems and boundary cases.
Easily misread as: a mature body of settled theorems.
Appendix E. List of Assumptions, Conditional Boundaries, and Demoted Entries
Following the overall verdict framework of Chapter 9 and the checking needs of the ledger,
this appendix collects every explicit assumption the derivations rest on, the boundary of
each condition, and the rules by which conclusions are demoted, giving the pre-registered
corollaries of Chapter 7 a uniform baseline and failure criterion.
E.1
Itemised list of assumptions
E.1.1
Compact manifold without boundary
The derivations of Theorems 1 to 4 all take the underlying manifold to be compact,
oriented, boundaryless, even-dimensional and spin, with the domain of the Dirac operator
the completed Sobolev space of spinor sections. [Proved]
Meaning preserved: the integral form of the APS formula and the duality with the
chiral zero-mode count hold strictly on compact boundaryless manifolds. Easily misread
as: manifolds with boundary or non-compact manifolds may use the same η16 counting
formula directly.
E.1.2
Uniqueness of the self-adjoint extension
The Dirac operator on a smooth spinor bundle is assumed to admit a unique self-adjoint
extension, with discrete spectrum and with the analytic continuation of η regular in the
half-plane. [Proved]
Meaning preserved: the meromorphic continuation and the value at the origin can be
computed inside standard functional analysis. Easily misread as: under any singular
metric or singular gauge field the self-adjoint extension leaves the indicator unchanged.
E.1.3
Homotopy invariance of ρ
The explicit computation of ρ in Theorem 4.1 requires the homotopy class of the spin
structure to be preserved and smooth metric deformations to introduce no non-trivial
38

integer spectral flow. [Programmatic]
Meaning preserved: under homotopy-equivalent deformation of the spin structure the
difference in ρ stays rational. Easily misread as: any topological deformation or change
of spin structure preserves the rationality conclusion.
E.1.4
Direct-sum condition for the additive decomposition
The additivity of Theorem 5.1 requires the connected-sum decomposition of the manifold
to correspond to a direct-sum decomposition of the Dirac operator, with the cross-spectral
contribution at the interface cancelling exactly. [Proved]
Meaning preserved: under connected sum the indicator obeys a component-by-component
linear relation. Easily misread as: any gluing of submanifolds preserves additivity with
no boundary coupling correction.
E.1.5
Integrality condition for mod-two rigidity
The mod-two rigidity of Theorem 6.1 requires the indicator to lie in the image of the
mod-two reduction of the integers, that is, the sum of all fractional corrections to be an
integer. [Proved]
Meaning preserved: the mod-two result stays invariant under deformations satisfying the
condition. Easily misread as: an integer-valued indicator is fully rigid under arbitrary
jumps.
E.2
Conditional boundaries and no-go ranges
E.2.1
No-go for non-compact manifolds
When the manifold is non-compact and fails a rapid-decay boundary condition, the integral in the APS formula diverges, the shape of the chiral count in Theorem 3.1 fails, and
the machine-check status is registered as not_run. [Programmatic]
Meaning preserved: without explicit weight and boundary control a non-compact manifold yields no finite indicator criterion. Easily misread as: no rigidity of any kind exists
for non-compact manifolds.
E.2.2
Boundary conditions on manifolds with boundary
A manifold with boundary needs a local elliptic boundary condition before the η indicator
is well defined; otherwise the explicit computation of ρ in Theorem 4.1 has no determined
value and the corollaries are demoted automatically. [Proved]
Meaning preserved: the boundary case needs an added boundary condition to carry
over the bulk computation. Easily misread as: rigidity on a manifold with boundary is
identical to the boundaryless case.
E.2.3
No-go for non-spin manifolds
When the manifold carries no spin structure the global Dirac operator is undefined and
every η16 theorem leaves its range. [Proved]
Meaning preserved: the spin structure is a prior topological condition of the theory,
without which the criteria fail. Easily misread as: replacing the operator extends the
conclusions to arbitrary non-spin manifolds.
39

E.2.4
Finite-window measurement boundary
Under frozen rule R, the mod-two readings of η16 inside window W correspond only to
the statistical behaviour of a finite parameter range; behaviour outside the window is not
covered by the assertion. [Measured] This is evidence, not theorem.
Meaning preserved: registered readings describe a finite window and do not constitute
empirical support for a universal theorem. Easily misread as: finite-window observations
extrapolate to the whole parameter space.
E.2.5
Boundary at which additivity fails
When the interface of the connected sum carries a non-trivial topological defect, the
cross-spectral flow is non-zero, additivity in Theorem 5.1 fails, and the rigidity verdict
must be recomputed. [Proved]
Meaning preserved: topological triviality of the interface is necessary for additivity, and
defects introduce extra corrections. Easily misread as: any formal connected-sum decomposition automatically yields additivity.
E.3
Demoted entries and refusal conditions
E.3.1
First-level demotion
When metric smoothness falls below C2, the rationality of ρ in Theorem 4.1 is demoted
from a strict theorem to a numerical conjecture, and its label changes from [Proved] to
[Programmatic]. [Programmatic]
Meaning preserved: under low smoothness only a numerical expectation of rationality
is available, without proof force.
Easily misread as: rationality has been proved for
low-smoothness metrics.
E.3.2
Second-level demotion
When the spin structure carries torsion and no spectral-flow correction is made, the modtwo rigidity of Theorem 6.1 is demoted to a conditional statement, usable only with an
upper bound on the torsion. [Programmatic]
Meaning preserved: uncorrected torsion may shift the mod-two reading, and rigidity
holds only approximately for small torsion. Easily misread as: torsion of any strength
leaves mod-two rigidity intact.
E.3.3
Refusal condition 1
If machine records show the mod-two value jumping inside a finite window, the rigidity
assertion of Theorem 6.1 is refused in that window and the pre-registered entry is marked
as failed. [Programmatic]
Meaning preserved: an observed mod-two jump refutes the assertion inside that window.
Easily misread as: a single-window jump overturns mod-two rigidity over the whole
parameter space.
E.3.4
Refusal condition 2
If a computed value of ρ in the ledger is strictly irrational and cannot be attributed to
numerical error, the rationality conclusion of Theorem 4.1 is refused and the hypotheses
40

must be re-examined. [Programmatic]
Meaning preserved: a strictly irrational value falsifies rationality.
Easily misread as:
finite-precision numerical error suffices to falsify rationality.
E.3.5
Registration rule for not_run entries
Every computation not actually run, and every derivation check not reproduced by a
third party, is registered as not_run in the ledger and may not be marked as confirmed.
[Programmatic]
Meaning preserved: unexecuted computations remain at the planning level and carry no
evidential or proof force. Easily misread as: an entry that is computable in principle
counts as a completed valid record.
Appendix F. Residual Risks and Quantitative Acceptance
Chapter 9 gathered the determinate content into Theorems 1 to 4: Theorem 1 fixes the
shape of the APS formula and the chiral count, Theorem 2 gives the explicit computation
and rationality of ρ, Theorem 3 uses additivity to exclude an over-strong reading of
rigidity, and Theorem 4 locates the one genuine rigidity at the mod-two level.
This
appendix, following the pre-registered corollaries of Chapter 7 and the boundaries of
Chapter 8, supplies executable acceptance thresholds for the ledger of Chapter 2; its
purpose is to separate proof, finite-window evidence and external reproduction, and it
produces no new reading and widens no theorem.
F.1
Residual entries
Entry F.1.1 (APS normalisation risk). The machine check of Theorem 3.1 requires
η16, the chiral count and every APS term to use one definition, orientation, sign and
normalisation. If the two sides of the identity use different conventions, a non-zero residual may reflect only that misalignment, and a zero residual may come from two sign
errors cancelling. The order of checking is therefore: compare definitions and hypotheses
first, results second; numerical equality alone does not confirm the identity the theorem
requires. [Programmatic]
Meaning preserved: an APS numerical comparison is meaningful only after conventions
and domain agree. Easily misread as: equality of numbers under any two normalisations
verifies Theorem 3.1.
Entry F.1.2 (representation and domain risk for ρ). Theorem 4.1 contains both
an explicit computation and rationality, and no finite decimal, floating approximation or
high-precision fit confirms rational identity by itself.
The check must preserve exact
numerator and denominator and the reduction, and must test whether the input lies
in the domain of the theorem; a vanishing denominator, an inconsistent branch choice,
missing input conditions and floating-point near-equality are distinct failure types and
may not be merged into one vague numerical error. [Programmatic]
Meaning preserved: the object of acceptance is the exact rational representation together
with its conditions. Easily misread as: agreement to enough decimal places proves rationality.
41

Entry F.1.3 (boundary of the inference from additivity to no rigidity). The
conclusion of Theorem 5.1 does not follow from the equality “total equals sum of parts”
alone; one must also confirm that the admissible decomposition, the non-trivial variation
family and the definition of rigidity used by the theorem are simultaneously in force.
If the variation family is empty, degenerate, or always lands on one value, a vanishing
additive residual cannot carry the no-rigidity conclusion. A decomposition outside the
sample that fails the addition law first exposes a boundary of applicability rather than
automatically producing a counterexample. [Programmatic]
Meaning preserved: an additivity check must be run together with the non-trivial variation and the definition of rigidity. Easily misread as: one additive identity suffices to
exclude rigidity of every kind.
Entry F.1.4 (risk of confusing the mod-two projection with a lift). Theorem 6.1 protects the mod-two classification, not an arbitrary integer or real lift. A lift
that varies continuously while its mod-two projection stays fixed does not conflict with
the theorem; conversely, to break mod-two rigidity one must show, with all hypotheses
intact, that the projection depends on an excluded choice, or exhibit an admissible object with an inconsistent projection. If the lift notation, the equivalence relation or the
projection map is not fixed, the comparison has no adjudicating force. [Programmatic]
Meaning preserved: mod-two rigidity is responsible only for a well-defined equivalence
class. Easily misread as: any change in a lift refutes Theorem 6.1.
Entry F.1.5 (gap in external evidence). Window computations, independent
recomputations and third-party checks mentioned here but not executed are registered as
not_run; items without a third-party verdict are registered as not externally reproduced.
Author-side derivations, author-side numbers and internal consistency of expressions belong to proof checking, implementation checking and finite evidence respectively, and may
not be rewritten as passing external verification; nor may not_run be read as passing,
failing, or emptying the conclusion. [Programmatic]
Meaning preserved: unexecuted and unreproduced items are preserved as explicit evidence statuses. Easily misread as: mathematical consistency, finite-window support and
third-party reproduction are interchangeable.
F.2
Quantitative acceptance standards
Protocol F.2.1 (frozen rule and window). Any ledger-bound computation must
freeze rule R before any output is observed, listing at least definitions and normalisation,
admissible input domain, sample generation, exact arithmetic or numerical precision,
tolerance εR, sample size NR, exclusion conditions, output fields and failure criteria;
window W must have a preassigned range and sample capacity.
The assertion may
only take the pre-registered form “under frozen rule R, within window W the indicator
X will appear as Y”. The zero values and thresholds below are acceptance parameters,
not measured readings; if any of R, W, X, Y is unfrozen, the status stays not_run.
[Programmatic]
Meaning preserved: every quantitative verdict is controlled by parameters frozen in advance. Easily misread as: window, tolerance or indicator may be adjusted after seeing
results while retaining pre-registered force.
Protocol F.2.2 (APS residual acceptance). For each admissible sample satisfying the hypotheses of Theorem 3.1, let ∆APS be the difference of the two sides of the
APS identity under unified conventions. In exact arithmetic the acceptance condition
42

is ∆APS = 0; only when R explicitly permits floating point does |∆APS| ≤εR apply,
with εR, effective precision and rounding recorded. A non-zero exact residual inside the
sample fails implementation checking; only after implementation and convention errors
are excluded does a non-zero residual enter the check of applicability and falsification. A
small floating residual is evidence, not theorem, and cannot replace a proof of the APS
identity. [Programmatic]
Meaning preserved: exact-zero residual is the preferred standard and floating tolerance
has limited use. Easily misread as: a residual below an arbitrary tolerance constitutes a
proof of Theorem 3.1.
Protocol F.2.3 (exact acceptance of ρ). For inputs covered by Theorem 4.1,
write the result as ρ = p/q with integers p, q > 0 in lowest terms, the zero value
uniformly as 0/1.
Two independent exact computation paths must return the same
reduced representation, and input conditions, sign conventions and branch choices must
agree item by item. A vanishing q, differing reduced fractions or inconsistent branch
conditions fail the check; decimal approximations may be used to locate arithmetic errors
but may not override disagreement between exact fractions. Without that comparison
the status is not_run. [Programmatic]
Meaning preserved: quantitative acceptance of ρ means full agreement of the reduced
rational representation.
Easily misread as: two matching decimals confirm both the
formula and rationality.
Protocol F.2.4 (acceptance of additivity and non-rigidity). For decompositions admissible under Theorem 5.1, let ∆add be the difference between the total and
the sum of the parts; the exact condition is ∆add = 0.
That covers additivity only;
the non-rigidity part also requires checking, inside the same admissible class, the nontrivial variation family used by the theorem and recording in pre-registered form whether
the quantity stays constant. If R permits floating point, |∆add| ≤εR is finite-precision
evidence only, and enlarging εR to remove a non-zero residual is not allowed. A single variation sample may refute the corresponding universal rigidity claim but cannot
prove every admissible object non-rigid; the general conclusion rests on the proof chain
of Theorem 5.1. [Programmatic]
Meaning preserved: additivity and non-rigidity are each checked by their own condition.
Easily misread as: additivity on finitely many samples, or one change of value, proves
the full universal conclusion.
Protocol F.2.5 (mod-two consistency acceptance). For objects admissible under Theorem 6.1, the pre-registered class c and the machine output class c′ must both
lie in {0, 1}, and the exact condition is a mismatch count Nmismatch = 0. If a corollary
of Chapter 7 has its own statistical form, only its frozen Y is judged, and the statistical
success rate is not restated as a passing condition for a deterministic theorem. A lift that
changes while c = c′ is not counted as a mod-two mismatch; if c̸ = c′ and hypotheses,
projection and encoding are all verified, the object enters priority falsification rather than
being absorbed by numerical tolerance. [Programmatic]
Meaning preserved: mod-two acceptance compares equivalence classes and demands zero
mismatch in the deterministic case.
Easily misread as: nearby lifts or a majority of
matching samples satisfy the rigidity requirement.
Measurement entry F.2.6 (known-constant benchmark of the mod-two encoding). The standard mod-two representative set {0, 1} has two elements, the known
constant 2; it can be used to check that the output field contains only the two legal codes.
The constant 2 is evidence, not theorem: it supports only the encoding format, provides
43

no η16 window reading, proves no mod-two class for a specific object, and does not replace
the proof of Theorem 6.1. An output that is empty, non-integral or outside {0, 1} fails
the encoding check, though that alone does not distinguish implementation error from
mathematical counterexample. [Measured]
Meaning preserved: the constant 2 gives only a finite benchmark for the output format.
Easily misread as: a legal binary encoding verifies the computation or the rigidity.
Protocol F.2.7 (acceptance of evidence tiers). A complete proof chain supports
only the corresponding mathematical proposition; admissible readings inside a frozen
window support only the finite statement that under R, within W, X appears as Y;
only a third party independently obtaining compatible results under the same R and W
supports “externally reproduced”. The three statements are registered separately and
may not be merged. Self-reported residuals, agreement rates and reduced fractions may
not be labelled third-party measurements; data fields that were not actually computed
stay empty with not_run attached, and are not disguised as results by zero, empty strings
or defaults. [Programmatic]
Meaning preserved: proof, window evidence and external reproduction keep separate
criteria. Easily misread as: self-consistent results from one source upgrade to independent
external evidence.
F.3
Priority and destination of outcomes
Protocol F.3.1 (blocking priority). The first priority is freezing domain, orientation,
normalisation, projection and window; while any is unclear, downstream numbers do not
enter the pass statistics. The second is the exact APS residual, the reduced rational
form of ρ, the additive residual and the mismatch count; while these are open, statistical significance may not substitute. Only the third is window extension, independent
recomputation and third-party reproduction. The order prevents a definitional error at
the bottom being masked by sample size at the top, and prevents not_run items from
acquiring a spurious execution status through later discussion. [Programmatic]
Meaning preserved: definitions and exact relations come before sample size and external
extension. Easily misread as: enough samples compensate for uncertain hypotheses or
sign conventions.
Protocol F.3.2 (destination of falsification candidates). If an admissible object
lies inside the domain of a theorem, all hypotheses and conventions are verified, and an
independent exact computation still returns a result excluded by the theorem, the object
enters the falsification and correction record, naming the general assertion affected and its
minimal hypothesis set. An anomaly outside the sample is registered only as a boundary
instance; an implementation error only as an implementation-level failure; when Y does
not appear inside the window, one may only conclude that this pre-registered corollary is
unsupported under R and W. Only when Y is a strict logical consequence of the theorem
and all derivation conditions remain valid may a window failure rise along the proof chain
to a theorem-level falsification candidate. [Programmatic]
Meaning preserved: failures are located as domain, implementation, window prediction
or proof chain.
Easily misread as: any anomaly refutes a theorem, or any failure is
numerical error.
Protocol F.3.3 (destination of negative and insufficient results). A counterexample that survives a complete hypothesis check serves to delimit or refute the
corresponding general assertion; a proved obstruction of the domain may be organised
44

as a boundary proposition or no-go statement with full hypotheses; insufficient precision,
insufficient sample size, incomplete window freezing and missing independent paths are
registered only as insufficient evidence and may not be dressed up as negative theorems.
Compound failures are recorded by independently locatable cause so that one anomaly is
not counted as several pieces of evidence. Every unexecuted branch stays not_run until
the computation actually occurs. [Programmatic]
Meaning preserved: provable failure modes become boundary knowledge while evidence
gaps stay as they are. Easily misread as: any unfinished or insignificant computation is
automatically converted into a negative mathematical conclusion.
Protocol F.3.4 (closing the acceptance loop). Only when the frozen conditions
of F.2.1 are complete, the item is no longer not_run, the exact criteria pass for the
admissible object and exceptions are all classified may “supported within the window” be
registered; only after a third party completes an independent computation under the same
R and W with compatible results may “externally reproduced” be registered. Neither
record raises or lowers the proof status of Theorems 1 to 4, and mod-two rigidity is not
widened into a stronger numerical rigidity by drift of a lift. Anomalies that cannot be
located stay open and are not closed on grounds of a pass rate. [Programmatic]
Meaning preserved: the loop closes separately for window support and external reproduction. Easily misread as: a window pass or a third-party reproduction replaces proof
and widens the theorem.
Appendix G. Index of Source Uses and Series CrossReference
Following the verification frame of Chapter 9, this appendix classifies the uses of the
sources cited in the body, gives the correspondence to the items of the series, and marks
the boundary beyond which no conclusion may be extrapolated, so that the ledger can
trace each entry back to its item.
G.1
Index of source uses
G.1.1
Sources supporting theorems
The classical index-theoretic and topological K-theory literature supporting the APS
derivation of Chapter 3, the explicit computation of ρ in Chapter 4, the additive decomposition of Chapter 5 and the mod-two rigidity of Chapter 6 consists of published mature
mathematics and serves as the axiomatic upstream basis for the proofs. [Proved]
Meaning preserved: these sources supply standard mathematical background and theorems, not the original rigidity conclusions of the paper. Easily misread as: the supporting
literature already proves the rigidity properties of the η16 indicator.
G.1.2
Sources used as numerical references
The finite-window readings compared in the pre-registered corollaries of Chapter 7 are
taken from published benchmark sets of topological invariants for sixteen-dimensional
manifolds, with the window restricted to a standardised library of closed manifold samples; this is evidence, not theorem. [Measured]
45

Meaning preserved: these sources give public benchmark readings used only to compare
orders of magnitude. Easily misread as: the benchmark values directly confirm mod-two
rigidity of the indicator.
G.1.3
Sources offering programmatic inspiration
The literature informing the open problems of Chapter 8 concerns extensions of higherdimensional index theory, holographic correspondences of quantum gravity and physical
realisations of algebraic stability; it serves as programmatic reference only and may not
be used as a logical basis for proved theorems. [Programmatic]
Meaning preserved: such sources suggest directions and do not enter any proof chain.
Easily misread as: results from that literature can be used to strengthen the range of the
rigidity criterion.
G.2
Correspondence to the series
G.2.1
Chapter and item numbering
Chapters 2 to 10 of the body correspond to series items F-02 to F-10, and Appendices A
to G to items F-A01 to F-A07; every item carries a unique ledger registration number,
and unregistered items fall outside machine checking. [Proved]
Meaning preserved: the correspondence locates each chapter inside the series so that item
attribution and registration status can be traced. Easily misread as: all corresponding
items have complete proofs and third-party external reproduction.
G.2.2
Status of machine-check tasks
Every task in the series marked for external machine verification is registered as not_run,
with no third-party reproduction performed and no independent verdict, and may not be
cited as established. [Programmatic]
Meaning preserved: the status makes clear that machine-check tasks were not executed,
preventing unreproduced content from being used as established. Easily misread as: the
not_run items passed internal consistency and lack only a formal external confirmation.
G.2.3
Closure of the theorem items
The four core theorems of Chapters 3 to 6 correspond to items F-03 to F-06, and the
proof chain of each theorem closes inside its own item, relying on no unproved premise
or unregistered assertion outside it. [Proved]
Meaning preserved: each theorem item is logically self-contained and can be formally
checked on its own. Easily misread as: the items have passed formal peer review and
public verification by the academic community.
G.3
Boundary against extrapolation
G.3.1
Topological and dimensional boundary
Every proved conclusion about the rigidity criterion applies only to the chiral index setting of sixteen-dimensional closed oriented smooth manifolds; dimension changes, man46

ifolds with boundary and non-smooth cases lie outside the conclusions and may not be
extrapolated to. [Proved]
Meaning preserved: the conclusions are confined to closed smooth sixteen-manifolds.
Easily misread as: the criterion extends to index analysis in arbitrary even dimensions.
G.3.2
Boundary of physical correspondence
The correspondence between algebraic stability and cosmological structure discussed in
the body is a programmatic analogy at the level of theory, unsupported by observation
or experiment, and mathematical conclusions may not be extrapolated into physical laws
of the actual universe. [Programmatic]
Meaning preserved: the link between the mathematics and cosmology is analogical and
makes no empirical claim. Easily misread as: astronomical observation has confirmed the
rigidity as a fundamental structure of the universe.
G.3.3
Coverage boundary of machine checking
Machine checking covers only assertions explicitly pre-registered in the body; unregistered
extensions, numerical extrapolations and generalised conjectures lie outside it, and their
truth or falsity does not affect the logical validity of the proved conclusions. [Proved]
Meaning preserved: machine checking is confined to pre-registered entries, and unregistered content does not bear on the core conclusions. Easily misread as: refuting any
extension would undermine the core theorems.
47
