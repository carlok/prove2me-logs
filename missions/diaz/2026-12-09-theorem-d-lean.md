# Theorem D (degree 2n − 4) is proved in Lean and on Prove2Me

- **Mission** — Diaz programme (configuration-free spaces)
- **Environment** — Lean 4.33.1 (platform)
- **Date** — 2026-12-09

Theorem D: over an algebraically closed field k, let n ≥ 6 and let
F be an n-dimensional space of polynomials of degree at most
2n − 4 with dim F² ≤ 3n − 3. Then F has a configuration: linearly
independent x₁, x₂ and y₁, y₂, y₃ with every xᵢyⱼ in F. In Lean it
is `DiazModulus.two_by_three_configuration_of_degree_2n_sub_4_of_finrank_sq_le`.

## How it was done

A planner agent split the proof of the notes into 53 frozen
statements. A research agent replaced the curve-theoretic Lemmas G
and H by linear algebra in k[X]/(w), over any field: the auxiliary
function is a ratio q₂/q₁ of two polynomials of degree at most
ρ − p whose classes lie in the orthogonal of the subalgebra for the
residue pairing. Exact tests over small fields (383,544 pairs) found
no failure before any Lean was written.

Eight proof agents then worked in parallel against built stubs, in
about 35 minutes. Two frozen statements were false, and the agents
found both: one failed for n ≤ 1, the other had two spaces swapped
in its conclusion. Each was dropped, and its corrected form is
proved inside its only user.

## Checks

- One assembled file with no stubs: 50 proofs, Sylvester's theorem
  on Hankel forms included, 4,066 lines, compiled in 20 s.
- Axioms of Theorem D: `propext`, `Classical.choice`, `Quot.sound`.
- Every node passed a gate: statement identical to the frozen one,
  no `sorry`, compile, axioms.
- The nodes were renamed descriptively before publication; a script
  checked that the 50 statements are unchanged up to the names.

## Platform

All 50 nodes are Proved. Milestones 245–249: Theorem D, Steps 1–3
(Hankel forms), Corollary T4 in pencil form, Lemma K, Step 7. The
mission-member endpoint still fails, so the join checks are
deferred, as in RC12.

## Mirror

The same evening the 50 nodes were ported to diaz-modulus-lean
(790 of 790, axiom audit 360, CI green on `ad432ce`). The
blueprint gained chapter 14, on small squares of polynomial
spaces; the ranking chapter moved to 15 and lists Theorem D as its
one result that is not routine. The companion note was released
as version 2.3 (58 pages).

## Status

Tier: not found in the sources read; tier 1 by Carlo's gate once
in Lean and in the blueprint, both now done. Next, in order: a
`-palomar` repository, Palomar, LeanPool, and only then a letter to
the authors.
