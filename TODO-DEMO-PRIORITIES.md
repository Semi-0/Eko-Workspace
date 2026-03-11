# Demo Polish: Dependency Graph & Prioritized Todo

**As of:** 2025-03-11

This document analyses the dependency graph of the demo-polish work items (from the codebase and design docs) and orders them into a prioritized todo list.

---

## 1. Dependency Graph (Conceptual)

```
                    ┌─────────────────────────────────────────────────────────┐
                    │ (5) DESIGN-CORE-03 kernel experiment (20% time)           │
                    │     — graph-based situation calculus                     │
                    └─────────────────────────────────────────────────────────┘
                                              │ informs long-term
                                              ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│ FOUNDATION (fix lifecycle & time)                                                                │
│                                                                                                 │
│  (1) GC: propagator-only dispose, scheduler auto-disposes cells when unreachable                │
│       [Propogator scheduler, Cell/Propagator]                                                   │
│                                                                                                 │
│  (7) Vector clock / card timestamp: epoch-based or substitutive merge for neighbor channel       │
│      [lain-lang/src/grpc/card/runtime.ts, AdvanceReactivity/vector_clock, PremisesSource]      │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
                    │                           │
                    │ unblocks                   │ unblocks
                    ▼                           ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│ HOT RELOAD & CARD REBUILD                                                                       │
│                                                                                                 │
│  (2) Hot reload: network expression + card                                                      │
│      — incremental_compiler.ts not functioning; alternative: use dependence tracking           │
│        (TemporaryValueSet, PremisesSource kick_out/bring_in) for premises of unfolded compound   │
│        networks → build new network, gradually dispose when premises retracted                  │
│      [lain-lang/compiler/incremental_compiler.ts, Propogator/DataTypes/TemporaryValueSet.ts,   │
│       Propogator/DataTypes/PremisesSource, Propogator/test/advanceReactive.test.ts,            │
│       Propogator/test/temporaryValueSetIntegration.test.ts, lain-lang/test/compiler.test.ts]     │
│                                                                                                 │
│  (3) Card rebuild efficiency (card_api / runtime level)                                         │
│      — On card rebuild: do not dispose old network immediately; build new network in neighbor │
│        cell, retract premises of old network, GC gradually (like cell network disposal)         │
│      [lain-lang/src/grpc/card/card_api.ts, runtime.ts, schema.ts]                               │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
                    │
                    │ unblocks
                    ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│ CARD SEMANTICS & VISUALIZATION                                                                   │
│                                                                                                 │
│  (6) Card as construct: pass card/cell construct into card neighbor, spawn sub-cell              │
│      [lain-viz/docs/design-principles.md, lain-lang/src/grpc/card/schema.ts, get_local_env]     │
│                                                                                                 │
│  (4) Topology tracker:                                                                          │
│      4.1 — More efficient algorithm (progressive graph building, not full BFS per update)        │
│      4.2 — Metadata layer (interested cell/propagator data) + annotation layer (visualization   │
│            modifiers)                                                                           │
│      [lain-lang/compiler/primitive/stdlib.ts, compiler/tracer/tracer.ts, graph_queries.ts]       │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
                    │
                    │ feeds into
                    ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│ LANGUAGE & REACTIVE PRIMITIVES (can progress in parallel where noted)                           │
│                                                                                                 │
│  (8) Syntax design (lain-lang): branching (when/if), sugar, tail-recursion, compound data,     │
│      premises in core; primitive types (boolean 4-value, interval float, string, array, map, set)│
│      [compiler, primitive_env, parser]                                                          │
│                                                                                                 │
│  (9) Reactive operators: reactive_map, reactive_filter, reactive_reduce, last/index, zip,      │
│      combineLatest; smarter cell (memory for past temp info when neighbor interested)           │
│      [Propogator BuiltInProps, advanceReactive.test.ts; DESIGN-CORE-03 “interest”]               │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
                    │
                    │ unblocks
                    ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────┐
│ UNIFIED CARD MODEL & META-REFLECTIVE UI                                                          │
│                                                                                                 │
│  (10) Network card vs execution card: network expression → network card; strict separation;   │
│       unified input API; card system multi-projectional; spawned card button as projected card  │
│       [lain-lang card_api, lain-viz card UI]                                                    │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Prioritized Todo (Phased)

### Phase A — Foundation (do first)
**Target:** Q2 2025

| # | Item | Description | Key files / areas |
|---|------|-------------|-------------------|
| **A1** | **GC: propagator-only dispose** | Expose only propagator `dispose`; scheduler automatically disposes cells when no longer reachable via any propagator. | Propogator: scheduler, Cell/Propagator lifecycle; `runtime.ts` currently uses both `dispose_cell` and `dispose_propagator`. |
| **A2** | **Vector clock / card timestamp** | Fix card timestamp when user edits in chain; avoid channel explosion. Option 7.1: epoch-based reactive; 7.2: substitutive vector clock merging neighbor input into one channel. | `lain-lang/src/grpc/card/runtime.ts`, `AdvanceReactivity/vector_clock`, PremisesSource, `update_source_cell`, internal_this/updater. |

### Phase B — Hot reload & card rebuild
**Target:** Q2 2025

| # | Item | Description | Key files / areas |
|---|------|-------------|-------------------|
| **B1** | **Hot reload (network + card)** | Either fix `incremental_compiler.ts` or use dependence tracking: track premises of each unfolded compound network (as in compiler.test.ts), build new network, gradually dispose when premises retracted (TemporaryValueSet + PremisesSource). | `incremental_compiler.ts`, `TemporaryValueSet.ts`, `PremisesSource`, `advanceReactive.test.ts`, `temporaryValueSetIntegration.test.ts`, `compiler.test.ts`. |
| **B2** | **Card rebuild efficiency** | In `card_api`/runtime: on card rebuild, build new network in neighbor cell first, retract premises of old network, then let GC clean up (no immediate dispose of old network). | `card_api.ts`, `runtime.ts` (`runtime_build_card`, `dispose_card_internal_network_io`), `compile_internal_network`, `schema.ts`. |

### Phase C — Card semantics & topology
**Target:** Q3 2025

| # | Item | Description | Key files / areas |
|---|------|-------------|-------------------|
| **C1** | **Card as construct** | Pass card as construct so sub-cells can be spawned and cell construct passed into card neighbor (design-principles.md). | `design-principles.md`, `schema.ts`, `get_local_env`, slots, `internal_cell_*`. |
| **C2** | **Topology tracker (efficiency)** | 4.1: More efficient algorithm — build graph progressively instead of full upstream BFS on every update. | `stdlib.ts` (graph:trace, graph:active-trace), `tracer/tracer.ts` (`trace_upstream_reactively`, `trace_upstream_periodically`). |
| **C3** | **Topology tracker (metadata + annotation)** | 4.2: Metadata layer for interested cell/propagator data; annotation layer to control how that information is visualized (modifiers). | `tracer/`, `graph_queries.ts`, naming/labels; frontend that consumes graph. |

### Phase D — Language & reactive (parallel where possible)
**Target:** Q3 2025

| # | Item | Description | Key files / areas |
|---|------|-------------|-------------------|
| **D1** | **Syntax design** | Core syntax: branching (when/if), sugar, tail-recursion, compound data, premises in core; primitive types (boolean 4-value, interval float, string, compound, array, map, set). | Compiler entry, parser, `primitive_env`, stdlib. |
| **D2** | **Reactive operators** | reactive_map, reactive_filter, reactive_reduce, last/index, zip, combineLatest; smarter cell that retains past temp info when neighbor is interested. | Propogator BuiltInProps, advanceReactive tests; DESIGN-CORE-03 “interest”. |
| **D3** | **DESIGN-CORE-03 experiment** | Graph-based situation calculus kernel — 20% time; keep polishing demo with old kernel (80%). | `lain-viz/docs/DESIGN-CORE-03.md`. |

### Phase E — Unified card model & meta-reflective UI
**Target:** Q4 2025

| # | Item | Description | Key files / areas |
|---|------|-------------|-------------------|
| **E1** | **Network card vs execution card** | Make network expression a “network card”; strictly separate network card and execution card; unified input API. | `card_api.ts`, card runtime, lain-viz card model. |
| **E2** | **Meta-reflective UI** | Card system multi-projectional; spawned card button as projected card. | lain-viz card UI, card_api. |

---

## 3. Dependency Summary

- **A1 (GC)** and **A2 (vector clock)** are foundational: they make safe gradual disposal and correct card timestamps possible.
- **B1 (hot reload)** and **B2 (card rebuild)** depend on A1/A2 and directly improve demo behavior.
- **C1–C3** improve card semantics and visualization; C2/C3 can start once tracer usage is clear.
- **D1–D3** can run in parallel with B/C where manpower allows; D3 is explicitly capped at 20%.
- **E1–E2** build on card semantics (C1) and timestamp/consistency (A2), and benefit from topology (C2/C3).

---

## 4. Quick Reference: Where Things Live

| Topic | Location |
|-------|----------|
| Incremental compiler | `lain-lang/compiler/incremental_compiler.ts` |
| Compound network / closure tests | `lain-lang/test/compiler.test.ts` |
| PremisesSource, kick_out, bring_in | `Propogator/DataTypes/PremisesSource`, `advanceReactive.test.ts` |
| TemporaryValueSet, merge | `Propogator/DataTypes/TemporaryValueSet.ts`, `temporaryValueSetIntegration.test.ts` |
| Card runtime, build, dispose | `lain-lang/src/grpc/card/runtime.ts`, `schema.ts`, `card_api.ts` |
| Graph tracer | `lain-lang/compiler/tracer/tracer.ts`, `graph_queries.ts`, `compiler/primitive/stdlib.ts` |
| Vector clock | Propogator `AdvanceReactivity/vector_clock` |
| Design: kernel, card construct, principles | `lain-viz/docs/DESIGN-CORE-03.md`, `design-principles.md` |

---

*Last updated: 2025-03-11. Re-prioritize as needed when fixing incremental_compiler or adopting the dependence-tracking approach.*
