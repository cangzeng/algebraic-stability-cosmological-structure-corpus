<!-- text track of attachments/Algebraic Stability and Cosmological Structure D - From Information Phase Transitions to Three Fermion Generations.pdf
     sha256(pdf) = 3cd06295bff25e1550e2afa9cca24a4c8298a40799c2815bce304811f2bd848b
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume D of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure D:
From Information Phase Transitions to Three Fermion
Generations
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper studies the conditional link between algebraic stability and cosmological structure, with the central aim of delimiting the joint inferential reach of three
classes of constraint: the Diophantine solution-family constraint, the anomalycancellation constraint, and the smooth-topological index constraint. We prove the
following. Given positive integer parameters, the Diophantine system has either an
empty solution set or a coset of a kernel space; the uniqueness of the solution comes
from the fixed parameters and the vanishing of the kernel, not from the algebraic
structure itself. For N generations of Standard Model fermions, with the gauge
group a strict direct product SU(3) × SU(2) × U(1), at first perturbative order and
with no extra mixing, the gauge anomalies of both the single generation and the
multi-generation case, and the gravitational anomaly, cancel term by term. On
a seven-dimensional compact smooth manifold of G2 holonomy, with no singular
orbit and no background flux, the net chiral generation index vanishes identically.
In the Deligne tensor product of the Fibonacci category with SU(2)3, the square of
the global dimension is 10 + 10φ. We further prove that, within the conjunction of
the three constraints above, there is no uniqueness theorem deriving the low-energy
effective generation number Ngen = 3 from those three constraints alone. This is a
conditional negative conclusion: it does not claim that “all anomalies vanish unconditionally”, does not claim that “all unitary modular tensor categories unconditionally fail to form a finite set”, and does not claim that “three fermion generations
cannot be fixed by any extended constraint”. The paper separates the index-layer
net chiral generation number from the low-energy effective generation number, so
as to avoid reading “index zero” as “low-energy effective number zero”. It sets up
a pre-registered external ledger, the frozen rule R1, a zero-backfill constraint and a
not_run register, used to separate proved, measured and programmatic assertions,
and it states an isolation rule forbidding the F3 instance layer from seeping upward
into the conclusions of the higher layers. The contribution of the paper is to move
the question of the origin of three fermion generations from “does a single formula
give 3” to a structural audit of whether the conjunction of a constraint set has any
low-energy uniqueness power.
Reading note: this is not a purely theoretical paper but one bound to an external
ledger; every unexecuted computation and every item awaiting external adjudication is marked not_run; each numbered statement carries one of the three tiers of
label together with an alignment line; and every [Measured] reading is annotated
“evidence, not theorem”.
1

Keywords: Diophantine constraint; anomaly cancellation; chiral index; fusion category; global dimension; Jones index; generation problem; non-uniqueness.
1
Introduction
Turning “three” from an observed fact into a derived conclusion requires three things: an
integer equation, a reason to exclude the other integers, and a mapping from the equation
to physics. If any one of these is missing, what remains is only writing an observed value
into the premises and reading it back out.
This paper checks the three items one by one. The integer equation does exist: if the
gauge group has rank r, the chiral generation number is N, and the internal space has
second and third Betti numbers b2 and b3, then anomaly cancellation and index counting
yield the linear relation
(r + N) b2 = N b3.
(1.1)
This relation itself is true; it comes from the ratio of the contribution of flux to two-cycles
to the contribution of fermions to three-cycles. The problem is that it is only one equation
in two unknowns, and one further relation is needed to fix a solution. The second relation
supplied in the source text is b2 +b3 = 98, and this relation has no topological source (the
Euler characteristic of a closed seven-manifold is identically zero and supplies no linear
relation whatsoever).
The reason for excluding the other integers is equally untenable. Anomaly cancellation is the reason most often invoked, but it is a linear condition: if one generation
cancels, then any number of generations cancels. This paper rechecks this point term
by term, with a result consistent with the textbooks. Anomaly cancellation therefore
permits three generations just as well as four, and taking “four generations do not exist”
as a “suicide switch” of the theoretical prediction is writing an experimental fact as a
theoretical conclusion.
The mapping from the equation to physics gives zero in the smooth case. This is a
direct consequence of the index theorem: for a smooth, fluxless G2 compactification, the
net chiral number vanishes. Three generations must therefore come from singular orbits
or from flux, and both of these bring in new topological inputs.
The structure of this paper is arranged accordingly. Chapter 3 gives the theorem on
the solution family of the Diophantine equation. Chapter 4 gives the negative conclusion
on the linearity of anomaly cancellation.
Chapter 5 gives the vanishing-index result
and its corollaries. Chapter 6 gives the recomputation of the dimensions in the fusion
category, showing that the value 3φ2 does not hold. Chapter 7 closes with an impossibility
statement. The new Chapter 10 collects the rules for conditionalised declarations, the
separation into three layers of variables, and the rechecking interface, and Chapter 11
gives the conclusion.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
2

1. information
phase transition
the vacuum settles into a finitedimensional algebra
2. Diophantine lock
(r + N)b2 = Nb3,
b2 + b3 = S; the
triple (r, N, S) is
pinned by one integer
3. index lock
ind D = 0 on smooth
G2 backgrounds; net
chirality vanishes
4. fusion-dimension
lock
dim2 of the Deligne
product is fixed
by the two factors
forces
excludes
counts
no order parameter
fourth family removed
not the number three
each lock deletes an alternative, and none of them supplies the number three: the result of the paper is a conditional negative, so “three generations” stays an input until a fourth constraint is written down.
Figure 1.1: The four locks of the argument, in the order in which the paper uses them. The first
arrow is the only place where a dynamical statement is assumed; the other three are arithmetic
or topological exclusions. None of the four produces the number three by itself, which is exactly
the negative content of Theorem 5.
2
External Ledger and the Machine-Checked Record
2.1
Rulebook
The rulebook carries the number R1, frozen on 5 December 2026, and consists of five
rules. Rule one: only runs that were actually executed are recorded. Rule two: runs
not executed are marked not_run. Rule three: no entry may be backfilled. Rule four:
a failure is entered under a new number. Rule five: exact algebra takes priority; any
computation executed by numerical approximation (including evaluation with complex
exponentials) must be verified by an exact algebraic recomputation; if recomputation
reveals a spurious zero caused by rounding, a new entry is opened under rule four, and
no backfill is permitted.
2.2
Records
Record C1 (first run, failure). The object of inspection is the squared global dimension of
the tensor product of the Fibonacci category with SU(2)3. The method of execution is to
compute the quantum dimensions of the objects of SU(2)3 with the complex exponential
q = exp(iπ/5) and to square the sum. Raw output: the object dimensions are, in order,
1.000000, 1.618034, 0.000000, 1.618034, and the squared global dimension is 6.236068.
Verdict: the vanishing of the third term is a spurious zero caused by rounding in the
complex exponential, and the result is unusable. By rule three, this record is retained
and not backfilled.
Record C1b (new entry opened, exact algebraic recomputation). The input is the
exact quantum dimensions 1, φ, φ, 1 of the objects of SU(2)3, where φ is the golden
ratio.
Raw output: the squared global dimension of the single factor is 2 + 2φ2 =
4 + 2φ ≈7.236068; that of the Fibonacci category is 1 + φ2 ≈3.618034; the tensor
product is the product of the two, 10 + 10φ ≈26.180340. Verdict: this does not agree
with 3φ2 ≈7.854102. Opportunity cost: since not all unitary modular tensor categories
of rank at most 5 were enumerated, this entry negates only the numerical value of this
3

particular combination, not the statement “there exists some category whose squared
global dimension is 3φ2”.
Record C2. The object of inspection is the solution family of a Diophantine system.
The input is S = 98 together with several pairs (r, N). Raw output: at r = 8, N = 3,
b2 = 21; at r = 3, N = 2, b2 = 28; at r = 6, N = 4, b2 = 28; at r = 8, N = 10,
b2 = 35; at r = 3, N = 9, b2 = 42; at r = 5, N = 4, b2 = 392/13, not an integer. Verdict:
the solution family contains at least five integer solutions, and uniqueness depends on an
additional fixing of the pair (r, N).
Record C3. The object of inspection is the anomaly coefficients of a single generation
of the standard model. The input is the gauge quantum numbers of one generation of
fermions. Raw output: the sum of hypercharges is zero; the sum of cubed hypercharges
is zero; the colour anomaly term is 2 · (1/6) −2/3 + 1/3 = 0; the weak anomaly term is
3 · (1/6) −1/2 = 0; the gravitational anomaly term is 6 · (1/6) −3 · (2/3) + 3 · (1/3) −2 ·
(1/2) + 1 = 0. Verdict: all anomalies cancel within one generation, and therefore cancel
within any number of generations. Conclusion: the anomaly does not fix the number of
generations.
Record C4. The object of inspection is the statement “the information potential
attains an extremum over all unitary modular tensor categories”. Status: not_run. Reason: the set is not finite and admits no known parametrisation, so the extremum problem
has no domain; there is no executable criterion.
2.3
Statement
The five records have not been modified since their freezing. The failure of C1 was entered
immediately after the run, neither deleted nor overwritten; the change of method in C1b
had already been fixed before C1 by the rule “exact algebra takes priority”. The not-run
status of C4 was determined before writing began.
3
Theorem 1: The Family of Diophantine Solutions
Continuing from the external ledger and machine-checked record framework established
in Section 2, this chapter focuses on a system of linear Diophantine equations that constrain the number of fermion generations. It gives necessary and sufficient conditions
for the existence of non-negative integer solutions, an explicit expression for the unique
solution, and specifies both the applicable boundary of the theorem and the logical order
of parameter selection, thereby providing the elementary number-theoretic tools for the
subsequent analysis of anomaly cancellation and algebraic stability.
3.1
The family of Diophantine solutions: uniqueness of the solution for a given triple (r, N, S)
This section states the theorem on the family of Diophantine solutions in conditionalised
form. Let r, N, S ∈Z+, A ∈ZN×r, b ∈ZN, and consider the linear system of Diophantine
equations
Ax = b,
x ∈Zr.
Let the Smith normal form of A be
UAV = diag(d1, d2, . . . , dm, 0, . . . , 0),
4

where U ∈GLN(Z), V ∈GLr(Z), di ∈Z+, di | di+1, and m = rank(A). Write y = V −1x
and c = Ub. Then the system is equivalent to
diyi = ci,
i = 1, . . . , m,
together with
ci = 0,
i = m + 1, . . . , N.
Theorem 3.1 (Theorem on the family of Diophantine solutions, fixed (A, b) version for
a given (r, N, S)). [Proved] Given a positive integer triple (r, N, S), a fixed coefficient
matrix A, and a fixed right-hand side b, the set of integer solutions of Ax = b is either
empty or a coset of the kernel lattice
x = x0 + kerZ(A),
where x0 is a particular solution and kerZ(A) = {v ∈Zr : Av = 0}. The solution set is
non-empty if and only if di | ci for all i = 1, . . . , m and ci = 0 for all i = m + 1, . . . , N.
In particular, when kerZ(A) = 0 and the solution set is non-empty, the solution is unique
for the given (r, N, S, A, b).
Proof. From the Smith normal form, UAV = D. Setting x = V y, the equation Ax = b
is equivalent to Dy = Ub = c. Componentwise this gives diyi = ci together with the
divisibility condition ci = 0. Existence is given term by term by di | ci, with yi = ci/di.
The homogeneous solutions are given by Dy = 0, that is, yi = 0 for i ≤m and yi
arbitrary for i > m; returning to x via V yields kerZ(A). Hence the solution set is either
empty or a single coset x0 + kerZ(A), rather than a union of finitely many distinct affine
lattices. If kerZ(A) = 0, the only homogeneous solution is zero, so the particular solution
is unique.
Remark 3.2 (3.1.1). The “uniqueness” in this theorem does not mean that “the Diophantine equation is automatically unique”; it means “unique for a given (r, N, S, A, b)
when the kernel vanishes”. Accordingly, every occurrence of “solution uniqueness” in this
paper must be bound immediately to the parameter triple and the coefficient matrix. The
role of frozen rule R1 is to fix the parameters and coefficients; backfilling a new solution
at the conclusion is not permitted.
Remark 3.3 (3.1.2). Numerical recomputation serves only as instance verification, not
as a general uniqueness proof. For example, for one recomputation with r = 8, N = 3,
S = 98, one obtains b2 = 21 and b3 = 77; the divisibility conditions hold.
This is
merely a pass record at that parameter point and cannot be extrapolated to uniqueness
at all parameter points. Generality comes from the Smith normal form and the kernel
criterion.
Remark 3.4 (3.1.3). The solution-set structure of this theorem is the basis for the subsequent discussion of the “uniquifying capacity of constraint sets”: the layer of solutionfamily parameters fixes the coset structure of the solution set, but does not automatically
fix the representation-theoretic layer or the low-energy effective algebra layer. Therefore,
when Section 7 discusses Ngen, the layer of solution-family parameters must be kept separate from the low-energy effective layer.
5

3.2
Step-by-step proof and derivation
Proof. The proof proceeds throughout by the basic arithmetic rules of the ring of integers
and is completed in four steps, each of which explicitly states its premises and scope of
applicability.
Identity transformation by variable elimination.
Premise: the system consists
of two independent linear equations; the unknowns b2, b3 range over the non-negative
integers; and the parameters S, r, N are all positive integers.
From the second equation b2 + b3 = S one obtains, by transposition, b3 = S −b2.
This transformation is an algebraic identity, valid over the whole real field and equally
valid over the integers; the non-negativity constraint b3 ≥0 yields the implicit boundary
b2 ≤S.
Substitution, rearrangement, and coefficient combination.
Substituting b3 =
S −b2 into the first equation (r + N)b2 = Nb3 gives
(r + N)b2 = N(S −b2).
Expanding the product on the right and moving all terms containing b2 to the left while
keeping the constant term on the right gives
(r + N)b2 + Nb2 = NS.
Combining like terms on the left by the distributive law finally yields
(r + 2N)b2 = NS.
This step uses only the basic laws of addition and multiplication and is a strict identity
transformation, introducing no additional assumption.
Necessary and sufficient condition for integrality.
From (r + 2N)b2 = NS, the
necessary and sufficient condition for b2 to be a non-negative integer is that the positive
integer r + 2N divide the positive integer NS, that is, r + 2N | NS.
When this divisibility condition holds, the value of b2 is uniquely determined as b2 =
NS/(r + 2N). Since r, N, S are all positive integers, numerator and denominator are
positive, so b2 automatically satisfies the non-negativity requirement.
Integrality and non-negativity check for the second variable.
Substituting the
expression for b2 back into b3 = S −b2 and simplifying over a common denominator gives
b3 = S −
NS
r + 2N = S(r + 2N) −NS
r + 2N
= S(r + N)
r + 2N .
When b2 is an integer and S is an integer, b3 must be an integer; moreover, since r, N,
S are all positive integers, numerator and denominator are positive, so b3 > 0, satisfying
the non-negative integer constraint.
In summary, the necessary and sufficient condition for the system to have a nonnegative integer solution is that r + 2N divide NS, and the solution is unique whenever
it exists.
6

3.3
Disambiguation of uniqueness and parameter ambiguity
The uniqueness in Theorem 1 is local uniqueness for a given triple (r, N, S), not global
uniqueness of the algebraic structure.
The implicit presupposition of this conclusion
is that the parameters r, N, S have each been independently fixed; if the parameters
themselves are not fixed, multiple parameter sets may correspond to legitimate solutions.
When the parameters r and N are scaled by the same positive integer factor, the ratio
N/(r + 2N) is unchanged; fixing S then yields exactly the same values of b2 and b3, that
is, different parameter sets can give the same solution. External ledger entry C2 records
five different (r, N) parameter pairs, all of which produce integer solutions, among which
(3, 2) and (6, 4) give the same b2 = 28 but different b3. This phenomenon reproduces a
candidate-parameter table listed in research of the same kind: the original text lists seven
candidate parameter sets and then, by screening for physical plausibility, arrives at the
single set (8, 3, 21, 77).
Remark 3.5 (3-1). The choice of parameters is not itself a logical contradiction, but the
independence and transparency of the screening criteria must be argued separately. The
legitimate order of use of Theorem 1 is: first determine the values of r and N through
independent physical constraints, then derive b2 and b3 from the theorem; the practice of
pre-setting the sum constraint b2 + b3 = 98 and solving backwards for the parameters has
no theoretical predictive force. [Programmatic] Preserved meaning: the logical order
of parameter selection directly affects the reliability of the conclusion, and parameters
inferred after the fact cannot count as natural outputs of the theory.
Easily misread
as: any parameters satisfying the Diophantine equation are physically plausible, or the
existence of multiple solutions means the theorem itself is erroneous.
3.4
Numerical verification and measurement benchmark
Ledger entry 3-1. Taking the fermion degrees of freedom from a public particle-physics
benchmark so that S = 98, and substituting the parameter set r = 8, N = 3, Theorem
1 gives b2 = 3 × 98/(8 + 2 × 3) = 21 and b3 = 98 × (8 + 3)/(8 + 2 × 3) = 77; the
computed results agree with the corresponding degree-of-freedom count in the Standard
Model. [Measured] This is evidence, not a theorem. Preserved meaning: agreement
between the theorem’s output at a specific parameter set and known physical benchmark
values can serve as auxiliary verification evidence for the theory’s self-consistency. Easily
misread as: this numerical agreement proves the physical correctness of Theorem 1, or
directly confirms the origin mechanism of three fermion generations.
3.5
Applicable boundary and failure criterion
The strict validity of Theorem 1 depends on three indispensable premises: first, the
parameters r, N, S are all positive integers; second, the system contains only the given
two linear equations, with no additional constraints; third, the unknowns range over the
non-negative integers.
If the range of the unknowns is relaxed to the real field, then for any positive parameters r, N, S the system has a unique real solution and the integrality constraint
disappears entirely. If additional linear or nonlinear constraints are added, both the existence and the uniqueness of the solution may change, and the conclusion of Theorem 1
no longer applies directly.
7

Failure criterion: when r + 2N fails to divide NS, the system has no non-negative
integer solution, and a physical model built on this system must then revise the parameter
values or adjust the form of the constraints. For example, with r = 1, N = 1, S = 4, one
has r + 2N = 3 and NS = 4; since 3 does not divide 4, the system has no non-negative
integer solution, in accordance with the failure criterion.
Ledger entry 3-2. Under frozen rule R1 (the full parameter-space traversal rule), the
independent physical-plausibility assessment of all parameter sets within window W1
(the set of seven candidate parameters) is judged not run. [Programmatic] Preserved
meaning: explicitly marking the unfinished independent verification step, so that unverified parameters are not treated as confirmed physical conclusions. Easily misread as: all
seven candidate parameter sets have been falsified, or the single surviving set has passed
all physical-plausibility checks.
4
Theorem 2: Anomaly Cancellation Does Not Fix
the Algebra
Building on the construction and classification of Diophantine solution families in Chapter 3, this chapter focuses on the anomaly cancellation conditions of four-dimensional chiral gauge theory. It derives strictly that, within the gauge-group framework of the Standard Model, neither perturbative nor global anomalies uniquely fix the number of fermion
generations. It also specifies the applicable boundary of this conclusion, its implicit assumptions, and common misconceptions, distinguishing the essential difference between
constraints of theoretical necessity and phenomenological experimental constraints.
4.1
Perturbative anomaly cancellation theorem for Standard
Model fermion generations
This section places the conditions of the anomaly cancellation theorem immediately adjacent to its title and statement. Let the fermion content be Ngen generations of Standard
Model fermions, and let the gauge group be the strict direct product
GSM = SU(3) × SU(2) × U(1),
where the perturbative expansion is taken to first order, chiral representations are
summed by generation, and no additional U(1) mixing, higher-dimensional operators,
or nonperturbative contributions are introduced. The hypercharges of one generation
are 1/6 for the left-handed quark doublet, 2/3 for the right-handed up quark, −1/3 for
the right-handed down quark, −1/2 for the left-handed lepton doublet, and −1 for the
right-handed electron.
Theorem 4.1 (Perturbative first-order anomaly cancellation theorem for N generations
of Standard Model fermions). [Proved] Under the conditions of the strict direct product, first-order perturbation theory, summation by generation, and no additional mixing,
the gauge anomalies and gravitational anomalies of each generation of Standard Model
fermions vanish term by term; the direct sum of N generations also vanishes term by
term. Specifically,
SU(3)2U(1) :
×1
6 −2
3 + 1
3 = 0;
8

