<!-- text track of attachments/Algebraic Stability and Cosmological Structure I - Axiomatic Derivation of the Information Potential and the Topological Necessity of Causal Priority.pdf
     sha256(pdf) = 56d2d54ec2725b4cfd7de47f75371eeb0f70d15f8ea888b775192b3f430d1cbc
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume I of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure I:
Axiomatic Derivation of the Information Potential
and the Topological Necessity of Causal Priority
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
6 December 2026
Abstract
This paper tests a central claim: that the information potential is not an extra assumption but a necessary consequence of two axioms, information conservation and
computability, so that the prime mover of the dynamical layer has been eliminated.
The test has two halves. The half that can be made rigorous consists of three theorems. First, the free energy is a strict Lyapunov function of the Fokker–Planck
equation, with dissipation rate equal to the integral of the squared gradient of the
relative entropy, so that “the system is dissipating” becomes a computable identity.
Second, the Lyapunov function is not unique under monotone reparametrisation:
if Φ is a Lyapunov function then so is ψ ◦Φ for any strictly increasing ψ vanishing at zero, so “the unique potential” is a pseudo-proposition, and uniqueness can
hold at most at the level of equivalence classes. Third, the orbits of a gradient
flow depend on the metric: the same potential under two metrics gives different
trajectories, and only the family of level sets is invariant. The other half concerns
the second half of the title: causal priority does have a topological necessity, but
that is the content of the Malament-type theorem — the causal order determines
the conformal geometry, not the volume, and yields no potential; reading “causal
order fixes the conformal class” as “information conservation fixes the information
potential” merges two different propositions. Chapter 6 also shows that the correct
statement of thermodynamic gravity is “the entropy–area relation gives the field
equations”, likewise not “information conservation gives the information potential”.
The conclusion: the information potential can be constrained, not uniquely derived;
the arbitrariness of the dynamical layer is not removed but renamed. Chapter 2
is a read-only ledger under frozen rules, with one record actually run and its raw
output attached and one marked not_run; Chapter 9 gives the total ledger of 30
numbered statements, of which 25 are proved, 4 programmatic and 1 measured.
Keywords: Lyapunov function; free energy; Fokker–Planck equation; relative entropy;
gradient flow; causal order; conformal geometry; thermodynamic gravity; non-uniqueness
1
Three Objects and Two Kinds of Claim
This chapter states no theorem. It fixes the three objects used by the next five chapters:
potential, flow, causal order. The reason is that disputes in this kind of argument mostly
arise when the three objects are treated as one.
1

1.1
Potential, flow, causal order
Definition 1.1 (the three objects). The potential is a real-valued function Φ on a
manifold; the flow is the gradient flow ˙x = −∇gΦ determined by Φ and a metric; the
causal order is the partial order on spacetime given by time reachability. The three belong
to different structures: a potential is a function, a flow is a vector field, a causal order is
a partial order. [Proved]
Meaning preserved: the three are named apart, so that “A yields B” must say which kind
each of A and B is. Easily misread as: potential and causal order sit on the same level —
the former is a function, the latter a partial order, and their mathematical types differ.
The relations can be sketched as two chains. The first is “potential plus metric gives
the flow”, the content of Chapter 5; the second is “causal order gives the conformal class”,
the content of Chapter 6. The chains run in different directions, have different sources,
and do not join: the endpoint of the second is a conformal class of metrics, not a potential.
A common claim merges the two into one chain: information conservation gives the
causal order, the causal order gives the geometry, the geometry gives the potential. Every
step of that chain needs its own proof, and at present only the second has a theorem (of
Malament type); the first and third have none.
1.2
Two kinds of claim: derivable and constrainable
On the origin of the potential, “derived from axioms” has two readings of different
strength, which must be separated first.
The strong reading: there is a set of axioms such that the potential satisfying them
is unique. This is a universal-plus-unique proposition, and one counterexample refutes it
— two different potentials satisfying the same axioms. Chapter 4 supplies exactly such
a counterexample.
The weak reading: there is a set of axioms such that the potentials satisfying them lie
in a characterisable set. This is a constraint claim, refuted by showing the set too wide
or too narrow. The paper does not refute the weak reading; it points out that it is the
only form that currently stands: the potential can be constrained to an equivalence class.
Table 1.1: Strength and mode of refutation of the two kinds of claim
claim
form
mode of refutation
verdict here
strong
reading
a unique potential satisfies the axioms
one pair of counterexamples
fails (Chapter 4)
weak
reading
the potentials satisfying the axioms form a
characterisable set
must show the set too wide
or too narrow
holds (equivalence
class, Chapter 4)
Reading Table 1.1. The rows differ not in wording but in quantifier: the strong reading
quantifies “unique”, the weak one “belongs to a set”. Refuting the strong reading needs
a construction; supporting the weak one needs a characterisation. The paper completes
the former and partly the latter.
1.3
Three labels and the identification convention
Every numbered statement carries one of three labels.
Proved means the statement
and its conditions are closed inside the paper and recomputable; programmatic means
the direction is clear but one link is missing, the gap being named; measured means a
2

number depending on external data or a human reading, which must carry “evidence and
not theorem”.
Physical interpretation paragraphs carry no label, because they are not statements
but identification conventions: conventions reading a mathematical object as a physical
quantity. Attaching proved to an identification convention is the commonest way this
kind of argument overreaches; the formal act of “no label” keeps it out of the ledger.
One boundary: although identification conventions stay out of the ledger, each must
have a falsification condition. Every identification here comes with an executable falsification condition written in place; an identification without one is rhetoric, not a convention.
1.4
What this paper does not claim
Three negative statements, placed first so that they are not taken as tacit premises of
the conclusions.
First, the paper does not deny that the free energy is a real, computable functional
with a definite dissipation rate. All of Chapter 3 shows how substantial it is.
Second, it does not deny the foundational place of causal order in geometry. The
Malament-type theorem of Chapter 6 is a hard result; only its over-interpretation is
opposed.
Third, it does not claim that the potential cannot be constrained. On the contrary,
the equivalence-class characterisation of Chapter 4 is a constraint; what is opposed is
calling a constraint uniqueness.
1.5
Four possible links among the three objects
Pairing the three objects in ordered pairs gives six directed links, of which only four
matter here because they are the ones usually cited. Listing the four with their status
gives the word “chain” a concrete referent.
Link one: potential plus metric gives the flow. This is Theorem 5.1 of Chapter 5 and
holds. Link two: the flow gives the landing point. This is the conclusion of Chapter 4 and
of the neighbouring volume, and holds once an initial value is given. Link three: causal
order gives the conformal class. This is Theorem 6.1 of Chapter 6 and holds. Link four:
the conformal class gives the potential. There is neither a theorem nor a construction.
Table 1.2: Status of the four links
link
content
status
chapter
one
potential plus metric gives the flow
theorem
Chapter 5
two
flow plus initial value gives the landing point
theorem
Chapter 4
three
causal order gives the conformal class
theorem
Chapter 6
four
conformal class gives the potential
none
not given
Reading Table 1.2. The first three rows are theorems, the fourth is not. The distribution
says: stringing the three theorems together takes one either from potential to landing
point or from causal order to conformal class; the two chains break at “conformal class
to potential”. That break is exactly what the original claim needed.
Two further links are not of interest: potential gives causal order, and flow gives causal
order. The first would read a scalar function as a time-reachability relation, the second
would reconstruct a partial order from orbits; neither has a known general construction
and neither bears directly on the subject, so they are not developed.
3

A methodological remark: once the links are listed one by one, a claim of the form
“this theory follows from axioms” can be rewritten as “which links are proved and which
are not”. The rewrite does not settle the dispute, but it makes it locatable.
1.6
A diagram of the three objects
Drawing the three objects once shows the four possible derivation directions and which
of them are blocked. Only the relations are drawn; no proof is repeated.
potential
Φ : M
→R
a function
flow
˙x = −∇gΦ
a vector field
causal order
x
⪯
y
a partial order
conformal class
[g]
a class of metrics
plus a metric
(Thm 5.1)
Malament type
(Thm 6.1)
blocked:
no theorem,
no construction
blocked: no formal statement, no derivation
every blocked arrow points at the potential: the free energy already contains it, the conformal factor leaves it
free, and changing it does not change causal structure. What is denied is not the potential but its back-derivation.
Figure 1.1: The three objects and four derivations. Two arrows are theorems, two are blocked,
and both blocked ones point at the potential.
From the free energy towards the potential: blocked, because the definition of the free
energy already contains the potential and the identity holds for any potential (Proposition 3.2). From causal order towards the potential: blocked, because causal order fixes
only the conformal class and the conformal factor is free (Theorem 6.1). From the potential towards the free energy: open; this is the usual direction of construction and the
reason thermodynamic language can be used at all. From the potential towards causal
order: blocked, because changing the potential does not change causal structure, which
is given by the metric.
Reading. Only the third direction is open, and it is the one that starts from the potential.
This explains the structure of the paper: every blocked direction points at the potential,
so the paper does not deny the potential but denies that it can be back-derived.
Finally the boundary of the framework: it says which chains exist, not which ought
to exist. The latter is a value judgement and outside its scope. A reader who finds the
4

paper negative has usually read “not proved” as “does not exist”; the paper always writes
“not seen”, and the wording is deliberate.
One sentence closes the chapter: three objects belong to three structures, two kinds
of claim have different strength, and three labels each cover their own ground. The next
five chapters unfold on this frame.
2
The External Ledger and the Machine-Checked
Record
This chapter is a read-only ledger. The rules are frozen first, the records listed one by
one, and anything unrun is marked; nothing may be written in afterwards. The chapter
is not revised later: where a wording in the body conflicts with it, this chapter prevails.
2.1
The rule book
Rule book R1 was frozen on 5 December 2026 and does not change afterwards. It has
three rules.
First, only a check actually run with raw output preserved may be written as run; any
recomputation, enumeration or numerical construction not executed is marked not_run,
and words such as “verified”, “machine-checkable” or “passed” may not appear in the
body.
Second, every record must state input, mode of execution, raw output, verdict and
opportunity cost. Opportunity cost means the checks forgone in order to run this one,
and prevents selective execution that reports only favourable results.
Third, a record once written may not be backfilled or overwritten after a retry. A
failure is kept as a record under a new number.
2.2
The record table
Record C1.
The object checked is monotonicity of the free energy along Langevin
dynamics. Input: a one-dimensional Ornstein–Uhlenbeck process, temperature 0.5, step
10−3, two hundred thousand steps, random seed seven. Execution: sample and estimate
the empirical free energy, defined as the integral of the density times (log density plus
potential over temperature).
Raw output: at step two, 3.6897; at twenty thousand,
1.1056; at sixty thousand, 0.1695; at one hundred and twenty thousand, −0.3045; at two
hundred thousand, −0.4490. Verdict: monotone decrease, consistent with the theorem of
Chapter 3. Opportunity cost: no higher-dimensional or multi-well case was run, so the
record verifies single-well convergence and not the rate of barrier crossing. [Measured]
Meaning preserved: the theorem “the free energy decreases” is brought down, in the
single-well case, to a checkable sequence, so that theorem and numerics can be compared.
Easily misread as: the monotone decrease verifies the theorem — the numbers hold for
this instance only, and the proof does not depend on them.
Record C2. The object checked is the legitimacy of monotone reparametrisation.
Input: the cubic function and any strictly decreasing sequence. Raw output: the cubic
is strictly increasing on the reals, so the composite is strictly decreasing and the zero is
unchanged. Verdict: non-uniqueness holds. The record is a constructive argument and
needs no numerics. [Proved]
5

