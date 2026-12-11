<!-- text track of attachments/Algebraic Stability and Cosmological Structure E - The Arithmetic Necessity of Three Fermion Generations.pdf
     sha256(pdf) = f93be66657ed92093ace8ee0606bb92f017ce4d8b70287cb498100ed9ab7b55c
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume E of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure E: The
Arithmetic Necessity of Three Fermion Generations
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
This paper rechecks a derivation whose core is an integer enumeration:
an
admissible-rank semigroup is generated from the discrete spectrum of the Jones
index, combined with the gauge–matter balance equations and a total Betti
number constraint, candidate solutions are enumerated in a finite parameter
window, and three screening principles are then applied to single out the unique
quadruple (r, N, b2, b3) = (8, 3, 21, 77). Recomputing independently with the given
equations and parameter ranges, we obtain fifty candidate solutions rather than
seventy-three; the difference stems from the definition of the admissible-rank set
not being closed, and that difference itself shows that the reproducibility of the
enumeration depends on a clearly delimited domain of definition.
We then examine, one by one, the theorem-strength of the three screens. First,
the all-class assertion b2 ≥9 as a lower bound for geometric realizability directly
conflicts with construction instances in the public literature. Second, the total Betti
number constraint b2+b3 = 98 is a numerical observation rather than a proved topological theorem. Third, the singularity-type and η-invariant integrality constraint
is not given an operable mathematical form, so it has no decidable screening force.
Finally we recheck the semigroup argument: for n = 3, 4 cos2(π/3) = 1, so the
generating set contains the identity and the admissible-rank semigroup degenerates to the additive semigroup of all non-negative integers; the original arithmetic
assertion that “7, 11, 13 are not representable” therefore fails.
On this basis the paper states a conditional conclusion: under the presently
executable screening rules and the finite parameter window, the simultaneous system cannot determine the target quadruple uniquely; any claim of uniqueness must
rest on a newly added, independently checkable screening criterion, and no such
criterion has yet appeared.
Reading note: this is not a purely deductive paper but a rechecking text bound to
an external ledger; every unexecuted computation and every item whose external
adjudication is incomplete is marked not_run; each numbered statement carries
an evidential-tier label and an alignment note; and every [Measured] reading is
annotated “evidence, not theorem”.
Keywords:
three fermion generations; compact G2 manifolds; the Jones index;
admissible-rank semigroup; external ledger; conditional rechecking.
1
Introduction
An argument whose methodology is enumeration is the easiest to check, and also the
easiest to overestimate. It is easy to check because an enumeration can be rerun; it is
1

easy to overestimate because the result of an enumeration depends strongly on three
things: the equations, the interval, and the screening principles. Miswrite one term of
an equation, widen the interval by one step, or drop one screening condition, and the
conclusion changes; yet the reader usually sees only the final quadruple.
The argument treated in this article is exactly of this kind. Its structure is clear:
first, the Jones discrete spectrum is used to generate an “allowed rank semigroup”; next,
the anomaly-free condition supplies a linear equation; then the “total Betti number constraint” supplies a second equation; integer solutions are then enumerated over the range
of ranks not exceeding thirty, yielding seventy-three families; finally, three screening principles eliminate them layer by layer, leaving only (8, 3, 21, 77).
This article does four things. First, it reruns the enumeration, obtaining fifty families,
and explains the source of the discrepancy. Second, it examines the three screening principles and states, for each one, why it is not a theorem. Third, it rechecks the semigroup
step and points out an elementary arithmetic error. Fourth, it states an impossibility
theorem: when the three screening principles fail, the system cannot uniquely determine
the quadruple.
It should be noted that the position of this article is not “this quadruple is wrong.”
The quadruple itself is a set of integers, to which right or wrong does not apply; what
this article says is that within this argument it is not derived but screened out, and the
sieve itself does not withstand verification.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
1. count the
family
the admissible triples
are counted exactly
2. audit the
arithmetic
the semigroup step is
re-derived case by case
and does not survive
3. audit the
three screens
anomaly, index,
dimension: basis, truth, scope
4. state the
impossibility
under the present
screening system uniqueness
is unprovable
dissolves
removes
leaves open
no new axiom
counterexamples listed
verdict stays open
the arithmetic forces three only after the three screens are granted as premises: the necessity is stated conditionally, and the conditional is where the argument can be attacked or repaired.
Figure 1.1: The four steps of the argument. The first is a count, the second a correction of a
count, the third an audit of the screening conditions, and the fourth the verdict that follows
once the audit is complete.
2
External Ledger and the Machine-Checked Record
2.1
Rules
The rulebook is labelled R1, frozen on 5 December 2026. Only actual runs are recorded;
runs not executed are marked not_run; failed records are retained, and corrections receive
2

new labels.
2.2
Records
Record C1. The object of the check is the total count of candidate solutions. The input
is the equations (r + N)b2 = Nb3, b2 + b3 = 98, with ranges r ∈[1, 30], N ∈[1, 30], and
b2, b3 required to be positive integers. The execution method is exhaustive enumeration
with counting after a divisibility test. Raw output: fifty solution families; for r = 8 there
are three families, namely (8, 3, 21, 77), (8, 10, 35, 63), (8, 24, 42, 56). Verdict: this does
not agree with the “seventy-three families” claimed in the source; the discrepancy stems
from the fact that the “admissible rank set S30” is given no closed definition, that is, the
source is inconsistent between its two occurrences as to whether the set is the integers
from 1 to 30 or the set generated by a semigroup.
Record C2. The object of the check is the eliminatory force of the first screening,
b2 ≥9. The input is the fifty families of C1. Raw output: forty-eight families satisfy
b2 ≥9. Verdict: this screening eliminates only two families, far from sufficient to compress
the candidates to a unique one; moreover its literature basis does not hold, see Chapter
5.
Record C3. The object of the check is the semigroup argument. The input is the
value of the Jones discrete value at n = 3, namely 4 cos2(π/3). Raw output: the value
is 1; hence the generating set contains 1; the semigroup generated by 1 is the set of all
non-negative integers; seven is expressed as the sum of seven ones. Verdict: the source
claim “7, 11, 13 cannot be expressed as non-negative combinations of the generators” is
false.
Record C4. The object of the check is the third screening, that is, the executable form
of the integrality constraint on singularity type and the eta invariant. Status: not_run.
Reason: the source gives no formula for this constraint, only a name and a conclusion;
there is no executable criterion.
Record C5. The object of the check is the “moduli-stabilisation minimality principle”.
Status: not_run. Reason: the principle gives no functional, no domain, and no existence
of a minimiser; this line is rhetoric, not a criterion.
Record C6. The object of the check is the closure of the provenance of the count
“seventy-three”.
The input is the same equations and enumeration task as C1, with
the window variants: degenerate solutions with b2 = 0 admitted; ranges r ∈[1, 35],
N ∈[1, 35]; ranges r ∈[1, 40], N ∈[1, 40]; ranges r ∈[1, 30], N ∈[1, 73]; ranges
r ∈[1, 73], N ∈[1, 30]. The execution method is the same divisibility enumeration and
counting as C1, applied to each variant. Raw output: the counts for the variants are, in
order, 50, 60, 78, 82, 96, none of which is seventy-three. Verdict: seventy-three does not
land on any naturally defined domain variant; the explanation “the discrepancy stems
from the non-closed definition of the admissible rank set” remains the most likely one,
but until some frozen rule can regenerate seventy-three, that explanation remains open
and must not be presented as a second legitimate count of the same set alongside the
fifty of C1. The verification method and the rejection region were fixed before the run.
2.3
Declaration
The six records were not modified after freezing. The counting method of C1 was fixed
before the run; when C1 disagrees with the number in the source, this paper retains both
3

numbers and explains the discrepancy, without adjusting the ranges to force agreement.
The variant probing of C6 was carried out after the recount of C1 was completed, and its
verification method and rejection region were fixed before the run. The not_run status
of C4 and C5 was fixed before writing.
3
Theorem 1: Counting the Solution Family and the
True Source of “Uniqueness”
Building on the external-ledger registration and machine-checked record system set up in
Chapter 2, this chapter restates in full, derives step by step, and verifies the boundaries
of Theorem 1, which serves as the arithmetic core of the derivation chain, clarifying the
existence and uniqueness conditions for positive integer solutions under linear constraints,
giving the counting result within a finite parameter window, and exposing the true logical
source and scope of applicability of the “uniqueness” claim.
3.1
Formal Statement of Theorem 1
Theorem 3.1. Let S be a positive integer, let r, N be positive integers, and suppose
b2 + b3 = S. Then the equation (r + N) b2 = N b3 has a positive integer solution if and
only if r + 2N divides NS and 0 <
NS
r+2N < S; in this case the solution is unique and is
given by b2 =
NS
r+2N . [Proved]
Preserved meaning: within the restriction to the positive-integer parameter domain
and the sum constraint, the positive integer solution of the linear balance equation can be
decided by a divisibility condition, and when the condition holds the value of the solution
is unique / Easily misread as: the physical model corresponding to this equation possesses a unique algebraic-structure solution, and the algebraic value of the three fermion
generations can be derived independently from this theorem.
3.2
Proof of Existence and Uniqueness
The proof rests on variable elimination and the basic properties of integer divisibility;
the step-by-step derivation is as follows.
Premise 3.1. b2 and b3 are both positive integers satisfying the sum constraint b2 +b3 =
S, where S is a given positive integer. [Proved]
Preserved meaning: the solution space is confined to the intersection of the positive integer lattice points with the sum constraint, which is the domain premise for the
subsequent algebraic operations / Easily misread as: this sum constraint is a universal
topological theorem of compact G2 manifolds, holding for all manifolds of the same class.
Premise 3.2. The balance equation to be solved is (r + N) b2 = N b3, where r, N are
given positive integers. [Proved]
Preserved meaning: the equation establishes a linear proportionality relation between
b2 and b3, the proportionality coefficient being jointly determined by the parameters r
and N / Easily misread as: the equation is derived strictly from the index theorem and
possesses necessity at the level of topological invariants.
Derivation step 1. Rewrite the sum constraint as b3 = S −b2 and substitute into the
balance equation. After substitution the left-hand side is (r + N) b2 and the right-hand
side is N(S −b2) = NS −Nb2. Rearranging terms yields (r + 2N) b2 = NS. [Proved]
4

Preserved meaning: by variable elimination the system of two linear equations in
two unknowns is reduced to a single linear equation in one unknown, a purely algebraic
equivalence transformation / Easily misread as: this reduction process introduces new
physical constraints and automatically screens out non-physical solutions.
Derivation step 2. Necessary and sufficient condition for the existence of a positive
integer solution. Since b2 must be a positive integer, NS must be divisible by r +2N, i.e.
r + 2N | NS; since the parameters are all positive integers,
NS
r+2N > 0 holds identically,
corresponding to the positivity constraint on b2. Moreover b3 = S −b2 > 0, so b2 < S,
i.e.
NS
r+2N < S; cancelling the positive integer S this is equivalent to N < r + 2N, i.e.
r+N > 0, which holds identically when r, N are positive integers. Therefore the necessary
and sufficient existence condition is: r + 2N divides NS, and 0 <
NS
r+2N < S. [Proved]
Preserved meaning: under the premise that all parameters are positive integers, the
positivity constraints reduce to a single divisibility condition, the inequality constraints
being automatically satisfied / Easily misread as: all solutions satisfying the divisibility
condition correspond to physically self-consistent manifold constructions.
Derivation step 3. Uniqueness of the solution. The linear equation (r + 2N) b2 = NS
in the integer domain has at most one solution if any, namely b2 =
NS
r+2N , corresponding
to b3 = S(r+N)
r+2N . Therefore, when the existence condition is satisfied, the positive integer
solution is unique. Q.E.D. [Proved]
Preserved meaning: for fixed S, r, N, there is at most one pair (b2, b3) of positive
integers satisfying the equation / Easily misread as: for fixed S, the pair of parameters
(r, N) satisfying the equation is unique.
3.3
Counting Solutions within a Finite Parameter Window
Proposition 3.2. Take the parameter window r ∈[1, 30], N ∈[1, 30], fix the sum constraint S = 98, and judge pair by pair according to the existence condition of Theorem 3.1;
the total number of parameter pairs satisfying the condition is fifty. [Measured]
Note: this value is obtained by exhaustive pair-by-pair counting within the finite
window; it is evidence, not a theorem.
Preserved meaning: within the specified integer parameter window and the fixed value
of S, there are exactly fifty combinations (r, N) satisfying the divisibility condition, and
the counting result can be verified by exhaustive traversal / Easily misread as: there are
exactly fifty fermion-generation models consistent with the physical requirements, and
this count possesses theorem-level universality.
Ledger entry 3.1.
Under the frozen exhaustive rule R, namely traversing positive
integers r, N ∈[1, 30] and judging validity by whether r+2N divides 98N, the window W
is r ∈[1, 30] and N ∈[1, 30]; the counting index X of parameter pairs within it satisfying
the existence condition of Theorem 3.1 will register as fifty. The full exhaustive detail
has been entered into ledger C1; the third-party independent reproduction status is not
run. [Programmatic]
Preserved meaning: this entry registers the counting result and the verification rules
in the form of pre-registration; the external validity of the result awaits confirmation by
independent reproduction / Easily misread as: the counting result has passed authoritative third-party verification and possesses full credibility.
5

3.4
Analysis of the Logical Structure of the “Uniqueness” Claim
Proposition 3.3. [Proved] When the parameter S = 98 is fixed and only the equation
constraint of Theorem 3.1 is imposed, the number of solutions varies with the range of the
enumeration variable: when only r = 8 is fixed, there are three values of N satisfying the
condition; when both r = 8 and N = 3 are fixed, there is a unique corresponding solution
(b2, b3). [Proved]
Preserved meaning: uniqueness of the solution holds only under the premise that both
parameters r and N are fixed; fixing a single parameter does not yield a unique solution
/ Easily misread as: the unique parameter combination r = 8, N = 3 can be derived
naturally from the algebraic constraints alone, without additional assumptions.
Proposition 3.4. [Proved] The “unique solution” claimed in the original derivation is
in substance a single-point result obtained after selecting the combination r = 8, N = 3
from among all fifty solutions; N = 3 itself corresponds to the three-generation fermion
conclusion still to be proved, and substituting it as a constraint in order to obtain uniqueness constitutes circular reasoning. [Proved]
Preserved meaning: the “unique solution” conclusion depends on the prior fixing of
the parameter N, an operation carrying no independent theorem support / Easily misread
as: uniqueness is derived naturally from the algebraic structure of the equation itself and
does not depend on any additional parameter choice.
Proposition 3.5. The derivation of Theorem 3.1 guarantees only that the algebraic properties of the equation itself hold; it does not constitute a proof of the physical reasonableness or topological necessity of the equation; the balance equation has no known indextheorem origin and belongs to the premises rather than to derived conclusions. [Programmatic]
Preserved meaning: the validity of Theorem 3.1 depends entirely on the premise of
the balance equation; if the premise fails, the theorem has no physical meaning / Easily
misread as: Theorem 3.1 proves the correctness of the balance equation and provides it
with a rigorous mathematical foundation.
3.5
Applicability Boundaries and Failure Criteria
Remark 3.6. The applicability boundary of Theorem 3.1 comprises four core constraints:
first, it applies only to the positive-integer parameter domain, and the conclusion fails
when the parameters take zero or negative values; second, uniqueness of the solution concerns only the variable pair (b2, b3) and does not extend to the parameter space (r, N);
third, the sum constraint S = 98 is a numerical observation rather than a universal theorem, and when S takes other values the counting results and the distribution of solutions
all change; fourth, all counting results hold only within the finite window r, N ∈[1, 30],
and enlarging the parameter range will increase the number of solutions. [Programmatic]
Preserved meaning: the conclusion of Theorem 3.1 holds only within the delimited
parameter domain and premises, and ceases to be valid beyond the boundary / Easily
misread as: the conclusion of Theorem 3.1 possesses universal applicability and can be
generalised to arbitrary parameter ranges and physical scenarios.
6

Remark 3.7. The failure criteria of Theorem 3.1 comprise three cases: first, if the Betti
numbers of the compact G2 manifold do not satisfy b2 + b3 = 98, the theorem has no
constraining force for that manifold; second, if r or N falls outside the positive integer
range, the divisibility criterion no longer applies; third, if the physical basis of the balance
equation is falsified, all physical interpretations of Theorem 3.1 fail. [Programmatic]
Preserved meaning: three trigger conditions for the failure of the conclusion of Theorem 3.1 are made explicit, which can be used to judge the applicability of the theorem in
concrete scenarios / Easily misread as: Theorem 3.1 possesses constraining force in every
physical scenario and admits no possibility of failure.
4
Theorem 2:
The Arithmetic Error in the Semigroup Argument
Continuing the dismantling in Chapter 3 of the rules for counting the solution family
and of the true source of “uniqueness”, this chapter systematically examines the Jones
semigroup argument within the original derivation chain, verifying its arithmetic basis at
three levels: the values of the generators, the generating power of the semigroup, and the
dimensional confusion. It fixes the failure boundary and the scope of applicability of this
argument, responds in parallel to the technical objections concerning the semigroup part
raised in external criticism, and marks the premise status and evidential tier of every
statement.
Definition 4.1 (admissible-rank semigroup). The admissible-rank semigroup is the additive semigroup generated by nonnegative integer linear combinations of elements of the
set of Jones index values {4 cos2(π/n) : n ≥3}. [Proved]
Meaning preserved: the generators of the semigroup are taken explicitly from the
standard Jones index sequence with n ≥3, and the combination rule is strictly limited to
nonnegative integer additive combinations. / Easily misread as: the generators consist
only of Jones index values greater than 1, or that integer linear combinations with negative
coefficients are permitted.
Theorem 4.2. The admissible-rank semigroup equals the additive semigroup of all nonnegative integers. [Proved]
Proof. Premise 1: by Definition 4.1, the generators of the admissible-rank semigroup are
all 4 cos2(π/n) with integer n ≥3, and elements are combined by nonnegative integer
linear addition.
Step 1: substitute the parameter n = 3 into the generator expression; from the
elementary value of the trigonometric function,
cos(π/3) = 1/2,
hence
4 cos2(π/3) = 4 × (1/2)2 = 4 × 1/4 = 1.
Step 2: from the computation in Step 1, the set of generators of the admissible-rank
semigroup contains the value 1.
Step 3: for any given nonnegative integer m, m can be written as the sum of m
consecutive copies of 1, that is, m = 1 + 1 + · · · + 1 with m summands, and this form
conforms exactly to the rule of nonnegative integer linear combinations.
7

