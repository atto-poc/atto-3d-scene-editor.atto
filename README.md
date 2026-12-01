# atto-3d-scene-editor.atto

Scene hierarchy, transform constraints, asset lifecycles and interactive editing.

## Proof of concept

Move a parent entity and verify child transforms, undo and scene persistence.

## Related proposals

This project covers the scope proposed under `atto-scene-editor.atto`.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Create a parent-child scene and compare world transforms to reference.

### Architecture
- scene graph
- transform hierarchy
- asset registry
- renderer adapter

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Acyclic hierarchy; consistent transforms and bounded resource lifetimes.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Scene graph, transform system, mesh store, renderer adapter. Explicit ownership, typed interfaces and bounded queues.

### Algorithm and implementation order
Use parent-child transforms and dirty propagation; reject cycles; start with cubes and camera, serialize stable IDs; use maintained render adapter.

### Executable acceptance workload
Create 100 objects, reparent and move ancestor, compare world transforms to full recompute; test invalid mesh.

### Formal obligations
Acyclic hierarchy, finite transform and incremental equivalence. Document bounds, assumptions and counterexamples.

### Benchmark
Frame time, transform updates/sec and mesh memory. Pin source/compiler SHAs, workload and executed runner; measure allocations and peak memory.

### Delivery gates
1. Deterministic Atto fixture and negative tests.
2. Actual guest integration and bounded-resource/failure tests.
3. Formal checks and applicable backend parity; report unsupported and NOT_EXECUTED explicitly. AOT and zero-guest-GC require measured evidence.
<!-- /atto-poc-implementation-v2 -->
