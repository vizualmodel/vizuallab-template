# VizualLab — Interactive Model Environment

**Concept document · Revised draft · 23 November 2026**  
**Status:** Proposed direction for discussion in the VizualModel project; not an implementation specification or an amendment to `AGENTS.md`.

## 1. Purpose

A VizualModel model should be easy to **discover, understand, operate, investigate and extend** without requiring users to understand its source code or development history.

**VizualLab** is the name of the **interactive model environment** associated with a VizualModel model. It brings together the model's scientific capabilities and visualizations, its interactive Model Guide and scenarios, direct controls, agent access through the Bridge, and permissioned source-level extension. These elements belong to one coherent model-working experience, even though they do not all depend on one another to function.

The model remains the product. VizualLab is not a separate monolithic application or a new mandatory runtime; it describes how a model is presented, explored, operated and extended. It does not turn VizualModel into a general-purpose agent platform.

The environment serves both first-time users learning what a model can do and experienced users conducting investigations beyond its initially anticipated use cases.

## 2. What the user experiences

A user discovers a model through the VizualModel catalog and opens it. The model can run independently, with a meaningful default visualization and a prominent **Guide**.

The Guide explains the questions the model can investigate and shows a small, curated selection of executable examples. Each example presents the scientific question, explains its assumptions and limits, and offers a direct **Run** action. That action configures and operates the real model, displaying actual results rather than canned demonstrations.

The user may then change parameters through direct controls, ask an agent to interpret results or explore further, and save the useful setup as a named scenario. The saved scenario can be reopened and rerun without depending on an agent. If the model lacks an important capability, the user may authorize a coding agent to add it and then use the resulting functionality in ordinary investigations and scenarios.

A model's graphical interface need not expose every capability as a permanent control. Visualization, direct manipulation, executable guidance and conversation are complementary ways to work with the **same model state**.

## 3. The parts of the environment

The components below are **all within the scope of VizualLab**. Their separation reflects responsibilities and optional dependencies, not separate products or a hierarchy of importance. In particular, the Bridge is an integral *conceptual* part of VizualLab's agent-connected experience, while the Guide, scenarios and model operation continue to work without it.

### 3.1 Scientific or analytical model

The underlying model owns its meaningful state, calculations, data, assumptions, limitations and qualified operations. Components should expose reusable scientific results, including relevant units, reference frames, time conventions, provenance and validity boundaries. The Lab must not introduce a competing model of scientific truth.

### 3.2 Visual application and observers

The visual application makes relevant aspects of the model observable and directly controllable. Observers may be 3D visualizations, charts, tables, annotations or other representations. Observers consume authoritative model results rather than independently reimplementing scientific calculations. A conventional GUI remains valuable, but it does not define the limits of model functionality.

### 3.3 Interactive Model Guide

The Guide is **executable documentation**: an intentionally designed, locally available interactive presentation—often HTML-based—for discovering the model through actual use. It combines a concise introduction, well-explained investigations, scientific illustrations, controls that launch real experiments, progressive theory, assumptions, limitations and references.

Its presentation should be attractive, legible and scientifically meaningful—closer to an interactive scientific exhibit than an administration dashboard. Claims of supported capability must correspond to the installed model version and its documented qualification. It remains useful offline and without an agent.

The Guide is not simply a list of prompts or a set of screenshots. It can offer agent-assisted explanation, but a curated **Run** action should normally use deterministic model operations.

### 3.4 Scenarios and investigations

A **scenario** is a reusable recipe for a model investigation. At minimum, it identifies the relevant model/version compatibility, configuration and inputs, selected calculations and observers, and sufficient explanation for someone to understand what is being run and why.

There are two natural sources of scenarios:

- **Curated scenarios**, shipped with a model and presented in the Guide.
- **Personal scenarios**, saved by users after configuring or modifying an investigation through either graphical controls or an agent.

A scenario is **not** the same as an executed run. Execution produces fresh results, run identity and provenance. Numerical results, checkpoints and other completed research artifacts remain distinct from the recipe that generated them. A scenario can be imported, inspected and validated before execution; it must not be a vehicle for executing arbitrary untrusted code.

At this stage, scenario compatibility is primarily **within a model**. A universal cross-model scenario format, scenario exchange service or shared scripting language is not assumed.

### 3.5 Agent access and the local Bridge

**The Bridge is part of VizualLab.** It supplies the agent-connected side of the interactive model environment, not an unrelated accessory. Its deployment and connection are optional for an individual user or session because direct UI operations, the Guide and scenarios must also work independently.

The Bridge connects a user's chosen operating agent to the actual model instance and its existing operations, with explicit identity, session routing and permissions. Agent and GUI must not create competing scientific state or inconsistent commands.