Step 4: from Step 3 it follows that all nonnegative integers belong to the admissiblerank semigroup; on the other hand, all generators of the admissible-rank semigroup are
nonnegative real numbers, and a nonnegative integer linear combination of them is still
a nonnegative integer, so the admissible-rank semigroup is a subset of the set of all
nonnegative integers.
In summary, the admissible-rank semigroup and the set of all nonnegative integers
contain each other in both directions, and the two are equal.
Meaning preserved: when the generator corresponding to n = 3, namely the index value 1, is retained in full, the entire admissible-rank semigroup degenerates to the
trivial additive semigroup of nonnegative integers, and no positive integer fails to be
representable. / Easily misread as: this conclusion applies only to a specific subfactor
classification scenario, or the trivial generator of the semigroup may be discarded at will
without affecting the subsequent force of the argument.
The original claim in the derivation, “7, 11, 13 cannot be expressed as nonnegative
combinations of the generators”, directly conflicts with the conclusion of Theorem 4.2. By
that theorem, every positive integer is obtained by repeated addition of the generator 1,
so 7 = 1+1+1+1+1+1+1, and likewise for 11 and 13; all belong to the admissible-rank
semigroup, and the original claim does not hold.
The hidden presupposition of that claim is that the set of generators does not contain
the value 1, that is, it silently excludes the trivial subfactor index corresponding to
n = 3. But this presupposition was never explicitly declared in the derivation, and after
the generator 1 is removed, the generating set, the generating power, and the screening
rules of the semigroup were never recomputed and verified; this is an unspoken leap in
the argument. If the presupposition of excluding the trivial subfactor is enforced strictly,
the set of generators must be adjusted to {4 cos2(π/n) : n ≥4}, and at that point the
structure of the semigroup and the set of non-representable integers must be completely
rederived; the original derivation did not complete this core step.
Measurement 1.
For integer n from 3 to 10, the exact or approximate values of
4 cos2(π/n) are, in order, 1, 2, 2.618, 3, 3.247, 3.414, 3.532, 3.618. These values are
standard results of trigonometric computation; they are evidence, not theorems. [Measured]
Meaning preserved: the concrete numerical values of the Jones index values within
a finite integer window are given and can be used to verify dimensional consistency and
the boundary of the generating power of the semigroup. / Easily misread as: the above
values are direct values of the quantum dimension d and can be substituted directly into
a squaring operation to obtain the subfactor index value.
The standard definition of the subfactor index is the square of the quantum dimension, that is, index value = d2, where d is the quantum dimension of the subfactor. The
expression 4 cos2(π/n) is itself the value of the subfactor index, corresponding to the magnitude of d2, not the quantum dimension d itself. If the two are confused dimensionally
and the value is used directly as d, a systematic numerical misalignment occurs:
When n = 6, 4 cos2(π/6) = 3, corresponding to index value 3 and quantum dimension
d =
√
3; if 3 is mistakenly taken as d, the computed index value is 9, deviating from the
true value by 200%.
When n = 4, 4 cos2(π/4) = 2, corresponding to index value 2 and quantum dimension
d =
√
2; if 2 is mistakenly taken as d, the computed index value is 4, deviating from the
true value by 100%.
8

This dimensional confusion recurs throughout the derivation chain and is one of the
core sources of the misalignment in the subsequent numerical screening constraints.
The technical objection in the external criticism—“the Jones semigroup argument
has a generator equal to 1 at n = 3, the semigroup is trivial, and ‘7, 11, 13 are not
representable’ is false”—holds. The semigroup argument itself cannot provide any valid
integer screening constraint, and all exclusionary conclusions based on it lack arithmetic
support.
Ledger entry 1:
tiered statement of semigroup inertness.
Under the frozen
rules—the semigroup generation rule fixed at n ≥3 with all generators retained, and
the subsequent numerical screening condition on b2 held at 21: first, the semigroup step
does not enter the simultaneous counting equations and has no causal channel to the
solution set; this layer is a purely logical statement and belongs to the proved-proposition
layer. Second, the rank values 7, 11, 13 excluded by the original argument via “7, 11,
13 are not representable” correspond, within the frozen window r ∈[1, 30], N ∈[1, 30],
S = 98, to exactly three candidates, namely (7, 21, 42, 56), (11, 19, 38, 60), (13, 18, 36, 62),
and a case-by-case comparison shows that none satisfies the b2 = 21 screening.
The
conjunction of the two layers gives the complete content of “the surviving set is unchanged
after the corrected semigroup computation”: the subfactor semigroup packaging makes
a substantive contribution of zero to the final conclusion. This comparison reading has
not been externally reproduced. [conditionally proved]
Meaning preserved: the semigroup argument is decoupled from the counting equations, and its failure does not change any downstream conclusion; the comparison reading of the resurrected candidates follows the tiering of the premises and is not promoted
before external reproduction. / Easily misread as: this consistency has been verified by
enumeration over the full parameter space and constitutes a proved theorem.
Ledger entry 2.
Any physical parameter constraint based on “the admissible-rank
semigroup has non-representable positive integers” lacks strict arithmetic support until
the trivial generator has been explicitly trimmed and a complete proof of the generating
power of the new semigroup has been carried out. [Proved]
Meaning preserved: the precondition for a semigroup screening constraint to take
effect is made explicit, namely that the trimming of the generators and a complete proof
of the generating power of the new semigroup must be completed. / Easily misread as:
the semigroup screening constraint itself enjoys universal mathematical theorem status
and can be applied directly to parameter constraints of arbitrary physical models.
5
Theorem 3: Tiered Adjudication of the Evidential
Force of the Three Screens
Building on the item-by-item examination in the preceding two chapters of the counting
structure of the solution family and the arithmetic foundations of the semigroup argument, this chapter focuses on testing the three topological screening conditions used as
theorem-level constraints in the derivation chain. It checks one by one their documentary
basis, mathematical truth, and scope of application, clearly distinguishes statements of
three different identities—disproved propositions, numerical observations, and undecidable statements—and finally determines whether the three screens jointly constitute an
executable effective elimination chain.
9

5.1
Formal Statement and Proof Framework of Theorem 3
Theorem 5.1. [Proved] None of the three screens possesses theorem-level elimination
force valid universally for the entire class, and they cannot jointly constitute a rigid
uniqueness-screening chain: (i) the universal assertion b2 ≥9 is disproved by constructive
examples in the published literature, and the evidential bearer of this disproof belongs to
the measured-evidence layer; (ii) b2 + b3 = 98 is a numerical observation rather than a
proved theorem; (iii) the integrality constraint on singularity types and the eta invariant
is currently undecidable. [conditionally proved]
Preserved implication.
The three topological screens asserted to have theorem-level
force respectively belong to three distinct evidential identities—measured-layer disproof,
numerical observation, and undecidable statement—and none can be used as a rigid
elimination rule covering all compact G2 manifolds. This is liable to be misread as: the
three screens have no reference value in any subclass, and all related topological numerical
values obey no pattern whatsoever.
The proof proceeds through independent item-by-item determinations. Each of the
three screens has its own verification logic and does not depend on the conclusions of
the others; the final aggregate yields the overall failure of the joint elimination chain. In
addition, under the tiering criteria in Section 9.1 of Chapter 9, item (i) depends on a
literature-survey reading of public construction catalogues and is tiered at the measuredevidence layer; the determinations in items (ii) and (iii) do not depend on external data,
and verification of the identity of their statements can be completed from the text itself.
As a joint conclusion, Theorem 3 is tiered according to the premise binding of the reverseosmosis constraint in Section 9.2, and is overall conditionally proved.
5.2
The First Screen: Disproof of the Universal Assertion b2 ≥9
5.2.1
Construction of a Counterexample to the Universal Assertion
Against the assertion “b2 ≥9 holds for all compact G2 manifolds,” a direct counterexample can be constructed: the Joyce construction catalogue contains an instance of a
compact G2 manifold with b2 = 0, whose third Betti number is b3 = 215; twisted connected sum constructions can routinely generate manifold pairs with b2 = 0; and explicit
constructions in the barely G2 series yield multiple families of manifolds whose b2 values
cover the interval from 0 to 5. All of these constructions satisfy the defining conditions
for compact G2 manifolds and directly refute the universal validity of b2 ≥9.
As of the current public-literature survey window, the catalogue of constructions of
compact G2 manifolds records at least one explicit construction with b2 = 0 and b3 = 215,
and there also exist multiple construction sequences whose b2 values cover the interval
from 0 to 5. [Measured] This is evidence, not a theorem.
5.2.2
Logical Failure of the Retreat to a Subclass
If the constraint is retreated to “within the particular even-sum class there is no example
with b2 < 9,” then the class of known manifold instances corresponding to it is nearly
empty. A census over an empty set cannot output a valid lower bound; the relevant
statement is a vacuous truth, has no actual screening force, and cannot serve as a rigid
basis for eliminating candidate solutions.
10

Proposition 5.2. “b2 ≥9” does not hold as a theorem for the whole class of compact G2
manifolds. [Measured]
Preserved implication.
There is no lower bound b2 ≥9 covering all compact G2
manifolds, and this constraint cannot serve as a universal screening rule. This is liable to
be misread as: the b2 of all compact G2 manifolds is concentrated in a low-value range,
and high-b2 manifolds do not exist.
Alignment note.
Under the tiering criteria in Section 9.1 of Chapter 9, the validity
of this proposition depends on a census reading of counterexample instances in public
construction catalogues, and it is therefore tiered at the measured-evidence layer. Under the documentary conditions that the corresponding constructions and their invariant
calculations hold, its negative inference is strictly valid; outside those documentary conditions, this proposition retains its measured identity and must not be upgraded to the
proved-proposition layer. This tiering is fully identical to the tiering of the same content
in Section 6.4 of Chapter 6 and Proposition 7.1 of Chapter 7.
5.3
The Second Screen: Documentary-Attribution Check of b2+
b3 = 98
5.3.1
Verification of the Equality’s Non-Theorem Status
With respect to the assertion “b2 + b3 = 98 is a standard theorem for compact G2
manifolds,” a refutation from known constructions is possible: manifold instances in the
same Joyce construction catalogue can give the odd value b2 + b3 = 215, and twisted
connected sum constructions can likewise generate compact G2 manifolds whose sum of
Betti numbers is odd.
Therefore, within the current literature-survey window, “b2 +
b3 = 98” is not any published rigorous theorem, but an empirical numerical observation
concerning a particular target value. Stating it as an already proved standard topological
relation constitutes literature-attribution bias.
5.3.2
Absence of a Basis for the Accompanying Balance Equation
The gauge–matter balance equation accompanying this equality, (r + N)b2 = Nb3, has
no known index theorem providing derivational support. The publicly accessible literature contains no formal proof or systematic statement of this equality; its truth has not
been rigorously established, and it cannot be incorporated into the argument chain as a
theorem-level constraint.
Proposition 5.3. “b2 + b3 = 98” is a numerical observation, not a proved universal
theorem. [Proved]
Preserved implication.
No universal theorem supports this sum-of-Betti-numbers
equality; it is merely an empirical numerical coincidence under a particular subclass.
This is liable to be misread as: the equality fails in all compact G2 manifolds, and no
subclass satisfies this numerical relation.
11

5.4
The Third Screen: Undecidability of the Integrality Constraint on Singularity Types and the Eta Invariant
For the third screen, the source texts involved give only the name of the constraint and a
conclusive formulation, without attaching a concrete mathematical formula, derivation,
or operational decision rule. Owing to the lack of an explicit mathematical definition,
its truth cannot be effectively adjudicated, nor does it possess an executable operational
screening standard; therefore it cannot be incorporated into the argument chain as an
effective elimination condition.
Proposition 5.4. The integrality constraint on singularity types and the eta invariant
currently possesses no decidable screening force. [Proved]
Preserved implication.
Under the existing formulation, this constraint cannot be
implemented and cannot be used as a rigid elimination rule. This is liable to be misread
as: the physical and mathematical content corresponding to this constraint is completely
wrong, and no relevant integrality property exists.
5.5
Conclusion of the Failure of the Joint Elimination Chain of
the Three Screens
5.5.1
Logical Stratification of the Joint Argument
Among the three screens, the first is a universal assertion disproved by counterexamples
in the published literature, with the disproof belonging to measured-evidence layer; the
second is a numerical observation, not a theorem; and the third is an undecidable statement. The three belong to distinct evidential identities, and none possesses theorem-level
rigid constraint force covering the whole class of objects. An elimination chain formed
by concatenating the three contains no step with strict logical compulsion, and therefore cannot serve as a reliable uniqueness-elimination mechanism for candidate solutions.
Taken together, the three do not constitute an executable rigid elimination chain. This
completes the proof.
5.5.2
Root of the Argumentative Bias
The three conclusions of Theorem 3 each have an independent basis for determination:
items (i) and (ii) rest on census readings of public construction literature and belong
to the measured-evidence layer; item (iii) rests on facts internal to the source text—the
constraint has only a name and a conclusion, with no formula—and does not depend on
any external data. The core bias of the derivation chain involved lies not in insufficient
computational precision, but in presenting empirical numerical expectations and insufficiently defined constraints as proved theorems, thereby blurring the boundary between
conjecture, observation, and rigorous conclusion.
12

5.6
External Criticism Correspondence and Registration of the
State of Premises
5.6.1
Technical Correspondence of External Criticism
K7 framework v3.6 registers “the census disproof of b2 ≥9” and “b2 + b3 = 98 is a
numerical observation rather than a theorem” as audit conclusions of its own framework in
§10 selection audit and §9 existence audit, and does not provide item-by-item accusations
directed at this paper. The disproof conclusion in Section 5.2 of this chapter has the
same direction as that audit reading, and within the current literature-survey window
this reading receives independent support; the documentary-attribution check in Section
5.3 of this chapter has the same direction as the annotation “b2 + b3 = 98 is not a
theorem proved by Joyce.” All comparison objects below are uniformly understood as
“independent audits of the derivation chain of this paper,” and K7’s self-audit is not
attributed as an accusation against this paper.
5.6.2
Pre-registration of the Census no-go
Under frozen rule R1—only published rigorous theorems are admitted as screening constraints—the window W1 is the class of all compact G2 manifolds, and within it the route
deriving a (21, 77) solution via the universal lower bound b2 ≥9 is not valid. [Programmatic] not run.
Preserved implication.
A derivation path based on the universal b2 lower bound lacks
theorem support and cannot output a rigid conclusion. This is liable to be misread as:
the manifold corresponding to (21, 77) does not exist, and all related solutions have been
completely excluded.
5.6.3
Equivalent Disclosure of the State of Premises
The premise states corresponding to the three screens are respectively registered as follows: b2 ≥9 is a universal assertion disproved by counterexamples in the published
literature and belongs to the measured-evidence layer; b2 + b3 = 98 is a numerical observation, not a theorem; and the constraint on singularities and the eta invariant is
undecidable and has no formula. All premise states are disclosed with the same weight
as the derivation conclusions.
6
Theorem 4:
Unprovability of Uniqueness under
the Present Screening System
Building on the item-by-item review of the validity of the three screenings in Chapter 5, this chapter proves, on the boundary of screening force established by Theorem 3,
that imposing all currently executable screening conditions on the simultaneous-equation
system cannot uniquely determine the quadruple parameters corresponding to the threegeneration fermion structure. It also makes explicit the lower bound on the size of the
remaining candidate set and assigns tiered labels to the premise boundaries of the central
logical conclusion.
13

6.1
Formal Statement of Theorem 4
Theorem 6.1. [Proved] Under the conclusion of Theorem 3 and the enumerative reading of external ledger C2, the equation system together with the three screenings cannot uniquely determine the quadruple (r, N, b2, b3). More precisely, ledger C2 shows that
forty-eight quadruples pass the screening b2 ≥9; since screenings (ii) and (iii) have no
executable form, they cannot eliminate any further candidates. Hence at least forty-eight
candidates remain. [conditionally proved]
Implication for the ledger: under the currently executable screening rules and the
enumerative reading of the ledger, this parameter system cannot output a unique solution,
and the lower bound on the size of the candidate set is forty-eight. This is easily misread
as: the target parameter combination (8, 3, 21, 77) has been falsified, and no physically
corresponding solution satisfying the constraints exists.
6.2
Step-by-Step Proof and Premise Boundaries
Proof. Step 1: counting the base candidate set. From the enumeration result in ledger
C1, the initial set of positive-integer quadruples satisfying the core simultaneous-equation
constraints contains fifty elements. This enumeration can be rewritten as an explicit
divisibility sieve: combining b2 + b3 = 98 with (r + N)b2 = Nb3 and eliminating b3 gives
(r + 2N)b2 = 98N,
that is,
b2 =
98N
r + 2N ,
b3 = 98(r + N)
r + 2N
.
Candidate generation is therefore equivalent to traversing the ordered pairs (r, N) within
the frozen window and testing whether r + 2N divides 98N. The fully frozen form of the
enumeration rule is registered in Section 8.7 of Chapter 8. The premise of this step is the
fixed form of the simultaneous equations: both the total Betti-number constraint and the
gauge–matter balance equation are premises of the numerical-observation type, with no
proved index theorem providing support. The enumeration range is restricted to a finite
window of physically meaningful positive-integer parameters; parameter combinations
outside the window are not included in this count.
Step 2: elimination by the single valid screening. Applying the screening rule b2 ≥9
in ledger C2 removes the two candidates in the set whose value of b2 is less than 9,
leaving forty-eight parameter combinations. The internal machine-checked recalculation
has been carried out according to the frozen rule in Section 8.7 of Chapter 8. The two
removed candidates are
(r, N, b2, b3) = (12, 1, 7, 91)
and
(r, N, b2, b3) = (24, 2, 7, 91),
and the recalculated readings agree completely with ledger C2. The premise of this step
is that the screening b2 ≥9 is provisionally adopted as a decision condition; the universal
validity of this condition is not within the scope of the proof in this step. The status of
third-party independent replication is not_run.
Step 3: force assessment of the remaining screenings. By the conclusion of Theorem
3, screenings (ii) and (iii) among the three screenings do not possess a strictly executable
14

mathematical decision form and cannot perform any further elimination on the candidate
set. The size of the candidate set is therefore not reduced by these two screenings.
Step 4: derivation of the uniqueness conclusion.
The number of elements in the
remaining candidate set is no less than forty-eight, far exceeding the requirement that
the cardinality of a unique-solution set be one. Consequently, the equation system, even
after all currently executable screenings are imposed, cannot uniquely determine the
quadruple (r, N, b2, b3).
6.3
Semantic Boundary of the Conclusion
Proposition 6.2. The claim of Theorem 4 concerns the probative force of the derivation
chain, not the physical truth of any particular parameter combination. It does not decide
that the correct answer is not (8, 3, 21, 77); it decides only that the existing argumentative
system has not excluded the other forty-seven candidate parameter sets. [Proved]
Implication for the ledger: the uniqueness claim of the existing argument does not
hold, but this does not constitute a falsification of any particular candidate solution. This
is easily misread as: all forty-eight candidates possess equal physical plausibility, with no
difference in priority.
Proposition 6.3. To obtain the conclusion of a unique solution, new mathematical criteria that are executable and independently testable must be introduced. Such criteria are
currently absent from the existing derivation framework. [Programmatic]
Implication for the ledger: the current framework cannot derive uniqueness, and additional criteria are a necessary condition for obtaining a unique solution. This is easily
misread as: a screening rule capable of deriving uniqueness can never be found.
6.4
Measured Evidence from the Census of G2 Manifolds
The census of known constructions of compact G2 manifolds shows that the Joyce catalogue contains examples of compact G2 manifolds with b2 = 0 and b3 = 215; the twisted
connected sum construction routinely generates families of manifolds with b2 = 0; and the
barely G2 series explicitly constructs infinitely many pairs of manifolds with b2 ranging
from 0 to 5. [Measured] This is evidence, not a theorem.
Implication for the ledger: b2 ≥9 does not have the force of a theorem over the
whole class and can serve only as an empirical constraint on a particular subclass. This
is easily misread as: the screening b2 ≥9 is invalid in every setting and has entirely lost
its reference value.
6.5
Argumentative Constraints from Pre-Registration
Registration entry 6.1. Provided that frozen rule R remains unchanged and no new
external criterion is introduced, the size of the candidate set of this system will remain
at no fewer than forty-eight. Any statement claiming that this system derives a unique
three-generation structure exceeds the coverage of the current proof. New screening rules
not incorporated into the ledger may not be used in a uniqueness argument until they
have completed formal verification and executability validation. [Programmatic]
15

