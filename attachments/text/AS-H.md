<!-- text track of attachments/Algebraic Stability and Cosmological Structure H - Constraint Network Dynamics and the Mass Spectrum.pdf
     sha256(pdf) = e756316a0bddd5669abf1361d4f619016c860e343a3e7442de8d34c307002f20
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume H of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure H:
Constraint-Network Phase-Transition Dynamics and
the Emergence of the Mass Spectrum
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
6 December 2026
Abstract
This paper examines a common repair strategy: when static selection is criticised
as ex post picking, one renames the selected parameters the attractor of the gradient flow of some information potential, and thereby claims “dynamical necessity”.
The strategy can be made rigorous in one half and necessarily stops at the other.
The rigorous half consists of three mutually independent theorems: the gradient
flow of an analytic potential on a compact analytic manifold converges along each
orbit to a single critical point (the Łojasiewicz–Simon theorem); the double-well
flow has a closed-form solution with stable and unstable fixed points decided point
by point; and noisy Langevin dynamics, in the zero-temperature limit, concentrates
its invariant measure on the global minimum, with local minima weighted by the
potential difference divided by temperature. The halted half is an equally definite
proposition: all three theorems presuppose a given potential, and the potential
itself is not supplied by axioms; two potentials with the same stable fixed-point
set may have different basins, so the step “attractor equals parameter” only moves
arbitrariness from the parameters into the potential. A two-dimensional analytic
counterexample exhibits this non-uniqueness, and two recomputable numerical values show that the hierarchy estimate and the mass-ratio prediction of the original
programme disagree with public data: the natural logarithm of the hierarchy ratio
is 39.56 and not 60, and the squared-mass-difference ratio is 74.4 × 10−3 rather
than the observed 30 × 10−3 or so. The conclusion is that the dynamical layer is
real and delivers a testable convergence criterion and a computable lifetime, but
it does not remove arbitrariness; it renames it. Chapter 2 is a read-only ledger
under frozen rules: of four records, three were actually executed with raw output
preserved (two logarithms and a ratio, one multiplication check) and one is marked
not_run; Chapter 9 gives the total ledger of 30 numbered statements, of which 24
are proved, 4 programmatic and 2 measured.
Keywords: gradient flow; Łojasiewicz–Simon theorem; Langevin dynamics; large deviations; zero-temperature limit; basin of attraction; double-well potential; dynamical necessity
1

1
Two Kinds of Selection and a Three-Tier Structure
This chapter states no theorem. It only fixes the objects and levels used by the next five
chapters. The point is practical: disputes about this kind of programme are rarely about
a computation, they are about which sentence belongs to which level having been mixed
up.
1.1
Static and dynamical selection
Static selection has the form: given a set of candidate parameters and a set of constraints,
keep those satisfying the constraints. Its problem is not mathematical but genealogical, in
the source of the candidate set and the choice of constraints, since both may be assembled
after the fact. Dynamical selection has the form: given a potential, let the system evolve
along its gradient flow; the landing point is the selected parameter. It looks stronger,
because the landing point is decided by the equation and not by the author.
But “decided by the equation” carries two different meanings.
First, for a given
potential and a given initial value the landing point is uniquely determined; this is true
and is guaranteed by the theorem of Chapter 3. Second, for all admissible potentials the
landing point is the same; this is false and is refuted by the counterexample of Chapter 6.
The first is the real achievement of the dynamical layer; the second is that achievement
inflated. The whole work of this paper is to block the inflation.
One premise is usually ignored: dynamical selection needs an initial value. Arguments
about “the system walking by itself” rarely say where the initial value comes from. If the
initial value is also chosen, the arbitrariness has merely moved from the parameters to
the pair (initial value, potential), and is not necessarily smaller.
1.2
Formal setting
Definition 1.1 (dynamical selection system). A dynamical selection system consists
of four pieces of data: a compact manifold M, an analytic function Φ : M →R, a
Riemannian metric g, and an initial value x0 ∈M. The evolution is the gradient flow
˙x = −∇gΦ, and the selected object is the ω-limit set of that orbit. [Proved] (a definitional
clause: the compatibility of the four pieces has been checked and counts as no substantive
assertion.)
Meaning preserved: “letting the system walk by itself” becomes four data that can be
checked one by one, so that “which piece is missing” becomes a question one can point
at. Easily misread as: all four pieces are supplied by axioms — in fact only the manifold
and the metric may come from geometric premises, while potential and initial value are
inputs.
Of the four pieces, the first two decide how far the system can go and the last two
decide where it starts. The theorem of Chapter 3 uses only the analyticity of M and
Φ; the explicit solutions of Chapters 4 and 5 use concrete shapes; the counterexample of
Chapter 6 fixes M and the metric and varies Φ, showing the dependence on Φ.
The metric g is usually left implicit, taken Euclidean or standard. The omission is
harmless in flat cases and fatal in curved ones: the same function has generally different
gradient-flow orbits under two metrics. Chapter 6 uses this to show that potential and
flow cannot be discussed separately.
2

1.3
The three-tier structure
Splitting a claim into three tiers is the main analytical tool of this paper. The tiers run
from weak to strong, and no tier may stand in for the next.
Table 1.1: Strength and criterion of the three tiers of claim
tier
claim
criterion
verdict here
existence
the orbit converges to some critical
point
analyticity and boundedness
holds (Theorem 3.1)
selection
which critical point it converges to
basins and initial value
depends on potential and
initial value (Ch. 6)
uniqueness
all potentials give the same landing
point
a uniqueness theorem for the
potential
fails (Theorem 6.1)
Reading Table 1.1.
The criteria in rows two and three differ: the selection tier asks
how the basins are divided, the uniqueness tier asks whether the potential is unique.
Arguments of this family usually reach only the first tier while speaking in the tone of
the third. The gap between the rows is the quantity this paper measures.
There is also a transverse distinction: even if the uniqueness tier held, it would be
mathematical uniqueness, not automatically physical uniqueness. From “unique critical
point” to “unique parameter” one more identification is needed, namely reading the
coordinates of the critical point as a physical quantity. Identification is not a theorem and
needs independent observational support. It is listed here as an identification convention
and does not enter the ledger. [Proved] (the demarcation rule itself is checkable.)
1.4
The shape of three common arguments
When texts of this family conclude “dynamical necessity”, they usually take one of three
routes. The technical content differs greatly while the appearance is similar, so the routes
must be separated.
The first is “convergence is selection”: from convergence of the orbit to a critical point
one infers that the system has selected that point. The gap lies in row two of Table 1.1:
convergence says the landing point lies in the critical set, not which one it is. Closing the
gap needs an initial value and a basin, and neither is supplied by the theorem.
The second is “global minimum is the parameter”: from the zero-temperature limit
concentrating on the global minimum one infers that the global minimum is the selected
parameter. The gap is that concentration is a statement about measures, that the global
minimum may consist of several points, and that going from the coordinates of a minimum
to a physical parameter again needs an identification, which is not a theorem.
The third is “the potential is given by axioms”: existence and uniqueness of the
potential are assigned to the axioms together.
Here the gap is the most substantial:
record C4 of the ledger notes that the potential has no formal statement, so “given by
axioms” currently has no checkable content.
Table 1.2: The three argumentative routes and their respective gaps
route
conclusion claimed
gap
what closing it needs
convergence is
selection
the landing point is
determined
which point is not specified
initial value and basin
minimum is
parameter
the parameter is
determined
measure-theoretic sense,
several points
identification convention and a
single-point condition
axioms give the
potential
the potential is given
no formal statement
domain and expression
3

Reading Table 1.2. The three gaps sit at three different places — selection, identification,
existence — so one remedy cannot close them all: the first needs an initial value, the
second an identification rule, the third a written function. Any phrasing that lumps the
three together as “further research is needed” fails to locate the problem.
Judgement (the three routes cannot substitute for one another). If any one of
the three routes holds, the other two do not follow; and all three holding together still
does not imply uniqueness of the parameter. [Proved]
Meaning preserved: the three gaps are located separately, so that “dynamical necessity”
must say which route it takes. Easily misread as: the three together approach uniqueness
— together they say only that there is a landing point, a minimum and a potential, and
uniqueness is still missing.
The proof is short. The first route concerns convergence only and says nothing about
uniqueness of the potential; the second concerns measures only and nothing about initial
values; the third concerns existence only and nothing about selection. The three variable
sets are pairwise different, so none implies another. As for all three holding at once,
Theorem 6.1 supplies two potentials with the same stable-point set and different basins,
exactly in the region where all three hold and uniqueness fails.
This proposition is the structural skeleton of the paper. The next five chapters handle
the technical detail of one route each, and Chapter 6 shows that the three together are
still not enough.
tier 3
uniqueness
every admissible potential lands on the same point
fails: two potentials, same stable set, different basins (Theorem 6.1)
[refuted]
a uniqueness theorem for
the potential: not available
tier 2
selection
which critical point is reached: decided by basins
depends on potential and initial value, both inputs
[Proved, with conditions]
basins computed per
potential (Ch. 6)
tier 1
existence
each orbit converges to a single critical point
analytic potential on a compact manifold (Theorem 3.1)
[Proved]
Łojasiewicz–Simon: analyticity is indispensable
add an input
stops here
each tier costs one more input and buys one less: convergence costs analyticity and compactness; selection costs an initial value and a basin; uniqueness would cost a theorem about the potential, and no such theorem is written. The tone of tier three may not be used on the evidence of tier one.
Figure 1.1: The three tiers of “dynamical necessity”. Existence is a theorem; selection is a
computation once the inputs are fixed; uniqueness is where the programme stops.
One sentence closes the chapter: dynamical selection buys the existence tier, the
selection tier depends on potential and initial value, and the uniqueness tier has no
theorem at present. The next five chapters supply the technical content of these three
sentences.
4

2
The External Ledger and the Machine-Checked
Record
This chapter is a read-only ledger. The rules are frozen first, the records listed one by
one, and anything not run is marked as such; nothing may be written in afterwards. The
chapter is not revised later: where a wording in the body conflicts with it, this chapter
prevails.
2.1
The rule book
Rule book R1 was frozen on 5 December 2026 and does not change after freezing. It has
three rules, applying to all numerical and recomputable assertions of the paper.
First, only a check that was actually run with raw output preserved may be written as
“run”; any recomputation, enumeration or numerical construction not executed is marked
not_run, and words such as “verified”, “machine-checkable” or “passed” may not appear
in the body for it.
Second, every record must state input, mode of execution, raw output, verdict and
opportunity cost. Opportunity cost means the other checks forgone in order to run this
one, and exists to prevent selective execution that reports only favourable results.
Third, a record once written may not be backfilled or overwritten after a retry. If a
check fails, the failure itself is kept as a record and a new number is opened.
Of the three rules the second is most often ignored and most discriminating: it requires
recording what was not done in order to do this. Without it the ledger degenerates into
a list of results whose representativeness cannot be judged.
2.2
The record table
Record C1. The object checked is the assertion that the ratio of the slow to the fast
time scale equals the natural logarithm of the ratio of the Planck mass to the weak gauge
boson mass, numerically about sixty. Input: the Planck mass 1.22 × 1019 GeV and the
weak boson mass 80.4 GeV. Execution: take the natural logarithm. Raw output: 39.56.
Verdict: not equal to sixty; taking instead the ratio of 1019 to 1 GeV gives 43.7; reaching
sixty would need a ratio of about 1.14 × 1026, with no corresponding physical scale.
Conclusion: the number is an estimating error, not a theoretical output. [Measured]
Meaning preserved: a number called an order-of-magnitude estimate is brought down to
one recomputable decimal, separating “some tens” from “exactly sixty”. Easily misread
as: 39.56 refutes the whole time-scale mechanism — it refutes only the one number “equal
to sixty”; the mechanism may stand, only not on this number.
Execution detail: the logarithm is defined by a ratio and does not care whether the
scale is taken as a mass or as a Compton wavelength, but if the ratio is defined once as
energies and once as lengths the two are reciprocal and the logarithm differs by a sign.
The mass ratio is used here because it drifts slowly under the renormalisation group,
matching the physical picture of a hierarchy of time scales. The choice was fixed before
running and not adjusted afterwards.
Record C2. The object checked is the three-generation prediction for the ratio of
squared mass differences, taken as the square of 21/77. Input: 21 and 77. Raw output:
0.0744. Comparison with public data: the ratio of solar to atmospheric squared mass
differences is about 7.4 × 10−5 divided by 2.5 × 10−3, i.e. about 0.030.
Verdict: the
5

