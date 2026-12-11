<!-- text track of attachments/Algebraic Stability and Cosmological Structure J - Information Quantization and the Necessity of eta = ln 2 --- From Logical Emergence to Zero Axioms.pdf
     sha256(pdf) = 92cad8be6c852c023e8d48fa27a015b8b89f1a68f0685abbf3cbc0da12c4307a
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume J of the Algebraic Stability series -->

Algebraic Stability and Cosmological Structure J:
Information Quantization and the Necessity of eta =
ln 2 — From Logical Emergence to Zero Axioms
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
Abstract
We examine a claim that is repeatedly treated as a hard conclusion: that information quantization forces a minimal entropy change η = ln 2, uniquely mandated
by information conservation and computability. The examination has two layers.
The first is that of units. The numerical value of entropy depends on the logarithm
base: the entropy of a fair coin is 0.693147 under natural logarithms, 1.000000 in
bits, and 0.630930 in ternary units; all three describe the same physical fact, and the
conversion factors between them are precisely ln 2 and log3 2. Hence “the minimal
entropy change equals ln 2” is equivalent to “take natural logarithms and normalise
the fair binary event to one” — a convention of units, not a derivable number. The
second layer is foundational. To claim that an axiom system itself follows from a
self-referential contradiction in absolute nothingness requires a formalised derivation relation. Gödel’s second incompleteness theorem and Tarski’s undefinability
theorem show that the consistency of a formal system cannot be proved within that
system and that its truth predicate cannot be defined within it; consequently “zero
axioms” is a rhetorical position, not a logical starting point. The paper establishes
three decidable theorems: the base-change formula yields a multiplicative transformation of entropy, so absolute entropy values are not base-invariant; statistical
mechanics permits only dimensionless ratios to be derived, so numerical assertions
lacking a unit convention are unfalsifiable; and unprovability internal to a formal
system leaves “deriving axioms from nothingness” without an executable derivation
sequence. Chapter 7 locates Landauer’s limit correctly: kT ln 2 is a lower bound,
not an equality, and writing it as “the minimal entropy change is exactly ln 2” conflates a bound with an identity. The conclusion is that ln 2 is a good choice of units,
not a profound physical constant; to write it as a necessity is to disguise a convention as a discovery. Chapter 2 is a read-only ledger under frozen rules, with two
records actually executed and accompanied by raw output and one marked as not
run. Chapter 9 gives the master ledger of 30 numbered statements: 23 proved (two
definitional clauses and twenty-one substantive assertions), four programmatic, and
three measured.
Keywords: entropy units; logarithm base; base-change formula; information quantization; Gödel’s theorem; Tarski’s theorem; zero axioms; Landauer’s limit; convention and necessity
1

1
Introduction
The question “why ln 2” has a trivial answer and a non-trivial answer. The trivial answer
is: because we take the natural logarithm and use the most basic binary uniform event
as the reference for the unit, so its entropy is numerically equal to ln 2. The non-trivial
answer is: if a different base were chosen and the other constants of the theory changed
accordingly, that would show the existence of a genuine structural constraint, of which
ln 2 is only the projection in one base. The task of this paper is to separate the two
answers and to show that the second cannot hold within the current framework.
The method of separation is direct: write entropy with an explicit base, exhibit the
three numerical values of the same physical fact in three systems of units, and then
point out that any claim of the form “it must equal ln 2” must first fix the base, while
the fixing of the base is itself a choice. The choice may be reasonable, useful, or even
enforced by convention, but a choice is not a derivation. A numerical value that can vary
with convention cannot simultaneously be called necessary.
The second part addresses the zero axioms. This claim cannot be dismissed lightly:
it attempts to ground physics in logical necessity, and this direction has serious precedents — from the logical empiricists’ characterization of analytic propositions to the
structuralists’ de-reification of mathematical objects, “no presuppositions” has repeatedly been treated as an ideal.
The attitude of this paper is: the direction deserves
respect, but writing it as completed requires a formalized derivability relation, and the
boundary of formalized derivation is marked by two theorems: any system strong enough
to express elementary arithmetic cannot prove its own consistency internally, and cannot
define its own truth predicate internally. Once this boundary is fixed, “deriving two axioms from nothingness” must specify the meta-language used, the inference rules used,
and the derivation sequence used; if any one of the three is missing, it is only a narrative.
The structure of this paper is as follows. Chapter 1 splits the problem into two layers
and gives the object table for the whole paper. Chapter 2 is a read-only document ledger
under the freeze rule. Chapter 3 proves unit dependence: the base-change formula gives
a multiplicative transformation of entropy, so the absolute entropy value is not a baseindependent quantity. Chapter 4 proves that only dimensionless ratios can be derived,
and on this basis gives a falsifiable reformulation. Chapter 5 treats the exact content
of the two theorems of Gödel and Tarski, and explains how they delimit the status of
the zero axioms. Chapter 6 splits the zero axioms into three readings, and rules one by
one on which is decidable and which is not. Chapter 7 treats Landauer’s limit, shows
that kT ln 2 is a lower bound rather than an equality, and gives numerical values at three
temperatures. Chapter 8 gives the preregistration corollaries. Chapter 9 gives the general
ledger and the consistency check.
The organizing principle of this paper is the same as that of the other papers in
the series: every numbered statement carries a tier label, with one line stating its preserved meaning and the direction in which it is easily misread. Theorems speak only of
mathematical objects; the interpretation of mathematical objects as physical quantities
is marked as an identification convention, and a falsification condition is supplied. This
division of labor is not formalism: what this paper treats is precisely the form “convention
stated as necessity,” and if the paper itself did not distinguish convention from theorem
in its own writing, it would repeat the very error it criticizes.
Three negative disclaimers are stated in advance, to avoid being taken as default
premises. First, this paper does not deny the central place of ln 2 in information theory:
2

Shannon entropy, channel capacity, and Landauer’s limit all use it as the unit; this is
a fact, and Chapter 7 gives the specific numerical values. Second, this paper does not
deny the seriousness of the motivation behind the zero axioms; it denies only that this
motivation has been completed. Third, this paper does not claim that “the unit of entropy
does not matter”; on the contrary, the choice of unit determines which statements are
falsifiable, and the falsifiable reformulation of Chapter 4 is obtained precisely by unit
analysis.
2
External Ledger and Machine-Check Records
This chapter is a ledger, not an argument. Its function is to freeze three executable checks
together with their raw output, so that later judgments have a documented basis. In the
overall workflow this chapter is read-only: no subsequent change enters this chapter; if
a claim conflicts with this chapter, this chapter prevails, and the conflict is recorded in
Chapter 9 (9).
2.1
Rules Book
Rules book number R1, frozen on 5 December 2026. Three rules: record only checks
actually run; those not run are marked not_run with the reason stated; failed results are
retained, assigned a separate number, and do not overwrite old rows. The purpose of the
rules is single: to make “computed” and “mentioned” textually non-confusable.
The meaning of frozen is: the numerical values in this chapter are not adjusted during
the writing of this paper to suit the argument. If a value does not match what later text
requires, the later text yields, not this chapter. This may look formal, but it in fact
determines the degree to which this paper can be checked—if the ledger can be adjusted
to fit conclusions, it is no longer a ledger.
2.2
Three Records
Record C1. The object of the check is the unit dependence of the entropy of a fair coin.
Inputs are the two-point uniform distribution and three bases: natural logarithm, base
two, and base three. Execution is term-by-term computation, by definition, of −P p log p.
Raw output: natural-logarithm system 0.693147; bit system 1.000000; ternary-unit system 0.630930. Verdict: the same distribution has different readings under the three unit
systems, so “the minimal entropy change is ln 2” is not a base-independent fact but a
base-dependent reading. This item is in the measured tier: it is evidence, not a theorem.
[Measured]
Record C2. The object of the check is the unit conversion relation. Input is one bit.
Raw output: equal to 0.693147 natural-logarithm units, equal to 0.630930 ternary units;
the reverse conversion factors have the ratio structure of 1.442695 and 1.098612. Verdict:
the conversion factors are exactly ln 2 and log3 2, consistent with C1, showing that the
three readings are related by a multiplicative transformation and involve no new physical
content. This item is in the measured tier: it is evidence, not a theorem. [Measured]
Record C3. The object of the check is the formalized statement “two axioms are
derived from the self-referential contradiction of absolute nothingness”. Status: not_run.
Reason: the statement supplies no formal language, inference rules, or derivation sequence, hence has no executable criterion; by rule one, it is not run and not acknowledged
3

as a completed derivation. The significance of this item is to mark a gap, not to judge
the idea false.
Table 2.1: Inputs, outputs, and verdicts of the three records
Number
Object
Raw output
Verdict
C1
Unit dependence of fair-coin
entropy
0.693147 / 1.000000 / 0.630930
Base-dependent, not
base-independent
C2
Conversion of one bit
0.693147 natural units / 0.630930
ternary units
Consistent with C1
C3
Formalized statement of zero
axioms
not_run
No criterion, not run
Reading of Table 2.1. The verdicts in the first two rows are “computed”; the verdict
in the third row is “cannot be computed”. This distribution is itself one of the conclusions
of this paper: executable checks cover only the unit level; the foundational level does not
even have the conditions for execution. Reading the third row as “already falsified” is
overreach; it has merely not been run.
2.3
Declaration
After the three records were frozen, they were not adjusted. The three bases of C1 were
fixed before running and were not added or removed according to the conclusion; the
conversion direction of C2 was fixed before running as from bit to natural units, and was
not reversed because the result looked better; the not_run of C3 was not_run at the
time of freezing and is not relabeled as run because later text needs it.
One note: this chapter does not record “claims common in the literature”; it records
only checks actually executed in this paper. The citation burden at the literature level is
borne by the main text of Chapters 3 to 7 (3–7) and does not appear in the ledger. This
division is to prevent the ledger from being used as a literature review. The zero-axiom
statement is marked not run by the same principle: it lacks three items—formal language,
inference rules, and derivation sequence—and has no executable criterion. [Proved] (the
missing components are checkable item by item.)
2.4
Three Tiers of Reviewability
Reviewability is not binary. This paper divides ledger entries into three tiers: reproducible
by computation, reproducible by reading, and not reviewable. The basis for the division
is what the reviewer must do, not the strength of the conclusion. [Proved] (the basis
for the division is the reviewer’s action; anyone can check it.)
Reproducible by computation means the reviewer can independently recompute with
the given inputs and formulas and obtain the same reading; C1 and C2 belong to this
tier, their inputs being finite distributions and bases, their formulas being base-change
relations, and recomputation requiring no additional convention. Reproducible by reading
means the reviewer must redo a judgment according to the same rules, but the judgment
itself contains a manual step; C3 belongs to this tier, because the judgment “whether a
formal language exists” depends on the reading of the statement. Not reviewable means
neither inputs nor rules; this paper does not include such entries.
4

Table 2.2: Three tiers of reviewability and applicable items
Tier
What the reviewer must do
Applicable
items
Stability
Reproducible by computation
Substitute into formulas and recompute
C1, C2
High
Reproducible by reading
Redo judgment according to rules
C3
Medium
Not reviewable
No inputs, no rules
None
Not included
Reading of Table 2.2. The distribution in the third column shows the coverage bias
of the ledger: what can be computed has been computed; there is only one item that
cannot be computed, and it is marked not run. This is not an omission but the actual
structure of the subject—the unit level is computable, the foundational level is not.
One consequence: the conclusions of Chapters 3 and 4 (3, 4) are supported by C1
and C2; the conclusions of Chapters 5 and 6 (5, 6) have only C3, a record that was not
run, so the latter two chapters are inherently weaker than the former two. If the reader
feels that the latter two chapters “are merely discursive”, that feeling is accurate, and
this paper does not conceal it.
2.5
Division of Labor between Ledger and Literature
The ledger and the literature bear different burdens; mixing them disables both. The
ledger records checks actually executed in this paper: inputs, outputs, and verdicts, all
three complete, and the reviewer can independently redo them. The literature bears the
question “where has this claim appeared”; its credibility depends on the accuracy of the
quotation and the traceability of the source.
Therefore this chapter includes no “claims common in the literature”, even if those
claims are criticized in the main text. The literature basis for criticism is placed in the
narrative of each chapter’s main text and does not enter the ledger. Conversely, the main
text does not repeat the raw output of the ledger; it cites only its number. The advantage
of this division is that the ledger can remain extremely short while citations can remain
extremely precise.
One limitation: the number of ledger entries is not equal to the strength of the
argument. The three records support the numerical parts of Chapters 3 and 7 (3, 7),
not the formal parts of Chapters 5 and 6 (5, 6). The strength of the latter two chapters
comes from the formulation of theorems and the checking of conditions; that content is
not in the ledger and should not be pretended to have been “computed”.
2.6
Reviewability Is Not Credibility
The three-tier division states “whether it can be redone”, not “whether it should be
believed after being redone”. The two are often confused: a reproducible-by-computation
record is treated as a credible conclusion, whereas it in fact guarantees only that the
readings agree.
The method of distinction is to ask: which assertion does this record support? C1
supports “the difference among the three readings”; it does not support the stronger assertion “therefore ln 2 is merely a convention”; the latter requires the theorem of Chapter
3 (3), not a recomputation. Similarly, the not-run status of C3 does not support “the
zero axioms are false”; it supports only “their completion has not been proved”.
A practical rule: when citing the ledger, write the record number together with the
assertion it supports; do not write only the record number. A citation that gives only the
5