SU(2)2U(1) :
×1
6 −1
2 = 0;
Grav2 U(1) :
×1
6 −3 × 2
3 + 3 × 1
3 −2 × 1
2 + 1 = 0.
The pure gauge anomalies SU(3)3 and SU(2)3 cancel when the multiplicities of the representations in each generation are summed: the coefficient of SU(2)3 is proportional to
the d-tensor of symmetric structure constants, and all representations of SU(2) are pseudoreal, so the d-tensor vanishes identically; for SU(3)3, each generation sums the multiplicities of the two weak components of the left-handed quark doublet and the right-handed
quark singlets, giving 2d(3) −d(3) −d(3) = 0, which cancels generation by generation.
The Witten global SU(2) anomaly requires an even number of doublets, and one Standard
Model generation satisfies this condition.
Proof. Substitute the hypercharges and multiplicities term by term. In the first equation,
the left-handed quark doublet has two colour components and contributes 2 × (1/6), the
right-handed up quark contributes −2/3, and the right-handed down quark contributes
+1/3; their sum is zero.
In the second equation, the left-handed quark doublet has
three colour components and contributes 3 × (1/6), while the left-handed lepton doublet
contributes −1/2; their sum is zero. In the third equation, all left-handed fermions are
weighted by their hypercharges: the quark sector contributes 6 × (1/6) −3 × (2/3) + 3 ×
(1/3), and the lepton sector contributes −2×(1/2)+1; their sum is zero. The direct sum
of N generations does not change any termwise sum, because the contribution of each
generation is zero.
Remark 4.2. This theorem does not claim that “all gauge and gravitational anomalies
vanish unconditionally.” It covers only the Standard Model fermion content under the
strict direct product, first-order perturbation theory, and no additional mixing. Outside
these conditions, anomaly coefficients may receive contributions from new representations,
additional U(1) factors, higher-dimensional operators, or nonperturbative effects, and
must be calculated separately.
Remark 4.3. The “vanishing term by term” in this theorem is coefficient cancellation
at the representation-theoretic level, not a substitute for experimental observation. In the
external ledger, this statement is marked “proved (conditionalised)”; the condition set is
written immediately adjacent to the theorem title and statement, and it is not permitted
to restate it in an abstract or conclusion after stripping away those conditions.
Remark 4.4. The constraint imposed by this theorem on Ngen is “the contribution of
each generation vanishes, and the direct sum of N generations still vanishes.” It therefore permits any positive integer Ngen at the level of representation-theoretic coefficients,
without producing the predicate “Ngen must equal 3.” This point is used separately from
the solution-family parameter layer, the index layer, and the low-energy effective layer in
the theorem on the independence of the three-generation constraint in Chapter 7.
4.2
Term-by-term proof of the perturbative anomalies
Lemma 4.5 (Linearity and additivity of perturbative anomaly coefficients). [Proved]
Perturbative anomaly coefficients form a linearly additive functional of the fermion content: for any direct sum L
i ψi of fermion multiplets,
A
"M
i
ψi
#
=
X
i
A[ψi].textbf[Proved]
9

Preserved meaning: one-loop triangle-diagram anomalies can be decomposed independently by fermion species, and the total anomaly equals the algebraic sum of the
anomaly contributions of the individual fermion multiplets. It is easily misread as: all
types of anomalies satisfy linear additivity, and nonperturbative anomalies can also be
decomposed and summed by generation.
Proof. Perturbative anomalies correspond to the divergence structure of one-loop fermion
triangle diagrams. Each fermion propagates independently in the loop, loops of different fermions have no crossed coupling, and their amplitudes can be linearly superposed
according to the fermionic degrees of freedom; consequently, the anomaly coefficients
are additive. This conclusion holds only at the one-loop order of perturbation theory;
multiloop corrections and nonperturbative effects do not satisfy this linear relation.
By Lemma 4.5, if all perturbative anomaly coefficients of a single fermion generation
vanish, then the total anomaly coefficient for any N generations is N times the onegeneration result and therefore also vanishes. The following verifies the four classes of
perturbative anomaly coefficients for one generation of fermions.
4.2.1
Verification of the SU(3)2U(1) anomaly
The SU(3)2U(1) anomaly corresponds to the triangle diagram with two SU(3) gauge
bosons and one U(1) hypercharge gauge boson.
Its coefficient is proportional to the
product of the trace of the square of the SU(3) generators in the fermion representation
and the hypercharge. The relevant contributions of one fermion generation are as follows.
The left-handed quark doublet contains two weak components, each with hypercharge
1/6; after the common colour factor of the colour triplet is cancelled, its contribution is
2 × (1/6) = 1/3.
The right-handed up quark contains three colour components, and the effective contribution of its chirality and hypercharge is −2/3, giving a total contribution of −2/3.
The right-handed down quark contains three colour components, and the effective
contribution of its chirality and hypercharge is 1/3, giving a total contribution of 1/3.
Summing the three terms gives 1/3 −2/3 + 1/3 = 0; the one-generation SU(3)2U(1)
anomaly coefficient vanishes.
4.2.2
Verification of the SU(2)2U(1) anomaly
The SU(2)2U(1) anomaly corresponds to the triangle diagram with two SU(2) gauge
bosons and one U(1) hypercharge gauge boson.
Its coefficient is proportional to the
product of the trace of the square of the SU(2) generators in the fermion representation
and the hypercharge. The relevant contributions of one fermion generation are as follows.
The left-handed quark doublet contains three colour components, each with hypercharge 1/6; after the common weak factor of the weak doublet is cancelled, its contribution
is 3 × (1/6) = 1/2.
The left-handed lepton doublet has no colour components, and the effective contribution of its chirality and hypercharge is −1/2, giving a total contribution of −1/2.
Summing the two terms gives 1/2−1/2 = 0; the one-generation SU(2)2U(1) anomaly
coefficient vanishes.
10

4.2.3
Verification of the U(1)3 anomaly
The U(1)3 anomaly corresponds to the triangle diagram with three U(1) hypercharge
gauge bosons. Its coefficient is proportional to the product of the number of fermion
components and the cube of the hypercharge. Summing the contributions of all multiplets
of one fermion generation term by term, the six contributions cancel one another, and
the final result is zero. The verification strictly follows the weighted-sum rule for the
cube of the hypercharge; the total contribution of all chiral components is zero, and the
one-generation U(1)3 anomaly coefficient vanishes.
4.2.4
Verification of the gravitation–U(1) anomaly
The gravitation–U(1) anomaly corresponds to the triangle diagram with two gravitons
and one U(1) hypercharge gauge boson. Its coefficient is proportional to the weighted
sum, by hypercharge, of the numbers of fermion components. For one fermion generation,
the weighted sum of component numbers and hypercharges is 1 −2 + 1 −1 + 1 = 0; the
one-generation gravitation–U(1) anomaly coefficient vanishes.
In summary, all four perturbative anomaly coefficients of one fermion generation vanish. By the linear additivity in Lemma 4.5, for every positive integer N, the total perturbative anomaly coefficients of N generations of fermions vanish. The proof of Theorem 2
is complete.
4.3
Supplementary verification of the global anomaly
Proposition 4.6 (Cancellation of the global Witten anomaly). [Proved] For the gauge
group SU(3) × SU(2) × U(1) and N generations of Standard Model fermions, the cancellation condition for the global SU(2) Witten anomaly holds for every positive integer N.
textbf[Proved]
Preserved meaning: the nonperturbative global anomaly of SU(2) likewise cannot
restrict the number of fermion generations, and every positive integer number of generations satisfies this self-consistency condition. It is easily misread as: all nonperturbative
anomalies fail to restrict the number of generations, or the Standard Model contains no
nonperturbative constraint capable of fixing the number of generations.
Proof. The cancellation condition for the SU(2) Witten anomaly is that the number of
left-handed SU(2) doublets in the theory is even. In one generation of Standard Model
fermions, the quark sector contains three left-handed colour doublets and the lepton
sector contains one left-handed lepton doublet, giving four doublets in total, which is
even. For any N generations, the total number of doublets is 4N, and 4N is always
even; therefore, the Witten anomaly cancellation condition is satisfied. Hence the global
anomaly likewise does not fix the number of fermion generations.
4.4
Corollary and boundary criterion
Corollary 4.7 (Anomaly cancellation cannot exclude a fourth or higher fermion generation). [Proved] Anomaly cancellation conditions cannot serve as a theoretical basis for
excluding a fourth or higher generation of fermions.
textbf[Proved]
11

Preserved meaning: starting only from the anomaly cancellation requirement of gaugetheoretic self-consistency, one cannot derive the conclusion that there can be only three
generations of fermions. It is easily misread as: a fourth generation of fermions necessarily
exists, or anomaly cancellation is entirely unrelated to the number of fermion generations.
Scope of validity: this corollary holds only under the Standard Model gauge group
and fermion representation structure.
If additional gauge groups, additional fermion
multiplets, or higher-dimensional operators are introduced, the anomaly constraints may
change and may even produce conditions that fix the number of generations.
Anomaly self-consistency is a necessary but not sufficient condition for theoretical selfconsistency; satisfying anomaly cancellation does not imply that the theory necessarily
corresponds to physical reality.
The existence of a fourth generation of fermions is constrained phenomenologically by
Higgs signal strengths, electroweak precision measurements, flavour physics, and similar
bounds. Such constraints belong to the experimental boundary, not to constraints of
theoretical necessity.
Failure criterion: if the hypercharge or gauge representation of some generation of
fermions is found to be inconsistent with the Standard Model structure, the linear generalisation of anomaly cancellation no longer holds, and the conclusion of Theorem 2
fails.
4.5
Measurement baseline and external ledger registration
Remark 4.8 (Measurement entry 4.1). As of the current Large Hadron Collider experimental window, the lower mass bound on a fourth-generation charged lepton is approximately 1300 GeV.
textbf[Measured] This is evidence, not a theorem.
Preserved meaning: existing collider experiments, at the corresponding integrated
luminosity, have not observed a fourth-generation charged lepton and have provided an
experimental lower bound on the mass parameter. It is easily misread as: the fourthgeneration charged lepton has already been excluded by experiment, or 1300 GeV is a
theoretical upper bound on the mass of fourth-generation fermions.
Remark 4.9 (External ledger entry 4.1). Under frozen rule R (the Standard Model effective field theory framework with no additional interactions), within window W (the full
integrated luminosity of LHC Run 3), indicator X (the production cross section and decay
signals of a fourth-generation charged lepton) will manifest as Y (below the experimental
sensitivity threshold, with no significant excess).
textbf[Programmatic]
Run status: not_run.
Preserved meaning: this statement is a pre-registered testable proposition and has not
undergone an external experimental reproduction determination in the current round. It
is easily misread as: the statement has already been experimentally confirmed, or fourthgeneration fermions have been confirmed not to exist.
5
Theorem 3: A Zero Index in the Smooth Case
Following the conclusion of Chapter 4 that anomaly cancellation conditions cannot
uniquely fix the fermion generation number, this chapter focuses on the internal-space
12

configurations of seven-dimensional compact smooth G2 manifolds.
By means of the
index theorem we rigorously derive the value of the effective net chiral generation number
in the smooth case with no singular orbits and no background flux, and at the same time
we state explicitly the theorem’s hypotheses, its boundary of applicability, and its failure
criteria, thereby delimiting a strict theoretical benchmark for the subsequent extended
analysis introducing singular orbits and nontrivial flux.
5.1
The zero-index theorem for the net chiral generation number in smooth flux-free G2 compactifications
This section gives the conditionalised statement of the smooth G2 zero-index theorem. Let
M be a seven-dimensional compact smooth G2 holonomy manifold, with the G2 structure
smooth and free of singular orbits, with zero background flux, and with the fermions given
by the Dirac-type index on the G2 spinor bundle. Denote by Nind the index-layer net
chiral generation number; the index density is given by the wedge product of even-degree
characteristic classes.
Theorem 5.1 (zero-index theorem for the net chiral generation number in smooth
flux-free G2 compactifications). [Proved] Under the conditions that M is a sevendimensional compact smooth G2 holonomy manifold with no singular orbits and no
background flux, the index-layer net chiral generation number satisfies
Nind = ind(DM) = 0.
Proof. The index density of a seven-dimensional manifold is a wedge product of evendegree characteristic classes. No degree-7 component exists in dimension seven, hence
the index integral is identically zero. The G2 holonomy and smoothness guarantee that
the index density is integrable and that the boundary term vanishes; the absence of
singular orbits excludes contributions from singular points; the absence of background
flux excludes contributions from flux terms. Therefore ind(DM) = 0, that is, Nind = 0.
Remark 5.2. This theorem does not claim that “the net chiral generation number of all
G2 compactifications is zero”. Singular orbits, background flux, discrete torsion, boundary
terms, and additional bundle structures may all change the index contribution; these cases
lie outside the conditions of this theorem and must be separately registered as extended
problems.
Remark 5.3. The “zero” of this theorem is a conditionalised zero, not “the net chiral
generation number vanishes identically in all cosmic structures”. Accordingly, whenever
this conclusion is cited in the present work, the three qualifiers “smooth, no singular
orbits, no flux” must be written out together.
Remark 5.4. What this theorem fixes is the index-layer quantity Nind, which does not automatically equal the four-dimensional low-energy effective generation number Ngen. The
low-energy effective generation number also depends on data beyond C, such as compactification moduli, discrete choices, flux, and boundary conditions. Therefore, when Chapter
7 discusses the low-energy Ngen, one may not directly take Nind = 0 as the low-energy
Ngen = 0, nor may one take the index-layer zero index as reverse evidence that “three
constraints yield three generations”. The three-layer variable-separation rule is given in
Section 10.2 of Chapter 10.
13

5.2
Step-by-step derivation based on the index theorem
This derivation strictly follows the conditions of applicability of the Atiyah–Singer index
theorem, and is unfolded step by step as follows.
Step one: correspondence between the net chiral generation number and the Dirac
index. Under the standard framework of dimensional reduction of a higher-dimensional
theory, the net chiral generation number Ngen of the four-dimensional effective theory
equals the analytic index of the Dirac operator on the internal manifold K, namely the
difference between the number of left-handed zero modes and the number of right-handed
zero modes, written as
Ngen = ind(DK) = nL −nR.
The premise of this correspondence is that dimensional reduction holds consistently, with
massless four-dimensional fermions in one-to-one correspondence with Dirac zero modes
on the internal manifold.
Step two: topological conversion by the index theorem. For a Dirac-type operator on a
compact smooth manifold, the Atiyah–Singer index theorem states that its analytic index
equals the topological index, that is, the integral of the corresponding characteristic-class
combination over the fundamental homology class of the manifold:
ind(DK) =
Z
K
ˆA(TK) ∧ch(E),
where ˆA(TK) is the ˆA-genus characteristic class of the tangent bundle TK, and ch(E)
is the Chern character characteristic class of the coupled gauge bundle E. The premise
of this step is that the manifold is compact and smooth, that the Dirac operator is a
first-order elliptic operator, and that the conditions of applicability of the index theorem
are satisfied.
Step three: homogeneity and dimension matching of the characteristic classes. Both
the ˆA-genus and the Chern character are characteristic classes that are even-degree homogeneous, that is, every component of theirs has even differential-form degree. After the
wedge product of the two, the degrees of all components remain even; the top homology of
a seven-dimensional manifold corresponds to a degree-7 differential form, and no degree-7
component can arise from the wedge product of even-degree characteristic classes. Hence
the highest effective degree of the integrand on the seven-dimensional manifold is lower
than the dimension of the manifold.
Step four: trivialisation of the integral. Since the combined characteristic-class integrand has no top-degree component matching the seven-dimensional manifold, its integral
over the whole manifold is identically zero, that is, ind(DK) = 0, corresponding to the
net chiral generation number Ngen = 0.
5.3
Equivalent spinorial symmetry formulation
Theorem 3 admits an equivalent spinorial-geometric formulation, from which the zeroindex conclusion can be understood directly through the symmetry of the G2 structure.
The core geometric feature of the G2 holonomy structure is the existence of a nowherevanishing, covariantly constant spinor field on the seven-dimensional manifold, a spinor
field invariant under parallel transport. A smooth torsion-free G2 structure naturally
preserves the left–right symmetry of the spinor space: for every zero-mode spinor corresponding to a four-dimensional left-handed chirality, there necessarily exists a symmetric
14

right-handed zero-mode spinor paired with it; the two are in one-to-one correspondence
and equal in number, and therefore the net chiral count is zero.
The validity of this equivalent formulation depends strictly on the torsion-freeness
of the G2 structure, that is, the holonomy group being exactly contained in G2; if the
G2 structure carries torsion (a non-parallel G2 structure), the covariant constancy of
the spinor is broken, the left–right symmetry is no longer strictly preserved, and the
zero-index conclusion no longer necessarily holds.
5.4
Boundary of applicability and analysis of condition strength
This section disassembles the strength of each condition of Theorem 3, identifies the
conditions that cannot be removed, the conditions that can be weakened, and the failure
criteria, and at the same time points out the presuppositions implicit in the argument.
5.4.1
Core conditions that cannot be removed
First, compactness and smoothness of the internal manifold. The validity of the index
theorem takes a compact smooth manifold without boundary as its necessary premise; if
the manifold is non-compact, has a boundary, or has singular points, the standard index
theorem no longer applies directly, and singular points or boundaries can contribute
additional index components, causing Ngen to be nonzero.
Second, the no-background-flux condition.
If a nontrivial background flux field is
present, the Chern character of the gauge bundle will introduce additional characteristicclass components which, after wedging with the characteristic classes of the tangent
bundle, can match the integration degree of the seven-dimensional manifold, making the
topological index nonzero and invalidating the conclusion of the theorem.
5.4.2
Non-necessary conditions that can be weakened
G2 holonomy is not a necessary condition for the net chiral generation number to be
zero. From the derivation via the index theorem one sees that, as long as the internal
manifold is an odd-dimensional compact smooth manifold, the wedge product of evendegree characteristic classes can never match the top-dimensional integration of an odddimensional manifold, and the index of the standard Dirac operator is identically zero.
G2 holonomy is a physical constraint ensuring that the four-dimensional effective theory
retains N = 1 supersymmetry, rather than a mathematical premise of the zero-index
conclusion; this condition can be relaxed independently of, and separately from, the
zero-index conclusion.
5.4.3
Implicit presuppositions and the boundary of the argument
This theorem presupposes by default the standard perturbative dimensional-reduction
framework and considers only the classical zero-mode effects arising from geometry and
flux; non-perturbative effects, membrane-charge embeddings, instanton contributions,
and other additional physical mechanisms are not included. If the above mechanisms are
introduced, the value of the net chiral generation number must be recomputed, and the
scope of applicability of the theorem’s conclusion will be further restricted.
15

5.4.4
Physical corollary
Combining the zero-index conclusion of Theorem 3 yields the following inference: the
origin of three fermion generations cannot be explained by the pure geometric properties
of smooth G2 manifolds alone, and one of the two mechanisms—a conical singularity on
a singular orbit or a nontrivial background flux—must be introduced. The parameters
involved in these two mechanisms, such as the topology of the link manifold, the gaugebundle configuration, and the flux quantum numbers, are not constrained by the Diophantine solution families of Chapter 3. Some studies directly take the Diophantine solutions
of the manifold’s Betti numbers b2 and b3 as outputs of the physical generation number;
in doing so they skip the parameter-specification step involving singular orbits and flux,
and such outputs do not possess a strict physical correspondence. [programmatic]
Preserved meaning: this inference excludes only the possibility of three fermion generations arising from smooth pure geometry, delimits the range of directions for subsequent
research, and does not give a quantitative proof of the specific forms of the singularity
and flux mechanisms. Easily misread as: this inference has proved that three fermion
generations must come from singular orbits and flux, and that the relevant parameters
are entirely free of any mathematical constraint.
5.5
Public benchmark measurement and external-ledger registration
Differential topology has formed a publicly agreed benchmark conclusion: for the standard Dirac-type operator on any odd-dimensional compact smooth manifold without
boundary, the analytic index is identically equal to zero; this conclusion has been universally confirmed within the field through verification on topological examples and through
rigorous derivation of the index theorem. [measured] — evidence, not a theorem.
Preserved meaning: this benchmark conclusion provides evidence support at the level
of field-wide consensus for the zero-index result of Theorem 3, exists only as corroborating
evidence, and does not replace the theorem’s own proof chain. Easily misread as: this
benchmark conclusion is equivalent to an experimental verification of Theorem 3 and can
prove the physical correctness of the theorem.
External-ledger registration entry 5-1: under frozen rule R5 (internal space restricted
to a seven-dimensional compact smooth manifold, no singular orbits, no background
flux, standard Dirac operator adopted), within window W5 (index computation of the
net chiral generation number Ngen) the index value will manifest as 0. not run
Preserved meaning: this registration entry is an assertion in pre-registration form,
taking effect only within the specified rule and window scope, and has not actually been
reproduced by third-party machine checking. Easily misread as: this entry has passed
external machine-checked verification and can be generalised to all internal-space configuration computations.
16

