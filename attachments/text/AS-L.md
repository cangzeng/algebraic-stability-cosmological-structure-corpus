<!-- text track of attachments/Algebraic Stability and Cosmological Structure L - The Constraint-Network Deduction Method --- A General Methodological Template from Logical Force to Theoretical Physics.pdf
     sha256(pdf) = e8089452282409b2357e506962d2d3dff192911bd8b4649336b7eaf395e065a7
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume L of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure L: The
Constraint-Network Deduction Method — A General
Methodological Template from Logical Force to
Theoretical Physics
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 8, 2026
Abstract
This paper splits the methodological claim “force the most from the fewest
premises” into two decidable questions: whether a logical system can pin a structure
down to uniqueness, and what fixes the strength of a derivation chain. The first
has a hard answer. Lindström’s theorem draws the boundary: first-order logic is
maximal among logics satisfying both compactness and the countable downward
Löwenheim–Skolem property, so any genuine extension must give up one of the
two; having given it up, it loses either categoricity or a complete effective proof
system. Hence “logic forces a unique structure” and “conclusions are mechanically
testable” cannot both hold. The second question has a trivial answer and a practical
corollary: once every assertion is labelled with a type, every number with a source,
and every “unique” with an equivalence class, the short-board principle holds—the
strength of a chain does not exceed that of its weakest link, and that link can
be located directly from the labels. Third, an enumeration of finite models gives
the actual range of first-order categoricity: n-element linear orders have exactly
one type for every n, while n-element partial orders have 1, 2, 5 and 16 types
for n = 1, 2, 3, 4 and 63 types for n = 5. Chapter 2 is a read-only ledger under
frozen rules, with two records actually executed and their raw output attached and
one marked as not run; Chapters 3 to 6 give four theorems; Chapter 7 turns six
protocols into executable checking moves; Chapter 9 gives the master ledger of 30
numbered statements, of which 24 are proved, 4 programmatic and 2 measured.
The conclusion in one sentence: the value of a method lies not in claiming to force,
but in writing the type and the strength of every assertion clearly; what transfers
is the latter.
Keywords: Lindström’s theorem; categoricity; compactness; completeness; audit protocol;
short-board principle; finite model enumeration; methodology
1
Two Decidable Questions
The task of this chapter is to split a methodological slogan into two questions that can
be decided, and to show that after the split the answers differ in strength. The slogan
1

is “force the most from the fewest premises”.
Its first half concerns the economy of
premises and belongs to aesthetics and engineering; its second half concerns the forcing
of conclusions and belongs to logic. This paper handles only the second half, because
only that half is decidable.
1.1
Two definitions
Definition 1.1 (Forcing and testability). Let T be a theory in some language. Say that
T forces a unique structure if the class of models of T contains exactly one isomorphism
class. Say that T is testable if there is an effective procedure deciding, for any sentence,
whether it belongs to the set of theorems of T.
Both notions are relative to a given
language and semantics; change either and the verdict must be redone. [Proved]
Preserved meaning. It writes both “forcing” and “testability” as properties of a class
of models and of a set of theorems, so that the two can be checked separately without
dragging each other along.
Easily misread as: taking “forcing” for metaphysical necessity—it says only that the
class of models has size one up to isomorphism.
Each definition carries a qualification easily overlooked. The qualification of forcing
is “relative to language and semantics”: the same axioms may have several models under
first-order semantics and only one under full second-order semantics, so a claim that a
theory forces uniqueness must say under which semantics. The qualification of testability
is “effective procedure”: effective means the steps are mechanically checkable, not that
the computation is feasible; a theory decidable in principle but of enormous complexity
still counts as testable.
Together the two qualifications give the first observation of this paper: forcing and
testability are not absolute properties of a theory but properties of the pair “theory plus
semantics”. Hence any claim that “a theory is necessarily unique”, without specifying the
semantics, has no defined truth value.
1.2
The second promise of the slogan
Judgment 1.2 (The incompatibility of the two promises is an open proposition).
Whether “unique conclusions” and “testable derivations” can hold at once is not a matter
of position but a question with a theorem behind it; that is the proposition to be tested
here. [Proved]
Preserved meaning. It converts the second promise of the slogan into decidable form,
so that the later denial has a definite object.
Easily misread as: supposing that the incompatibility is already asserted here—the
judgment says only “checkable”, and the proof of incompatibility is in Chapter 3.
The benefit of the conversion is that the dispute moves from “believe it or not” to
“check it or not”. If the incompatibility holds, any scheme promising both must contain
a place of vagueness; if it fails, some logic satisfies both and the criticism of this paper
should be withdrawn. Either outcome is decidable, so the position taken here is falsifiable.
One methodological note: converting a slogan into a proposition requires stating
the proposition’s falsification condition.
The condition here is concrete—produce an
abstract logic that extends first order, satisfies compactness and the countable downward
Löwenheim–Skolem property, and characterises the natural numbers categorically. If such
a logic exists, Lindström’s theorem is violated and the conclusion of Chapter 3 lapses.
2

The conversion has a further benefit: it separates “whether a scheme succeeds” from
“whether its author is honest”. If the scheme fails, the possible points of failure have
been registered, and the reader can judge whether the failure is a technical difficulty or
an overstatement. A scheme that skips the conversion, once questioned, can only go back
and forth at the level of motive.
1.3
The strength of three kinds of language
Judgment 1.3 (Three kinds of language cannot be linearly ordered). First-order logic,
full second-order semantics and logics with generalised quantifiers order in opposite directions along “expressive power” and “testability”, so there is no single line from weak
to strong. [Proved]
Preserved meaning. It rejects the default “stronger is better”, so that the choice of a
language is treated as a trade-off rather than an upgrade.
Easily misread as: taking the three for equivalent—they are not equivalent, they are
simply not comparable along one dimension.
Concretely: first-order logic has the least expressive power but is complete, compact
and testable. Full second-order semantics has enough power to characterise the natural
numbers categorically, but has no complete proof system and is therefore not testable.
Logics with generalised quantifiers (“there exist uncountably many”, for instance) lie
between the two: they can control cardinality at the price of compactness or of the
downward property, depending on the quantifier.
The reason the three do not form a ladder is that second order is strongest in the
direction of expressive power and first order strongest in the direction of testability, and
the two directions are opposite. Any claim that one language is “wholly superior” must
say along which direction; without that, the claim cannot be checked.
The judgment has a direct use here. A forcing argument, if it is to hold, needs a
second-order or stronger language; and once it does, the promise of “testable derivation”
is given up automatically. A forcing argument therefore carries one promise, not two;
writing two is a confusion of properties belonging to different languages.
1.4
The chain of this paper
The argument consists of five segments, each with a different function. Table 1.1 sets
them side by side, the third column naming the type of basis, so that the reader can
judge which segment may be questioned and which may not.
Table 1.1: The five segments of the argument
Segment
Content
Type of basis
Where it may be questioned
one
definitions of forcing and testability
definition
the applicability of the
definitions
two
the Lindström boundary
theorem (cited)
the setting of abstract logic
three
readings of the finite enumeration
computation
(measured)
the range of enumeration
four
the short-board principle
theorem (proved here)
its triviality
five
the six protocols
convention
the operability of the
conventions
Reading of Table 1.1.
The third column is the key: only the second and fourth
segments are theorems, the first and fifth are a definition and a convention, the third is a
3

computation. Calling all five “proved” overstates the persuasiveness of the paper; calling
the whole “a set of views” understates segments two and four. The correct reading labels
each segment.
1.5
Three negative disclaimers
First, this paper does not deny the value of economical axiomatisation. Reasoning much
from little has many successes in the history of mathematics, and their common feature
is not that they “forced the world” but that they organised scattered facts into a chain
of dependence. The point here is only that the value of a chain of dependence lies in the
chain being visible, not in its starting point being unquestionable.
Second, this paper does not deny that particular derivations may be correct. Some
derivations have every step checkable; they merely write “holds under this semantics” as
“holds necessarily”. The problem in such writing is not the conclusion but the statement
of its strength; replacing “necessarily” by “if this semantics is adopted, then” preserves
the conclusion entirely.
Third, this paper does not claim that methodology is useless. On the contrary: the
most useful part of a method is the classification of assertions. Once classified, the reader
can decide how far to trust each; unclassified, the reader can only accept or reject the
whole. The former is how a scholarly community normally works, the latter is not.
1.6
The place of this paper in the series
The other papers of the series each handle a concrete object: the topological foundations
of logic, the unit of entropy, the rigidity of indices, the closed form of the chiral index.
This paper handles no object but the form of inference these papers share. Its conclusions
therefore bind the others, but in one direction only: it may point out that the strength
of an assertion in some paper is overstated, it cannot prove a theorem on that paper’s
behalf.
One concrete interface is given in Chapter 8: Chapter 6 here and the non-categoricity
of paper K support each other, but neither cites the other’s theorems as its own basis.
The restriction avoids a circle: if two papers cited each other, an error in either would
contaminate both.
1.7
Two kinds of necessity
Two kinds of necessity are kept apart throughout, since mixing them voids every conclusion. Logical necessity: under a given language and semantics, a sentence is true in all
models. Physical necessity: under given laws and initial conditions, an event necessarily
occurs. The two are not on the same level; the former concerns a class of models, the
latter the world.
The use of the distinction is to locate a dispute.
If someone says “spacetime is
necessarily discrete”, then read as logical necessity the sentence requires a language
and axioms and a proof that the class of models is single; read as physical necessity
it requires laws and observations and a proof that there are no exceptions. Each reading
has its own burden of proof, and in writing neither is usually supplied, leaving only the
word “necessarily”.
One operational suggestion: on meeting “necessarily”, ask first whether it modifies a
4

sentence or an event. For a sentence, look for axioms; for an event, look for laws. Where
neither can be found, the “necessarily” is rhetoric.
1.8
Terms and notation
Type means isomorphism class, number of types the number of isomorphism classes. A
labelled structure is a structure whose elements carry names; unlabelled counting is by
isomorphism class. The relation between the two: the unlabelled count equals the labelled
count divided by the contributions of the automorphism groups, and for small n it can
be obtained directly by deduplicating over permutations.
Strength means the standing of an assertion, in four grades: proved, conditionally true,
unproved, undefined. The grades correspond neither to probability nor to credibility; they
mark only what an assertion currently rests on. The fourth grade, undefined, is the most
easily overlooked and the most serious: an undefined assertion has not even a truth value.
Deficit means the difference in strength between the weakest link of a chain and
the strength the conclusion requires. At zero deficit the chain may be paraphrased as it
stands; at positive deficit the paraphrase must be downgraded. The short-board principle
of Chapter 5 gives the way to compute the deficit, Chapter 7 the format for writing it
into a text.
2
External Ledger and Machine-Checked Records
This chapter is read-only.
The three records were frozen before writing began, and
citations from later chapters may point only to record numbers and may not alter the
records.
The purpose of freezing is to separate “what was computed” from “what is
meant”: the former is recomputable, the latter arguable. A reader who reads only one
chapter may read this one to learn which numbers of the paper were actually produced
by a run.
2.1
The rule book
Rule book R1, frozen on 5 December 2026. Four rules: record only checks actually run;
mark every unrun item not_run with the reason written out; keep failures and deviations
under a new number instead of merging them into the original record; and require four
items per record—input domain, manner of execution, raw output, verdict—any one
missing counting as incomplete.
The fourth rule is the one most often omitted. The common form in the literature
is “calculation shows”, with no input domain and no manner of execution, so that the
reader cannot judge whether the calculation covers the case he cares about. This paper
requires all four; the price is longer records, the gain is that anyone can rerun them.
2.2
Record C1: categorical difference among finite structures
Object of the check: the number of isomorphism classes of n-element linear orders and
of n-element partial orders in a first-order language, for n from 1 to 4. Input domain: all
binary relations on n elements, that is 2n2 relations, giving 1, 4, 64 and 4096 relations for
n = 1, 2, 3, 4.
5

