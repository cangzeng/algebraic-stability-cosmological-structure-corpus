# ANCHORING.md — citation format for algebraic-stability-cosmological-structure-corpus

This repository is citation material for `cangzeng/agent-math-ledger`. A register row
cites INTO this corpus; this corpus never points back. Status always lives in the register
(VERIFIED / FALSIFIED / SUSPENDED).

## Citation shape

```text
algebraic-stability-cosmological-structure-corpus/QUESTIONS.md@<40-hex-commit-sha>:"AS-01"
```

The PDF is the authoritative source. `QUESTIONS.md` is the mined locator. Any extracted
text is for localization only.

Volume-level strengthening:

```text
…/attachments/<volume file>@<40-hex-commit-sha>:"<quote-prefix>"
```

Adding a volume-level anchor is allowed; silently dropping the cell anchor is not.

## Cross-volume anchors

Anchors that cross volumes MUST carry the volume letter in the locator:

```text
A:AS-03
M:AS-22
E:AS-06
G:Measurement-8.1
```

A bare `AS-07` is ambiguous once two volumes both carry a cell with that number, and is
rejected as an anchor. The letters run `0, A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, P`;
`0` is a volume, not a wildcard.

## Discipline

- Readings are registered, never promoted.
- "Not detected" is never written as "nonexistent".
- A receipt closes a cell; it does not settle the surrounding paper.
- The volume's own claim ceilings are carried into every row's `translation_debt` or
  alignment layer.
- `η` is a homonym across volumes (M §9.5): quote it only with the qualifier
  "spectral asymmetry index" (M) or "information constant" (J).

## Known weakness, stated

An anchor into `QUESTIONS.md` proves the cell is filed here. It does not prove the cell is
the volume's own open item; that claim rests on the mining pass and is recorded as
`translation_debt` in each row. For volumes B, C, H, I, J, K, L, N, O, P and 0 there is no
numbered open-problem list in the volume at all — the cell is lifted from a named section
heading, and the locator says which. The PDF is attached by file and sha256, not by page:
the quote-prefix is the locator.