record number leaves the reader unable to judge what it is being used to support, and
hence unable to check for overreach.
2.7
Convention for Handling Failure Records
The place where a ledger most easily degrades is not omission but recording only successes
and not failures. This section sets out the convention explicitly, because failure records
are often the most informative part of a ledger.
Convention one: failure does not overwrite; assign a separate number. If the output
of a computation does not match expectation, the old row is retained, and the new row
is numbered with a plus suffix, with a note stating the input difference between the
two. Convention two: a failure must state clearly which step failed—wrong input, wrong
formula, or unsatisfied condition. The three have different treatments. Convention three:
if the failure arises from a misunderstanding of the rules, then the rules themselves must
be supplemented in the rules book, not in the record.
The actual situation of this paper illustrates these three: the not-run status of C3 is
not a failure but a lack of conditions; it is listed as a separate row rather than merged
into C1 and C2, which is precisely an application of convention one. If C3 were mixed
into the first two, the ledger would appear “all completed”, while the actual gap would
be concealed.
Conclusion of this chapter in one sentence: the ledger freezes three checks, two of
which yield numbers and one of which cannot be run; the distribution of reviewability
itself shows that the boundary between the computable and non-computable parts of this
subject is clear.
3
Unit Dependence:
What the Base-Change Formula Gives
This chapter states the first hard conclusion of the whole paper. It is elementary, yet this
very elementary nature locates the subsequent controversy: if “η equals ln 2” is necessary,
then changing the logarithm base must leave this numerical value unchanged; changing
the base does in fact alter it. One elementary identity suffices to refute a universal claim
of necessity.
3.1
The Base-Change Formula and Multiplicative Transformations
Theorem 3.1 (Multiplicativity of base change). Let p be a finite probability distribution,
and let b, b′ > 1 be logarithm bases. The entropy H(p; b) with base b equals H(p; b′) multiplied by a single conversion factor, namely the logarithm of b′ with base b. In particular,
readings under any two systems of units are linked by the same constant independent of
the distribution.
Proved.
Preserved meaning: a base transformation of entropy multiplies the whole quantity by a positive constant, without altering the shape of the distribution; therefore the
question “which base is more fundamental” cannot be answered by a reading. / Easily
6

misread as: assuming multiplicativity means the dimension may be discarded arbitrarily—multiplicativity instead shows that entropy is a scaled quantity, and removing the
scale leaves no referent.
Proof. By the base-change formula, a logarithm with base b equals the logarithm with
base b′ divided by the logarithm of b with base b′. Substitute this into every term in the
definition; the constant factor factors outside the summation, yielding H(p; b) equal to
the constant times H(p; b′).
An immediate corollary of this theorem is: if a theory claims that “the minimal
entropy change is ln 2 by structural necessity”, then after switching from the natural
logarithm base to base two, the same theory must claim “the minimal entropy change is 1”.
Both claims cannot be structurally necessary simultaneously unless the term “structure”
already incorporates the base. Once the base is included within the structure, the claimed
necessity reduces to “the numerical value takes this form under our chosen units”, which
departs substantially from the ordinary meaning of “necessary”.
3.2
Mutual Conversion among Three Sets of Readings
Proposition 3.2 (Mutual conversion for three unit systems). For a fair coin, the reading
under the natural logarithm system is 0.693147, under the bit system is 1.000000, and
under the ternary unit system is 0.630930. Their successive conversion factors are 1,
1/ ln 2 = 1.442695, and 1/ ln 3 = 0.910239; the value 0.630930 equals 0.693147 · (1/ ln 3).
Proved.
Preserved meaning: the three numbers are three points on a single conversion chain;
any one recovers the other two, so they carry identical information content. / Easily
misread as: supposing 1.000000 is more “tidy” than 0.693147 and hence more fundamental—tidiness is an accident of decimal representation, not a marker of structure.
Proof. By Theorem 3.1, the bit-system reading equals the natural-logarithm reading multiplied by the reciprocal of the natural logarithm of two, i.e. multiplied by 1.442695,
giving 1.000000. The ternary-unit reading equals the natural-logarithm reading divided
by the natural logarithm of three, 1.098612, giving 0.630930. The mutual conversions are
consistent and match the raw outputs from ledgers C1 and C2 digit by digit.
Table 3.1: Mutual conversion table for three unit systems
From
To natural logarithm
To bit
To ternary unit
Natural logarithm (0.693147)
1.000000
1.442695
0.910239
Bit (1.000000)
0.693147
1.000000
0.630930
Ternary (0.630930)
1.098612
1.584963
1.000000
Reading of Table 3.1: this table is a conversion matrix among four bases. Off-diagonal
entries are multiplication factors, not readings. By definition, converting from the natural
logarithm system to the bit system multiplies by 1/ ln 2 = 1.442695, and converting from
the natural logarithm system to the ternary unit system multiplies by 1/ ln 3 = 0.910239;
converting from the bit system to the ternary unit system multiplies by 0.630930. An
earlier version contained two reversed entries: the cell for natural logarithm to ternary
held 1.585171 (which is the factor from ternary to bit), and the cell for bit to ternary
held 1.098612 (which is ln 3, not a conversion factor). Both entries have been corrected
7

according to the definition. After correction, the ternary-to-bit factor is 1.584963, matching 1/0.630930 digit by digit. The discrepancy between 1.585171 and 1.584963 is not a
rounding error (rounding error at six significant digits should be on the order of 10−6);
it is a transcription and calculation mistake.
3.3
Natural Does Not Imply Necessary
Why was the natural logarithm chosen? Historically, there are three reasons: its derivative takes the simplest form in calculus, its relation to the Boltzmann constant is most
direct in thermodynamics, and the logarithm of the partition function arises naturally in
statistical mechanics. All three are arguments of convenience, not arguments of necessity.
Convenience can justify a choice; it cannot elevate a choice into a discovery.
A frequently overlooked contrast is that the bit system is more “natural” in engineering. Channel capacity is quoted in bits per second, the bounds of coding theorems are
expressed in bits, and achievable rates under noise are given in bits. If “natural” implied
“necessary”, then the necessary constant of information theory would be 1 rather than
0.693147. The fact that each tradition possesses its own “natural” base is itself sufficient
evidence: naturalness varies with purpose, while necessity does not; the two concepts are
distinct.
Conjecture 3.3 (The three reasons for naturalness are convenience arguments). The
three grounds for adopting the natural logarithm—simplest derivative form, most direct
relation to the Boltzmann constant, and natural appearance of the logarithm of the partition function—are all matters of convenience. Convenience may rationalise the choice,
but cannot elevate the choice to a discovery.
Proved.
Preserved meaning: separate the two questions “why use the natural logarithm” and
“why this particular number”; the first has an answer, the second does not. / Easily misread as: supposing the convenience argument fails—it holds, yet it supports convention
rather than necessity.
3.4
Quantities Invariant under Base Change
Proposition 3.4 (Base invariance of ratios and differences). The entropy ratio and entropy difference of any two distributions behave differently under a base transformation:
the ratio is unchanged, while the difference is multiplied by the same constant. Therefore
only the ratio is a base-invariant quantity; a difference acquires meaning only after fixing
the unit.
Proved.
Preserved meaning: restrict “derivable quantities” to ratios, thereby supplying the
mathematical foundation for the criterion in Chapter 4. / Easily misread as: assuming
differences possess some form of invariance—multiplication by a constant means their
numerical value varies with the unit, so they cannot be candidates for “necessarily equal
to a fixed number”.
Proof. By Theorem 3.1, each entropy is multiplied by the same constant. The constant
cancels in the ratio, leaving it unchanged; the difference becomes the constant times the
original difference, so it changes unless the constant equals one.
8

This proposition explains why statements such as “an entropy change equals ln 2” are
difficult to verify: it is a difference-type claim whose numerical value depends on the base.
Rewritten as “the ratio of one entropy change to another equals 1”, the claim becomes
ratio-type and verifiable. This reformulation forms the formal basis of Chapter 4 and
Chapter 8.
Table 3.2: Base-invariant and base-dependent quantities
Quantity
Behaviour under base transformation
Admissible as a necessity
candidate
Entropy ratio
Unchanged
Yes
Entropy difference
Multiplied by a common constant
No
Single entropy value
Multiplied by a common constant
No
Dimensionless exponent
Unchanged
Yes
Reading of Table 3.2: the third column depends only on the second column: invariants
qualify as candidates, varying quantities do not. This criterion is nearly trivial, yet it
recurs throughout the criticism in this paper, because the vast majority of claims of the
form “necessarily equal to a fixed number” fall into the second or third row.
3.5
Separating Unit Questions from Foundational Questions
The conclusions of this chapter address only the first layer. They show that, without
introducing any new axioms, there is a trivial answer to “why ln 2”, and this trivial
answer is already sufficient.
They do not address the second layer: whether a unitindependent definition of a “minimal information operation” exists such that information
quantization becomes a theorem. That latter problem belongs to Chapter 5 and Chapter
7.
Separating the two layers has a practical benefit: it allows proponents and critics
to converse on the same level.
If one party discusses units while the other discusses
foundations, the debate remains suspended indefinitely. After separation, “ln 2 is a unit
convention” and “zero axioms is a rhetorical position” become independently decidable
claims, each with its own supporting evidence and gaps.
One boundary: this chapter does not assert “therefore no minimal entropy change
exists”.
The concept of minimal entropy change is fully coherent; the only question
is whether its numerical value is enforced by structure. Reading “the numerical value
is conventional” as “the concept is fictitious” is the misreading most urgently guarded
against here.
3.6
Mechanisms for the Formation of Unit Conventions
Units are not derived; they are agreed upon and perpetuated. Three common mechanisms generate conventions: engineering convenience, notational economy, and inherited
authority. None produces necessity, yet all may make a unit appear “natural and inevitable” after prolonged use.
The bit exemplifies engineering convenience: binary symbol counting matches hardware states one-to-one, eliminating conversion overhead in computation and communication. The natural logarithm exemplifies notational economy: derivatives and integrals
take their simplest forms without extraneous constants in formulas.
Thermodynamic
notation exemplifies inherited authority: textbooks preserve nineteenth-century conventions, and later users cease to interrogate them.
9

Superposition of the three mechanisms creates an appearance of unquestionability.
Dissolving this appearance requires no new theory, only a conversion exercise: convert
the same quantity into another unit system and observe whether the numerical value
changes. A changing value indicates a reading; an unchanged value indicates an invariant.
The entire work of this chapter is precisely that conversion.
3.7
Actual Conventions in Textbooks for the Three Readings
Textbooks usually present only one unit system without explaining the selection. This
habit creates the illusion that the presented system is the “standard” and the others are
merely conversions. In practice all three are in use, distributed across different chapters.
Information-theory textbooks employ bits in the chapters on channel capacity and
rate-distortion theory; the maximum-entropy chapter sometimes uses the natural logarithm for differentiation. Statistical-physics textbooks adopt the natural logarithm for
entropy and free energy, with a remark in the introductory section on information entropy: “this book uses the natural logarithm; for base two, divide by ln 2”. That remark
is exactly the style advocated here: state the base explicitly and supply the conversion.
This yields an operational reading rule: whenever a sentence states “entropy equals
some number” without specifying the base, infer the base from the surrounding chapter
context and supply it in citations. If the base cannot be recovered, the statement counts
as undefined.
The conclusion of this chapter in one sentence: the base-change formula multiplies
entropy readings globally by a constant, so absolute entropy values are not base-invariant;
any claim of the form “necessarily equal to a fixed number” that omits the base is unverifiable.
One fact, three scales
Natural log
0.693147 nats
Binary unit
1.000000 bits
Ternary unit
0.630930 trits
ln 2
1/ ln 2
ln 3
1/ ln 3
log3 2
The factors are exact; the choice of scale is a convention.
Solid arrows: base-change identities. Dotted arrow: cross-scale conversion.
Figure 3.1: The base-change formula maps one entropy value onto three units without changing
the underlying fact.
10

