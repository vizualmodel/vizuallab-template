---
name: vizuallab-frontend
description: Standards for TypeScript modules, Svelte 5 runes, Three.js scene lifecycles, scientific chart decoupling, and VizualLab shell integration.
---

# TypeScript, Svelte 5, and Visualization Standards

Apply these requirements whenever building or modifying browser UI, TypeScript modules, Svelte 5 components, Three.js scenes, or VizualLab shell integrations.

## TypeScript & Runtime Validation
- Use strict TypeScript where supported.
- Explicitly type all public interfaces; avoid `any`, unchecked type assertions (`as`), and parallel type definitions where a canonical schema already exists.
- Validate untrusted external data (files, URL parameters, worker messages, agent payloads) at runtime.

## Svelte 5 Runes & Component Boundaries
- Use Svelte 5 runes (`$state`, `$derived`, `$effect`, `$props`) idiomatically:
  - Use `$derived` for pure calculations.
  - Reserve `$effect` strictly for external side effects; avoid self-triggering effect chains or state synchronization loops.
- Keep Svelte components focused on presentation and user interaction. Place substantial scientific transformations, rendering engines, scene management, and reusable calculations in ordinary TypeScript modules.
- Do not enforce a universal UI layout across models; supply each model's visualization, controls, and agent actions through the `vizuallab-shell` documented interface.

## Three.js & GPU Lifecycle Management
- Manage Three.js geometries, materials, textures, controls, GPU resources, resize observers, and event subscriptions through explicit setup and teardown lifecycles.
- Do not allocate per-frame geometries, materials, or temporary vectors inside the render loop without a measured performance need.

## Scientific Output vs. Presentation Decoupling
- Keep chart decimation, rendering cadence, and presentation sampling strictly separate from authoritative scientific outputs.
- **Display choices MUST NOT alter simulation time steps, computed trajectories, or raw data exports.**
- Preserve responsive behavior, keyboard accessibility, and visible error states. Avoid CSS overrides coupled to another component's private DOM structure.