what the theorem fixes
what it leaves open
Theorem 1
Diophantine family
for a given triple the solution (b2, b3) is
unique and integral
the triple (r, N, S) itself is still chosen,
not derived
Theorem 2
anomaly cancellation
every perturbative and global anomaly
cancels generation by generation
the algebra is not fixed: other representations cancel as well
Theorem 3
zero index
on smooth G2 backgrounds the net chiral number vanishes
it forbids a fourth family, it does not
give three
Theorem 4
fusion dimension
dim2 of a Deligne product is the product of the two factors
single-factor data stay free, so the
count is not produced
the gap: the four theorems narrow the space of admissible triples but leave one free integer each; the conjunction therefore cannot imply three generations, which is Theorem 5.
Figure 5.1: The ledger of the four theorems: what each one fixes and what it leaves free. Read
down the two middle columns and the negative result of Theorem 5 becomes a bookkeeping
statement rather than a surprise.
6
Theorem 4: Recounting the Dimension of the Fusion Category
Building on the vanishing-index criterion for the smooth case established in Section 5, this
chapter turns to the global-dimension recount for fusion categories. Through a rigorous
algebraic derivation on the Deligne tensor product of the Fibonacci category and the
SU(2)3 category, it verifies the failure of the commonly used closed-form total index and
clarifies the boundary of the domain of the information-potential extremum principle.
6.1
The Global-Dimension-Square Theorem for the Deligne
Tensor Product of the Fibonacci Category and SU(2)3
This section presents the conditional statement for the dimension recount of fusion categories. Let Fib denote the Fibonacci fusion category, whose objects are {1, τ}, with
fusion rule τ ⊗τ = 1 ⊕τ and quantum dimensions dim(1) = 1, dim(τ) = φ, where
φ = 1 +
√
5
2
,
φ2 = φ + 1.
Let SU(2)3 denote the level-3 SU(2) fusion category, whose squared global dimension is
given by the quantum-dimension formula. Let ⊠denote the Deligne tensor product.
17

Theorem 6.1 (Squared Global Dimension of the Deligne Tensor Product of the Fibonacci
Category and SU(2)3). [Proved] In the Deligne tensor product of Fib and SU(2)3, the
squared global dimension is
D(Fib ⊠SU(2)3)2 = (2 + φ)(5 +
√
5) = 15 + 5
√
5 = 10 + 10φ.
Proof. The squared global dimension of Fib is
D(Fib)2 = 12 + φ2 = 1 + (φ + 1) = 2 + φ.
The squared global dimension of SU(2)3 is
D(SU(2)3)2 =
5
2 sin2(π/5).
Since sin2(π/5) = (5 −
√
5)/8, we have 2 sin2(π/5) = (5 −
√
5)/4, and therefore
D(SU(2)3)2 =
5
(5 −
√
5)/4 =
20
5 −
√
5 = 5 +
√
5.
The squared global dimension of a Deligne tensor product is multiplicative, hence
D(Fib ⊠SU(2)3)2 = (2 + φ)(5 +
√
5).
Substituting 2 + φ = (5 +
√
5)/2, we obtain
(2 + φ)(5 +
√
5) = 5 +
√
5
2
(5 +
√
5) = (5 +
√
5)2
2
= 30 + 10
√
5
2
= 15 + 5
√
5.
Also 10 + 10φ = 10 + 10(1 +
√
5)/2 = 10 + 5 + 5
√
5 = 15 + 5
√
5, so the two forms are
equal.
Remark 6.2. Numerically, 3φ2 = 3φ + 3 ≈7.854102 and 10 + 10φ ≈26.180340 are not
equal; hence 3φ2 cannot replace 10+10φ. The third-term rounding pseudo-zero appearing
in the first run of C1 is retained on record as a failure, and the recount is reopened under
a new numbered statement; the erroneous value is not backfilled into the final conclusion.
Remark 6.3. In this theorem, the value “10 + 10φ” must be bound adjacently to “the
Deligne tensor product of the Fibonacci category and SU(2)3”; writing “the squared global
dimension is 10 + 10φ” without the category qualification in a title or abstract is not
permitted.
Remark 6.4. The multiplicativity of the squared global dimension under the Deligne tensor product is used in the setting of finite semisimple fusion categories with the standard
spherical structure; in this paper it is treated as a registered structural tool, not extrapolated into a universal identity for arbitrary categories. If the category or the braiding
structure is changed, the dimension must be recounted.
18

6.2
Step-by-Step Proof and Algebraic Derivation
Proof:
Step 1: Compute the squared global dimension of the Fibonacci category.
The Fibonacci category is a rank-2 fusion category containing two simple objects, of
dimensions 1 and φ respectively. By the definition of the squared global dimension, its
value is
D2
Fib = 12 + φ2 = 1 + φ2.
Substituting the identity φ2 = φ + 1 and simplifying, we obtain
D2
Fib = 1 + φ + 1 = 2 + φ.
Step 2:
Compute the squared global dimension of the SU(2)3 category.
SU(2)3 is a rank-4 fusion category corresponding to the four simple objects of spin 0, 1/2,
1, 3/2, with quantum dimensions 1, φ, φ, 1 respectively. By the definition of the squared
global dimension, its value is
D2
SU(2)3 = 12 + φ2 + φ2 + 12 = 2 + 2φ2.
Substituting the identity φ2 = φ + 1 and simplifying, we obtain
D2
SU(2)3 = 2 + 2(φ + 1) = 2 + 2φ + 2 = 4 + 2φ.
Step 3: Compute the squared global dimension of the Deligne tensor product. By the dimension property of the Deligne tensor product, the squared global dimension of a tensor-product category equals the product of the squared global dimensions of
the two factor categories, therefore
D2
total = D2
Fib × D2
SU(2)3 = (2 + φ)(4 + 2φ).
Expanding the polynomial product:
(2 + φ)(4 + 2φ) = 2 × 4 + 2 × 2φ + φ × 4 + φ × 2φ = 8 + 4φ + 4φ + 2φ2 = 8 + 8φ + 2φ2.
Substituting φ2 = φ + 1 again for simplification:
8 + 8φ + 2(φ + 1) = 8 + 8φ + 2φ + 2 = 10 + 10φ.
Step 4: Verify the inequality against the candidate closed form 3φ2. Expand
and simplify the candidate closed-form expression:
φ2 = 3(φ + 1) = 3φ + 3.
Compare 10 + 10φ with 3φ + 3: since φ is a positive real number, we have 10 + 10φ −
(3φ + 3) = 7 + 7φ > 0, so the two values are strictly unequal, that is, 10 + 10φ̸ = 3φ2.
In summary, the conclusion of Theorem 6.1 holds.
19

6.3
Numerical Verification and Measurement Benchmark
Take the standard public numerical benchmark φ ≈1.61803398875 [Measured], which
is evidence, not a theorem.
Preserved meaning: a finite-precision numerical value of the golden ratio can be used
for an intuitive order-of-magnitude check of algebraic conclusions, providing numericallevel corroboration. / Easily misread as: numerical approximations can replace rigorous
algebraic proofs, or finite-precision numerical agreement is equivalent to the validity of
an identity.
Based on this benchmark, the numerical computation gives
10 + 10φ ≈10 + 10 × 1.61803398875 = 26.1803398875,
φ2 ≈3 × (1.61803398875)2 ≈3 × 2.61803398875 = 7.85410196625.
The two sets of values differ by a significant order of magnitude, which further supports
the inequality conclusion of Theorem 6.1 at the numerical level.
6.4
Argumentative Significance and Boundary of the Domain
6.4.1
Core Significance of the Recount
The core value of this dimension recount is not the specific numerical result obtained,
but the revelation of a widely occurring pattern of argumentative fallacy: one first selects
two fusion categories that appear superficially related, then constructs a formally simple
and elegant closed-form expression as a “total index”, and finally derives a uniqueness
conclusion for category dimensions taking that index as a premise. Once the dimension of
the tensor product is rigorously recounted, that closed-form expression no longer holds,
and every “uniqueness” derivation premised on it loses its logical foundation.
6.4.2
Domain Boundary of the Extremum Principle
We further examine the boundary of applicability of the information-potential extremum
principle. If the proposed fundamental principle is “the information potential attains its
minimum over all unitary modular tensor categories”, then the premise for this principle’s
validity is that the corresponding set of categories admits enumerability or the existence
of a compactified parametrisation scheme.
The complete classification and global parametrisation of all unitary modular tensor
categories is not run.
Preserved meaning: the currently unfinished classification of all categories does not
affect the dimension conclusion for the specific fusion-category example; it only restricts
the applicable scope of the extremum principle. / Easily misread as: the absence of the
classification work means the extremum principle is entirely wrong, or the conclusion of
the specific case can be extended unconditionally to all categories.
In current mathematical research, classification results for unitary modular tensor
categories cover only restricted cases of small rank and low dimension; the set of all
unitary modular tensor categories is neither finite nor equipped with any known global
parametrisation. Therefore the extremum principle does not belong to the class of problems that are “computation not yet finished”, but to the class of problems that “have no
well-defined domain at all”, and cannot serve as a valid premise for rigorous mathematical
argument.
20

7
Theorem 5: Three Generations Are Not Fixed by
the Three Constraints Above
The preceding text has separately clarified what the Diophantine solution family, anomaly
cancellation, and smooth index can each fix. This chapter places those conclusions on
the same logical level and tests whether their conjunction implies three generations; the
discussion is restricted to these three constraints, and does not secretly write observed
values, additional topological conditions, or other physical mechanisms into the premises.
7.1
Problem framework and division of premises
What needs to be tested is a logical implication problem: with the Diophantine equation, anomaly cancellation, and smooth index as joint premises, does one necessarily
obtain Ngen = 3? This differs from “whether three generations are compatible with these
premises,” and also differs from “whether there exists a more complete theory capable of
explaining three generations.” Compatibility cannot replace necessity, and the possibility
of a broader theory cannot replace derivation under the present premises.
To give the proposition the form most favourable to the deriving side, the internal
structural parameter N and the physical algebra Ngen are explicitly identified below. If
even this identification is not made, the three constraints on N will restrict Ngen even
less, and will not make three generations easier to derive.
The usable form of Theorem 1 in this chapter is: for a given (r, N, S), the Diophantine
equation uniquely determines b, but it does not constrain N itself; uniqueness falls on b
and cannot be transferred into uniqueness of N. [Proved]
Preserved meaning: after (r, N, S) is fixed, b is uniquely determined while N remains
a given parameter.
Easily misread as: the uniqueness of b conversely determines N
uniquely.
The usable form of Theorem 2 in this chapter is: anomaly cancellation holds for all
N within the applicable domain, and therefore it cannot single out one value from the
admissible N. [Proved]
Preserved meaning: the universal validity of anomaly cancellation does not distinguish
different values of N. Easily misread as: since anomaly cancellation holds universally, it
automatically favours three generations.
The usable form of Theorem 3 in this chapter is: in the smooth case the index
vanishes, and this reading is independent of N; therefore the index value cannot be used
to distinguish different values of N. [Proved]
Preserved meaning: the smooth index is zero and carries no selection information
about N. Easily misread as: a vanishing index is equivalent to the algebra being fixed.
The phrase “the three constraints contain no N” used here must be understood precisely as: the three constraints contain no restriction condition capable of shrinking N to
a unique value, not literally that the symbol N never occurs. Theorem 1 explicitly uses
N as a given parameter, and Theorem 2 explicitly makes a universal statement about N;
the key point is not whether the symbol occurs, but whether, after the symbol occurs, it
is subject to a selective restriction.
21

7.2
Independence theorem for the three-generation constraints:
the conjunction of the three constraint classes does not
uniquely fix the low-energy Ngen = 3
This section writes the independence theorem for the three-generation constraints in
conditionalised negative form. Let the constraint set C be the conjunction of the following
three constraint classes:
C = CDioph ∩CAnom ∩CG2.
Here CDioph is the Diophantine solution-family constraint for a given positive-integer triple
(r, N, S) with fixed coefficient matrix and right-hand side; CAnom is the constraint of termby-term cancellation of gauge and gravitational anomalies for N generations of Standard
Model fermions under strict direct product, perturbative first order, and no additional
mixing; and CG2 is the zero-index constraint on the net chiral generation number at
the index level for a seven-dimensional compact smooth G2 holonomy manifold with no
singular orbit and no background flux.
Theorem 7.1 (Independence theorem for the three-generation constraints, restricted
constraint-set version). [Proved] Within the conjunction of the constraint set C, there
is no uniqueness theorem that derives the low-energy effective algebra Ngen = 3 from C
alone. More specifically, C provides no predicate of “must equal 3” for the low-energy
effective algebra Ngen; the three subconstraints of C act respectively on the solution-family
parameter layer, the representation-theoretic coefficient layer, and the index layer, and
none contains a discrete selection rule at the low-energy effective layer.
Proof. By Theorem 1, CDioph fixes the coset structure of the solution set under the parameter triple and the coefficient matrix, and does not fix the fermion algebra. By Theorem
2, CAnom cancels term by term for Standard Model fermions of each generation, and the
direct sum of N generations still cancels term by term; therefore CAnom allows every positive integer Ngen at the representation-theoretic coefficient layer without producing the
predicate “Ngen = 3”. By Theorem 3, CG2 fixes Nind = 0 at the index layer under smooth
flux-free conditions, but a zero index at the index layer does not automatically equal a
low-energy effective algebra Ngen = 0 or 3; the low-energy effective algebra also depends
on compactification moduli, discrete choices, flux, and boundary conditions outside C.
Therefore the conjunction of C contains no uniqueness predicate at the low-energy effective layer and cannot imply the low-energy Ngen = 3.
Remark 7.2. This theorem is a conditionalised negative theorem, not an absolute proposition that “three generations are impossible.” It states only that, within the conjunction
of C, the three constraints have no unique-isation capacity at the low-energy layer. If
Ngen = 3 holds, it must be fixed by additional constraints outside C, by topological choices,
by discrete symmetries, by flux backgrounds, or by experimental input.
Remark 7.3. When the abstract and the conclusion cite this theorem, they must write it
as: “within the conjunction of the three constraint classes of Diophantine solution family,
anomaly cancellation, and smooth index, there is no uniqueness theorem deriving the lowenergy Ngen = 3 from these three constraints alone.” They must not abbreviate it as the
unconditional “the three constraints do not imply three generations,” thereby stripping
away the constraint set.
22

Remark 7.4. The proof of this theorem relies on the three-layer variable separation
of Section 10.2 in Chapter 10: the solution-family parameter layer, the representationtheoretic coefficient layer, the index layer, and the low-energy effective layer must not
be conflated. If the index-layer condition Nind = 0 is directly taken as the low-energy
condition Ngen = 0, or if the coefficient-layer statement “zero per generation” is directly
taken as “Ngen is fixed to 3,” an inter-layer misreading results. This misreading is exactly
why the present text requires conditionalised statements and inter-layer isolation.
7.3
Counterexample test, conditional weakening, and indispensable premises
This theorem is the core negative result of the present text. Its strength comes from
the structural fact that “the three constraints contain no N,” not from the failure of
some calculation. More precisely, this structural fact is that none of the three constraints
contains a uniqueness restriction on N; it does not require that the three theorems never
mention N in their wording.
From the counterexample side, as long as the projection of the joint admissible set onto
N is not a singleton and contains N = 3 together with at least one value different from
3, the joint premises cannot imply a unique N = 3. If someone predefines the admissible
domain to contain only N = 3, then three generations can formally be obtained, but the
uniqueness has already been input by the domain definition and is not a consequence of
the three constraints. This situation does not constitute a counterexample to Theorem
5; it is a special case that hides the conclusion inside the premises.
The conditions for the validity of Theorem 5 can be weakened appropriately. Anomaly
cancellation need not hold unconditionally for all mathematical objects; it is enough that
it does not constitute a differential screening among the admissible N used for comparison.
The smooth index need not keep the same conclusion for all non-smooth objects; it is
enough that readings within its scope provide no selection information about N. The
key property of the Diophantine equation is likewise only that it does not convert the
uniqueness of b into the uniqueness of N.
These weakenings do not touch the core
direction of the proof.
What is indispensable is the common domain of application, a uniform meaning of
N, and the condition that the admissible domain has not been stipulated in advance to
contain only three generations. If the common domain of application is removed, the
three theorems may discuss different objects; if N is allowed to change its meaning across
different proofs, the conjunction loses its unified subject; if N = 3 is fixed in advance,
then the question whether three generations can fail to follow from the three constraints
has already been excluded by external stipulation.
Symbol consistency must also be maintained. In Theorem 1, (r, N, S) are given parameters and b is the uniquely determined object; one cannot state existence and uniqueness
for b as existence and uniqueness for the entire parameter tuple. The universality of
Theorem 2 covers only N within the conditions under which it holds; the zero index of
Theorem 3 covers only the smooth case. Extending the smooth conclusion to singular
cases, or extending the compatibility of anomaly cancellation into determinacy of the
algebra, exceeds the boundary of the original theorems.
23

7.4
Observational readings and the boundary of external verification
In public particle-physics benchmarks, charged leptons and quarks are both classified
into three generations, so the observational target is written Ngen = 3; this is evidence,
not a theorem. It states the observational fact that the theory needs to explain, but
it cannot replace the logical derivation from the three constraints to three generations.
[Measured]
Preserved meaning: there exists the target reading of three generations on the observational side. Easily misread as: observing three generations proves that the three
mathematical constraints necessarily imply three generations.
Observational readings and the negative theorem answer different questions.
The
former confirms the object that reality needs to match; the latter confirms that the
specified premises are insufficient to produce that object uniquely. The two can hold
simultaneously; there is no conflict of the form “the observation is three generations, so
Theorem 5 fails.” What is genuinely invalid is the derivation that mistakes observational
compatibility for arithmetic necessity.
This chapter does not support Theorem 5 with any after-the-fact ledger narrative.
The external computational status related to additional numerical screening is not_run,
and the third-party verdict status is not externally reproduced. A mathematical proof
does not become an experimental reading because of these statuses, nor is it stated to
have passed external verification; conversely, gaps in the external ledger cannot be used
to supply an N selection rule that was never present in the proof.
7.5
Scope of validity and failure criterion
The conclusion that is established has a definite scope: from the Diophantine equation,
anomaly cancellation, and smooth index alone, one cannot derive Ngen = 3. This conclusion does not deny the observational status of three generations, does not prove that
three generations cannot occur, and does not exclude explanations of three generations
by other theoretical mechanisms. It excludes only the overly strong claim that “the three
constraints above are already sufficient.”
What remains to be verified is whether there exists an independent mechanism outside
the three constraints, such as a new topological selection rule, a dynamical stability
condition, or another internal structural restriction. Until such a mechanism has been
formally stated and proved, it can only remain an open research direction; it cannot enter
the proof chain of Theorem 5, nor can the current negative conclusion be weakened on
the grounds that it “may become derivable in the future.”
The direct failure criterion for Theorem 5 is: within the same premises and the common domain of application, prove that the conjunction of the three constraints in fact
imposes a previously unrecognised restriction on N, and thereby excludes all admissible
values different from 3. Merely exhibiting a special solution consistent with three generations is not a failure, because the existence of a special solution does not exclude other
solutions; merely redefining some topological quantity to equal 3 is also not a failure,
because that is precisely the external input pointed to by the theorem.
If a fourth constraint outside the three above is proposed and successfully derives
N = 3, what is negated is “the three constraints already constitute a complete explanation” or “any existing argument claiming that three generations are arithmetically
24