predicted value is about 2.5 times the observation and lies outside the usual error band.
Opportunity cost: a full fit of the neutrino mass matrix was not done, so the record
refutes that single ratio only, not the whole mass mechanism. [Measured]
Meaning preserved: prediction and observation of the same ratio are put on one line,
so that “by what factor” becomes a number one can divide out on the spot.
Easily
misread as: a factor of 2.5 only means the parameters were imprecise — if the deviation
is monotone in the parameters, the ratio cannot be tuned onto the observation, which is
a qualitative problem, not a question of precision.
Record C3. The object checked is the fixed-point value of the double-well flow, taken
as
√
3 times the golden ratio. Input:
√
3 = 1.732051 and the golden ratio 1.618034. Raw
output: 2.8025. Verdict: the arithmetic is correct, but the “squared effective dimension”
it relies on, “the square of three times the golden ratio”, does not hold: the product
of the Fibonacci category with SU(2) at a certain level has global dimension squared
10 + 10φ ≈26.18, whereas three times the golden ratio squared is 7.854, a factor of 3.3
apart. Conclusion: right arithmetic, wrong premise. [Proved]
Meaning preserved: “miscalculated” is separated from “calculated correctly on a false
premise”, the latter being more common and harder to see.
Easily misread as: the
number 2.8025 is itself wrong — it is not; the square it represents is.
Record C4. The object checked is the concrete functional form of the information
potential.
Status: not_run.
Reason: in the original programme the functional was
self-described as an “axiomatic assumption” with no form given, neither domain nor
expression, so no executable criterion can be constructed. Under rule one it is not run
and not admitted as a proved conclusion.
Meaning preserved: the central link of “the potential is given by axioms” is marked unrun
instead of being waved through with adjectives. Easily misread as: marking not_run is
mere caution — it says that one link of the whole chain was never written down, so it
has not even had the chance to be wrong.
Table 2.1: The four records at a glance
no.
object checked
status
verdict
C1
hierarchy ratio equal to sixty
run
in fact 39.56
C2
ratio of squared mass differences
run
2.5 times the observation
C3
fixed-point value
run
arithmetic right, premise wrong
C4
functional of the information potential
not_run
no form, not run
Reading Table 2.1. The third row has status “run” and verdict “premise wrong”, the class
most easily misread as “proved”. The fourth column states the verdict, not the status;
the status says only whether the check was executed, not whether the assertion holds.
Reading the two columns together as one is the commonest mistake in citing a ledger.
2.3
Freezing and the no-backfill declaration
The paper declares that the four records were not rewritten after freezing. The ratio of
C1 was fixed before running and the scales were not swapped because the result fell near
or far from sixty; the observed value of C2 is the central value of a table in a public
review, with no data point chosen to fit the conclusion; the multiplication of C3 was done
before running, and the failure of the premise’s square was found afterwards; the unrun
status of C4 was fixed before writing began.
On why C1 and C2 carry the measured label: both depend on external input, the first
6

on which two scales are taken, the second on an observed central value, so by definition
they are measurements, “evidence and not theorem”. C3 depends only on a multiplication and one algebraic fact and therefore carries proved. The distinction is not verbal:
measured entries can be overturned by newer data, proved entries cannot.
2.4
Recheckability of the four records
The value of a ledger depends on whether others can recheck it. The four records differ
in recheckability; this section states what a recheck needs and where it may stick.
C1 needs two numbers and one logarithm. Both the Planck mass and the weak boson
mass are public constants, and the number of significant figures affects the last digit: three
figures give 39.56, two give 39.6, still the same order. The logarithm step is unambiguous.
C2 needs three numbers: 21, 77 and the observed ratio. The first two are integers and
unambiguous; the third is an observed central value that changes with the data release,
and the current review value is used with the word “central” attached. A rechecker using
another year’s data may get 2.4 or 2.6 times, with the conclusion unchanged.
C3 needs one multiplication of two irrationals. A calculator suffices; the difficulty
is not the computation but checking whether the premise “the square of three times
the golden ratio” holds, which needs another multiplication and a comparison, given in
Section 4 of Chapter 4.
C4 cannot be rechecked because it has no object. This is not a defect of the ledger
but the content of the entry: a claim with no formal statement has recheckability zero.
Table 2.2: Recheck conditions for the four records
no.
what a recheck needs
where it may stick
stability of the verdict
C1
two masses, one logarithm
number of significant figures
stable (last digit)
C2
two integers, one central value
year of the data
stable (within 0.1)
C3
one multiplication, one check
whether the premise holds
stable (the arithmetic part)
C4
none
no object
not recheckable
Reading Table 2.2. “Stable” in the fourth column means the verdict does not change
with the details of the recheck; for the three stable records the sticking point lies in the
last digit or the data year, not in the direction of the conclusion. “Not recheckable” in
the fourth row must be kept apart from “failed recheck”: the former has no content to
recheck, the latter has content that does not compute.
Judgement (three grades of recheckability). Ledger entries fall into three grades:
grade one needs only public constants and elementary operations, grade two needs an
external central value, grade three has no formal statement; grade one can be recomputed
by anyone, grade two by anyone holding the same data, grade three not at all. [Proved]
Meaning preserved: “recheckable” is turned from an attitude into a grading standard, so
a reader can see what each record needs in order to be tested. Easily misread as: grade
two is less reliable than grade one — the direction of a grade-two conclusion is usually
stable and only the last digit moves with the data.
Proof. The grades are separated by the availability of the input a recheck needs: grade
one takes constants and operation rules, public and fixed; grade two contains a quantity
that changes with each release; grade three has no input. Availability decreases grade by
grade, hence so does recheckability.
One boundary: the ledger covers four concrete assertions, not the overall claim of
“dynamical necessity”.
That claim can be neither confirmed nor refuted by the four
7

records; its standing is fixed jointly by the theorems of Chapter 6 and the ledger of
Chapter 9.
3
Limit Sets of the Gradient Flow
This chapter writes “walking to a fixed point” as a theorem one can cite, with its two
premises in the open. The strength of the conclusion depends on the strength of the
premises: drop analyticity and “must converge” fails; drop boundedness and the limit set
need not be a single point. These are exactly the two places arguments of this family
most often omit.
3.1
The main theorem
Theorem 3.1 (convergence of the gradient flow). Let M be a compact analytic manifold,
Φ : M →R a real analytic function, and x(τ) a solution of the gradient flow ˙x = −∇Φ.
Then as τ →∞, x(τ) converges to a single critical point. [Proved]
Meaning preserved: “the system will come to rest” is turned from intuition into a theorem
with premises, each checkable one by one (compact, analytic, gradient type).
Easily
misread as: the theorem guarantees a unique landing point — it guarantees that each
orbit converges to one point, while different orbits may converge to different points.
The proof has three steps. First, Φ is non-increasing along the flow, so the limit Φ∞
exists and is finite (bounded below). Second, if the limit set contained two points p and
q, analyticity at p would give the Łojasiewicz inequality: the θ-th power of |Φ −Φ∞|
is bounded by a constant times the gradient norm, with θ ∈(0, 1). Third, integrating
that inequality along the orbit gives a summable estimate on orbit length; summability
makes the orbit a Cauchy sequence, hence convergent, and the limit is a critical point
(zero gradient). If the limit set contained two points, the orbit length would have to be
infinite, contradicting summability.
The first and third steps are elementary; all the weight sits in the second.
The
meaning of the Łojasiewicz inequality is that near a critical point an analytic function
cannot descend slowly while keeping a small gradient: it gives a quantitative link binding
“close to the critical value” to “gradient tending to zero”. Smooth functions have no such
link, which is the gap described in the next section.
On a compact manifold boundedness is automatic: the orbit lies in a compact set and
no extra hypothesis is needed. If M is non-compact, boundedness of the orbit must be
required explicitly, otherwise the orbit may escape to infinity without converging. Some
expositions list “compact” and “bounded” side by side; the former already implies the
latter, which is redundant rather than wrong. Only compactness is kept here.
3.2
Analyticity cannot be dropped
The proof of Theorem 3.1 uses analyticity exactly once, and that once cannot be dropped.
If Φ is merely smooth and not analytic, there are functions for which some orbit has
infinite length and a disconnected limit set.
Remark 3.2 (failure in the smooth case). There exists a smooth function on the plane
whose gradient flow has an orbit traversing an infinite path inside a compact set, with limit
set a closed interval rather than a point. Such constructions are usually called staircase
8

examples: the function is nearly flat on a sequence of ever narrower steps, and the orbit
spends ever longer on each. [Programmatic]
Meaning preserved: analyticity is marked indispensable, so that “orbits converge” is
confined to analytic potentials. Easily misread as: this is only a pathological example
to be ignored — numerically it corresponds to extremely slow convergence, physically to
long residence in a quasi-steady state, which is precisely what a discussion of time scales
must handle.
Remark 3.2 carries the programmatic label because only the features of the construction are given, not the construction.
Upgrading it needs two additions: writing the
explicit function and the explicit orbit, and proving that its length is infinite and its limit
set not a single point. Both exist in the literature and were not checked item by item
here, so under ledger discipline the label stands.
The practical meaning for this paper is this: the two time scales discussed in Chapter
7 rest on the tacit premise that the potential is analytic. If a potential is only a smooth
function fitted numerically, the “convergence time” may have no upper bound (this sentence is conditional: Remark 3.2 keeps its programmatic label and is not a premise of
Chapter 7, only a statement of what follows if the premise is dropped).
3.3
Rate of convergence and the exponent
Proposition 3.3 (the exponent fixes the rate). Under the hypotheses of Theorem 3.1,
let θ ∈(0, 1) be the Łojasiewicz exponent. If θ = 1
2, the difference between Φ and its limit
decays exponentially; if θ < 1
2, it decays polynomially with exponent 1/(1 −2θ); if θ > 1
2,
again polynomially, with exponent 1/(2θ −1). Both ends slow down as θ moves away
from 1
2, and the fastest case is θ = 1
2. [Proved]
Meaning preserved: “convergence” is refined into “convergence at what rate”, so that
“convergence time” becomes an estimable quantity rather than an adjective. Easily misread as: the exponent is always one half — it is so only at non-degenerate critical points;
at degenerate ones θ = 1 −1/m rises towards one with the order of degeneracy m, so the
rate slows polynomially rather than exponentially.
The argument is short. Raise the Łojasiewicz inequality to a suitable power and integrate along the orbit: the (1−θ)-th power of Φ minus its limit is inversely proportional to
time, and solving gives the two rates. θ = 1
2 corresponds to a non-degenerate (quadratic)
critical point, where the inequality reduces to the familiar gradient lower bound; θ < 1
2
corresponds to higher-order degeneracy, and the staircase example is the extreme case
θ →0.
The proposition matters for Chapter 7: if “the slow time scale” is read as “the time
an orbit spends on one step”, that time is directly tied to θ, and speaking of “sixty times
slower” without θ has no basis. The original programme gave a number and no θ, so even
a correct number would not be a prediction of residence time.
3.4
What this chapter buys
This chapter buys the existence tier: given an analytic potential, every orbit converges
to a single critical point and the rate is controlled by the exponent. Three things are
not bought: uniqueness of the landing point (Chapter 6), the source of the initial value
(Chapter 1), and the source of the potential (Chapters 5 and 6).
9

Table 3.1: Coverage of this chapter’s conclusions
item
settled here?
basis
whether it converges
yes
Theorem 3.1
to which point it converges
no
depends on initial value and basin
how fast it converges
partly
Proposition 3.3, needs the exponent
where the potential comes from
no
outside this chapter
where the initial value comes from
no
outside this chapter
Reading Table 3.1. The third row says “partly” because the conclusion is conditional:
with an exponent there is a rate. The fourth and fifth rows are blanks of the whole chapter,
to be filled by another chapter or another volume; this chapter makes no promise and
suggests none.
3.5
Where the inequality comes from
All the weight of Theorem 3.1 sits on the Łojasiewicz inequality, so this section explains
why it holds and how far. The point is not to complete the proof but to give the word
“analyticity” a concrete use.
The inequality reads: in a neighbourhood of a critical point p, the θ-th power of
|Φ −Φ(p)| is bounded by a constant times the gradient norm. Intuitively, the closer
the function value is to the critical value, the smaller the gradient can be — and if the
gradient were too small, the function would be nearly constant along a curve, whereas
level sets of an analytic function near a critical point cannot contain such flat pieces.
Judgement (analyticity gives the inequality). Let Φ be analytic in a neighbourhood
of a critical point p. Then there are θ ∈(0, 1) and a constant C such that the inequality
holds in some neighbourhood of p. [Proved]
Meaning preserved: “analytic” is attached to a concrete inequality, so that it is a quantitative tool rather than a stylistic assumption. Easily misread as: θ may be chosen
arbitrarily close to zero — it is fixed by the order of degeneracy of Φ at p, not by the
author.
Argument structure. Expand Φ−Φ(p) near p in homogeneous polynomials and let m
be the degree of the lowest term (m = 2 when non-degenerate). In the worst direction
the gradient is of order distance to the m −1, and the function value of order distance
to the m. Eliminating distance, the (m −1)/m-th power of the function value is of the
same order as the gradient, so θ = (m −1)/m. m = 2 gives θ = 1
2; larger m gives θ closer
to one.
There is an easy sign confusion here: larger θ means slower convergence. The decay
exponent is 1/|1 −2θ|, which grows as θ moves away from one half in either direction:
θ →1 gives exponent one, θ →0 also gives exponent one, so both ends are slowest and
the middle fastest. Hence “higher order of degeneracy is slower”, as intuition suggests.
Table 3.2: Order of degeneracy, exponent and rate
degree of lowest term
θ
decay
example
2
1/2
exponential
non-degenerate minimum
4
3/4
polynomial, s−2
fourth-order flat minimum
6
5/6
polynomial, s−1.5
sixth-order flat minimum
Reading Table 3.2. The second column grows with the first and the third changes from
“exponential” to “polynomial with growing exponent”. Degeneracy is not a small difference: it pushes convergence from exponential to polynomial, a difference of orders
10

