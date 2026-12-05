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

- RTX 3060: MTP on, all but ~1% of expert reads hit the GPU cache.
- V100 CUDA: the bring-up run.
- A100 CUDA: MTP off, whole model in VRAM.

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

CUDA, driver 550.120, NVRTC 12.4 (CUDA 13 dropped Pascal), Xeon E5-2690 v2, CUDA graphs on, measured on v1.5.1 with the
Pascal changes of this fork. 3-pass means; prefill at pp 512 / 4096 / 16384, decode after each.

| Model | Prefill (tok/s) | Decode (tok/s) |
| --- | --- | --- |
| `Qwen3.6-35B-A3B-UD-Q2_K_XL.gguf` (all 10,240 experts resident) | 1042.0 / 1329.0 / 915.0 | 66.0 / 62.6 / 58.4 |
| `Qwen3-4B-Instruct-2507-Q4_K_M.gguf` | 1370.5 / 1068.2 / 531.8 | 68.3 / 56.5 / 39.9 |
| `Qwen3.5-4B-Q4_K_M.gguf` (head_dim 256) | 1366.2 / 1290.8 / 961.1 | 64.4 / 61.9 / 57.0 |

- Perplexity on the README excerpt (2 chunks of 512 tokens): Qwen3-4B 9.7581 against 9.6786 on the CPU reference
  (9.7319 with the one-head decode kernel that ran below 2048 positions before) and 9.7285 on the RTX 2060 SUPER's
  tensor cores; Qwen3.5-4B 8.5125 against 8.4752 on the CPU reference and 8.5106 on the RTX 2060 SUPER. 32 greedy tokens
  of both dense models match the CPU token for token.
- 48 KB of shared memory a block: the head_dim 256 prefill tile runs at 16 keys without row padding (8 with the rotated V
  cache of `--kv turbo*`, which adds a 4 KB tile), and the head_dim 256 decode loads K/V through registers. First kernel
  compile 3m36s on this CPU.
- What the Pascal changes do (`STRATA_PASCAL`, this card only):
  - Decode GEMV. The kernels read the pre-quantized int8 x from global memory, and the Q4_K, Q5_K and Q6_K reads of a lane
    asked for a cache line that was still filling several times. They now copy x to shared memory first (`stage_xq`) and
    request each weight byte once (`QS<T>::get_fast`), bit-identical to the other kernels: 2.3x on Q4_K (19456 x 2560:
    301 to 131 us), 2.0x on Q5_K, 2.2x on Q6_K. Decode was 34 to 38 tok/s, about 0.7 ms a layer whatever the model (the
    GEMV kernels reached ~108 GB/s of the card's 317 GB/s), and is now 58 to 66 tok/s.
  - Prefill attention. P * V ran on f16x2 instructions, which issue one warp instruction per 128 cycles on this card, 1/64
    of an FFMA. It now rounds the softmax weights to f16, as the tensor cores do, and accumulates in FP32 (`o8` in
    `attn_prefill_t`): pp 4096 prefill went from 237 to 815 tok/s on Qwen3-4B and from 669 to 1204 tok/s on Qwen3.5-4B.
    The P * V loop then went from 53 KB of straight-line code (more than the instruction cache holds) to one loop body a
    tile, the same bits: pp 16384 prefill went from 333 to 526 tok/s on Qwen3-4B, from 776.5 to 960.5 on Qwen3.5-4B and
    from 710 to 915 on Qwen3.6-35B-A3B.
  - `rms_norm` takes 128 (256) threads for rows of at most 128 (256) values instead of 512, the same bits: 23 to 9 ms in
    a pp 512 prefill of Qwen3-4B and 189 to 67 ms at pp 4096.
  - Below 2048 positions, the decode attention of head_dim 128 with 4 query heads a KV head (Qwen3-4B, Llama 3 8B) runs
    the GQA4 kernel with 64 positions a working split instead of the one-head kernel with 16 splits: 41.9 against 23.4 us
    a layer at 512 positions, decode at pp 512 65.5 -> 68.3 tok/s. The two kernels round in another order: 256 greedy
    tokens after prompts of 1703 and 648 tokens match CPU references for 525 of 525 and 239 of 305 characters (54 and
    34 before), and the perplexity above moved from 9.7319 to 9.7581, within the spread the split count alone gives chunk
    by chunk.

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