Meaning preserved: non-uniqueness is brought down to an explicit composite, so the
refutation depends on no computation. Easily misread as: non-uniqueness depends on
the cubic — any strictly increasing function vanishing at zero gives the same conclusion.
Record C3. The object checked is the formal statement of “the information potential
is uniquely derived from two axioms”. Status: not_run. Reason: no formal derivation
relation is given, neither a map nor a variational principle, so no criterion can be constructed. Under rule one it is not run and not admitted as proved.
Meaning preserved: the central link of the claim is marked unrun instead of being waved
through with adjectives. Easily misread as: not_run is mere caution — it says one link
of the chain was never written down.
Table 2.1: The three records at a glance
no.
object checked
status
verdict
C1
monotonicity of the free energy along the flow
run
monotone decrease
C2
legitimacy of reparametrisation
run
non-uniqueness holds
C3
unique derivation of the potential
not_run
no form, not run
Reading Table 2.1. The first row carries measured because its input includes a random
seed and a step; the second carries proved because it is a construction; the third enters
no ledger. The three rows show that three labels can coexist in one chapter: the label
follows the nature of the basis, not the position of the chapter.
2.3
Freezing and the no-backfill declaration
The paper declares that the three records were not rewritten after freezing. The seed
of C1 was fixed before running and was not changed to obtain a smoother curve; the
function of C2 was chosen before writing; the unrun status of C3 was fixed before writing
began and was not altered because a conclusion needed it.
On the values of C1: the five sampling points are unevenly spaced (two steps, twenty
thousand, sixty thousand, one hundred and twenty thousand, two hundred thousand),
chosen on a logarithmic grid so that both the early fast decrease and the late slow decrease
are visible. The grid was fixed before running, not selected from the results.
One boundary: the ledger covers three records, not the overall claim that the information potential can be uniquely derived. The refutation of the overall claim is in Chapter
4, not here.
2.4
Recheckability of the records
The three records differ in recheckability. C1 needs a random trajectory reproduced,
which requires the same generator and the same implementation; with another generator
the numbers change and the monotonicity does not. C2 needs one composite, checkable
on the spot by anyone. C3 has no object to recheck.
Table 2.2: Recheck conditions for the three records
no.
what a recheck needs
sticking point
stability of the verdict
C1
the same generator and implementation
the random sequence
stable (monotonicity only)
C2
one composite
none
stable (a construction)
C3
none
no object
not recheckable
6

Reading Table 2.2. “Stable” in the first row has a range: the monotonicity is stable, the
specific numbers are not. The distinction matters in citation: one may say “monotone
decrease has been observed”, not “it decreased by 4.14”.
2.5
What the ledger covers and what it does not
The ledger covers three concrete checks, not the overall claim. The coverage is stated
here so that “the ledger is complete” is not read as “the claim is verified”.
What is covered: three concrete assertions — the free energy is monotone in the
single-well case, the cubic composite gives non-uniqueness, and the unique derivation has
no formal statement. All three are checkable one by one and all three have a place in the
proof chain.
What is not covered: monotonicity in higher dimensions, the rate of multi-well crossing, the applicability of the causal-order theorem, and the credibility of the premises
of the thermodynamic derivation. The four are handled as conditional statements in
Chapters 3, 4, 6 and 7 respectively.
Reading. The first two items have records; the last three have only conditional statements. The distribution is deliberate: the ledger records executable checks, not all claims.
Treating an uncovered item as covered is the commonest overreach in citing a ledger.
2.6
Update rules for the ledger
Once a ledger is public there is the question of how to treat later results. The rules are
stated here: when an existing record is rewritten and when a line is merely added.
Rewriting is allowed in two cases only: the execution environment of a record is found
to be wrong (the wrong object measured, say), or an arithmetic error in a record is
confirmed. Both cases must keep the old value; overwriting is forbidden.
Adding a line is commoner: the new result does not contradict the old but is more
precise, or the premises of the old are narrowed. The old line stays, the new line is placed
beside it, and the applicable conditions are noted.
The reason is simple: a ledger exists to leave a trace, not to display the latest numbers.
A ledger with deleted old values cannot answer “on what basis was this conclusion written
at the time”.
Reading. None of these rules allows deleting an old value. The last one matters most: a
refuted conclusion stays in the table, because refutation is also information and because
it is the error later readers most easily repeat.
One boundary: the section does not claim that uncovered items are unimportant. On
the contrary, Chapters 6 and 7 handle exactly those, and they lie closer to the core of
the claim than the three records do. The ledger covers the executable part; the core is
judged by theorems and conditions, not by numbers.
3
The Free Energy Is a Lyapunov Function
This chapter gives the only positive conclusion of the paper: a certain functional does
decrease monotonically along the flow, and its rate of decrease can be written as an
identity. The conclusion is real, but what it yields is not the object the original claim
required, and that difference is the point of the chapter.
7

3.1
The main theorem
Theorem 3.1 (dissipation identity for the free energy). Let Φ be a smooth potential and
let the density ρ solve the Fokker–Planck equation with drift term the divergence of ρ∇Φ
and diffusion T∆ρ. Define the free energy as the integral over all space of ρ(log ρ+Φ/T).
Then its time derivative equals minus the integral of ρ |∇log ρ + ∇Φ/T|2, so the free
energy is non-increasing, with equality only when ρ is proportional to e−Φ/T. [Proved]
Meaning preserved: “the system is dissipating” becomes an identity with an equals sign,
so that the dissipation rate is a computable quantity rather than a description. Easily
misread as: the identity gives an expression for the potential — it takes the potential as
a known input and produces none.
Proof. Differentiate the free energy in time, insert the continuity equation, replace
the time-derivative term by a divergence term, and integrate by parts. The boundary
contribution vanishes when the density decays fast enough.
After rearrangement the
integrand is exactly minus ρ|∇log ρ + ∇Φ/T|2, whose non-positivity follows from the
square. The equality case follows from the integrand vanishing identically, i.e. ∇log ρ +
∇Φ/T = 0, which integrates to ρ ∝e−Φ/T.
Three technical details. First, the vanishing of the boundary term needs decay of the
density at infinity, automatic on a compact manifold and requiring an extra condition
otherwise. Second, the temperature must be positive; at zero temperature the free energy
is undefined and another functional is needed. Third, the identity holds for any solution
of the equation, not only for stationary ones.
3.2
What the theorem does and does not yield
Theorem 3.1 yields the free energy, not the “information potential”. The difference: the
free energy is a functional of density and potential, whereas the information potential, if
it exists, should be a function of state alone. The definition of the former already contains
the potential, so it cannot be used to derive the potential; the latter, if it existed, should
come directly from axioms, and no such derivation is seen here.
Proposition 3.2 (the free energy does not produce the potential). In the statement of
Theorem 3.1 the potential appears as an input, both in the definition of the free energy
and in the drift of the flow; hence the theorem cannot determine the potential, only the
dissipation rate once the potential is known. [Proved]
Meaning preserved: “the free energy is derived” is separated from “the potential is derived”, so that the success of the former is not used to support the latter. Easily misread
as: since the free energy is computable the potential is settled too — every term of the
free energy contains the potential, a circle.
Proof. If Theorem 3.1 were read as an equation for the potential, the unknown Φ would
appear both in the definition of the free energy and in the drift, and the equation would
hold for every Φ, since the identity holds for any solution; it therefore constrains nothing.
Constraining Φ needs an extra condition, for instance that the stationary distribution
match some observed distribution, and that step introduces external data.
The proposition is the central limitation of the chapter: it shows that “the free energy
can be derived” is true, but its truth does not transfer to “the potential can be derived”.
The failure of transfer is concrete: the definition of the free energy already uses the
potential.
8

3.3
Dissipation rate and relative entropy
The right-hand side of Theorem 3.1 can be rewritten in terms of relative entropy, which
clarifies the geometric meaning of dissipation.
Write log ρ + Φ/T as minus the logarithm of the ratio of ρ to the stationary density.
Then the difference between the free energy and its stationary value is exactly T times
the relative entropy. Theorem 3.1 then says: the time derivative of the relative entropy
equals minus the dissipation rate divided by the temperature. This is the continuous
form of “relative entropy decreases monotonically”.
Table 3.1: Three equivalent formulations
formulation
left side
right side
applies when
free energy
derivative of the free energy
minus the integral of the square
in general
relative
entropy
derivative of the relative entropy
minus the dissipation rate over T
a stationary state
exists
transport
distance
derivative of the transport
distance
minus the square root of the
dissipation rate
the metric structure
is good
Reading Table 3.1. The rows are three coordinates for one fact. The third needs extra
metric structure (a transport distance) and has the strongest hypothesis; the first has the
weakest. They convert into one another, but the conversion needs extra regularity, so a
citation should say which row is used.
Remark 3.3 (differences in applicability). The free-energy form holds at any positive
temperature; the relative-entropy form requires a stationary state to exist; the transport
form requires a length structure on the space and geodesic convexity of the functional.
The three are not interchangeable without conditions. [Proved]
Meaning preserved: the conditions of the three formulations are stated one by one, so
that “equivalent” is not read as “universally valid”. Easily misread as: the transport form
is stronger — it has the strongest hypotheses and the narrowest range.
One boundary: the rewriting holds only when the density is smooth enough and the
stationary state exists and is unique. With several stationary states the reference point
of the relative entropy is not unique and the rewriting must be done block by block over
basins.
3.4
What this chapter buys
The chapter buys “the dissipation is computable”: given the potential and the temperature, the rate of decrease of the free energy is an integrable identity. It does not buy “the
potential is determined”: the identity holds for any potential and therefore constrains
none.
Table 3.2: Coverage of this chapter’s conclusions
item
settled here?
basis
monotonicity of the free energy
yes
Theorem 3.1
the expression for the dissipation rate
yes
right side of the theorem
the form of the stationary distribution
yes
the equality condition
the value of the potential
no
the identity holds for any potential
the origin of the potential
no
outside this chapter
Reading Table 3.2. The first two rows are results, the third a by-product (the equality
condition gives the Boltzmann form), the last two blanks. The third deserves note: the
9

stationary form is read off, not assumed, although in the original argument it is usually
written as an assumption.
3.5
Uniqueness of the stationary state and ergodicity
The equality condition of Theorem 3.1 gives the form of the stationary state but not its
uniqueness. The section supplies that link, since it decides whether the relative-entropy
formulation can be used.
The stationary density is proportional to e−Φ/T. If the potential has several global
minima the density has several peaks, and is still integrable, but the reference point of
the relative entropy is no longer unique: different peaks give different relative entropies.
Proposition 3.4 (condition for a unique stationary state). On a compact manifold at
positive temperature, if the set of global minima of the potential is a single point, the
stationary density is unique; if the global minimum set has several points, the stationary
state is still unique but the single-well reference is not, and the relative entropy must be
defined block by block over basins. [Proved]
Meaning preserved: “the stationary state” is separated from “the single-well reference”,
showing that the former can be unique while the latter cannot. Easily misread as: a
unique stationary state makes everything unique — with several wells the density is a
sum of peaks and there are still several reference points.
Proof. The stationary form follows from the equality condition and its normalisation
from the integral, so the density is unique. With a single global minimum the density
peaks at one point, and the single-well reference is a neighbourhood of that point, unique.
With several, each peak gives a single-well reference and its own relative entropy, so the
reference is not unique.
Ergodicity is another matter. Langevin dynamics at positive temperature is ergodic
on a compact manifold when the potential is smooth and the noise non-degenerate, so
time averages equal space averages. But the ergodic time scale is set by barrier height over
temperature and grows exponentially at low temperature, so ergodicity fails numerically
in finite time. That is why the ledger checks only the single-well case.
Table 3.3: Stationary state, reference and ergodicity
item
single well
several wells, equal depth
several wells, unequal depth
stationary density
unique, one peak
unique, several peaks
unique, several peaks
single-well reference
unique
not unique
not unique
ergodic time scale
short
exponentially long
exponentially long
Reading Table 3.3. The first row is unique throughout, the second is not unique in its
last two columns, the third exponentially long in its last two. The difference shows that
uniqueness of the stationary state guarantees neither uniqueness of the reference nor
reachability in finite time.
One boundary: the ergodicity conclusion needs non-degenerate noise. If the noise
degenerates in some directions the invariant measure may fail to be unique and ergodicity
fails; the free energy still decreases, but the limit depends on the initial value.
3.6
The difference between two entropies
The free energy of this chapter contains a term ρ log ρ, the form of an information entropy. Thermodynamic entropy differs from it by a constant and a reference measure, and
10

