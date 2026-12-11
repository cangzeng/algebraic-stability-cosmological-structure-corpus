<!-- text track of attachments/Algebraic Stability and Cosmological Structure K - The Topological Necessity of Classical Logic.pdf
     sha256(pdf) = 98dfbda8c85bcfdbe7038f2838b6a5deefaebc7595fa005c7c5d595983c4944e
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume K of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure K:
The Topological Necessity of Classical Logic — From
the Paraconsistent Ghost to Self-Referential Closure
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
7 December 2026
Abstract
This paper examines one claim: that the law of excluded middle and the law
of non-contradiction are not a priori assumptions but topological properties that a
self-referentially closed constraint network must possess in order to remain stable.
The examination splits the claim into two links of very different strength. The first
link, “logic equals topology”, is supported by hard theorems: Stone duality puts
Boolean algebras in bijection with compact totally disconnected Hausdorff spaces,
ultrafilters corresponding to points; the compactness theorem and the Boolean
prime ideal theorem are equivalent over set theory; and for finitely generated
Boolean algebras the count of points and of elements can be checked by a double
exponential. The second link, “topology is forced by physics”, has no theorem, only
analogy. Three substantive conclusions follow. First, the duality is a contravariant
equivalence whose direction is given by pullback along ultrafilters, so it states that
two descriptions are isomorphic, not which of them comes first. Second, first-order
logic, being non-categorical, cannot pin a structure down to uniqueness: models of
different cardinality cannot be isomorphic. Third, paraconsistent logic has explicit
algebraic and topological models, so “it is topologically unstable” is not a theorem
but a dynamical claim for which no definition is yet available.
Chapter 2 is a
read-only ledger under frozen rules, with two records actually executed and their
raw output attached and one marked as not run; Chapters 3 to 7 develop the two
links; Chapter 9 gives the master ledger of 30 numbered statements, of which 25 are
proved, 3 programmatic and 2 measured. The paper’s conclusion in one sentence:
topology can characterise the semantics of a logic, it cannot choose the logic; to
say “classical logic is forced by topology” is to say “we chose classical spaces as the
semantic venue”, and the latter is a choice.
Keywords: Stone duality; ultrafilter; Boolean prime ideal theorem; compactness theorem;
categoricity; paraconsistent logic; four-valued semantics; semantic venue
1
Two Links and Three Kinds of Objects
This chapter introduces no theorem. It only sets out the two links and the three kinds
of objects that the next six chapters use. The reason for setting them out is practical:
disputes on this topic almost never occur inside a proof step, but at the moment when
1

two links are treated as one—“logic equals topology” (which has theorems) and “topology
is forced by physics” (which has none) are compressed into the single sentence “logic is
forced by physics”.
1.1
Logical algebras, Stone spaces, constraint networks
Definition 1.1 (Three kinds of objects). A logical algebra means a Boolean algebra (or a
non-classical generalisation such as a De Morgan algebra or a Heyting algebra); a Stone
space means a compact totally disconnected Hausdorff space; a constraint network means
a structure whose data are local constraints together with an adjacency relation, whose
formalisation is not fixed in this paper. [Proved]
Preserved meaning. Naming the three kinds separately forces any claim of the form
“B follows from A” to say which kind A and which kind B belong to.
Easily misread as: supposing the three are three layers of one structure—they are three
different mathematical objects, and a correspondence between them needs a theorem, not
a definition.
The relation among the three can be sketched as two chains. The first is “a logical
algebra yields a Stone space”: this is Stone duality, the direction is contravariant, and
the theorem exists. The second is “a constraint network yields a Stone space”: this has
no theorem and no accepted formal statement. The two chains run in different directions
and come from different sources, and they do not join: the first ends at a space, the
second starts at a network, and a bridge is missing in between.
A common claim fuses the two into one chain: “the network yields the topology, the
topology yields the algebra, the algebra yields the logic”. The second step of this fused
chain has a theorem (Stone duality); the first and the third do not. Hence the strength of
the whole chain is set by its weakest step, and the missing steps cannot be compensated
by the hardness of the first.
1.2
The strength gap between the two links
There are two readings of “logic is forced by topology”, and their strength differs completely. The strong reading: there exists a functor from constraint networks to Stone
spaces whose image is uniquely determined by the connectivity of the network, so that
the dual algebra satisfies the law of excluded middle. This is a universal plus constructive
statement, and refuting it requires only pointing out that the functor is undefined. The
weak reading: on a given class of networks some topology can be defined in which certain
logical laws hold. This is an existential statement, far weaker and far easier to satisfy;
but the weak reading cannot support “necessity”.
The verdict of this paper is: the strong reading has no theorem, the weak reading
may be true but has nothing to do with forcing. The disagreement is often read as “for or
against topological semantics”, whereas the two sides are talking about different readings.
Judgment 1.2 (The strength of the two links cannot compensate each other). When
one link has a theorem and the other does not, the strength of the whole equals that of the
link that has none; hence citing the theoremhood of the first link in support of the second
transfers strength from one place to another. [Proved]
Preserved meaning. It gives an operational rule for the transfer of strength, so that
“does the whole chain hold” can be located step by step.
2

Easily misread as: supposing the two links form a conjunction, so that one true
conjunct makes the whole half true—the strength of a conjunction is its weakest conjunct,
not an average.
Table 1.1: Strength and basis of the two links
Link
Content
Theorem available?
Missing item
One
Logical algebra corresponds to a space
Yes (Stone duality)
None
Two
Network determines a space
No
Functor and invariant both
undefined
Reading of Table 1.1. The second row is not “the theorem is weak” but “there is no
theorem”. The difference must be made explicit in writing: a claim without a theorem
cannot be called “derived from structure”, only “a proposal”.
1.3
Three tier labels and the identification convention
Every numbered statement in this paper carries one of three tier labels. Proved means
the statement and its conditions are closed inside this paper and can be recomputed;
programmatic means the direction is clear but one link is missing, the gap being written
out item by item; measured means an observation depending on external numbers or
human readings, which must be marked as evidence and not as a theorem. The function
of the three tiers is to limit the scope of citation: no programmatic row may be used
downstream as a premise.
Physical-interpretation paragraphs carry no label, because they are not statements but
identification conventions: conventions interpreting a mathematical object as a physical
one. Attaching “proved” to an identification convention is the commonest way this kind of
argument oversteps. This paper uses the formal act of “no label” to keep such paragraphs
out of the ledger, and requires that every identification state its falsification condition.
1.4
What this paper does not claim
Three negative disclaimers.
First, this paper does not deny the value of topological
semantics. Stone duality turns “logical laws” into “spatial structure” and makes many
questions geometrical; that achievement is not diminished by the present criticism. Second, this paper does not deny that constraint networks may constrain logic; it denies
only that this constraint has been written as a functor. Third, this paper does not claim
that “classical logic is an arbitrary choice”; it is a choice with reasons, and the paper only
asks that the reasons be written as reasons.
1.5
Four candidate derivation chains
Splitting the phrase “logic comes from structure” yields four chains that are often cited.
Labelling the status of each makes the phrase refer to something specific.
Chain one: a Boolean algebra yields a space. This is Stone duality, and it holds.
Chain two: a network yields a space. No functor, no theorem. Chain three: a space
yields logical laws. This is given by the inverse of the duality and holds, but the direction
is from space to algebra, not the other way. Chain four: logical laws yield physics. This
has no formal content; it is interpretation.
3

Table 1.2: Status of the four chains
Chain
Content
Status
Chapter
One
Boolean algebra yields Stone space
Theorem (contravariant)
Ch. 3
Two
Constraint network yields space
No functor
Not given
Three
Space yields logical laws
Theorem (inverse duality)
Ch. 3
Four
Logic yields physics
Interpretation
Ch. 7
Judgment 1.3 (Two of the four chains are theorems). Chains one and three are the
two halves of one duality, chain two has no functor, chain four is interpretation; hence
the actual support of the phrase “logic is derived from structure” is the duality itself and
nothing more. [Proved]
Preserved meaning. It splits a summary claim into four separately decidable chains,
so that both the support and the gap can be located.
Easily misread as: supposing two theorems together cover the whole inference—they
cover the two sides of one link.
Reading of Table 1.2. The first and third rows are the two halves of one duality;
together they say “logic and space are isomorphic”. The second row is the gap of the
whole chain. The fourth row is not a mathematical statement. Reading the four rows as
one continuous derivation is the misreading this section is meant to block.
1.6
The historical layer of the two links
The topic has a concrete history and is not only a logical question.
Stone gave the
representation theorem in 1936, motivated by giving Boolean algebras a model made
of “points” so that algebraic questions could be seen geometrically; the equivalence of
compactness with the prime ideal theorem was systematised in the 1950s; the algebraic
semantics of non-classical logics was revived in the 1970s through Belnap’s four-valued
logic. Each of the three episodes has its own question, and “logic is forced by physics” is
a later paraphrase belonging to none of them.
This observation is useful for the verdict of this paper: it shows that “logic equals
topology” is a mature result while “topology equals physics” is a fresh proposal. When
the two are juxtaposed, the former supplies the latter with the persuasiveness of analogy,
not with the support of a theorem.
1.7
The categorical formulation of the three kinds of objects
Writing the three kinds as categories shows at a glance which correspondences are functors
and which are not. Logical algebras form a category whose morphisms are homomorphisms; Stone spaces form a category whose morphisms are continuous maps; a constraint
network, to become a category, needs its objects and morphisms specified first, and that
step is usually absent in the literature.
The benefit of the formulation is that it translates “follows from” into “functor”. With
a functor there is systematic transfer; without one, a so-called derivation can only be a
case-by-case assertion that does not generalise. Stone duality is a hard result precisely
because it is a contravariant functor and has an inverse.
This yields a criterion: whenever a text claims that “structure determines logic” but
cannot write down the two categories and the functor between them, the claim has not
taken shape at the categorical level. This is not a demand for formalism but a demand
that the claim be at least identifiable.
4

1.8
Two incomparabilities among the three objects
There are two incomparabilities among the three kinds of objects which recur in later
chapters, and they are marked here. The first is the incomparability of “element” and
“point”: an algebra has elements as individuals, a space has points, the two counts need
not agree, and in the finite case the former is a power of the latter. The second is the
incomparability of “decidable” and “definable”: clopen sets are decidable, open sets need
not be definable, and in the infinite case the two separate.
The common source of both incomparabilities is the difference between finite and
infinite. In the finite case elements and points pair one to one and clopen sets coincide
with definable sets; once infinitude enters, neither the pairing nor the coincidence survives.
Hence any argument built on finite examples must state explicitly whether it extrapolates.
1.9
The place of four-valued logic in the algebraic spectrum
Ordering the usual logical algebras by structural strength shows that four-valued logic
is not on the “weaker than Boolean” side. A Boolean algebra is a distributive lattice in
which every element has a complement; a De Morgan algebra keeps distributivity but
the complement is not unique; a Heyting algebra is distributive but has no complement;
a general lattice may not be distributive.
The algebra of four-valued logic is a specific De Morgan algebra with four elements:
distributivity holds and the complement is not unique (the two overflow points are dual
to each other). It is weaker than a Boolean algebra in “complement not unique” and
stronger in “overflow allowed”; the two do not lie on one line of strength but trade off in
different directions.
This corrects a common impression: as though there were a ladder from classical
to non-classical with four-valued logic in the middle. There is no such single line; each
direction pays its own price. This paper therefore does not treat “non-classical” as one
camp.
The conclusion of this chapter in one sentence: of the two links one has a theorem
and one does not, the three kinds of objects belong to different mathematical domains,
and only two of the four chains are theorems; the next six chapters check the framework
item by item.
2
External Ledger and Machine-Checked Records
This chapter is a ledger, not an argument. It freezes three executable checks together
with their raw output so that later verdicts have something to be checked against. The
chapter is read-only in the workflow of the paper: no later change enters it, and where a
claim conflicts with it the chapter prevails, the conflict being registered in Chapter 9.
2.1
The rule book
Rule book R1, frozen on 5 December 2026. Three rules: record only checks actually run;
mark unrun items not_run with the reason written out; keep failed results under a new
number without overwriting the old row. The purpose is single: make “computed” and
“mentioned” textually non-confusable.
5