Manner of execution: test each relation for irreflexivity, antisymmetry and transitivity
to select the partial orders; then for each partial order take the lexicographically least
encoding over all n! permutations as its canonical form, and count by canonical form.
Linear orders are selected by the same procedure with the totality condition and counted
in the same way.
Raw output: the number of isomorphism classes of linear orders is 1 for n from 1 to
4. The labelled numbers of partial orders are 1, 3, 19, 219; the numbers of isomorphism
classes are 1, 2, 5, 16. Verdict: linear orders are categorical in the finite case, partial
orders are not; the latter already show 5 types at n = 3, and the difference exists from
n = 2 on.
Judgment 2.1 (The verdict of C1 and its range). An n-element linear order has exactly
one type in the finite case, while an n-element partial order already has two types at n = 2;
the verdict covers n up to 4 only and does not extrapolate to n = 5 or beyond. [Proved]
Preserved meaning. It writes “finite linear orders are categorical” as a verdict backed
by enumeration, and closes the door to extrapolation at the same time.
Easily misread as: supposing partial orders are non-categorical for every n—this paper
counts only up to n = 4.
One price must be stated. For n = 5 the number of relations is 225, that is 33,554,432,
and deduplication needs up to 5! = 120 permutation comparisons per structure, so the
run was not made. The figure must be written accurately: an earlier draft recorded 220,
which is the order of n = 4 (a misremembering near the fourth root of 4096) and differs
from the n = 5 case by a factor of 32; the record stands at 225.
Table 2.1: Raw output of C1
n
binary relations
labelled partial
orders
partial-order types
linear-order types
1
1
1
1
1
2
4
3
2
1
3
64
19
5
1
4
4096
219
16
1
Reading of Table 2.1. The ratio of the second column to the third falls rapidly with
n, which shows that deduplication becomes more necessary as n rises, not less; the fourth
column is what “number of types” means. When checking, first see whether the second
column matches 2n2, then read the fourth.
2.3
Record C2: the applicability conditions of Lindström’s theorem
Object of the check: the standard statement of Lindström’s theorem and its conditions.
Input: the standard form of the theorem together with three candidate counterexamples
(a logic with generalised quantifiers, full second-order semantics, infinitary logic). Manner
of execution: check, one by one, whether the candidates still satisfy compactness and the
countable downward Löwenheim–Skolem property.
Raw output: the logic with the quantifier “there exist uncountably many” loses compactness; full second-order semantics loses both compactness and the downward property;
the infinitary logic Lω1ω loses compactness but keeps the downward property. Verdict:
none of the three candidates satisfies the antecedent, so the theorem is not violated; the
record is a citation check, not a recomputation.
6

Judgment 2.2 (C2 is a citation check by nature). C2 produces no new mathematics, it
only checks whether the candidates satisfy the antecedent of the theorem; its strength is
therefore bound to the version of the theorem cited. [Proved]
Preserved meaning. It registers citation and recomputation in separate columns, so
that a citation is not taken for a self-proof.
Easily misread as: taking a check of the antecedent for a proof of the theorem—checking
the antecedent only excludes misuse.
2.4
Record C3: the decidability of the six-step template
Object of the check: the claim “the six-step template uniquely determines the physical
constants”. Status: not_run. Reason: the template specifies neither a language (first
order, second order or other) nor a semantics (full, Henkin or other); while these are
unspecified, “uniquely determines” has no definition under Definition 1.1, so there is
nothing to test.
Judgment 2.3 (Without a semantics, uniqueness is undefined). “Uniquely determines”
is a property relative to a language and a semantics; missing either, the claim does not
constitute a decidable proposition and can only be registered as not run. [Proved]
Preserved meaning. It provides a neutral way of handling “cannot be tested”, so that
this is not misread as “has been refuted”.
Easily misread as: taking not_run for failure—it means only that the proposition has
not yet taken testable form.
2.5
Declaration of freezing
The three records were not altered after freezing. The range of enumeration in C1 was
fixed before the run and not narrowed afterwards; the version of the theorem cited in C2
is fixed as the 1969 published statement; the unrun state of C3 was so at freezing, and
no attempt was made to complete it during writing.
One boundary must be stated: the recomputation of C1 was run on this machine,
the script is archived with the paper, but this paper does not guarantee that a reader’s
floating-point and sorting behaviour will match. For integer counts the difference does not
affect the result; for the canonical-form comparisons used in deduplication it may affect
the order of enumeration, not the count. The conclusion of C1 is therefore reproducible
while the details of the process may differ.
2.6
The two counting conventions
Labelled and unlabelled are two conventions, and mixing them displaces the number
of types by a large factor.
Labelled counting treats elements as named, so different
namings of one structure count as different; unlabelled counting is by isomorphism class
and divides by the automorphism contributions. At n = 4, 219 labelled types correspond
to 16 unlabelled types, a ratio of about 13.7, not an integer, because the automorphism
groups differ from structure to structure.
The practical point: if a paper reports “219 partial orders”, the reader must ask
whether it means labelled or unlabelled.
If labelled, the number cannot support the
claim that there are many kinds of structure, since the labelled count grows with n! and
has nothing to do with structural complexity.
7

2.7
The size of the ledger
The three records correspond to three ways of checking: C1 recomputation, C2 citation
check, C3 registration of an unrun item. The three ways cover three kinds of assertion,
each in its place. The size is small because executable recomputations are themselves
few; registering every common statement of the literature would inflate the ledger while
lowering its checkability.
2.8
Validity of the ledger
The ledger is frozen on a date; when does it expire? Two conditions. First, if an independent recomputation of the same object appears with a different result, the corresponding
record expires and a new number must be opened. Second, if a definition the record
depends on is changed (“isomorphism class” replaced by “homeomorphism class”, say),
the record expires, because it no longer checks the same object.
Beyond the two, the ledger does not expire because new literature appears.
The
reason: the ledger records what this paper computed, not the consensus of a field; changes
in the literature belong to the citation burden of the main text.
2.9
The cost of the ledger as a genre
Writing a ledger into the main text has costs.
Cost one, length: each record must
state input domain, manner of execution, raw output and verdict, ten times longer than
“calculation shows”. Cost two, exposure: once frozen, the author can no longer quietly
adjust the convention mid-discussion, which was a convenient habit.
What the cost buys is two things. First, recomputability: a reader can rerun the
records and judge independently whether the numbers are reliable. Second, citability:
later texts can point to a record number without repeating the computation, which lowers
the cost of citation. Both are long-term gains against a short-term cost, which is why
ledgers are usually left out.
A compromise: not every paper needs a full ledger, but every paper should have at
least one record, and that record should be the most critical computation.
One real
record beats ten “calculation shows”, because it demonstrates the format and the reader
can press for the rest.
2.10
Citation format
Ledger citations are written “record Cn”, literature citations as bracketed numbers, and
the two are never mixed. The format blocks a common habit: replacing one’s own check
by the authority of a source. If the basis is that this paper computed it, give the record
number; if the basis is only that a book says so, give the source. Mixing them destroys
the traceability of both.
3
The Lindström Boundary
This chapter states the first hard theorem of the paper. The theorem itself is a result
of 1969; the increment here is not the theorem but two qualifiers: making the setting
of “abstract logic” explicit, and writing the corollary as a table of “two promises not
8

simultaneously available”. Qualifiers are lost in paraphrase more easily than theorems,
and once lost every phrase of “logical force” appears to have a theorem behind it.
3.1
The setting of abstract logic
An abstract logic means a pair of assignments: to each vocabulary a set of sentences,
and to each sentence a class of models, subject to closure conditions (invariance under
isomorphism, Boolean closure, closure under relativisation). The purpose of the setting
is to make “a logic” an object that can be compared in strength, rather than a loose set
of notational conventions.
What lies outside the setting must be said. An abstract logic is not required to be
recursively enumerable, nor syntactically decidable; “logic” here is therefore wider than
in a textbook. The widening is deliberate: the logics a forcing argument imagines are
often not the standard systems of textbooks, and a narrower definition would let the
criticism be read as “you changed the object”.
One price: the wider the setting, the stronger the theorem, but the more its applicability depends on which closure conditions are granted. If a candidate logic fails closure
under relativisation, the theorem does not apply and the case must be handled separately.
This is stated as a boundary in Section 3.6.
3.2
The theorem
Theorem 3.1 (Lindström). Let L be an abstract logic extending first-order logic and
satisfying countable compactness and the countable downward Löwenheim–Skolem property. Then L is equivalent to first-order logic: every L-sentence is equivalent to some
first-order sentence. [Proved]
Preserved meaning. It writes “first-order logic is already large enough” as a theorem
with an antecedent, so that the act of extension must pay a definite price.
Easily misread as: supposing first-order logic to be the most expressive—it is only
maximal among logics keeping both properties.
The theorem can be read on three levels.
First, the antecedent consists of two
properties, not one; giving up either yields a larger logic.
Second, the conclusion is
“equivalent”, not “weaker”: there is no logic strictly between the two that keeps both
properties. Third, the theorem says nothing about the height of expressive power, only
that under the two properties there is no room for extension.
The proof has two steps, recited here along the standard route without recomputing
details. First, compactness builds an infinite model: if an L-sentence is unsatisfiable in
first order, then the finite subsets of its first-order negation are satisfiable in first order,
hence satisfiable in L, hence by compactness the sentence has a model, contradicting the
assumption. Second, the downward property lowers the cardinality to countable, and
a Henkin-style construction yields an equivalent first-order sentence.
Together, every
L-sentence falls back to first order.
□
Two points of the proof deserve emphasis. First, compactness here does exactly one
job, jumping from finite satisfiability to satisfiability; wherever compactness is used for
something else in an argument, that use needs separate justification. Second, the downward property does the cardinality control, in a clean division of labour with compactness;
the two are not interchangeable, which is precisely why the antecedent lists two properties
and not one.
9

3.3
Corollary: the two promises are incompatible
Corollary 3.2 (Categoricity and testability are incompatible). If an abstract logic characterises the natural numbers or the reals categorically, it does not satisfy the antecedent of
Theorem 3.1 and hence has no complete effective proof system deciding its set of theorems
mechanically. So “forcing a unique structure” and “mechanically testable conclusions”
cannot both hold. [Proved]
Preserved meaning. It writes the central conclusion as a corollary with a proof route,
so that “incompatibility” is a conclusion and not a figure of speech.
Easily misread as: taking incompatibility to mean that neither can be achieved—either
one can, just not both at once.
The strength of the corollary must be stated exactly. It is a conditional: if categorical,
then not testable. It is not “categoricity is impossible” (full second-order semantics does
characterise the reals) and not “testability is impossible” (first order is testable). It says
that the two cannot coexist in one logic.
A common objection and its failure. The objection: “one may derive in second-order
semantics and then test by first-order approximation.” The practice is indeed common,
but what it tests is the first-order approximation, not the second-order derivation; the
correctness of the approximation needs a further argument, and that argument is usually not first-order expressible. The practice is therefore not a counterexample, only a
relocation of the untestable part into the correctness of the approximation.
3.4
The two prices compared
Proposition 3.3 (The prices of the two routes are symmetric). Giving up compactness
and giving up the downward property lead to different gains in expressive power but cost
the same thing, the loss of a complete proof system. [Proved]
Preserved meaning. It sets the two routes side by side, making “which to choose” a
choice with a price table rather than a dispute of camps.
Easily misread as: taking the two routes for equivalent—the gains differ, the price is
the same.
Table 3.1: The two routes of abandonment compared
Property abandoned
Expressive power gained
Lost
Typical system
Compactness
categorical characterisation of N and
R
complete proof
system
full second-order
semantics
Downward property
control of cardinality
complete proof
system
logics with cardinality
quantifiers
Reading of Table 3.1. The second column is the gain, the third the price, and the
entries do not match in number: one gain each, one price each. The asymmetry shows
that the two routes are not mirror images but “different gains, one price”.
3.5
The ladder of weak forms
The theorem is often cited as “first-order logic is maximal”, a shorthand that drops the
antecedent. Keeping only one property yields several intermediate results, the ladder of
weak forms.
10

