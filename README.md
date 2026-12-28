# Duy Cao

Melbourne, Australia. I build sovereign open-silicon inference infrastructure on Tenstorrent Blackhole and AMD ROCm, custom TTNN kernels, and local-first multi-agent systems.

Most of my work lives on bare metal: writing Tensix L1 kernels, running dual-card LLM and media pools, and gating every change with parity tests and evals instead of hiding behind cloud APIs.

- **Benchmarks (51 models, 12 optimization levers):** [ai.duycao.xyz](https://ai.duycao.xyz/)
- **Blackhole `p150a` catalog (278 models, daily refresh):** [ai.duycao.xyz/tenstorrent/](https://ai.duycao.xyz/tenstorrent/)
- **Pre-built weights and caches:** [huggingface.co/duycaoxyz](https://huggingface.co/duycaoxyz)

![Fleet Architecture](assets/fleet-architecture.svg)

## Tenstorrent Blackhole runtimes

- **[muse-glimmer-1.5-p150a](https://github.com/duycaoxyz/muse-glimmer-1.5-p150a)** - Standalone single-chip TTNN v11 runtime for `Muse-Glimmer-1.5-30B-Uncensored` + 5-layer DFlash2 on one `p150a` (32 GB). Ships 96-core Split-KV FlashGQA, `461.6 GB/s` `x_coop` matmuls, `1M` native `BFP4` KV, `743.9 tok/s` at `B=32`, 8-slot continuous batching HTTP, and on-demand 50L ViT-G/14 vision ([HF bundle](https://huggingface.co/duycaoxyz/Muse-Glimmer-1.5-30B-Uncensored-p150a)).
- **[tt-hyperflow-h3-1p150](https://github.com/duycaoxyz/tt-hyperflow-h3-1p150)** - Standalone `1x p150a` runtime for `VideoRebirthAI/hyperflow-h3-flash` generating joint 24 fps video and 32 kHz stereo audio. Keeps all 102 SVD low-rank projections factored in `14.53 GiB` `bfp8` (`PCC 0.9994-0.9999` vs FP32).

## Sovereign infrastructure and standards

- **[sovereign-ai-stack](https://github.com/duycaoxyz/sovereign-ai-stack)** - Live Phase 0 dual-card `14-22`-slot `llm-pool` (`RapidTT` `Qwen4-35B-A3B` 524K on `p150a` + 6-slot `rdna-boosts` `Muse Glimmer 1.5` on RX 7900 XTX), stateless `gpu render` engine, per-VM OAuth 2.1 PKCE MCP servers, and the Phase 0 to Phase 3b hardware build guide.
- **[ai-deployment-playbook](https://github.com/duycaoxyz/ai-deployment-playbook)** - Runnable FastAPI agents, eval-gated hybrid RAG, `verify-goal` completion gates, local extraction (`trafilatura`, `markitdown`, `crawl4ai`), UI/prose standards, and zero-dependency QA linters.

## Media and ops pipelines

- **[ai-video-pipeline](https://github.com/duycaoxyz/ai-video-pipeline)** - Centralized stateless `gpu render` (`HyperFrames 0.10.79` + Remotion), RAM-only `/dev/shm` ComfyUI (`NoctQ V4`, `Qwen-Image 2.1`, `Z-Image-Turbo`), dual-card HyperFlow H3 film cuts, beat-grid alignment, and SeedVR2 4K upscaling.
- **[ai-growth-ops](https://github.com/duycaoxyz/ai-growth-ops)** - Telegram MTProto ingestion, DocSend-to-CRM joins, room triage, and Notion/AFFiNE sync.

![Local Inference Benchmarks](assets/local-benchmarks.svg)

## Hardware roadmap

Currently live in **Phase 0** on a single Proxmox node (`p150a` + RX 7900 XTX). **Phase 1** moves all inference onto a dedicated EPYC 7532 rig in Mid Jan 2027 ([full BOM and phase specs](https://github.com/duycaoxyz/sovereign-ai-stack/blob/main/docs/tenstorrent-epyc-build.md)).

| Phase | Timeline | Inference hosts | Accelerators | Orchestrator |
|---|---|---|---|---|
| **Phase 0** | Live now | UM890 Pro (`pve`) | 1x `p150a` (32 GB) + 1x `7900 XTX` (24 GB) | Cloud |
| **Phase 1** | Mid Jan 2027 | Dedicated EPYC 7532 rig (128 GB ECC) | 2x `p150a` (64 GB) + 2x `7900 XTX` (48 GB) | Cloud |
| **Phase 2** | Feb 2027 | EPYC rig + 1x Mac Studio M5 Ultra (256 GB) | Phase 1 + 1x M5 Ultra GPU | Local MLX |
| **Phase 3a** | EPYC expansion | EPYC rig (256 GB ECC) + 1x Mac Studio | 4x `p150a` (128 GB) + 2x `7900 XTX` (48 GB) + 1x M5 Ultra | Local MLX |
| **Phase 3b** | Mac cluster | EPYC rig + 2x Mac Studio (512 GB EXO TB5) | 4x `p150a` + 2x `7900 XTX` + 2x M5 Ultra | Local EXO |