the difference is written out here because the phrase “information conservation” means
different things in the two places.
The information entropy in continuous form is minus the integral of ρ log ρ; it depends
on the reference measure, and changing the reference shifts the entropy by a constant.
Thermodynamic entropy is a state function whose zero is fixed by the third law. The
difference is exactly the reference-measure term.
Judgement (the two entropies differ by a reference term). The difference between
the continuous information entropy and the thermodynamic entropy equals the integral of
ρ log ρref; the term cancels when entropy differences are compared and cannot be dropped
when absolute entropies are. [Proved]
Meaning preserved: the conversion between information and thermodynamic entropy is
written as an explicit term, so that “information conservation” and “energy conservation”
cannot simply be identified.
Easily misread as: the two differ by a constant — the
reference measure need not be constant, and the difference is in general a functional.
Proof. By definition, thermodynamic entropy equals minus the information entropy
plus the reference term (the integral of ρ log ρref); rearranging gives the claim.
The
reference term cancels in entropy differences, being the same in both states, and does not
cancel in absolute entropy.
Why the distinction matters here: the original claim takes “information conservation”
as an axiom without saying whether information entropy or thermodynamic entropy is
conserved. The former is conserved under Hamiltonian evolution (Liouville’s theorem);
the latter is conserved in reversible processes and increases in irreversible ones. The two
differ in irreversible processes, so the phrase must first be pinned down.
Reading. The third row is the dividing line: in irreversible processes the two behave
oppositely. So a derivation of the form “information conservation yields thermodynamic
conclusions” must first say at which level the conservation holds, or its premise contradicts
itself.
3.7
What Liouville’s theorem gives and does not give
Conservation of phase-space volume in Hamiltonian systems (Liouville’s theorem) is often
used to support “information conservation”. The section says what it actually gives, which
is less than usually cited.
What it gives: the phase-space measure is invariant under the evolution. That is
invariance of a measure, not invariance of an amount of information.
An amount of
information is a quantity relative to some reference measure, and since the reference
measure is invariant the relative quantity is too — this step holds.
What it does not give: monotonicity of entropy. Liouville’s theorem holds for reversible Hamiltonian flows, and fine-grained entropy is invariant under reversible flows,
neither rising nor falling; the observed rise of entropy relies on coarse graining, and the
scale of coarse graining is not supplied by the theorem.
Reading. The first two items are theorems, the last two are not. Citing “information
conservation” as an axiom uses the first; a conclusion mentioning “entropy increase” uses
the third, which needs an extra scale. The two cannot be joined directly.
One consequence: the dissipation identity of Chapter 3 does not depend on coarse
graining, so it holds more widely than “entropy increase” — but for that very reason
it cannot support any assertion of “approach to equilibrium”: it says only that the free
energy does not rise along an orbit, not that the orbit reaches a minimum.
11

One sentence closes the chapter: the free energy can be derived, and every step of the
derivation uses the potential, so it cannot be turned around to derive the potential.
4
The Lyapunov Function Is Not Unique
This chapter gives an elementary refutation. It needs no estimate, only one composite;
and precisely because it is elementary it cannot be dodged by technical adjustment.
4.1
The main theorem
Theorem 4.1 (monotone reparametrisation). Let Φ be a strict Lyapunov function for
the flow ˙x = f(x), and let ψ : R →R be strictly increasing with ψ(0) = 0. Then ψ ◦Φ
is also a strict Lyapunov function, with the same critical point set and the same orbits.
[Proved]
Meaning preserved: non-uniqueness is brought down to a construction checkable on the
spot, so the refutation depends on no technical condition. Easily misread as: this is only
a change of notation — it changes the numerical values of the potential without changing
the orbits, so it is harmless for selection and fatal for numerical uniqueness.
Proof. Along the flow, d(ψ ◦Φ)/dt = ψ′(Φ) dΦ/dt. Since ψ′ > 0 and dΦ/dt < 0, the
composite is strictly decreasing with the same zeros, hence a strict Lyapunov function.
The critical set is the same: ψ′ never vanishes, so the gradient of ψ ◦Φ vanishes exactly
when that of Φ does. The orbits are the same: the gradient direction is scaled by a positive
factor, so the streamlines are unchanged and only the time parametrisation changes.
Three conclusions must be read apart. First, non-uniqueness holds, since infinitely
many ψ qualify (identity, cube, exponential minus one). Second, the critical set is unchanged, so “at which points the system can stop” is unchanged. Third, the orbits are
unchanged, so “from a given initial value, which point is reached” is unchanged. The
last two say that the arbitrariness of reparametrisation affects numerical values only, not
selection.
4.2
Equivalence classes
By Theorem 4.1, the reasonable criterion of identity for potentials is “differing by a
monotone reparametrisation”. Writing this as an equivalence relation gives a class in
which any two members yield the same orbits and the same landing points.
Proposition 4.2 (characterisation of the equivalence class). Two strict Lyapunov functions lie in the same class if and only if they differ by one composite with a strictly
increasing ψ vanishing at zero; inside the class the orbits, the critical set and the landing
points coincide, while the numerical values of the potential and of the critical values may
all differ. [Proved]
Meaning preserved: the correct form of “unique” becomes “unique inside an equivalence
class”, giving the original claim a weak form that can hold. Easily misread as: uniqueness
inside the class equals uniqueness — the class still has infinitely many members, and what
is unique is the class, not the member.
Proof. Sufficiency is Theorem 4.1. Necessity: if two functions give the same orbits
and the same critical set, the tangent directions agree, so the gradients are everywhere
12

collinear with a positive factor that never vanishes; that factor is constant along each
orbit, hence a function of Φ, written as ψ′. Integrating gives ψ, strictly increasing because
the factor is positive.
The use of the proposition is to move the dispute to a decidable place: if the original
claim demands a unique potential, it is false at the level of the class (infinitely many
members) and true but empty at the level of orbits (orbits never depended on values).
Neither reading supports “uniquely determined by axioms”.
4.3
What reparametrisation leaves unchanged
Reparametrisation changes the numerical values, the critical values and the gradient
norm, but three things do not change: orbits, landing points, critical set. They are listed
here because they are exactly what the dynamical layer uses.
Table 4.1: Invariant and variant under reparametrisation
object
invariant?
remark
orbits
yes
the gradient direction is scaled by a positive factor
landing points
yes
critical set and basins are fixed by the orbits
critical set
yes
the same gradient zeros
numerical values of the potential
no
any strictly increasing composite
critical values
no
as above
gradient norm
no
the factor never vanishes
Reading Table 4.1. The first three rows are invariant, the last three are not. The split
says: the dynamical layer (orbits and landing points) is immune to reparametrisation, the
thermodynamic layer (numerical and critical values) is not. If the original claim wants
only the dynamical conclusions it need not demand a unique potential; if it wants the
thermodynamic ones, uniqueness is required, and it does not hold.
Remark 4.3 (the two layers need different things). Dynamical conclusions need only the
equivalence class of the potential; thermodynamic conclusions (reading a critical value as
a mass, for instance) need a specific representative. So the demand for uniqueness is
necessary only at the latter layer, which is exactly the layer this paper denies. [Proved]
Meaning preserved: the question “why is uniqueness needed” is located at the thermodynamic layer, so the denial has a definite target. Easily misread as: denying uniqueness
denies the dynamical conclusions too — it does not, since dynamics uses only the class.
The remark explains the motive of the original claim: it wants numerical predictions
at the thermodynamic layer and therefore must demand a unique representative. The
denial falls exactly here: the representative is not unique unless a normalisation is added.
4.4
What uniqueness would require
To make the representative unique one must add a normalisation. Three common ones
are listed below; each picks out a unique representative, and each is a convention, not a
theorem.
First: fix the value of the potential at one point.
Second: fix the gradient norm
at some place. Third: require a critical value to equal a given observed value. Each
normalisation picks its own representative, and different choices give different ones.
13

Table 4.2: Three normalisations
normalisation
representative chosen
depends on
a theorem?
fixed point value
unique
one conventional constant
no
fixed gradient norm
unique
one piece of geometric data
no
fixed critical value
unique
observational data
no
Reading Table 4.2. All three give uniqueness, none is a theorem: each depends on an
external input. That is the conclusion of the paper — uniqueness can be bought, and
the price is a convention; saying it is “given necessarily by the axioms” hides the price.
One boundary: only strict Lyapunov functions are discussed. In the non-strict case
(flat directions present) the class is larger and non-uniqueness stronger; even with a
normalisation uniqueness need not follow, since reparametrisations along flat directions
are constrained by no fixed-point condition.
Judgement (no theorem-like normalisation exists at present). If there were a
normalisation principle independent of external input that singled out a unique representative from the class, then “the potential is unique” could follow from axioms; no such
principle is seen here. [Programmatic]
Meaning preserved: “what uniqueness lacks” is made concrete as “a normalisation with
no external input”, so the gap can be searched item by item.
Easily misread as: a
normalisation is just a choice of units — choosing units needs an external convention,
and the convention is exactly the input being pointed at.
The judgement carries the programmatic label: it gives the form of the gap, not a
way to fill it. Upgrading would need a principle using only the potential itself (only the
structure of the solution space of its differential equation, say) to fix the representative,
valid for every potential.
4.5
The three external inputs of a normalisation
A normalisation is not one thing but three, and the “external” they supply differs. Separating them shows where the cost of uniqueness falls.
The first is a dimensional input: choose a reference energy scale and write the potential
as a multiple of it. The cost is one external number; the benefit is comparability of values.
The second is an expansion input: require the standard second-order expansion near
a minimum, thereby fixing coefficients. The cost is an external expansion order (how
many terms are kept); the benefit is comparability of local behaviour.
The third is a probabilistic input: require the exponential of the potential to integrate
to one under some measure. The cost is an external measure; the benefit is compatibility
with a statistical reading.
Reading. Each row fixes only part of the data. They may be stacked, and each layer
adds an external input; uniqueness is bought with inputs, not obtained from axioms.
A corollary: a claim demanding that “the potential be uniquely fixed by axioms” must
also say which of the three normalisations is “built into the axioms”. No such statement
is seen here.
One sentence closes the chapter: non-uniqueness is elementary, constructive and unavoidable; uniqueness can only be bought by normalisation, and normalisation is a convention.
14

one class: Φ
∼
ψ ◦Φ
three normalisations, three prices
same orbits, landing points, critical set
one representative, one price
Φ
the representative the axioms name
Φ3
a strictly increasing composite
eΦ −1
another one; infinitely many remain
fix the value at one point
cost: one conventional constant
fix the gradient norm
cost: one piece of geometric data
fix a critical value to an observation
cost: observational data
the class is unique, the representative is not: each normalisation buys
uniqueness with one external input, and none of the three is a theorem.
“uniquely given by the axioms” hides the price instead of paying it.
Figure 4.1: One equivalence class and the three ways out of it. The three members on the left
are related by strictly increasing composites, so they share orbits, landing points and critical set
while differing in every numerical value. Each of the three normalisations on the right selects
a single representative, and each pays for it with one external input: a convention, a geometric
datum, an observation.
5
Orbits Depend on the Metric
Chapter 4 showed that the numerical values of the potential can be changed by
reparametrisation without changing the orbits. This chapter shows the other half: even
with the potential fixed, the orbits depend on the metric. Together the two chapters
explain why the pair “potential plus flow” cannot be taken apart.
5.1
The main theorem
Theorem 5.1 (orbits depend on the metric). Let Φ be a smooth function on a manifold
and g1, g2 two Riemannian metrics. The two gradient flows have the same level sets and
in general different orbits. The orbits coincide (as point sets, with the same orientation)
if and only if at every point there is a positive λ such that (g−1
2
−λg−1
1 )(dΦ) = 0; equivalently, the two right-hand sides are parallel and equally oriented away from critical points.
[Proved]
Meaning preserved: the implicit parameter of “evolving along the gradient flow of the
potential” (the metric) is made explicit, so that “without the metric there is no such flow”
becomes a checkable fact. Easily misread as: the metric is only a choice of coordinates
— changing coordinates does not change orbits, changing the metric can.
Proof. The right-hand sides are g−1
1 dΦ and g−1
2 dΦ. Equal orbits require the two to
be collinear and equally oriented at every point; collinearity means a positive function
relates them, and rearranging gives the stated condition. Equal level sets follow from
monotonicity of Φ along both flows, independently of the metric.
Three details, and one correction of wording. First, the condition is meaningful only
where dΦ̸ = 0; at critical points both flows stop and direction is undefined. Second,
“positive multiple” cannot be weakened to “non-zero multiple”: a negative multiple reverses the flow, giving the same point set with opposite time orientation, which is not
15