Implication for the ledger: uniqueness is unprovable within the existing rule framework, and new rules must undergo the complete validation procedure before being incorporated into the argument. This is easily misread as: the system can never derive the
uniqueness of the three-generation fermion structure.
Registration entry 6.2. The deep, per-candidate physical-consistency verification of
the forty-eight remaining candidates is registered as not_run within the current task
window and has not been externally replicated. [Programmatic]
Implication for the ledger: this verification task has not been carried out, and the
associated conclusion carries no evidential force. This is easily misread as: all forty-eight
candidates have passed physical-consistency testing and all possess real-world counterparts.
7
Comparison with External Criticism
The preceding chapters have converged the uniqueness problem onto three routes: the
solution family, the semigroup, and the screening rule. This chapter confronts the technical criticism of the K7 framework v3.6, checks the literature, arithmetic, and parameter
relations item by item, and confines what remains usable to explicit conditional propositions. The chapter gives no new geometric construction, and does not treat literature
consistency or finite recomputation as external experimental verification.
7.1
Object of Comparison and Rules of Judgment
The object of comparison is not a difference in wording, but a verifiable link in the derivation chain. Judgment follows these rules: a universal geometric proposition is refuted by
a valid counterexample; a finite enumeration must freeze its domain; a numerical pattern
in the literature retains observational status; an equation that has generated no theorem retains hypothesis status; external criticism and independent rechecking are listed
as separate items, and identical conclusions do not substitute for identical derivations.
By “gains support” this chapter means only that the corresponding criticism has
technical grounds given the object and the premises in question. It does not mean that
all theoretical routes outside the critic are excluded, nor that the criticised parameter
absolutely cannot appear.
7.2
The Conflict between b2 ≥9 and the Literature Census
Proposition 7.1 (b2 ≥9 fails as an all-class screen). Public constructions of compact
G2 manifolds contain counterexamples with b2 = 0; therefore b2 ≥9 cannot serve as an
all-class theorem or an all-class screening constraint. At most it retreats to an empirical
observation within a specific even-sum class, within which known examples are nearly
empty and an empty census gives no lower bound. [Measured]
The public baseline readings are: the Joyce catalogue contains compact G2 manifolds
with b2 = 0, b3 = 215; twisted connected sums normally give b2 = 0; the barely G2
series explicitly constructs several families of manifolds with b2 = 0 to 5. These literature
readings are evidence, not theorems; under the literature conditions that the constructions
and their invariant computations hold, they directly strike the universal quantifier.
16

The derivation requires only one b2 = 0 instance satisfying the literature conditions:
that instance belongs to the compact G2 manifolds yet fails b2 ≥9, so “all compact G2
manifolds have b2 ≥9” is false. More positive examples satisfying b2 ≥9 cannot remove
this counterexample, and the absence of further counterexamples in the sample cannot
be converted into a lower-bound proof.
Scope of applicability: this proposition negates an all-class lower bound; it does not
prove that no lower bound exists within any particular even-sum class, nor that manifolds
satisfying b2 ≥9 do not exist. Failure criterion: if the statement is restricted to some
subclass, a closed definition of the subclass and a proof able to handle the counterexample
types above must be given; merely adding positive examples of the same type or enlarging
the empty census is insufficient.
Preserved meaning: b2 ≥9 loses all-class screening status and can only be retained as
an empirically bounded observation / easily misread as: every local observation connected
with b2 ≥9 is worthless.
7.3
The True Source of the Total Betti Number Constraint
Proposition 7.2 (b2+b3 = 98 is not a published theorem in the current census window).
b2 + b3 = 98 is an open identity explicitly marked by the source framework as “numerical
observation, not a theorem”; it cannot enter derivations as a Joyce theorem; the instance
b2 = 0, b3 = 215 in the Joyce catalogue directly conflicts with reading this equation as an
all-class statement. [Proved]
The proof has two layers. The source layer requires that theorem attribution carry an
explicit statement and proof in the corresponding literature; the source framework itself
labels this equation a numerical observation, so its logical status cannot be elevated by
citation. The counterexample layer sums the Joyce catalogue instance and obtains 215
rather than 98, so the equation cannot simultaneously be an all-class identity covering
those instances.
Scope of applicability: this proposition does not deny that b2 + b3 = 98 has been
observed in some finite sample, nor that it may participate in conditional derivations as
an additional assumption. It negates the two usages “Joyce has proved this equation”
and “the equation constrains all classes without assumption”. Failure criterion: if a proof
covering the claimed object class cannot be given, subsequent use must be written explicitly as hypothesis or observation; writing a numerical observation as a proved theorem
constitutes a premise-identity error.
Preserved meaning: the equation is used at most as an explicitly marked observation
or hypothesis / easily misread as: summation patterns in a finite sample already yield an
all-class Betti number theorem.
7.4
The Balance Equation and the Reparametrisation Problem
Proposition 7.3 (The gauge–matter balance equation provides no independent construction). The gauge–matter balance equation (r + N) b2 = N b3 is generated by no known
index theorem, and the equation appears in none of the cited literature; as to how the
derivation chain actually uses this equation together with b2 + b3 = 98, the criticism
“reparametrisation rather than independent construction” substantially stands. [Proved]
The derivation first fixes the premise identity: no known index theorem generates
the equation and none of the currently cited literature contains it, so it can only be
17

an additional assumption, not a relation automatically output by existing geometric
theory. Next it examines the derivation’s function: together with the total Betti number
observation, the equation rearranges the parameter constraints among b2, b3, r, and N;
the screening still occurs within the same set of parameter relations and does not provide
a geometric construction principle independent of them.
Here one cannot strengthen “no generating theorem has yet been found in the literature” into “no generating theorem can exist”. This proposition only judges that the
current derivation chain lacks an independent construction step. Scope of applicability:
only if an explicit index theorem, a complete proof, and its applicability conditions are
given in the future, and these conditions are verified to be satisfied by the system under discussion, can the premise identity of the equation be re-judged. Failure criterion:
merely performing algebraic manipulations of the equation, renaming parameters, or citing again literature that does not contain the equation cannot constitute an independent
generation mechanism.
Preserved meaning: the balance equation retains hypothesis status, and the current
parameter screening does not constitute an independent construction / easily misread as:
it has been proved that no index theorem can generate this equation.
7.5
Arithmetic Check of the Jones Semigroup Argument
Proposition 7.4 (Semigroup trivial at n = 3). Under the generation rule used in the
Jones semigroup argument, 4 cos2(π/3) = 1, the generator set contains 1, and the semigroup is trivial; hence “7, 11, 13 are not representable” is false. [Proved]
The proof falls directly on the same generation rule:
at n = 3 one computes
4 cos2(π/3) = 1, so 1 enters the generator set.
Once the unit element enters, the
semigroup at that point no longer produces the nontrivial representability restriction
required by the argument, and the semigroup is trivial; claiming accordingly that 7, 11,
13 are not representable contradicts the generating arithmetic.
Scope of applicability: this proposition targets n = 3 and the generators and operations actually used by the argument. Changing the generation rule changes the mathematical object, and the properties of another semigroup cannot preserve the original
exclusion conclusion. Failure criterion: any objection must point to a specific error in the
above equation or generation rule and give a recheckable alternative derivation on the
same object; examining other values of n cannot remove the failure at n = 3.
Preserved meaning: the semigroup exclusion at n = 3 loses its arithmetic foundation /
easily misread as: all Jones semigroups and their representation theory at all parameters
have failed.
7.6
Conditional Retention of Semigroup Inertia
Proposition 7.5 (Semigroup inertia, within the window r ≤30). [Proved] Under the
conditions of a frozen window r, N ∈[1, 30], corrected semigroup arithmetic, and an unchanged candidate domain together with the b2 = 21 screening rule, all added candidates
die at the b2 = 21 screen, the survivor set is unchanged, and the subfactor packaging
contributes zero to the conclusion. This proposition holds only within the frozen window; conclusions outside the window are governed by the failure-criterion passage of this
section. [Programmatic]
18

Let C denote the candidate set before correction, C′ the candidate set after correction, and S the pass set of the b2 = 21 screen. The premise used in the item-by-item
recomputation is: the extra elements of C′ relative to C all lie outside S. These extra
elements therefore do not change the intersection with S, giving C′ ∩S = C ∩S. This
is the set-theoretic content of the invariance of the survivor set; the subfactor packaging
delivers no new object to the survivor set and hence contributes zero to the final selection.
The item-by-item recomputation reading is evidence, not a theorem, and has not
been externally reproduced; the set identity above is a conditional derivation that holds
strictly under that recomputation premise. Scope of applicability: here b2 = 21 is only an
internal rule of the screening machine; this proposition grants it no geometric necessity
and does not conflict with Proposition 7.1.
Failure criterion (triggered): all positive
integer solutions of b2 = 21 are (r, N) = (8k, 3k), k = 1, 2, 3, . . .; within the frozen
window only the three triples (8, 3), (16, 6), (24, 9) appear, while from k ≥4 onwards,
r = 32, 40, 48, . . . yield infinitely many new candidates, all of which pass the b2 = 21
screen. The failure criterion “the candidate domain has changed” is therefore already
triggered outside the window, and invariance of the survivor set cannot be extrapolated
to the domain-unrestricted case. The screening that takes over outside the window is the
integrality constraint on η at r = 8, which is registered in ledger C4 as not_run; the two
tensions are disclosed explicitly according to the premise-grading rule, without passing
off in-window readings as out-of-window theorems.
Preserved meaning: correcting the semigroup arithmetic does not change the survivor
set of the given screening machine / easily misread as: the semigroup packaging or the
b2 = 21 screen thereby acquires independent geometric legitimacy.
7.7
Candidate Counting and Non-Uniqueness after Fixing a Parameter
Remark 7.6 (Registered entry 7.6:
candidate-counting recomputation). Under the
given interval, the candidate count is fifty rather than seventy-three; the difference stems
from the domain not being closed, so the selling point “reproducible” cannot stand.
[Measured]
This finite-window recomputation reading is evidence, not a theorem, and has not
been externally reproduced. The derivation obligations of a finite count include fixing
the interval endpoints, the parameter ranges, the equivalence-class merging rule, and
the candidate list; when the domain is not closed, fifty and seventy-three cannot be
interpreted as two legitimate counts of the same finite set under the same rule.
Scope of applicability: this reading does not provide another unconditionally correct
universal count; it only points out that the current counting rule is insufficient to support
reproducibility. Failure criterion: only after the domain and the enumeration rule are
completely frozen does a third-party recomputation under the same rule constitute a
reproducibility test; that third-party recomputation is not_run.
Preserved meaning: the current counting difference exposes the unclosed domain
and reproducibility is not yet established / easily misread as: fifty has already replaced
seventy-three as a universal count under all possible domains.
Proposition 7.7 (r = 8 does not imply uniqueness). Even with r = 8 fixed, three solution
triples remain; hence “r = 8 implies uniqueness” does not hold. [Measured]
19

The enumeration reading of three solution triples is evidence, not a theorem, and has
not been externally reproduced; but within the same system to which that enumeration
applies, multiple solution triples directly negate uniqueness. Fixing one parameter only
restricts the solution family to a section of parameter space and does not logically imply
that the section contains a single point.
Scope of applicability: this proposition does not give a complete classification of all
parameter sections; it only addresses the uniqueness assertion at r = 8. Failure criterion:
if one holds that some of the three solution triples are inadmissible objects, one must point
item by item to the common premises they violate; adding further screens or changing
the domain forms another proposition and cannot preserve “r = 8 implies uniqueness”.
Preserved meaning: fixing r = 8 is insufficient to complete a unique selection / easily
misread as: it has been proved that no additional condition can select a unique solution
from this system.
7.8
The Census No-Go and Its Scope
Proposition 7.8 (Census no-go). Any route to (21, 77) that passes through the empirical
b2 ≥9 lower bound loses force; the selection must come from elsewhere. [Proved]
The proof relies on the transmission of necessary premises. If a derivation must use
the empirical b2 ≥9 lower bound, and that lower bound has been refuted by public
counterexamples, the route no longer provides valid support for its conclusion. Even if
(21, 77) can still occur as a parameter pair, its “being necessarily selected” can no longer
be derived from this route. An empty census cannot supply the missing premise, since
not observing a counterexample is not a proof that no counterexample exists.
Scope of applicability: this proposition does not prove that (21, 77) does not exist,
nor does it exclude other independent theories from selecting this parameter pair. Failure
criterion: only a new proof that does not depend on the empirical lower bound, or a
strict lower-bound theorem valid in an explicitly defined subclass and able to handle the
counterexample types above, can form a different route; adding more positive examples
to the empirical lower bound cannot revive it.
Preserved meaning: the empirical b2 ≥9 can no longer bear the necessary selection of
(21, 77) / easily misread as: (21, 77) has been proved impossible to select in every theory.
7.9
Premise Status Register
Remark 7.9 (Registered entry 7.9: premise status register). The following premises all
carry source and status labels and are disclosed with the same weight as the results; no
status may be silently upgraded later in the text. [Measured]
20

Table 7.1: Premise status register.
Premise
Source
Status
b2 ≥9
empirical screening
refuted by public counterexample; not used as an all-class
premise
b2 + b3 = 98
numerical observation of
the source framework
open identity, not a Joyce theorem
(r + N) b2 = N b3
gauge–matter balance
hypothesis
generated by no known index theorem; absent from the
cited literature
semigroup
non-representability
Jones semigroup argument
arithmetic failure at n = 3; the associated
non-representability assertion is false
b2 = 21 screen
candidate screening
machine
used only in the conditional inertia proposition; not an
all-class geometric theorem
candidate count and
r = 8 enumeration
finite-window
recomputation
evidence, not theorem; not externally reproduced
external third-party test
external ledger
not_run
Every assertion that takes the ledger as its object of testing adopts only the preregistered form “under frozen rules R, indicator X will behave as Y within window
W”. This chapter does not execute that test, does not write recomputation readings
as measured values, and does not write mathematical self-consistency as having passed
external verification.
Preserved meaning: the source, logical identity, and testing status of each premise are
disclosed simultaneously with the results / easily misread as: observations, hypotheses,
and theorems in the register may exchange identities as the argument requires.
7.10
Comparison Conclusion and Risk Boundary
Proposition 7.10 (Independent same-direction support for the K7 self-audit reading).
[Proved] Within the current literature census window and arithmetic recomputation
scope, the four technical verdicts in the K7 framework v3.6 self-audit (b2 ≥9 refuted
by the census, b2 +b3 = 98 not a theorem, reparametrisation rather than independent construction, the Zhou-series screen refuted) all receive same-direction support from the independent rechecking of this paper; the independent rechecking additionally supplies the two
conclusions that the candidate-counting domain is not closed and that fixing r = 8 gives
no uniqueness. The K7 text gives no item-by-item accusation against this paper; what
is compared here is its self-audit reading, not an external accusation. Its item-by-item
literature checking and item-by-item recomputation mode of proof is the response standard
applicable to this kind of cross-disciplinary rechecking argument. [conditionally proved]
First, b2 ≥9 conflicts with the literature census: the cited literature itself contains
b2 = 0 counterexamples, so this screen must not be used as a still-valid all-class constraint.
Second, b2 + b3 = 98 is a numerical observation, not a Joyce theorem, and must not
be written as a proved theorem.
Third, the gauge–matter balance equation lacks a
known index-theorem generation mechanism, appears in none of the cited literature, and
the current derivation is a reparametrisation rather than an independent construction.
Fourth, at n = 3 one has 4 cos2(π/3) = 1, the semigroup is trivial, and the assertion
“7, 11, 13 are not representable” fails. Supplementary rechecking shows that under the
given interval the candidate count is fifty rather than seventy-three, and the unclosed
domain invalidates reproducibility; with r = 8 fixed there remain three solution triples,
so single-parameter fixing cannot give uniqueness either.
A valid response to these criticisms can only be an item-by-item refutation or an
explicit withdrawal of the corresponding assertion; answering with “different framework”
21

cannot substitute for literature checking and arithmetic derivation. This chapter retains
three items with explicit boundaries: the semigroup inertia proposition preserves the
invariance of the survivor set inside the screening machine, the census no-go closes the
empirical lower-bound route, and the premise status register fixes the identity of each
premise. None of the three preserves a uniqueness conclusion.
Risks and limitations must be retained simultaneously: the public literature readings
depend on the validity conditions of the corresponding constructions; the finite recomputations have not been externally reproduced; this chapter does not prove the threegeneration fermion phenomenon false, does not prove that (21, 77) has no other source,
and provides no alternative geometric construction. The only definite conclusion is that
the derivation system under review cannot, via the screens, numerical observations, balance equation, and semigroup packaging above, deliver strict uniqueness.
Preserved meaning: the external criticism gains technical support within the current
verification window, and the usable content after response consists only of conditionally bounded propositions and negative conclusions / easily misread as: the negation of
the derivation chain is already equivalent to a negation of the three-generation fermion
phenomenon or of all related geometric constructions.
what this tier can carry
what it cannot carry
Proved
within the paper
a statement whose hypotheses and steps
close inside the text
it cannot stand in for an external experiment
Programmatic
link missing
a direction that is clear, with one named
step still unwritten
it cannot be quoted as if the step were
done
Measured
evidence,
not theorem
a number reproduced from a stated input
and convention
it cannot be promoted to a proof by repetition
not_run
registered debt
a check that is written down, costed, and
not yet executed
it can never be read as a negative result
the tier label is part of the claim: moving a statement up
one tier requires a new argument, not a stronger adjective.
Figure 7.1: The four tiers used throughout the paper, with what each one is allowed to carry.
The right-hand column is the part that the audit of the three screens turns on.
8
Pre-Registered Testable Corollaries
The preceding chapters completed the item-by-item verification of the four core theorems
and confirmed the technical conclusions of the b2 lower-bound census and the semigroup
argument. This chapter incorporates all testable assertions into the external ledger system in pre-registered form. Under the unified rule R1, each corollary’s window scope,
22

