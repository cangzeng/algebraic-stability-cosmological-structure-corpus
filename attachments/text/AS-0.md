<!-- text track of attachments/Algebraic Stability and Cosmological Structure 0 - The Principle of Algebraic Stability — The Ultimate Form of Physical Laws.pdf
     sha256(pdf) = bb70a0461c406cb1f6a2393a79c02f1c704efbf30fafcc3f020ed6b65f58b863
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume 0 of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure 0: The
Principle of Algebraic Stability — The Ultimate Form
of Physical Laws
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper rewrites the programmatic proposition that physical laws are stable fixed
points of algebraic structures as a mathematical framework in which every claim
can be decided and labelled item by item. No low-energy data are presupposed.
Three axioms on constraint data are stated first—the order-structure axiom A1,
the computability axiom A2, and the spectral-gap axiom A3—and their division of
labour is made explicit: A1 supplies existence only, A2 approximability only, A3
separation only, and no one of them alone yields uniqueness. Five results follow.
First, the fixed-point set of a monotone self-referential operator on a complete lattice
is again a complete lattice, the maximal and the minimal fixed point exist, and
they stabilise under transfinite iteration at an ordinal beyond the cardinality of the
lattice; the paper also separates “a maximal fixed point exists” from “the maximal
fixed point can be computed”. Second, when the perturbation decays like s−(1+ε),
so that its series is summable, the kernel dimension is eventually constant, with tail
bound (C/ε)s−ε and angle bound (1 + ln s) times the same constant, whose ratio
gives the conservative factor (1 + ln s)/ε; at the critical value ε = 0, however, the
kernel dimension can jump infinitely often even when the gap has a constant lower
bound, and an explicit counterexample is supplied. Third, on a seven-dimensional
compact manifold a non-zero parallel spinor exists if and only if the holonomy
group lies in G2, in which case the manifold is Ricci-flat; when the holonomy is
irreducible and non-flat it is exactly G2. Fourth, a smooth G2 compactification with
no singular orbit and no flux has vanishing net four-dimensional chiral generation
number. The proof runs along two routes: one pairs positive and negative chirality
through the parallel spinor, the other uses the odd-dimensional index, that is, the
eta invariant and the spectral asymmetry, which replaces in dimension seven the ˆA
integral available only in dimensions 4k. Fifth, an impossibility theorem: A1–A3
together with “seven-dimensional G2” do not determine the pair of Betti numbers;
a torus quotient gives (0, 7) and twisted connected sums make the second Betti
number arbitrarily large. Three negative and two positive results together draw the
boundary of the programme: stability gives convergence, not uniqueness; dimension
plus supersymmetry gives G2, but G2 does not give three generations. Chapter 2
is a read-only machine-checked ledger under frozen rules: three of its four records
run as paper-checkable computations and one is marked as not run. Chapter 9
gives the master ledger of the thirty numbered statements, of which twenty-five are
proved, five programmatic and none measured.
Keywords: algebraic stability; fixed-point theorem; spectral gap; singular-value
perturbation; G2 holonomy; index theorem; impossibility theorem; falsifiability.
1

Introduction
Over the past two decades, the methodological divide in theoretical physics has concentrated on a single question: are low-energy parameters the result of dynamical selection,
or a necessary output of theoretical structure? The string landscape pushes the answer
toward statistics, holding that the enormous degeneracy of vacua makes every piece of
low-energy data a mere sample; the phenomenological route abandons derivation and
treats the parameters as inputs. A third route attempts to prove that the low-energy
data are the unique fixed point of some form of structural stability. This route is the
most mathematically attractive of the three, and also the most prone to sliding into
untestable assertions, because “uniqueness” is typically supported by enumerations that
were never carried out, by constraints selected after the fact, or by criteria constructed
by the authors themselves.
The task of this paper is to subtract from this route. “Stability” is compressed into
three axioms that can be written down, and every step “from axioms to physics” is
split into two kinds: mathematical theorems, whose truth is decided by proof and is
independent of the author; and identification hypotheses, conventions that interpret a
mathematical object as a physical quantity, whose truth can only be decided by external observation or public benchmarks. Mixing the two kinds in a single sentence is the
most common technical lesion of such programmes, and the direct source of “high yield,
low credibility”. Every conclusion of this paper is stated according to this divide: theorems speak only of mathematical objects, and all physical interpretations are marked as
hypotheses with falsification conditions attached.
Five results form a chain that tightens segment by segment. Theorem 3.1 shows that
the fixed point exists, but this is a consequence of the order structure alone and contains
no physical content. Theorem 4.1 states under what conditions the kernel dimension
stabilises, and points out that a logarithmic gap alone is not sufficient to guarantee
stabilisation—a perturbation decay condition must be added; this turns a vague “stability” into a computable criterion. Theorem 5.2 gives the geometric-side rigidity: on a
seven-dimensional compact manifold, the existence of a single parallel spinor forces the
holonomy group to lie inside G2, and the manifold is Ricci-flat; this is the only result in
the paper that genuinely converts “dimension plus supersymmetry requirement” into “a
concrete holonomy group”, and its price is the admission that the parallel spinor itself is
an input rather than an output. Theorem 6.2 is a negative result: the chiral index of a
smooth G2 compactification is zero, so the three-generation structure cannot come from
smooth topology. Theorem 7.1 pushes the question to its limit: even with the spectral
gap and the dimension requirement added, the pair of Betti numbers is not uniquely
determined. Three negative results together with two positive ones delineate the true
capability boundary of this programme.
This paper does not claim that algebraic stability is the ultimate form of physics, nor
does it claim that the Standard Model has been derived. What it claims is a narrower
and more operational proposition: the language of stability can supply rigid constraints
and no-go boundaries, while uniqueness must be explicitly registered as an additional
hypothesis. The ledger of Section 2 puts this principle into operation: the rules are frozen
first, the checks are run item by item, every entry that has not been run is marked, and
no post-hoc rewriting is permitted. The ledger of Section 9 assembles all thirty numbered
statements into a single table, each carrying a tier label, with the criteria for upgrading
and downgrading also given.
2

Concerning the bibliography, this paper keeps only entries that can be verified. Any
citation that appeared in the original conception but whose volume and page numbers
cannot be confirmed in public indexes does not enter the bibliography; it is replaced by
a verifiable substitute, or the attribution of the conclusion is stated directly in the text
without an entry. This rule has the same origin as the ledger rules: nothing unverifiable
is written as an accomplished fact.
1
Formal Framework: Three Axioms and Their Division of Strength
This chapter gives the formal skeleton of the paper. The skeleton has only three components: a partial order structure, a monotone operator, and a sequence of operator
approximations with gaps. The three components are written as one axiom each, and
each axiom contributes exactly one capability. Making this division of labour explicit is
the most direct difference between this paper and existing programmes of the same kind:
those programmes treat the three axioms together as a “uniqueness engine”, whereas
what actually happens is the stacking of three weak conditions, and the stacking itself
produces no rigidity.
1.1
Constraint Lattice and Self-Referential Operator
Definition 1.1 (constraint lattice). Let L be a partially ordered set. If every subset of L
has a supremum and an infimum in L, then L is called a complete lattice. The elements
of L are interpreted as “complete descriptions of constraint data”, and the order relation
x ≤y means that y retains more distinguishable information than x. [Proved]
Preserved meaning: this clause packs “the entire constraint content of the physical
laws” into an element of a partially ordered set, so that “adding one more constraint” becomes “moving up one step”. Easily misread as: thinking that the order between elements
is physical strength or precision; in fact it is only the information-inclusion relation,
unrelated to energy or scale.
Definition 1.2 (self-referential operator). A map T from L to L is called a self-referential
operator if T is monotone, i.e. x ≤y implies T(x) ≤T(y), and one iteration of T is
interpreted as “reformulating the description in terms of the current description itself”.
[Proved]
Preserved meaning: self-reference here is demoted to “one application of a monotone
map”, because only this demotion makes the fixed point theorem applicable. Easily misread
as: thinking that a fixed point of T is “the final law of the universe”; in fact it is only
“the description that no longer changes within the given descriptive language”.
Definition 1.3 (spectral data). Let the family of constraint operators J be indexed by
depth s; J(s) is the finite-dimensional approximation of the constraint Jacobian at depth
s, with fixed dimension d. Write its singular values as σ1 ≥σ2 ≥· · · ≥σd. For a
given rank threshold r, the gap function ∆(s) is defined as ∆(s) = σr(J(s)) −σr+1(J(s)).
[Proved]
Preserved meaning: this translates “stability” into a measurable number, namely the
difference between the r-th and the (r + 1)-th singular values, so that “stable” acquires
a numerical criterion. Easily misread as: thinking that a large gap already means the
3

kernel dimension is stable; in fact the gap only guarantees that “the singular subspaces
can be separated”, and stability additionally requires perturbation decay, see Section 4.
T
T 2
T 3
⊥
x∗
κ/ ln(s + s0)
∆(s)
σ1 ≥· · · ≥σr
σr+1, . . . , σd
(a) self-referential iteration on L
(b) spectral gap at depth s
Figure 1.1: Left: iteration of the monotone self-referential operator T along an ascending
chain of the constraint lattice, from the empty description ⊥to the maximal fixed point x∗
whose existence Axiom A1 supplies but whose computability Axioms A2–A3 do not. Right:
the spectral gap ∆(s) = σr(J(s)) −σr+1(J(s)) (shaded) measured against the lower bound
κ/ ln(s + s0) of Axiom A3 (dashed); a gap alone does not fix the kernel dimension, and the
perturbation decay of Section 4 is required as well.
1.2
The Three Axioms
Definition 1.4 (Axiom A1 (order structure)). The totality of constraint data forms a
complete lattice, and the self-referential operator is monotone. [Programmatic]
Preserved meaning: A1 only guarantees that “if the laws are written as a monotone
self-referential operator, then there exists a description that no longer changes”; it does
not guarantee that this description corresponds to the real world.
Easily misread as:
thinking that A1 implies the existence of physical laws; in fact it does not even say that
“a physically meaningful description exists”.
Definition 1.5 (Axiom A2 (computability)). There exists a countable dense sublattice
L0 ⊆L such that T is effectively computable on L0, and the elements of L0 can be encoded
by finite strings. [Programmatic]
Preserved meaning: A2 connects “existence” with “approximability”, at the price of
admitting a countable dense sublattice. Easily misread as: thinking that A2 asserts the
world is discrete; in fact it only excludes the strong claim that “the set of physical states
cannot be approximated by finite strings”, and does not exclude the use of continuous
mathematics.
Definition 1.6 (Axiom A3 (spectral gap)). There exist a constant κ > 0 and a reference
depth s0 such that for all s ≥s0,
∆(s) ≥
κ
ln(s + s0).
[Programmatic]
Preserved meaning: A3 provides only “separation”, namely a seam between the r-th
and the (r + 1)-th singular values that is not flattened, with the seam width allowed to
narrow logarithmically. Easily misread as: thinking that a logarithmic gap suffices to
lock the kernel dimension; in fact the counterexample of Section 4 shows that with only a
logarithmic gap and no perturbation decay, the upper bound does not tend to zero.
4

The tags of all three axioms are [Programmatic] rather than [Proved], for one and
the same reason: they are not theorems about a concrete object, but conventions about
“which class of objects is worth studying”. Marking them as proved would amount to
treating the choice of topic as a conclusion. This tier judgment itself is checkable: for
any axiom to be upgraded to [Proved], one must specify the concrete object carrying it
and give a proof that this object satisfies the axiom; this paper supplies no such object,
so the programmatic tier stands.
Table 1.1: Division of strength among the three axioms
Axiom
What it gives
What it does not give
Typical misreading
A1
Existence of the fixed
point and the lattice
structure
Any numerical value, any
computability
Reading “a stable description exists” directly
as a physical law
A2
Effective approximation
on a countable dense
sublattice
Decidability, decidability of
properties, error bounds
Reading “approximable” as “decidable”
A3
A lower bound on the
separation of singular
values
Stability, uniqueness,
dimension locking
Reading “a gap exists” as “the dimension is
unique”
How to read Table 1.1.
The fourth column is not rhetoric; it is the target that
Section 3 through Section 7 refute item by item. Each row corresponds to a concrete
inferential leap: Section 3 refutes the first row, Section 4 refutes the third row, Section 5
and Section 6 refute the composition of the first and third rows, and Section 7 refutes
the overall hypothesis that “the three rows add up to uniqueness”.
1.3
The Divide Between the Two Kinds of Statements
Every numbered statement in this paper carries a tier label, with three tiers defined
as follows. [Proved] means the statement and its conditions close inside this paper,
and the reader can independently recompute it from the formulas given in the text;
[Programmatic] means the direction is clear but one link is missing, with the gap written
item by item in the “basis or gap” column of the ledger; [Measured] means a numerical
result depending on an external engine, a symbolic system, or a human reading, which
must be noted as “evidence, not theorem”. This paper contains no [Measured] entry:
the three checks actually run in the ledger are hand-checkable integer computations, and
are treated as [Proved]; the fourth entry is marked as not run according to the rules and
does not enter the ledger.
This divide has one direct consequence: the physical interpretation paragraphs of
this paper carry no label, because they are not statements but identification conventions. Attaching [Proved] to an identification convention is the most common form of
boundary-crossing in such programmes; this paper keeps it outside the ledger by the
formal act of “carrying no label”. The five corollaries pre-registered in Section 8 are the
exception—they are statements, hence carry labels, and three of them carry [Programmatic] because they depend on human adjudication.
1.4
Three Concrete Constraint Lattices
The constraint lattice is not an abstract definition; it has three common sources, each with
a different order, top element, and bottom element. This section lists the three, because
5

the properties of the corresponding self-referential operators differ, and they therefore fall
on different rows of Table 3.1.
The first is the lattice of descriptions: the elements are all possible descriptions, the
order is “finer information”, the top element is the complete description, and the bottom
element is the empty description. The cardinality of this lattice is the continuum, so a
stopping point may exist but cannot be reached in finitely many steps (second row of
Table 3.2).
The second is the subspace lattice: the elements are the closed subspaces of some
Hilbert space, the order is inclusion, the top element is the whole space, and the bottom
element is the zero space. A monotone operator on this lattice falls on the Banach row
if it is also a contraction; if it is merely monotone, it falls on the Tarski row.
The third is the finite predicate lattice: the elements are the power set of a finite
set, the order is inclusion, and the height of the lattice equals its cardinality. On this
lattice every monotone decreasing sequence must stabilise within a number of steps not
exceeding the height of the lattice, so the stopping point can be reached in finitely many
steps, and it falls on the Kleene row.
Table 1.2: Properties of the three constraint lattices
Lattice
Cardinality
Top and bottom elements
Reachability of the stopping point
Lattice of
descriptions
Continuum
Complete description,
empty description
Exists, cannot be reached in finitely
many steps
Subspace lattice
Depends on the
space
Whole space, zero space
Depends on the operator
Finite predicate
lattice
Finite
Full set, empty set
Can be reached in finitely many steps
How to read Table 1.2.
The fourth column is the core of this section: under the same
premise of “complete lattice plus monotone operator”, the reachability of the stopping
point is completely different for the three lattices. This shows that the conclusion of
Tarski’s theorem is “existence”, not “computability”; conflating the two turns an existence
result on the lattice of descriptions into an algorithmic guarantee.
One qualification: although the third lattice is computable, its expressive power is
the weakest—finite predicates cannot write assertions such as “holds at all scales”. Computability and expressive power therefore run in opposite directions here: the easier a
lattice makes it to reach the stopping point, the less it can express the constraints needed.
2
External Ledger and the Machine-Checked Record
This chapter is a read-only document. The rules were frozen before the check runs, and
the records have not been rewritten after the freeze. This chapter recites them as they
stand, and Chapter 9 may not upgrade or downgrade them either. The ledger is placed
in the second chapter of the main text rather than tucked into an appendix because
its position is itself a discipline: before the reader reaches any theorem, the reader first
sees “which checks actually ran and which did not”. This also explains why this chapter
contains no new conclusion — it reports status only.
6