dynamically equivalent. Third, the condition is pointwise, not global, so unless the two
metrics are specially related it is hard to satisfy everywhere. Fourth, the correct form
is “a tensor acting on a vector equals zero”, not “the difference of the two inverses is
collinear with dΦ”: the difference is a rank-two tensor and has no collinearity relation
with a vector, so the earlier wording does not stand and has been rewritten as above.
5.2
Conformal changes do not change orbits
The pointwise condition is automatic in one important case: a conformal change. If the
second metric is the first times a positive function, its inverse is the first inverse divided
by that function, so the two right-hand sides differ by a positive multiple and the orbits
coincide.
Proposition 5.2 (the conformal class determines the orbits). If g2 = e2ug1 with u smooth,
the two gradient flows have the same orbits up to time parametrisation; hence the orbits
of a gradient flow depend only on the conformal class of the metric. [Proved]
Meaning preserved: “metric dependence” is refined to “dependence on the conformal class
only”, showing which metric differences are irrelevant and which are not. Easily misread
as: no metric difference affects orbits — only conformal differences do not; non-conformal
ones generally do.
Proof. If g2 = e2ug1 then g−1
2
= e−2ug−1
1 , so the second right-hand side is e−2u times
the first, with the same direction. By the criterion of Theorem 5.1 the orbits coincide.
A useful corollary: in two dimensions every metric is locally conformal to the flat one,
so the shape of the orbits of a two-dimensional gradient flow is independent of the specific
metric and depends only on the conformal factor — which does not change direction, so
the orbit shapes are in fact fixed by the potential alone. This explains a common illusion:
in small two-dimensional examples, changing the metric seems not to change the landing
point.
Table 5.1: Effect of three kinds of metric change on the orbits
change
effect on the gradient
effect on the orbits
example
conformal
multiplied by a positive factor
unchanged
overall scaling
non-conformal
direction changed
generally changed
anisotropic scaling
change of
coordinates
none
unchanged
two coordinate systems for one
metric
Reading Table 5.1.
The first and third rows leave the orbits unchanged, the second
changes them.
The three are often conflated: a change of coordinates is a different
description of one geometry, a conformal change a different geometry with the same
orbits, a non-conformal change a different geometry with different orbits. Only the third
kind is a pure choice of description.
5.3
Why three dimensions and above cannot avoid it
In three dimensions and above a metric is in general not globally conformal to the flat
one (conformal flatness is a special property). Non-conformal differences therefore cannot
be absorbed, and “orbits depend on the metric” becomes a substantive problem.
Remark 5.3 (dimension decides whether the metric can be absorbed). In two dimensions
any metric is locally conformal to the flat one, so local orbit shapes are independent of
16

the metric; in three dimensions and above conformal flatness becomes an extra condition
that generally fails, so orbits generally depend on the metric. [Proved]
Meaning preserved: the seriousness of metric dependence is separated by dimension, explaining why small examples hide the problem. Easily misread as: dependence above
three dimensions is a gradual worsening — it is a qualitative jump from “always absorbable” to “generally not absorbable”.
Proof. Conformal flatness in two dimensions follows directly from the existence of
isothermal coordinates; in three dimensions and above the Weyl tensor is generally nonzero, and conformal flatness is equivalent to its vanishing, so it generally fails.
The practical meaning of the remark: it explains why the original claim passed repeated checks in low-dimensional examples and fails in general. Low dimension is an
example, not the rule.
5.4
What this means for the study of the potential
The conclusion is not that the potential is unimportant but that it cannot determine the
flow alone. Determining the flow requires the metric to be specified as well; the metric
does not appear in the original claim, and that omission is where the arbitrariness hides.
Table 5.2: The three inputs that determine the flow
input
role
given by axioms?
verdict here
potential
fixes the level sets and critical points
no form given
missing
metric
fixes the gradient direction
does not appear
missing
initial value
fixes which basin is reached
not stated
missing
Reading Table 5.2. None of the three inputs is fully given. Row by row the “missing”
adds up to this: it is not one link that needs supply, but all three pieces of data that
determine the flow. Supplying one is not enough; all three are needed at once.
5.5
Where the metric comes from
Having made the metric a necessary input, the natural question is whether it can be
derived from the potential. The answer is no, for a circularity.
The gradient flow is defined as “along the inverse metric applied to dΦ”. Deriving the
metric from the potential would need a map from functions to metrics, satisfying: for
every potential, the metric it produces gives that potential’s gradient flow some prescribed
property. That amounts to a universal map valid for all potentials, and no such map
exists.
Remark 5.4 (the potential cannot produce the metric). No metric map determined by
the potential alone exists: a metric is a symmetric rank-two tensor field and a potential
a scalar field, with different numbers of degrees of freedom (n(n + 1)/2 against one in n
dimensions), so a general construction from scalars to tensors is impossible. [Proved]
Meaning preserved: a degree-of-freedom count shows that “potential yields metric” is
impossible, rather than the weaker “not yet found”. Easily misread as: symmetry assumptions can make up the deficit — symmetry reduces degrees of freedom and cannot
generate many from one.
17

Proof. State the count first, then why the count is not enough. A scalar field gives
one number per point; a symmetric rank-two tensor gives n(n + 1)/2: three for n = 2,
six for n = 3. A scalar together with its first derivatives gives at most n + 1 independent
components, which for n = 2 is exactly three, equal to the tensor count, so counting
alone does not exclude a map in two dimensions. Beyond counting there is a structural
obstruction: the components of a symmetric rank-two tensor cannot in general be produced from derivatives of a scalar by algebraic operations, since the derivative field of
a scalar is always curl-free, a constraint a general symmetric tensor does not satisfy;
generating a tensor requires a structure sending covectors to vectors, that is, the metric
itself. A map would therefore presuppose the metric, contradicting “determined by the
potential alone”. Conclusion: no metric map determined by the potential alone; counting
excludes it directly in three dimensions and above, and in two dimensions the structural
obstruction does.
The practical meaning: the metric is not a technical detail that can be dropped but an
independent input. Discussing the potential without mentioning the metric is discussing
a flow with undetermined direction.
Table 5.3: Three possible origins of the metric
origin
feasible?
reason
given by geometry
yes
the spacetime metric is an input
derived from the potential
no
degrees of freedom do not match
fixed by observation
yes
needs much data and carries gauge freedom
Reading Table 5.3. Only the first and third rows are feasible, and neither is “given by
axioms”. The second is the path implicit in the original claim, and the remark shows it
infeasible.
Judgement (the three pieces of data must be given together). For “evolving
along the gradient flow of the potential” to be a checkable statement, the potential, the
metric and the initial value must all be given; missing any one, the landing point cannot
be determined. No formalism giving all three at once is seen here. [Programmatic]
Meaning preserved: “what is missing” becomes a list of three, each of which can be
asked about separately. Easily misread as: supplying the potential suffices — the metric
fixes the direction and the initial value the allegiance, and the three cannot replace one
another.
The judgement carries the programmatic label: the list of three is definite, but the
formalism giving all three at once is not seen, so it cannot be upgraded.
5.6
Three candidate origins of the metric
The metric cannot be read off the potential (the degree-of-freedom count of Remark 5.4),
so it must come from elsewhere. Three candidates are listed with their costs, because the
question whether metric precedes potential is the interface to later volumes of the series.
First: the metric is given by external geometry (a cosmological background, say). The
cost is that the choice of metric is not constrained by the dynamics, so any orbit can be
fitted.
Second: the metric is given by the Hessian of the potential (the information-geometry
approach). The cost is that the Hessian degenerates at critical points, so the metric is
singular near minima, exactly where it is most needed.
Third: metric and potential are determined jointly by a variational principle (with
18

the metric as an independent field, say). The cost is that there are more equations than
unknowns, and extra constraints are needed to fix a solution.
Reading. No row is complete: the first is closed but unconstraining, the second constraining but singular, the third constraining but not closed. That is why the metric problem
is not solved in this series.
An interface: this volume uses only the negative conclusion that the metric must be
given independently; where the metric actually comes from belongs to later volumes. No
prejudgement is offered here, only the costs of the three candidates left on the account.
Putting the three together gives an uncomfortable conclusion: the metric problem is
not that the right answer has not been found, but that the right answer must satisfy
two competing demands at once — constrained by the dynamics (otherwise orbits can be
fitted arbitrarily) and regular at critical points (otherwise it fails exactly where needed).
No candidate satisfies both, so the chapter stops at necessary conditions. The situation
mirrors the non-uniqueness of Chapter 4: there the potential is not unique, here the
metric; and the consequence of both is that the orbits themselves cannot be uniquely
determined.
One sentence closes the chapter: saying “the system evolves along the gradient flow
of the potential” without the metric is saying “the system evolves in some direction” —
the direction undetermined, the conclusion uncheckable.
6
Causal Order and Conformal Geometry
This chapter deals with the second half of the title. Causal priority does have a topological necessity, but its content is definite and narrower than usually cited: causal order
determines the conformal class, not the volume, and yields no potential. The boundary
is drawn here.
6.1
What causal order is
Definition 6.1 (causal order). On a spacetime, p causally precedes q if and only if
there is a causal curve (timelike or null) from p to q. The relation is a partial order:
reflexive, transitive, antisymmetric on spacetimes without closed causal curves. [Proved]
Meaning preserved: “causal priority” is written as a partial order, giving “topological
necessity” an operable carrier. Easily misread as: causal order is the value of a time
coordinate — a coordinate is a description, an order is structure; coordinates change, the
order does not.
Each of the three properties has its geometric condition: reflexivity from zero-length
curves, transitivity from concatenation of curves, antisymmetry from the absence of closed
causal curves. The third is substantive: drop it and the order degenerates to a preorder,
and the word “priority” loses meaning.
Causal order records only reachability, not distance, not duration, not volume along
the way. That is the source of every conclusion in the chapter: differences in information
content fall first on the latter three, not on the order.
6.2
The Malament-type theorem
Theorem 6.1 (causal order determines the conformal class). Let two spacetimes have
dimension at least three, be time orientable, and be causally well behaved (no closed causal
19

curves, distinguishing condition). If a bijection preserves the causal order and its inverse,
it is a conformal isometry; hence the causal order determines the conformal class of the
metric. [Proved]
Meaning preserved: the often-cited sentence “causal structure determines geometry” is
made precise as “determines the conformal class”, so that its range can be checked. Easily
misread as: it determines the whole metric — the conformal factor is not determined at
all.
Sketch. First, an order-preserving bijection maps causal curves to causal curves, hence
null geodesics to null geodesics, since null curves are the maximal elements of the causal
order. Second, the family of null geodesics determines the light cone at each point, and
the light cones determine the conformal class. Third, the bijection maps light cones to
light cones at each point, hence is conformal. Together the three give the claim.
Four conditions cannot be dropped. First, the bijection must preserve order in both
directions; one direction is not enough. Second, the spacetimes must be causally well
behaved, or the cone structure degenerates and null geodesics fail to generate the cones.
Third, dimension at least three and time orientability: a two-dimensional Lorentzian
manifold is locally conformally flat, the conformal factor is a single function, and causal
order in two dimensions does not distinguish conformal factors, so the theorem fails
there. Fourth, the conclusion is conformal isometry, not isometry; an isometry needs the
conformal factor fixed separately.
6.3
What it does not yield
The conclusion of Theorem 6.1 has a definite boundary. The conformal class is an equivalence class whose members differ by a positive function (the conformal factor), and that
function is not determined by causal order. So the following three are not given by causal
order.
First, volume. Volume equals a power of the conformal factor times the volume of a
representative of the class; with the factor undetermined the volume is undetermined.
Second, the specific metric components. The conformal class gives angle structure
only, not a length scale.
Third, any potential. Causal order is a partial order, a potential is a function, and the
map from order to function needs extra structure (monotonicity of the potential along
causal curves, say), which is an added assumption.
Table 6.1: What causal order determines and does not
object
determined by causal
order?
basis
conformal class
yes
Theorem 6.1
light cone structure
yes
equivalent description of the conformal class
volume
no
conformal factor undetermined
length scale
no
as above
potential
no
different types, extra structure needed
entropy
no
needs a state space and a measure
Reading Table 6.1. The first two rows are the content of the theorem, the last four its
boundary. The fourth and fifth are often skipped: from “causal order determines the
conformal class” one says directly “causal order determines geometry”, then jumps from
“geometry” to “potential”, and neither jump has support.
20

