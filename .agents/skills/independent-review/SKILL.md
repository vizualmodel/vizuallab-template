---
name: independent-review
description: Protocol for conducting rigorous, evidence-based independent reviews of specifications, architectural proposals, pull requests, and periodic architectural drift audits.
---

# Independent Review & Audit Protocol

Apply this protocol when reviewing substantial specifications, consequential architectural proposals, completed implementation increments, or periodic codebase health audits.

## 1. Review Posture & Evidence Standard
- **Examine actual source code, diffs, and validation artifacts directly**—never rely solely on an implementation agent's summary or self-report.
- Never claim a check, review, or verification occurred if you did not execute or inspect it directly.

## 2. Material Work Review Checklist
Evaluate every material change across five dimensions:
1. **Requirements & Scope Coverage:** Does the work satisfy `SPECIFICATION.md` and the active task's acceptance criteria without unrequested redesigns?
2. **Scientific Assumptions & Integrity:** Are units, frames, time scales, edge cases, and failure modes handled without silent approximations or fabricated fallbacks?
3. **Architectural Integrity:** Is scientific state kept strictly separate from UI, transport, and adapters? Are functions (~40–50 lines) and files (~250 lines) cohesive with explicit state ownership?
4. **Failure & Resource Behavior:** Are external inputs validated, bounds checked, worker/GPU resources cleaned up, and error paths tested?
5. **Test & Validation Quality:** Do tests verify actual behavior rather than tautologies, and are tolerances intact?

## 3. Findings & Resolution
- Classify findings clearly into **blocking** (must fix before implementation/acceptance) and **non-blocking** (improvements or minor cleanup).
- Blocking findings must be resolved in code/docs or explicitly waived via a maintainer-accepted exception recorded in the standing documentation.

## 4. Periodic Drift Audits
When invoked for a periodic maintenance review, inspect specifically for:
- Architectural drift and duplicated scientific logic across layers
- Stale interface contracts or documentation contradicting source code
- Security, permission, or resource-leak risks
- Gaps in scientific validation coverage
Correct demonstrated problems locally without using the audit as an excuse for speculative restructuring.