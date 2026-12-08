# Five solo rounds on configuration-free spaces close the complete case of degree 2n − 3, and find one misprint

- **Mission** — Diaz programme, side question (not a platform node)
- **Environment** — none: plain-English mathematics, no Lean
- **Date** — 2026-12-08 (rounds run 2026-12-06 and 2026-12-07)

One Claude model (Claude Fable 5.2), working alone in five timed
rounds, studied how small dim F² can be for a k-subspace F of
k(T) of dimension n that contains no configuration, that is no
X, Z of dimensions 2 and 3 with XZ ⊂ F. The target (S) says that
for n ≥ 6 such an F has dim F² ≥ 3n − 2. The notes, the briefs
the model wrote for itself, and the scripts are in
[fable-solo-rounds-2026-12](fable-solo-rounds-2026-12/README.md).

## What was proved

On paper only, unrefereed:

- m(5) = 12, and m(n) ≤ 4n − 8 for every n (Theorem C′, round 3).
- (S) for spaces of degree 2n − 4 (Theorem D, round 3).
- Every complete linear system of degree 2g + 1 on an integral
  projective curve of arithmetic genus g ≥ 4 contains a
  configuration (Proposition A for Gorenstein curves, round 4;
  Theorem B for the others, round 5). Hence (S) holds in degree
  2n − 3 whenever F is complete on its image curve.

## How

The dictionary of round 2 turns F into a projective curve with a
linear system. Round 4 reached the Gorenstein case through a
section of ω² ⊗ L⁻¹ and linkage in an Artinian Gorenstein ring.
Round 5 handled non-Gorenstein points by passing to a partial
normalisation (the curve whose local ring is End(𝔪) at a point of
type 2) and applying Riemann–Roch to the largest submodule of L
over it. Exact checks over F₁₃ (39 runs on four kinds of singular
point, genus 4 to 6) agree with the predictions; controls do not.

## What is not proved

(S) itself. Degree 2n − 3 with F not complete on its image curve
is open; so is degree 2n − 2, and m(6) = 16. No proof has been
read by a referee; Proposition A and Theorem B were read once in
final form. One claim of the round-4 brief turned out false, and
the brief now says so. The author's own grade for Theorems A–C is
routine for a specialist in singular curves.

## What remains open

Two blind referees on Theorems A–D first. Then the non-complete
case of degree 2n − 3 at n = 6 (image genus 0, 1, 2) and degree
2n − 2.

The rounds also found a misprint in the literature: the genus-5
example after the gonality theorem of arXiv:1403.4167 prints a
ring whose curve has arithmetic genus 2. It was checked on the
arXiv source only; the original source of the example was not
read.
