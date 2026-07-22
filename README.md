# HIVE-LRC: A Verifiable Human-AI Exploration of the Lonely Runner Conjecture at k = 13

This repository contains a preprint and its supporting materials for **HIVE-LRC**,
a verifier-linked human-AI research program on the Lonely Runner Conjecture in the
integer-speed formulation.

**The paper does not claim that LRC(13) is solved or refuted.** It reports scoped
mathematical results, a certified exact evaluator, and explicitly bounded negative
findings from an archived research program (gates D20 through D34).

- Author (accountable): **Lam Nguyen**, AI Officer, Real-time Robotics
- AI research collaborators (disclosed, not byline authors): **Sol** (ChatGPT 5.6
  Thinking), **Fable** (Claude Code agent). See
  [`AI_COLLABORATION_DISCLOSURE.md`](AI_COLLABORATION_DISCLOSURE.md).

## The problem

The Lonely Runner Conjecture, in the integer-speed formulation LRC(k), asks whether
every k-tuple of distinct positive integer speeds admits a time t at which every
runner is at distance at least 1/(k+1) from the origin modulo one. Computer-assisted
work establishes LRC(k) for k <= 12. The case **k = 13**, corresponding to fourteen
runners, is the first unresolved case, and is the target of this program.

## What the paper contributes

The program produced four scoped mathematical results and one certified algorithmic
result. All are stated with explicit scope; none resolves LRC(13).

1. **C0, a local orbit-content reduction.** Folded covers, squared multisets, split
   polynomials, and full coefficient vectors are equivalent local orbit representations.
2. **Q13, a cross-prime bounded-square predicate.** A sound, non-vacuous coupling
   `e_13(V^2) = (prod_i V_i)^2` that yields an exact bounded modular-square-root
   obstruction before full reconstruction.
3. **A top-residue coset theorem.** Unit scaling forces the top-coefficient residue
   sets to be dense, foreclosing one structured route at scale.
4. **An additive symbolic-separability theorem** on local admissibility.

Together with a **certified exact Q13 evaluator** (enumeration, meet-in-the-middle,
and q-scan, with a deterministic preflight dispatcher and an honest
`OPEN-INCOMPLETE` state), complete finite-domain experiments show exact pruning and
independent implementation agreement. Target-scale analysis exposes walls in root
matching, residue seeding, and globally coupled symbolic construction. Under frozen
resource caps, no implemented route produced a complete k = 13 campaign.

**Every negative conclusion is explicitly scoped.** The program is archived without a
terminal theorem: this is a research-allocation decision, not an impossibility result.

```text
LRC(13):      OPEN
Program:      ARCHIVED
Disposition:  ARCHIVE-WITHOUT-TERMINAL-THEOREM
Evidence ceiling: I2 (internal verification; not an external proof of LRC(13))
```

## Repository layout

```
paper/
  main.tex                         LaTeX source (self-contained; bibliography embedded)
  references.bib                   structured bibliographic metadata
  hive_lrc_d20_d34_preprint.pdf    compiled inspection PDF
  ARXIV_METADATA.txt               title, abstract, categories, MSC, comments
  ARXIV_SUBMISSION_NOTES.md        submission checklist and classification notes
  BUILD.md                         how to compile the PDF
docs/
  SUMMARY.md                       plain-language overview of the program
AI_COLLABORATION_DISCLOSURE.md     contribution and accountability record
archive/
  HIVE_LRC_D34_FINAL_ARCHIVE_PACKAGE.zip   final research archive
MANIFEST.sha256                    SHA-256 integrity manifest for the files above
```

## Building the PDF

```bash
cd paper
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

The bibliography is embedded in `main.tex` for a self-contained build. A compiled
`hive_lrc_d20_d34_preprint.pdf` is included for inspection.

## Verifying integrity

```bash
shasum -a 256 -c MANIFEST.sha256
```

## Classification

- Primary: `math.CO`
- Cross-list candidates: `math.NT`, `cs.DM`
- MSC: 11K60, 11A07, 68V15

## Citation

See [`CITATION.cff`](CITATION.cff).

## AI use disclosure

This work was produced with substantial AI assistance under human direction. The
human author selected the research question, approved every gate, accepted or rejected
every claim, chose the final scope, and accepts responsibility for the paper. The AI
systems are disclosed as research collaborators, not as accountable authors. Full
detail is in [`AI_COLLABORATION_DISCLOSURE.md`](AI_COLLABORATION_DISCLOSURE.md).

## Status and intent

This is a preprint circulated for scholarly review. Comments and corrections are
welcome.