The Bridge is an access, session-routing and authorization mechanism, **not a requirement for Guide or scenario execution**. A model remains operational when the agent is unavailable or disconnected. Functional independence is not a reason to exclude the Bridge from VizualLab's scope.

The ordinary operating agent may investigate, explain and control the model. Requesting source changes is a separate operation with stronger permissions, explicit approval and review of the resulting modifications. The source-modification workflow can delegate to a coding agent with an isolated workspace, tests and a proposed preview. Merely opening a Guide example never grants code-editing privileges.

### 3.6 Composable and modifiable software

Scientific data, calculations and observers should be reusable through ordinary software interfaces. Composition primarily uses established functions, modules and libraries, not MCP calls between internal components.

An agent first uses capabilities the model already has. When a requested capability is missing, a coding agent can make a localized **source-level composition or modification**, validate it and present the new capability for approval. The resulting capability becomes part of the modified model and can be reused without repeating an LLM-mediated workflow.

MCP remains appropriate for **discovering and operating** capabilities from outside the application. Code Mode may later help orchestrate multiple calls, but it is not a dependency or immediate objective. We do not require a plugin registry, generic runtime code interpreter or new composition framework.

## 4. One model, multiple interaction paths

The following is a **logical relationship**, not a required process or technology architecture:

```text
             Interactive Model Guide ─── Curated and saved scenarios
                       │                              │
             Direct controls / UI ─────────────────────┤
                       │                              │
         Operating agent ── optional Bridge ───────────┤
                                                      ▼
                             Authoritative model operations and state
                                       │
                     Scientific calculations, data and results
                                       │
                         Graphical and analytical observers

         Authorized coding agent ── reviewed source modification
                                      │
                                      └── extends model capabilities
```

The specific code paths can differ between browser, native and other model runtimes. The governing requirement is consistent model identity, operation semantics, validation and state—not uniform transport everywhere.

## 5. What we expect to gain

**Discoverability.** A user can see meaningful possibilities immediately rather than first having to invent the right agent question.

**Learning by doing.** Theory and results are connected by executable, scientifically qualified investigations.

**Reuse.** Useful setups can be run again, modified and shared through explicit portable recipes where supported.

**Extensibility.** Unanticipated investigations can become normal software capabilities through authorized source-level composition.

**Product assessment.** A new feature can be demonstrated by an actual scenario. A product owner evaluates what can be done and how it feels; independent engineering agents can examine the code and qualification evidence.

**Independence.** A good model and its Guide remain valuable without a specific LLM provider, Bridge installation, cloud service or VizualModel workspace.

## 6. Scientific and trust boundaries

- Real runs and actual observations must be distinguishable from schematic previews, explanations and saved recipes.
- Scenario execution uses the model's validated commands, preserves authorization and handles existing work, cancellation, failure and resource limits explicitly.
- Scientific assumptions, limits of qualification and provenance remain visible; a runnable demonstration does not itself establish scientific validity.
- Agent access cannot silently become permission to edit source or filesystem state.
- Models and curated guides should be usable locally/offline where their runtime permits. Any optional external dependency must be disclosed.
- Executable guide content must stay aligned with actual installed capabilities; obsolete or incompatible scenarios must fail clearly rather than silently reinterpret science.

## 7. Relationship to the wider VizualModel ecosystem

The **Model Ecosystem Charter** states what VizualModel is trying to achieve. **`AGENTS.md`** governs how its software is engineered and validated. This document describes the **environment in which a model is presented, operated, explored and extended**. It is not a coding-agent instruction manual.

`vizualmodel.ai` introduces models and their demonstrated value. `blueprints.vizualmodel.ai` supports model discovery and distribution. A VizualLab experience is associated with a model, not a mandatory central workspace. **vmblu** may eventually provide a more persistent, cross-model research environment; it is not required for the Lab or ordinary model use.

VizualLab should be understood as the **interactive model environment**, encompassing its model-facing Guide, scenarios, controls, agent access, Bridge and authorized extension workflow—not a separate monolithic application that all models must adopt. Models may have different presentation needs and runtimes while retaining the same underlying principles.

## 8. Is it a harness?

**Not primarily.** An agent harness usually concerns the infrastructure around an agent—its execution loop, tools, context, permissions, evaluation and orchestration. VizualLab instead concerns the **model and the user's working environment around it**. An agent is one of several interfaces.

The Bridge and source-delegation facilities contain harness-like elements, and the environment might acquire more agent-runtime responsibilities later. But we should not build or name it as a harness unless actual use requires those responsibilities. VizualModel's focus remains the models.

---

**Working proposition:** *A model should explain what it can do, demonstrate it through real computation, let the user preserve the investigation, and support further exploration or modification through an agent—without making the agent a prerequisite.*