---
title: 'Getting Started: Demystifying ROCm Profiler Tools'
date: 2026-03-01
permalink: /posts/ROCprofilers/
tags:
  - Programming
  - ROCm
  - Profile
  - Performance
  - rocSHMEM
---

## Disclaimer

I wrote this doc for internal use, mainly for my own reference. However, I refined it a bit for clarity, and removed any non-public references and examples. Everything here is publicly available from ROCm and AMD websites.

Also, I originally wrote this around the ROCm 7.11 release. The tools move quickly, so where a later public release (7.14, 10.x) changed a default or removed an option, I added a note inline. When in doubt, check `--help` of the version you have installed.

This post covers the various tools and techniques available for profiling applications running on AMD GPUs. The primary focus is on `rocprofv3`, the command-line profiler built on ROCprofiler-SDK, and `rocprof-compute`, the kernel roofline and counter analysis tool. I have also included visualization options like Perfetto and the ROCprof Compute Viewer for thread trace analysis. Finally, there are a few samples for profiling distributed applications using MPI.

## What is what

Historically, AMD's profiling systems relied on `rocprof (v1)`, `rocprofv2`, and the `roctracer`/`rocprofiler` libraries. The new `rocprofv3` is built upon `ROCprofiler-SDK`, which supersedes those legacy libraries.

Here is a table of the most common tools used for profiling. The NVIDIA counterparts are only the closest analogues, not one-to-one equivalents:

| Tool                     | NVIDIA counterpart   | Description                                                                                                                    |
| ------------------------ | -------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `ROCprofiler-SDK`        | `CUPTI`              | SDK for building custom profiling tools and extensions.                                                                        |
| `rocprofv3`              | `nsys` / `nvprof`    | main CLI profiler (HIP trace, HSA trace, kernel trace, performance counters, etc.) - SDK frontend                              |
| `rocprof-sys`            | `nsys`               | ROCm Systems Profiler (`rocprofiler-systems`), formerly known as Omnitrace, is a system-wide profiler.                         |
| `rocprof-compute`        | `ncu`                | ROCm Compute Profiler (`rocprofiler-compute`), formerly known as Omniperf, is a kernel roofline/counter analyzer.              |
| `ROCprof Compute Viewer` | `Nsight Compute GUI` | GUI application to visualize the thread trace (ATT) output. It works at instruction level, so the analogy is only approximate. |
| `Perfetto UI`            | `Nsight Systems GUI` | General-purpose GUI application to visualize timeline traces (rocprof-sys or rocprofv3 output).                                |
| `ROCm Optiq`             | `Nsight Systems GUI` | AMD's GUI for ROCm Systems Profiler and rocprofv3 trace databases, and for ROCm Compute Profiler analysis databases.           |

Legacy tools like CodeXL, ROCm-Profiler, or the original rocprof CLI are now superseded by these newer tools. The tool names are confusing, but as of ROCm 7.x you should use rocprofv3 (GPU tracing/counters), rocprof-compute (roofline/counters), and rocprof-sys (full-system trace) for AMD GPU profiling.

### Some terms

1. **(Statistical) Sampling**: the application is paused at intervals, and the current call stack of the CPU is recorded with some other metrics.
2. **Process Sampling**: the application is not paused, and a background thread records global metrics without interrupting the process.

## TLDR

- Use `rocprofv3` as your main AMD GPU profiling tool. It replaces the old rocprof and supports CUDA-like traces, counters, and timelines.
- Use `rocprof-compute` for automated roofline/counter analysis of individual kernels.
- Use `rocprof-sys` (systems profiler) for end-to-end traces (MPI, CPU & GPU events).
- For instruction-level detail, enable thread trace in `rocprofv3` (`--att` option) and view the results with `rocprof-compute-viewer`.
- Key `rocprofv3` flags: `--runtime-trace`, `--sys-trace`, `--stats`, `-S` (show summary), `-T` (truncate names), `--pmc` (hardware counters), `--att` (thread trace), etc.

## rocprofv3

`rocprofv3` is the core profiling engine that collects data from the GPU. It supports a wide range of trace domains and performance counters, allowing users to gain deep insights into the behavior of their applications on AMD GPUs.

### rocprofv3 Trace Domains

| Trace Domain                | Description                                                                                                                                 |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `--sys-trace`               | Traces the HIP and HSA APIs, markers (ROCTx), RCCL, memory operations (copies, scratch, allocations), and kernel dispatches, among others.  |
| `--hip-trace`               | Traces HIP API calls. Combination of `--hip-runtime-trace` and `--hip-compiler-trace`. It does not enable kernel or memory copy tracing.    |
| `--hsa-trace`               | Traces the lower-level Heterogeneous System Architecture (HSA) calls.                                                                       |
| `--kernel-trace`            | Traces the execution of code on the GPU. This captures the grid size, block size, queue ID, etc.                                            |
| `--kokkos-trace`            | Enables built-in support for the Kokkos performance portability ecosystem (implies `--marker-trace` and `--kernel-rename`).                 |
| `--memory-allocation-trace` | Traces memory allocation and deallocation calls.                                                                                            |
| `--memory-copy-trace`       | Traces data movement (Host-to-Device, Device-to-Host, Device-to-Device).                                                                    |
| `--marker-trace`            | Captures user-defined instrumentation (ROCTx).                                                                                              |
| `--rccl-trace`              | Traces RCCL (ROCm Communication Collectives Library) calls.                                                                                 |
| `--runtime-trace`           | A shorthand option that targets the most relevant tracing options, similar to `--sys-trace` but excluding the HSA API and HIP compiler API. |
| `--scratch-memory-trace`    | Specific to tracking scratch (local) memory usage.                                                                                          |