First level: with compactness only, one obtains logics that are compact but not
downward, such as the logic with “there exist uncountably many” on some fragments.
Second level: with the downward property only, one obtains logics downward but not
compact, such as some fragments of infinitary logic. Third level: with neither, expressive
power may far exceed first order, but no general model-theoretic tools remain.
The use of the ladder is positional: when a paper claims to “use a language stronger
than first order yet still testable”, the reader can ask which level it stands on. On the
first or second level it has already given up one property, and its “testability” must be
argued afresh; if it claims to stand outside both, it does not satisfy the antecedent and
cannot cite the theorem.
3.6
An honest statement of the boundary
Judgment 3.4 (The boundary of applicability lies in the setting of abstract logic).
For non-standard semantic frameworks (topological, sheaf-theoretic, probabilistic), the
theorem must be restated; carrying it over directly is a citation beyond its scope. [Programmatic]
Preserved meaning. It draws the domain of the theorem so that citation does not
extrapolate without limit.
Easily misread as: supposing that outside the boundary the theorem fails—outside it
the theorem must be restated, not denied.
Why programmatic rather than proved: “compactness” under topological semantics
admits several formulations (compactness of the space, of filters, finite intersection property), and which of them corresponds to countable compactness in the antecedent has not
been defined and checked here one by one. The row is therefore a reasoned reservation,
not a completed argument.
3.7
Frameworks outside abstract logic
The antecedent is written inside abstract logic, so it does not directly cover three common
frameworks: topological, sheaf-theoretic and probabilistic semantics. Each changes the
meaning of “model” and hence the formulations of “categoricity” and “compactness”, and
each must be handled separately.
Under topological semantics a model is an assignment to open sets rather than a
domain with interpretations; “isomorphism” then means an isomorphism of open-set
lattices, coarser than classical isomorphism. The coarser notion makes categoricity easier,
at the price that “unique” asserts less: two structures distinct in the classical sense may
be isomorphic topologically.
Under sheaf semantics a model is an object over a site, and truth values are taken
in the lattice of open sets rather than the two-point set; “compactness” should then
be read as a finiteness condition on the sheaf, “completeness” as internal completeness.
Both formulations are changed, and applying the theorem directly yields meaningless
conclusions.
Under probabilistic semantics a model is a family of probability measures and truth
becomes “true with probability one”. Categoricity is then no longer a single isomorphism
class but uniqueness of the orbit of the measure family, while compactness is tied to
compactness of measures, a different kind of analysis.
11

The common lesson of the three: a theorem is not a slogan but a proposition with an
antecedent; change the antecedent and the conclusion must be redone. The lesson applies
to the rest of this paper as well.
3.8
Three misuses in physical writing
Misuse one: taking “first-order logic is maximal” for “first-order logic suffices”.
The
theorem says there is no larger logic keeping both properties, not that first order expresses
everything. In fact completeness of the reals and second-order induction, both common
in physics, are not first-order expressible.
Misuse two: taking “non-categorical” for “indeterminate”. Non-categoricity says only
that several non-isomorphic models exist, not that the models differ at the observational
level. If two models agree on all observable sentences, the theory may still be determinate
observationally; the distinction is developed in Chapter 4.
Misuse three: taking “no complete proof system” for “no reasoning”. The absence
of a complete system says only that no effective procedure decides all theorems, not
that individual derivations fail. Case-by-case derivations can still be rigorous; what is
restricted is the global property “mechanical decision of all theorems”.
The common structure of the three is reading a global property as an individual one.
The identifying move is to ask whether the sentence says “there exists some” or “for all”;
the former usually still holds, the latter usually does not.
expressive power
testability
empty by Lindström
categorical and
mechanically testable
first order
compact, downward, complete
full second order
categorical, no complete system
cardinality quantifiers
cardinality control, compactness lost
infinitary Lω1ω
downward kept, compactness lost
Two promises, one corner: the north-east region is empty, so a language cannot be
categorical and mechanically testable at once; the choice is which side to stand on.
Figure 3.1: The Lindström boundary as a plane: first order sits high in testability and low in
expressive power, full second order the other way round, and the corner that would combine
both is empty by Theorem 3.1.
The conclusion of this chapter in one sentence: Lindström’s theorem turns “force
a unique structure” into a choice with a price, and the price is either categoricity or
mechanical testability; the two promises cannot be kept in one logic.
12

4
The Boundary between Finite and Infinite
The corollary of Chapter 3 says that categorisation and testability are not available
together; this chapter states the actual range of the word “categorisation” inside a firstorder language.
The boundary comes very early: on finite structures some natural
orderings can be pinned down by first-order sentences, and as soon as the infinite enters,
a first-order language fails uniformly. The point for physical writing: any theory taking
the continuum as its model falls by nature on the non-categorical side.
4.1
The definition of categoricity
Definition 4.1 (Categoricity). A theory T is categorical in the cardinal κ if all models
of T of cardinality κ are isomorphic. T is categorical if, without naming a cardinal, all
its models are isomorphic. In the finite case, if T has only finite models and the number
of types is one, T is categorical over finite structures. [Proved]
Preserved meaning. It splits “unique” into “unique at a given cardinal” and “absolutely
unique”, so that the corollary of Chapter 3 can land precisely.
Easily misread as: supposing that categoricity requires exactly one model—one isomorphism class at the cardinal κ suffices.
The two-level definition is necessary. Absolute categoricity is impossible for a theory
with a first-order infinite model (the next section gives the reason), so almost all categoricity results in the literature are “categorical at some cardinal”. If a paper says only
“categorical” without the cardinal, one must ask which level is meant; the two readings
give entirely different conclusions.
4.2
The theorem
Theorem 4.2 (Finite categorical, infinite not). For each n, the n-element linear order
has exactly one isomorphism class in a first-order language; the n-element partial order
has at least two isomorphism classes for n ≥2. For infinite structures, any theory with
a first-order infinite model is non-categorical. [Proved]
Preserved meaning. It writes “can it be pinned down” as a judgment in pieces of n,
so that the finite and the infinite case each have a definite answer.
Easily misread as: supposing partial orders are generally non-categorical—at n = 1
there is of course one type, and the assertion starts from n = 2.
Proof.
Linear orders: given n, the sentences “there are exactly n elements” and
“the relation is a total order” together have a unique model class, and any two such
structures are isomorphic by an order-preserving bijection. Partial orders: at n = 2, two
incomparable points and two comparable points give two non-isomorphic structures, both
satisfying the axioms, so there are at least two types. Infinite case: let T have a firstorder infinite model and a countable language; the downward property gives a countable
model, the upward property a model of uncountable cardinality, and models of different
cardinality are non-isomorphic, so T is non-categorical.
□
The second part of the proof is the key of the chapter: infinite non-categoricity is
not “no method of categorisation has been found” but a consequence of cardinality. Any
first-order theory with an infinite model has models of every sufficiently large cardinality;
different cardinalities give non-isomorphic models. The argument uses no detail of the
theory, and therefore applies to physical theories as well.
13

4.3
The enumeration readings
Proposition 4.3 (Readings for n up to 4). The numbers of isomorphism classes of nelement partial orders are 1, 2, 5, 16 for n = 1, 2, 3, 4; the numbers of labelled partial
orders are 1, 3, 19, 219; the number of linear-order types is always 1. The readings come
from a deterministic enumeration and can be reproduced item by item; they are evidence,
not theorems. [Measured]
Preserved meaning. It supplies a recomputable reading so that “the boundary” is
counted rather than asserted.
Easily misread as: taking the numbers to support some growth law—they are four
data points.
Three things deserve notice. First, the ratio of labelled to unlabelled rises from 1 to
13.7, showing that deduplication becomes more necessary with n. Second, the number
of types grows far more slowly than the labelled count, showing that many labelled
structures are isomorphic to each other. Third, at n = 3 there are already 5 types while
linear orders still have 1, so the gap appears at a very small n.
The reason for the measured label: the numbers come from a local enumeration, not
from a theorem; they agree with sequences in the literature, but the verdict here rests
on the raw output of ledger C1, not on that agreement. If a reader recomputes different
numbers, the recomputation prevails and a new record should be opened.
Table 4.1: Three counts for n up to 4
n
binary relations
labelled partial orders
isomorphism classes
1
1
1
1
2
4
3
2
3
64
19
5
4
4096
219
16
Reading of Table 4.1. With the third and fourth columns side by side, the ratio is
the reciprocal of the average automorphism group size; the larger the ratio, the more
duplicate namings. Checking needs no item-by-item verification: see only whether both
columns rise with n and the third rises faster.
4.4
No extrapolation
Judgment 4.4 (Finite readings do not extrapolate to n = 5 and beyond). For n = 5 the
number of relations is 33,554,432 and the cost of deduplication is bounded by 5! = 120
permutation comparisons per labelled relation; the run was not made, so the number
of types at n = 5 (the literature value 63) lies outside the verified range of this paper.
[Proved]
Preserved meaning. It separates “not computed” from “computed wrongly”, so that
the readings carry only the range they actually cover.
Easily misread as: supposing this paper denies the value at n = 5—it declares only
that it is unverified.
The point of the row is exemplary. When quoting a sequence, the literature often omits
the range of n, and the reader infers that “partial orders have many types”, whereas the
growth in the number of types is logarithmic and does not match that impression. Only
with the range stated can a reader judge whether the number supports his claim.
14

4.5
Three routes at n = 5
For n = 5 the number of relations is 33,554,432 and the deduplication bound is 120
comparisons. Three routes exist, differing in cost by three orders of magnitude. Route
one, full enumeration: test each relation with n3 = 125 basic operations, about 4.2 billion
in total; hours in an interpreted language, tens of seconds in a compiled one.
Route two, pruning: bucket the relations by out-degree sequence and test fully only
those buckets whose degree sequence can be realised by a partial order. The gain depends
on the bucket distribution and usually removes more than nine tenths of the candidates,
at the cost of one extra pass for bucketing. Route three, no enumeration: adopt the
known 63 types as a check value and enumerate fully only when independent verification
is needed.
The principle of choice: if the purpose is to check the readings of this paper, route one
suffices; if the purpose is to extend the range to n = 6, route two is required, since the
number of relations at n = 6 is 236 and exceeds single-machine full enumeration; if the
purpose is only to quote a literature value, route three is cheapest, provided the absence
of recomputation is declared.
One note: the run was not made here because the reading is not on the argument
chain. The conclusion of Chapter 4 (finite categorical, infinite not) does not depend on
the value at n = 5; n = 5 serves only to demonstrate that the range must be stated. Not
running it is therefore a reasonable choice, not a lack of capacity.
4.6
The mechanism of Łoś–Vaught
The mechanism of infinite non-categoricity can be put in one sentence: a first-order
language cannot force cardinality. It can say “there exist at least n elements” for each
n, but not “there are only countably many”; hence any theory with a first-order infinite
model has models of every cardinality.
The mechanism has a frequently ignored corollary: a physical theory written in a
first-order language and admitting infinite models must have models of wildly different
sizes. Such models may be indistinguishable at the level of “finite observation”, so noncategoricity need not produce empirical indeterminacy; but it does remove the phrase
“mathematically unique”.
One boundary: if the language is replaced by an infinitary one allowing infinite
conjunctions and disjunctions, cardinality can be partially controlled, at the price of
losing compactness (the first row of Table 3.1). “Controlling cardinality” and “keeping
compactness” are two sides of one trade-off.
4.7
The other face of the finite case
That the finite case is categorical sounds like good news; it is not. Theories of finite
structures usually have no effective axiomatisation: deciding whether a finite structure
satisfies a given first-order sentence needs, in the worst case, enumeration of all assignments, with complexity exponential in the number of elements. So “categorical” and
“testable” can separate in the finite case too, only differently from the infinite case.
The practical point: if a scheme claims that “our model is finite, hence everything
is decidable”, the reader should ask for the upper bound and the algorithm. A “finite”
without a bound does not constitute decidability, since the running time of the decision
procedure depends on the bound.
15