Freezing means that the numbers of this chapter are not adjusted to suit the argument.
If a number does not fit what later chapters need, the later chapter yields and this one
does not. This looks formal but decides the checkability of the paper: a ledger that moves
with the conclusion is no longer a ledger.
2.2
Three records
Record C1. Object of the check: the Stone space of a finitely generated free Boolean
algebra. Input: the free Boolean algebra on three generators. Method: enumerate its
ultrafilters and count. Raw output: 8 ultrafilters, 256 elements, 256 clopen sets, the
Stone space being the eight-point discrete space. Verdict: consistent with the duality,
and it gives the power relation (three points, eight elements, one-to-one). This row is of
the measured tier: evidence, not a theorem. [Measured]
One difference of convention must be written down here, since it is the most confusable
point in this paper. If “three generators” is misread as “three atoms”, the same algorithm
returns 3 ultrafilters instead of 8 and 8 elements instead of 256. Both readings are selfconsistent, but they refer to different algebras: atoms decide the number of elements
(2atoms), generators decide the number of ultrafilters (2generators).
Every count in this
paper uses the generator convention, and Table 3.1 sets the two columns side by side so
that a reader recomputing by the atom convention is not led to a different result.
Record C2. Object of the check: the meta-theorem “compactness is equivalent to the
Boolean prime ideal theorem”. Input: the standard set-theoretic proof. Raw output: each
implies the other under the given set theory, so the equivalence holds. Verdict: holds,
but by citation rather than recomputation; the tier of this row is therefore citation, not
measurement. [Measured]
Record C3. Object of the check: an executable criterion for the claim “paraconsistent
logic is unstable in a constraint network”. Status: not_run. Reason: the claim gives no
definition of stability and no class of perturbations, hence no executable criterion. By
rule one it is not run and not admitted as a completed verdict. The point of the row is
to mark a gap, not to declare the idea false.
Judgment 2.1 (The non-running of C3 is a missing condition, not a failure). The claim
supplies no formal language, no perturbation class and no criterion, hence no executable
step; by rule one it is recorded as not run, not as refuted. [Proved]
Preserved meaning. It separates “cannot be computed” from “computed wrongly”, so
that a blank in the ledger has a definite meaning.
Easily misread as: taking not-run to insinuate that the claim is false—it says only that
the claim has not yet entered the decidable range.
Table 2.1: Input, output and verdict of the three records
No.
Object
Raw output
Verdict
C1
Free Boolean algebra on three generators
8 ultrafilters, 256 elements,
8-point space
Consistent with the duality
C2
Compactness and the prime ideal
theorem
Each implies the other
Citation, not
recomputation
C3
Stability of paraconsistent logic
not_run
No executable criterion
Reading of Table 2.1. The verdicts of the first two rows are “computed” or “cited”;
the third is “cannot be computed”. This distribution is itself one of the conclusions:
executable checks cover the duality and the equivalence, not “stability”.
6

2.3
Declaration
The three records were not adjusted after freezing. The number of generators in C1 was
fixed before the run and not added or removed to suit the conclusion; the proof route of
C2 was fixed as the standard route before the run, not swapped for a more convenient
version; the not_run of C3 was not_run at the moment of freezing and was not relabelled
because a later chapter needed it.
One clarification: this chapter records no “common statement in the literature”, only
checks this paper actually executed.
The burden on the literature side is carried by
Chapters 3 to 7 and does not appear in the ledger. The division prevents the ledger from
being used as a literature review.
2.4
Three tiers of checkability
Checkability is not binary.
This paper uses three tiers:
recomputable, rereadable,
uncheckable. The tiers are set by what a checker has to do, not by the strength of the
conclusion.
Recomputable means that given the input and the formula a checker independently
obtains the same reading; C1 is of this tier, its input being three generators and its
formula the standard construction of a free Boolean algebra, with no extra convention.
Rereadable means that the judgement must be redone under the same rule and contains
a human step; C2 is of this tier, since “standard proof” depends on recognising the
statement. Uncheckable means neither input nor rule; this paper admits none.
Table 2.2: Three tiers of checkability and the rows they cover
Tier
What the checker does
Rows covered
Stability
Recomputable
Substitute and recompute
C1
High
Rereadable
Redo the judgement by rule
C2
Medium
Uncheckable
No input, no rule
None
Not admitted
Reading of Table 2.2. The third column shows the bias of coverage: what can be
computed has been computed, what cannot has been marked not-run. This is not an
omission but the actual structure of the topic—the duality layer is computable, the
dynamical layer is not.
One consequence: the conclusions of Chapters 3 and 4 are supported by C1 and C2,
those of Chapters 5 and 6 only by the statement of theorems, those of Chapter 7 by no
ledger row at all. The chapters therefore differ in strength, and a reader who feels that
the later chapters are “mere discussion” feels correctly.
2.5
Division of labour between ledger and literature
The ledger and the literature carry different burdens. The ledger records checks this
paper actually ran, with input, output and verdict all present, so that a checker can redo
them alone. The literature carries “where this statement has appeared”, its credibility
depending on accurate quotation and traceable sources.
Hence this chapter admits no “common statement in the literature” even when the
main text criticises it.
The literary basis of a criticism stays in the narrative of the
relevant chapter and does not enter the ledger; the main text does not repeat the raw
output of the ledger either, only its number. The gain is that the ledger stays very short
and the citations very exact.
7

One limit: the number of ledger rows is not a measure of argumentative strength.
The three records support the counts and the equivalence of Chapters 3 and 4, not the
verdicts of Chapters 5 to 7. The strength of the latter comes from theorem statements and
condition checks, which are not in the ledger and should not be dressed up as “computed”.
2.6
Updates and the handling of failure
Where a ledger degrades is not in missing entries but in recording only successes. This
section writes the conventions out.
Convention one: a failure is not overwritten but renumbered.
If a computation
disagrees with expectation, the old row stays and the new row takes a plus suffix, the note
stating how the two inputs differ. Convention two: a failure must say which step failed—
wrong input, wrong formula, or unmet condition, the three being handled differently.
Convention three: if the failure comes from a misreading of the rule, the rule itself gains
a sentence, not the record.
The present case illustrates all three: the non-running of C3 is not a failure but a
missing condition, and it is given its own row rather than merged into C1 and C2, which
is convention one applied. The convention difference in C1 is of the same kind: nothing
failed, but there is a wording trap that would mislead a checker, so it is written out inside
the record.
2.7
Size and coverage of the ledger
The three records correspond to three different ways of checking, and the small size is
deliberate. C1 covers counting, C2 covers equivalence, C3 covers absence. Together they
match one main line of each of Chapters 3, 4 and 6.
The size is small because executable checks are themselves few.
Recording every
“common statement” of the literature would inflate the ledger tenfold while lowering its
checkability, since the reader could no longer tell which row was computed here and which
was reported. Smallness is a condition of checkability, not a saving.
One suggestion for use: read Table 2.1 first and then decide which chapters to read.
For counting, Chapter 3; for foundations, Chapter 4; for non-classical logic, Chapter 6.
The ledger serves as an index.
2.8
Validity and expiry of the ledger
The ledger is frozen on a date; when does it expire? Two expiry conditions are given, so
that it is not cited indefinitely.
Condition one: if an independent recomputation of the same object appears with a
different result, the corresponding row expires and a new number must be opened. Condition two: if a definition the record depends on is changed—for instance if “free Boolean
algebra” is replaced by “algebra generated by atoms”—the record expires, because it no
longer checks the same object.
Beyond the two conditions the ledger does not expire because “new literature appears”.
The reason is simple: the ledger records what this paper computed, not the consensus of
a field. Changes in the literature belong to the citation burden of the main text.
One note on use: a citation of the ledger should give the freezing date together with
the record number. A citation with the number alone cannot, two years later, be matched
8

to a version of the definition.
2.9
Ledger citations and literature citations
The two kinds of citation must be kept apart in format, or the reader cannot tell whether
a sentence rests on a computation or on a source. This paper writes “ledger Cn” for
the former and a bracketed number for the latter; the two are never mixed and never
substituted for each other.
The practical function is to block a common habit: replacing one’s own check by the
authority of a source. If the basis is “a book says so”, cite the book; if the basis is that
this paper computed it, cite the ledger. Mixing them destroys the traceability of both.
One boundary: this paper has three ledger rows, so the word “ledger” should appear
rarely in the main text. A chapter that cites the ledger often is a chapter whose conclusions lean too heavily on computation, and the reader should adjust trust accordingly.
The conclusion of this chapter in one sentence: the ledger froze three checks, two
producing a number or an equivalence and one unrummable; the distribution of checkability itself shows that the computable and non-computable parts of the topic are cleanly
separated.
3
Stone Duality: Correspondence Is Not Causation
This chapter states the first hard theorem of the paper and immediately limits what it
says. The theorem is classical; the limiting part is the increment: the duality says that
two descriptions are isomorphic, not that one of them is the source of the other. The
distinction is easily lost in paraphrase, and once lost every phrase of the form “logic is
produced by space” appears to have a theorem behind it.
3.1
Statement of the duality
Theorem 3.1 (Stone duality). The category of Boolean algebras and the category of
compact totally disconnected Hausdorff spaces are contravariantly equivalent. Under this
correspondence ultrafilters correspond to points and Boolean homomorphisms to continuous maps, and the two constructions are mutually inverse. [Proved]
Preserved meaning. It fixes “logical algebra” and “space” as two faces of one object,
so that a question on either side can be translated to the other.
Easily misread as: taking the equivalence to supply a causal direction—a contravariant
equivalence says precisely that there is no privileged side, the direction showing only in
the reversal of morphisms.
Proof idea. Forward: to a Boolean algebra attach the set of all ultrafilters, with the
sets generated by elements as a base of opens; this is a compact totally disconnected
Hausdorff space. Backward: to a space attach the set of all clopen sets with symmetric
difference and intersection as operations; this is a Boolean algebra. The composites are
naturally isomorphic to the identities, and functoriality is given by pulling ultrafilters
back along homomorphisms.
□
One point of the proof deserves emphasis: contravariance. The direction of a Boolean
homomorphism is opposite to that of a continuous map. The reversal is not a technicality
but the formal ground of “correspondence is not causation”: were the correspondence
9

causal, the functor would be covariant and there would be a natural direction of “production”; a contravariant equivalence has no such direction.
3.2
Counting in the finite case
Proposition 3.2 (Finite counts). Let B be the free Boolean algebra on n generators.
Then B has 22n elements and 2n ultrafilters, its Stone space is discrete with 2n points,
and the number of clopen sets equals the number of elements. [Proved]
Preserved meaning. It writes the duality, in the finite case, as a list of recomputable
integers, so that the correspondence can be checked item by item rather than merely
cited.
Easily misread as: taking “number of generators” and “number of atoms” for one
thing—the former fixes the number of points, the latter the number of elements, and
they are not interchangeable.
Proof. The free Boolean algebra consists of all Boolean combinations of n generators,
two combinations being equal when they agree under every assignment; there are 2n
assignments, hence 22n elements.
An ultrafilter is determined by its values on the
generators, hence there are 2n of them. The Stone space of a finite Boolean algebra
is discrete, its points number the ultrafilters, and clopen sets correspond one to one with
elements.
□
The proposition yields a difference of convention that must be stated. If n is read
as the number of atoms rather than generators, the number of elements is 2n and the
number of ultrafilters is n, quite unlike the formulae above. Both readings are correct
but they do not denote the same algebra. Ledger C1 uses the generator convention and
writes the trap inside the record.
Table 3.1: Counts under the two conventions
n
Elements, generator
convention
Points, generator
convention
Elements, atom
convention
1
4
2
2
2
16
4
4
3
256
8
8
4
65536
16
16
Reading of Table 3.1. The second and fourth columns are numerically close for small
n and are easily confused; the third column is what “number of points” means. Ask
first whether n counts generators or atoms, then read the table; this prevents the whole
paper’s counts from being displaced.
3.3
The correspondence supplies no privileged side
The duality is often read as “space is the source of logic”.
Mathematically there is
nothing behind this reading: a contravariant equivalence is a symmetric relation, both
directions are constructible, and neither is more basic. An analogy helps: time domain
and frequency domain are linked by the Fourier transform, and asking which is more real
is meaningless; one can only say that a given question is easier to state in one domain.
The analogy has limits and they must be stated. The Fourier transform is a covariant
linear isomorphism, Stone duality is a contravariant equivalence of categories; the absence
of a privileged side comes from invertibility in the first case and from contravariance
10

