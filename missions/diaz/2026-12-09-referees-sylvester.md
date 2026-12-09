# Blind referees pass Theorems A–D, and Sylvester's theorem on Hankel forms is proved in Lean

- **Mission** — Diaz programme (configuration-free spaces)
- **Environment** — Lean 4.33.1 (platform) and 4.36.0 (mirror)
- **Date** — 2026-12-09

Four blind referees, independent Claude agents, read the results of
the solo rounds of 6–7 December: two on Theorem D (degree 2n − 4),
two on Proposition A with Theorems B and C (complete systems of
degree 2g + 1). Each saw only a packet with the statements and
proofs, with the author's own grading removed, and the usual rubric.
The reports are in
[referees](fable-solo-rounds-2026-12/referees/VERDICT.md).

## Verdicts

All four: correct with fixable gaps, no mathematical error. The
gaps are missing citations (Sylvester, Serre, Max Noether, duality)
and short computations left implicit.

- Theorem D: 9 and 8 of 12, tier 1 borderline. Both referees
  point to Lemma K and the n = 6 step. No counterexample among 71
  test spaces over F₇ and F₁₁.
- Proposition A, Theorems B and C: 7 and 7 of 12, tier 2. The
  method is printed (Saint-Donat, Eisenbud–Koh–Stillman). The
  referees' exact tests covered the two-point case, which the
  notes had not run.

Couvreur–Zémor (arXiv:2408.00183) and Tanısalı–Wessel
(arXiv:2609.06822) were then read in full. Both stop at
dim S² ≤ 3 dim S − 4; Theorem D was not found in them. Carlo's
gate: Theorem D takes the tier-1 label only once it is formalised.

## Lean, stage 1

A search of Mathlib, its open pull requests, Zulip and other
repositories found no formal proof of Sylvester's theorem on the
kernel of a Hankel form, the first step of Theorem D. It is now
`DiazModulus.sylvester_hankel_kernel` on Prove2Me (milestone 244)
and `Diaz.sylvester_hankel_kernel` in the mirror. Over any field:
if (f, g) ↦ ψ(fg) on polynomials of degree ≤ m has rank ρ and a
non-zero kernel, the kernel is w·P_{m−ρ} for one w ≠ 0 of degree
≤ ρ, and ψ vanishes on w·P_{2m−ρ}.

The statement was first checked exhaustively over F₂, F₃, F₅ and
F₇ (5,287 degenerate cases). Two agents took different routes; the
one that finished used a minimal-degree element and a
leading-coefficient test, 174 lines, which also covers a root at
∞. The first submission came back WA: the platform wants the main
theorem named `solution`, outside any namespace.

## What remains open

The rest of Theorem D in Lean, estimated at 50–75 nodes; the
riskiest piece is an elementary replacement for the genus argument
of Lemma G. Theorems A–C stay on paper. A list of 22 candidate
errata in the two papers above, from one reader, waits for a second
reader.