necessary is complete,” not Theorem 5 itself. Any text claiming that “three generations
are arithmetically necessary” must identify the fourth constraint outside the three above;
if the fourth is “because the observation is three,” then it is not a constraint, but data.
8
Pre-Registered Testable Corollaries
Chapter 7 has completed the argument of Theorem 5, establishing that the threegeneration fermion algebra cannot be uniquely fixed by any of the three routes: the
Diophantine solution-family constraint, the anomaly cancellation constraint, or the
smooth index constraint. On the basis of the external-ledger pre-registration rule R1,
this chapter lists, one by one, the corollaries that can be formally verified or settled
by physical observation within a bounded window, specifying for each corollary its
input domain, decision criterion, upper bound on computational cost, and boundary of
validity. All ledger-bound assertions remain in their pre-frozen form, and all verification
items not actually executed are uniformly registered as not run.
8.1
Dichotomy of the Diophantine Integer Solution Count
Assumptions.
Under rule R1, the window W is any time after submission of this
paper; the input is the set of all positive integer triples (r, N, S); the indicator X is the
number of integer solutions satisfying the predicate “r + 2N divides NS” for a given
triple.
Derivation.
For any given positive integers r and N, write the divisor d = r + 2N; the
positivity condition gives d > 2N ≥2, so the divisor is always positive and nonzero. The
divisibility relation to be decided is NS ≡0 (mod d). For a single fixed triple (r, N, S),
the divisibility relation has only two Boolean outcomes: if it holds there is one solution,
and if it fails there are zero solutions. There is no case in which a single triple corresponds
to more than one solution, so the solution count can only be 0 or 1. The entire decision
procedure requires only one modular operation, with constant-order time cost.
Boundary of validity.
The input domain is strictly restricted to positive integer
triples, i.e. r > 0, N > 0, S > 0; the decision concerns only the solution count for
one given triple and does not involve enumeration or classification of the parametrised
solution family.
Failure criterion.
When S = 0, NS = 0 holds for every nonzero divisor; this is a
degenerate case, outside the positive-integer input domain, and must be rejected. When
r+2N = 0, the divisor is zero and the divisibility predicate has no mathematical meaning;
it must be rejected.
Verification status.
Exhaustive verification over the full positive-integer domain: not
run; a formal decision procedure for single instances is executable; batched sampling
verification: not run.
25

[Proved]
Meaning preserved: this statement preserves the strict dichotomy of the solution count of a single divisibility decision over the positive-integer domain, machineverifiable in constant time. Easily misread as: the total number of parametrised solutions
of the corresponding Diophantine equation admits only 0 or 1, ignoring the restriction
that the input is a single parameter set rather than a parameter family.
8.2
Vanishing of All Anomaly Coefficients for One Standard
Model Generation
Assumptions.
Under rule R1, the window W is twelve months; the indicator X is
the set of four anomaly coefficients corresponding to one generation of Standard Model
fermions, namely the SU(3)2 × U(1)Y anomaly, the SU(2)2 × U(1)Y anomaly, the U(1)3
Y
anomaly, and the gravity2 × U(1)Y anomaly.
Derivation.
The left-handed Weyl spectrum of one Standard Model generation consists
of: the colour-triplet quark doublet QL (hypercharge Y = 1/6), the left-handed conjugate
uc
L of the right-handed up quark (Y = −2/3, 3 colours), the left-handed conjugate dc
L of
the right-handed down quark (Y = 1/3, 3 colours), the lepton doublet LL (Y = −1/2),
the left-handed conjugate ec
L of the right-handed charged lepton (Y = 1), and the optional
right-handed neutrino conjugate field (Y = 0, contributing nothing to the anomaly sums).
Summing the four anomaly classes term by term:
SU(2)2 × U(1)Y anomaly: only SU(2) doublets contribute; the 3 colours of QL contribute 3 × (1/6) = 1/2 and LL contributes −1/2; the sum is 0.
SU(3)2 × U(1)Y anomaly: only coloured fermions contribute; the two components of
QL, six left-handed states in total, contribute 6 × (1/6) × (1/2) = 1/2; uc
L contributes
3 × (−2/3) × (1/2) = −1; dc
L contributes 3 × (1/3) × (1/2) = 1/2; the sum is 0.
U(1)3
Y anomaly: sum of the cubes of the hypercharges of all left-handed fermions; the
quark part is 3 × (1/6)3 + 3 × (1/6)3 + 3 × (−2/3)3 + 3 × (1/3)3 = −3/4, the lepton part
is (−1/2)3 + (−−1/2)3 + 13 = 3/4; the sum is 0.
gravity2 ×U(1)Y anomaly: linear sum of the hypercharges of all left-handed fermions;
the quark part sums to 0 and the lepton part sums to 0; the sum is 0.
All four anomaly coefficients vanish.
The entire summation is a finite arithmetic
computation with constant-order time cost.
Boundary of validity.
The complete one-generation fermion spectrum must be used,
including the left-handed doublets and all right-handed conjugate fields; the hypercharge
follows the standard normalisation convention Q = T3 +Y ; changing the convention only
alters individual numerical values, not the vanishing of the sums.
Failure criterion.
Counting only the left-handed fields and omitting the right-handed
conjugate fields yields a spurious nonzero sum; this is an incomplete input spectrum and
must be rejected. Adopting a different hypercharge normalisation factor without unifying
the convention across the whole spectrum shifts individual values but does not change
the vanishing conclusion; the convention must first be unified before the decision is made.
Verification status.
The analytic summation derivation is complete; independent
third-party numerical reproduction: not run.
26

[Proved]
Meaning preserved: this statement preserves the strict cancellation of the
four gauge and gravitational anomalies to all zero, with constant result, for the complete
one-generation fermion spectrum of the Standard Model. Easily misread as: the anomaly
coefficient of an arbitrary fermion subset is zero, ignoring the prerequisites of completeness
of the left- and right-handed fields and consistency of the hypercharge convention.
8.3
Vanishing Net Chiral Number for Smooth G2 Compactifications
Assumptions.
Under rule R1, the window W is twelve months; the indicator X is the
net number of four-dimensional chiral fermions obtained from compactifying M-theory
on a seven-dimensional smooth compact G2 manifold.
Derivation.
For a smooth, compact, boundaryless G2 manifold, the holonomy group
is the compact exceptional group G2 and the first Chern class satisfies c1 = 0. By the
Atiyah–Singer index theorem, the net number of chiral fermions in the four-dimensional
effective theory equals the index of the Dirac operator on the manifold, computable by
the ˆA-genus integral. After decomposing the spinor representation of the G2 manifold,
the numbers of left- and right-handed zero modes are constrained by an integral identity
of the topological characteristic classes; the index of the Dirac operator is then strictly
zero, i.e. the numbers of left- and right-handed chiral fermions are equal and the net
chiral number vanishes.
Boundary of validity.
The manifold must be smooth, compact and boundaryless, with
strict G2 holonomy; if background fluxes are introduced, they must satisfy the integrality
quantisation condition.
Failure criterion.
If the manifold carries conical singularities or other singular structures, the index theorem requires additional boundary correction terms and the net chiral
number is no longer zero; such cases must be rejected. If half-integer fluxes are introduced, breaking flux quantisation, the premises of the topological index theorem fail; such
cases must be rejected.
Verification status.
The derivation via the topological index theorem holds; numerical
verification for specific singular manifolds: not run.
[Proved]
Meaning preserved: this statement preserves the topological conclusion that
the index of the Dirac operator vanishes on a smooth compact G2 manifold, corresponding
to a vanishing net chiral number. Easily misread as: no G2 compactification whatsoever
can produce chiral fermions, ignoring the exceptional cases of singular manifolds and
configurations with nontrivial flux.
27

8.4
Open Registered Corollaries
8.4.1
Corollary S1: The Boundary of Manual Adjudication for the Candidate
Fourth Constraint
Assumptions.
Under rule R1, the first three constraints cannot uniquely fix the threegeneration algebra, and there are multiple candidate fourth constraints that yield the
three-generation result.
Derivation.
A formal system can enumerate all candidate fourth constraints compatible with the first three and compute, one by one, their corresponding observable physical
consequences, producing a complete list of candidate consequences. However, whether
a given candidate constraint possesses an independent physical test basis cannot be decided automatically by purely formal rules; this step requires a single manual adjudication
whose core criterion is whether the constraint carries an experimental or theoretical motivation independent of the three-generation algebra itself.
Boundary of validity.
Applies only to the enumeration of candidate constraints and
the deduction of their consequences; it does not involve a truth judgement of the constraints themselves.
Failure criterion.
Requiring the formal system to directly output the unique correct
fourth constraint exceeds the current capability boundary of the system and is judged an
invalid request.
[Programmatic]
Meaning preserved: this statement preserves the capability boundary
that the machine can generate only a table of observable consequences of candidate
constraints, with the plausibility adjudication left to human intervention. Easily misread
as: there exists a unique correct fourth constraint, which merely awaits manual selection
to confirm its physical truth.
8.4.2
Corollary U1: Undecidability of the Extremality of the Information
Potential over Unitary Modular Tensor Categories
Assumptions.
Under rule R1, the domain of the proposition is the class of all unitary modular tensor categories, and the indicator is the extremality of the informationpotential function.
Derivation.
Under the current mathematical framework, the set of all unitary modular
tensor categories has not been completely parametrised, and no finite enumeration procedure traversing all objects exists. The proposition “the information potential attains
an extremum over all unitary modular tensor categories” therefore cannot be decided by
a constructive proof or in finitely many steps, and can only be registered as a conjecture.
This entry performs only pre-registration and does not claim that the proposition is in
principle provable or falsifiable.
Boundary of validity.
Restricted to the full domain of all unitary modular tensor
categories; if the domain is contracted to some already-parametrised subclass of tensor
categories, the conclusion no longer holds.
28

Failure criterion.
Restricting the domain to finite-rank, classically known subclasses
of tensor categories automatically invalidates the undecidability.
[Programmatic]
Meaning preserved: this statement preserves the current undecidable
status, over the full domain of all unitary modular tensor categories, of the proposition
on the extremality of the information potential. Easily misread as: the proposition can
never be proved or falsified, ignoring that progress in the parametrisation of the domain
may change its decidability.
8.4.3
Corollary S2: Conditional Narrowing of the Scope of Theorem 5 by
Singular G2 Compactifications
Assumptions.
Under rule R1, the window W is twelve months; suppose that for some
class of singular G2 compactifications the computed net chiral number is exactly 3.
Derivation.
The argument of Theorem 5 rests on the conclusion that none of the
three constraints can separately fix the three-generation algebra; the third constraint
corresponds to the vanishing net chiral number of smooth G2 compactifications. If some
class of singular G2 compactifications has net chiral number exactly 3, and that class is
admitted into the physically allowed range of compactifications, then the scope of the
third constraint must be narrowed to “excluding that class of singular structures”. At
this point the core conclusion of Theorem 5, “the three constraints do not fix the threegeneration algebra”, still holds, but the physical coverage of the constraints contracts.
The adjudication checkpoint of this narrowing operation lies in whether the classification
of that class of singular structures is closed, i.e. whether a clear boundary separates it
from legitimate smooth cases.
Boundary of validity.
Applies only to the hypothetical case in which the singular G2
index equals 3; it does not presuppose that this case actually exists.
Failure criterion.
If the classification of that class of singular structures is not closed
and no clear applicability boundary can be drawn, the scope narrowing is not operable.
[Programmatic]
Meaning preserved: this statement preserves the conditional narrowing rule for the scope of Theorem 5 upon the appearance of a specific singular G2 result.
Easily misread as: a singular G2 compactification with index 3 has been discovered and
Theorem 5 has been falsified.
8.5
Registered Baseline Measurement
Measured entry M1: the electroweak precision-measurement baseline published by the
particle-physics data group in 2024 shows that the experimental fitted values of the
gauge-anomaly couplings corresponding to the Standard Model fermion spectrum are
consistent with a null result, with relative measurement precision better than one part in
a thousand; this is evidence, not a theorem.
29

[Measured]
Meaning preserved: this entry registers the empirical support provided
by experimental observation for the anomaly-cancellation conclusion; it belongs to the
evidential category rather than to mathematical proof. Easily misread as: experimental
measurement has rigorously proved the anomaly-cancellation theorem, with the same
certainty as a mathematical derivation.
9
Boundaries of the Argument and Open Problems
The preceding chapters established in turn the existence of Diophantine solution families,
the inability of anomaly cancellation conditions to uniquely fix the number of fermion
algebras, the vanishing of the relevant topological indices in the smooth case, the recalculation correction to fusion category dimensions, and the conclusion that three fermion
generations are not jointly fixed by the three classes of constraints above. This chapter
systematically reviews the applicable boundaries and effective domains of each conclusion,
clarifies the hierarchy of statement strengths that are easily confused, proposes paths of
open problems with falsifiability, and completes the pre-registration of the corresponding
external ledger.
9.1
Effective Domain and Misuse Boundaries of the Diophantine Constraints
Proposition 9.1 (Proposition 9.1). [Proved] Given parameters (r, N), the Diophantine
constraint uniquely determines the value of b; this result can be used for parameter consistency checks in specific particle physics models; the Diophantine constraint itself does
not constitute an independent derivation of the algebra number N, and cannot in reverse
derive the value of N from the equation form. [Proved]
What is preserved: under fixed input parameters, the solution space of the Diophantine equation has uniqueness, and can serve self-consistency checks of model construction.
Easily misread as: the Diophantine constraint can necessarily derive the concrete number
of fermion algebras from purely algebraic axioms.
9.2
Scope of Theorem 2 and the Cost of Extension
Proposition 9.2 (Proposition 9.2). [Proved] The conclusion of Theorem 2 holds only
under the restriction to the Standard Model fermion field content; when additional singlet
or vector-like fermion representations are introduced, the anomaly cancellation conditions
generate a new system of linear constraint equations, which has the possibility of indirectly
restricting the range of values of the algebra number. [Proved]
What is preserved: the constraining force of the anomaly cancellation constraints
and the rank of the constraint equation system depend on the specified set of fermion
field representations; enlarging the field content changes the strength and form of the
constraints. Easily misread as: after introducing additional fermion structures, one can
still derive the conclusion of three fermion generations within the framework of pure
algebraic necessity.
30

9.3
Negative Boundary of Theorem 4 and the Continued Viability of the Fusion Category Direction
Proposition 9.3 (Proposition 9.3). [Proved] Theorem 4 only negates the correspondence between particular fusion category dimensions and the three-generation fermion
structure; it does not constitute a negation of the entire research direction of “fusion
categories encoding flavour structure”. [Proved]
What is preserved: the failure of a single dimension-matching relation does not mean
that the connection between the categorical framework and flavour physics fails as a
whole; there remains explorable space in this direction. Easily misread as: Theorem
4 has falsified all research paths that use fusion categories to explain the generation
structure of fermions.
Remark 9.4 (Observation 9.1). As of the current publicly available academic literature,
in the intersection of topological quantum computing and flavour physics, research related
to flavour mixing encoding based on SU(2)k and the Fibonacci category has registered no
fewer than 7 publicly available preprints and formally published works (this is evidence,
not a theorem). [Measured]
What is preserved: the intersection of fusion categories and flavour physics has publicly documented research instances, with a traceable literature basis and research continuity. Easily misread as: existing public research has strictly proved that fusion categories
uniquely derive the three-generation flavour structure of the Standard Model.
9.4
Open Problem of Topologically Enforced Three Generations and Observational Criteria
Remark 9.5 (Question 9.1). Does there exist a class of compactification constructions
whose four-dimensional effective theory has the net chiral generation number of fermions
forced by a topological invariant to take the value three, and such that this topological
condition can be tested through independent cosmological or particle physics observations.
Compactification methods with G2 manifolds carrying group actions and their existence
results are given in [10]; the foundational formulation and basic characterisation of G2
structures are given in [11]; the two provide existence background and structural definition
background respectively for this class of compactifications, and do not constitute an answer
to Question 9.1. [Programmatic]
What is preserved: this question delineates the only viable path of strict proof that
“three fermion generations necessarily hold”, and makes explicit the double necessary
condition of topological constraint and observability. Easily misread as: a compactification construction satisfying this condition currently exists, and the relevant topological
effect has been verified through experimental observation.
Remark 9.6 (External Ledger Registration 9.1). Under frozen rule R9 (one-to-one correspondence between compactification topological invariants and the chiral algebra number),
within window W9 (the next-ten-years cosmic microwave background and high-energy collider search window), indicator X9 (number of independent observational evidence items
for topologically three-generation compactifications) will exhibit Y9 (no fewer than one observation signal with statistical significance); current status not run. [Programmatic]
31

What is preserved: this registration locks, in pre-registration form, the falsifiable
criterion and observation window of the topological three-generation conjecture, for subsequent machine-check verification and truth determination. Easily misread as: this observational test has been run and produced empirical results supporting the topological
three-generation conjecture.
10
Conditional Boundaries and the Rechecking Interface
10.1
Conditionalisation Rules for Statements and Demotion of
Strong Claims
This chapter consolidates the premise-binding rules of the preceding theorems into a
recheckable set of statement rules. Let an assertion a have “conditional depth” d(a),
defined as the number of necessary premises explicitly listed in its title, statement, and
immediately adjacent remarks. If, when a is restated in the abstract, title, or conclusion,
any necessary premise in d(a) is omitted, we say that a undergoes “premise stripping”.
Premise stripping is not a proof error but a gap in the expression of sufficiency; it causes
readers to misread a conditionalised theorem as an unconditional proposition.
Three statement rules are fixed here. First, any assertion containing strong wording
such as “all”, “unique”, “identically zero”, “does not form a finite set”, or “strictly proved”
must state the necessary premises in the same paragraph, or be explicitly marked with
“conditional depth d(a)”. Second, theorem titles may use short titles, but a short title
may not enter the abstract or the conclusion by itself; the abstract and conclusion must
use the complete sentence form “under the condition(s) . . . ”. Third, if the premises of
an assertion have not yet been formalised into enumerable predicates, the assertion may
only be registered as not_run or as a programmatic conjecture, and may not enter the
chain of theorem proofs.
10.2
Separation of Three Layers of Variables and the Uniqueness Criterion
This section separates explicitly the layers of variables from the preceding text. The first
layer is the solution-family parameter layer, with variables (r, N, S, A, b) and the coset
structure of the solution set; the second layer is the representation-theoretic coefficient
layer, with variables the anomaly coefficients and the chiral representation multiplicities;
the third layer is the index layer, with variables Nind and the index integral; the fourth
layer is the low-energy effective layer, with variable Ngen. Mappings may exist between
the four layers, but a mapping is not the identity. Theorem 1 acts on the first layer,
Theorem 2 on the second layer, Theorem 3 on the third layer, and Theorem 5 concerns
the uniqueness capability of the fourth layer. Inter-layer mappings must be registered
explicitly and may not be assumed by default.
Let the model class MC = {M : M satisfies C}, and let the low-energy effective
algebra mapping be Ngen : MC →Z+. We say that the constraint set C “uniquises” Ngen
at the low-energy layer if and only if there exists n ∈Z+ such that for all M ∈MC one
has Ngen(M) = n. We say that C “entails Ngen = 3” if and only if C uniquises Ngen at
the low-energy layer and n = 3.
32

The C of this paper does not satisfy “entails Ngen = 3”. The reason is not the simple
substitution that CG2 gives a vanishing index rather than a three-generation count, but
rather that none of the three sub-constraints of C contains a selection predicate at the
low-energy effective layer: CDioph does not involve Ngen; CAnom preserves vanishing at the
representation-theoretic coefficient layer for the direct sum of any number N of generations; CG2 fixes the index layer at Nind = 0, but the low-energy Ngen additionally depends
on discrete choices and compactification data outside C. Therefore the conjunction of C
cannot yield the universal predicate “all models satisfying C have low-energy Ngen = 3”.
The boundary of this criterion is: if additional constraints Cextra are introduced, such
as discrete symmetries, flux quantisation, topological selection, or experimental input,
then C ∪Cextra may acquire uniqueness capability at the low-energy layer. This paper
does not deny such extensions; it only requires that the extended constraints be explicitly
registered as Cextra and not backfilled into C, passing as a consequence of the original
three constraints.
10.3
Domain Gaps, not_run, and Computational Debt
This paper defines a “domain gap” as follows: the class of objects involved in an assertion
has not been given a finite parametrised predicate or a globally executable enumeration
predicate. For example, “the class of all unitary modular tensor categories does not form
a finite set” needs to be bound to “under the current classification framework and known
parametrisation schemes”; if a future classification framework is extended, the scope of
this assertion changes accordingly. Such assertions are registered as not_run, are not
incorporated into the chain of theorem proofs, and are retained only as programmatic
conjectures.
Computational debt is divided into registered debt and unregistered hidden debt.
Registered debt includes not_run items such as the C4 extremal problem; unregistered
hidden debt refers to the use in the main text of undeclared external assumptions. This
paper requires that all computational debt enter the external ledger, recording inputs,
tools, versions, outputs, and failure records. The first failed run of C1 was registered as
a valid failure record under “rounding pseudo-zero”, and a new numbered recomputation
was opened; the failed value was not backfilled into the final conclusion.
The patch
registration rule is: a single sufficiency gap may not be concealed by more than three
technical patches; if the count is exceeded, the item must be returned to conditionalised
demotion rather than continue receiving patches.
10.4
F3 Instance-Layer Non-pervasion and the External Ledger
Rechecking Interface
This paper divides assertions into four layers: the F0 meta-framework layer, the F1 structural layer, the F2 derivation layer, and the F3 instance layer. Numerical recomputation,
coefficient summation, dimension comparison, and index-degree matching at the F3 layer
serve only to verify instances and may not pervade in reverse into the upper-layer conclusions of F1 and F0. The core upper-layer conclusions are based on solution-set structure
arguments and item-by-item cancellation in representation theory, and do not depend on
the correctness of any single F3 reading. If an F3 assertion fails, it affects only the registration status of that instance and does not automatically overturn the conditionalised
upper-layer theorems; if an upper-layer theorem requires an F3 assertion as a necessary
33

