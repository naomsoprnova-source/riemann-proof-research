# Initial source audit — 2026-12-13

## Scope and status

This is a source-level inspection of the compact Lean edition in `lsernau/grh-lean`, pinned to upstream commit:

`72fead102f663d5c7a407964a13dc0cf9d977207`

It is **not** an independent Lean build, a complete proof audit, or a mathematical referee report. No claim is made here that the Riemann Hypothesis has been established.

## Files inspected

| File | Blob SHA at pinned revision | What was checked |
|---|---|---|
| `grh-compact/README.md` | `85d43d83a7fa3b496968ce9216f4a7d75e44e84a` | Authors' stated scope, theorem list, build instructions and check claims |
| `grh-compact/lean-toolchain` | `a6aff065db2882c535684f8c5bcd4f16e9a23915` | Lean toolchain pin: `leanprover/lean4:v4.35.0` |
| `grh-compact/lakefile.toml` | `171c6a3a8cf59aaf6294a4a2c8b5533ae1e80c611` | Mathlib Git revision and Lean build options |
| `grh-compact/lake-manifest.json` | `4fb97032cff9044f1ad40f17668f4fcb8ec6d2c7` | Resolved dependency revisions |
| `grh-compact/src/Statements.lean` | `1cd1bce93344065936b2b392b23306254e0785ef` | Formal target propositions |
| `grh-compact/src/Main.lean` | `a5d8389131c985a0b54ce5b0e778ee5c8126a997` | Five exported theorem declarations |
| `grh-compact/src/New/Main.lean` | `198ed5bf26aa294898931e0649bc2b88f1389f65` | Main inequality, one-sided prime-error estimate and deduction of GRH |
| `grh-compact/src/New/Endgame/OneSidedCriterion.lean` | `93f9a2f5e8cde2438a3cbf030ba823c9613d0ba3` | Analytic zero-free criterion and window estimate |
| `grh-compact/scripts/PrintAxioms.lean` | `ec5adcfd7baeff36130db9a763720ba1a6567c57` | Axiom-printing commands for all five final theorems |

All file hashes above are Git blob SHAs returned by GitHub for the pinned revision. They are not SHA-256 hashes of a downloaded archive.

## Findings

### 1. The target statements are explicit

`Statements.lean` defines:

- `RiemannZetaZerosOnLine`: every zero of the Riemann zeta function, excluding the trivial negative even zeros and the pole location (s=1), has real part (1/2).
- `DirichletLNonvanishingRightOfHalf`: nonvanishing of Dirichlet (L)-functions for real part greater than (1/2), with the principal-character pole exception.
- `DirichletLZerosOnLine`: zeros in the open critical strip have real part (1/2).
- `PrimitiveDirichletLZerosOnLine`: the corresponding primitive-character statement.

The first exported theorem in `Main.lean` has Mathlib's `RiemannHypothesis` type. The other four exported declarations are explicitly wired to the propositions above.

### 2. The build is version-pinned

The compact project specifies Lean 4.35.0 and Mathlib revision `56a005855ea17e0b0958f73ec801ae140b0a1679`. The manifest also records concrete revisions for the transitive Lake dependencies.

This is good provenance practice. It does **not** demonstrate that this audit independently reproduced the build.

### 3. What the upstream project reports

The upstream README says that the source compiles without `sorry`, that the final theorems were replayed through Lean's kernel, and that their axiom lists contain only `propext`, `Classical.choice`, and `Quot.sound`. It also describes a Comparator run.

These are recorded here as **upstream-reported checks**, not as checks independently rerun by this project. The presence of `PrintAxioms.lean` confirms that commands to print the five axiom lists are included; it does not itself provide the output of running them.

### 4. The main mathematical route is identifiable

The compact proof's `New/Main.lean` describes a chain:

1. establish a main inequality (`star_inequality`) from upper and lower bounds on a covolume;
2. derive an eventual one-sided bound for a weighted prime-error term (`eventually_primeError_le_rpow`);
3. use `entireL_ne_zero_of_primeError_le` to obtain nonvanishing to the right of a line (Re(s)=eta);
4. specialize the bound to force nonvanishing for (Re(s)>1/2);
5. use functional-equation consequences to place the nontrivial zeros on the critical line.

The most important audit targets are therefore not merely the five short declarations in `Main.lean`, but the correctness and applicability of the analytic criterion, the prime-error estimate, the covolume inequalities, and the substantial background library used to prove them.

### 5. No decisive mathematical counterexample found in this pass

The inspected top-level declarations are internally connected to the claimed GRH route. This limited source inspection has not established a contradiction, a false theorem statement, or a concrete Lean trust-boundary violation.

That is a narrow finding only. A defect could occur deep in the proof, in the formalization of a cited mathematical input, or in a mismatch between a formal definition and its intended mathematical interpretation.

## Evidence classification

| Claim | Status in this audit |
|---|---|
| The theorem statements are present in the pinned source | **Verified** by reading the pinned files |
| Lean and Mathlib versions are pinned | **Verified** by reading the toolchain, lakefile and manifest |
| The upstream authors report successful compilation and kernel replay | **Reported** by upstream README |
| The five axiom lists are exactly the three stated axioms | **Reported**; not independently executed in this audit |
| This project reproduced `lake build` | **Open**; not run |
| The full proof is mathematically correct | **Open**; no complete independent human audit |
| The Riemann Hypothesis is proved | **Not asserted** |

## Next verification steps

1. Obtain the pinned source tree and dependencies in a suitable Linux environment; record exact commands, environment, resource use and exit status.
2. Run the documented cache/build sequence and save complete logs.
3. Run `lake env lean scripts/PrintAxioms.lean` and preserve the actual output.
4. Independently inspect the proof of `entireL_ne_zero_of_primeError_le`, including its hypotheses and the way they are discharged in `New.grh`.
5. Trace `star_inequality` through Theorems A, B and C and the definitions of admissible data; check that each estimate has the stated quantifiers and scale conditions.
6. Audit the formalized background results against their cited sources, prioritizing inputs not compared with their published statements.
7. Record every issue with a pinned file, declaration, exact lines and a reproducible counterexample or argument.

## Sources

- Upstream compact edition at the pinned revision: https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact
- Main theorem declarations: https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Main.lean
- Formal target statements: https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Statements.lean
- Main argument: https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Main.lean
- Analytic criterion: https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/OneSidedCriterion.lean

---
Audit authoring date: 2026-12-13