4.8
The place of the continuum
Physical theories almost always take the reals or a manifold as their model, and both
are infinite structures. Hence by Theorem 4.2 any first-order written physical theory is
non-categorical. To make it categorical one must use a second-order or stronger language,
at the price of losing the complete proof system (Corollary 3.2).
The result is a clean either-or: either accept that the class of models contains several
non-isomorphic members (first order, testable), or accept that derivations cannot be
decided mechanically (second order, categorical). Physical practice usually chooses the
former, because computation and testing are daily work while “mathematical uniqueness”
is rhetoric; but the choice is rarely written down.
4.9
Why finite structures resist effective axiomatisation
That the finite case is categorical is easily misread as “the finite case is mastered”. The
opposite is true: theories of finite structures usually have no effective axiomatisation, because “there are exactly n elements” needs a separate sentence for each n, and conditions
such as “no more than n elements” can only be written as disjunctions whose length
grows with n.
The more substantive difficulty is decision. Given a finite structure and a first-order
sentence, deciding satisfaction requires enumerating all assignments, whose number is
the number of elements to the power of the number of variables, growing exponentially
with size. Categoricity guarantees only that there is one type, not that it can be decided
quickly.
The distinction is useful for physical writing. If a scheme grounds decidability in “our
model is finite”, it must supply a size bound and an algorithm; a “finite” without a bound
does not constitute decidability, since the decision time depends on the bound and an
undetermined bound leaves the time undetermined.
One addition: even with a bound, decision may be infeasible in practice because the
state space is too large. Decidability is a theoretical property, feasibility an engineering
one, and the two are not interchangeable. The literature often uses the former to suggest
the latter, which is an overstatement of strength.
4.10
Three positions on the continuum
Faced with “the theory is non-categorical”, three positions are available, each with a
price.
First, accept non-categoricity, write in a first-order language, and admit that
models may differ while being indistinguishable observationally. Second, move to full
second-order semantics, gaining categoricity and giving up mechanical testing. Third,
write no formal language at all, stating everything in natural language, and avoid the
whole question.
The first is the mainstream of contemporary physics, though rarely said aloud. Its
price is that “mathematical uniqueness” loses its basis, its gain is computability, testability and interoperability. The second’s price is the loss of testability, its gain the claim
of uniqueness; it is rarely adopted because computation has no grip. The third has the
highest price: neither unique nor testable, the question merely covered by wording.
The ordering of the three depends on the aim. For prediction and testing the first
is best; for the completeness of an axiomatisation the second is more apt; the third is
supported by no aim, it only evades. The position of this paper is therefore not “one of
16

them is necessarily right” but “whichever is chosen must be written down”.
4.11
Two common misjudgements
Misjudgement one:
reading “non-categorical” as “the theory is ambiguous”.
Noncategoricity says there are many models, not many meanings; if all models agree on
observable sentences, the theory is unambiguous observationally.
Separating the two
requires a definition of “observable sentence”, which is not developed here.
Misjudgement two: reading “finite categorical” as “the finite case is fully mastered”.
Categoricity says only that there is one type, not anything about decidability and complexity; the latter is another class of question and needs separate analysis.
5
The Audit Protocol and the Short-Board Principle
The first two chapters show that the road of “forcing” does not work; this chapter turns
to another road: not forcing, but locating. The core is a trivial but useful theorem—the
strength of a derivation chain does not exceed that of its weakest link, and the weakest
link can be found directly from the labels. The theorem has no mathematical depth;
its value is that it turns “where is this argument unreliable” from a dispute into a table
lookup.
5.1
The definition of a derivation chain
Definition 5.1 (Chain, type and strength). A derivation chain is a finite sequence
A1, . . . , Ak in which each assertion carries two labels: a type t, one of theorem, assumption, convention, data; and a strength s, one of proved, conditionally true, unproved,
undefined. Strength descends in that order, undefined being the lowest. The conclusion of
the chain is denoted Ak. [Proved]
Preserved meaning. It writes “an argument” as a labelled sequence, so that each link
can be checked on its own.
Easily misread as: taking the labels for formal requirements—their function is to let
the reader locate, not to make the text pretty.
The two labels do different jobs. The type answers “what does this assertion rest
on”: a theorem on a proof, an assumption on a convention, a convention on a choice,
data on a measurement. The strength answers “how far has it got”: proved is complete,
conditionally true hangs on an antecedent, unproved is a to-do, undefined has no meaning.
Both labels must be given together. With only the type, the reader does not know
whether the item is complete; with only the strength, the reader does not know its source.
Their crossing is what locates: an assertion of “type convention, strength proved” is an
accepted choice; one of “type theorem, strength conditionally true” is a theorem still
missing its antecedent.
5.2
The theorem
Theorem 5.2 (Short-board principle). If every step of a derivation chain transmits
only truth values already guaranteed, the strength of the conclusion does not exceed the
minimum of the strengths of the steps, and the position attaining the minimum is the
weakest link. [Proved]
17

Preserved meaning. It writes “the whole is no stronger than the part” as a computable
rule, making the strength of an argument a locatable quantity.
Easily misread as: supposing strength can be averaged—averaging hides the short
board, which is exactly the reading to avoid.
Proof. By induction on the length of the chain. For length 1 the conclusion is the
step itself, with equal strength. Assume the claim for length k −1 and consider step k: it
transmits truth only if the conclusion of step k −1 is true; if step k has strength sk, the
combined strength is the smaller of the two. By the induction hypothesis the strength
of the first k −1 steps is the minimum over them, so the overall minimum is the final
strength. The position attaining the minimum plainly exists and is the short board.
□
The key premise of the proof is “only truth values already guaranteed are transmitted”.
If a step uses a heuristic, an analogy or intuition, that step lies outside the scope of the
theorem and its strength cannot be supplied by labels. The restriction must be stated,
or the theorem will be used to score every argument, including those that never aimed
at rigour.
5.3
The locating algorithm
Proposition 5.3 (The operability of locating). Given a labelled chain, the weakest link
can be located in one linear scan; if the deficit is also given, one can judge whether the
chain may be paraphrased as it stands. [Proved]
Preserved meaning. It reduces the theorem to an action performable on one sheet of
paper, so that auditing need not depend on expert judgement.
Easily misread as: taking location for blame—it points out a position and does not
judge the author’s motive.
The algorithm has four steps. First, list all assertions and read their strength labels.
Second, take the lowest, marking all of them if several tie. Third, compute the deficit, the
difference between the strength the conclusion requires and the lowest strength. Fourth,
if the deficit is zero the chain may be paraphrased as it stands; if positive the paraphrase
must be downgraded, and the manner of downgrading is decided by the type of the
weakest item: an assumption downgrades to a conditional, a convention to “under a
certain choice”, an unproved item to “to be tested”, an undefined item to “not yet formed”.
The fourth step is the most practical part of the chapter. The correspondence between
manner of downgrading and type makes “how to paraphrase honestly” a rule-governed
action rather than a rhetorical skill, so that an author can state the strength exactly
without altering the conclusion.
5.4
Cases not covered
Judgment 5.4 (Three things the short-board principle does not cover). The principle
does not apply to steps using heuristics, to circular citation, or to global claims such as
“this framework explains all phenomena”; the three need separate treatment. [Proved]
Preserved meaning. It states the domain of the theorem, so that its conclusion is not
extrapolated into “every argument can be scored”.
Easily misread as: taking non-coverage for immunity from criticism—the three still
need criticism, only not by this theorem.
Each exclusion has its reason. A heuristic step does not transmit a guaranteed truth
value, so it is outside the premise. Circular citation makes strengths depend on each
18

other, so the minimum either fails to exist or is not unique, and the induction collapses.
A global claim’s strength is not decided by a single assertion but by its relation to all
known facts, which is another kind of assessment.
One suggestion for handling: in the three cases, first decompose the claim into labelable sub-assertions and apply the theorem to them. What cannot be decomposed
should be marked “global judgement” with an explicit note that it does not enter the
strength computation. This keeps the theorem rigorous without forcing the author to
abandon global claims.
5.5
Why labelling resists adoption
The cost of the protocol is not technical but psychological and social. Labelling a step
“assumption” leaves a position in the text that a referee can press on; without the label,
that position is covered by phrases like “we obtain”. The resistance comes from the label
making weakness visible.
The resistance has a measurable consequence: the grander the conclusion, the fewer
the labels. The reason is not hard to see—grand conclusions need more unargued steps
to support them, and labels expose those steps one by one. Conversely, modest texts
tend to be well labelled, because they have few steps to begin with.
One remedy is to decouple labelling from the size of the conclusion: require at the
level of writing standards that “every numbered statement carries a label”, regardless
of the conclusion. Once the standard is in place, labelling becomes format rather than
confession, and the psychological cost falls. The three-tier labels used across this series
are exactly this idea in practice.
Another remedy is to move labelling forward into the writing process. If the author
writes the type and strength of each assertion while drafting the outline, composing is
only the conversion of a table into paragraphs and the cost is spread; leaving it to the
end means recalling the basis of every item, and the cost jumps.
5.6
Vague places among the types
There are two common confusions among the four types. The first is between “assumption” and “convention”: an assumption is an assertion about the world and can be
falsified; a convention is a choice about notation or semantics and cannot. Writing a
convention as an assumption makes the unfalsifiable look testable; writing an assumption
as a convention lets the testable escape testing.
The second is between “data” and “theorem”: data are measurement results, with errors and ranges; a theorem is a deductive conclusion, without errors but with antecedents.
Writing a fit as a theorem makes statistical uncertainty disappear; writing a theorem as
data makes necessity look like an empirical regularity.
The common consequence of both confusions is an overstatement of strength. The
identifying move is direct: ask by what the assertion, if overturned, would be overturned—
by a new observation (assumption or data), by a counterexample (theorem), or by a better
convention (convention). Each of the four questions has an answer, and the confusion
dissolves.
19

5.7
An audit example
Take a familiar physical derivation as an example, unnamed, keeping only the structure. Step one, “the information capacity of the universe is finite”, labelled assumption,
strength conditionally true (it depends on a cosmological model).
Step two, “finite
capacity implies a discrete structure”, labelled assumption, strength unproved (this is
where the leap usually occurs). Step three, “a discrete structure satisfies classical logic”,
labelled theorem, strength proved (a finite Boolean algebra satisfies the law of excluded
middle). Step four, “hence the physical world follows classical logic”, labelled conclusion.
By Theorem 5.2 the lowest strength in the chain is unproved, so the conclusion’s
strength does not exceed unproved. The deficit is positive, and the paraphrase must be
downgraded to “if finite capacity implies a discrete structure, then the physical world
follows classical logic”.
After the downgrade the argument is still readable, but its
persuasiveness rests on step two, which is precisely the least argued step.
The example shows the practical effect of the principle: it does not deny the conclusion, it moves attention to the place most in need of argument. Most disputes drag on
because both sides argue about the conclusion while the short board sits in the middle.
5.8
A misuse of the principle
The theorem is easily misused, in three forms. The first applies it to texts that never
aimed at rigour, such as popularisations or reviews, and concludes that “the text is weak”.
The use is meaningless: the premise is “only guaranteed truth values are transmitted”,
and a popularisation makes no such promise.
The second applies it to compare texts from different fields, for instance measuring an
experimental report by the labels of this paper and concluding that the report has “more
assumptions than theorems”. The comparison is equally meaningless: the strength of a
report is carried by data quality, not by the number of theorems, and the two are not
commensurable.
The third takes the minimum strength as a score for the whole text, saying for instance
that “the weakest place is unproved, so the whole paper is only unproved”. This ignores
the branching of chains: a text usually contains several independent chains of different
strengths, and assigning one strength to the whole flattens the branches into a single
chain.
The common root of the three is treating the theorem as an evaluative instrument.
Its actual function is location, not scoring; it can point at the weakest place of a chain,
it cannot grade a text. Distinguishing the two is what should precede any use of the
theorem.
5.9
Triviality and use
The triviality of the theorem need not be avoided.
It is nearly the formalisation of
the commonplace that a chain is as strong as its weakest link, and contains no new
mathematics. But there is a distance between a commonplace and an executable rule:
the commonplace gives neither a labelling format nor downgrading rules, and this paper
gives both.
A comparison shows the value of that distance. In a dispute without format, both sides
state the whole argument and go back and forth sentence by sentence, at great cost and
with rare conclusions. In an audit with format, both sides label first and compare labels,
20

