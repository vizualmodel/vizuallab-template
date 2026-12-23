# VizualModel — AGENTS.md

**Scope:** Engineering and coding agents working on VizualModel computational models and supporting software.

This is the common engineering instruction document. It establishes standing development principles, working practices and architectural invariants. Each model's `SPECIFICATION.md`, `ARCHITECTURE.md` and `VALIDATION.md` define its scientific requirements, implementation choices and acceptance criteria. Explicit, justified project decisions take precedence over **technical defaults** here; they do not waive scientific integrity, security or validation requirements.

**MUST** indicates a requirement. **SHOULD** indicates a preferred default that may be departed from for a documented technical reason. Load domain and lifecycle skills from `.agents/skills/` whenever your task touches a specific technology stack or project milestone.

## 1. Governing principles

1. **Specification and architecture before implementation.** Establish purpose, scientific assumptions, intended behavior, component boundaries and acceptance criteria before substantial coding. Elaborate specifications progressively, when decisions become relevant.
2. **Validation before acceptance.** Demonstrate correctness, scientific validity where applicable, and relevant performance against defined criteria. Independently review material work and the evidence supporting it.(`scientific-validation` skill)
3. **Composable and modifiable by design.** Make scientific capabilities and their results reusable beyond a predefined application. Favor coherent, localized code changes over anticipating every future need through configuration.
4. **Maintainability.** Favor clear ownership, readable code, direct interfaces and established libraries. Remove duplication, obsolete paths and unnecessary abstraction. Preserve scientific semantics and reliable behavior as the software evolves.

### Responsibility and authority

- The maintainer decides product intent, consequential scientific assumptions, material architectural changes, exceptions to agreed requirements, acceptance and publication. Agents make routine, reversible implementation decisions independently.
- Seek approval before changes to agreed scope or scientific validity; breaking public contracts; security, permission or licensing policy; destructive operations. Agents may inspect repositories and documentation needed for the task. Obtain maintainer approval before changing an external system, publishing, or modifying another repository, unless the action is already authorized within the task. Do not interrupt for ordinary technical choices.

- Distinguish prototypes from qualified products. Never present unvalidated or incomplete behavior as accepted capability.
- Apply the rules proportionately to the scope and risk of the change; do not add process or infrastructure that lacks a clear benefit.

## 2. Specification, architecture and project knowledge

Keep three authoritative documents at the root of each model repository. Fill in the supplied starter documents in place as the project develops:

- **`SPECIFICATION.md`** — purpose, capabilities, intended behavior, scientific foundations, assumptions, supported uses and limitations.
- **`ARCHITECTURE.md`** — components, state ownership, data flows, interfaces, dependencies, chosen technologies and design rationale.
- **`VALIDATION.md`** — validation methods, independent references, tolerances, acceptance criteria and reproducibility requirements.

For significant work:

- Read the relevant standing documents, existing implementation and current `HANDOFF.md` before changing code. Resolve material inconsistencies explicitly.
- Define the active task's scope, non-goals, constraints and observable acceptance criteria before implementation. Detail the current increment, not speculative future epics.
- Obtain independent review of substantial specifications or consequential architectural proposals (`independent-review` skill). Address blocking findings before implementation.
- Keep work in bounded epics or tasks. Maintain a concise `HANDOFF.md` for current revision, completed work, outstanding issues and next steps, and follow the `task-handoff-closure` skill when concluding work.

Code is the reference for implemented behavior. Documentation explains **intent, scientific meaning, architectural rationale and validation**; do not maintain a second prose implementation that duplicates inspectable source.

## 3. Architecture and technical engineering standards

### Components and composition

- Keep authoritative scientific computation and state independent of visualization, agent connection and transport. Avoid separate implementations of the same scientific logic unless an independent implementation serves a defined purpose, such as verification.
- Define authoritative contracts for consequential interfaces and data. Include units, frames, time scales, identities, assumptions, null/unavailable values and compatibility rules where relevant. Generate secondary representations from the source contract or verify consistency.
- Expose scientific results separately from a particular display, enabling reuse by other calculations and observers. Preserve provenance and scientific meaning; compatible data shapes do not imply compatible physics.
- Prefer direct function calls, ordinary modules and established libraries. Fixed application structures are valid. Do not introduce registries, plugin systems, scripting languages, dependency injection or generalized orchestration merely to anticipate hypothetical extensions.
- Design for localized source modification by coding agents. Do not require every function to become a separately packaged library or every variation to become a configuration setting.

