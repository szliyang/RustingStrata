# Supported GPUs

Find your card in the first table. "Tested" means a person ran RustingStrata on that card. "Compiles" means the
source builds for that architecture but nobody has run it there.

AMD setup is in [AMD.md](AMD.md). The experimental HIP backend, brought up on an RX 9070 XT, is in [HIP.md](HIP.md).

## Tested

| GPU | Arch | Backend | Status | Tested by | Notes |
| --- | --- | --- | --- | --- | --- |
| NVIDIA RTX 3060 12 GB | Ampere, sm_86 | CUDA | Reference, full test suite passes | maintainer | Int8 tensor-core GEMM. |
| NVIDIA RTX 3060 12 GB | Ampere, sm_86 | Vulkan | Full test suite passes | maintainer | Prefill is slower than CUDA. |
| NVIDIA Tesla V100-SXM2 32 GB | Volta, sm_70 | CUDA | Runs, parity measured | TheBrutalX | Needs the CUDA 12.x NVRTC (CUDA 13 dropped sm_70). See [V100-results.md](V100-results.md). |
| NVIDIA Tesla V100-SXM2 32 GB | Volta, sm_70 | Vulkan | Runs, parity measured | TheBrutalX | No cooperative matrices. Run the kernel tests with `STRATA_VK_F16_TRUNC=1` on this driver. |
| AMD Radeon VII (Vega 20) | GCN5, wave64 | Vulkan | Runs | masanork (PR #5) | RADV Mesa 26.0.8. See [AMD.md](AMD.md). |
| AMD Radeon RX 9070 XT | RDNA 4 | Vulkan | Runs, known issues | user reports | Linux (RADV) and Windows (AMD driver). See [AMD.md](AMD.md) for the issues and what to send. |
| NVIDIA Turing card | Turing, sm_75 | CUDA | Runs | x-Pepsy (PR #6) | The GPU model was not recorded in the PR. |
| NVIDIA GeForce GTX 1660 SUPER 6 GB | Turing, sm_75 (TU116, no tensor cores) | CUDA | Runs | PedroRossi | MTP pays with 1.8.2 (stock clocks, 125 W cap) but is off unless asked (`mtp 0 (default)` here): `--mtp 1` gives +7% chat decode on Qwen3.6-35B-A3B UD-Q2_K_XL (66.8 to 71.2 tok/s) and +16% on Qwen4-35B-A3B UD-IQ2_XXS (46.8 to 54.1 tok/s, Unsloth's Dec 7 MTP layer). Each extra draft gains less than `--mtp 1`; `--mtp 4` is slower than none on Qwen3.6 (-3%, -13% after a 28K prompt). |
| NVIDIA GeForce GTX 1660 SUPER 6 GB | Turing, sm_75 (TU116) | Vulkan | Runs | PedroRossi | No cooperative matrices. |
| NVIDIA GeForce GTX 1650 Max-Q 4 GB | Turing, sm_75 (TU117, no tensor cores) | CUDA | Runs, parity measured | keylimesoda | |
| NVIDIA A100-SXM4 80 GB | Ampere, sm_80 | CUDA | Full test suite passes | yugt | See [datacenter-nvidia-results.md](datacenter-nvidia-results.md). |
| NVIDIA A100-SXM4 80 GB | Ampere, sm_80 | Vulkan | Full test suite passes with `--test-threads=1`; default parallel runs can hang in `vkDestroyDevice` on this driver ([details](datacenter-nvidia-results.md#2026-11-10-parallel-tests-can-hang-in-vkdestroydevice-on-this-driver)) | yugt | |
| NVIDIA A30 24 GB | Ampere, sm_80 | CUDA | Full test suite passes | yugt | |
| NVIDIA A30 24 GB | Ampere, sm_80 | Vulkan | Full test suite passes with `--test-threads=1`; default parallel runs can hang in `vkDestroyDevice` on this driver ([details](datacenter-nvidia-results.md#2026-11-10-parallel-tests-can-hang-in-vkdestroydevice-on-this-driver)) | yugt | |
| NVIDIA L40S 48 GB | Ada, sm_89 | CUDA | Full test suite passes | yugt | |
| NVIDIA L40S 48 GB | Ada, sm_89 | Vulkan | Full test suite passes | yugt | |
| NVIDIA H100 NVL 94 GB, H100 80 GB | Hopper, sm_90 | CUDA | Full test suite passes | yugt | |
| NVIDIA H100 NVL 94 GB, H100 80 GB | Hopper, sm_90 | Vulkan | Full test suite passes | yugt | |
| NVIDIA Tesla P40 24 GB | Pascal, sm_61 (GP102) | CUDA | Runs, parity measured | szliyang | `MMA_FMA` on CUDA cores (Pascal has no `mma`) with the `__dp4a` prefill GEMM. Driver 550.120, NVRTC 12.4 (CUDA 13 dropped Pascal). See the P40 section below. |

The tested Ampere, Ada and Hopper cards have cooperative matrices (f16 and int8) on Vulkan.

## Measured speed

`rustingstrata bench` on `Qwen3.6-35B-A3B-UD-Q2_K_XL.gguf`. Compare numbers only within one row. More tables are in
[BENCHMARKS.md](BENCHMARKS.md).

| GPU | Backend | Prefill, pp 4096 (tok/s) | Decode (tok/s) | Calibrated in a later job: decode (tok/s) | Same job, `--mtp 0` |
| --- | --- | --- | --- | --- | --- |
| RTX 3060 12 GB | CUDA | ~1570 | ~108 | | |
| Tesla V100-SXM2 32 GB | CUDA | pp 512: 836 | 116 | | |
| Tesla V100-SXM2 32 GB | Vulkan | ~1400 | ~110 | | |
| A100-SXM4 80 GB | CUDA | 6203 | 174 | 280 with MTP 1 | 174 |
| A100-SXM4 80 GB | Vulkan | 5589 | 132 | 234 with MTP 2 | 118 |
| A30 24 GB | CUDA | 3544 | 132 | 193 with MTP 1 | 132 |
| A30 24 GB | Vulkan | 3326 | 104 | 162 with MTP 2 | 108 |
| L40S 48 GB | CUDA | 9030 | 213 | 407 with MTP 2 | 214 |
| L40S 48 GB | Vulkan | 8571 | 185 | 317 with MTP 2 | 197 |
| H100 NVL 94 GB | CUDA | 9131 | 246 | 498 with MTP 2 (H100 80 GB) | 265 |
| H100 NVL 94 GB | Vulkan | 6428 | 192 | 363 with MTP 2 (H100 80 GB) | 216 |
| Tesla P40 24 GB | CUDA | 1385 | 65.5 | 93.5 with MTP 1 (108.5 with MTP 2) | 65.5 |

- RTX 3060: MTP on, all but ~1% of expert reads hit the GPU cache.
- V100 CUDA: the bring-up run.
- A100 CUDA: MTP off, whole model in VRAM.
- Tesla P40 CUDA: v1.8.3, all 10,240 experts resident, decode after pp 4096.

### GTX 1660 SUPER 6 GB

`bench --prompt-file` on real text (prose and code), pp 4096 / 16384, GPU clocks locked at 1200 MHz. CUDA: MTP off,
`--ctx 32768`, 2,494 of 10,240 experts resident, driver 550.163.01, NVRTC 12.4.

| Backend | Path | Prefill | Decode |
| --- | --- | --- | --- |
| CUDA | `MMA_FMA` (default) | 214 / 162 tok/s | 50.0 / 44.2 tok/s |
| CUDA | `m16n8k8` | 103 / 88 tok/s | 50.0 / 44.2 tok/s |
| Vulkan | `_dp` kernels | 274 / 188 tok/s | 38.0 / 33.6 tok/s |

### GTX 1650 Max-Q 4 GB

`Qwen3.6-35B-A3B-UD-Q4_K_XL.gguf`, `--ctx 131072 --kv q4 --mtp 0`, real code+docs prompt, CUDA. 35 W TDP, 29 of
10,240 experts resident, driver 620.70.06, NVRTC 13.4.

| Path | Prefill, pp 4096 / 16384 / 32768 |
| --- | --- |
| `MMA_FMA` with `__dp4a` int8 GEMM (default) | 420.1 / 332.7 / 254.9 tok/s |
| f16 `MMA_FMA` | 191.5 / 149.1 / 115.4 tok/s |
| `m16n8k8` | 113.1 / 95.7 tok/s |

Decode: 17.9 / 17.4 / 16.3 tok/s.

### Tesla P40 24 GB

CUDA, driver 550.120, NVRTC 12.4 (CUDA 13 dropped Pascal), Xeon E5-2690 v2, CUDA graphs on, measured on v1.8.3 with the
Pascal changes (`colC-v1.8.3-p40`). 2-pass means for `Qwen3.6-35B-A3B` `--mtp 0`, `Qwen3-4B Q4_K_M`, and `Qwen3.5-4B`;
single pass for `Q3_K_M`, `IQ4_XS`, and `--mtp 1/2`; steady-state pass 2 for 104 GB `Swift-1.5-Qwen3.8-Flash-Next-Q4_K_XL`
(`pp 512 / 4096`); other rows report `pp 512 / 4096 / 16384`, decode after each (`tg 128`).

| Model | Prefill (tok/s) | Decode (tok/s) |
| --- | --- | --- |
| `Qwen3.6-35B-A3B-UD-Q2_K_XL.gguf` (all 10,240 experts resident, `--mtp 0`) | 1067.6 / 1385.3 / 939.9 | 69.2 / 65.5 / 61.0 |
| `Qwen3.6-35B-A3B-UD-Q2_K_XL.gguf` (`--mtp 1`) | 1055.0 / 1350.4 / 922.6 | 97.9 / 93.5 / 85.3 |
| `Qwen3.6-35B-A3B-UD-Q2_K_XL.gguf` (`--mtp 2`) | 1055.6 / 1353.7 / 924.2 | 113.0 / 108.5 / 98.3 |
| `Qwen3-4B-Instruct-2507-Q4_K_M.gguf` | 1400.2 / 1123.2 / 549.9 | 75.2 / 61.4 / 42.7 |
| `Qwen3-4B-Instruct-2507-Q3_K_M.gguf` | 1314.0 / 1053.6 / 528.2 | 67.8 / 56.5 / 40.2 |
| `Qwen3-4B-Instruct-2507-IQ4_XS.gguf` | 1514.3 / 1164.8 / 558.5 | 81.7 / 65.6 / 44.7 |
| `Qwen3.5-4B-Q4_K_M.gguf` (head_dim 256) | 1422.4 / 1355.4 / 983.9 | 71.9 / 68.8 / 62.8 |
| `Swift-1.5-Qwen3.8-Flash-Next-Q4_K_XL` (104 GB, 5,760/24,576 experts resident, ~86% cache hit, 28.5-32.2 GB/s PCIe) | 60.4 / 265.3 | 21.4 / 19.0 |

- Perplexity on the README excerpt: Qwen3-4B 9.7581 (9.7125 on the v1.8.3 baseline without GQA4 short-context
  dispatch); Qwen3.5-4B 8.5125 (8.4868 on the v1.8.3 baseline). 32 greedy tokens of both dense models match the CPU
  reference.
- 48 KB of shared memory a block: the head_dim 256 prefill tile runs at 16 keys without row padding (the v1.8.3 QSA
  tile-skip static `su[32]` block is guarded with `!STRATA_PASCAL` so it stays within 48 KB), and at 8 keys with the
  rotated V cache of `--kv turbo*`, which adds a 4 KB tile (`tro`); the head_dim 256 decode loads K/V through registers.
  `--kv turbo3` is verified on `Qwen3.5-4B` (`1398.8 / 1261.1` prefill, `67.7 / 61.1` decode; `cargo test --test kv_turbo`
  4/4 passed). On `Swift-1.5-Qwen3.8-Flash-Next`, `STRATA_CUDA_QSA_GATHER=1` helps the unoptimized baseline (`242.0` vs
  `185.8` tok/s at pp 4096) but is slower than Pascal FP32 `P * V` (`240.2` vs `265.3` tok/s at pp 4096). Test suite on
  v1.8.3: `lib cuda::` 41 passed / 0 failed (1 ignored), `test kernels` 53 passed / 0 failed (4 ignored), `test kv_turbo`
  4 passed / 0 failed.
- What the Pascal changes do (`STRATA_PASCAL`, this card only):
  - Decode GEMV. The kernels read the pre-quantized int8 x from global memory, and the Q4_K, Q5_K and Q6_K reads of a lane
    asked for a cache line that was still filling several times. They now copy x to shared memory first (`stage_xq` /
    `stage_xq_n`) and request each weight byte once (`QS<T>::get_fast`), preserving v1.8.3's explicit `auto run(xs, xd)`
    shared-pointer split and `hc_silu` (`hsc`) fusion: decode rose from 34 to 39 tok/s on the baseline to 69 to 75 tok/s
    on Q4_K / MoE (and up to 81.7 tok/s on IQ4_XS).
  - Prefill attention. P * V ran on f16x2 instructions, which issue one warp instruction per 128 cycles on this card, 1/64
    of an FFMA. It now rounds the softmax weights to f16, as the tensor cores do, and accumulates in FP32 (`o8` in
    `attn_prefill_t`), raising v1.8.3 pp 4096 prefill from 240.1 to 844.8 tok/s on Qwen3-4B and from 680.7 to 1249.3
    tok/s on Qwen3.5-4B. The P * V loop then went from unrolled straight-line code to one loop body a tile, reaching
    1123.2 / 549.9 tok/s (pp 4096 / 16384) on Qwen3-4B, 1355.4 / 983.9 on Qwen3.5-4B and 1385.3 / 939.9 on Qwen3.6-35B-A3B.
  - `rms_norm` takes 128 (256) threads for rows of at most 128 (256) values instead of 512, raising Qwen3-4B prefill
    from 1363.5 / 1098.8 / 543.0 to 1412.9 / 1137.7 / 552.2 tok/s.
  - Below 2048 positions, the decode attention of head_dim 128 with 4 query heads a KV head runs the GQA4 kernel with 64
    positions a working split instead of the one-head kernel with 16 splits: on v1.8.3, Qwen3-4B decode at pp 512
    rose +4.6% (`~72.0` -> `75.3` tok/s), shifting perplexity from 9.7125 to 9.7581.
  - MoE staged GEMV (`pascal-moe-staged-gemv`): `IQ2_XS` / `IQ3_XXS` expert GEMV stages tiles through shared memory,
    adding +2.0% to +3.5% decode on `Qwen3.6-35B-A3B` (`--mtp 0/1/2`).
  - Q3_K branchless reads (`gemv_q3_k_p5`, `__launch_bounds__(256, 5)`): adds +5.5% to +9.9% decode on
    `Qwen3-4B-Instruct-2507-Q3_K_M` (`67.8 / 56.5 / 40.2` tok/s).
  - IQ4_XS dense decode GEMV (`gemv_iq4_xs_b`, 384 threads, 40 regs, 4 blocks/SM, bit-identical): adds +2.7% to +5.6%
    decode on `Qwen3-4B-Instruct-2507-IQ4_XS` (`81.7 / 65.6 / 44.7` tok/s).

## Compiles, not run

| GPU class | Arch | Backend | What is checked |
| --- | --- | --- | --- |
| Turing | sm_75 | CUDA | `cargo test` compiles the whole source with NVRTC for sm_75, with and without `MMA_FMA`. |
| Volta | sm_70 | CUDA | Same with an NVRTC 12.x. Skipped on CUDA 13. |

## Intel Arc (Vulkan, experimental)

Intel Arc (Alchemist, DG2) has no `shaderFloat64`; the FP64-free kernel variants (`*_nofp64.spv`) run on it. Tested on an Arc A770 with Mesa 26.2.5: see [INTEL_ARC.md](INTEL_ARC.md) for numbers, tuning flags and known limits.

## Not supported

| GPU | Why |
| --- | --- |
| NVIDIA Maxwell and older (CUDA) | The int8 prefill GEMM needs `__dp4a` (sm_61+). Pascal (sm_61) runs the CUDA-core path; see the Tested table. |
| NVIDIA Pascal (Vulkan) | The driver reports no `shaderFloat16` (NVIDIA opens it from Volta on); the kernels read f16. |
| GPUs without Vulkan 1.3 and subgroup size 32 or 64 | The Vulkan backend needs both. |

## Architecture tiers (CUDA)

| Arch | Matrix multiply | Int8 GEMM | Async copy | Shared memory per block |
| --- | --- | --- | --- | --- |
| sm_80 and newer | `mma.m16n8k16` | yes | `cp.async` | 100 KB or more |
| sm_75 with tensor cores | `mma.m16n8k8` (two steps per k16) | no | register copy | 64 KB |
| sm_75 without tensor cores (TU116/TU117) | `MMA_FMA`, with `fma.rn.f16x2` prefill attention | `__dp4a` (IQ2_XS and IQ2_S included) | register copy | 64 KB |
| sm_70 | `mma.m8n8k4` (`GEMM_TC`), or CUDA-core FMA with `STRATA_GEMM_FMA=1` | no | register copy | 96 KB opt-in |
| sm_61 | `MMA_FMA` always (no tensor cores, no `mma`) | `__dp4a` | register copy | 48 KB; the head_dim 256 prefill tile runs at 16 keys without row padding |

TU116/TU117 cards are the GTX 16 series, MX450/MX550, T400-T2000 and CMP 30HX.

| Variable | What it does |
| --- | --- |
| `STRATA_GEMM_FMA=1` | Selects the `MMA_FMA` path on any sm_75 card. |
| `STRATA_NO_DP4A=1` | Keeps f16 GEMMs. |
| `STRATA_GEMM_TC=1` | Keeps `m16n8k8`. |

## Add your GPU

Open an issue or PR that adds a row. Please send:

1. The first lines of output with `STRATA_VERBOSE=1` (`cuda device ...` or `vulkan: ...`). They name the GPU, driver
   and capabilities.
2. The model file name and the output of this command:

   ```bash
   rustingstrata bench --model <gguf> --gpu --pp 512,4096 --tg 128 --reps 3
   ```

3. The `cargo test --release` result or the failing test names. For Vulkan, also
   `rustingstrata check --backend vulkan --model <gguf>`.
4. The exact error text of anything that failed.

Mark rows "Tested" only for cards you ran yourself.