Remark 6.2 (degrees of freedom of the conformal factor). In an n-dimensional spacetime
the conformal class carries n −1 of the n degrees of freedom of the metric (one overall
scaling removed), and the conformal factor itself is a functional degree of freedom; so
what causal order leaves undetermined is not a small quantity but a function. [Proved]
Meaning preserved: “the conformal factor is undetermined” is quantified as “one functional degree of freedom”, showing it is not a technical residue. Easily misread as: one
constant fixes the scale — a scale needs a function, not a number.
The remark matters for the conclusion: if causal order left only a constant, then
“one more condition gives uniqueness” would be reasonable; leaving a function, one more
condition can generally shrink it to a subclass but not to a point. This is the same fact
as the equivalence-class conclusion of Chapter 4 in another guise.
6.4
Why the two halves of the title cannot be merged
The title places “axiomatic derivation of the information potential” beside “topological
necessity of causal priority”. Each half has content, but they cannot be merged into one
chain. Merging needs three steps, and only the middle one has a theorem.
Step one: information conservation gives causal order. This needs a link between
“information” and “reachability”; no formal statement is seen.
Step two: causal order gives the conformal class. This is Theorem 6.1 and holds.
Step three: the conformal class gives the potential. This needs a function constructed
from the conformal factor and the angle structure; no such construction is seen, and
Chapter 3 already shows that the free energy yields no potential.
Table 6.2: Status of the three-step chain
step
content
status
what is missing
one
information to causal order
no theorem
a formal statement
two
causal order to conformal class
Theorem 6.1
nothing
three
conformal class to potential
no theorem
construction and uniqueness
Reading Table 6.2. Only the middle step is hard. Writing the ends as “necessary” too
uses the strength of the middle step to underwrite the whole chain, a guarantee very
common in this family of arguments and marked here.
Figure 6.1 draws the chain: the solid arrow is Theorem 6.1, the two dashed arrows are
the missing ends, and the gold band records what the single solid arrow can and cannot
carry.
21

information
conservation
an axiom
causal order
x
⪯
y
a partial order
conformal class
[g]
angle structure
potential
Φ : M →R
numerical values
step one
no theorem
blocked
step two
Theorem 6.1
proved
step three
no construction
blocked
the chain is as strong as its weakest link: the solid arrow fixes the conformal class and nothing else, so the scale factor,
the volume and the potential stay free; writing the two dashed arrows as “necessary” borrows the strength of the middle one.
Figure 6.1: The three-step chain from information conservation to the potential.
Only the
middle arrow is a theorem; the two ends are dashed, and the scale factor, the volume and the
potential remain undetermined.
One boundary: the section does not deny that steps one and three may acquire theorems later. It claims only that they have none at present, so the full chain “information
conservation determines the information potential” does not hold now and cannot serve
as a premise for other arguments.
6.5
A concrete instance at cosmological scales
A checkable instance shows that “causal order fixes only the conformal class” is no abstract limitation. Take a homogeneous and isotropic cosmological spacetime, with metric
the square of the scale factor times the negative-time-plus-spatial form.
This family is entirely conformally flat: the Weyl tensor vanishes, so all members are
mutually conformal. Causal order within the family therefore cannot distinguish different
evolutions of the scale factor — every member gives the same causal order.
Remark 6.3 (indistinguishability within a conformally flat family). Within a family
of homogeneous isotropic spacetimes any two members have the same causal order, although their scale factors may differ completely; hence causal order cannot determine the
expansion history. [Proved]
Meaning preserved: “causal order does not fix volume” is brought down to a checkable
family, showing the case is not exotic but that of the standard cosmological model itself.
Easily misread as: this makes causal order useless — it still fixes the conformal class,
which merely has a single member class in this family.
Proof. The metric of a homogeneous isotropic spacetime is the square of the scale
factor times (negative time component plus spatial curvature form). Between two spacetimes with different scale factors there is a bijection changing only the time coordinate,
mapping one to the other and preserving light cones, hence order. By the converse of Theorem 6.1 (order-preserving bijections are conformal isometries) the two are conformally
equivalent.
The point: in the most important application the strength of “causal order determines
geometry” is pressed to its minimum — it cannot even fix the expansion history. Selecting
a member of the family requires the scale factor, which comes from dynamical equations
with matter content, not from causal order.
22

Table 6.3: Resolving power of causal order at cosmological scales
object
distinguished by causal
order?
remark
conformal class
no (single within the
family)
all conformally flat
scale factor
no
needs the dynamical equations
sign of spatial curvature
no
same conformal class
matter content
no
the order carries no matter information
Reading Table 6.3. All four answers are no. The family is special in compressing the
conformal class to one, so the information carried by causal order is minimal here. Recovering resolving power requires leaving the family, by introducing anisotropy, say, when
the Weyl tensor is non-zero and causal order begins to distinguish conformal classes.
Judgement (both ends of the chain are unproved). Neither “information conservation to causal order” nor “conformal class to potential” has a formal statement; so the
full chain “information conservation determines the information potential” does not hold
and cannot be a premise for other arguments. [Programmatic]
Meaning preserved: the status of the full chain is marked “two links missing” rather
than “broadly holds”. Easily misread as: a theorem in the middle makes the whole chain
credible — a chain is as strong as its weakest link.
The judgement carries the programmatic label: it states the existence of gaps, and that
existence is itself checkable; it is not marked proved because “at present there is none”
depends on the reach of the literature survey, and the survey here is not exhaustive.
6.6
The two parts of the conformal factor
In four dimensions the conformal factor is a positive function with two adjustable parts:
an overall scale and a spatial dependence. Their effects on causal order differ and are
separated here.
The overall scale is a constant multiple. It changes volumes, redshifts and time intervals, and changes the precedence of no pair of events, so it is completely invisible to
causal order.
The spatial part varies from place to place. It changes local cone openings while
preserving which curves are null, so it too is invisible to causal order — this is the
content of Theorem 6.1, not a new conclusion. What it changes are the affine parameters
of geodesics and arrival times.
Reading. Both rows are non-empty in the second column and both give “causal order”
in the third. So for any conformal factor causal order is untouched; that is the expanded
form of “only the conformal class is fixed”.
A consequence: fixing the expansion history by causal order would require fixing the
conformal factor by other means first, and that step lies outside the causal-order theorem.
Every limitation in this chapter stems from it.
6.7
How the conformal factor shows up in three observations
The previous section split the conformal factor into an overall scale and a spatial part and
showed causal order blind to both. This section takes another angle, placing the factor
in three actual observations — redshift, arrival time, volume — to see what it leaves in
each.
23

First, redshift. Under a change of overall scale the frequency ratio between a given pair
of emission and reception events changes, so the numerical redshift changes, while “which
events are causally related” does not. Redshift is therefore a reading of the conformal
factor, not of causal order. Using an observed redshift to infer causal structure runs
backwards: causal structure carries no such information.
Second, arrival time.
The spatial part changes local cone openings, hence affine
parameters, hence coordinate times along a null curve; but the judgement “this curve
is null” is unchanged.
Arrival time is thus a functional of the conformal factor, and
causal order guarantees only that such curves exist, not how long they take.
Third, volume. Volume contains a power of the conformal factor: a change of overall
scale rescales it by a power of the dimension, and the spatial part changes the volume
element point by point. Causal order contains no volume, so no inference taking volume
as the observable can start from causal order.
Together the three give an operable criterion: a quantity that changes under a change
of conformal factor is not a reading of causal order and cannot support “causal order
determines it”. Redshift, arrival time and volume all change, so none lies within its reach.
The criterion is of one source with the last four rows of Table 6.1, only bringing “does
not determine” down to three concrete observables.
A methodological remark: the conclusion is not that causal order is unimportant
but that it fixes less than usually thought. Set beside Chapter 7 this gives the overall
judgement of the paper: what fixes geometry is causal order, what fixes numbers is
observation, and what fixes the potential is, at present, nothing.
One sentence closes the chapter: the topological necessity of causal order is the necessity of the conformal class, not of the potential; the two halves of the title each have
their point, and together they are unfinished work.
7
The Correct Statement of Thermodynamic Gravity
A frequently cited analogy is that the Einstein equation can be derived from the entropy–
area relation. The result is true, but it does not say that information conservation yields
the information potential. This chapter draws the distinction, because this misquotation
is the most frequent in the literature of this kind.
7.1
What the Jacobson-type derivation contains
The setting: take a point of spacetime and the local Rindler horizon through it; assume the heat flux through the horizon satisfies “heat equals temperature times entropy
change”; assume entropy is proportional to horizon area. The Einstein equation then
follows, with the proportionality fixed by the entropy density.
Theorem 7.1 (form of the thermodynamic conclusion). Under the three assumptions
above, the Einstein equation holds as an equation of state; the coupling constant is fixed
jointly by the proportionality in the entropy–area relation and the definition of temperature; the derivation does not give the absolute value of that proportionality. For the proof
see [5]; only the idea is given here. [Proved]
Meaning preserved: “gravity follows from thermodynamics” is made precise as “holds
as an equation of state, with the coefficient fixed by a ratio”, so that its content can be
24

checked. Easily misread as: the derivation gives the microscopic origin of gravity — what
it gives is the form of the equation and a relation among coefficients.
Sketch. Write the heat flux as the flux of the energy–momentum tensor through the
horizon and the entropy change as area change times entropy density, substitute into the
assumed equality, and require it to hold for every horizon, which forces the integrands to
agree pointwise: that is the Einstein equation. Comparing coefficients gives the coupling
in terms of the entropy density. Since only “for every horizon” is used, the absolute value
of the entropy density cannot be fixed.
Three details.
First, the temperature is the Unruh temperature, proportional to
acceleration, so it is not a free parameter. Second, the entropy–area assumption is an
input, not a conclusion. Third, the strength of the conclusion is “form of the equation”
plus “relation among coefficients”, not “all coefficients”.
7.2
What it does not say
The conclusion contains no object called “potential”. It concerns an equation for the
metric, not the construction of a scalar function.
The usual conflation runs: “since
gravity follows from entropy, the information potential also follows from entropy” —
which replaces “an equation for the metric” by “the construction of a scalar function”,
with no known derivation between them.
Proposition 7.2 (the two propositions are not interchangeable). “The Einstein equation
follows from the entropy–area relation” and “the information potential follows from information conservation” are different propositions: the conclusion of the first is a tensor
equation, of the second a scalar function; the first has a theorem, the second no formal
statement. [Proved]
Meaning preserved: the conclusion types are separated (tensor equation against scalar
function), so that the leap from the first to the second is documented as invalid. Easily
misread as: the two are two ways of saying one thing — different conclusion types cannot
share a derivation.
Proof. By Theorem 7.1 the conclusion of the first is the Einstein equation, whose
unknown is the metric; if the second held, its conclusion would be a function on a state
space. The unknowns differ in type, and the first constrains no scalar function, so it does
not imply the second. Whether the second can be reached another way is not judged
here.
The practical use: the authoritative result “thermodynamic gravity” can no longer
be cited in support of “the potential is derivable”. What citing it supports is a deep
connection between gravity and thermodynamics, not the unique determination of a
potential.
7.3
The standing of the three premises
The three premises of Theorem 7.1 have different standings and cannot be lumped together.
Local equilibrium: this is what allows thermodynamic quantities to be defined locally;
without it neither temperature nor entropy is defined. It is usually a good approximation
at weak gravity and short distances.
25

Existence of a horizon: the Rindler horizon exists for any accelerated observer at any
point, but the notion of “heat flux through the horizon” requires a specific horizon, and
different choices give different fluxes.
Linearity of entropy in area: the strongest of the inputs. If entropy carries higherorder terms in area, the resulting equation carries higher-curvature terms and changes
form.
Table 7.1: Standing of the three premises
premise
nature
if it fails
verdict here
local equilibrium
approximation, usually valid
temperature and entropy undefined
acceptable
existence of horizon
constructive, always available
flux depends on the choice
choice must be
stated
linearity in area
strong input
equation gains higher-order terms
not a theorem
Reading Table 7.1. The third row is the only strong premise and the only place where
substitution is possible. Anyone who takes it for a theorem will read the whole derivation
as “more from fewer assumptions”, when in fact it is one equation from one strong
assumption.
7.4
What the chapter means for the paper
The role of the chapter is negative: it removes an analogy often used to support “the
potential is derivable”. The removal does not deny the derivation; it points out that its
conclusion type differs from “potential”.
Table 7.2: Actual content of three common citations
citation
actual content
supports
does not support
thermodynamic
gravity
equation as equation of
state
a link between gravity and
thermodynamics
derivability of the
potential
causal order
theorem
determines the conformal
class
foundational status of causal
structure
derivability of the
potential
free energy
theorem
dissipation rate computable
computability of dissipation
fixability of the potential
Reading Table 7.2. The third column of all three rows says “a link exists”, the fourth all
say “the potential is derivable”. The contrast shows that none of the three hard results
cited supports the core of the original claim; what they share is a conclusion type different
from “potential”.
7.5
Three sources of the entropy–area relation
The assumption “entropy is proportional to area” has three possible sources, with different
constants and different credibility. They are separated here because they are often merged
into one sentence.
The first is black-hole thermodynamics:
the horizon area with the Bekenstein–
Hawking formula gives the proportionality, the constant containing Planck’s and
Newton’s constants. The second is entanglement entropy: the entropy of a traced-out
region grows by an area law in specific situations, with a proportionality depending on
the ultraviolet cutoff. The third is holography: boundary degrees of freedom scale with
volume while appearing as an area law in the bulk.
26

