---
title: "Beating optimized CUDA with ordinary Rust"
description: "Discover how VectorWare brings Rust standard library, async, threads, and SIMD to the GPU, beating optimized CUDA with ordinary Rust code."
category: "News"
publishedAt: "2026-12-24T19:19:55.264Z"
updatedAt: "2026-12-24T19:19:55.264Z"
keywords: ["beating optimized cuda with ordinary rust","vectorware gpu native software","rust on gpu","cuda vs rust gpu","rust portable simd","gpu native rust infrastructure"]
tags: ["Rust","GPU","CUDA","Performance"]
faqs: [{"q":"What makes running Rust code on a GPU possible through VectorWare?","a":"VectorWare maps each standard Rust thread to a hardware warp and each SIMD lane to one of the warp's 32 lanes, allowing standard CPU concurrency and vectorization patterns to execute directly on GPU architecture."},{"q":"Do I need to rewrite my Rust code entirely to run it on a GPU?","a":"Many unmodified Rust programs that follow performance best practices, such as using portable SIMD and scoped threads, can compile and run on the GPU without any code changes."},{"q":"Why do some CPU-optimized Rust programs run slower on a GPU?","a":"Programs may run slower if they lack enough independent work to keep the massive parallel structure of a GPU busy, or if specific crates rely heavily on CPU-centric design assumptions that require minor adjustments."}]
lane: "trending"
---

VectorWare is building the first GPU-native software company, spending the past year constructing the foundational infrastructure to make this vision a reality. Their work demonstrates a paradigm shift where **beating optimized CUDA with ordinary Rust** is not only possible, but achievable using standard concurrency and vectorization patterns. For developers who typically build web applications or mobile apps, understanding how systems-level code transitions to massively parallel hardware provides valuable insight into modern performance optimization.

## The Core Principles of Fast CPU Code

Optimizing performance on a modern CPU follows a well-established set of guidelines. Meeting these guidelines ensures that hardware resources are fully utilized rather than sitting idle. First, a program must use as many threads as possible. Modern CPUs feature dozens of cores, meaning a program with fewer threads than available cores leaves computational power unused. Fast programs split their workloads into enough independent pieces to keep every core fully occupied.

Second, developers must use as much SIMD (Single Instruction, Multiple Data) as possible. Each CPU core contains vector units capable of adding, multiplying, or comparing multiple values within a single instruction. Code that processes only one value at a time wastes a fraction of each vector unit. Third, programs need to minimize contention between threads. When threads share a lock or piece of data, they must wait for their turn, reducing the efficiency gains of additional cores. Finally, fast code keeps data close. A thread waiting on main memory execution stalls its progress, so keeping data in cache and giving each thread its own data set is critical.

The Rust ecosystem makes following these rules significantly easier. Crates like Rayon allow developers to spread loops across every core with minor syntax adjustments, such as changing iter() to par_iter(). Portable SIMD, alongside crates like wide and pulp, provides vector types that compile directly into target CPU SIMD instructions. APIs like std::thread::scope let threads borrow data without unnecessary copying, while lock-free structures from crates like Crossbeam prevent threads from waiting on each other. Because Rust catches data races at compile time, developers can introduce concurrency without introducing traditional bugs.

## Traditional GPU Programming Versus CPU Code

Historically, writing fast GPU code required a completely different methodology than writing fast CPU code. A typical GPU program consists of one or more kernels launched by the CPU across thousands of GPU threads. To optimize a kernel, programmers must manually manage on-chip shared memory, arrange for neighboring threads to read adjacent memory locations, and tune the instructions for specific GPU generations.

These kernels are usually written in languages like CUDA, Triton, or similar domain-specific environments, remaining entirely separate from the CPU code that launches them. Consequently, optimizing code for a CPU has traditionally offered zero performance benefits for the GPU. A library heavily tuned for CPU execution typically required a complete rewrite from scratch to run efficiently on a GPU architecture.

