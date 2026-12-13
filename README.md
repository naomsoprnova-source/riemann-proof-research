# Riemann Proof Research

An independent, evidence-driven workspace for examining the claimed proof of the Riemann Hypothesis associated with Levent Alpoge and its Lean formalization.

## Status

This repository does not claim to prove the Riemann Hypothesis or to have independently verified the complete claimed argument.

## Four distinct verification levels

1. **Lean kernel checking:** specified declarations are accepted by Lean in a specified environment.
2. **Reproducible build:** the pinned source revision builds cleanly with pinned dependencies and toolchain.
3. **Mathematical audit:** formal statements, definitions, assumptions, and dependencies faithfully represent the intended mathematics.
4. **Scientific validation:** independent expert scrutiny and acceptance by the mathematical community.

A successful build alone does not establish the mathematical claim.

## Research plan

- Pin the exact upstream source revision under review.
- Reproduce its build without silently changing dependencies or assumptions.
- Trace the main theorem through intermediate results and imported libraries.
- Record axioms, admitted proofs, external assumptions, and trust boundaries.
- Compare formal statements with their intended mathematical meanings.
- Maintain an evidence-based log of claims, checks, and unresolved questions.

## Evidence labels

- **Verified:** directly checked against a pinned source or reproducible command output.
- **Reported:** stated by an upstream project or third party, but not independently reproduced here.
- **Open:** not yet checked or still under investigation.
- **Disputed:** conflicting evidence or a claim needing clarification.

## Reporting standard

Every substantive conclusion must identify the source revision, relevant file or declaration, and verification method. Never describe the hypothesis as proved solely because a Lean build succeeds.

## Starting references

- Upstream Lean project: https://github.com/lsernau/grh-lean
- Independent reading map (working draft): https://github.com/nasqret/riemann-rev
- Human-readable exposition (work in progress): https://riemann.tamnd.com/

These are starting points, not endorsements or proof of correctness. Check their current contents and revisions before relying on them.