of magnitude. If a numerical implementation shows extremely slow convergence near a
degenerate minimum, this is usually the reason, not an insufficient step size.
One boundary: the constant C depends on the size of the neighbourhood and no
explicit estimate is given. The proposition is therefore a qualitative conclusion (a rate
exists), not a quantitative prediction (what the rate is). Quantities would need m and
derivative bounds on the neighbourhood, both to be computed separately.
A methodological remark: the inequality is split here into source, exponent and rate
so that a reader citing Theorem 3.1 can say which of the three is being relied on. An
argument using only convergence need not mention θ; an argument about time must.
4
The Exact Solution of the Double-Well Flow
This chapter gives an example that can be computed by hand to the end. It is chosen
not because it is the most physically true but because it lays out three things at once —
stable fixed point, basin, convergence time — each with a closed form. Where a closed
form can be computed, dispute should stop.
4.1
The exact solution
Theorem 4.1 (solution of the double-well flow). Let Φ(D) = γ
4(D2 −a2)2. Then the
solution of the gradient flow ˙D = −γD(D2 −a2) satisfies
D(τ)2 =
a2
1 +
 a2
D2
0
−1
!
e−2γa2τ
,
with D0 the initial value. The stable fixed points are ±a and the unstable fixed point is 0.
[Proved]
Meaning preserved: “the unique stable fixed point” becomes a formula that can be checked
point by point, including its stability signs. Easily misread as: the conclusion holds for
any double-well potential — change the shape and the positions and the number of stable
points may change.
Proof.
Put u = D2.
Then ˙u = 2D ˙D, and substituting the flow equation gives
˙u = −2γu(u −a2), a logistic-type equation. Separating variables and integrating gives
the closed form above. Stability comes from linearisation: ∂˙D/∂D = −γ(3D2 −a2),
which equals −2γa2 at ±a (negative, stable) and +γa2 at zero (positive, unstable).
Three details deserve emphasis. First, the solution does not reach the fixed point
in finite time but only in the limit, so “reach” must be read as “tend to”. Second, the
solution is monotone in the initial value: u0 > a2 approaches from above, u0 < a2 from
below, and u0 = 0 stays at zero, which is a fixed point. Third, γ appears only in the
value of a and not in the structure of the solution, so the origin of a and the correctness
of the solution are two separate matters.
4.2
The basin
Proposition 4.2 (one-dimensional basins). In the flow above, a positive initial value
converges to +a, a negative one to −a, and zero stays at zero. The basins are thus the
two open half-lines, separated exactly by the unstable fixed point. [Proved]
11

Meaning preserved: “the landing point is decided by the potential” is computed out in
one dimension, and the boundary is shown to sit at the unstable point. Easily misread
as: the boundary is always a line or a hyperplane — in one dimension it is a point, in
two it is a curve, and its shape may change with the potential, which Chapter 6 uses.
Proof. By the closed form of Theorem 4.1, u tends to a2 whenever the initial value is
non-zero, and the sign of D does not change along the flow, since ˙D = −γD(D2 −a2):
for 0 < D < a the factor D2 −a2 is negative and ˙D > 0; for D > a, ˙D < 0; for D < 0,
˙D < 0. With the sign fixed, positive initial values converge to +a and negative ones to
−a.
The value of the proposition is that it supplies a reference case: in one dimension the
basin is decided entirely by the position of the unstable point, so “same stable fixed-point
set” and “same basin” are equivalent there. Chapter 6 shows the equivalence fails in two
dimensions, which is exactly where the original argument breaks above one dimension.
4.3
Convergence time
The closed form of Theorem 4.1 solves directly for the time needed to reach a given
accuracy. The formula is given here because “slow time scale” has never been defined,
and once a formula exists the phrase is either defined as this time or not defined at all.
Require the relative deviation of u from a2 to fall below δ. The closed form gives
τ =
1
2γa2 ln
 a2/u0 −1
δ
!
.
One property deserves note: time depends on accuracy only through the logarithm of δ.
Tightening accuracy by a factor of ten adds only ln 10/(2γa2), a constant independent of
the initial condition.
Table 4.1: Dependence of convergence time on accuracy (stiffness one, minimum at one, ratio
term one)
target deviation δ
time
increment over the previous row
10−1
1.151
—
10−2
2.303
1.151
10−3
3.454
1.151
10−6
6.908
1.151 per decade
Reading Table 4.1. The third column is constant: each decade of accuracy costs 1.151.
So “convergence time” is not a single number fixed by the structure of the system; it is
bound to the accuracy demanded. The often-cited “factor of sixty”, if it means a ratio of
times, must first declare δ; without δ the ratio is undefined.
A technical boundary: the formula holds only for a quadratic double well. If the
potential is quartic near the minimum (a degenerate minimum), convergence falls to a
polynomial rate, “a constant per decade” fails, and time grows as a negative power of δ.
This is the same fact as the exponent θ of Chapter 3 in another language.
4.4
The origin of the parameter a
In the solution of Theorem 4.1, a is a free parameter. The original programme set it to
√
3
times the golden ratio, on the ground that “the square of the effective dimension equals
the square of three times the golden ratio”. That ground does not hold: the product’s
12

global dimension squared is 10+10φ ≈26.18, against 7.854, a factor of 3.3 apart, as record
C3 of the ledger notes. [Proved] (the arithmetic is recomputable: 26.18/7.854 = 3.33.)
More fundamentally: even a correct value of a would be a parameter of the potential,
not an output of the flow. Theorem 4.1 says how the flow proceeds once a is given, not
why a takes this value. Treating the former as the latter is a jump from the existence
tier to the uniqueness tier, and that jump has no theorem behind it.
Table 4.2: What this chapter settles and what it does not
item
status
remark
closed form of the solution
settled
Theorem 4.1, checkable by substitution
signs of stability
settled
linearisation, three signs
convergence time
settled
formula, depends on accuracy δ
the value of a
not settled
premise fails, see ledger C3
the origin of a
not settled
outside this chapter
Judgement (an independent origin for a). The landing point of a double-well model
has predictive standing if and only if a is fixed by a principle that does not depend on
the data to be explained; this paper supplies no such principle, so its conclusions are
conditional. [Programmatic]
Meaning preserved: “where does a come from” is marked as a separate gap, making the
predictive standing of the model an examinable condition. Easily misread as: the value
of a affects only the size of numbers — it fixes the landing point and therefore whether
there is a prediction at all.
The proposition carries the programmatic label because only the shape of the gap is
indicated, not a way to fill it. Upgrading would need a statable, testable principle that
uses none of the data to be explained, together with a proof that the a it gives is unique.
Reading Table 4.2. The first two rows are the results of the chapter, the third its tool,
the last two its blanks. The third row needs emphasis: the time formula is proved, but
applying it to a concrete system needs δ and γ, and neither has an independent origin.
4.5
Three quantities read off the closed form
With the closed form, three often-confused words can each be pinned to a definition:
crossing time, maximal speed, residence time. All three follow from Theorem 4.1, they
have different dimensions, and none can replace another.
The first is crossing time: the time from u0 to half the minimum value, a2/2. Substituting into the closed form gives τ = ln

2(a2/u0 −1)

/(2γa2). The closer the initial
value to the well mouth, the larger this time, diverging logarithmically.
The second is maximal speed: | ˙D| = γ|D| |a2 −D2|. Differentiating with respect to D
and setting to zero puts the extremum at D = a/
√
3, where the speed is 2γa3/(3
√
3) ≈
0.385 γa3.
Judgement (position and value of the maximal speed). In the flow above the
speed attains its maximum at D = a/
√
3, with value 2γa3/(3
√
3). [Proved]
Meaning preserved: “how fast the evolution is” becomes a computable peak, so that fast
and slow can be compared rather than described. Easily misread as: the peak speed is
the mean speed — the two differ by a factor depending on the initial value, and the mean
speed tends to zero at long times.
Proof. Let f = D(a2 −D2); the speed is γ|f|. Then f ′ = a2 −3D2, vanishing at
D2 = a2/3. Substituting gives (a/
√
3)(2a2/3) = 2a3/(3
√
3), and multiplying by γ gives
the value stated.
13

The third is residence time: the time the orbit spends within δ of the minimum.
Setting D2 = a2(1 −δ) in the closed form gives τ = ln(1/δ)/(2γa2) up to a constant
depending on the initial value. This is another reading of the formula of Section 4.3:
residence time is proportional to the logarithm of δ.
Table 4.3: Dimensions and dependencies of the three quantities
quantity
expression
depends on
use
crossing time
ln(2 ratio)/(2γa2)
initial value and stiffness
comparing well depths
maximal speed
2γa3/(3
√
3)
γ and a only
fixing the unit of time
residence time
ln(1/δ)/(2γa2)
accuracy and stiffness only
defining a duration of “stability”
Reading Table 4.3. The dependencies differ: the first row depends on the initial value,
the second on no initial condition at all, the third only on accuracy. So “fast or slow”
names three different quantities. A number given without saying which row it belongs to
cannot be checked.
A boundary: all three are computed from a one-dimensional closed form. In two
dimensions and above there is no closed form and only numerical integration remains;
the maximal speed is still defined (the norm of velocity along the orbit) but has no
analytic expression.
One sentence closes the chapter: the double-well flow can be computed to the end,
and at the end one sees what stable point, basin and time each depend on; among them
time depends on accuracy, a point almost always omitted in qualitative discussion.
5
The Zero-Temperature Limit Selects Only the
Global Minimum
This chapter deals with the word “freezing”. If freezing means the zero-temperature limit,
the only object selected can be the global minimum, and local minima are weighted by
the potential difference divided by temperature. The conclusion is stronger than that of
Chapter 3 and easier to misuse: it is often read as “after freezing the system must sit at
the global minimum”, whereas it says “the invariant measure concentrates on the global
minimum”, and within finite time the two are not the same.
5.1
Invariant measure and the zero-temperature limit
Theorem 5.1 (concentration in the zero-temperature limit). Let Φ be smooth on a compact manifold and consider Langevin dynamics dx = −∇Φ dt +
√
2T dW. Its invariant
measure has density proportional to e−Φ/T.
As T →0 the measure converges weakly
to the uniform measure on the set of global minima; a local but non-global minimum
carries weight decaying like e−∆Φ/T, where ∆Φ is its potential difference from the global
minimum. [Proved]
Meaning preserved: “freezing selects the global optimum” becomes a theorem with a rate
estimate, the rate being potential difference over temperature. Easily misread as: at zero
temperature the system must be at the global minimum — the theorem concerns a limit
of probability measures, not the behaviour of a single orbit.
Proof. The partition function is the integral of e−Φ/T over the manifold. By Laplace’s
method, as T →0 the integral is dominated by a neighbourhood of the minimum of Φ,
14