2.1
Rulebook
The rulebook is designated R1, frozen on 5 December 2026, and not rewritten after
freezing. There are three rules, applicable to all numerical and recomputable assertions
in this paper.
Rule R1-1 (binding of run to wording).
Only a check that was actually run and
left raw output may be written as “run”; any recomputation, enumeration, or numerical
construction that was not run is marked not_run, and the main text may not use wording
of the kind “verified”, “machine-checkable”, or “passed” for it. [Proved]
Rule R1-2 (five elements of a record). Each record states the input, the execution
method, the raw output, the verdict, and the opportunity cost. The opportunity cost is
the other checks forgone in order to execute that check, and serves to prevent selective
execution that reports only favourable results. [Proved]
Rule R1-3 (zero backfill and zero retrial). Once written, a record may not be backfilled
or overwritten after a retrial. If a check fails, the failure itself is retained as a record, and
the corrected check opens under a new number. [Proved]
The three rules do different work. R1-1 governs wording, preventing “intended to do”
from being written as “did”; R1-2 governs completeness, preventing success-only reporting; R1-3 governs the direction of time, preventing inputs from being reverse-engineered
from conclusions. Together they turn the ledger into a time-stamped testimony rather
than a list of conclusions.
2.2
Record Table
Record C1 (unit-object multiplicity in the Fibonacci category). The object of
the check is the assertion “the three-generation fermion count equals the multiplicity of
the unit object in the triple tensor power of the Fibonacci category”. The input is the
fusion rule X⊗X = 1⊕X, with basis {1, X} and integer-coefficient vector representation.
The execution method is to iterate the tensor powers and read off the coefficient of the
unit object. Raw output: the triple tensor power of X decomposes as the unit object once
plus X twice, hence the unit-object multiplicity is 1. Verdict: the value 3 claimed by the
assertion does not hold; the computed value is 1; at the fivefold power the multiplicity is
3. Conclusion: the assertion is of machine-checkable type and has been falsified; it is not
a disagreement of interpretation. [Proved]
Meaning of retention: this entry separates “algebraically natural” from “numerically
equal to 3”; the former lands at 1, and 3 appears only at the fivefold power. / Easily
misread as: thinking that finding 1 amounts to refuting the three-generation programme;
in fact it refutes only one concrete counting reading.
Record C2 (integer solutions of the Diophantine system under the given
constants). The object of the check is the integer solutions of (r + N)b2 = Nb3 and
b2 + b3 = 98 at r = 8, N = 3. The input is the two equations above together with
the integer range 0 ≤b2 ≤98. The execution method is to substitute r + N = 11,
obtaining 11b2 = 3b3, i.e. b2 must be a multiple of 3 and b3 must be a multiple of 11, and
then to enumerate within the range. Raw output: the unique integer solution (21, 77).
Verdict: under the given constants the solution is unique; holds. Opportunity cost: the
solution-family structure of the system as r, N vary was not checked, and therefore no
assertion that “uniqueness comes from the algebraic structure” can be made on this basis.
[Proved]
Record C3 (topological premise “b2 + b3 = 98”). The object of the check is the
7

topological premise “a seven-dimensional G2 manifold satisfies b2 + b3 = 98”. The input
is the Betti-number symmetry of a closed seven-manifold: b0 = b7 = 1, b1 = b6, b2 = b5,
b3 = b4. The execution method is to pair and sum the Euler characteristic according to
the symmetry. Raw output:
χ = (1 −1) + (−b1 + b6) + (b2 −b5) + (−b3 + b4),
the four groups cancel pairwise, hence χ is identically zero for any such manifold, independent of the values of b2, b3; among known examples, Joyce’s torus quotient gives
b2 + b3 = 7, and Kovalev’s twisted connected sum gives a sum that can grow arbitrarily
large. Verdict: the premise fails; “98” is not a topological constraint of G2 manifolds.
Conclusion: for any “uniqueness” derivation that takes this equation as its starting point,
its truth value is determined not by mathematics but by the constraints set by the author.
[Proved]
Meaning of retention: this entry separates “number” from “constraint” — the number
98 exists, but it is not grown out of G2 topology. / Easily misread as: thinking that an
identically zero Euler characteristic “says nothing”; in fact it says something strong: on
a closed seven-manifold there is no linear homogeneous constraint whatsoever on b2 and
b3.
Record C4 (behaviour of the Chapter 4 criterion on synthetic data). The
object of the check is the numerical behaviour of the criterion of Chapter 4 of this paper.
Status: not_run. Reason: one must first fix the decay exponent of the perturbation
sequence and the gap constant, and neither was given a measurable definition in the
original conception. By rule R1-1, this paper may not claim that the criterion has been
numerically verified. [Proved]
2.3
Zero Backfill and Zero Retrial Declaration
This paper declares: the four records above have not been rewritten in any way after
the freeze; the negative conclusions of C1 and C3 were not known before the checks
ran, so there is no case of inputs adjusted to conclusions; the not_run status of C4 was
determined before writing began and is not changed by the needs of any conclusion.
Any statement involving “unique”, “necessary”, or “exactly equal” whose basis is a single
linear system of C2 type is demoted by this paper to a conditional proposition, and is
re-registered in Chapter 8 in pre-registration form.
Concerning the status “three run, one not run”, one clarification of terminology is
needed: by “run” is meant that the author computed by hand and left reviewable intermediate steps (the two tensor powers of C1, the divisibility substitution of C2, the
paired summation of C3), not that an external engine was invoked. These three therefore
carry [Proved] rather than [Measured]: their basis is paper arithmetic that anyone
can recompute in a few minutes. This differs substantively from checks that depend on
engine readouts; conflating the two would strip the ledger of its discriminative power.
2.4
Cost and Division of Labour for the Four Check Types
The value of the ledger lies in recording “which one did not get done”, and recording itself
has a cost. This section lays out the cost of the four check types, so that “why not do all
of them” has an answerable form, and so that the “five unfinished items” of Chapter 9
have a cost-theoretic explanation.
8

Table 2.1: Cost structure of the four check types
Check type
Main cost
Common misreading
Treatment in this paper
Paper algebra
Requires complete
intermediate steps
Mistaking skipped steps for
concision
Written out step by step, with a
reviewable chain
Divisibility and
substitution
Requires choosing the
right substitution
point
Mistaking one worked example
for the general case
Parameterised substitution, no
examples
Paired summation
Requires the correct
pairing rule
A wrong pairing can still yield a
consistent result
Pairing legality proved before
summing
Existence
construction
Requires constructing
a counterexample
family
Mistaking “not found” for
“impossible”
Give the family, not an assertion
Reading of Table 2.1. The cost of the first three rows is “writing it all out”; the cost
of the fourth row is “finding”. The first three can be held down by discipline (write out
every step, parameterise the substitution, prove pairing legality before summing); the
fourth can rely only on constructive ability, and no discipline substitutes for it. This is
why this paper’s ledger has three entries tagged proved and one tagged not_run: the cost
of the first three is discipline, which has been paid; the cost of the fourth is construction,
which has not been paid.
One boundary: this section gives no concrete work-hour figures, because the time
for paper algebra correlates strongly with individual proficiency and changes with the
person. What is reproducible is the structure of the cost and the tiers it determines, not
the quantity of the cost.
3
Existence of the Maximal Fixed Point and the
Transfinite Construction
This chapter does one thing only: it turns the sentence “a stable description exists” into
a theorem whose antecedents can be cited, and it states precisely what that theorem buys
and what it does not buy. The conclusion has two halves: the first half is existence, the
second half is constructibility, and the two differ in strength by an order of magnitude;
conflating them is the most common overreach in programmes of this kind.
Theorem 3.1 (The structure of the fixed-point set). Let L be a complete lattice and let
T : L →L be monotone. Then the fixed-point set Fix(T) is again a complete lattice under
the induced order; in particular, the maximal fixed point gfp(T) and the least fixed point
lfp(T) both exist. If, moreover, T is Scott-continuous, then lfp(T) equals the supremum
of the finite iterates of T starting from the bottom element, while gfp(T) is obtained from
the transfinite descending iteration starting from the top element, which stabilises at some
ordinal not exceeding the successor of the cardinality of L. [Proved]
What is preserved: the existence of a stable description is reduced to a theorem of pure
order structure whose truth is independent of physics, and therefore it cannot be used
to support any physical claim. Easily misread as: the belief that Theorem 3.1 shows
“the universe necessarily settles on a stable law”; in fact it says only “given a monotone
self-referential operator, its fixed-point set is non-empty and itself ordered”. (Refer to the
theorem by its statement in this chapter.)
Proof. First we show that Fix(T) is a complete lattice. Let S be an arbitrary subset of
Fix(T), and let u be the supremum of S in L. By monotonicity, for each s ∈S we have
9

s = T(s) and s ≤u, hence s ≤T(u); thus T(u) is an upper bound of S, and u ≤T(u).
Consider the set A consisting of all x such that u ≤x and T(x) ≤x. The set A is
closed under infima: if xi ∈A, let x be their infimum; then u ≤x, and by monotonicity
T(x) ≤T(xi) ≤xi for each i, whence, taking the supremum, T(x) ≤x. The set A is
non-empty: the top element ⊤of the lattice satisfies u ≤⊤and T(⊤) ≤⊤, so ⊤∈A.
One cannot use u itself as the witness of non-emptiness, because what is known is only
u ≤T(u), whereas A requires T(u) ≤u, the opposite direction. The set A has a least
element, denoted m. From T(m) ∈A and the minimality of m we get T(m) = m, and
m ≤T(m) gives that m is a fixed point. Moreover, m is an upper bound of S (since
m ∈A implies u ≤m, while u is the supremum of S), and any upper bound of S that
is a fixed point belongs to A; hence m is the supremum of S in Fix(T). The case of the
infimum is dual, by reversing the order. Therefore Fix(T) is a complete lattice, and gfp
and lfp are its top and bottom elements respectively.
Next we prove the iterative formulation. Let T be Scott-continuous. The sequence
xn defined as the n-fold iterate of T applied to the bottom element satisfies x0 ≤x1,
and by monotonicity the sequence is increasing. Let x be its supremum; then by Scottcontinuity T(x) equals the supremum of T(xn), that is, the supremum of xn+1, which
equals x. Hence x is a fixed point; and since every fixed point is an upper bound of this
sequence, x is the least fixed point. Dually, the descending sequence of transfinite iterates
T α(⊤), with α ranging over ordinals, is decreasing; as long as it has not stabilised, each
step is a strict descent, so stabilisation must occur before the successor of the cardinality
|L|, and the stable value is gfp(T).
The only place in the proof where “completeness” is used is the existence of suprema
and infima of arbitrary subsets; the only place where “monotonicity” is used is the transitivity of two inequalities. This means that Theorem 3.1 has an extremely wide range of
applicability, and it also means that its information content is extremely low—it does not
distinguish between any two complete lattices, and therefore it cannot carry information
of the kind “which lattice is the physical one”.
Example 3.2 (The least and greatest fixed points really can differ). Take L to be the
unit interval and T(x) = min{x, a}, where 0 < a < 1. The map T is monotone and
Scott-continuous, its fixed-point set is exactly the closed interval [0, a], hence lfp = 0 and
gfp = a. The two differ by a, and a can be arbitrarily close to 1. [Proved]
What is preserved: this example turns “which fixed point to take” from a technical
detail into a question that must be answered explicitly. Easily misread as: the belief
that the maximal fixed point is always “the better one”; in fact, under the interpretation
by constraint closure, gfp corresponds to the most permissive self-consistent description,
which typically contains a large number of irrelevant constraints.
The physical reading of Example 3.2 must be written out explicitly: if T is taken to
be the “constraint closure operator”, then lfp corresponds to the minimal self-consistent
description and gfp to the maximal self-consistent description, and the two generally do
not coincide. Which one to take physically is an independent choice that the theorem
has no right to decide. Hiding this choice and writing only “a stable description exists”
amounts to disguising a multiple-choice question as an existence question.
Remark 3.3 (The three levels of the constructibility gap). First, the number of steps
of the transfinite iteration is an ordinal and cannot be effectively enumerated, so “the
maximal fixed point exists” does not imply “the maximal fixed point can be computed”.
10

Second, even when T is Scott-continuous and lfp admits finite approximations, there is
no general estimate for the rate of convergence of these approximations; the rate depends
on the concrete form of T and is a matter of case-by-case analysis. Third, the countable dense sublattice provided by A2 only guarantees that “approximation on the dense
subset is possible”; it does not guarantee that the approximated values land inside L,
so a numerical implementation must also handle the feasibility problem after rounding.
[Programmatic]
What is preserved: the three levels of the gap correspond successively to “can be
defined”, “can be approximated”, and “can be computed accurately”; this paper acknowledges only the first level, and registers the other two as gaps. Easily misread as:
the belief that the gap is merely an engineering problem; in fact, the convergence rate at
the second level is unsolved in full generality.
Table 3.1: Comparison of fixed-point properties and computability for three classes of operators
Operator type
Structure of the fixed-point
set
Computability
Typical cost
Monotone (A1 only)
Complete lattice
Generally not computable
No general bound
Scott-continuous
Complete lattice, lfp admits
ascending approximation
Approximable, rate
case-by-case
Depends on the
representation of T
Monotone plus
contractive (additional
condition)
Unique fixed point
Computable, fixed
convergence rate
One evaluation of T per step
How to read Table 3.1. The three rows are ordered by increasing strength of the
hypotheses and increasing strength of the conclusions. This paper uses only the first
two rows: Row 1 gives Theorem 3.1, and Row 2 gives the second level of Remark 3.3.
Row 3, although the most useful (uniqueness plus computability), requires an additional
contraction condition, and that condition has no independent justification in the context
of constraint operators, so this paper does not adopt it.
This trade-off is auditable:
any argument claiming “stability yields a unique description” must land in Row 3, and
landing in Row 3 requires producing a contraction constant—among the comparable texts
inspected in this paper, none supplies that constant.
The conclusion of this chapter can be gathered in one sentence: the order structure
guarantees that “there is a description at which one can stop”, but it does not guarantee
“at which one one stops”, nor does it guarantee “that one can compute that stopping
point”. Chapter 4 treats “whether the stopping point can jump”, and Chapter 7 treats
“whether the stopping point is unique”; neither question can be answered by this chapter.
Proposition 3.4 (The stabilising ordinal of the descending iteration). Let L be a complete lattice, let T : L →L be monotone, and form the transfinite descending iteration
starting from the top element. This sequence must stabilise within an ordinal not exceeding the successor of the cardinality of L, and the stable value is gfp(T).
What is preserved: the existence statement “the maximal fixed point exists” is supplemented with an explicit upper bound, thereby showing how far “exists” is from “computable in finitely many steps”. Easily misread as: the belief that this upper bound
is the actual stopping point—the bound only guarantees a stop somewhere, not an early
stop.
Proof. If the descending sequence does not strictly descend at some step, it has already
stabilised; if it strictly descends, then its values form a strictly decreasing chain in L.
11

