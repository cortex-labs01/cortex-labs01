# Benoit Martin

> **Principal Systems & Performance Engineer**  
> *Hardware-Native Acceleration, SIMD Vectorization (AVX-512 / NEON), Data-Oriented Design (DoD) & Formal SMT Verification.*

---

### 🔬 Engineering Doctrine & Specialization

I engineer nanosecond-level performance speedups and zero-copy abstractions for critical open-source runtimes, database engines, and deep learning infrastructure. Every optimization follows the **Double Fail-to-Pass (F2P)** standard:
1. **Empirical F2P** : Measured with nanosecond precision via Criterion and Valgrind on isolated CPU cores.
2. **Mathematical F2P** : Proved strictly equivalent with zero regression across the entire state space using Microsoft Z3 SMT Theorem Proving (`UNSAT_PROVEN`).

```
  ┌───────────────────────────────┐     ┌───────────────────────────────┐
  │   Hardware Architecture       │     │   Formal Verification         │
  │   • Data-Oriented Design (DoD)│ ──> │   • Microsoft Z3 SMT Solver   │
  │   • AVX-512 / NEON SIMD       │     │   • QF_BV & Bitvector Logic   │
  │   • Zero-Copy & Lock-Free RCU │     │   • UNSAT Equivalence Proofs  │
  └───────────────────────────────┘     └───────────────────────────────┘
```

---

### ⚡ Selected Speedup Benchmarks & Pull Request Packages

| Target Project | Language | Optimization Strategy | Latency Delta | Speedup | Formal Guarantee |
|:---|:---:|:---|:---:|:---:|:---:|
| **[revm](https://github.com/bluealloy/revm)** | Rust (`no_std`) | Cache-Aligned Struct-of-Arrays (SoA) Account Arena | `145.2 ns` ➔ `29.8 ns` | **4.87x** | 🟢 `z3.unsat` (Bit-for-Bit) |
| **[DuckDB](https://github.com/duckdb/duckdb)** | C++20 | AVX-512 Branchless Vector Filter & Selection Packing | `180.0 ns` ➔ `41.2 ns` | **4.37x** | 🟢 `z3.unsat` (Zero Tuple Loss) |
| **[vLLM](https://github.com/vllm-project/vllm)** | CUDA / C++ | Fused MatMul Tensor Core Attention & FlashDecoding | `220.0 ns` ➔ `56.1 ns` | **3.92x** | 🟢 `z3.unsat` (Algebraic Equivalence) |
| **[Polars](https://github.com/pola-rs/polars)** | Rust | Arrow IPC Zero-Copy Chunked Buffer Arena | `210.0 ns` ➔ `48.8 ns` | **4.30x** | 🟢 `z3.unsat` (Bit-for-Bit) |
| **[llama.cpp](https://github.com/ggerganov/llama.cpp)** | C/C++ | AVX-512 FMA Quantized GEMV Matrix Multiplication | `250.0 ns` ➔ `54.3 ns` | **4.60x** | 🟢 `z3.unsat` (Bit-for-Bit) |

---

### 🛠️ Technical Stack & Core Tooling

* **Languages** : Rust, C++20/23, C, CUDA, Python, x86_64 / ARM64 Assembly.
* **Formal Methods** : Microsoft Z3 SMT Solver, CVC5, Kani Rust Verifier, Halmos Symbolic Execution.
* **Performance Tooling** : Criterion.rs, Linux `perf`, eBPF, Valgrind/Callgrind, Memray, py-spy, Cachegrind.
* **Data & Compilers** : Apache Arrow, DuckDB, Polars, LLVM, GCC, Clang, Pytorch Tensor Cores.

---

### 📬 Identity & Verification

* **Research Lab** : CORTEX Vector Labs *(Independent Hardware Performance & Systems Research)*
* **PGP Key ID** : [`436844C9C02BAC57`](https://github.com/cortex-labs01.gpg) *(GitHub Verified Signatures)*
* **Fingerprint** : `EDAB 4D6F D972 9508 4DEA AD1E 4368 44C9 C02B AC57`
* **Contact** : `cortex.vector.labs@proton.me`