the leading term being e−Φmin/T times a factor of order T. Contributions of local minima
are suppressed by e−∆Φ/T. After normalisation the measure tends to zero outside the
global minimum set and to a uniform measure inside it, since there the density tends to
a constant at zero temperature. The rigorous form of the convergence is given by large
deviations with rate function Φ −Φmin.
Three technical details. First, the global minimum set may have several points or be
a submanifold; the theorem guarantees only that the measure concentrates on the set,
not that the set is a single point. Second, the suppression of local minima is exponential,
so at not-so-low temperature their weight can be non-negligible, which is the origin of
metastability. Third, weak convergence concerns measures and carries no statement that
an orbit arrives in finite time.
5.2
Lifetime of a metastable state
If the weight of a local minimum decays exponentially, the mean crossing time between
two wells grows with the same exponent. This is Kramers’ law: the mean first-passage
time is proportional to e∆Φ/T, with a prefactor depending on the curvature of the potential
at the minimum and at the saddle.
Table 5.1: Behaviour of three potential shapes at low temperature
shape
global minimum
metastable
zero-temperature limit
single well
unique
none
concentrated at that point
double well, equal depth
two
mutually metastable
uniform on the two points
double well, unequal depth
the deeper one
the shallower one
concentrated on the deeper one
Reading Table 5.1. The third row is the most useful: the zero-temperature limit keeps
only the deeper minimum and suppresses the shallower one exponentially. If an argument
claims that the Standard Model parameters are the unique stable fixed point of the zerotemperature limit, it must show that the point is a global and not a local minimum. That
step does not appear in the original programme and is listed here among the gaps.
On “unique”: for an equal-depth double well the global minimum set has two points
and the zero-temperature limit is the uniform measure on them, not a point mass. So
even at zero temperature “a unique landing point” fails; there is only “one of two points”.
To obtain uniqueness one must add a term breaking the degeneracy, and that term is
again an input.
5.3
The difference from “unique stable fixed point”
Chapters 4 and 5 together give three statements of different strength. First: given a
potential, every orbit converges to a critical point (Chapter 3). Second: given a potential
and an initial value, the landing point is determined (Proposition 4.2). Third: the zerotemperature limit concentrates on the global minimum (Theorem 5.1). None of them
equals “unique stable fixed point”, which requires the global minimum set to be a single
point, an additional condition on the potential.
Proposition 5.2 (sufficient condition for uniqueness). If the global minimum set of Φ is
a single point and that point is non-degenerate, then the point is uniquely stable and the
zero-temperature limit is the point mass there. [Proved]
15

Meaning preserved: “unique” is written as three checkable conditions (global minimum,
single point, non-degenerate), so that it is no longer an adjective. Easily misread as:
satisfying the three gives physical uniqueness — the three govern mathematics only, not
whether the point corresponds to an observed value.
Proof. A single global minimum makes the zero-temperature limit a point mass (Theorem 5.1). Non-degeneracy makes the quadratic approximation near the point positive
definite, hence local stability. Uniqueness follows directly from the set being a single point:
every other critical point has larger potential value and is suppressed exponentially.
This proposition is the strongest statement about “unique” the paper can give. It
remains conditional: the conditions sit on the potential, and the potential is an input. It
therefore cannot be cited for “the potential is uniquely fixed by axioms”; it can be cited
only for “if the potential is given and satisfies the three conditions, the landing point is
unique”.
5.4
Boundaries of the chapter
Three boundaries must be stated. First, Theorem 5.1 requires Φ smooth and the manifold
compact; in the non-compact case one must add growth of the potential at infinity,
otherwise the measure may fail to normalise. Second, the zero-temperature limit is a
statement about measures and differs from the long-time behaviour of a single orbit: a
single orbit may stay trapped in a metastable state for a long time, its escape time given
by the third row of Table 5.1. Third, quantum effects are outside the chapter; if the
temperature falls to the scale of quantum degeneracy the Langevin equation itself fails
and the conclusion must be replaced.
5.5
Dissipation rate of the free energy
Theorem 5.1 starts from the invariant measure; this section starts from the dissipation
rate, and the two routes give the same conclusion. The second route is taken because the
dissipation rate is computable along a single orbit while a measure is a quantity on sets,
and the two are often conflated in interpretation.
Define the free energy as the integral of the density times the logarithm of the density
plus Φ/T. Differentiating in time along the Langevin dynamics, inserting the continuity
equation and integrating by parts gives the dissipation rate as minus the integral of the
density times the square of the gradient of (log density plus Φ/T). The integrand is
non-negative, so the free energy is non-increasing, with equality only when the density is
proportional to e−Φ/T.
Judgement (dissipation rate and entropy production are negatives of each
other). Under the setting above, the time derivative of the free energy equals minus
the entropy production rate; hence “free energy decreases” and “entropy production is
positive” are two statements of one fact. [Proved]
Meaning preserved: the physical description “the system is dissipating” is attached to a
computable integral, giving “how fast” a quantitative content. Easily misread as: entropy
production is always positive — with a non-gradient drift it can be negative, and then
the free energy is no longer a Lyapunov function.
Proof. The entropy production rate is the integral of the density times the square
of the gradient of (log density plus Φ/T), and the free energy derivative is its negative;
hence they are negatives of each other. The equality case follows from the integrand
16

vanishing identically.
The relation to Theorem 5.1 is that the former gives “it decreases” and the latter
“where it decreases to”. Only together do they form a complete picture of stability; citing
only the first reads as “if it decreases it will arrive”, citing only the second as “arrival is
independent of rate”.
A boundary: the derivation requires the density to be positive and sufficiently smooth,
so it does not apply with absorbing boundaries or singular drifts. In such cases the free
energy need not be a Lyapunov function, and P1 of Chapter 8 already lists “contains a
non-gradient drift” among the inputs to be refused.
A methodological self-limitation: every conclusion of this chapter presupposes a given
potential. Chapter 6 shows that this premise cannot be replaced by “the potential generates itself dynamically” — if the equation for the potential is itself a dynamical equation,
another potential is needed, and so on. The regress must stop somewhere, and where it
stops is the input.
6
Basins Are Not Determined by the Critical Point
Set
This chapter is the central limitation of the paper. The preceding three chapters show
that, given a potential, the flow converges, selects the global minimum, and jumps between wells with exponential lifetimes; this chapter shows that none of these can be
upgraded to “the potential is unique” or “the landing point is unique”. The failure is
concrete: two potentials with the same stable fixed-point set can send one and the same
initial value to different stable points.
6.1
Why one dimension hides the problem
In one dimension Proposition 4.2 gives a strong conclusion: the basin is decided entirely
by the position of the unstable point. So two one-dimensional potentials with the same
stable fixed points and the same unstable points have the same basins and the same
landing point. This explains a common illusion: in small examples every check passes,
because one dimension leaves no room for a basin to deform.
From two dimensions on, the boundary of a basin is a curve rather than a point.
The curve can bend, can deform from a straight line into one not parallel to the axes,
while the three fixed points do not move at all. That is the geometric content of the
counterexample below.
6.2
An explicit two-dimensional counterexample
Theorem 6.1 (the stable fixed-point set does not determine the basin). Let ε ∈(0, 1)
and define two families of potentials on the plane:
Φ0 = (x2 −1)2 + y2,
Φε = Φ0 + εxy2.
Then for every ε, the stable fixed-point set of Φε equals that of Φ0, namely the two points
(1, 0) and (−1, 0); yet there is an initial value converging to (1, 0) under Φ0 and to (−1, 0)
when ε = 0.9. [Proved]
17

Meaning preserved: the upper bound on the strength of “dynamical selection” is fixed at
“selection after the potential is given”, with a counterexample that can be substituted
into term by term rather than the empty sentence “different potentials give different
results”. Easily misread as: only an odd potential was chosen — the counterexample’s
potential is polynomial and analytic, the most ordinary class.
Proof. Four steps.
Step one, find the critical points. The gradient components are ∂x = 4x(x2 −1) + εy2
and ∂y = 2y(1 + εx). Setting the second to zero gives y = 0 or x = −1/ε. If y = 0, the
first vanishes for x ∈{0, 1, −1}. If x = −1/ε, the first vanishes for y2 = 4(1 −ε2)/ε4,
positive for ε < 1, giving two further points.
Step two, classify the five points. At (1, 0) and (−1, 0) the Hessian is diagonal with
entries 8 and 2(1 ± ε), both positive, so both are local minima. At (0, 0) the diagonal
entries are −4 and 2, indefinite, so a saddle. At the two extra points the determinant
equals −4ε2y2 < 0, so they are saddles too. The stable fixed-point set is thus exactly two
points, independently of ε.
Step three, the case ε = 0. The two coordinates decouple: y decays exponentially to
zero, and x follows the one-dimensional double well, so the initial value x = 0.01 > 0
converges to (1, 0) by Proposition 4.2.
Step four, the case ε = 0.9 with the same initial value (0.01, 1). In the strip |x| ≤0.01,
y ≥0.5, the x-velocity equals 4x(1 −x2) −εy2, bounded above by 4(0.01) −0.9(0.25) =
0.04 −0.225 = −0.185, strictly negative. The orbit therefore moves left inside the strip.
The y-velocity equals −2y(1 + 0.9x), of modulus at most 2.02y, so falling from y = 1 to
y = 0.5 takes at least 0.34 in time; during that time x decreases by at least 0.063 and has
crossed zero. Afterwards x < 0 with |x| < 1, both terms of the x-velocity are negative,
so x decreases monotonically towards a neighbourhood of (−1, 0), and since Φ decreases
along the flow the orbit stays bounded and converges to (−1, 0).
Together: the two potentials have exactly the same stable fixed-point set, and one
initial value lands on different stable points. The theorem follows.
6.3
Why the limiting argument fails
Remark 6.2 (the gap in “taking a limit so that critical points coincide”). If the counterexample were written as “the two potentials have coinciding critical points as the parameter tends to zero”, the argument would fail: for non-zero parameter the critical point
sets differ (two extra saddles appear), and the dependence of the basin on the parameter is discontinuous, so coincidence in the limit does not imply equal basins in the limit.
[Proved]
Meaning preserved: the way the counterexample works is changed from continuous deformation in a parameter to two fixed potentials and one fixed initial value, avoiding any
continuity assumption. Easily misread as: the extra saddles are far away and can be
ignored — they do not affect the comparison of fixed-point sets, but they show that the
premise “same critical point set” fails at non-zero parameter, so the statement must be
rewritten.
The remark records a substantive problem found when checking the original programme. The original form took the coefficient of the perturbation to zero and relied
on critical points moving continuously, but in fact two extra saddles appear at non-zero
coefficient and move to infinity as it tends to zero, a typical singularity crossing. In such
a case the limit of a basin as a set can jump, which is why Theorem 6.1 uses two fixed
18

potentials instead.
A finer reason: even pushing the extra saddles to infinity, the limit of the basin
boundaries need not equal the boundary of the limit. A sequence of sets has a lower and
an upper limit, and they may differ; the formulation of Theorem 6.1 avoids the entire
technical tangle and compares one initial value in two concrete systems.
6.4
How far “dynamical necessity” reaches
Chapters 3 to 6 together give a graded delimitation of “dynamical necessity”.
Table 6.1: Four grades of strength for dynamical necessity
grade
statement
holds?
basis
one
given potential and initial value, the landing
point is determined
yes
Theorem 3.1, Proposition 4.2
two
given the potential, the landing point lies in
the stable set
yes
Theorem 3.1 (convergence) and
Proposition 4.2 (one-dimensional
landing point)
three
potentials with the same stable set give the
same landing point
no
Theorem 6.1
four
a unique physical potential exists
no theorem
needs an independent existence and
uniqueness proof
Reading Table 6.1. Grades one and two are results of the preceding chapters, grade three
is refuted by Theorem 6.1, and grade four has no theorem at all. The basis of grade two
is Theorem 3.1 and Proposition 4.2 and may not be written as Theorem 5.1: the latter
concerns measure concentration in the zero-temperature limit, not the finite-time landing
point. Arguments of this family typically start from grade one, slide to grade four on
the word “necessarily”, and both intermediate jumps lack support. The four grades are
separated here so that each occurrence of “necessarily” can be located.
grade four
a unique physical potential exists
no theorem at all: existence and uniqueness of the potential are inputs
[no label]
this is where the programme wanted to arrive
grade three
same stable set ⇒same landing point
refuted: two polynomials, one initial value, two different landing points
[refuted]
Theorem 6.1, explicit and analytic
grade two
given the potential, the
landing point lies in the stable set
every orbit converges, and the stable set is known
[Proved]
convergence plus the
fixed-point count
grade one
given potential and initial
value, the landing point is determined
the closed form of the double well, or the general convergence theorem
[Proved]
Theorem 3.1, Proposition 4.2
one more claim, one less proof
the ladder is climbed in language, not in proof: grades one and two are theorems about a given potential; grade three is a counterexample; grade four has no statement, so the word “necessarily” cannot stand on it.
Figure 6.1: The four grades of dynamical necessity. The top rung is where the word “necessarily”
is used and where no theorem stands; the third is refuted by a two-dimensional polynomial.
19