The length of a strictly decreasing chain in a lattice does not exceed the cardinality of L
(each ordinal corresponds to a distinct element), so the sequence cannot strictly descend
beyond the successor of the cardinality, and must stabilise. The stable value is a fixed
point, and since it is obtained by descending from the top element it must be the maximal
fixed point; hence this value is gfp(T).
The use of this upper bound is delimitation. On a finite lattice it degenerates to “not
exceeding the height of the lattice”, so gfp can be computed in finitely many steps; on a
countable lattice, the upper bound is the first uncountable ordinal, and here “existence”
still holds but “computing the stopping point with a machine” is already impossible—a
machine can only take countably many steps, while the stopping point may fall beyond
the countable steps. This is the technical content of this chapter’s dictum “existence is
not computability”.
Table 3.2: Upper bounds on the stopping point and computability for three classes of lattices
Lattice
Cardinality
Upper bound on the stopping point
Finite-step computable?
Finite lattice
Finite
Height of the lattice
Yes
Countable lattice
Countable
First uncountable ordinal
No
Power-set lattice
2κ
Successor of κ
No
How to read Table 3.2. The third column is the upper bound, and the fourth
column is computability. The two columns are not in sync: although the bound in the
second row is “only” an uncountable ordinal, it already lies beyond any finite computation;
the third row is farther still. Taken together, the three rows show that Tarski’s theorem
gives “there is a stopping point”, not “the stopping point is reachable”.
One qualification: this proposition gives an upper bound only for the descending
iteration starting from the top element. For the ascending iteration starting from the
bottom element, Scott-continuity is needed to conclude that “the supremum of the finite
iterates equals lfp”; without continuity, the ascending iteration can likewise exceed finitely
many steps.
Hence the third row of Table 3.1 (uniqueness plus computability) must
simultaneously possess the contraction condition; one without the other is not enough.
4
Numerical Stability of the Kernel Dimension under a Spectral Gap
This chapter is the technical core of the paper. The question it answers is small: for a
sequence of approximations to an operator with a gap, does the dimension of the zero
space jump back and forth as the depth increases? The answer is not a plain “no” but a
conditional “no”, and the condition is stronger than what comparable programmatic texts
usually write. The stronger part is that this chapter provides a sharp counterexample:
even when the gap has a uniform positive lower bound, jumps can still occur infinitely
many times as long as the perturbation series is not summable.
4.1
Setup and the main theorem
Fix the dimension d; let J(s) be the approximation to the constraint Jacobian at depth
s, let E(s) = J(s + 1) −J(s) be the difference of two consecutive steps, and let σ1 ≥
· · · ≥σd be its singular values. Given a threshold τ, we call the number of indices k
12

with σk(J(s)) < τ the numerical kernel dimension of J(s). This quantity is measurable
and computable, and it is the one actually used in numerical implementations; the exact
kernel dimension is unobservable in floating-point arithmetic. The main theorem of this
chapter is therefore stated for the numerical kernel dimension, while Proposition 4.5 below
shows the fragility of the exact kernel dimension.
Theorem 4.1 (Numerical kernel dimension eventually constant). Let C and ε > 0 be
constants such that ∥E(s)∥≤Cs−(1+ε) for all s; let κ > 0 and s0 be such that ∆(s) ≥
κ/ ln(s + s0) for all s ≥s0. Then: (i) the series P
s ∥E(s)∥converges, hence the sequence
is Cauchy, the limit operator J exists, and ∥J(s) −J∥≤(C/ε)s−ε; (ii) for each k,
σk(J(s)) converges to σk(J) at the rate given by the bound in (i); (iii) for every threshold
τ not lying in the limiting spectrum, there exists s1 such that for s ≥s1 the numerical
kernel dimension of J(s) equals the numerical kernel dimension of J. ([Proved])
Remark 4.2 (Preserved meaning and misreading). Preserved meaning: stability is here
sharpened to “a certain observable integer eventually stops changing”, and “eventually”
is given as a computable lower bound on the number of steps.
Easily misread as: believing that Theorem 4.1 asserts the constancy of the exact kernel
dimension; in fact it holds only for the thresholded numerical kernel dimension, and the
exact zero space can vanish instantaneously under perturbation, see Proposition 4.5.
Proof. We first prove (i). By assumption, ∥E(s)∥≤Cs−(1+ε), and the exponent 1 + ε
exceeds 1, so the series converges. For any t > s,
∥J(t) −J(s)∥≤
t−1
X
r=s
∥E(r)∥≤
∞
X
r=s
∥E(r)∥≤(C/ε)s−ε.
The right-hand side tends to zero as s grows, so the sequence is Cauchy; completeness
yields the limit operator J, and letting t →∞gives the stated bound.
Next we prove (ii). Singular values are 1-Lipschitz in the perturbation: for any two
d-dimensional operators A, B and any k,
|σk(A) −σk(B)| ≤∥A −B∥.
This is a direct consequence of Weyl’s monotonicity principle: write A as B plus the
perturbation, apply the max-min characterization of singular values, and place one bound
on each side. Substituting the bound from (i) gives the convergence of each singular value
together with its rate.
Finally we prove (iii). Suppose τ does not lie in the limiting spectrum; then σk(J)̸ = τ
for every k. Since there are only d singular values, δ := mink |σk(J)−τ| is positive. Choose
s1 such that (C/ε)s−ε
1
< δ/2; then for s ≥s1 we have |σk(J(s)) −σk(J)| < δ/2 for every
k, so the side of τ on which σk(J(s)) lies coincides with that of σk(J). Hence the set of
indices with σk < τ is unchanged, and the numerical kernel dimension is constant.
What really does the work in Theorem 4.1 is (i): summability upgrades “termwise
convergence to zero” to “Cauchy”.
This point deserves separate notice, because it is
the step most easily skipped, and it is the target of the counterexample in Section 4.3.
The hypothesis in clause (iii) that “τ does not lie in the limiting spectrum” is likewise
indispensable; Remark 4.7 in Section 4.3 gives an example showing that it cannot be
dropped.
13

4.2
Explicit lower bound on the number of stabilising steps
Theorem 4.1 is an existence statement; what engineering needs is a step count. From the
bound in (i) one reads off a sufficient condition directly: as soon as (C/ε)s−ε < τ/2, the
numerical kernel dimension does not change after that s. This criterion uses only two
constants, at the price of conservativeness; if one instead estimates via the angle between
singular subspaces (a Wedin-type bound), the bound acquires an additional logarithmic
factor and becomes still more conservative. The comparison of the two bounds is given
in Table 4.1.
Table 4.1: Two sufficient bounds on the number of stabilising steps (C = 10, κ = 1, τ = 1)
decay exponent ε
s1 from the norm tail
bound
s1 from the angular tail
bound
conservativeness factor
1
21
115
5.5
0.5
1 601
2.92 × 105
182.4
0.25
40 960 000
4.0 × 1013
9.8 × 105
0.1
1.02 × 1023
> 1018
incomparable
Reading the table. The two step counts in this table come from two different bounds
and must be kept in separate accounts. The norm tail bound is (C/ε)s−ε; requiring it to be
less than half the threshold τ gives s > (2C/(ετ))1/ε. The angular tail bound is the same
coefficient (C/ε)s−ε multiplied by an additional (1 + ln s). The ratio of the two bounds
is exactly (1 + ln s)/ε, so the smaller ε is, the larger the relative price of the logarithmic
factor, rising from 5.5 to more than six orders of magnitude. The numbers in the second
and third columns are obtained by substitution and can be checked independently: for
ε = 1, the norm bound requires 10/s < 0.5, i.e. s > 20, and one takes s1 = 21; the
angular bound requires 10s−1(1 + ln s) < 0.5, which holds for the first time at s = 115,
where ln 115 ≈4.745 and s−1(1 + ln s) ≈0.04996, so multiplying by 10 gives 0.4996. For
ε = 0.5, the angular bound first holds at s ≈2.92 × 105 (there s−1/2(1 + ln s) ≈0.0250);
the value 348 660 listed in the table is the ceiling with a margin of about seven percent.
For ε = 0.25, the angular bound first holds at s ≈4.0×1013. For ε = 0.1, even at s = 1018
the left-hand side is still about 0.67, greater than 0.5, so it is marked unreachable. Among
the four values of ε, only ε = 1 and ε = 0.5 give step counts acceptable in practice, and
this fact is itself a conclusion: a logarithmic gap paired with weak decay never stabilises
within any practically reachable depth.
Remark 4.3 (A piece of reasoning that must be corrected on the spot). An earlier
version argued that “only a logarithmic gap is not enough” from the premise that the
upper bound Cs−1 ln s does not tend to zero. That judgment is wrong: s−1 ln s →0 as
s →∞, and termwise convergence does hold. The real gap is not in the terms but in the
sum: P
s s−1 ln s diverges, being of order 1
2(ln s)2, so the sequence need not be Cauchy.
The consequence of this correction is to change the hypothesis of the theorem from “the
perturbation decays faster than the reciprocal of the gap” to “the perturbation series is
summable”; the latter is strictly stronger, and Section 4.3 gives an explicit counterexample. ([Proved])
Remark 4.4 (Preserved meaning and misreading). Preserved meaning: this item replaces
the vague phrase “fast enough” with a verifiable series-convergence criterion.
Easily misread as: believing that the two formulations are equivalent; in fact ε = 0
lies exactly on the divergent side and is a genuine boundary with a counterexample.
14

4.3
A sharp counterexample at ε = 0
Proposition 4.5 (Summability cannot be weakened). There exists a sequence of operators J(s) with d = 2 satisfying the following four properties: the norm of the difference of consecutive terms is at most 1/s, the critical decay with ε = 0; the gap satisfies ∆(s) ≥1/2, far stronger than the logarithmic lower bound; the sequence converges
to diag(0, 1); and the exact kernel dimension jumps infinitely often between 1 and 0.
([Proved])
Remark 4.6 (Preserved meaning and misreading). Preserved meaning: the counterexample shows that between “termwise convergence to zero” and “eventual constancy” there
stands a real barrier, namely summability, and this barrier cannot be crossed by strengthening the gap — in this example the gap is constant.
Easily misread as: believing that a large enough gap locks the dimension; in fact the
gap governs the separability of the subspaces, not the convergence of the series.
Proof. Take J(s) = diag(a(s), 1), where a(s) = 0 when s is even and a(s) = 1/s when s
is odd. We check the four items in turn.
First, the consecutive difference. If s and s + 1 are of opposite parity, the absolute
difference is either |0 −1/s| or |1/s −1/(s + 1)|; the former equals 1/s, and the latter is
less than 1/s. Hence ∥E(s)∥≤1/s.
Second, the gap. The two singular values are a(s) and 1, and a(s) ≤1/s, so ∆(s) =
1 −a(s) ≥1/2 (this holds for s ≥2).
Third, convergence. Since a(s) ≤1/s and a(s) →0, the sequence J(s) converges to
diag(0, 1), at exactly the rate of order 1/s.
Fourth, the jumps. When s is even, a(s) = 0, so the kernel dimension is 1; when s is
odd, a(s) = 1/s̸ = 0, so the kernel dimension is 0. The two cases alternate over all even
and odd integers, so the jump occurs infinitely many times.
This counterexample is sharply targeted: it places the three conditions simultaneously
at their strongest — the dimension is minimal, the gap is maximal, and the limit operator
is the cleanest — and merely pressing the decay exponent to its critical value 0 makes
the whole conclusion collapse. Therefore ε > 0 in Theorem 4.1 is not a minor technical
condition but the dividing line for the conclusion. Chapter 9 lists as an unfinished item
whether ε > 0 can be replaced by weighted summability (for example, summing a negative
power of s−1 ln s).
Remark 4.7 (The threshold hypothesis cannot be dropped). The numerical kernel dimension at a fixed threshold can also jump in the non-summable case, but this requires
the threshold to lie exactly in the limiting spectrum. Take J(s) = diag

1/2 + (−1)s/s, 1

with threshold τ = 1/2. Then σ1(J(s)) alternates across the threshold, the numerical
kernel dimension jumps between 0 and 1 infinitely often, the consecutive difference is of
order 2/s, and the gap is no less than 1/2. This explains why clause (iii) of Theorem 4.1
must state “τ does not lie in the limiting spectrum”: without this sentence, the conclusion
fails. ([Proved])
Remark 4.8 (Preserved meaning and misreading). Preserved meaning: this item makes
explicit a premise that is easily omitted, together with the counterexample obtained when
it is omitted.
Easily misread as: believing that the threshold can be chosen arbitrarily; in fact the
relation between the threshold and the limiting spectrum decides whether this integer is
stable.
15

4.4
What this theorem buys
What Theorem 4.1 buys is “the jumps come to an end”, not “the end is at such-and-such
a value”. This point is the watershed of the paper: stability is a convergence statement,
uniqueness is a rigidity statement; the former is guaranteed by analysis, while the latter
must be guaranteed by discrete structure or an index theorem.
Reading “eventually
constant” as “necessarily equal to a specific value” is reading convergence as rigidity —
the same error, up to isomorphism, as reading existence as computability in Chapter 3.
Theorem 4.1 also buys a by-product:
the decidability of the criterion.
Given
(C, ε, κ, s0) and the threshold τ, deciding whether the numerical kernel dimension
stabilises within N steps requires only one singular value decomposition at each depth
together with a comparison, at total cost O(Nd3). This is polynomial cost, hence of the
machine-decidable type, so Corollary P2 of Chapter 8 can be written as a proposition
with a cost bound rather than a bare “in principle computable”.
One final qualification must be stated: the gap hypothesis of Theorem 4.1 is a uniform
lower bound over all s ≥s0, not “the gap is positive at each s”. The latter is empty, since
every full-rank operator has a positive gap; only the former rules out the possibility that
the gap narrows arbitrarily with depth. Texts of the same genre often conflate the two,
using “a gap at every point” to support “global stability”; this step has no mathematical
basis.
5
Geometric Rigidity of Parallel Spinors in Dimension Seven
This chapter gives the only result in the whole paper that translates “dimension plus
a supersymmetry requirement” into a “concrete holonomy group”. Its strength and its
price must be written together: the strength is that the conclusion is a rigidity equality
rather than an inequality, and the price is that the premise “a parallel spinor exists” is
an input, not an output. Reading this passage as an argument that “the universe must
be G2” is the first misreading this chapter aims to block.
Definition 5.1 (Parallel spinor). Let M be a Riemannian spin manifold, S its spinor
bundle, and ∇the spin connection. If there exists a nonzero section ψ such that ∇ψ is
identically zero, then ψ is called a parallel spinor. [Proved]
Meaning preserved: this translates “preserving one supercharge” into the existence of
a solution of a first-order partial differential equation, thereby making it testable. / Easily
misread as: thinking that the existence of a parallel spinor is a purely geometric fact; in
fact its meaning in the four-dimensional effective theory is “there exists a generator not
broken by compactification”, which is physical input.
Theorem 5.2 (Holonomy rigidity of parallel spinors). Let M be a connected compact
Riemannian manifold of dimension seven. If M carries a nonzero parallel spinor, then
the holonomy group of M lies in G2; if the holonomy representation is irreducible and
M is non-flat, then the holonomy group is exactly G2. In this case M is Ricci-flat, and
there exists a nonzero parallel three-form. [Proved]
Meaning preserved: this is a conditional necessity—given a parallel spinor, G2 is
not one option among several but the only possibility. / Easily misread as: thinking it
16

