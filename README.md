# algebraic-stability-cosmological-structure-corpus — 代数稳定性与宇宙结构系列语料仓 / Corpus and anchor material

**导航框 / Navigation frame**: this repository is CITATION MATERIAL for the
[agent-math-ledger](https://github.com/cangzeng/agent-math-ledger) register, not a
claim board. Every claim's status lives in the register
(VERIFIED / FALSIFIED / SUSPENDED). One-way dependency: register rows cite INTO this
corpus (`attachments/<file>@<commit-sha>:"<quote-prefix>"`); this corpus never points back.

**收录 / Contents**: the Algebraic Stability and Cosmological Structure series,
seventeen volumes 0 and A–P (Zhou Changzheng, Zhou Ziqing; English translations; each
volume's own acknowledgment notes that DeepSeek assisted translation, modelling and
literature review). The seventeen PDFs are in `attachments/`, byte-for-byte copies of
the files under
`F:\投稿\101\物理\555\0代数稳定性与宇宙结构RGO-D             reseachgate,github  没有   开放问题没有， 仓库没有`.

Each volume is separately deposited on Zenodo; the record numbers and DOIs are in
`DOIS.json`, and the deposit was checked byte-for-byte against the local files (see
"Honesty about the deposit" below).

## What is here

| file | what it is |
|---|---|
| `QUESTIONS.md` | thirty-three open items lifted from the volumes' own Boundaries / Open Problems / not_run registers, in three tiers |
| `AGENT-FACING.md` | the same thirty-three as receipt cells AS-01..AS-33: claim / input / operation / output / verifier / failure branch / weight / ETA |
| `ANCHORING.md` | the citation format rows use to point at this repository |
| `MANIFEST.txt` | sha256 of every file under `attachments/` — 17 PDFs plus 17 text tracks, 34 rows |
| `DOIS.json` | Zenodo record, DOI, byte size, md5 and sha256 per volume |

**双轨 / Dual track**: `attachments/<volume>.pdf` is the authoritative source;
`attachments/text/AS-<volume>.md` is a verbatim extraction (PyMuPDF) for localization only.
The text header records the PDF's sha256, so the two tracks are bound by hash. A quote
belongs in an anchor only if it appears in the text track; a quote that appears only in
one track is recorded as debt, and its anchor state is `filed`, not `verified`.

Naming note: the files keep their original published names rather than an `ATT-NN` scheme,
matching the four existing corpora in this account (`hopf-arithmetic-corpus`,
`negative-information-corpus`, `constraint-failure-corpus`, `semantic-grounding-corpus`).
The text track uses the series shorthand `AS-<volume>`, as `ladder-of-truncation-corpus`
uses `LT-<volume>` and `ai-verdicts-corpus` uses `AV-<volume>`.

The register holds the cells as `ROW-2026-0173..0205` after intake.

## The series' own honesty, preserved

The series is written as a **conditional channel**, not as an unconditional theorem set.
Its own claim ceilings are carried into this corpus without promotion. The series'
self-description, quoted from its own volumes:

- **0** states its capability boundary with three negative and two positive results, and
  says explicitly that it does not claim algebraic stability is the ultimate form of
  physics, nor that the Standard Model has been derived. Five pre-registered corollaries
  are labelled `[Proved]` / `[Programmatic]` item by item (P1, P2, S1, S2, U1).
- **A** writes down five Boundaries before any open problem, and orders its three open
  problems by *advanceability*, explicitly declaring that ordering fallible.
- **B** states that between the algebraic 3 and the physical chiral net number "there is
  no known computable map", and that the two theorems therefore cannot jointly force
  "the universe took 3".
- **C** states that it does **not** claim an isospectral pair exists, only that no known
  principle prevents its existence; its claim is marked `[Programmatic]`.
- **D** marks its open problem `[Programmatic]` and files an external ledger
  registration (rule R9 / window W9 / indicator X9 / expectation Y9, status `not_run`).
- **E** downgrades its own balance equation to explicit assumption **H2** (no index
  theorem generates it, no cited literature contains it) and reports the literature
  census that falsifies the class-wide claim `b2 ≥ 9`.
- **F** proves the failure of rigidity under the additivity theorem and locates the one
  genuine rigidity at the level of a mod-two invariant.
- **G** registers nine open items as `not_run` / open / to-be-recomputed, and fixes five
  anti-leakage blocking clauses between adjacent evidence layers.
- **M** declares "three is reachable, three is not forced", and names Question 9.3
  ("removal of the moduli") as the framework's true boundary and hardest question.
- **N, O, P** declare no open-problem list of their own; each closes by pointing to
  `agent-math-ledger`, `agent-physics-ledger` and `falsification-ledger` as the places
  where further open problems are registered.
- Every volume of the series carries the same acknowledgment: DeepSeek assisted the
  English translation, the mathematical modelling and the literature survey.

This corpus therefore registers **questions and anchors**, not settlements. A receipt
closes a cell in the register; it does not turn the surrounding paper into a theorem.

## Honesty about the deposit

Sixteen of the seventeen local PDFs are byte-identical to the Zenodo deposits of record
(same size, same md5). Volume **0** is **not**: local size and Zenodo size both equal
648649 bytes, but md5 differs (`88fb1db96908…` local vs `24278811610f…` deposited).
Byte comparison of the two files locates the entire difference in **68 bytes falling
inside the PDF `/CreationDate` and `/ModDate` metadata fields**; the body text is
identical. That is a metadata timestamp drift, not a content divergence, and it is
recorded here rather than smoothed over. `DOIS.json` carries the field
`byte_identical_to_zenodo` per volume for exactly this reason.

## A homonym the series asks to be cut

Volume M §9.5 registers that the symbol `η` carries two different referents in the
series: in J it is the conversion constant of information units (about 0.693); in M it is
the spectral asymmetry index, a rational number varying with link and representation.
M requires every citation to carry the qualifier ("spectral asymmetry index" or
"information constant") and never the bare symbol. This corpus repeats that requirement:
an anchor that quotes bare `η` across volumes is a defect of the anchor.

## What is deliberately not here

- **Any claim that a listed open problem has been solved.**
- **Page-number anchors.** The PDFs are attached by file and sha256; page numbers can shift.
- **A second copy of the register's status.** Status always lives in `agent-math-ledger`.
- **Invented numbering.** Volumes B, C, H, I, J, K, L, N, O, P and 0 have no numbered
  open-problem list in their own text. Where a cell is grounded in such a volume, the
  locator names the section and heading it was lifted from; no question number is
  fabricated for it.

## Citation

See `ANCHORING.md`. Short form:

```text
algebraic-stability-cosmological-structure-corpus/QUESTIONS.md@<40-hex-commit-sha>:"AS-07"
```

Cross-volume references carry the volume letter: `A:AS-03`, `M:AS-22`, `E:AS-06`.