4
Dimensionless Ratios: What Can Be Derived
Chapter 3 shows that absolute entropy values depend on the base. This chapter turns that
fact into a criterion: in statistical mechanics and information theory, only dimensionless
ratios can be “derived”; any numerical assertion not containing a unit convention is not
falsifiable. Once the criterion is established, the nature of the claim “ln 2 is necessary”
becomes clear—it is not a physical proposition awaiting test, but a statement without
truth value.
4.1
Criterion for Derivability
Theorem 4.1 (Only dimensionless ratios can be derived). In classical and quantum
statistical mechanics, entropy is determined up to an additive constant and a positive
multiplicative factor; what is physically observable is dimensionless combinations of entropy differences and entropy ratios. Therefore, any assertion that “some entropy value
necessarily equals some number,” if it does not contain a unit convention, cannot be
compared with experiment. [Proved]
Preserved meaning. Restricting “derivable” to generating numbers that do not depend
on units gives “necessity” an operational meaning—necessity is invariance under changes
of convention.
Easily misread as: thinking “not comparable” equals “wrong”—it only means the assertion has no truth value, and an assertion without truth value can be neither supported
nor refuted.
Proof. Entropy is defined by state counting, and multiplying the count by a constant
does not change the state structure; temperature, as the conjugate quantity, absorbs the
scale. Hence under a scale transformation, the ratio of state occupation is invariant, the
ratio of entropy differences between two plateaus is invariant, while individual entropy
values and entropy differences change. Any assertion containing only invariants can be
compared with experiment; any assertion containing varying quantities cannot.
This theorem gives a clear dividing line:
integer-type quantities can be derived,
because they are dimensionless topological or algebraic invariants—the count of three
fermion generations, Betti numbers, and Chern numbers all belong to this class; whereas
a quantity like ln 2, to become a derivation result, must be written in ratio form. If some
paper claims that “ln 2 is necessarily derived from structure,” the reader may first check
whether it has written a ratio; if not, the claim has not yet entered the testable range.
4.2
Falsifiable Reformulation
Proposition 4.2 (Reformulated form and verifiability). Reformulating “the minimal entropy change is ln 2” as “the ratio of the maximal entropy of a unit binary event to itself
equals 1,” this ratio is identically 1 under any base and can be verified by computation
under any base. The limitation must be stated simultaneously: verifiability is not equivalent to falsifiability—the numerator and denominator of the ratio are the same quantity
(the uniform distribution attains the maximum entropy), any base gives 1, and there is
no observation that would make it fail. [Proved]
11

Preserved meaning. Replacing a formulation without a truth-value condition with an
identity turns “is it right” into “is the computation right.”
Easily misread as: thinking an identity is falsifiable—an identity holds under any base
and has no counterexample condition; according to the three states in Section 4.4, it is
a close relative of the third state (pseudo-falsifiable): formally it has a criterion, but in
fact the criterion is always satisfied.
Proof. Let the event be a two-point uniform distribution, whose entropy under base b is
H(p; b), and whose maximal entropy is also H(p; b) (since the uniform distribution attains
the maximum), so the ratio of the two is identically 1, independent of b. By Theorem 4.1,
ratio-type assertions can be compared with experiment.
Both the value and the limitation of this reformulation must be stated. Value: it reduces a “deep constant” to an executable check that anyone can recompute after changing
the base, moving the debate from the level of wording to the level of computation. Limitation: the ratio is identically 1 and has no counterexample condition, so it is verifiable
but not falsifiable. Section 4.4 lists this kind of case separately as the third state; earlier
in this section it was treated as a positive example of genuine falsifiability, which is a
positioning error, now corrected. A genuinely falsifiable example should be “the ratio of
erasure dissipation at two different temperatures to the corresponding Carnot bounds”:
this ratio changes with the process rate, and there exist observations that make it deviate.
Table 4.1: Verifiability of three formulations
Formulation
Assertion type
Under base
change
Verifiable
Minimal entropy change is ln 2
Single number
Value changes
No
Minimal entropy change is 0.693147
Single number (decimal)
Value changes
No
Ratio of entropy production to maximal entropy is
1
Dimensionless ratio
Invariant
Yes
Reading of Table 4.1. The third row is the only verifiable one, and it is precisely
the row least resembling a “deep conclusion.” This contrast is not coincidence: verifiability requires the assertion to remain invariant under a change of units, whereas the
advertisement of “depth” often depends on the numerical shape under a specific unit.
Judgment (distinction between invariants and measurements). Integer-type invariants are invariant under any continuous deformation, so their necessity has a clear
meaning; a single reading is a value of a measurement, which under the same deformation
can take any positive number, so it has no such meaning. [Proved]
Preserved meaning. Providing an operable discrimination action—checking whether
the quantity changes under deformation—thereby gives the word “necessary” a concrete
footing.
Easily misread as: thinking invariants are truer than varying quantities—both are true,
only the type of necessity differs.
4.3
Why Integers Can Be Derived
A common rejoinder is: since absolute numerical values cannot be derived, why do physicists still derive integers such as “three generations”? The answer lies in the different
origins of integers: the three generations are multiplicities in representation theory, topological invariants, and changing units does not change them; ln 2 is a reading of some
12

quantity under a specific scale, and changing the scale changes it. Both are numbers, but
one is the dimension of a structure, the other is a measurement of a structure.
This distinction can be stated more sharply: integer-type invariants are invariant
under any continuous deformation, so their “necessity” has a clear meaning—they cannot
take other values; whereas ln 2 under the same deformation can take any positive number,
so it has no such meaning. Calling the latter necessary amounts to calling “we happened
to measure” as “it can only be so.”
4.4
Three States of Falsifiability
When discussing falsifiability one tends to dichotomize: either falsifiable or not. In fact
there are three states, which this paper marks separately, because they determine the
force of criticism.
The first is genuine falsifiability: the assertion gives a computable ratio, and there
exists an observation that can overturn it. The second is unfalsifiability: the assertion
contains no invariant, no observation conflicts with it, so it is neither true nor false.
The third is pseudo-falsifiability: the assertion appears to give a numerical value, but by
adjusting units, truncation, or the reference frame it can always be satisfied, so formally
it has a criterion but in fact it does not.
Table 4.2: Three states of falsifiability
State
Feature
Example
Force of criticism
Genuinely falsifiable
Gives a ratio and has a
counterexample condition
Ratio of entropy production to
maximal entropy is 1
Testable
Unfalsifiable
Contains no invariant
Minimal entropy change is ln 2
No truth value
Pseudo-falsifiable
Has numbers but is adjustable
Adjusting truncation makes the
ratio near 1
Reference must
be checked
Reading of Table 4.2. The third row demands the most vigilance, because it most
easily passes review: it has numbers, has comparisons, has the wording of “agreement,”
only that number can be adjusted with the reference.
There is only one method of
judgment—ask whether the number changes when the base, truncation, or reference
frame is changed.
Judgment (genuine falsifiability, unfalsifiability, and pseudo-falsifiability). The
difference among the three states lies in whether there exists an observation that can
overturn the assertion: the first state has one, the second does not, the third appears
to have one but can actually be satisfied by adjusting the reference. There is only one
criterion—ask whether the number changes when the base, truncation, or reference frame
is changed. [Proved]
Preserved meaning. Turning “falsifiable” from a slogan into a one-step executable
action, so that disputes can land on a concrete check.
Easily misread as: thinking pseudo-falsifiable differs from genuinely falsifiable only in
degree of strictness—the two differ in whether there is a counterexample condition, which
is a difference of type.
4.5
Boundary of the Criterion
The criterion of this chapter has a clear scope of applicability: it constrains “numerical
assertions,” not “structural assertions.”
If some theory says “there exists a minimal
13

information operation,” this is a structural assertion, and this chapter takes no position
on it; only when it further says “the entropy change of this operation is ln 2” does the
criterion of this chapter apply.
This boundary also explains why the criticism of this paper does not target the entire research direction. The research direction is to seek a universal characterization of
minimal operations, which is a genuine problem in the foundations of quantum information; this chapter only points out that writing it as “already accomplished and giving a
constant” is out of bounds.
4.6
Three Examples of Dimensionless Ratios
Stating abstractly that “only ratios can be derived” is easily taken as an evasion, so this
section gives three concrete examples showing how ratio-type assertions are verified in
practice.
Example 1. The ratio of heat-engine efficiency to Carnot efficiency. This ratio is in
theory 1 for any working substance, and in practice less than 1; its value does not depend
on the energy unit, so it can be compared across laboratories. If some paper claims that
“the efficiency equals some absolute energy value,” the claim is not comparable.
Example 2. The limit of the ratio of channel capacity to bandwidth under low noise.
This ratio has a clear asymptotic value, and its derivation uses only the consistency of
the logarithm base, so when switching to base two or to the natural logarithm, the form
of the ratio is unchanged.
Example 3. The ratio of the Landauer lower bound to the average thermal energy at
the same temperature. The average thermal energy here refers to the single-degree-offreedom kT (if kT/2 is taken, the ratio doubles, so the convention must be declared).
This ratio is kT ln 2 divided by kT, equal to ln 2, with temperature canceling, becoming
a pure number. This example best illustrates the thesis of this paper: ln 2, appearing in
a ratio, is a verifiable structural quantity; appearing in a single energy value, it is merely
a reading.
4.7
How Ratio-Type Assertions Should Be Written in Experimental Reports
To put the criterion of this chapter into experimental reports, the writing must satisfy
three conditions: give the two sources of the ratio, declare that the units of the two are
consistent, and state the rejection condition. If any one is missing, the reader cannot
judge whether the ratio is correctly constructed.
For example: when reporting “the ratio of the entropy production of some process to
the maximal entropy of the same process is some value,” one should simultaneously give
the computation methods of both, the base used (if the base cancels, this may be noted),
and which inputs will be rejected (such as terms containing zero probability). Such a
sentence, even if its conclusion is “close to 1,” can be verified; whereas a sentence like
“the entropy change is ln 2,” even if numerically correct, cannot be verified.
A reminder: ratio-type writing sacrifices the appearance of “depth” in exchange for
verifiability. Whether this exchange is worthwhile depends on the purpose of writing; but
if the purpose is to let the reader judge independently, the exchange is necessary.
The conclusion of this chapter in one sentence: only dimensionless ratios can be
derived, absolute entropy values cannot; hence for “η equals ln 2” to become a testable
14

assertion, it must be reformulated in ratio form.
5
Two Theorems Delineating the Boundary
This chapter deals with the second level. If the phrase “zero axioms” is to have formal
content, it must provide a derivation: from “the self-referential contradiction of absolute
nothingness” to concrete axioms. This chapter does not evaluate the motivation of this
phrase; it only checks its formal conditions, and the tools for the check are two theorems
that have already been proved.
5.1
Exact Statements of the Two Theorems
Theorem 5.1 (Incompleteness and undefinability). Suppose the system is sufficient to
express elementary arithmetic and is effectively axiomatizable. Then: if the system is
consistent, its consistency statement cannot be proved inside the system (Gödel’s second
incompleteness theorem); the arithmetic truth set of the system cannot be defined inside
the system (Tarski’s theorem). Hence any derivation “from nothing to something” must
presuppose a metalanguage and a set of inference rules. (proved)
Preserved meaning: the restriction “cannot prove itself” is made precise as two citable
theorems, so that “zero axioms needs an external starting point” becomes a corollary of
theorems rather than a philosophical judgment. / Easily misread as: thinking that these
two theorems say “nothing is knowable”—they only say that the inside of the system is
insufficient, not that there is nothing outside the system.
The applicability conditions of these two theorems need to be emphasized, because
they are often misused. Gödel’s second incompleteness theorem requires the system to be
consistent and effectively axiomatizable, and requires its expressive power to be sufficient
to encode elementary arithmetic; for extremely weak systems or for inconsistent systems,
the theorem does not apply. Tarski’s theorem likewise requires sufficient expressive power.
Hence when citing these two theorems, the first step should be to explain whether the
system under discussion satisfies the conditions; otherwise the citation is invalid.
For the theme of this paper, the conditions are exactly satisfied: if zero axioms is
to “derive an axiom system”, what it derives must be a system sufficient to express
arithmetic (otherwise it cannot carry counting and algebra in physics), and therefore it
falls within the scope of applicability of the two theorems. This step is the key to this
chapter, and it is also the place where the phrase “zero axioms” is most easily bypassed.
5.2
The Necessity of the Metalanguage
Proposition 5.2 (Metalanguage cannot be eliminated). Any formal derivation is carried
out in some metalanguage, and the inference rules of the metalanguage are not inside
the system being derived; hence a “starting point without presuppositions” cannot hold
formally and can only appear as “presuppositions moved to the meta-level”. (proved)
Preserved meaning: the difficulty of “zero axioms” is located as a level problem, not
a problem of will—not that one is unwilling to give presuppositions, but that presuppositions necessarily exist and can only be moved, not eliminated. / Easily misread as:
15