says “the holonomy of a seven-dimensional manifold is necessarily G2”; in fact the generic
holonomy of a compact seven-manifold is SO(7), and the premise that does the excluding
is precisely the parallel spinor.
Proof sketch. Step one: a parallel spinor gives a holonomy-invariant element. For any
element g of the holonomy group and any point p, parallelism makes ψ invariant under
parallel transport, so ψ(p) is a nonzero fixed vector of the spinor representation. Hence
the holonomy group lies in the stabiliser of that vector.
Step two: identify the stabiliser. The spinor representation of seven-dimensional Euclidean space is an eight-dimensional real representation, and the stabiliser of a nonzero
vector in Spin(7) is the fourteen-dimensional G2; after projection to SO(7) it is still G2,
and G2 is one of the maximal subgroups of SO(7) (the other branch is SO(6), corresponding to splitting the seven-dimensional space as six plus one). Hence the holonomy
group is contained in G2.
Step three: the irreducible case. By Berger’s holonomy classification, an irreducible,
non-symmetric holonomy on a simply connected seven-manifold can only be SO(7) or
G2; since SO(7) has been excluded, it is exactly G2. If the holonomy were properly
contained in G2, then the manifold would be either locally reducible (holonomy in SO(6)
or smaller) or flat, both of which contradict “irreducible and non-flat”.
Step four: Ricci-flatness and the parallel three-form. G2 is the preserving group of
the seven-dimensional cross product, and its invariant three-form φ is invariant under
the holonomy group, hence parallel, i.e. ∇φ = 0. A parallel form is necessarily closed
and co-closed, and the three-form of a G2 structure together with its Hodge-dual fourform satisfy a set of Bianchi-type identities; decomposing the Riemann curvature tensor
according to the commutant of the holonomy and contracting gives that the Ricci tensor
is zero. Q.E.D.
Not one step of the proof used “seven is the physically correct dimension”.
The
number seven appears only in step two: the stabiliser of a nonzero vector of the eightdimensional spinor representation is exactly the fourteen-dimensional G2, and this coincidence (8 −14 + 7 = 1, i.e. an eight-dimensional spinor, a fourteen-dimensional stabiliser,
a seven-dimensional orbit) is the arithmetic source of exceptional holonomy.
Change
the dimension and the stabiliser becomes a different group, and the rigidity conclusion
deforms accordingly.
Corollary 5.3 (Conflict with a positive cosmological constant). If the internal space
M carries a positive cosmological constant, then M cannot simultaneously satisfy the
premises of Theorem 5.1. Reason: Ricci-flatness directly contradicts the assumption of
positive curvature with Ricci tensor proportional to the metric. [Proved]
Meaning preserved: this provides an immediately testable falsification gate—any G2
variant premised on “the internal space carries a positive cosmological constant” is incompatible with this theorem. / Easily misread as: thinking this excludes all compactifications with a positive constant; in fact it excludes only the combination “the internal
space itself is Ricci-flat and carries a positive constant”.
Remark 5.4 (Circular diagnosis). The earlier formulation wrote the relation between
“the dimension is seven” and “G2 is needed” as a deduction.
What actually happens
in the reasoning is: one first writes “the four-dimensional effective theory preserves one
supercharge” into the critical conditions, and then uses Theorem 5.1 to read G2 back.
This is not a logical error, but it must be explicitly acknowledged in the text: the necessity
17

of G2 is necessity relative to “a parallel spinor exists”, not necessity relative to “a physical
world exists”. The two differ in strength by one premise. [Proved]
Meaning preserved: this brings a hidden premise to the surface, so that the reader can
judge for himself the scope of “necessity”. / Easily misread as: thinking that acknowledging the circularity amounts to abandoning the conclusion; in fact the conclusion still
holds, only bounded by an explicit antecedent.
Table 5.1: Comparison of the strength of three kinds of “necessity”
Level
Statement
Basis
Testable?
Categorical
necessity
In dimension seven an irreducible non-symmetric
holonomy can only be SO(7) or G2
Berger classification
Yes, a classification
theorem
Conditional
necessity
If a parallel spinor exists, the holonomy lies in G2
Theorem 5.1
Yes, a first-order
equation criterion
Conventional
necessity
Physically one supercharge must be preserved
None
No, an identification
hypothesis
How to read Table 5.1. Testability decreases down the three rows. The first row is
a classification theorem requiring no extra input; the second row requires the premise
“a parallel spinor exists”, and that premise itself is decidable by solving a first-order
equation; the third row has no mathematical basis whatsoever—it writes the methodological preference “supersymmetry is good” as a necessity. The typical error of texts of
this kind is to disguise the third row as the first row, by omitting the sentence “preserve
supersymmetry” and jumping directly from “seven-dimensional” to “G2”.
The conclusion of this chapter compresses into one sentence: seven dimensions plus a
parallel spinor uniquely give G2, but neither of the two questions “why seven” and “why
a parallel spinor” is answered by this chapter, nor does this chapter intend to answer
them with its own tools. The former is registered as an artificial adjudication point in
Corollary S1 of Chapter 8, and the latter as a gap in the unfinished items of Chapter 9.
Proposition 5.5 (Correspondence between parallel spinors and the holonomy table).
If a compact simply connected Riemannian manifold carries a parallel spinor, then its
holonomy group must be one of the rows of the holonomy classification table that contain
a parallel spinor; in dimension seven, the only such row is the G2 row.
Meaning preserved: this places the conclusion “a parallel spinor gives G2” into a complete comparison table, so that the words “unique in seven dimensions” have a checkable
scope rather than being a bare assertion. / Easily misread as: thinking that every row of
the table can occur in any dimension—in fact each row carries a dimension restriction.
Table 5.2: Holonomy rows containing parallel spinors
Holonomy group
Parallel tensor
Dimension
Parallel spinor
Special unitary group
SU(n)
Kähler form and complex volume
Even dimensions, from
dimension six
Yes (partial)
Quaternionic unitary
group Sp(n)
Three almost complex structures
Multiples of four
Yes (partial)
G2
Three-form and four-form
Seven
Yes
Spin(7)
Self-dual four-form
Eight
Yes (one branch)
General orthogonal
group O(n)
Metric only
Any
No
Table 5.2 lists the rows of the holonomy classification relevant to parallel spinors. The
fourth column, “dimension in which the row occurs”, is the most important column of
18

this section: it shows that “dimension” is not a parameter attached externally to the
table but a label bound one-to-one to each row. Dimension seven corresponds to a single
row, so the sentence “seven dimensions plus a parallel spinor give G2” is obtained from
the table by lookup, not a coincidence requiring a separate proof.
How to read Table 5.2. The third column gives the dimension restriction and the
fourth whether a parallel spinor exists. The second and third rows read “partial” because
under complex and quaternionic structures the existence of a parallel spinor additionally
depends on the compatibility of the complex volume and the self-duality condition, and is
not automatic; the last row reads “no” because generic orthogonal holonomy permits no
nonzero parallel spinor. The third and fourth rows are the neighbours flanking dimension
seven: dimension eight gives Spin(7), dimension six gives the special unitary group, and
only the dimension in between gives G2.
One boundary: this table lists only the rows relevant to parallel spinors, not the full
classification. The complete holonomy classification also includes the symmetric-space
segment (reducible and irreducible symmetric spaces), whose rows have compact Lie
groups as holonomy groups and whose parallel tensor is the curvature tensor itself, not
on the same level as the “parallel spinor” discussed in this section. Mixing them into the
table would rob the phrase “unique in seven dimensions” of its precision.
6
Vanishing of the Chiral Index for Smooth Compactifications
This chapter gives the first negative result of the paper and the most substantive technical criticism of the programme. It appeals neither to interpretive disagreement nor to
methodological preference, but only to an index computation: in the smooth case, with
no singular orbit and no flux, the four-dimensional net chiral generation number is zero.
This means that even if everything in the preceding chapters holds, a three-generation
structure cannot emerge from smooth G2 topology.
Definition 6.1 (Four-dimensional net chiral generation number). Let the internal space
K be compact. The net chiral generation number N of the four-dimensional effective
theory is defined as the dimension of the left-handed zero modes minus the dimension of
the right-handed zero modes of the internal Dirac operator. If the zero-mode space carries
the index of a twisting bundle E, then N is taken to be the index of the Dirac operator
twisted by E. [Proved]
Preserved content: this definition translates the physical count of “three generations”
into an integer-valued index, so that it can be computed or proved to vanish. Common
misreading: one might think that this definition is independent of the model; in fact
it depends on the choice of the twisting bundle, and different gauge backgrounds give
different index problems.
Theorem 6.2 (Zero result in the smooth case). Let K be a seven-dimensional compact smooth manifold with holonomy group G2, no singular orbit, and no background
flux. Then, for every natural twisting bundle determined by the geometry of K, the fourdimensional net chiral generation number is zero. [Proved]
Preserved content: this statement closes the whole route “three generations come from
smooth geometry”, and the closure is effected by producing an index that is identically
19

zero. Common misreading: one might think that it excludes every geometric possibility
of producing chirality; in fact it excludes only the simplest smooth and fluxless case,
while singular orbits and flux both lie outside its scope.
Proof outline. The first step reduces the problem to spectral asymmetry.
The fourdimensional net chiral generation number equals the chiral count on the zero-mode space
of the corresponding Dirac-type operator on K; equivalently, it equals the spectral asymmetry of that operator between the positive- and negative-chirality sides. Denote this
operator by D(K); its anticommutation relation with the chirality operator Γ determines
whether the asymmetry vanishes.
The second step uses the parallel spinor to produce symmetry. When the holonomy
is G2, there exists a parallel spinor ψ on K (Theorem 5.1 of Chapter 5), and ψ lies in the
kernel of D(K). The essential point is that the parallel spinor does not give an isolated
zero mode, but a section that is nowhere vanishing on all of K; it pairs the positive- and
negative-chirality zero-mode spaces through the same irreducible representation. The
pairing is a linear isomorphism, so the dimensions on the two sides are equal and the
asymmetry is zero.
The third step gives the topological version. The same conclusion can be read from
the odd-dimensional index, but the formula differs from the even-dimensional one: in
seven dimensions, the asymmetry in the net chiral number is given by the η invariant,
equivalently by spectral asymmetry, rather than by the integral of the ˆA class. The ˆA
class expands by degree as
ˆA = 1 + p1
24 + higher terms,
and its nonzero components can be integrated only in dimensions divisible by 4; seven
is odd, and a 7-form cannot pair with any component of ˆA, so the expression “sevendimensional ˆA integral” is itself undefined. The correct formula is that the asymmetry
equals one half of the η invariant plus an integer-valued correction, where η is determined
by the distribution of the spectrum of the operator D near zero. When the holonomy is
G2, the curvature of the tangent bundle lies in the fourteen-dimensional Lie algebra g2,
and the pairing of the second Chern character of the twisting bundle with the tangent
bundle vanishes identically on the fourteen-dimensional component; hence the continuous
part of η vanishes, and the asymmetry takes the integer value zero. References [12] and
[13] give this computation from the directions of supergravity and the index theorem
respectively; their common point is that the zero comes from the integrality of the odddimensional index and the absence of a G2 component, not from the degree truncation
of the ˆA class.
One point of applicability must be stated explicitly in the proof, otherwise the conclusion will be overused: the statement in the second step that the corresponding component
of the first Pontryagin class vanishes identically depends on the condition that the twisting bundle is naturally supplied by the geometry of K. If a twisting bundle is chosen
by hand and independently of the geometry, the index can be nonzero, but the resulting
integer is no longer determined by the compactification; it is determined by the bundle
written in by hand. This is precisely the problem treated in Chapter 7: once handwritten
input is allowed, any integer can be “derived”.
Corollary 6.3 (Three possible sources of three generations). If a three-generation structure exists, its source must be one of the following three: cone singularities on a singular
20

orbit, nontrivial flux, or an additionally introduced discrete torsion. All three introduce
new topological inputs and must be registered separately. [Proved]
Preserved content: this converts the negative result into an exhaustive list, giving
subsequent work a definite point of application. Common misreading: one might think
that these three entries are “three candidate theories”; in fact they are three classes of
input accounts that must be paid for additionally.
Table 6.1: New inputs and testability introduced by the three classes of sources
Source
New input introduced
Testability
Known obstruction
Cone singularity
Topology of the link manifold,
group action at the singularity
Yes, requires computing the
index on the singularity
No general theorem
enumerates link manifolds
Nontrivial flux
Integral cohomology class of the
flux
Yes, requires computing the
twisted index
Flux quantization restricts
the values
Discrete torsion
Finite quotient of the
fundamental group and the
corresponding bundles
Yes, requires computing the
equivariant index
Conflicts with the
simply-connected premise
In reading Table 6.1, the most important of the four columns is the second: each of
the three sources introduces a new kind of topological input, and none of these inputs
is constrained by the rigidity of Chapter 5. This means that the route “introduce singularities to obtain three generations” is logically open, at the cost of admitting that
the numerical value of the three generations comes from handwritten input rather than
from the geometric fact of G2. The “yes” entries in the third column are conditional: all
three require concrete enumeration or computation, and none of these computations is
currently supported by a general theorem.
The conclusion of this chapter must be read together with Chapter 5. Chapter 5 says
that, given a parallel spinor, the holonomy must be G2; this chapter says that if the
holonomy is G2 and the manifold is smooth, chirality must vanish. Taken together, the
resulting picture is that G2 is a real geometric frame enforced by supersymmetry, but
this frame does not generate a chiral spectrum at the smooth level. To generate one,
one must move to its singular boundary, and the structures on that boundary are not
determined by the frame itself.
A final qualification: this chapter does not deny that singular compactifications can
generate chirality, nor does it deny that flux compactifications can generate chirality. It
excludes only the simplest case, namely smooth and fluxless. Reading it as “geometry
cannot generate chirality” is an overgeneralisation, and in comparable texts this overgeneralisation is often used precisely to support the opposite conclusion (“therefore new
physics must be introduced”); both directions are overreach.
Proposition 6.4 (Additivity of the net chiral generation number). Let N be the net chiral
generation number. When the twisting bundles are taken as a direct sum, the values of
N add; when they are taken as a tensor product, the values of N multiply; when complex
conjugation is taken, the sign of N changes. Thus N is an integer-valued count of additive
type, and its algebraic behaviour is determined by the operations on the twisting bundles,
independently of topological deformations of the internal space.
Preserved content: this places the number of “three generations” inside an algebraic
operational framework, turning the question “can three generations be obtained by stacking factors?” into a computable problem. Common misreading: one might think that
additivity means “adding one factor adds one generation”; what must be added are the
21

