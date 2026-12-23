# VizualLab Template

> *"There is a lot in the world—and your world—that can be understood by building a model of it. AI now gives you the power to do just that."*

**VizualModel** is an open, agent-native framework for building computational models that people can visually explore, interrogate, and modify. Rather than trapping logic inside rigid applications or brittle spreadsheets, a VizualModel project pairs a clean, verifiable simulation core with interactive animations, executable scenario guides, and structured interfaces for AI agents.

Use this repository as a starting point to build a new computational model with VizualLab—or pull its conventions and skills into an existing simulation project. VizualLab provides the shared shell for the model's visualization, controls, Guide, and optional agent connection.

---

## Quickstart (5 Minutes)

1. **Create your project from this template**
   Clone the template into your project directory:
   ```bash
   git clone https://github.com/vizualmodel/vizuallab-template.git my-model
   cd my-model
   ```

2. **Open the project in your coding agent**
   Launch your preferred agentic coding environment (e.g., Antigravity, Claude Code, Cursor, Codex, or GitHub Copilot). The agent will automatically read `AGENTS.md` and discover the modeling, validation, and visual-stack skills in `.agents/skills/`.

3. **Describe the system you want to model**
   Fill in the starter documents at the repository root: [`SPECIFICATION.md`](SPECIFICATION.md), [`ARCHITECTURE.md`](ARCHITECTURE.md), and [`VALIDATION.md`](VALIDATION.md). These become your project's authoritative documents; keep them at the root as the model evolves.

   Start with a plain-language prompt describing the real-world process, mechanism, or question—or provide an existing spreadsheet or specification. For example:
   > *"Read `AGENTS.md` and `docs/vizualmodel-charter.md`. Let's fill in the root `SPECIFICATION.md`, `ARCHITECTURE.md`, and `VALIDATION.md` for an animated 2D model of a 6-station assembly line with buffer queues, takt times, and random machine stoppages."*

4. **Review the blueprint, then build and verify**
   Your agent will establish explicit assumptions and validation checks before generating code, keeping the mathematical core strictly separate from the visual observers and UI controls.

---

## What's Inside

```text
vizuallab-template/
├── README.md                    # You are here
├── AGENTS.md                    # Agent workflow rules, reporting style, and skill routing
├── SPECIFICATION.md             # Project scope, physics/rules, and non-goals
├── ARCHITECTURE.md              # Core, observer, and command boundaries
├── VALIDATION.md                # Validation checks, units, and limits
├── .agents/
│   └── skills/                  # Curated skills for modeling, visual stacks, validation, and review
└── docs/
    ├── vizualmodel-charter.md    # Core scientific and architectural philosophy
    └── vizuallab-concept.md      # VizualLab shell, Guides, scenarios, and agent Bridge design
```

---

## Choose Your Implementation Lane

VizualModel supports two primary execution paths depending on the computational demands of your system:

* **TypeScript Fast Lane (Recommended for most operational & process models)**
  * **Stack:** Pure TypeScript simulation core + HTML5 Canvas / PixiJS (2D schematics and flows) or Three.js (3D physical systems).
  * **Best for:** Production lines, queues, logistics, energy/battery tariffs, financial dynamics, and interactive product configurators.
  * **Why:** Zero compiler overhead, instant browser reload, and rapid coding-agent iteration.

* **High-Performance Physics Lane**
  * **Stack:** Rust core compiled to WebAssembly (`wasm`) + TypeScript/VizualLab frontend.
  * **Best for:** Stiff differential equations, multi-body mechanics, physiological systems, and high-step-count numerical solvers.
  * **Why:** Deterministic, near-native numerical speed in the browser with strict memory and type safety.

---

## Core Design Principles

* **The model is the product:** The computational core runs independently of any user interface or AI agent. Visual views, charts, and agent tools are observers and controllers attached to one authoritative state.
* **Visual intuition over static tables:** Focus on systems where *seeing behavior unfold*—queues building up, flows rerouting, forces interacting—reveals dynamics that static tables and bar charts hide.
* **Agent-first, not agent-dependent:** Models expose structured state and validated commands so an operating agent can run experiments and compare scenarios, while direct controls (start, stop, parameter sliders, executable Guides) work seamlessly offline without an agent connected.
* **Honest validation boundaries:** Every model distinguishes verified calculations and conservation checks from approximations or schematic visuals. Silent mathematical drift is caught early in `VALIDATION.md`.
* **Built to be forked:** Clean module boundaries and readable specifications mean any user—or their coding agent—can adapt an existing model to their own numbers and constraints.

---

## Using VizualModel Skills in an Existing Project

Already have a simulation script or prototype? You don't need to start over. Copy `AGENTS.md` and `.agents/skills/` into the root of your existing repository (or install the skills directory via your agent's skill manager) to apply VizualModel's architectural separation, visual-stack guidance, and validation workflow to your current codebase.

---

## Explore & Connect

* **Live Showcase & Docs:** [vizualmodel.ai](https://vizualmodel.ai)
* **Model Catalogue:** [blueprints.vizualmodel.ai](https://blueprints.vizualmodel.ai)
* **Contributing:** Have a well-validated model or improvement to the starter skills? Open an issue or pull request—curated community models are welcome in the blueprint ecosystem.