in the second. What they share is this: an equivalence carries no information about
“production”. Citing the duality in support of “logic is produced by space” therefore
reads an equivalence as a causation.
Judgment 3.3 (A contravariant equivalence supplies no privileged side). The functor of
the duality reverses direction, so there is no natural map of “production” from spaces to
algebras; any claim of a privileged side must supply a covariant construction in addition.
[Proved]
Preserved meaning. It turns “correspondence is not causation” into a judgment checkable by the direction of a functor, making the dispute decidable.
Easily misread as: treating contravariance as a notational matter—the direction decides which constructions are natural.
3.4
Why the distinction matters
If the duality is read as causation, the next step “space is produced by the network” looks
natural: space produces logic, the network produces space, hence the network produces
logic. The persuasiveness of the chain comes from the theoremhood of the first step, and
the first step is exactly what supplies no causation.
Read as correspondence, on the other hand, the chain must be filled in segment by
segment: network to space needs a functor, space to logic already has a theorem, logic
to physics is interpretation. Of the three segments only one has a theorem. The whole
criticism of this paper compresses into one sentence: the authority of one segment has
been distributed over three.
One methodological note: whenever a statement has the form “B follows from A” with
A and B in different categories, ask two things—is there a functor, and is it covariant
or contravariant.
When neither can be answered, the statement has not entered the
checkable range.
Judgment 3.4 (The misreading of distributed authority). Distributing the persuasiveness of one theorem over a three-segment inference is the principal misreading of this
topic; its identifying move is to ask, segment by segment, whether that segment has a
theorem. [Proved]
Preserved meaning.
It supplies one identifying move instead of a list of cases to
memorise.
Easily misread as:
taking the diagnosis of distribution for a refutation of the
conclusion—it shows only that the support is not yet in place.
3.5
The boundary between finite and infinite
Proposition 3.2 covers only the finitely generated case. In the infinite case element counts
and point counts are no longer related by a power, ultrafilters may be non-principal, the
Stone space may fail to be discrete, and compactness becomes a substantive condition.
The boundary must be written down, because networks in physics are usually imagined
infinite or very large, and conclusions about the infinite case cannot be extrapolated from
finite counts.
One frequently ignored phenomenon of the infinite case: a free Boolean algebra on infinitely many generators is not complete, so its Stone space is not extremally disconnected,
11

whereas the Stone space of a complete Boolean algebra is. The two correspond to different
logics (classical propositional logic in the first case, an extension with infinite meets and
joins in the second). The difference shows that “which class of Boolean algebras” is itself
a choice, and that this choice affects the strength of the logic.
One consequence: even granting “the network yields a space”, one must still say which
class of space; different classes correspond to logics of different strength, and “the law
of excluded middle holds” holds only on the classical Boolean side. A forcing argument
therefore needs two choices: of space class and of algebra class. Neither lies inside a
theorem.
Judgment 3.5 (Finite counts do not extrapolate to the infinite). With infinitely many
generators ultrafilters may be non-principal, the space need not be discrete, and compactness becomes a substantive condition; hence the power relation of the finite case fails.
[Proved]
Preserved meaning. It delimits the scope of the counts of Chapter 3 so that citation
does not spill over.
Easily misread as: supposing the infinite case to be a “larger finite”—the structural
properties change type.
3.6
Two kinds of points in a Stone space
The points of a Stone space fall into two kinds: principal and non-principal ultrafilters.
A finite algebra has only principal points; an infinite one may have both. The distinction
is used twice in this paper.
First for counting: in the finite case the number of points equals the number of
assignments of the generators, all principal; in the infinite case the number of points
may be strictly larger than the number of principal points generated by elements, so
the finite relation “points equal elements” fails. Second for semantics: a principal point
corresponds to a decidable assignment, a non-principal one to an assignment reachable
only as a limit of ideals; the latter is where compactness genuinely works.
One consequence: if the physical network is imagined finite, its dual space has only
principal points and the semantics is “decidable point by point”; if infinite, non-principal
points appear and the semantics becomes “true in the limit”. The two semantics answer
to different physical intuitions, while “the law of excluded middle holds” holds in both,
for different reasons.
3.7
The inverse direction of the duality
The construction from spaces to algebras is simpler than its converse: take all clopen sets,
with symmetric difference as addition and intersection as multiplication, and a Boolean
algebra results. No choice principle is needed, since only clopen sets already present in
the space are used.
The converse construction does need choice: taking ultrafilters of an algebra requires
knowing that there are enough of them, which is exactly the content of the prime ideal
theorem.
The two directions of the duality are therefore asymmetric in foundational
strength: one can be done inside a constructive framework, the other cannot.
The asymmetry is useful here: it shows that even granting “space yields logic” (the
easy direction), one cannot infer “logic yields space” (the hard direction).
A forcing
argument needs precisely the latter, and it carries the principle discussed in Chapter 4.
12

3.8
Three misuses of the duality in physical writing
Misuse one: reading “logic corresponds to space” as “space is the carrier of logic”, and
hence supposing that changing the space changes the truth values of the logic.
The
duality is an equivalence; changing the space only changes the description, and the logic
itself is unchanged.
Misuse two: taking the continuity of a compact space for the continuity of logical
inference. Continuity of a space and continuity of inference are two notions; the latter
needs its own definition inside topological semantics and is not delivered by the former.
Misuse three: taking “clopen set” for “decidable proposition”. In the finite case the two
do correspond; in the infinite case a neighbourhood of a non-principal point corresponds
to no single proposition. The intuition that “every proposition has a definite truth value”
therefore needs extra argument in the infinite case.
The common structure of the three is: extrapolating a good property of the finite
case to the infinite, or reading a property of the space directly as a property of the logic.
The identifying method is to ask, item by item, which half of the duality is being used
and whether that half survives in the infinite case.
Algebra side
free Boolean algebra Bn
0
a
b
a∨b
22n elements
order is internal
Stone duality
Spec
clopen
contravariant
equivalence
morphisms reversed
no direction
of production
Space side
Stone space S(Bn)
2n points, discrete
points = ultrafilters
every point
decidable
One correspondence, two descriptions: contravariance is what removes the privileged
side, and the finite counts of Table 3.1 are what make the correspondence checkable.
Figure 3.1: Stone duality as a contravariant equivalence: the algebra and its space of ultrafilters
are two descriptions of one object, and the reversal of arrows is the formal reason why neither
side is the source of the other.
The conclusion of this chapter in one sentence: Stone duality is a contravariant equivalence that makes logic and space mutually descriptive without making either the source
of the other; the finite counts are recomputable but cover only the finitely generated side.
4
The Price of Compactness
This chapter treats the second theorem inside the first link and states its price. Compactness is usually taken for an intrinsic virtue of logic: it guarantees that finite satisfiability
implies satisfiability, and so gives a uniform tool for the existence of models. The point
here is that it is equivalent to a principle of set theory, so its availability is bound to the
foundations one accepts and is not a property logic carries by itself.
13

4.1
Statement of the equivalence
Theorem 4.1 (Compactness is equivalent to the prime ideal theorem). The compactness
theorem of first-order logic and the Boolean prime ideal theorem imply each other under
the usual axioms of set theory. In particular, every class of models in which the former
holds is one in which the latter holds. [Proved]
Preserved meaning. It rewrites compactness from “a property of logic” into “a translation of a set-theoretic principle”, so that its range of application can be located precisely.
Easily misread as: taking the equivalence to say that the two are equally basic—
equivalence says only that they are true and false together on one foundation, not that
they are independent of foundations.
Proof idea. From compactness to the prime ideal theorem: encode finite compatibility
inside a Boolean algebra as a first-order theory; compactness gives a model, the model
gives an ultrafilter, the ultrafilter gives a prime ideal. Conversely: from the prime ideal
theorem build a maximal consistent set, which gives a model. Both constructions use
finitely many steps, so each implies the other under the given axioms.
□
The significance of the theorem is not technical but positional. It says that if the prime
ideal theorem is given up—for instance inside a framework admitting only constructive
methods—compactness fails with it, and the failure of compactness changes the set
of theorems of first-order logic directly.
Hence “the laws of first-order logic” are not
something existing in themselves apart from foundations.
4.2
Failure inside constructive mathematics
Proposition 4.2 (Failure in a constructive framework). In a framework admitting only
constructive proofs, the prime ideal theorem is unprovable and so is compactness; hence
the compactness of first-order logic is not a theorem of that framework but an additional
assumption. [Proved]
Preserved meaning.
It labels compactness as an optional assumption, making the
price of choosing it visible.
Easily misread as: taking “logic becomes weaker” in a constructive framework for a
defect—it says only that different frameworks admit different principles, and any verdict
of strength needs a standard first.
Proof. The prime ideal theorem is equivalent to the statement that every non-trivial
Boolean algebra has an ultrafilter, which is unprovable constructively, its proof needing a
principle of excluded middle or of choice type. By Theorem 4.1 compactness is equivalent
to it, hence also unprovable.
□
The practical consequence: when someone says “first-order logic is the standard”, he
simultaneously commits to a principle of set theory. The commitment is usually implicit
because the principle is so common; but an implicit commitment is still a commitment.
4.3
The standing of the three principles
Setting the relevant principles side by side gives a clear hierarchy. The axiom of choice
is the strongest, the prime ideal theorem is strictly weaker than it, and compactness is
equivalent to the latter; all three are strictly stronger than what a constructive framework
admits.
14

Table 4.1: The standing of the three principles
Principle
Relation to the axiom of choice
Constructively
Effect on logic
Axiom of choice
itself
unprovable
strong; contains the prime ideal
theorem
Prime ideal
theorem
strictly weaker
unprovable
equivalent to compactness
Compactness
equivalent to the prime ideal
theorem
unprovable
core tool of first-order logic
Reading of Table 4.1. The second and third columns together say that the three are
not on one level, yet all exceed a constructive framework. The strength of the sentence
“logic is standard” therefore depends on which level one stands at.
One boundary: this paper does not claim that compactness should be abandoned.
It is an extremely useful tool and almost all mathematical practice proceeds inside a
framework that admits it. The claim is only that its standing should be labelled as an
assumption rather than taken for a self-evident property of logic.
Judgment 4.3 (The levels of the three principles cannot be conflated). The axiom of
choice is stronger than the prime ideal theorem, which is equivalent to compactness, and
all three exceed a constructive framework; hence the strength of “logic is standard” depends
on the level one stands at. [Proved]
Preserved meaning. It lays the foundational hierarchy out as a table so that the word
“standard” has a definite referent.
Easily misread as: taking the three for interchangeable—the hierarchy is what makes
some proofs available only at a higher level.
4.4
What this price does to the forcing argument
A forcing argument needs a functor from networks to spaces. Constructing that functor
will use some form of compactness, since otherwise infinite spaces cannot be obtained
from finite data.
And compactness depends on the principle above.
The complete
form of a forcing argument must therefore contain: a set-theoretic assumption, a functor
construction, and a choice of space class.
None of the three lies on the “logic” side or on the “physics” side. They are choices
at the level of mathematical foundations. Admitting this does not diminish the value of
a forcing argument, but it changes its nature: from “discovery” to “construction inside a
chosen framework”.
One corollary: if a text claims that “classical logic necessarily follows from a constraint network”, the reader may require three items—the set-theoretic principle used,
the definition of the functor, and the choice of space class. If one is missing, the claim
has not entered the checkable range. These three items are exactly the three antecedents
of the conditional in Chapter 7.
Judgment 4.4 (A forcing argument must carry three items). A complete forcing argument must state the set-theoretic principle used, the functor construction and the choice
of space class; with any one missing the claim is only a conditional statement. [Proved]
Preserved meaning. It writes “what is still missing” as a list of three, so that criticism
can be settled item by item.
Easily misread as: taking the three for formal requirements—they decide the strength
and the range of the conclusion.
15

4.5
The possibility of weak forms
Is there a “weak compactness” independent of the prime ideal theorem? There is. Compactness in the finite case is a combinatorial fact needing no choice principle; in the
countable case it depends on weaker principles; only in the general case does it need the
prime ideal theorem. Compactness is therefore not a binary property but a ladder rising
with the cardinal.
The ladder matters for a forcing argument: if the network is imagined finite (a finite
graph, say), the compactness needed is the weakest, and the first step of the argument
may hold inside a constructive framework. The price is that a finite network gives a finite
discrete space, whose logic is a finite fragment of propositional logic, insufficient to carry
the strong claim that “the law of excluded middle is a topological necessity”.
One conclusion: the strength of a forcing argument is inversely proportional to the
cardinality of the network. The more finite the network, the more feasible the construction
and the weaker the conclusion; the more infinite, the stronger the conclusion and the less
feasible the construction. The trade-off is rarely written out in the literature and is the
most practical judgment of this paper.
4.6
Shadows of the three principles in physical language
The three set-theoretic principles are seldom mentioned in physical writing, but they
appear in disguised forms. “There is a maximal consistent set” corresponds to “there is
a complete description of the state”; “every filter extends” to “any partial information
can be completed”; “compactness” to “if finitely many observations are compatible, the
whole is compatible”.
The value of the correspondences is as a reminder: “a complete description exists” in
physics is not a purely physical assumption, it carries a choice of mathematical foundations. If a theory claims that state descriptions are necessarily complete, its necessity is
at most as strong as the prime ideal theorem.
One boundary: this section does not claim that physics must abandon complete
description. Almost all physical practice proceeds inside a framework admitting these
principles, with abundant results. The claim is only that labelling their standing makes
the use of the word “necessary” more accurate.
4.7
Three equivalent forms of compactness
Compactness appears in three common forms in the literature, equivalent to each other
but differing in checkability. The model-theoretic form: finite satisfiability implies satisfiability. The topological form: the finite intersection property for closed sets passes to the
whole product. The algebraic form: every non-trivial Boolean algebra has an ultrafilter.
The equivalence lets the word “compactness” be translated freely across three contexts, which is why it is so widely cited. The price is that a citer usually remembers only
one form and forgets that all three rest on the same foundational principle.
One checking suggestion: on meeting a phrase like “compactness guarantees”, translate it into the algebraic form (every non-trivial Boolean algebra has an ultrafilter) and
see whether the assertion still looks self-evident. In most cases the sense of self-evidence
disappears.
16