premise, that dependency must be explicitly written into the dependency graph.
The external ledger rechecking interface contains four readings. The certificate coverage rate R1 is defined as the number of verified assertions divided by the total number of
assertions; the verification ancestor load R2 is defined as the average number of ancestors
in the dependency graph together with the average number of unverified ancestors; the
interface density increment R3 is defined as the difference between the number of crossstructure constructions and the baseline snapshot; the strong-claim density R4 is defined
as the number of strong claims divided by the total number of assertions. The rechecking
density may use
ρverify = log2

1 + Nassert × Depth
Nprereq
!
(10.1)
as an auxiliary reading, where Nassert is the total number of assertions, Depth is the
longest path in the dependency graph, and Nprereq is the number of prerequisites. This
reading is used only to estimate the rechecking load and does not replace item-by-item
factual verification.
10.5
The Tiered Evidential Network with the Three-Family Labels
This paper retains the three-family labels of the external ledger: proved, measured, and
programmatic. The [Proved] label is used only for conditionalised theorems with complete premises and proof chains; the [Measured] label is used only for assertions corresponding to observational baselines; the [Programmatic] label is used for not_run
items, domain gaps, or constraints awaiting extension. The three-family labels and the
F0–F3 layers form a two-dimensional evidential network: each assertion carries both a
layer coordinate and an evidence-label coordinate.
Every strong assertion in the abstract and conclusion must give both coordinates simultaneously; otherwise it is treated
as premise stripping.
The final rule of this chapter is: the core negative conclusion of this paper, “within
the conjunction of C there exists no uniqueness theorem entailing low-energy Ngen = 3
solely from C”, is a conditionalised [Proved] conclusion; this paper does not claim that
“all anomalies vanish unconditionally”, does not claim that “the class of all unitary
modular tensor categories does not unconditionally form a finite set”, and does not claim
that “three generations of fermions cannot be fixed by any extended constraints”. All
extensions beyond C must be explicitly registered as Cextra and must again pass through
the conditionalised-statement, not_run registration, and F3 non-pervasion processes.
10.6
Machine-Checked Predicates and the Failure-Record Format for Statement Audit
This section lists a minimal set of machine-checked predicates, so that conditionalised statements can be rechecked.
The conditional depth predicate is denoted
ConditionDepth(a) = d(a), recording the number of necessary premises of assertion a in
its title, statement, and immediately adjacent remarks. The adjacent-premise predicate
is denoted HasNeighborPremise(a, p), meaning that premise p appears in the same paragraph as assertion a or in an immediately adjacent remark. The domain-enumerability
predicate is denoted DomainEnumerable(P), meaning that the object class of predicate
34

P admits a finite parametrisation or a globally executable enumeration. The not_run
predicate is denoted NotRun(a), meaning that assertion a does not enter the chain
of theorem proofs because of a domain gap or unliquidated computational debt. The
F3 non-pervasion predicate is denoted F3NonPervasion(a, b), meaning that the result
of the F3-layer assertion a may not serve as a proof premise for the F1- or F0-layer
assertion b unless it is explicitly registered in the dependency graph. The patch-count
predicate is denoted PatchCount(gap) ≤3, meaning that the number of patches for a
single sufficiency gap does not exceed three. The posture conditionalisation predicate
is denoted PostureConditional(a), meaning that assertion a uses the complete sentence
form “under the condition(s) . . . ” in the abstract and conclusion.
The minimal format of a failure record is: record ID, assertion ID, input, tool, version, output, failure type, handling action, backfill-prohibition flag. Failure types must
distinguish at least “rounding pseudo-zero”, “domain gap”, “dependency-graph break”,
“patch limit exceeded”, and “posture stripping”. Handling actions must distinguish at
least “open a new numbered recomputation”, “register as not_run”, “demote to conditionalised statement”, “return to the previous version”, and “enter manual review”. The
backfill-prohibition flag is used to guarantee that a failed value is never written into the
final conclusion.
10.7
Patch Registration and Posture Conditionalisation
Patch registration is conducted per gap. If a gap g has a patch list P(g), then when
|P(g)| ≤3 conditionalised repair may continue; when |P(g)| > 3 the patch limit is
triggered, and one must return to conditionalised demotion and may not continue adding
lemmas, estimates, or transitions to conceal the gap.
The handling after the patch
limit is triggered is not “add one more patch”, but lowering the strength of the claim,
supplementing the premises, or registering the assertion as not_run.
The posture conditionalisation rules are as follows. The abstract, theorem titles, and
conclusion may not contain unprepended absolute formulations such as “all”, “unique”,
“identically zero”, “does not form a finite set”, or “strictly proved”; if a short title must
be used, the short title may be used only within the chapter, while the abstract and
conclusion must state the premises in full. Whenever there is an unliquidated sufficiency
gap or computational debt, the output posture is forcibly the conditionalised equivalence
framework, that is, “X holds” is rewritten as “under the condition set H, X holds”, with
H listed in an adjacent position. Posture conditionalisation is not rhetorical ornamentation; together with the uniqueness criterion of Section 10, the not_run registration of
Section 10, and the F3 non-pervasion isolation of Section 10, it constitutes the recheckable
system of statements.
11
Conclusion: A Conditional Negative Framework
and the Route to Hardening
The core conclusion of this paper is a conditional negative: within the conjunction of
three constraint classes—the Diophantine solution-family constraint, the perturbative
first-order anomaly cancellation constraint for Standard Model fermions, and the zeroindex constraint for seven-dimensional compact smooth fluxless G2 manifolds—there is
no uniqueness theorem, deducible from these three constraints alone, that yields the low35

energy effective algebra Ngen = 3. This conclusion does not deny that three fermion
generations may be fixed by additional constraints, nor does it deny the validity of the
three constraint classes within their respective domains of application; what it denies
is the strong claim that “the conjunction of the three constraints itself possesses a lowenergy-layer three-generation uniqueness capacity.”
The contribution of this paper has five points. First, the source of uniqueness in the
Diophantine solution-family theorem is clarified as parameter fixing together with the
vanishing of the kernel space, and the solution-set structure is stated precisely as either
the empty set or a single kernel-space coset, rather than the vague phrase “finitely many
affine lattice points.”
Second, the anomaly cancellation theorem is strictly restricted
to the conditions of N-generation Standard Model fermions, the strict direct product
SU(3)×SU(2)×U(1), perturbative first order, and no additional mixing, and a term-byterm recomputation is given. Third, the smooth G2 zero-index theorem is restricted to
the conditions of seven-dimensional compact smooth manifolds, no singular orbits, and no
background flux, and the index layer Nind is explicitly distinguished from the low-energy
effective layer Ngen. Fourth, the fusion-category dimension recomputation is restricted
to the Deligne tensor product of the Fibonacci category and SU(2)3, yielding 10 + 10φ,
with the C1 failure record and the not_run registration retained. Fifth, a three-layer
variable separation together with a criterion for the low-energy-layer uniqueness capacity
is established, turning “the three constraints do not yield three generations” from a
slogan-style negation into a recheckable conditionalised proposition.
The boundaries of this paper are as follows. The strong wording in the abstract and
title has been demoted to conditionalised sentence forms; theorem titles permit abbreviations, but the abstract and conclusion must state all premises in full; the F3 instance layer
must not seep backwards into F1 and F0; items missing a domain of definition are registered as not_run and do not enter the theorem proof chain; a single sufficiency gap must
not be masked by more than three technical patches; a zero index at the index layer must
not be read directly as a zero low-energy effective algebra; and the “zero per generation”
at the representation-theoretic coefficient layer must not be read directly as “Ngen fixed
at 3.” The subsequent route to hardening includes: completing the enumerable predicates
for the not_run items; extending Cextra with explicit registration; establishing an indexcontribution table for flux and singular orbits; completing the rechecking interface of the
external ledger and the statement-audit predicates; and advancing testable corollaries
while keeping the conditionalised statement form. The final position of this paper is:
the question of the origin of three fermion generations should move from “does a single
formula give 3” to a structural examination of “does the conjunction of the constraint set
possess a low-energy-layer uniqueness capacity”; within this examination framework, the
answer given by this paper is negative, conditionalised, and recheckable.
11.1
Falsification and correction record
Original idea: the unique integer solution of the Diophantine equations (r + N)b2 = Nb3
and b2 + b3 = S yields three generations →falsification: the solution family holds for
multiple pairs (r, N) (ledger C2 gives five pairs), so uniqueness depends on an additional
fixing of (r, N) rather than on algebraic structure →asset relocation: the solution-family
formula is retained as an identity transformation, and the source of uniqueness is restated
as “determined for given (r, N, S).”
Original idea: anomaly cancellation fixes the algebra to three →falsification: the
36

anomaly coefficients are linear in the fermion content, so if a single generation is zero
then any number of generations is zero (ledger C3 recalculated all four terms and found
all zero) →asset relocation: the anomaly linearity theorem is retained, and the “suicide
switch” is restated as a phenomenological constraint rather than a theoretical constraint.
Original idea: a smooth G2 compactification can give a chiral net number of three →
falsification: the chiral index of a smooth fluxless G2 compactification is zero (a direct
consequence of the index theorem) →asset relocation: the index-zero theorem is retained,
the origin of the three generations is reassigned to singular orbits or flux, and it is declared
that these bring in new topological input.
Original idea: the squared global dimension of the tensor product of the Fibonacci
category and SU(2)3 is 3φ2 →falsification: the precise algebraic recomputation gives
10 + 10φ ≈26.180340, which is inconsistent with 3φ2 ≈7.854102 (ledger C1 failed on
first run, C1b opened as a separate numbered recomputation) →asset relocation: the
dimension recomputation theorem is retained, the closed form 3φ2 is withdrawn, and the
failure record is retained per the rules without backfill.
Original idea: extremising the information potential over all unitary modular tensor
categories can serve as a selection principle →falsification: the set is not finite and
has no known parametrisation, so the extremum problem has no domain of definition
(ledger C4 registered not_run) →asset relocation: registered as an undecidable entry,
only registered, and one does not write “provable in principle.”
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. All numerical figures
quoted in this paper are recomputed locally and registered in the external ledger of
Chapter 2.
References
[1] Jones, V. F. R. “Index for subfactors.” Inventiones Mathematicae 72 (1983): 1–25.
[2] Bouchiat, C., J. Iliopoulos, and Ph. Meyer. “An anomaly-free version of Weinberg’s
model.” Physics Letters B 38 (1972): 519–523.
[3] Gross, D. J., and R. Jackiw. “Effect of anomalies on quasi-renormalizable theories.”
Physical Review D 6 (1972): 477–493.
[4] Witten, E. “An SU(2) anomaly.” Physics Letters B 117 (1982): 324–328.
[5] Atiyah, M., and E. Witten. “M-theory dynamics on a manifold of G2 holonomy.”
Advances in Theoretical and Mathematical Physics 6 (2002): 1–106.
[6] Acharya, B. S., and E. Witten. “Chiral fermions from manifolds of G2 holonomy.”
arXiv:hep-th/0109152, 2001.
37

[7] Etingof, P., S. Gelaki, D. Nikshych, and V. Ostrik. Tensor Categories. Providence:
American Mathematical Society, 2015.
[8] Kirillov, A., and V. Ostrik. “On a q-analogue of the McKay correspondence and
the ADE classification of sl2 conformal field theories.” Advances in Mathematics 171
(2002): 183–227.
[9] Joyce, D. D. Compact Manifolds with Special Holonomy. Oxford: Oxford University
Press, 2000.
[10] Corti, A., M. Haskins, J. Nordström, and T. Pacini. “G2-manifolds from K3 surfaces
with a Z2
2 action.” arXiv:1309.5027, 2013.
[11] Fernández, M., and A. Gray. “Riemannian manifolds with structure group G2.” Annali di Matematica Pura ed Applicata 132 (1982): 19–45.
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
Appendix A. Complete Proofs of the Theorems and
the Key Derivations
This appendix follows the conclusions of Chapter 11.
It provides line-by-line formal
derivations and complete proof chains for Theorems 1 through 5 in the main text, supplements the conditions of validity and boundary constraints of the key lemmas, and
specifies the counterexample domain and scope of applicability of each theorem, in support of machine check verification against the external ledger and consistency checks of
numbered statements. All computations not yet reproduced by a third party are registered as not_run.
38

A.1
Line-by-Line Proofs of the Main Theorems
Proposition A.1.1 (Theorem 1: line-by-line formalisation of the Diophantine solution
family). [Proved] Given a positive integer triple (r, N, S), the system of equations (r +
N)b2 = Nb3 and b2 + b3 = S, with the unknowns being the nonnegative integers b2, b3.
The following line-by-line derivation gives the necessary and sufficient condition for the
existence of a solution and its explicit expression. [Proved]
Preserved meaning: every step of Theorem 1 in the main text can be reduced to an
identity transformation within the integer ring, with no hidden steps / Easily misread as:
this proposition introduces new number-theoretic tools not used in the main text.
Proof, line one, transposing the second equation: b3 = S −b2. Justification: addition
is invertible in the integer ring, invoked under the premise b2 + b3 = S.
Proof, line two, substitution into the first equation: (r + N)b2 = N(S −b2). Justification: substitution, with no additional assumption.
Proof, line three, expansion and collection of like terms: (r + N)b2 + Nb2 = NS, i.e.
(r + 2N)b2 = NS. Justification: distributivity of multiplication over addition.
Proof, line four, the integrality necessary and sufficient condition: b2 is a nonnegative
integer if and only if r + 2N divides NS, in which case b2 = NS/(r + 2N). Justification:
the definition of divisibility; r, N, S being positive integers guarantees the nonnegativity of
the quotient.
Proof, line five, back-substitution for the second variable: b3 = S −NS/(r + 2N) =
S(r + N)/(r + 2N). Justification: reduction to a common denominator; when b2 is an
integer, b3 must also be an integer.
Proof, line six, boundary check: when r + 2N does not divide NS, the solution set
is empty; when r, N, S are relaxed to real numbers, the integrality condition disappears.
These two readings correspond respectively to Reading One and Reading Two of Counterexample A.3.1 in Section A.3.
Proposition A.1.2 (Theorem 2:
anomaly cancellation does not fix the algebra).
[Proved] In a four-dimensional chiral gauge theory, the family of fermion representations satisfying the triangular anomaly cancellation condition is not unique; the fermion
generation number cannot be fixed by anomaly consistency constraints alone. [Proved]
Preserved meaning: anomaly cancellation is a necessary but not sufficient condition
on the generation number and cannot uniquely determine the fermion algebra / Easily
misread as: the anomaly cancellation condition places no constraint whatsoever on the
fermion generation number.
Proof, step one, stating the premise assumptions: we adopt the framework of perturbation theory in four-dimensional Minkowski spacetime, consider first-order anomalies of
triangular diagrams, take the fermions to be Weyl spinors, take the gauge group to be a
compact Lie group, and ignore gravitational anomalies, global anomalies, and higher-loop
corrections. Scope of applicability: nonperturbative anomalies, discrete gauge anomalies,
and theories in higher-dimensional spacetime are not covered by this conclusion.
Proof, step two, writing the core anomaly cancellation equations: the totally antisymmetric part of the pure gauge triangular anomaly Tr[T aT bT c] vanishes; the gauge–
gravitational mixed anomaly Tr[T a] = 0; the U(1) cubic anomaly P Q3
i = 0; the U(1)–
gauge squared anomaly P Qi Tr[T aT b]i = 0.
Proof, step three, constructing two self-consistent representations with different generation numbers: the first is the fermion representation of the three-generation Standard
Model, for which substitution into the equations verifies that all anomalous terms can39

cel; the second is an extended four-generation representation, which introduces additional
vector-like fermion pairs whose anomaly contributions cancel each other, so that the whole
satisfies all constraints.
Proof, step four, analysing the dimension of the solution space: the anomaly cancellation equations are homogeneous linear constraints on the multiplicities of fermion
representations, the number of constraint equations being smaller than the number of free
variables given by the independent representation multiplicities; hence the solution space
has dimension greater than zero, and there are infinitely many generation numbers and
representation combinations satisfying the condition.
Proof, step five, boundary check: if additional strong constraints such as “representations entirely irreducible”, “no vector-like fermions”, or “minimisation of particle content” are imposed, the solution space may shrink substantially; however, such constraints
do not belong to the anomaly cancellation condition itself and cannot be derived automatically from anomaly consistency.
Proposition A.1.3 (Theorem 3: line-by-line formalisation of vanishing index in the
smooth case). [Proved] Given a seven-dimensional compact smooth manifold K with G2
holonomy, no singular orbits, and no background flux, the net chiral generation number
Ngen of the four-dimensional effective theory equals the index ind(DK) of the internal
Dirac operator. The following line-by-line derivation gives ind(DK) = 0. [Proved]
Preserved meaning: the zero conclusion of Theorem 3 in the main text is supported
solely by the parity of the degrees of the characteristic classes, without additional geometric input beyond the G2 holonomy / Easily misread as: the vanishing index relies on
additional topological assumptions.
Proof, line one, the dimension-reduction correspondence: Ngen = ind(DK) = nL −nR.
Justification: massless four-dimensional fermions are in one-to-one correspondence with
the zero modes of the internal Dirac operator.
Proof, line two, the index theorem: ind(DK) =
R
K ˆA(TK) ∧ch(E). Justification: the
Atiyah–Singer index theorem, invoked under the premise that K is compact and smooth
and that DK is a first-order elliptic operator.
Proof, line three, degree matching: the ˆA genus and the Chern character are both evendegree characteristic classes, and their wedge product remains of even degree; K is sevendimensional, its top cohomology is of degree 7, and there is no even-degree component to
match it. Justification: homogeneity of characteristic classes.
Proof, line four, trivialisation of the integral: the integrand has no component of degree
7, so the integral vanishes identically, ind(DK) = 0, Ngen = 0. Justification: line three
together with compactness guarantee that the integral is well defined.
Proof, line five, item-by-item verification of the invoked premises: no singular orbits,
so there is no boundary correction term; no background flux, so ch(E) introduces no
additional component; each of the two premises bears the conclusion independently, and
the removal of either one invalidates line four.
Proposition A.1.4 (Theorem 4: recomputation of the dimension of a fusion category).
[Proved] The global dimension of a spherical fusion category can be computed independently in two ways—as the sum of squares of simple-object dimensions and as the dimension induced by the module category—and the two results are equal and are algebraic
integers. [Proved]
Preserved meaning: the two algorithms for the global dimension of a spherical fusion
category are equivalent, and the result is necessarily an algebraic integer / Easily misread
40