Table 7.3: Comparison of the three sources
source
proportionality
conditions
credibility
black-hole
thermodynamics
one quarter (Planck units)
a horizon exists
high (semiclassical)
entanglement entropy
depends on the cutoff
specific states and regions
medium (model
dependent)
holography
depends on the duality
specific backgrounds
medium (conjectural)
Reading Table 7.3.
The proportionality differs across the three rows, so “entropy is
proportional to area” does not mean the same constant in the three sources. Theorem 7.1
uses only that some proportionality exists, not its value, so all three support it; but
interpreting the proportionality as a specific constant requires choosing a source first.
One boundary: the section does not judge which source is right. It notes only that
treating the entropy–area relation as established requires saying which source, or the
constant cannot be checked.
7.6
The three sources are not equally strong
The three sources of entropy and area are often cited side by side as if they supported
each other. In fact their strengths differ greatly, and the differences are set out here because side-by-side citation lets the weakest borrow the credit of the strongest. A grouping
must come first: Table 7.3 of Section 7.5 separates sources of the proportionality (blackhole thermodynamics, entanglement entropy, holography), while this section separates
strengths of argument (the cloning argument, derivation from an equation of state, microstate counting); the two groupings are not the same objects and must not be matched
by number.
The first (the cloning argument) gives necessity: if area did not grow with information,
copied states could be distinguished, conflicting with linear superposition. This is the
strongest, because its premises are fewest.
The second (field equations from an equation of state) gives compatibility: given an
equation of state and the area relation, the form of the field equations is fixed up to an
integration constant. This is intermediate, because its premises include the independently
unverified assumption that entropy is proportional to area.
The third (microstate counting gives the coefficient) gives the value: counting degrees
of freedom reproduces the quarter. This is the weakest, because the counting depends
on a cutoff scheme, and the fact that different cutoffs give the same coefficient is often
taken as support when it shows only insensitivity to the cutoff.
Reading. The columns run from stronger to weaker. Citing “the entropy–area relation has
been proved” should say which of the three, because only the first deserves “necessary”.
One boundary: the section does not rule the third wrong. It gives the correct coefficient; its derivation is merely insufficient to support the converse assertion that area
therefore is information. A correct coefficient is not a correct explanation.
One sentence closes the chapter: thermodynamic gravity shows that gravity can be
restated in thermodynamic language, not that the potential can be uniquely fixed by
axioms; the latter needs a consistency or uniqueness theorem, not an analogy.
27

8
Consequences of Ex-Ante Registration
This chapter turns the commitments of the first seven into ex-ante form: under the frozen
rules R1, given a window and an indicator, a certain outcome is predicted. The point of
the ex-ante form is to write “refutable” as specific conditions.
8.1
Two machine-decidable items
Corollary P1 (the free-energy sequence is non-increasing). Under R1, with an
arbitrary time window and the indicator the sampled sequence of the free energy along
single-well diffusion, the sequence will be non-increasing; the criterion is that the differences of adjacent triples are non-positive. What is proved is the executability of the
criterion, not that observations in the window have been obtained. [Proved]
Meaning preserved: the dissipation theorem becomes a pointwise checkable condition,
giving the numerical implementation a criterion. Easily misread as: monotonicity equals
the theorem — at low temperature with many wells the sampling is not ergodic and the
empirical free energy can rise.
Two classes of counterexample input must be rejected: many wells at too low a
temperature, where sampling is not ergodic in finite time and the empirical free energy is
not monotone; and diffusion with a non-gradient drift, where the free energy is no longer
a Lyapunov function. Neither is a failure of the criterion; in both the premises fail.
Corollary P2 (two non-equivalent Lyapunov functions exist). Under R1, with a
twelve-month window and the indicator “whether there exist two strict Lyapunov functions not equivalent under reparametrisation”, the answer will be yes. What is proved
is that the criterion can be constructed on the spot, not that the existence has been
confirmed by observation. [Proved]
Meaning preserved: “non-uniqueness” becomes an existence criterion that can be constructed and checked at once. Easily misread as: exhibiting two functions is enough —
one must prove they are not in the same equivalence class.
Two classes of counterexample input must be rejected: defining the equivalence class
as “differing by a constant”, which artificially excludes reparametrisation and voids the
criterion; and giving two functions without verifying they fall in different classes, when
pass or fail cannot be decided.
8.2
One human adjudication and one undecidable item
Corollary S1 (the choice of equivalence class needs human adjudication). The
step needing adjudication is “uniqueness relative to which equivalence class”. A machine
can prepare the counts of functions in each class but cannot choose for the author.
[Programmatic]
Meaning preserved: “unique relative to what” is marked as one non-automatable human
choice, so that “unique” must carry its reference. Easily misread as: adjudication is mere
inconvenience — it is a logical gap that a stronger machine does not remove.
The criterion is whether the chosen class is written out explicitly; the failure condition
is that the class depends on the data still to be explained.
Corollary U1 (unique derivation is undecidable).
The claim “the information
potential is uniquely derived from two axioms” is at present undecidable: its formal
statement is missing, and it has neither a domain nor an expression. [Proved]
28

Meaning preserved: a claim without a formal statement is marked undecidable, which
prevents its use as a premise. Easily misread as: undecidable means possibly true — it
means there is no decidable content.
This item is marked proved because “the claim has no formal statement” is itself a
checkable fact (ledger entry C3), not a to-do.
Table 8.1: Criteria and failure conditions of the four corollaries
no.
type
criterion
failure condition
P1
machine decidable
differences of adjacent triples
non-positive
many wells at low temperature, or
non-gradient drift
P2
machine decidable
two functions in different classes
exist
the class is badly defined
S1
human
adjudication
the class is written out
the class depends on unexplained data
U1
undecidable
no formal statement
becomes decidable once a formal statement is
given
Reading Table 8.1. The fourth column must be read with the third. The failure condition
of U1 is that the gap is filled, so it is an entry that disappears as work proceeds — precisely
why it should be registered.
8.3
The common structure of the corollaries
All four have the form “under R1, within window W the indicator X will read Y ”. The
window must be timeable, the indicator computable, the reading comparable; missing
one, the corollary degrades to a wish.
P1 and P2 have all three slots and are decidable; S1 lacks the “reading” slot (a
verdict is not a number) and can only be given by a person; U1 lacks the “indicator”
slot (no computable quantity) and is undecidable. The three kinds of gap correspond to
three remedies: supply a tolerance, supply a standard of adjudication, supply a formal
statement.
8.4
Criteria for five misreadings
Table 8.2: Five misreadings and their criteria
misreading
shows up as
criterion
correct reading
dissipation read as
production
saying the free energy yields
the potential
check whether the potential already
appears in the definition
the potential is an
input
non-uniqueness read
as equivalence
saying reparametrisation
only changes notation
check whether the numerical value of
the potential changes
values change,
orbits do not
conformal read as
isometric
saying causal order fixes
geometry
check whether the conclusion contains
the conformal factor
only the conformal
class is fixed
equation of state
read as origin
saying entropy yields all of
gravity
check whether the coefficient is fixed
only a relation is
given
undecidable read as
unknown
saying the claim may be
true
check whether there is a formal
statement
no content to
decide
Reading Table 8.2. The third column always asks for one check. The first row matters
most: the definition of the free energy already contains the potential, so “the free energy
is derived” does not carry over to “the potential is derived”. This circularity is the easiest
to skip when citing.
29

8.5
Which half can be given to a machine
Half the value of an ex-ante corollary is form, half verdict. The formal half can be given
to a machine, the verdict half cannot. The division is written out here because conflating
the two is the main way automated theorem proving is misused.
Three things a machine can do: check whether a statement is derivable from given
axioms (and give a countermodel if not); check whether two normalisations give the same
equivalence class; check whether a label conflicts with its proof status (marked proved
while the text records no numerical value, say).
Two things a machine cannot do: decide whether an interpretation oversteps; decide
whether a corollary really precedes measurement.
Both depend on judging what the
statement says, while a formal system handles only whether it is derivable.
Reading. The first three lines are what the ledger of this paper can do (C3 is one machine
check not run). The last two are why the three families of labels exist: they are not given
by a machine but judged by the author under the rules, and must therefore leave a trace.
A corollary: if the promotion of a claim rests on “verified by machine” while the claim
belongs to the last two lines, the promotion oversteps. Nothing in the last two lines is
claimed here to be machine verified.
One boundary: only five classes are listed. Finer misreadings (necessary conditions
taken as sufficient, the local taken as global) are scattered through the remarks of the
chapters and are not repeated here.
9
Summary, Ledger and Consistency Check
This chapter merges the 30 numbered statements of the preceding eight chapters into
one ledger, gives the criteria and the rules for moving between labels, lists the unfinished items, states the citation closure and the delivery boundary, and finally runs six
consistency checks. No new conclusion is introduced.
9.1
The three labels and the total ledger
The labels are as in Chapter 1: proved means the statement and its conditions are closed
inside the paper and recomputable; programmatic means the direction is clear but one
link is missing, the gap being named item by item; measured means a number depending
on external data or a human reading, which must carry “evidence and not theorem”.
There is one measured entry (ledger C1) and four programmatic ones.
30

Table 9.1: Total ledger of the numbered statements (30 rows), part one: rows 1.1 to 4.5
no.
statement
label
basis or gap
1.1
potential, flow and causal order belong to
different structures
proved
Definition 1.1, different types
1.2
the strong reading and the weak reading differ
in strength
proved
Table 1.1, different quantifiers
1.3
the three labels are demarcated from the
identification convention
proved
demarcation rule, Section 1.3
2.1
the three rules of R1 and no backfill
proved
rule book text and freezing date
2.2
C1: the free-energy sequence is monotone
measured
five sample points, random seed
seven
2.3
C2: the cubic composite still decreases
proved
construction, zero preserved
2.4
C3: no formal statement, not run
proved
a status fact, not an assertion
3.1
the free energy does not increase
proved
Theorem 3.1, first half, integration
by parts
3.2
the equality case gives the Boltzmann form
proved
Theorem 3.1, second half, gradient
identically zero
3.3
the free energy yields no potential
proved
Proposition 3.2
3.4
the three writings have different conditions
proved
Remark 3.3
4.1
monotone reparametrisation gives a new
function
proved
Theorem 4.1, chain rule
4.2
reparametrisation leaves orbits and critical
points fixed
proved
Theorem 4.1, second half, positive
factor
4.3
the equivalence class is characterised by
monotone composition
proved
Proposition 4.2
4.4
the dynamics needs only the equivalence class
proved
Remark 4.3
4.5
uniqueness has to be bought by normalisation
programmatic
the three normalisations of Table 4.2
are all conventions
Table 9.2: Total ledger of the numbered statements, part two: rows 5.1 to 8.4
no.
statement
label
basis or gap
5.1
the orbits depend on the metric
proved
Theorem 5.1, collinearity of the
right-hand sides
5.2
the conformal class determines the orbits
proved
Proposition 5.2, inverse metric
scaling
5.3
above three dimensions the conformal difference
cannot be absorbed
proved
Remark 5.3, Weyl tensor
5.4
the flow needs potential, metric and initial value
programmatic
none of the three is fully given
6.1
causal order is a partial order
proved
Definition 6.1, three properties
6.2
causal order determines the conformal class
proved
Theorem 6.1, null geodesics generate
cones
6.3
the conformal factor leaves one functional
degree of freedom
proved
Remark 6.2, dimension count
6.4
only the middle link of the three-step chain has
a theorem
programmatic
the two ends have no formal
statement
7.1
the thermodynamic derivation gives the form
and a coefficient relation
proved
Theorem 7.1, pointwise equality
7.2
the two propositions have different conclusion
types
proved
Proposition 7.2, tensor equation
against scalar function
8.1
P1: the free-energy sequence is non-increasing
proved
the criterion and two refused inputs
8.2
P2: two functions in different classes exist
proved
the criterion and the class
requirement
8.3
S1: choosing the class needs human adjudication
programmatic
no selection quantity inside the frame
8.4
U1: unique derivation is undecidable
proved
no formal statement, ledger C3
Reading Tables 9.1 and 9.2. The columns are number, statement, label, basis or gap. For
the 25 proved rows the basis traces back to a concrete formula or construction (integration
by parts, scaling by a positive factor, the square in the inverse-metric scaling, the Weyl
tensor, null geodesics generating the cones); the four programmatic rows name the missing
link. Numbers carry a decimal point matching the chapter, for easy reference.
31