This list is not exhaustive. See `rocprofv3 --help` for the rest (HIP graph and event tracing, KFD tracing, rocDecode/rocJPEG tracing, and so on).

### Output formats

`rocprofv3` supports `csv`, `json`, `pftrace`, `otf2`, and `rocpd` output via `-f/--output-format`. In the ROCm 7.2 and later releases (the ones whose docs I checked), the default is `rocpd`, a SQLite3 database that can be converted to the other formats with `rocpd convert`. Newer releases (10.x) mark the direct `csv`, `pftrace`, and `otf2` generators as deprecated and recommend collecting in `rocpd` and converting afterwards:

```bash
rocprofv3 --sys-trace -- ./my_app
rocpd convert -i <output-file>_results.db --output-format csv
```

### Post-processing statistics

For a quick textual summary without the need to open a GUI, use the `--stats` flag combined with `--summary` or `--summary-per-domain`. This forces rocprofv3 to aggregate the trace data into statistical reports. Note that `--stats` must be combined with one or more tracing options.

This generates CSV files containing aggregated data, answering questions such as:

- What are the top 10 kernels by cumulative duration?
- What is the total time spent in memory copies versus compute?
- What is the average latency of specific API calls?

Some other flags include:

- `-S, --summary`: Show a summary of the profiling results.
- `-D, --summary-per-domain`: Show a summary of the profiling results broken down by trace domain.
- `--summary-groups SUMMARY_GROUPS`: Regular expressions selecting the domains to summarize together (e.g., `KERNEL_DISPATCH|MEMORY_COPY`).
- `--summary-output-file FILENAME`: Output file for the summary statistics (default: stderr).

### Filtered Profiling

Profiling every kernel in a large application (like a training loop with thousands of iterations) is inefficient and generates unmanageable data volumes. `rocprofv3` employs regex filtering to target specific kernels of interest.

- `--kernel-include-regex "Gemm.*"`: Only profile kernels whose names match "Gemm.*".
- `--kernel-exclude-regex ".*memset.*"`: Ignore utility kernels like memory sets or clears (applied after the include filter).
- `--kernel-iteration-range "[1-10]"`: Restrict profiling to a range of invocations of the matching kernels. The documentation shows the same syntax in input files, e.g. `"[1, 2, [5-8]]"`.
- `--mangled-kernels`: to disable kernel name demangling.
- `--truncate-kernels`: to truncate kernel names in the output.

### Kernel Profiling

Once a hotspot kernel is identified via tracing, the next step is to understand why it is performing optimally or sub-optimally. This is accomplished using Performance Monitor Counters (PMCs). Counters are inherently hardware-specific. A metric available on an MI300 (gfx942) might not exist or might be named differently on an RX 7900 (gfx1100). The `rocprofv3` suite includes a discovery mechanism to query the driver for valid counters:

```bash
rocprofv3 --list-avail
# or
rocprofv3-avail info --pmc
```

These commands output both "Basic" counters (raw hardware events like GRBM\_COUNT) and "Derived" metrics (calculated values like MemUnitStalled which mathematically combines multiple raw counters to represent a bottleneck). To profile a kernel with specific counters, use the `--pmc` flag:

```bash
rocprofv3 --pmc SQ_WAVES GRBM_COUNT GRBM_GUI_ACTIVE -- ./path/to/executable
```

PC sampling is a separate feature (`--pc-sampling-method`, `--pc-sampling-unit`, `--pc-sampling-interval`, and in the releases I used, `--pc-sampling-beta-enabled`), and it is not combined with `--pmc` in the same command here.

Some of the counters I handpicked from the `rocprofv3 --list-avail` output:

| Counter Name           | Description                                                                                                 |
| ---------------------- | ----------------------------------------------------------------------------------------------------------- |
| `FETCH_SIZE`           | The total kilobytes fetched from the video memory.                                                          |
| `GPUBusy`              | The percentage of time GPU was busy.                                                                        |
| `GRBM_COUNT`           | Tie High - Count Number of Clocks                                                                           |
| `LDSBankConflict`      | The percentage of GPUTime LDS is stalled by bank conflicts.                                                 |
| `LDSInsts`             | The average number of LDS read or LDS write instructions executed per work item (affected by flow control). |
| `LdsLatency`           | Unit: cycles                                                                                                |
| `MeanOccupancyPerCU`   | Mean occupancy per compute unit.                                                                            |
| `MemUnitBusy`          | The percentage of GPUTime the memory unit is active.                                                        |
| `SQ_LDS_BANK_CONFLICT` | The number of cycles LDS (local data store) is stalled by bank conflicts.                                   |
| `SQ_LEVEL_WAVES`       | Track the number of waves.                                                                                  |
| `SQ_WAVES`             | Count number of waves sent to distributed sequencers (SQs).                                                 |
| `Wavefronts`           | Total wavefronts.                                                                                           |
| `WRITE_SIZE`           | The total kilobytes written to the video memory.                                                            |

