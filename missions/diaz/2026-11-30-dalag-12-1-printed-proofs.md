# DALAG §12.1: the numbered statements with a printed proof
- **Mission** — Diaz's modulus conjecture, `3045e100-83a7-4863-9c02-21f90105f182`
- **Environment** — `0df444a` (Lean v4.33.1); mirrored on Mathlib v4.36.0
- **Date** — 2026-11-30

Six results from §12.1 of Waldschmidt's book on Diophantine
approximation on linear algebraic groups (DALAG) were formalised and
proved on the platform. With them, every numbered statement of that
section that has a printed proof is machine-checked: Lemma 12.12 as a
case of a Mathlib lemma, the others as nodes. The starred Lemmas
12.15* and 12.16*, whose proofs the book leaves as exercises, are not.

## What was proved

| theorem | uuid | verdict |
|---|---|---|
| `DiazModulus.dalag_lemma_12_3` | `7d379d30-8f61-46f7-beae-1b0f7f29b41d` | ACCEPTED |
| `DiazModulus.dalag_prop_12_4_step` | `09e6540d-c1fc-5565-94a5-44d366f5cc21` | ACCEPTED |
| `DiazModulus.dalag_prop_12_4` | `177fd9d4-a887-556c-90ef-a7f2d9467878` | SKETCH_ACCEPTED, then Proved |
| `DiazModulus.dalag_prop_12_2_second` | `c1987265-f11e-5f8a-9937-d067d3301c23` | ACCEPTED |
| `DiazModulus.dalag_remark_12_1_4` | `6f7cbc0f-d76d-5e69-8807-a93198de621e` | ACCEPTED |
| `DiazModulus.dalag_lemma_12_11` | `6e838aff-366c-573c-aa9d-b2413f7ee160` | ACCEPTED |

- **Lemma 12.3**, for every k-subspace E of K: E is spanned by
  algebraically independent elements if and only if its linearly
  independent elements are algebraically independent, and if and only
  if each x ∈ E outside a subspace E′ is transcendental over k(E′).
- **Prop. 12.4** (D. Roy, 1989), with its induction step as a separate
  node: if x₁, …, xₙ are linearly independent over k, every matrix
  over kx₁ + ⋯ + kxₙ is k-equivalent to a block matrix graded by the
  spans kx₁ + ⋯ + kx_m.
- **The second proof of Prop. 12.2**, in the form it gives: the regular
  block A has the largest rank of a matrix in the span of the
  coefficient matrices. The book assumes k infinite; the node needs k
  to have more than that many elements.
- **The boxed statement of p. 427**: if E has Property (A B; C 0),
  every matrix over E has rank at least half its structural rank.
- **Lemma 12.11**: a matrix of bilinear forms is a product of a matrix
  of linear forms in X by one in Y, over any commutative ring.

## How

Each proof follows the printed one. Lemma 12.3 replaces a count of
transcendence degrees by a proposition of the same section proved on
the platform on 18 November. The second proof of Prop. 12.2 goes
through Prop. 12.5 in matrix form, proved on 29 November with the same
bound on the size of the field. The boxed statement reads the remark
before it for a matrix k-equivalent to (A B; C 0), as its argument
needs; the book prints it for "a r × r matrix".

The six proofs were carried into the mirror with no change (commit
`3fc8382`), which now holds 739 results; the companion note is at
version 2.1. The mirror's errata name the formal version of six
existing entries, and record one more notational slip, on p. 419.

## What is not proved

- **Nothing here is new mathematics.** These are formal versions of
  printed results; the weaker field size in the second proof of
  Prop. 12.2 follows from the printed proof.
- Prop. 12.4 also holds without the linear independence of the xᵢ.
  That was checked by hand and is not formalised.
- Not formalised from §12.1: the deduction of Prop. 12.2 from
  Prop. 12.4 on p. 422, Lemmas 12.15* and 12.16*, the first sentence
  of the remark of p. 427 as a result of its own, Examples 2 and 3 of
  p. 427 and the remark of p. 429.
- The membership of these nodes in the mission is unchecked through
  the member listing, which has failed since 21 November; five are
  milestones of the mission, and the induction step joins through
  Prop. 12.4.

## What remains open

Diaz's conjecture itself.
