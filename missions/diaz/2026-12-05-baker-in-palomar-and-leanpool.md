# Baker's theorem, registered in Palomar and added to LeanPool
- **Mission** — Diaz's modulus conjecture, `3045e100-83a7-4863-9c02-21f90105f182`
- **Environment** — `0df444a` (Lean v4.33.1); mirrored on Mathlib v4.36.0
- **Date** — 2026-12-05

No new nodes on the platform. Baker's theorem, proved in the mission on
2 October, was extracted from the mirror into a repository of its own,
registered in the Palomar registry of machine-checked proofs on
4 December, and added to the LeanPool collection on 5 December.

## What was done

- **The theorem.** Let λ₁, …, λₙ be logarithms of algebraic numbers,
  linearly independent over ℚ, and let β₀, …, βₙ be algebraic numbers,
  not all zero. Then β₀ + β₁λ₁ + ⋯ + βₙλₙ ≠ 0 (Baker 1966–67; the
  constant term β₀ is in part III, 1967). In the extract it is
  `BakerLinearForms.baker_linear_forms_in_logarithms_theorem`.
- **The extract.** The theorem's import closure, 35 modules and 6,963
  lines, was copied into
  [carlok/baker-linear-forms-lean](https://github.com/carlok/baker-linear-forms-lean).
  Twenty-six modules are platform proofs; nine are library modules,
  among them Yuyang Zhao's Lean proof of the Lindemann–Weierstrass
  theorem, from an unmerged Mathlib pull request under Apache-2.0,
  credited in the repository.
- **The record.** It was registered as
  [PALOMAR-2026-12-04-000041](https://palomar-registry.org/entry?id=PALOMAR-2026-12-04-000041&version=1),
  version 1, at commit `8b89043`. The repository's CI runs Comparator,
  which replays the proof through Lean's kernel and the independent
  kernels NanoDa and con-ron; it passed at that commit. The README now
  cites the record.
- **The LeanPool port.** Pull request
  [LeanPool/lean-pool#1185](https://github.com/LeanPool/lean-pool/pull/1185)
  adds the theorem as `LeanPool/BakerLinearForms`: 25 modules, 4,250
  lines. Its CI passed on the first commit; a second commit answers the
  review bot's one finding. The maintainer pushed two commits that
  correct the sources (below), then approved and merged it on
  5 December (merge commit `f17f115`).

## How

The port to LeanPool is where the code changed. Four lemmas came from
Tau Ceti instead of local proofs: Thue–Siegel's lemma, the linear
independence of exponential monomials, Hermite interpolation, and the
ℚ-space of logarithms of algebraic numbers. The library scaffolding and
the Lindemann–Weierstrass port were dropped, since the theorem does not
use them. Helpers repeated across modules were merged, and a local
bound on the house of a power gave way to Mathlib's
`NumberField.house_pow`. Imports are per file, with no `set_option`.

The headline statement keeps the text of the registered one. Under the
smaller imports, the norm on ℂ in the statement is found through a
different instance path than under `import Mathlib`, so the two
elaborated terms differ. They are definitionally equal: the pool's
theorem compiles as a proof of the registered statement.

## What is not proved

- **Nothing here is new mathematics,** and the formal proof is not the
  only one. Baker's theorem dates from 1966–67. A HOL Light development
  (7 November) and other Lean developments cover it, as the extract's
  README lists. One of them is M. Karatarakis's branch, which
  formalises the same chapter of Waldschmidt's book by the same route
  (last commit 24 September).
- **Only the qualitative theorem.** No lower bound for the linear form
  is stated; the effective theorems of Baker and of Baker–Wüstholz are
  not formalised.
- **The pool already had another route.** LeanPool's review found
  that Baker's theorem also follows from Waldschmidt's quotient
  theorem, which was in the pool before (`roy-strong-six`).
- **The sources were cited too loosely.** The extract dated the
  theorem to 1966, but part I treats linear forms without a constant
  term; part III (1967) gives β₀. The review also found that the card
  credited the Schwarz lemma with making the auxiliary function vanish
  on the grid; that step is Cauchy's estimate against Liouville's
  inequality. The same day the mirror, the extract, the companion note
  (version 2.2), two research notes, the older Palomar draft and eight
  platform pages were corrected. A ninth page,
  `Schanuel.baker_linear_forms_in_logarithms`, belongs to another
  submitter and cannot be edited from this account; it still says 1966.
  The Palomar record and earlier releases of the note are unchanged.
- **Two of the reused Tau Ceti modules** cite Karatarakis's branch in
  their references, so the pool version rests on code that does. The
  pull request and the project card say so.
- No mathematician has reviewed the Lean code. Its correctness rests on
  the kernels. Claude agents wrote the proofs and the port.

## What remains open

The effective form: a lower bound for |β₀ + β₁λ₁ + ⋯ + βₙλₙ| in terms
of heights and degrees, which this proof does not give.