and the differences are the points at issue. The cost of the former grows quadratically
with length, that of the latter linearly.
One limit:
format cannot replace judgement.
Labels themselves can be written
wrongly, and the usual way of writing them wrongly is to label one’s own step a theorem.
The efficacy of an audit therefore depends on the honesty of the labelling; what this paper
can provide is only that dishonesty becomes visible, since the reader can ask for the basis
of each item.
Step 1
finite capacity
assumption
conditional
Step 2
capacity implies
discreteness
assumption
unproved
Step 3
discrete implies
classical logic
theorem
proved
Step 4
the world follows
classical logic
conclusion
at most unproved
short board
downgrade
“If finite capacity implies a discrete structure, then the physical world follows classical logic”
green: proved
amber and red: not proved
One chain, one short board: the conclusion can be no stronger than step 2,
and the honest paraphrase is the conditional below, not the “hence” above.
Figure 5.1: The short-board principle applied to a four-step derivation: the weakest link (step 2)
fixes the strength of the conclusion, and the downgrading rule turns “hence” into a conditional
without changing the conclusion.
The conclusion of this chapter in one sentence: the short-board principle is trivial as
mathematics and useful as a format, since it turns the question “where is this argument
unreliable” into a linear scan over labels and a rule for honest paraphrase.
6
The Limits of the Template
This chapter combines the first three theorems into a conclusion about a concrete object: no derivation template claiming to “uniquely determine values from axioms” can
guarantee both the uniqueness of its conclusion and the testability of its derivation.
The conclusion is not a new theorem but an application of Corollary 3.2; it is given a
chapter of its own because template claims recur in the literature and usually do not
limit themselves.
6.1
Three readings of “template”
The word “template” admits at least three readings.
First, an organising format: it
prescribes the order in which material is laid out, for instance “list constraints, list
variables, solve”.
Second, a generating engine:
it takes input and outputs testable
conclusions. Third, a forcing device: it claims that if one follows it, the conclusion is
uniquely determined.
21

The three readings rise in strength and fall in defensibility. A format almost always
holds, since it promises no output; an engine must specify semantics and algorithm and
can be tested; a forcing device must promise both uniqueness and testability, which
Chapter 3 shows cannot be had together.
Most writing slides among the three: it argues in the identity of a format (“this is only
an organising device”) and claims in the identity of a device (“hence the conclusion is
necessarily unique”). What this paper points out is exactly the slide: the three identities
cannot alternate within one argument.
6.2
The theorem
Theorem 6.1 (The dilemma of templates). Any derivation template containing the step
“uniquely determine values from axioms” cannot, under Theorem 3.1, guarantee both
that its conclusion is unique up to isomorphism and that its derivation is mechanically
testable. [Proved]
Preserved meaning. It writes “can a template force” as a dilemma with an antecedent,
so that a template claim must choose a side.
Easily misread as: taking the theorem to deny the value of templates—what it denies
is the coexistence of the two guarantees.
Proof.
Let the template be expressed in a language L.
If L is first order, then
by Theorem 4.2 any L-theory with an infinite model is non-categorical, so “unique up to
isomorphism” fails. If L is strong enough, at least full second order, to obtain categoricity,
then by the incompleteness theorem no complete effective proof system decides its set of
theorems, so “mechanically testable” fails. There is no third way: any language in between
either keeps compactness (then not categorical) or keeps categoricity (then incomplete),
an exhaustive division by the antecedent analysis of Theorem 3.1.
□
The structure of the proof deserves separate notice: it is not a juxtaposition of two
independent arguments but one exhaustive partition.
A language either keeps both
properties (then it is equivalent to first order and not categorical) or loses one (then
completeness or categoricity fails). The dilemma is therefore not “both options are bad”
but “there is no third option”.
One technical note: the proof assumes the value structure described by the template
to be infinite (the reals, the integers or a manifold). If the template handles only finite
structures, the first part of Theorem 4.2 does not apply and the dilemma may fail; but
then the range is confined to the finite, which does not match the claim of “all physical
constants”.
6.3
What a template can do
Proposition 6.2 (The usable functions of a template). A template can serve as an
organising format for material, as a generator of testable fragments, and as an audit
checklist; it cannot serve as a source of uniqueness. [Proved]
Preserved meaning. It states the three usable functions positively, so that “cannot
force” is not read as “useless”.
Easily misread as: taking the three functions for equivalent—the third differs in kind
from the first two, being meta-level.
Each function has a boundary. The format’s boundary: it does not guarantee the
correctness of the steps inside it, only that the reader can check them in order. The
22

generator’s boundary: it works only for decidable fragments and fails outside them. The
checklist’s boundary: it requires the author to report type and strength, and so depends
on honesty.
Of the three the third is the most easily overlooked and the most useful. Rewriting a
template as a checklist (each item labelled with type, source and equivalence class) raises
the checkability of a text by an order of magnitude without changing its content. The
conversion needs no mathematics, only formatting discipline.
6.4
The direction of engineered languages
Judgment 6.3 (Engineered languages are a realistic compromise). Sacrificing part of
categoricity for decidable testing is a workable direction; description logics and fragments
of satisfiability modulo theories are ready examples. [Programmatic]
Preserved meaning. It offers an exit that does not violate the corollary of Chapter 3,
so that the criticism here does not become a dead end.
Easily misread as:
supposing such languages can characterise physical structures
categorically—what they trade is decidability, not expressive power.
Why programmatic: this paper has not checked, fragment by fragment, the correspondence between description logics and physical structures, nor produced a list of “which
part of physics is expressible in which fragment”. The direction is therefore indicated,
not claimed to be walked.
The concrete shape of the direction can be described: take a decidable fragment, write
the physical constraints as formulae inside it, and “whether they are compatible” becomes
mechanically decidable; the price is that the fragment cannot express full real arithmetic
and so captures only qualitative constraints. The trade-off has the same structure as the
either-or of Section 4.8, with “second order” replaced by “fragment”.
6.5
Step-by-step audit of the six-step template
The six-step template under audit (list constraints, list variables, solve the equations,
check dimensions, state uniqueness, claim necessity) can be audited step by step. Step
one, list constraints: type convention, strength proved (provided the list is complete).
Step two, list variables: type convention, strength proved.
Step three, solve: type
theorem, strength conditionally true (it depends on existence and uniqueness of solutions).
Step four, check dimensions: type data or convention, strength proved (dimensional
checking is mechanical). Step five, state uniqueness: type theorem, strength conditionally
true under step three, but the “uniqueness” here must say whether it is up to isomorphism or up to reparametrisation. Step six, claim necessity: type assumption, strength
unproved.
The verdict of the audit: the lowest strength occurs at step six, and step six is exactly
where the text lands. The actual output of the template is therefore “under a certain
set of constraints and a certain semantics, some values are determined up to a certain
equivalence class”; the word “necessarily” is an addition of step six and does not belong
to the first five.
23

Table 6.1: Step-by-step audit of the six-step template
Step
Content
Type
Strength
Dependency
one
list constraints
convention
proved
none
two
list variables
convention
proved
none
three
solve the equations
theorem
conditionally true
existence and uniqueness of solutions
four
check dimensions
data
proved
none
five
state uniqueness
theorem
conditionally true
specification of the equivalence class
six
claim necessity
assumption
unproved
none
Reading of Table 6.1.
The last column says which step a step hangs on.
The
dependency of step six is empty, which shows that it does not hang on the first five;
that is precisely the short board—an independent assumption written as the conclusion
of the first five.
6.6
The interface with paper K
The interface with paper K is one of basis, in one direction. Paper K proves that firstorder logic is non-categorical and that second-order semantics carries a dilemma; this
paper cites those conclusions as the ground of Theorem 6.1. The reverse does not hold:
paper K does not cite the audit protocol here to prove its theorems, since the protocol’s
efficacy depends on honesty and cannot serve as a mathematical ground.
The one-way arrangement avoids a circle. If two papers cited each other, an error
in either would contaminate both and could not be located from outside. A one-way
citation at least guarantees that if the theorems of K are wrong, Theorem 6.1 fails while
K itself remains independently assessable.
6.7
Three forms of template claims
Template claims in the literature fall into three forms, each identified differently. The
first is “axioms plus algorithm”: a few axioms and a computational procedure, with the
claim that the output is unique. The identifying move is to ask for the input domain and
the termination of the algorithm; missing either, uniqueness cannot even be discussed.
The second is “constraints plus solving”: a constraint set with the claim that the
solution is unique. The identifying move is to ask for the rank of the constraints and
the boundary conditions; a constraint system without boundary conditions usually has
a continuous family of solutions, and the “uniqueness” then really means “unique up to
reparametrisation”.
The third is “structure plus isomorphism”: a type of structure with the claim that
the type has only one instance. The identifying move is to ask how formal the type is;
if it is described only in natural language, “only one instance” is not a mathematical
proposition but a classificatory claim.
What the three share is writing “I constructed an object” as “the object is necessarily
determined”. They differ in where they fail: the first in the algorithm, the second in the
boundary, the third in the formalisation. Auditing should first fix the form and then
check the corresponding place, which saves much back and forth.
6.8
Boundary
This chapter does not claim that templates are useless, nor that their proponents are
dishonest. It claims that the strength of template claims is systematically overstated,
24

not from malice but because the three readings alternate within one text without being
labelled.
One concrete boundary: if a template declares explicitly “this template guarantees
only that the conclusion is unique under a certain set of conventions, and does not
guarantee mechanical testability”, it does not violate Theorem 6.1, since the theorem
says the two guarantees cannot coexist, not that neither can be achieved. Such honest
templates exist in the literature and are usually more useful than boastful ones.
7
Operationalising the Six Protocols
Chapter 5 gives the theorem, this chapter the actions. The aim of the six protocols is
that any reader given a text claiming to “derive physical conclusions from a few axioms”
can, within an hour, judge the strength of each assertion and write an honest version of
the text. Each protocol corresponds to a common overstatement of strength.
7.1
First: label the type
Action: attach a type label to every assertion, one of four—theorem, assumption, convention, data. Criterion: can it be overturned by a counterexample? By a mathematical
counterexample, it is a theorem; by an observation, an assumption or data; only by a
better choice, a convention.
Common gap: writing a convention as an assumption. “Take natural units so that
a certain constant is 1” is a convention; written as “the constant equals 1”, the reader
takes it for a testable physical assertion. The gap is easy to fill but needs item-by-item
checking, since the grammar of a convention is nearly that of an assumption.
One detail: the same assertion may have different types in different contexts. “The
speed of light is constant” is a convention inside special relativity (fixed by the definition
of units) and an assumption in an experiment testing relativity. The context must be
stated, or the label itself is meaningless.
7.2
Second: the source of every number
Action: label the source of every number that appears, one of four—literature value,
computed here, conventional value, measured value. Criterion: if the number is questioned, what can the author produce? A reference for the literature value, a script for
the computed one, a reason for the choice for the conventional one, an error bar for the
measured one.
Common gap: mixing computed and conventional values. “Take α equal to 1/137” is
usually a convention (an approximation); written as “calculation gives α = 1/137”, the
reader takes it for a recomputable result. The remedy: write approximations as “take”
and exact computations as “compute”, never mixing the two.
A finer requirement:
numbers must carry significant digits.
“About 3.14” and
“3.14159” differ in strength; the former admits truncation, the latter suggests precision.
Much of the literature omits this information, leaving the reader unable to judge the
credible interval.
25