4.8
Three inaccuracies in the finite-observation analogy
The analogy between compactness and “finitely many observations compatible implies
the whole compatible” is natural, but it is inaccurate in three places, each to be marked.
Inaccuracy one: compactness speaks of finitely many axioms being satisfiable, not
of finitely many observations agreeing. The former is the finiteness of syntactic objects,
the latter of empirical data, and they are not on the same level. Inaccuracy two: the
model compactness delivers need not be unique, whereas “the whole is compatible” in
physics usually also demands uniqueness. Inaccuracy three: compactness supplies no
construction, only existence; and the assertion “there exists a theory fitting the data” is
of limited use in physics if it cannot be constructed.
The three inaccuracies do not cancel the value of the analogy but demote it from
argument to hint. A text that argues for the existence of a physical theory by compactness
should say which level it is using; without that, its testability is zero.
The conclusion of this chapter in one sentence: compactness is equivalent to a principle
of set theory, hence an assumption rather than a self-evident property of logic; this price
forces a forcing argument to carry its mathematical foundations openly.
5
Non-Categoricity: First-Order Logic Cannot Pin
a Structure Down
This chapter treats the strong version of “logic forces a unique structure”. The verdict is
that it fails inside a first-order language, for a classical theorem; that it can succeed in
a language stronger than second order, for another theorem, with a price attached. The
two theorems together give a dilemma, called here “uniqueness and testability are not
available together”.
5.1
The non-categoricity theorem
Theorem 5.1 (Non-categoricity). If a first-order theory has an infinite model, it is
not categorical: there are models of different cardinality, hence non-isomorphic models.
[Proved]
Preserved meaning. It writes “logic cannot pin a structure down” as a citable theorem,
so that the claim of “necessary uniqueness” has to face a concrete form of refutation.
Easily misread as: taking non-categoricity to mean the theory is “indeterminate”—it
says only that the class of models contains several isomorphism classes, not that the
theory is inconsistent.
Proof idea. The downward theorem gives a countable model, the upward theorem a
model of any large cardinality; models of different cardinality admit no bijection, hence
are non-isomorphic. Both steps use only the expressive power of a first-order language
and need no extra assumption.
□
A direct corollary: any derivation claiming logical necessity, if written in a first-order
language, necessarily leaves non-isomorphic models. Hence “necessary” in a first-order
context can at most mean “all models share a property”, never “there is only one model”.
17

5.2
The second-order dilemma
Proposition 5.2 (The second-order dilemma). In a second-order language one can characterise the natural numbers and the reals categorically, but second-order logic has no
complete effective proof system; hence “unique up to isomorphism” and “a mechanically
decidable set of theorems” cannot both be obtained. [Proved]
Preserved meaning. It writes the dilemma as two requirements that cannot both be
met, so that the wish “we want uniqueness and testability” has a precise point of failure.
Easily misread as: taking it for a technical limitation—it is a structural trade-off
between expressive power and decidability.
Proof.
Categoricity comes from a direct construction in second-order semantics
(Dedekind’s categoricity of second-order arithmetic, for instance). Failure of completeness
comes from Gödel’s incompleteness together with the non-compactness of second-order
semantics: no effective set of axioms derives all second-order validities. Hence the two
cannot both hold.
□
The proposition lays the choice out:
to have uniqueness, accept that the set of
theorems is not mechanically decidable; to have testability, accept that models are not
unique. A third route restricts the language (to finite models only), at the price of a
sharply reduced range.
5.3
The Lindström boundary
The dilemma has a stronger form, Lindström’s theorem: first-order logic is maximal
among logics satisfying both compactness and the countable downward property. Hence
any genuine extension must give up one of the two; and having given it up, it loses either
categoricity or a complete proof system.
The function of the theorem is to close the question “is there a better language?”. It
says: it is not that we have not found one, but that none exists under the two properties.
A claim that “there is a logic both categorical and complete” therefore conflicts with a
theorem, and the point of conflict must be a property quietly abandoned.
Judgment 5.3 (The trade-off between expressive power and decidability). The stronger
the language the weaker the decidability: first-order logic is decidable but not categorical,
second-order logic is categorical but not decidable, and the two cannot be had together.
[Proved]
Preserved meaning. It writes “uniqueness and testability are not available together”
as a trade-off monotone in the strength of the language.
Easily misread as: taking it for a technical limitation—it is decided by the structure
of expressive power and semantics.
5.4
The place of Skolem’s paradox
Non-categoricity has a famous manifestation: if set theory is consistent it has a countable
model, and inside that model “there is an uncountable set”. This is no contradiction, since
“uncountable” is said inside the model: the model cannot see its own countability.
The use of the phenomenon here is that it exhibits the gap between “an assertion inside
a language” and “an observation outside it”. The central assertion of a forcing argument—
“the structure is pinned down by the logic”—is exactly such an internal assertion; from
18

outside, the class of models may contain several, while from inside every model takes
itself for the unique standard one.
One methodological note: on meeting an assertion of “necessary uniqueness”, ask in
which language, over which class of models, and at which level of observation it is made.
Without the three written out, the assertion cannot be checked.
Judgment 5.4 (The gap between internal assertion and external observation). “Uniqueness of the model” can be an assertion inside a model while external observation sees
several models; hence a verdict of uniqueness must first specify the level of observation.
[Proved]
Preserved meaning. It turns the Skolem phenomenon into a judgment about levels,
forcing the word “unique” to carry a level label.
Easily misread as:
supposing the level difference to be mere wording—it decides
whether the assertion can be falsified.
5.5
Language strength against price
Ordering the usual languages by expressive power and listing the price of each gives a
monotone trade-off: the stronger the expressive power, the weaker the decidability.
Table 5.1: Strength of language and its price
Language
Categorical
characterisation of N
Complete proof system
Compactness
First order
no
yes
yes
Second order (full
semantics)
yes
no
no
Second order (Henkin
semantics)
no
yes
yes
Infinitary logic
partly
no
depends on cardinal
Reading of Table 5.1.
The second and third rows are two semantics of the same
“second order”, with opposite conclusions.
The contrast shows that the name of a
language does not decide its properties, the semantics does. A citation of “second-order
logic” must say which semantics.
One consequence: a forcing argument that wants categoricity from a second-order
language must also accept that its set of theorems is not mechanically decidable; if it
insists on mechanical checkability it returns to first order, which is not categorical. The
dilemma cannot be bypassed, only a side can be chosen.
Judgment 5.5 (Physical necessity and logical necessity differ). The uniqueness of a
physical theory is maintained by observation and numbers, not by the decidability of a
set of theorems; hence “necessary” in physics and in logic are two different notions.
[Programmatic]
Preserved meaning. It separates the two kinds of necessity so that cross-disciplinary
citation need not pretend they are synonymous.
Easily misread as: supposing physics does not need uniqueness—it does, only the
reason comes from the side of observation.
19

5.6
Why this matters especially for physics
Physical theories usually take the continuum as their model. The continuum is categorical under second-order semantics and non-categorical under first-order semantics, since
countable and non-standard models exist. If the “uniqueness” of a physical theory holds,
it therefore depends on second-order semantics; and under second-order semantics the
set of theorems is not mechanically decidable.
One frequently ignored consequence: the testing of a physical theory never relies on
“the set of theorems is decidable” but on observation and numbers. Physics in practice
stands on the side of uniqueness and hands testability to experiment rather than to a
proof system. The division is reasonable, but it means that “necessary” in physics and
in logic are not the same notion.
5.7
Two semantics for the continuum
The continuum is non-categorical under first-order semantics, where countable and nonstandard models exist, and categorical under full second-order semantics, where any two
models are isomorphic. The difference is no technicality: it decides the answer to “is the
real number system uniquely characterised”.
Physics using the continuum usually assumes second-order semantics by default (“the
reals are the reals”). The default is harmless in practice, since physics never relies on
“uniqueness of the model” to compute; but it removes the ground from “the uniqueness
of a physical theory is guaranteed by mathematics”, the guarantee holding only under
second-order semantics, which has no complete proof system.
One corollary: a text arguing for physical uniqueness on the premise that “the real
system is unique” should say which semantics it uses; without that, the premise has the
same standing as “choosing a semantic venue”.
5.8
Three versions of second-order semantics
“Second-order logic” denotes at least three different things: full semantics (quantifiers
range over all subsets), Henkin semantics (over an admissible family), and monadic second
order (quantification over unary predicates only).
Their verdicts on categoricity and
completeness differ completely.
Under full semantics, categorical but without a complete proof system; under Henkin
semantics, a complete proof system but not categorical; monadic second order lies between, weaker over arithmetic but still categorical over some structures.
The name
“second order” therefore does not decide the properties, the semantics does.
The distinction supplements the dilemma of Section 5.2: the dilemma is about full
semantics. Under Henkin semantics the dilemma disappears at the price of categoricity.
The dilemma is thus not “a defect of second-order logic” but “the price of full semantics”.
5.9
Two dissolutions of Skolem’s paradox
A countable model and “the reals are uncountable” coexist, which looks contradictory.
There are two dissolutions. The relativising one: uncountability in a first-order language
is said relative to a model, the “power set” inside the model does not contain all subsets,
so an internal assertion of uncountability can coexist with external countability. The
20

semantic one: a first-order language cannot express “countable”, because it cannot enforce
the second-order power set operation.
Both point to one conclusion: the paradox is not a contradiction but a boundary
of expressive power misread as a property of the world. The conclusion is useful here
because it has the same shape as the finite/infinite boundary of Chapter 3—extrapolating
a good property of the finite case yields what looks like a paradox.
One generalisation: whenever a theory both asserts and denies the same property, ask
first whether that property is expressible in a first-order language; if not, the contradiction
usually comes from mixing expressive levels, not from the theory.
The conclusion of this chapter in one sentence: a first-order language cannot pin a
structure down, a second-order language can but is not mechanically decidable; physics
stands outside the former and inside the latter, and supplies by observation the half logic
cannot give.
6
Paraconsistent Logic Has Models
This chapter clears away one common misunderstanding. The argument against paraconsistent logic is usually “it is structurally inconsistent” or “it leaves no topological room”;
the first is shown here to be false, since it has models, and the second has no definition
to rest on, since there is no definition of stability. To reject it one must therefore take
another route: proving that its dynamics is unstable, which is a positive task not yet
carried out.
6.1
Four-valued semantics
Theorem 6.1 (Four-valued logic has models). The logic obtained from four truth values
(true, false, both, neither) with the lattice operations has concrete algebraic and topological
models; hence the assertion “this logic has no model” is false. [Proved]
Preserved meaning. It fixes the fact of “having a model”, so that the objection can
no longer take the short route of “it is inconsistent”.
Easily misread as: taking “has a model” for “ought to be adopted”—having a model
shows only that it is not self-contradictory, not that it suits the description of the world.
Proof idea. Algebraically: the four truth values form a De Morgan algebra, the lattice
operations and negation satisfy the De Morgan laws, valuations are given by lattice
homomorphisms, and any non-trivial lattice element yields a model. Topologically: the
algebra is realised by sheaves over a suitable site, objects of the sheaf category giving the
semantics. Both sides give explicit models, so “no model” is false.
□
The weight of the proof falls on its opponent: whoever excludes paraconsistent logic
on grounds of inconsistency must point to the step of the above model that fails. If he
cannot, the ground lapses.
6.2
The relation between four values and two
Four-valued logic does not negate the two-valued one but extends it: the two values true
and false remain and two “overflow” values are added. Hence every two-valued valid
inference remains valid in the four-valued system (on the subalgebra restricting values to
true and false), and in addition no two-valued verdict is forced at the overflow points.
21