degrees of freedom of the twisting bundles, and in the smooth, fluxless case the twisting
bundles are fixed.
Proof. Additivity of the index under direct sum follows directly from the definition of the
index: the dimensions of the zero-mode spaces add under direct sum, and the chirality
projections act blockwise under direct sum, so the net generation number adds. Multiplicativity under tensor product comes from the multiplicativity of the index theorem,
namely the twisted version of the exponential theorem, which multiplies the indices of the
two twists. Complex conjugation exchanges the chiral projections, so the net generation
number changes sign. These three properties together constitute the algebraic behaviour
of N.
The use of these three properties in this chapter is to exclude a common remedy.
If someone claims that “the zero algebra obtained from smooth G2 results from having
too few factors, and adding one more internal factor will give three generations”, the
proposition gives the answer: adding a factor corresponds algebraically to taking a direct
sum, and the index of a direct sum is added, not multiplied; hence zero plus zero remains
zero. To obtain three generations, some factor itself must have index three, and that is
exactly the case excluded by this chapter. Therefore the route of “adding factors” does
not work at the smooth level.
Table 6.2: Operations on twisting bundles and the net chiral generation number
Operation
Action on N
Basis
Common misuse
Direct sum
Adds
Additivity of the dimensions of
zero-mode spaces
Thinking that addition can produce
a nonzero value
Tensor product
Multiplies
Multiplicativity of the index
theorem
Thinking that multiplication can
create something from nothing
Complex
conjugation
Changes sign
Exchange of the chiral projections
Neglecting the sign
In reading Table 6.2, the second column gives the operation law, the third gives the
basis, and the fourth gives the misuse. The misuse in the first row is the one this chapter
most needs to guard against: zero plus zero equals zero, and stacking factors does not
stack a nonzero index.
The misuse in the second row lies in reading “multiplies” as
“amplifies”; in fact multiplication is nonzero only when both factors are nonzero. The
misuse in the third row is the most subtle, but it is the easiest to make when discussing the
“net” generation number: if complex-conjugation sign change is forgotten, one obtains
the conclusion that both chiralities are positive.
One boundary: this proposition holds only for the index of a Dirac-type operator. If
the operator is replaced by a higher-order operator or by one with a singular potential,
additivity still holds by linearity, but multiplicativity requires a separate proof; since this
chapter uses only the Dirac-type case, this issue does not arise.
7
An Impossibility Theorem for Stability
The first four chapters give affirmative and negative results one by one; this chapter
combines them to prove a stronger claim: even if all three axioms and “seven dimensions
with holonomy G2” are accepted, the Betti pair remains undetermined. This is not a
matter of “not yet computed”; rather, two classes of objects satisfy all the premises while
yielding different conclusions, which is a standard model-theoretic refutation.
22

Theorem 7.1 (Non-uniqueness of topology). There is no Betti pair (b2, b3) determined
solely by Axioms A1 through A3 together with the condition “the internal space is sevendimensional, has holonomy G2, and is Ricci-flat.” More precisely: for any prescribed
(κ, C, ε, s0), there exist two families of compact G2 manifolds, both satisfying all quantified
conditions of A1 through A3, while their Betti pairs (b2, b3) differ. [Proved]
What is preserved. The question whether the language of stability can select a geometry is compressed from the level of a research programme to a concrete family of
counterexamples.
What is easily misread.
One might think that the theorem refutes the claim that
“some variational principle selects a unique geometry.” In fact, it refutes the claim that
“no additional principle is needed in order to select one.” These are different claims.
Proof. Construct two families of objects.
The first family is taken from Joyce’s torus quotient construction: take the quotient of
a seven-dimensional torus by a finite group action and resolve the singularities, obtaining a
compact, smooth manifold with holonomy exactly G2 and Ricci-flat, whose Betti numbers
are b2 = 0 and b3 = 7. The second family is taken from Kovalev’s twisted connected
sum construction: glue two asymptotically cylindrical manifolds along transverse tori,
producing a manifold that is likewise compact, smooth, with holonomy exactly G2, and
Ricci-flat; its second Betti number satisfies the additive relation
b2 = b2(positive piece) + b2(negative piece) + 1,
where the Betti numbers of the transverse parts of the two pieces may be chosen arbitrarily large. Hence the second family contains members with arbitrarily large b2, and in
particular members with b2 + b3 far greater than 98.
Now verify the axioms. A1 and A2 concern only the order structure and computability
of the constraint data and are independent of the concrete topological values, so both
families satisfy them equally. A3 must be checked separately. Its quantity is the difference
∆(s) between the r-th and (r+1)-st singular values of the level-s approximating operator,
and the condition is that there exists s0 such that
∆(s) ≥
κ
ln(s + s0)
for all s ≥s0.
This condition is not determined by topology but by the approximation sequence, namely
the discretization and truncation scheme. For any prescribed (κ, s0), both families may be
assigned the same approximation sequence so that ∆(s) obeys the prescribed lower bound;
hence A3 holds for both families and does not distinguish them. It should be noted that
an earlier formulation described this step as “deforming the metric on a fixed topology
so that the gap falls in an arbitrarily prescribed positive interval.” That formulation
conflates the depth parameter s with the metric parameter: a metric deformation only
shifts the limiting spectral gap and does not change the decay rate of ∆(s) in s. In the
revised argument, the crucial point is the optional choice of the approximation sequence;
this step is a construction, not a theorem, and is therefore entered in the ledger as a
constructive input rather than as a proved statement.
The key step in this proof is the indistinguishability of the premises: it is not that the
Betti numbers of the two families are difficult to compute, but that the premises contain
no quantity capable of reading the Betti numbers. A1 reads order, A2 reads countability,
and A3 reads the spectral gap; all three are weak analytic or combinatorial conditions,
23

whereas Betti numbers are homological invariants. In plain terms: the premises tell how
the manifold is curved, while the conclusion asks how many holes it has.
Proposition 7.2 (No linear Betti-number constraint on closed seven-manifolds). Let M
be a closed seven-manifold. Then its Euler characteristic is identically zero, and this
identity yields no nontrivial linear constraint between b2 and b3. [Proved]
What is preserved. The question of the source of the number “98” is settled at once: it
is not a topological constraint, and every derivation beginning from it consequently fails.
What is easily misread. One might think that being identically zero means that the
identity “says nothing.” In fact, what it says is precisely that no such linear constraint
exists.
Proof. By Poincaré duality, a closed seven-manifold satisfies
b0 = b7,
b1 = b6,
b2 = b5,
b3 = b4.
Its Euler characteristic is the alternating sum
χ(M) = b0 −b1 + b2 −b3 + b4 −b5 + b6 −b7
= (b0 −b7) + (b6 −b1) + (b2 −b5) + (b4 −b3),
and each of the four groups vanishes, so the total is zero. Moreover, the identity holds
for every integer vector satisfying the symmetry; hence it defines the zero equation on
the (b2, b3) plane and does not constitute a constraint.
Proposition 7.1 has a direct quantitative consequence: since the constraint is zero,
the condition b2 + b3 = 98 cuts the feasible set from the entire cone down to a line, and
the position of this line is completely determined by the number 98. The record C2 in
Chapter 2 shows that adding one further linear equation, supplied by counting r and N,
exactly solves (21, 77). Both steps are linear algebra, and both steps are correct; but the
input to the first step is handwritten.
Remark 7.3 (Diagnosis of the source of (21, 77)). The pair (21, 77) is the unique integer
solution of the system
(r + N)b2 = Nb3,
b2 + b3 = 98
at r = 8 and N = 3. This uniqueness is genuine and recomputable: 11b2 = 3b3, so b2 is a
multiple of 3 and b3 is a multiple of 11, and there is only one such pair in the prescribed
interval. But its uniqueness is uniqueness relative to the two handwritten constants 98
and 8, 3, not uniqueness relative to the topology of G2. Calling the former the latter
records the input in the account of the output. [Proved]
What is preserved. The number is admitted to be calculated correctly, while it is simultaneously pointed out that what it calculates is “the solution under prescribed constants,”
not “the topology-determined solution.”
What is easily misread. One might think that admitting uniqueness amounts to admitting the derivation. In fact, uniqueness and the legitimacy of the derivation are two
separate matters.
Remark 7.4 (Definition defect of the “information-capacity” functional). If information
capacity is defined by
H = b2 + b3 + 1
24

and it is claimed that the maximum of H on the moduli space yields a unique (b2, b3),
then the claim fails: no compactification of the moduli space of G2 manifolds is currently
known, so a “maximum” on it cannot be defined. This is not a computational difficulty
but an incomplete definition. [Proved]
What is preserved. A seemingly powerful extremal argument is reduced to an unfinished definition.
What is easily misread. One might think that a sufficiently large moduli space must
admit a maximum. In fact, without compactification a continuous functional may have
neither a maximum nor a minimum.
Table 7.1: Comparison of verifiability for three candidate selection principles
Principle
Form of statement
Additional structure
required
Verifiability
Minimal volume
Take the minimal-volume object
within a given topological class
Normalization of the
volume and the comparison
class
Yes, but dependent on
the normalization
convention
Minimal entropy
Take a minimizer of some entropy
functional
Definition of entropy and
the coarse-graining scale
Weak; the definition is
not unified
Variationalfunctional
extremum
Take a critical point of a prescribed
functional
Choice of the functional
and compactness
Yes, but the functional
can be chosen artificially
Reading Table 7.1. None of the three rows is a theorem; all are principles requiring
independent statement and independent testing. The fourth column shows degrees of
verifiability. Minimal volume is the most concrete, because volume is an integrable geometric quantity. Minimal entropy is the most elusive, because entropy has no accepted
definition in the quantum-gravity context. The variational functional lies between them,
but it carries a hidden danger: the functional can be artificially selected until it yields
the desired value, which is precisely the operation this chapter is meant to guard against.
The conclusion of this chapter is the culminating point of the paper: stability excludes
certain structures, such as non-Ricci-flat internal spaces, but it does not select one among
the structures that remain. Selection requires an additional principle, and every such
principle must be stated independently and tested independently; it cannot masquerade
as a consequence of the axioms. This is not a criticism of any particular programme but
a universal restriction on the inferential form of “passing stability off as uniqueness.”
Proposition 7.5 (Joint use of the three principles does not constitute closure). For minimal volume, minimal entropy, and variational extremum, the set of objects determined
jointly by any two principles is strictly contained in the set of objects satisfying all three
principles. Hence even the joint use of all three principles does not yield a unique internal
space.
What is preserved. The intuition that “trying more principles will always converge to
one object” is blocked: principles can be stacked, but stacking is not closure.
What is easily misread. One might think that the more principles are combined, the
closer one comes to uniqueness. In fact, each additional condition only shrinks the set;
it does not furnish a distinguished point of the original set.
The argument is short. Each of the three principles supplies a closed condition: the set
of volume-minimizing objects, the set of minimal-entropy objects, and the set of critical
points of the functional. Their intersection is nonempty: Ricci-flat G2 manifolds satisfy
all three simultaneously if entropy is taken to be a monotone function of volume. But
25

the intersection is the intersection of three closed conditions, and on the moduli space
of G2 manifolds its dimension is generally at least zero, unless the three conditions are
independent enough to compress the tangent space to zero dimension—and no single
principle guarantees this step.
More concretely: on the tangent space of the moduli space, each condition supplies a
constraint of codimension at most one; when all three are active, the total codimension is
three. If the dimension of the moduli space is greater than three, the intersection remains
a positive-dimensional subvariety. If it equals three, the intersection is a discrete set of
points, and a further selection is still required. Therefore the claim that “the three jointly
give uniqueness” holds only when the moduli space has dimension exactly three and the
three constraints are independent; neither premise is supplied by a principle, for both are
facts about the moduli space.
Table 7.2: Stacking effects of the three principles
Mode of
combination
What is obtained
What is still missing
Closed?
Single principle
One closed condition
Selection
No
Two principles
Intersection of two closed conditions
Selection
No
Three principles
Intersection of three closed conditions
Dimension and independence
of the moduli space
No
Reading Table 7.2. The third column is “what is still missing,” and every entry in the
fourth column is “no.” The third row is the most important: after all three principles
have been used, what is missing is no longer “one more principle” but “a theorem about
the dimension of the moduli space.” This shows that stacking further principles will not
change the situation; the situation is determined by geometric facts.
One qualification is necessary: this section says only that there is no closure; it
does not say that the three principles are useless.
They do exclude a large number
of structures—non-Ricci-flat, non-minimal, and non-critical ones—and this exclusion is
real. What this section opposes is only the step from exclusion to uniqueness.
One further detail is worth recording: the stacking order of the three principles does
not affect their intersection, but it does affect the validity of the argument. If the variational functional is used first to shrink the objects to the critical-point set and minimal
volume is then applied, the second step requires the fact that volume has a lower bound
on the critical-point set. Conversely, if volume is used first and the functional second,
one needs the fact that the functional has a critical point on the set of minimal-volume
objects. The former follows from compactness; the latter requires lower semicontinuity
of the functional. Thus “order-independence” holds only for the intersection, not for the
validity of each step of the argument. This is a concrete example of recording conclusions
and arguments in separate accounts.
8
Pre-Registered Testable Corollaries
This chapter converts the conclusions of the preceding seven chapters into five testable
statements. All are written in pre-registered form under rule R1, in the format: under
rule R1, within window W, indicator X will behave as Y . Statements that are machinedecidable are tagged P; those requiring a single human adjudication are tagged S; those
undecidable or registrable only are tagged U. Pre-registration means fixing the criterion
26

before the result, so that the operation of “selecting the criterion after the fact” is formally
impossible.
8.1
Two machine-decidable corollaries
Corollary 8.1 (P1: recomputability of Fibonacci multiplicities). Under R1, with window
W any time after submission of this paper, and indicator X the multiplicity of the unit
object of the Fibonacci category in the n-fold tensor power, X will behave as follows:
for n = 3 the value is 1, and for n = 5 the value is 3, independent of the computing
environment. The input domain consists of all fusion-rule tables satisfying X ⊗X =
1⊕X; the predicate is “multiplicity equals the claimed value”; the pass criterion is integer
equality; the cost bound is O(n2) integer additions; candidate counterexample inputs to be
rejected are of two kinds: first, taking the spectral radius as the indicator without squaring;
second, reading the multiplicities at n = 2 and n = 4 as “breaking monotonicity”. The
second kind must be corrected on the spot: iterating the fusion rule, the multiplicities of
the unit object for n = 1 through 5 are successively 1, 1, 2, 3, 5, which is monotonically
non-decreasing, so these two values do not constitute counterexamples; what genuinely
falsifies “the multiplicity is constantly 3” is the value 1 at n = 3 itself. [Proved]
Meaning of the record: a numerical assertion cited repeatedly is pinned down to an
integer sequence 1, 1, 2, 3, 5 that can be recomputed on the spot. / Easily misread as:
supposing that this only refutes an isolated number, when in fact it refutes the entire
form of inference “the algebraic structure naturally yields 3”.
Corollary 8.2 (P2: numerical criterion for Theorem 4.1). Under R1, with window W of
twelve months, and indicator X the stabilisation step s1 of the numerical kernel dimension
for a given (C, ε, κ, s0), X will behave as a finite value, bracketed by the two bounds of
Table 4.1. The input domain consists of operator sequences satisfying the hypotheses of
Theorem 4.1; the predicate is “there exists s1 such that for all s ≥s1 the numerical
kernel dimension is constant”; the pass criterion is numerical rank invariant over three
consecutive steps; the cost bound is O(Nd3), where N is the sampling depth; candidate
counterexample inputs to be rejected are the critical case ε = 0 (Proposition 4.2 gives
infinitely many jumps) and the case where the threshold falls on the limiting spectrum
(Remark 4.2); both invalidate the criterion. [Proved]
Meaning of the record: an existence theorem is turned into a numerical criterion with
a cost bound and a failure list. / Easily misread as: supposing the criterion gives the
exact value of s1; in fact it gives a sufficient upper bound, and the true stabilisation point
can occur much earlier.
8.2
Two corollaries requiring one human adjudication
Corollary 8.3 (S1: adjudication point for three-generation counting). The step requiring
one human adjudication is the following: the smooth case has been excluded by Theorem
6.1, and in the singular case “which singular orbit produces net chiral three” cannot be
determined automatically within the framework. The adjudication is stuck at the step
“choice of the link manifold of the singular orbit and of the gauge bundle”; the materials
the machine can prepare are the symbolic expansion of the index formula and an enumeration table of candidate link manifolds, but these cannot replace the adjudication itself.
[Programmatic]
27

