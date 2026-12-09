# [Model Name] — VALIDATION.md

**Model Version:** `0.1.0` · **Qualification Status:** `[In Development | Qualified Educational / Architectural Showcase]`

---

## 1. Scientific & Engineering Integrity Rules
* Automated verification tests run headless against `[model-slug]-core` before any UI or scenario release is accepted.
* Acceptance tolerances and conservation assertions must never be weakened to force a passing build.
* Visual fidelity must never be presented as proof of numerical or physical validity.

---

## 2. Numerical & Conservation Invariants (Universal Gates)

| Check | Requirement / Tolerance | Verification Method |
| :--- | :--- | :--- |
| **Conservation Law** | [e.g., Total mass / volume / item count conserved within `< 1e-6` or exact discrete balance] | Asserted across a full multi-cycle run. |
| **Domain Positivity & Bounds** | [e.g., No negative stocks, volumes, capacities, or `NaN`/`Infinity` values] | Tested at nominal and extreme parameter bounds. |
| **Step / Timestep Convergence** | Max relative difference in summary metrics `< [0.5%]` when halving `dt` (or replicating seeds) | Automated comparison across baseline and stiff regimes. |
| **Determinism & Runtime Parity** | Identical outputs (`< 1e-9` or exact match) for identical seed and parameters | Headless test runner vs. browser runtime parity check. |
| **Scenario & Revision Integrity** | Incompatible `model_version` rejected without state mutation; mixed-revision intervals excluded | Negative recipe tests + mid-cycle parameter-change test. |

---

## 3. Domain Baseline & Perturbation Acceptance Tests

### A. Nominal Baseline Targets
Under default parameters, steady-state summary metrics must fall within:

| Metric | Target Range | Units | Reference / Rationale |
| :--- | :--- | :--- | :--- |
| **[Metric 1]** | `[min–max]` | `[unit]` | [Literature, analytical formula, or benchmark source] |
| **[Metric 2]** | `[min–max]` | `[unit]` | [Literature, analytical formula, or benchmark source] |

### B. Perturbation & Causal Signature Tests
1. **[Perturbation 1 — e.g., Bottleneck slowdown / Valve stenosis]:**
   * [Expected quantitative or directional shift in Metric A and Metric B.]
2. **[Perturbation 2]:**
   * [Expected quantitative or directional shift.]

---

## 4. Qualification Envelope

| Evidence Tier | Status | Scope & Remaining Limitations |
| :--- | :--- | :--- |
| **1. Software & Runtime Parity** | `[Pending | Verified]` | Automated unit, scenario, adapter, and UI smoke checks. |
| **2. Numerical & Conservation Checks** | `[Pending | Verified]` | Conservation, bounds, and step convergence within supported parameter ranges. |
| **3. Domain Calibration / Plausibility** | `[Pending | Verified]` | [e.g., Matches analytical queuing theory / textbook ranges; not calibrated to proprietary plant data.] |
| **4. Visual Representation** | `[Pending | Verified]` | [e.g., Schematic 2D layout reflects exact buffer counts; spatial dimensions are illustrative.] |