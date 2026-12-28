# Duy Cao

Melbourne, Australia. Building sovereign open-silicon inference infrastructure (Tenstorrent Blackhole custom TTNN kernels and AMD ROCm), bare-metal multi-agent gateways, per-VM OAuth 2.1 MCP servers, and eval-gated retrieval systems.

- **Live Hardware, 51-Model Benchmark Tracker & 12 Optimization Levers:** [ai.duycao.xyz](https://ai.duycao.xyz/)
- **Live Tenstorrent Blackhole `p150a` Catalog (278 Models, Daily Refresh):** [ai.duycao.xyz/tenstorrent/](https://ai.duycao.xyz/tenstorrent/)
- **Pre-Built Blackhole `p150a` Weights & Caches:** [huggingface.co/duycaoxyz](https://huggingface.co/duycaoxyz)

![Fleet Architecture](assets/fleet-architecture.svg)

## Engineering Approach

- **Own the substrate, then accelerate on top of it:** I treat frontier coding agents and local models as force multipliers while owning the full stack underneath: custom Tensix L1 kernels, server hardware topology (EPYC SP3, 8-channel ECC memory bandwidth, PCIe 4.0 lanes, power delivery, thermals), kernel and quantization trade-offs, DMA paths, and production reliability.
- **Engineer under real hardware constraints:** Operating bare-metal local inference forces direct engagement with SRAM/L1 budgets, DRAM streaming bandwidth, KV-cache footprint, prefill vs decode bottlenecks, and watts per token that cloud-only API wrappers abstract away.
- **Verify from first principles:** Every kernel optimization and agent-assisted change is profiled against live hardware baselines and gated by CPU PyTorch parity suites, deterministic tools, golden evals, and automated QA checks.

## Featured Repositories

| Repository | Focus | Key Proof Points |
|---|---|---|
| [muse-glimmer-1.5-p150a](https://github.com/duycaoxyz/muse-glimmer-1.5-p150a) | Custom TTNN LLM + Vision kernels on Blackhole `p150a` | Standalone single-device port of Meta `Muse-Glimmer-1.5-30B-Uncensored` + native 5-layer DFlash2 (`v11`): 96-core 3-way Split-KV FlashGQA, `461.6 GB/s` `x_coop` matmul, **1M** native context on 32 GB, **57.7 tok/s** code / **52.3 tok/s** @ 64K / **743.9 tok/s** `B=32` batched, continuous batching HTTP, on-demand 50L ViT-G/14 vision (`PCC 0.990`), and [HF bundle](https://huggingface.co/duycaoxyz/Muse-Glimmer-1.5-30B-Uncensored-p150a) |
| [tt-hyperflow-h3-1p150](https://github.com/duycaoxyz/tt-hyperflow-h3-1p150) | Single-chip Blackhole joint Video + Stereo Audio DiT | Standalone `1x p150a` (32 GB) `ttnn` runtime for `VideoRebirthAI/hyperflow-h3-flash`: keeps all 102 SVD low-rank projections factored (**14.53 GiB** `bfp8` vs ~29B dense), tile-aligned 3D RoPE, **`PCC 0.9994-0.9999`** vs FP32, live 3 s (`896x512`) and 15 s (`1024x576`) 24 fps video + 32 kHz stereo audio renders |
| [sovereign-ai-stack](https://github.com/duycaoxyz/sovereign-ai-stack) | Bare-metal inference and agent infra | Live Phase 0 Dual-Card serving (`p150a` 1M brain + RX 7900 XTX 6-slot multimodal `Muse-Glimmer-1.5` + smart 7-slot `llm-pool`), Phase 0 to Phase 3b EPYC + Mac Studio EXO roadmap, OAuth 2.1 PKCE MCP, Hermes routing |
| [ai-deployment-playbook](https://github.com/duycaoxyz/ai-deployment-playbook) | Production patterns and QA gates | Runnable FastAPI analyst, medallion SQL data-assurance pipeline, golden RAG evals (`rag-eval`, `hermes-eval`), Playwright multi-viewport QA (`site-qa`), HITL review (`notes-panel`), zero-dep linters |
| [ai-growth-ops](https://github.com/duycaoxyz/ai-growth-ops) | Autonomous CRM and ops pipelines | Telegram MTProto ingestion, DocSend-to-CRM joiner, room priority classifier, Notion/AFFiNE agent sync, unit tests + CI |
| [ai-video-pipeline](https://github.com/duycaoxyz/ai-video-pipeline) | Local 4K launch-film automation | HyperFrames HTML-to-video, audio beat-grid alignment (`video-beatmap`), local ComfyUI Qwen-Image, FaceID verification (`face-check`), SeedVR2 4K upscaling |

## Core Engineering Focus

1. **Custom Open-Silicon Kernels & Runtimes (Tenstorrent Blackhole TTNN):** Authored two standalone single-device Blackhole `p150a` (32 GB) runtimes installing directly on PyPI `ttnn==0.84.0` with no `tt-metal` C++ build tree:
   - **[muse-glimmer-1.5-p150a](https://github.com/duycaoxyz/muse-glimmer-1.5-p150a) (v1 through v11 Uncensored):** Custom L1/DRAM-streaming TTNN engine for `dealignai/Muse-Glimmer-1.5-30B-UNCENSORED-BF16` + 5-layer DFlash2 (`Tree32` + Prompt N-Gram hybrid). Ships `x_coop` `StreamDecodeMatmul` (**461.6 GB/s** on 512 GB/s GDDR6), 96-core 3-way Split-KV FlashGQA + fused Sigmoid Gate (`FastVerifySdpaGateOp`, cutting 16K/64K verify **4.7x / 3.3x** and lifting 64K decode **+76.2%** to **52.3 tok/s**), 48-core `FastRMSNormOp` (`13.79 us`), 100-core `FastAttnPrepKvOp` (`9.68x` vs 36-core), in-kernel `FastHead.topk16` (`1.683 ms` `BFP4`), and direct-stream `prefill_glu_mlp` (**2,842 tok/s** warm 64K prefill). Reaches **1M (`1,048,576`)** native context on 32 GB (`BFP4` global KV, **47.7 tok/s**), **57.7 tok/s** short code (**16/16** clean ATEM tool calling), **743.9 tok/s** aggregate at `B=32` (`48/48` parity), continuous batching HTTP + `POST /v1/prefill` (`6/6` concurrent JSON+SSE at **95.5 tok/s** e2e), and on-demand **50L ViT-G/14 vision** (**0 MB** idle VRAM, `PCC 0.990`, **95.7-98.8 tok/s** multimodal decode).
   - **[tt-hyperflow-h3-1p150](https://github.com/duycaoxyz/tt-hyperflow-h3-1p150):** Standalone `1x p150a` runtime for `VideoRebirthAI/hyperflow-h3-flash` generating joint **24 fps video + 32 kHz stereo audio** (`t2va`) without multi-chip meshes. Keeps all **102 SVD low-rank projections factored** (64-padded for 2 Tensix tiles) across 47 active blocks (**14.53 GiB** `bfp8` / **11.09 GiB** `bfp8_bfp4`), adds on-device `ttnn.embedding` AdaLN gather and load-time permuted tile-aligned 3D RoPE, hits **`PCC = 0.999897`** (dense) / **`0.999413`** (SVD low-rank) vs FP32, and renders live 3.04 s (`896x512`, `4m46s`) and 15.04 s (`1024x576`, `38m14s`) joint audio-video clips end-to-end.
2. **Sovereign Bare-Metal Inference (Live Phase 0 Dual-Card + Phase 1-3b Scale-Out):**
   - **Card B (Tenstorrent Blackhole `p150a`, 32 GB, TB5/USB4):** Boot-enabled 1M-context Hermes main brain on bare-metal `tt-lab-qwen4` (`Qwen4-35B-A3B`, 120 Tensix tiles, **1M BFP8 KV**, MTP <= 262K, 21.1 GB int8 n-gram table, 4 GiB host prefix cache). Measured live at **1350 MHz / 54-60 W / 65 C**: **134.9 tok/s** code, **3,398 tok/s** prefill, **0.21 s** cached TTFT, **102-107 tok/s** live at **187K context**, and **2,348+ completions with zero faults**.
   - **Card A (AMD RX 7900 XTX, 24 GB, OCuLink):** Boot-enabled multimodal (image + video) and 6-slot continuous-batch coding lane on upstream `llama.cpp` (`e922afc`, ROCm 7.2.4, HIP graphs + MMQ MFMA) running `Muse-Glimmer-1.5-30B-Uncensored-Q4_K_M` + Meta INT4 DFlash-2 (`n_max=15`) + `mmproj-Q8_0` (`262K` unified `q4_0` KV, **74.3 tok/s** 1x decode / **2.0x** over non-speculative, **109.1 tok/s** 6x aggregate, **919 tok/s** 6K prefill). Serves Card B's transparent vision bridge and swaps on demand to an 8-service `card-c-tools` specialist stack (STT, TTS, OCR, 0.6B/4B embeddings, vision, reranker + prompt-injection guard, FIM) or `comfyui-c`.
   - **Smart Multi-Card Pool (`llm-pool`, 7 concurrent slots):** Context-, load-, and capability-aware router across both cards (images -> Card A, prompts >160K -> Card B, sticky sessions with >90% A->B overflow, idle Card B priority for single-stream text, bursts #2..#7 to Card A).
3. **Per-VM OAuth 2.1 MCP and Agent Governance:** Isolated Proxmox VMs exposing Streamable-HTTP Remote MCP servers with RFC 9728 discovery, PKCE S256 verification, `realpath` credential denylists, and sandboxed async agent guards.
4. **Eval-Gated Hybrid RAG, Benchmarks, and Automated QA:** SQLite FTS5 BM25 + local GPU vector search via Reciprocal Rank Fusion (19 ms warm query), explicit refusal gates, `rag-eval`/`hermes-eval` suites, Playwright multi-viewport QA (`site-qa`), and [ai.duycao.xyz](https://ai.duycao.xyz/) (51-model Artificial Analysis v2 weekly tracker, 12 inference optimization families, and daily-refreshed 278-model `/tenstorrent/` catalog across 669 HF repos).

![Local Inference Benchmarks](assets/local-benchmarks.svg)

## Sovereign Compute Roadmap (Phase 0 to Phase 3b)

Started with CLI coding agents in Dec 2025, ran a 14B model offline mid-flight in Jan 2026, scaled onto AMD R9700 and dual RX 7900 XTX GPUs on Proxmox by Oct 2026 (8.8x NVMe weight loading and a 91% ROCm idle-power drop from 106 W to 9 W), brought Tenstorrent Blackhole `p150a` into daily production and shipped v1-v11 custom TTNN LLM/vision kernels plus a single-chip joint audio-video DiT runtime in Dec 2026. We are currently in **Phase 0**; **Phase 1** starts Mid Jan 2027.

| Phase | Timeline | Inference Hosts | Accelerators | Inference RAM | Orchestrator |
|---|---|---|---|---|---|
| **Phase 0** | Live now | UM890 Pro (`pve` / CT104) | 1x `p150a` (32 GB) + 1x `7900 XTX` (24 GB) | ~32 to 38 GiB usable (shared 60 GiB host) | Cloud (Gemini 4 Neon) |
| **Phase 1** | Mid Jan 2027 | Dedicated EPYC rig (UM890 inference-free) | 2x `p150a` (64 GB) + 2x `7900 XTX` (48 GB) | ~115 to 120 GiB usable (128 GB ECC) | Cloud (Gemini 4 Neon) |
| **Phase 2** | Feb 2027 | EPYC rig + 1x Mac Studio | Phase 1 + 1x M5 Ultra GPU | EPYC 128 GB + Mac 256 GB (192 GB default / ~220 GB wired) | Local (1x Mac Studio) |
| **Phase 3a** | EPYC expansion | EPYC rig (expanded) + 1x Mac Studio | 4x `p150a` (128 GB) + 2x `7900 XTX` (48 GB) + 1x M5 Ultra GPU | EPYC 256 GB (~240+ GiB usable) + Mac 256 GB | Local (1x Mac Studio) |
| **Phase 3b** | Mac cluster | EPYC rig (expanded) + 2x Mac Studio (EXO) | 4x `p150a` (128 GB) + 2x `7900 XTX` (48 GB) + 2x M5 Ultra GPU | EPYC 256 GB + 2x Mac 512 GB (384 GB default / ~440 GB wired) | Local (2x Mac Studio EXO cluster) |

Full per-phase host breakdowns, EPYC 7532 / Gigabyte MZ32-AR0 BOM, slot-mapping and PSU checklist, and MLX/Tenstorrent model targets live in [sovereign-ai-stack/docs/tenstorrent-epyc-build.md](https://github.com/duycaoxyz/sovereign-ai-stack/blob/main/docs/tenstorrent-epyc-build.md).