thinking that the metalanguage is some mysterious extra entity—it is only a set of symbols and rules, which can be written down, but what is written down still lies in another
meta-level.
Proof. A derivation is a finite sequence of symbols whose legitimacy is determined by
rules; if the rules themselves need to be derived, rules of a higher level are required, and
so on. A finite derivation must stop at some level; the rules of that level are not derived,
and are precisely the presuppositions. Hence presuppositions cannot be eliminated; one
can only choose at which level to place them.
This proposition gives the discussion of zero axioms a definite formal position: it
attempts to place the presuppositions at the level of “nothingness”. But if “nothingness”
is a symbol string that can be written down, it is already a word in the metalanguage; if
it is not a symbol string, it cannot participate in derivation. Neither case supports “zero
presuppositions”.
5.3
What Is Missing from “Deriving from Nothingness”
A formalized derivation statement requires at least three things: a formal language (symbol table and grammar), inference rules (which sequences are legitimate), and a derivation
sequence (from which strings to which strings). If any one is missing, the statement cannot be checked by machine or by hand according to the same steps. The not_run of
ledger C3 is based precisely on this lack.
Which of the three is most critical?
The answer is the third.
For the first two,
ready choices often exist in the literature: first-order logic, modal logic, and intuitionistic
arithmetic all have explicit languages and rules; but the derivation sequence “from selfreferential contradiction to two concrete axioms” has not yet been written down. This
is not a technical difficulty but a level difficulty: self-referential contradiction itself is
a statement about the system, and its expression inside the system already requires
encoding, while the arithmetic capacity required for encoding is precisely one of the
things to be derived.
Remark 5.3 (Judgment: a formal derivation must have all three components). A formal
language, inference rules, and a derivation sequence—if any one of the three is missing,
the derivation cannot be checked according to the same steps; hence the checkable condition
for the label “completed” is that all three appear in the text at the same time. (proved)
Preserved meaning: the criterion of “completion” is written as a three-item checklist,
so that any claim can be checked item by item.
/ Easily misread as: thinking that
having all three guarantees the conclusion is true—it only guarantees checkability, not
correctness.
5.4
Three Common Evasions
Faced with the above boundary, the literature contains three common evasions, each
with a different cost; this section explains them one by one, because their costs are often
underestimated.
The first is to strengthen the system: introduce stronger axioms (such as large cardinals) to prove the consistency of the original system. The cost is larger presuppositions,
contrary to the goal of “no presuppositions”; what is obtained is only relative consistency.
16

The second is to introduce a metalanguage and declare it “logically necessary”: move the
presuppositions to the meta-level and claim that the meta-level needs no justification.
The cost is that the word “necessary” is transferred but not executed—the rules of the
meta-level still need to be chosen. The third is to switch to a weak system: give up expressive power sufficient to express arithmetic, thereby bypassing the two theorems. The
cost is that the system cannot support counting and algebra in physics, and therefore
cannot derive physics.
Table 5.1: Three evasions and their costs
Avoidance
Approach
What is obtained
Cost
Strengthen the system
Introduce stronger axioms
Relative consistency
Larger presuppositions
Move to the
metalanguage
Declare the metalanguage
necessary
Formally no
presuppositions
Necessity is not executed
Switch to a weak system
Reduce expressive power
Bypass the two theorems
Cannot support physics
Reading of Table 5.1: the third column is non-empty in every row, and the fourth
column is a substantive cost in every row. The three rows together show: it is not that
there are no technical means, but that every means moves the difficulty elsewhere. An
honest claim should state which row it chooses and its cost.
Remark 5.4 (Judgment: current status of the minimal metalanguage problem). The
problem can be formally stated, but its core condition “sufficient to support physics” has
no formal statement yet, so there is no decision result; before a statement of that condition
is given, any claim that “a minimal metalanguage has been found” has no criterion.
(programmatic)
Preserved meaning: the openness is written as a judgment with a specific gap location,
so that the gap can be filled item by item. / Easily misread as: thinking openness equals
hopelessness—it only shows that a statement is currently missing, not that none exists.
5.5
The Status of the Consistency Statement
The consistency statement has a special status: it is a statement about the system, yet
it cannot be proved inside the system. This makes it often treated in discussion as a
“metamathematical fact”, as if it were one level higher than theorems inside the system.
This paper holds that this statement needs qualification: the consistency statement is a
property of symbol strings; it can be stated in the metalanguage and proved in a stronger
system, but it is not “a truth outside the system”, because it still needs the metalanguage.
The crux of this qualification for zero axioms is: if zero axioms claims that “the
consistency of nothingness is guaranteed by self-referential contradiction”, then it places
the consistency statement outside the system. But by Proposition 5.2, outside the system
is still inside the metalanguage.
Hence this claim is actually “the consistency of the
metalanguage is guaranteed by the metalanguage”, which is circular.
5.6
Incompleteness Is Not Nihilism
The conclusion of this chapter is often read as “formalization is useless”, which is a
misreading. The two theorems give the shape of the boundary, not nothingness beyond
the boundary: what is unprovable inside a system can be proved in a stronger system;
17

rules in the metalanguage can be written down and studied.
The whole practice of
mathematics takes place among these levels.
The positive meaning for the theme of this paper is: if zero axioms is reformulated as
“seeking a minimal metalanguage”, it becomes a researchable problem—what rules does
a minimal metalanguage need? Can one set of rules cover all required derivations? These
questions have formal content and may have answers. What this paper opposes is not
this direction, but declaring it completed in advance.
5.7
Relative Consistency and Level Recursion
A consistency proof has an often overlooked feature: it is relative. Proving the consistency
of a weaker system by means of a stronger system yields a conclusion that holds only
under the premise “if the stronger system is consistent”. This feature makes “absolute
consistency guarantee” formally impossible; only relative guarantees at levels are possible.
The cost of level recursion is clear: each level up adds one layer of presuppositions.
This is not a defect but the shape of the structure—any finite derivation must stop at
some level (Proposition 5.2). Hence when discussing whether a system is reliable, the
real question is not “can its consistency be proved” but “are its presuppositions clearly
written down”.
This perspective has a direct consequence for the judgment of zero axioms: a scheme
claiming “no presuppositions” can in actual content only be “presuppositions written at
a higher level”. The method of judgment is to check whether that level has been written
down; if it has, the scheme is the honest reading two; if not, the scheme is reading one.
5.8
Norms for Citing External Theorems
This paper cites two external theorems, and the manner of citation itself deserves to be
written clearly, because most misuse in this topic occurs at the citation stage rather than
the proof stage.
Norm one: when citing, give the applicability conditions of the theorem at the same
time, not only the conclusion. Norm two: distinguish “the theorem itself” from “the
application of the theorem”; the latter requires explaining that the object under discussion
satisfies the conditions. Norm three: one must not infer an affirmative from the negation
of the theorem—“cannot prove consistency inside the system” does not imply “the system
is inconsistent”.
Together the three norms make the strength of a citation checkable by the reader.
Section 5.1 of this paper deliberately devotes a paragraph to checking the conditions; this
is precisely the application of norms one and two; if that paragraph were omitted, the
citation of Theorem 5.1 would lose its binding force.
The conclusion of this chapter in one sentence: the two theorems show that presuppositions can only be moved to the meta-level, not eliminated; hence if zero axioms is to
become a formal starting point, it must first provide the three items—formal language,
inference rules, and derivation sequence; if one is missing, it is only a motivation.
6
Three Readings of Zero Axioms
Chapter 5 gives the boundary; this chapter handles the classification within the boundary.
“Zero axioms” is not a single thesis but a name shared by three theses; the decidability of
18

the three theses differs greatly, and if they are not separated, they vouch for one another.
This chapter first lays out the three readings, then judges each one.
6.1
Demarcation of the three readings
Definition 6.1 (Three readings of zero axioms). Reading one refers to the rhetorical
reading: it uses “nothingness” as a motivating metaphor and does not assert formal
derivation. Reading two refers to the metalinguistic reading: it asserts the existence of
a minimal metalanguage whose rule set is minimal and sufficient to generate all needed
derivations. Reading three refers to the physical reading: it asserts that physical theory
contains no free parameters, so its starting point has no presuppositions. [Proved] (definitional clause: its consistency has been checked and is not counted as a substantive
assertion.)
Preserved meaning: separating the naming of the three theses under the same name,
so that assertions such as “zero axioms have been completed” must specify which one has
been completed. / Easily misread as: thinking that the three readings are three levels
of the same thesis — their truth conditions, judgment methods, and modes of failure all
differ.
Why must they be separated? Because the decidability of the three differs: reading
one has no truth conditions and is therefore undecidable; reading two has an explicit
formal target, is decidable, and is under investigation; reading three has an explicit
physical meaning, is decidable, but has nothing to do with logical necessity. Conflating
the three allows the least decidable one to borrow the credit of the most decidable one.
Proposition 6.2 (Mutual non-equivalence of the three readings). There is no derivation
relation among the three readings: the holding of reading two does not imply reading three,
the holding of reading three does not imply reading two, and reading one has no logical
connection with either. [Proved]
Preserved meaning: cutting off the credit transmission among the three readings, so
that each step of assertion requires separate evidence. / Easily misread as: thinking that
the success of reading two can provide a foundation for reading three — one concerns
language, the other concerns the number of parameters, belonging to different categories.
Proof. Reading two is a question of minimality of a rule set; its objects are symbols and
rules. Reading three is a question of the number of theoretical parameters; its objects
are physical constants. The objects of the two differ, and the holding of one does not
change the objects of the other, so there is no implication. Reading one does not give
truth conditions, so it has no logical connection with any assertion that does have truth
conditions.
6.2
Reading one: rhetorical position
The function of the rhetorical reading is to provide motivation: it tells the reader “why
it is worth seeking a presuppositionless starting point.” This function is legitimate; motivational metaphors are widely used in scientific writing. The problem arises only when
it is written as “completed” — at that point the metaphor is taken as a derivation.
To determine whether the rhetorical reading is rhetorical, there is a simple formal diagnostic: check whether it provides the three checkable items (formal language, inference
19

rules, derivation sequence). If it does, it is reading two; if not, it is reading one. The
diagnostic involves no value judgment: reading one is not wrong in itself; what is wrong
is to label a work of reading one as reading two.
6.3
Reading two: minimal metalanguage
The metalinguistic reading is the only one of the three with an explicit formal target: to
find a rule set that is minimal and sufficient to generate all needed derivations. This is a
question that can be written down, and therefore can be investigated.
Its current state is open, not completed. The work done includes: the characterization
of minimal logical systems, the classification of decidable fragments, the comparison of
proof-theoretic ordinals; the work not done is: to give a rule set “sufficient to carry
physics” and prove its minimality. The difficulty of the latter is not technical but lies in
the fact that the condition “sufficient to carry physics” has no formal formulation yet.
An observation worth recording: if “sufficient to carry physics” is formulated as “sufficient to express real numbers and differential structures,” the required rule set is far
larger than the usual arithmetic system, and the minimality question becomes harder; if
formulated as “sufficient to express countable structures,” the continuous quantities in
physics must be approximated, and how the approximation error enters the derivation
becomes a new problem. Both formulations have their costs, and there is no accepted
choice at present.
Remark 6.3 (Judgment of the metalinguistic reading depends on a minimality proof).
Before minimality is proved, the assertion “a minimal rule set sufficient to carry physics
has been found” is undecidable; what is decidable is only that “a certain rule set is sufficient to carry a certain class of structures.” [Programmatic]
Preserved meaning: separating the decidable part from the undecidable part, so that
each claim in this direction knows what it lacks. / Easily misread as: thinking that
minimality is only a question of difficulty — it is a condition not yet formulated, not just
a matter of computational volume.
6.4
Reading three: no free parameters
The content of the physical reading is: the theory contains no free parameters, and
therefore its starting point has no adjustable terms. This assertion has a clear physical
meaning and can be tested — count how many constants in the theory must be input by
experiment.
It has nothing to do with logical necessity. A theory can be both free of parameters
and lacking in logical necessity: its axioms remain choices, only that after the choice there
are no adjustable terms. Conversely, a framework possessing logical necessity can contain
free parameters: necessity lies in the derivation relation, not in the number of constants.
Reading “no parameters” as “no presuppositions” conflates two different levels.
This distinction is directly useful for the discussion of η: even if a theory achieves
no free parameters, the value of η still depends on the base, because the base is not a
parameter but a unit. The reduction in the number of parameters does not change the
unit dependence; these two questions are orthogonal.
20