For some reason, a few counters were causing my tests to crash on MI200, such as `L2CacheHit`, `MeanOccupancyPerActiveCU`, `MemUnitStalled`, `OccupancyPercent`, `SmemLatency`, `SQ_INSTS_VMEM`, `VmemLatency`, `WaveDepWait`, `WaveIssueWait`, etc. The documentation says the job fails if the entire set of counters cannot be collected in a single pass, which may be related, but I did not dig into the root cause. So I would recommend being cautious when using some of the counters, and make sure to test them on your specific GPU architecture before relying on them for analysis. If you encounter crashes, try removing some of the counters from the list and see if it resolves the issue. There is a command that checks if the pmc list can be collected together:

```bash
rocprofv3-avail pmc-check [pmc [pmc...]]
```

### Multi-pass collection and counter multiplexing

The GPU hardware possesses a finite number of counter registers, so only a limited set of counters can be collected in one pass. If you ask for more with a single `--pmc` group, `rocprofv3` does not silently split them: the job fails. There are a few ways to deal with this:

- Pass several `--pmc` flags (e.g. `--pmc SQ_WAVES GRBM_COUNT --pmc GRBM_GUI_ACTIVE`). Each group is a separate pass, which re-runs the whole application, and each pass writes to its own `pass_N` subdirectory. Multiple `pmc` rows in a text input file work the same way.
- Use iteration-based counter multiplexing with the `pmc_groups` and `pmc_group_interval` fields in a YAML/JSON input file. A single run then switches to the next counter group every N dispatches on a device.
- Newer releases also have a beta kernel-replay mode (`--replay-mode kernel --kernel-replay-beta-enabled`) that replays each dispatch once per counter group inside a single application run.

Either way, excessive counter requests can lead to significantly increased profiling time due to multiple executions.

### rocprofv3 input file

The configuration for `rocprofv3` can be provided via JSON or YAML files. For instance:

```json
{
  "jobs": [
    {
      "hip_trace": true,
      "kernel_rename": true,
      "kernel_trace": true,
      "kernel_include_regex": ".*_kernel",
      "kernel_iteration_range": "[1-2],[3-4]",
      "log_level": "env",
      "marker_trace": true,
      "memory_copy_trace": true,
      "output_directory": "profile_out",
      "output_format": [
        "pftrace",
        "csv"
      ],
      "pmc": [
        "SQ_WAVES",
        "GRBM_COUNT"
      ],
      "runtime_trace": true,
      "sys_trace": true,
      "summary": true,
      "summary_per_domain": true,
      "summary_output_file": "summary",
      "truncate_kernels": true
    }
  ]
}
```

If you want to perform two passes, for instance, one with `pmc` profiling and one without, you can specify two jobs in the input file. I use this method and could see both of the outputs in Perfetto.

```json
{
  "jobs": [
    {
      "hip_trace": true,
      "kernel_rename": true,
      "kernel_trace": true,
      "log_level": "env",
      "marker_trace": true,
      "memory_copy_trace": true,
      "output_directory": "out-directory",
      "output_format": [
        "pftrace",
        "csv",
        "json"
      ],
      "pmc": [
        "FETCH_SIZE",
        "GPUBusy",
        "GRBM_COUNT",
        "LDSBankConflict",
        "LDSInsts",
        "LdsLatency",
        "MeanOccupancyPerCU",
        "MemUnitBusy",
        "SQ_LDS_BANK_CONFLICT",
        "SQ_LEVEL_WAVES",
        "SQ_WAVES",
        "Wavefronts",
        "WRITE_SIZE"
      ],
      "runtime_trace": true,
      "sys_trace": true,
      "summary": true,
      "summary_per_domain": true,
      "summary_output_file": "summary",
      "truncate_kernels": true
    },
    {
      "hip_trace": true,
      "kernel_rename": true,
      "kernel_trace": true,
      "log_level": "env",
      "marker_trace": true,
      "memory_copy_trace": true,
      "output_directory": "out-directory",
      "output_format": [
        "pftrace",
        "csv",
        "json"
      ],
      "scratch_memory_trace": true,
      "runtime_trace": true,
      "sys_trace": true,
      "summary": true,
      "summary_per_domain": true,
      "summary_output_file": "summary",
      "truncate_kernels": true
    }
  ]
}
```

The previous input file then is passed to the profiler:

```bash
GPU_MAX_HW_QUEUES=24 /opt/rocm/bin/rocprofv3 --input "rocprofv3-input.json" -- build/ex1
```

