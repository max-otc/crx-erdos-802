# Erdős Problem #802: Lean transfer of the openai/math independence bound

Lean-checked proof of Erdős Problem #802 (formal-conjectures `Erdos802.erdos_802`) with no hypothesis, published 12 Dec 2026. The bound is OpenAI's: openai/math family 184 (commit `0a7d702`, `lean/OAI/Combinatorics/CliqueFree/`, `OAI.CliqueFreeLog.logarithmic_independence_bound`) proves that every K_r-free graph, r ≥ 4, with average degree d ≥ 2 has an independent set of size ≥ c_r·(log d / d)·n. This repository transfers it to the formal-conjectures statement.

**Statement.** For every r there is c > 0 such that every K_r-free graph on n vertices with average degree t has an independent set of size ≥ c·(log t / t)·n. The formula log t / t applies for t > 0. At t = 0 (edgeless graphs, the empty graph included) Lean defines log t / t as 0, so the lower bound is 0 and the theorem gives only a nonnegative independence number. `Challenge.lean` copies it verbatim from formal-conjectures (commit `599cfdf`, `ErdosProblems/802.lean`), with the definition `SimpleGraph.averageDegree` from `FormalConjecturesForMathlib/Combinatorics/SimpleGraph/Degrees.lean`.

**Transfer** (`Erdos802.lean`). Apply the bound with max(r, 4). For d ≥ 2, the rational average degree of the statement equals the real one of openai/math. For d < 2, Turán's theorem on the complement gives an independent set of size ≥ n/3, and log d / d ≤ 1. For 0 < d ≤ 1 the left side is at most 0, since log d ≤ 0. For d = 0 the left side is 0 by the Lean convention above.

**Axioms.** `Erdos802.erdos_802` depends on propext, Classical.choice and Quot.sound.

**Credit.** The conjecture is due to Ajtai, Erdős, Komlós and Szemerédi (1981), who proved the log log bound; Shearer (1995) proved the bound with an extra log log factor. The log t / t bound is OpenAI's openai/math result; the Lean here only connects it to the formal-conjectures statement.

**Build.** Lean v4.35.0-rc2, Mathlib `065356127b1d`: `lake exe cache get && lake build`. The 31 files under `OAI/` are the import closure of `OAI.Combinatorics.CliqueFree.Main`, from openai/math, ported to the Lean module system with bodies unchanged (`OAI/PATCHES.md`). `OAI/SHA256SUMS` lists the files as shipped, `OAI/SHA256SUMS.upstream` the upstream hashes.

**License.** Apache-2.0. The files under `OAI/` are from openai/math, Apache-2.0 (`OAI/LICENSE`).

AI systems (Codex, OpenAI; Claude, Anthropic) wrote the Lean transfer in a research process run by CRX. No human mathematician has yet checked it. Max Guillabert (CRX), 12 December 2026.