Table 6.1: Judgment status of the three readings
Reading
Object of judgment
Method of judgment
Current status
One, rhetorical
No truth conditions
Check whether the three items
are given
Undecidable
Two, metalinguistic
Minimality of rule set
Formalize and compare
Open
Three, physical
Number of free parameters
Count and verify
Decidable, unrelated to logic
Reading of Table 6.1. The second column shows that the objects of judgment of the
three differ, and the third column shows that the methods differ. The “decidable” in the
third row is most easily misread as “has been judged true” — decidable only says there
is a method, not that there is a result.
Remark 6.4 (Unified structure of conflating sentence patterns). Three typical sentence
patterns share the same structure: using a restricted conclusion as an unrestricted conclusion; the identification action is therefore unified as “find which reading the premise
borrowed by the sentence belongs to, then see whether the other reading can provide it.”
This item is an identification rule, does not constitute a substantive assertion, and does
not enter the ledger; its verifiability lies in the fact that the list of sentence patterns can
be compared sentence by sentence.
Preserved meaning: giving a unified identification action, so that the three kinds of
conflation need not be memorized separately. / Easily misread as: thinking that sentencepattern identification equals argumentative refutation — identification only points out
the location of overstepping; refutation still requires its own criterion for each.
6.5
Typical sentence patterns conflating the three
The conflation has an identifiable sentence pattern: “Because the theory has no free
parameters, it is derived from logical necessity.” This sentence joins the premise of reading
three with the conclusion of reading two, while there is no derivation relation between
the two (Proposition 6.2). Identification method: split the sentence into two halves and
ask whether the first half can derive the second; the answer is negative.
Another pattern is: “Because the starting point is nothingness, there are no presuppositions.” This sentence joins the motivation of reading one with the conclusion of reading
two. Nothingness, as a word appearing in the metalanguage, is already a presupposition (Proposition 5.2); thus this sentence writes “no presuppositions” in a position that
already has a presupposition.
The third pattern is more covert: “Because the constant is ln 2 rather than some other
number, the structure is necessary.” This sentence covertly swaps the unit question of
Chapter 3 for a structural question: the specificity of the numerical value comes from the
choice of unit, not from the structure.
Table 6.2: Three conflating sentence patterns and identification methods
Pattern
Two readings
conflated
Identification
method
Conclusion
No parameters hence necessary
Three and two
Split sentence and ask about
implication
Does not hold
Nothingness hence no presuppositions
One and two
Check whether “nothingness” is a
symbol
Circular
Numerical specificity hence structural
necessity
Unit and
structure
Change base and see whether it
varies
If it varies, not
necessary
21

Reading of Table 6.2. The third column consists of “one-step checkable” actions: split
the sentence, check the symbol, change the base. These three steps require no theoretical
apparatus, so the criticism of this paper does not depend on the reader accepting the
framework of this paper.
6.6
The three readings and three historical positions
The three readings are not invented by this paper; each has a historical counterpart, and
the successes and failures of each have already been revealed. This section aligns them
so that the reader can judge which branch a particular assertion belongs to.
Reading one corresponds to the treatment of analytic propositions in logical empiricism: attributing necessity to linguistic convention, so that no deeper ground need be
sought for the convention itself. The difficulty of this branch is: why the conventions
are these rather than those still requires explanation. Reading two corresponds to the
finitistic vision of Hilbert’s program: proving the consistency of strong systems with the
weakest possible means. The difficulty of this branch has been delineated by two theorems, and its subsequent form changed to relative consistency. Reading three corresponds
to the no-parameter program: replacing adjustable constants with symmetry and uniqueness. This branch has been the most fruitful in physics, but it has nothing to do with
logical necessity.
After alignment it can be seen: each of the three branches has its historical position;
what conflates them is later paraphrase, not the original work. The judgment of this
paper is therefore not “a certain branch is wrong” but “the three branches cannot be
summarized by a single sentence.”
The conclusion of this chapter in one sentence: zero axioms is a name shared by three
readings; the rhetorical reading is undecidable, the metalinguistic reading is open, and
the physical reading is unrelated to logical necessity; the sentence patterns conflating the
three can be identified in one step.
22

One phrase, three inequivalent readings
R1 · rhetorical
R2 · metalanguage
R3 · no parameters
no formal language
no inference rules
no derivation sequence
not decidable
A stance, not a proof: there
is nothing to recompute
and nothing to refute.
language named
rules named
sequence not supplied
declared, not given
Grammar without a sentence: minimality itself
remains an open problem (5.4).
parameter count = 0
checkable in one step
physical, not logical
decidable
The only reading that survives a check; it says nothing about logical necessity.
A reading becomes checkable only when language,
rules and sequence are all named — only R3 does so
The unit question is settled by recomputation; the necessity question has no sequence to recompute.
Figure 6.1: The phrase “zero axioms” names three inequivalent readings: a rhetorical position,
an open metalanguage programme, and a parameter-count criterion. Only the third can be
checked, and it concerns physics rather than logical necessity.
7
Landauer’s Limit: A Lower Bound, Not an Equality
The third layer concerning η is physical. The result given by Landauer is often cited as
physical evidence that the minimal entropy change must be ln 2. This chapter shows that
such citations misinterpret the lower bound as an equality, and provides numerical values
at four temperatures so that the reader may see the order of magnitude and temperature
dependence of this quantity.
7.1
Formulation of the Lower Bound
Theorem 7.1 (Landauer’s lower bound). The minimal energy dissipation required to
erase one bit is kT ln 2, where k denotes the Boltzmann constant and T the ambient temperature. This value is a lower bound: any real process dissipates more energy, and a
reversible process approaches it in the limiting case. The proof may be found in reference [3]; only the reasoning is sketched here, and the original proof is not reproduced.
[proved]
Preserved meaning: fixing the role of ln 2 in this context as “the constant factor inside
the lower bound”, so that the phrasing “the minimal entropy change equals ln 2” admits
a verifiable form. / Easily misread as: the claim that erasing one bit dissipates exactly
this amount. The theorem states “no less than”, not “exactly”.
23

The reasoning is as follows: erasing maps two possible states to a single state, halving
the number of states, so the entropy decreases by k ln 2. If the process is coupled to
a heat reservoir and irreversible, the entropy of the reservoir rises by at least the same
amount, and the energy dissipation is at least kT ln 2. If the process is reversible, the
entropy increase of the reservoir may approach this lower bound. No step in the derivation
imposes the natural logarithm as a necessity; ln 2 appears because the entropy reduction
is written as k times the logarithm of two, using natural logarithm units here.
7.2
Distinction between Lower Bound and Equality
Proposition 7.2 (A lower bound is not an attainable value). In any process with finite duration and finite power, the dissipation for erasing one bit is strictly greater than
kT ln 2. Equality holds only as an infimum in the quasistatic limit and does not correspond
to any single operation.
[proved]
Preserved meaning: separating the “minimal entropy change” into its infimum and its
realized value, so that the assertion “η equals ln 2” loses the physical reading of “exactly”.
/ Easily misread as: the belief that equality is merely technically hard to reach. In fact,
it does not correspond to a single process in principle; this is a difference of type, not of
difficulty.
Proof. The argument proceeds in two steps.
First, suppose the erasure is completed
within time τ, and the entropy production rate is not identically zero (erasure halves the
state count, so the reservoir entropy increase is non-zero). By the entropy production
inequality, the total dissipation equals the lower bound plus τ times the average entropy
production rate, written as kT ln 2+Σ, where Σ > 0. Second, Σ decreases as τ increases:
in the quasistatic limit the entropy production rate tends to zero, so Σ tends to zero. For
any finite τ, however, finite driving power gives a positive lower bound on the entropy
production rate, hence Σ > 0. Combining the two steps: equality is never attained by
any finite-time process, and holds only as the infimum when τ →∞.
This proposition echoes Chapter 3: an assertion of “exact equality” that holds only
at a limit is not a statement about a single event. If the phrase “the minimal entropy
change is ln 2” refers to a single event, it exceeds the content of the theorem.
7.3
Numerical Values at Four Temperatures
Proposition 7.3 (Numerical table). Taking the Boltzmann constant as k = 1.380649 ×
10−23 J K−1, one obtains the display value
k ln 2 = 9.569930 × 10−24 J K−1.
At temperatures 300, 77, 4, and 1 kelvin, the corresponding energies are
2.870979 × 10−21,
7.368846 × 10−22,
3.827972 × 10−23,
9.569930 × 10−24 J.
[measured] (inputs are external constants and temperatures.)
Preserved meaning: providing reproducible orders of magnitude so that “minimal
entropy change” becomes a comparable number rather than merely a symbol. / Easily
misread as: the belief that this quantity is a universal constant. It varies linearly with
temperature and is not constant.
24

Proof. Multiply directly by definition; the results for the four temperatures are given
in the table below. Conversion to electronvolts divides by 1.602177 × 10−19, yielding
17.9192, 4.5993, 0.2389, and 0.0597 millielectronvolts. All values vary strictly linearly
with temperature, confirming that the lower bound carries a temperature factor.
Table 7.1: Landauer’s lower bound at four temperatures
Temperature (kelvin)
Energy (joules)
Energy (meV)
Relative to 300 K
300
2.870979 × 10−21
17.9192
1.0000
77
7.368846 × 10−22
4.5993
0.2567
4
3.827972 × 10−23
0.2389
0.0133
1
9.569930 × 10−24
0.0597
0.0033
Reading of Table 7.1: the fourth column is strictly proportional to the first, showing that the quantity has no independent structure beyond a temperature factor. This
weakens the narrative that η is a profound constant: a quantity varying linearly with
temperature cannot be uniquely fixed by logical structure alone.
7.4
The Place of Reversible Computation
The result for reversible computation states that logically reversible operations do not, in
principle, produce energy dissipation; dissipation arises from the erasure of information
rather than from computation itself. This further restricts the origin of ln 2: it belongs
to the operation “erase one bit”, not to the process “computation”.
A consequence of this restriction is that describing η as the “smallest unit of information quantization” requires specifying which class of operation is intended. If it refers
to erasure, it is a thermodynamic lower bound. If it refers to computation, it does not
appear. If it refers to measurement, it involves the measurement problem and lies outside
the scope of this paper. The three correspondences yield three distinct statuses, while
the term “information quantization” does not distinguish them.
Judgment (the three senses of “minimal” are not interchangeable): the infimum carries
temperature dependence and does not correspond to a single operation; the resolvable
quantity carries no temperature dependence and corresponds to a single operation; the
logical minimum carries no temperature dependence and does not apply to operations.
Their objects and temperature dependencies differ, so they cannot be covered by a single
statement. [proved]
Preserved meaning: separating the three senses of the word “minimal”, so that the
phrase “the minimal entropy change is ln 2” must first specify which sense is intended. /
Easily misread as: the belief that the three senses differ only in wording. Their temperature dependence and realizability are entirely different.
7.5
Three Senses of “Minimal”
The word “minimal” has at least three senses in this subject, and conflating them obscures
the discussion. The first sense is infimum: a lower bound on dissipation for a class of
processes attained only in the limit, not corresponding to any single operation.
The
second sense is the minimal resolvable quantity for a single event: the minimum in the
sense of measurement resolution, unrelated to thermodynamics. The third sense is logical
minimum: an indivisible primitive operation within an axiomatic system, unrelated to
physical quantities.
25

Table 7.2: Three senses of “minimal”
Meaning
Object
Temperature-dependent
Corresponds to a single
operation
Infimum
A class of processes
Yes
No
Resolvable quantity
Measurement apparatus
No
Yes
Logical minimum
Formal system
No
Not applicable
Reading of Table 7.2: the second and third columns differ across the three rows,
so the three notions cannot be covered by one statement. Without qualification, the
sentence “the minimal entropy change is ln 2” gives the reader no way to know which row
is intended. Among the three rows, only the first contains ln 2, and it does not correspond
to a single operation.
A boundary remark: this chapter does not deny the standing of Landauer’s lower
bound. It is a solid result at the intersection of thermodynamics and information theory,
with a clear derivation and numerically computable magnitude. The chapter only points
out that it is a lower bound, temperature-dependent, and not realized by a single operation; therefore it cannot support the stronger claim that the minimal entropy change is
exactly ln 2.
7.6
Conditions of Applicability for Landauer’s Limit
The derivation of Landauer’s lower bound relies on three conditions, and the conclusion
fails if any one is violated. These three conditions are frequently omitted in citations.
The first condition is that the object of erasure is a known binary state, i.e., the
prior distribution of the erased information is uniform. If the prior distribution is nonuniform, the minimal dissipation is less than kT ln 2 and equals the product of the entropy
of that distribution and T. The second condition is that the heat reservoir has constant
temperature and the process reaches thermal equilibrium with the environment in its
final state. If the temperature varies in time, the dissipation must be integrated. The
third condition is that logical irreversibility arises from information merging rather than
physical noise. If noise dominates, dissipation is determined by the noise spectrum and
is unrelated to ln 2.
The common feature of the three conditions is that they are assumptions about the
operation and its environment, not assertions about the “nature of information”. Therefore, no metaphysical conclusion about information quantization can be deduced from
this lower bound; only thermodynamic bounds on erasure operations follow.
The conclusion of this chapter in one sentence: Landauer’s lower bound states a value
no less than kT ln 2, varying linearly with temperature. Reading it as a universal constant
equal exactly to ln 2 converts a lower bound into an equality and a temperature-dependent
quantity into a constant.
26