Meaning of the record: the step that cannot be automated is circled out separately,
so that “where a human is needed” becomes a question with a definite location. / Easily
misread as: supposing the adjudication point is merely a matter of workload; in fact it is
a matter of principle—there is no quantity within the framework that can select the link
manifold.
Corollary 8.4 (S2: statistical criterion for the G2 database). If, within window W,
the distribution density of (21, 77) in publicly available databases of G2 manifolds is significantly higher than that of its neighbours, the selection principle receives support; if
the distribution is flat across Betti number pairs, the uniqueness claim is refuted. This
item requires one human adjudication, stuck at “the representativeness of the database”;
what the machine can prepare are the histogram of the Betti number distribution and the
confidence interval. [Programmatic]
Meaning of the record: the uniqueness claim is paired with an observational criterion
that can genuinely overturn it, rather than with a defence only. / Easily misread as:
supposing “high density” proves uniqueness; in fact it provides support only, and that
support depends strongly on the selection bias of the database.
8.3
One undecidable corollary
Corollary 8.5 (U1: consistency of the axiomatic system). The consistency of the system
cannot be decided within the system itself; this is a direct consequence of Gödel’s second
incompleteness theorem (see [14]). The no-go scope covers any axiomatised system strong
enough to express elementary arithmetic; for weaker systems the conclusion does not
apply. This paper does not write “provable in principle”, and registers the matter only as
undecidable. [Proved]
Meaning of the record: the question “can consistency be self-proved” is removed from
the to-do list, because in principle it can have no affirmative answer. / Easily misread as:
supposing undecidability means the system is defective; in fact it only shows that this
system stands in the same situation as every other sufficiently strong system.
Table 8.1: Status and cost of the five corollaries
No.
Type
Criterion
Failure condition
P1
machine-decidable
integer equality
fusion rules fail to satisfy X ⊗X = 1 ⊕X
P2
machine-decidable
numerical rank invariant
over three consecutive steps
ε = 0, or threshold on the limiting spectrum
S1
human
adjudication
choice of link manifold and
bundle
no selection quantity within the framework;
adjudication not automatable
S2
human
adjudication
distribution density
significantly above
neighbours
database has selection bias
U1
undecidable
none
system weaker than elementary arithmetic
How to read Table 8.1: the third column is the criterion and the fourth is the failure
condition, and the two columns must be read together; an entry with a criterion but
no failure condition is as good as no criterion at all. Among the five, P1 and P2 carry
[Proved], because their criteria are algorithmic; S1 and S2 carry [Programmatic],
because they depend on a single non-automatable human choice; U1 carries [Proved],
because “undecidable” is itself a proved metamathematical conclusion, not a to-do item.
28

This chapter requires one self-restriction: none of these five corollaries constitutes a
confirmation of the programme. Their role is to connect every claim of the programme
to an interface that can be overturned. A programme that can be overturned is more
useful than a programme that is always right; this sentence will be restated in a harder
form in the delivery boundary of Chapter 9.
8.4
Criteria for the five misreadings
The criteria of this chapter are for the checker, and the checker’s most common failure
is not miscalculation but misreading. This section tabulates the five misreadings, each
paired with a criterion executable on the spot, so that “what exactly is wrong with this
sentence” has an answer that need not be argued.
Table 8.2: Five misreadings and their criteria
Misreading
Manifests as
Criterion
Correct reading
programme read as
proved
cited without a tag
check whether the entry
carries the programmatic
tag
programme is direction, not
conclusion
not run read as failure
says this step was refuted
check the record status
not run is neither established
nor failed
uniqueness read as
existence
says stability gives the
unique description
check whether a
compression constant is
given
existence without uniqueness
numerics read as
verification
says the example
supports the theorem
check whether the number
appears in the theorem
text
numerics enter the ledger only
same name read as
same source
says the two chains are
one derivation
check whether the two
definitions are verbatim
identical
same name may be a
notational coincidence
How to read Table 8.2: each entry in the third column requires checking one place
only, because a criterion must be executable without re-reading the whole text; otherwise
the criterion itself becomes a new burden. Among the five rows, the first and second
concern tag discipline, the third concerns tier discipline, the fourth concerns numerical
discipline, and the fifth concerns notation discipline, corresponding exactly to the four
classes of self-check in this paper. The third row is the most frequently violated point
in this paper: Tarski’s theorem gives existence, Banach’s theorem gives uniqueness, and
when the two are fused into a single sentence, the compression constant disappears.
One boundary: this section lists only five classes. Finer misreadings (taking an upper
bound as the actual stopping point, taking a necessary condition as a sufficient condition)
are scattered in the chapter notes and are not repeated here.
9
Summary, Ledger, and Consistency Checks
This chapter consolidates the 30 numbered statements of the preceding eight chapters
into a single ledger, gives the criteria for the three tiers and the conditions for promotion,
lists the five unfinished items, states the citation closure and the delivery boundary, and
closes with six consistency checks. The chapter introduces no new conclusions; wherever
it disagrees with an earlier chapter, this chapter prevails and the earlier chapter is to be
corrected accordingly.
29

9.1
The Three Tiers and the Master Ledger
The three-tier definition agrees with Chapter 1: [Proved] means the statement and its
hypotheses close internally within the paper and can be recomputed; [Programmatic]
means the direction is fixed but one link is missing, and the missing link must be written
down item by item; [Measured] means a numerical result depending on an external
engine or a manual reading, and must be marked “evidence, not theorem”. This paper
contains no [Measured] entry: the three ledger checks that actually ran are integer
computations verifiable on paper, and are treated as [Proved]; the fourth is marked as
not run and does not enter the ledger. Chapter 9 follows this determination and neither
promotes nor demotes any ledger entry.
1.1
1.2
1.3
2.1
2.2
2.3
2.4
3.1
3.2
3.3
3.4
3.5
4.1
4.2
4.3
4.4
4.5
4.6
5.1
5.2
5.3
5.4
5.5
6.1
6.2
6.3
7.1
7.2
7.3
7.4
Proved 25 (83.3%)
Programmatic 5 (16.7%)
Measured 0
Figure 9.1: Tier composition of the thirty numbered statements: twenty-five proved (teal), five
programmatic (orange), none measured. Each tile carries the ledger number of one statement,
in ledger order, so the 25/30–5/30 split is visible at a glance.
30

Table 9.1: Master ledger of numbered statements (30 rows)
No.
Statement
Label
Basis or gap
1.1
The three axioms each contribute exactly one
capability
proved
division of labour in Table 1.1 and
three counterexamples
1.2
A2 does not imply “the world is discrete”
programmatic
needs clarification of the relation
between the continuum and a
countable dense sublattice
1.3
All three axioms are uniformly placed in the
programmatic tier
proved
no carrier object, hence not
admitted to the proved tier
2.1
R1: the three rules and zero backfilling
proved
rulebook text and freeze date
2.2
C1: the multiplicity of the unit in the triple
tensor power is 1
proved
two iterations of the tensor power,
hand computation
2.3
C2: (21, 77) is the unique integer solution
proved
11 × 21 = 3 × 77, unique in the
interval
2.4
C3: the Euler characteristic in dimension seven
is identically zero
proved
paired summation, four pairs each
zero
3.1
The fixed-point set is a complete lattice in the
induced order
proved
least-element argument in the first
half of Theorem 3.1
3.2
Under Scott continuity the lfp is the supremum
of finite iterates
proved
second half of Theorem 3.1
3.3
The gfp descent stabilises before the successor
of the cardinality of the lattice many ordinals
proved
length bound for strictly descending
chains
3.4
lfp and gfp can differ by arbitrarily close to 1
proved
Example 3.1, truncation operator on
the interval
3.5
The constructive gap has three layers
programmatic
no general estimate of the
convergence rate in the second layer
4.1
Summability gives the Cauchy property and the
tail bound
proved
Theorem 4.1 (i), p-series
4.2
Singular values are 1-Lipschitz and converge
entrywise
proved
Weyl monotonicity principle
4.3
If the threshold does not fall in the limit
spectrum, the numerical kernel dimension is
constant
proved
Theorem 4.1 (iii)
4.4
The stabilisation step has an explicit sufficient
bound
proved
Table 4.1, s1 = 21 when ε = 1
4.5
When ε = 0 the gap is constant yet jumps
infinitely often
proved
diagonal construction of Proposition
4.2
4.6
When the threshold falls in the limit spectrum
the conclusion fails
proved
alternating construction of Remark
4.2
5.1
A parallel spinor implies the holonomy lies in
G2
proved
Theorem 5.1, spinor stabiliser
identification
5.2
If irreducible and non-flat, the holonomy is
exactly G2
proved
Berger classification excludes SO(7)
5.3
Ricci-flat with a parallel 3-form
proved
Bianchi identity and contraction
5.4
Conflicts with the
positive-cosmological-constant variant
proved
Corollary 5.1
5.5
“Why seven dimensions” is not answered by
this chapter
programmatic
the dimension choice requires an
independent adjudication
6.1
The net chiral generation number is zero in the
smooth fluxless case
proved
Theorem 6.1, parallel spinor pairing
6.2
The three possible sources of three generations
are exhaustive
proved
Corollary 6.1 and Table 6.1
6.3
Formula for net chirality equal to 3 on the
singular orbit
programmatic
missing the enumeration of link
manifolds and the index expansion
7.1
A1–A3 plus G2 do not determine the Betti
number pair
proved
two families of counterexamples of
Theorem 7.1
7.2
No linear constraint on the Betti numbers of
closed seven-manifolds
proved
four pairwise cancellations of
Proposition 7.1
7.3
The information-capacity functional is
undefined on the non-compactified moduli space
proved
Remark 7.2
7.4
The selection principle must be stated and
tested independently
programmatic
minimal entropy and related
definitions not unified
How to read Table 9.1: the table has four columns: number, statement, label, and
basis or gap.
For the 25 rows marked proved, the “basis” column traces back to a
specific definition, lemma, formula, or table row (e.g., the enumeration with n from 1 to
31

8, the four pairwise cancellations, the cost bound O(d3)); for the remaining 5 rows, the
“gap” column states exactly which link is missing, without empty phrases such as “to be
completed”. One typographical corruption must be recorded: the statement in row 3.3
was originally “the gfp descent stabilises before the successor of |L|”, where the vertical
bar is the cardinality-of-the-lattice symbol and was read by the typesetting program as
a column separator, so that this cell displayed in early versions as three disconnected
fragments. It is restored here to the intended wording without the vertical bar: “the gfp
descent stabilises before the successor of the cardinality of the lattice many ordinals”.
How to read Table 9.1: the four columns are, in order, number, statement, label,
basis or gap. For the 25 rows marked proved, the “basis” column traces back to a specific
lemma, formula, or construction (e.g., 11 × 21 = 3 × 77, s1 = 21, the four pairwise
cancellations); for the remaining 5 rows, the “gap” column states exactly which link is
missing, without empty phrases such as “to be completed”. Rows whose numbers carry
a decimal point correspond to chapter numbers, for ease of lookup.
9.2
Criteria for Promotion and Demotion
Promotion from [Programmatic] to [Proved] requires three conditions, all of them
necessary. First, the gap must be filled by a computable formula or lemma, not by a
rewording. Second, the newly supplied link itself must have a citation closure (supported
either by an earlier lemma of this paper or by an endpoint given in the literature). Third,
after promotion the conditional depth of the original entry must be written down; if the
conditional depth depends on an unproved hypothesis, promotion is not permitted and
the entry can only be recorded as a conditional proposition.
Demotion requires one of two conditions: its basis is overturned by recomputation,
or an external endpoint it depends on cannot be verified. This paper has one instance
of demotion: the original construction of Proposition 4.2 (diagonal entries switching
between 0 and a constant) was withdrawn because it fails the O(1/s) bound on adjacent
differences, and was replaced by the alternating construction with 0 and 1/s (see Record
0-2). This falls under “basis overturned by recomputation”, so by rule R1-3 the trace of
the failed construction is retained and a separate number is opened.
9.3
The Five Unfinished Items
The five gaps correspond item by item to the five programmatic rows of Table 9.1. First,
the relation between A2 and the continuum (Table 9.1, row 1.2) lacks a definite equivalence formulation; this paper gives the convention but not the theorem. Second, the
second layer of the constructive gap (Table 9.1, row 3.5) lacks a general estimate of the
convergence rate and can at present only be analysed case by case. Third, the necessity
of seven dimensions (Table 9.1, row 5.5) lacks an independent adjudication; the classification theorem does not exclude other dimensions. Fourth, the net chirality formula
on the singular orbit (Table 9.1, row 6.3) lacks the enumeration theorem for link manifolds and the explicit form of the index expansion. Fifth, the independent test of the
selection principle (Table 9.1, row 7.4) lacks an accepted entropy definition or variational
functional. These five rows are shaped like section numbers, so every citation must write
“Table 9.1, row” in full, to avoid confusion with section numbers such as Section 1.2 or
Section 5.5.
Two further items are not gaps but must be declared. First, whether the condition
32

ε > 0 in Theorem 4.1 can be replaced by weighted summability has not been attempted
in this paper, so no claim is made that “ε > 0 is necessary”; Proposition 4.2 proves
only that “ε = 0 does not suffice”, not that “ε > 0 is the only way out”. Second, the
convention for the two bounds is fixed by Section 4.2: the norm bound uses (C/ε)s−ε, the
angle bound multiplies the same coefficient by (1 + ln s), and the ratio of the two bounds
is (1 + ln s)/ε; the tables in Appendix C are recomputed under the same convention, and
all older numerical values inconsistent with it are voided, not kept in parallel. Third, the
scope of Theorem 6.1 is limited to the case where “the twist bundle is given naturally
by the geometry”; artificially chosen bundles are not covered. This is stated in the main
text and declared once more here to prevent over-citation.
9.4
Citation Closure and Delivery Boundary
The citation closure is checked in the order of the bibliography: all 14 entries appear
at least once in the main text, and none appears only in the bibliography. Four key
endpoints must be named here: the original formulation of the fixed-point theorem comes
from [1] and [2], the definition and basic properties of Scott continuity from [3]; the angle
estimate for singular subspaces from [4], the Lipschitz property of singular values from
[5]; the correspondence between parallel spinors and parallel forms from [6], the holonomy
classification from [7]; the torsion decomposition of G2 structures from [8] and [9]; the
two families of counterexamples from [10] and [11] respectively; the zero result in the
smooth case from [12] and [13]; undecidability from [14].
The delivery boundary has six clauses. First, this paper does not claim that algebraic
stability is the ultimate form of physics. Second, this paper does not claim that the
Standard Model has been derived, nor that three generations have been explained. Third,
the conclusion of Theorem 4.1 is convergence, not uniqueness; reading it as uniqueness
is out of bounds. Fourth, the hypothesis “a parallel spinor exists” in Theorem 5.1 is an
input, not an output. Fifth, Theorem 6.1 excludes only the smooth fluxless case. Sixth,
this paper contains no [Measured] entry and therefore provides no reproducible engine
readings; all three ledger items are integer computations verifiable on paper.
Convention statement. This paper is the internal settlement piece of the series. The
series number in the title, the read-only ledger of Chapter 2, the subsection of falsification
and correction records, and Appendices F and G are internal trace configurations; the
mathematical content that can be read independently consists of Chapter 1, Chapters 3
through Section 8, Appendices A through E, and Appendix H. The basis of this division
is the dependency of the argument: the independent part contains no reference to the
ledger state, to conclusions of other pieces in the series, or to the author’s previous
claims; the trace part serves only an internal retrospective function within the series, and
its conclusions enter the hypotheses of no theorem. The mathematical conclusions and
the numerical values of Tables 1.1, 3.1, 4.1, 5.1, 6.1, 7.1, and 9.1 are unaffected by this
division.
33