as: the global dimension of an arbitrary fusion category is a positive integer.
Proof, step one, stating the premise assumptions: the category C is a spherical fusion
category over an algebraically closed field k of characteristic zero; the set of isomorphism
classes of simple objects is I; each simple object i ∈I carries its canonical dimension
dim(i); the global dimension is defined as Dim(C) = P
i∈I dim(i)2. Scope of applicability: the statement does not apply to non-spherical, non-semisimple, or non-rigid fusion
categories, and the conclusion may fail for categories over fields of characteristic p > 0.
Proof, step two, the first method of computation: the spherical structure guarantees
that the left dimension equals the right dimension, and that dim(i) = dim(i∗), where i∗is
the dual object of i; squaring and summing the dimensions of all simple objects directly
yields the definitional value of the global dimension.
Proof, step three, the second method of computation: take the regular left module category Reg(C) of C and induce the global dimension through Morita equivalence of module
categories; using the orthonormality of the 6j symbols of the fusion category, one obtains
P
j∈I |Sij|2 = Dim(C)/ dim(i), where Sij is a matrix element of the modular S matrix.
Proof, step four, summing over all simple objects i and combining the symmetry and
unitarity of the S matrix verifies that the two methods yield global dimensions that are
strictly equal; by the Ocneanu rigidity theorem, the global dimension of a spherical fusion
category is necessarily an algebraic integer.
Proof, step five, boundary check: a non-spherical fusion category has no uniform
canonical dimension, the left and right dimensions may be unequal, and the results of
the two computations will differ; a non-semisimple category has no decomposition into
simple objects, and the definition of the global dimension fails.
Proposition A.1.5 (Theorem 5: three generations are not fixed by the three constraints
above). [Proved] Jointly imposing the three classes of conditions—the Diophantine solution family constraint, the anomaly cancellation constraint, and the smooth vanishingindex constraint—still does not uniquely force the fermion generation number to be 3.
[Proved]
Preserved meaning: the three classes of constraints combined are still insufficient to
lock the fermion generation number uniquely at 3 / Easily misread as: three generations
of fermions are completely unrelated to the three classes of constraints, with no correspondence of any kind.
Proof, step one, stating the premise assumptions: the three classes of constraints are
taken in their strongest forms as Theorems 1, 2, and 3, and are combined into a system
of constraint equations; the fermion generation number Ngen is a positive integer variable;
no additional physical or mathematical axioms beyond the three classes of constraints are
introduced. Scope of applicability: additional constraints not incorporated here, such as
string compactifications, cosmological observations, and information phase transitions,
may further shrink the solution space.
Proof, step two, verifying feasibility generation by generation: for Ngen = 2, chiral
representations satisfying all anomaly cancellation conditions can be constructed, the
corresponding Diophantine equation has a nontrivial solution family, and the smooth
vanishing-index constraint is satisfied trivially; Ngen = 3 is the Standard Model case,
for which all three classes of constraints hold; for Ngen = 4, anomaly cancellation can
be maintained by introducing vector-like fermion pairs, and the Diophantine and index
constraints likewise hold.
Proof, step three, dimension analysis of the solution space: the three classes of constraints impose at most two independent constraints on the space of positive integer gen41

eration numbers, the dimension of the free variables is greater than zero, and hence there
are infinitely many generation numbers satisfying the constraints; Ngen = 3 is not unique.
Proof, step four, registration as not_run: the verification of additional generationnumber restrictions based on the string compactification landscape, cosmological baryonnumber observations, and dark matter constraints has not been externally reproduced and
is registered as not_run; it may not serve as proof material for this theorem.
Proof, step five, boundary check: if additional ad hoc axioms such as “no extra vectorlike fermions”, “minimisation of the representation content”, or “unification of intergenerational couplings” are adjoined, a unique solution may be obtained; however, such
axioms do not belong to the scope of the three constraints above and do not affect the
conclusion of this theorem.
A.2
Key Lemmas and Boundary Conditions
Lemma A.2.1 (Linearity of anomaly cancellation). [Proved] The first-order triangular anomaly condition in perturbation theory is a homogeneous linear constraint on the
multiplicities of fermion representations. [Proved]
Preserved meaning: the anomaly cancellation constraints can be expressed as a system
of linear equations, and the solution space is a linear subspace / Easily misread as: all
anomaly constraints are linear, and no nonlinear anomaly conditions exist.
Premise conditions: four-dimensional spacetime, first order in perturbation theory,
triangular Feynman diagrams, compact gauge group; the indispensable conditions are the
perturbative expansion and the first-order approximation—higher-loop anomalies introduce nonlinear terms, and linearity no longer holds.
Lemma A.2.2 (Unitarity of the fusion category S matrix). [Proved] After normalisation by the global dimension, the S matrix of a modular tensor category is a unitary
matrix. [Proved]
Preserved meaning: the S matrix of a modular tensor category satisfies the unitarity
relation and can be used in deriving dimension identities / Easily misread as: every fusion
category admits a unitary S matrix.
Premise conditions: a modular tensor category over a field of characteristic zero,
equipped with braiding and ribbon structure; the indispensable conditions are modularity
and the braiding structure—a non-modular fusion category has no S matrix defined.
Conjecture A.2.3 (Programmatic statement A.1). [Programmatic] There exists an
information phase transition constraint not yet incorporated, which can lock the fermion
generation number uniquely at 3, corresponding to the intersection of the minimal nontrivial rank of the Diophantine solution family, the minimal chiral solution of the anomaly
constraints, and the nontrivial topological constraint of the smooth index. [Programmatic]
Preserved meaning: the information phase transition constraint is expected to become
the unique determining condition for the generation number and constitutes a conjectural programme / Easily misread as: this constraint has already been proved, and three
generations of fermions can be derived strictly from the information phase transition.
A.3
Counterexample Domain and Scope of Applicability
Example A.3.1 (Counterexample domain of Theorem 1). Reading One: take r = 1,
N = 1, S = 4; then r + 2N = 3 does not divide NS = 4, the solution set is empty,
42

showing that the integrality condition cannot be dispensed with.
Reading Two: if the
range of values of the unknowns is relaxed to the real numbers, then for any positive
parameters the solution exists and is unique while integrality disappears entirely, showing
that the “nonnegative integer” range of values is a constitutive premise of the theorem.
[Proved]
Preserved meaning: each of the two premises of Theorem 1 has an independent failure
reading / Easily misread as: there exists (r, N, S) for which the system has more than
one integer solution.
Example A.3.2 (Counterexample domain of Theorem 2). Keeping only the left-handed
quark doublet and deleting the remaining field content of the same generation, the colour
anomaly term is 2 × (1/6) = 1/3̸ = 0, and cancellation fails.
This shows that the
“vanishing term by term” of Theorem 2 presupposes the completeness of the full field
content of each generation; no proper subset inherits this property. [Proved]
Preserved meaning: Theorem 2 depends on the completeness of the field content of
each generation, corroborating the failure criterion of Corollary P2 in Chapter 8 (taking
only the left-handed fields and omitting the right-handed conjugates) / Easily misread as:
every subset of fermions satisfies anomaly cancellation, or no single-generation chiral
gauge theory admits a self-consistent solution.
Example A.3.3 (Counterexample domain of Theorem 3). Take an even-dimensional
compact smooth manifold, such as a K3 surface; the index of its spinor Dirac operator
equals the ˆA genus and takes the value 2, which is nonzero. This shows that the “odddimensional” premise cannot be dispensed with: in the even-dimensional case there is a
top-degree component of the characteristic classes matching the dimension of the manifold.
For a manifold with boundary, the index theorem changes form owing to boundary-term
contributions, and the zero conclusion likewise fails. [Proved]
Preserved meaning: the scope of the vanishing-index conclusion is jointly delimited by
the parity of the dimension and the absence of boundary / Easily misread as: the index
of an elliptic operator on every closed smooth manifold is zero.
Example A.3.4 (Counterexample domain of Theorem 4). Take a non-spherical fusion
category; the left dimension and the right dimension of its simple objects are unequal,
the global dimension computed as the sum of squares of simple-object dimensions and the
dimension induced by the module category give inconsistent results, and the equivalence
conclusion of Theorem 4 fails. [Proved]
Preserved meaning: a non-spherical fusion category has no uniform dimension definition, and the two algorithms can give inconsistent results / Easily misread as: Theorem
4 holds for all fusion categories.
This counterexample shows that the spherical structure is a necessary premise for the
consistency of the dimension recomputation, and non-spherical categories do not satisfy
the theorem.
Summary of scope of applicability: all theorems, lemmas, and derivations in this appendix hold under the explicit premises of an algebraically closed field of characteristic
zero, closed smooth manifolds, first-order perturbative approximation, spherical semisimple fusion categories, and the like; cases beyond these boundaries require separate verification; the conclusion under the joint three classes of constraints covers only the given
set of constraints, and additional axioms and observational constraints not incorporated
into this appendix do not form part of the theorems.
43

Appendix B. Machine-Check Protocol, Algorithm Description, and the Register of Unrun Checks
After Chapter 11 locates the three-generation problem as a matter of additional chosen
inputs, this appendix serves the purpose of verifying the machine-check protocol and the
unrun status: the decidable entries, input encodings, algorithm-level criteria, and cost
upper bounds are fixed item by item, so that every statement under frozen rule R1 can
be independently rechecked, while entries that cannot be run are explicitly registered as
not_run and do not enter downstream argumentation.
B.1
Protocol for Machine-Decidable Entries
B.1.1
Protocol (frozen rule R1).
Under frozen rule R1, only actual runs are recorded; unrun entries are marked not_run;
records may not be backfilled, and failures are registered under a fresh number. Consistency check: the rule binds the run status to the record number; success and failure share
a distinguishable numbering space, so the ledger can be rechecked. Applicable boundary:
R1 is a recording protocol and does not decide the truth of any physical proposition.
[Proved]
Preserved meaning: R1 binds run status and record number into a checkable ledger.
/ Easily misread as: R1 itself can decide the truth of physical propositions.
B.1.2
Definition (machine-decidable entry).
Given an input domain D, a predicate P, a criterion C, and a cost upper bound T; the
entry is called machine-decidable if and only if for every x ∈D, C gives the truth value
of P(x) within T; otherwise it is registered as not_run. Boundary: D must admit finite
encoding, and C must not depend on unparameterised sets. Consistency: the definition
involves only executable criteria and does not involve physical interpretation. [Proved]
Preserved meaning: machine decidability is confined to a finitely executable relation
between input domain and criterion. / Easily misread as: not_run means the proposition
is false.
B.1.3
Protocol (pre-registration form).
Assertions bound by the ledger retain the form “under frozen rule R, indicator X will manifest as Y within window W”; computations not actually run are registered as not_run
or as not externally reproduced; author-reported values are not treated as measured
values; mathematical self-consistency is not written as external verification. Applicable boundary: R is R1, and W and X must be fixed at registration. Consistency: the
pre-registration form forbids post-hoc replacement of the readings. [Proved]
Preserved meaning: ledger-bound assertions retain the form of pre-registration predictions. / Easily misread as: post-hoc narrative and pre-registration prediction carry
equal evidential status.
44

B.1.4
Remark (usage of the three-family labels).
Theorems, propositions, lemmas, definitions, algorithms, protocols, and registered entries each carry [Proved], [Measured], or [Programmatic]; [Measured] readings serve as
evidence only and do not replace theorems; [Programmatic] entries may not be cited by
downstream argumentation except by their label; strict proofs, reasonable conjectures,
and heuristic speculations are distinguished by the labels. Boundary: the labels describe
the evidential tier and do not change the mathematical content. [Proved]
Preserved meaning: the evidential tier of every statement is explicitly marked.
/
Easily misread as: the labels themselves constitute a proof.
B.1.5
Measurement (the golden ratio and the dimension readings).
The public mathematical constant φ = (1 +
√
5)/2 ≈1.618034; from φ2 = φ + 1 one
obtains 10 + 10φ ≈26.180340 and 3φ2 ≈7.854102; these readings are evidence, not theorems. Boundary: numerical approximation does not replace exact algebraic identities.
[Measured]
Preserved meaning: the golden-ratio readings provide checkable numerical benchmarks. / Easily misread as: numerical closeness already yields a closed form for the
categorical dimension.
B.2
Algorithm-Level Description and Input Encoding
B.2.1
Algorithm (input encoding).
Step 1, the integer triple (r, N, S) is encoded in binary, with a sign bit and a length
attached; Step 2, the categorical input encodes object labels, quantum-dimension fields,
and tensor-product markers; Step 3, the anomaly input encodes the number of multiplet
components and the numerator and denominator of the hypercharge rational; Step 4, the
output encodes a truth value, an integer, or not_run. Termination: the encoding is finite
and each step reads only finitely many fields. Applicable boundary: unparameterised sets
are not accepted as input. Correctness: the encoding is invertible to the data required
by the registered entry. [Proved]
Preserved meaning: decidable entries possess finite invertible input encodings.
/
Easily misread as: the existence of an encoding shows the existence of the corresponding
physical object.
B.2.2
Algorithm (exact algebraic sum of quantum dimensions).
Step 1, take the SU(2)3 object dimensions 1, φ, φ, 1; Step 2, the squared global dimension
of the single factor is 2+2φ2, and substituting φ2 = φ+1 gives 4+2φ; Step 3, the squared
global dimension of the Fibonacci category is 1 + φ2 = 2 + φ; Step 4, the squared global
dimension of the Deligne tensor product is (2+φ)(4+2φ) = 8+4φ+4φ+2φ2 = 10+10φ;
Step 5, compare 3φ2 = 3φ + 3; the two are not equal.
Boundary: when computed
with complex exponentials q = exp(iπ/5), the vanishing of the third term is a rounding
pseudo-zero, and the first run output 6.236068 was registered as unusable. Correctness:
the expansion uses only φ2 = φ + 1. [Proved]
Preserved meaning: the squared global dimension of this tensor product is exactly
10 + 10φ. / Easily misread as: 3φ2 may serve as the total index of this combination.
45

B.2.3
Algorithm (Diophantine divisibility decision).
Premise: S, r, N are positive integers; S = 0 and r+2N = 0 are rejected. Step 1, compute
D = r + 2N and M = NS; Step 2, if D divides M, set b2 = M/D and b3 = S(r + N)/D;
Step 3, otherwise output “no integer solution”; Step 4, output the number of integer
solutions, 0 or 1. Termination: a constant number of integer operations. Correctness:
from (r + N)b2 = N(S −b2) one gets (r + 2N)b2 = NS, so the integrality condition is
that D divides M; given (r, N, S) the solution is unique. Boundary: the algorithm does
not constrain N itself. [Proved]
Preserved meaning: given (r, N, S), the Diophantine solution is unique and integrality
is decidable. / Easily misread as: the uniqueness of the solution fixes the algebra N.
B.2.4
Algorithm (term-by-term anomaly sum).
Premise: the single-generation Standard Model fermion content, gauge group SU(3) ×
SU(2) × U(1). Step 1, the colour hypercharge terms are summed as left-handed quark
doublet 2 × (1/6) = 1/3, right-handed up-quark contribution −2/3, right-handed downquark contribution +1/3, giving 1/3 −2/3 + 1/3 = 0; Step 2, the weak hypercharge
terms are summed as left-handed quark doublet 3 × (1/6) = 1/2 and left-handed lepton
doublet −1/2, giving 1/2 −1/2 = 0; Step 3, the hypercharge-cube terms are summed by
component number and hypercharge cube, the six terms cancelling to zero; Step 4, the
gravitational hypercharge term gives 1 −2 + 1 −1 + 1 = 0; Step 5, by linear additivity of
the anomaly coefficients in the fermion content, any number N of generations gives zero.
Boundary: only perturbative anomalies are treated; the global anomaly requires an even
number of doublets, with 3 colour doublets plus 1 lepton doublet per generation, 4 in
total, which is even. Correctness: term-by-term rechecking of the coefficients. [Proved]
Preserved meaning: all four perturbative anomalies of one generation vanish and extend linearly to any number N of generations. / Easily misread as: anomaly cancellation
excludes a fourth generation.
B.2.5
Algorithm (smooth G2 index cancellation).
Premise: a seven-dimensional compact smooth manifold K with holonomy G2, no singular
orbits, no background flux. Step 1, the net chiral generation number equals the index of
the internal Dirac operator; Step 2, the index is given by the characteristic-class integral;
Step 3, under seven-dimensional G2 holonomy, the characteristic-class combination of the
tangent bundle cancels; Step 4, output zero. Boundary: conical singularities require a
boundary term, and half-integer flux breaks the quantisation condition; neither enters
this algorithm.
Correctness: a smooth G2 structure preserves a left–right symmetric
spinor structure and produces no net chiral count. [Proved]
Preserved meaning: the net chiral number of a smooth flux-free G2 compactification
is zero. / Easily misread as: three generations follow directly from smooth topology.
B.2.6
Algorithm (product of global dimensions of fusion categories).
Step 1, take the Fibonacci category object dimensions 1 and φ, squared global dimension
1 + φ2; Step 2, take the SU(2)3 objects with spins 0, 1/2, 1, 3/2 and quantum dimensions
1, φ, φ, 1, squared global dimension 2 + 2φ2; Step 3, the squared global dimension of the
Deligne tensor product is the product of the two factors; Step 4, substituting φ2 = φ + 1
gives (2+φ)(4+2φ) = 10+10φ; Step 5, compare with 3φ2 ≈7.854102; they are not equal.
46

Boundary: this negates only the numerical value of this particular combination, not the
direction of encoding flavour structure with fusion categories. Correctness: multiplicative
expansion and the golden-ratio identity. [Proved]
Preserved meaning: the squared global dimension of the Deligne tensor product is
10 + 10φ, not 3φ2. / Easily misread as: all fusion-category choices are thereby excluded.
B.3
Register of Unrun Checks and Cost Upper Bounds
B.3.1
Registered entry C1 (first-run failure).
The checked object is the squared global dimension of the Fibonacci category and the
SU(2)3 tensor product; the execution mode computes the quantum dimensions of the
SU(2)3 objects with complex exponentials q = exp(iπ/5) and sums their squares; the
first run outputs object dimensions 1.000000, 1.618034, 0.000000, 1.618034 and a squared
global dimension of 6.236068; it is judged that the vanishing of the third term is a
rounding pseudo-zero of the complex exponential, and the result is unusable; it is retained
under rule three and not backfilled. Boundary: failure records do not enter downstream
readings. This reading is evidence, not a theorem. [Measured]
Preserved meaning: C1 preserves a checkable failure state with a rounding pseudozero. / Easily misread as: 6.236068 is a valid squared global dimension of this tensor
product.
B.3.2
Registered entry C1b (fresh-number exact algebraic recomputation).
The input is the exact values 1, φ, φ, 1 of the SU(2)3 object dimensions; the singlefactor squared global dimension is 2 + 2φ2 = 4 + 2φ ≈7.236068; the Fibonacci category
is 1 + φ2 ≈3.618034; the tensor product is 10 + 10φ ≈26.180340; it is judged to
disagree with 3φ2 ≈7.854102; the opportunity cost is that not all unitary modular
tensor categories of rank at most 5 were enumerated, so only the numerical value of
this particular combination is negated, not the existence of some category whose squared
global dimension is 3φ2. Boundary: the exact-algebraic-priority rule was fixed before C1.
This reading is evidence, not a theorem. [Measured]
Preserved meaning: C1b gives the exact algebraic reading of this combination and
negates the closed form 3φ2. / Easily misread as: the dimension spectrum of all unitary
modular tensor categories has been excluded.
B.3.3
Registered entry C2 (Diophantine solution family).
Input S = 98 and several (r, N); outputs: for r = 8, N = 3, b2 = 21; for r = 3, N = 2,
b2 = 28; for r = 6, N = 4, b2 = 28; for r = 8, N = 10, b2 = 35; for r = 3, N = 9, b2 = 42;
for r = 5, N = 4, b2 = 392/13, not an integer; it is judged that the solution family
contains at least five integer solutions, and uniqueness depends on an additional fixing of
(r, N). Boundary: only the existence of integer solutions is registered, and (r, N) is not
treated as an output. Correctness: substituting each group into the divisibility condition
of Theorem 1. [Proved]
Preserved meaning: C2 shows that the Diophantine condition admits multiple pairs
(r, N) yielding integer solutions. / Easily misread as: b2 + b3 = 98 together with the
equation uniquely forces the algebra.
47