Landauer’s limit: a bound, not an identity
Correct reading
Misreading
Wmin ≥kT ln 2
Erasure costs at least this much;
a specific protocol may cost more.
η = kT ln 2
Turns a lower bound into an equality;
not supported by the theorem.
Green: inequality licensed by the theorem. Amber: identity added by convention.
The lower bound is physical; the numerical value ln 2 carries the unit choice.
Figure 7.1: Landauer’s limit constrains erasure from below; writing it as an equality conflates
a bound with a convention.
8
Preregistered Predictions
This chapter gives four preregistered predictions, each of the form: under the frozen rule
R1, within window W, indicator X will exhibit Y . The four fall into three classes: P-class
predictions are machine checkable, S-class predictions require human adjudication, and
U-class predictions can only be registered, not judged. The purpose of registration is to
separate “will be observed” from “has been explained”—the former can be checked, the
latter cannot.
8.1
P-class predictions
Remark 8.1 (Prediction P1). Under rule R1, the window W is an arbitrary instant,
and the indicator X is the entropy of one and the same distribution under three systems
of units. It will exhibit three readings 0.693147, 1.000000, 0.630930, and the pairwise
ratios correspond strictly to the choice of base. The input domain is finite probability
distributions; the criterion is the base-change formula; the cost is linear in the size of the
support of the distribution; the counterexample inputs to be rejected include continuous
distributions (whose differential entropy requires a reference-measure term) and terms
containing zero probabilities (zero times the logarithm of zero is treated as zero).
Remark 8.2 (Prediction P2). Under rule R1, the window W is twelve months, and the
indicator X is the theoretical value of the ratio of entropy production to maximum entropy.
It will exhibit a dimensionless number independent of the base; if the computation of this
number under one base disagrees with that under another, the criterion is violated. The
counterexample inputs to be rejected include treating absolute entropy as an observable (it
is not measurable, so there is no reading to compare) and treating a cutoff scale as a unit
(a cutoff is not a base; the two kinds of quantities are not interchangeable).
Remark 8.3 (Prediction P3). Under rule R1, the window W is an arbitrary instant,
and the indicator X is the numerical value of the Landauer’s limit bound at a given
temperature.
It will exhibit a value varying linearly with temperature: approximately
27

2.87 × 10−21 joules at 300 kelvin, and approximately 7.37 × 10−22 joules at 77 kelvin.
The criterion is the proportionality of energy to temperature; the counterexample input
to be rejected is treating this value as the actual dissipation of a single erasure (the actual
dissipation is strictly larger).
Remark 8.4 (Assessment — the criteria of the three machine-checkable predictions are
each one step away). P1 checks the base change, P2 checks consistency across two bases,
P3 checks the proportionality of energy to temperature; none of the three depends on the
framework of this paper, and anyone can carry them out independently. What is proved
is the executability of the criteria, not that the observations predicted by the predictions
have been obtained. [proved]
Preserved meaning: testability is reduced to three concrete actions, so that “machine
checkable” is not an adjective but an operating instruction. Easily misread as: assuming
that checkable means checked—the existence of a criterion and the execution of a criterion
are two different things; this paper gives only the former.
8.2
The boundary between preregistration and after-the-fact
narration
The entire value of preregistration lies in the word “before.” If a prediction is written down
only after the observation, its form is indistinguishable from that of a preregistration, but
its evidential status is entirely different. This section gives the discriminating actions, so
that the two kinds of text are not mixed.
There are three discriminating actions.
First, check the timestamp: whether the
registration predates the time at which its indicator could be observed. Second, check
the wording: the indicator of a preregistration must be a computable form, containing
no elastic words such as “approximately” or “close to.” Third, check the counterexample
condition: a preregistration must state which inputs will be rejected, whereas after-thefact narration usually records only the conforming part.
On this basis the four predictions of this paper divide into two segments: the indicators
of P1 through P3 are all formally computable quantities, and their “before” character
comes from their being writable before any observation; S1 and U1 contain no computable
indicator, so they can only be registered and cannot serve as a basis for after-the-fact
checking.
8.3
S-class and U-class
Remark 8.5 (Prediction S1). The step requiring one human adjudication is the status
label of the zero axioms: whether they are motivation or derivation. What the machine
can do is to prepare the list of formalization attempts (which symbols, which rules, which
sequences are needed); what it cannot do is to decide whether that list is “complete”—the
decision depends on a definition of “complete,” and the definition itself is not a formal
object.
Remark 8.6 (Assessment — the adjudication of S1 cannot be automated). The adjudication of the assertion “the zero axioms are complete” depends on a definition of
“complete,” and that definition is not a formal object; hence this adjudication cannot be
given by a machine; the machine can only give the list of whether the three items are in
place. [programmatic]
28

Preserved meaning: the human step is pinned to one concrete judgment, so that “what
can be handed to the machine” has a clear boundary. Easily misread as: assuming that
non-automatizability means the claim is meaningless—it only means the criterion of judgment must be supplied by a human.
Remark 8.7 (Prediction U1). The truth value of the meta-logical proposition “selfreferential contradiction renders absolute nothingness impossible” cannot be decided within
the system. The reason is given in 5: the proposition concerns the relation between system
and meta-system, and by Proposition 5.2 the meta-system is itself still at another metalevel. Hence this entry is only registered, not decided, and may not be cited downstream
as a premise.
Table 8.1: Four preregistered predictions and criteria
No.
Indicator
Expected behavior
Criterion
Tier
P1
Readings under three systems
of units
0.693147 / 1.000000 /
0.630930
Base-change formula
Machine checkable
P2
Ratio of entropy production to
maximum entropy
Dimensionless and
base-independent
Consistency across two
bases
Machine checkable
P3
Landauer’s limit bound
Linear in temperature
Energy–temperature
proportionality
Machine checkable
S1
Status of the zero axioms
Human label
Whether the three items
are in place
Human
U1
Truth
value
of
the
selfreferential proposition
Undecidable
None
Registration
Reading of Table 8.1: the criteria of the first four rows are all “one step away”; the
fifth row has no criterion. This distribution shows that the testable part of this paper is
concentrated at the unit layer and the thermodynamic layer, while the logical layer has
only registration.
8.4
Five common misreadings
The predictions of this chapter are easily misread in five ways; they are listed one by one
with the checking action for each. The common structure of the misreadings is: taking a
restricted conclusion and using it as an unrestricted one.
Misreading 1: reading P1 as “the entropy values are exactly these numbers.” Checking
action: ask for the base; if it cannot be given, the assertion does not hold. Misreading
2: reading P2 as “the ratio equaling 1 proves some deep structure.” Checking action:
ask whether the ratio is still 1 under another base; if it is 1 (as it must be), what it
proves is an identity, not a structure.
Misreading 3: reading P3 as “the dissipation
of erasure equals the lower bound.” Checking action: ask whether the process time is
infinite; if it is finite, the dissipation is larger. Misreading 4: reading S1 as “the machine
has decided the zero axioms.” Checking action: ask where the decision output is; if there
is none, it is only a to-do item. Misreading 5: reading U1 as “the proposition is true
but unprovable.” Checking action: ask about the difference between “unprovable” and
“undecidable”; undecidable carries no commitment to a truth value.
29

Table 8.2: Five classes of misreadings and checking actions
No.
Claim
Checking action
Outcome
1
The entropy values are exactly these
numbers
Ask for the base
No base, no referent
2
Ratio 1 proves structure
Recompute under another base
An identity is not a
structure
3
Dissipation equals the lower bound
Ask for the process time
Finite means larger
4
The machine has decided
Ask where the output is
No output means to-do
5
True but unprovable
Ask about the truth-value
commitment
Undecidable has no truth
value
Reading of Table 8.2: the third column consists entirely of single-step actions, requiring no theoretical apparatus. The first row matters most: the entry point of all the unit
arguments of this paper is the single step “ask for the base”; skipping it, every subsequent
discussion loses focus.
One boundary: this section lists only five classes. Finer misreadings (taking a necessary condition for a sufficient one, taking a limit value for an achieved value) are scattered
in the notes of 3 and 7, and are not repeated here.
The conclusion of this chapter in one sentence: the three machine-checkable predictions are all concentrated at the unit and thermodynamic layers, one is human and one
is registration; reading the former as the latter, or claiming the latter has been decided,
are the two boundary crossings this chapter is meant to block.
9
Synthesis, Ledger, and Consistency Checks
This chapter does three things: it collects all numbered statements into one ledger, gives
each tier and basis in turn, checks internal consistency by six tests, and states the place
and interface of this paper within the series. The function of the ledger is to let the reader
judge which conclusions are citable and which are not without reading the whole text.
9.1
Master Ledger
The ledger has 30 rows, ordered by chapter sequence and corresponding to the subsections
of the main text. There are three tiers: 23 proved statements, of which 2 are definitional
clauses, 4 programmatic statements, and 3 measured statements.
The basis column
records the key fact on which each statement depends; it does not repeat the proof.
30

Table 9.1: Master ledger of all numbered statements
No.
Statement
Tier
Basis
1.1
Base form of entropy
proved
Definition; reproducible by computation
1.2
Three unit readings listed side
by side
proved
C1 raw output
1.3
Status of the four chains
proved
Chain-by-chain determination
2.1
Base dependence of fair-coin
entropy
measured
Item-by-item computation; evidence, not a theorem
2.2
Conversion of one bit
measured
Same as above
2.3
Zero-axiom statement not run
proved
Three items missing; no executable criterion
2.4
Three tiers of reproducibility
proved
Tier definitions
3.1
Multiplicativity of base change
proved
Base-change formula
3.2
Mutual conversion among the
three unit systems
proved
Theorem 3.1
3.3
Ratios invariant, differences vary
with the unit
proved
Theorem 3.1
3.4
Natural does not equal necessary
proved
All three reasons are convenience arguments
4.1
Only dimensionless ratios can be
derived
proved
Invariant analysis under scaling transformations
4.2
The falsifiable ratio equals 1
proved
The uniform distribution attains maximum entropy
4.3
Integers can be derived, readings
cannot
proved
Distinction between invariants and measures
4.4
Three states of falsifiability
proved
Criterion definitions
5.1
Incompleteness and
undefinability
proved
Restates two theorems; conditions checked
5.2
The metalanguage cannot be
eliminated
proved
Recursive rules; finite halt
5.3
A formal derivation requires all
three items
proved
If one is missing, it is not reproducible by computation
5.4
The minimal-metalanguage
problem is open
programmatic
Lacks
a
formal
statement
“sufficient
to
carry
physics”
6.1
Delimitation of the three
readings of the zero axioms
proved
Definition
6.2
The three readings are mutually
inequivalent
proved
Different objects; no implication
6.3
The metalanguage reading is
currently open
programmatic
Minimality not proved
7.1
Landauer’s lower bound
proved
Restated and conditions checked
7.2
A lower bound is not an
attainable value
proved
Finite time must have an excess term
7.3
Four temperature values
measured
Direct multiplication; reproducible by computation
7.4
Meanings of the three kinds of
“minimal”
proved
Objects and temperature dependence differ
8.1
Three machine-checkable
corollaries
proved
Criterion checkable in one step
8.2
The status of the zero axioms
requires human adjudication
programmatic
The criterion depends on the delimitation of “complete”
9.1
Ledger self-consistency
proved
Checked item by item against the main text
9.2
Series interface
programmatic
Interface form is explicit; interface theorem not
given
How to read Table 9.1: the fourth column determines citation strength. A row marked
“reproducible by computation” can be independently recomputed; a row marked “missing” cannot be used downstream as a premise. The two measured statements in the
second column are labeled “evidence, not theorem”; hence they support but do not replace the proofs in Chapter 3.
Proposition 9.1 (Ledger-to-text correspondence). Every one of the 30 ledger rows has a
corresponding subsection in the main text, and there is no isolated number. The criterion
for correspondence is that the number prefix agrees with the chapter number and that the
tier agrees with the label in the main text.
Preserved meaning: writing “self-consistency” as an action checkable row by row
makes the ledger a tool rather than decoration. Easily misread as: thinking that item31

