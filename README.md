# Erdős Problem #212: no dense rational-distance set, from the openai/math joint radical bound

Lean-checked proof of the negative answer to Erdős Problem #212 (the negation of formal-conjectures `Erdos212.erdos_212`), with no hypothesis, published 12 Dec 2026. The arithmetic inputs are OpenAI's: openai/math (commit `0a7d702`, family 383) proves `OAI.NumberTheory.Vojta.Unbounded.LinearForms.jointRadicalBound` and the Belyi polynomial theorem `OAI.NumberTheory.Vojta.Unbounded.exists_belyi`. The reduction follows Pasten's proof under the abc conjecture.

**Statement.** No dense subset of the plane has all pairwise distances rational. `Challenge.lean` states `Erdos212.not_erdos_212 : ¬ ∃ u : Set ℂ, Dense u ∧ u.Pairwise fun c₁ c₂ => dist c₁ c₂ ∈ Set.range Rat.cast`, the negation of formal-conjectures `Erdos212.erdos_212` (commit `599cfdf`, `ErdosProblems/212.lean`, unchanged at `80b5e12`), with the body verbatim.

**Proof** (`Solution.lean`, which imports all of Mathlib like `Challenge.lean`).
1. `Distances.lean`: a similarity with rational scale moves two points to 0 and 1. Every point z then has rational trace and squared norm, and z and z̄ lie in one quadratic field K. The pairs (z, z̄) are Zariski dense (`graph_dense`). Five marked points reduce the negation to `FiveMarks` (`not_erdos_212_of_five_marks`).
2. `DistanceArithmetic.lean`: the Belyi polynomials R, E of `exists_belyi` (degrees d and d + 1; E vanishes at the marks and their conjugates) reduce it to a height inequality, `FiveCosts` (`not_erdos_212_of_costs`).
3. `DistanceSquare.lean`: each (z − a)(z̄ − ā) is a squared distance, so E(z)E(z̄)P(z)Q(z̄) is a square in K (`conj_anchors`).
4. `DistanceLocal.lean`, `DistanceHeight.lean`, `DistanceCosts.lean` (`five_costs`): with H = h(z) + h(z̄), the product formula bounds the joint radical of R(z), R(z̄) by (d − 1/2)H + O(1). The joint radical bound with ε = 1/(4d) gives (d − 1/4)H − O(1) off an exceptional polynomial, so H is bounded. Northcott's theorem leaves finitely many points, which contradicts the Zariski density.

**Axioms.** `Erdos212.not_erdos_212` depends on propext, Classical.choice and Quot.sound.

**Credit.** Pasten ([Theorem 8.1](https://people.math.harvard.edu/~hpasten/preprints/DefUlam.pdf)) proved the negative answer under the abc conjecture for number fields, with the same coordinates z, z̄ and squared distances as products of linear forms. Shaffaf ([arXiv:1501.00159](https://arxiv.org/abs/1501.00159)) and Tao derived it from the Bombieri–Lang conjecture. OpenAI's openai/math release (family 383) proves the abc conjecture over every number field and, in Lean, the joint radical bound and the Belyi polynomial theorem used here. The Lean here replaces the abc step with these two theorems and connects them to the formal-conjectures statement. An earlier written proof, public before this Lean proof: peilinliu66-dev, *Planar distances in finitely generated fields* ([number-theory-notes `9a5d202`](https://github.com/peilinliu66-dev/number-theory-notes/blob/9a5d202c80bca172d41f5913a1bfb2f5827eee87/JSP-000196.md), 12 December 2026); not used here.

**Build.** Lean v4.35.0-rc2, Mathlib `065356127b1d`: `lake exe cache get && lake build`. The 647 files under `OAI/` are the import closure of the eight `OAI` modules that `DistanceArithmetic.lean` and `DistanceLocal.lean` import, from openai/math. `OAI/PATCHES.md` lists four proof-only changes for Mathlib renames; `OAI/SHA256SUMS` lists the SHA-256 of each of the 647 files as shipped.

**License.** Apache-2.0. The files under `OAI/` are from openai/math, Apache-2.0 (`OAI/LICENSE`). The statement in `Challenge.lean` is the negation of a formal-conjectures statement, Apache-2.0.

AI systems (Codex, OpenAI; Claude, Anthropic) wrote the Lean argument in a research process run by CRX. No human mathematician has yet checked the proofs. Max Guillabert (CRX), 12 December 2026.