6.5
What a basin boundary is
Theorem 6.1 compares basins, and a basin has a technical definition, given here because
the definition affects what “different basins” means.
In a gradient flow the basin of a stable point is the interior of its stable manifold.
The boundary consists of stable manifolds of unstable points: a point in one dimension,
a curve in two, a codimension-one submanifold in higher dimensions under the Morse–
Smale condition.
If the flow is not Morse–Smale (stable and unstable manifolds meeting nontransversally) the boundary need not be a submanifold and may be a fractal. The basin
is still defined as a point set, but its boundary has no smooth structure and talk of “the
shape of the basin” loses meaning.
Table 6.2: Three cases for a basin boundary
case
boundary structure
basin
open?
does Theorem 6.1 apply?
Morse–Smale
codimension-one submanifold
yes
yes
non-transversal
possibly fractal
yes
yes (compares point sets only)
degenerate critical point
boundary contains a continuum
yes
yes (stability needs a separate check)
Reading Table 6.2. The third column is “yes” throughout because a basin is by definition
open (the interior of the set converging to a point); the fourth is “yes” throughout because
Theorem 6.1 compares only which point one initial value reaches and does not rely on
regularity of the boundary. This matters: the strength of the counterexample does not
depend on whether the boundary is smooth.
Judgement (comparison of basins does not rely on boundary regularity). The
conclusion of Theorem 6.1 uses only that two orbits have different limit points and says
nothing about the structure of basin boundaries; hence it holds even for fractal boundaries. [Proved]
Meaning preserved: the conditions for the counterexample are pressed to a minimum (two
orbits compared), so that it is immune to technical disputes about boundary regularity.
Easily misread as: “different basins” must show as different boundary shapes — in fact
only the allegiance of one initial value need differ.
Proof. Step four of Theorem 6.1 follows a single orbit and shows it tends to two
different stable points under the two potentials. The tracking invokes no property of the
boundary, so the conclusion is independent of boundary structure.
Judgement (independence of a selection principle). Any scheme that turns “the
choice of potential” into a theorem must supply a selection principle not depending on
the data to be explained; the principle must be stated and tested independently and may
not be written as a corollary of the axioms. [Programmatic]
Meaning preserved: “the choice of potential” is lifted from an internal step of the reasoning
to a principle that must be itemised on its own, thus separated from “derived from
axioms”. Easily misread as: the principle may be picked afterwards — a principle picked
afterwards is a fit, not a principle.
The judgement carries the programmatic label because only the condition is given,
not a principle satisfying it. Such principles have been proposed in the literature, but
each either depends on an undefined quantity (entropy in a quantum-gravity setting,
for instance) or needs experiments that do not yet exist, so none reaches independent
testability.
One boundary: grade three failing does not mean that differences between potentials
20

are physically unimportant. On the contrary, it shows that the choice of potential is
part of the physical content and cannot be absorbed by the word “dynamics”. Turning
it into a theorem needs an independent selection principle, and that principle must itself
be statable, testable, and not a corollary of the axioms.
7
What the Two Numbers Actually Mean
This chapter handles the two numbers of records C1 and C2. They are measurements, not
theorems, and are handled differently: a theorem is judged by its proof, a measurement
by its stated convention. The same sentence under two conventions can differ by an order
of magnitude, and without the convention “agrees” and “disagrees” are empty words.
7.1
The hierarchy ratio: a position on a logarithmic scale
The original assertion was that the ratio of the slow to the fast time scale is about sixty.
Under the convention that time-scale and energy-scale ratios are reciprocal, this ratio
equals the natural logarithm of the Planck mass over some low-energy scale; sixty would
mean a ratio of about 1.14 × 1026.
Table 7.1 puts the logarithms of several common scales side by side, to see where sixty
falls.
Table 7.1: Logarithms of the Planck mass over several energy scales
low-energy scale
ratio
natural logarithm
weak boson mass, 80.4 GeV
1.52 × 1017
39.56
1 GeV
1.22 × 1019
43.75
electron mass, 0.511 MeV
2.39 × 1022
51.50
1 eV
1.22 × 1028
64.86
1 meV
1.22 × 1031
71.55
Reading Table 7.1. The third column rises monotonically and sixty falls between the
fourth and fifth rows. So “sixty” can be tuned out — just choose the low-energy scale
below the electron volt. That is not support but refutation: a number that can be shifted
to any value by choosing a scale cannot be evidence of a “theoretical output”.
Proposition 7.1 (tunability on a logarithmic scale). For any target value L there is a
low-energy scale whose ratio to the Planck mass has logarithm L, namely Λ = MPle−L.
Hence a statement “the logarithm equals some value” carries no constraint unless the
low-energy scale is specified. [Proved]
Meaning preserved: the tunability of an order-of-magnitude estimate becomes a formula, so that “the number matches” loses independent evidential standing. Easily misread as: tunability makes all order-of-magnitude estimates meaningless — it makes only
unspecified-scale estimates meaningless; with the scale specified they still mean something.
Proof. Solving ln(MPl/Λ) = L gives Λ = MPle−L, positive for every real L, so it is
always attained.
The proposition is elementary, but it moves the dispute to the right place: the question
is not whether sixty is right but which scale sixty corresponds to. The original programme
never answered the latter, so its number can be neither confirmed nor refuted and is
recorded as convention-unspecified.
21

7.2
The ratio of squared mass differences
The second assertion is that the ratio of squared mass differences equals the square of
21/77, that is 0.0744. On the observational side, the ratio of solar to atmospheric squared
mass differences is about 7.4×10−5/2.5×10−3 ≈0.030 in normal ordering, and about 33.8
in inverted ordering where numerator and denominator swap. The two orderings differ
by three orders of magnitude, so any comparison with observation must first specify the
ordering.
In normal ordering the ratio is 2.5. The deviation is not large but its direction is
definite: the prediction is too big. If the ratio is monotone in some parameter, tuning
can only make the deviation smaller or larger and cannot satisfy both orderings; if it does
not depend on parameters the deviation is fixed and structural.
Table 7.2: Three conventions for the ratio of squared mass differences
convention
value
ratio to the prediction
normal ordering
0.030
2.48
inverted ordering
33.8
0.0022
prediction
0.0744
1.00
Reading Table 7.2. The second row gives 0.0022, i.e. the prediction is two thousandths of
the observation; the first row gives 2.5 times. One prediction is judged oppositely under
two orderings, so “agrees or not” must carry the ordering. The original programme did
not, so neither its “agrees” nor its “disagrees” stands.
On uncertainty: the observational uncertainty of the squared mass differences is of
order one per cent, so a factor of 2.5 is far outside the error band; this is independent of
the ordering, and neither ordering gives 0.0744.
7.3
The standing of the two numbers
Under the grading of Chapter 2 both carry measured. Their function is not to confirm
or refute a mechanism but to pin one number each to the qualitative sentences “about
sixty” and “the ratio agrees”, turning them into checkable statements.
One limitation must be stated: neither number refutes the dynamical mechanism as
a whole. C1 refutes only the concrete estimate “equal to sixty”; C2 only the concrete
assertion “that single ratio agrees with observation”. The mechanism may hold while the
numbers are wrong, and the numbers may be right while the mechanism is wrong — they
are not on the same level.
One more layer: numerical correctness and structural correctness of an argument are
two things. Theorem 6.1 of Chapter 6 depends on no number, so even if both numbers
were tuned into agreement the theorem would still hold and the grade-three claim would
still fail.
Citations must keep this apart, otherwise one gets the misjudgement “the
numbers are fixed, so the problem is solved”.
7.4
Three explanations of a numerical disagreement
When a prediction disagrees with observation there are usually three explanations, with
different costs that may not be mixed.
First, the parameter values are wrong. If the prediction is continuous in a parameter,
the parameter can be tuned to the observation, at the cost of losing predictive standing
and becoming a fit; the word “prediction” then no longer applies.
22

Second, the mechanism lacks a link.
If the prediction depends on a step not yet
computed (a mixing angle or a renormalisation coefficient, say), that step can absorb the
deviation, at the cost that it must be computed and thereafter not adjusted; otherwise
this is the first case in disguise.
Third, the premise fails. If a premise the prediction rests on (a squared dimension,
a count) does not hold, the prediction collapses, and this is not a question of deviation.
Record C3 of the ledger is of this kind.
The judgement of this section must be registered separately: Theorem 6.1 is a structural counterexample whose statement contains no numerical input and yields no numerical prediction. The discussion of this chapter about the hierarchy ratio, the squared mass
difference and tolerance therefore has no logical relation to it; the two cannot support or
refute each other. Treating “insufficient stability” as a reason why “the numbers must
disagree”, or conversely treating “three orders of magnitude off” as evidence that “Theorem 6.1 is confirmed”, are both cross-domain citations. [Proved] (basis: the statement
and proof of Theorem 6.1 contain no numerical parameter.)
Table 7.3: The cost of the three explanations
explanation
what may be done
cost
saves predictive
standing?
tune parameters
change the numbers
the parameter becomes a fit
no
add a link
compute the missing term
it must be fixed once and for all
yes, conditionally
change the premise
replace the failed premise
the derivation is void
no
Reading Table 7.3. Only the second row preserves predictive standing, and under a strict
condition: the missing term must be computed and never adjusted afterwards. The first
and third rows both destroy it, differing only in how. The original programme reached
neither row on either number: it supplied no computable missing term and did not admit
a failed premise.
7.5
Three definitions of “the ratio of time scales”
The phrase “the ratio of the slow to the fast time scale” has at least three computable
definitions, with different and possibly widely different values. They are laid out here
because the recheckability of record C1 depends on choosing one first.
The first is a ratio of times: the time constant of the slow process over that of the
fast one. The second is a ratio of rates: the rate of the fast process over that of the slow
one, the reciprocal. The third is a logarithmic ratio: the natural logarithm of the ratio
of times, i.e. the number of levels.
The three are numerically about 1017, 10−17 and 39.56. They describe one fact, but
only the third is of the same order as the phrase “about sixty”. So whoever writes “the
ratio is about sixty” is using the third definition, the number of levels; without saying so,
a reader will take the first and be off by seventeen orders of magnitude.
Table 7.4: Three definitions of the time-scale ratio
definition
value
dimension
usual setting
ratio of times
about 1017
dimensionless
numerical simulation
ratio of rates
about 10−17
dimensionless
reaction rates
logarithmic ratio
39.56
dimensionless
the hierarchy problem
Reading Table 7.4. All three rows are dimensionless while the values differ enormously.
23

The fourth column says where each definition is current: simulation speaks of a ratio
of times, chemistry of a ratio of rates, and the particle-physics hierarchy problem of a
logarithmic ratio. Cross-domain citation goes wrong most easily here.
Judgement (the three definitions are interconvertible but not interchangeable).
Any two of the three convert by taking a reciprocal or a logarithm, but the
phrase “about sixty” holds only under the third; under the first two the same fact reads
1017 and 10−17. [Proved]
Meaning preserved: “sixty” is locked to the meaning “number of levels”, giving crossdomain citations a common coordinate. Easily misread as: the three are mere notation
— they differ by seventeen orders of magnitude, and mixing them voids any order-ofmagnitude discussion.
Proof. Convert directly from the definitions: the ratio of rates is the reciprocal of
the ratio of times, the logarithmic ratio its natural logarithm. The Planck-to-weak-boson
ratio is 1.52 × 1017, its reciprocal 6.6 × 10−18, its logarithm 39.56. Hence “sixty” is of the
same order only as the third row.
This proposition reinforces the conclusion of the chapter: record C1’s “39.56 and not
sixty” must be read as “the number of levels is not sixty”, not as “the ratio of times is
not sixty” — the ratio of times is nowhere near sixty, and saying it is not sixty carries no
information.
One sentence closes the chapter: each of the two numbers pins one sentence, and once
pinned one sees that neither sentence is evidence that the mechanism holds, while the
central limitation of the mechanism (Theorem 6.1) has nothing to do with them.
8
Pre-Registered Corollaries
This chapter turns the promises of the first seven chapters into pre-registered form: under
frozen rule R1, with a stated window and indicator, the prediction will appear as some
result. The use of that form is to write “refutable” as a concrete condition; without it
the conclusions of the paper are a set of comments.
8.1
Two machine-decidable corollaries
Corollary P1 (the numerical solution converges to the exact one). Under rule
R1, with window any time and indicator the maximal absolute error between the numerical and closed-form solutions of the double-well flow, the value will appear as monotone
convergence as the step shrinks; the criterion is that under a fourth-order Runge–Kutta
scheme the maximal error at a thousandth of the step is below 10−6; the criterion must
be stated with the scheme, since Euler at the same step reaches only the 10−3 level and
the same numerical threshold is not executable for it. [Proved]
Meaning preserved: the closed form is turned from decoration into a checkable benchmark, so that a numerical implementation can be judged right or wrong. Easily misread
as: monotone error means a correct scheme — monotone convergence is necessary, not
sufficient; a scheme may be inconsistent and still converge at fine steps.
Two classes of counterexample input must be refused: first, a = 0, where the double
well degenerates to a single well, the closed form still holds but “two stable points”
disappears and the comparison is meaningless; second, the initial value exactly zero, a
fixed point with no evolution and identically zero error, a “pass” that verifies nothing.
24

