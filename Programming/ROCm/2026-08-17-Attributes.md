---
title: 'HIP __device__ Function Attributes: inline, always_inline, noinline, used, flatten'
date: 2026-08-17
permalink: /posts/Attributes/
tags:
  - Programming
  - ROCm
  - LLVM
  - Assembly
  - Performance
---

**Disclaimer**: I wrote this doc for internal use, mainly for my own reference. However, I refined it a bit for clarity, and removed any non-public references and examples. Everything here is publicly available from ROCm and AMD websites.

> All assembly and resource-usage facts in this post come from compiling and disassembling the code below for `--offload-arch=gfx1250` with `hipcc` from the public ROCm 7.14.0 release (`/opt/rocm-7.14.0`). Nothing in those sections was executed on a GPU. Resource usage numbers are from `-Rpass-analysis=kernel-resource-usage` at `-O2`. The one exception is the [Performance Benchmark](#performance-benchmark) section at the end, which reports timings measured on a `gfx950` (Instinct MI350X) GPU rather than on `gfx1250`; see the note there. The gfx1250 target is the one used by the Instinct MI450 series (see for example the [ROCm blog on MI450 LDS optimizations](https://rocm.blogs.amd.com/software-tools-optimization/mi450-lds-optimization/README.html)), and it is documented in the [LLVM AMDGPU backend guide](https://llvm.org/docs/AMDGPUUsage.html).

The experiment sources are available at [files/Posts/AMD/Attributes/](https://amirsojoodi.github.io/files/Posts/AMD/Attributes/).

## What This Covers

HIP/CUDA `__device__` functions accept several compiler attributes that control whether the function body is inlined into its callers, whether the symbol is kept alive in the object file, and whether all calls inside a function are forced to inline. The choice between inlining and calling has concrete consequences for SGPR count, register class of arguments, and code size on AMD GPUs.

This post covers:

1. `inline` (C++ keyword)
2. `__forceinline__` (HIP macro)
3. `__attribute__((always_inline))`
4. `__attribute__((noinline))`
5. `__attribute__((used))`
6. `__attribute__((flatten))`
7. Meaningful combinations of the above
8. Effect of multiple kernels calling the same `__device__` function
9. Effect of optimization level (`-O0` vs `-O2` vs `-O3`)
10. Cross-TU inlining with `-fgpu-rdc`
11. Uniformity: how a call boundary can force a wave-uniform value out of an SGPR and into a VGPR
12. The `convergent` attribute, and why it is a different concept from uniformity
13. A runnable benchmark that measures what all of the above costs on a real GPU, and a real interprocedural optimization (Argument Promotion) that `used` silently disables on a called function

---

## How Device-Side Function Calls Work on AMD GPUs

On x86, a function call uses `call`/`ret` and the CPU maintains a hardware return-address stack. AMD GPUs have no such stack. The calling convention uses a pair of scalar registers (`s[30:31]`) as a software-managed return-address register, and `s32` as the stack pointer (see the "Function Calling Convention" part of the [AMDGPU backend guide](https://llvm.org/docs/AMDGPUUsage.html)). On gfx1250 a call looks like this:

| Instruction                                   | Role                                              |
| --------------------------------------------- | ------------------------------------------------- |
| `s_get_pc_i64 s[0:1]`                         | Read current PC into `s[0:1]`                     |
| `s_add_nc_u64 s[0:1], s[0:1], <func>@rel64+4` | Compute callee address                            |
| `s_swap_pc_i64 s[30:31], s[0:1]`              | Swap PC with `s[0:1]`; old PC saved to `s[30:31]` |
| `s_set_pc_i64 s[30:31]`                       | Return: restore PC from `s[30:31]`                |

**`s_swap_pc_i64` is the call instruction on gfx1250.** An inlined function produces no `s_swap_pc_i64`. A `__device__` function that is NOT inlined has exactly one `s_set_pc_i64` (its return) and one `s_swap_pc_i64` per call site in its callers. (On gfx950 the same roles are played by `s_swappc_b64` and `s_setpc_b64`.)

**SGPR cost of a call:** the call sequence needs `s[0:1]` for the address computation, and the ABI reserves `s[30:31]` as the return-address register and `s32` as the stack pointer. A kernel that contains a call therefore uses SGPRs up to `s32`, i.e. 33 SGPRs, where the same kernel without a call used 8. The compiler's bookkeeping takes the maximum over the kernel's own requirement and its callees:

```text
.set .Lkernel.numbered_sgpr, max(kernel_own_sgpr, callee.numbered_sgpr)
```

---

## Attribute Reference

| Attribute                        | Applies to     | Effect                                                                           |
| -------------------------------- | -------------- | -------------------------------------------------------------------------------- |
| C++ `inline` keyword             | Callee         | ODR exemption only; inlining is a **hint** at the compiler's discretion          |
| `__forceinline__`                | Same-TU callee | Expands to `inline __attribute__((always_inline))`                               |
| `__attribute__((always_inline))` | Callee         | Inlining is always attempted at every call site, whatever the optimization level |
| `__attribute__((noinline))`      | Callee         | Suppresses inlining; a real `s_swap_pc_i64` call is emitted                      |
| `__attribute__((used))`          | Callee         | Forces the definition to be emitted even if it appears unused                    |
| `__attribute__((flatten))`       | Caller         | Calls within the function are inlined unless impossible (for example `noinline`) |

The wording for `always_inline`, `noinline`, `used` and `flatten` follows the [Clang attribute reference](https://clang.llvm.org/docs/AttributeReference.html).

**`__forceinline__` expansion** (verified from `$ROCM_PATH/include/hip/amd_detail/host_defines.h` of ROCm 7.14.0):

```cpp
#define __forceinline__ inline __attribute__((always_inline))
```

**Cross-TU warning:** `__forceinline__` carries the C++ `inline` keyword. A C++ `inline` function is only emitted in translation units that use it, so a `__forceinline__` callee defined in a separate translation unit is never emitted there, and the device link of a `-fgpu-rdc` build fails with an undefined-symbol error (reproduced below, Experiment 14). For cross-TU callees, use `__attribute__((always_inline))` without the `inline` keyword.

---

## Resource Usage at a Glance

All numbers from `-Rpass-analysis=kernel-resource-usage` at `-O2`, `--offload-arch=gfx1250`. Experiments 01–12 use a `float4` dot-product as the device function. Experiment 13 uses a 3-level `float4` call chain.

| Experiment                    | Attribute                                          | Inlined?                      | VGPRs | SGPRs | Scratch B/lane | Occupancy |
| ----------------------------- | -------------------------------------------------- | ----------------------------- | ----- | ----- | -------------- | --------- |
| 01 — baseline                 | none                                               | **Yes** (heuristic)           | 10    | 8     | 0              | 16        |
| 02 — always_inline            | `always_inline`                                    | **Yes** (mandated)            | 10    | 8     | 0              | 16        |
| 03 — noinline                 | `noinline`                                         | **No** (call)                 | 9     | 33    | 0              | 16        |
| 04 — inline keyword           | C++ `inline`                                       | **Yes** (heuristic)           | 10    | 8     | 0              | 16        |
| 05 — forceinline              | `__forceinline__`                                  | **Yes** (mandated)            | 10    | 8     | 0              | 16        |
| 06 — noinline+used            | `noinline, used`                                   | **No** (call)                 | 9     | 33    | 0              | 16        |
| 07 — always_inline+used       | `always_inline, used`                              | **Yes** (mandated)            | 10    | 8     | 0              | 16        |
| 08 — 5 callers, baseline      | none                                               | **Yes** × 5                   | 10    | 8     | 0              | 16        |
| 09 — 5 callers, noinline      | `noinline`                                         | **No** × 5                    | 9     | 33    | 0              | 16        |
| 10 — 5 callers, always_inline | `always_inline`                                    | **Yes** × 5                   | 10    | 8     | 0              | 16        |
| 11 — O0 baseline\*            | none                                               | **No** (O0 disables inlining) | 32\*  | 34\*  | 0              | 16        |
| 12 — O3 baseline              | none                                               | **Yes** (same as O2)          | 10    | 8     | 0              | 16        |
| 13 — flatten on `__device__`  | `flatten+noinline` on level1; `noinline` on level3 | level2 inlined; level3 called | 6     | 34    | 16             | 16        |

\* Experiment 11 resource numbers are from the actual `-O0` assembly (32 VGPRs, 34 SGPRs). The remark log for this experiment is produced at `-O2` (8 SGPRs, 10 VGPRs), so the table row reports the `-O0` numbers read directly from the `.amdhsa_next_free_*` metadata of the `-O0` `.s` file.

**Key insight:** the SGPR jump from 8 to 33 for `noinline` is the most visible difference. Despite this, the compiler reports an occupancy of 16 waves/SIMD for all cases, so SGPR count does not limit occupancy in these experiments.

---

## Arithmetic Differences: Inlined vs. Called

The optimizer applies different code-generation strategies depending on whether it can see the full calling context:

**Inlined (01, 02, 04, 05):** the compiler sees the full dot-product body and uses packed operations:

```text
v_pk_mul_f32 v[2:3], v[2:3], v[6:7]   ; x*bx and y*by in one instruction
v_pk_mul_f32 v[4:5], v[4:5], v[8:9]   ; z*bz and w*bw in one instruction
v_add_f32_e32 v1, v2, v3
v_add_f32_e32 v1, v4, v1
v_add_f32_e32 v1, v5, v1
```

**Called / noinline (03, 06):** the callee is compiled in isolation and uses fused multiply-add instructions:

```text
v_mul_f32_e32 v1, v1, v5             ; x*bx (initial product)
v_fmac_f32_e32 v1, v0, v4            ; += y*by (fused multiply-add)
v_fmac_f32_e32 v1, v2, v6            ; += z*bz
v_fmac_f32_e32 v1, v3, v7            ; += w*bw
```

The callee calling convention passes the `float4` arguments in `v[0:3]` and `v[4:7]`, returns the result in `v0`, and returns via `s_set_pc_i64 s[30:31]`.

---

## Uniformity: A Second, Independent Cost of Calling

Everything above treats SGPR-vs-VGPR as a story about the call sequence itself (return-address register, stack pointer, callee's own frame). There is a second, separate mechanism that also moves data from SGPRs to VGPRs, and it has nothing to do with `s_swap_pc_i64` overhead: **uniformity loss across a call boundary.**

A value is **uniform** (also called "wave-uniform") if the compiler can prove every active lane in a wavefront holds the same value for it, for example a plain kernel argument, `blockIdx`, or any computation built only from uniform inputs. A value is **divergent** if different lanes can hold different values: `threadIdx`, anything loaded from a per-lane address, or anything derived from a divergent value. This is decided by LLVM's [uniformity analysis](https://llvm.org/docs/ConvergenceAndUniformity.html), and it matters because the AMDGPU backend can put uniform values in SGPRs and compute them with scalar (SALU) instructions instead of vector (VALU) ones: one instruction executed once per wave instead of once per lane, and a scalar branch (`s_cbranch_scc*`) that never touches the EXEC mask instead of the general divergent-branch sequence (vector compare + EXEC save/compare/restore).

**The catch: uniformity analysis, and the SGPR placement it enables, operates on a single function body.** It is computed after inlining has merged the caller's and callee's control flow and dataflow into one unit, which is why every "inlined" experiment below sees the backend keep uniform values scalar. Across a real call the information is lost for a structural reason: according to the [AMDGPU backend guide](https://llvm.org/docs/AMDGPUUsage.html), the arguments of a non-kernel function are passed in VGPRs unless they are marked `inreg`, and Clang does not mark ordinary HIP `__device__` function parameters that way. So every formal parameter, and the return value, of a function reached via `s_swap_pc_i64` lives in a VGPR, regardless of how uniform that value was at the call site. (Contrast this with the *kernel entry* ABI, which is a different calling convention: kernel parameters are read directly out of the scalar kernarg segment via `s_load`, so they start out uniform by construction.)

Three experiments below hold the source-level uniformity fixed and change only inlined-vs-`noinline`, isolating this effect from every other inlining cost already documented:

| Experiment                                       | What crosses the call boundary                                              | Inlined: instruction(s)                                                          | `noinline`: instruction(s)                                                                                                                             |
| ------------------------------------------------ | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 15 vs 16 — uniform scalar argument               | a loop trip count `u` (plain kernel arg) mixed with divergent per-lane data | `v_mul_lo_u32 v1, v1, s2` — SGPR used directly as a VALU operand, free broadcast | caller inserts `v_mov_b32_e32 v0, s2`; callee computes `v_mul_lo_u32 v1, v1, v0` — vector-vector, one extra instruction, one more VGPR                 |
| 17 vs 18 — uniform pointer + index (memory read) | `table[idx]`, both `table` and `idx` uniform                                | `s_load_b32 s0, s[0:1], 0x0` — one scalar-cache load for the whole wave          | `flat_load_b32 v0, v[0:1]` — a real per-lane vector load of a bitwise-identical address, plus VALU address arithmetic the inlined version never needed |
| 19 vs 20 — uniform branch condition              | `if (r > 0)` where `r` is built only from kernel args                       | `s_cmp_lt_i32 s2, 0` + `s_cbranch_scc1` — plain scalar branch, EXEC untouched    | `s_mov_b32 s2, exec_lo` + `v_cmpx_lt_i32_e32 0, v0` + `s_cbranch_execz` — full divergent-branch sequence: EXEC save, vector compare, masked branch     |

Resource-usage deltas (`-Rpass-analysis=kernel-resource-usage`, `-O2`, gfx1250):

| Experiment | Inlined?  | TotalSGPRs | VGPRs | Occupancy |
| ---------- | --------- | ---------- | ----- | --------- |
| 15         | Yes       | 10         | 2     | 16        |
| 16         | No (call) | 35         | 3     | 16        |
| 17         | Yes       | 8          | 2     | 16        |
| 18         | No (call) | 33         | 5     | 16        |
| 19         | Yes       | 4          | 2     | 16        |
| 20         | No (call) | 33         | 3     | 16        |

The SGPR jump (4-10 to 33-35) is the same return-address/stack-pointer mechanism documented earlier for plain `noinline`. What resource counts do NOT show is experiment 19 vs 20's real cost: VGPRs only go from 2 to 3, yet the branch itself changed from a single free `s_cbranch_scc1` to a three-instruction EXEC-mask sequence. **This class of cost is invisible to `-Rpass-analysis=kernel-resource-usage` and only shows up by reading the disassembly**, the same lesson the benchmark section below draws from `used` breaking Argument Promotion, applied here to a different mechanism (calling-convention ABI vs. interprocedural optimization) with the same root cause: a real call boundary discards information the optimizer would otherwise exploit.

**Practical takeaway:** if a `__device__` helper's arguments are uniform in every call site that matters (a common case for small utility functions taking loop bounds, config values, or shared base pointers), forcing it `noinline` pays this cost on top of the already-documented SGPR overhead of the call itself. The same happens whenever a call survives for another reason, for example a cross-TU boundary that is not fully optimized. `always_inline`/`__forceinline__` avoid it the same way they avoid every other call-boundary cost in this post: by giving the optimizer the whole picture before it ever has to choose a register class.

---

## What About `convergent`?

`convergent` is a real LLVM/Clang attribute that shows up on device-side functions, and it is easy to assume it's part of the same story as uniformity above. It is not. Experiment 21 checks what Clang emits (device-side LLVM IR, `--cuda-device-only -emit-llvm -S`, before the AMDGPU backend runs) for three functions: `plain_ni` (ordinary scalar arithmetic, no cross-lane operation), `shuffle_ni` (calls `__shfl`, a genuine cross-lane primitive), and `kernel_conv` (calls both).

Verified attribute groups from the `-O2` IR:

```text
plain_ni    -> mustprogress nofree noinline norecurse nosync nounwind willreturn memory(none) ...    (no `convergent`)
shuffle_ni  -> convergent mustprogress nofree noinline norecurse nounwind willreturn memory(none) ...
kernel_conv -> convergent mustprogress nofree norecurse nounwind willreturn memory(argmem: write) ...
```

`plain_ni` ends up without `convergent`; `shuffle_ni` keeps it because it calls a cross-lane primitive; `kernel_conv` keeps it purely because it transitively calls something convergent. Note where the attribute comes from. For HIP/CUDA, Clang's frontend conservatively marks **every** function and call as `convergent` (see the comment in `clang/lib/CodeGen/CGCall.cpp`: "Conservatively, mark all functions and calls in CUDA and OpenCL as convergent ... LLVM will remove this attribute where it safely can"), and LLVM's optimizer then removes it from functions that provably cannot reach a convergent operation. Compiling the same file with `-O0` shows `convergent` on `plain_ni` too. So what survives in the `-O2` IR is: **`convergent` stays on a function (or anything that calls it) when it contains an operation whose result depends on which set of lanes execute it together: shuffle, ballot, reduce, vote, barrier.** It says nothing about whether the function's *arguments* are uniform or divergent, and it is unaffected by `inline`/`noinline`/`always_inline`/`flatten`: those attributes decide code *placement* (is the body duplicated into the caller, or kept as a callable symbol), while `convergent` restricts code *motion* (per the [LLVM language reference](https://llvm.org/docs/LangRef.html) and the Clang docs, the optimizer must not make a convergent call control-dependent on additional values, for example by hoisting, sinking, or speculating it across control flow, since that could change a shuffle's result, or turn a barrier reached by all threads into one reached by only some, which can deadlock).

**Conclusion: `convergent` does not need its own attribute-combination experiments here.** It is a correctness attribute for a narrow, explicit class of cross-lane primitives, not a performance knob a HIP developer normally sets, and not part of the SGPR/VGPR uniformity cost described above. The one place the two topics touch: if a `__device__` function you are tempted to mark `always_inline`/`flatten` actually contains a shuffle/ballot/barrier, `convergent` is what keeps the compiler from doing something unsound while honoring that inlining request. It is a safety rail underneath the attributes this post is about, not an alternative to them.

---

## Experiments

All experiments are small single-file kernels with no `main()`; they are not meant to run, only to be compiled. To reproduce everything below without a GPU, download the files from [files/Posts/AMD/Attributes/](https://amirsojoodi.github.io/files/Posts/AMD/Attributes/) and run:

```bash
ARCH=gfx1250 ROCM=/opt/rocm-7.14.0 bash build.sh build
```

This writes `build/NN_name.s` (assembly), `build/NN_name.reslog` (the `-Rpass-analysis=kernel-resource-usage` remarks), `build/21_convergent_shuffle.ll` (IR), and the post-link `build/14_rdc.final.s` for the cross-TU experiment. The `grep` commands below are run from that `build/` directory. The `grep -v` filter on every command only removes compiler-runtime helper symbols from the listing.

---

### Experiment 01 — Baseline: plain `__device__`, 1 caller, `-O2`

**What this tests:** The compiler's default inlining decision for a plain `__device__` function at `-O2`. On gfx1250 the AMDGPU backend inlines small functions aggressively; a `float4` dot-product is inlined by the heuristic.

```bash
grep -E "s_swap_pc_i64|@function" 01_baseline.s | grep -v "__cxa\|__ockl\|stub\|module_ctor\|module_dtor"
```

Verified output:

```text
.type _Z15kernel_baselinePK15HIP_vector_typeIfLj4EES2_Pfi,@function
```

No `s_swap_pc_i64`. The `device_dot4` body is merged into the kernel, and there is no separate symbol for the callee.

```cpp
// SOURCE: 01_baseline.cpp
__device__ float device_dot4(float4 a, float4 b) {
    return a.x * b.x + a.y * b.y + a.z * b.z + a.w * b.w;
}
__global__ void kernel_baseline(const float4* __restrict__ A,
                                 const float4* __restrict__ B,
                                 float* __restrict__ C, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) C[i] = device_dot4(A[i], B[i]);
}
```

---

### Experiment 02 — `__attribute__((always_inline))`

**What this tests:** Inlining is attempted regardless of function size or the compiler's heuristic. For this function size the assembly is identical to the baseline, but the attribute guarantees this behavior even if the function grows larger.

```bash
grep -E "s_swap_pc_i64|@function" 02_always_inline.s | grep -v "__cxa\|__ockl\|stub\|module_ctor\|module_dtor"
```

Verified output: same as experiment 01, only the kernel symbol, no callee symbol.

**Resource usage:** VGPRs=10, SGPRs=8, Occupancy=16.

The instruction count in the device section of the `.s` file (37 VALU/SALU/MEM instructions) is identical to experiment 05 (`__forceinline__`), confirming the two spellings produce the same assembly.

```cpp
// SOURCE: 02_always_inline.cpp
__device__ __attribute__((always_inline))
float device_dot4_ai(float4 a, float4 b) { ... }
```

---

### Experiment 03 — `__attribute__((noinline))`

**What this tests:** Forces the compiler to emit the device function as a separate callable symbol and insert a real function call from the kernel.

```bash
grep -E "s_swap_pc_i64|s_set_pc_i64|@function" 03_noinline.s | grep -v "__cxa\|__ockl\|stub\|module_ctor\|module_dtor"
```

Verified output:

```text
.type _Z14device_dot4_ni15HIP_vector_typeIfLj4EES0_,@function
    s_set_pc_i64 s[30:31]
.type _Z15kernel_noinlinePK15HIP_vector_typeIfLj4EES2_Pfi,@function
    s_swap_pc_i64 s[30:31], s[0:1]
```

(The second `.type` line is the kernel's own declaration; every function gets one. It is listed here because the kernel calls the callee rather than inlining it.)

**Resource usage:** VGPRs=9, SGPRs=33 (vs VGPRs=10, SGPRs=8 for inlined). The kernel's SGPR count extends up to `s32` (the stack pointer) because of the call; the callee itself needs 32.

**Arithmetic difference:** the `noinline` callee uses `v_fmac_f32_e32` (fused multiply-add) while the inlined baseline uses `v_pk_mul_f32` (packed multiply). The optimizer chooses different instruction sequences when it can vs. cannot see the full calling context across the callee boundary.

```cpp
// SOURCE: 03_noinline.cpp
__device__ __attribute__((noinline))
float device_dot4_ni(float4 a, float4 b) { ... }
```

---

### Experiment 04 — C++ `inline` keyword

**What this tests:** The C++ `inline` keyword is an ODR specifier, not an inlining mandate. The compiler can ignore it. At `-O2` the heuristic already inlines this function, so the behavior matches the baseline.

```bash
grep -E "s_swap_pc_i64|@function" 04_inline_keyword.s | grep -v "__cxa\|__ockl\|stub\|module_ctor\|module_dtor"
```

Verified output: same as experiment 01, no `s_swap_pc_i64`, only the kernel symbol.

**Conclusion:** `inline` and `always_inline` produce the same assembly for this function size. For a larger function that the heuristic would not inline, `inline` would be treated only as a hint, while `always_inline` would still force inlining.

```cpp
// SOURCE: 04_inline_keyword.cpp
inline __device__ float device_dot4_ik(float4 a, float4 b) { ... }
```

---

### Experiment 05 — `__forceinline__`

**What this tests:** HIP's `__forceinline__` macro. On the device path it expands to `inline __attribute__((always_inline))`.

```bash
grep -E "s_swap_pc_i64|@function" 05_forceinline_macro.s | grep -v "__cxa\|__ockl\|stub\|module_ctor\|module_dtor"
```

Verified output: identical to experiment 02, no `s_swap_pc_i64`, no callee symbol. The device section contains 37 VALU/SALU/MEM instructions, identical to experiment 02.

```cpp
// SOURCE: 05_forceinline_macro.cpp
__device__ __forceinline__
float device_dot4_fi(float4 a, float4 b) { ... }
```

---

### Experiment 06 — `__attribute__((noinline, used))`

**What this tests:** `noinline` + `used` on a called function. `used` tells the compiler to emit the definition even if it appears unreferenced. For a function that IS called, `used` adds nothing visible: the call behavior is identical to experiment 03.

```bash
grep -E "s_swap_pc_i64|s_set_pc_i64|@function" 06_noinline_used.s | grep -v "__cxa\|__ockl\|stub\|module_ctor\|module_dtor"
```

Verified output:

```text
.type _Z19device_dot4_ni_used15HIP_vector_typeIfLj4EES0_,@function
    s_set_pc_i64 s[30:31]
.type _Z20kernel_noinline_usedPK15HIP_vector_typeIfLj4EES2_Pfi,@function
    s_swap_pc_i64 s[30:31], s[0:1]
```

**Resource usage:** VGPRs=9, SGPRs=33, identical to experiment 03. In this single-TU kernel `used` has no effect on call semantics or register allocation. (The benchmark section below shows that it can still change the code *inside* the callee.)

```cpp
// SOURCE: 06_noinline_used.cpp
__device__ __attribute__((noinline, used))
float device_dot4_ni_used(float4 a, float4 b) { ... }
```

---

### Experiment 07 — `__attribute__((always_inline, used))`

**What this tests:** A paradoxical combination: `always_inline` normally lets the compiler drop the out-of-line definition after inlining all call sites, while `used` requires the definition to be emitted anyway.

**Result: `used` wins.** The function body IS emitted as a separate `@function` symbol in the `.s` even though no `s_swap_pc_i64` references it. The kernel call is fully inlined.

```bash
grep -E "s_swap_pc_i64|s_set_pc_i64|@function" 07_always_inline_used.s | grep -v "__cxa\|__ockl\|stub\|module_ctor\|module_dtor"
```

Verified output:

```text
.type _Z19device_dot4_ai_used15HIP_vector_typeIfLj4EES0_,@function
    s_set_pc_i64 s[30:31]
.type _Z25kernel_always_inline_usedPK15HIP_vector_typeIfLj4EES2_Pfi,@function
```

(The second `.type` line is just the kernel's own declaration, shown for completeness. It carries no `s_swap_pc_i64`, which is the point below.)

No `s_swap_pc_i64` in the kernel, so the call was inlined. The `@function` entry and `s_set_pc_i64` belong to the preserved-but-uncalled out-of-line body kept alive by `used`.

**Resource usage:** VGPRs=10, SGPRs=8, the same as other inlined variants, because the kernel has no call overhead. The preserved out-of-line body has its own independent register allocation (VGPRs=8, SGPRs=32), visible in the `.set` directives.

```cpp
// SOURCE: 07_always_inline_used.cpp
__device__ __attribute__((always_inline, used))
float device_dot4_ai_used(float4 a, float4 b) { ... }
```

---

### Experiment 08 — 5 caller kernels, plain `__device__`

**What this tests:** With 5 independent kernels all calling the same plain `__device__` function, the AMDGPU backend at `-O2` inlines the function into each caller independently. Each kernel gets its own copy of the body, so code size scales linearly with caller count.

```bash
grep -c "s_swap_pc_i64"   08_multi_caller_baseline.s    # -> 0
grep -c "^	\.amdhsa_kernel " 08_multi_caller_baseline.s  # -> 5
```

Verified: 0 call instructions, 5 kernel metadata blocks, no shared callee symbol.

> **Note on `grep -c "amdhsa_kernel"`:** this counts 10 because it also matches `.end_amdhsa_kernel`. Use `grep -c "^	\.amdhsa_kernel "` (with leading tab) for the exact kernel count.

```cpp
// SOURCE: 08_multi_caller_baseline.cpp
__device__ float device_dot4_mc(float4 a, float4 b) { ... }
MAKE_KERNEL(kernel_mc_a) ... MAKE_KERNEL(kernel_mc_e)
```

---

### Experiment 09 — 5 caller kernels, `__attribute__((noinline))`

**What this tests:** With `noinline` and 5 callers, the compiler emits exactly **one** copy of the device function body and 5 separate `s_swap_pc_i64` call instructions, one per kernel.

```bash
grep -c "s_swap_pc_i64" 09_multi_caller_noinline.s    # -> 5
grep "@function"        09_multi_caller_noinline.s | head -1
grep -c "^	\.amdhsa_kernel " 09_multi_caller_noinline.s  # -> 5
```

Verified: 5 calls, first `@function` is:

```text
.type _Z17device_dot4_ni_mc15HIP_vector_typeIfLj4EES0_,@function
```

**Trade-off vs. experiment 08:**

- Total instruction lines in the file: 180 (`noinline`) vs 185 (inlined), so `noinline` saves a small amount of code across the binary for this tiny function.
- But each kernel pays the `s_swap_pc_i64` call overhead and the 25-SGPR increase.

**Resource usage per kernel:** VGPRs=9, SGPRs=33, the same as the single-caller `noinline` case. The SGPR cost of calling is per-kernel, not amortized across callers.

---

### Experiment 10 — 5 caller kernels, `__attribute__((always_inline))`

**What this tests:** `always_inline` with 5 callers guarantees inlining at every call site. The compiler has no remaining call sites after inlining, so it is free to omit the out-of-line function symbol entirely (contrast with experiment 07 where `used` prevented this).

```bash
grep -c "s_swap_pc_i64" 10_multi_caller_always_inline.s    # -> 0
grep "device_dot4_ai_mc" 10_multi_caller_always_inline.s    # -> (no matches)
grep -c "^	\.amdhsa_kernel " 10_multi_caller_always_inline.s  # -> 5
```

**Resource usage per kernel:** VGPRs=10, SGPRs=8, identical to the baseline inlined case.

---

### Experiment 11 — Baseline at `-O0`

**What this tests:** At `-O0` the compiler does not run its inlining heuristics (functions marked `always_inline` are still inlined). The same plain `__device__` function that was inlined at `-O2` is now compiled as a separate callable symbol.

At `-O0` the compiler also emits calls to device-library functions (`__ockl_get_group_id`, `__ockl_get_local_size`, `__ockl_get_local_id`) to implement `blockIdx`/`threadIdx`/`blockDim`, and the `.s` file keeps device-library routines (printf and assert support) that are dropped at `-O2`. This inflates the `.s` to about 8000 lines (vs about 390 at `-O2`).

```bash
grep -E "s_swap_pc_i64|@function" 11_opt_level_O0.s | grep -v "__ockl\|__cxa\|stub\|module_ctor\|module_dtor"
```

Key line:

```text
.type _Z14device_dot4_O015HIP_vector_typeIfLj4EES0_,@function
    s_swap_pc_i64 s[30:31], s[0:1]   <- call to device_dot4_O0
```

(Additional `s_swap_pc_i64` entries call `__ockl_get_group_id` etc.)

**Actual resource usage at `-O0`** (read from `.amdhsa` metadata):

```text
.amdhsa_next_free_vgpr 32
.amdhsa_next_free_sgpr 34
```

Contrast with `-O2`: VGPRs=10, SGPRs=8.

> **Note:** the remark log for experiment 11 is captured at `-O2` (the default) for a fair comparison with the other experiments. The numbers above come directly from the `-O0` assembly `.amdhsa` metadata.

```cpp
// SOURCE: 11_opt_level_O0.cpp
__device__ float device_dot4_O0(float4 a, float4 b) { ... }
```

---

### Experiment 12 — Baseline at `-O3`

**What this tests:** At `-O3` the result is identical to `-O2` for this function size: the function is inlined and the instruction sequence is the same (`v_pk_mul_f32` + `v_add_f32_e32`). `-O3` does not introduce `v_fmac_f32_e32` for the inlined case; FMA appears only in the `noinline` callee (experiment 03) where the function is compiled in isolation.

```bash
grep -E "s_swap_pc_i64|@function" 12_opt_level_O3.s | grep -v "__cxa\|__ockl\|stub\|module_ctor\|module_dtor"
diff <(grep -E "^\sv_|^\ss_|^\sglobal_" 01_baseline.s) \
     <(grep -E "^\sv_|^\ss_|^\sglobal_" 12_opt_level_O3.s)
```

Result: no `s_swap_pc_i64`, and no diff in the instruction lines between `-O2` and `-O3`.

---

### Experiment 13 — `__attribute__((flatten))` on a `__device__` function

**What this tests:** `flatten` is placed on a `__device__` function (`level1`) in a three-level call chain. The kernel calls `level1`; `level1` calls `level2` (no attribute); `level2` calls `level3` (`noinline`).

```text
kernel_flatten_device   (no attribute)
    └─ level1           __attribute__((flatten, noinline))
            └─ level2   (no attribute)
                    └─ level3   __attribute__((noinline))
```

- **`noinline` on `level1`:** keeps `level1` as a real `.type @function` symbol in the `.s`, so we can inspect its body directly and see what `flatten` inlined inside it, rather than observing the effect only in the kernel.
- **`flatten` on `level1`:** requests that `level2` (a direct callee of `level1`) is inlined into `level1`'s body.
- **`noinline` on `level3`:** the Clang documentation says `flatten` does not override `noinline`; the experiment confirms that `flatten` does not force-inline `level3` through the now-inlined `level2` body either.

```bash
grep -E "s_swap_pc_i64|s_set_pc_i64|@function" 13_flatten_device.s | \
  grep -v "__cxa\|__ockl\|__assert\|__device_stub\|__hip_module\|s_endpgm"
```

Verified output:

```text
.type _Z6level315HIP_vector_typeIfLj4EE,@function     <- level3 emitted (noinline wins)
    s_set_pc_i64 s[30:31]                              <- level3 return
.type _Z6level115HIP_vector_typeIfLj4EE,@function     <- level1 emitted (noinline)
    s_swap_pc_i64 s[30:31], s[0:1]                    <- level1 calls level3
    s_set_pc_i64 s[30:31]                              <- level1 return
.type _Z21kernel_flatten_devicePK...,@function        <- kernel
    s_swap_pc_i64 s[30:31], s[0:1]                    <- kernel calls level1
```

No `@function` label for `level2`: it was inlined into `level1`'s body by `flatten`.

**Key conclusion:** `flatten` on a `__device__` function flattens the **direct call edges** present in that function's original source body. Call edges that arrive via inlining are governed by the inlined callee's own attributes: `level3`'s `noinline` wins over `flatten` even though `level3` reached `level1`'s body via `level2`. This matches the behavior on `__global__` kernels: `flatten` is not recursive. (I also checked this without `noinline` on `level3`, using a large `level3` that the heuristic does not inline: a direct call from the `flatten` function to it was inlined, while the same call arriving through an inlined `level2` stayed a real call.)

**Resource usage** (verified from `.amdhsa` metadata and remarks): VGPRs=6, SGPRs=34, ScratchBytesPerLane=16, Occupancy=16.

The `.set` chain in the assembly shows:

```text
.set .L_Z6level315....num_vgpr, 4
.set .L_Z6level115....num_vgpr, max(5, .L_Z6level315....num_vgpr)
.set .L_Z21kernel....num_vgpr,  max(6, .L_Z6level115....num_vgpr)
```

```cpp
// SOURCE: 13_flatten_device.cpp
__device__ __attribute__((noinline))
float level3(float4 a) { return a.x + a.y + a.z + a.w; }        // noinline leaf

__device__
float level2(float4 a) { return level3(a) * 2.0f; }              // no attr, inlined by flatten

__device__ __attribute__((flatten, noinline))
float level1(float4 a) { return level2(a) * 0.5f; }              // flatten+noinline

__global__ void kernel_flatten_device(const float4* A, float* C, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) C[i] = level1(A[i]);
}
```

---

### Experiment 14 — Cross-TU inlining with `-fgpu-rdc`

**Background:** In default HIP compilation (non-RDC), each `.cpp` produces a finalised code object per TU. Device functions defined in one TU are invisible at link time to kernels in another, so a cross-TU device call without RDC results in an undefined-symbol error.

With `-fgpu-rdc`, each TU instead produces LLVM device bitcode embedded in the object file. A device-link step merges all TUs, enabling cross-TU interprocedural optimization and inlining before the final ISA is produced.

**Extraction pipeline** (this is what `build.sh` runs):

```bash
hipcc --offload-arch=gfx1250 -fgpu-rdc -O2 -c 14a_callee.cpp -o callee.o
hipcc --offload-arch=gfx1250 -fgpu-rdc -O2 -c 14b_caller.cpp -o caller.o
clang-offload-bundler -unbundle -type=o -input=callee.o \
  -targets=hip-amdgcn-amd-amdhsa--gfx1250 -output=callee.bc
clang-offload-bundler -unbundle -type=o -input=caller.o \
  -targets=hip-amdgcn-amd-amdhsa--gfx1250 -output=caller.bc
llvm-link callee.bc caller.bc -o merged.bc
clang++ -target amdgcn-amd-amdhsa -mcpu=gfx1250 -O2 -x ir -S merged.bc -o final.s
```

The resulting `final.s` is post-link device ISA. Note that this manual pipeline does not apply the symbol internalization that a real `hipcc -fgpu-rdc` link performs (the real device link passes `-plugin-opt=-amdgpu-internalize-symbols` to `lld`, which you can see with `hipcc ... --hip-link -###`), so every external-linkage callee is still emitted in `final.s`.

#### Control: single-TU (14_single_tu)

```bash
grep -E "s_swap_pc_i64|@function" 14_single_tu.s | grep -v "__cxa\|__ockl\|stub\|module_ctor\|module_dtor"
```

Verified output:

```text
.type _Z16kernel_single_tuPK15HIP_vector_typeIfLj4EES2_Pfi,@function
```

No `s_swap_pc_i64`: the plain `__device__` function is inlined by the heuristic at `-O2` in the same TU.

#### Cross-TU per-kernel results (from the merged `final.s`)

The cross-TU experiments share the same two source files (`14a_callee.cpp` and `14b_caller.cpp`), so all variants and all six kernels appear in the merged `final.s`. The meaningful measurement is how many `s_swap_pc_i64` instructions appear **inside each kernel's body**:

| Kernel                      | Callee attribute                            | `s_swap_pc_i64` in body | Inlined?                       |
| --------------------------- | ------------------------------------------- | ----------------------- | ------------------------------ |
| `kernel_xtu_plain`          | none                                        | **0**                   | Yes — IPO inlines at link time |
| `kernel_xtu_noinline`       | `noinline`                                  | **1**                   | No — real call                 |
| `kernel_xtu_always_inline`  | `always_inline`                             | **0**                   | Yes — forced inline            |
| `kernel_xtu_forceinline`    | `always_inline` (no `inline` kw — see note) | **0**                   | Yes — forced inline            |
| `kernel_xtu_used_ni_called` | `noinline, used`                            | **1**                   | No — real call                 |
| `kernel_xtu_no_callers`     | (calls nothing cross-TU)                    | **0**                   | — (no cross-TU call)           |

> **Note on `kernel_xtu_plain`:** `device_dot4_plain` still appears as a `@function` symbol in the merged `final.s`, but `kernel_xtu_plain` contains zero `s_swap_pc_i64`: the kernel body has the arithmetic inlined using `v_pk_mul_f32`. The out-of-line symbol exists because, without internalization, the function keeps external linkage and is therefore still emitted.

**`used` keeps the symbol alive across TU boundaries (verified):**

```bash
grep "device_dot4_used_ni" 14_rdc.final.s | head -2
```

```text
.hidden _Z19device_dot4_used_ni15HIP_vector_typeIfLj4EES0_
.globl  _Z19device_dot4_used_ni15HIP_vector_typeIfLj4EES0_
```

The `device_dot4_used_ni` symbol is emitted in the linked output. (As noted above, this manual pipeline does not internalize, so every external-linkage callee is emitted in `final.s`; this output therefore does not by itself isolate the effect of `used`. The clearer evidence for `used` is Experiment 07 and the benchmark section.)

#### Cross-TU gotcha: `__forceinline__` causes a linker error

`__forceinline__` expands to `inline __attribute__((always_inline))`. A C++ `inline` function is only emitted in translation units where it is used, so when the callee is defined in a separate TU compiled with `-fgpu-rdc`, no definition of it exists anywhere in the program and the device linker reports (reproduced with ROCm 7.14.0 for gfx1250):

```text
lld: error: undefined hidden symbol: dot_fi(HIP_vector_type<float, 4u>, HIP_vector_type<float, 4u>)
```

This error occurs **even with** `-fgpu-rdc`. (The word "hidden" in the message is the default ELF visibility of HIP device symbols, not the cause of the failure; inspecting the device IR of a `__forceinline__` callee TU shows that the function is not emitted at all.)

**Fix:** use `__attribute__((always_inline))` without the `inline` keyword on any `__device__` function that will be defined in a separate TU from its callers:

```cpp
// Cross-TU callee — CORRECT:
__device__ __attribute__((always_inline))
float device_dot4_fi(float4 a, float4 b) { ... }

// Cross-TU callee — WRONG (causes linker error):
__device__ __forceinline__
float device_dot4_fi(float4 a, float4 b) { ... }  // 'inline' -> never emitted in this TU -> lld error
```

In experiment 14, `device_dot4_fi` in `14a_callee.cpp` uses `__attribute__((always_inline))` without `inline` for exactly this reason.

---

### Experiments 15/16 — Uniform scalar argument, inlined vs. `noinline`

**What this tests:** `u` is a plain kernel argument (uniform across the wave); `lane_val` is per-lane data. Same source, only the callee's inline attribute changes between the two files.

```bash
grep -E "v_mul_lo_u32|s_cmp_gt_i32|s_swap_pc_i64" 15_uniform_arg_inlined.s 16_uniform_arg_noinline.s
```

Verified output — experiment 15 (always_inline):

```text
s_cmp_gt_i32 s2, 0
s_cselect_b32 vcc_lo, -1, 0
v_mul_lo_u32 v1, v1, s2        ; SGPR used directly as a VALU operand
```

Verified output — experiment 16 (noinline):

```text
v_mov_b32_e32 v0, s2           ; caller must broadcast the uniform SGPR into a VGPR
s_swap_pc_i64 s[30:31], s[0:1]
; --- inside the callee ---
v_mul_lo_u32 v1, v1, v0        ; now vector-vector, s2 no longer visible here
v_cmp_lt_i32_e32 vcc_lo, 0, v0 ; vector compare instead of the scalar one above
```

**Resource usage:** TotalSGPRs 10 to 35, VGPRs 2 to 3 (experiment 15 to 16).

```cpp
// SOURCE: 15_uniform_arg_inlined.cpp / 16_uniform_arg_noinline.cpp
__device__ __attribute__((always_inline))   // 15; ((noinline)) in 16
int scale_ai(int u, int lane_val) {
    int acc = 0;
    for (int j = 0; j < u; j++) acc += lane_val;
    return acc;
}
```

---

### Experiments 17/18 — Uniform pointer + index, inlined vs. `noinline`

**What this tests:** a memory read whose address is identical across the whole wave.

```bash
grep -E "s_load_b32|flat_load_b32|s_swap_pc_i64" 17_uniform_ptr_inlined.s 18_uniform_ptr_noinline.s
```

Verified output — experiment 17 (always_inline): the entire address computation stays scalar, and the load itself is a single scalar-cache access:

```text
s_lshl_b64 s[0:1], s[2:3], 2
s_add_nc_u64 s[0:1], s[4:5], s[0:1]
s_load_b32 s0, s[0:1], 0x0
```

Verified output — experiment 18 (noinline): the caller broadcasts both arguments into VGPRs before the call, and the callee does the address math in VALU and issues a per-lane vector load:

```text
v_dual_mov_b32 v0, s4 :: v_dual_mov_b32 v1, s5
v_mov_b32_e32 v2, s2
s_swap_pc_i64 s[30:31], s[0:1]
; --- inside the callee ---
v_ashrrev_i32_e32 v3, 31, v2
v_lshl_add_u64 v[0:1], v[2:3], 2, v[0:1]
flat_load_b32 v0, v[0:1]
```

**Resource usage:** TotalSGPRs 8 to 33, VGPRs 2 to 5. Every lane in the wave now issues its own load of a bitwise-identical address instead of one scalar-cache access servicing the whole wave.

```cpp
// SOURCE: 17_uniform_ptr_inlined.cpp / 18_uniform_ptr_noinline.cpp
__device__ __attribute__((always_inline))   // 17; ((noinline)) in 18
int read_uniform_ai(const int* __restrict__ table, int idx) { return table[idx]; }
```

---

### Experiments 19/20 — Uniform branch condition, inlined vs. `noinline`

**What this tests:** whether a branch whose condition is provably uniform (built only from kernel arguments, no per-lane data anywhere) still gets a cheap scalar branch once it's reached through a real call.

```bash
grep -E "s_cbranch_scc1|v_cmpx_lt_i32|exec_lo|s_swap_pc_i64" 19_uniform_branch_inlined.s 20_uniform_branch_noinline.s
```

Verified output — experiment 19 (always_inline):

```text
s_mul_i32 s2, s3, s2
s_cmp_lt_i32 s2, 0
s_cbranch_scc1 .LBB0_2        ; plain scalar branch, EXEC never touched
```

Verified output — experiment 20 (noinline):

```text
v_dual_mov_b32 v0, s2 :: v_dual_mov_b32 v1, s3
s_swap_pc_i64 s[30:31], s[4:5]
s_mov_b32 s2, exec_lo         ; save EXEC — required in the general case
v_cmpx_lt_i32_e32 0, v0       ; vector compare + mask update
s_cbranch_execz .LBB1_2       ; branch only if every lane is now masked off
```

**Resource usage:** TotalSGPRs 4 to 33, VGPRs 2 to 3. A small VGPR delta hides a real instruction-class change (SALU scalar branch to VALU compare + EXEC save/branch), invisible to `-Rpass-analysis=kernel-resource-usage`.

```cpp
// SOURCE: 19_uniform_branch_inlined.cpp / 20_uniform_branch_noinline.cpp
__device__ __attribute__((always_inline))   // 19; ((noinline)) in 20
int pure_uniform_ai(int a, int b) { return a * b + 1; }
```

---

### Experiment 21 — `convergent` is assigned independently of uniformity

**What this tests:** whether Clang marks a `__device__` function `convergent`, and what determines that. See [What About `convergent`?](#what-about-convergent) above for the conclusion.

```bash
hipcc --offload-arch=gfx1250 -O2 -std=c++17 --cuda-device-only -emit-llvm -S 21_convergent_shuffle.cpp -o 21_convergent_shuffle.ll
grep -n "^define\|attributes #" 21_convergent_shuffle.ll
```

Verified: in the `-O2` IR, `plain_ni` (scalar arithmetic only) has no `convergent` attribute; `shuffle_ni` (calls `__shfl`) and `kernel_conv` (calls `shuffle_ni`) both do. With `-O0` (or `-Xclang -disable-llvm-passes`) all three carry `convergent`, because the frontend marks every HIP function that way.

```cpp
// SOURCE: 21_convergent_shuffle.cpp
__device__ __attribute__((noinline)) int plain_ni(int a, int b) { return a * b + 1; }
__device__ __attribute__((noinline)) int shuffle_ni(int v) { return __shfl(v, 0); }
```

---

## Key Takeaways

### When to use each attribute

| Goal                                                              | Recommended                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| Guarantee inlining regardless of size                             | `__forceinline__` (same TU) or `__attribute__((always_inline))`   |
| Prevent inlining to share one body across many callers            | `__attribute__((noinline))`                                       |
| Keep a `__device__` symbol alive (function pointers, dynamic use) | `__attribute__((used))`                                           |
| Inline all direct callees of a function                           | `__attribute__((flatten))` on that function                       |
| Let the compiler decide                                           | No attribute                                                      |
| Non-binding hint                                                  | C++ `inline` keyword                                              |
| Cross-TU always_inline                                            | `__attribute__((always_inline))` **without** the `inline` keyword |

### SGPR impact of a device-side call

Calling a `noinline` `__device__` function raises the kernel's SGPR watermark, because the call ABI uses `s[0:1]` for the address computation, `s[30:31]` for the return address and `s32` for the stack pointer. Visible in the `.s` as:

```text
.set .Lkernel.numbered_sgpr, max(33, .Ldevice_dot4_ni.numbered_sgpr)
```

For the experiments here: **8 SGPRs** (inlined) to **33 SGPRs** (one `noinline` callee). Despite this, the compiler reports an occupancy of 16 waves/SIMD in both cases.

### Inlining changes the arithmetic instructions

Inlined (compiler sees full context): `v_pk_mul_f32` (packed multiply). Not inlined (callee compiled in isolation): `v_fmac_f32_e32` (scalar fused multiply-add).

Both compute the same result up to rounding; the optimizer chooses instruction forms based on how much context it sees.

### `-O0` completely changes the code shape

Inlining heuristics are disabled, built-in variables use device-library calls, the assembly grows about 20x (8000 vs 390 lines), and VGPRs jump from 10 to 32. Never deploy `-O0` HIP kernels for performance.

### `flatten` is not recursive

`__attribute__((flatten))` on any function (kernel or `__device__`) inlines the **direct call edges** present in that function's original body. `noinline` on any callee, whether a direct call or one reached through an inlined intermediary, overrides `flatten`.

### A call boundary can turn a uniform value into VGPR traffic

The AMDGPU calling convention for ordinary (non-`inreg`) arguments has no SGPR path: every parameter and return value of a real call lives in a VGPR, regardless of how uniform it was at the call site. Inlining is what lets a wave-uniform argument, pointer, or branch condition stay scalar all the way through, as verified in experiments 15-20 (see [Uniformity](#uniformity-a-second-independent-cost-of-calling)). `-Rpass-analysis=kernel-resource-usage` VGPR/SGPR counts do not fully capture this cost; a scalar branch turning into an EXEC-mask branch can cost almost nothing in VGPR count while still adding real instructions.

### `convergent` is not part of the uniformity story

Clang marks every HIP function `convergent` and LLVM removes it from functions that cannot reach a cross-lane primitive (shuffle, ballot, barrier, ...), as verified in experiment 21. It restricts code motion for correctness; it does not affect argument register class, and is unaffected by any inlining attribute in this post.

### `used` can have a cost beyond keeping a symbol alive

Everything above treats `used` as inert bookkeeping: it just stops the compiler from dropping a symbol (Experiments 06, 07, 14). The [Performance Benchmark](#performance-benchmark) section below shows that's only true for inlined functions. On a genuinely-called `noinline` function, `used` can change the generated code: it blocks LLVM's Argument Promotion pass from rewriting a pointer parameter into direct register arguments, so the callee falls back to loading its own arguments from memory on every call. That is worth roughly 10x in that benchmark's timing, and invisible to `-Rpass-analysis=kernel-resource-usage`.

---

## Quick Reference

| Assembly pattern                                               | Meaning                                                                                                            |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| No `s_swap_pc_i64` in kernel body                              | Function was inlined                                                                                               |
| `s_swap_pc_i64 s[30:31], s[0:1]` in kernel body                | Function was called                                                                                                |
| `s_set_pc_i64 s[30:31]` in callee body                         | Return instruction of a device-side callable                                                                       |
| `.type <name>,@function` for callee                            | Callee emitted as a separate device symbol                                                                         |
| `s_get_pc_i64` + `s_add_nc_u64 ...<func>@rel64+4`              | Setting up callee address before call                                                                              |
| `.amdhsa_next_free_sgpr 8`                                     | Inlined — minimal SGPR usage                                                                                       |
| `.amdhsa_next_free_sgpr 33` or `34`                            | Called — includes the call-ABI registers up to `s32`                                                               |
| `grep -c "^	\.amdhsa_kernel "`                                 | Exact kernel count (use leading tab; bare `amdhsa_kernel` also matches `.end_amdhsa_kernel`)                       |
| `v_mov_b32 vN, sM` right before `s_swap_pc_i64`                | Uniform value being broadcast SGPR to VGPR to satisfy the call ABI — a sign of uniformity loss                     |
| `s_cmp_*` + `s_cbranch_scc{0,1}`, no `exec` touched            | Uniform/scalar branch — cheapest branch form, only possible without a call boundary in between                     |
| `s_mov s, exec_lo` + `v_cmpx_*` + `s_cbranch_execz`            | General divergent-branch sequence — appears even for a logically-uniform condition once it has crossed a call      |
| `flat_load`/`global_load` of a same-address value across lanes | A read that could have been one `s_load` scalar-cache access, had it not crossed a call boundary                   |
| `convergent` in an LLVM IR `attributes #N` group (at `-O2`)    | Function (or a callee) contains a cross-lane primitive (shuffle/ballot/barrier) — unrelated to argument uniformity |

**Inspect commands** (from the `build/` directory created by `build.sh`):

```bash
# Call vs inline evidence for one experiment
grep -E "s_swap_pc_i64|s_set_pc_i64|@function" 03_noinline.s | grep -v "__cxa\|__ockl\|stub\|module_ctor\|module_dtor"

# Resource usage remarks for one experiment
grep -E "TotalSGPRs|VGPRs:|Occupancy" 03_noinline.reslog

# Cross-TU result
grep -E "s_swap_pc_i64|@function" 14_rdc.final.s | grep -v "__cxa\|__ockl\|stub\|module_ctor\|module_dtor"

# Whether a uniform value stays scalar
grep -E "s_load_b32|flat_load_b32|v_mov_b32.*s[0-9]|s_swap_pc_i64" 17_uniform_ptr_inlined.s 18_uniform_ptr_noinline.s

# The convergent attribute (device-side LLVM IR, no backend codegen)
grep -n "^define\|attributes #" 21_convergent_shuffle.ll
```

---

## Performance Benchmark

A benchmark measuring device-function call latency using `wall_clock64()` inside the kernel. It covers same-TU (baseline, forceinline, noinline) and cross-TU RDC variants (xtu_plain, xtu_fi, xtu_ni), each doubled into a `used`/non-`used` pair, 12 variants total. The sources are [attr_benchmark.cpp](https://amirsojoodi.github.io/files/Posts/AMD/Attributes/benchmark/attr_benchmark.cpp) and [attr_benchmark_callee.cpp](https://amirsojoodi.github.io/files/Posts/AMD/Attributes/benchmark/attr_benchmark_callee.cpp).

**Device function:** 16-element prefix sum (15 FP adds), register-bound. **Sweep:** 1 workgroup (blocks=1), threads: 1, 4, 16, 64, 256, 1024. Each measurement calls the device function **100 times per launch** and reports the mean over all 100 calls (min/max are kept only as a noise-floor check).

> **Hardware note:** everything above this section is compile-only analysis for `gfx1250`. The benchmark is the only part that was executed, and it ran on a `gfx950` (Instinct MI350X) GPU, so all numbers below are for gfx950; I did not run it on gfx1250. The mechanisms (call vs. inline, SGPR watermark, call instruction) are architecture-generic; the absolute numbers are not. These are my own measurements, taken once, with ROCm 7.14.0; they are not official performance numbers.
>
> **Units:** `wall_clock64()` counts ticks of a constant-rate counter, not shader clock cycles. On the device used here the runtime reported a wall-clock rate of 100 MHz (`hipDeviceAttributeWallClockRate`), so one tick is 10 ns. The "cycles" in the tables are therefore wall-clock ticks per call, and 6 ticks is about 60 ns.

To build (compile-only needs no GPU; running needs one):

```bash
# same-TU variants
hipcc --offload-arch=gfx950 -O2 --std=c++20 attr_benchmark.cpp -o attr_benchmark_singletu
# same-TU + cross-TU variants (RDC)
hipcc --offload-arch=gfx950 -fgpu-rdc -O2 --std=c++20 -DENABLE_CROSS_TU \
  attr_benchmark.cpp attr_benchmark_callee.cpp -o attr_benchmark_rdc

./attr_benchmark_singletu --variant noinline --threads 64 --blocks 1 --warmup 20 --iters 100 --header --csv
./attr_benchmark_rdc      --variant xtu_ni_used --threads 64 --blocks 1 --warmup 20 --iters 100 --csv
```

Resource usage of the benchmark kernels comes from the same `-Rpass-analysis=kernel-resource-usage` remarks: add that flag to the single-TU command. For the RDC build, the AMDGPU backend (and therefore the remarks) does not run at `hipcc -c` time, because under `-fgpu-rdc` that step only emits device bitcode; run the remarks on the merged bitcode (the `clang++ -x ir` step of the Experiment 14 pipeline) instead, otherwise the log is silently empty.

### The benchmark lied the first time — it was measuring the optimizer, not the call

The first pass at this benchmark produced numbers that didn't survive scrutiny: `baseline`/`forceinline` were flat at about 6 ticks regardless of thread count, and `noinline` was "5.7x–26.7x slower", implausibly large for one `s_swap_pc_i64` round trip. Disassembling the actual binary explained why.

The per-call workload was `acc = vals[0] + vals[1] + ... + vals[15]`, and the only thing that changed between the 100 calls in a launch was `vals[it & 15] += 1.0f`, a **linear** mutation of one element. When the callee was visible to the optimizer (every inlined variant), LLVM could see across all 100 "calls" at once, recognize that each iteration changes the sum by exactly `+1`, and collapse the *entire* 100-call loop into a closed-form expression. The inlined baseline kernel's total body was **18 add instructions**, not the roughly 1500 a real 100x15-add workload requires. When the callee was opaque (`noinline`), this collapse was impossible, so `noinline` was doing 100x real work while every inlined variant was doing almost none. The "speedup" numbers were never measuring call overhead; they were measuring whether the optimizer could delete the workload entirely.

**Fix:** an optimizer barrier, the same trick as Google Benchmark's `DoNotOptimize`/`ClobberMemory`, applied to every array element and the accumulator on every iteration:

```cpp
__device__ __forceinline__ void clobber(float& v) {
    asm volatile("" : "+v"(v));
}
```

An empty inline-asm block with a `"+v"` (read-write VGPR) constraint forces the backend to treat `v` as opaque past that point, without emitting any real instructions itself. Clobbering *all 16* elements (not just the mutated one) is necessary, otherwise LLVM can still fold "15 known terms + 1 opaque term" into a single add. Verified by disassembly: post-fix, every variant, including the fully-inlined `baseline`, contains a genuine per-iteration hardware loop (`s_cbranch`-based back-edge) with 15 real `v_add_f32` instructions inside it. This is also why the benchmark now calls each device function 100 times and averages: with the barrier in place, a single call is cheap enough (about 6–130 ticks) that `wall_clock64()`'s own read/sync overhead would otherwise dominate a one-shot measurement.

### Results (gfx950, `-O2`)

Same-TU sweep (mean wall-clock ticks per call, 100 calls averaged; 1 tick = 10 ns):

| Threads | baseline | baseline_used | forceinline | forceinline_used | noinline | noinline_used |
| ------- | -------- | ------------- | ----------- | ---------------- | -------- | ------------- |
| 1       | 6        | 7             | 7           | 6                | 131      | 131           |
| 4       | 7        | 6             | 6           | 7                | 132      | 131           |
| 16      | 7        | 7             | 7           | 6                | 130      | 129           |
| 64      | 6        | 6             | 6           | 6                | 132      | 131           |
| 256     | 6        | 6             | 6           | 6                | 220      | 212           |
| 1024    | 8        | 8             | 8           | 8                | 375      | 375           |

Combined timing + resource view at 64 threads, one workgroup (resource numbers are from the `gfx950` `-Rpass-analysis=kernel-resource-usage` remarks, and I re-derived them by compiling the benchmark with ROCm 7.14.0):

| Variant          | Inlined?                            | VGPRs | SGPRs | Scratch | Mean ticks | Δ vs. noinline |
| ---------------- | ----------------------------------- | ----- | ----- | ------- | ---------- | -------------- |
| baseline         | Yes (heuristic)                     | 20    | 30    | 0       | 6          | −126           |
| baseline_used    | Yes (heuristic) + used              | 20    | 30    | 0       | 6          | −126           |
| forceinline      | Yes (mandated)                      | 20    | 30    | 0       | 6          | −126           |
| forceinline_used | Yes (mandated) + used               | 20    | 30    | 0       | 6          | −126           |
| noinline         | No (mandated call)                  | 21    | 39    | 80      | 132        | +0             |
| noinline_used    | No (mandated call) + used           | 21    | 39    | 80      | 131        | −1             |
| xtu_plain        | Yes (IPO at link)                   | 20    | 30    | 0       | 6          | −126           |
| xtu_plain_used   | Yes (IPO at link) + used            | 20    | 30    | 0       | 6          | −126           |
| xtu_fi           | Yes (cross-TU always_inline)        | 20    | 30    | 0       | 6          | −126           |
| xtu_fi_used      | Yes (cross-TU always_inline) + used | 20    | 30    | 0       | 6          | −126           |
| xtu_ni           | No (cross-TU noinline)              | 21    | 39    | 80      | 12         | −120           |
| xtu_ni_used      | No (cross-TU noinline) + used       | 21    | 39    | 80      | 131        | −1             |

### Findings

- **Inlined variants cost about 6–8 ticks/call regardless of `used`, thread count, or whether the inlining happened same-TU or cross-TU via RDC.** Once a function is actually inlined there's no separate callee left for `used` to act on: `used` only forces retention of an *out-of-line* copy alongside the inlined body (see Experiment 07), which never executes here. `baseline`, `forceinline`, `xtu_plain`, and `xtu_fi`, used or not, are all indistinguishable in this data, confirming `-O2` inlines this function without help and that `used` is a symbol-retention attribute, not a codegen one, for the inlined path.

- **`__attribute__((used))` on a genuinely-called `noinline` function makes it about 10x slower, and disassembly shows exactly why.** In the RDC binary, `noinline` measures about 12 ticks/call while `noinline_used` measures about 131: identical source, identical `noinline` attribute, same call site. Comparing the two callee bodies in the final linked code object (extracted from the RDC executable and disassembled with `llvm-objdump -d`, not the intermediate `.s`, which does not reflect the final link-time transformation):

  ```text
  ; prefix16_ni  (no `used`, RDC binary) — 72 bytes, args in registers
  _Z11prefix16_niPf:
      s_waitcnt vmcnt(0) expcnt(0) lgkmcnt(0)
      v_add_f32_e32 v0, 0, v0
      v_add_f32_e32 v0, v0, v1
      ...                          ; 15 register-to-register adds, no loads
      s_setpc_b64 s[30:31]

  ; prefix16_ni_used  (`used`, RDC binary) — 116 bytes, args via pointer
  _Z16prefix16_ni_usedPf:
      s_waitcnt vmcnt(0) expcnt(0) lgkmcnt(0)
      flat_load_dwordx4 v[2:5], v[0:1]
      flat_load_dwordx4 v[6:9], v[0:1] offset:16
      flat_load_dwordx4 v[10:13], v[0:1] offset:32
      v_lshl_add_u64 v[0:1], v[0:1], 0, 48
      flat_load_dwordx4 v[14:17], v[0:1]   ; 4 loads before any add can start
      s_waitcnt vmcnt(0) lgkmcnt(0)
      v_add_f32_e32 v0, 0, v2
      ...
      s_setpc_b64 s[30:31]
  ```

  Without `used`, LLVM's **Argument Promotion** pass can see every call site of `prefix16_ni`, prove the `float* vals` parameter is only ever read, and rewrite the function to take its 16 floats directly in VGPRs. The caller already has them in registers, so the callee becomes a pure register-to-register add chain with zero memory traffic. `__attribute__((used))` places the function in `llvm.compiler.used`, which LLVM treats as a use of the function that is not a direct call, so the optimizer can no longer prove that every use is a call site with a rewritable signature and conservatively keeps the original pointer ABI. The callee then has to fetch its own arguments from memory via 4x `flat_load_dwordx4` before doing any work. Same effect, same magnitude, in the cross-TU pair (`xtu_ni` about 12 ticks vs. `xtu_ni_used` about 131). This is a reproducible cost of `used` on a called function, not measurement noise, and not something any static VGPR/SGPR resource count reveals (the *kernel's* reported VGPRs/SGPRs are identical, 21/39/80 scratch, for both variants; the difference is entirely inside the callee body).

- **This also explains the singletu-vs-RDC `noinline` mismatch**: the standalone `attr_benchmark_singletu` binary's plain `noinline` (no `used`) measures about 131–375 ticks, matching the *pointer-ABI* codegen, not the register-ABI one. Disassembling `attr_benchmark_singletu`'s own `prefix16_ni` shows the same four `flat_load_dwordx4` sequence as the RDC binary's `_used` variant. LLVM's Argument Promotion only rewrites functions with local (internal) linkage (the pass bails out with `if (!F->hasLocalLinkage())`), because only then are all call sites known. A same-TU `noinline` callee in a plain `-O2` compile has external linkage, so it cannot be promoted. A `hipcc -fgpu-rdc` link, on the other hand, passes `-plugin-opt=-amdgpu-internalize-symbols` to the device linker, which makes non-kernel functions local so the whole-program step can promote their arguments. An earlier guess that this gap was instruction-cache placement was wrong; this was verified in the generated instructions, not inferred from timing alone.

- **Resource logs from `-Rpass-analysis=kernel-resource-usage` completely miss this.** The reported VGPR/SGPR/scratch counts for `noinline` and `noinline_used` are identical (21/39/80) because that pass reports the *kernel's* (caller's) own register footprint around the call sequence, not what the callee does with the arguments once inside it. The roughly 10x latency difference only shows up by disassembling the final linked binary and actually running it; static per-kernel resource counts are not a substitute for either.