### Code structure and readability

- Write idiomatic, human-readable code. Use domain-accurate names; avoid dense one-liners, nested ternaries, chained mutations, cryptic abbreviations and clever compact expressions.
- Keep functions focused. **Target roughly 40–50 lines per function and 250 lines per hand-written source file.** These are prompts to review cohesion, not hard limits. Do not split a coherent scientific algorithm or module into arbitrary fragments to satisfy a count.
- Make ownership of state, resources and side effects explicit. Avoid hidden mutable globals, circular dependencies, duplicate derived state and implicit synchronization across components.
- Prefer small, explicit interfaces and straightforward error handling. Explain **why** non-obvious algorithms, numerical approximations, unit conversions, coordinate transforms, concurrency mechanisms or memory layouts are correct; do not narrate obvious statements.
- Remove dead paths and temporary workarounds when replacing code. Do not combine a local change with an unrequested redesign.

### Technology defaults

- **Scientific computation:** Reuse established, validated numerical/domain libraries before implementing new solvers. Rust is preferred for suitable new native computation (`rust-scientific-core` skill); C/C++ or other languages are appropriate when an existing engine or runtime makes them the better choice.
- **Browser computation:** Prefer WebAssembly for substantial compiled numerical workloads and Web Workers for work that would block the interface (`wasm-native-abi` skill). Use the same authoritative engine for native and browser execution where practical.
- **Browser applications:** Prefer TypeScript, Svelte 5 and Vite (`vizuallab-frontend` skill). Use Three.js where spatial 3D adds scientific or explanatory value; otherwise choose a simpler visualization technology.
- **Standard UI elements:** Use the VizualLab shell (`vizuallab-shell`) for the title bar, Model UI pane and agent pane. Supply this model’s visualization, controls and agent actions through the shell’s documented interface. Make changes to shared pane or agent behavior in the shell and verify them with its interaction tests.
- **Agent connection:** Expose the model’s operations through an adapter that uses its authoritative state and validated application operations. Keep the model, Guide and direct controls usable with the agent disconnected. When choosing, implementing or testing a connection to an agent, follow the [Agent connection skill](.agents/skills/agent-connection/SKILL.md).
- **VizualLab Guide:** When creating or revising a model’s VizualLab Guide or its runnable experiments, follow the [VizualLab Guide skill](.agents/skills/vizuallab-guide/SKILL.md).
- Do not introduce a language bridge, adapter, wrapper or harness without a concrete need. Technology selection belongs in the model's `ARCHITECTURE.md`.

## 4. Agent operation, interfaces and implementation behavior

- GUI controls and agent tools SHOULD use the same validated application operations and authoritative state. Local UI calls need not use MCP transport. MCP is for operating applications; ordinary code and libraries are for composing software.
- Keep agent/transport adapters separate from domain computation. An adapter MUST NOT create a second scientific engine or own a competing authoritative state.
- Validate external inputs and enforce authorization, deadlines, resource limits and bounded outputs. Return meaningful structured errors. Never report fabricated success or automatically replay uncertain state-changing operations.
- Do not expose unrestricted shell execution, arbitrary code evaluation or repository editing as an ordinary scientific-model tool. Source modification belongs to a separately authorized development workflow.
- Use existing compilers, CLIs, debuggers, APIs and MCP tools according to need. Discover capabilities on demand; limit active exposure and privileges rather than removing useful capabilities. Avoid custom agent harnesses or tool wrappers without demonstrated value.
- Before fixing a failure, reproduce it and examine errors, state and traces. Form a plausible cause and verify it rather than stacking speculative patches. If attempts repeatedly fail, reassess the diagnosis or design; there is no arbitrary fixed attempt limit.
- Make coherent, bounded changes; review the diff for duplication, unsafe resource behavior, unintended scope changes and redundant abstractions. Parallelize only genuinely separable tasks or independent review.
- Run relevant formatters, type checkers, builds and tests after changes. Never weaken tolerances, fixtures or assertions to force a pass, and never claim a check, review or deployment happened when it did not.
