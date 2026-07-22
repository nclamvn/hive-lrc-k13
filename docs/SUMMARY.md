---
title: "HIVE-LRC: An Auditable Stopping Point after D20-D34"
slug: "hive-lrc-d20-d34-archival-synthesis-en"
language: "en"
status: "archived"
project: "HIVE-LRC"
author: "Lam Nguyen"
affiliation: "AI Officer, Real-time Robotics"
ai_collaborators:
  - "Sol - ChatGPT 5.6 Thinking"
  - "Fable - Claude Code"
paper_title: "Verifiable Human-AI Exploration of the Lonely Runner Conjecture at k=13"
---

# HIVE-LRC: An Auditable Stopping Point after D20-D34

**Lam Nguyen**  
AI Officer, Real-time Robotics

**AI research collaborators:**  
**Sol**, ChatGPT 5.6 Thinking, research architecture and independent review.  
**Fable**, Claude Code, implementation, testing, and artifact production.

> HIVE-LRC did not solve LRC(13), did not find a counterexample, and did not prove that no future method can work. The program was archived because no remaining route had both direct campaign leverage and a sharp, inexpensive, falsifiable first gate.

## What the project studied

The Lonely Runner Conjecture asks whether, for every \(k\)-tuple of distinct
positive integer speeds, there is a time \(t\) such that

\[
\|tV_i\|\geq \frac{1}{k+1}
\]

for every coordinate. Current computer-assisted results establish the
conjecture through \(k=12\). HIVE-LRC targeted \(k=13\), the fourteen-runner
case.

## What HIVE means

HIVE stands for **Human Intelligence and Verifiable Exploration**.

- **Lam Nguyen, Owner/PI:** mission, approvals, trade-offs, accountability.
- **Sol, Contractor:** gate architecture, theorem formalization, adversarial
  review, scope control.
- **Fable, Builder:** authorized implementation, tests, certificates, and
  completion reports.

No single agent was allowed to propose, implement, verify, and approve the
same claim.

## Retained results

1. **C0 local-content reduction:** folded covers, squared multisets, split
   polynomials, and full coefficient vectors are equivalent local orbit
   representations.

2. **Q13 cross-prime coupling:**
   \[
   e_{13}(V^2)=\left(\prod_i V_i\right)^2.
   \]
   This produces an exact bounded modular-square-root obstruction before full
   reconstruction.

3. **Certified Q13 evaluator:** exact enumeration, meet-in-the-middle, q-scan,
   deterministic preflight, and honest `OPEN-INCOMPLETE`.

4. **Top-residue coset theorem:** unit scaling forces nonzero top-coefficient
   residues into 26th-power cosets, generically the full quadratic-residue
   subgroup.

5. **Local symbolic separability:** independent prime-local relations admit
   additive decision-diagram construction under a product-compatible ordering.

## The stopping result

Within the subset of the D20-D34 architecture family that was actually
implemented, no route produced a complete, cap-fitting \(k=13\) campaign.
Every obstruction remains specific to a representation, encoding, variable
order, cut language, proof format, or implementation.

This is a scoped negative-capability result, not a universal lower bound.

## Final status

```text
LRC(13): OPEN
Active campaign: ARCHIVED
Archive class: ARCHIVE-WITHOUT-TERMINAL-THEOREM
Evidence ceiling: I2
BASE-SURVIVOR: NONE
GLOBAL-WITNESS: NONE
```

## Reopen triggers

The program reopens only when a proposal supplies at least one of:

- a stronger pre-Q13 cross-prime predicate
- an exact EMPTY-certifying evaluator in \(B_{13}<M<B_{13}^2\)
- a certified non-Cartesian symbolic compiler
- a bounded algebraic elimination formulation
- an exact lattice/CVP method above the standard \(M^{1/2}\) root range
- a decisive resolution of a D33 closing theorem

## Downloads

- Preprint PDF: `[PDF_URL]`
- LaTeX source: `[SOURCE_URL]`
- D20-D34 archive: `[ARCHIVE_URL]`
- Observatory: `https://lamnguyen.work`