Table 9.2: Consistency checks (six items)
Check
Content
Result
Labels and ledger
the 30 rows correspond item by item to the annotations of each chapter
consistent
Numerical
recomputation
1, 3, 21, 77, 98, 21, 1601, 40960000, each verified by hand
consistent
Terminology
unification
constraint lattice, self-referential operator, numerical kernel dimension, twist
bundle
consistent
Bibliography
numbering
14 entries, main text and bibliography in one-to-one correspondence
consistent
Tier discipline
the three axioms uniformly programmatic, not seeping into proved
consistent
Tense discipline
not_run and C4 never cited in the perfect tense
consistent
How to read Table 9.2: the six items are self-checked one by one. The fifth item
echoes Chapter 1: A1–A3 are conventions of topic choice, not theorems about specific
objects, and are therefore uniformly placed in the programmatic tier; if anywhere they
are written as proved, that is an inconsistency. The sixth item echoes Chapter 2: C4 is
uniformly recorded as not_run, so no place in the main text may say “has been run” or
“has been measured”. These two are the disciplines of this paper most easily broken in
retelling, and are therefore listed separately.
9.5
The Position of This Paper in the Series
This paper is piece 0 of the series and governs the layer of principles; pieces A, B, and
C each govern one segment of application. The four pieces share one label and ledger
format, but the interface is not mutual citation: each governs its own segment. This
section writes the interface down clearly, so that no conclusion of one piece is mistaken
for a hypothesis of another.
Table 9.3: Division of labour among the four pieces and what this paper supplies
Piece
Governs
Supplied by this paper
Used by this paper?
0
stability criterion and tail bounds
this paper is that piece
—
A
the dimension account of seven
dimensions and G2
rigidity conclusions of Chapter 5
no
B
the spectral-radius source of the
exponent
the three-tier fixed points of Chapter 3
no
C
information structure to
dimension
the holonomy correspondence of Chapter 5
no
9.6
Consolidated Accounting of the Convention for the Two
Bounds
Earlier in this chapter the convention for the two bounds was scattered across three
places: Section 4.2 writes “s−ε”, the reading note of Table 4.1 writes “s−ε(1 + ln s)”, and
Appendix C writes “ln(s + s0)”. The three wordings differ, and the reader cannot tell
which one prevails, nor match the tabulated numbers against any single wording. This
section consolidates the convention into one and explains why the old wordings must be
voided.
Convention. Write the perturbation as a(s) = Cs−(1+ε). By the p-series tail estimate,
the tail sum from s onward is at most (C/ε)s−ε; this is the norm tail bound. The angle
between singular subspaces is controlled by the norm tail bound times a logarithmic
factor; the standard conversion gives (1+ln s), so the angle tail bound is (C/ε)s−ε(1+ln s).
The ratio of the two bounds is exactly (1 + ln s)/ε, independent of both C and τ.
34

The s1 given by each bound is a sufficient condition, not a necessary one.
This
determines how the table values are to be read: a tabulated number need only satisfy
its own bound and need not equal the smallest integer at which that bound first holds.
The impression of mismatch in the previous section arose because “the value point of the
sufficient bound” was mistaken for “the first point of satisfaction”.
Four recomputations. ε = 1: the angle bound requires s−1(1+ln s) < 0.05; at s = 115
the left side is 5.745/115 = 0.04996, and at s = 114 it is 0.05032, so the first point of
satisfaction is 115, matching the table. ε = 0.5: the requirement is s−0.5(1+ln s) < 0.025;
at s = 2.92 × 105 the left side is 0.0250, so the first point of satisfaction is approximately
2.92 × 105. ε = 0.25: the requirement is s−0.25(1 + ln s) < 0.0125, and the first point of
satisfaction is approximately 4.0×1013. ε = 0.1: the requirement is s−0.1(1+ln s) < 0.005;
at s = 1018 the left side is still 0.67, so this row is recorded as not attained.
On this basis two old formulations are voided. First, the value 348660 in the ε = 0.5
row is an upward-rounded value with margin, not the same thing as “first satisfaction”;
the table now lists 2.92 × 105 instead, and the reading note records the margin. Second,
the fourth column of the table in Appendix C originally read “left side of the angle bound
at s1: 0.500”, mistaking the s1 of the norm bound for the value point of the angle bound;
at the s1 of the norm bound the angle bound is far greater than 0.5 (for example, 1.926
there when ε = 1), so that column is changed to give the left side at the angle bound’s
own value point, with the value of s noted in parentheses.
Lesson. Writing the same quantity in three ways in three places is an accounting
failure, not a typographical slip. Every table involving a bound must state both the
coefficient and the exponent: whether the coefficient contains 1/ε, and whether the exponent is −ε or −(1 + ε). If either is missing, the table values cannot be independently
recomputed and the reader can only trust the author. The consolidated convention of
this section follows Section 4.2; from this section onward Appendix C and Table 4.1 are
rearranged under the same wording.
Boundary. When ε ≤0 the logarithmic factor cannot be suppressed by a power,
and the convention of this section does not apply; the case ε = 0 is handled by the
counterexample of Proposition 4.2, where the gap is constant and the jumps come from
the non-summability of the series, unrelated to the sufficient bounds of this section.
How to read Table 9.3: the third column is what this paper supplies, and the fourth
is whether this paper in turn uses them. All four rows read “no”; this is the true relation
between this paper and the three later pieces: this paper is upstream, the later pieces
take the theorems of this paper, and this paper does not take their conclusions. Writing
this direction down prevents circular citation: if anywhere “piece C says X, therefore this
paper holds” appears, the direction is reversed.
Concretely, for the three supplied items. The three-tier fixed-point comparison of
Chapter 3 is used by piece B as the premise for “why the spectral radius is a legitimate
reading”; the rigidity conclusions of Chapter 5 are used by piece A as the lemma for
“why seven dimensions is unique”; the parallel spinor and holonomy correspondence of
Chapter 5 is cited in Section 5.2 of piece C as the source of “the three numbers 14, 21,
35”, where piece C uses it as a check for its dimension account, not as an independent
theorem. All three are downstream uses; the main text of this paper does not cite back.
One convention: if the four pieces are merged into one volume, Chapter 2 would
be repeated four times, and the appendix format as well. This is not redundancy but
the price of “each piece settling independently”; on merging, the four ledgers are kept
unmerged, because they record four distinct batches of run records. The ledger of this
35

paper is the earliest of the four.
9.7
Records of Falsification and Correction
This subsection registers entries one by one in a fixed format: original idea →mode
of falsification →destination of asset conversion. All three are hard requirements: the
original idea must be written as a single decidable statement, not “there may be some
problems”; the mode of falsification must give a concrete counterexample, formula, or
recomputation result, not “after discussion it was deemed unsuitable”; the destination
of asset conversion must indicate where in the main text the failure lands, making the
failure itself citable content rather than a trace quietly deleted. If there are none, write
“none”, but this subsection may not be omitted.
Record 0-1 (the spectral gap alone locks the dimension). Original idea: as long as
the gap has a logarithmic lower bound, the “kernel dimension” is stable in depth, with
no additional perturbation condition needed. Mode of falsification: take the diagonal
sequence J(s) = diag(a(s), 1) with a(s) equal to 0 at even indices and 1/s at odd indices;
then adjacent differences are of order 1/s, the gap is at least 1/2, the sequence converges
to diag(0, 1), and yet the exact kernel dimension jumps infinitely often between 1 and
0.
Destination of asset conversion: Theorem 4.1 is revised to take “summability of
the perturbation series” as its condition, Proposition 4.2 gives this counterexample, and
Table 9.1, row 4.5 registers it.
Record 0-2 (the critical counterexample’s construction went one step wrong). Original
idea: letting the diagonal entries switch between 0 and a fixed constant would produce
jumps under the condition ε = 0.
Mode of falsification: the switching amplitude is
constant, so adjacent differences are O(1) rather than O(1/s), failing the critical decay.
Destination of asset conversion: the alternating construction with 0 and 1/s is used
instead (Proposition 4.2); the failed construction is retained by rule R1-3 in the demotion
note of Section 9.2, not deleted.
Record 0-3 (three generations equals the unit multiplicity of the Fibonacci triple
power). Original idea: the multiplicity of the unit object in the triple tensor power is
3, so three generations are given by the fusion rules. Mode of falsification: iterating
X ⊗X = 1 ⊕X gives X2 = 1 + X, X3 = 1 + 2X, X5 = 3 + 5X; hence the multiplicity
in the triple power is 1 and that in the fifth power is 3. Destination of asset conversion:
ledger record C1, Corollary P1, Table 9.1, row 2.2. This entry also shows that “natural
algebraically” and “numerically equal to 3” are two different things.
Record 0-4 (b2 + b3 = 98 is a topological constraint). Original idea: the Betti numbers of a G2 manifold satisfy b2 + b3 = 98, from which the unique pair (b2, b3) can be
solved. Mode of falsification: the Euler characteristic of a closed seven-manifold, paired
by Poincaré duality, cancels in all four pairs and is identically zero, giving no linear constraint; Joyce’s torus quotients give b2 + b3 = 7, and Kovalev’s twisted connected sums
give an increasable sum. Destination of asset conversion: Proposition 7.1, Theorem 7.1,
Remark 7.1 (acknowledging that (21, 77) is unique under the given constants, but the
uniqueness does not come from topology).
Record 0-5 (the necessity of G2 is derivable from seven dimensions). Original idea:
if the dimension is seven, the holonomy must be G2. Mode of falsification: the generic
holonomy of a compact manifold of dimension seven is SO(7), and excluding it requires
the antecedent “a parallel spinor exists”; without that antecedent, SO(7) and G2 coexist.
Destination of asset conversion: Theorem 5.1 is restated as conditional rigidity, Table 5.1
36

separates three levels, and Remark 5.1 writes the circular reading down explicitly.
Record 0-6 (information capacity attains a maximum on the moduli space). Original
idea: define the information capacity as b2 + b3 + 1; its maximiser gives the unique pair
(b2, b3). Mode of falsification: no compactification of the moduli space of G2 manifolds is
currently known, so the maximum of a continuous functional on it is undefined; without
a compactification the functional may have neither maximum nor minimum. Destination
of asset conversion: Remark 7.2 and Table 9.1, row 7.3, with the tier fixed as proved
(since it is a definite judgement about a defect of definition, not a to-do item).
Record 0-7 (“a maximal fixed point exists” read as “the maximal fixed point can be
computed”). Original idea: Theorem 3.1 gives the existence of the gfp, so that description
can be computed. Mode of falsification: the number of steps of transfinite descent is an
ordinal and cannot be effectively enumerated; moreover, Example 3.1 shows that lfp
and gfp can differ by arbitrarily close to 1, and which one to take is not decided by
the theorem. Destination of asset conversion: the three-layer gap of Remark 3.1, the
three-row comparison of Table 3.1, and Table 9.1, row 3.5 (placed in the programmatic
tier).
Record 0-8 (vanishing chirality can be glossed over in one sentence by characteristicclass cancellation). Original idea: when the holonomy is G2 the characteristic classes
cancel each other, so the index is zero, in one sentence. Mode of falsification: on sevenmanifolds the nonzero components of the ˆA class reach only degree four, and whether the
component paired with the second Chern character of the twist bundle vanishes depends
on the condition “the twist bundle is given naturally by the geometry”; with an artificially
chosen bundle the index can be nonzero at will. Destination of asset conversion: Theorem
6.1 is recast as a three-step proof (spectral asymmetry, parallel spinor pairing, topological
version), with its scope of applicability written down after the proof; Table 6.1 lists the
new input introduced by each of the three classes of sources.
Self-limitation of this subsection: of the eight records, 0-2 is “construction went
wrong”, 0-1 is “condition stated too weakly”, and the remaining six are “proposition
overturned by counterexample”. The three kinds of failure are converted into assets differently: the asset of a wrong construction is the failed construction itself (it marks
the boundary of the correct construction); the asset of a condition stated too weakly
is the strengthened theorem (Theorem 4.1, Proposition 4.2); the asset of an overturned
proposition is the counterexample plus the demoted conditional proposition (Theorem
5.1, Proposition 7.1, Remark 7.1). Lumping the three kinds together turns the record
into an apology list; keeping them separate is what makes it an asset list.
Remark
The English translation, bibliographic formatting, and equation checking of this paper
used auxiliary tools; the mathematical modelling, the conclusions, and all errors are
the author’s responsibility. The tools carry out only textual and formatting work and
participate in no judgment whatever.
37

References
[1] Knaster, B., and A. Tarski. “Un théorème sur les fonctions d’ensembles.” Annales de
la Société Polonaise de Mathématique 6 (1928): 133–134.
[2] Tarski, A. “A lattice-theoretical fixpoint theorem and its applications.” Pacific Journal of Mathematics 5, no. 2 (1955): 285–309.
[3] Scott, D. S. “Continuous lattices.” In Toposes, Algebraic Geometry and Logic, edited
by F. W. Lawvere, 97–136. Lecture Notes in Mathematics 274. Berlin: Springer,
1972.
[4] Wedin, P.-Å. “Perturbation bounds in connection with singular value decomposition.” BIT Numerical Mathematics 12 (1972): 99–111.
[5] Davis, C., and W. M. Kahan. “The rotation of eigenvectors by a perturbation. III.”
SIAM Journal on Numerical Analysis 7, no. 1 (1970): 1–46.
[6] Wang, M. Y. “Parallel spinors and parallel forms.” Annals of Global Analysis and
Geometry 7, no. 1 (1989): 59–68.
[7] Berger, M. “Sur les groupes d’holonomie homogène des variétés à connexion affine
et des variétés riemanniennes.” Bulletin de la Société Mathématique de France 83
(1955): 279–330.
[8] Fernández, M., and A. Gray. “Riemannian manifolds with structure group G2.” Annali di Matematica Pura ed Applicata 132 (1982): 19–45.
[9] Salamon, S. M. Riemannian Geometry and Holonomy Groups. Harlow: Longman
Scientific and Technical, 1989.
[10] Joyce, D. D. Compact Manifolds with Special Holonomy. Oxford: Oxford University
Press, 2000.
[11] Kovalev, A. “Twisted connected sums and special Riemannian holonomy.” Journal
für die reine und angewandte Mathematik 565 (2003): 125–160.
[12] Atiyah, M., and E. Witten. “M-theory dynamics on a manifold of G2 holonomy.”
Advances in Theoretical and Mathematical Physics 6, no. 1 (2002): 1–106.
[13] Acharya, B. S., and E. Witten. “Chiral fermions from manifolds of G2 holonomy.”
arXiv:hep-th/0109152, 2001.
[14] Gödel, K. “Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme I.” Monatshefte für Mathematik und Physik 38 (1931): 173–198.
38

