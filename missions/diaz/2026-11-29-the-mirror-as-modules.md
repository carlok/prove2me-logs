# The mirror becomes a Lean module library, and note 2.0
- **Mission** — Diaz's modulus conjecture, `3045e100-83a7-4863-9c02-21f90105f182`
- **Environment** — `0df444a` (Lean v4.33.1); mirrored on Mathlib v4.36.0
- **Date** — 2026-11-29

No new nodes on the platform, and no statement or proof changed. The
mirror, carlok/diaz-modulus-lean, was converted to the Lean module
system, and the companion note went to version 2.0 with one
literature correction.

## What was done

- **Modules.** Every `.lean` file of the mirror now starts with
  `module`, imports publicly, and keeps its declarations in a public
  section. That covers the 681 ported platform proofs, the library
  modules and the scripts. Palomar asks this of every Lean file, so
  the rule is now checked in CI. All 714 library files built as
  modules on the first try.
- **The archive.** The verbatim platform submissions under `archive/`
  are now stored as `.lean.txt`. They are kept to be read and
  compared, not built, and as `.lean` files they would have counted
  as Lean sources.
- **The old Palomar surface** in the mirror (`Challenge.lean`,
  `Solution.lean`, `comparator.json`, `formalization.yaml` and three
  CI jobs) was never submitted and has been retired. The two Palomar
  records are made from extract repositories of their own.
- **Twelve heartbeat limits**, added for Mathlib v4.36, are gone: the
  module build does not need them.
- **Note 2.0.** A remark of the companion note, and the source lines
  of two blueprint theorems, said that Eisenbud–Harris 1987 and
  Chapter 6 of Eisenbud's Geometry of Syzygies had not been read.
  Both have now been read, the book in the author's 2002 draft. They
  put the curve of a configuration on a cubic scroll but do not
  classify such spaces; none of the chapter-14 statements is in them.

## How

The porter that carries platform proofs into the mirror now writes
module files, and regenerating the 681 ported modules reproduces each
of them byte for byte. The build gives the same 120 source warnings
as before, and nothing about the module system. The axiom audit
lists 303 headline theorems, all on Lean's three standard axioms. It
listed 307 before: the six restatements in the retired
`Solution.lean` are gone, and the theorems they restated are audited
directly. The archive refresh against the platform finds 733 of 733
proved results in the library.

## What is not proved

- **Nothing here is new mathematics,** and no result changed.
- The module build was faster in an earlier trial (9 minutes against
  49), but this conversion ran on a heavily loaded machine, so no
  timing is claimed.
- Links from outside to `archive/...lean` files on the default branch
  now break; links pinned to a commit still work.

## What remains open

Diaz's conjecture itself.
