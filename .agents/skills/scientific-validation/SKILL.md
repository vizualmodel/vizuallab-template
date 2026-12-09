---
name: scientific-validation
description: Procedures for defining acceptance criteria, verifying numerical convergence and scientific validity, protecting test tolerances, and recording reproducible evidence in VALIDATION.md.
---

# Scientific Validation & Qualification Workflow

Apply this workflow when designing validation suites, running convergence or reference benchmarks, or updating `VALIDATION.md` for a VizualModel component.

## 1. Distinguish Verification & Validation Tiers
Define meaningful acceptance criteria and quantitative thresholds before final qualification, separating three distinct claims (one does not establish the others):
1. **Software correctness:** Contracts, error paths, cancellation, memory bounds, and UI/agent workflows behave as specified.
2. **Numerical correctness:** Solvers converge at expected rates, conserve physical invariants, and match analytic solutions within defined numerical tolerances.
3. **Scientific validity:** Model outputs agree with independent empirical or reference data within domain tolerances across documented operating regimes.

## 2. Design Risk-Appropriate Tests
- Test according to actual risk: analytic test cases, independent reference datasets, numerical convergence orders, physical invariants, interface contracts, error/cancellation paths, resource/permission boundaries, and realistic performance benchmarks.
- **Parity check rule:** Comparing a wrapper or Wasm port against the *same* underlying scientific engine is a useful runtime parity check, **not** independent scientific validation.
- When composability or modifiability is a stated goal, evaluate it through an actual representative extension—recording whether changes remained localized and whether components were reused without unrelated rewrites.

## 3. Evidence & Tolerance Integrity
- **Never weaken tolerances, fixtures, or assertions to force a passing test.** If an existing test or reference is wrong, justify the correction with documented evidence.
- Reuse expensive previous qualification results only when all relevant scientific inputs, assumptions, source code, dependencies, and test conditions remain unchanged. Rerun whenever change or risk warrants it.
- Preserve reproducible evidence including:
  - Exact source revision (commit hash)
  - Inputs, parameters, and solver settings
  - Independent reference sources and acceptance thresholds
  - Execution environment and conditions
- Distinguish original observations from reruns, and explicitly disclose untested regimes, known failures, and model limitations in `VALIDATION.md`.