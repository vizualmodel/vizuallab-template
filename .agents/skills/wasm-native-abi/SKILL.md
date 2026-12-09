---
name: wasm-native-abi
description: Memory ownership, typed-array lifetime, worker cancellation, and numerical preservation rules for C/C++, WebAssembly bindings, and Web Worker boundaries in VizualModel.
---

# C/C++, WebAssembly, and Numerical Boundaries

Apply these requirements whenever implementing or modifying C/C++ code, WebAssembly compilation targets, JS/Wasm bridges, or Web Worker message protocols.

## C/C++ Memory & Undefined Behavior
- Explicitly define buffer sizes, pointer ownership, and lifetimes for every allocation and interface.
- Check array bounds, integer/floating-point conversions, and return values on all paths.
- Eliminate undefined behavior. Enable compiler warnings and sanitizers (ASan, UBSan) where supported and appropriate.

## Native / Wasm ABI Discipline
- Keep language adapters thin; the underlying native/compiled numerical implementation remains the sole authoritative engine.
- Treat native/Wasm boundaries as explicit ABIs with defined memory ownership, byte/string encoding, numeric types, structured error codes, and cleanup routines.
- **Never retain stale pointers or JavaScript `TypedArray` views across calls that may trigger WebAssembly linear memory growth** (`memory.grow`). Re-acquire views from the Wasm memory buffer after any allocation-capable call.

## Web Workers & Asynchronous Execution
- Bound worker message payloads and retained buffers to prevent unbounded memory growth.
- Support explicit cancellation and resource cleanup where long-running tasks require them; remember that a cooperative yield budget is not a hard real-time guarantee.

## Numerical Preservation Across Interfaces
- Preserve exact numerical values and semantics across every ABI and worker boundary.
- **Forbidden unless explicitly specified in `SPECIFICATION.md`:**
  - Silent precision reduction (e.g., `f64` truncated to `f32`)
  - Implicit unit conversions
  - Unrequested interpolation or clipping
  - Altered integration time steps
  - Invented substitute values for missing or unavailable data