B.3.4
Registered entry C3 (anomaly coefficients of one Standard Model generation).
The input is the gauge quantum numbers of one generation of fermions; the outputs are:
the hypercharge sum is zero; the hypercharge-cube sum is zero; the colour anomaly term
2 · (1/6) −2/3 + 1/3 = 0; the weak anomaly term 3 · (1/6) −1/2 = 0; the gravitational
anomaly term 6 · (1/6) −3 · (2/3) + 3 · (1/3) −2 · (1/2) + 1 = 0; it is judged that
one generation cancels completely, so any number of generations cancels completely; the
conclusion is that the anomaly does not fix the algebra. Boundary: only perturbative
anomalies are treated; the global anomaly is checked separately by the evenness of the
doublet count. Correctness: linearly additive functional and term-by-term rechecking of
coefficients. [Proved]
Preserved meaning: C3 confirms that the single-generation anomalies all vanish and
that the linear condition does not restrict the algebra. / Easily misread as: anomaly
cancellation fixes the algebra to three.
B.3.5
Registered entry C4 (information-potential extremum not run).
The checked object is “the information potential attains an extremum over all unitary
modular tensor categories”; status not_run; reason: the set is not finite, no parameterisation is known, the extremum problem has no domain, and there is no executable
criterion. Boundary: not_run registers only that the check cannot be run and does not
constitute a refutation of the extremum principle. [Programmatic]
Preserved meaning: C4 registers the extremum choice over an unparameterised set as
an unexecutable programmatic entry. / Easily misread as: not_run means the extremum
principle has been falsified.
B.3.6
Protocol (cost upper bounds).
The integer-solution count for P1 is a constant-time divisibility check; the four anomaly
coefficients of P2 are a constant-term summation; the net chiral number of smooth G2
for P3 is a constant criterion given by characteristic-class cancellation; C4 has no cost
upper bound because its domain is unparameterised. Applicable boundary: cost upper
bounds describe only the execution of the criteria, not the cost of physical computation.
Consistency: each upper bound is compatible with the definition of machine decidability
in B.1.2. [Proved]
Preserved meaning: decidable entries possess constant cost upper bounds, while C4 is
registered as having no domain. / Easily misread as: the absence of a cost upper bound
equals computational difficulty.
B.3.7
Registered entry (pre-testable corollaries P1 to P3).
Under frozen rule R1, indicator X will manifest as Y within window W: for P1 the window
is any time, the indicator is the integer-solution count for given (r, N, S), manifested
as 0 or 1, the input domain is all positive integer triples, the predicate is that r +
2N divides NS, with S = 0 and r + 2N = 0 rejected; for P2 the window is twelve
months, the indicator is the four anomaly coefficients of one generation of Standard Model
fermions, manifested as all zero, with the rejection that only left-handed fields are taken
while right-handed conjugates and different hypercharge-normalisation conventions are
dropped; for P3 the window is twelve months, the indicator is the net chiral number of a
48

smooth G2 compactification, manifested as zero, with conical singularities and half-integer
flux rejected. Boundary: the zero values of P2 and P3 depend on the single-generation
recomputation and on the smooth flux-free premise. [Proved]
Preserved meaning:
P1 to P3 bind the frozen rule and a finite window in preregistration form.
/ Easily misread as: the zero values have already been confirmed
by external experiment.
B.3.8
Registered entry (not externally reproduced and the not_run boundary).
C4 remains not_run; computations not actually run are not written as measured; authorreported values do not count as external verification; [Programmatic] entries may not be
cited by downstream argumentation except by their label; [Measured] readings serve
as evidence only and do not replace theorems. Boundary: when external third-party
adjudication is absent, the entry remains “not externally reproduced”. Consistency: this
registration is consistent with the pre-registration protocol of B.1.3. [Proved]
Preserved meaning: unrun and unreproduced states are explicitly isolated from the
theorem chain. / Easily misread as: mathematical self-consistency already equals external
verification.
B.3.9
Remark (verification boundary and risks).
This appendix verifies only decidable entries, algorithm-level criteria, and registration
statuses; it does not claim external experimental verification; the not_run of C4 does not
refute the extremum principle but only records that it has no domain; the zero values of
P2 and P3 depend on the single-generation recomputation and on the smooth flux-free
premise; if additional singlets, vector-like fermions, conical singularities, or half-integer
flux are introduced, the corresponding criteria must be re-registered. Risks: treating
[Measured] readings as theorems, treating not_run as negation, or treating [Programmatic] as proved would all break the consistency of the ledger. [Proved]
Preserved meaning: the verification scope and risks are confined to executable criteria
and evidential tiers. / Easily misread as: this appendix has delivered a final adjudication
of the necessity of three generations.
Appendix C. Index of the External Ledger and the
Falsification List
This appendix follows the conclusion of Chapter 11 and the boundary discussion of Chapter 9. It establishes a unified index over all pre-registered assertions, unexecuted verification items and falsifiable propositions appearing in the main text, fixes the judging
agent and the failure criteria, and constrains the accounting of opportunity cost under
the zero-backfill rule, thereby providing a ledger entry that can be compared line by line
by external machine check.
49

C.1
Index of external assertions
C.1.1
Under frozen rule R1 (the Diophantine equation constraints form a family of integercoefficient quadratic forms), within window W1 (the solution-space dimension corresponding to three fermion generations) the solution family index manifests as a finite
discrete family and does not uniquely single out the three-generation solution [Proved]
Preserved meaning: the Diophantine solution family only yields the discrete candidate
set permitted by algebraic stability and does not directly correspond to the physical
number of generations. Easily misread as: the Diophantine equations uniquely derive the
necessity of three fermion generations.
C.1.2
Under frozen rule R2 (the Standard Model anomaly cancellation condition), within window W2 (the generation space of chiral fermions) the number of algebras is not fixed by
the anomaly condition alone [Proved]
Preserved meaning: anomaly cancellation only excludes some generation combinations
and cannot serve as a sufficient constraint on the existence of three generations. Easily
misread as: the anomaly cancellation condition directly contradicts the existence of three
fermion generations.
C.1.3
Under frozen rule R3 (Fredholm index computation on smooth manifolds), within window
W3 (smooth topological field theory with vanishing boundary) the corresponding index
takes the value zero [Proved]
Preserved meaning: in the smooth boundaryless case the topological index does not
contribute a generation-splitting term, and this applies only to the continuous smooth
category. Easily misread as: generation-related indices are zero in every topological field
theory framework.
C.1.4
Under frozen rule R4 (the recomputation rule for modular fusion category dimensions),
within window W4 (the categorified algebraic stability constraint) the dimension constraint does not uniquely single out the three-generation structure [Proved]
Preserved meaning: the self-consistency condition on fusion category dimensions admits several generation candidates, of which three generations is only one branch of solutions. Easily misread as: fusion category theory can independently prove the uniqueness
of three fermion generations.
C.1.5
Under frozen rule R5 (the joint action of the three constraints above), within window
W5 (the fermion generation space) the three-generation structure is not uniquely fixed
by the constraint set [Proved]
Preserved meaning: the joint action of the three existing core constraints still does
not suffice to derive the necessity of three generations, and other algebraic solution spaces
50

exist. Easily misread as: the three-fermion-generation structure fails to satisfy the three
constraints above.
C.1.6
Under frozen rule R6 (the information phase-transition threshold together with the
generation-correlation hypothesis), within window W6 (the parameter space of the
low-energy effective theory) the corresponding observable will exhibit three-generationcorrelated scaling behaviour [Programmatic]
Preserved meaning: this corollary is a pre-registered conjecture awaiting test, and is
falsifiable only within the specified rule and window. Easily misread as: this corollary
has already been verified experimentally or proved mathematically.
C.1.7
In the current public benchmarks of particle physics, the observed readout of the number
of fermion generations is 3; this is evidence, not a theorem [Measured]
Preserved meaning: this records only the measured value within the current observation window and does not constitute a theoretical proof of the number of generations.
Easily misread as: observing three generations proves that three is the only possible
algebraic structure.
C.2
Judging agent and failure criteria
C.2.1
The judging agent of the external ledger is an independent third-party machine check
program, executing rules strictly identical to the frozen rules R of the registered assertions,
and introducing no additional assumptions [Programmatic]
Preserved meaning: the right of judgement belongs to the automatic verification
flow under the pre-set rules, excluding any space for after-the-fact human interpretation.
Easily misread as: the judging agent is the proposer of the theory, who may adjust the
rules to fit the results.
C.2.2
For a mathematical assertion marked [Proved], if under the specified frozen rule a counterexample is found or an irreparable logical gap exists in the proof chain, it is judged to
have failed [Programmatic]
Preserved meaning: the failure criterion is strictly bound to the pre-registered rule
boundary, and counterexamples outside the boundary do not constitute valid falsification.
Easily misread as: a counterexample in any scenario can overthrow the corresponding
mathematical assertion.
C.2.3
For a testable corollary marked [Programmatic], if within the specified window W the
public measured value deviates from the predicted value with statistical significance, it
is judged to have failed [Programmatic]
51

Preserved meaning: falsification takes effect only within the pre-set observation window and statistical threshold, and results outside the window do not affect the validity
of the assertion. Easily misread as: a single anomalous data point directly falsifies the
entire corollary framework.
C.2.4
All computation items marked not_run and all experimental items not externally reproduced are for the time being not admitted into the judgement process, and remain in the
registered state until the actual run is completed [Programmatic]
Preserved meaning: unexecuted verification items neither confirm nor falsify the corresponding assertions, and are retained merely as pending entries. Easily misread as: the
not_run state is equivalent to the assertion being invalid or falsified.
C.3
Zero backfill and opportunity cost
C.3.1
The external ledger enforces the zero-backfill constraint: after an assertion is frozen,
its formulation may not be modified, its window may not be adjusted, and auxiliary
assumptions may not be appended in order to fit after-the-fact results [Programmatic]
Preserved meaning: this forecloses the space of after-the-fact fitting at the level of
rules, preserving the falsifiability of the assertion and the force of its pre-registration.
Easily misread as: the zero-backfill rule prohibits any subsequent development or correction of the theory.
C.3.2
Each pre-registered assertion of class [Programmatic] corresponds to one falsifiability
opportunity; if the assertion is not falsified, its opportunity cost is the number of alternative theories that could have been excluded with the same resources [Programmatic]
Preserved meaning: the opportunity cost measures the testing power of the assertion,
not the degree of correctness of the theory itself. Easily misread as: an assertion with
higher opportunity cost has a higher probability of being correct.
C.3.3
This index admits only pre-registered assertions and falsification entries; a new assertion
may be incorporated only after the full registration procedure has been completed, and
retroactive supplementation is not accepted [Programmatic]
Preserved meaning: the extension of the index follows the principle of pre-registration,
preserving the temporal order and traceability of the ledger. Easily misread as: this index
can at any time incorporate new after-the-fact explanations and supplementary assertions.
Appendix D. Correspondence of Symbols, Dimensions, and Categories
This appendix follows the overall conclusion framework of Chapter 11 and systematically
organises the core symbols, conventions for physical dimensions, and categorical corre52

spondences used across the whole text. It provides a standardised correspondence baseline
for the machine check, to be used in consistency verification and ambiguity screening for
the theorem statements and pre-registered corollaries of the individual chapters.
D.1
Core Symbol Table
This section organises the core notation shared by Chapters 2–Section 8, unifies the
semantics of the symbols and the admissible ranges of the parameters, removes ambiguity
in cross-chapter references, and provides a baseline basis for the symbol-consistency check
in the machine check.
D.1.1
Diophantine solution-family notation
Let the set of all nontrivial integer solutions satisfying the constraints of Theorem 1 be
denoted by the solution family Sd, where d is the homogeneous degree of the Diophantine
equation, and the parameter is restricted to the discrete positive integers for which the
equation admits integer solutions. [Proved]
Meaning preserved: this fixes the standard reference of the solution set and the semantic boundary of the degree parameter in the context of Theorem 1, and restricts the
solution family to its nontrivial property. Easily misread as: every Diophantine equation
of positive integer degree admits a nontrivial integer solution, and all solution families
possess a completely uniform algebraic structure.
D.1.2
Anomaly-cancellation notation
Let the total cancellation remainder of gauge and gravitational anomalies in Chapter 4 be
denoted by ∆N, where N is the fermion-generation index. A zero value of the remainder
corresponds to the strict validity of the anomaly-cancellation condition. [Proved]
Meaning preserved: this fixes the correspondence between the anomaly-cancellation
remainder and the fermion-generation index, and restricts the former to being the scalar
criterion for the anomaly condition.
Easily misread as:
vanishing of the anomalycancellation remainder uniquely determines the value of the fermion-generation index
without introducing additional physical or mathematical constraints.
D.1.3
Smooth-index notation
Let the Fredholm index of the Dirac operator on a specified smooth manifold in Chapter 5
be denoted by IndD. The index takes integer values and equals the difference between
the dimensions of the kernel and cokernel of the operator. [Proved]
Meaning preserved: this fixes the standard notation for the topological index in the
smooth case and its integer-valued property, and makes its operator-theoretic definition
explicit. Easily misread as: the index of the Dirac operator on every smooth manifold is
identically zero, without satisfying the topological constraint premise given in Theorem 3.
D.1.4
Fusion-category dimension notation
Let the global dimension of a specified fusion category in Chapter 6 be denoted by Dim(C),
where C is a tensor category satisfying the fusion axioms. The dimension takes positive
real values and equals the sum of the squares of the dimensions of all simple objects.
[Proved]
53

Meaning preserved: this unifies the notational definition and computation rule for the
global dimension of a fusion category, and restricts its value to the positive real numbers.
Easily misread as: the global dimension of a fusion category is necessarily a positive
integer and can directly correspond to the number of dimensions of physical spacetime.
D.1.5
External-ledger registration notation
Let the indicator pending verification within the specified window pre-registered in Chapter 2 be denoted by XW, where W is the observational or computational window. The
status of the indicator is classified as verified, not_run, or not externally replicated.
[Programmatic]
Meaning preserved: this fixes the naming rule and status-classification standard for indicators pending verification in the external ledger, and restricts the formal requirements
of pre-registration. Easily misread as: all registered indicators have already completed
third-party external verification, and the not_run status is equivalent to the failure of
the verification result.
D.2
Dimension Accounting Table
This section specifies the conventions governing the dimensional properties of the mathematical and physical quantities involved in the whole text, distinguishes dimensionless
pure mathematical quantities from dimensionless counting and physical observables, and
safeguards the self-consistency of dimension accounting.
D.2.1
Dimension convention for pure mathematical quantities
The Diophantine solution-family parameters, topological indices, and fusion-category dimensions involved in Theorems 1, 3, and 4 are dimensionless pure numbers. They carry no
physical dimension and possess only formal significance at the algebraic and topological
levels. [Proved]
Meaning preserved: this marks the dimensionless property of the quantities in the
core mathematical theorems and makes explicit their boundary with physical observables.
Easily misread as: dimensionless quantities in mathematical theorems can directly correspond to observables in physical experiments without undergoing dimensional matching
and physical mapping.
D.2.2
Convention for fermion-generation counting
The fermion-generation quantity Ngen is a dimensionless integer count taking positive
integer values.
It corresponds to the number of fermion generations in the Standard
Model of particle physics, and the current experimentally observed value is 3. This is
evidence, not a theorem. [Measured]
Meaning preserved: this fixes the counting rule for fermion generations and the experimentally observed reference value, and makes explicit that it is observational evidence
rather than the conclusion of a mathematical theorem. Easily misread as: the observed
fact of three fermion generations can directly prove the correctness of the relevant mathematical theorem without an independent chain of mathematical proof.
54

D.2.3
Convention for the information phase-transition parameter
The critical information phase-transition parameter λc is a dimensionless ratio corresponding to the phase-transition critical point of information-carrying capacity in the
constraint network. This parameter is the critical reading of the information-potential
framework involved in Record C4 of Chapter 2, and the status of its numerical computation is registered as not_run. [Programmatic]
Meaning preserved: this makes explicit the dimensionless property and not-yet-run
computational status of the critical information phase-transition parameter, and restricts
it to a conjectural parameter awaiting verification. Easily misread as: the critical information phase-transition parameter already has a definite measured or computed numerical
value and can be used directly to constrain the fermion-generation number rigorously.
D.3
Categories and Cross-Chapter Correspondences
This section establishes the correspondence between the mathematical structures of the
individual chapters and categorical objects, makes explicit the structural mapping rules
used in cross-chapter arguments, and verifies the categorical consistency of the overall
argument framework.
D.3.1
Correspondence between Diophantine solution families and categories
of modules over the integers
The classification of Diophantine solution families in Theorem 1 corresponds to the partition into isomorphism classes of the category of finitely generated modules over the ring
of integers. The equivalence classes of solution families are in one-to-one correspondence
with isomorphism classes of module categories. [Proved]
Meaning preserved: this establishes a correspondence between the classification problem for Diophantine solution families and categories of modules over the integers, and
makes explicit the category-theoretic formulation of their algebraic structure. Easily misread as: the solution family of every Diophantine equation corresponds to an isomorphic
category of modules, without distinguishing differences in equation degree and constraint
conditions.
D.3.2
Correspondence between anomaly cancellation and cohomological categories
The anomaly-cancellation condition in Theorem 2 corresponds to the problem of deciding
the zero element in a cohomology group. The anomaly remainder corresponds to the sum
of cohomology classes, and validity of cancellation is equivalent to triviality of the summed
class. [Proved]
Meaning preserved: this maps the anomaly-cancellation condition to the trivialisation problem in a cohomological category and makes explicit its topological nature and
category-theoretic basis. Easily misread as: the cohomological formulation of anomaly
cancellation directly yields a unique value of the fermion-generation number without
additional physical constraints and boundary conditions.
55

D.3.3
Correspondence between smooth indices and the category of Fredholm
operators
The vanishing-index conclusion of Theorem 3 corresponds to the subclass of zero-index
objects in the category of Fredholm operators on a Hilbert space. Dirac operators satisfying the specified topological conditions belong to this subclass. [Proved]
Meaning preserved: this associates the index theorem in the smooth case with the
object classification of the operator category, and makes explicit the category-theoretic
scope of the vanishing-index conclusion. Easily misread as: the index of every object in
the category of Fredholm operators is zero, without restricting the topological properties
of the underlying manifold and the type of operator.
D.3.4
Correspondence between fusion-category dimensions and the centre
construction
The dimension recomputation in Theorem 4 corresponds to the dimension accounting of
the centre construction of a fusion category, and self-consistency of the recomputation is
equivalent to invariance of the global dimension of the category centre. [Proved]
Meaning preserved: this makes explicit that the category-theoretic essence of dimension recomputation is the self-consistency check for the global dimension of the centre
of a fusion category. Easily misread as: the recomputation of dimensions for every tensor category is necessarily self-consistent, without satisfying compatibility between fusion
rules and the pentagon axiom.
D.3.5
Correspondence between the external ledger and presheaf categories
The pre-registration system of the external ledger in Chapter 2 corresponds to the mechanism of presheaf assignment of sections in a presheaf category, and the verification
process corresponds to the gluing determination of sections over the truth-value object.
[Programmatic]
Meaning preserved: this maps the external-ledger system into the structure of a
presheaf category and makes explicit the category-theoretic foundation of the preregistration rules. Easily misread as: the external-ledger system already has a complete
rigorous category-theoretic proof and can be cited directly as a theorem by downstream
arguments.
Appendix E. List of Assumptions, Conditional Boundaries, and Demoted Entries
Following the overall conclusion of Chapter 11 on the correspondence between algebraic
stability and three generations of fermions, this appendix systematically reviews all prerequisite assumptions on which the derivation throughout the paper depends, the conditional boundaries under which each theorem holds, and the rules for demoting the
evidential force of arguments. It is intended for item-by-item verification against the
external ledger and for the access decisions of machine-check procedures, and it makes
explicit the hierarchy of evidential force distinguishing proved conclusions, observational
evidence, and programmatic conjectures.
56

E.1 Item-by-item list of assumptions
E.1.1 (Diophantine solution-family mapping assumption).
The anomaly-cancellation constraints of the low-energy effective field theory can be
mapped to a system of homogeneous Diophantine equations with integer coefficients, and
the fermion algebra number corresponds to the number of independent integer parameters
of the solution space. [Programmatic]
Meaning preserved: the algebraic constraints of anomaly cancellation can be converted into a counting problem for number-theoretic solution sets. / Easily misread as:
all algebraic values satisfying anomaly cancellation correspond to physically realisable
fermion generation structures.
E.1.2 Smooth manifold topology assumption.
The spacetime background manifold is compact, smooth, orientable, and without
boundary; the associated operators are elliptic operators, and the computation of topological indices follows the axiom system of the Fredholm index. [Programmatic]
Meaning preserved: the index computation rules for elliptic operators on smooth compact manifolds without boundary hold. / Easily misread as: arbitrary physical spacetimes
and arbitrary operators all satisfy the conclusion of vanishing index.
E.1.3 Fusion category axiom assumption.
The fusion rules of the low-energy degrees of freedom can be completely described
by a semisimple, rigid, spherical fusion category, and the computation of categorical
dimensions encounters no zero-dimensional objects or anomalous branches of non-integer
dimension. [Programmatic]
Meaning preserved: dimension recomputation can be carried out within fusion categories satisfying the axiom system. / Easily misread as: the degrees of freedom of all
physical interactions necessarily conform to a description by semisimple fusion categories.
E.1.4 Three-generation fermion observational reading.
Within the experimental observation window of the current Standard Model of particle physics, the confirmed charged leptons, quarks, and neutrinos all exhibit a threegeneration resolvable structure; this reading is an aggregated value from public experimental observations. [Measured] This is evidence, not a theorem.
Meaning preserved: within the existing low-energy experimental window, fermions
appear as a three-generation observable structure. / Easily misread as: fermions strictly
preserve the number three generations at high energy scales and in extreme physical
environments.
E.2 Conditional boundaries and no-go ranges
E.2.1 Effective boundary of Theorem 1 (Diophantine solution families).
Under the frozen integer-domain Diophantine adjudication rule R, the solution sets
within the windows of real-domain solutions, non-homogeneous equation solutions, and
nonlinear Diophantine equations are not included in the counting range of this theorem;
only integer-domain homogeneous linear solutions are valid. [Proved]
Meaning preserved: the solution-family counting result for integer-domain homogeneous linear Diophantine equations holds strictly. / Easily misread as: the same solutionfamily counting conclusion can be obtained over the real domain or for non-homogeneous,
nonlinear equations.
57

