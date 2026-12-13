# 001 — Orthogonal direct sums and Gaussian mass

**Status:** baseline derivation; not claimed to be new.  
**Date:** 2026-12-13  
**Research track:** post-quantum mathematical foundations

## 1. Definitions

Let \(L\) be a full-rank lattice in a finite-dimensional Euclidean space. For \(t>0\), define its Gaussian mass (theta sum)

\[
\rho_t(L)=\sum_{x\in L}\exp\!\left(-\pi\frac{\lVert x\rVert^2}{t^2}\right).
\]

The zero vector contributes \(1\). Define the nonzero Gaussian mass

\[
\mu_t(L)=\rho_t(L)-1.
\]

For \(0<\varepsilon<1\), use the standard smoothing-parameter convention

\[
\eta_\varepsilon(L)
=\inf\left\{s>0:
\rho_{1/s}(L^*\setminus\{0\})\leq\varepsilon
\right\}
=\inf\left\{s>0:\mu_{1/s}(L^*)\leq\varepsilon\right\},
\]

where \(L^*\) is the dual lattice. We will check notation and convention against the exact source/version used in any formalization; papers sometimes vary in parameter notation.

## 2. Exact factorization

Let \(L_1\) and \(L_2\) be lattices in orthogonal Euclidean subspaces, and let \(L=L_1\oplus L_2\) be their orthogonal direct sum. Then

\[
\boxed{\rho_t(L_1\oplus L_2)=\rho_t(L_1)\rho_t(L_2).}
\]

**Proof.** Every element of \(L_1\oplus L_2\) has a unique form \(x_1+x_2\), with \(x_i\in L_i\). Orthogonality gives

\[
\lVert x_1+x_2\rVert^2=\lVert x_1\rVert^2+\lVert x_2\rVert^2.
\]

Therefore each summand factors:

\[
\exp\!\left(-\pi\frac{\lVert x_1+x_2\rVert^2}{t^2}\right)
=
\exp\!\left(-\pi\frac{\lVert x_1\rVert^2}{t^2}\right)
\exp\!\left(-\pi\frac{\lVert x_2\rVert^2}{t^2}\right).
\]

Summing over all pairs gives the product of the two nonnegative convergent sums. This rearrangement is justified by the product theorem for nonnegative series (equivalently, Tonelli's theorem). \(\square\)

Subtracting the zero contribution yields the exact identity

\[
\boxed{
\mu_t(L_1\oplus L_2)
=\mu_t(L_1)+\mu_t(L_2)+\mu_t(L_1)\mu_t(L_2).
}
\]

Since the dual of an orthogonal direct sum is the orthogonal direct sum of the duals, the same identity applies to \(L_1^*\oplus L_2^*\).

## 3. Smoothing-parameter composition bound

Write \(\delta_\varepsilon=\sqrt{1+\varepsilon}-1\). Under the definitions above,

\[
\boxed{
\max\{\eta_\varepsilon(L_1),\eta_\varepsilon(L_2)\}
\leq
\eta_\varepsilon(L_1\oplus L_2)
\leq
\max\{\eta_{\delta_\varepsilon}(L_1),
       \eta_{\delta_\varepsilon}(L_2)\}.
}
\]

**Reason.** For every \(s>0\), the exact identity gives

\[
1+\mu_{1/s}((L_1\oplus L_2)^*)
=
(1+\mu_{1/s}(L_1^*))(1+\mu_{1/s}(L_2^*)).
\]

The combined nonzero mass is at least either component's nonzero mass. This gives the lower bound on the threshold. Conversely, if both component masses are at most \(\delta_\varepsilon\), then

\[
(1+\delta_\varepsilon)^2-1=\varepsilon,
\]

so the combined mass is at most \(\varepsilon\). Taking infima gives the stated upper bound (with the usual monotonicity/continuity of Gaussian mass in \(s\)).

For \(k\) mutually orthogonal summands, the exact generalization is

\[
1+\mu_t\!\left(\bigoplus_{i=1}^k L_i\right)
=\prod_{i=1}^k(1+\mu_t(L_i)).
\]

Thus an equal component budget \(\delta=(1+\varepsilon)^{1/k}-1\) is sufficient to ensure total nonzero mass at most \(\varepsilon\).

## 4. What this does — and does not — establish

- The factorization is an elementary consequence of orthogonality and nonnegative-series factorization.
- The composition bound is a derived bookkeeping inequality for smoothing thresholds.
- Neither statement is claimed to be new.
- Neither statement by itself gives an LWE hardness result, a cryptographic construction, or quantum security.
- The relevance is methodological: it gives an exact baseline for analyzing block-orthogonal lattice structures and allocating Gaussian-mass error budgets.

## 5. Candidate research question beyond the baseline

**Question Q1.** Can one prove useful, explicit upper and lower bounds for the theta mass or smoothing parameter of a *non-orthogonal* coupled lattice construction in terms of (i) the component lattices and (ii) a quantified measure of cross-block coupling?

A meaningful result must:
1. define the coupled lattice and coupling parameter precisely;
2. state all dimension, determinant, and conditioning assumptions;
3. recover the exact orthogonal formula when coupling is zero;
4. provide a proof with constants and parameter dependence;
5. survive adversarial testing on low-dimensional examples and numerical counterexample searches;
6. explain whether the bound improves any known LWE parameter analysis. No improvement is presumed.

This is a research question, not yet a conjecture or theorem.

## 6. Formalization plan

1. Fix the Lean and Mathlib versions in a dedicated formalization project.
2. Define finite-dimensional Euclidean spaces, lattices, the Gaussian weight, and the theta sum with convergence hypotheses.
3. Prove the orthogonal norm identity and the product identity for the nonnegative series.
4. Prove the nonzero-mass identity.
5. Define the smoothing threshold using one explicitly documented convention and prove the composition bound.
6. Record the exact Lean declarations, build command, toolchain, dependency revision, and axiom output.

No Lean proof is claimed in this note.

## 7. Primary references

- Daniele Micciancio and Oded Regev, *Worst-Case to Average-Case Reductions Based on Gaussian Measures*, FOCS 2004; SIAM Journal on Computing 37(1), 2007.  
  https://cims.nyu.edu/~regev/papers/average.pdf  
  https://doi.org/10.1137/S0097539705447360
- Oded Regev, *The Learning with Errors Problem* (survey).  
  https://cims.nyu.edu/~regev/papers/lwesurvey.pdf
- Oded Regev, *New Lattice Based Cryptographic Constructions*, Journal of the ACM, 2005.  
  https://cims.nyu.edu/~regev/papers/harmonic.pdf  
  https://doi.org/10.1145/1039488.1039490

The references motivate the mathematical setting and its cryptographic relevance; they are not citations for novelty of the derived composition inequality.
