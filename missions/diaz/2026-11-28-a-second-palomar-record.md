# Four exponentials in transcendence degree one, registered in Palomar
- **Mission** — Diaz's modulus conjecture, `3045e100-83a7-4863-9c02-21f90105f182`
- **Environment** — `0df444a` (Lean v4.33.1); mirrored on Mathlib v4.36.0
- **Date** — 2026-11-28

No new nodes on the platform. A second result of the mission was
extracted from the mirror into a repository of its own and registered
in the Palomar registry of machine-checked proofs.

## What was done

- **The theorem.** Let λ₁₁, λ₁₂, λ₂₁, λ₂₂ be non-zero logarithms of
  algebraic numbers with λ₁₁λ₂₂ = λ₁₂λ₂₁, generating a field of
  transcendence degree at most one over ℚ. Then the rows, or the
  columns, of the matrix (λᵢⱼ) are linearly dependent over ℚ
  (Waldschmidt 1973, Cor. 4; Brownawell 1974, Cor. 7). In the mirror
  it is `Diaz.four_exponentials_trdeg_one`, proved on the platform and
  mirrored since 18 September.
- **The extract.** The theorem's import closure, 55 modules and 8,989
  lines, was copied into the repository
  [carlok/four-exponentials-trdeg-one-lean](https://github.com/carlok/four-exponentials-trdeg-one-lean)
  and moved to the Lean module system. Forty-four modules are platform
  proofs; eleven are library modules. One of these is Yuyang Zhao's
  Lean proof of the Lindemann–Weierstrass theorem, from an unmerged
  Mathlib pull request under Apache-2.0, credited in the repository.
- **The record.** It was registered as PALOMAR-2026-11-28-000054,
  version 1, at commit `0c87279`. The repository's CI runs Comparator,
  which replays the proof through Lean's kernel and the independent
  NanoDa kernel; it accepted the statement with only the three
  standard axioms.
- **Infrastructure.** The mirror's CI limits for the build and for
  Comparator were raised from 60 to 120 minutes, since both had come
  within 25 minutes of the old limit.

## How

The port changes no proof. Each file gains a module header, its
imports become public imports, and its declarations sit in a public
section; namespaces move under one root so that the extract cannot
collide with the library. Every file names the mirror file it came
from, and corrections are made in the mirror first.

## What is not proved

- **Nothing here is new mathematics.** The theorem dates from 1973–74;
  what is registered is a machine-checked proof of it.
- Version 1 of the record carries a review note written before
  Comparator had run in CI ("Comparator not run"). A later commit
  corrects the note; the Lean is unchanged, and a version 2 of the
  record has not been submitted.
- No mathematician has reviewed the Lean code. Its correctness rests
  on the kernels.

## What remains open

The four exponentials conjecture, which is the theorem without the
hypothesis on the transcendence degree.