observational indicator, expected outcome, and adjudication basis are stated explicitly,
with a strict separation among strictly provable propositions, literature-based measured
evidence, and programmatic registered entries, thereby providing a standardised reference
baseline for subsequent machine-checked reproduction and external verification.
8.1
Registration rules and ledger conventions
Rule R1 is the unified frozen rule for this registration: the parameter domains, adjudication criteria, and constraint conditions of all assertions are governed by the content stated
in this chapter; the window time is counted from the moment of submission of this paper;
and indicator values are based on publicly reproducible computations or literature census
results. All ledger-bound assertions retain their prior narrative form; computations not
actually run are marked not_run, and conclusions not independently reproduced by a
third party are marked “not externally reproduced”; measured readings serve only as
evidence and may not replace theorem status.
This registration simultaneously enacts two core technical conclusions: first, the no-go
conclusion of the b2 lower-bound census for compact G2 manifolds, and second, the arithmetic correction conclusion of the Jones semigroup argument. Every derivational premise
carries a source and a status label, disclosed with the same weight as the derivational
result, constituting a complete register of premise states.
8.2
Corollary P1: counting candidate solutions in a finite window
Under the parameter window r ∈[1, 30], N ∈[1, 30], the fixed sum constraint S = 98,
and the balance equation (r + N) b2 = N b3, the total number of (r, N) parameter pairs
satisfying the positive-integer solution condition is fifty. [Measured]
Alignment note: the intended meaning is that this count is the exhaustive result
under the frozen window and the fixed equation; the fully frozen form of the enumeration
rule is given in Section 8.7 and can be reproduced by independent traversal under the
same rule. It is liable to be misread as claiming that this count represents the number of
all physically self-consistent fermion generation models and possesses universal theorem
status.
Registration status: corresponding ledger entry C1; the internal machine-checked
recomputation has passed under the frozen rules of Section 8.7, with readings in full
agreement with C1; third-party independent reproduction is not_run, and the result is
governed by the frozen rules of Section 8.7.
8.3
Corollary P2: lower bound on b2 for compact G2 manifolds
There exist construction instances of compact G2 manifolds with b2 < 9; consequently
b2 ≥9 cannot serve as a universal topological constraint on all compact G2 manifolds.
[Measured]
Alignment note: the intended meaning is that within the current literature census
window there exist explicit counterexamples, so the whole-class lower-bound assertion
fails. It is liable to be misread as claiming that all compact G2 manifolds have b2 < 9
and that high-b2 constructions do not exist.
23

Registration status: based on a census of the public literature; verification against the
original texts is not_run, and the conclusion is governed by the current census window.
8.4
Corollary P3: triviality of the admissible-rank semigroup
When the generators include the Jones index value corresponding to n = 3, the
admissible-rank semigroup degenerates to the additive semigroup of all non-negative
integers, and the positive integer 7 can be expressed as a linear combination of the
generators. [Proved]
Alignment note: the intended meaning is that a semigroup containing the unit element
possesses no non-trivial integer screening power. It is liable to be misread as claiming
that all Jones semigroup constructions are devoid of screening value and that subfactor
index theory possesses no arithmetic constraint capability.
Registration status: pure arithmetic derivation; internal recomputation passed; no
external experimental verification is required.
8.5
Corollary P4: failure of unique determination by the screening chain
Under the current effectiveness boundary of the three screening rules, the simultaneous equation system cannot compress the candidate set to a unique quadruple, and the
uniqueness conclusion cannot be derived from the existing rules. [conditionally proved]
Alignment note: the intended meaning is that the existing screening system lacks the
capacity for unique determination, and new criteria must be added to achieve uniqueness.
It is liable to be misread as claiming that the target quadruple has been falsified and that
no physical correspondence of any kind exists.
Registration status: depends on the enumeration result of ledger entry C2; thirdparty reproduction is not_run; the conclusion is governed by the currently executable
screening.
8.6
Registration effectiveness
All corollaries in this chapter are bound to explicit premises and windows; when the
premise state changes, the effectiveness of the corollary adjusts synchronously. All entries in not_run status serve, prior to completion of external reproduction, only as programmatic expectations and possess no evidential force. If new screening rules are added
later or the literature census window is extended, the registration procedure must be
re-performed, and the evidential grade of a corollary may not be adjusted silently. After
completion of Section 8.7, the internal machine-check status of Corollary P1 undergoes a
registration upgrade; this upgrade does not change its evidential grade at the measuredevidence layer, and changes only the pass status of its reproducibility check.
8.7
Frozen formalisation and machine-checkability registration
of the enumeration rule
This section performs a complete freeze of the enumeration procedure on which Corollary P1 depends and, on the basis of the three machine-checkability predicates, completes
24

the F3-layer audit, turning “reproducibility” from a promotional expression into an executable inspection specification. This construction directly enacts the failure criterion
recorded in registration entry 7.6 of Chapter 7: only after the domain and the enumeration rule are completely frozen does a third-party recomputation under the same rule
constitute a reproducibility test.
8.7.1
Algebraic reformulation of the enumeration object
Under frozen rule R1 and window W1, namely r ∈[1, 30] and N ∈[1, 30], both positive
integers, the simultaneous system
b2 + b3 = 98,
(r + N) b2 = N b3
eliminates b3 to give
(r + 2N) b2 = 98N,
that is,
b2 =
98N
r + 2N ,
b3 = 98(r + N)
r + 2N
.
Candidate generation is thereby equivalent to an explicit divisibility sieve: traverse all
ordered pairs (r, N) in the window and test whether r+2N divides 98N; every pair passing
the test yields a set of positive-integer solutions, and the vanishing of the residuals of both
equations is automatically guaranteed by the divisibility condition. The upper bound of
b2 within the window is 48, so b3 = 98−b2 ≥50 ≥1 holds automatically, and no additional
positivity screening is required. The identity of a candidate is defined as the complete
quadruple (r, N, b2, b3), indexed by the parameter pair (r, N); distinct parameter pairs
are not merged into equivalence classes. The above rules are frozen together with this
section and constitute the sole legal counting standard for Corollary P1.
8.7.2
Adjudication by the three machine-checkability predicates
Predicate (a), algorithm existence: satisfied. Section 8.7.1 gives an explicit algorithm,
namely a double traversal plus divisibility test, which is a polynomial-time verifiable
algorithm.
Predicate (b), resource accessibility: satisfied. There are 900 ordered pairs in the
window, each executing one divisibility determination, for a total of no more than 900
elementary operations, far below the threshold.
Predicate (c), conjecture independence: satisfied. Only elementary arithmetic is used
throughout, with no dependence on any registered or unregistered conjecture.
All three predicates are satisfied; under the F3 strong gate this assertion must be
audited, and suspension in not_run status is prohibited.
8.7.3
Audit record of the three work steps
Work step one (assertion inventory): the audited assertion is “the quadruples passing the
divisibility sieve within window W1 are exactly fifty sets”; the source is the reading of
ledger entry C1; the adjudication standard is the frozen rule of this section.
25

Work step two (independent recomputation): the divisibility-sieve traversal was independently executed under the frozen rule, yielding fifty sets of candidates, in full agreement with the reading of ledger entry C1; the subset with b2 < 9 consists of exactly the
two sets (r, N, b2, b3) = (12, 1, 7, 91) and (24, 2, 7, 91), in full agreement with the reading
of ledger entry C2, namely the removal of two sets with forty-eight remaining; the r = 8
section consists of exactly the three sets (8, 3, 21, 77), (8, 10, 35, 63), and (8, 24, 42, 56), in
full agreement with the readings of registration entry 7.6 of Chapter 7 and of Proposition
7.7; the target quadruple (8, 3, 21, 77) is contained in the frozen enumeration result.
Work step three (construction validity check): every quadruple passing the divisibility
condition is a positive-integer solution, the residuals of both equations vanish, and there
are no empty constructions or zero objects.
8.7.4
Registration upgrade and boundary statement
The registration status of Corollary P1 is upgraded to “internal machine-checked recomputation passed; third-party independent reproduction not_run”. The registration
upgrade does not change the evidential grade: this reading still belongs to the measuredevidence layer, its effectiveness is bounded by the frozen window, and any change of
window or rule requires re-performing the registration procedure. This section simultaneously closes the domain layer of the “domain not closed” gap recorded in registration
entry 7.6 of Chapter 7: under the frozen rule, the discrepancy between fifty and seventythree is no longer interpreted as two legal counts of the same finite set, and the original
counting rule is discarded for domain non-closure, no longer constituting a qualified object
of reproducibility testing. Under the failure criterion pre-registered in 7.6, the reproduction layer of this gap—third-party recomputation under the same frozen rule—remains
not_run at present; this section does not exceed the jurisdiction of the three predicates
of Section 8.7 and does not pre-emptively declare that the reproduction-layer gap has
been closed.
9
Boundaries of the Argument Layers and a Conditional Overview
This chapter classifies the argumentation system of the whole paper by tier, dividing
statements into four levels according to their evidential force and logical identity.
It
specifies the applicable boundary, verification status, and backflow constraints of each
level, so that statements of different grades are not confused in identity. At the same
time, it marks out the applicable boundary of the entire derivation framework at the
content level and registers open problems, giving the negative claims of the conclusion
chapter a positive boundary on which to land.
9.1
The Four-Tier Grading System for Statements
All statements in the paper are divided into four levels according to evidential force, from
high to low. Statements from different levels must not be silently upgraded across levels.
26

9.1.1
Proved Statements Layer
This layer contains all propositions that have undergone strict algebraic derivation, are
logically self-consistent, and do not rely on unverified external data. It represents the
most reliable conclusions of the paper. The core contents are: the existence and uniqueness conditions for positive integer solutions in Theorem 1; the triviality conclusion for
semigroups with identity in Theorem 2; the determination of arithmetic errors in the
semigroup argument; the logical diagnosis of premise-identity confusion; and the structural statement decoupling the semigroup step from the counting equation (the first layer
of registered entry 1 in Section 4.5 of Chapter 4).
Statements in this layer do not rely on literature surveys or enumerative data. They
are derivable from basic algebraic rules and definitions alone and possess internally selfconsistent strictness.
9.1.2
Conditionally Proved Layer
This layer contains all derived conclusions that rely on readings from an external ledger,
literature survey results, or specific premise assumptions. Their truth values are bound
to the validity of the premises; if a premise fails, the conclusion fails simultaneously. The
core contents are: the conclusion in Theorem 3 that the joint elimination chain of the three
screening theorems fails; the conclusion in Theorem 4 on the lower bound of the size of
the candidate set; the second layer of the semigroup-inertness statement, which depends
on candidate-comparison readings (registered entry 1 in Section 4.5 of Chapter 4 and
Proposition 7.5 in Section 7.6 of Chapter 7); and the support determination for external
technical criticism.
The derivations of statements in this layer are strictly valid, but the force of their
conclusions is limited by the evidential grade of the premises. They must not be used
separately as absolute conclusions detached from the premises.
9.1.3
Measurement Evidence Layer
This layer contains all empirical readings from finite enumeration, literature surveys, and
numerical computation. They serve only as evidence and do not have theorem status.
The core contents are: the fifty candidate counts within the finite parameter window; the
census results for the values of b2 in constructions of compact G2 manifolds; the numerical
values of the Jones index sequences; the counts of three solution families at fixed r = 8;
and the window-by-window counts of the variant probe of the source of “seventy-three”
(Ledger C6).
Among these readings, the candidate counts, the number eliminated by the b2 lower
bound, the cross-section counts at r = 8, and the C6 variant counts have undergone
internal machine-check recomputation; see Section 8.7 of Chapter 8 and Ledger C6. The
recomputed readings agree exactly with the corresponding ledger readings. Independent
third-party reproduction remains not_run.
The force of statements in this layer is limited by the census window and the computation rules. Enlarging the window, adjusting the rules, or adding new literature may all
change the resulting readings.
27

9.1.4
Programmatic Expectation Layer
This layer contains all statements for which verification has not been performed, reproduction has not been completed, or which belong to methodological outlooks. They serve
only as research programmes and directions of work and possess no argumentative force.
The core contents are: all third-party reproduction entries marked not_run; the relevant
formulations concerning the minimality principle of moduli stabilisation; expectations
about possible future screening rules; conjectural outlooks on cross-domain theoretical
correspondences; and the candidate screening-quantity proposal for the route to recovering uniqueness (Section 9.4.3 of this chapter).
Statements in this layer must not be used as argumentative premises and must not
be formulated as if they were proved propositions.
9.2
Cross-Tier Backflow Constraints
Statements at different levels follow strict backflow rules. It is forbidden for statements
at a lower level to be silently upgraded into conclusions at a higher level. The specific
constraints are as follows.
First, the measurement evidence layer must not backflow into the proved statements
layer. Numerical readings and literature survey results cannot be directly promoted to
theorems; a strict proof must be added before they can enter a higher layer.
Second, the programmatic expectation layer must not backflow into the measurement
evidence layer. Computations that have not been performed and principles that have not
been verified cannot be used as existing evidence.
Third, conclusions of the conditionally proved layer must not propagate separately
from their premises. Mixed statements must be graded according to the strongest premise
on which they depend. Any context citing such a conclusion must simultaneously state
the premise conditions to which it is bound, and must not omit the premise while using
the conclusion directly.
Fourth, a whole-class conclusion must not be derived from subclass evidence. Observations within a finite window cannot be directly generalised into universal theorems for
all objects, and subclass characteristics must not be silently upgraded into whole-class
properties.
9.3
Overall Scope of the Argument
The argumentative role of this paper is limited to rechecking and clarifying a specific
chain of derivations, and does not exceed the following boundaries.
First, this paper does not deny the physical reality of the three-generation fermion
phenomenon, nor does it falsify the physical possibility of the target quadruple. It only
points out that a specific derivation path cannot yield a strict uniqueness conclusion.
Second, this paper does not deny the value of compact G2 manifolds in constructing
particle-physics models.
It only clarifies the evidential grade and applicable scope of
specific topological constraints.
Third, this paper does not deny the significance of the intersection of Jones subfactor
theory and number theory. It only points out the arithmetic defects of a specific semigroup
argument and the failure of the screening.
Fourth, the external ledger and three-generation label method proposed in this paper
applies only to rechecking scenarios for cross-disciplinary papers. Its universality awaits
28

verification through more cases.
All interpretations beyond the above boundaries do not belong to the argumentative
conclusions of this paper.
9.4
Boundaries and Open Problems
Following the tier-by-tier identification of statement identities in Sections 9.1–Section 9.3,
this section returns to the content level, marks out the applicable boundary of the entire
derivation framework, and registers open problems that have not yet been closed. The
entries of this section and Chapter 10, together with Corollaries P1–P4, support one
another: boundary entries state what this paper does not assert, while open entries state
what this paper still cannot assert.
9.4.1
Conditional Domain of Validity of the Diophantine Method
Proposition 9.1. When the parameter tuple (r, N, S) is completely fixed and the form
of the constraint equations remains unchanged, the corresponding system of Diophantine equations gives the unique value of b satisfying the conditions, and can be used for
screening candidate configurations at the stage of concrete model construction. [Proved]
Preserved meaning: under fixed parameters and a fixed equation form, uniqueness of
the solution holds, and the method can serve numerical self-consistency checking for concrete models. Easy to misread as: the method can give a universal topological uniqueness
conclusion on the whole class of manifolds without parameter constraints.
This proposition relies strictly on two premises: the parameter range is fixed in advance, and the equation form is not altered. Its applicable boundary is numerical solution
and candidate exclusion within the known parameter framework. It does not constitute
a strong constraint on the topological classification of the whole class of compact G2
manifolds. Outside the given parameter range, both the number and the values of solutions may change. The conclusion on counting the solution family given by Theorem 1 is
likewise subject to this boundary and holds only within the Diophantine equations and
parameter interval that have been set.
9.4.2
Window Dependence of Enumerative Readings and the Census Baseline
Proposition 9.2. The counting of solution families depends strictly on the parameter
interval and screening rules fixed in advance; changing the interval directly changes the
counting result. This is an inherent property of enumerative methods, not a derivation
oversight. [Proved]
Preserved meaning: counting results are valid only under the given interval and screening rules, and the method itself has an irreducible interval dependence. Easy to misread
as: counting results are universal conclusions over the whole parameter space and possess
general force without any interval qualification.
Any argument whose core support is enumeration must disclose completely the upper
and lower bounds of the parameter interval, the rule-by-rule screening conditions, and
the priority of determination.
Otherwise its result lacks reproducibility.
The choice
of parameter interval has no a priori necessity and is only a human-delimited research
29

window. Extrapolating a counting result within a specific window to the whole parameter
space is an unfounded generalisation.
Remark 9.3. Within the census window of currently published literature on compact
G2 manifolds, explicitly constructed instances cover the integer interval b2 = 0 to 5.
Compact G2 manifolds with b2 = 0 include the class with b3 = 215, while twisted connected
sum constructions and the barely G2 series provide infinitely many examples within this
interval. [Measured] This is evidence, not a theorem.
Preserved meaning: among existing public constructions there are values of b2 below
9, which directly falsifies the whole-class assertion that all compact G2 manifolds satisfy
b2 ≥9.
Easy to misread as: the values of b2 for all possible compact G2 manifolds
necessarily fall within the interval from 0 to 5.
This census result corresponds directly to the determination that the empirical lower
bound b2 ≥9 is rejected by the literature census: the Joyce catalogue contains compact
G2 manifolds with b2 = 0; twisted connected sum constructions normally give b2 = 0;
and the barely G2 series explicitly constructs instances with b2 = 0 to 5. Therefore any
statement treating b2 ≥9 as a whole-class theorem is invalid. It can at most be regarded
as an empirical observation within a specific even-sum class, and the known instances of
that class are nearly empty; an empty census cannot provide an effective lower bound.
9.4.3
Open Status of the Route to Recovering Uniqueness
Proposition 9.4. [Proved] To recover the uniqueness of the topological solutions corresponding to three-generation fermions, the logically viable route is to introduce a quantifiable and computable geometric or physical screening quantity, such as minimal volume
or the minimal η invariant, and to prove strictly that this screening quantity attains a
unique minimum on all forty-eight candidates. [Programmatic]
Preserved meaning: this only indicates the logically viable path for recovering uniqueness and the necessary proof conditions; it does not mean that the path has been verified
to hold. Easy to misread as: screening by minimal volume or minimal η invariant has
already been proved to yield a unique physical solution.
Remark 9.5. Registered entry. Under the conditions that the screening rule is frozen
as “global minimal volume” and the computation window is all forty-eight candidates,
the screening result will output the solution corresponding to the unique minimum. This
computation is registered as not_run and has not been externally reproduced. [Programmatic]
Preserved meaning: this only registers the computation rule and expected form in
advance; it does not mean that the computation has been completed or that the conclusion
holds. Easy to misread as: the computation has already been completed and has produced
an empirical result of a unique minimum.
This route currently has no complete proof result and belongs to a research programme
awaiting verification. Its testability is manifested as follows: once the screening quantity
is strictly defined and the forty-eight candidates are computed one by one, it can be
determined definitively whether the route holds, and there is no unfalsifiable grey zone.
If the route is to have physical meaning, it is also necessary to prove additionally that
the chosen screening quantity possesses physical necessity rather than being a purely
mathematical construction.
30

