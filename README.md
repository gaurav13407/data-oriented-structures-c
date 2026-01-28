# data-oriented-structures-c
Overview

This project explores data-oriented design (DOD) principles by implementing and benchmarking fundamental data structures in C, with a strong focus on:

Cache locality

Memory access patterns

Real performance tradeoffs (not just Big-O)

Instead of treating data structures as abstract concepts, this repository measures how layout, access order, and memory behavior affect performance on real hardware.

Why Data-Oriented Design?

Modern CPUs are fast — memory is slow.

Traditional designs often prioritize clean abstractions, but ignore:

cache lines

branch prediction

contiguous vs scattered memory

This project demonstrates why data layout matters more than algorithms in many real systems (game engines, databases, quant systems, OS kernels).

Structures Implemented
1. Dynamic Array (Vector)

Contiguous memory

Amortized O(1) growth

Baseline for cache-friendly iteration

2. Ring Buffer (Circular Buffer)

Fixed-size, no reallocations

Predictable access pattern

Ideal for FIFO / producer-consumer scenarios

3. Hash Table (Open Addressing)

Linear probing

No per-element heap allocations

Cache-efficient lookups

4. AoS vs SoA Comparison

Array of Structs vs Struct of Arrays

Particle-style simulation

Demonstrates cache-line utilization and SIMD friendliness

What You’ll Learn

How cache locality affects performance

Why contiguous memory often beats pointer-heavy designs

Tradeoffs between flexibility and speed

When SoA outperforms AoS (and when it doesn’t)

Practical performance measurement in C

Project Structure
data-oriented-structures-c/
├── include/        # Public APIs
├── src/            # Implementations
├── benchmarks/     # Performance tests
├── tests/          # Correctness tests
├── Makefile
└── README.md

Benchmarks

Each structure is benchmarked for:

insertion throughput

iteration speed

lookup latency (where applicable)

On Linux, optional profiling can be done using:

perf stat

cache-miss counters

branch-miss statistics

Build
make


(Exact flags and targets documented in the Makefile.)

Design Principles

C (no C++)

Minimal heap allocations

Data-first design

Measure first, optimize later

Simplicity over abstraction

Intended Audience

Systems programmers

Performance engineers

Game / engine developers

Quant & low-latency developers

Anyone learning how CPUs actually work

Status

🚧 In active development
Each structure is added incrementally with benchmarks and analysis.