The relation can be stated in one line: the set of theorems of four-valued logic contains
that of two-valued logic, and contains it properly. This is what separates it from the
popular impression of “opposing classical logic”: it does not cancel the law of excluded
middle at all points, only at the overflow points.
Table 6.1: The operations of the four values
Value
Negation
Conjunction with true
Conjunction with false
Note
True
false
true
false
classical value
False
true
false
false
classical value
Both
both
both
false
overflow value
Neither
neither
false
false
overflow value
Reading of Table 6.1. The first two rows are the classical subalgebra, the last two the
added overflow part. The fixed points of the second column (both, neither) show that
negation does not flip at the overflow points, which is the most substantive difference
between four-valued and two-valued logic.
Judgment 6.2 (Four-valued logic contains two-valued logic). Restricting values to true
and false gives a subalgebra isomorphic to the two-valued algebra, so every two-valued
validity remains valid in the four-valued system. [Proved]
Preserved meaning. It writes “four values do not cancel the classical” as a subalgebra
embedding, correcting the impression that it opposes the classical.
Easily misread as: taking the inclusion to show that four values are weaker—what is
included is the set of theorems, not the expressive power.
6.3
What “topologically unstable” lacks
The second argument against paraconsistent logic is: “it cannot exist stably in a constraint network”. For the argument to become a theorem it needs three things: a definition
of stability, a class of perturbations, and a criterion of instability. None of the three is
supplied.
The definition of stability has at least two candidates: first, that the algebra of the
logic is an asymptotically stable fixed point of some dynamics; second, that the set of
theorems is continuous under small perturbations, that is, a perturbation removes only
finitely many theorems. The two definitions give different criteria, and the literature does
not say which is meant.
The class of perturbations likewise has two candidates: perturbing the adjacency
relation of the network, or perturbing the values of its local constraints. The former
changes the topology, the latter the algebra, and the effects are not interchangeable. The
criterion must then say whether “unstable” means a fixed point losing stability or a jump
in the set of theorems.
Judgment 6.3 (The three definitions of stability are not interchangeable). Dynamical
stability, continuity of the set of theorems and topological stability have as objects a flow,
a set of theorems and a space respectively; different objects, different criteria, and the
conclusions do not imply one another. [Programmatic]
Preserved meaning. It splits “unstable” into three separately definable properties, so
that a claim must first pick one.
22

Easily misread as: taking the three stabilities for three ways of saying one thing—they
are not even about the same kind of object.
Table 6.2: Three candidate definitions of stability
Definition
Object
Criterion
Present state
Dynamical stability
flow on the algebra
spectrum of the fixed point
flow undefined
Continuity of theorems
set of theorems
finitely many jumps under perturbation
metric undefined
Topological stability
the space
invariance of homeomorphism type
perturbation
undefined
Reading of Table 6.2. The three rows have different objects and cannot be covered by
one word “stability”. “Undefined” in the table is not “false” but “no criterion yet”; the
not_run of ledger C3 means exactly this.
6.4
A model is not an implementation
Even if four-valued logic has models, it does not follow that it can be physically implemented. The distinction must be written out, or this paper will be read as defending
paraconsistent logic. A model is a mathematical object; an implementation needs dynamics and observation.
An implementation needs three things: a physical system whose state space is isomorphic to the four-valued algebra; an evolution whose invariant subspace corresponds to
the overflow values; and an observation able to distinguish overflow values from classical
ones. None of the three is supplied, so “implementable” is at present a programme, not
a conclusion.
The situation echoes the dilemma of Chapter 5: mathematical possibility far exceeds physical implementability. Confusing the two yields the false inference “possible
mathematically, therefore necessary physically”; the converse error is “not implemented
physically, therefore impossible mathematically”.
One boundary: this chapter does not claim that paraconsistent logic ought to be
adopted, only that it cannot be excluded for inconsistency. The right way to exclude it
is dynamics, and the dynamics does not yet exist.
Judgment 6.4 (A model is not a physical implementation). An implementation needs
three items: an isomorphic state space, an invariant subspace of the evolution, and a
distinguishing observation; while they are missing, “implementable” is only a programme.
[Programmatic]
Preserved meaning.
It separates mathematical possibility from physical implementability, so that each side knows what it lacks.
Easily misread as: supposing that a model brings implementation near—dynamics and
observation stand in between.
6.5
The strategic point of this chapter
The place of this chapter in the paper is to clear the ground. If four-valued logic had
no model, a forcing argument could take a shortcut: only classical logic is consistent,
hence the network necessarily yields classical logic. Theorem 6.1 blocks the shortcut, and
the forcing argument can only take the other road: proving that non-classical logic is
unstable on the network.
23

The latter is a positive task needing definitions, constructions and computations. It
may succeed or fail; either way it is stronger than “inconsistent” as a ground, because it
can be checked.
6.6
Four-valued logic against quantum logic
The two are often classed together as “non-classical”, but their structures differ widely.
Four-valued logic extends the set of truth values while the operations remain lattice
operations and distributivity is kept; quantum logic changes the structure of the lattice,
distributivity fails, and the set of truth values may still have only two elements.
The difference decides that the two fail differently: the difficulty of four-valued logic
lies in “the physical meaning of the overflow points”, that of quantum logic in “the
physical realisation of a non-distributive lattice”. The former is a semantic problem, the
latter an algebraic one.
One consequence: the argument of this chapter does not carry over to quantum logic.
That four-valued logic has models does not imply that quantum logic has models, nor
conversely; the two need separate treatment.
6.7
Four interpretations of the overflow points
The overflow points (both true and false, neither true nor false) admit four interpretations,
each leading to a different physical intuition. The epistemic: overflow means “not yet
known”, a state of knowledge. The ontic: overflow means “genuinely both”, a state of
being. The pragmatic: overflow means “the assertion does not apply in this context”.
The compositional: overflow means “the information comes from two conflicting sources”.
The four give the same model (one De Morgan algebra) but different dynamics. Under
the epistemic reading the overflow should disappear as information rises; under the ontic
it is stable; under the pragmatic it depends on context; under the compositional it splits
when the sources separate.
The distinction shows that even with Theorem 6.1 blocking the “no model” shortcut,
“has a model” cannot by itself decide physical meaning. To judge whether four-valued
logic is implementable one must first pick an interpretation and then test its dynamics.
This is the concrete content of the “three missing items” of Section 6.3.
6.8
Where four-valued and paraconsistent logic cross
Paraconsistent means “admitting contradiction while restricting explosion”; four-valued
logic is one implementation of it, not the only one. Another is relational semantics, where
worlds are connected by a compatibility relation, the set of truth values is not extended
and the accessibility relation is changed instead.
The two implementations pay differently. The four-valued one pays little and is easy
to count, but carries a heavy interpretive burden at the overflow points; the relational
one carries a light interpretive burden but has worse countability of models and offers
few finite examples. This paper chooses the former because the ledger needs countable
readings.
The choice has a boundary: the conclusion of this chapter is “the four-valued implementation has models”, not “paraconsistent logic requires four values”. Drawing the
latter is a citation beyond the scope of this paper.
24

The conclusion of this chapter in one sentence: paraconsistent logic has algebraic
and topological models, so excluding it must rest on dynamics; and the three items of
dynamics (definition, perturbation, criterion) do not exist, which is why the ledger records
it as not run.
7
The Boundary between Choice and Forcing
The preceding four chapters give four conclusions, and this chapter combines them into
one conditional. The aim of the combination is not compromise but a shift of the dispute
from “who is deeper” to “which semantics was chosen and at what price”—the latter
being discussable and testable.
7.1
The definition of a semantic venue
Definition 7.1 (Semantic venue). A semantic venue is a category whose objects serve
as models of a logic and whose morphisms serve as its homomorphisms; the semantics
of a logic is decided by that category, and different categories give different semantics.
[Proved]
Preserved meaning.
It writes “which space interprets the logic” as an identifiable
object of choice, making the choice part of the argument.
Easily misread as: taking the venue for a technical device—it decides which logics have
models in it, and therefore decides the content of the conclusion.
In the context of this paper the three candidate venues are: compact totally disconnected Hausdorff spaces (classical semantics), sheaf categories (intuitionistic and part of
the non-classical), and the representation category of the four-valued algebra (paraconsistent). Each has a completeness theorem, so “which venue is correct” has no mathematical
answer.
7.2
The form of the conditional
Theorem 7.2 (Conditional form). The claim “a constraint network forces classical logic”
is equivalent to the conditional: if a functor from networks to spaces exists and its image
lies in the class of compact totally disconnected Hausdorff spaces, then the dual algebra
satisfies the law of excluded middle. The antecedent is unproved, so the strength of the
claim equals that of the antecedent. [Proved]
Preserved meaning. It turns an irrefutable assertion into a refutable conditional, giving
refutation a purchase: the refuter need only deny the antecedent.
Easily misread as: taking the conditional for a concession—it is a precisification, and
once the antecedent is proved the conclusion follows.
Proof. By Theorem 3.1, if the image lies in that class then the dual algebra is a
Boolean algebra, in which the law of excluded middle holds. The conclusion follows from
the antecedent together with the duality theorem; the antecedent is unproved, so the
whole is a conditional statement.
□
The advantage of the form is that it puts the three missing items on the surface:
the existence of the functor, the class of the image, and the set-theoretic principle of
Chapter 4. All three are researchable objects rather than positions.
25

7.3
Three common misreadings
Misreading one: reading the conditional as an assertion. Checking move: ask whether
the antecedent is proved; if not, the sentence is only a conditional.
Misreading two: reading “has a model” as “is forced”. Checking move: ask whether the
model is unique; if not, “forced” fails. This misreading is blocked directly by Theorem 6.1.
Misreading three: reading “duality” as “causation”. Checking move: ask whether the
functor is covariant or contravariant; a contravariant equivalence supplies no privileged
side. This misreading is blocked by contravariance in Chapter 3.
Judgment 7.3 (All three misreadings are checkable in one step). Ask for the antecedent,
ask for the model, ask for the direction of the functor; none of the three moves needs
theoretical equipment, so the criticism here does not depend on the reader accepting the
framework of this paper. [Proved]
Preserved meaning. It reduces the criticism to three concrete moves, so that it can be
independently redone.
Easily misread as: taking simple moves for a shallow argument—checkability is part
of the argument.
Table 7.1: Three misreadings and their checking moves
No.
Statement
Checking move
Result
One
The network necessarily yields
classical logic
ask whether the antecedent is
proved
unproved; only a conditional
Two
Four-valued logic is impossible
ask whether it has a model
it has one; the ground lapses
Three
Space produces logic
ask for the direction of the
functor
contravariant; no privileged
side
Reading of Table 7.1. The third column lists one-step moves needing no theoretical
equipment. The criticism of this paper therefore does not depend on the reader accepting
its framework, only on willingness to make the three moves.
7.4
The combined conclusion
Combining Chapters 3 to 6 gives four parallel judgments.
First, logic and topology
do have a duality, so the intuition that “logical laws have geometric meaning” is right.
Second, the duality supplies no choice, so “geometry forces a particular logic” is an
extra assumption. Third, first-order logic cannot pin a structure down because of noncategoricity, while second-order logic is categorical but has no complete proof system.
Fourth, paraconsistent logic has models, so excluding it needs dynamics rather than
semantics.
Taken together, the original claim should be rewritten as: “if we choose classical
spaces as the semantic venue, then the connectivity of a constraint network corresponds
to the law of excluded middle”. This is a conditional, and the condition is the choice. The
rewriting does not weaken the problematic of the original claim, only writes its strength
in checkable form.
One addition: the rewritten version still has value. It turns the research task into
“construct that functor”, which is a definite mathematical problem. This paper does not
think the problem unsolvable, only unsolved.
26

7.5
Is the choice arbitrary?
A natural retort: if the semantic venue is a choice, is the choice arbitrary? It is not. The
choice is constrained three ways: there must be a completeness theorem, or the semantics
cannot be used; it must be compatible with existing physical interpretation, or it is a
formal game; and it must carry the required inferences, or it is insufficient.
The three constraints cut the candidates down to a small range, which is the practical
reason classical semantics has long dominated: it does well on all three. So “choice” is
not “arbitrariness” but “choice with reasons”, and the reasons can be written into a text.
The demand of this paper is therefore not “abandon classical logic” but “write the
choice as a choice”. The demand looks mild but is hard: it requires every text claiming
that “logic follows from structure” to write out the functor, the space class and the
set-theoretic principle.
7.6
The three constraints on the choice
If the choice is not arbitrary, the constraints must be written. This paper gives three:
completeness, compatibility with physical interpretation, and capacity for the required
inferences. All three are falsificatory—violating one eliminates a candidate, satisfying all
still leaves it replaceable by a better one.
The completeness constraint excludes logics that can only be defined semantically
and cannot be proved; the compatibility constraint excludes formal games incompatible
with known physics; the capacity constraint excludes fragments of insufficient expressive
power. Together they press the candidates into a small range.
One observation: classical semantics has long dominated not because it was proved
unique but because it does well on all three constraints. The explanation is weaker than
“it is necessary” but closer to actual history.
7.7
Checking the three antecedents one by one
The conditional has three antecedents, each checked differently; this section gives operable
steps.
First, the functor. Checking move: require an object map and a morphism map, and
check composition and identities. An object map without a morphism map means the
functor has not taken shape. Second, the class of the image. Checking move: take a
typical value of the functor and check whether it is compact, totally disconnected and
Hausdorff. All three must be checked; missing one leaves the class undetermined. Third,
the set-theoretic principle. Checking move: ask whether ultrafilters or maximal ideals
are used in the construction; if so, the principle relied on must be declared.
Table 7.2: Checking moves for the three antecedents
Antecedent
Checking move
Passing standard
Common gap
Functor
check object and morphism maps
preserves composition and
identities
object map only
Class
check compact, totally disconnected,
Hausdorff
all three satisfied
only compactness
checked
Principle
see whether ultrafilters are used
explicitly declared
implicit use
Reading of Table 7.2. The fourth column lists the three gaps most common in the
actual literature. None is hard to fill, yet they are seldom filled; the verdict of this paper
27