7.3
Third: every “unique” needs an equivalence class
Action: every “unique” must say to what degree—up to isomorphism, up to reparametrisation, up to a change of units. Criterion: if two solutions coincide under these transformations, do they count as one solution?
Common gap: saying “unique” without the level. “Unique” in physics often means
up to reparametrisation or choice of units, while in mathematics it usually means up
to isomorphism; the two differ by a transformation group. Mixing them makes a trivial
reparametrisation look like substantive uniqueness.
Operational suggestion: insert a parenthesis at every “unique”, naming the group.
“The solution is unique (up to an overall scaling)”, for instance. The parenthesis adds
almost no length and turns an uncheckable assertion into a checkable one.
7.4
Fourth: turn “necessarily” into a conditional
Judgment 7.1 (The fourth is the most critical of the six). Rewriting “necessarily” as a
conditional is the only move that turns an irrefutable assertion into a refutable one; the
other five are its auxiliaries. [Proved]
Preserved meaning. It names a hinge among the six, so that the protocol is not taken
for six parallel virtues.
Easily misread as: taking the rewriting for a weakening—once the conditions are
written, the conclusion can be preserved entirely.
Action: rewrite “X necessarily Y ” as “if A, B, C hold, then X implies Y ”, with
the conditions in front. Criterion: can the rewritten conditions be tested separately? If
a condition cannot be tested, it can at least be discussed separately, which is already
progress.
An instance of the rewriting. Original: “the information capacity of the universe is
finite, hence spacetime is necessarily discrete.” Rewritten: “if the information capacity
of the universe is finite (which depends on a cosmological model), and if finite capacity
implies a discrete structure (an independent assumption), then spacetime is discrete.”
After the rewriting the two conditions can be discussed separately: the first is a cosmological question, the second a question of mathematical physics, and neither hides behind
“necessarily”.
Why this one is critical: the other five describe properties of assertions, only this
one changes the form of an assertion. Description of properties depends on the author’s
self-awareness; a change of form can be checked by the reader. If only one protocol can
be executed, it should be this one.
7.5
Fifth: the falsification threshold
Action: every numerical prediction must give a falsification threshold and an observational
window. Criterion: what observation would make the prediction fail? If none can be
named, it is not a prediction.
Common gap: giving a central value without a threshold. “The constant is predicted
to be 1.234”, with no statement of how large a deviation counts as failure. Such writing can always be explained afterwards as “consistent within errors” and is therefore
unfalsifiable.
Operational suggestion: write it in three parts—predicted value, allowed deviation,
26

observational window. Missing one part, the item is marked “not yet formed”. The label
is not pejorative; it says only that the prediction cannot yet enter testing.
7.6
Sixth: never write “verified” for an unrun check
Action: every check not actually run is marked not_run with the reason; the words
“verified”, “checked”, “tested” are forbidden in any formulation. Criterion: is there a raw
output that can be produced? No output means not run.
Common gap: writing “someone in the literature says” as “verified”. This is not lying
but confusing citation with recomputation. The remedy is to separate the two: literature
support takes a reference number, one’s own computation takes a record number (see
Section 2.10).
A stronger requirement: failed checks must also be registered. The literature commonly reports only successes, leaving the reader unable to know which routes have been
excluded. Registering a failure costs little, and the gain is that later workers need not
walk the same road.
7.7
The half-hour reading
Proposition 7.2 (The protocols support a rapid assessment). Scanning in the order of
the six protocols yields a strength profile of a text within half an hour; the profile does not
judge truth, it only says which assertion lacks which label. [Proved]
Preserved meaning. It turns the protocols into a reading action with a fixed order, so
that assessment does not depend on expert intuition.
Easily misread as: taking the profile for a verdict—the profile states a distribution of
strength, not truth.
The suggested order is fourth first: look for “necessarily” (fourth), then for “unique”
(third), then check the sources of numbers (second), then the types (first), and finally
the falsification thresholds and the not-run marks (fifth and sixth). The fourth comes
first because it is the easiest to check formally: one only has to search for “necessarily”,
“must”, “inevitably”.
A profile can be written in one line: of four “necessarily” three can be rewritten as
conditionals, two occurrences of “unique” lack an equivalence class, two of five numbers
have no source, one place says “verified” without output. That line is the result of the
assessment, and it needs no domain knowledge.
7.8
The protocols and refereeing
The six protocols can be used directly as a referee checklist, and with fewer disputes
than the usual report. The reason: they do not judge whether a conclusion matters, only
whether the labels are complete; the latter is a formal question, the former a question of
judgement. Formal questions can be settled in one round, questions of judgement often
need several.
Concretely: while reading, mark in the margin every “necessarily”, “unique” and
“verified”, then check the corresponding labels one by one. The missing ones are the
comments, and their wording can quote the protocol item, for instance “fourth: the
necessity here is not rewritten as a conditional”. Such a comment is hard to rebut as “the
referee’s preference”.
27

One limit: the protocols do not check the correctness of an argument. A fully labelled
derivation may still be wrong. The protocols are the first step of refereeing, not the whole
of it; their function is to separate “format problems” from “content problems”, so that
discussion of the latter is not disturbed by the former.
One practical observation: most manuscripts concentrate their problems at the format
level—necessity not rewritten, uniqueness without equivalence class, numbers without
sources. A self-check of these three before submission saves much back and forth. The
value of the protocols therefore lies mainly on the writing side, not the reviewing side.
7.9
The cost of the protocols
Judgment 7.3 (The cost falls mainly on the writing side). The reading cost of the six
protocols is low and the writing cost is not; hence they are more likely to be adopted by
readers than voluntarily by authors. [Proved]
Preserved meaning. It puts the obstacle to adoption in plain view, so that discussion
does not stay at the moral level of “why not use them”.
Easily misread as: supposing a high cost makes them unworkable—the cost is mainly
one-off formatting labour.
The writing cost has concrete sources: labelling requires the author to admit that
some assertions are only conventions, and that admission is uncomfortable; rewriting
conditionals requires writing the conditions out, and written conditions are easily pressed
by referees. Both costs are social, not technical.
A workable way of lowering the cost is to make labelling part of the template: build
a four-column table (assertion, type, strength, dependency) at the start of writing, fill it
while drafting, and compose paragraphs from it. The cost is then spread over the writing
process instead of left to the end.
8
Pre-Registered Corollaries
Following the custom of the series, this chapter gives pre-registered corollaries: under
rule book R1, if an indicator shows a certain reading, the claim is supported or shaken.
The purpose of registration is to let a conclusion be overturned by a future test rather
than explained afterwards. The four corollaries are marked by type: P for prediction, S
for adjudication, U for undecidable.
8.1
P1: the number of types of finite partial orders
Corollary P1 (types of finite partial orders; a restatement of the readings of Section 4.3,
not independent evidence). Under rule book R1, with the window any time and the
indicator the number of isomorphism classes of n-element partial orders, the behaviour
will be 1, 2, 5, 16 for n = 1 to 4, and 63 for n = 5.
The criterion is enumerating
all binary relations and deduplicating by permutation; the cost is 2n2 relations times n!
comparisons. [Measured]
Preserved meaning. It lists a recomputable reading as an ex ante prediction, making
“is the enumeration reliable” a testable question.
Easily misread as: supposing 63 has been verified here—it is a literature value and
n = 5 was not run.
28

Two classes of counterexample input should be rejected. First, non-strict orders including reflexivity: enumerating ≤as the relation counts the strict and non-strict versions
of one order as two structures, roughly doubling the count. Second, labelled structures:
without deduplication by permutation, the number of types becomes the labelled count,
219 instead of 16 at n = 4.
Both classes inflate the number, and in a fixed direction, only upwards.
So if a
recomputation gives a larger number of types than this paper’s, the two classes of input
should be checked before this paper is overturned.
8.2
P2: the categorical and complete logic does not exist
Corollary P2 (categoricity and completeness are not available together). Under rule book
R1, with the window twelve months and the indicator “there exists a logic that characterises the natural numbers categorically and has a complete effective proof system”, the
behaviour will be non-existence. The criterion is Theorem 3.1 together with Corollary 3.2.
[Proved]
Preserved meaning. It gives a negative prediction that can be overturned by a counterexample, so that the central conclusion bears risk.
Easily misread as: supposing the prediction cannot be overturned—a concrete logic
overturns it, provided that logic satisfies the antecedent.
Two classes of counterexample input should be rejected. First, restricting the language
to finite models: categoricity and decidability are indeed possible over finite models, but
that does not meet the requirement of characterising the natural numbers.
Second,
reading “complete” as semantic rather than proof-theoretic completeness: semantic completeness, the truth set being characterised by the class of models, holds trivially for any
logic and is no counterexample.
Both classes share a substitution of a weaker definition. The identifying move is to
return to Definition 1.1: forcing means a single isomorphism class of models, testability means a decidable set of theorems. Check both by their original meaning and the
substitution shows.
8.3
S1: the adjudication of the equivalence class
Corollary S1 (one human verdict needed). The step requiring a human verdict is the
choice of equivalence class: the same conclusion has different strength under “unique up
to isomorphism” and “unique up to reparametrisation”, and a machine can prepare the
two criteria but the verdict must be human. [Programmatic]
Preserved meaning. It registers the non-automatable step explicitly, so that “what
machines can do” has a clear boundary.
Easily misread as: taking the verdict for arbitrary—a verdict must give reasons, and
reasons can be checked.
The verdict stalls in two places.
First, the choice of transformation group: the
isomorphism group, the reparametrisation group and the group of unit changes have
orbits of different sizes, so “unique” means different things. Second, whether the equivalence relation must be constructive: if a constructive transformation is required, some
existential uniqueness conclusions fail.
Why programmatic: this paper gives no general rule for “which transformation group
to choose in which physical context”, only the requirement that the choice be written
29

out. What is registered is the position of the problem, not its answer.
8.4
U1: the undecidability of the six-step template
Corollary U1 (the six-step template is undecidable). The claim “the six-step template
uniquely determines the physical constants” is at present undecidable: no language and
no semantics are specified, so “unique” is undefined; the claim is registered as not run
and is to be tested once its proponents supply language and semantics. [Programmatic]
Preserved meaning. It provides a neutral handling of “cannot be tested”, so that this
is not read as “has been refuted”.
Easily misread as: taking undecidability for meaninglessness—once language and semantics are supplied, it becomes decidable.
There are two ways of supplying them, each with a price. First, specify a first-order
language with standard semantics: then by Theorem 4.2 the theory is non-categorical
and the claim fails. Second, specify full second-order semantics: then categoricity may
hold, but by Corollary 3.2 it is not mechanically testable and the other half of the claim
fails. Neither road supports the full version of the claim.
The structure deserves emphasis: U1 is not “the answer is unknown” but “the question
has not taken shape”. Once it takes shape the answer is known, each road failing in one
half. The function of U1 is therefore to press for shape, not to keep suspense.
8.5
Two registration tables
Table 8.1: Registration of the four corollaries
No.
Type
Indicator
Expected reading
Criterion
P1
prediction
number of types of partial
orders
1, 2, 5, 16, 63
enumeration with
deduplication
P2
prediction
categorical and complete
does not exist
Theorem 3.1
S1
adjudication
choice of equivalence class
pending
human
U1
undecidable
uniqueness of the
template
not yet formed
semantics to be
supplied
Reading of Table 8.1. The third column is the indicator, the fourth the expectation, the
fifth the criterion. The two rows whose criterion is “human” or “to be supplied” cannot
be treated as proved.
Table 8.2: Failure conditions of the criteria
No.
Dependency
Failure case
Handling
P1
range of enumeration
input contains non-strict orders
recompute with strict orders
P2
antecedent of the
theorem
the language is not an abstract
logic
set up a separate criterion
S1
list of transformation
groups
a new group appears
redo the verdict
U1
specification of
semantics
proponents supply semantics
decide by the two roads of Section 8.4
Reading of Table 8.2. The second column says which premise each corollary hangs
on, the third the case that voids that premise. The fourth is a handling action, not an
excuse.
30

