# Integer-Exact Packed Solver Benchmark - Round 6 (v0.6)

Round 6 of benchmark series: enabling compiler register allocation (`gcc -O1`) on the native C/Lean 4 shared kernel (via Python `ctypes`, zero external Python packages, `0` drift, `0 sorry`).

## Measured Results (Round 6 Native `-O1` vs. Float64 - Single CPU Core)

| Benchmark Case | Float64 (Python) | Round 6 Native (`-O1`) | Speedup vs. Round 5 | Speedup vs. Float64 | Int64 Drift |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **1D Thermal Pipe** (2M steps) | 7,061.0 ms | **22.25 ms** | **4.56x** | **317.3x** | **0 (exact)** |
| **2D Chip Heat Grid** (100k steps) | 9,410.0 ms | **19.79 ms** | **5.72x** | **475.6x** | **0 (exact)** |

## What Changed in Round 6 (v0.6)

1. **Enabling Register Allocation (`gcc -O1` Milestone):** Moves from the unoptimized `-O0` baseline (Round 5) to `-O1` compiler optimization, keeping loop values in CPU registers instead of reloading them from stack memory on every step—while deliberately keeping `-O2`, `-O3`, AVX-512 SIMD, L1 cache tiling, SWAR packing, and multi-core parallelism untouched for Rounds 7 through 20.
2. **Exact Conservation & Lean 4 Proof (`0 sorry`):** Preserves strict `int64_t` conservation (`center_exchange_conserves_sum`, `interior_exchange_conserves_sum`) and `State16x4` bit-packing roundtrip guarantees (`pack64_roundtrip`) with strictly `0` LSB drift.

## Quick Start

* **Compile and run:** `gcc -O1 -shared -fPIC kernel_r6.c -o libkernel_r6.so`
* **Verify Lean 4 proof (`0 sorry`):** `lean ConservationProof.lean`