Ch. 1
Ch. 2
Ch. 3
Ch. 4
Ch. 5
Ch. 6
Ch. 7
Ch. 8
3
3
1
4
4
1
3
1
3
1
2
3
1
one bar per chapter, one unit per statement
25
proved
statement and conditions closed
4
programmatic
one link missing, the gap named
1
measured
external data or
a human reading
Figure 9.1: The 30-row ledger by chapter and label: 25 proved, 4 programmatic, 1 measured.
The single measured row is C1, the monotone free-energy sequence, and it sits in Chapter 2
with the record it comes from; the four programmatic rows sit one per chapter in 4, 5, 6 and 8.
Chapters 1, 3 and 7 contain proved rows only.
9.2
Criteria for moving between labels
Upgrading from programmatic to proved needs three things, none optional: the gap is
filled by a recomputable formula or lemma; the new link has its own citation closure; the
conditional depth is stated after upgrading.
Downgrading needs one of two things: the basis is overturned by recomputation, or an
external endpoint it relies on cannot be checked. There is one instance here: the original
form of Section 4.5 treated “normalisation” as a step that could be derived naturally; on
checking, the three normalisations each depend on an external input, so the item was
downgraded to programmatic (falsification record I-4).
The measured entry cannot be upgraded to proved, since its input contains a random
seed, nor downgraded to programmatic, since it has a criterion and raw output. Measured
is a third label, not a transitional one.
9.3
Unfinished items
Each of the four programmatic entries corresponds to one gap. First, the normalisation
of uniqueness (4.5) lacks a principle not depending on external input. Second, the three
pieces of data (5.4) lack a form for the potential, a choice of metric and an origin for
the initial value. Third, the first link of the chain (6.4) lacks a formal statement from
information to causal order. Fourth, the adjudication of the equivalence class (8.3) lacks
an automatable standard, and the paper judges it in principle non-automatable.
Two further items are not gaps but must be declared. First, Theorem 6.1 requires
causal well-behavedness; spacetimes with closed causal curves are excluded, and no unconditional cosmological claim is made. Second, among the three premises of Theorem 7.1
the linearity of entropy in area is a strong input, and the paper does not claim it follows
from more basic principles.
32

9.4
Citation closure and delivery boundary
Citation closure is checked in order: all fourteen references appear at least once in the
body. The key endpoints: the variational form and the transport distance from [1] and
[2]; the standard treatment of the Fokker–Planck equation from [3]; the general theory of
gradient flows and stability from [4]; thermodynamic gravity from [5] and [6]; the causal
order theorem from [7]; the global theory of causal structure from [8]; the foundations
of measure and integration from [9]; convergence in the analytic case from [10]; gradient
flows in metric spaces from [11]; the Langevin equation from [12]; the maximum entropy
principle from [13]; the global structure of spacetime from [14].
The delivery boundary has six clauses.
First, the paper does not deny the value
of the free energy.
Second, it does not claim that causal order is irrelevant.
Third,
the conclusion of Theorem 4.1 is non-uniqueness, not that the potential is meaningless.
Fourth, the conclusion of Theorem 5.1 is that orbits depend on the metric, not that they
cannot be determined. Fifth, Theorem 6.1 fixes only the conformal class. Sixth, the
single measured entry verifies no theorem.
Note. This paper is a settlement volume inside the series. The series letter in the title, the
read-only ledger of Chapter 2, the falsification and correction record, and Appendices F
and G are internal trace configurations; the rest (Chapter 1, Chapters 3 to 8, Appendices
A to E and H) is mathematical content readable on its own. For an external submission
the deletion list is: remove Chapter 2, remove the falsification record, remove Appendices
F and G, rewrite phrases such as “the original claim” as neutral narrative, drop the series
letter and choose an independent title; the mathematical conclusions and Tables 1.1, 2.1,
3.1, 4.1, 5.1, 6.1, 7.1, 8.1 and 9.1 stay unchanged line by line.
Table 9.3: Consistency check (six items)
item
content
result
labels against the
ledger
the 30 rows match the labels in the chapters one by one
consistent
recomputation of
numbers
the sequence from 3.6897 down to −0.4490, the cubic
composite, the conformal scaling
C1 five-point sequence
monotone, cubic composite,
conformal factor
uniform
convention
the free energy is defined with the potential divided by
temperature throughout
consistent
reference
numbering
fourteen items, body and list in one-to-one correspondence
consistent
label discipline
the single measured entry appears only in the ledger and
Chapter 8
consistent
tense discipline
not_run and C3 are never cited in the perfect tense
consistent
Reading Table 9.3. The third item is the most important self-check: if the free energy were
written somewhere as a functional not containing the potential, the “yields no potential”
conclusion of Chapter 3 would fail. The fifth and sixth echo Chapter 2.
9.5
The place of this volume in the series
This is Volume I, in charge of “whether the potential can be uniquely derived”. The
neighbouring volumes divide the work as follows.
33

Table 9.4: Division of work with the neighbouring volumes
volume
what it governs
relation to this paper
H
what the dynamical layer can buy
Chapter 6 supplies it with a counterexample of the same type
J
whether η = ln 2 is necessary
the discussion of units and conventions has the same source
0
stability criteria and tail bounds
this paper borrows its three-tier labels
Reading Table 9.4.
The second row is the real interface: Theorem 6.1 of Volume H
compares basins, Theorem 4.1 here compares numerical values of the potential; both
make “non-uniqueness” concrete and can be read together without depending on each
other. “Same source” in the third row means that both volumes handle the pattern “a
convention presented as a necessity”, not that they share a theorem.
9.6
What this volume does not do
Stating what is not done is more useful than repeating what is. Five items are listed, all
within what a reader might expect and this volume leaves untouched.
First, the volume constructs no specific potential. Every conclusion is a statement
about statements concerning the potential, and no potential that can be substituted into
a computation is given.
Second, it does not discuss quantisation of the potential. Chapters 3 and 5 are classical, and quantisation belongs to later volumes.
Third, it does not judge the applicability of the causal order theorem in higher dimensions. Chapter 6 states causal well-behavedness as a condition and does not settle
whether it holds there.
Fourth, it gives no microscopic mechanism for thermodynamic gravity. Chapter 7
uses the relation only, not its origin.
Fifth, it does not assess the standing of information conservation as an axiom. Chapter
1 lists it as a premise to be checked, and Chapter 6 notes only that one link between it
and the potential is missing.
Reading. The last two are left as “undetermined” because this volume cannot judge who
should handle them. Leaving a blank is more honest than a forced assignment.
One more point for the internal record: every negative conclusion here has the form
“a certain chain does not exist”, and the strength of such a conclusion depends on the
reach of the survey. If a later volume constructs a chain this one calls non-existent, the
corresponding entry should be rewritten, not defended. The attitude is recorded here
so that the falsification condition is as definite as the conclusion: the way to refute this
volume is to exhibit an explicit potential uniquely derived from causal order or from the
free energy without introducing any external input.
A direction warning: this volume borrows the label system of Volume 0, not its
theorems; a passage reading “since Volume 0 proved a certain conclusion, this holds” is
a mistake in direction.
9.7
Section numbers, repeated passages and counts
Three structural flaws were left by the drafting, not mathematical errors but enough to
make the table of contents disagree with the text. They are recorded with their checks
so that later volumes can reuse the procedure.
The first is a gap in the section numbers. Chapter 4 jumps from 4.4 to 4.6, and the
number 4.5 never appears in a heading, while four places — the upgrade rules, the list
34

of unfinished items and the falsification record — cite “Section 4.5”. A reader following
the contents cannot find 4.5 and concludes that a whole section was deleted. Check:
extract every “Section n” reference and compare once with the list of headings; a missing
number shows at once. The remedy here was to renumber the heading 4.6 to 4.5, leaving
the citations untouched.
The second is a duplicated section. Section 6.6, “two degrees of freedom of the conformal factor”, appeared twice, heading and five paragraphs, almost word for word; the
duplication came from two insertions never merged. Check: count every section heading
over the whole text, twice meaning a duplicate, then compare the opening sentences of
adjacent sections, above ninety per cent similarity requiring a merge. The remedy here
was not to delete but to rewrite the second copy as Section 6.7, “the conformal factor
in three observations”, approaching it through redshift, arrival time and volume, so that
duplication became complementarity.
The third is loose labelling. The two corollaries of Section 8.1 carry [Proved] while
Chapter 8 describes itself as ex-ante registration; without a qualifier a reader takes “the
criterion is executable” for “the observation has been obtained”. Check: for every proved
corollary, see whether the basis column states a criterion or a result. The remedy here
was to add one qualifying sentence at the end of each corollary, leaving the ledger row
untouched.
Together the three give a drafting rule: before delivery, call the roll three times — over
section numbers, over headings, over labels. The first catches gaps, the second duplicates,
the third whether “proved” oversteps. None requires reading the content, only lists and
counts, so all three can be given to a machine and should be.
One boundary: the section does not claim that structural flaws leave the content
unaffected. On the contrary, a gap makes citations fail and a duplicated section makes a
reader suspect the whole text was never read through; neither changes the mathematics,
both change credibility. Structural checks are written into the ledger so that “passed”
has something specific to mean.
9.8
Falsification and correction record
This subsection registers the ideas refuted during drafting, one line each, in the form
“original idea →how refuted →where it was capitalised”.
I-1. Idea: the free energy is derived, so the potential is thereby fixed. →The definition of
the free energy contains the potential and the temperature, and the identity holds for any
potential, so the identity does not constrain it. →Proposition 3.2 and the last two rows
of Table 3.2, separating “the free energy is computable” from “the potential is fixed”.
I-2. Idea: non-uniqueness of the Lyapunov function affects only notation and can be
ignored. →Reparametrisation changes the numerical and critical values of the potential,
and the thermodynamic reading (a critical value is a mass) depends on the representative.
→The two-layer distinction of Remark 4.3 and the list of invariants in Table 4.1.
I-3. Idea: in small two-dimensional examples changing the metric does not move the
landing point, so the metric can be dropped. →Every two-dimensional metric is locally
conformal to the flat one and conformal changes leave orbits fixed, a dimension-specific
accident; above three dimensions conformal flatness becomes an extra condition.
→
Proposition 5.2 and Remark 5.3, confining “the metric can be dropped” to two dimensions.
I-4.
Idea: uniqueness of the potential follows naturally from normalisation, with no
extra input. →Each of the three usual normalisations depends on an external input
35

(a conventional constant, one piece of geometric data, observational data), none being a
theorem. →Table 4.2 and the downgrade of Section 4.5 to programmatic, with the gap
noted in the ledger row 4.5.
I-5. Idea: causal order determines geometry, hence also the information potential. →
The Malament-type theorem concludes conformal isometry and fixes only the conformal
class; the conformal factor is one functional degree of freedom and is not determined. →
Theorem 6.1 and Remark 6.2, with the last four rows of Table 6.1 listing what is not
determined.
I-6. Idea: thermodynamic gravity supports “the information potential is derivable”. →
That derivation concludes a tensor equation plus a coefficient relation, with the metric
as unknown; “the potential is derivable” asks for a scalar function, a different conclusion
type. →Proposition 7.2 and the “supports / does not support” columns of Table 7.2.
I-7. Idea: the relative-entropy, free-energy and transport-distance formulations can be
interchanged without condition. →The transport form requires a length structure and
geodesic convexity, the relative-entropy form a unique stationary state, and the freeenergy form has the weakest conditions. →Remark 3.3 and the “applies” column of
Table 3.1.
I-8. Idea: the two halves of the title can be merged into one derivation chain. →Of the
three links only “causal order to conformal class” is a theorem; the first has no formal
statement and the last no construction.
→The three statuses of Table 6.2 and the
conclusion of Section 6.4.
Self-limitation. The eight fall into three classes by failure type. The first is circularity,
two entries (I-1, I-4): the object derived already appears among the premises, or the
uniqueness derived is bought by an external input. The second is range of validity, three
entries (I-3, I-7, I-2): a conclusion valid in a small range taken for the rule. The third is
type mismatch, three entries (I-5, I-6, I-8): a tensor equation, a partial order and a scalar
function, three objects of different types, taken for one. The third class is the hardest to
self-check, because it does not show as a miscalculation but as “both sentences true, and
together not true”.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and the literature review of this article were assisted by Deepseek.
Please
visit https://github.com/cangzeng/agent-math-ledger and https://github.com/
cangzeng/agent-physics-ledger to find more open questions. Comments and discussion are welcome!
References
[1] Jordan, R., D. Kinderlehrer, and F. Otto. “The variational formulation of the
Fokker–Planck equation.” SIAM Journal on Mathematical Analysis 29, no. 1 (1998):
1–17.
36