After that the traces from both passes can be viewed in [Perfetto](https://ui.perfetto.dev/). See which pass would benefit your needs: the pass with counters (pass 1) produces a much larger trace than the one without (pass 2).

Pass 1 in Perfetto, with the PMC counter tracks and the arguments of a kernel dispatch including the collected counter values:

![Pass 1 in Perfetto: the timeline with the PMC counter tracks](https://amirsojoodi.github.io/files/Posts/AMD/ROCprofilers/image-20260226-062115.png)

![Pass 1 in Perfetto: the arguments of a kernel dispatch, including the collected counter values](https://amirsojoodi.github.io/files/Posts/AMD/ROCprofilers/image-20260226-062651.png)

And pass 2, with the kernel dispatches per stream and the HIP API calls per thread:

![Pass 2 in Perfetto: kernel dispatches per stream and HIP API calls per thread](https://amirsojoodi.github.io/files/Posts/AMD/ROCprofilers/image-20260226-062434.png)

![Pass 2 in Perfetto: the arguments of a kernel dispatch](https://amirsojoodi.github.io/files/Posts/AMD/ROCprofilers/image-20260226-062722.png)

### Thread Tracing

Advanced thread tracing capabilities allow users to capture the behavior of individual threads or wavefronts. This is particularly useful for identifying load imbalance or divergent execution patterns. However, thread tracing generates a large volume of data and can significantly impact performance. Therefore, it is often used in conjunction with filters to focus on specific threads or wavefronts of interest.

- `--advanced-thread-trace [BOOL], --att [BOOL]`: Enables detailed thread tracing. Default is False.
- `--att-library-path ATT_LIBRARY_PATH`: Search path to the decoder library (ROCprof Trace Decoder). From ROCm 7.13 the decoder is bundled with `rocprofv3`; on earlier versions you have to provide it (it can be built from the `rocprof-trace-decoder` project in the [rocm-systems](https://github.com/ROCm/rocm-systems) repository).
- `--att-target-cu ATT_TARGET_CU`: Focuses thread tracing on a specific Compute Unit (CU) to analyze its behavior in detail. Default is 1.
- `--att-simd-select ATT_SIMD_SELECT`: Bitmask of SIMDs to enable (gfx9) or SIMD ID (gfx10+). Default 0xF
- `--att-buffer-size ATT_BUFFER_SIZE`: Thread trace buffer size. The default depends on the release (256 MB in the ROCm 7.1 to 7.14 sources I checked, 384 MB in 10.x), so check `rocprofv3 --help`.
- `--att-shader-engine-mask ATT_SHADER_ENGINE_MASK`: Bitmask of shader engines to enable. Default 0x1
- `--att-perfcounters ATT_PERFCOUNTERS`: (gfx9) List of performance counters, and optionally their SIMD mask.
- `--att-perfcounter-ctrl ATT_PERFCOUNTER_CTRL`: (gfx9) Integer in \[1,32\] range specifying collection period. 0 = disabled.
- `--att-activity ATT_ACTIVITY`: (gfx9) Collect HW activity counters. Integer in \[1,16\] range specifying collection period. Recommended: 8
- `--att-serialize-all [BOOL]`: Serialize all kernels, not just the traced ones.

A few points:

- Sometimes the workload is not large enough to fill up all the CUs, so you might want to enable CU masking to focus on specific CUs. Read [here](https://rocm.docs.amd.com/en/latest/reference/env-variables.html) for more information (see `HSA_CU_MASK`). For instance, you can set the variable `HSA_CU_MASK` to `0:0` to enable only the first CU of the first GPU. Then, in the input JSON file specify `"att_target_cu": 0`. Alternatively, `--att-target-cu -1` lets the profiler select a CU automatically.
- `att-activity` is a shorthand for `att-perfcounter-ctrl` and the `att-perfcounters` related to compute unit activity such as VALU, SALU, etc.

## rocprof-compute

It is built on top of `ROCprofiler-SDK` and it has two main modes: *profile* and *analyze*.

- `rocprof-compute --specs` prints a table of the specs of the devices in the system. (see the summarized example in the following, from an MI355X)

```text
$ /opt/rocm/bin/rocprof-compute --specs
Machine Specifications: describing the state of the machine that ROCm Compute Profiler data was collected on.
Output version: 3

 Compute Partition   SPX
 Memory Partition    NPS1
 GPU Series          MI350
 GPU Model           MI355
 GPU Arch            gfx950
 CU per GPU          256
 SIMD per CU         4
 Max Waves per CU    32
 Max SCLK            2400 MHz
 Num XCDs            8
```

### rocprof-compute Blocks

In the profile mode, it has support for different *sessions* or *blocks*: (the output is summarized)

```text
$ /opt/rocm/bin/rocprof-compute --list-metrics gfx950
0 -> Top Stats
1 -> System Info
2 -> System Speed-of-Light
3 -> Memory Chart
4 -> Roofline
5 -> Command Processor (CPC/CPF)
6 -> Workgroup Manager (SPI)
7 -> Wavefront
10 -> Compute Units - Instruction Mix
11 -> Compute Units - Compute Pipeline
12 -> Local Data Share (LDS)
13 -> Instruction Cache
14 -> Scalar L1 Data Cache
15 -> Address Processing Unit and Data Return Path (TA/TD)
16 -> Vector L1 Data Cache
17 -> L2 Cache
18 -> L2 Cache (per Channel)
21 -> PC Sampling
```

The options of `--list-metrics` have been changing between releases (for instance, its handling of the GPU architecture argument), so check `rocprof-compute --help` on your version.

### rocprof-compute Installation

There are a few methods to set up `rocprofiler-compute`, and it comes with ROCm installations. However, if you want to get the latest version, the most stable way is building it from the source code. The public documentation describes the options, including the `amdrocm-profiler` package: [Install ROCm Compute Profiler](https://rocm.docs.amd.com/projects/rocprofiler-compute/en/latest/install/core-install.html).

### Prerequisites

Install pyenv:

```bash
curl https://pyenv.run | bash

pyenv install 3.12.12
# If this command fails because of missing dependencies, you can install the dependencies as the following:
sudo apt install \
  build-essential \
  libssl-dev \
  zlib1g-dev \
  libbz2-dev \
  libreadline-dev \
  libsqlite3-dev \
  libffi-dev \
  liblzma-dev \
  tk-dev \
  xz-utils
```

Set up a new virtual environment:

```bash
pyenv virtualenv 3.12.12 rocmprofile
pyenv activate rocmprofile
```

### Build from source

First, download the source tarball from the [ROCm-systems/releases](https://github.com/ROCm/rocm-systems/releases). You can follow the latest documentation for rocprofiler-compute from the [ROCm-docs](https://rocm.docs.amd.com/projects/rocprofiler-compute/en/latest/install/core-install.html) as well.

```bash
wget https://github.com/ROCm/rocm-systems/releases/download/therock-7.11/rocprofiler-compute.tar.gz
```

Extract the tarball:

```bash
tar -xzf rocprofiler-compute.tar.gz
cd rocprofiler-compute
```

Set up the installation directory:

```bash
export INSTALL_DIR="$HOME/some/path/you/prefer"
```

When you are in the root dir of the extracted tarball, run:

```bash
python3 -m pip install -t ${INSTALL_DIR}/python-libs -r requirements.txt
# if you want to install the dependencies globally, you can run:
# Just make sure you have activated the pyenv virtual environment
python3 -m pip install -r requirements.txt

# Then the build dir
mkdir build && cd build

cmake -DCMAKE_INSTALL_PREFIX="${INSTALL_DIR}/rocprofiler-compute" \
  -DPYTHON_DEPS="${INSTALL_DIR}/python-libs" \
  -DMOD_INSTALL_PATH="${INSTALL_DIR}/modulefiles/rocprofiler-compute" ..

make install
```

You can add the rocprof-compute to your PATH variable for easier access. If you installed the Python dependencies into `python-libs`, also point `PYTHONPATH` to it:

```bash
export PATH=$INSTALL_DIR/rocprofiler-compute/bin:$PATH
export PYTHONPATH=$INSTALL_DIR/python-libs
# or add the softlink to ~/.local/bin
ln -s $INSTALL_DIR/rocprofiler-compute/bin/rocprof-compute ~/.local/bin/rocprof-compute
```

Test the installation:

```bash
/path/to/rocprof-compute --version
/path/to/rocprof-compute --help

# If you have set the INSTALL_DIR environment variable, you can run:
$INSTALL_DIR/rocprofiler-compute/bin/rocprof-compute --version
$INSTALL_DIR/rocprofiler-compute/bin/rocprof-compute --help
```

Then you can automate the setup by adding the following lines to your `~/.bashrc` or `~/.bash_aliases`:

```bash
enable_pyenv() {
  export PYENV_ROOT="$HOME/.pyenv"

  if [[ -d "$PYENV_ROOT/bin" ]]; then
    case ":$PATH:" in
      *":$PYENV_ROOT/bin:"*) ;;  # already in PATH
      *) export PATH="$PYENV_ROOT/bin:$PATH" ;;
    esac
  fi

  eval "$(pyenv init - bash)"
}

enable_rocprof_compute(){
  enable_pyenv
  pyenv activate rocmprofile
  # which rocprof-compute
  # rocprof-compute --version
}
```

Then, call the `enable_rocprof_compute` function in your terminal to set up the environment for rocprof-compute.

### rocprof-compute usage

To profile your code with rocprof-compute, you can run the following command:

```bash
rocprof-compute profile --name testname -- ./path/to/your/executable args
```

**Note:** if you have used the already-installed rocprof-compute, you can run the command directly. If you haven't added it to your PATH, you can run it with the full path:

```bash
/opt/rocm/bin/rocprof-compute profile --name testname -- ./path/to/your/executable

# The profiling backend is selected with the ROCPROF environment variable.
# The default is the ROCprofiler-SDK backend; to wrap rocprofv3 instead:
ROCPROF=rocprofv3 /opt/rocm/bin/rocprof-compute profile --name testname -- ./path/to/your/executable
```

Pay attention that older rocprof-compute releases (ROCm 6.x) worked with the legacy rocprof (v1/v2) tools. In ROCm 7.0 the legacy interfaces were deprecated in favor of ROCprofiler-SDK, and the 7.2 and later sources I checked only contain the `rocprofv3` and ROCprofiler-SDK backends, so `ROCPROF=rocprofv2` is not an option anymore.

### Analyze the output

Then, you can analyze the output with:

```bash
rocprof-compute analyze -p ./path/to/testname
```

At the time of writing this document, the analyze command failed for me due to some issues in the Pandas library because of strict string conversion requirements. The `requirements.txt` of the 7.11 tarball did not pin Pandas (`pandas>=1.4.3`), so a recent Pandas could be installed. Later releases pin it (`pandas==2.2.3` in the 7.14 sources), and downgrading Pandas worked for me:

```bash
pip show pandas | head
pip uninstall pandas
pip install pandas==2.2.3
```

To see the available options for the analyze command, you can run:

```bash
rocprof-compute analyze --help
```

## rocprof-sys

`rocprof-sys` is a system-wide profiler that captures both CPU and GPU events, including MPI calls for distributed applications. It generates traces in the Perfetto format, which can be visualized using the Perfetto UI (note: from the ROCm 10.1 release, rocprof-sys defaults to a rocpd database instead, and Perfetto output is requested with `--output-format proto`; the databases can also be opened in ROCm Optiq). Some of the key options for `rocprof-sys` include:

- `-T, --trace`: Generate a detailed trace (perfetto output)
- `-P, --profile`: Generate a call-stack-based profile (conflicts with --flat-profile)
- `-I, --include [ all | amd-smi | kokkosp | mpip | mutex-locks | ompt | rcclp | rocm | rw-locks | spin-locks ]`: Include data from these backends
- `-E, --exclude [ all | amd-smi | kokkosp | mpip | mutex-locks | ompt | rcclp | rocm | rw-locks | spin-locks ]`: Exclude data from these backends
- `--use-amd-smi`: Enable sampling GPU power, temp, utilization, vcn\_activity, jpeg\_activity and memory usage
- `--use-causal`: Enable causal profiling analysis
- `--use-kokkosp`: Enable support for Kokkos Tools
- `--use-mpip`: Enable support for MPI functions
- `--use-rcclp`: Enable support for ROCm Communication Collectives Library (RCCL) Performance
- `--use-rocm`: Enable ROCm API and kernel tracing (this setting is in the 7.11 release; it is not in the 7.14 and 10.x sources, where `ROCPROFSYS_ROCM_DOMAINS` selects what is traced)
- `--enable-categories [amd_smi | mpi | numa | rccl | rocm | ... ]`: Enable specific categories of events.
- `--rocm-hip-runtime-api-operations-annotate-backtrace [the names of the hip apis to annotate]`: Annotate the backtrace of a specific HIP API call (e.g., hipMemcpy). I found this option in the 10.1 and later sources, not in 7.11.

To see the list of default environment variables for `rocprof-sys`, you can run:

```bash
$ rocprof-sys-avail
# some of them with the default values include:
ROCPROFSYS_PROFILE=false
```

### rocprof-sys Config File

`rocprof-sys-avail -G ./rocprof-sys.cfg` generates a configuration file that consists of the current settings. These settings can be changed and can be passed as an argument to the `rocprof-sys-run` command. See the following for an example:

```bash
# Performance Profiling Settings
ROCPROFSYS_TRACE                = true
ROCPROFSYS_PROFILE              = true
ROCPROFSYS_USE_SAMPLING         = true
ROCPROFSYS_USE_AMD_SMI          = true
ROCPROFSYS_USE_MPIP             = true
ROCPROFSYS_USE_PID              = true

# Core ROCm Domains to monitor
ROCPROFSYS_ROCM_DOMAINS         = hip_runtime_api,marker_api,kernel_dispatch,memory_copy,scratch_memory

# Sampling Frequency
ROCPROFSYS_SAMPLING_FREQ        = 400
```

Then, we can pass that config file as the following for a `wgput` test in rocSHMEM:

```bash
mpirun -n 2 --allow-run-as-root -x ROCSHMEM_MAX_NUM_CONTEXTS=2 -x UCX_ROCM_IPC_SIGPOOL_MAX_ELEMS=16384 \
  -x ROCSHMEM_HEAP_SIZE=6442450944 -x ROCSHMEM_TEST_UUID=0 --timeout 300 --map-by numa \
  /opt/rocm/bin/rocprof-sys-run \
  --rocm-hip-runtime-api-operations-annotate-backtrace hipLaunchKernel hipMemcpy hipMemcpyAsync hipMalloc hipFree hipStreamSynchronize \
  --config "./tests/rocprof-sys.cfg" -- ./build/tests/functional_tests/rocshmem_functional_tests -a 26 -w 2 -z 64 -s 1048576 \
  2>&1 | tee logs/wgput_n2_w2_z64_1048576B.log
```

The output produces these proto files in the output directory (one per rank, plus the merged one):

```text
merged.proto
perfetto-trace-0.proto
perfetto-trace-1.proto
```

### rocprof-sys Instrumentation

Instrumentation is helpful for inserting callback traces into the functions of the binary. There are three modes:

1. Dynamic (runtime) instrumentation that is done on the fly (it also tries to instrument the shared libraries)
2. Dynamic attachment to the running process (in newer releases this is done with `rocprof-sys-attach`).
3. Static (rewrite) instrumentation which generates a new file.

As an example, this command generates an instrumented binary (`.inst`) that can be profiled by `rocprof-sys-run`:

```bash
rocprof-sys-instrument --mpi --output ./build/tests/functional_tests/rocshmem_functional_tests.inst \
  --log-file mylog.log --verbose --debug --print-instrumented functions \
  --error --min-instructions 1 -- ./build/tests/functional_tests/rocshmem_functional_tests
```

### Building rocprof-sys from source

Some of the AMD SMI Metrics like `xgmi` and `pcie` were added to the profiler in the 7.11 release, and if you are on an older setup, you should upgrade or build `rocprof-sys` from source. See [here](https://rocm.docs.amd.com/projects/rocprofiler-systems/en/latest/install/install.html) for more info.

```bash
# some packages
sudo apt install bison texinfo
sudo apt install libtbb-dev libiberty-dev libboost-dev libdw-dev
```

Then, get the source and extract it (for example, the `rocprofiler-systems.tar.gz` asset of the same [rocm-systems release](https://github.com/ROCm/rocm-systems/releases) used above), then run the `cmake` commands (this will take a while):

```bash
# you might need this too:
# export CMAKE_PREFIX_PATH=${CMAKE_PREFIX_PATH}:/opt/rocm/lib/cmake/rocprofiler-systems/

cmake --fresh -B rocprof-sys-build -S . \
  -D CMAKE_INSTALL_PREFIX=<install-prefix> \
  -D ROCPROFSYS_USE_PYTHON=ON \
  -D ROCPROFSYS_BUILD_DYNINST=ON \
  -D ROCPROFSYS_BUILD_TBB=ON \
  -D ROCPROFSYS_BUILD_BOOST=ON \
  -D ROCPROFSYS_BUILD_ELFUTILS=OFF \
  -D ROCPROFSYS_BUILD_LIBIBERTY=ON \
  -D ROCPROFSYS_BUILD_TESTING=ON

cmake --build rocprof-sys-build --target all --parallel 32
```

These CMake options are the ones from the 7.11 sources. They change between releases (for example, `ROCPROFSYS_BUILD_TBB` is removed in the 10.1 release), so follow the build documentation for the version you are building.

To test the new installation (make sure you update `LD_LIBRARY_PATH`):

```text
$ export LD_LIBRARY_PATH="<path-to>/rocprof-sys-build/lib":$LD_LIBRARY_PATH
$ ./rocprof-sys-build/bin/rocprof-sys-avail -bd -r AMD_SMI_METRICS
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ENVIRONMENT VARIABLE          | DESCRIPTION                                                                                                                                                   |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ROCPROFSYS_AMD_SMI_METRICS    | amd-smi metrics to collect: busy, temp, power, mem_usage, jpeg_activity, vcn_activity, xgmi, pcie. An empty value implies 'all' and 'none' suppresses all.    |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
```

## ROCprofiler-SDK Samples

To see the SDK samples, check `/opt/rocm/share/rocprofiler-sdk/samples`, and to build the samples, you can run:

```bash
cmake -B /path/to/target-dir /opt/rocm/share/rocprofiler-sdk/samples -DCMAKE_PREFIX_PATH=/opt/rocm
cmake --build /path/to/target-dir --target all
```

If you get errors about missing `libdw`, you can install the `libdw-dev` package:

```bash
sudo apt install libdw-dev
# If you are not a sudoer:
cd /a/tmp/dir
apt download libdw-dev
mkdir -p $HOME/.local/libdw
dpkg-deb -x libdw-dev_*.deb $HOME/.local/libdw

export LD_LIBRARY_PATH=$HOME/.local/libdw/usr/lib/x86_64-linux-gnu:$LD_LIBRARY_PATH
# now, you can try to generate the makefiles again with cmake
libdw_ROOT=~/.local/libdw/usr cmake -B /path/to/target-dir /opt/rocm/share/rocprofiler-sdk/samples
# Then build the samples
cmake --build /path/to/target-dir --target all --parallel 8
```

## Visualization: Perfetto

[Perfetto](https://ui.perfetto.dev) is a widely used visualization tool for `rocprofv3` traces. When profiling, pass the `-f pftrace` or `--output-format pftrace` flag to generate a trace file compatible with the Perfetto UI. After profiling, open the generated `.pftrace` file in the Perfetto UI to explore the timeline of GPU activity, including kernel launches, memory transfers, and API calls. In newer releases, where direct `pftrace` output is deprecated, collect the default `rocpd` database and convert it: `rocpd convert -i <output-file>_results.db --output-format pftrace`.

## Visualization: View ATT traces with rocprof-compute-viewer

The raw ATT output is a directory of binary files and is not human-readable. It must be visualized using the ROCprof Compute Viewer (`rocprof-compute-viewer`), a specialized Qt-based GUI application. Its [documentation](https://rocm.docs.amd.com/projects/rocprof-compute-viewer/en/latest/) notes that it is in an early access state.

- Generate Output: The profiling run creates a directory named `ui_output_agent_{id}_dispatch_{id}`.
- Start the rocprof-compute-viewer application.
- Import: Select "Menu > Import > Rocprofv3 UI Output" from the menu and point it to the generated `ui_output...` directory (or pass the directory on the command line).
- Hotspot view: A histogram of instruction costs.
- Compute Unit and Utilization views: The trace aggregated per wave and per SIMD, which helps to spot stalls and bubbles.
- Instructions view: The assembly instructions with their hit count and latency cost. If the application was compiled with debug info (`-g`), the viewer shows the related source files next to the assembly.
- Global view: A trace of all waves across the enabled shader engines.

The output of `rocprofv3` with `att` might not include all the required files. So, check the `ui_output_agent_{id}_dispatch_{id}` directory for the complete set of files. It should look like this:

```text
$ tree out_dir
├── att-profile_47979_shader_engine_0_1.att
├── att-profile_gfx90a_code_object_id_1.out
├── att-profile_results.db
├── stats_ui_output_agent_47979_dispatch_1.csv
├── ui_output_agent_47979_dispatch_1
│   ├── code.json
│   ├── filenames.json
│   ├── occupancy.json
│   ├── se0_sm0_sl0_wv0.json <- These files are important!
│   ├── se0_sm0_sl0_wv1.json <- These files are important!
│   ├── se0_sm0_sl0_wv2.json <- These files are important!
```

If they are not present, there were not enough data or the profiling run did not complete successfully to collect the files. Also, the tag `wave_filenames` in `filenames.json` should not be `null` or empty. As an example:

```bash
HSA_CU_MASK=0:0 /opt/rocm/bin/rocprofv3 --att --att-library-path "<path-to-decoder-library-dir>" \
  --input "rocprofv3-att-input.json" -- build/ex1
```

And the `rocprofv3-att-input.json` file can be like this:

```json
{
  "jobs": [
    {
      "advanced_thread_trace": true,
      "att_buffer_size": "0x6000000",
      "att_target_cu": 0,
      "kernel_include_regex": ".*",
      "kernel_iteration_range": "[1]",
      "output_file": "att-profile",
      "output_directory": "att-out"
    }
  ]
}
```

## Distributed Profiling: MPI

When profiling distributed applications using MPI, you have both the option to profile with `rocprofv3` or `rocprof-sys`. If you want to profile with `rocprofv3`, you can run the `mpirun` command with `rocprofv3` as the profiler. For example:

```bash
mpirun -n 2 rocprofv3 --sys-trace --output-directory %h.%p.%env{OMPI_COMM_WORLD_RANK}% --output-format csv -- <application_path>
# This command will run the application with 2 MPI processes and generate a CSV output for each process with the rank in the directory name.
```

The output directory option supports many placeholders such as:

- `%hostname%` (or `%h`): Hostname of the machine.
- `%pid%` (or `%p`): Process ID.
- `%rank%` (or `%r`): Value of the SLURM\_PROCID environment variable if it exists, else the MPI rank, or 0 for non-MPI runs.
- `%env{VAR}%`: Value of the environment variable VAR.

The same placeholders can be used for output file name `--output-file`. To see the complete list, refer to [Output prefix keys](https://rocm.docs.amd.com/projects/rocprofiler-sdk/en/latest/how-to/rocprofv3-io-options.html#output-prefix-keys). For large jobs, `--profile-mpi-ranks` (e.g. `--profile-mpi-ranks 0`) limits the output to the selected ranks, and the [rocprofv3 with MPI](https://rocm.docs.amd.com/projects/rocprofiler-sdk/en/latest/how-to/using-rocprofv3-with-mpi.html) page has more examples.

## Other Samples

- To profile an application with kernel tracing and get a summary of the results:

```bash
rocprofv3 --kernel-trace --stats -S -T -d outdir -f pftrace -o myrun -- ./my_app <args>
```

- To run with `--att` (thread trace) and visualize it with `rocprof-compute-viewer`:

```bash
rocprofv3 --kernel-trace --att --stats -S -T -d outdir -- ./my_app <args>
```

- To get a call-stack profile of the entire system (CPU + GPU) with `rocprof-sys`:

```bash
ROCPROFSYS_SAMPLING_FREQ=1000 /opt/rocm/bin/rocprof-sys-run -T -P \
  --use-amd-smi --use-mpip --rocm-hip-runtime-api-operations-annotate-backtrace hipMemcpyAsync hipLaunchKernel -- build/ex1
```

## Profiling rocSHMEM

To profile rocSHMEM functional tests with `rocprofv3`, use this as an example:

```bash
GPU_MAX_HW_QUEUES=24 /opt/rocm/bin/rocprofv3 --input ./tests/rocprofv3-input.json \
  -- mpirun -n 2 --allow-run-as-root -x ROCSHMEM_MAX_NUM_CONTEXTS=2 -x UCX_ROCM_IPC_SIGPOOL_MAX_ELEMS=16384 \
  -x ROCSHMEM_HEAP_SIZE=6442450944 -x ROCSHMEM_TEST_UUID=0 --timeout 300 --map-by numa \
  ./build/tests/functional_tests/rocshmem_functional_tests -a 26 -w 2 -z 64 -s 1048576 \
  2>&1 | tee logs/wgput_n2_w2_z64_1048576B.log
```

With the input file:

```json
{
  "jobs": [
    {
      "hip_trace": true,
      "kernel_rename": true,
      "kernel_trace": true,
      "log_level": "env",
      "marker_trace": true,
      "memory_copy_trace": true,
      "output_directory": "out-directory.R%env{OMPI_COMM_WORLD_RANK}%",
      "output_format": [
        "pftrace",
        "csv",
        "json"
      ],
      "pmc": [
        "FETCH_SIZE",
        "LDSBankConflict",
        "LdsLatency",
        "MeanOccupancyPerCU",
        "SQ_LDS_BANK_CONFLICT",
        "SQ_WAVES"
      ],
      "runtime_trace": true,
      "scratch_memory_trace": true,
      "sys_trace": true,
      "summary": true,
      "summary_per_domain": true,
      "summary_output_file": "summary",
      "truncate_kernels": true
    }
  ]
}
```

Example traces of the rocSHMEM functional test in Perfetto:

![rocSHMEM functional test in Perfetto: CPU call-stack samples and per-thread metrics](https://amirsojoodi.github.io/files/Posts/AMD/ROCprofilers/image-20260302-194330.png)

![rocSHMEM functional test in Perfetto: HIP API calls, PMC counter tracks, and streams](https://amirsojoodi.github.io/files/Posts/AMD/ROCprofilers/image-20260302-194412.png)

## References

1. <https://rocm.docs.amd.com/projects/rocprofiler-systems/en/latest/index.html>
2. <https://rocm.docs.amd.com/projects/rocprofiler-sdk/en/latest/index.html>
3. <https://rocm.docs.amd.com/projects/rocprofiler-sdk/en/latest/how-to/using-rocprofv3.html>
4. <https://rocm.docs.amd.com/projects/rocprofiler-compute/en/latest/index.html>
5. <https://rocm.docs.amd.com/projects/rocprof-compute-viewer/en/latest/>
6. <https://rocm.docs.amd.com/projects/roc-optiq/en/latest/>
