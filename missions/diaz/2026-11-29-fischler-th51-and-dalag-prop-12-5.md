# Fischler's Theorem 5.1, and DALAG Prop. 12.5 in three forms
- **Mission** — Diaz's modulus conjecture, `3045e100-83a7-4863-9c02-21f90105f182`
- **Environment** — `0df444a` (Lean v4.33.1); mirrored on Mathlib v4.36.0
- **Date** — 2026-11-29

Four published results were formalised and proved on the platform. One
is from Fischler's 2001 paper on orbits of algebraic groups and
logarithms of algebraic numbers; three are a proposition of D. Roy as
Waldschmidt's book on Diophantine approximation on linear algebraic
groups (DALAG) prints it, in three forms.

## What was proved

| theorem | uuid | verdict |
|---|---|---|
| `DiazModulus.fischler_theorem_5_1` | `7d27ec85-f298-5d27-80ca-a7c2a7805894` | ACCEPTED |
| `DiazModulus.dalag_prop_12_5_card` | `5fc260c6-8fb5-56dd-9f30-a450e7139b41` | ACCEPTED |
| `DiazModulus.dalag_prop_12_5` | `20979cde-6380-5877-abcf-b083db49c319` | SKETCH_ACCEPTED, then Proved |
| `DiazModulus.dalag_prop_12_5_matrix` | `ba68040d-f59c-5321-bc85-dd2534b71518` | SKETCH_ACCEPTED, then Proved |

- **Fischler, Theorem 5.1.** If m, k ≥ 2, (k, m) ≠ (2, 2), and every
  coefficient of P = (λ₁X₁ + ⋯ + λₘXₘ)ᵏ lies in the Q̄-span of 1 and
  the logarithms of algebraic numbers, then some non-zero homogeneous
  Ψ of degree k with algebraic coefficients has Σ Ψ_s P_s = 0: the
  point P of the cone over the Veronese variety lies on a hyperplane
  through 0 defined over Q̄. Fischler prints the theorem for
  (k, m) ∉ {(2, 2), (3, 2)} through the orbit results of his §4, and
  says that his §6 gives more as soon as (k, m) ≠ (2, 2). It is proved
  here that way, with the weaker hypothesis and a vector hyperplane.
- **DALAG Prop. 12.5** (Roy 1990, Prop. 3). If θ has maximal rank in a
  space T of linear maps from a finite-dimensional space, then
  ξ(ker θ) ⊆ Im θ for every ξ ∈ T. The book assumes the field infinite.
  The first node needs only that the field have more than rank θ
  elements; the second is the printed form; the third is the matrix
  form the book uses on p. 424, a zero lower-right block in the normal
  form.

## How

For Theorem 5.1, two results proved on the platform on 18 November
bound the dimension n of the Q̄-span of the λᵢ by 2, and by 1 when
k ≥ 3, so n < m in every allowed case and
Σ gᵢλᵢ = 0 for algebraic gᵢ not all zero. The derivation Σ gᵢ∂ᵢ then
kills P, since ∂ᵢP = kLᵏ⁻¹λᵢ, and one coefficient of that identity is
the form Ψ. No orbit theory is used.

For Prop. 12.5, the printed proof looks at the minors of θ + aξ as
polynomials in a; they vanish for every a ≠ 0. The coefficient of aʳ
in each of them is a minor of ξ itself, zero because ξ has rank at
most r, so each is a polynomial of degree at most r − 1, and the
argument goes through as soon as the field has more than r elements.
The bound cannot be lowered: DALAG's Exercise 12.14 asks to show that
the hypothesis cannot be removed, and over F_q with r = q a diagonal
example does it.

The four proofs were carried into the mirror with no change (commit
`f9eb6d8`), which now holds 733 results; the companion note is at
version 1.49. The mirror also gained, outside the platform, the four
exponentials theorem in transcendence degree one without the
hypotheses that the logarithms are non-zero: if one of them vanishes,
λ₁₁λ₂₂ = λ₁₂λ₂₁ forces a zero row or a zero column.

## What is not proved

- **Nothing here is new mathematics.** These are formal versions of
  printed results; the two strengthenings (the hypothesis of Theorem
  5.1, the field size in Prop. 12.5) follow from the printed proofs.
- The example showing that the field-size bound is sharp is checked,
  not formalised.
- The second proof of DALAG's Prop. 12.2, Fischler's Theorem 5.4,
  Prop. 5.7 and the conditional reductions Cor. 6.3 (2) and 6.5 (2)
  are not formalised.
- **A correction.** The entry of 18 November said that DALAG §12.1 was
  completed. That was more than the library holds: Lemma 12.3 as
  stated, Prop. 12.4, the second proof of Prop. 12.2 and the bound
  boxed on p. 427 are not formalised.
- The membership of these nodes in the mission is unchecked through
  the member listing, which has failed since 21 November; all four are
  milestones of the mission.

## What remains open

Diaz's conjecture itself.