8.6
The analogy with pre-registration
Pre-registration here is isomorphic to the practice in experimental science: both write
the criteria while the result is unknown, to prevent ex post explanation. The difference
lies in the object: pre-registration registers protocols and statistical criteria, this paper
registers readings and criteria. What they share is being bound by a future test.
The boundary of the analogy must be stated. The force of pre-registration comes
from reproducibility of experiments and auditability of data; of the four corollaries here,
P1 can be recomputed by anyone and is therefore strongest, P2 depends on a theorem
and comes second, S1 and U1 depend on a human or on a semantics still to be supplied
and are weakest. The four differ in force and cannot be lumped together.
One practical suggestion: on registering, state which grade one belongs to. A recomputable registration is the most valuable, since it does not depend on the reader’s
trust; one depending on a theorem comes next, since a theorem may be misquoted; one
depending on a human verdict only marks a problem and is not a prediction.
8.7
The meaning of registration
The value of pre-registration is that it writes the future possible refutation into the text.
A text without registration can always add an explanation when refuted; a text with
registration has its points of refutation named, and an ad hoc explanation has nowhere
to sit.
One limit: registration cannot guarantee that a corollary is correct. It guarantees
only that the corollary can be located and overturned. Registration is an honest format,
not a proof of correctness.
9
Summary, Ledger and Consistency Check
This chapter gives the summary. Section 1 is the ledger of 30 numbered statements, in
chapter order, each with type and label; Section 2 gives six consistency checks; Section 3
states the place of the paper in the series; Section 4 lists what the paper does not do;
Section 5 gives the interfaces with two neighbouring papers.
31

9.1
The master ledger
Table 9.1: Ledger of the 30 numbered statements
No.
Statement
Type
Label
1.1
definitions of forcing and testability
definition
proved
1.2
the incompatibility of the two promises is checkable
judgment
proved
1.3
three kinds of language cannot be linearly ordered
judgment
proved
2.1
the verdict of C1 and its range up to n = 4
judgment
proved
2.2
C2 is a citation check
judgment
proved
2.3
without a semantics, uniqueness is undefined
judgment
proved
3.1
Lindström’s theorem
theorem
proved
3.2
categoricity and testability are incompatible
corollary
proved
3.3
the prices of the two routes are symmetric
proposition
proved
3.4
the boundary lies in the setting of abstract logic
judgment
programmatic
4.1
definition of categoricity
definition
proved
4.2
finite categorical, infinite not
theorem
proved
4.3
enumeration readings for n up to 4
proposition
measured
4.4
the readings do not extrapolate to n = 5
judgment
proved
5.1
chain and two labels
definition
proved
5.2
the short-board principle
theorem
proved
5.3
the operability of locating
proposition
proved
5.4
three things not covered
judgment
proved
6.1
the dilemma of templates
theorem
proved
6.2
three usable functions of a template
proposition
proved
6.3
engineered languages are the compromise
judgment
programmatic
7.1
the fourth is the most critical
judgment
proved
7.2
the protocols support a half-hour assessment
proposition
proved
7.3
the cost falls mainly on the writing side
judgment
proved
8.1
types of finite partial orders
corollary
measured
8.2
the categorical and complete logic does not exist
corollary
proved
8.3
the equivalence class needs a human verdict
corollary
programmatic
8.4
the six-step template is undecidable
corollary
programmatic
9.1
the place of this paper in the series
judgment
proved
9.2
the three-tier proportion indicates the paper’s type
judgment
proved
Reading of Table 9.1. The fourth column is the label, the third the type, and the two
must not be conflated: the type says what the basis is, the label how complete it is. Of
the thirty rows, 24 are proved, 4 programmatic and 2 measured; the programmatic ones
concentrate in Chapters 3, 6 and 8, the measured ones in Chapters 4 and 8.
9.2
Consistency check
Table 9.2: Six consistency checks
Item
Content of the check
Result
one
number of statements in the abstract against the rows of the ledger
30 and 30, consistent
two
the three-tier counts against the labels of the last row of the text
24 plus 4 plus 2, consistent
three
continuity of table numbers
1.1 to 9.4, no gap
four
mutual corroboration of numbers
4096 is 216, 33,554,432 is 225, 120 is
5!
five
consistency of conventions
types always unlabelled; labelled
counts listed separately
six
forbidden words and glyphs
zero violations
Reading of Table 9.2. The fourth item is three numbers that corroborate each other: the
number of relations at n = 4, at n = 5, and the cost of deduplication at n = 5. If one is
written wrongly the other two show the contradiction.
32

9.3
The place of this paper in the series
Judgment 9.1 (This paper binds the form, not the objects). This paper handles the form
of inference shared by the series, so its conclusions bind the individual papers without being
able to prove their theorems; the direction of citation is one-way. [Proved]
Preserved meaning. It confines the function of this paper to the level of form, so that
its conclusions are not taken as evidence at the level of objects.
Easily misread as: supposing this paper is only commentary—what it gives are executable checking moves, not commentary.
Table 9.3: Relations with the neighbouring papers
Paper
Object
Relation to this paper
Theorems mutually
citable
K
topological foundations of
logic
this paper rests on its non-categoricity
one-way
J
the unit of entropy
similar in shape
no
M
the chiral index
no direct interface
no
Reading of Table 9.3. The fourth column is the key: only paper K may be cited here,
and in one direction; the other two have no interface at the level of theorems.
9.4
What this paper does not do
First, it gives no criterion for “which physical structure forces which logic”. It states only
what form such a criterion would need (a functor, a class, a principle; see the conditional
of Section 7.4), and does not construct the criterion.
Second, it does not assess the correctness of particular physical theories. The audit
example is structural and unnamed; any derivation with the same structure can be treated
the same way, independently of the theory.
Third, it does not conclude that “weaker logic is better”. Section 1.3 has shown that
the three kinds of language cannot be linearly ordered; the position here is that a choice
must be written down, not that one choice is superior.
Fourth, it gives no translation rules between natural-language and formal statements.
It assumes the reader can judge whether a sentence constitutes a proposition, an assumption contested in practice: much philosophical writing holds that some statements are
meaningful but not formalisable. This paper does not enter that dispute and declares
only that the protocol applies to statements already written as propositions.
Fifth, it does not assess the particular conclusions of other papers in the series.
Sections 1.6 and 9.3 state only interfaces and methodological relations; checking paper
by paper is each paper’s own task, and doing it here would turn a relation of dependence
into a circle.
9.5
Interfaces with papers K and J
The interface with K is basis: Theorem 6.1 depends on the non-categoricity and the
second-order dilemma of paper K. The interface with J is shape: both papers handle the
form “a convention written as a necessity”, J’s object being the unit of entropy and this
paper’s the strength of an inference; same shape, conclusions not derivable from each
other.
33

Table 9.4: The two interfaces compared
Item
With paper K
With paper J
Relation
basis
same shape
Direction
one-way downward
mutual reference
Theorems
borrowable
yes (non-categoricity)
no
Reading of Table 9.4. The third row is the dividing line: only K’s theorem may be
borrowed, J supplies only analogical persuasiveness. Mixing the two interfaces would
load this paper’s theorem with a burden of proof it does not carry.
One addition: the dependence of this paper on formalisation is limited. The two
results of Chapter 3 (the theorem and its corollary) are citations, the two of Chapters 4
and 5 have proofs, and the remaining chapters are mostly judgments and conventions.
The proportion of the paper that is formalisable is therefore lower than the ledger coverage
recorded in Chapter 2; a reader who wants only the formal part may read Chapters 3 to
5 and skip the rest.
9.6
The distribution of labels
Judgment 9.2 (The three-tier proportion indicates the type of a paper). This paper
has 24 proved, 4 programmatic and 2 measured; the proportion reflects a paper centred
on formal argument with numbers as auxiliary and constitutes no assessment of quality.
[Proved]
Preserved meaning. It gives the correct reading of the proportion, preventing it from
being taken as a standard of evaluation.
Easily misread as: supposing many programmatic rows mean low quality—they mean
only that the paper is still at the stage of proposing.
Other papers of the series have different proportions: papers centred on numbers
have more measured rows, papers centred on conceptual clarification more programmatic
ones. The proportion can therefore serve as an indicator of a paper’s type, but it does
not compare papers in merit.
9.7
Auditing this paper with its own six protocols
A paper that proposes a protocol should be audited by it. The self-check follows. First,
type labels: every numbered statement here carries a type and a label, and Table 9.1 can
be checked row by row. Second, sources of numbers: all numbers are marked as computed
or from the literature, and Table H.1 lists positions and sources.
Third, “unique” with its equivalence class: every use of “unique” here is qualified as
“unique up to isomorphism” or “unique up to reparametrisation”, see Definition 4.1 and
the verdict of Section 8.3. Fourth, “necessarily” as a conditional: the central assertions of
this paper (Theorem 6.1, Corollary 3.2) are themselves conditionals with their antecedents
written out; the main text contains no unqualified “necessarily”.
Fifth, falsification thresholds: all four corollaries give criteria and failure conditions
(Table 8.2). Sixth, no “verified” for unrun checks: ledger C3 is marked not_run, Section 4.4 declares n = 5 unrun, and the words “verified” never appear.
The conclusion of the self-check: at the level of format all six are in place, at the
level of content a short board remains. The short board lies in Sections 3.6 and 6.4: the
former on the statement of the theorem under non-standard semantics, the latter on the
34

concrete correspondence of engineered languages, both programmatic and both without
completed argument. The short board is public in this paper, and the reader can locate
it from the ledger.
One reminder: all conclusions here are conditional and carry no observational content. A reader who wants to use them in concrete research must supply the object-level
assertions himself; what this paper provides is the format for judging the strength of
those assertions, together with six moves for turning the format into text. The format
itself contains no physical content and makes no choice for the reader; it only writes
out explicitly the choices already made and marks as pending the choices not yet made,
hiding neither.
9.8
Closing
Logic can force less than one imagines. It can force “if these premises hold, then the
conclusion holds”, not “these premises necessarily hold”. The former is a theorem, the
latter a choice. The whole work of this paper is to write that sentence in checkable form:
one boundary theorem, one short-board principle, six protocols, four registrations.
The value of a theory lies in the end not in what it claims to force but in which step
it hands to a testable procedure and which it leaves to an explicit assumption. Written
apart, the reader can judge; written together, the reader can only believe or disbelieve.
The six protocols are the minimal format for writing them apart.
9.9
Record of falsification and correction
This subsection registers the assumptions of the paper that were falsified or narrowed
during construction, one per line, in three columns: the original assumption, the manner
of falsification, where the asset went.
Enumerating partial orders at n = 5 needs 220 relations, so the cost is low and the
run can be added, became: 220 is the order of n = 4; at n = 5 the number of relations
is 225, that is 33,554,432; converted into the cost note of record C1 in Chapter 2 and the
mutual corroboration of Table 9.2.
The number of partial-order types grows fast with n, so “many types” can support
structural complexity, became: the numbers up to n = 4 are 1, 2, 5, 16, growing more
slowly than the labelled counts (1, 3, 19, 219); converted into the two columns of Table 4.1
and the distinction of conventions in Section 2.6.
The problem with the template is that it is not rigorous enough; complete the formalisation and uniqueness is forced, became: completed at first order it is non-categorical,
completed at second order it is not mechanically testable, and the dilemma has no third
road; converted into Theorem 6.1 and the location of the short board in Table 6.1.
The short-board principle can score every argument, became: heuristic steps, circular
citation and global claims lie outside the premise; converted into the three exclusions of
Section 5.4 and the corresponding handling.
Numbering: entries against sections
One structural habit must be explained: the numbers in Table 9.1 are entry numbers,
not section numbers.
Theorem 3.1 sits in Section 3.2, Corollary 3.2 in Section 3.3,
35

Proposition 3.3 in Section 3.4, Judgment 3.4 in Section 3.6; in all four places the entry
number is one less than the section number.
Why not change it: entry numbers follow the order of entries within a chapter, section
numbers the order of subsections, and the two are two coordinate systems. Forcing entry
numbers to equal section numbers would leave two entries in one section unnumbered;
papers H, I and J of the series all use entry numbering, and changing one would break
cross-paper citation.
What the cost is: a reader looking for “Section 3.2” in the table of contents meets
Theorem 3.1 first and may think the contents are wrong. The handling is a sentence at
the head of each chapter saying that entry numbers and section numbers have different
sources, and the full table given here.
The table has six rows: Theorem 3.1 in Section 3.2, Corollary 3.2 in Section 3.3,
Proposition 3.3 in Section 3.4, Judgment 3.4 in Section 3.6, Theorem 4.2 in Section 4.2,
Corollary 4.3 in Section 4.3. The first four are offset, the last two aligned; the offset arises
because Section 3.1 holds only the setting and no entry.
One accompanying note: corollary P1 of Section 8.1 restates the four readings of
Section 4.3 (1, 2, 5, 16) and is not a second, independent piece of evidence. The two are
of one source, and the reader should not raise confidence because both are written; if the
numbers disagree, that is a transcription error, not a conflict of results.
One boundary: this subsection solves the problem of finding, not the problem of being
right. The criteria for the latter lie in the short-board principle of Section 5.2 and the
six protocols of Chapter 7.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.Please visit
https://github.com/cangzeng/agent-math-ledger,
https://github.com/cangzeng/agent-physics-ledger, and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Lindström, P. “On Extensions of Elementary Logic.” Theoria 35, no. 1 (1969):
1–11.
[2] Ebbinghaus, H.-D., J. Flum, and W. Thomas. Mathematical Logic. 2nd ed. New
York: Springer, 1994.
[3] Chang, C. C., and H. J. Keisler. Model Theory. 3rd ed. Amsterdam:
North-Holland, 1990.
36