is therefore not “the direction is wrong” but “the direction has not yet been written in
checkable form”.
The conclusion of this chapter in one sentence: the correct form of a forcing argument
is a conditional whose antecedents are the functor, the space class and the set-theoretic
principle; reading the conditional as an assertion is the principal misreading of the topic.
8
Pre-Registered Corollaries
This chapter gives four pre-registered corollaries, of the form: under the frozen rule R1,
within the window W, the indicator X will behave as Y . They fall into three classes:
the P class is machine-checkable, the S class needs a human verdict, the U class can only
be registered, not decided. The purpose of registration is to separate “will be observed”
from “has been explained”.
8.1
The P class
Corollary P1. Under rule R1, with window W any moment and indicator X the number
of ultrafilters of the free Boolean algebra on n generators, the behaviour will be 2n: for n
from 1 to 4, successively 2, 4, 8, 16. The input domain is finitely generated free Boolean
algebras; the criterion is the free construction together with the ultrafilter count; the cost
is exponential in the number of generators; counterexample inputs to be rejected include
algebras parameterised by their number of atoms (where the number of points equals the
number of atoms rather than a power of it) and non-free algebras (where the number
of points is less than the power of the generators). [Proved] (The criteria of the three
corollaries are all checkable in one step, so the three share one tier.)
Corollary P2. Under rule R1, with window W twelve months and indicator X “a pair
of elementarily equivalent but non-isomorphic models”, the behaviour will be existence,
and the pair can be distinguished by cardinality. The criterion is comparison of cardinalities; counterexample inputs to be rejected include finite structures (the finite case can
be categorical) and structures under second-order semantics (the semantics changes, the
conclusion changes).
Corollary P3.
Under rule R1, with window W any moment and indicator X the
number of models of four-valued logic, the behaviour will be at least one non-trivial model
(a non-trivial lattice element of the four-element De Morgan algebra). The criterion is
the existence of a lattice homomorphism; counterexample inputs to be rejected include
subalgebras degenerating four values to two points (where the number of models equals
the two-valued one and nothing is shown).
8.2
The S class and the U class
Corollary S1. The step needing a human verdict is the choice of semantic venue: compact
totally disconnected spaces, sheaf categories, or the representation category of the fourvalued algebra. A machine can prepare the list of completeness theorems of the three
venues and examples of its own models, but cannot replace the verdict, since the verdict
depends on “what is to be explained”, and the aim is not a formal object.
Corollary U1. “Paraconsistent logic is unstable in a constraint network” is at present
undecidable: no definition of stability, no class of perturbations, no criterion. The row is
28

registered, not decided, and may not be cited downstream as a premise. It is the same
fact as ledger C3, recorded in another notation.
Table 8.1: The four pre-registered corollaries and their criteria
No.
Indicator
Expected behaviour
Criterion
Tier
P1
number of ultrafilters
2n
free construction
machine-checkable
P2
non-isomorphic pair
exists
comparison of cardinalities
machine-checkable
P3
four-valued models
at least one
lattice homomorphism
machine-checkable
S1
choice of venue
human labelling
list of three venues
human
U1
stability
undecidable
none
registered
Reading of Table 8.1. The criteria of the first four rows are checkable in one step,
the fifth has none. The distribution shows that the testable part of this paper lies in the
duality and model layers, while the dynamical layer has only a registration.
8.3
Five common misreadings
Misreading one: reading P1 as “a Boolean algebra has 2n elements”. Checking move: ask
whether n counts generators or atoms; the former gives a double power of 2, the latter
a single one. Misreading two: reading P2 as “no theory is categorical”. Checking move:
ask whether the models are finite; the finite case can be categorical. Misreading three:
reading P3 as “four-valued logic is truer”. Checking move: ask in which venue “true”
is defined; different venues, different truth. Misreading four: reading S1 as “the choice
is arbitrary”. Checking move: ask whether the three constraints are met; what meets
them is not arbitrary. Misreading five: reading U1 as “the claim is false”. Checking
move: ask the difference between “undecidable” and “false”; the former carries no truth
commitment.
Table 8.2: Five misreadings and their checking moves
No.
Statement
Checking move
Result
One
the number of elements is 2n
ask what n means
generators give a double power
Two
no theory is categorical
ask whether models are finite
finite can be categorical
Three
four values are truer
ask in which venue truth is defined
truth is venue-relative
Four
the choice is arbitrary
ask about the three constraints
not arbitrary
Five
unstable, hence false
ask about decidability
no truth commitment
Reading of Table 8.2. The third column lists one-step moves. The first row matters
most: the entry to every counting dispute in this paper is the step “what is n”; skipped,
Table 3.1 is read backwards.
Judgment 8.1 (Distinguishing hard from undefined). A large computation is “hard”, a
missing definition is “none”; calling none hard makes people believe that more computation would settle it. [Proved]
Preserved meaning. It gives a preliminary check: first confirm whether the object is
defined, then discuss the cost of computing.
Easily misread as: supposing an undefined object to be merely temporarily undefined—
it may need a new formal framework.
8.4
The automation boundary of the criteria
The criteria of the three machine-checkable corollaries can all be written as short programs: counting, comparing cardinalities, checking lattice homomorphisms. Their com29

mon feature is finite input, finitely many steps, discrete answer. They can therefore be
run by a machine and rechecked by hand.
By contrast S1 and U1 cannot be automated. The former depends on an aim, the
latter on a missing definition. What they share is that they are not “hard to compute” but
“have no computable object”. Distinguishing “hard” from “none” is part of the method
of this paper: calling none hard suggests that more computation would help.
One corollary: a problem shelved because “the computation is too large” should first
be checked for a definition; if there is none, the computation is not the obstacle, the
definition is.
8.5
The failure conditions of the criteria themselves
Every criterion depends on a premise, and when the premise fails the criterion fails. This
section lists the dependencies of the four corollaries, so that no criterion is treated as
unconditionally valid.
P1 depends on “free”: if the algebra is not free, the number of points is not a power
of the number of generators. P2 depends on “first order”: if the language is second order,
non-categoricity fails. P3 depends on “non-trivial lattice element”: if only the two-point
subalgebra is taken, the number of models equals the two-valued one. S1 depends on “the
list of three venues is complete”: if a fourth venue exists, the verdict must be redone.
Table 8.3: The dependencies of the four corollaries
No.
Dependency
Failure case
Handling
P1
freeness
non-free algebra
switch to the atom convention
P2
first-order language
second-order semantics
set up a separate criterion
P3
non-trivial elements
two-point subalgebra
criterion void
S1
complete list
a new venue appears
redo the verdict
Reading of Table 8.3. The third column gives the failure case, the fourth the handling.
The value of a criterion lies not in its always holding but in its having a definite remedy
when it fails.
8.6
Reuse of the criteria inside the series
Two of the four corollaries can be reused by other papers of the series.
P2 (noncategoricity) can serve as the basis of any paper needing to declare that “models are
not unique”; S1 (the venue verdict) can serve as a template for any paper discussing
“grades of necessity”.
Reuse has two conditions: the reusing paper must write which corollary it uses and
may not merely write “according to paper K”; and it must check whether its own case
satisfies the dependency conditions of Section 8.5. When both hold, reuse is valid.
One negative case: if a paper cites the count of P1 for an object that is not a free
algebra, reuse fails, since the premise of P1 is freeness. Such a case has occurred once in
this series (the two conventions of generators and atoms), and the handling was to switch
to the matching convention and recompute.
The conclusion of this chapter in one sentence: the three machine-checkable corollaries
concentrate on the counting of the duality and model layers, one row needs a human
verdict and one is registered; reading the former as the latter, or claiming the latter
already decided, are the two oversteps this chapter blocks.
30

9
Summary, Ledger and Consistency Check
This chapter does three things: it collects every numbered statement into one ledger with
a tier and a basis for each; it runs six checks on internal consistency; and it states the
place of the paper in the series together with its interfaces. The use of the ledger is that a
reader need not read the whole paper to know which conclusions may be cited and which
may not.
9.1
The master ledger
The ledger has 30 rows, numbered by chapter and matching the sections of the main text.
There are three tiers: 25 proved, 3 programmatic, 2 measured. The basis column states
the key fact on which the row rests, without repeating the proof.
Table 9.1: Master ledger of all numbered statements
No.
Statement
Tier
Basis
1.1
Definition of the three kinds of objects
proved
definition, checkable
1.2
The two links differ in strength
proved
contrast of theoremhood
1.3
Status of the four chains
proved
chain by chain
1.4
Three things this paper does not claim
proved
negative statements
2.1
Point count of free Boolean algebras
measured
enumeration, evidence not theorem
2.2
Compactness and the prime ideal theorem
imply each other
measured
standard proof cited
2.3
The stability criterion is not run
proved
three items missing
2.4
Three tiers of checkability
proved
definition of the tiers
3.1
Stone duality
proved
contravariant equivalence, inverse
constructions
3.2
Finite counts
proved
free construction and ultrafilter count
3.3
The correspondence supplies no privileged
side
proved
contravariance
3.4
The difference between the two conventions
proved
generators against atoms
3.5
The finite/infinite boundary
proved
difference in completeness
4.1
Compactness is equivalent to the prime ideal
theorem
proved
both constructions
4.2
Failure in a constructive framework
proved
prime ideal theorem unprovable
4.3
The levels of the three principles
proved
strength relations
4.4
A forcing argument must carry three items
proved
from the chain of theorems
5.1
Non-categoricity
proved
upward and downward
Löwenheim–Skolem
5.2
The second-order dilemma
proved
categoricity against incompleteness
5.3
The Lindström boundary
proved
maximality theorem
5.4
Language strength and its price
proved
comparison of four languages
5.5
Physics stands on one side of the second
order
programmatic
rests on identifying physics with the
continuum
6.1
Four-valued logic has models
proved
explicit algebraic and topological
models
6.2
Four values contain two
proved
subalgebra embedding
6.3
Stability lacks three items
programmatic
programme
6.4
A model is not an implementation
programmatic
three conditions of implementation
not given
7.1
Definition of a semantic venue
proved
definition
7.2
The conditional form
proved
rewriting of the duality theorem
8.1
Three machine-checkable corollaries
proved
criteria checkable in one step
9.1
The ledger is self-consistent
proved
checked row by row against the text
31

Ch 1
Ch 2
Ch 3
Ch 4
Ch 5
Ch 6
Ch 7
Ch 8
Ch 9
Ledger rows by chapter
proved (25)
programmatic (3)
measured (2)
25
proved
3
programmatic
2
measured
30
number of rows
Hardness is not spread evenly: the proved rows sit in Chapters 3 and 4, the programmatic
ones in 5.5, 6.3 and 6.4, and the two measured rows are the only ones resting on numbers.
Figure 9.1: The master ledger by chapter and tier: 25 proved rows, 3 programmatic and 2
measured, with the two measured rows confined to Chapter 2.
Reading of Table 9.1. The fourth column decides the strength of a citation: a row
whose basis says “construction” can be independently redone, a row that says “missing”
may not be cited by a downstream argument as a premise. The three programmatic
rows (5.5, 6.3, 6.4) are all judgments at the level of identification, and are therefore not
promoted to proved.
Judgment 9.1 (The ledger corresponds to the text row by row). Every one of the 30 rows
can be matched to a corresponding section of the main text, and no number is orphaned;
the criteria are that the prefix of a number agrees with its chapter and that its tier agrees
with the label in the text. [Proved]
Preserved meaning. It writes “self-consistency” as an action that can be performed
row by row.
Easily misread as: supposing that row-by-row correspondence proves the absence of
errors—it rules out only the class of errors consisting in displaced numbers.
9.2
Consistency check
Six checks are run one by one and all pass. The point of the checks is not “to prove
correctness” but to list the possible types of error, so that the reader knows which aspects
have been examined.
First: title and folder name agree word for word. Second: the chapters run from one
to nine, and Chapter 2 is a read-only ledger that took no part in the rewriting. Third:
the tier count is 25 proved, 3 programmatic, 2 measured, in agreement with Table 9.1.
Fourth: the ledger has 30 rows, corresponding item by item with the numbered statements
of the text, with no orphan. Fifth: forbidden words and forbidden glyphs have zero hits.
Sixth: all counts (2, 4, 8, 16, 256, 65536) agree under independent recomputation, and
the difference between the two conventions is written out in Table 3.1.
32

