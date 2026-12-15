---
title: 'AMD GPU Intrinsics and Assembly Reference'
date: 2026-04-28
permalink: /posts/AMDGPU-Intrinsics/
tags:
  - Programming
  - ROCm
  - Assembly
  - LLVM
  - GPU
---

This is a compiled guide to AMD GPU assembly instructions and their corresponding C++ intrinsics, focused on memory operations, cache management, and synchronization. It covers the cache control flags (`sc0`, `sc1`, `nt`), how they are described for loads and stores in the public ISA documents, and the use of fences and waits to ensure memory ordering and visibility across threads and agents.

The assembly was originally generated with [Godbolt compiler explorer](https://godbolt.org/) using `--offload-arch=gfx950 -S -O3` (MI355X / gfx950) unless noted otherwise. I re-checked the listings with the `hipcc` from ROCm 7.14.0 (compile only, `--offload-arch=gfx950 -S -O3 --cuda-device-only`), and the assembler syntax with the `llvm-mc` from the same release. Where the post describes what a cache flag does, it only repeats what the CDNA3/CDNA4 ISA documents say (cited in the [References](#references)); I deliberately do not make claims about the hardware that those documents do not make.

## Disclaimer

I wrote this doc for internal use, mainly for my own reference. However, I refined it a bit for clarity, and removed any non-public references and examples. Everything here is publicly available from ROCm and AMD websites.

---

## Table of Contents

- [Disclaimer](#disclaimer)
- [Table of Contents](#table-of-contents)
- [Key Cache Flags {#key-cache-flags}](#key-cache-flags-key-cache-flags)
- [Cache Management Instructions {#cache-management-instructions}](#cache-management-instructions-cache-management-instructions)
  - [`buffer_wbl2`: Write Back L2 {#buffer-wbl2}](#buffer_wbl2-write-back-l2-buffer-wbl2)
  - [`buffer_inv`: Invalidate Caches {#buffer-inv}](#buffer_inv-invalidate-caches-buffer-inv)
  - [Coherency Sequence {#coherency-sequence}](#coherency-sequence-coherency-sequence)
- [Wait Instructions {#wait-instructions}](#wait-instructions-wait-instructions)
- [Fence Instructions {#fence-instructions}](#fence-instructions-fence-instructions)
- [Memory Load Instructions {#memory-load-instructions}](#memory-load-instructions-memory-load-instructions)
  - [Global loads {#global-loads}](#global-loads-global-loads)
  - [Buffer loads {#buffer-loads}](#buffer-loads-buffer-loads)
    - [Buffer Descriptor (V#) Layout {#buffer-descriptor-layout}](#buffer-descriptor-v-layout-buffer-descriptor-layout)
- [Memory Store Instructions {#memory-store-instructions}](#memory-store-instructions-memory-store-instructions)
  - [Global stores {#global-stores}](#global-stores-global-stores)
  - [Buffer stores {#buffer-stores}](#buffer-stores-buffer-stores)
- [Atomic Operations {#atomic-operations}](#atomic-operations-atomic-operations)
  - [Global atomics {#global-atomics}](#global-atomics-global-atomics)
  - [LDS atomics {#lds-atomics}](#lds-atomics-lds-atomics)
- [Timing {#timing}](#timing-timing)
  - [`wall_clock64`: constant-rate clock {#wall-clock64}](#wall_clock64-constant-rate-clock-wall-clock64)
  - [`s_memtime`: core clock counter {#s-memtime}](#s_memtime-core-clock-counter-s-memtime)
- [Workgroup / Wave Synchronization {#workgroup-wave-synchronization}](#workgroup--wave-synchronization-workgroup-wave-synchronization)
  - [LDS (Local Data Share) operations {#lds-operations}](#lds-local-data-share-operations-lds-operations)
- [Cross-Lane Operations {#cross-lane-operations}](#cross-lane-operations-cross-lane-operations)
  - [Wavefront reductions {#wavefront-reductions}](#wavefront-reductions-wavefront-reductions)
  - [Active lane mask {#active-lane-mask}](#active-lane-mask-active-lane-mask)
- [Scalar Memory {#scalar-memory}](#scalar-memory-scalar-memory)
- [LLVM Builtin Intrinsics {#llvm-builtin-intrinsics}](#llvm-builtin-intrinsics-llvm-builtin-intrinsics)
  - [Fence and Barrier Builtins {#fence-and-barrier-builtins}](#fence-and-barrier-builtins-fence-and-barrier-builtins)
  - [Buffer Memory Builtins {#buffer-memory-builtins}](#buffer-memory-builtins-buffer-memory-builtins)
    - [Raw buffer loads](#raw-buffer-loads)
    - [Raw buffer stores](#raw-buffer-stores)
    - [Buffer atomics](#buffer-atomics)
    - [Cache policy encoding](#cache-policy-encoding)
  - [Calling LLVM Intrinsics via Asm Alias {#asm-alias}](#calling-llvm-intrinsics-via-asm-alias-asm-alias)
  - [Timing Builtins {#timing-builtins}](#timing-builtins-timing-builtins)
  - [Hardware Register Builtins {#hardware-register-builtins}](#hardware-register-builtins-hardware-register-builtins)
- [References {#references}](#references-references)

---

## Key Cache Flags {#key-cache-flags}

On gfx942 (MI300 / CDNA3) and gfx950 (MI355 / CDNA4), vector memory instructions (Flat, Global, Scratch and Buffer) carry three bits that control scope and cacheability: `sc1`, `sc0` and `nt`. According to the CDNA3/CDNA4 ISA, `SC[1:0]` is the "System Cache level" (0 = wave, 1 = group, 2 = device, 3 = system, with `sc1` being the high bit), and `NT` is the non-temporal bit (0 = expect temporal reuse, 1 = do not expect temporal reuse). For atomics the bits mean something else (see [Global atomics](#global-atomics)), and for cache management instructions (`buffer_wbl2`, `buffer_inv`) they select what is written back or invalidated.

| Flag  | Meaning for loads and stores (CDNA3/CDNA4 ISA)                                                                                                                                                                                 |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `sc0` | Low bit of the scope. `sc0` alone selects group scope. Combined with `sc1` it selects system scope.                                                                                                                            |
| `sc1` | High bit of the scope. `sc1` alone selects device scope, `sc1 sc0` selects system scope.                                                                                                                                       |
| `nt`  | Non-temporal hint. In the ISA tables it changes the policy columns: CU cache to "Miss Evict", L2 from "LRU" to "Stream" (when the L2 is not bypassed), and the last-level cache to "Evict". It can be combined with any scope. |

The older `glc` / `slc` spellings (pre-gfx940) are not accepted by the gfx950 assembler (I checked with `llvm-mc -mcpu=gfx950`). In LLVM's buffer intrinsics the old bit positions are still used for the auxiliary argument: the comment in `IntrinsicsAMDGPU.td` lists "bit 0 = glc, bit 1 = slc, ... bit 4 = scc (gfx90a)" and, for gfx942, "bit 0 = sc0, bit 1 = nt, bit 4 = sc1". Note the `nt` and `sc1` positions: `slc` corresponds to `nt` and not to `sc1`.

**Scope summary (CDNA3/CDNA4, from the ISA Load/Store Controls tables):**

| Scope  | `sc1` | `sc0` | CU cache, loads                                   | CU cache, stores | L2 cache                                             |
| ------ | :---: | :---: | ------------------------------------------------- | ---------------- | ---------------------------------------------------- |
| Wave   |   0   |   0   | Hit LRU                                           | Miss LRU         | Hit LRU                                              |
| Group  |   0   |   1   | Hit LRU (Miss LRU in TG_SPLIT mode, for `nt` = 0) | Miss LRU         | Hit LRU                                              |
| Device |   1   |   0   | Miss Evict                                        | Miss Evict       | 1 L2: Hit LRU; more than 1 L2: Coherent Cache Bypass |
| System |   1   |   1   | Miss Evict                                        | Miss Evict       | Coherent Cache Bypass                                |

The columns above are for `nt` = 0. The precise per-instruction behavior, including the effect of `nt` and the last-level cache column, is in the load/store control tables in the Memory sections below. The ISA does not elaborate on what "Coherent Cache Bypass" does beyond the name, so I use the ISA's wording as is.

**RDNA note.** RDNA3 (gfx11) has `glc`, `slc` and `dlc` bits. Per the RDNA3 ISA, GLC controls the graphics first-level cache, SLC controls the L2, and DLC controls the memory-attached last-level cache (MALL) if present (ignored otherwise). The RDNA4 ISA no longer has these bits: it replaces them with a SCOPE field (CU, SE, DEV, SYS) and a temporal-hint field. `dlc` is not accepted by the gfx950 assembler.

---

## Cache Management Instructions {#cache-management-instructions}

These instructions explicitly write back or invalidate portions of the cache hierarchy without performing a data load or store.

### `buffer_wbl2`: Write Back L2 {#buffer-wbl2}

Writes back dirty data from the L2. According to the ISA, `sc1` is the primary trigger: with `sc1` = 0 the instruction is a NOP regardless of `sc0`. `sc0` determines whether the write-back also happens when the agent has a single L2.

| `sc1` | `sc0` | L2 Cache Behavior (ISA Table "BUFFER_WBL2")                  |
| :---: | :---: | ------------------------------------------------------------ |
|   0   |  any  | **NOP**                                                      |
|   1   |   0   | 1 L2 cache: NOP; more than 1 L2 cache: write back dirty data |
|   1   |   1   | Write back dirty data                                        |

```text
buffer_wbl2              ; NOP (sc1=0)
buffer_wbl2 sc1          ; Write back dirty L2 data only when there are multiple L2 caches (the agent-scope fence uses this)
buffer_wbl2 sc0 sc1      ; Write back dirty L2 data (the system-scope fence uses this)
```

The LLVM AMDGPUUsage memory model for GFX942 says the same thing in terms of the memory model: "To ensure coherence of local memory writes of CUs in different agents a `buffer_wbl2 sc1` is required." (it also notes that gfx942 can be configured as several smaller agents, each with a single L2, or fewer larger agents with groups of CUs sharing separate L2 caches, which is where the "1 L2 / more than 1 L2" distinction comes from).

### `buffer_inv`: Invalidate Caches {#buffer-inv}

Invalidates cache lines so subsequent loads do not see stale cached values.

| `sc1` | `sc0` | CU Cache Behavior                    | L2 Cache Behavior                                                             |
| :---: | :---: | ------------------------------------ | ----------------------------------------------------------------------------- |
|   0   |   0   | **NOP**                              | **NOP**                                                                       |
|   0   |   1   | Invalidate if **TG Split**; else NOP | NOP                                                                           |
|   1   |   0   | Invalidate                           | 1 L2 cache: NOP; more than 1 L2 cache: invalidate non-coherently cached lines |
|   1   |   1   | Invalidate                           | Invalidate non-coherently cached lines                                        |

```text
buffer_inv               ; no cache effect (sc0=0, sc1=0)
buffer_inv sc0           ; CU cache invalidate only in TG-Split mode; L2 unaffected
buffer_inv sc1           ; CU cache invalidate + L2 invalidate when there are multiple L2 caches
buffer_inv sc0 sc1       ; CU cache invalidate + L2 invalidate of non-coherently cached lines (always)
```

**TG-Split** is the execution mode in which the wavefronts of one workgroup can be spread over different CUs. In that mode `buffer_inv sc0` is what makes a workgroup's loads see data written by other CUs of the same workgroup; AMDGPUUsage calls it out explicitly ("in tgsplit execution mode ... a `buffer_inv sc0` is required which will invalidate the L1 cache"). AMDGPUUsage also notes that a `buffer_inv` with neither `sc0` nor `sc1` "is functionally s_nop with the side effect of incrementing vmcnt".

### Coherency Sequence {#coherency-sequence}

The sequence emitted for a system-scope sequentially-consistent fence is:

```text
buffer_wbl2 sc0 sc1   ; write back dirty L2 data
s_waitcnt vmcnt(0)    ; wait for outstanding vector memory operations (for writes: data has reached the L2)
buffer_inv  sc0 sc1   ; invalidate the CU cache and non-coherently cached L2 lines, so later loads do not see stale data
```

This is exactly what `__threadfence_system()` emits (see the Fence Instructions table). Both cache instructions use `sc0 sc1`, which according to the two tables above makes them take effect regardless of the L2 count or TG-Split mode.

---

## Wait Instructions {#wait-instructions}

Wait instructions stall the wavefront until a counter drops to or below a threshold, ensuring in-flight memory operations have completed before proceeding.

| Instruction                               | Counter      | What it waits for (CDNA4 ISA, section 4.4)                                                                                               |
| ----------------------------------------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `s_waitcnt vmcnt(0)`                      | VM_CNT       | Vector memory (MUBUF, MTBUF, FLAT format) operations. Reads are done when data is back in the VGPRs, writes when data has reached the L2 |
| `s_waitcnt lgkmcnt(0)`                    | LGKM_CNT     | LDS, scalar (constant) memory and message operations. FLAT instructions also increment it                                                |
| `s_waitcnt expcnt(0)`                     | EXP_CNT      | Export count. Documented as unused in CDNA4                                                                                              |
| `s_waitcnt vmcnt(0) lgkmcnt(0) expcnt(0)` | all          | Full drain of all in-flight operations                                                                                                   |
| `s_waitcnt_vscnt null, 0`                 | VScnt (RDNA) | Vector store count, separated from the load count on RDNA3 (gfx10/gfx11). Not available on gfx950; the RDNA4 equivalent is `STOREcnt`    |

`vmcnt(N)` waits until the count is at most N, so `vmcnt(0)` means "wait for all". The ISA also notes that instructions of different types can complete out of order, and that scalar memory reads can return out of order, so `lgkmcnt(0)` is the only sensible value to use after scalar loads.

---

## Fence Instructions {#fence-instructions}

The compiler lowers a fence to a combination of `buffer_wbl2`, `buffer_inv` and `s_waitcnt`. The scope argument controls which cache levels are included. This is the memory model that is documented in the "Memory Model GFX942" and "Memory Model Code Sequences GFX942" sections of LLVM's AMDGPUUsage; the listings below come from compiling with `--offload-arch=gfx950 -S -O3`.

Each fence was placed between two global stores so the waits are visible in the output. Rows 3, 6, 9 and 14 (workgroup scope) emit no cache instruction in the default (non-TG-Split) mode; the compiler only inserts the `s_waitcnt` that is needed for operations that are still outstanding (for example `lgkmcnt(0)` for pending LDS operations). AMDGPUUsage lists `s_waitcnt lgkmcnt(0)` for the non-TG-Split case and `s_waitcnt vmcnt(0)` for the TG-Split case, plus `buffer_inv sc0` for acquire-type fences in TG-Split mode (I could reproduce the latter with `-mtgsplit`).

| #   | C++                                                      | Assembly                                                                  |
| --- | -------------------------------------------------------- | ------------------------------------------------------------------------- |
| 1   | `__builtin_amdgcn_fence(__ATOMIC_SEQ_CST, "");`          | `buffer_wbl2 sc0 sc1` <br> `s_waitcnt vmcnt(0)` <br> `buffer_inv sc0 sc1` |
| 2   | `__builtin_amdgcn_fence(__ATOMIC_SEQ_CST, "agent");`     | `buffer_wbl2 sc1` <br> `s_waitcnt vmcnt(0)` <br> `buffer_inv sc1`         |
| 3   | `__builtin_amdgcn_fence(__ATOMIC_SEQ_CST, "workgroup");` | no cache instruction (see above)                                          |
| 4   | `__builtin_amdgcn_fence(__ATOMIC_ACQUIRE, "");`          | `s_waitcnt vmcnt(0)` <br> `buffer_inv sc0 sc1`                            |
| 5   | `__builtin_amdgcn_fence(__ATOMIC_ACQUIRE, "agent");`     | `s_waitcnt vmcnt(0)` <br> `buffer_inv sc1`                                |
| 6   | `__builtin_amdgcn_fence(__ATOMIC_ACQUIRE, "workgroup");` | no cache instruction (see above)                                          |
| 7   | `__builtin_amdgcn_fence(__ATOMIC_RELEASE, "");`          | `buffer_wbl2 sc0 sc1` <br> `s_waitcnt vmcnt(0)`                           |
| 8   | `__builtin_amdgcn_fence(__ATOMIC_RELEASE, "agent");`     | `buffer_wbl2 sc1` <br> `s_waitcnt vmcnt(0)`                               |
| 9   | `__builtin_amdgcn_fence(__ATOMIC_RELEASE, "workgroup");` | no cache instruction (see above)                                          |
| 10  | `__builtin_amdgcn_fence(__ATOMIC_ACQ_REL, "");`          | `buffer_wbl2 sc0 sc1` <br> `s_waitcnt vmcnt(0)` <br> `buffer_inv sc0 sc1` |
| 11  | `__builtin_amdgcn_fence(__ATOMIC_ACQ_REL, "agent");`     | `buffer_wbl2 sc1` <br> `s_waitcnt vmcnt(0)` <br> `buffer_inv sc1`         |
| 12  | `__threadfence_system();`                                | `buffer_wbl2 sc0 sc1` <br> `s_waitcnt vmcnt(0)` <br> `buffer_inv sc0 sc1` |
| 13  | `__threadfence();`                                       | `buffer_wbl2 sc1` <br> `s_waitcnt vmcnt(0)` <br> `buffer_inv sc1`         |
| 14  | `__threadfence_block();`                                 | no cache instruction (same as row 3)                                      |

In the ROCm 7.14.0 HIP headers, `__threadfence()` is `__builtin_amdgcn_fence(__ATOMIC_SEQ_CST, "agent")`, `__threadfence_block()` is the same with `"workgroup"` and `__threadfence_system()` is the same with `""`.

**Scope mapping:**

| Scope string  | Meaning                                              |
| ------------- | ---------------------------------------------------- |
| `""` (empty)  | System: CPU and all GPUs (the default, no syncscope) |
| `"agent"`     | Current GPU device only                              |
| `"workgroup"` | Current workgroup                                    |
| `"wavefront"` | Current wavefront (64 lanes on CDNA) only            |

---

## Memory Load Instructions {#memory-load-instructions}

### Global loads {#global-loads}

Used for global address space pointers (for example a raw `void*` that points to device memory).

| Instruction           | Width           | C++ equivalent    |
| --------------------- | --------------- | ----------------- |
| `global_load_ubyte`   | 8-bit unsigned  | `*(uint8_t*)ptr`  |
| `global_load_sbyte`   | 8-bit signed    | `*(int8_t*)ptr`   |
| `global_load_ushort`  | 16-bit unsigned | `*(uint16_t*)ptr` |
| `global_load_dword`   | 32-bit          | `*(uint32_t*)ptr` |
| `global_load_dwordx2` | 64-bit          | `*(uint64_t*)ptr` |
| `global_load_dwordx3` | 96-bit          | 3 × `uint32_t`    |
| `global_load_dwordx4` | 128-bit         | `*(uint4*)ptr`    |

**Load cache control (from the ISA, Table "Load Controls" in CDNA3 and CDNA4):**

The combination of `sc1`, `sc0`, and `nt` selects the scope and the cache policy for every load instruction. The policy names are the ISA's: "Hit LRU" (hit in the cache with normal LRU priority), "Miss Evict", "Hit Stream", "Hit Evict", and "Coherent Cache Bypass". The CDNA3 and CDNA4 ISA tables are identical.

| Scope  | `sc1` | `sc0` | `nt`  | CU / L1 Cache | L2 Cache                                           | Last-Level Cache |
| ------ | :---: | :---: | :---: | ------------- | -------------------------------------------------- | ---------------- |
| Wave   |   0   |   0   |   0   | Hit LRU       | Hit LRU                                            | Hit LRU          |
| Wave   |   0   |   0   |   1   | Miss Evict    | Hit Stream                                         | Hit Evict        |
| Group  |   0   |   1   |   0   | Hit LRU       | Hit LRU                                            | Hit Evict        |
| Group  |   0   |   1   |   1   | Miss Evict    | Hit Stream                                         | Hit Evict        |
| Device |   1   |   0   |   0   | Miss Evict    | (1 L2): Hit LRU; (>1 L2): Coherent Cache Bypass    | Hit LRU          |
| Device |   1   |   0   |   1   | Miss Evict    | (1 L2): Hit Stream; (>1 L2): Coherent Cache Bypass | Hit Evict        |
| System |   1   |   1   |   0   | Miss Evict    | Coherent Cache Bypass                              | Hit LRU          |
| System |   1   |   1   |   1   | Miss Evict    | Coherent Cache Bypass                              | Hit Evict        |

The ISA adds one note: if TG_SPLIT mode is active, the `sc1`=0, `sc0`=1, `nt`=0 case becomes "Miss LRU, Hit LRU, Hit LRU".

Observations that follow directly from the table:

- **`sc1` alone (Device scope)** gives a CU-cache "Miss Evict" and, in the L2 column, "Coherent Cache Bypass" only when there is more than one L2; with a single L2 the L2 policy is the normal one.
- **`sc1 sc0` (System scope)** has "Coherent Cache Bypass" in the L2 column regardless of the L2 count.
- **`nt`** changes the policy columns (LRU to Stream/Evict) without changing the scope.
- **`nt` alone** (Wave + NT) already makes the CU cache column "Miss Evict", even with no explicit scope flag.

### Buffer loads {#buffer-loads}

Buffer instructions use a buffer descriptor (4 SGPRs, the "buffer resource", also called **V#**) for bounds-checked, strided, or structured access.

```text
buffer_load_dword   v0, v1, s[0:3], s4  offen
buffer_load_dwordx4 v[0:3], v4, s[0:3], s4  offen
```

#### Buffer Descriptor (V#) Layout {#buffer-descriptor-layout}

A V# is a 128-bit (4 × DWORD) value held in four consecutive SGPRs, for example `s[0:3]`. Its field layout for CDNA4 (MI355), from the "Buffer Resource Descriptor" table of the CDNA4 ISA, is:

```text
| Bits    | Size | Name           | Description                                                                                                                                                |
| ------- | ---- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 47:0    | 48   | Base address   | Byte address.                                                                                                                                              |
| 61:48   | 14   | Stride         | Bytes 0 to 16383                                                                                                                                           |
| 62      | 1    | Cache swizzle  | Buffer access. Optionally, swizzle texture cache TC L1 cache banks.                                                                                        |
| 63      | 1    | Swizzle enable | Swizzle AOS according to stride, index_stride, and element_size, else linear (stride * index + offset).                                                    |
| 95:64   | 32   | Num_records    | In units of stride or bytes.                                                                                                                               |
| 98:96   | 3    | Dst_sel_x      | Destination channel select: 0=0, 1=1, 4=R, 5=G, 6=B, 7=A                                                                                                   |
| 101:99  | 3    | Dst_sel_y      |                                                                                                                                                            |
| 104:102 | 3    | Dst_sel_z      |                                                                                                                                                            |
| 107:105 | 3    | Dst_sel_w      |                                                                                                                                                            |
| 110:108 | 3    | Num format     | Numeric data type (float, int, ...). See instruction encoding for values.                                                                                  |
| 114:111 | 4    | Data format    | Number of fields and size of each field. See instruction encoding for values. For MUBUF instructions with ADD_TID_EN = 1. This field holds Stride [17:14]. |
| 115     | 1    | User VM Enable | Resource is mapped via tiled pool / heap.                                                                                                                  |
| 116     | 1    | User VM mode   | Unmapped behavior: 0: null (return 0 / drop write); 1:invalid (results in error)                                                                           |
| 118:117 | 2    | Index stride   | 8, 16, 32, or 64. Used for swizzled buffer addressing.                                                                                                     |
| 119     | 1    | Add tid enable | Add thread ID to the index for to calculate the address.                                                                                                   |
| 122:120 | 3    | RSVD           | Reserved. Must be set to zero.                                                                                                                             |
| 123     | 1    | NV             | Non-volatile (0=volatile)                                                                                                                                  |
| 125:124 | 2    | RSVD           | Reserved. Must be set to zero.                                                                                                                             |
| 127:126 | 2    | Type           | Value == 0 for buffer. Overlaps upper two bits of four-bit TYPE field in 128-bit T# resource.                                                              |
```

**Key rules (from the ISA's buffer addressing and range-checking sections):**

- Raw buffer (no index, no swizzle): the access is out of range if `inst_offset + (offen ? vgpr_offset : 0) >= NUM_RECORDS`, so `NUM_RECORDS` acts as the size in bytes.
- Structured buffer (`STRIDE != 0` and `idxen`): the access is out of range if `index >= NUM_RECORDS`, and the unswizzled address is `BASE + sgpr_offset + STRIDE * index + offset`.
- When an address is out of range, reads return zero and writes and atomics are dropped. Dword-x2/x3/x4 accesses are range-checked per component.
- For plain `buffer_load_<type>` / `buffer_store_<type>` / `buffer_atomic_*` instructions, the data format comes from the opcode, and `dst_sel` is the identity (Table "Buffer Instructions" in the ISA). The `FORMAT` and `DST_SEL` fields of the V# only matter for the `*_format_*` instructions, so for raw dword access the third dword just has to be a sane value.

**Building a V# in HIP/C++.** The Clang builtin for this is `__builtin_amdgcn_make_buffer_rsrc(base, stride, num_records, flags)`, which returns a `__amdgpu_buffer_rsrc_t`. `flags` is the fourth dword of the descriptor. The Composable Kernel headers shipped with ROCm use `0x00020000` for gfx9 (`CK_BUFFER_RESOURCE_3RD_DWORD` in `ck/ck.hpp`):

```cpp
typedef unsigned uint4_t __attribute__((ext_vector_type(4)));

__global__ void copy16(uint4_t* out, void* src, int n_bytes) {
    // Raw byte buffer: stride = 0, num_records = size in bytes
    __amdgpu_buffer_rsrc_t rsrc = __builtin_amdgcn_make_buffer_rsrc(src, 0, n_bytes, 0x00020000);
    int off = (blockIdx.x * blockDim.x + threadIdx.x) * 16;
    uint4_t v = __builtin_amdgcn_raw_buffer_load_b128(rsrc, off, 0, 0);   // buffer_load_dwordx4 ... offen
    out[blockIdx.x * blockDim.x + threadIdx.x] = v;
}
```

**Instruction modifiers:**

| Modifier      | Meaning                                                                                                    |
| ------------- | ---------------------------------------------------------------------------------------------------------- |
| `offen`       | Add VGPR as byte offset to base                                                                            |
| `idxen`       | Use VGPR as element index (multiplied by STRIDE)                                                           |
| `offen idxen` | VGPR pair: v[idx, off], index plus byte offset                                                             |
| `offset:N`    | Add constant immediate byte offset (the instruction has a 12-bit offset field)                             |
| `sc0`         | Low scope bit, see the load/store control tables                                                           |
| `sc1`         | High scope bit, see the load/store control tables                                                          |
| `nt`          | Non-temporal hint                                                                                          |
| `lds`         | Write the load result directly to LDS instead of VGPRs (e.g. `buffer_load_dword v0, s[0:3], s4 offen lds`) |

---

## Memory Store Instructions {#memory-store-instructions}

### Global stores {#global-stores}

| Instruction            | Width                      |
| ---------------------- | -------------------------- |
| `global_store_byte`    | 8-bit                      |
| `global_store_short`   | 16-bit                     |
| `global_store_dword`   | 32-bit                     |
| `global_store_dwordx2` | 64-bit                     |
| `global_store_dwordx3` | 96-bit                     |
| `global_store_dwordx4` | 128-bit (the widest store) |

**Store cache control (from the ISA, Table "Store Controls" in CDNA3 and CDNA4):**

Same encoding as for loads; the CU cache column is different (stores never "Hit" in the CU cache in this table).

| Scope  | `sc1` | `sc0` | `nt`  | CU / L1 Cache | L2 Cache                                           | Last-Level Cache |
| ------ | :---: | :---: | :---: | ------------- | -------------------------------------------------- | ---------------- |
| Wave   |   0   |   0   |   0   | Miss LRU      | Hit LRU                                            | Hit LRU          |
| Wave   |   0   |   0   |   1   | Miss Evict    | Hit Stream                                         | Hit Evict        |
| Group  |   0   |   1   |   0   | Miss LRU      | Hit LRU                                            | Hit LRU          |
| Group  |   0   |   1   |   1   | Miss Evict    | Hit Stream                                         | Hit Evict        |
| Device |   1   |   0   |   0   | Miss Evict    | (1 L2): Hit LRU; (>1 L2): Coherent Cache Bypass    | Hit LRU          |
| Device |   1   |   0   |   1   | Miss Evict    | (1 L2): Hit Stream; (>1 L2): Coherent Cache Bypass | Hit Evict        |
| System |   1   |   1   |   0   | Miss Evict    | Coherent Cache Bypass                              | Hit LRU          |
| System |   1   |   1   |   1   | Miss Evict    | Coherent Cache Bypass                              | Hit Evict        |

```text
global_store_dwordx4 v[0:3], v4, s[0:1]              ; Wave scope: CU Miss LRU, L2 Hit LRU
global_store_dwordx4 v[0:3], v4, s[0:1]  sc0         ; Group scope: same policies as Wave in the table
global_store_dwordx4 v[0:3], v4, s[0:1]  sc1         ; Device scope: CU Miss Evict; L2 Coherent Cache Bypass if more than one L2
global_store_dwordx4 v[0:3], v4, s[0:1]  sc0 sc1     ; System scope: L2 Coherent Cache Bypass
global_store_dwordx4 v[0:3], v4, s[0:1]  nt          ; Wave + non-temporal: CU Miss Evict, L2 Hit Stream
```

The scope bits are a trade-off between how far a store has to propagate and how much of the cache hierarchy it uses. Whether you should use a scoped store or a plain store followed by a release fence (`buffer_wbl2 sc0 sc1` at the end of a batch of stores, as the fence sequences above do) is workload dependent; I do not make a general performance claim here, so measure on your own kernel.

### Buffer stores {#buffer-stores}

Analogous to buffer loads; use a descriptor for bounds checking and structured access. The same modifiers (`offen`, `idxen`, `sc0`, `sc1`, `nt`) apply.

```text
buffer_store_dword   v0,    v1, s[0:3], s4  offen          ; 32-bit store
buffer_store_dwordx4 v[0:3], v4, s[0:3], s4  offen          ; 128-bit store
buffer_store_dwordx4 v[0:3], v4, s[0:3], s4  offen sc0      ; Group scope
buffer_store_dwordx4 v[0:3], v4, s[0:3], s4  offen sc0 sc1  ; System scope
```

**`buffer_store` vs `global_store`:** `buffer_store` uses the V# descriptor for hardware range checking and structured (strided) addressing. `global_store` uses a flat 64-bit virtual address directly. For raw pointer arithmetic, `global_store` is simpler; for structured data or when range checking matters, `buffer_store` is the one to use.

---

## Atomic Operations {#atomic-operations}

Atomic operations read-modify-write a memory location in one indivisible step. For vector memory atomics the cache-control bits have a different meaning than for loads and stores. From the ISA: `sc0` indicates whether to return the pre-op memory value (0 = no return, 1 = return pre-op value), `sc1` selects device scope (0) or system scope (1), and `nt` selects the last-level cache allocation policy (0 = "allocate", 1 = "no allocate").

### Global atomics {#global-atomics}

When `sc0` is **not** set, no value is returned and the destination register is omitted from the assembler syntax. With `sc0` the old value is written to a destination register that comes first. In the form with an SGPR base (`s[n:n+1]`) the VGPR address operand is a 32-bit byte offset from that base. The listing below is what the compiler emitted for `__hip_atomic_fetch_add` / `__hip_atomic_compare_exchange_strong` / `__hip_atomic_exchange` at agent or system scope (relaxed ordering):

```text
; No-return forms (agent scope: neither sc0 nor sc1)
global_atomic_add     v4, v2, s[4:5]                           ; 32-bit add (v4 = offset, v2 = data)
global_atomic_add_x2  v5, v[0:1], s[6:7]                       ; 64-bit add
global_atomic_cmpswap v4, v[2:3], s[4:5] offset:400            ; 32-bit CAS, data = {new, compare}

; sc0: return the old value; the destination register comes first
global_atomic_add     v2, v4, v2, s[8:9] sc0                   ; v2 <- old value

; sc1: system scope
global_atomic_swap    v4, v0, s[4:5] offset:800 sc1            ; 32-bit exchange, system scope, no return
global_atomic_add_x2  v[0:1], v5, v[0:1], s[6:7] offset:512 sc0 sc1   ; system scope, return old value
```

The older `glc` spelling for "return the old value" is not accepted by the gfx950 assembler; use `sc0`.

### LDS atomics {#lds-atomics}

```text
ds_add_u32  v1, v2                                    ; 32-bit LDS add
ds_cmpst_b32 v3, v3, v2                               ; 32-bit LDS compare-and-store
```

(Emitted for `atomicAdd` / `atomicCAS` on a `__shared__` variable.)

---

## Timing {#timing}

### `wall_clock64`: constant-rate clock {#wall-clock64}

`wall_clock64()` returns a 64-bit counter that ticks at a constant frequency, readable through the device attribute `hipDeviceAttributeWallClockRate` (in kHz, "Constant frequency of wall clock in kilohertz" in `hip_runtime_api.h`). In the ROCm 7.14.0 headers it is implemented with `__builtin_readsteadycounter()`.

```cpp
// C++ / HIP
long long t = wall_clock64();

// Conversion of a cycle difference to microseconds
double us = static_cast<double>(cycles) * 1000.0 / static_cast<double>(freq_khz);
```

Assembly emitted (`s_memrealtime`):

```text
s_memrealtime s[2:3]    ; read the 64-bit real-time counter into two SGPRs
s_waitcnt lgkmcnt(0)    ; wait for the result
```

The CDNA4 ISA describes `S_MEMREALTIME` as reading a 64-bit "real time-counter" from "a constant 100MHz clock (not affected by power modes or core clock frequency changes)".

### `s_memtime`: core clock counter {#s-memtime}

The CDNA4 ISA describes `S_MEMTIME` as reading "a 64-bit clock counter". In the ROCm 7.14.0 headers `clock64()` is implemented with `__builtin_readcyclecounter()`, and the HIP header comments describe it as the GPU core cycle count whose frequency can change at runtime. The compiler emits:

```text
s_memtime s[2:3]
s_waitcnt lgkmcnt(0)
```

A wait is needed here too: the ISA states that `S_MEMTIME` counts in `LGKM_CNT` "the same as an `s_load_dwordx2`", so `s_waitcnt lgkmcnt(0)` is required before the result is used (and the compiler does emit it).

---

## Workgroup / Wave Synchronization {#workgroup-wave-synchronization}

| C++                               | Assembly                                                            | Description                                                                                                                                                                                                            |
| --------------------------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `__syncthreads()`                 | `s_barrier`                                                         | Barrier for all wavefronts of a workgroup. In the HIP header it is a workgroup-scope release fence, `s_barrier`, and a workgroup-scope acquire fence. The `s_barrier` instruction itself is only the execution barrier |
| `__builtin_amdgcn_wave_barrier()` | *(no instruction emitted)*                                          | Emits no machine instruction (checked on gfx950). It is a compiler-level barrier: the compiler will not move code across it                                                                                            |
| `__threadfence_block()`           | no cache instruction                                                | Workgroup-scope sequentially-consistent fence; see the Fence Instructions table                                                                                                                                        |
| `__threadfence()`                 | `buffer_wbl2 sc1` + `s_waitcnt vmcnt(0)` + `buffer_inv sc1`         | Agent-scope (device) fence                                                                                                                                                                                             |
| `__threadfence_system()`          | `buffer_wbl2 sc0 sc1` + `s_waitcnt vmcnt(0)` + `buffer_inv sc0 sc1` | System-scope fence (CPU and all GPUs)                                                                                                                                                                                  |

### LDS (Local Data Share) operations {#lds-operations}

```text
ds_write_b32  v0, v1               ; 32-bit store to LDS
ds_write_b128 v0, v[4:7]           ; 128-bit store to LDS (the 128-bit data VGPR tuple must be even-aligned)
ds_read_b32   v0, v1               ; 32-bit load from LDS
ds_read_b128  v[0:3], v4           ; 128-bit load from LDS
ds_swizzle_b32 v0, v1  offset:...  ; swizzle lanes within a wavefront (no LDS memory is read or written)
```

---

## Cross-Lane Operations {#cross-lane-operations}

These move data between the 64 lanes of a wavefront. According to the ISA, `ds_permute_b32`, `ds_bpermute_b32` and `ds_swizzle_b32` use the LDS hardware but do not access LDS memory (and can be used even if no LDS is allocated to the wave).

| Instruction           | C++ intrinsic                    | Description (CDNA4 ISA)                                                                                                                          |
| --------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ds_permute_b32`      | `__builtin_amdgcn_ds_permute`    | Forward permute: each lane sends its data to the lane given by its address operand (address = lane ID × 4)                                       |
| `ds_bpermute_b32`     | `__builtin_amdgcn_ds_bpermute`   | Backward permute: each lane reads the data of the lane given by its address operand (address = lane ID × 4). A disabled source lane returns zero |
| `v_readlane_b32`      | `__builtin_amdgcn_readlane`      | Read the value of the selected lane of a VGPR into an SGPR (ignores the EXEC mask for the read)                                                  |
| `v_writelane_b32`     | (no Clang builtin in 7.14.0)     | Write a scalar value into the selected lane of a VGPR                                                                                            |
| `v_readfirstlane_b32` | `__builtin_amdgcn_readfirstlane` | Read the value of the lowest active lane into an SGPR                                                                                            |

### Wavefront reductions {#wavefront-reductions}

Clang has wave-reduction builtins such as `__builtin_amdgcn_wave_reduce_add_u32(value, strategy)`. The second argument is a compile-time constant that selects the lowering strategy (0: default, 1: iterative, 2: DPP, according to the comment in `IntrinsicsAMDGPU.td`). On gfx950 with ROCm 7.14.0, the `add` reduction was lowered to a sequence of DPP adds (`v_add_u32_dpp ... row_shr:1/2/4/8`, `row_bcast:15/31`) followed by a `v_readlane_b32` of lane 63. A shuffle-based reduction with `__shfl_xor` compiles to `ds_bpermute_b32` instructions instead.

```cpp
uint32_t sum = __builtin_amdgcn_wave_reduce_add_u32(val, 0);   // add-reduction across the wave
```

### Active lane mask {#active-lane-mask}

```text
s_mov_b64 s[0:1], exec          ; copy current exec mask to SGPRs
v_cmp_gt_u32 vcc, v0, v1        ; sets bits in VCC for the lanes where v0 > v1
s_and_b64 exec, exec, vcc       ; keep only those lanes active
```

---

## Scalar Memory {#scalar-memory}

Scalar loads fetch data that is uniform across all lanes (e.g., kernel arguments, constants). They use SGPRs and go through the scalar data cache.

| Instruction       | Width   | Use                        |
| ----------------- | ------- | -------------------------- |
| `s_load_dword`    | 32-bit  | Single uniform value       |
| `s_load_dwordx2`  | 64-bit  | Pointer (two 32-bit SGPRs) |
| `s_load_dwordx4`  | 128-bit | Buffer descriptor          |
| `s_load_dwordx8`  | 256-bit | Pair of buffer descriptors |
| `s_load_dwordx16` | 512-bit | Four buffer descriptors    |

```text
s_load_dwordx2  s[0:1], s[2:3], 0x0    ; load 64-bit pointer from kernel args
s_waitcnt lgkmcnt(0)                    ; wait for scalar memory to complete
```

The scalar cache is a separate cache from the vector L1, and the two are not coherent with each other. AMDGPUUsage explains that this is not a problem for the memory model because "scalar memory operations are only used to access memory that is proven to not change during the execution of the kernel dispatch" (the one exception it mentions is SGPR spilling with scalar writes). In practice: use scalar loads for uniform, read-only data, and use vector global or LDS instructions for data that is written during the kernel.

---

## LLVM Builtin Intrinsics {#llvm-builtin-intrinsics}

Clang exposes AMD GPU operations at two levels below C++/HIP:

- **`__builtin_amdgcn_*`**: Clang compiler builtins, listed in the [Clang AMDGPU builtin reference](https://clang.llvm.org/docs/AMDGPUBuiltinReference.html). Callable directly from C++/HIP device code; the compiler lowers them to the matching machine instruction.
- **`llvm.amdgcn.*`**: LLVM IR intrinsics. Not directly callable from C++, but reachable via the `__asm` symbol-alias trick (see [Calling LLVM Intrinsics via Asm Alias](#asm-alias)).

---

### Fence and Barrier Builtins {#fence-and-barrier-builtins}

```cpp
// Core fence primitive - all __threadfence_* functions reduce to this
void __builtin_amdgcn_fence(unsigned int memory_order, const char* scope, ...);
//   memory_order: __ATOMIC_RELAXED, __ATOMIC_ACQUIRE, __ATOMIC_RELEASE,
//                 __ATOMIC_ACQ_REL, __ATOMIC_SEQ_CST
//   scope:        ""            -> system (CPU + all GPUs)
//                 "agent"       -> current GPU device
//                 "workgroup"   -> current workgroup
//                 "wavefront"   -> current wavefront only

// Workgroup barrier - emits s_barrier. This is the execution barrier only; the
// memory ordering comes from the fences around it (see __syncthreads below).
void __builtin_amdgcn_s_barrier(void);

// Compiler-level barrier - emits NO machine instruction.
void __builtin_amdgcn_wave_barrier(void);
```

**How HIP's high-level functions are built from these primitives** (simplified from `amd_device_functions.h` in ROCm 7.14.0):

```cpp
// Agent-scope fence
__device__ void __threadfence() {
    __builtin_amdgcn_fence(__ATOMIC_SEQ_CST, "agent");
}

// Workgroup-scope fence
__device__ void __threadfence_block() {
    __builtin_amdgcn_fence(__ATOMIC_SEQ_CST, "workgroup");
}

// System-scope fence
__device__ void __threadfence_system() {
    __builtin_amdgcn_fence(__ATOMIC_SEQ_CST, "");
}

// __syncthreads() is __barrier(__CLK_GLOBAL_MEM_FENCE | __CLK_LOCAL_MEM_FENCE),
// which expands to a release fence, s_barrier, and an acquire fence:
__device__ void __syncthreads() {
    __builtin_amdgcn_fence(__ATOMIC_RELEASE, "workgroup");
    __builtin_amdgcn_s_barrier();
    __builtin_amdgcn_fence(__ATOMIC_ACQUIRE, "workgroup");
}
```

The same header also has variants that fence only one address space, selected by the flags passed to `__work_group_barrier` / `__barrier`. For example with `__CLK_GLOBAL_MEM_FENCE` only, the fences are `__builtin_amdgcn_fence(__ATOMIC_RELEASE, "workgroup", "global")` and `__builtin_amdgcn_fence(__ATOMIC_ACQUIRE, "workgroup", "global")` around the `s_barrier`.

---

### Buffer Memory Builtins {#buffer-memory-builtins}

The Clang builtins for buffer access take a `__amdgpu_buffer_rsrc_t` (created with `__builtin_amdgcn_make_buffer_rsrc`, see the V# section) instead of a raw `int4`. They are named after the access width: `__builtin_amdgcn_raw_buffer_load_b8/b16/b32/b64/b96/b128` and `__builtin_amdgcn_raw_buffer_store_b8/b16/b32/b64/b96/b128`. The last argument is the auxiliary (cache policy) value, which has to be a compile-time constant. The Clang reference lists these prototypes without further documentation.

#### Raw buffer loads

```cpp
// Prototypes as listed in the Clang AMDGPU builtin reference
unsigned int __builtin_amdgcn_raw_buffer_load_b32(__amdgpu_buffer_rsrc_t rsrc, int voffset, int soffset, _Constant int aux);   // buffer_load_dword
uint2        __builtin_amdgcn_raw_buffer_load_b64(__amdgpu_buffer_rsrc_t rsrc, int voffset, int soffset, _Constant int aux);   // buffer_load_dwordx2
uint4        __builtin_amdgcn_raw_buffer_load_b128(__amdgpu_buffer_rsrc_t rsrc, int voffset, int soffset, _Constant int aux);  // buffer_load_dwordx4
// (uint2/uint4 stand for the 2-/4-element unsigned int ext_vector types)
```

#### Raw buffer stores

```cpp
void __builtin_amdgcn_raw_buffer_store_b32(unsigned int val, __amdgpu_buffer_rsrc_t rsrc, int voffset, int soffset, _Constant int aux);
void __builtin_amdgcn_raw_buffer_store_b64(uint2 val, __amdgpu_buffer_rsrc_t rsrc, int voffset, int soffset, _Constant int aux);
void __builtin_amdgcn_raw_buffer_store_b128(uint4 val, __amdgpu_buffer_rsrc_t rsrc, int voffset, int soffset, _Constant int aux);  // buffer_store_dwordx4
```

There are no structured (indexed) `struct_buffer_load/store` builtins in this list (only the `struct_ptr_buffer_load_lds` forms); I did not test the `llvm.amdgcn.struct.buffer.*` IR intrinsics.

#### Buffer atomics

```cpp
// Returns the old value (the compiler sets sc0 when the result is used)
int   __builtin_amdgcn_raw_ptr_buffer_atomic_add_i32 (int   val, __amdgpu_buffer_rsrc_t rsrc, int voffset, int soffset, _Constant int aux);
float __builtin_amdgcn_raw_ptr_buffer_atomic_fadd_f32(float val, __amdgpu_buffer_rsrc_t rsrc, int voffset, int soffset, _Constant int aux);
```

On gfx950 these became `buffer_atomic_add ... sc0` and `buffer_atomic_add_f32`. I did not find a buffer compare-and-swap builtin; for a CAS use `__hip_atomic_compare_exchange_strong` on a global pointer (`global_atomic_cmpswap`).

#### Cache policy encoding

The `aux` argument of the buffer builtins is the "auxiliary / cache policy" immediate of the underlying `llvm.amdgcn.raw.buffer.*` intrinsics. For gfx942, `IntrinsicsAMDGPU.td` documents it as "bit 0 = sc0, bit 1 = nt, bit 4 = sc1" (bit 3 is `swz`). I confirmed the mapping by compiling every value for gfx950:

| Value | Flags        | Scope  | Policy columns to look up in the ISA load/store tables |
| :---: | ------------ | ------ | ------------------------------------------------------ |
|  `0`  | -            | Wave   | Wave, `nt` = 0                                         |
|  `1`  | `sc0`        | Group  | Group, `nt` = 0                                        |
|  `2`  | `nt`         | Wave   | Wave, `nt` = 1                                         |
|  `3`  | `sc0 nt`     | Group  | Group, `nt` = 1                                        |
| `16`  | `sc1`        | Device | Device, `nt` = 0                                       |
| `17`  | `sc0 sc1`    | System | System, `nt` = 0                                       |
| `18`  | `sc1 nt`     | Device | Device, `nt` = 1                                       |
| `19`  | `sc0 sc1 nt` | System | System, `nt` = 1                                       |

For example, `__builtin_amdgcn_raw_buffer_store_b128(v, rsrc, off, 0, 17)` compiled to `buffer_store_dwordx4 ... offen sc0 sc1`, and `aux = 1` gave `... offen sc0`.

---

### Calling LLVM Intrinsics via Asm Alias {#asm-alias}

For intrinsic variants that are not exposed as Clang builtins, you can use GCC's `__asm__` symbol-renaming extension to declare a C++ function whose link name is the LLVM intrinsic. This is a trick that relies on compiler internals (and on the older `<4 x i32>` resource form of the buffer intrinsics, which are the ones the builtins above replace), not a documented interface, so treat it as fragile. It worked with the ROCm 7.14.0 compiler for gfx950:

```cpp
typedef int int4_t __attribute__((ext_vector_type(4)));
typedef float float4_t __attribute__((ext_vector_type(4)));

// Declare a device function whose symbol name IS the LLVM intrinsic name.
extern "C" __device__
int4_t __raw_buffer_load_i128(int4_t rsrc, int voffset, int soffset, int cache_policy)
    __asm("llvm.amdgcn.raw.buffer.load.i128");

extern "C" __device__
void __raw_buffer_store_i128(int4_t val, int4_t rsrc, int voffset, int soffset, int cache_policy)
    __asm("llvm.amdgcn.raw.buffer.store.i128");

// Usage: desc is the four-dword V# as an int4
int4_t vec = __raw_buffer_load_i128(desc, byte_offset, 0, 0);
// -> buffer_load_dwordx4 ... offen
__raw_buffer_store_i128(vec, desc, byte_offset, 0, 17);
// -> buffer_store_dwordx4 ... offen sc0 sc1
```

The same trick works for other intrinsics:

```cpp
// s_memrealtime via the intrinsic name (equivalent to __builtin_amdgcn_s_memrealtime)
extern "C" __device__
unsigned long long __wall_clock()
    __asm("llvm.amdgcn.s.memrealtime");

// A non-temporal buffer load through the v4f32 overload
extern "C" __device__
float4_t __buffer_load_nt(int4_t rsrc, int voffset, int soffset, int cache_policy)
    __asm("llvm.amdgcn.raw.buffer.load.v4f32");
// call with cache_policy = 2 (the nt bit) -> buffer_load_dwordx4 ... offen nt
```

---

### Timing Builtins {#timing-builtins}

```cpp
// Constant-rate counter (the ISA: constant 100 MHz clock). This is what wall_clock64() uses.
unsigned long long __builtin_amdgcn_s_memrealtime(void);
// -> s_memrealtime s[2:3]  +  s_waitcnt lgkmcnt(0)

// 64-bit clock counter (s_memtime). HIP's clock64() uses __builtin_readcyclecounter(), which
// also compiles to s_memtime on gfx950.
unsigned long long __builtin_amdgcn_s_memtime(void);
// -> s_memtime s[2:3]  +  s_waitcnt lgkmcnt(0)
```

---

### Hardware Register Builtins {#hardware-register-builtins}

```cpp
// Read a hardware register (or a bit field of it) into a 32-bit value.
unsigned int __builtin_amdgcn_s_getreg(unsigned int simm16);
// -> s_getreg_b32 s_dst, hwreg(...)
```

The argument is the raw `SIMM16` encoding: `{size - 1 [15:11], offset [10:6], hwRegId [5:0]}` (CDNA4 ISA, `S_GETREG_B32`; HIP's `GETREG_IMMED(SZ, OFF, REG)` macro in `amd_device_functions.h` builds the same value with `SZ` already being size - 1). The register IDs on gfx950 from the ISA's "Hardware Register Values" table include: `STATUS` = 2, `HW_ID` = 4, `IB_STS` = 7, `XCC_ID` = 20. There are no symbolic `__AMDGCN_HWREG_*` constants in the ROCm 7.14.0 Clang headers, so use the numeric IDs.

```cpp
#define MY_GETREG(id, offset, size) ((((size) - 1) << 11) | ((offset) << 6) | (id))

unsigned int hw_id = __builtin_amdgcn_s_getreg(MY_GETREG(4, 0, 32));   // s_getreg_b32 ..., hwreg(HW_REG_HW_ID)
unsigned int xcc   = __builtin_amdgcn_s_getreg(MY_GETREG(20, 0, 4));   // s_getreg_b32 ..., hwreg(HW_REG_XCC_ID, 0, 4)
```

The `HW_ID` fields for CDNA (CDNA4 ISA, Table "Hardware ID (HW_ID)"):

```cpp
unsigned int wave_slot = hw_id & 0xF;          // WAVE_ID  [3:0]   wave buffer slot number
unsigned int simd_id   = (hw_id >>  4) & 0x3;  // SIMD_ID  [5:4]   SIMD within the CU
unsigned int cu_id     = (hw_id >>  8) & 0xF;  // CU_ID    [11:8]  compute unit
unsigned int se_id     = (hw_id >> 13) & 0x7;  // SE_ID    [15:13] shader engine
```

The ISA marks `HW_ID` as "Debug only" and warns that "it is not safe to rely on these values as they may change over the lifetime of a wave", so do not use it for anything other than diagnostics. For `STATUS`, the ISA lists flags such as `EXECZ` and `VCCZ`; `IB_STS` is documented as `{lgkm_cnt, exp_cnt, vm_cnt}`.

---

## References {#references}

- [AMD Instinct CDNA4 Instruction Set Architecture](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/instruction-set-architectures/amd-instinct-cdna4-instruction-set-architecture.pdf) - MI350 series, MI355 (gfx950). Section 9.1.10 "Memory Scope and Temporal Control" has the load/store control tables and the `BUFFER_WBL2` / `BUFFER_INV` tables used in this post; section 9.1.8 has the buffer resource descriptor; section 3.12 the hardware ID registers.
- [AMD Instinct MI300 CDNA3 Instruction Set Architecture](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/instruction-set-architectures/amd-instinct-mi300-cdna3-instruction-set-architecture.pdf) - MI300 series (gfx942). The cache control tables are identical to the CDNA4 ones.
- [AMD RDNA3 Instruction Set Architecture](https://gpuopen.com/download/rdna3-shader-instruction-set-architecture-feb-2023.pdf) - section 4.1.1 describes the `glc` / `slc` / `dlc` bits (GL0/L2/MALL).
- [AMD RDNA4 Instruction Set Architecture](https://gpuopen.com/download/rdna4-instruction-set-architecture.pdf) - section 4.1.1 describes the SCOPE and temporal-hint fields that replace them.
- [LLVM User Guide for AMDGPU Backend](https://llvm.org/docs/AMDGPUUsage.html) - the "Memory Model GFX942" and "Memory Model Code Sequences GFX942" sections document the fence code sequences, `buffer_wbl2` / `buffer_inv` usage and the TG-Split mode. Also see the [AMDGPU instruction syntax](https://llvm.org/docs/AMDGPUInstructionSyntax.html) and [modifier syntax](https://llvm.org/docs/AMDGPUModifierSyntax.html) pages.
- [Clang AMDGPU Builtin Reference](https://clang.llvm.org/docs/AMDGPUBuiltinReference.html) - prototypes of the `__builtin_amdgcn_*` builtins.
- [IntrinsicsAMDGPU.td](https://github.com/llvm/llvm-project/blob/main/llvm/include/llvm/IR/IntrinsicsAMDGPU.td) - the auxiliary/cache-policy bit layout of the buffer intrinsics.
- [AMD GPU specifications (ROCm 7.14.0 docs)](https://rocm.docs.amd.com/en/docs-7.14.0/reference/gpu-specs.html) - maps MI355X to CDNA4 / gfx950 and MI300X to CDNA3 / gfx942, wavefront size 64.
- [AMD Instinct MI350 Series microarchitecture (ROCm docs)](https://rocm.docs.amd.com/en/docs-7.14.0/reference/gpu-arch/mi350.html) - MI350X / MI355X overview.
- [AMD GPU Architecture and Programming Documentation](https://gpuopen.com/amd-gpu-architecture-programming-documentation/) - GPUOpen portal collecting the ISA documents and other architecture documentation for both RDNA and CDNA.