9.4.4
List of Open Problems
Proposition 9.6. The following problems are currently undecided: the complete topological classification of compact G2 manifolds; the index theorem interpretation of the gauge–
matter balance equations; and the physical necessity argument for geometric screening
quantities. [Programmatic]
Preserved meaning: this explicitly lists the core problems that are currently unclosed
and marks the boundary between the known and the unknown. Easy to misread as: these
problems already have tendentious conclusions and only await details to complete their
proofs.
Solving the above problems requires independent strict proofs and cannot be obtained
directly by extending the existing derivation chain. A breakthrough on any one of them
may change the current boundary of conclusions. Before the proofs are completed, however, all related assertions can exist only in programmatic form and must not be used as
premises for downstream arguments.
10
Conclusion
This paper carries out a systematic recheck of a three-generation-fermion derivation path
based on integer enumeration and topological screening, completing item-by-item verification from four levels: counting the solution family, semigroup arithmetic, screening
evidential force, and layers of the argument. The core conclusions are as follows.
First, the candidate-solution count of the original derivation suffers from a failure
of domain closure. Under the given parameter window and equation constraints, independent recomputation yields fifty sets of candidate solutions rather than the originally
claimed seventy-three. The discrepancy stems from a blurred boundary in the definition
of the set of admissible ranks, showing that the reproducibility of this enumeration result
depends strictly on an explicit delimitation of the domain. The fully frozen form of the
enumeration rules and the internal machine-checked record of recomputation are registered in Section 8.7 of Chapter 8; variant probing on the “seventy-three” side shows that
this count does not fall on any natural variant of the domain, and its origin remains an
open registration, see ledger C6.
Second, the original semigroup argument contains an elementary arithmetic error.
Since the Jones index value equals 1 when n = 3, the set of generators contains the unit
element, and the admissible-rank semigroup degenerates to the trivial additive semigroup
of non-negative integers; the original assertion that “7, 11, 13 are not representable”
therefore fails, and the semigroup argument cannot supply an effective integer screening
constraint. The semigroup step is decoupled from the counting equation, and its failure
does not change the survivor set: the three candidate groups corresponding to the wrongly
excluded rank values 7, 11, 13 all fail the b2 = 21 screening, and this comparison reading
has not been externally reproduced.
Third, none of the original three topological screenings possesses rigidity at the level
of a whole-class theorem. The whole-class assertion b2 ≥9 is falsified by constructive
examples in the public literature, the falsification constituting evidence at the measured
layer; b2 + b3 = 98 is a numerical observation rather than a proved topological theorem;
and the integrality constraints from singularities and the eta invariant lack an operational
mathematical form and have no decidable screening power. The three together cannot
constitute a reliable unique-elimination chain.
31

Fourth, the existing screening system cannot derive a uniqueness conclusion. Under
the currently executable screening rules, the simultaneous equation system leaves at least
forty-eight candidate sets, far short of the requirement for a unique solution. The validity
of a uniqueness conclusion must rely on additional, independently testable screening
criteria, and no such criteria have yet appeared; logically viable salvage routes, such
as minimal-volume or minimal-eta-invariant screening, are currently registered at the
programmatic expectation layer, not run and not reproduced.
Fifth, in cross-disciplinary rechecking, explicit evidence tiers are of critical significance.
The design goals of the three-family label, the four-tier system, and the external ledger
system are to distinguish the identity of statements at different tiers and to delimit their
boundaries, reducing the risk of confusing the identities of conjecture, observation, and
theorem; the universality of this methodology’s own evidential force remains to be tested
by further rechecking cases, and its current status is registered, per Section 9.1.4 of
Chapter 9, at the programmatic expectation layer, not to be used as a proved conclusion.
Overall, this paper, through systematic rechecking, clarifies multiple technical deviations in a specific derivation path and delineates the evidential boundaries and limits
of the existing argument. The target quadruple (8, 3, 21, 77) has not been falsified, but
its uniqueness cannot be rigorously derived from the current arithmetic and topological
screening system. The theoretical explanation of the number of chiral generations still
requires more solid geometric constructions and more rigorous theorem support.
10.1
Falsification and Correction Record
Original conception: the total number of candidate solutions is seventy-three groups →
mode of falsification: independent recomputation by the equations and intervals given in
the original text yields fifty groups, the discrepancy stemming from the non-closed definition of the “set of admissible ranks”, ledger C1; variant probing shows that seventy-three
does not fall on any natural variant of the domain, ledger C6 →route to hardening: the
counting discrepancy itself is preserved as evidence of irreproducibility, the two numbers
are recorded side by side without reconciliation, and the explanation remains an open
registration.
Original conception: b2 ≥9 can serve as a lower-bound screening for geometric realizability →mode of falsification: the Joyce catalogue contains an example with b2 = 0,
corresponding to b3 = 215, and twisted connected sum and barely G2 constructions give
b2 = 0 through 5; ledger C2 shows that this screening eliminates only two groups →route
to hardening: the census no-go is registered as an asset, and any route to (21, 77) via the
empirical b2 ≥9 lower bound is dead.
Original conception: b2 + b3 = 98 is a standard relation proved by Joyce →mode
of falsification: Joyce never proved this identity, and his examples give odd values such
as 215; this identity is a numerical observation explicitly flagged as such in the source
framework →route to hardening: demoted to explicit assumption H1, with the source
registered faithfully as an open observation.
Original conception: the gauge–matter balance equation is derived from the generalised index theorem →mode of falsification: the cited literature contains no such
equation, and no known index theorem generates it →route to hardening: demoted to
explicit assumption H2, with the burden of proof registered with the claimant.
Original conception: the Jones semigroup excludes 7, 11, 13 to fix the rank →mode
of falsification: when n = 3, 4 cos2(π/3) = 1, the generators contain 1, the semigroup is
32

all non-negative integers, and 7 = 7 × 1, ledger C3 →route to hardening: the semigroup
inertness proposition is registered as an asset — after correcting the semigroup arithmetic,
all newly added candidates die on the b2 = 21 screening, the survivor set is unchanged,
and the subfactor packaging contributes zero to the conclusion; the semigroup step is
decoupled from the counting equation and has no causal channel to the solution set.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. All numerical figures
quoted in this paper are recomputed locally and registered in the external ledger of
Chapter 2.
References
[1] Jones, V. F. R. “Index for subfactors.” Inventiones Mathematicae 72 (1983): 1–25.
[2] Joyce, D. D. Compact Manifolds with Special Holonomy. Oxford: Oxford University
Press, 2000.
[3] Joyce, D. D. “Compact Riemannian 7-manifolds with holonomy G2, I, II.” Journal
of Differential Geometry 43 (1996): 291–328, 329–375.
[4] Kovalev, A. “Twisted connected sums and special Riemannian holonomy.” Journal
für die reine und angewandte Mathematik 565 (2003): 125–160.
[5] Corti, A., M. Haskins, J. Nordström, and T. Pacini. “G2-manifolds and associative
submanifolds via semi-Fano 3-folds.” Duke Mathematical Journal 164 (2015): 1971–
2092.
[6] Atiyah, M., and E. Witten. “M-theory dynamics on a manifold of G2 holonomy.”
Advances in Theoretical and Mathematical Physics 6 (2002): 1–106.
[7] Acharya, B. S., and S. Gukov. “M-theory and singularities of exceptional holonomy
manifolds.” Physics Reports 392 (2004): 121–189.
[8] Etingof, P., S. Gelaki, D. Nikshych, and V. Ostrik. Tensor Categories. Providence:
American Mathematical Society, 2015.
[9] Goodman, F. M., P. de la Harpe, and V. F. R. Jones. Coxeter Graphs and Towers
of Algebras. New York: Springer, 1989.
[10] Bouchiat, C., J. Iliopoulos, and Ph. Meyer. “An anomaly-free version of Weinberg’s
model.” Physics Letters B 38 (1972): 519–523.
33

[11] Gross, D. J., and R. Jackiw. “Effect of anomalies on quasi-renormalizable theories.”
Physical Review D 6 (1972): 477–493.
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
Appendix A. Complete Proofs of the Theorems and
the Key Derivations
This appendix follows the conclusions of Chapter 10 and the comparison with external
criticism in Chapter 7. It gives line-by-line derivations and boundary verifications for
the four core theorems treated in the main text, registers in the same pass the source
status and scope of applicability of every premise, and provides a formal record that can
be compared line by line for machine-checked reproduction. All third-party replication
computations that remain unfinished are marked not_run.
A.1
Line-by-Line Proof of the Main Theorem
All derivations in this section rest on the set of premises registered in the external ledger
of Chapter 2; unregistered assumptions do not enter any valid proof chain. The two core
accusations raised by the external criticism K7 framework v3.6 are presented in their technically verified state. The correspondence between the propositions of this section and
the main text is as follows: Propositions A.1.1 and A.1.2 correspond to Theorem 1 and
the verification of the identity of its premises; Proposition A.1.3 corresponds to the verification of the premise of the balance equation in Section 7.4 of Chapter 7; Propositions
A.1.4 and A.1.5 correspond to Theorem 2 and the layered extension of semigroup inertia;
Proposition A.1.6 corresponds to item (i) of Theorem 3; Proposition A.1.7 corresponds
to Theorem 4.
34

Proposition A.1.1. Under the simultaneous constraints b2+b3 = 98 and (r+N)b2 = Nb3
with r = 8 and N = 3, the system has the unique positive integer solution (b2, b3) =
(21, 77). [Proved]
Preserved meaning: under the two specified equations and the fixed parameter values
there is exactly one positive integer solution.
Easily misread as: the solution holds
universally for all compact G2 manifolds, with both constraints being proved theorems.
Proof. Substituting r = 8 and N = 3 into the gauge–matter balance equation gives
(8 + 3)b2 = 3b3, which rearranges to 11b2 = 3b3, that is, b3 = (11/3)b2. Substituting
this into the Betti number constraint b2 + b3 = 98 yields b2 + (11/3)b2 = (14/3)b2 = 98,
hence b2 = 98 × 3/14 = 21 and correspondingly b3 = 98 −21 = 77. Since both relations
are linear and homogeneous, the positive integer solution is uniquely determined by the
ratio; the solution is therefore unique under this constraint system.
Proposition A.1.2. The constraint b2 + b3 = 98 is a numerical observation on a finite
sample only and does not have the force of a theorem for the whole class. [Measured]
Preserved meaning: partial samples of a specific construction subclass satisfy this
numerical relation and may serve as an empirical clue. Easily misread as: all compact G2
manifolds satisfy this identity, which is a proved topological theorem. This is evidence,
not a theorem. The reading comes from a statistical summary of a small number of
known G2 manifold constructions; it does not cover the instance b2 = 0, b3 = 215 in the
Joyce catalogue. The corresponding registration status in the external ledger is numerical
observation, not theorem, and a complete census of the whole class has not_run.
Proposition A.1.3. The gauge–matter balance equation (r + N)b2 = Nb3 has no known
index theorem support; no rigorous derivation of this equation exists in the publicly searchable literature. [Proved]
Preserved meaning: no index-theoretic proof of this equation can be found in the
existing public literature, and it is an unfounded hypothetical relation. Easily misread
as: the equation is a standard corollary of the index theorem and is universally accepted
by the string theory community.
Proof. A census of the literature on index theorems on G2 manifolds shows that the
indices of the standard Dirac operator and of the Rarita–Schwinger operator depend
only on topological invariants such as the third Betti number; no identity simultaneously
relates b2 and b3 linearly in the form (r + N)b2 = Nb3. The cited entries contain no
record of a corresponding derivation, and the equation therefore does not have theorem
status.
Proposition A.1.4. In the Jones semigroup argument at n = 3, the generator takes the
value 4 cos2(π/3) = 1; a semigroup containing the element 1 covers all positive integers,
and the assertion that 7, 11, 13 are not representable is false. [Proved]
Preserved meaning: at n = 3 the semigroup degenerates to the trivial one, no positive
integer is unrepresentable, and the original screening logic fails completely. Easily misread
as: the semigroup argument contains only a computational slip in detail, while the overall
screening conclusion still stands.
35

Proof. By definition of the trigonometric function, cos(π/3) = 1/2, and substitution gives
4 cos2(π/3) = 4 × (1/2)2 = 1. If the generator of a numerical semigroup contains 1, then
every positive integer k can be written as a sum of k copies of the generator 1, so all
positive integers belong to the semigroup. The original argument claims that 7, 11, 13
are not representable, which directly contradicts this basic property of semigroups; the
arithmetic error is established.
Proposition A.1.5. [Proved] Layered statement of semigroup inertia. First, correcting
the semigroup arithmetic does not alter the structural basis of the surviving set: the semigroup step does not enter the simultaneous counting equation and has no causal channel
to the solution set; this layer is a purely logical statement. Second, the rank values 7,
11, 13 excluded by the original argument through the claim that “7, 11, 13 are not representable” correspond, within the frozen window, to exactly three candidate tuples, namely
(7, 21, 42, 56), (11, 19, 38, 60), (13, 18, 36, 62); comparing them one by one, none satisfies
the screen b2 = 21, so the surviving set is identical before and after the correction, and the
subfactor packaging makes no substantive contribution to the conclusion. (conditionally
proved; the first layer belongs to the proved layer of propositions, the second layer is a
comparison reading not externally replicated)
Preserved meaning: the semigroup argument is decoupled from the counting equation,
and its correction does not change the size of the surviving set. Easily misread as: the
semigroup argument thereby regains validity and can again support the uniqueness claim
for the solution family.
Proposition A.1.6. The universal screening constraint b2 ≥9 is falsified by the Joyce
catalogue and by twisted connected sum constructions. [Measured]
Preserved meaning: no lower bound b2 ≥9 applies to all compact G2 manifolds; the
screen can hold at most in an extremely narrow subclass. Easily misread as: b2 ≥9 is
the mainstream consensus of the field, and the counterexamples are a handful of special
cases that do not affect the core conclusion.
Proof. Among the compact G2 manifolds constructed by Joyce there are explicit instances
with b2 = 0 and b3 = 215; twisted connected sum constructions routinely generate compact G2 manifolds with b2 = 0; the barely G2 series explicitly provides infinitely many
pairs of manifolds with b2 ranging from 0 to 5. All of these constructions satisfy the
defining requirements of compact G2 manifolds and directly refute the universal lower
bound b2 ≥9. If the original screen is to be retained, it must retreat to within a specific
even-sum class, and the known samples inside that class are nearly empty, so it cannot
support the lower bound assertion. The evidential identity of this conclusion is a census
reading; see Section 5.2 of Chapter 5 and the same tier assignment as Corollary P2.
Proposition A.1.7. If all unproved constraints are removed, namely b2 + b3 = 98, the
gauge–matter balance equation, and b2 ≥9, the system cannot derive the uniqueness of
three fermion generations. [Proved]
Preserved meaning: none of the core constraints in the existing argument chain has
theorem status, and the uniqueness conclusion has no reliable logical support. Easily
misread as: only some of the premises are defective, and once the details are filled in the
uniqueness result can still be obtained.
36

Proof. The Betti numbers of compact G2 manifolds range extremely widely: b2 can take
values from 0 up to large numbers, and the corresponding distribution of b3 is equally
broad.
Without additional constraints, the number N of fermion generations has no
unique solution and can correspond to multiple sets of topological parameters. Uniqueness therefore rests entirely on the three unproved constraints above, and once they are
removed the uniqueness conclusion no longer holds.
A.2
Key Lemmas and Boundary Conditions
Lemma A.2.1. The parity of b2 + b3 for a compact G2 manifold is determined by the
concrete topological type of the manifold; no uniform evenness constraint exists. [Measured]
Preserved meaning: among known instances, b2 + b3 takes both even values such as
98 and odd values such as 215, with no uniform parity rule. Easily misread as: the sum
of the Betti numbers of every compact G2 manifold must be even. This is evidence,
not a theorem; the reading is an aggregate statistic over multiple construction families,
including Joyce manifolds, twisted connected sums, and barely G2 manifolds, covering
infinitely many instances.
Lemma A.2.2. Necessary condition for the nontriviality of a numerical semigroup: if all
generators of the semigroup are greater than 1 and their greatest common divisor is 1, then
there exist unrepresentable positive integers, that is, the Frobenius number exists; if the
generators contain 1, the semigroup covers all positive integers and is trivial. [Proved]
Preserved meaning: the premise for the semigroup screen to be effective is that the
generators do not contain 1 and are coprime; the case n = 3 fails this premise. Easily
misread as: for every n the corresponding Jones semigroup has unrepresentable numbers
and can be used uniformly for generation screening.
Proof. If the generators contain 1, every positive integer k can be written as a sum of k
copies of 1, so all positive integers lie in the semigroup and no unrepresentable number
exists. If all generators are greater than 1 and coprime, then by the generalised coin
problem there necessarily exists a largest unrepresentable number, namely the Frobenius
number, and the semigroup is nontrivial.
Lemma A.2.3. Effective boundary of a census lower bound: a lower bound obtained by
census may be used provisionally as a working hypothesis only when the sample size of
the examined class meets statistical significance and the construction methods cover all
generation modes of the class. [Programmatic]
Preserved meaning: the evidential force of an empirical lower bound is strictly limited
by the completeness of the census and cannot be extrapolated to the entire manifold class.
Easily misread as: as long as no counterexample has been found for the time being, the
lower bound may be used as a theorem.
Lemma A.2.4. Empty-census proposition: when the known instances inside the examined class are empty, no effective lower bound can be given by census. [Proved]
Preserved meaning: empirical induction without samples has no evidential force and
cannot serve as a reliable premise for derivation.
Easily misread as: an empty class
satisfies the lower bound by default, and only awaits instances for verification.
37

Proof. The logic of a census lower bound is “all known instances satisfy the lower bound”.
If the set of instances is empty, this proposition holds vacuously but provides no positive
evidence and cannot exclude the possibility that an instance below the bound exists; it
therefore cannot serve as an effective constraint.
A.3
Domain of Counterexamples and Scope of Applicability
A.3.1
The Confirmed Set of Counterexamples
Proposition A.3.1. Joyce orbifold compact G2 manifolds: there exist explicit constructions with b2 = 0 and b3 = 215, violating both constraints b2 ≥9 and b2 + b3 = 98.
[Measured]
Preserved meaning: there are explicitly constructed compact G2 manifolds that simultaneously refute the two core screens, so universal screening fails. Easily misread as:
this example belongs to the singular orbifold case and does not affect the conclusion for
smooth manifolds.
Proposition A.3.2. Twisted connected sum construction: it can generate infinitely many
smooth compact G2 manifolds with b2 = 0, forming an infinite family of counterexamples.
[Measured]
Preserved meaning: there are infinitely many smooth compact G2 manifolds with
b2 = 0, not isolated special cases. Easily misread as: the manifolds produced by twisted
connected sum constructions fail the strict definitions and do not count as valid counterexamples.
Proposition A.3.3. The barely G2 series: there exist infinitely many pairs of compact
G2 manifolds with b2 taking the values 0, 1, 2, 3, 4, 5, covering the entire low range of b2.
[Measured]
Preserved meaning: there are infinitely many instances for every b2 from 0 to 5, so
the lower bound b2 ≥9 flatly contradicts the known constructions. Easily misread as:
barely G2 manifolds are atypical marginal constructions that can be excluded from the
scope of examination.
A.3.2
Restricted Scope of Applicability
Proposition A.3.4. If the scope of examination is restricted strictly to a certain unnamed even-sum subclass, the bound b2 ≥9 may still be retained as a working hypothesis,
but this subclass currently has no known nonempty instances. [Programmatic]
Preserved meaning: the screen can hold at most in an extremely narrow empty class
and has no real predictive power whatsoever. Easily misread as: this subclass has many
instances that have simply not yet been constructed.
Proposition A.3.5. The Jones semigroup argument can possibly have nontrivial screening power only in the Jones subfactor case with n ≥4; at n = 3 it fails completely.
[Proved]
Preserved meaning: the starting point of applicability of the semigroup method is
n ≥4, and it cannot be used for generation screening of three fermion generations.
Easily misread as: n = 3 is merely a computational error, and once the parameters are
corrected the semigroup can still complete the screening.
38