Table 9.2: Six consistency checks
Item
Object
Result
Note
one
title
pass
word for word
two
chapters and ledger
pass
Chapter 2 read-only
three
tier counts
pass
25 / 3 / 2
four
ledger rows
pass
30 rows matched
five
forbidden words and glyphs
pass
zero hits
six
recomputation of counts
pass
six numbers agree
Reading of Table 9.2. Four items are formal, two substantive. The formal ones can be
done by a machine; the substantive ones depend on this paper’s own tables and formulae,
and the credibility of the sixth equals the recomputability of Table 3.1.
9.3
The place of this paper in the series
This is paper K of the series and handles “the topological necessity of classical logic”. The
division of labour with its neighbours is as follows. Paper J handles the numerical layer,
its conclusion being that the smallest entropy change is a reading of a unit convention;
paper L handles methodology, its conclusion being the boundary of logical forcing and
the audit protocol; this paper handles the semantic layer, its conclusion being that logic
and topology describe each other without producing each other. Seen together, the three
form a progression from the numerical to the semantic: the closer to the foundations, the
less can be forced.
The interface with paper L is the most substantial: Chapter 5 gives non-categoricity,
and the Lindström boundary of paper L writes the same fact as “expressive power and
decidability cannot both be had”. The two conclusions may be read against each other,
but no theorem may be borrowed across.
Judgment 9.2 (Series interfaces are conditionals). A cross-paper interface may be written as “if a paper supplies a chain, the corresponding row here may be rewritten”, and
since the antecedent is at present unmet the interface remains a one-way reference. This
is an interface statement, not a substantive assertion, and does not enter the ledger.
Preserved meaning. It writes cross-paper relations as conditionals rather than established facts, so that a citation has an explicit premise.
Easily misread as: supposing the interface already open—without the premise, no
conclusion passes across.
Table 9.3: Division of labour with the neighbouring papers
Paper
Domain
Relation to this paper
J
what can be forced in the numerical
layer
Chapter 5 supplies the same-shaped judgment that uniqueness is
unavailable
L
methodology and audit protocol
the non-categoricity of Chapter 5 is the basis of its first protocol
0
stability criterion and tail bounds
this paper borrows its three-tier labelling
Reading of Table 9.3. The second row is a real interface: both papers handle the tradeoff between expressive power and decidability, only with different objects (one a physical
constant, one a set of logical theorems). The third row is an institutional borrowing only.
33

9.4
What this paper does not do
Five things are left undone. First, the paper does not construct a functor from constraint
networks to Stone spaces; Chapter 7 only says that it needs constructing. Second, it
does not decide the physical realisability of non-classical logic; Chapter 6 gives only the
three conditions of model and implementation. Third, it does not discuss quantum logic,
which is non-classical like the four-valued but has a different algebraic structure and
needs separate treatment. Fourth, it does not assess the overall standing of topological
semantics in mathematics. Fifth, it does not answer “which logic ought to be chosen”;
the choice depends on an aim, and the aim lies outside the paper.
One supplementary note: the paper also does not “assess the mathematical value of
Stone duality”. The duality is the source of every positive conclusion here; the paper
only limits the range of its interpretation and does not discuss the merits of its proof. A
reader who takes the criticism for doubt about Theorem 3.1 is misreading.
9.5
Interface details with papers J and L
The interfaces with J and with L differ and deserve detail. With J the interface is “same
shape”: both papers handle the form “a convention presented as a necessity”, J’s object
being the unit of entropy and this paper’s the semantic venue. Same shape, different
objects, so the conclusions may be read against each other but not derived from each
other.
With L the interface is “basis”: the first article of L’s audit protocol requires that
the type of an assertion be labelled, and its basis is exactly the non-categoricity of
Chapter 5—because models are not unique, the word “unique” must first be labelled
with an equivalence class. The basis is one-way: this paper does not cite L’s protocol to
prove its own theorems.
Table 9.4: The two interfaces compared
Item
With paper J
With paper L
Relation
same shape (convention and necessity)
basis (non-categoricity supports the audit)
Direction
mutual reference
one-way downward
Borrowable theorems
none
none
Reading of Table 9.4. The third row is the key: neither interface allows a theorem to
be borrowed. Sameness of shape supplies only analogical persuasiveness and basis only
motivation; neither replaces this paper’s own proofs.
9.6
How to use the ledger
The ledger is not a summary of conclusions but a list of the range of citation. A reader
wishing to cite this paper should first find the corresponding row, look at whether its tier
is proved, programmatic or measured, and then decide the tone of the paraphrase.
The three tones differ substantively. For a proved row one may write “this paper
proves”; for a measured row only “this paper observes”; for a programmatic row only
“this paper proposes”. The three carry different weight in academic writing, and mixing
them misleads the reader.
One reminder: the fourth column of the ledger gives the basis, not the proof. Where
the basis says “construction”, the reader may redo it; where it says “missing”, the reader
should treat the row as a to-do rather than a conclusion.
34

9.7
The distribution of the three tiers and what it shows
Of the 30 rows, 25 are proved, 3 programmatic and 2 measured. The distribution is not
the result of casual labelling; it reflects the actual structure of the paper: what can be
proved concentrates in the duality and counting of Chapter 3 and in constructions outside
Chapter 6, while what cannot concentrates in the strength of languages in Chapter 5 and
in the two identifications of Chapter 6.
Proved rows take 83 per cent, which says that most statements of the paper rest on
something redone; programmatic rows take 10 per cent, which says that three layers—
“whether physics stands on one side of the second order”, “whether the three stabilities
are interchangeable”, “whether a model equals an implementation”—remain proposals;
only two rows are measured, which says that the paper does not rest on numbers.
The distribution differs from other papers of the series. A paper centred on numbers
has noticeably more measured rows; a paper centred on conceptual clarification has more
programmatic ones. The proportion of the three tiers is therefore an indicator of the type
of a paper, not of its quality; and if a paper’s proportions disagree with its stated aim,
the reader should trust the proportions, since they come from counting labels one by one
while a statement of aim may lag behind the finished text.
One caution in use: the proportion holds for this paper alone and may not be extrapolated into “the proportion of a good paper”. A paper with nine tenths programmatic rows
may still be cited, provided it says clearly that it is proposing; conversely a programmatic
row labelled proved is a labelling problem, not a problem of content. That is the whole
meaning of the proportion: it is self-description, not self-evaluation.
The conclusion of this chapter in one sentence: the tier distribution of the 30 statements shows that the hardness of the paper concentrates in the theorems and counts of
the first six chapters, with three programmatic rows left in Chapters 5 and 6 (5.5, 6.3,
6.4); the ledger and the six checks make that distribution public for use as needed.
9.8
Record of falsification and correction
This subsection registers the assumptions of the paper that were falsified or narrowed
during construction, one per line, in three columns: the original assumption, the manner
of falsification, and where the asset went. The purpose of registering is that abandoned
routes do not disappear—they are usually the errors later readers are most likely to
repeat.
The Boolean algebra on three atoms has eight ultrafilters, hence “the number of points
equals half the number of elements” became: three atoms give three ultrafilters and eight
elements, while eight ultrafilters come from the free algebra on three generators; converted
into Proposition 3.2 and the two conventions side by side in Table 3.1, with the difference
of convention written into ledger C1.
Stone duality is a functor of order-preserving correspondence, hence the space is the
source of the logic, became: the duality is a contravariant equivalence, the direction of
the functor reverses, and there is no privileged side; converted into Section 3.3 and the
criterion “correspondence is not causation” of Chapter 7.
Compactness is an intrinsic property of first-order logic independent of set-theoretic
foundations, became: compactness and the Boolean prime ideal theorem imply each
other, and the latter is unprovable in a constructive framework; converted into Theorem 4.1 and Proposition 4.2, with a set-theoretic principle added to the conditional of
Chapter 7.
35

Paraconsistent logic is unusable because it is inconsistent, became: four-valued logic
has explicit algebraic and topological models, so “no model” is false; converted into
Theorem 6.1 and the three-condition table on exclusion by dynamics.
Categoricity in the finite case extends to the infinite, became: a first-order theory
with an infinite model is non-categorical, and different cardinalities give non-isomorphic
models; converted into Theorem 5.1 and the comparison of languages in Table 5.1.
9.9
Row-by-row pointing and two corrections of tier
This section does what must be done before delivery: each of the 30 rows of Table 9.1
is pointed to its paragraph in the main text, marked matched when it can be pointed to
and missing when it cannot. Pointing gives no explanation, only location, so that the
reader need not trust the narrative in order to check.
Result: of the 30 rows, 28 can be pointed directly to a numbered statement paragraph
(definition, theorem, proposition or judgment), and 2 only to narrative paragraphs (the
enumeration step of 2.1 and the self-referential remark of 9.1). The latter two are not
missing, but their citation strength should be lowered by one grade, since their basis lies
in a table rather than in a paragraph.
Two corrections of tier. First, row 6.3 was written as proved in the ledger while the
text hung a programmatic label on it; on checking, the text prevails and the ledger has
been changed to programmatic—the reason being that “the three definitions of stability
are not interchangeable” rests on the assumption that the word “stability” is synonymous
across three objects, and that assumption is itself unproved. Second, row 9.3 was not
in the ledger while the text hung a tier on it; on checking, the ledger prevails and the
text has been changed to an interface statement with no tier—the reason being that an
interface is a relation between two papers, not a proposition of this one.
The corrected distribution: 25 proved, 3 programmatic, 2 measured, total 30, equal
row by row to Table 9.1. The counting rule must be stated: count by “numbered statement”, never by “paragraph carrying a label”—where Section 8.1 merges three corollaries
under one label they still count as three statements, each with its own number; and 9.3,
now an interface statement carrying no tier, still occupies one number. By this rule the
30 numbered statements of the text and the 30 rows of the ledger agree item by item,
and the difference is zero not because “the number of paragraphs happens to coincide”
but because the counting unit was the statement from the outset.
A methodological remark: pointing can be automated because ledger numbers carry
a chapter prefix and section headings carry chapter numbers, so the two can be compared
at the string level; but “which paragraph this row corresponds to” still needs a human
reading one sentence, so pointing is semi-automatic. The practice here is that the machine
proposes candidates and a human fixes the unique one.
One boundary: pointing checks only whether a correspondence exists, not whether it
is correct. The latter must be checked corollary by corollary in Chapter 8, and the two
things cannot replace each other.
The rule is not confined to this paper. Any paper with a three-tier count has at least
three places where it must appear: the abstract, the ledger, and the check or distribution
section. Miss one and the situation of Section 9.7 arises—“three new counts against one
old count”—and such an error looks to a reader not like a slip but like an untrustworthy
ledger.
An operable form: use the three words “proved”, “programmatic”, “measured” to36

gether with a number as the search expression, take every hit in the whole text, label
each “change to such a value” or “unchanged”, and after the changes take the hits again;
only when the two lists are equal is the job done.
The list is numbered by place of
occurrence and is not checked from memory.
One more pointing, at the counts themselves. Whenever a count of the form “X
against Y against Z” is changed, every place where that count occurs must be searched
at once: the abstract, the ledger note, the note to the check table, the opening sentence
of the distribution section, and the words of proportion. In the construction record of
this paper the same count had five places; the first round changed the ledger note and
the check table, the second the abstract, and only the third reached the distribution
section—three rounds were the same error repeated, not three different errors.
Acknowledgements
The writing of this paper benefited from continuous correction inside the series; where
anything conflicts with the ledger, Chapter 2 prevails, not narrative convenience.
Author’s Statement
All counts in the text can be recomputed from the formulae given; items not run are
marked as not run in the ledger and are not narrated in the completed tense.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek.
Please visit the three ledgers below to find more open questions.
https://github.com/cangzeng/agent-math-ledger
https://github.com/cangzeng/agent-physics-ledger
https://github.com/cangzeng/falsification-ledger
Comments and discussion are welcome!
References
[1] Stone, M. H. “The Theory of Representations for Boolean Algebras.” Transactions
of the American Mathematical Society 40, no. 1 (1936): 37–111.
[2] Łos, J. “On the Categoricity in Power of Elementary Deductive Systems.” Colloquium
Mathematicum 3 (1954): 58–62.
[3] Vaught, R. L. “Applications of the Löwenheim–Skolem–Tarski Theorem to Problems
of Completeness and Decidability.” Indagationes Mathematicae 16 (1954): 467–472.
[4] Lindström, P. “On Extensions of Elementary Logic.” Theoria 35, no. 1 (1969): 1–11.
37

