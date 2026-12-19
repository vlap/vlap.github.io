---
title: "Physics, Information & AI Agents in Climate Research"
date: 2026-11-20T11:00:00+01:00
draft: false
type: "posts"
event: "CVC seminar, BSC"
year: 2026
location: "Barcelona"
summary: "State compression, evolution control, and closed-loop data assimilation: a numerical physicist's framework for AI coding agents and verification (CVC seminar, November 2026)."
tags: ["Numerical Methods", "Data Assimilation", "Verification"]
---

**Climate Variability and Change (CVC) Seminar, BSC** · Barcelona · November 2026 · [cvc-commons](https://github.com/vlap/cvc-commons)

> Classical physics, numerical PDE solvers, and machine learning share three mathematical operations: compressing state, controlling trajectory evolution, and stabilizing computation. In scientific software engineering, wrapping an LLM in deterministic verification tools turns open-loop token generation into closed-loop data assimilation.

## 1. Three Shared Operations Across Physics, Solvers, and ML

1. **State Compression:** Classical thermodynamics and symmetries reduce 10<sup>23</sup> degrees of freedom to macroscopic variables. Numerical solvers discretize fields onto meshes and spectral harmonics. Neural compressors map high-volume reanalysis archives onto low-dimensional latent manifolds—achieving >1,000× compression on ERA5 ([Mirowski et al., 2024](https://arxiv.org/abs/2407.11666); [Han et al., 2024](https://arxiv.org/abs/2405.03376)).
2. **Evolution Control:** Physical laws of motion and subgrid closures parallel Runge–Kutta time-stepping and Kalman/4D-Var assimilation. In language models, pre-training cross-entropy fits a broad prior, while preference post-training and low-temperature decoding sharpen the output distribution (`q_k ∝ p_k^(1/T)`). That mode concentration makes JSON schemas, Bash, Python, and Fortran tool calls reliable, at the cost of sample diversity unless temperature is raised or an external random number generator is called.
3. **Stability and Adjoints:** Least-action principles (`δS = 0`), discrete adjoints, and CFL stability bounds mirror backpropagation and spectral bounds (`|λ| ≤ 1`) used to prevent rollout blowup.

## 2. AI Agents as Closed-Loop Data Assimilation

A standalone LLM acts like an open-loop free-running forecast: with no observations, small truncation errors compound into drift and hallucination. An AI coding agent wraps that compressed prior in closed-loop data assimilation:

- **Prior proposal (`Δx`):** The model proposes a code patch, schema update, or diagnostic script.
- **Deterministic operators:** Compilers, `pytest`, schema validators, and climate tools (`CDO`, `NCO`) execute the change—never ask text tokens to integrate PDEs or fake random draws.
- **Observation feedback (`y_obs − H(x)`):** Compiler errors, test failures, `cdo diff` output, and mass-conservation budgets feed back into the loop to damp errors at every step.

## 3. The Downstream Verification Bottleneck

When syntax generation becomes cheap, the engineering bottleneck shifts downstream to verification tax, hypothesis selection, and guarding against illusions of understanding ([Messeri & Crockett, 2024](https://doi.org/10.1038/s41586-024-07146-0)). Durable engineering value sits in defining clean data contracts, enforcing physical conservation invariants, and maintaining deterministic CI harnesses such as [`cvc-commons`](https://github.com/vlap/cvc-commons).
