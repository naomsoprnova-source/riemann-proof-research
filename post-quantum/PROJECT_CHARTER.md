# Post-Quantum Mathematics Research Track

## Purpose
Investigate whether sharper, formally verified results about Gaussian mass, theta series, and lattice geometry can yield useful parameter bounds or proof techniques for lattice-based post-quantum cryptography.

This is a separate research track from the Riemann Hypothesis source audit. It does not claim a new cryptographic construction, a new hardness assumption, or a security proof.

## Chosen direction
- **Goal:** mathematical foundations relevant to post-quantum cryptography.
- **Method:** extend established mathematics and seek genuinely new, falsifiable results.
- **Initial area:** Gaussian mass and theta series of lattices, the smoothing parameter, and their role in LWE-based reductions.

## Why this area?
The literature connects Gaussian measures on lattices and Fourier analysis to worst-case/average-case reductions for lattice problems. In particular, the smoothing parameter controls when Gaussian mass on a dual lattice is sufficiently concentrated near zero. These are mathematical ingredients in the analysis of LWE and lattice-based cryptography.

Starting references:
1. Daniele Micciancio and Oded Regev, *Worst-Case to Average-Case Reductions Based on Gaussian Measures*, FOCS 2004; SIAM Journal on Computing 37(1), 2007. https://cims.nyu.edu/~regev/papers/average.pdf ; https://doi.org/10.1137/S0097539705447360
2. Oded Regev, *The Learning with Errors Problem* (survey). https://cims.nyu.edu/~regev/papers/lwesurvey.pdf
3. Oded Regev, *New Lattice Based Cryptographic Constructions*, JACM 2005. https://cims.nyu.edu/~regev/papers/harmonic.pdf ; https://doi.org/10.1145/1039488.1039490

## Research stages
1. Reproduce standard definitions and identities from primary literature.
2. Formalize baseline lemmas in Lean, with pinned Lean/Mathlib versions.
3. Search for extensions beyond the orthogonal direct-sum case, especially perturbative or weakly coupled lattice decompositions.
4. State conjectures with explicit hypotheses and attempt proofs or counterexamples.
5. Only if a mathematically useful result survives review, investigate whether it improves an LWE reduction, parameter bound, or cryptographic proof.
6. Treat cryptographic security as a separate obligation: define an adversary model, assumptions, reductions, and concrete parameters; obtain independent cryptanalysis.

## Evidence labels
- **Established:** a result directly supported by a cited published source.
- **Derived here:** a proof written in this project from stated assumptions; not necessarily new.
- **Formalized:** checked by Lean at a recorded source revision and toolchain.
- **Candidate conjecture:** precise statement not yet proved.
- **Novelty unverified:** no claim of originality until a literature search and expert review support it.
- **Cryptographic relevance unverified:** no security claim follows from a mathematical identity alone.

## Non-goals and safety rails
- Do not describe the work as a theory stronger than the Riemann Hypothesis.
- Do not claim quantum resistance merely because a problem involves lattices.
- Do not propose replacing standardized cryptography in real systems.
- Do not confuse passing tests, Lean kernel checking, or a proof of a lemma with a cryptographic security proof.
- Preserve counterexamples, failed approaches, assumptions, and negative results.

## First milestone
Prove and formalize the exact factorization of Gaussian theta mass for orthogonal direct sums, derive its smoothing-parameter composition bound, and then identify what genuinely remains open beyond that baseline.

Initial technical note: [001 — Orthogonal direct sums and Gaussian mass](notes/001-orthogonal-sum-theta-factorization.md).