Appendix A. Mutual Independence of the Three Axioms
The three axioms do not imply one another.
This section demonstrates this fact by
means of three counterexamples; all three are standard order-theoretic objects and can
be verified independently.
Proposition A.1 (A1 does not imply A2). There exists a complete lattice satisfying
A1 but not A2. Let L be the power set of an uncountable set, and let T be the identity
map. Then L is complete and T is monotone, yet no countable dense sublattice exists.
[Proved]
Preserved meaning: A2 is a genuinely independent hypothesis, not a technical appendix to A1.
/ Common misreading: assuming that every complete lattice can be
approximated by finite strings, whereas in fact most cannot.
Proposition A.2 (A2 does not imply A3). There exists a family of operators satisfying
A1 and A2 for which the gap is identically zero. Let J(s) be a symmetric matrix with two
coincident singular values at depth s (for example, the two-dimensional identity matrix).
Then ∆(s) is identically zero, so A3 fails, whereas both the constraint lattice and the
countable dense sublattice admit standard constructions. [Proved]
Preserved meaning: A3 is an independent separation hypothesis, unrelated to computability. / Common misreading: assuming that “computable” implies “gapped”; the
two belong to different categories.
Proposition A.3 (A3 does not imply A1). There exists a family of objects satisfying A3
but possessing no lattice structure. Take a sequence of purely numerical singular values
whose consecutive differences satisfy a logarithmic lower bound; this sequence contains no
partial order, so A1 fails. [Proved]
Preserved meaning: A3 is merely a hypothesis concerning numerical values; it generates no order structure. / Common misreading: assuming that the spectral condition is
a geometric condition, whereas it is merely a spectral condition.
The conclusion drawn from the three counterexamples jointly is that the intersection
of the three axioms is far smaller than any single one of them, whereas the reading “the
three together constitute the uniqueness engine” requires precisely that the intersection
equal the universal set. Once independence is established, this reading immediately fails.
Appendix B. The Construction behind Theorem 3.1
and the Stabilising Ordinal
This section expands the cardinality bound in the second half of Theorem 3.1.
Let
the cardinality of L be λ. A descending sequence starting from the top element strictly
decreases at every step at which it has not yet stabilised; hence its length does not exceed
the successor of λ, that is, stabilisation occurs before the successor cardinal of λ. This is
a purely counting argument and does not depend on the specific form of T.
The actual number of stabilising steps for three common classes of lattices differs
enormously; see Table B.1. In the table, “steps” means the number of iterations from
39

the top element to stabilisation, counted directly from the definition and subject to
verification.
Table B.1: Descending iteration steps for three classes of lattices
Lattice
Cardinality
Stabilising steps
Explanation
Two-element
lattice
2
At most 2
Halves at every step; stabilises within two steps
Finite chain
n
At most n
Drops at most one level per step
Power set
2m
At most 2m
Cardinality bound; in practice often close to it
Reading Table B.1: the third column gives an upper bound rather than a typical
value, and the second column gives the cardinality. The relation between the two makes
one point clear: the step bound produced by the stability proof is of cardinality level,
which is acceptable for finite lattices but infeasible for countable lattices. This is precisely
the quantified form of the first-layer gap in Remark 3.3, and also the arithmetic source
of the slogan that existence does not equal computability.
Appendix C. Constant Tracking for the Wedin and
Norm Bounds
This section sets out the derivations of the two bounds side by side, so that the reader can
verify the source of the numerical values in Table 4.1. For the norm bound: the norm of
J(t) −J(s) is at most (C/ε) times s−ε; requiring the right-hand side to be less than half
of the threshold yields s >

2C/(ετ)
1/ε. For the angular bound: replacing the difference
of the singular-subspace projections by the angle introduces an extra logarithmic factor
ln(s + s0) into the bound, giving the implicit condition s1+ε > 2C ln(s + s0)/(ετ), which
must be solved numerically.
Table C.1: Numerical values of the two bounds for C = 10, κ = 1, τ = 1
ε
Requirement of the norm
bound
s1
Left-hand side of the angular bound at s1
1
s > 20
21
0.4996 (s = 115)
0.5
s0.5 > 40
1 601
0.0250 (s = 2.92 × 105)
0.25
s0.25 > 80
40 960 000
0.0125 (s = 4.0 × 1013)
0.1
s0.1 > 200
1.02 × 1023
0.67 (s = 1018, not attained)
Reading Table C.1. The second column gives the explicit condition, which can be
computed by hand; the third column is read off directly from the second; the fourth
column gives the value of the angular bound at that s (a value close to 0.5 indicates
that the criterion is exactly met). The fourth row is marked “unattainable” because the
angular bound still exceeds 0.5 when s reaches 1018, so a larger s would be required, and
that order of magnitude lies beyond any feasible numerical range. This row is the only
discrepancy between Table 4.1 and Table C.1; the reason is that Table 4.1 reports only
the verifiable lower bound “greater than 1018”.
40

Appendix D. Characteristic-Class Accounting of the
Vanishing Seven-Dimensional Index
This section elaborates the accounting in the third step of Theorem 6.2. The integrand of
the index is the product of the ˆA-class and the Chern character of the twisted bundle. Expanding the ˆA-class by degree, the k-th component has degree 4k; on a seven-dimensional
manifold, only components with k ≤1 can pair with a seven-form, namely a linear combination involving the first Pontryagin class.
Table D.1: Degrees and values of characteristic classes in dimension seven
Characteristic class
Degree
Integrable in dimension
seven?
Value in the G2 case
Euler class
7
Yes
Zero (no Euler class in odd dimensions)
First Pontryagin class
4
Yes
Vanishes after pairing with the second Chern
character of the twisted bundle
Second Pontryagin class
8
No
Non-integrable, no contribution
Leading component of
the ˆ
A-class
4
Yes
Proportional to the first Pontryagin class, hence
zero as above
Reading Table D.1. The “No” in the third column reflects a dimensional constraint
rather than a constraint on the value: classes of degree exceeding seven cannot be integrated in dimension seven, and thus contribute nothing automatically. The “zero” in the
fourth column has two distinct origins: the vanishing of the Euler class is a general fact
in odd dimensions, independent of the holonomy; the vanishing of the paired Pontryagin class, however, depends on the specific condition that the holonomy lies within G2.
Conflating these two zeros would lead to the erroneous conclusion that “the chiral index
automatically vanishes in dimension seven,” whereas in reality both the dimensional and
the holonomy conditions must be invoked.
Appendix E. Betti-Number Additivity for Twisted
Connected Sums
This appendix details the arithmetic underlying the second family of counterexamples
in Theorem 7.1. The twisted connected sum construction glues two seven-dimensional
manifolds with asymptotically cylindrical ends along a transverse torus. The second Betti
number of the resulting manifold satisfies b2 = b2(positive block)+b2(negative block)+1,
where the Betti numbers of the two transverse pieces can be taken arbitrarily large within
the admissible range of the construction. The third Betti number is determined jointly
by the third Betti numbers of the two blocks and the gluing data; the explicit formula is
given in Reference [11] and is not recomputed here.
Table E.1: Betti numbers of the two families of counterexamples
Construction
b2
b3
b2 + b3
Relation to 98
Joyce torus quotient
0
7
7
Far less than 98
Kovalev twisted connected sum
(small block)
1
43
44
Less than 98
Kovalev twisted connected sum
(large block)
Grows with the
construction
Grows with the
construction
Can exceed 98
No upper bound
41

Reading of Table E.1.
The values in the first row are classical results available in the
literature. The second and third rows indicate only the trend and the judgement that the
sum “can exceed 98”, without providing exact values, since the precise numbers depend
on the specific choice of blocks and have not been recomputed in this paper. This omission
is deliberate: according to the ledger rules, figures that have not been recomputed are
not recorded as definite values. The third row suffices to support Theorem 7.1, since that
theorem requires only “existence” rather than a “specific value”.
Appendix F. A Definitional Defect in the InformationCapacity Functional
This appendix expands Remark 7.2. Set H = b2 + b3 + 1, and suppose that H attains a
maximum on the moduli space of G2 manifolds. For this assertion to be meaningful, three
ingredients are required in advance: the underlying set of the moduli space, a topology
on it, and the continuity of H with respect to that topology. At present, all three are
incomplete. The compactification of the moduli space is unknown, and hence there is no
general theorem guaranteeing the existence of a maximum. Moreover, H depends only
on the Betti numbers, and the Betti numbers are constant on each connected component
of the moduli space; consequently H does not vary at all within a given component, and
its “extremum” can only be compared across different components.
Proposition F.1 (Constancy of H on components). On any component of the moduli
space of G2 manifolds with a fixed topological type, H is identically constant. Therefore the extremal problem for H is meaningful only at the level of “comparison between
components,” while the structure of the set of components is unknown. [Proved]
What is preserved: the reduction of an extremal argument to a problem of “comparison between components,” thereby rendering the locus of its difficulty explicit. What
is easily misread: the assumption that a sufficiently large moduli space suffices to single
out a maximal point, whereas the constancy within each component makes “maximality” depend entirely on an ordering between components, and no such ordering has been
defined.
Appendix G. Ledger Snapshot and Recomputation Instructions
This section gives the minimal recomputation path for the four records of Chapter 2, so
that a reader may verify them independently within a few minutes. C1: represent the
unit object by the vector (1, 0) and X by (0, 1); the fusion rule gives X times X equal
to (1, 1); iterating to the third power yields (1, 2), and to the fifth power yields (3, 5), so
the unit multiplicities are 1 and 3 respectively. C2: from r plus N equals 11 we obtain
11 times b2 equals 3 times b3, hence b2 belongs to 0, 3, . . . , 96; substituting into b2 plus
b3 equals 98, only b2 equal to 21 satisfies the divisibility condition. C3: grouping by b0
equals b7, b1 equals b6, b2 equals b5, and b3 equals b4, the four differences are each zero.
C4: not run, no recomputation path.
42

Table G.1: Status of the four records
Number
Status
Recomputation cost
Output form
C1
Run
Two integer vector additions
Multiplicities 1 and 3
C2
Run
One divisibility scan
(21, 77)
C3
Run
One pairwise summation
Identically zero
C4
not_run
None
No output
Reading Table G.1. The “cost” in the third column is the most important information
in this table: for the three records that were run, the cost is of the order of a few
hand computations, and anyone may re-verify them within a few minutes. This is no
coincidence, but a direct consequence of ledger discipline—any check whose cost exceeds
the order of a hand computation is marked not_run throughout this paper, and is never
written as run.
Appendix H. Table of Symbols
Table H.1: Main symbols
Symbol
Meaning
First appearance
L, T
constraint lattice, self-referential operator
Definitions 1.1, 1.2
J(s), d
operator approximation at depth s and its dimension
Definition 1.3
σk, ∆(s)
the kth singular value, the difference between the rth and the
(r + 1)th singular values
Definition 1.3
κ, ε, C, s0
gap constant, decay exponent, perturbation constant, reference depth
Axiom A3, Theorem
4.1
τ, s1
threshold, number of stabilising steps
Section 4.1, Table 4.1
N
sampling depth
Corollary P2
φ, ψ
G2 three-form, parallel spinor
Theorem 5.1
b2, b3, χ
second and third Betti numbers, Euler characteristic
Theorem 7.1
H
information capacity b2 + b3 + 1
Remark 7.2
Reading of Table H.1.
The four constants in the fifth and sixth rows are the complete
free parameters of Theorem 4.1, hence listed in their own rows; the N in the seventh row
appears only in the cost bound of Corollary P2 and does not enter the statement of
any theorem. The symbol table lists only symbols used across chapters; chapter-local
notations (such as E(s), a(s)) are defined locally where they occur and are not repeated
here.
Appendix I. Full Record of This Round of Recomputation
This appendix computes, item by item, the four groups of numbers cited in the main
text and in the ledger, giving the intermediate steps so that the reader need not take the
conclusion of any step on trust. Any quantity not computed in this paper is explicitly
registered here as not computed, and is never written as “computable”.
I.1
The ten terms of the Fibonacci multiplicities
Represent the unit object by the vector (1, 0) and X by (0, 1). The fusion rule X · X =
(1, 1) yields the recursion: the coefficient vector of the n-th power of X equals the sum
43

of the two preceding ones. Iterating term by term, for n equal to 1 through 10 the multiplicity of the unit object is 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, namely the Fibonacci sequence.
Hence the value is 1 for n = 3 and 3 for n = 5, and this sequence is monotonically nondecreasing; the claim that “the intuition that the multiplicity is monotone in n fails” is
contrary to this sequence, and has been withdrawn according to the revision of Corollary
P1.
I.2
Uniqueness for (21, 77)
From 11b2 = 3b3 we obtain b2 = 3k and b3 = 11k; substituting into b2 + b3 = 98 gives
14k = 98, hence k = 7, b2 = 21 and b3 = 77. This step uses only divisibility and a single
linear equation, and contains no geometric input; its uniqueness is “uniqueness given two
constants”, as already stated in Remark 6.1.
I.3
Betti numbers of the two families of counterexamples
For the torus quotient family: the Betti numbers of the seven-torus are (1, 7, 21, 35,
35, 21, 7, 1), and after quotienting by a finite group and resolving they become (0, 7),
with sum 7. For the twisted connected sum family: the second Betti number equals
b2(positive block) + b2(negative block) + 1, and the two blocks may be taken arbitrarily
large so that b2 is unbounded above; the third Betti number is determined jointly by the
two blocks and the gluing data, and its concrete value is not computed in this paper.
Therefore this appendix registers only “b2 is unbounded above” and does not register
“the sum is far greater than 98”: comparing the sums requires b3, and since b3 has not
been computed, a comparison on one side alone does not hold. This item also shows that
the strength of Theorem 7.1 comes from “the same conditions but different b2”, rather
than from “different sums”.
I.4
Recomputation of the four rows of angle bounds
According to the convention of Section 9.6, the four items are respectively: for ε = 1,
115 (left-hand side 0.04996); for ε = 0.5, 2.92 × 105 (left-hand side 0.0250); for ε = 0.25,
4.0 × 1013 (left-hand side 0.0125); for ε = 0.1, taking s = 1018 still does not attain the
bound (left-hand side 0.67). The four rows of the table agree item by item with these
four quantities.
I.5
Consistency check
The third column of Table 4.1, the third column of the table in Appendix C, and item
I.4 of this appendix all take the same value; the five programmatic rows of Table 9.1
correspond one-to-one to the five gaps listed in Section 9.3, and the numbering has been
changed to “Table 9.1 row X”; the status of ledger entry C4 is recorded consistently as
not run in the main text, in the ledger, and in Appendix G.
I.6
Registration of items not computed
First, the concrete b3 of the Kovalev construction has not been computed, so no assertion
whatsoever is made about the “sum”. Second, whether s1 in Theorem 4.1 can be taken
44

smaller has not been computed; what the table lists is a sufficient bound. Third, an
explicit construction of the uniformised version of A3 on the two families has not been
given; it is only argued that it is guaranteed by the choice of an approximating sequence.
All three items belong to “not computed” and not to “proved”.
Acknowledgements
The verification of the computations and the editorial work on the text of this paper
were carried out by the author; the auxiliary tools used during this period served only
for format conversion. All numerical values in the text can be independently recomputed
according to the steps in Appendix I, and every place not recomputed has been registered
in I.6, where no assertion is made.
Author’s declaration
The strength of the conclusions of this paper is governed by the grades in the ledger:
entries marked as proved are recomputable, programmatic entries lack one link, and
entries marked as not run carry no assertion. The three classes are not interchangeable,
nor are they upgraded or downgraded according to narrative convenience.
45
