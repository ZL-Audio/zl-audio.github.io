---
title: High-performance FFT Library zldsp::fft
date: 2026-08-04
author: zsliu98
tags:
  - FFT
  - spectrum
weight: 10
---

`zldsp::fft` is a C++20 header-only library built on Google Highway (`hwy`), supporting fixed-width 128-bit and 256-bit SIMD targets on **Clang** (`clang++`, `AppleClang`, `clang-cl`), **GCC**, and **MSVC**. `zldsp::fft` is licensed under Apache-2.0 license. You can obtain the source code at [GitHub](https://github.com/ZL-Audio/zldsp_fft).

## Usage

 `zldsp::fft` offers two orthogonal choices:

- **Scratch ownership**:
  - `CFFT<F>` / `RFFT<F>`: Own their scratch buffer; one instance transforms on one thread at a time.
  - `CFFTPlan<F>` / `RFFTPlan<F>`: Read-only plans with `const` transform methods and caller-provided scratch; shareable across threads with the same layouts and bit-identical results.
- **SIMD dispatch**:
  - **Static dispatch**: Compile for a single fixed SIMD target with direct calls.
  - **Dynamic dispatch**: Compile multiple SIMD targets in one wrapper translation unit via `<hwy/foreach_target.h>` and select the backend at plan creation (recommended for **GCC** and **Clang**).

See [README](https://github.com/ZL-Audio/zldsp_fft_develop#using-zldspfft-in-another-project) for details.

## Benchmark

Here are some benchmarks results. The benchmark code is available at [GitHub](https://github.com/ZL-Audio/zldsp_fft_develop). I have tried my best to configure other libraries correctly. All libraries are built with LLVM/Clang or Apple-Clang. [Google Benchmark](https://github.com/google/benchmark/tree/main) is used for benchmark.

Included libraries are (they are subjected to their own licenses):

- `IPP`: [Intel® Integrated Performance Primitives](https://www.intel.com/content/www/us/en/developer/tools/oneapi/ipp.html)
- `vDSP`: [Apple vDSP](https://developer.apple.com/documentation/accelerate/vdsp) (original output)
- `ArmPL`: [Arm Performance Libraries](https://developer.arm.com/tools-and-software/arm-performance-libraries)
- `FFTW3`: [FFTW 3.3.10 Mirror](https://github.com/zsliu98/fftw3-mirror/tree/14eea039281b8c5bd83a20314afb402538fd986c) with NEON support, take the better one from `FFTW_MEASURE` and `FFTW_ESTIMATE`
- `KFR`: [KFR 7.3.0](https://github.com/kfrlib/kfr/tree/main)
- `PFFFT`: [PFFFT 1.3.2](https://github.com/marton78/pffft) (ordered output)
- `zldsp`: [zldsp::fft](https://github.com/ZL-Audio/zldsp_fft)

The benchmarks shown below are Real FFT benchmarks from order 5 to order 25. The throughput is the average of the forward/backward Real FFT.

#### Apple M4 Pro 14-core (Local)

<img src="/reports/2026-08-04/APPLE_M4_PRO_rfft_neon_average.svg" alt="Apple M4 Pro" style="width: 100%;">

#### Intel Core i7-8850H (Local)

<img src="/reports/2026-08-04/INTEL_CORE_I7_8850H_rfft_avx2_average.svg" alt="Intel Core i7-8850H" style="width: 100%;">

#### Ampere Altra Q80-30 (Server)

<img src="/reports/2026-08-04/NEOVERSE_N1_rfft_neon_average.svg" alt="Ampere Altra Q80-30" style="width: 100%;">

#### AMD EPYC 9534 (Server)

<img src="/reports/2026-08-04/AMD_EPYC_9534_rfft_avx2_average.svg" alt="AMD EPYC 9534" style="width: 100%;">

#### Intel Xeon 6972P (Server)

<img src="/reports/2026-08-04/INTEL_XEON_6972P_rfft_avx2_average.svg" alt="Intel XEON 6972P" style="width: 100%;">

## Design

#### Low Order

For low orders, `0 <= order <= 5`, `zldsp_fft` uses specialized CFFT kernels. Each transform size therefore has a fixed implementation without general stage iteration or stage dispatch to keep values in SIMD registers where practical.

#### Medium Order

For medium orders, `6 <= order <= switch_order - 1`, `zldsp_fft` uses out-of-place Stockham DIT design. It is scheduled as follows:

- an even order begins with Radix-4 and following by Radix-4 stages
- an odd order begins with Radix-8 and following by Radix-4 stages

Intermediate data uses an SIMD-friendly AoSoA layout. The first/final stage is fused with conversion from/to the requested AoS or SoA input/output.

#### High Order

For high orders, `switch_order <= order`, `zldsp_fft` uses a hybrid Cooley–Tukey & Stockham design. It uses Radix-4 Cooley–Tukey DIF macro stages to split the transform into micro CFFTs sized to fit approximately within L1 cache. Then, each micro CFFT is completed with the medium-order Stockham DIT design. The resulting matrix is placed in natural order using a reusable terminal buffer and SIMD register-transpose tiles.

#### Switch Order

The boundary between medium and high orders is derived from the detected L1 cache size. The implementation estimates the largest transform orders that fit its working sets and selects:

`switch_order = maximum_L1_order + 4`

## Reference

- Van Loan, Charles. Computational frameworks for the fast Fourier transform. Society for Industrial and Applied Mathematics, 1992.
- [Notes on FFTs: for implementers](https://fgiesen.wordpress.com/2023/03/19/notes-on-ffts-for-implementers/)
- [OTFFT documentation](http://wwwa.pikara.ne.jp/okojisan/otfft-en/stockham1.html)
- [FFTL](https://github.com/JuliaMath/FFTL.jl)