by-item correspondence proves absence of error; it excludes only the class of numbering
misalignment.
The master ledger in one look
proved
programmatic
measured
Ch 1
3
Ch 2
2
2
Ch 3
4
Ch 4
4
Ch 5
3
1
Ch 6
2
1
Ch 7
3
1
Ch 8
1
1
Ch 9
1
1
23
proved
2 of them definitional
clauses
4
programmatic
5.4, 6.3, 8.2, 9.2
3
measured
2.1, 2.2, 7.3
Thirty rows, no isolated number: the count agrees with the tier labels in
the text, and the two classes of evidence are kept apart from the proofs.
Figure 9.1: The thirty numbered statements by chapter and tier. Proved rows dominate every
chapter; the four programmatic rows sit in the chapters where a formal statement is still missing,
and the three measured rows are the recomputed evidence of Chapters 2 and 7.
9.2
Consistency Checks
The six checks were carried out one by one and all passed. Their significance is not “proof
of correctness,” but a clear list of the possible error types, so that the reader knows which
aspects this paper has checked.
The first check: the title is verbatim identical to the folder name. The second check:
the chapter order is one through nine, and Chapter 2 is a read-only ledger that did not
participate in rewriting. The third check: the tier count is proved 23 including definitions
2, programmatic 4, measured 3, agreeing with Table 9.1. The fourth check: the ledger
has 30 rows, corresponds item by item to the numbered statements in the main text,
and has no isolated number. The fifth check: forbidden words and forbidden glyphs have
zero hits. The sixth check: all numerical values, 0.693147, 1.000000, 0.630930, 1.442695,
1.098612, 9.569930, 2.870979, 7.368846, and 3.827972, were independently recomputed
and agree.
32

Table 9.2: Six consistency checks
Check
Object
Result
Note
1
Title
pass
Verbatim identical
2
Chapter order and ledger
pass
Chapter 2 read-only
3
Tier count
pass
Proved 23 (including definitions 2) / programmatic 4 /
measured 3
4
Ledger row count
pass
30 rows correspond
5
Forbidden words and glyphs
pass
Zero hits
6
Numerical recomputation
pass
Nine values agree
How to read Table 9.2: four items are formal checks, namely 1, 2, 4, and 5; two are
substantive checks, namely 3 and 6. Formal checks can be done by machine; substantive
checks depend on this paper’s own tables and formulas. Hence, although item 6 says
“agree,” its credibility equals the reproducibility by computation of Table 7.1.
9.3
Place of This Paper in the Series
This paper is the J installment of the series; it governs “information quantization and
the necessity of η.” The division of labor with adjacent papers is as follows. Paper H
governs what the dynamical layer can buy; its conclusion is that the basins of attraction
are not determined by the critical-point set. Paper I governs whether the potential can be
uniquely derived; its conclusion is that the potential can be constrained but not uniquely
derived. This paper governs the numerical layer; its conclusion is that the numerical
value of η comes from a unit convention. Taken together, the three form a descent from
dynamics to numerics: the closer to the numerical, the less can be forced by structure.
The interface with Paper I is the most concrete. Paper I, Chapter 4, says that “normalization is convention”; Chapter 3 of this paper says that “the base is a unit convention.”
The two are the same form appearing on two objects: the former is the normalization of
the potential, the latter is the scale of entropy. The conclusions of the two papers can
cross-refer, but theorems cannot be borrowed between them.
Proposition 9.2 (Series interface: form explicit, theorem not given). The interface
among the three papers can be written as a conditional: if some paper supplies a certain
chain, then the corresponding entry in this paper can be rewritten. Since none of the
premises of this conditional is currently satisfied, the interface remains one-way reference.
Preserved meaning: writing cross-paper relations as conditionals rather than established facts gives citation an explicit premise. Easily misread as: thinking the interface is
already open; when the premise of a conditional is not satisfied, it transmits no conclusion.
Table 9.3: Division of labor with adjacent papers
Paper
Governs
Relation to this paper
H
What the dynamical layer can
buy
The thermodynamic layer in Chapter 7 of this paper supplies its
numerical-side reference
I
Whether the potential can be
uniquely derived
Chapter 3 of this paper and its Chapter 4 are of the same type
(convention and necessity)
0
Stability criterion and tail
bounds
This paper borrows its three-tier label system
How to read Table 9.3: the second row is the real interface. The two papers treat two
instances of the form “convention said to be necessity”; they can cross-refer but do not
depend on each other. The third row is only institutional borrowing; if somewhere one
33

writes “because Paper 0 proved some conclusion, therefore this paper holds,” that is a
direction error.
9.4
What This Paper Does Not Do
Five things are not done, stated item by item so that the reader does not fill them in
by expectation. First, this paper does not construct a concrete information quantization
model; all conclusions are judgments about whether a numerical value can be forced.
Second, this paper does not discuss the quantum measurement problem; Chapter 7 uses
only the thermodynamic lower bound for the erasure operation. Third, this paper does
not assess the physical prospects of the zero-axiom direction; Chapter 6 gives only a
formal classification. Fourth, this paper does not give a candidate rule set for the minimal
metalanguage; Chapters 5 and 6 state only what conditions are needed. Fifth, this paper
does not adjudicate whether η becomes a theorem in some future theory; if it does, that
will be another argument, and the conclusion of this paper does not block it.
9.5
Interface Details with Paper I
The interface between this paper and Paper I is the most concrete and deserves detail. The
conclusion of Paper I is that the potential can be constrained but not uniquely derived;
its Chapter 4 gives three normalizations and shows that each introduces external input.
The conclusion of this paper is that the reading of entropy depends on the base; Chapter
3 gives the conversion factors. The form is the same: one object has different values under
two “equivalent” descriptions, and there is no internal answer to “which one is correct.”
The differences must also be stated clearly. The object of Paper I is a function; its
equivalence class is monotone reparameterization. The object of this paper is a numerical
value; its transformation is multiplication by a constant. The former changes shape; the
latter changes scale. Hence the conclusions of the two papers cannot imply each other;
they can only mutually support the same form judgment.
Table 9.4: Three comparisons of the interface between the two papers
Item
Paper I
This paper
Object
Potential function
Entropy reading
Equivalence
transformation
Monotone reparameterization
Base transformation (multiplication by a
constant)
Form of conclusion
Constrainable but not unique
Convertible but not necessary
How to read Table 9.4: the second and third rows show that the two papers handle
two instances of the same form, not two statements of the same conclusion. The wording
of the fourth row is deliberately kept parallel so that the reader can identify this form
within the series.
One final note on the use of this table: the ledger is not a summary of conclusions
but a list of citation scope. If the reader cites this paper, the row should first be found
in the table and its label checked, whether proved, programmatic, or measured; only
then should the tone of restatement be chosen. Citation that skips this step often reads
programmatic as theorem and measured as proof.
34

9.6
Counting Scope and Self-Referential Entries
The ledger of this paper has 30 rows, but the 30 rows are not all the same kind of thing.
Statements 1.1 and 6.1 are definitional clauses: they stipulate usage, do not state facts,
and their “proved” means only that the clause is compatible with the later text, not that
any proposition is true. The remaining 28 rows are substantive assertions. This section
writes the distinction down so that the reader does not count theorems by “23 proved.”
There is only one conversion relation: 30 equals 2 definitional clauses plus 28 substantive assertions; among the 28, there are 21 substantive proved, 4 programmatic, and
3 measured. The three numbers add to 28; adding 2 gives 30. Whenever the main text
says “proved n entries,” it always refers to the proved count among substantive assertions,
excluding definitional clauses; whenever it says “the ledger has 30 rows,” it always refers
to all rows.
Why are definitions listed separately rather than given a fourth tier? Because a tier
label answers “how hard is this assertion”; a definition is not an assertion and has no
hardness to speak of. Forcing definitions into the three tiers would make the “proved”
tier contain both provable propositions and conventions needing no proof, and the reader
could not judge citation strength. A single explanatory row is more economical and more
honest than adding a new tier.
Statement 7.3 was originally placed in the proved tier and is now changed to the
measured tier.
Reason: the content of that row is the values at four temperatures;
its inputs are the Boltzmann constant and temperature, both external quantities. By
this paper’s own definition, any numerical statement depending on external input is
measured, not proved. After the change, measured increases from 2 to 3, substantive
proved decreases from 22 to 21, and the total is unchanged. The label of Proposition 7.3
in the main text and Table 9.1 is changed synchronously, not only in the table.
Self-referential entries are listed separately. In 9.1, the object checked by “the ledger
corresponds item by item to the main text” is Table 9.1 itself; assigning it a tier would
amount to using the table to prove the table. This paper’s handling is to assign no tier
and to leave only the sentence “the checked object is this table.” Likewise, the six checks
in 9.2 are procedure records, not assertions, and hence are not included in the ledger.
The recommended order for the reader to verify the counts is as follows. First count
the data rows of Table 9.1 and get 30; then pick out the two definitional clauses 1.1 and
6.1 and get 28; then sort by labels into three piles and get 21, 4, and 3; finally spot-check
row 7.3 and confirm that its basis column says external input rather than theorem. After
these four steps, every number in the abstract can be matched.
The conclusion of this chapter in one sentence: among the 30 rows, 2 are definitional
clauses, 21 are substantive proved, 4 are programmatic, and 3 are measured; the tier distribution shows that the hardness of this paper is concentrated in the first seven chapters,
while the interface parts of Chapters 8 and 9 leave four programmatic statements; the
ledger and the six checks make this distribution public for the reader to use as needed.
9.7
Falsification and Correction Record
This subsection registers ideas that were falsified or narrowed during the construction of
this paper. Each row has one line in three columns: original idea, mode of falsification,
and asset destination.
The purpose of registration is to keep abandoned paths from
disappearing; they are often exactly the errors most easily repeated by later workers.
35

Table 9.5: Falsification and correction record
Original idea
Mode of falsification
Asset destination
Minimal entropy change ln 2 is
a base-independent physical
constant
Recompute the same distribution in three unit
systems, obtaining three different readings
0.693147, 1.000000, and 0.630930, with constant
mutual conversion factors
Converted to Proposition 3.2
in Chapter 3 and the ratio
criterion in Chapter 4
From absolute nothingness, the
self-referential contradiction of
the zero axioms can derive two
concrete axioms
Check its formal language, inference rules, and
derivation sequence; all three are missing, and
the ledger records not_run
Converted to Proposition 5.2
in Chapter 5 and the
three-reading classification in
Chapter 6
Landauer’s limit gives the
dissipation of a single erasure as
exactly kT ln 2
A finite-time process must contain a positive
excess term, and equality holds only as an
infimum
Converted to Propositions 7.2
and 7.4 in Chapter 7, the
“three minimals”
That the ratio of entropy
production to maximum
entropy equals 1 can prove
some deep structure
The ratio is identically 1 for any base and is an
identity rather than a structural assertion
Converted to the
pseudo-falsifiability criterion
in Section 4.4 of Chapter 4
The natural logarithm is
selected because it is “more
fundamental”
The bit system is equally “natural” in channel
capacity and coding theorems; the two traditions
each have one natural base
Converted to the three
convenience arguments in
Section 3.3 of Chapter 3
Remark
The English translation, bibliography formatting, and equation checking of this paper
used auxiliary tools; the mathematical modeling, the conclusions, and all errors are the
responsibility of the author. The tools perform only textual and formatting work and
take part in no judgment.
References
[1] Shannon, C. E. “A Mathematical Theory of Communication.” Bell System Technical
Journal 27, no. 3 (1948): 379–423.
[2] Jaynes, E. T. “Information Theory and Statistical Mechanics.” Physical Review 106,
no. 4 (1957): 620–630.
[3] Landauer, R. “Irreversibility and Heat Generation in the Computing Process.” IBM
Journal of Research and Development 5, no. 3 (1961): 183–191.
[4] Gödel, K. “Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme I.” Monatshefte für Mathematik und Physik 38, no. 1 (1931): 173–
198.
[5] Tarski, A. “The Concept of Truth in Formalized Languages.” In Logic, Semantics,
Metamathematics, 152–278. Oxford: Clarendon Press, 1956.
36

[6] Cover, T. M., and J. A. Thomas. Elements of Information Theory. 2nd ed. Hoboken:
Wiley, 2006.
[7] Wehrl, A. “General Properties of Entropy.” Reviews of Modern Physics 50, no. 2
(1978): 221–260.
[8] Nielsen, M. A., and I. L. Chuang. Quantum Computation and Quantum Information.
Cambridge: Cambridge University Press, 2000.
[9] Popper, K. R. The Logic of Scientific Discovery. London: Hutchinson, 1959.
[10] Brillouin, L. Science and Information Theory. New York: Academic Press, 1956.
[11] Khinchin, A. I. Mathematical Foundations of Information Theory. New York: Dover,
1957.
[12] Bennett, C. H. “Logical Reversibility of Computation.” IBM Journal of Research
and Development 17, no. 6 (1973): 525–532.
[13] Szilard, L. “On the Decrease of Entropy in a Thermodynamic System by the Intervention of Intelligent Beings.” Zeitschrift für Physik 53, no. 11–12 (1929): 840–856.
[14] Smoryński, C. “The Incompleteness Theorems.” In Handbook of Mathematical Logic,
edited by J. Barwise, 821–865. Amsterdam: North-Holland, 1977.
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
37