Corollary P2 (the logarithm of the hierarchy ratio). Under rule R1, with window
any time and indicator the natural logarithm of the Planck-to-weak-boson mass ratio,
the value will appear as 39.56 within half a unit; the criterion is a natural logarithm with
the scale taken as a mass. [Proved]
Meaning preserved: “about sixty” becomes a prediction with tolerance and convention,
so that right and wrong can be decided. Easily misread as: 39.56 is a theoretical value
— it is the logarithm of two external inputs, a measurement, not a derivation.
Two classes of counterexample input must be refused: first, mixing an energy-scale
ratio with a length-scale ratio, which flips the sign of the logarithm; second, replacing
the low-energy scale by the electron volt, where the logarithm becomes 64.9, about fifty
tolerances outside the range (deviation 25.3 against a tolerance of 0.5), showing how
sensitive the indicator is to the choice of scale.
8.2
One human adjudication and one undecidable item
Corollary S1 (the choice of potential needs human adjudication).
The step
needing human adjudication is “which potential is physical”. A machine can prepare
basin portraits and critical point tables for each candidate, but cannot choose for the
author. [Programmatic]
Meaning preserved:
“where does the potential come from” is marked as one nonautomatable human choice instead of being waved through as “given by axioms”. Easily
misread as: human adjudication is mere inconvenience — it is a logical gap that a
stronger machine does not remove.
The criterion is whether the chosen potential yields a checkable basin portrait; the
failure condition is that the choice depends on the data to be explained, at which point
adjudication degenerates into fitting.
Corollary U1 (the unique derivation of the information potential is undecidable). The claim that the information potential is uniquely derived from two axioms is
currently undecidable: its formal statement is missing, with neither domain nor expression, so it can be neither proved nor refuted. [Proved]
Meaning preserved: a claim with no formal statement is marked undecidable, which
blocks its use as a premise. Easily misread as: undecidable means “possibly true” — it
means “there is no decidable content”, not “truth value unknown”.
This carries proved because “the claim has no formal statement” is itself a checkable
fact, recorded in ledger C4, and not a to-do. The distinction matters: saying a claim
is undecidable is a meta-statement about it and can be true; saying the claim is true is
another matter.
Table 8.1: Status and failure conditions of the four corollaries
no.
type
criterion
failure condition
P1
machine-decidable
error below 10−6 at fine
step
a = 0 or zero initial value
P2
machine-decidable
logarithm 39.56 ± 0.5
scale below the electron volt
S1
human adjudication
basin portrait checkable
choice depends on the data to be explained
U1
undecidable
no formal statement
becomes decidable once a formal statement exists
Reading Table 8.1. The fourth column must be read together with the third: an entry
with a criterion and no failure condition is an entry with no criterion. U1 is the special
one: its failure condition is that the gap is filled, i.e. it is an entry that disappears as
work proceeds, which is exactly why it must be registered.
25

8.3
The common structure of the corollaries
All four have the form “under rule R1, within window W the indicator X will appear as
Y”. The three slots carry requirements: the window must be timeable (any time, or twelve
months), the indicator computable (defined, with units), the appearance comparable (a
tolerance or a binary criterion). With one slot missing a corollary degrades into a wish.
Of the four, P1 and P2 fill all three slots and are decidable; S1 lacks the appearance
slot (a verdict is not a number) and only a human can supply it; U1 lacks the indicator
slot (no computable quantity) and is undecidable. The three ways of missing correspond
to three remedies: supply a tolerance, supply a standard of adjudication, supply a formal
statement.
scriptable: the input is finite
not scriptable: not for want of power
P1
numerical versus closed form
step sequence, closed form, error sequence:
three finite lists
P2
the logarithm of the hierarchy ratio
two constants and one logarithm: finite by inspection
S1
which potential is physical
an undecided free choice: no finite input for a
script
U1
unique derivation of the potential
no input at all: the formal statement is missing
the line
finiteness decides the lane, not difficulty: a scriptable criterion must fix its
choices in advance, and once fixed the choice is no longer part of the criterion.
scriptable is not executed: records C1 and C2 hold hand computations, not script output.
Figure 8.1: The four corollaries split by finiteness of the input. P1 and P2 fill all three slots
and can be scripted; S1 carries an undecided choice and U1 has no formal statement, so neither
can be. The split is drawn by the input, not by difficulty, and being scriptable does not mean
having been run.
8.4
Criteria for five misreadings
The corollaries are for a checker, and the commonest failure of a checker is not miscalculation but misreading. Five misreadings are tabulated, each with a criterion executable
on the spot.
Table 8.2: Five misreadings and their criteria
misreading
shows up as
criterion
correct reading
existence read as
uniqueness
“the system must land on the
unique stable point”
is the stable set a single
point?
the theorem gives
convergence only
measure read as orbit
“at zero temperature it must be at
the global minimum”
is the conclusion about
measures?
a single orbit can be
trapped
same potential read
as same basin
“similar potentials give similar
results”
is there a
Theorem 6.1-type
counterexample?
same stable set is not the
same basin
logarithm read as
linear
“sixty and thirty-nine differ by
twenty”
was a logarithm taken?
a difference of twenty is
ten decades
measurement read as
theorem
“39.56 has been proved”
what is the label?
a measurement is
evidence, not theorem
Reading Table 8.2. Every criterion in the third column needs one check. The fourth
row is most often missed: a difference of twenty in the logarithm is a factor of about
26

five hundred million in the ratio, not “a little”. The misreading is common in orderof-magnitude discussion, where additive intuition about logarithms is mixed with linear
intuition.
8.5
Which half can be given to a machine
The four corollaries fall into two classes: P1 and P2 can be scripted, S1 and U1 cannot.
The line is drawn not by difficulty but by whether the input is finite.
The input of P1 is a step sequence and a closed form, the output an error sequence,
the decision a comparison; all three are finite, so a script can be written and checked line
by line. P2 is simpler still: two constants and one logarithm.
The input of S1 contains the undecided choice “which potential is physical”, and U1
has no input at all, having no formal statement. Neither can be scripted: not for want
of computing power but for want of input.
Table 8.3: Automation conditions for the four corollaries
corollary
finite input?
contains a free choice?
scriptable?
P1
yes
no
yes
P2
yes
no
yes
S1
no
yes
no
U1
no
yes
no
Reading Table 8.3. The rows split cleanly, with no intermediate case. The cleanliness
is no accident: a scriptable criterion must fix the choices in advance, and once fixed the
choice is no longer part of the criterion.
A self-limitation: scriptable is not the same as executed. The criteria of P1 and P2
can be written as scripts, but only the closed forms and constants were checked here and
no full script was run; records C1 and C2 hold hand computations, not script output.
This bears on the label: hand computation and script output both carry measured, but
they fail differently.
A boundary: only five classes are listed. Finer misreadings (taking an upper bound
for a stopping point, a necessary condition for a sufficient one) are scattered through the
chapter remarks and not repeated.
9
Summary, Ledger and Consistency Check
This chapter merges the 30 numbered statements of the preceding eight chapters into one
ledger, gives the criteria and the rules for moving between labels, lists what is unfinished,
states the citation closure and the delivery boundary, and finally runs six consistency
checks. No new conclusion is introduced: where the chapter disagrees with the preceding
eight, this chapter prevails.
9.1
The three labels and the total ledger
The labels are as in Chapter 1: proved means the statement and its conditions are closed
inside the paper and recomputable; programmatic means the direction is clear but one
link is missing, the gap being named item by item; measured means a number depending
on external data or a human reading, which must carry “evidence and not theorem”. Two
entries are measured, both from records C1 and C2; four are programmatic.
27

Table 9.1: Total ledger of the numbered statements (30 rows), part one: rows 1.1 to 5.3
no.
statement
label
basis or gap
1.1
a dynamical selection system is fixed by four
pieces of data
proved
Definition 1.1; with one missing the
flow is undetermined
1.2
the three tiers differ in strength and cannot
substitute
proved
the three criteria of Table 1.1
1.3
the identification convention does not enter
the ledger
proved
demarcation rule, Section 1.3
2.1
the three rules of R1 and no backfill
proved
rule book text and freezing date
2.2
C1: the hierarchy ratio is 39.56
measured
logarithms of two scales, external input
2.3
C2: the mass ratio is 0.0744
measured
about 2.5 times the observed central
value
2.4
C3: right arithmetic, wrong premise
proved
2.8025 correct, the square does not hold
3.1
an analytic flow converges to a single critical
point
proved
Theorem 3.1, three-step proof
3.2
analyticity cannot be dropped
programmatic
item-by-item check of an explicit
staircase missing
3.3
the Łojasiewicz exponent fixes the rate
proved
Proposition 3.3, three rates
4.1
the double-well flow has a closed form
proved
Theorem 4.1, logistic integral
4.2
one-dimensional basins are fixed by the
unstable point
proved
Proposition 4.2, sign invariance
4.3
convergence time depends on accuracy only
logarithmically
proved
formula and Table 4.1, 1.151 per decade
4.4
the premise for the value of a fails
proved
ledger C3, factor 3.3
4.5
the origin of a is not answered here
programmatic
needs an independent construction of
the potential
5.1
the zero-temperature limit concentrates on
the global minimum
proved
Theorem 5.1, Laplace’s method
5.2
uniqueness needs three extra conditions
proved
Proposition 5.2, global, single,
non-degenerate
5.3
the zero-temperature limit of an equal-depth
well is not a point
proved
Table 5.1, row two, uniform on two
points
Table 9.2: Total ledger of the numbered statements, part two: rows 6.1 to 8.4
no.
statement
label
basis or gap
6.1
the same stable set does not fix the basin
proved
Theorem 6.1, explicit
two-dimensional example
6.2
the limiting argument with coinciding critical points
fails
proved
Remark 6.2, singularity crossing
6.3
dynamical necessity has four grades
proved
Table 6.1, grade three refuted
6.4
the choice of potential needs an independent
principle
programmatic
a statable, testable principle is
missing
7.1
a logarithm without a stated scale is unconstraining
proved
Proposition 7.1, any value
attainable
7.2
the mass ratio needs a stated ordering
proved
Table 7.2, three orders apart
7.3
a numerical disagreement has three explanations
and three costs
proved
Table 7.3, only adding a link
saves it
7.4
the numbers are independent of Theorem 6.1
proved
the theorem contains no
numerical input
8.1
P1: the numerical solution converges to the closed
form
proved
criterion plus two refused inputs
8.2
P2: the hierarchy ratio is 39.56 ± 0.5
proved
criterion plus scale sensitivity
8.3
S1: the choice of potential needs human
adjudication
programmatic
no selection quantity inside the
frame
8.4
U1: unique derivation of the information potential
is undecidable
proved
no formal statement, ledger C4
Reading Tables 9.1 and 9.2. The columns are number, statement, label and basis or gap.
For the 24 proved rows the basis traces back to a concrete formula or construction (39.56,
0.0744, 2.8025, 1.151 per decade, the velocity bound −0.185); the four programmatic
rows name the missing link rather than writing “needs improvement”. Numbers carry a
decimal point matching the chapter, for easy reference.
28

Ch. 1
Ch. 2
Ch. 3
Ch. 4
Ch. 5
Ch. 6
Ch. 7
Ch. 8
3
2
2
2
1
4
1
3
3
1
4
3
1
one bar per chapter, one unit per statement
24
proved
statement and conditions closed
4
programmatic
one link missing, the gap named
2
measured
external data or
a human reading
Figure 9.1: The 30-row ledger by chapter and label: 24 proved, 4 programmatic, 2 measured.
Chapter 2 holds both measured rows, the hierarchy logarithm and the mass ratio; the four
programmatic rows sit one per chapter in 3, 4, 6 and 8, exactly where a link is missing. Chapters
1, 5 and 7 are wholly proved.
9.2
Criteria for moving between labels
Upgrading from programmatic to proved needs three things, none optional. First, the
gap is filled by a recomputable formula or lemma, not by rephrasing. Second, the new
link has its own citation closure, supported either by earlier lemmas or by an endpoint
in the literature. Third, the conditional depth is stated after upgrading; if it depends
on unproved assumptions the label may not be raised and the statement is recorded as
conditional.
Downgrading needs one of two things: the basis is overturned by recomputation, or an
external endpoint it relies on cannot be checked. There is one instance here: the original
form of Theorem 6.1 used “the perturbation coefficient tends to zero so that critical points
coincide”, withdrawn because at non-zero coefficient two extra saddles appear, replaced
by “two fixed potentials and one fixed initial value” (falsification record H-3). It belongs
to the first kind, and under rule R1-3 the trace of the failed construction is kept under a
new number.
The measured entries cannot be upgraded to proved, since their input is external
data, nor downgraded to programmatic, since they have definite criteria and raw output.
Measured is a third label, not a transitional one.
9.3
Unfinished items
Each of the four programmatic entries corresponds to one gap. First, analyticity cannot
be dropped (3.2) lacks an item-by-item check of an explicit staircase construction; only
the features are given, not the function and the orbit.
Second, the origin of a (4.5)
lacks a construction of the potential independent of the data to be explained. Third,
the principle of choosing the potential (6.4) lacks a selection principle that is statable,
testable and not a corollary of the axioms. Fourth, human adjudication (8.3) lacks an
29

