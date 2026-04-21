# Polymarket Bot: Optimal Architecture & Roadmap

## Language Comparison: Java vs. Rust

| Dimension | Assessment |
| :--- | :--- |
| **Time to live** | 3-4 weeks |
| **Per-order latency** | ~5-10ms (SIMD JSON, zero-alloc) |
| **Cross-language glue** | Required (JNI, FFI, or IPC) |
| **Risk** | Highest — massive effort, JNI is notoriously painful |

Rust is objectively the fastest. However, a full rewrite in Rust involves porting `SigmaEngine`, `AvellanedaStoikovCore`, `GlftCorrector`, `FillIntensityModel`, market discovery logic, position tracking, and logging (~2000+ lines).

## The Optimal Answer: Fix Java Now, Build Rust Later

**Strategy: Fix the Java engine now. Build a Rust order router later.**

### Why Java is sufficient for now:
1.  **The 40ms CLOB round-trip dominates everything.** Whether your signing takes 2ms (Java) or 0.5ms (Rust), you still wait ~40ms for Polymarket to respond. The difference between fixed Java (46ms) and Rust (45ms) is 1ms — meaningless at this stage.
2.  **The big win is caching, not language.** The current 166ms latency is 120ms of self-inflicted REST calls + 46ms of actual work. Caching the three lookups gets you to 46ms — a **72% reduction** — with zero language change.
3.  **Colocation matters more than language.** Network latency from home (150ms+) swamps any language advantage. Moving to a colocated VPS near Polymarket's infrastructure saves 100ms+ regardless of language.
4.  **Rust is for the last 5ms.** Switching to Rust is valuable when competitive fill-priority is the bottleneck. Currently, the bottleneck is removing the 120ms "fat" from the Java implementation.

## The Roadmap

| Phase | Description | Expected Latency | Effort |
| :--- | :--- | :--- | :--- |
| **1. Now** | Fix Java caching + timeouts | 166ms → ~46ms | 2-3 days |
| **2. Next** | Deploy on colocated VPS | ~46ms → ~15ms | 1 day |
| **3. Later** | Build thin Rust order router | ~15ms → ~10ms | 3-4 weeks |

**Summary:** Phase 3 is only worth it once you are competing for the exact same fill at the same price. For a rebate-earning maker bot, being under 50ms is sufficient to avoid most adverse selection.

**TL;DR:** Fix Java first. The **120ms** saved from caching is 20x more impactful than the 6ms saved from switching to TypeScript (Option B), and 100x less effort than a full Rust rewrite.
