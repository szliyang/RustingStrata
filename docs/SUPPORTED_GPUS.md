# Supported GPUs

Every GPU that has run RustingStrata, what was tested on it, and by whom. "Tested" means a person ran it on that card;
"compiles" means the source builds for that architecture but nobody has run it there. Numbers are from
`rustingstrata bench` on `Qwen3.6-35B-A3B-UD-Q2_K_XL.gguf` unless the row says otherwise, and are only comparable within one
row.

## Tested

| GPU | Arch | Backend | Status | Tested by | Notes |
| --- | --- | --- | --- | --- | --- |
| NVIDIA RTX 3060 12 GB | Ampere, sm_86 | CUDA | Reference, full test suite passes | maintainer | pp 4096 prefill ~1570 tok/s, decode ~108 tok/s (MTP on, all but ~1% of expert reads hit the GPU cache). Int8 tensor-core GEMM. |
| NVIDIA RTX 3060 12 GB | Ampere, sm_86 | Vulkan | Full test suite passes | maintainer | Cooperative matrices (f16 and int8). Prefill is slower than CUDA. |
| NVIDIA Tesla V100-SXM2 32 GB | Volta, sm_70 | CUDA | Runs, parity measured | TheBrutalX | `m8n8k4` tensor cores, no int8 GEMM (f16 GEMM instead), no `cp.async`. Needs the CUDA 12.x NVRTC (CUDA 13 dropped sm_70). Bring-up: pp 512 836 tok/s, decode 116 tok/s. See [V100-results.md](V100-results.md). |
| NVIDIA Tesla V100-SXM2 32 GB | Volta, sm_70 | Vulkan | Runs, parity measured | TheBrutalX | No cooperative matrices, so the `_dp` kernels run. pp 4096 prefill ~1400 tok/s, decode ~110 tok/s. The f16 GEMM input conversion truncates on this driver; run the kernel tests with `STRATA_VK_F16_TRUNC=1` there. |
| AMD Radeon VII (Vega 20) | GCN5, wave64 | Vulkan | Runs | masanork (PR #5) | RADV Mesa 26.0.8. Each 64-lane subgroup runs as two logical 32-lane warps. See [AMD.md](AMD.md). |
| AMD Radeon RX 9070 XT | RDNA 4 | Vulkan | Runs, known issues | user reports | Linux (RADV) and Windows (AMD driver). See [AMD.md](AMD.md) for the issues and what to send. |
| NVIDIA Turing card | Turing, sm_75 | CUDA | Runs | x-Pepsy (PR #6) | `m16n8k8` tensor cores, no int8 GEMM, 64 KB shared memory (16-key prefill tile at head_dim 256). The GPU model was not recorded in the PR. |
| NVIDIA GeForce GTX 1660 SUPER 6 GB | Turing, sm_75 (TU116, no tensor cores) | CUDA | Runs | PedroRossi | CUDA-core FMA for the f16 prefill GEMM and the prefill attention (`MMA_FMA`, on by default for Turing cards without tensor cores; `STRATA_GEMM_TC=1` keeps `m16n8k8`). `bench --prompt-file` on real text (prose and code), pp 4096 / 16384: prefill 214 / 162 tok/s against 103 / 88 with `m16n8k8`, decode 50.0 / 44.2 tok/s either way (MTP off, `--ctx 32768`, 2,494 of 10,240 experts resident). MTP 1-4 measured slower than off here. Driver 550.163.01, NVRTC 12.4, GPU clocks locked at 1200 MHz. |
| NVIDIA GeForce GTX 1660 SUPER 6 GB | Turing, sm_75 (TU116) | Vulkan | Runs | PedroRossi | No cooperative matrices, so the `_dp` kernels run. Same real-text bench: prefill 274 / 188 tok/s, decode 38.0 / 33.6 tok/s (GPU clocks locked at 1200 MHz). |
| NVIDIA GeForce GTX 1650 Max-Q 4 GB | Turing, sm_75 (TU117, no tensor cores) | CUDA | Runs, parity measured | keylimesoda | `MMA_FMA` with `__dp4a` int8 prefill GEMM and `fma.rn.f16x2` prefill attention. `Qwen3.6-35B-A3B-UD-Q4_K_XL.gguf`, `--ctx 131072 --kv-quant q4 --mtp 0`, real code+docs prompt, pp 4096 / 16384 / 32768: prefill 420.1 / 332.7 / 254.9 tok/s (vs 191.5 / 149.1 / 115.4 with f16 `MMA_FMA`, 113.1 / 95.7 with `m16n8k8`), decode 17.9 / 17.4 / 16.3 tok/s (35 W TDP, 29 of 10,240 experts resident). Driver 620.70.06, NVRTC 13.4. |
| NVIDIA A100-SXM4 80 GB | Ampere, sm_80 | CUDA | Full test suite passes | yugt | pp 4096 prefill 6203 tok/s, decode 174 tok/s (MTP off, whole model in VRAM). See [datacenter-nvidia-results.md](datacenter-nvidia-results.md). Calibrated in a later job: decode 280 tok/s with MTP 1, 174 with `--mtp 0`. |
| NVIDIA A100-SXM4 80 GB | Ampere, sm_80 | Vulkan | Full test suite passes with `--test-threads=1`; default parallel runs can hang in `vkDestroyDevice` on this driver ([details](datacenter-nvidia-results.md#2026-11-10--parallel-tests-can-hang-in-vkdestroydevice-on-this-driver)) | yugt | Cooperative matrices (f16 and int8). pp 4096 prefill 5589 tok/s, decode 132 tok/s. Calibrated in a later job: decode 234 tok/s with MTP 2, 118 with `--mtp 0`. |
| NVIDIA A30 24 GB | Ampere, sm_80 | CUDA | Full test suite passes | yugt | pp 4096 prefill 3544 tok/s, decode 132 tok/s. Calibrated in a later job: decode 193 tok/s with MTP 1, 132 with `--mtp 0`. |
| NVIDIA A30 24 GB | Ampere, sm_80 | Vulkan | Full test suite passes with `--test-threads=1`; default parallel runs can hang in `vkDestroyDevice` on this driver ([details](datacenter-nvidia-results.md#2026-11-10--parallel-tests-can-hang-in-vkdestroydevice-on-this-driver)) | yugt | Cooperative matrices (f16 and int8). pp 4096 prefill 3326 tok/s, decode 104 tok/s. Calibrated in a later job: decode 162 tok/s with MTP 2, 108 with `--mtp 0`. |
| NVIDIA L40S 48 GB | Ada, sm_89 | CUDA | Full test suite passes | yugt | pp 4096 prefill 9030 tok/s, decode 213 tok/s. Calibrated in a later job: decode 407 tok/s with MTP 2, 214 with `--mtp 0`. |
| NVIDIA L40S 48 GB | Ada, sm_89 | Vulkan | Full test suite passes | yugt | Cooperative matrices (f16 and int8). pp 4096 prefill 8571 tok/s, decode 185 tok/s. Calibrated in a later job: decode 317 tok/s with MTP 2, 197 with `--mtp 0`. |
| NVIDIA H100 NVL 94 GB, H100 80 GB | Hopper, sm_90 | CUDA | Full test suite passes | yugt | pp 4096 prefill 9131 tok/s, decode 246 tok/s (H100 NVL). Calibrated in a later job on an H100 80 GB: decode 498 tok/s with MTP 2, 265 with `--mtp 0`. |
| NVIDIA H100 NVL 94 GB, H100 80 GB | Hopper, sm_90 | Vulkan | Full test suite passes | yugt | Cooperative matrices (f16 and int8). pp 4096 prefill 6428 tok/s, decode 192 tok/s (H100 NVL). Calibrated in a later job on an H100 80 GB: decode 363 tok/s with MTP 2, 216 with `--mtp 0`. |
| NVIDIA Tesla P40 24 GB | Pascal, sm_61 (GP102) | CUDA | Runs, parity measured | szliyang | `MMA_FMA` (CUDA-core FMA; Pascal has no `mma`) with the native `__dp4a` prefill GEMM; 48 KB of shared memory a block, so the head_dim 256 prefill tile runs at 16 keys without row padding (8 with the rotated V cache of `--kv turbo*`, which adds a 4 KB tile) and the head_dim 256 decode loads K/V through registers. Driver 550.120, NVRTC 12.4 (CUDA 13 dropped Pascal). Xeon E5-2690 v2, CUDA graphs on, on v1.5.1. `Qwen3.6-35B-A3B-UD-Q2_K_XL.gguf` (all 10,240 experts resident): pp 512 / 4096 / 16384 prefill 1042.0 / 1329.0 / 915.0 tok/s, decode 66.0 / 62.6 / 58.4 tok/s. `Qwen3-4B-Instruct-2507-Q4_K_M.gguf`: pp 512 / 4096 / 16384 prefill 1370.5 / 1068.2 / 531.8 tok/s, decode 68.3 / 56.5 / 39.9 tok/s; perplexity 9.7581 against 9.6786 on the CPU reference (9.7319 with the one-head decode kernel that ran below 2048 positions before) and 9.7285 on the RTX 2060 SUPER's tensor cores. `Qwen3.5-4B-Q4_K_M.gguf` (head_dim 256): pp 512 / 4096 / 16384 prefill 1366.2 / 1290.8 / 961.1 tok/s, decode 64.4 / 61.9 / 57.0 tok/s; perplexity 8.5125 against 8.4752 on the CPU reference and 8.5106 on the RTX 2060 SUPER's tensor cores. 32 greedy tokens of both dense models match the CPU token for token. Decode was 34 to 38 tok/s, about 0.7 ms a layer whatever the model: the GEMV kernels reached ~108 GB/s of the card's 317 GB/s. Two causes, both fixed on Pascal only (`STRATA_PASCAL`): the kernels read the pre-quantized int8 x from global memory, and the Q4_K, Q5_K and Q6_K reads of a lane ask for a cache line that is still filling several times. They now copy x to shared memory first (`stage_xq`) and request each weight byte once (`QS<T>::get_fast`), which leaves the sums bit-identical to the upstream kernels; on the dense matrices that is 2.3x on Q4_K (19456 x 2560: 301 to 131 us), 2.0x on Q5_K and 2.2x on Q6_K. Decode is now 58 to 66 tok/s. Prefill at pp 4096 (Qwen3-4B) and pp 16384 (Qwen3.5-4B) was about a quarter of the RTX 2060 SUPER's: the P * V step of the prefill attention ran on f16x2 instructions, which issue one warp instruction per 128 cycles on this card, 1/64 of an FFMA. It now rounds the softmax weights to f16, as the tensor cores do, and accumulates in FP32 (`o8` in `attn_prefill_t`, Pascal only): pp 4096 prefill went from 237 to 815 tok/s on Qwen3-4B and from 669 to 1204 tok/s on Qwen3.5-4B. The P * V loop of the same kernel was also fully unrolled, 53 KB of straight-line code a tile that the instruction cache of this card cannot hold; the key pairs of a tile now go through one loop body (Pascal only, the same bits), and pp 16384 prefill went from 333 to 526 tok/s on Qwen3-4B, from 776.5 to 960.5 on Qwen3.5-4B and from 710 to 915 on Qwen3.6-35B-A3B. `rms_norm` then took 128 (256) threads for rows of at most 128 (256) values instead of 512 (Pascal only, the same bits): the per-head Q and K norms of Qwen3 had run three quarters of a block idle, and `rms_norm` fell from 23 to 9 ms in a pp 512 prefill of Qwen3-4B and from 189 to 67 ms at pp 4096, which took pp 512 / 4096 / 16384 prefill to 1370.5 / 1068.2 / 531.8 tok/s. Below 2048 positions the decode attention of head_dim 128 with 4 query heads a KV head (Qwen3-4B, Llama 3 8B) now runs the GQA4 kernel with 64 positions a working split instead of the one-head kernel with 16 splits (Pascal only): 41.9 against 23.4 us a layer at 512 positions, decode at pp 512 65.5 -> 68.3 tok/s. The two kernels round in another order: 256 greedy tokens after prompts of 1703 and 648 tokens match CPU references for 525 of 525 and 239 of 305 characters (54 and 34 before), and the perplexity above moved from 9.7319 to 9.7581, within the spread that the split count alone gives chunk by chunk. First kernel compile 3m36s on this CPU. |

## Compiles, not run

| GPU class | Arch | Backend | What is checked |
| --- | --- | --- | --- |
| Turing | sm_75 | CUDA | `cargo test` compiles the whole source with NVRTC for sm_75, with and without `MMA_FMA` (`nvrtc_compiles_full_source_for_sm75`). |
| Volta | sm_70 | CUDA | Same with an NVRTC 12.x (`nvrtc_compiles_full_source_for_sm70`); skipped on CUDA 13. |

## Not supported

| GPU | Why |
| --- | --- |
| Intel Arc | Vulkan driver has no `shaderFloat64`. |
| NVIDIA Maxwell and older (CUDA) | The int8 prefill GEMM needs `__dp4a` (sm_61+). Pascal (sm_61) runs the CUDA-core path; see the Tested table. |
| NVIDIA Pascal (Vulkan) | The driver reports no `shaderFloat16` (NVIDIA opens it from Volta on); the kernels read f16. |
| GPUs without Vulkan 1.3 and subgroup size 32 or 64 | The Vulkan backend needs both. |

## Architecture tiers (CUDA)

| Arch | Matrix multiply | Int8 GEMM | Async copy | Shared memory per block |
| --- | --- | --- | --- | --- |
| sm_80 and newer | `mma.m16n8k16` | yes | `cp.async` | 100 KB or more |
| sm_75 | `mma.m16n8k8` (two steps per k16); cards without tensor cores (TU116/TU117: the GTX 16 series, MX450/MX550, T400-T2000, CMP 30HX) take `MMA_FMA` with native `__dp4a` int8 prefill GEMM (IQ2_XS and IQ2_S included) and `fma.rn.f16x2` prefill attention. `STRATA_GEMM_FMA=1` selects that path on any sm_75 card, `STRATA_NO_DP4A=1` keeps f16 GEMMs, `STRATA_GEMM_TC=1` keeps `m16n8k8` | `__dp4a` on TU11x (`MMA_FMA`), no on tensor-core sm_75 | register copy | 64 KB |
| sm_70 | `mma.m8n8k4` (`GEMM_TC`), or CUDA-core FMA with `STRATA_GEMM_FMA=1` | no | register copy | 96 KB opt-in |
| sm_61 | `MMA_FMA` always (no tensor cores, no `mma`) | `__dp4a` | register copy | 48 KB; the head_dim 256 prefill tile runs at 16 keys without row padding |

## Add your GPU

Open an issue or PR that adds a row. Please send:

1. The first lines of output (`cuda device ...` or `vulkan: ...`), which name the GPU, driver and capabilities.
2. `rustingstrata bench --model <gguf> --gpu --pp 512,4096 --tg 128 --reps 3` and the model file name.
3. `cargo test --release` result (or the failing test names), and `rustingstrata check --backend vulkan --model <gguf>` for
   Vulkan.
4. Anything that failed: the exact error text.

Mark rows "Tested" only for cards you ran yourself.