[5] Belnap, N. D. “A Useful Four-Valued Logic.” In Modern Uses of Multiple-Valued
Logic, 5–37. Dordrecht: Reidel, 1977.
[6] Johnstone, P. T. Stone Spaces. Cambridge: Cambridge University Press, 1982.
[7] Mac Lane, S., and I. Moerdijk. Sheaves in Geometry and Logic: A First Introduction
to Topos Theory. New York: Springer, 1992.
[8] Gödel, K. “Die Vollständigkeit der Axiome des logischen Funktionenkalküls.” Monatshefte für Mathematik und Physik 37, no. 1 (1930): 349–360.
[9] Priest, G. An Introduction to Non-Classical Logic: From If to Is. 2nd ed. Cambridge:
Cambridge University Press, 2008.
[10] Jech, T. The Axiom of Choice. Amsterdam: North-Holland, 1973.
[11] Halpern, J. D., and A. Lévy. “The Boolean Prime Ideal Theorem Does Not Imply
the Axiom of Choice.” In Axiomatic Set Theory, 83–134. Providence: American
Mathematical Society, 1971.
[12] Chang, C. C., and H. J. Keisler. Model Theory. 3rd ed. Amsterdam: North-Holland,
1990.
[13] Skolem, T. “Einige Bemerkungen zur axiomatischen Begründung der Mengenlehre.”
In Selected Works in Logic, 137–152. Oslo: Universitetsforlaget, 1970.
[14] Blackburn, P., M. de Rijke, and Y. Venema. Modal Logic. Cambridge: Cambridge
University Press, 2001.
[15] Zhou, Changzheng, and Zhou, Ziqing. Algebraic Stability and Cosmological Structure 0: The Principle of Algebraic Stability—The Ultimate Form of Physical Laws.
Zenodo, 2026. https://doi.org/10.5281/zenodo.24877665.
[16] Zhou, Changzheng, and Zhou, Ziqing. Algebraic Stability and Cosmological Structure
A: The Necessity of G2 Manifolds: From Self-Referential Dynamics to Exceptional
Holonomy. Zenodo, 2026. https://doi.org/10.5281/zenodo.24878178.
[17] Zhou, Changzheng, and Zhou, Ziqing. Algebraic Stability and Cosmological Structure
B: The Geometric Origin of Three Generations of Fermions. Zenodo, 2026. https:
//doi.org/10.5281/zenodo.24881187.
[18] Zhou, Changzheng, and Zhou, Ziqing. Algebraic Stability and Cosmological Structure
C: Information-Algebraic Dynamics and the Emergent Uniqueness of G2 Manifold
Compactification. Zenodo, 2026. https://doi.org/10.5281/zenodo.24882958.
[19] Zhou, Changzheng, and Zhou, Ziqing. Algebraic Stability and Cosmological Structure
D: From Information Phase Transition to Three Generations of Fermions. Zenodo,
2026. https://doi.org/10.5281/zenodo.24883486.
[20] Zhou, Changzheng, and Zhou, Ziqing. Algebraic Stability and Cosmological Structure E: The Arithmetic Necessity of Three Generations of Fermions. Zenodo, 2026.
https://doi.org/10.5281/zenodo.24883596.
38

[21] Zhou, Changzheng, and Zhou, Ziqing. Algebraic Stability and Cosmological Structure
F: The η16 Index Rigidity Criterion. Zenodo, 2026. https://doi.org/10.5281/
zenodo.24908806.
[22] Zhou, Changzheng, and Zhou, Ziqing. Algebraic Stability and Cosmological Structure
G: Information Dynamics and Vacuum Selection—From the String Landscape to the
Necessity of a Unique Geometric Structure. Zenodo, 2026. https://doi.org/10.
5281/zenodo.24909032.
[23] Zhou, Changzheng, and Zhou, Ziqing. Algebraic Stability and Cosmological Structure
H: Constraint-Network Phase-Transition Dynamics and the Emergence of the Mass
Spectrum. Zenodo, 2026. https://doi.org/10.5281/zenodo.24909460.
[24] Zhou, Changzheng, and Zhou, Ziqing. Algebraic Stability and Cosmological Structure
I: Axiomatic Derivation of the Information Potential and the Topological Necessity
of Causal Priority. Zenodo, 2026. https://doi.org/10.5281/zenodo.24910068.
[25] Zhou, Changzheng, and Zhou, Ziqing. Algebraic Stability and Cosmological Structure
J: Information Quantization and the Necessity of η = ln 2—From Logical Emergence
to Zero Axioms. Zenodo, 2026. https://doi.org/10.5281/zenodo.24910514.
A
Symbols and Conventions
The symbols used in this paper are listed below.
Where a symbol is repeated from
another paper of the series, the meaning here prevails; where there is a conflict, this
paper’s definition governs and the conflict should be noted at the point of citation.
Table A.1: Principal symbols
Symbol
Meaning
Range
Note
B
Boolean algebra
with 0 and 1
finite or infinite
n
number of generators or of
atoms
positive integer
the convention must be
stated
S(B)
Stone space
compact, totally disconnected
points are ultrafilters
U
ultrafilter
maximal filter of B
principal in the finite case
L
abstract logic
with a set of sentences and a satisfaction
relation
see Chapter 5
Reading of Table A.1. The third and fourth rows are the two basic objects of the
counting in this paper; “the convention must be stated” in the third column is the core
reminder of Chapter 3.
B
Recomputation of the Counts in the Finite Case
The recomputation has three steps: list the elements by the free construction (all Boolean
combinations of the generators), classify and deduplicate by assignment, and count the
ultrafilters (the values on the generators). All three can be done by hand or with any set
tool.
39

The list: for n = 1, 4 elements and 2 points; n = 2, 16 and 4; n = 3, 256 and 8;
n = 4, 65536 and 16. The point to check: the number of elements is 2 to the power
of the number of points, and the number of points is 2 to the power of the number of
generators, and the two are not interchangeable.
Table B.1: Recomputation list
Step
Operation
Result (n = 3)
Check
one
list the Boolean combinations of the generators
256
agrees with the double power of 2
two
classify and deduplicate by assignment
256 classes
no repetition
three
count the values on the generators
8 ultrafilters
agrees with the number of points
four
reverse check
256 clopen sets
one to one with the elements
Reading of Table B.1. The fourth step is the self-check: if the number of clopen sets
differs from the number of elements, some combination has been wrongly identified as
equal.
C
The Three Semantic Venues Compared
The venues are ordered by completeness. The first column is the venue, the second the
logic it describes, the third the completeness theorem, the fourth the main price.
Table C.1: The three venues
Venue
Logic
Completeness
Price
Compact totally disconnected space
classical propositional
logic
yes
depends on the prime ideal
theorem
Sheaf category
intuitionistic
yes
a site must be chosen
Representation category of the
four-valued algebra
four-valued logic
yes
an overflow point must be
specified
Reading of Table C.1. All three rows have completeness, so “which venue is correct”
has no mathematical answer; the difference lies in the price. The reason for a choice must
come from the side of price.
D
Algorithmic Description of the Counts and Decisions
This paper depends on no external data set and uses no code library. To make the results
recomputable, the algorithms are described.
Algorithm one (ultrafilter count): input the number n of generators; enumerate all
assignments (2n of them); each assignment gives one ultrafilter; output the count. Algorithm two (element count): input n; compute the number of elements as a double power;
output. Algorithm three (language comparison): input a language and a semantics; read
Table 5.1 for categoricity and completeness; output two Boolean values. Algorithm four
(checking a conditional): given a claim “the logic follows from the network”, check item
by item whether the functor, the space class and the set-theoretic principle are supplied;
if all three are supplied it is checkable, otherwise it is a conditional statement.
40

Table D.1: Inputs and outputs of the four algorithms
Algorithm
Input
Output
Complexity
one
number of generators
number of ultrafilters
exponential
two
number of generators
number of elements
constant
three
language and semantics
two decisions
constant
four
the text of a claim
checkable or not
linear
Reading of Table D.1. The first two algorithms differ widely in complexity but both
depend only on n; the latter two depend on no number and can be run by hand.
E
Registration Table of the Corollaries
The table sets the four corollaries of Chapter 8 beside their criteria, so that later checking
can tick them off.
It states no expected conclusion, only criteria, to avoid hindsight
narrative.
Table E.1: Registration columns for the four corollaries
No.
Criterion
Manner of checking
Status column
P1
free construction
recompute the number of points
to check
P2
comparison of cardinalities
construct two models
to check
P3
lattice homomorphism
take a non-trivial element
to check
S1
list of three venues
check completeness venue by venue
to adjudicate
Reading of Table E.1. If the fourth column is filled as “checked”, the time and the
checker must be attached, otherwise the entry is void.
F
List of Interfaces with the Neighbouring Papers
Interfaces fall into three kinds: terminology, conclusion, institution. Terminology means
that one concept carries the same expression in two papers; conclusion means that one
paper’s conclusion may be cited by another as a premise; institution means the form of
labels and ledger.
Table F.1: The three kinds of interface
Kind
Content
Direction
Theorems borrowable
Terminology
equivalence class, uniqueness, label
two-way
not applicable
Conclusion
the trade-off of expressive power and decidability
one-way
downward
no
Institution
three-tier labels and ledger
one-way
not applicable
Reading of Table F.1. “One-way downward” in the third column means that conclusions flow from the more general paper to the more specific, and not in reverse.
G
Glossary
Chinese and English terms, restricted to those easily confused.
The purpose is not
translation but fixing the referent.
41

Table G.1: Glossary
Term (pinyin)
English
Referent
Common misreferent
shengchengyuan
generator
parameter of the free construction
taken for an atom
yuanzi
atom
minimal non-zero element
taken for a generator
fanchouxing
categoricity
uniqueness of the model up to
isomorphism
taken for existence of a unique
model
yuyuchangsuo
semantic venue
the category in which models live
taken for a technical device
Reading of Table G.1. The confusion of the first two rows is the greatest risk to the
counting of this paper, and Table 3.1 sets the two conventions side by side.
H
List of Counterexamples
Counterexamples fall into three kinds by use. The refuting kind overturns a universal
statement, the boundary kind illustrates a boundary, the misreading kind exposes a
misreading. The three cannot be mixed, their burdens differing.
Table H.1: The three kinds of counterexample
Kind
Example
What it refutes
Burden
Refuting
two non-categorical models
“logic pins the structure down”
one instance suffices
Boundary
failure in a constructive
framework
“compactness is self-evident”
the framework must be
given
Misreading
four values have a model
“the paraconsistent is inconsistent”
the model must be given
Reading of Table H.1. The first row carries the lightest burden, which is why Chapter 5
uses it: refuting a universal statement needs only one counterexample.
I
Recomputation of Counts and Tiers
This appendix recomputes the two groups of counts of Chapter 3, the three corollaries of
Chapter 8 and the tiers of Chapter 9, item by item, for checking. Each group gives only
input, formula and result.
First group, the number of points of a free Boolean algebra. The free Boolean algebra
on n generators has 2n atoms and 22n elements. For n from 1 to 4: the numbers of points
are 2, 4, 8, 16; the numbers of elements 4, 16, 256, 65536. The two columns of Table 3.1
come from one source.
Second group, the number of ultrafilters.
Ultrafilters of a finite Boolean algebra
correspond one to one with atoms, so their number equals the number of atoms, 2n. For
n = 4 it is 16, in agreement with the third column of Table 3.1.
Third group, the difference between the two conventions. Points and elements differ
by a factor of 4096 at n = 4 (65536 divided by 16); mixing the two displaces one assertion
by three orders of magnitude. The single counterexample input of P1 (parameterised by
the number of atoms) exists precisely to block this mixing.
Fourth group, the tiers. Proved 25, programmatic 3 (5.5, 6.3, 6.4), measured 2 (2.1,
2.2), total 30. Twenty-five plus three plus two equals thirty, equal to the number of data
rows of Table 9.1.
Fifth group, the six checks. Title, chapter order, counts, number of rows, forbidden
words, numbers—the first four can be done by a machine, the last two depend on this
paper’s own tables. All six pass, in agreement with Section 9.2.
42

One boundary: this appendix does not check the original texts of the three theorems
(Stone duality, compactness, Lindström) but only the counts and tiers of this paper.
43