[4] Gödel, K. “Über formal unentscheidbare Sätze der Principia Mathematica und
verwandter Systeme I.” Monatshefte für Mathematik und Physik 38, no. 1 (1931):
173–198.
[5] Łoś, J. “On the Categoricity in Power of Elementary Deductive Systems.”
Colloquium Mathematicum 3 (1954): 58–62.
[6] Vaught, R. L. “Applications of the Löwenheim–Skolem–Tarski Theorem to
Problems of Completeness and Decidability.” Indagationes Mathematicae 16 (1954):
467–472.
[7] Popper, K. R. The Logic of Scientific Discovery. London: Hutchinson, 1959.
[8] Lakatos, I. The Methodology of Scientific Research Programmes. Cambridge:
Cambridge University Press, 1978.
[9] Mac Lane, S. Categories for the Working Mathematician. 2nd ed. New York:
Springer, 1998.
[10] Barwise, J., and S. Feferman, eds. Model-Theoretic Logics. New York: Springer,
1985.
[11] Enderton, H. B. A Mathematical Introduction to Logic. 2nd ed. San Diego:
Academic Press, 2001.
[12] Hájek, P., and P. Pudlák. Metamathematics of First-Order Arithmetic. Berlin:
Springer, 1993.
[13] Baader, F., et al. The Description Logic Handbook. 2nd ed. Cambridge: Cambridge
University Press, 2007.
[14] Barrett, C., et al. “Satisfiability Modulo Theories.” In Handbook of Satisfiability,
825–885. Amsterdam: IOS Press, 2009.
[15] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and
Cosmological Structure 0; The Principle of Algebraic Stability– The Ultimate Form
of Physical Laws. Zenodo. https://doi.org/10.5281/zenodo.24877665
[16] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and
Cosmological Structure A, The Necessity of G2 Manifolds: From Self-Referential
Dynamics to Exceptional Holonomy. Zenodo.
https://doi.org/10.5281/zenodo.24878178
[17] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and
Cosmological Structure B, The Geometric Origin of Three Generations of
Fermions. Zenodo. https://doi.org/10.5281/zenodo.24881187
[18] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and
Cosmological Structure C, Information-Algebraic Dynamics and the Emergent
Uniqueness of G2 Manifold Compactification. Zenodo.
https://doi.org/10.5281/zenodo.24882958
37

[19] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and
Cosmological Structure D: From Information Phase Transition to Three
Generations of Fermions. Zenodo. https://doi.org/10.5281/zenodo.24883486
[20] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and
Cosmological Structure E: The Arithmetic Necessity of Three Generations of
Fermions. Zenodo. https://doi.org/10.5281/zenodo.24883596
[21] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and
Cosmological Structure F: The eta-16 Index Rigidity Criterion. Zenodo.
https://doi.org/10.5281/zenodo.24908806
[22] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and
Cosmological Structure G: Information Dynamics and Vacuum Selection — From
the String Landscape to the Necessity of a Unique Geometric Structure. Zenodo.
https://doi.org/10.5281/zenodo.24909032
[23] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and
Cosmological Structure H: Constraint-Network Phase-Transition Dynamics and the
Emergence of the Mass Spectrum. Zenodo.
https://doi.org/10.5281/zenodo.24909460
[24] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and
Cosmological Structure I: Axiomatic Derivation of the Information Potential and
the Topological Necessity of Causal Priority. Zenodo.
https://doi.org/10.5281/zenodo.24910068
[25] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and
Cosmological Structure J: Information Quantization and the Necessity of eta = ln
2 — From Logical Emergence to Zero Axioms. Zenodo.
https://doi.org/10.5281/zenodo.24910514
[26] zhou, . changzheng ., & zhou, . ziqing . (2026). Algebraic Stability and
Cosmological Structure K: The Topological Necessity of Classical Logic — From
the Paraconsistent Ghost to Self-Referential Closure. Zenodo.
https://doi.org/10.5281/zenodo.24957942
A
Symbols and Conventions
The notation used in this paper is listed below. Where a symbol is repeated from
another paper of the series, the meaning here prevails; where there is a conflict, this
paper’s definition governs and the conflict should be noted at the point of citation.
38

Table A.1: Principal notation
Notation
Meaning
Range
Note
n
number of elements of a structure
positive integer
1 to 4 in the enumeration
number of
types
number of isomorphism classes
non-negative integer
unlabelled convention
labelled
count
number of named structures
non-negative integer
deduplicated up to n!
chain
derivation chain
finite sequence
see Definition 5.1
strength
degree of completion of an
assertion
four grades
proved, conditionally true, unproved,
undefined
Reading of Table A.1. The second and third rows are the two conventions of all
counting in this paper; the fourth and fifth are the two basic objects of Chapter 5.
B
Enumeration and Recomputation List
The recomputation has four steps. First, list all binary relations on n elements,
numbering 2n2. Second, select the partial orders by irreflexivity, antisymmetry and
transitivity. Third, for each partial order take the lexicographically least encoding over
all n! permutations as its canonical form. Fourth, count by canonical form; linear orders
are selected separately by the totality condition and counted the same way.
Table B.1: Recomputation list
Step
Operation
Result (n = 4)
Check
one
list all binary relations
4096
equals 216
two
select the partial orders
219
agrees with the labelled sequence
three
take canonical forms
219 encodings
isomorphic structures share a code
four
deduplicate
16
agrees with the type sequence
Reading of Table B.1. The difference between the third and fourth steps is the effect of
deduplication: 219 falls to 16, and the ratio 13.7 is the reciprocal of the average
automorphism group size. Checking requires only that the first and second results
match the listed numbers; the rest is guaranteed by the procedure.
C
The Strength Scale and the Downgrading Rules
Table C.1: The four grades of strength and their paraphrases
Strength
Meaning
Admissible paraphrase
Inadmissible paraphrase
proved
there is a proof or a
recomputation
this paper proves, this paper
computes
no restriction needed
conditionally true
hangs on an untested
antecedent
if a certain condition holds,
then
necessarily, certainly
unproved
a to-do
this paper proposes, to be
tested
has been proved
undefined
not even a truth value
not yet formed
any assertoric formulation
Reading of Table C.1. The third column gives the phrasing each strength allows, the
fourth the phrasing it forbids. The downgrading rule follows from the table: from any
grade to the next, the phrasing moves down one row in the same column.
39

D
Full Labelling of the Audit Example
Table D.1: Item-by-item labelling of a structured derivation
Step
Assertion
Type
Strength
Dependency
one
information capacity is finite
assumption
conditionally true
cosmological model
two
finite capacity implies
discreteness
assumption
unproved
none
three
discrete structures satisfy
excluded middle
theorem
proved
finite Boolean algebra
four
hence physics follows
classical logic
conclusion
at most unproved
one to three
Reading of Table D.1. The fourth row’s strength is “at most unproved”, a direct use of
Theorem 5.2: the strength of the conclusion is the minimum. The fifth column says
which step each step hangs on; the dependency of the second row is empty, which makes
it the short board.
E
Two Steps of Lindström’s Proof in Detail
Detail of the first step. Let the L-sentence φ be unsatisfiable in first order. Take a finite
subset of the first-order negation of φ; since L extends first order, that subset is also
unsatisfiable in L; by the assumption that φ is satisfiable in L together with
compactness, an L-model exists, a contradiction. Hence φ is first-order satisfiable.
Detail of the second step. For any L-sentence, use the downward property to press its
models to countable cardinality, then build a countable model from a Henkin set of
constants, and finally obtain an equivalent first-order sentence by first-order
completeness. The two steps together give “every L-sentence is equivalent to some
first-order sentence”, that is, L is equivalent to first order.
One technical reminder: the downward property used in the second step is the
countable one, not an arbitrary one. If only downwardness at arbitrary cardinals
without the countable case is assumed, the second step fails. Hence the word
“countable” in the antecedent cannot be dropped.
F
Two Examples of Decidable Fragments
Table F.1: The trade-off in two kinds of decidable fragment
Fragment
Decidability
Boundary of expressive
power
Use
description logics
most fragments decidable
no full arithmetic
classification and
constraint checking
satisfiability modulo
theories
depends on the theory
limited by the background
theory
solving numerical
constraints
Reading of Table F.1. The second column is the gain, the third the price. What the two
examples share: decidability comes from restricting expressive power, not from a
stronger proof system.
40

G
Glossary
Categoricity: all models isomorphic, or all models at a given cardinal isomorphic.
Non-categorical: two non-isomorphic models exist. Compactness: finite satisfiability
implies satisfiability. Downward property: if there is a model, there is a small model.
Completeness: every true sentence is provable. Abstract logic: a system of sets of
sentences with an assignment of model classes.
H
The Numbers Used in This Paper
Table H.1: List of numbers
Quantity
Value
Source
Position
relations at n = 4
4096
computation
Table 2.1
partial-order types at n = 4
16
computation
Table 4.1
relations at n = 5
33,554,432
computation
Section 2.2
deduplication bound at n = 5
120
computation
Section 4.4
partial-order types at n = 5
63
literature
Corollary P1
Reading of Table H.1. The third column separates computation from literature: the
first four rows are local computations or direct arithmetic, the last a literature value not
run here. Citing the last row requires saying so.
I
Recomputation of the Enumerations and Their
Cost
This appendix recomputes the four readings of Chapter 4, the short-board example of
Chapter 5 and the proportion of Chapter 9, for checking.
First group, partial-order types. At n = 1 there is 1 isomorphism class; at n = 2 there
are 2 (a total order, its reverse being isomorphic, plus two incomparable points); at
n = 3 there are 5; at n = 4 there are 16. The four values agree with the sequence in the
literature.
Second group, labelled partial orders. For n = 1 to 4 the numbers are 1, 3, 19, 219. The
labelled count equals the number of types multiplied by the number of labellings of each
type, hence exceeds the number of types; at n = 4, 219 divided by 16 is about 13.7, that
is nearly 14 labellings per type on average.
Third group, relations at n = 5. A five-element set has 25 ordered pairs, each a free
position as far as reflexivity is concerned, so the number of relations is 225, that is
33,554,432. Deduplication needs 5! = 120 permutation comparisons per relation, so the
bound is 120 times 33,554,432, about 4.03 × 109 comparisons.
Fourth group, the cost judgement. About 4.03 × 109 comparisons take tens of minutes
on a modern machine, so the item is “computable but not computed”; the number of
types at n = 5 (the literature value 63) therefore lies outside the verified range, and this
paper declares it a literature value.
Fifth group, the proportion. This paper has 24 proved, 4 programmatic and 2
measured, total 30, equal to the 30 rows of Table 9.1. The proportion 24 to 4 to 2 shows
a paper centred on formal argument with numbers as auxiliary.
41

One boundary: this appendix does not reprove Lindström’s theorem, only checks
whether the conditions of the citation here (compactness, countable downwardness, the
setting of abstract logic) are written out in full.
Acknowledgements
The writing of this paper benefited from continuous correction inside the series; where
anything conflicts with the ledger, Chapter 2 prevails, not narrative convenience.
Author’s Statement
All readings in the text come from deterministic enumeration and are reproducible digit
by digit; items not run are marked as such in the ledger and are not narrated in the
completed tense.
42