automatable standard, and the paper judges it in principle non-automatable.
Two further items are not gaps but must be declared. First, quantum effects are outside Theorem 5.1: at temperatures down to quantum degeneracy the Langevin equation
fails and the conclusion must be replaced, so no claim is made in the quantum regime.
Second, the counterexample of Theorem 6.1 is one family of polynomial potentials, not
the universal statement “all potentials behave so”; the form is existential, not universal,
and the quantifier may not be inverted in citation.
9.4
Citation closure and delivery boundary
Citation closure is checked in order: all fourteen references appear at least once in the
body, and none appears only in the list. The key endpoints are: the Łojasiewicz inequality
and Simon’s extension from [1] and [2]; large deviations and the zero-temperature limit
from [3]; the standard treatment of the Fokker–Planck equation from [4]; the staircase
example in the smooth case from [5]; the general theory of gradient flows and stability
from [6] and [7]; the Langevin equation and numerical schemes from [8] and [9]; analyticity
on compact manifolds from [10]; the G2 physical background from [11] and [12]; the
observed central values from [13]; the classical treatment of metastable lifetimes from
[14].
The delivery boundary has six clauses.
First, the paper does not deny the value
of the dynamical framework, which yields computable criteria and estimable lifetimes.
Second, it does not claim that the Standard Model parameters are uniquely produced by
dynamics. Third, the conclusion of Theorem 3.1 is convergence, not uniqueness. Fourth,
the conclusion of Theorem 5.1 is measure concentration, not that a single orbit must
arrive. Fifth, Theorem 6.1 gives an existential counterexample, not a universal negation.
Sixth, the two measurements verify no theorem and refute no mechanism.
Note.
This paper is a settlement volume inside the series.
The read-only ledger of
Chapter 2, the falsification and correction record, and Appendices F and G are internal
trace configurations; the rest (Chapter 1, Chapters 3 to 8, Appendices A to E and H) is
mathematical content readable on its own. The conclusions are governed by the ledger
of Chapter 9, where every row carries its label and gap so that a reader can decide how
strongly to cite it. No external version is maintained, and no external review outcome is
used as a ground for rewriting.
Table 9.3: Consistency check (six items)
item
content
result
labels against the ledger
the 30 rows match the labels in the chapters one by one
consistent
recomputation of numbers
39.56, 43.75, 51.50, 64.86, 71.55, 0.0744, 2.8025 recomputed item
by item
consistent
uniform convention
the hierarchy ratio is a ratio of masses throughout
consistent
reference numbering
fourteen items, body and list in one-to-one correspondence
consistent
label discipline
the two measurements appear only in the ledger and Chapter 7
consistent
tense discipline
not_run and C4 are never cited in the perfect tense
consistent
Reading Table 9.3. The third item is the most important self-check: if the hierarchy ratio
is taken as a ratio of masses in one place and of lengths in another, the same assertion
differs by a sign and the whole logarithmic table fails. The fifth and sixth echo Chapter
2: measurements may not seep into theorems, and C4 may not be written as run.
30

9.5
The place of this volume in the series
This is Volume H, in charge of “what the dynamical layer can buy”. The three neighbouring volumes divide the work as follows.
Table 9.4: Division of work with the neighbouring volumes
volume
what it governs
relation to this paper
I
whether the information potential can be uniquely
derived from axioms
Chapter 6 supplies it with a counterexample
tool
J
whether η = ln 2 is necessary
no direct interface
0
stability criteria and tail bounds
this paper borrows its three-tier structure
Reading Table 9.4. The second row is a real interface: Volume I argues that the Lyapunov
function is not unique under monotone reparametrisation, this paper argues that the basin
is not fixed by the stable set, and the two are two sides of one kind of non-uniqueness,
citable to each other but not dependent. The third row says “no direct interface” because
the discussion of η belongs to the level of units and logic and does not intersect the flows
and potentials here; saying so prevents writing every volume of the series as supporting
every other.
A directional reminder: this paper borrows the three-tier structure (existence, selection, uniqueness) of Volume 0 but none of its theorems; an occurrence of “Volume 0
proved X, therefore this paper holds” would be a directional error. The three tiers are
restated here, not transcribed.
Falsification and correction record
This record lists the ideas refuted during construction, one line each, in the form “original
idea →mode of refutation →where it was capitalised”. The purpose is not confession
but to show which paths have been walked and closed, so that they need not be repeated.
H-1. Original: the ratio of the slow to the fast time scale is about sixty, giving quantitative support to the dynamical framework. →Refuted by: the natural logarithm of
the Planck-to-weak-boson mass ratio is 39.56; sixty would need a ratio of about 1026,
with no corresponding scale. →Capitalised as: Table 7.1 and Proposition 7.1, rewriting
“order-of-magnitude estimate” as “position on a logarithmic scale”, with the note that
an unspecified scale carries no constraint.
H-2. Original: the ratio of squared mass differences agrees with observation, supporting
the three-generation mechanism.
→Refuted by: the prediction is 0.0744 against an
observed central value of about 0.030, a factor of 2.5; under inverted ordering the gap is
three orders, so “agrees” needs an ordering first. →Capitalised as: the three conventions
of Table 7.2 and Section 7.3.
H-3. Original: use “the perturbation coefficient tends to zero so that the critical points
of two potentials coincide” to prove non-uniqueness of basins. →Refuted by: at non-zero
coefficient two extra saddles appear and move to infinity as it tends to zero, a singularity
crossing; the basin depends discontinuously on the parameter, so the limiting argument
fails. →Capitalised as: Theorem 6.1 restated as two fixed potentials with a fixed initial
value, with Remark 6.2 recording the gap in the old form.
H-4. Original: the stable fixed point of the double well is
√
3 times the golden ratio,
on the ground that the square of the effective dimension equals the square of three
times the golden ratio. →Refuted by: the global dimension squared of that product is
10 + 10φ ≈26.18 against 7.854, a factor of 3.3; the arithmetic is right and the premise
31

does not hold. →Capitalised as: ledger C3 and Section 4.4, where a is marked as a free
parameter.
H-5. Original: the zero-temperature limit gives a unique landing point. →Refuted by:
for an equal-depth double well the limit is the uniform measure on two points, not a
point mass; uniqueness needs the two extra conditions “global minimum set is a single
non-degenerate point”. →Capitalised as: the three conditions of Proposition 5.2 and the
second and third rows of Table 5.1.
H-6.
Original: convergence time is a fixed number set by the structure of the system, usable for comparing fast and slow.
→Refuted by: the closed form gives τ =
ln(ratio/δ)/(2γa2), depending on accuracy only logarithmically; each decade of accuracy
adds only 1.151. →Capitalised as: Table 4.1 and Section 4.3, turning “time” into “time
together with a tolerance”.
H-7. Original: analyticity is a technical assumption and smoothness suffices. →Refuted
by: in the smooth case a staircase example exists, with an orbit of infinite length inside
a compact set and a limit set that is not a single point. →Capitalised as: Remark 3.2
carrying the programmatic label, with “the potential is analytic” written as the tacit
premise of the time-scale discussion in Chapter 7.
9.6
Unifying the exponent bookkeeping
Chapters 3, Appendix C and two tables used the Łojasiewicz exponent in three slightly
different ways; this section merges them into one convention and gives examples checkable
on the spot.
The three places are the dichotomy of Proposition 3.3, the integrated
exponent of Appendix C and the formula of Table C.1. All point at one quantity, the
decay exponent of Φ minus its limit, but write it differently when θ > 1
2.
The unified convention is a single line: let u = Φ −Φ∞; then u decays with exponent
1/|1 −2θ|. At θ = 1
2 the expression diverges and exponential decay e−cτ takes over; for
θ < 1
2 the exponent is 1/(1 −2θ); for θ > 1
2 it is 1/(2θ −1). The branches meet at θ = 1
2,
where the exponent tends to infinity from both sides, consistent with the “infinitely fast”
reading of exponential decay.
Why must θ > 1
2 be written separately? Because Section 3.5 gives θ = (m −1)/m
with m the degree of the lowest homogeneous term: m = 2 gives one half, m = 4 three
quarters, m = 6 five sixths. So whenever a critical point is degenerate, θ lies above one
half, not below. A statement with only the two branches “below” and “equal” would
omit exactly the branch most used here.
Check one: θ =
3
4.
Then |1 −2θ| =
1
2, the exponent is 2, so u decays like s−2.
This is what the second row of Table 3.2 states; an earlier “exponent one” came from
miscomputing 1/(2θ −1) as 1/(2θ).
Check two: θ = 5
6. Then |1 −2θ| = 2
3, the exponent is 1.5, so u decays like s−1.5. The
third row of the table earlier read “exponent two”, also too low. After both corrections
the table and the formula of Table C.1 agree row by row.
Check three: θ = 1
2. Then |1−2θ| = 0, the power formula fails, and the dual differential
inequality gives du/u proportional to time, so u decays like e−cτ. This is the first row of
Table C.1, with c depending on the second derivative of the potential at the minimum.
One boundary: the exponents above describe the decay of u, the function value, not
of the distance between orbit and limit point. The two agree in order only in the nondegenerate case; in the degenerate case distance converts through the 1/m-th power of
u, and the exponent is multiplied by 1/m. The reading note of Appendix C says so;
32

the formula is written here to prevent the two exponents being mixed in cross-chapter
citation.
H-8. Original: the potential can be generated by the dynamics itself, closing the gap “the
potential is an input”. →Refuted by: if the equation for the potential is itself dynamical,
another potential is needed, and the regress does not terminate; where it terminates is
the input. →Capitalised as: the boundary statement of Section 5.4 and the four grades
of Section 6.4, writing “the regress must stop” as a structural limitation.
Self-limitation. The eight records fall into three classes by type of failure. The first
is miscalculation, two records (H-1, H-2), decided by recomputation without any new
construction. The second is a false premise, one record (H-4), where the arithmetic is right
and the object it names does not exist, the hardest class to self-check because it passes
the test “compute it again”. The third is argumentative structure, five records (H-3, H-5,
H-6, H-7, H-8), where every step holds and the whole does not, or the conclusion outruns
the premises. The three classes are checked differently: the first by recomputation, the
second by asking whether the named object exists, the third by taking the conclusion
apart layer by layer and checking quantifiers and conditions. Five of the eight belong to
the third class, and that proportion itself shows where the main risk of this kind of work
lies.
References
[1] Łojasiewicz, S. “Une propriété topologique des sous-ensembles analytiques réels.” In
Les Équations aux Dérivées Partielles, 87–89. Paris: CNRS, 1963.
[2] Simon, L. “Asymptotics for a class of non-linear evolution equations, with applications to geometric problems.” Annals of Mathematics 118, no. 3 (1983): 525–571.
[3] Freidlin, M. I., and A. D. Wentzell. Random Perturbations of Dynamical Systems.
2nd ed. New York: Springer, 1998.
[4] Risken, H. The Fokker–Planck Equation: Methods of Solution and Applications. 2nd
ed. Berlin: Springer, 1996.
[5] Palis, J., and W. de Melo. Geometric Theory of Dynamical Systems: An Introduction.
New York: Springer, 1982.
[6] Arnold, V. I. Geometrical Methods in the Theory of Ordinary Differential Equations.
2nd ed. New York: Springer, 1988.
[7] Absil, P.-A., R. Mahony, and R. Sepulchre. Optimization Algorithms on Matrix Manifolds. Princeton: Princeton University Press, 2008.
[8] Pavliotis, G. A. Stochastic Processes and Applications: Diffusion Processes, the
Fokker–Planck and Langevin Equations. New York: Springer, 2014.
[9] Kloeden, P. E., and E. Platen. Numerical Solution of Stochastic Differential Equations. Berlin: Springer, 1992.
[10] Jost, J. Riemannian Geometry and Geometric Analysis. 6th ed. Berlin: Springer,
2011.
33