[2] Otto, F. “The geometry of dissipative evolution equations: the porous medium equation.” Communications in Partial Differential Equations 26, no. 1–2 (2001): 101–174.
[3] Risken, H. The Fokker–Planck Equation: Methods of Solution and Applications. 2nd
ed. Berlin: Springer, 1996.
[4] Arnold, V. I. Geometrical Methods in the Theory of Ordinary Differential Equations.
2nd ed. New York: Springer, 1988.
[5] Jacobson, T. “Thermodynamics of spacetime: the Einstein equation of state.” Physical Review Letters 75, no. 7 (1995): 1260–1263.
[6] Padmanabhan, T. “Thermodynamical aspects of gravity: new insights.” Reports on
Progress in Physics 73, no. 4 (2010): 046901.
[7] Malament, D. B. “The class of continuous timelike curves determines the topology
of spacetime.” Journal of Mathematical Physics 18, no. 7 (1977): 1399–1404.
[8] Hawking, S. W., and G. F. R. Ellis. The Large Scale Structure of Space-Time. Cambridge: Cambridge University Press, 1973.
[9] Lieb, E. H., and M. Loss. Analysis. 2nd ed. Providence: American Mathematical
Society, 2001.
[10] Simon, L. “Asymptotics for a class of non-linear evolution equations, with applications to geometric problems.” Annals of Mathematics 118, no. 3 (1983): 525–571.
[11] Ambrosio, L., N. Gigli, and G. Savaré. Gradient Flows in Metric Spaces and in the
Space of Probability Measures. Basel: Birkhäuser, 2005.
[12] Pavliotis, G. A. Stochastic Processes and Applications. New York: Springer, 2014.
[13] Jaynes, E. T. “Information theory and statistical mechanics.” Physical Review 106,
no. 4 (1957): 620–630.
[14] Wald, R. M. General Relativity. Chicago: University of Chicago Press, 1984.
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
37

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
[23] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure H: Constraint-Network Phase-Transition Dynamics and the Emergence of
the Mass Spectrum. Zenodo. https://doi.org/10.5281/zenodo.24909460.
Appendix A. Table of Symbols
Table A.1: Principal symbols
symbol
meaning
first appearance
Φ
potential function
Definition 1.1
ρ
probability density
Theorem 3.1
T
temperature
Theorem 3.1
F
free energy
Theorem 3.1
ψ
monotone reparametrisation
Theorem 4.1
g
Riemannian metric
Theorem 5.1
u
half the logarithm of the conformal factor
Proposition 5.2
p, q
points of spacetime
Definition 6.1
H
relative entropy
Section 3.3
δ
difference symbol
Section 8.1
Reading Table A.1. The fifth and seventh rows are easily confused: ψ acts on the values
of the potential (reparametrisation), u on the metric (conformal change). Both change
numbers without changing orbits, but at different layers.
Appendix B. Computing the Free-Energy Dissipation
This appendix writes out the integration of Theorem 3.1 in full, for line-by-line checking.
Step one, the continuity equation: the time derivative of the density equals minus
the divergence of the sum of drift and diffusion fluxes, the drift flux being the density
times the gradient of the potential and the diffusion flux minus the temperature times
the gradient of the density.
Step two, differentiate the free energy in time, replace the time derivative by a divergence, and obtain a volume integral.
38

Step three, integrate by parts, moving the divergence onto the test function. The
boundary term vanishes when the density decays fast enough.
Step four, rearrange the integrand. The drift and diffusion terms each contribute one
half, and together give minus the density times the square of (the gradient of the log
density plus the gradient of the potential divided by the temperature).
Step five, the equality case: the integrand vanishes identically, that is, the gradient
of the log density equals minus the gradient of the potential divided by the temperature,
which integrates to a density proportional to e−Φ/T.
Of the five steps only the third needs a condition (vanishing boundary term). On a
compact manifold it holds automatically; off compactness the density must decay at infinity, a condition not listed in the statement of the theorem, an implicit premise supplied
here.
Appendix C. Equivalence Classes and Orbits
The necessity direction of Proposition 4.2 uses the fact that the proportionality factor is
constant along an orbit; the proof is given here.
Let two potentials Φ and Ψ give the same family of orbits. At any non-critical point
the two orbits share a tangent direction, so the two gradients are collinear: the gradient
of Ψ equals a positive λ times the gradient of Φ.
Differentiate Φ along the orbit: the derivative of Ψ along the orbit equals λ times that
of Φ. On the other hand, if Ψ is a function of Φ, written Ψ = h ◦Φ, then the derivative
of Ψ along the orbit is h′ times that of Φ. Comparing gives h′ = λ, so λ is constant along
the orbit.
The conclusion that λ is a function of Φ needs λ constant on each level set. That step
requires the level sets to be connected; if they are not, λ may differ between branches, the
equivalence class is larger, and the conclusion of Proposition 4.2 must be stated branch
by branch.
Table C.1: Conditions for the characterisation of the class
condition
role
if it fails
non-critical point
collinearity of the gradients is meaningful
critical points judged separately
connected level sets
λ can be written as a function of Φ
the class splits by branch
positive proportionality
guarantees strict increase
reversed flow, same orbits, time reversed
Reading Table C.1. The second row is the condition not emphasised in the body and
supplied here: when level sets are disconnected, “differing by a monotone composition”
is only necessary for the class, not sufficient.
Appendix D. Computing the Conformal Scaling
The proof of Proposition 5.2 uses one matrix inversion; it is written out here.
Let the second metric be e2u times the first. The inverse of a metric satisfies “inverse
times metric equals the identity” by definition, and substitution gives the inverse of the
second metric as e−2u times the inverse of the first.
Hence the second gradient equals the second inverse applied to dΦ, that is e−2u times
the first gradient. The two have the same direction and lengths differing by e−2u.
39

Conclusion: the orbits coincide, and the speed is scaled by e−2u. The change of time
parametrisation is the integral of e2u along the orbit.
Table D.1: Three quantities under a conformal scaling
quantity
transformation
remark
gradient direction
unchanged
multiplied by a positive factor
gradient norm
multiplied by e−2u
pointwise
orbit
unchanged
fixed by the direction
speed
multiplied by e−2u
time parametrisation changes
Reading Table D.1. The second and fourth rows are two readings of one factor: norm
and speed scale alike, so how fast the motion is changes while which path it takes does
not.
Appendix E. Conditions of the Causal Order Theorem
Each of the three conditions of Theorem 6.1 corresponds to one class of counterexample,
listed here.
Two-way order preservation cannot be weakened to one way: a bijection preserving order in one direction only can map two incomparable points to comparable ones,
destroying the cone structure, and “conformal isometry” fails.
Causal well-behavedness cannot be dropped: with a closed causal curve any two points
are comparable, the order degenerates, and the cones are no longer determined by the
order.
The distinguishing condition cannot be dropped: if two points have the same causal
past and future, the order cannot tell them apart, and a bijection may permute them
without breaking the order.
Table E.1: The three conditions and the counterexample types
condition
if removed
counterexample type
two-way order preservation
cones can be flattened
one-way map
causal well-behavedness
the order degenerates
spacetime with a closed curve
distinguishing condition
points indistinguishable
two points with the same past and future
Reading Table E.1. None of the three counterexamples needs a complicated construction;
all are structural degenerations. The conditions are not technical decoration: each blocks
one concrete failure.
Appendix F. Raw Ledger Output
Table F.1: Raw output of the three records
no.
input
raw output
verdict
C1
temperature 0.5, step 0.001, two hundred
thousand steps, seed 7
3.6897, 1.1056, 0.1695, −0.3045,
−0.4490
monotone decrease
C2
the cubic function
strictly increasing, zero preserved
non-uniqueness
holds
C3
no formal statement
not run
undecidable
40

Reading Table F.1. The five numbers of the first row are sampled at logarithmic spacing;
the uneven spacing is design, not omission. Citing the row allows “monotone” only, not
the specific values as a general result.
Appendix G. Record Status and Labels
Table G.1: Status and label of the three records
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
proved
yes (2.3)
C3
not run
none
no
Reading Table G.1. The third row does not enter the ledger, but its not-run status is
registered in Chapter 8 as the proved meta-statement U1. What enters the ledger is the
fact that the claim has no formal statement, not the assertion that the potential has some
form.
Appendix H. Terminology
Table H.1: Six pairs of near-synonyms
term A
term B
difference
usage here
derive
constrain
unique determination against
membership of a set
the strong and weak readings
respectively
reparametrisation
conformal
change
acts on the potential against acts on
the metric
kept apart
conformal class
isometry class
differing by a positive function
against by an isometry
Theorem 6.1 gives the former only
equation of state
microscopic
origin
form against mechanism
Theorem 7.1 gives the former only
undecidable
unknown
no content against truth
undetermined
U1 uses undecidable
representative
equivalence
class
one member against the whole
uniqueness is meaningful at the
representative level only
Reading Table H.1. The first and sixth pairs are the most often conflated: saying “the
potential is derived” when all that has been done is “the potential falls in some equivalence
class”. The fourth matters most when citing thermodynamic gravity: an equation of state
is not a microscopic origin.
Appendix I. Recomputing Sequences, Scalings and
Counts
This appendix recomputes the five sample points of ledger C1, the scaling factor of
Proposition 5.2 and the counts of Chapter 9, group by group, giving only input, formula
and result.
Group one, the C1 sequence. The five points are 3.6897, 1.1056, 0.1695, −0.3045,
−0.4490; the successive differences are −2.5841, −0.9361, −0.4740, −0.1445, all negative,
41

so the sequence is non-increasing.
The absolute differences shrink from step to step,
matching the “fast then slow” shape of dissipation.
Group two, the cubic composite. Take ψ(s) = s3, strictly increasing on the reals
and vanishing at zero; a strictly decreasing Φ gives a strictly decreasing composite; ψ′
vanishes only at zero, so the composite has the same critical set as Φ. Non-uniqueness
holds.
Group three, the conformal scaling. With g2 = e2ug1 the inverse is g−1
2
= e−2ug−1
1 ;
the second gradient is e−2u times the first, with the same direction and norm scaled by
that factor; the change of time parametrisation is the integral of e2u along the orbit.
Group four, the count of thirty rows. Table 9.1 and Table 9.2 carry 30 rows: 25
proved, 4 programmatic (4.5, 5.4, 6.4, 8.3), 1 measured (2.2). Twenty-five plus four plus
one is thirty, in agreement with the abstract, with Section 9.1 and with the first item of
Table 9.3.
Group five, the four links. The four rows of Table 1.2: potential plus metric gives
the flow (Theorem 5.1), flow plus initial value gives the landing point (Theorem 4.1 and
the neighbouring volume), causal order gives the conformal class (Theorem 6.1), the
conformal class gives the potential (none). The first three have theorems, the fourth
none, in agreement with Section 1.5.
Group six, the six checks.
Labels against the ledger, recomputation of numbers,
uniform convention, reference numbering, label discipline, tense discipline; the first four
can be done by machine, the last two depend on the author’s judgement. All six pass, in
agreement with Table 9.3 of Section 9.4.
One boundary: the appendix does not check the original statements of Theorems 6.1
and 7.1, which are reported from the literature, their conditions having been checked in
Sections 6.2 and 7.3; only the paper’s own numbers and structure are checked here.
Acknowledgements. The writing of this paper benefited from continuous correction in
internal discussions within the series; wherever a conflict with the ledger arises, Chapter
2 prevails, not narrative convenience.
Author’s statement. Every number in the text can be recomputed from the formulas
given there; the checks not run are marked not_run in the ledger and are nowhere
narrated in the perfect tense.
42
