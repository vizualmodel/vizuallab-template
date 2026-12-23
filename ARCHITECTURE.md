# [Model Name] — ARCHITECTURE.md

**Execution Lane:** `[TypeScript Fast Lane | Rust/WASM Core]` · **Model Version:** `0.1.0`

---

## 1. Architectural Boundaries (VizualModel Invariants)

1. **Headless, authoritative core:** All domain state and time-stepping live inside the computational core, completely independent of rendering, UI frameworks, and AI agent transport.
2. **Single session command surface:** UI controls, executable Guides, and the operating-agent adapter all mutate state through the same validated session command layer.
3. **Read-only observers:** 2D/3D scenes, plots, and metric panels read state snapshots; they never own competing simulation logic or mutate physics/domain rules directly.
4. **Offline-first independence:** The model, its interactive controls, and its curated Guide scenarios run completely offline with zero dependency on an active Bridge connection.
5. **Parameter-revision integrity:** Every parameter edit increments a monotonic `param_revision` epoch. In-flight intervals spanning a parameter change are flagged as mixed-revision and excluded from steady-state metrics, baseline captures, and agent comparisons.

---

## 2. System Topology

```text
┌──────────────────────────────────────────────────────────────────────┐
│  VizualLab Shell / Frontend                                          │
│  ┌──────────────────────┐  ┌──────────────────┐  ┌────────────────┐  │
│  │ Visual & Plot        │  │ Guide & Controls │  │ Agent Pane     │  │
│  │ Observers            │  │ (Scenarios/UI)   │  │ (via Bridge)   │  │
│  └──────────┬───────────┘  └────────┬─────────┘  └───────┬────────┘  │
└─────────────┼───────────────────────┼────────────────────┼───────────┘
              │ read-only snapshots   │ validated commands │ validated commands
              ▼                       ▼                    ▼
┌──────────────────────────────────────────────────────────────────────┐
│  Session State & Command Layer (TypeScript)                          │
│  • Authoritative session state, input bounds, param_revision epochs, │
│    versioned JSON scenario import/export, baseline snapshots         │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │ typed interface / worker ABI
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│  [model-slug]-core ([TypeScript | Rust → WASM])                      │
│  • [Domain subsystem 1]                                              │
│  • [Domain subsystem 2]                                              │
│  • Conservation checks, summary metrics, steady-state detector       │
└──────────────────────────────────────────────────────────────────────┘
```

## 3. Core Modules & Responsibilities

core/[state & solver]: [Define state variables, step advancement dt, and deterministic PRNG seed handling.]

core/[metrics]: [Define interval/cycle aggregators tagged with param_revision.]

session/[commands & scenarios]: [Define validated setters, reset/step/run commands, and scenario recipe serialization.]

observers/[visual & plots]: [Define rendering stack—e.g., HTML5 Canvas / PixiJS / Three.js—and how core state maps to visual primitives.]

agent/[adapter]: [Thin, stateless adapter exposing bounded read/control tools with structured errors and read-only enforcement.]

## 4. Scenario Recipe Contract

Exported scenario files are recipes (inputs + view configuration), not raw state dumps:

Must carry schema_version and model_version.

Importer validates structure, parameter ranges, and model_version compatibility before mutating live session state; incompatible versions or out-of-range values fail atomically with a structured error.