Proposition A.3.6. [Proved] Census no-go proposition: every route that derives the
(21, 77) solution via the empirical lower bound b2 ≥9 is invalid, and the selection of the
three-generation solution must come from another source of constraints. (conditionally
proved; the premises are the census readings of Propositions A.3.1 and A.3.2; the logical
transmission itself belongs to the proved layer of propositions)
Preserved meaning: the universal lower bound b2 ≥9 has been falsified, and all
uniqueness derivations based on it fail. Easily misread as: the derivation route can be
rescued by narrowing the scope of examination, with the conclusion essentially unchanged.
Appendix B. Machine-Check Protocol, Algorithm Description, and the Register of Unrun Checks
This appendix continues from the conclusions of Chapter 10 concerning recomputability and the boundary of uniqueness. It organises the machine-check readings, divisibility
enumerations, semigroup idleness propositions, screening elimination power, and not_run
entries appearing in Chapters 2–Section 6 into a recheckable protocol, algorithm-level descriptions, and a register. This appendix registers only decision paths repeatable under
the frozen rules R1. It does not pass off mathematical self-consistency as external verification, nor does it elevate empirical readings into theorems.
B.1 Protocol for Machine-Decidable Entries
B.1-P1 Protocol of frozen rules and pre-registration form.
Every assertion
bound to the ledger retains the pre-registration form “under frozen rules R, indicator
X will exhibit Y within window W.” A computation that was not actually run is registered as not_run; an experiment not adjudicated by a third party is registered as “not
externally reproduced”; author-reported values are not treated as measured values. This
protocol is a registration norm and produces no physical conclusion. [Programmatic]
Basis: Rulebook R1 was frozen on 5 December 2026 and records only the party who
actually ran the computation.
Content retained: Every reading carries the rule, window, and indicator triple.
Easily misread as: Mathematical self-consistency alone equals passage of external verification.
B.1-P2 Protocol for the literature status of the b2 ≥9 screen.
The first objection
in the external criticism of the K7 framework v3.6 is upheld: the Joyce catalogue contains
compact G2 manifolds with b2 = 0, corresponding to b3 = 215; twisted connected sums
normally give b2 = 0, and the barely G2 series explicitly constructs infinitely many pairs
with b2 = 0 through 5. Consequently, b2 ≥9 cannot serve as a theorem for the entire
class. It can only be demoted to an empirical observation within a specific even-sum class,
and that class has a nearly empty stock of known examples; an empty census provides
no lower bound. This literature reading is evidence, not a theorem. [Measured]
Basis: Theorem 3(i) in Chapter 5 and Record C2.
Content retained: b2 ≥9 serves only as an empirical observation within a specific evensum class.
Easily misread as: b2 ≥9 is a proved lower bound for the entire class of compact G2
manifolds.
39

B.1-P3 Protocol for the reparameterisation verdict.
The second objection in the
external criticism of the K7 framework v3.6 is substantively upheld: the total Bettinumber constraint b2 + b3 = 98 is not a theorem proved by Joyce; its examples yield
odd values such as 215; the source framework explicitly labels the relevant open identity
as a “numerical observation, not a theorem”; no known index theorem generates the
gauge–matter balance equation (r + N)b2 = Nb3, and that equation does not occur in
the cited literature; the Jones semigroup argument computes 4 cos2(π/3) = 1 at n = 3,
the generators contain 1, and the semigroup is trivial.
The derivation is therefore a
reparameterisation rather than an independent construction. This verdict is evidenced
by the literature status and the semigroup reading, not by a theorem. [Measured]
Basis: Theorem 2 in Chapter 4, Theorem 3(ii) in Chapter 5, and Record C3.
Content retained: The equations and constraints in this derivation require independent
theorem support.
Easily misread as: The reparameterised integer target already equals an independent
construction.
B.1-P4 Tiered statement of semigroup idleness.
The admissible-rank semigroup
is generated by nonnegative integer combinations of {4 cos2(π/n) : n ≥3}.
Taking
n = 3 gives 4 cos2(π/3) = 1, so the generating set contains 1 and the semigroup equals all
nonnegative integers. Since 7 = 1+1+1+1+1+1+1, the claim that “7, 11, and 13 are not
representable” is false. Any candidate branch depending on that nonrepresentability fails,
and the subfactor packaging contributes zero to the final screen. [Proved] (semigroup
trivialisation component)
Proof. Every nonnegative integer m can be written as a sum of m copies of 1; the reverse
inclusion is immediate.
Under the preceding trivialisation, the claim that “correcting the semigroup arithmetic
leaves the survivor set unchanged” consists of two layers. First, the semigroup step does
not enter the simultaneous counting equations frozen in Section 8.7 of Chapter 8; it has
no causal channel to the solution set, and this layer is a purely logical statement. Second,
the rank values 7, 11, and 13 that were incorrectly excluded correspond, within the frozen
window, to the three candidate triples (7, 21, 42, 56), (11, 19, 38, 60), and (13, 18, 36, 62);
comparing each with the b2 = 21 screen shows that none satisfies it. The conjunction
of the two layers gives the full content of invariance of the survivor set. This comparison reading has not been externally reproduced. [conditionally proved] (decoupling and
candidate-comparison component)
Basis: Registered Entry 1 in Section 4.5 of Chapter 4 and Proposition 7.5 in Section 7.6
of Chapter 7.
Content retained: The semigroup argument trivialises at n = 3 and has no causal channel
to the solution set.
Easily misread as: After excluding trivial subfactors, the n = 3 generators can still be
used.
B.1-P5 Protocol for registering screening elimination power.
Under frozen rules
R1, the input is the fifty groups of C1, the indicator X is the number of groups satisfying
b2 ≥9, and the reading is 48. This screen eliminates only two groups, far too few to
compress the candidates to a unique one, and its literature basis does not hold. This
reading is evidence, not a theorem. [Measured]
40

Basis: Record C2.
Content retained: The elimination power of b2 ≥9 is limited.
Easily misread as: b2 ≥9 compresses the candidates to a unique one.
B.1-P6 Protocol for unexecuted and non-executable entries.
The singularity
types and the η-invariant integrality constraints of C4 appear in the main text only
as names and conclusions, with no formulas; their status is not_run.
The modulistabilisation minimality principle of C5 has no functional, no domain, and no existence
of a minimiser; its status is not_run. Entries with status not_run may not be cited by
downstream arguments as elimination criteria. [Programmatic]
Basis: Records C4 and C5.
Content retained: Non-executable entries are registered but do not eliminate.
Easily misread as: An unrun entry has already produced a screening effect.
B.1-P7 Protocol for equal-weight disclosure of the three assets.
The semigroup
idleness proposition, the census no-go result, and the register of premise statuses are disclosed with the same result and the same weight. Assumptions, observations, and theorems are explicitly tiered by three family labels. Any formulation that writes a numerical
observation as a proved theorem does not enter the decidable chain. [Programmatic]
Basis: The boundaries of Chapters 7 and Section 9.
Content retained: Conclusion strength is bound to premise strength.
Easily misread as: The final quadruple can stand independently of the status of its
premises.
B.2 Algorithm-Level Descriptions and Input Encoding
B.2-A1 Divisibility-enumeration algorithm.
The inputs are positive integers r, N,
and S, with b2 + b3 = S. Substituting b3 = S −b2 into (r + N)b2 = Nb3 gives
(r + 2N)b2 = NS.
A positive integer solution exists if and only if r + 2N divides NS and
0 <
NS
r + 2N < S;
in that case the solution is unique, namely b2 = NS/(r+2N). The algorithm enumerates
pairs (r, N) in lexicographic order, performs one divisibility test for each integer pair, and
computes b2 directly; it does not loop over candidate values of b2. Degenerate solutions
with b2 = 0 are rejected. The algorithm is guaranteed by algebraic equivalence. [Proved]
Proof. Integrality is divisibility, positivity is the inequality, and substitution with elimination is reversible. The conditions that r + 2N divides NS and that the positivity
inequality holds are indispensable, as is the rejection region b2 = 0.
Content retained: For given (r, N, S), b2 is uniquely determined by divisibility.
Easily misread as: Enumeration itself can select unique values of r and N.
41

B.2-A2 Input encoding and rejection region.
The input is encoded as a lexicographic string of integer pairs (r, N), with the ranges r, N ∈[1, 30] and S = 98; the
output is a counting table of candidate quadruples (r, N, b2, b3). The rejection region
contains the degenerate solutions with b2 = 0 and inputs that change the range to [1, 73],
because the count changes.
This protocol defines only the repeatable input domain.
[Programmatic]
Basis: Record C1 and Corollary P1.
Content retained: The count depends on the published range and rejection region.
Easily misread as: Counts outside the interval can still be extrapolated.
B.2-A3 Finite-window counting reading.
Under frozen rules R1, the window W is
[1, 30]2 with S = 98; the indicator X is the number of candidate solutions and the reading
is 50.
For r = 8, three groups occur: (8, 3, 21, 77), (8, 10, 35, 63), and (8, 24, 42, 56).
This reading is the finite-window count of ledger C1 and is evidence, not a theorem.
[Measured]
Basis: Record C1 and the completeness of the divisibility test.
Content retained: Fixing r = 8 still leaves three solution groups.
Easily misread as: r = 8 already yields a unique solution.
B.2-A4 Semigroup-representability decision algorithm.
The generating set is
taken to be the nonnegative integer combinations of {4 cos2(π/n) : n ≥3}. If the set
contains 1, then every nonnegative integer m can be represented as a sum of m copies of
1. The decision for 7 outputs “representable”, since 7 = 7 × 1. Inputs that mistakenly
compute 4 cos2(π/3) as 4 are rejected, because they omit the value of the cosine. This
algorithm is a constant-time decision. [Proved]
Proof. At n = 3, 4 cos2(π/3) = 4 × (1/2)2 = 1.
Content retained: The semigroup decision is trivial when the generating set contains 1.
Easily misread as: 7 requires a nontrivial combination of generators to be representable.
B.2-A5 Literature-counterexample retrieval algorithm.
Under frozen rules R1,
the window W is twelve months and the indicator X is “there exists a compact G2
manifold with b2 < 9”; the reading is existence. The criterion is the explicit example
with b2 = 0 and b3 = 215 in the Joyce catalogue, the b2 = 0 constructions from twisted
connected sums, and the infinitely many barely G2 pairs with b2 = 0 through 5. Inputs
that count only a single construction family are rejected, because they yield the one-sided
reading “nonexistence.” This reading is evidence, not a theorem. [Measured]
Basis: Theorem 3(i) in Chapter 5 and Corollary P2.
Content retained: Compact G2 manifolds with b2 < 9 exist.
Easily misread as: Nonexistence within a single construction family equals nonexistence
in the entire class.
B.2-A6 Reparameterisation-identification algorithm.
For a given system of equations, perform three checks: whether the gauge–matter balance equation (r+N)b2 = Nb3
has a known index theorem that generates it; whether the total Betti-number constraint
b2 + b3 = 98 is proved by the cited literature; and whether the semigroup is trivial at
42

n = 3. The output flags are: the gauge–matter balance equation has no known indextheorem generator; b2 + b3 = 98 is a numerical observation rather than a theorem; and
the semigroup is trivial. When all three hold, the verdict is “reparameterisation rather
than independent construction.” This verdict is evidenced by the literature status, not
by a theorem. [Measured]
Basis: Chapter 7 and the second objection in the K7 framework v3.6.
Content retained: The three checks separate independent construction from reparameterisation.
Easily misread as: An equation with integer solutions automatically constitutes an independent construction.
B.3 Register of Unrun Entries and Cost Upper Bounds
B.3-R1 Registration of singularity types and η-invariant integrality constraints.
Status: not_run. Reason: the main text gives no formula for this constraint,
only its name and conclusion, and there is no executable criterion. This entry may not
enter the elimination chain. [Programmatic]
Basis: Record C4.
Content retained: A constraint without an executable formula is registered but not adjudicated.
Easily misread as: The name itself constitutes a screen.
B.3-R2 Registration of the moduli-stabilisation minimality principle.
Status:
not_run. Reason: no functional, domain, or existence of a minimiser is given. This entry
is rhetorical rather than a criterion. [Programmatic]
Basis: Record C5.
Content retained: A principle without existence of a minimiser does not produce uniqueness.
Easily misread as: The minimality principle already excludes the remaining candidates.
B.3-R3 Registration of external reproduction.
Status: not_run or “not externally
reproduced.” This appendix asserts no third-party adjudication, external verification, or
measured value.
The readings in ledgers C1 through C6 are used only as evidence.
[Programmatic]
Basis: Rule R1 and the declaration in Chapter 2.
Content retained: External-reproduction status is separate from internal readings.
Easily misread as: Internal counting equals external verification.
B.3-R4 Registration of cost upper bounds.
The C1 count performs at most O(302)
divisibility tests on [1, 30]2. The variant-probing cost upper bound of C6 is the sum of five
variant enumerations and remains polynomial-time. Semigroup-representability testing
is constant-time. Because C4 and C5 have no executable criteria, their cost upper bounds
are undefined and remain not_run. The retrieval window for literature counterexamples
is registered as twelve months, and the retrieval result is not written as a census of the
entire class. [Programmatic]
Basis: Records C1, C4, C5, and C6 and Corollaries P1 and P2.
Content retained: The costs of decidable entries can be estimated.
Easily misread as: Unrun entries also have comparable costs.
43

Statement of risks and limitations.
The portion of this appendix established with
certainty is limited to the finite-window counts, algebraic equivalences of divisibility, trivialisation of the semigroup at n = 3, and not_run registrations carrying the labels stated
above. The claims b2 ≥9 and b2 + b3 = 98 can be treated only as empirical observations
or as an open identity. The reparameterisation verdict depends on the literature status
and does not constitute a proof of independent construction. If uniqueness is to hold,
an additional criterion must be supplied that is executable, independently testable, and
takes a unique minimum on the survivor set; that criterion is not currently contained in
this register.
Appendix C. Index of the External Ledger and the
Falsification List
This appendix follows the conclusion of Chapter 10 and the external-criticism comparison
in Chapter 7. It systematically organises a unified index of all externally checkable assertions involved in the full derivation chain, together with the adjudicating subject and
the pre-fixed failure criterion for each assertion, and it also accounts for the argumentative opportunity cost corresponding to invalid screening. It serves as the standardised
verification entry point to the external ledger; every entry is bound to the pre-registered
frozen rules and status labels, and no new assumption not disclosed in the main text is
introduced.
C.1
Index of External Assertions
This subsection collects all externally checkable assertions involved in the full derivation
chain, ordered under three classes: topological constraints, field-theory correspondences,
and arithmetic screening. Each assertion is annotated with a status label and an alignment note.
Entry C.1.1 states that the second Betti number of a compact G2 manifold satisfies
the global lower bound b2 ≥9. [Measured] This is evidence, not a theorem: the bound
holds only in finite samples from particular even-sum constructor subclasses, and both the
Joyce catalogue and the twisted connected sum construction contain counterexamples.
Preserved meaning: a finite-sample observation within a particular constructor subclass
does not have theorem-level force for the whole class. Easily misread as: a universal
theorem that all compact G2 manifolds satisfy b2 ≥9.
Entry C.1.2 states that compact G2 manifolds satisfy the total-Betti-number identity
b2 + b3 = 98. [Measured] This is evidence, not a theorem: the identity is a numerical
observation within a particular sample set, and explicit Joyce examples contain odd-value
counterexamples such as b2 + b3 = 215. Preserved meaning: a numerical coincidence
occurring in finitely many constructor samples does not constitute a proved identity.
Easily misread as: a universal topological identity for compact G2 manifolds derived
from the index theorem.
Entry C.1.3 states that the gauge–matter balance equation (r + N)b2 = Nb3 can
be generated by the index theorem, and that the public literature contains a formal
derivation of this equation.
[Programmatic] Preserved meaning: the equation is a
conjecture to be proved, has not entered the set of proved conclusions, and cannot be
used as a derivation premise. Easily misread as: a field-theory–topology correspondence
44

theorem already strictly proved in the literature.
Entry C.1.4 states that the Jones semigroup has generators not containing 1 at n = 3,
that 7, 11, and 13 are unrepresentable numbers, and that these can serve as arithmetic
screening constraints on the solution family. [Programmatic] Preserved meaning: after
correcting the semigroup arithmetic, this screening fails completely and has no constraint
force. Easily misread as: an effective arithmetic screening condition capable of excluding
candidate solutions.
C.2
Adjudicating Subject and Failure Criteria
This subsection specifies the adjudicating subject and the pre-fixed failure criterion for
each assertion.
All criteria were registered before verification and do not adjust the
domain boundary or the constraint conditions when counterexamples appear.
Entry C.2.1 states that the adjudicating subject for the global lower-bound assertion
on b2 is the totality of explicitly constructed compact G2 manifolds, covering the three
mainstream construction families: Joyce manifolds, twisted connected sums, and the
barely G2 series. [Programmatic] Preserved meaning: the adjudication range covers
all published explicit constructions of compact G2 manifolds, not only a single subclass.
Easily misread as: a local lower-bound adjudication directed only at one construction
class.
Entry C.2.2 states that the failure criterion for the global lower-bound assertion on
b2 is the existence of at least one explicit compact G2 manifold with b2 < 9; the criterion
is pre-fixed and does not adjust the threshold as the sample expands. [Proved] The
logical validity of the criterion is strictly guaranteed by the falsification rule for universal
propositions. Preserved meaning: a universal lower-bound proposition is falsified by a
single counterexample and does not require exhaustion of all objects. Easily misread as:
a strong requirement that a census of all possible constructions is needed to negate the
bound.
Entry C.2.3 states that the adjudicating subject for the total-Betti-number identity
is the census set of topological invariants of all compact G2 manifolds, with the sample
range kept identical to that of the b2 lower-bound assertion. [Measured] This is evidence, not a theorem: the census window is limited to published explicit construction
samples. Preserved meaning: the universality of the identity must hold over the range
of all compact G2 manifolds; satisfaction within a single subclass does not constitute
proof. Easily misread as: an empirical regularity that need only hold within a particular
construction family.
Entry C.2.4 states that the failure criterion for the total-Betti-number identity is the
existence of any compact G2 manifold such that b2 + b3̸ = 98; the universality assertion
fails as soon as the first counterexample appears.
[Proved] Preserved meaning: the
falsification of a universal identity requires only one counterexample, not a statistical
majority of counterexamples. Easily misread as: a statistical criterion requiring that
most samples fail before the identity can be negated.
Entry C.2.5 states that the adjudicating subject for the Jones-semigroup screening is
the set of representable numbers of the Jones semigroup at the corresponding parameters, uniquely determined by the arithmetic properties of the generators. [Proved] The
properties of the representable set of a semigroup can be verified by direct computation
from the generators. Preserved meaning: representability of the semigroup is strictly
determined by the generators, and the computation fixes the screening force uniquely.
45

