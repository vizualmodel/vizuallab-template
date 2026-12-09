---
name: rust-scientific-core
description: Engineering standards, memory-safety rules, error handling, and FFI invariants for writing, editing, or reviewing Rust crates and numerical solvers in VizualModel.
---

# Rust Scientific Core Standards

Apply these requirements whenever creating, modifying, or reviewing Rust code in VizualModel repositories.

## Language & Tooling Hygiene
- Use stable, idiomatic Rust.
- Run `cargo fmt`, `cargo clippy`, and relevant `cargo test` suites after changes.
- Address meaningful clippy and compiler diagnostics rather than suppressing warnings globally.

## Memory Safety & `unsafe`
- **Avoid `unsafe`.** Never use `unsafe` merely to bypass ownership or borrowing constraints.
- If FFI, low-level memory layout, or demonstrated performance demands `unsafe`:
  1. Isolate it to the smallest possible region.
  2. Document all safety invariants explicitly in a `// SAFETY:` comment immediately above the block.
  3. Add targeted unit or integration tests exercising the boundary and edge cases.

## Error Handling & Numerical Integrity
- Use `Result` and explicit, domain-meaningful error types for all expected operational and numerical failures.
- Avoid `.unwrap()` and `.expect()` on untrusted inputs, external state, or I/O; reserve them strictly for tests or locally proven invariants.
- Never silently substitute a plausible fallback value (such as `0.0` or `NaN` clamping) for an error condition.

## Concurrency & FFI Boundaries
- Prefer sound ownership and borrowing over unnecessary cloning.
- Avoid holding locks across `.await` points, spawning unbounded background tasks, or running CPU-bound blocking computation directly on an async executor.
- Define FFI ownership, struct layout (`#[repr(C)]`), buffer lengths, alignment, numeric precision (`f32` vs `f64`), lifetimes, and deallocation responsibilities unambiguously.