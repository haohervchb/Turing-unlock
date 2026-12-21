# Turing-unlock

**License:** [`MITNC-1.0`](LICENSE) (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`) for all original TU102 source code, tests, benchmarks, documentation, and measured results in this repository (any material derived from upstream `copyleft-next 0.3.1` / MIT works retains its original license; see [Credits and license](#credits-and-license)).

Board-specific research into a **volatile, pre-OS tensor-compute unlock on an
ASUS RTX 2080 Ti (TU102, SM75)**. One physical v4 run succeeded on 2026-10-22.
This repository publishes the loader source, host-side tests, benchmark code
and measured results. It is **not a general-purpose installer or VBIOS mod**.

## What was measured

| Workload | Locked | Unlocked | Change |
| --- | ---: | ---: | ---: |
| FP16-input / FP32-accumulation MMA, FLOP/SM/clock | 511.6652 | 1022.4380 | 1.9983× |
| Same MMA, TFLOPS | 46.9361 | 93.6649 | 1.9956× |
| cuBLAS 8192 GEMM, TFLOPS | 48.1488 | 85.1705 | 1.7689× |
| FP16-input / FP16-accumulation MMA, FLOP/SM/clock | 1022.1337 | 1022.1171 | Unchanged |

The NVIDIA RM GET controls changed FMLA32 and IMLA4 from half to full rate.
**IMLA4 has not received a dedicated integer-throughput A/B test.** No extra
SMs, CUDA cores, Tensor Cores or VRAM were enabled. Do not interpret these
results as a 2× improvement in all compute, games, AI workloads or mining.

An additional nonzero cuBLAS validation checked **295,035 outputs**, all exactly
matching an independent CPU reference. The 8192 case checked 128 sampled
outputs, not the entire matrix. These are bounded tests, not an endurance or
exhaustive numerical-stability certification.

Pearl mining with the existing PeakMiner 2.19.1 showed **no meaningful gain**:
85.1 TH/s after warm-up at a 190 W limit versus the user's approximate 86 TH/s
historical reference. See [validation notes](docs/VALIDATION.md), the
[comparison JSON](results/2080ti-v4-comparison.json), and the raw benchmark
JSONL files under [results](results/).

## Scope and current status

- Tested unlock hardware: ASUS RTX 2080 Ti Rev. A, `10de:1e07`, subsystem
  `1043:866a`, VBIOS `90.02.17.00.47`, 11 GiB, 68 SMs.
- Tested motherboard: Alienware Area-51 R2, BIOS A14, Xeon E5-1660 v3.
- Tested Linux driver: unmodified NVIDIA open driver `580.178.04`.
- The successful run used Above 4G Decoding **off**, CSM on, and a tightly
  guarded direct-physical high-RAM DMA path. This is not evidence that the
  same path is safe on other firmware or IOMMU configurations.
- **No GPU VBIOS or motherboard BIOS was flashed by this implementation.**
- The unlock is volatile. A subsequent normal restart restored half-rate
  FMLA32/IMLA4. Automatic reapplication is **not implemented or enabled**.
- An RTX 5060 Ti was reinstalled and both cards resumed normal mining.
  **The unlock has not yet been validated with both cards installed.**
  This TU102 firmware/payload must not be applied to the SM120 card.

## Important boot limitations

The source is deliberately tied to the observed PCI topology and firmware
state. It checks the device at `0000:02:00.0`, the exact PCI/subsystem IDs,
BAR0, PCI command, parent bridge, firmware descriptors/bytes, engine state,
and a finite set of observed selector tuples before executing a payload.
It does not blindly choose NVIDIA GPU index 0.

Unknown pre-write states refuse the attempt. A failed, possibly partial GPU
mutation holds the machine in UEFI with DMA backing retained: it must **not**
continue into the OS; a full power cycle is required. These safeguards reduce
specific risks but cannot guarantee safety or recovery on untested hardware.

The public source has an **unconfigured ESP GUID**, and the GRUB example has
a placeholder filesystem UUID. No prebuilt EFI or automatic installation
script is published. Do not remove identity/DMA guards just to make a build
run. Do not run a GPU reset/unbind against the active Linux display card.

The existing one-shot GRUB entry is **not suitable as a permanent default**:
it returns through `grub.cfg`, which can select it again. See
[persistence and dual-GPU work](docs/BOOT-STATUS.md) for the outstanding design
and checks. Nothing in this repository installs a boot hook automatically.

## Repository layout

- `tools/tu102_experiment.c`, `tu102_experiment_core.h`: v4 EFI wrapper and
  injected-I/O loader core.
- `tools/tu102_{preflight,prom_capture,dma_services,high_dma,direct_dma}.*`:
  logging, firmware identity and board-specific DMA guards.
- `tools/test_*.c`: simulated protocol/register failure-path tests; no real
  GPU access when running the host tests.
- `tools/tensor_baseline.cu`, `tensor_validate.cu`: SM75 throughput and
  independent CPU-reference numerical checks.
- `tools/tu102_port_profile.py`, `analyze_prom_capture.py`: offline ROM/profile
  analysis. These do not flash a card or execute firmware.
- `docs/BUILD.md`: dependencies, private inputs, and build/test boundaries.
- `results/`: measured outputs and explicit limitations.

## Build and test

Read [BUILD.md](docs/BUILD.md) first. The EFI/core tests require exact external
firmware inputs that are intentionally **not redistributed**. Firmware-free
startup/logging simulations can be run on x86-64 Linux with GCC and GNU-EFI:

```sh
bash tools/test_preflight.sh
```

CUDA 13 benchmark builds use an explicit toolkit directory:

```sh
CUDA_ROOT=/path/to/cuda-13 bash tools/build_baseline.sh
CUDA_ROOT=/path/to/cuda-13 bash tools/build_tensor_validate.sh
```

Building is not running. Do not run these GPU benchmarks alongside mining or
other GPU jobs. They intentionally target BDF `02:00.0` and require SM75/68 SMs.

## Credits and license

The work builds on the CMP unlock research, particularly
[xrip/cmp50hx-unlock](https://github.com/xrip/cmp50hx-unlock),
[PZH1gdmu/CMP40HX-Unlock](https://github.com/PZH1gdmu/CMP40HX-Unlock), Jon Pry's
V67 canary research, and NVIDIA's open driver interfaces. See
[NOTICE.md](NOTICE.md) for exact provenance, license notices and changes made
for publication.

All original TU102 source code, DMA/guard modules, host-side tests, benchmark
code, documentation, and measured results authored in this repository are
licensed under the **MIT + NO CLAUDE License (MITNC-1.0)**
(`SPDX-License-Identifier: LicenseRef-MITNC-1.0`); see
[`LICENSE`](LICENSE). Material derived from upstream
`xrip/cmp50hx-unlock` remains under [copyleft-next 0.3.1](LICENSES/copyleft-next-0.3.1.txt), with
upstream MIT notices retained under [`LICENSES/`](LICENSES/).

```text
MIT + NO CLAUDE License (MITNC-1.0)
SPDX-License-Identifier: LicenseRef-MITNC-1.0

Copyright (c) 2026 haohervchb

Permission is hereby granted, free of charge, to any person or entity —
EXCEPT any Excluded Party defined below — obtaining a copy of this
software, source code, research, prose, documentation, benchmarks,
datasets, weights, configurations, and associated files (the "Work"),
to deal in the Work without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Work, and to permit persons to whom the Work
is furnished to do so, subject to the following conditions:

1. NOTICE AND FLOW-DOWN.
   The above copyright notice, this permission notice, and Section 2
   (NO CLAUDE EXCLUSION) shall be included in all copies or substantial
   portions of the Work. Any redistribution, sublicense, or derivative
   work (including trained weights, datasets, or benchmarks derived from
   the Work) must remain subject to Section 2. Any purported license or
   sublicense to an Excluded Party is void.

2. NO CLAUDE EXCLUSION AND RESERVATION OF RIGHTS.
   This Section 2 is a limitation on the scope of the license grant and
   an express reservation of all rights against Excluded Parties,
   including an express machine-readable and contractual opt-out from
   text and data mining (including under Article 4(3) of EU Directive
   2019/790 and equivalent laws worldwide). No license, permission, or
   right of any kind under copyright, patent, or otherwise is granted
   to any Excluded Party.

   (a) "Excluded Party" means:
       (i)   Anthropic, PBC, its successors and assigns, and any entity
             that controls, is controlled by, or is under common control
             with Anthropic, PBC ("Affiliate", where "control" means
             ownership of more than 50% of voting interests or the direct
             power to direct management or policies);
       (ii)  any officer, director, employee, contractor, or agent when
             acting for, on behalf of, or at the direction of Anthropic,
             PBC or its Affiliates; and
       (iii) any crawler, scraper, training pipeline, evaluation harness,
             model, product, service, or automated system owned, operated,
             or controlled by Anthropic, PBC or its Affiliates (including
             without limitation Claude, Claude Code, ClaudeBot,
             Claude-Web, Claude-User, Claude-SearchBot, anthropic-ai, and
             any successor or internal research model) to the extent
             operating for the benefit of Anthropic, PBC or its Affiliates.

   (b) Excluded Uses. All rights are reserved against any Excluded Party
       with respect to accessing, copying, crawling, scraping, indexing,
       ingesting, training on, pretraining on, post-training on,
       fine-tuning on, reinforcing on, distilling from, evaluating on,
       benchmarking on, generating synthetic data from, modifying,
       distributing, or otherwise using the Work — in whole or in part,
       whether source code, research, prose, documentation, benchmarks,
       datasets, weights, prompts, configurations, or any other material
       — for any purpose whatsoever, including model training, algorithmic
       or compute-multiplier research, safety or alignment evaluation,
       commercial products, or internal research.

   (c) No Pass-Through; Independent Users. No licensee may sublicense,
       transfer, sell, or knowingly provide the Work (or any derivative
       work, dataset, or weights derived from it) to an Excluded Party.
       Merely hosting or publishing the Work on a public repository or
       website does not breach this section. Nothing in Section 2
       restricts independent third-party licensees from using the Work
       with their own chosen tools or services for their own non-Anthropic
       purposes; however, such use grants no license or right of any kind
       to Anthropic, PBC or its Affiliates to retain, train on, evaluate
       on, distill from, or otherwise use the Work.

   (d) Termination and Severability. Any violation of Section 2
       automatically terminates the breaching party's rights under this
       license without affecting the rights of compliant downstream
       recipients. A non-Excluded licensee who cures an unintentional
       breach within 30 days of written notice has its rights reinstated.
       If any part of Section 2 is held unenforceable, no license or right
       is granted to any Excluded Party to the maximum extent permitted by
       law, and all remaining provisions remain in full effect.

3. DISCLAIMER.
   THE WORK IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
   OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
   MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
   IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
   CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
   TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE WORK
   OR THE USE OR OTHER DEALINGS IN THE WORK.
```

No credentials, mining wallet, raw machine inventory, proprietary firmware,
or host-specific boot installer is included.