Easily misread as: semigroup parameters can be adjusted after the fact to fit the target
solution set.
Entry C.2.6 states that the failure criterion for the Jones-semigroup screening is that
the generators contain 1; in this case the semigroup covers all positive integers and has
no exclusion power. [Proved] Preserved meaning: an additive semigroup containing 1
generates all positive integers, so the screening constraint is completely inert. Easily
misread as: partial screening force can still be retained by adding further conditions.
C.3
Zero Backfill and Opportunity Cost
This subsection accounts for the loss of argumentative weight corresponding to assertions
that have failed. It specifies that all screening constraints that have lost force must not
be backfilled into valid conclusions by covertly shrinking the domain of discourse or by
adding undeclared conditions, and that their corresponding argumentative contributions
must be zeroed in full.
Entry C.3.1 states that after the failure of the b2 ≥9 screening, every argumentative
chain that depends on this lower bound to derive uniqueness of the (21, 77) solution
family loses its topological constraint support, and universality cannot be recovered by
restricting to a constructor subclass. [conditionally proved] The premise is the literaturecensus reading in Section 5.2 of Chapter 5 and in C.1.1; the logical transmission itself
belongs to the proved proposition layer. Preserved meaning: this screening can no longer
provide any topological-level constraint support for uniqueness of the solution family.
Easily misread as: a local conclusion according to which screening force can be recovered
merely by narrowing to a particular subclass.
Entry C.3.2 states that after the failure of the Jones-semigroup screening, the contribution of the subfactor packaging to counting the solution family is zero, and the
final surviving set is identical to the candidate set before this screening was imposed.
[conditionally proved] The basis is the proved part of semigroup trivialisation and the
candidate-comparison readings in Section 4.5 of Chapter 4 and Section 7.6 of Chapter 7.
Preserved meaning: the semigroup argument produced no actual screening effect on the
solution set and is an inert proposition. Easily misread as: a nontrivial argumentative
step that supplied an independent arithmetic constraint.
Entry C.3.3 states that after all three core screen—the b2 lower bound, the totalBetti-number identity, and the semigroup screening—have failed, the currently disclosed
premise system cannot generate an endogenous uniqueness conclusion, and the selection of a solution family must introduce additional constraints from outside the system.
[Programmatic] This is a logical inference from currently known constraints and does
not exhaust all possible hidden constraints. Preserved meaning: within the full range of
currently disclosed premises, uniqueness is not provable. Easily misread as: the absolute
conclusion that the existence of three fermion generations cannot be derived from any
algebraic structure.
Entry C.3.4 states that the opportunity cost corresponding to invalid argumentation
appears as follows: the three-generation solution family, originally taken to be a necessary
result, degrades to one candidate solution among others, and the argumentative strength
falls from the necessity tier to the possibility tier. [Measured] This is evidence, not a
theorem; the strength downgrade is computed from the currently verified range of constraint failure. Preserved meaning: argumentative strength is downgraded synchronously
with premise failure, and the confidence of the conclusion is strictly bound to the relia46

bility of the premises. Easily misread as: the conclusion itself has been falsified and the
three-generation solution family no longer has research value.
Appendix D. Correspondence of Symbols, Dimensions, and Categories
This appendix continues the conclusion framework of Chapter 10, consolidates the core
topological, algebraic, and physical notation used throughout the volume, completes the
classification check of dimensional properties, and establishes correspondences among
the three core categories and the argument modules of individual chapters. It provides
a baseline reference for the machine check of consistency in the external ledger, clarifies
the applicable boundaries of all symbols and categories, and prevents definition drift and
category mismatch in cross-chapter restatement.
D.1 Core Notation Table
This section collects the core topological, algebraic, and physical notation appearing
throughout the volume. All definitions are identical to those in the main chapters, and
no symbol entries absent from the pre-registration have been added.
Definition D.0.1 (b2 and b3). [Proved] The second and third Betti numbers of a compact
G2 manifold, taking nonnegative integer values and equal respectively to the ranks of the
manifold’s two-dimensional and three-dimensional real homology groups.
Status: proved.
Preserved meaning: integer values of a pure topological invariant determined by the
homology structure of the manifold.
Easily misread as: necessary topological parameters satisfying a fixed summation constraint.
Definition D.0.2 (N). [Proved] The number of fermion generations, taking positive
integer values within the framework of the Standard Model of particle physics, with the
value 3 in the current experimental observation window.
Status: measured.
Preserved meaning:
a quantified value of the number of generations observed in
particle-physics experiments, hence evidence rather than a theorem.
Easily misread as: a natural number uniquely derivable from a purely topological theorem.
Definition D.0.3 (r). [Proved] The rank of the gauge group, corresponding to the
dimension of a Cartan subalgebra of the given gauge Lie algebra, with nonnegative integer
values.
Status: proved.
Preserved meaning: an integer dimension parameter intrinsic to the Lie-algebra structure.
Easily misread as: a topological invariant that can be placed in direct identity with a
Betti number.
Definition D.0.4 (not_run). [Proved] A process-status marker of the external ledger,
used to identify a computation, verification, or observation that was not completed in an
independent third-party environment.
47

Status: programmatic.
Preserved meaning: a registered process-status marker for which external replication
remains incomplete.
Easily misread as: a qualification marker indicating that the result has already passed
preliminary verification.
D.2 Dimension Check Table
This section classifies the dimensional properties of the mathematical and physical objects
used throughout the volume, clarifies the mathematical character and physical boundaries
of each quantity, and excludes invalid derivation paths caused by dimensional mismatch.
Proposition D.0.5. [Proved] The Betti numbers b2 and b3 are dimensionless topological integers. Their values are determined solely by the global homology structure of the
manifold and are unrelated either to the choice of metric on the manifold or to physical
coupling constants.
Status: proved.
Preserved meaning: the purely topological and dimensionless character of the ranks of
homology groups.
Easily misread as: physical observables carrying dimensions of length or energy.
Proposition D.0.6. [Proved] The relation b2+b3 = 98 is a numerical observation under
a finite sample of manifolds and does not have the status of a theorem. Its dimensional
property is the same as that of the Betti numbers: it is dimensionless.
Status: measured.
Preserved meaning: a numerical coincidence observed in a specific sample of manifolds, hence evidence rather than a theorem.
Easily misread as: a proved identity universally satisfied by all compact G2 manifolds.
Proposition D.0.7. [Proved] No known index theorem provides rigorous support for
the relation
(r + N)b2 = Nb3.
It is a programmatic relational formula awaiting proof and does not carry the force of a
proved proposition.
Status: programmatic.
Preserved meaning: a conjectural correspondence not yet rigorously proved.
Easily misread as: a physical–topological identity directly derivable from an index
theorem.
Proposition D.0.8. [Proved] The generators and representable numbers of the Jones
semigroup are dimensionless algebraic objects. Their operation rules obey only the additive
structure of the semigroup and carry no physical dimension.
Status: proved.
Preserved meaning:
the purely number-theoretic character of objects within the
semigroup-algebra framework.
Easily misread as: quantified parameters carrying weights of physical interaction.
D.3 Categories and Cross-Chapter Correspondences
This section establishes correspondences among the three core categories used throughout the volume and the argument modules of individual chapters, clarifies the mapping
48

boundaries and applicability limits of cross-category derivations, and provides the external ledger with a baseline for the machine check of category consistency.
Definition D.0.9 (Topological-manifold category). [Proved] This category covers all
arguments concerning the counting of Betti numbers of compact G2 manifolds and screening constraints in Chapters 3–Section 6. Its objects are compact G2 manifolds and their
homological invariants, and its morphisms are topological operations such as connected
sums and twisted constructions.
Status: proved.
Preserved meaning: the set of objects and operations in the purely mathematical field
of topology.
Easily misread as: an entity category that can be mapped directly to the physical
particle spectrum.
Definition D.0.10 (Semigroup and number-theory category). [Proved] This category
covers the correction and verification content of the Jones semigroup argument in Chapter
4. Its objects are the set of semigroup generators and the set of representable numbers,
and its morphisms are semigroup addition generation and subset-screening operations.
Status: proved.
Preserved meaning: the number-theoretic problem domain of representability under
semigroup-algebra structures.
Easily misread as: a complete system capable of independently providing quantitative
constraints on the physical number of generations.
Definition D.0.11 (Particle-physics phenomenological category). [Proved] This category covers the testable corollaries in Chapter 8 and the conclusions concerning the
number of Standard Model fermion generations in Chapter 10. Its objects are experimentally observable parameters such as the number of fermion generations and the rank of
the gauge group.
Status: measured.
Preserved meaning: a set of particle-physics parameters supported by experimental
observation, hence evidence rather than a theorem.
Easily misread as: an a priori conclusion fully derivable from purely mathematical
theorems.
Definition D.0.12 (External-ledger and registration category). [Proved] This category
covers the registration of premise statuses in Chapter 2, the comparison with external
criticism in Chapter 7, and the not_run status markers throughout the volume. Its objects
are argument premises, verification statuses, and criticism records, and its morphisms are
status updates, evidence intake, and adjustment of conclusion levels.
Status: programmatic.
Preserved meaning: the registration and evidence-management system for the entire
argumentative process.
Easily misread as: substantive mathematical evidence used to prove the correctness of
conclusions.
Definition D.0.13 (Category-mapping restrictions). [Proved] Cross-category correspondences are heuristic mappings only. They do not constitute strict category equivalences or functorial correspondences. Every cross-category derivation must separately
provide an argument for the reasonableness of its mapping.
49

Status: proved.
Preserved meaning: cross-category derivations must additionally satisfy constraints
requiring the reasonableness of the mapping.
Easily misread as: conclusions in different categories can be transferred or reused
directly and unconditionally.
Appendix E. List of Assumptions, Conditional Boundaries, and Demoted Entries
This appendix follows the conclusions of Chapter 10, systematically organising all premise
assumptions on which the entire derivation chain depends, the applicability boundaries
of each constraint, and the demoted entries verified through external criticism. It serves
the verification of the machine-checked record and the registration of premise status,
clarifies the evidential level and misuse risk of each numbered statement, and safeguards
the traceability and falsifiability of the external ledger.
E.1 Itemised List of Assumptions
E.1.1 Identity hypothesis for the total Betti numbers of compact G2 manifolds.
The assertion that b2 + b3 = 98 holds for all compact G2 manifolds; among the publicly
available constructed samples, only some Joyce-type constructions satisfy this numerical relation, and no general index theorem provides a universal proof of this identity.
[Measured] It is evidence, not a theorem.
Meaning preserved: the equation is a numerical coincidence within a finite family
of constructed samples, and possesses observational consistency only within the specific
construction subclass / Easily misread as: a rigorously proved universal topological theorem of G2 manifolds, usable as a rigid constraint for parameter derivation of an arbitrary
manifold.
E.1.2 Gauge–matter balance equation hypothesis. The assertion that a relation
(r + N) b2 = N b3 links the gauge-group rank, the number of matter algebras, and the
Betti numbers of the manifold; the existing public literature contains no corresponding
index theorem and no rigorous derivation from string compactification supporting this
equation. [Programmatic]
Meaning preserved: this equation is a correspondence relation awaiting proof, used
only as a premise of an exploratory framework / Easily misread as:
an anomalycancellation corollary established in string compactification, usable as a theorem-level
constraint in solution-family screening.
E.1.3 Jones semigroup generation-screening hypothesis. The assertion that the
non-representable generators of the Jones semigroup can correspond to forbidden generation numbers of fermions, and that the arithmetic structure of the subfactor semigroup
can be directly mapped onto the generation-count constraints of particle physics. [Programmatic]
Meaning preserved: this hypothesis establishes a heuristic correspondence between
subfactor theory and particle generation counts, unsupported by any first-principles
physics / Easily misread as: a generation-number origin mechanism verified by quantum field theory, which rigorously derives the necessity of three fermion generations.
E.1.4 Universality hypothesis of the b2 lower bound.
The original derivation
50

treated b2 ≥9 as a universal topological lower bound for all compact G2 manifolds,
used to exclude globally the low-b2 solution families. [Measured] It is evidence, not a
theorem.
Meaning preserved: this lower bound was observed only within finite samples of a
specific even-sum construction subclass, and possesses no universal constraining force for
the whole class / Easily misread as: a theorem-level topological lower bound for compact
G2 manifolds, usable for screening and exclusion across the whole class of solution families.
E.2 Conditional Boundaries and No-Go Ranges
E.2.1 No-go statement for the whole-class screening b2 ≥9. For all compact G2
manifolds, b2 ≥9 does not hold: the Joyce catalogue contains compact G2 manifolds with
b2 = 0, corresponding to b3 = 215; the twisted connected sum construction routinely
yields manifolds with b2 = 0; and the barely G2 series explicitly constructs infinitely
many pairs of manifolds with b2 ranging from 0 to 5. Hence any whole-class uniqueness
derivation based on this lower bound completely fails. [Proved]
Meaning preserved: every solution-family screening route taking b2 ≥9 as a universal
constraint is falsified by counterexamples and cannot yield a whole-class unique solution
/ Easily misread as: all screenings involving the b2 parameter are worthless, and G2manifold topology admits no usable parameter constraint whatsoever.
E.2.2 Trivialisation boundary of the Jones semigroup at n = 3. When n = 3,
the generators of the Jones semigroup include 1, the semigroup structure is trivial, the
conclusion “7, 11, 13 are non-representable” in the original derivation fails to hold, and the
semigroup argument cannot produce a non-trivial forbidden set of generation numbers.
[Proved]
Meaning preserved: in the n = 3 case the Jones semigroup possesses no generationscreening capability and cannot exclude the possibility of larger generation counts /
Easily misread as: all subfactor semigroup arguments are without screening value, and
generation-count constraints cannot be obtained through arithmetic structure at all.
E.2.3 Applicability boundary of the total Betti number identity. b2 + b3 = 98
holds only within a finite sample window of specific Joyce-type constructions, fails for
construction families such as the twisted connected sum and the barely G2 series, admits
numerous counterexample values such as b2 + b3 = 215, and cannot be extrapolated to
all compact G2 manifolds. [Measured] It is evidence, not a theorem.
Meaning preserved: this identity may be used only as an empirical observation within
the corresponding construction subclass, and must not be promoted across subclasses
to the whole class / Easily misread as: a universal topological identity for compact
G2 manifolds, usable for parameter verification and screening of arbitrary construction
schemes.
E.2.4 Semigroup inertia statement. After correcting the arithmetic error of the Jones
semigroup, the rank values 7, 11, 13 that had been wrongly excluded re-enter the allowed
set; the corresponding candidate triples (7, 21, 42, 56), (11, 19, 38, 60), (13, 18, 36, 62) all
fail the parameter-matching condition b2 = 21; the finally surviving solution family is
completely identical to that before the correction; the subfactor semigroup packaging
makes a substantive contribution of zero to the final solution set. [conditionally proved]
(the candidate-comparison reading has not been externally reproduced; the decoupling
structure itself lies at the proved statement layer)
Meaning preserved: the semigroup argument does not change the solution-family
51

screening result and is merely redundant outer packaging, with no independent screening
force / Easily misread as: after the semigroup correction the solution family expands
substantially, and the original three-generation matching solution completely loses its
uniqueness.
E.3 Demoted Entries and Rejection Conditions
E.3.1 Demotion of the b2 ≥9 screening. The original statement at theorem level,
“every compact G2 manifold satisfies b2 ≥9”, is demoted to “an empirical observation
within a specific even-sum construction subclass”; the rejection condition is the appearance of an explicit low-b2 construction outside this subclass, which is currently satisfied
by the Joyce catalogue, the twisted connected sums, and the barely G2 series. [Proved]
Meaning preserved: this screening possesses only limited referential value within a
narrow construction subclass and has lost its whole-class constraining force / Easily
misread as: this screening needs only minor correction to recover theorem status, and the
counterexamples do not affect the core derivation conclusions.
E.3.2 Demotion of the total Betti number constraint. The original statement
“b2 + b3 = 98 is a universal theorem for G2 manifolds” is demoted to “a numerical
observation within a finite family of constructed samples”; the rejection condition is the
existence of an index theorem proving its universality; currently there is no corresponding
proof, and there are numerous counterexample values. [Measured] It is evidence, not a
theorem.
Meaning preserved: this constraint is a statistical coincidence among known samples,
and possesses no theorem-level rigid constraining force / Easily misread as: an industry
consensus that, though lacking rigorous proof, may be assumed to hold, whose use in
derivations does not impair the reliability of the conclusions.
E.3.3 Demotion of the semigroup generation-count argument.
The original
statement “the Jones semigroup can exclude generation numbers such as 7, 11, 13” is
demoted to “an invalid inference caused by an arithmetic calculation error”; the rejection
condition is that after correcting the semigroup generators one still obtains a non-trivial
forbidden set; currently, after the correction, the semigroup structure is trivial and there
is no effective forbidden set of generation numbers. [Proved]
Meaning preserved: the original semigroup screening conclusion contained an arithmetic error, and after correction it possesses no generation-screening capability / Easily
misread as: the semigroup argument has only erroneous details, its core screening logic
still holds, and it can be reused after adjusting the parameters.
E.3.4 Demotion of the uniqueness conclusion. The original statement “the system
uniquely derives three fermion generations” is demoted to “a special-solution match under
the full set of strong hypotheses”; the rejection condition is that after removing any one
core hypothesis the solution family remains unique; currently, after removing the b2 lower
bound or the total Betti number identity, the solution families are in both cases nonunique. [Programmatic]
Meaning preserved: the three-generation solution holds only under the full set of
strong hypotheses, and possesses neither arithmetic necessity nor whole-class uniqueness /
Easily misread as: after correction the arithmetic uniqueness of three fermion generations
can still be proved, and the core conclusion is unaffected by external criticism.
52

Appendix F. Residual Risks and Quantitative Acceptance
This appendix follows from the conclusion of Chapter 10 and the comparison of external
criticisms in Chapter 7, systematically cataloguing the residual risk entries that remain
after the derivation of the whole chapter has been verified under the K7 framework, establishing tiered quantitative acceptance criteria, and clarifying the assetisation priorities
and applicable boundaries of each surviving conclusion, to be registered and retained as
a verification attachment of the external ledger.
F.1 Residual Entries
F.1.1 Boundary Residual of the Semigroup Inertia Proposition
After correcting the arithmetic error of the Jones semigroup, confirming that at n = 3
the value 4 cos2(π/3) = 1 causes the generators to contain 1 and the semigroup to be
trivial, the rank values 7, 11, 13 that had been incorrectly excluded correspond to three
candidate groups—(7, 21, 42, 56), (11, 19, 38, 60), (13, 18, 36, 62)—none of which can pass
the screening constraint b2 = 21. The surviving set is identical to that before the correction, and the subfactor wrapping contributes zero to the final solution set. [Conditionally
proved] (the candidate comparison reading has not been externally reproduced).
Preserved meaning: after the semigroup argument fails, the size of the solution set
did not expand, and the surviving set after the original screening was not breached by
new candidates. Easily misread as: the semigroup argument itself remains valid, or the
subfactor structure can independently yield the three-generation fermion constraint.
F.1.2 Census No-go Residual of the b2 Lower Bound
The Joyce catalogue of compact G2 manifolds, the twisted connected sum construction,
and the barely G2 series all contain explicit examples with b2 = 0 to 5; there is no wholeclass theorem supporting b2 ≥9, and any route deriving the (21, 77) solution via this
lower bound fails. [Measured] is evidence, not a theorem.
Preserved meaning: b2 ≥9 cannot be used as a universal constraint, and all uniqueness
derivations depending on this condition fail. Easily misread as: the (21, 77) solution itself
has been falsified, or there exists no physical mechanism that can constrain b2.
F.1.3 Premise Residual of the Gauge–Matter Balance Equation
The gauge–matter balance equation (r + N) b2 = N b3 is supported by no known index
theorem, and a census of the published literature found no record of an independent
derivation; it is currently registered only as an empirical numerical observation in the
premise status register and does not have theorem status. [Measured] is evidence, not a
theorem.
Preserved meaning: this equality cannot be used as a theorem, and all derivations
depending on it are demoted to hypothetical arguments. Easily misread as: the equality
has been rigorously falsified, or there is no similar relation that could hold in any physical
scenario.
53