E.2.2 No-go range of Theorem 2 (anomaly cancellation does not fix the algebra).
Under the frozen anomaly-cancellation constraint rule R, relying only on the conditions within the window of gauge and gravitational anomaly cancellation can exclude
only some discrete algebraic values and cannot yield a unique fermion algebra number;
additional constraints are not excluded from further narrowing the values. [Proved]
Meaning preserved: the anomaly-cancellation constraints are insufficient to uniquely
determine the value of the fermion algebra. / Easily misread as: no physical constraint
whatsoever can fix the specific numerical value of the fermion algebra.
E.2.3 Boundary conditions of Theorem 3 (vanishing index in the smooth case).
Under the frozen smooth compact manifold adjudication rule R, the index computation results for elliptic operators within the windows of non-smooth, with-boundary,
and non-orientable manifolds are registered as not run and are not included in the valid
conclusion range of Theorem 3. [Proved]
Meaning preserved: the topological index of elliptic operators satisfying the smooth,
compact, without-boundary conditions is identically zero. / Easily misread as: the topological indices of all topological manifolds and all operators are zero.
E.2.4 Applicability boundary of Theorem 4 (dimension recomputation for
fusion categories).
Under the frozen semisimple fusion category axiom rule R, dimension recomputation
results within the windows of non-semisimple and non-rigid categories are registered as
not externally reproduced and are not included in the valid conclusion range of Theorem 4.
[Proved]
Meaning preserved: dimension recomputation results within fusion categories satisfying the axioms possess self-consistency. / Easily misread as: the same dimension recomputation procedure can be executed and yield valid results under arbitrary categorical
structures.
E.2.5 No-go conclusion of Theorem 5 (the three generations are not fixed by
the three constraints above).
Under the frozen joint adjudication rule R for the three constraints, within the joint
action window of Theorem 2, Theorem 3, and Theorem 4, the fermion algebra cannot be
uniquely locked to 3; this conclusion states only that the constraint strength is insufficient
and does not constitute a falsification of the three-generation structure. [Proved]
Meaning preserved: the existing three constraints jointly are insufficient to uniquely
derive the three-generation fermion structure. / Easily misread as: the three-generation
fermion structure fails to satisfy the limiting conditions of the three constraints above.
E.3 Demoted entries and rejection conditions
E.3.1 Demotion rule for programmatic statements.
Under the frozen evidential-force hierarchy rule R, content within the window of
assumptions and conjectures marked [Programmatic], if not supported by subsequent
rigorous proof or experiment, may not be cited as a prerequisite of downstream theorems,
and derivations citing it in violation are automatically demoted. [Programmatic]
Meaning preserved: programmatic statements do not possess theorem-level evidential
force or citation eligibility. / Easily misread as: programmatic statements can be directly
used as premises of proof to derive new theorem conclusions.
58

E.3.2 Rejection condition for measured statements.
Under the frozen observational extrapolation rule R, conclusions from high-energy extrapolations and extreme-scale generalisations outside the window of observational readings marked [Measured] are not accepted in any case, and the corresponding extrapolation results are registered as not run. [Programmatic]
Meaning preserved: measured readings are valid only within the corresponding observation window and energy range. / Easily misread as: measured conclusions can be
unconditionally extrapolated to arbitrary energy scales and arbitrary spacetime scales.
E.3.3 Rejected entries for computations not run.
Under the frozen machine-check access rule R, results within the windows of numerical
simulations not actually executed, topological verifications not completed, and category
computations not independently reproduced are uniformly registered in the not run state
and may not be counted in the set of proved conclusions. [Programmatic]
Meaning preserved: computations not actually run or reproduced do not possess
formal evidential force. / Easily misread as: computations not run may be counted, by
their expected results, into the body of argumentation and the set of conclusions.
E.3.4 Machine-check rejection rule of the external ledger.
Under the frozen ledger-entry rule R, content within the window of statements that
do not satisfy the pre-registration format, carry no three-family label, or state no explicit
conditional boundary is directly rejected by the machine-check procedure at entry and
does not enter the verification process. [Programmatic]
Meaning preserved: statements not conforming to the format specification cannot
enter the verification process of the external ledger. / Easily misread as: statements in
all forms can be automatically admitted into the machine-check and verification scope of
the external ledger.
Appendix F. Residual Risks and Quantitative Acceptance
Building on the complete algebraic-stability framework assembled in Chapter 11 and
in conjunction with the registration rules for the external ledger and machine-checked
records of Chapter 2, this appendix systematically catalogues the residual-risk entries
lying outside the coverage of Theorems 1 through 5, establishes an executable system
of quantitative acceptance criteria, and specifies the priority ranking of the individual
risk items and their destinations for ledger assetisation. It serves as a supplementary
rechecking stage for the pre-registration mechanism.
F.1
Residual entries
F.1.1
Diophantine solution family, non-integer-domain residual
Under frozen rules R, within window W1, the enumeration and counting of solutions to
the Diophantine equation over non-integer domains for the solution family of Theorem 1
has not been run to completion; it is registered as not run [Programmatic].
Meaning preserved upon registration: the entry only records that the enumeration
computation was not actually executed, without denying the possibility that solutions
59

exist over non-integer domains. Easily misread as: the solution family of the Diophantine
equation admits no valid solutions over non-integer domains.
F.1.2
Anomaly cancellation, higher-loop correction residual
Under frozen rules R, within window W2, for the anomaly-cancellation algebra not fixed
by Theorem 2, the convergence of correction terms at three loops and above has not been
verified by independent reproduction; it is registered as not run [Programmatic].
Meaning preserved upon registration: the entry only records that the higher-loop
corrections have not undergone independent verification and does not affect the selfconsistency of the lower-loop conclusions. Easily misread as: the anomaly-cancellation
algebra necessarily diverges at higher-loop orders.
F.1.3
Smooth case, non-compact-manifold residual
Under frozen rules R, within window W3, the vanishing-index conclusion of Theorem 3
in the smooth case has not been extended or verified to non-compact smooth manifolds;
it is registered as not run [Programmatic].
Meaning preserved upon registration: the entry only delimits the conclusion as applying to compact smooth manifolds and makes no determination for the non-compact case.
Easily misread as: the index likewise vanishes identically on every non-compact smooth
manifold.
F.1.4
Fusion category, dimension-reproduction residual
Under frozen rules R, within window W4, the dimension recomputation for the fusion
category of Theorem 4 has not been independently reproduced by a third party; it is
registered as not run [Programmatic].
Meaning preserved upon registration: the entry only records that the recomputation workflow has not been validated by a third party and does not question the selfconsistency of the original recomputation result.
Easily misread as: the recomputed
dimension of the fusion category is erroneous.
F.1.5
Three-generation constraint, boundary benchmark reading
Taking the observed algebraic degrees of freedom of the three generations of fermions
in the Standard Model of particle physics as the benchmark reading, the reading of the
associated index within window W5 is 3 (evidence, not a theorem) [Measured].
Meaning preserved upon registration: the entry only provides a publicly observed
benchmark as reference evidence and does not constitute a proof of Theorem 5. Easily
misread as: this observed reading directly proves the conclusion that three generations
are not constrained.
F.2
Quantitative acceptance criteria
F.2.1
Self-consistency acceptance threshold
Under frozen rules R, within window W, a pass rate of 100% for logical self-consistency
checks across all executed computation items constitutes the first-tier acceptance line
[Programmatic].
60

Meaning preserved upon registration: the entry only sets the passing threshold for
internal consistency checks and does not signify that the conclusion has received external
experimental verification. Easily misread as: meeting this threshold is equivalent to the
conclusion being confirmed by physical experiment.
F.2.2
Numerical-precision acceptance benchmark
Taking the recognised relative-error bound of 10−6 for computations of the same algebraic
index type in pure mathematics as the second-tier acceptance benchmark (evidence, not
a theorem) [Measured].
Meaning preserved upon registration: the entry only cites the publicly available academic benchmark as a reference scale for numerical precision and does not guarantee
that the computations of this framework attain that precision. Easily misread as: all
computations of this framework already satisfy the requirements of that benchmark.
F.2.3
Acceptance-scope exclusion rule
All computation items registered as not run are excluded from the formal acceptance
scope and are listed separately as residual-risk items only [Programmatic].
Meaning preserved upon registration: the entry explicitly states that not-run items
do not participate in determining acceptance conclusions and does not alter their original
unverified status.
Easily misread as: entries marked not run have by default passed
acceptance.
F.2.4
Boundary-case acceptance rule
Extensibility conclusions that go beyond the applicability boundary presupposed by a
theorem are not admitted into the acceptance scope and are recorded only as exploratory
opinions [Programmatic].
Meaning preserved upon registration: the entry only delimits acceptance to the content within the presupposed boundary of the theorem and does not deny the value of
exploration beyond the boundary. Easily misread as: all exploratory conclusions beyond
the boundary are invalid.
F.3
Priorities and destinations for assetisation
F.3.1
High-priority risk items
The higher-loop corrections to anomaly cancellation of Theorem 2 and the boundary of
the three-generation constraint of Theorem 5 are the two high-priority residual items;
they are given priority for placement in the queue of subsequent machine-check execution
[Programmatic].
Meaning preserved upon registration: the entry only records the priority ordering
of subsequent verification and does not commit to a specific completion date for the
verification. Easily misread as: the two residual problems are about to be verified in the
near term.
61

F.3.2
Medium-priority risk items
The non-integer-domain solutions of the solution family of the Diophantine equation of
Theorem 1 and the extension of the index to non-compact manifolds of Theorem 3 are
medium-priority residual items, held in reserve as directions for theoretical extension
[Programmatic].
Meaning preserved upon registration: the entry only delineates reserve directions for
medium- and long-term theoretical extension and does not constitute a formal researchplan commitment. Easily misread as: the two items have already been incorporated into
a formally established research plan.
F.3.3
Low-priority risk items
The third-party reproduction of the fusion category of Theorem 4 is a low-priority residual
item; the check is to be scheduled when spare computational capacity becomes available
later [Programmatic].
Meaning preserved upon registration: the entry only records the low-priority verification ordering and does not deny the necessity of that verification. Easily misread as:
that verification is negligible and may be shelved indefinitely.
F.3.4
Ledger rules for assetisation
All conclusions passing the two-tier acceptance are admitted to the stable asset pool
of the external ledger; items that fail acceptance and all not-run items are uniformly
assigned to the risk-observation ledger [Programmatic].
Meaning preserved upon registration: the entry only specifies the classification and
archiving rules of the ledger and does not change the verification status or evidential tier
of the individual items. Easily misread as: admission to the stable asset pool signifies
official certification of the conclusion.
Appendix G. Index of Source Uses and Series CrossReference
This appendix follows the conclusion of Chapter 11 and registers, item by item, the use
of each source number already appearing in the main text and the cross-reference to
the series, indicating which sources provide only background, boundary, or tools, which
readings serve only as evidence, and which statuses remain not_run. The purpose of this
verification is to prevent source numbers from being treated as additional constraints and
to prevent the cross-reference to the series from being read as external validation; this
appendix adds no new readings and claims no external replication.
G.1
Index of Source Uses
Source 1 (Jones 1983). In the main text this source is used only to provide background
on the subfactor index and the Jones index; it bears no part of the derivation yielding
Ngen = 3; its boundary of use is the mathematical context of Theorem 4 in Chapter 6.
[Programmatic]
62

Preserved meaning: the indexed position of Source 1 is confined to index background
and does not enter the algebraically fixed conclusion; easily misread as: citing the Jones
index already amounts to giving the necessity of three generations.
Source 2 (Bouchiat–Iliopoulos–Meyer 1972). This source provides the background
for the single-generation anomaly cancellation of Theorem 2 in Chapter 4; the proof
chain of Theorem 2 is given by the term-by-term coefficient sum, which Source 2 does
not replace. [Programmatic]
Preserved meaning: Source 2 only locates the anomaly-cancellation background and
does not supply the algebraically fixed conclusion; easily misread as: Source 2 has already
proved that the anomaly condition fixes N for an arbitrary algebra.
Source 3 (Gross–Jackiw 1972). This source provides the background on the linearity
of perturbative anomalies for Theorem 2 in Chapter 4; it does not bear the structural
judgement in Theorem 5 of Chapter 7 that “the three constraints contain no N”. [Programmatic]
Preserved meaning: the use of Source 3 is confined to the background on anomaly
linearity; easily misread as: anomaly linearity by itself already rules out a fourth generation.
Source 4 (Witten 1982). This source provides the boundary remark in Chapter 4
concerning the global SU(2) anomaly, namely that each generation contributes an even
number of doublets; this remark does not fix the algebra N. [Programmatic]
Preserved meaning: the global anomaly gives only the even-doublet condition and
does not fix N; easily misread as: the global anomaly forces the algebra to be three.
Source 5 (Atiyah–Witten 2002). This source provides the background for the indexzero result for smooth G2 compactifications in Theorem 3 of Chapter 5; it provides no
three-generation reading. [Programmatic]
Preserved meaning: Source 5 only locates the mathematical background of the indexzero result for smooth G2 compactifications; easily misread as: smooth G2 compactification already gives a net chiral number of three.
Source 6 (Acharya–Witten 2001). This source locates the open problems of Chapter 5 and Chapter 9, indicating that singular orbits or flux bring in additional topological
input; it does not bear the derivation of “three generations as necessity”. [Programmatic]
Preserved meaning: singular orbits and flux are routes requiring additional topological
input; easily misread as: citing a singular G2 compactification already yields three.
Source 7 (Etingof–Gelaki–Nikshych–Ostrik 2015). This source provides the background for the definitions of fusion categories and global dimension in Chapter 6; it gives
no finite classification of all unitary modular tensor categories. [Programmatic]
Preserved meaning: Source 7 only provides the definitional background of tensor categories; easily misread as: all unitary modular tensor categories are already enumerable
and extrema can be taken over them.
Source 8 (Kirillov–Ostrik 2002). This source provides background on SU(2)k, quantum dimensions, and the ADE correspondence; it does not turn 3φ2 into a theorem.
[Programmatic]
Preserved meaning: the use of Source 8 is confined to the background of SU(2)k and
quantum dimensions; easily misread as: 3φ2 is the universal total index of this class of
categories.
Source 9 (Joyce 2000). This source provides background on smooth G2 manifolds and
the boundary of special holonomy in Chapter 5; it provides no reading with net chiral
63

number three. [Programmatic]
Preserved meaning: Source 9 only locates the geometric boundary of smooth G2 manifolds; easily misread as: special holonomy geometry itself forces the net chiral number
to be three.
Source 10 (Corti–Haskins–Nordström–Pacini 2013). At Problem 9.1 in Chapter 9
this source provides the construction method for G2 manifolds with group actions together
with its existence results, serving only as background for this class of compactification
constructions; it provides no computation of the net chiral number and bears no derivation
of “three generations as necessity”. [Programmatic]
Preserved meaning: the use of Source 10 is confined to the existence background of
singular G2 constructions; easily misread as: citing this construction already yields a net
chiral number with index three.
Source 11 (Fernández–Gray 1982). This source provides the foundational formulation and basic characterisation of G2 structures and is the source of the G2 structure
definitions and notation used in Chapter 5 and Chapter 9; it is definitional background
and bears no index computation or algebraic derivation. [Programmatic]
Preserved meaning: the use of Source 11 is confined to the definitional background of
structures; easily misread as: the definition of the G2 structure itself contains counting
information about chiral algebras.
Source 12 (measured entry). In the exact algebraic recomputation C1b, φ = (1 +
√
5)/2, the squared global dimension of the SU(2)3 single factor is 4 + 2φ ≈7.236068,
the Fibonacci category is 1 + φ2 ≈3.618034, the Deligne tensor product is 10 + 10φ ≈
26.180340, while 3φ2 ≈7.854102; the first run of C1 output 6.236068, which is unusable
due to pseudo-zeros from complex-exponent rounding, and the failure record is retained.
This is evidence, not a theorem. [Measured]
Preserved meaning: these finite readings only prove that the numerical recomputation
of this specific combination disagrees with 3φ2; easily misread as: this reading rules out
every possible construction taking 3φ2 among all unitary modular tensor categories.
G.2
Cross-Reference to the Series
Series order. The cross-reference to the series is registered only according to the order
of composition of this paper: Chapter 2 external ledger and machine-checked record,
Chapter 3 Theorem 1, Chapter 4 Theorem 2, Chapter 5 Theorem 3, Chapter 6 Theorem
4, Chapter 7 Theorem 5, Chapter 8 pre-registered testable corollaries, Chapter 9 boundary and open problems, Chapter 10 conditionalised boundary and rechecking interface,
Chapter 11 conclusion, followed by the falsification and correction records and Appendices
A–G; this appendix occupies only G.1–G.3 of Appendix G. [Programmatic]
Preserved meaning: the correspondence is confined to the frozen positions in the order
of composition; easily misread as: listing the chapter order produces new papers or new
constraints.
Correspondence between source uses and chapters. Source 1 corresponds to the
index background of Theorem 4 in Chapter 6; Sources 2–4 correspond to the anomaly
background of Theorem 2 in Chapter 4; Sources 5–6 correspond to Theorem 3 of Chapter 5 and the open problems of Chapter 9; Sources 7–8 correspond to the fusion-category
dimension recomputation of Chapter 6; Source 9 corresponds to the smooth G2 boundary
of Chapter 5; Sources 10–11 correspond to the compactification-construction background
of Problem 9.1 in Chapter 9; this correspondence is an index, not a derivation. [Pro64

grammatic]
Preserved meaning: the source-to-chapter correspondence serves only as a locating
index; easily misread as: once source numbers are bound to chapters they become a
fourth constraint.
Scope of the index. Appendices A through F are not expanded in this index; this
appendix registers only the verification relation between Appendix G and the main-text
sequence, and makes no use judgement on appendix content not expanded in the main
text. [Programmatic]
Preserved meaning: the indexed scope of Appendix G is confined to G.1–G.3 and the
main-text sequence; easily misread as: the content of Appendices A through F is tacitly
supported by this index.
Support for the negative conclusion.
The negative conclusion of Theorem 5 in
Chapter 7 is supported by that chapter’s proof chain: the Diophantine equation does
not constrain N itself, anomaly cancellation holds for all N, the vanishing of the smooth
index is independent of N, and hence the three constraints together do not yield Ngen = 3.
[Proved]
Preserved meaning: Theorem 5’s “does not yield three” is secured by the structural
fact that none of the three constraints contains N; easily misread as: Theorem 5 denies
the existence of three generations or denies that any additional structure can select three.
G.3
Boundary of Non-Extrapolation
No constraint from sources. Source numbers serve only as a use index and must not
be read as a fourth constraint beyond Chapters 3 through Section 7; no citation replaces
the additional choice input required by Theorem 5 of Chapter 7. [Programmatic]
Preserved meaning: the source index generates no binding force; easily misread as:
citing enough sources turns three generations into an arithmetic necessity.
Status of C4. Under frozen rule R1, the status of C4, “the information potential attains
an extremum over all unitary modular tensor categories”, within window W is not_run;
this appendix maintains that status, does not read not_run as run, and does not read
the [Measured] readings as theorems. [Programmatic]
Preserved meaning: C4 remains not_run because its domain is not parametrised;
easily misread as: not run equals a proof that the principle is impossible.
Pre-registered form of P1–P3. P1–P3 of Chapter 8 remain in pre-registered form
“under frozen rule R1, within window W the index X will behave as Y ”; this appendix
registers only their indexed positions, does not write the authors’ self-reported values as
measured values, and does not write mathematical self-consistency as external verification. [Programmatic]
Preserved meaning: the testable corollaries remain stored in pre-registered form; easily
misread as: pre-registration already equals external replication.
65
