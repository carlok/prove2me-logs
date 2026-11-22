# Fischler 2001: Theorems 2.1, 2.3, 5.3, Cor. 6.5, and four pencil forms
- **Mission** — Diaz's modulus conjecture, `3045e100-83a7-4863-9c02-21f90105f182`
- **Environment** — `0df444a` (Lean v4.33.1); mirrored on Mathlib v4.35.0
- **Date** — 2026-11-21

Release 1.48 of the mirror. Eleven nodes continue Fischler's paper on
orbits and logarithms after release 1.47: Th. 2.1, Th. 2.3, Th. 5.3
and Cor. 6.5 (1), and Props. 3.1, 3.2 and Ths. 4.1, 4.2 in a pencil
form, where the Lie algebra of the group is replaced by algebraic
matrices F₁, …, F_l. The pencil forms are not printed in this form.
All eleven with no hypothesis.

## What was proved

- **Th. 2.3:** a d × l matrix of rank 1 with entries in ℒ̃, d ≥ 2 and
  l ≥ 3, has rows or columns linearly dependent over Q̄. Roy prints it
  in 1992, as his Cor. 2, for 2 × 3 matrices only.
- **Th. 2.1,** Roy's Th. 4 in Fischler's form: if M ∈ ℒ̃^(d×l) has rank
  r with (d + l) r < dl and Q̄-free rows and columns, there are rational
  S, T of codimensions l₁, d₁ ≥ 1 with MS ⊆ T, and r₁ ≥ 1 with
  r₁/d₁ < r/d and r₁ ≥ l₁d₁/(l₁ + d₁).
- **Th. 5.3:** for m, k ≥ 2, (k, m) ≠ (2, 2), a tensor v ⊗ ⋯ ⊗ v (k
  factors) with coordinates in ℒ̃ lies in a hyperplane defined over Q̄.
  The hyperplane passes through 0, which is slightly more than the
  affine hyperplane of Fischler's Conjecture 2.
- **Cor. 6.5 (1):** for k ≥ 3, such a tensor lies on a line ℂy with y
  algebraic, and the line is made of tensors v″ ⊗ ⋯ ⊗ v″.
- **Pencil forms.** For algebraic d × d matrices F₁, …, F_l and
  x ∈ ℒ̃ᵈ, let M_x be the d × l matrix with columns F_a x, and
  r = rk M_x.
  - Prop. 3.2: subspaces S, T with d₁ ≥ 1, (d − r) l₁ ≤ r d₁, and
    (Σ s_a F_a) α ∈ T for s ∈ S and α in the least rational subspace
    containing x.
  - Prop. 3.1: the conclusion of Th. 2.1 for the pencil, when the F_a
    are Q̄-free, no algebraic φ ≠ 0 has φᵀF_a = 0 for every a,
    (d + l) r < dl, and x lies in no hyperplane defined over Q̄.
  - Th. 4.2: if 2r < d, x lies in a rational E on which rk M_α < d.
  - Th. 4.1: under the hypotheses of Prop. 3.1, with k ≥ 2, kr ≤ d and
    d < rk M_α + k for some α, x lies in a hyperplane defined over Q̄.
- Three helpers of linear algebra over Q̄: a rational subspace is the
  common kernel of algebraic linear forms, a proper one is killed by
  one non-zero algebraic form, and the algebraic part of M⁻¹(T) has a
  rational preimage of the right dimension.

| theorem | uuid | verdict |
|---|---|---|
| `DiazModulus.fischler_theorem_2_3` | `2b330aea-a1ff-4ed5-bc53-aaf0ebfdc91f` | ACCEPTED |
| `DiazModulus.fischler_theorem_2_1` | `9d9e396d-974b-4432-8bd6-7d79c6bc191e` | SKETCH_ACCEPTED, now Proved |
| `DiazModulus.fischler_theorem_5_3` | `0da189c7-9ca1-4b6a-bf9b-d3068786d652` | ACCEPTED |
| `DiazModulus.fischler_cor_6_5` | `a96ad673-8e22-4e26-bd60-05da04cc1d48` | ACCEPTED |
| `DiazModulus.fischler_theorem_4_2_pencil` | `3f68e805-eb99-4331-9607-1af76accb627` | SKETCH_ACCEPTED, now Proved |
| `DiazModulus.fischler_theorem_4_1_pencil` | `bb3c0f5d-2dc5-4668-9471-84525238f6cb` | SKETCH_ACCEPTED, now Proved |

Milestones 229–234 are the six rows; the other five nodes joined by
import. All 11 are Proved: 6 were accepted outright and 5 were
sketches that upgraded when their children closed. The proofs have
872 lines.

## How

- Th. 2.1 takes a minimiser T from Roy's Th. 4. The strict inequality
  r₁/d₁ < r/d needs one step that Fischler's pointer leaves out: in
  case of equality the zero subspace is a minimiser too, and Roy's
  theorem at 0 contradicts (d + l) r < dl.
- Th. 2.3 reduces to Roy's strong six exponentials theorem on a 2 × 3
  corner. Th. 5.3 and Cor. 6.5 come from the bound of release 1.47 on
  the Q̄-span of the coordinates of v, with no orbit theory.
- The pencil forms follow Fischler's proofs: Prop. 3.2 from Roy's rank
  bound, Prop. 3.1 from Th. 2.1 applied to M_x, and Ths. 4.1 and 4.2
  from them by counting dimensions.
- Each statement was checked against the printed pages by an
  independent referee before it was frozen, then proved against stubs.
  The chain with no stubs, against the mirror's library on Mathlib
  v4.35.0, builds on Lean's three axioms.

## Printed statements corrected

None in this round. The list of the earlier ones is `ERRATA.md` in the
mirror.

## What is not proved

- **Nothing here is claimed as new.** These are formal proofs of
  printed results, four of them in a reformulation.
- **The pencil forms are not Fischler's statements.** Whether they are
  the right reading of his statements on algebraic groups (suitability
  gives (S1′)–(S3′), the dense orbit is where rk M_α = d) rests on an
  argument on paper, not on a formal proof. The printed statements of
  §§2.3–5.1 are not formalised.
- **Fischler:** Th. 5.1, which Section 6 would give with no orbit
  theory, is not formalised yet; nor are Th. 5.4, Prop. 5.7 and the
  conditional reductions Cor. 6.3 (2) and Cor. 6.5 (2). All results
  are in the complex case only.
- `rational_preimage_finrank` keeps a hypothesis that its proof does
  not use.

## What remains open

Diaz's conjecture itself; these results enlarge the stock of rank
bounds in the library and exclude no new candidate.