## Bringing Rust to the GPU

VectorWare changes this dynamic by bringing Rust's standard library, async and await operations, threads, and SIMD directly to the GPU environment. In this architecture, each std::thread runs on a warp, and each SIMD lane maps directly to one of the warp's lanes. This mapping translates CPU optimization strategies directly into GPU equivalents:

* **Threads:** Mapping each Rust thread to a warp means launching more threads keeps more GPU warps busy. GPUs can handle far more concurrent warps than CPUs can manage threads.
* **SIMD:** Mapping each SIMD lane to one of a warp's 32 lanes ensures SIMD code fully utilizes every lane of each warp.
* **Contention:** Just like on a CPU, thread contention wastes GPU warps by forcing threads to wait without performing actual work.
* **Data proximity:** Keeping data in registers and cache remains vital on GPUs to prevent execution stalls.

Because of this design, making code fast on the CPU naturally helps make it fast on the GPU. Developers no longer need to maintain entirely separate codebases for parallel CPU execution and GPU execution.

## Unmodified Rust Code in Practice

VectorWare has shown that standard Rust code written for CPUs can execute directly on GPUs without any modifications. Because the ecosystem naturally encourages performance best practices, much of that code runs quickly on hardware accelerators out of the box.

Consider a standard Mandelbrot implementation written in Rust that utilizes portable SIMD and thread scoping to divide rows across available hardware parallels:

```rust
#![feature(portable_simd)]
use std::simd::cmp::SimdPartialOrd;
use std::simd::{Select, Simd};
use std::thread;
use std::time::Instant;

const SIZE: usize = 16_384;
const MAX_ITERATIONS: u32 = 1_000;
type Floats = Simd<f32, 32>;
type Counts = Simd<u32, 32>;

fn escape_counts(cx: Floats, cy: Floats) -> Counts {
    let (mut x, mut y) = (Floats::splat(0.0), Floats::splat(0.0));
    let mut counts = Counts::splat(0);
    for _ in 0..MAX_ITERATIONS {
        let (x2, y2) = (x * x, y * y);
        let inside = (x2 + y2).simd_le(Floats::splat(4.0));
        if !inside.any() {
            break;
        }
        counts += inside.select(Counts::splat(1), Counts::splat(0));
        let xy = x * y;
        x = x2 - y2 + cx;
        y = xy + xy + cy;
    }
    counts
}
```

When executed on hardware like an NVIDIA DGX Spark, a program structured this way runs roughly 10 times faster on the GPU than it does on the CPU, simply by leveraging the underlying mapping between Rust's thread model and GPU warps.

## Addressing Limitations and Small Code Changes

While many unmodified programs see massive speedups, certain Rust programs can run slower on a GPU than on a CPU. This performance drop usually stems from two main factors. First, the workload itself might lack enough independent parallel tasks to keep a massive GPU fully occupied.

Second, performance bottlenecks can arise as simple artifacts of how specific crates were engineered. For instance, cryptographic hash functions like BLAKE3 were originally written with heavy CPU-centric performance optimizations. While the unmodified crate can build and run on the GPU via VectorWare, achieving peak efficiency sometimes requires minor adjustments to align with hardware-specific memory access patterns.

## Key takeaways

* VectorWare bridges the gap between CPU and GPU programming by bringing Rust's standard library, async functionality, threads, and SIMD directly to GPU hardware.
* Mapping each Rust thread to a GPU warp and each SIMD lane to a warp lane allows standard CPU performance patterns to translate directly into GPU speedups.
* Unmodified Rust code following best practices—such as utilizing portable SIMD and thread scopes—can run up to 10 times faster on a GPU compared to a CPU.
* Certain CPU-optimized libraries or tasks with insufficient parallel workloads may require minor structural adjustments to perform efficiently on GPU architectures.

*Source and further reading: [Beating optimized CUDA with ordinary Rust](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/).*