[11] Atiyah, M., and E. Witten. “M-theory dynamics on a manifold of G2 holonomy.”
Advances in Theoretical and Mathematical Physics 6, no. 1 (2002): 1–106.
[12] Acharya, B. S., and E. Witten. “Chiral fermions from manifolds of G2 holonomy.”
arXiv:hep-th/0109152, 2001.
[13] Particle Data Group. “Review of particle physics.” Physical Review D 110, no. 3
(2024): 030001.
[14] Hanggi, P., P. Talkner, and M. Borkovec. “Reaction-rate theory: fifty years after
Kramers.” Reviews of Modern Physics 62, no. 2 (1990): 251–341.
[15] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure 0: The Principle of Algebraic Stability — The Ultimate Form of Physical
Laws. Zenodo. https://doi.org/10.5281/zenodo.24877665.
[16] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure A: The Necessity of G2 Manifolds — From Self-Referential Dynamics to
Exceptional Holonomy. Zenodo. https://doi.org/10.5281/zenodo.24878178.
[17] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure B: The Geometric Origin of Three Fermion Generations. Zenodo. https:
//doi.org/10.5281/zenodo.24881187.
[18] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure C: Information-Algebraic Dynamics and the Emergent Uniqueness of G2
Manifold Compactification. Zenodo. https://doi.org/10.5281/zenodo.24882958.
[19] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure D: From Information Phase Transitions to Three Fermion Generations.
Zenodo. https://doi.org/10.5281/zenodo.24883486.
[20] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological Structure E: The Arithmetic Necessity of Three Fermion Generations. Zenodo.
https://doi.org/10.5281/zenodo.24883596.
[21] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure F: The η16 Index Rigidity Criterion. Zenodo. https://doi.org/10.5281/
zenodo.24908806.
[22] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure G: Information Dynamics and Vacuum Selection — From the String Landscape to the Necessity of a Unique Geometric Structure. Zenodo. https://doi.org/
10.5281/zenodo.24909032.
Appendix A. Table of Symbols
This appendix lists the symbols used repeatedly.
Where the body defines a symbol
differently on first use, the body prevails.
34

Table A.1: Principal symbols
symbol
meaning
first occurrence
M
compact analytic manifold
Definition 1.1
Φ
real analytic potential
Definition 1.1
g
Riemannian metric
Definition 1.1
x0
initial value
Definition 1.1
∇Φ
gradient of the potential
Chapter 1
a
position of the minima of the double well
Theorem 4.1
γ
stiffness of the double well
Theorem 4.1
T
temperature (half the noise strength)
Theorem 5.1
∆Φ
potential difference between a local and the global minimum
Theorem 5.1
θ
Łojasiewicz exponent
Proposition 3.3
δ
target relative deviation
Section 4.3
ε
perturbation coefficient of Theorem 6.1
Theorem 6.1
Reading Table A.1. Note the last row: ε has exactly one meaning here, the perturbation
coefficient, and is never used for “error”; errors are always written as maximal absolute
error or deviation. Symbol reuse is a common source of confusion in texts of this kind,
and is fixed here.
Appendix B. Integral Detail of the Double-Well Flow
The proof of Theorem 4.1 uses one substitution. Put u = D2; then ˙u = 2D ˙D, and
substituting ˙D = −γD(D2 −a2) gives ˙u = −2γu(u −a2).
This is a logistic-type equation. Separating variables gives
du
u(u −a2) = −2γ dτ.
The left side decomposes into partial fractions as
1
a2

du
u −a2 −du
u
!
,
and integrating gives
ln u −a2
u
= −2γa2τ + const.
The constant follows from the initial value: const = ln

(u0 −a2)/u0

. Solving back gives
u =
a2
1 +
 a2
u0
−1
!
e−2γa2τ
,
which is the closed form of Theorem 4.1.
Two checks. First, at τ = 0 the expression returns u = u0 by substitution, as it
should. Second, as τ →∞, u →a2, consistent with the two stable points; if u0 < a2 the
ratio term is negative, the denominator is less than one, and u approaches a2 from below,
likewise consistent.
Appendix C. The Two Rates of the Exponent
The derivation of Proposition 3.3 takes one step: integrate the Łojasiewicz inequality
along the orbit. Suppose |Φ −Φ∞|θ is bounded by a constant times the gradient norm.
35

Writing the gradient norm as the derivative of arc length with respect to time gives
dt ≥
1
C
|Φ −Φ∞|θ
|∂τ(Φ −Φ∞)| dτ.
Integrating gives that the |1 −2θ|-th power of Φ −Φ∞is inversely proportional to time:
1 −2θ when θ < 1
2, and 2θ −1 when θ > 1
2; at θ = 1
2 the relation becomes exponential
and the power formula may not be used.
Table C.1: Exponent and rate
exponent θ
form of decay
typical case
1
2
exponential, e−cτ
non-degenerate minimum
0 < θ < 1
2
polynomial, τ −1/(1−2θ)
degenerate minimum
θ > 1
2
polynomial, τ −1/(2θ−1)
higher-order degenerate minimum
θ →0
arbitrarily slow, no uniform rate
staircase flatness
Reading Table C.1. The second column describes the decay of Φ minus its limit, not
of the distance between orbit and limit point; the two agree in order only in the nondegenerate case. Applying exponential decay directly to the distance goes wrong in the
degenerate case.
A technical note: at θ =
1
2 the formula gives exponential decay with a prefactor
depending on the second derivative of the potential at the minimum; for θ < 1
2 it gives
polynomial decay with exponent 1/(1 −2θ); for θ > 1
2 again polynomial, with exponent
1/(2θ −1). The last row is the limiting case, where no uniform rate function exists and
each example must be analysed separately.
Appendix D. Full Table of Critical Points for Theorem
6.1
This appendix lists the five critical points of Theorem 6.1 with their types, for item-byitem checking. The potential is Φ0+εxy2, with gradient components ∂x = 4x(x2−1)+εy2
and ∂y = 2y(1 + εx).
Table D.1: Types of the five critical points (0 < ε < 1)
position
type
Hessian determinant
remark
(1, 0)
local minimum
16(1 + ε)
positive definite
(−1, 0)
local minimum
16(1 −ε)
positive definite
(0, 0)
saddle
−8
indefinite
(−1/ε, y∗)
saddle
−4ε2y2
∗
y2
∗= 4(1 −ε2)/ε4
(−1/ε, −y∗)
saddle
as above
symmetric to the previous row
Reading Table D.1. Rows one and two have positive determinant and positive diagonal
entries, hence minima; row three has diagonal entries of opposite sign, hence indefinite;
rows four and five have negative determinant, hence saddles. The stable fixed-point set
is exactly the first two rows, independently of ε — that is the technical content of “same
stable set”.
On the position of rows four and five: as ε →0 the abscissa −1/ε tends to minus
infinity and the ordinate ±y∗diverges like ε−2. The two points are therefore invisible in
any bounded region for small ε, but they always exist in the count of critical points and
cannot be deleted.
36

Appendix E. Numerical Table of Convergence Times
From the formula of Section 4.3, τ = ln(ratio/δ)/(2γa2). With the ratio term equal to
one, the table gives values at three stiffnesses.
Table E.1: Convergence time against accuracy and stiffness
target deviation δ
γa2 = 0.1
γa2 = 1
γa2 = 10
10−1
11.51
1.151
0.115
10−2
23.03
2.303
0.230
10−3
34.54
3.454
0.345
10−6
69.08
6.908
0.691
Reading Table E.1. Down any column each row adds a constant (the first-row value
of that column); along any row each column divides by ten. The former is logarithmic
dependence on accuracy, the latter inverse dependence on stiffness. Together they show
that stiffness fixes the scale and accuracy fixes the additive term, and neither replaces
the other.
One boundary: the table assumes the ratio term equals one, i.e. the initial distance
from the minimum is of order a2. If the initial value is very close to the minimum the
logarithm is negative and the time negative, which means “already within tolerance”, not
time running backwards; the formula should be read as zero in that case.
Appendix F. Raw Output of the Ledger
This appendix transcribes the raw output of the four records of Chapter 2. Numbers and
units are transcribed unchanged.
Table F.1: Raw output of the four records
no.
input
raw output
verdict
C1
1.22 × 1019 GeV, 80.4 GeV
39.56
not equal to sixty
C2
21, 77
0.0744
2.5 times the observation
C3
1.7320508, 1.618034
2.8025
arithmetic right, premise wrong
C4
no formal statement
not run
undecidable
Reading Table F.1. The third column is raw output without interpretation; interpretation
sits in the fourth. The division is required by the second rule of the ledger: write the
number first, the verdict second, so that the verdict cannot influence the record.
Appendix G. Record Status and Labels
Table G.1: Status and label of the four records
no.
status
label
in the ledger?
C1
run
measured
yes (2.2)
C2
run
measured
yes (2.3)
C3
run
proved
yes (2.4)
C4
not_run
unlabelled
no
Reading Table G.1.
The fourth column asks whether the record enters the ledger of
Chapter 9. C4 does not, because an unrun check does not constitute a statement; but
37

its unrun status is itself registered in Chapter 8 as U1, a proved meta-statement. The
two places do not conflict: what stays out of the ledger is the assertion “the information
potential has some form”, while what enters it is the fact “that assertion has no formal
statement”.
Appendix H. Terminology in Parallel
Several pairs of near-synonyms must be kept apart, or citations will run statements of
different strength into one sentence.
Table H.1: Six pairs of near-synonyms
term A
term B
difference
usage here
converge
arrive
limit sense versus arrival in finite time
always “converge”
stable set
basin
a set of points versus the region belonging to a
point
separate, never swapped
global minimum
local
minimum
smallest potential value versus smallest in a
neighbourhood
Theorem 5.1 uses global
only
measure
concentration
orbit must
arrive
probabilistic sense versus a single orbit
Theorem 5.1 speaks of
measures only
difference of
logarithms
difference of
ratios
additive versus multiplicative difference
always stated in Chapter 7
undecidable
unknown
no decidable content versus truth value pending
U1 says undecidable
Reading Table H.1. What the six pairs share is looking synonymous while differing in
strength. The first and fourth are most often confused: saying “the measure concentrates
on the global minimum” as “the orbit must reach the global minimum” swaps a probabilistic statement for a dynamical one, and the latter is false in finite time. The fifth
matters especially in the logarithmic tables of Chapter 7: a difference of twenty in the
logarithm is a factor of about five hundred million.
Appendix I. Recomputation of Exponents and Tolerances
This appendix recomputes the six groups of numbers used in the body and in Appendix
C. Each group gives input, formula and result, without commentary.
Group one, the hierarchy ratio. Input: Planck mass 1.22 × 1019 GeV and weak
boson mass 80.4 GeV. The ratio is 1.52 × 1017 and its natural logarithm 39.56. Using
1.22 × 1019 over 1 GeV gives 43.75; over 1 eV, 64.86.
Group two, the tolerance multiple. Indicator 39.56 with tolerance 0.5; replacing
the low-energy scale by the electron volt gives 64.86, a deviation of 25.3, which divided
by 0.5 gives 50.6. So “about fifty tolerances out”, not twelve.
Group three, the ratio of squared mass differences. 21/77 = 0.2727, squared
gives 0.0744; the observation 7.4 × 10−5 over 2.5 × 10−3 gives 0.0296; the ratio of the two
is 2.51. In inverted ordering, 2.5 × 10−3 over 7.4 × 10−5 gives 33.8.
Group four, the fixed-point value.
√
3 = 1.732051 times the golden ratio 1.618034
gives 2.8025; the square of three times the golden ratio is 7.854, while 10 + 10φ = 26.18,
and the ratio of the two is 3.33. Right arithmetic, wrong premise.
Group five, the additive term in the convergence time. Each decade of accuracy adds ln 10/(2γa2); with γa2 = 1 this is 1.151, with 0.1 it is 11.51, with 10 it is 0.115.
Tables 4.1 and E.1 share this source.
38

Group six, the velocity bound of the counterexample. With ε = 0.9, |x| ≤0.01
and y ≥0.5, the x-velocity is at most 0.04−0.225 = −0.185; falling from y = 1 to y = 0.5
takes at least 0.343 in time; in that interval x decreases by at least 0.063, enough to cross
zero. The four factors check by multiplication and agree with step four of Chapter 6.
Acknowledgement. The writing of this paper benefited from continuous correction
in internal series discussions; where it conflicts with the ledger, Chapter 2 prevails, not
narrative convenience.
Author’s statement. All numbers in the text can be recomputed from the formulas
given; anything not run is marked not_run in the ledger and is never narrated in the
perfect tense.
Remark.
The translation of this article was done by Deepseek, and the mathematical modeling and the literature review of this article were assisted by Deepseek.
Please
visit https://github.com/cangzeng/agent-math-ledger and https://github.com/
cangzeng/agent-physics-ledger to find more open questions. Comments and discussion are welcome!
39