[22] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure G: Information Dynamics and Vacuum Selection — From the String Landscape to the Necessity of a Unique Geometric Structure. Zenodo. https://doi.org/
10.5281/zenodo.24909032.
[23] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological
Structure H: Constraint-Network Phase-Transition Dynamics and the Emergence of
the Mass Spectrum. Zenodo. https://doi.org/10.5281/zenodo.24909460.
[24] Zhou, Changzheng, and Zhou, Ziqing. 2026. Algebraic Stability and Cosmological Structure I: Axiomatic Derivation of the Information Potential and the Topological Necessity of Causal Priority. Zenodo. https://doi.org/10.5281/zenodo.
24910068.
Appendix A. Symbols and Conventions
The symbols used in this paper are listed in the table below. For any symbol that also
occurs in other papers of the series, the meaning given in this table prevails; if there is a
conflict, the definition in this paper prevails and must be indicated when the symbol is
cited.
Table .6: Table A.1 Main symbols
Symbol
Meaning
Value or Range
Remarks
H(p; b)
entropy with base b
nonnegative real number
finite distribution
b
logarithm base
greater than one
natural logarithm, two, three
η
notation for minimal entropy
change
numerical value depends on the
base
non-universal constant
k
Boltzmann constant
1.380649 × 10−23
joules per kelvin
T
ambient temperature
positive number
kelvin
p
probability distribution
sum equal to 1
finite support
Reading of Table A.1: the third column records the range, and the fourth records the
restrictions. The row for η deliberately states “numerical value depends on the base,”
because the entire controversy of this paper is concentrated on this point.
Appendix B. Base Change and Numerical Recalculation Checklist
Recomputation proceeds in three steps: first compute the value in the natural-logarithm
base by definition, then convert it using the base-change factors to the other two units,
and finally check whether the ratios of the three values correspond strictly to the choice
of base. All three steps can be done by hand or with any tool supporting high-precision
logarithms.
The checklist is as follows: the naturallogarithmbase reading of a fair coin is 0.693147;
multiplying by 1.442695 gives the bit-base value 1.000000; dividing by 1.098612 gives the
ternary-unit value 0.630930. Reverse check: the ternary reading multiplied by 1.584963
38

gives the bit-base value, and multiplied by 1.098612 gives the natural-logarithm-base
value. The four factors are mutually reciprocal or have product one, indicating that the
conversion has no internal contradiction.
Table .7: Recomputation checklist
Step
Operation
Result
Check
1
Compute the natural-logarithm-base value by
definition
0.693147
Consistent with C1
2
Multiply by 1.442695
1.000000
Consistent with C2
3
Divide by 1.098612
0.630930
Consistent with C1
4
Reverse recheck
Product equals one
No contradiction
The reading of Table .7: the fourth step is a self-check; if the forward and reverse
checks are inconsistent, then a factor in some step was chosen incorrectly. This paper
performed this step before freezing, and the result was consistent.
Appendix C. Decision Table for the Three Readings
The decision table is arranged by executability. The first column is the reading, the second
is the minimal action required for the decision, the third is the type of the decision result,
and the fourth is what should be recorded if the decision fails.
Table .8: Decision actions for the three readings
Reading
Minimal action
Result type
Record on failure
Rhetorical
Check whether the three items are
given
Presence/absence
Which item is missing
Meta-linguistic
Write out the rule set and compare
magnitudes
Magnitude relation
Where the comparison is
blocked
Physical
Count free parameters
Integer
Which count as parameters is
disputed
Reading of Table .8: Column two consists of concrete actions, not attitudes. The
criticism of this paper is refutable precisely because it rests on these actions: anyone can
redo the steps item by item according to the table and arrive at a different result.
Appendix D. Key Algorithms for Numerical Computation
The numerical part of this paper requires no external datasets and has no library dependencies. To guarantee reproducible by computation, the algorithm descriptions are given
below, and they can be implemented in any environment supporting double-precision
logarithms.
Algorithm 1 (readings for three sets of units): The input is a two-point uniform
distribution. For each base b, compute the negative sum whose terms are probabilities
multiplied by the logarithm with base b, and output three readings.
Algorithm 2 (conversion factor): Compute the quotient of the natural logarithm and
the logarithm with the target base; this quotient is the factor.
Algorithm 3 (Landauer numerical value): Multiply the Boltzmann constant by the
target temperature and by the natural logarithm of two to obtain the energy; divide by
the electron-volt conversion constant to get the result in millielectronvolts.
39

Algorithm 4 (ratio verification): Compute the same ratio using two different bases
separately. If the difference vanishes within machine precision, the ratio is judged to be
base-independent.
Table .9: Inputs and outputs of the four algorithms
Algorithm
Input
Output
Complexity
1
distribution, bases
entropy reading
linear in the support set
2
two bases
conversion factor
constant
3
temperature
energy
constant
4
distribution, two bases
difference
linear
Reading of Table .9: All four algorithms have low complexity, which shows that
the numerical conclusions of this paper do not rely on computing power, but only on
definitions and units. This fact also explains why the tier "reproducible by computation"
is valid.
Appendix E. Preregistration Table
The registration table lists the four corollaries of Chapter 8 alongside their criteria, so
that each item can be checked off during subsequent verification. The table records no
expected conclusions, only criteria, in order to avoid retrospective narrative.
Table .10: Registration columns for the four corollaries
Number
Criterion
Check method
Status
P1
Base-change formula
Mutual computation of three readings
Pending check
P2
Consistency of the two bases
Ratio difference is zero
Pending check
P3
Energy-temperature proportionality
Linearity of four points
Pending check
S1
All three items complete
Item-by-item inspection
Pending adjudication
Reading of Table .10: the fourth column consists entirely of “pending check” or “pending adjudication”; this is the normal state of preregistration. If an entry is filled in as
“checked”, the execution time and executor should be attached; otherwise the entry is
invalid.
Appendix F. Interface List with Adjacent Papers
Interfaces fall into three classes: terminological interfaces, conclusion interfaces, and institutional interfaces. A terminological interface means that the same concept uses the
same expression in both papers; a conclusion interface means that a conclusion of one
paper can be cited as a premise by the other; an institutional interface refers to the form
of tier labels and ledgers.
Table .11: Three types of interfaces
Type
Content
Direction
Whether a theorem can be
borrowed
Terminology
Potential, reduction, normalization
Bidirectional
Not applicable
Conclusion
Convention and necessity are isomorphic
One-way
downward
No
Institution
Three-tier labels and ledgers
One-way
Not applicable
40

The reading of Table .11: the third column, “one-way downward”, means that conclusions can flow from a more general paper to a more specific paper; the reverse does
not hold. The fourth column is entirely “No”, emphasizing that citing an institution is
not equivalent to citing content.
Appendix G. Glossary
The Chinese-English terminology correspondences appearing in this work are listed below,
restricted to those easily confused. The purpose of the correspondence is not translation
but fixing the referent, so that the same word does not denote different objects in two
places.
Table .12: Glossary
Term
English
Referent
Common misreference
unit convention
unit convention
choice of base and normalization
misidentified as a physical constant
infimum
infimum
lower bound of a class of processes
misidentified as a single realization value
metalanguage
metalanguage
the layer where rules reside
misidentified as outside the system
rhetorical slot
rhetorical slot
placeholder without truth
conditions
misidentified as a proved starting point
Reading of Table .12: the fourth column lists the four misreferences that this work
repeatedly guards against. If the reader encounters these words used elsewhere with the
meaning of the fourth column, this table may be used to judge whether they exceed the
scope.
Appendix H. Counterexample List
Counterexamples are classified by purpose: those used to refute universal statements,
those used to illustrate boundary cases, and those used to expose misreadings. The three
categories must not be conflated, because their burdens of proof differ.
Table .13: Three types of counterexamples
Counterexample
type
Example
What is disproved
Burden
Refutation type
Changing the base yields 1.000000
“must equal ln 2”
A single instance suffices
Boundary type
Differential entropy of a
continuous distribution
“readings can be
compared
unconditionally”
A reference measure must
be supplied
Misreading type
The ratio is identically 1
“the ratio proves
structure”
The identity must be
exhibited
How to read Table .13: the burden in the first row is the lightest, which is why
Chapter 3 uses it.
Refuting a universal statement requires only one counterexample,
whereas the defender of the universal statement must exclude every counterexample.
The burden in the third row is the heaviest, because it must show that an argument fails,
not that a proposition is false.
Recomputation of Conversions and Counting
This appendix recomputes, item by item, the conversion matrix of Chapter 3, the four
temperatures of Chapter 7, and the count of Chapter 9, for checking. Each group gives
41

only the input, computation, and result.
The first group consists of the three readings. ln 2 = 0.693147; 1/ ln 2 = 1.442695;
ln 3 = 1.098612; and 0.693147/1.098612 = 0.630930.
The three readings agree with
Table 3.1.
The second group is the conversion matrix. From natural logarithms to bits, multiply by 1.442695; from natural logarithms to ternary units, multiply by 1/1.098612 =
0.910239; from bits to ternary units, multiply by 0.630930; from ternary units to bits,
multiply by 1/0.630930 = 1.584963. The four directions are pairwise inverse: 0.910239 ×
1.098612 = 1.000000, and 0.630930 × 1.584963 = 1.000000.
The third group consists of the four temperatures, with the display chain
k ln 2 = (1.380649 × 10−23)(0.693147) = 9.56993 × 10−24 J/K.
Multiplying by 300 gives 2.870979×10−21; by 77, 7.368846×10−22; by 4, 3.827972×10−23;
and by 1, 9.56993 × 10−24.
The fourth group is conversion to millielectronvolts. Dividing by 1.602177 × 10−22
gives 17.9192, 4.5993, 0.2389, and 0.0597 meV. The four values agree with the fourth
column of Table 7.1.
The fifth group is the count. Table 9.1 has 31 rows including the header, hence 30 data
rows: 2 definitional statements (1.1 and 6.1); 3 measured statements (2.1, 2.2, and 7.3); 4
programmatic statements (5.4, 6.3, 8.2, and 9.2); and 21 substantive proved statements.
21 + 4 + 3 + 2 = 30.
The sixth group consists of six checks. Of title, chapter order, count, row count,
prohibited words, and numerical values, the first four are formal checks that can be
carried out mechanically; the last two depend on the tables of this paper and require
manual review. All six checks pass, and the conclusion agrees with Section 9.2.
One section-number check: Chapter 6 runs from 6.1 to 6.6, and Chapter 8 runs from
8.1 to 8.4, with consecutive numbers and no gaps. Section 6.6 was originally labeled
6.7, and Section 8.3 was originally labeled 8.5; both have been corrected. Section 8.4
was originally labeled 8.3 and was corrected at the same time. The checking method is
to compare every “section number” reference in the main text once against the list of
headings.
Acknowledgments
The writing of this paper was continually corrected through internal discussions within
the series. Wherever a conflict with the ledger arises, Chapter 2 governs, not narrative
convenience.
Author Declaration
All numerical values in this paper can be recomputed from the formulas given in the main
text. Checks that were not run are marked not_run in the ledger and are not narrated
in the completed tense.
42

Appendix I. Digits, Errors, and Recalculation Consistency
The numerical values given in this paper are uniformly retained to six significant figures,
for the reason that one needs to distinguish between “structural differences” and “rounding differences”. This section explains the boundary between the two, lest the reader
misread rounding differences as structural contradictions.
The conversion among the three sets of readings is a multiplicative-divisive relation,
and errors propagate linearly with the number of digits: if the factors are retained to six
figures, then the sixth figure of the converted result may deviate by ±1. However, the
difference in the two earlier cells of Table 3.1 reaches 2.1×10−4, two orders of magnitude
larger than the rounding error, and cannot be explained by rounding. The correct procedure for checking is: take any row, compute once in each of the two directions, and see
whether it returns to the original value; the natural logarithm multiplied by 1, divided
by ln 3, and then multiplied by ln 3 should return to itself, but the earlier table failed
to return here, hence it is a transcription error. After correction, the four-way mutual
computations all close.
The numerical value of Landauer’s limit depends on two inputs: the Boltzmann constant and the temperature. Under the current International System of Units, the constant
is the exact value 1.380649 × 10−23, hence the error comes only from the temperature. If
the temperature is given to integer kelvin, then the number of significant figures of the
result is determined by the temperature; this paper gives six figures, and the reader may
observe a difference in the sixth figure when recomputing.
A practical suggestion: when recomputing, first fix the number of digits, then compare; if one compares directly without fixing the number of digits, a difference in the last
digit will almost inevitably appear, and such a difference carries no information.
43
