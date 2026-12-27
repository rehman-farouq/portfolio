---
title: "Project Skymetal: Incrementally Porting Bazel from Java to Rust"
description: "Learn about Project Skymetal, the open-source initiative to incrementally port Bazel from Java to Rust to eliminate JVM memory limits and overhead."
category: "News"
publishedAt: "2026-12-27T18:18:02.385Z"
updatedAt: "2026-12-27T18:18:02.385Z"
keywords: ["Project Skymetal","Bazel Rust port","Bazel Java to Rust","Bazel performance optimization","JVM memory model Bazel"]
tags: ["Bazel","Rust","Java","Performance"]
faqs: [{"q":"What is Project Skymetal?","a":"Project Skymetal is an official engineering initiative to incrementally port the Bazel build system from Java to Rust to eliminate JVM memory limits and garbage collection overhead."},{"q":"Why is Bazel moving away from Java?","a":"On large monorepos, Bazel encounters the limits of the JVM memory model, including pointer-heavy object graphs, hundreds of gigabytes of transient allocations, and unpredictable garbage collection pauses."},{"q":"How do Java and Rust share data during the migration?","a":"They use a single-copy off-heap memory layout with fixed byte offsets, allowing Java to read native Rust structures directly via a pointer wrapper without expensive serialization."},{"q":"Can the community contribute to Project Skymetal right now?","a":"No. The core maintainers have explicitly asked the community to hold off on sending Skymetal-related pull requests until the foundational types and architectures are fully established."}]
lane: "trending"
---

Java and the JVM have supported Bazel for twenty years, but large monorepos are hitting the limits of the JVM memory model. Project Skymetal: Incrementally Porting Bazel from Java to Rust is an official effort to address per-object heap overhead, pointer-heavy object graphs, and garbage collection latency. By systematically replacing the JVM core with Rust, the maintainers aim to deliver major performance and resource wins for large-scale builds.

## Why the JVM Falls Short on Large Monorepos

While recent JVM improvements provide solid gains for general workloads, massive monorepos push Java runtimes into difficult operational territory. Bazel deals with hundreds of gigabytes of transient allocations per build. This scale triggers heavy garbage collection CPU overhead and unpredictable pause times.

Furthermore, JVM startup latency and JIT warm-up add friction to build execution. Pointer-heavy object graphs create deep heap overhead that cannot easily be optimized away through standard tuning parameters alone. These issues compound as repositories grow, making builds heavier and less predictable than modern engineering teams require.

## Goals and Performance Targets for Skymetal

Early prototyping for the migration establishes aggressive performance metrics. The core targets include achieving fifty percent or greater peak process resident set size (RSS) savings. Additionally, the team is targeting twenty-five percent or greater reductions in CPU usage and wall-time on builds where most actions hit the remote cache.

Crucially, these savings are expected to compound as more underlying subsystems move over to the Rust implementation. The end state is the complete elimination of the JVM from Bazel. Keeping even a thin Java shell would permanently retain JVM startup latency, hundreds of megabytes of metaspace, and the operational complexity of embedding a runtime solely for bridging.

## Why Rust and Why an Incremental Approach

Other build systems have explored languages like Go, Zig, and C++. Go carries garbage collection overhead on large heaps, while Zig remains insufficiently stable for codebases of this magnitude and lifetime. C++ provides raw performance but introduces high risks of subtle data races, iterator invalidation, and cross-thread lifetime bugs across massive directed acyclic graphs.

Rust offers deterministic memory reclamation alongside compile-time thread and memory safety. It also allows developers to build upon mature prior art from projects like buck2 and starlark-rust. Rather than attempting a high-risk, big-bang rewrite that breaks twenty years of Hyrum's Law across build rules and Starlark integrations, the project uses an incremental, in-process migration strategy.

## Managing Memory Architecture Across Language Boundaries

Because Java and Rust will coexist within the same process for an extended period, sharing core objects without performance regression is critical. Serializing or copying data across foreign function interfaces on every boundary crossing would instantly eliminate memory wins and spike CPU utilization.

To prevent this, Skymetal uses a single-copy off-heap memory layout that both languages can read in place. Migrated types reside in off-heap Rust memory using specific C representations so every field has fixed, predictable byte offsets. For example, a data structure like PathFragment can be laid out with a precise memory footprint:

```rust
#[repr(C)]
pub struct PathFragmentRepr {
    pub hash: u32,
    pub len: u32,
    // path bytes follow inline
} 
```

In this architecture, Java holds only a thin wrapper containing a native memory address pointer and reads those exact byte offsets directly. This design avoids expensive FFI translation layers while maintaining safety guarantees around the core data structures.

## Migration Strategy and Future Integration

Migration tasks follow strict operational rules. Every step must pay for itself in RAM, CPU, or maintainability, and cohesive slices must move together to avoid frequent ping-ponging across boundaries. Foundational types like PathFragment, Label, Artifact, and NestedSet move early alongside shared off-heap layouts, virtual file systems, and syscall caching.

While Java and Rust coexist, mixed-mode profiling and debugging must function correctly across the boundary. For teams tracking systems-level optimizations, similar memory-mapping concepts appear in discussions like our guide on [beating optimized CUDA with ordinary Rust](/blog/beating-optimized-cuda-with-ordinary-rust). The Bazel maintainers have asked the broader community to hold off on sending related pull requests until foundational elements stabilize and public contribution guidelines are opened.

## Key takeaways

- Project Skymetal systematically ports Bazel from Java to Rust to remove JVM memory and garbage collection bottlenecks.
- The initiative targets over fifty percent RSS savings and twenty-five percent CPU reductions on cache-heavy builds.
- An incremental in-process strategy prevents high-risk big-bang rewrites while letting Java act as a continuous ground-truth oracle.
- A single-copy off-heap memory layout allows Java and Rust to share core structures in place without expensive FFI serialization penalties.

*Source and further reading: [Project Skymetal: Incrementally Porting Bazel from Java to Rust](https://github.com/bazelbuild/bazel/issues/32824).*