F.1.4 Status Residual of the Total Betti Number Identity
b2 + b3 = 98 is an open numerical observation; the source framework explicitly marks it
as a non-theorem, the Joyce construction contains counterexamples such as b2 +b3 = 215,
and it has no whole-class binding force. [Measured] is evidence, not a theorem.
Preserved meaning: the total Betti number sum 98 is not a universal theorem and
holds only as a corresponding observed value within a specific subclass of constructions.
Easily misread as: all compact G2 manifolds satisfy this sum, or the identity can serve
as a universal screening condition.
F.2 Quantitative Acceptance Criteria
F.2.1 Theorem-level Acceptance Threshold
Any derivation claiming to yield the three-generation fermion counting must satisfy the
requirement that all constraints are supported by an index theorem or a classification
theorem, with no premise relying solely on numerical observation; the counterexample
census window must cover all known compact G2 manifold construction families, with no
counterexample omitted. [Programmatic]
Preserved meaning: only conclusions reaching this threshold may obtain theorem-level
confidence, and the current system does not satisfy this condition. Easily misread as: the
current derivation is already close to this threshold, or a small number of numerical
observations does not affect theorem status.
F.2.2 Measured-level Acceptance Threshold
Numerical verification of solution set stability must, under the fixed frozen rules R, traverse all Betti number combinations of known manifold constructions in the interval
b2 ∈[0, 30] and output the size and composition of the surviving solution set; traversals
that have not been executed are uniformly registered as not_run. [Measured] is evidence,
not a theorem.
Preserved meaning: numerical verification is valid only within the specified window
and under the specified rules; the result is evidence rather than a theorem, and items not
yet run must not be prejudged. Easily misread as: computations not yet run necessarily
support the current conclusion, or numerical verification can replace a theorem proof.
F.2.3 Programmatic-level Acceptance Threshold
All conjectural corollaries must pre-register their falsification conditions, specifying the
observations or computations whose failure would refute the prediction; programmatic
statements without a registered falsification path may not enter the downstream argument
chain. [Programmatic]
Preserved meaning: programmatic statements exist only as research directions and
acquire scientific meaning only when bound to testable criteria. Easily misread as: programmatic statements possess preliminary probative force, or may be used provisionally
as derivation premises.
54

F.3 Priorities and Assetisation Destinations
F.3.1 High-priority Surviving Assets
The census no-go conclusion and the premise status register are high-priority surviving
assets: the former vetoes a class of erroneous derivation routes, the latter establishes
the premise transparency norm, and neither depends on the correctness of the original
derivation; both can be migrated independently to other research frameworks. [Proved]
Preserved meaning: the two assets possess independent methodological value and are
unaffected by the failure of the original derivation. Easily misread as: the core conclusion
of the original derivation still holds and only its formulation needs adjustment.
F.3.2 Medium-priority Surviving Assets
The semigroup inertia proposition is a medium-priority surviving asset; its value lies only
in proving that the subfactor semigroup tool cannot expand the solution set. It does not
constitute positive support for three-generation counting and may be used only as an
exclusionary argument. [Proved]
Preserved meaning: after the semigroup correction no new solutions were produced,
which shows only that the tool yields no gain and cannot conversely prove the original
conclusion correct. Easily misread as: the corrected semigroup argument can still support
three-generation uniqueness.
F.3.3 Low-priority Assets Pending Verification
The (21, 77) solution itself is a low-priority asset pending verification; its existence relies
only on an arithmetic match of a specific Betti number combination, with no derivation
of physical necessity to support it, and its confidence can be upgraded only after new
constraint theorems or construction results appear. [Programmatic]
Preserved meaning: this solution is merely an arithmetic-level candidate and has
received no support of physical or mathematical necessity. Easily misread as: the solution
has been proved to correspond to a real physical structure, or possesses uniqueness.
Appendix G. Index of Source Uses and Series CrossReference
Chapter 10 has condensed the verification conclusions into three shallow points: counting,
screening, and the semigroup. This appendix only indexes the use of sources and gives
a cross-reference to the series. It introduces no new reading and promotes no empirical
observation to theorem status; its verification use is to make the source, the status, and
the non-extrapolation boundary of every premise checkable within one and the same
ledger.
Source Use Index
Registered entry G.1.1 (Use of Jones 1983). Under frozen rule R1, Jones 1983
is used only to license the discrete-spectrum source of the indices of the allowed-rank
semigroup. Taking n = 3 gives 4 cos2(π/3) = 1; hence the generator set contains 1, the
semigroup is all nonnegative integers, 7 = 7×1, and 11 and 13 can likewise be represented
55

as sums of copies of 1. The statement “7, 11, and 13 cannot be represented as nonnegative
combinations of the generators” is false. This reading is public benchmark evidence, not
a theorem. [Measured]
Preserved meaning: the source preserves the discrete-spectrum source of the indices
and the reading at n = 3; easily misread as: the source proves a nontrivial semigroup
restriction or a three-generation selection.
Registered entry G.1.2 (Use of Joyce 2000 and Joyce 1996). Under frozen rule
R1, the Joyce catalogue is used only as census counterexamples for compact G2 manifolds:
it contains compact G2 manifolds with b2 = 0, including the class with b3 = 215; therefore
b2 ≥9 cannot serve as a whole-class theorem. This reading is census evidence from the
literature, not a theorem. [Measured]
Preserved meaning: the source preserves the class of counterexamples with b2 = 0
and b3 = 215; easily misread as: the source proves b2 + b3 = 98 or b2 ≥9.
Registered entry G.1.3 (Use of Kovalev 2003 and Corti–Haskins–Nordström–
Pacini 2015). Under frozen rule R1, twisted connected sums and barely G2 constructions
are used only to supply infinitely many pairs with b2 = 0 through 5 and to give odd sums;
thus b2+b3 = 98 is not a published theorem but an expectation for a specific target value.
This reading is public construction evidence, not a theorem. [Measured]
Preserved meaning: the source preserves the constructions with b2 = 0 through 5
and the odd-sum reading; easily misread as: the source proves the total Betti number
constraint b2 + b3 = 98.
Registered entry G.1.4 (Use of Atiyah–Witten 2002 and Acharya–Gukov
2004).
Under frozen rule R1, these two sources are used only for the M-theory/G2
singularity background; they do not generate the gauge–matter balance equation
(r + N)b2 = Nb3.
(10.1)
This equation does not occur in the cited literature. This entry is bibliographic-index
evidence, not a theorem. [Measured]
Preserved meaning: the source preserves the M-theory/G2 singularity background;
easily misread as: the source generates the gauge–matter balance equation or supplies
the index theorem.
Registered entry G.1.5 (Use of Etingof et al. 2015 and Goodman et al. 1989).
Under frozen rule R1, these two sources are used only for the tensor-category and subfactor background; they do not provide an executable formula for screening singularity
types and the integrality of the eta invariant. The status of C4 is not_run. This entry is
status-registration evidence, not a theorem. [Measured]
Preserved meaning: the source preserves the categorical and subfactor background;
easily misread as: the source gives an integrality criterion for the eta invariant or an
executable screening procedure.
Registered entry G.1.6 (Premise status register). Under frozen rule R1, every
premise carries a source and a status label and is disclosed with the same weight as the
result: b2 ≥9 is demoted from a whole-class theorem to an empirical observation within a
specific even-sum class; b2+b3 = 98 is demoted from a theorem to a numerical observation
and an open identity; the gauge–matter balance equation is demoted from a proved
equation to an equation awaiting a generated index theorem; the semigroup argument is
demoted from a nontrivial structure to a trivial semigroup; C4 and C5 are registered as
not_run. This entry is protocol registration, not a theorem. [Programmatic]
Preserved meaning: the register preserves same-weight disclosure of premises and
56

results; easily misread as: the register itself supplies a uniqueness proof or an alternative
construction.
Registered entry G.1.7 (Item-by-item correspondence between the K7 selfaudit reading and the recheck in this paper). Attribution must be stated first: the
main text of K7 framework v3.6 contains no item-by-item accusation against this paper.
Its §10.1 records “a screening constraint b2 ≥9 used there is refuted by the census”; its
§10.2 labels b2 + b3 = 98 as “numerical observation, not a theorem”; and its §9 records
the absence of (21, 77) from the Joyce catalogue as “documentary observation, not an
obstruction”. The following two items are the corresponding results of this paper’s independent recheck against verdicts of the same kind; they are not attributed as responses
to accusations by K7. Reading (i), “the screening constraint b2 ≥9 is refuted by the
literature census”, holds in the same direction: the Joyce catalogue contains compact G2
manifolds with b2 = 0, corresponding to b3 = 215; twisted connected sums normally give
b2 = 0; and the barely G2 series explicitly constructs infinitely many pairs with b2 = 0
through 5. Any statement treating b2 ≥9 as a whole-class theorem is invalid and can
only serve as an empirical observation within a specific even-sum class; moreover, the
known examples within that class are nearly empty, and an empty census gives no lower
bound. Reading (ii), “this derivation is a reparameterisation rather than an independent
construction”, is substantially in the same direction: b2 +b3 = 98 is not a theorem proved
by Joyce; its examples give odd numerical values such as 215; and the identity is an open
identity explicitly labelled by the source framework as a numerical observation, not a theorem. The gauge–matter balance equation 10.1 has no known index theorem generating
it, and the equation does not occur in the cited literature. The Jones semigroup at n = 3
gives 4 cos2(π/3) = 1, the generators contain 1, the semigroup is trivial, and “7, 11, and
13 are not representable” is false. This entry mixes arithmetically proved components
with source-reading components and is graded with its premises under the third clause
of Section 9.2. [conditionally proved]
Preserved meaning: the technical content of both accusations holds and is explicitly
demoted; easily misread as: admitting the accusations amounts to admitting that the
quadruple is meaningless or to giving an alternative construction.
Cross-Reference to the Series
Cross-reference G.2.1 (Chapter 2:
External Ledger and Machine-Checked
Record). Chapter 2 gives C1 with fifty groups, C2 with forty-eight groups satisfying
b2 ≥9, C3 with semigroup reading 1, C6 as the source-variant probe for “seventy-three”
(the variant counts under every natural definition domain are not seventy-three, and the
explanation remains open), and C4 and C5 as not_run. These are finite-window readings
and run-status evidence, not a theorem. [Measured]
Preserved meaning: the chapter preserves the pre-registered form of the counting
and run status; easily misread as: the chapter has completed external verification or a
uniqueness proof.
Cross-reference G.2.2 (Chapter 3, Theorem 1: Counting the Solution Family
and the True Source of “Uniqueness”). Theorem 1 gives the existence condition
and the count of the solution family.
In the range r, N ∈[1, 30] with S = 98, the
number of solutions is fifty; and when r = 8 there remain the three groups (8, 3, 21, 77),
(8, 10, 35, 63), and (8, 24, 42, 56). Hence “r = 8 implies uniqueness” does not hold, and
uniqueness requires further fixing N = 3. This entry has a complete proof chain in the
57

main text. [Proved]
Preserved meaning: the theorem preserves the fact that the count is a function of
(r, N); easily misread as: the theorem derives N = 3 from the algebraic structure.
Cross-reference G.2.3 (Chapter 4, Theorem 2: The Arithmetic Error in the
Semigroup Argument). Theorem 2 states that the allowed-rank semigroup equals all
nonnegative integers. The proof takes n = 3, obtains 4 cos2(π/3) = 1, observes that the
generators contain 1, and notes that every nonnegative integer can be written as a sum
of copies of 1, with 7 = 7 × 1. This entry has a complete proof chain in the main text.
[Proved]
Preserved meaning: the theorem preserves the elementary fact that the semigroup is
trivial; easily misread as: the theorem retains the original generator set after excluding
the trivial subfactor.
Cross-reference G.2.4 (Chapter 5, Theorem 3: Tiered Evidential Force Judgement for the Three Screenings). Theorem 3 states that the three screenings belong
respectively to measured-layer falsification, numerical observation, and an undecidable
statement; jointly they do not constitute an executable rigidity elimination chain. This
entry depends on the census reading in Section 5.2 and is graded with its premises under
the third clause of Section 9.2. [conditionally proved]
Preserved meaning: the theorem preserves the executability defect of the three screenings; easily misread as: the three screenings differ only in formulation and remain valid.
Cross-reference G.2.5 (Chapter 6, Theorem 4: Unprovability of Uniqueness
under the Current Screening System). Theorem 4 states that, under the conditions
of Theorem 3, the equation system together with the three screenings cannot uniquely
determine the quadruple. C2 shows that forty-eight groups pass b2 ≥9, while clauses
(ii) and (iii) have no executable form; hence the remaining candidate set has cardinality
at least forty-eight. This entry depends on the enumeration readings of ledgers C1 and
C2 and is graded with its premises under the third clause of Section 9.2. [conditionally
proved]
Preserved meaning: the theorem preserves that the cardinality of the remaining set
is not less than forty-eight; easily misread as: the theorem proves that (8, 3, 21, 77) is the
wrong integer tuple or the unique correct integer tuple.
Cross-reference G.2.6 (Chapter 7:
Comparison with External Criticism).
Chapter 7 admits that the four technical points of the external criticism hold and
implements three assets: the semigroup inertness proposition, the census no-go, and the
premise status register. After the semigroup arithmetic is recalculated at n = 3, every
candidate arising from the incorrectly excluded ranks dies at the b2 = 21 screening, the
survivor set stays unchanged, and the subfactor packaging contributes nothing to the
conclusion. Any route that derives (21, 77) through an empirical lower bound b2 ≥9 is
dead, so the selection has to come from somewhere else. This entry is a programmatic
position and an asset registration. [Programmatic]
Preserved meaning: the chapter preserves the three assets after the accusations are
admitted; easily misread as: the three assets already give an alternative construction or
a uniqueness proof.
Cross-reference G.2.7 (Chapter 8: Testable Corollaries). Under frozen rule R1,
the window W of P1 is any time and the indicator X is the number of candidate solutions
in the given interval, which will present as 50; the window W of P2 is twelve months and
the indicator X is the existence of a compact G2 manifold with b2 < 9, which will present
as existence; the window W of P3 is any time and the indicator X is the representability
58

of 7 in the semigroup, which will present as representable; P4 is the determination of
uniqueness failure of the screening chain; S1 is the artificial selection step in the definition of the allowed-rank set; U1 is that the moduli-stabilisation minimality principle is
currently undecidable. This entry is a pre-registration programme. [Programmatic]
Preserved meaning: the chapter preserves the pre-registered form and the refusable
inputs; easily misread as: P1, P2, and P3 have already been externally reproduced or
have become theorems.
Cross-reference G.2.8 (Chapter 9: Boundary of Layers of the Argument and
Conditionalisation Overview; Chapter 10: Conclusion). Chapter 9 establishes
a four-tier grading system and a cross-layer anti-osmosis constraint, registering the evidential identity of every statement. Section 9.4 delineates the applicable boundary at
the content layer and registers open questions: it does not deny the use of Diophantine methods to determine b for a given (r, N, S); rescuing uniqueness requires giving
an executable screening, such as minimal volume or minimal eta invariant, and proving
that it attains a unique minimum on the forty-eight candidates. This route is currently
registered at the programmatic expectation layer. The conclusion of Chapter 10 locates
the failure points as: the counts do not match, the screening is not a theorem, and the
semigroup was miscalculated. This entry is a layering protocol and a route programme.
[Programmatic]
Preserved meaning: the chapter preserves the statement-identity discipline and the
explicit boundary of open routes; easily misread as: minimal volume or minimal eta
invariant already attains a unique minimum.
Cross-reference G.2.9 (Falsification and Correction Record; Appendices 10.1
through C.3).
The falsification and correction record preserves failure records and
not_run statuses; Appendices 10.1 through C.3 index source uses according to the sourceuse index and the non-extrapolation boundary index of this appendix and introduce no
reading not already given; this appendix does only the source-use index and the crossreference to the series. This entry is an indexing protocol. [Programmatic]
Preserved meaning: the entry preserves the failure records and the use boundary of
the appendices; easily misread as: Appendices 10.1 through C.3 already provide external
verification or alternative proofs.
Non-Extrapolation Boundaries
Boundary entry G.3.1 (Boundary of b2 ≥9).
From the examples in the Joyce
catalogue with b2 = 0 and b3 = 215, from twisted connected sums with b2 = 0, and from
barely G2 constructions with b2 = 0 through 5, the inequality b2 ≥9 cannot serve as a
whole-class theorem. When it retreats to an empirical observation within a specific evensum class, the known examples in that class are nearly empty, and an empty census gives
no lower bound. This entry is given by counterexamples and empty-set logic. [Proved]
Preserved meaning: the entry preserves that b2 ≥9 can only be an empirical observation; easily misread as: the entry gives a census lower bound for even-sum classes with
b2 < 9.
Boundary entry G.3.2 (Boundary of total Betti number and gauge–matter
balance). The identity b2+b3 = 98 is not a theorem proved by Joyce but an open identity
explicitly labelled by the source framework as a numerical observation, not a theorem.
The gauge–matter balance equation 10.1 has no known index theorem generating it and
does not occur in the cited literature. The Jones semigroup is trivial at n = 3. This
59

entry is given by bibliographic indexing and semigroup arithmetic. [Proved]
Preserved meaning: the entry preserves the explicit distinction among observation,
hypothesis, and theorem; easily misread as: the total Betti number constraint or the
gauge–matter balance equation is already supported by an index theorem.
Boundary entry G.3.3 (Census no-go).
Any route deriving (21, 77) through an
empirical lower bound b2 ≥9 is dead, and the selection must come from elsewhere. This
no-go excludes only the route and provides no alternative construction. This entry is
given jointly by entry G.3.1 and entry G.1.7. [Proved]
Preserved meaning: the entry preserves the exclusion of the empirical lower-bound
route; easily misread as: this no-go has proved that (21, 77) cannot arise from any G2
construction.
Boundary entry G.3.4 (Semigroup inertness proposition). After the semigroup
arithmetic is recalculated at n = 3, the incorrectly excluded rank values 7, 11, and 13
correspond to the three candidates (7, 21, 42, 56), (11, 19, 38, 60), and (13, 18, 36, 62). All
die at the b2 = 21 screening, the survivor set is unchanged, and the subfactor packaging
contributes zero to the conclusion.
This comparison reading has not been externally
reproduced. [conditionally proved]
Preserved meaning: the entry preserves that the subfactor packaging contributes
nothing to the survivor set; easily misread as: the semigroup argument still produces
a nontrivial screening after the trivial term is excluded.
Boundary entry G.3.5 (Citation boundary of the premise status register).
Every premise carries a source and a status label and is disclosed with the same weight as
the result. The not_run status of C4 and C5 must not be cited by downstream arguments.
Entries labelled [Programmatic] must not be cited by downstream arguments except as
labelled. Entries labelled [Measured] serve only as evidence, and only entries labelled
[Proved] may enter a proof chain. This entry is a citation protocol. [Programmatic]
Preserved meaning: the entry preserves the citation discipline for the three families
of labels; easily misread as: not_run entries or entries labelled [Programmatic] may be
treated as proved premises.
Boundary entry G.3.6 (Non-extrapolation protocol). This appendix fabricates no
external verification and introduces no reading not already given. The demoted status of
the two K7 accusations must not be written as “still valid” or as a “proved theorem”. A
hypothesis is a hypothesis, an observation is an observation, and a theorem is a theorem.
This entry is a writing and citation protocol. [Programmatic]
Preserved meaning: the entry preserves explicit disclosure of demoted statuses; easily
misread as: after admitting the accusations, an item-by-item response may be replaced
by “different framework” or “each side has its position”.
60
