# [Model Name] — SPECIFICATION.md

**Model ID:** `[model-slug]` · **Model Version:** `0.1.0` · **Status:** Draft

---

## 1. Purpose & Product Intent
[2–3 sentences describing the real-world system, why visualizing/animating its dynamics matters, and who explores or forks it.]

### Supported Uses (v1)
* [Primary exploratory or educational use case]
* [Primary operational, analytical, or "what-if" intervention use case]
* Running, comparing, and exporting reproducible parameter scenarios via UI controls, executable Guides, or an operating agent.

### Explicit Non-Goals (v1)
* **Not a certified operational, clinical, or safety-critical decision system:** [State domain-specific disclaimer clearly.]
* **Out-of-scope physics/detail:** [e.g., No 3D CFD / no cellular kinetics / no ERP live write-back in v1.]

---

## 2. System Mechanisms & Level of Abstraction
State clearly what is computed mechanistically versus approximated or rendered schematically:

| Layer / Subsystem | What Is Computed | Scientific / Engineering Interpretation |
| :--- | :--- | :--- |
| **[Core Mechanism 1]** | [Equations, state rules, or discrete-event logic] | [e.g., Lumped 0D balance / deterministic queue; not spatial PDE] |
| **[Core Mechanism 2]** | [Coupling rules, delays, or constraints] | [Validity scope and simplifying assumptions] |
| **[Visual / Spatial View]** | [2D Canvas schematic / 3D mesh / particle flow] | [State-driven visual observer; clarify what is exact vs. illustrative] |

---

## 3. Parameters, Observables & Interventions

### Key Adjustable Parameters
* `[param_name]` (`[unit]`, default `[value]`, valid range `[min..max]`): [Physical or operational meaning.]

### Observable Quantities & Views
* **Primary visual stage:** [What moves, flows, or changes color/shape in real time.]
* **Synchronized plots & readouts:** [Time-series traces, phase plots, throughput/efficiency metrics.]

### Curated Scenarios (Guide Experiments)
1. **Baseline (`baseline`):** [Nominal operating regime and expected behavior.]
2. **[Scenario 2]:** [Specific perturbation and the causal cascade it demonstrates.]
3. **[Scenario 3]:** [Edge case or bottleneck regime.]

---

## 4. Assumptions, Limitations & Validity Boundaries
* **Key assumptions:** [List fixed boundary conditions, constant parameters, or idealized couplings.]
* **Known breakdown regimes:** [Parameter combinations where the model ceases to be realistic or supported.]