# Duy Cao

AI and Forward Deployed Engineer in Melbourne, Australia. I build full-stack AI Proof-of-Value systems, eval-gated RAG pipelines, OAuth 2.1 MCP servers, and sovereign open-silicon inference infrastructure (Tenstorrent Blackhole and AMD ROCm).

- **Live AI Proof-of-Value Workbench (FastAPI + React/TS + SSE + Hybrid RAG + Eval Gate):** [ai.duycao.xyz/pov/](https://ai.duycao.xyz/pov/) ([source](https://github.com/duycaoxyz/pov-workbench))
- **Live Hardware and 38-Model Benchmark Tracker:** [ai.duycao.xyz](https://ai.duycao.xyz/)

![Fleet Architecture](assets/fleet-architecture.svg)

## Engineering Approach

- **Own the substrate, then accelerate on top of it:** I treat frontier coding agents and local models as force multipliers while owning the full stack underneath: server hardware topology (EPYC SP3, 8-channel ECC memory bandwidth, PCIe 4.0 lanes, power delivery, thermals), kernel and quantization trade-offs, DMA paths, and production reliability.
- **Engineer under real hardware constraints:** Operating bare-metal local inference forces direct engagement with memory hierarchy, KV-cache footprint, prefill vs decode bottlenecks, and watts per token that cloud-only API wrappers abstract away.
- **Verify from first principles:** Every agent-assisted change is inspected, profiled against live hardware or latency baselines, and gated by deterministic tools, golden eval suites, and automated QA checks so AI accelerates engineering judgment instead of replacing it.

## Featured Repositories

| Repository | Focus | Key Proof Points |
|---|---|---|
| [pov-workbench](https://github.com/duycaoxyz/pov-workbench) | Full-stack AI PoV app ([live demo](https://ai.duycao.xyz/pov/)) | FastAPI, React 19/TypeScript, SSE tool-calling SQL telemetry analyst, FTS5 + 1024-dim vector RAG with refusal gates, live PII redaction, 8-case golden eval runner, Docker + CI |
| [sovereign-ai-stack](https://github.com/duycaoxyz/sovereign-ai-stack) | Bare-metal inference and agent infra | Live Tenstorrent Blackhole `p150a` (`tt-lab-qwen4`, 1M ctx, 134.9 tok/s code, 54-60 W, 2,348+ runs / 0 faults), phased 1x to 4x `p150a` EPYC 800G mesh build, RX 7900 XTX (`Strata-rdna3` at 243.5 tok/s), OAuth 2.1 PKCE MCP, Hermes routing |
| [ai-deployment-playbook](https://github.com/duycaoxyz/ai-deployment-playbook) | Production patterns and QA gates | Runnable FastAPI analyst, medallion SQL data-assurance pipeline, golden RAG evals (`rag-eval`, `hermes-eval`), Playwright multi-viewport QA (`site-qa`), HITL review (`notes-panel`), zero-dep linters |
| [ai-growth-ops](https://github.com/duycaoxyz/ai-growth-ops) | Autonomous CRM and ops pipelines | Telegram MTProto ingestion, DocSend-to-CRM joiner, room priority classifier, Notion/AFFiNE agent sync, unit tests + CI |
| [ai-video-pipeline](https://github.com/duycaoxyz/ai-video-pipeline) | Local 4K launch-film automation | HyperFrames HTML-to-video, audio beat-grid alignment (`video-beatmap`), local ComfyUI Qwen-Image, FaceID verification (`face-check`), SeedVR2 4K upscaling |

## Core Engineering Focus

1. **Rapid Enterprise Proof-of-Value and Data Assurance:** Shipping production-shaped Python (FastAPI, SQLite/SQL) and React/TypeScript apps in days. Deterministic SQL/Python tools compute every metric so LLMs never hallucinate over raw CSVs, backed by Bronze/Silver/Gold data quality checks, PII redaction, and SHA-256 audit trails.
2. **Eval-Gated Hybrid RAG and Automated QA:** SQLite FTS5 BM25 plus 1024-dim local GPU vector search fused via Reciprocal Rank Fusion (19 ms warm query), explicit refusal gates for out-of-scope prompts, golden evaluation sets (`rag-eval`, `hermes-eval`), Playwright checks across 390/768/1440 px (`site-qa`), and split-screen human review (`notes-panel`).
3. **Sovereign Bare-Metal Inference (Tenstorrent Blackhole and AMD ROCm):** Running production agent inference on open silicon without CUDA lock-in:
   - **Live Phase 0 (Tenstorrent Blackhole `p150a`, 32 GiB GDDR6, TB5/USB4):** Sole production local LLM across all Hermes, OpenCode, and subagent lanes using bare-metal `tt-lab-qwen4` (`deef4b23a76e`, 120 Tensix tiles, 1 GiB hugepage DMA, FW `19.17.1.0`, `tt-kmd 2.13.1-pre`) on `Qwen4-35B-A3B` (`fast` BFP4/BFP8 device images, **1M-token BFP8 KV cache**, MTP speculative decoding up to 262K, 21.1 GB int8 n-gram table, 4 GiB host prefix cache). Measured live at **1350 MHz AICLK / 54-60 W / 65 C**: **134.9 tok/s** code, **110.2-117.5 tok/s** prose, **3,398 tok/s** 14K prefill (**3,135 tok/s** at 57K), **0.21 s** cached TTFT (**135.7 tok/s**), and **102-107 tok/s** live overnight agent turns at **187K context** with **zero faults across 2,348+ completions**.
   - **Companion GPU (AMD RX 7900 XTX, 24 GiB, OCuLink):** Unloaded and idle for on-demand ComfyUI image/video generation and local tools. Prior ROCm 7.2.4 LLM baseline measured **232-244 tok/s** code and **144.6 tok/s** at 115K (`Strata-rdna3` + Heretic DFlash2, 256K `int8` KV, elastic GPU vision) and **111-121 tok/s** on `llama.cpp` `rdna-boosts` (`SMX4_L-V2`, 256K `q8_0` KV).
   - **Phased Open-Silicon Scaling (Phase 0 to Phase 2):** Moving from the live `1x p150a` eGPU node to a dedicated **AMD EPYC 7532 + Gigabyte MZ32-AR0** rack build: **Phase 1 (Jan 2027)** adds a second `p150a` (64 GiB VRAM, 4x 800G QSFP-DD cross DACs) and 128 GB 8-channel DDR4-3200 ECC for dual independent cards or QSFP `TP=2` (`Qwen4` full FP8 experts, `Inkling-2-Mini` 2x, 80B-106B MoEs); **Phase 2** scales to **4x `p150a` (128 GiB VRAM, 2x2 QSFP mesh) + 256 GB ECC** for 120B-125B all-in-VRAM VLMs and 220B-397B hybrid MoEs. Full specs and model catalog: [tenstorrent-epyc-build.md](https://github.com/duycaoxyz/sovereign-ai-stack/blob/main/docs/tenstorrent-epyc-build.md).
4. **Per-VM OAuth 2.1 MCP and Agent Governance:** Isolated Proxmox VMs exposing Streamable-HTTP Remote MCP servers with RFC 9728 discovery, PKCE S256 verification, `realpath` credential denylists, and sandboxed async agent guards so teammates bring Claude, Gemini, Cursor, or local models safely.

![Local Inference Benchmarks](assets/local-benchmarks.svg)

## From CLI Agents to Owned Open-Silicon Compute (2025 - 2027)

| Period | Milestone |
|---|---|
| Dec 2025 | Started with Claude Code CLI agents to move past sandboxed browser editors and give agents real filesystem, shell, and verification authority. |
| Jan - Feb 2026 | Ran a 14B model offline mid-flight on a MacBook Pro, then progressed to a VPS and a dedicated mini-PC home server running persistent multi-agent gateways (Hermes) across daily ops and RAG. |
| Jun - Oct 2026 | Bought an AMD Radeon R9700 + eGPU to run `Qwen 3.6 35B-A3B` on real business tasks, then scaled to dual RX 7900 XTX GPUs on Proxmox (solving 8.8x NVMe weight loading and a 91% ROCm idle-power drop from 106 W to 9 W). |
| Nov - Dec 2026 | Shipped live AI PoV app ([ai.duycao.xyz/pov/](https://ai.duycao.xyz/pov/)) and 38-model benchmark tracker ([ai.duycao.xyz](https://ai.duycao.xyz/)), tuned RX 7900 XTX to **243.5 tok/s** on `Strata-rdna3` + DFlash2, then brought **Phase 0 Tenstorrent Blackhole `p150a`** online as the sole production local LLM (`tt-lab-qwen4`, **1M context**, **134.9 tok/s** code, **102-107 tok/s** live at **187K**, **54-60 W**, **2,348+ completions with zero faults**). |
| Jan 2027 (Phase 1) | Rack bring-up of **AMD EPYC 7532** (32c/64t, 128 PCIe 4.0 lanes), **Gigabyte MZ32-AR0**, **128 GB 8-channel DDR4-3200 ECC**, **2x 1200 W ATX 3.1 PSUs**, and **2x Tenstorrent Blackhole `p150a` (64 GiB)** linked by **4x 800G QSFP-DD cross DACs** for independent dual-card serving (`Qwen4` BFP8-expert profile + `Inkling-2-Mini` tool/search lane) and `TP=2` QSFP workloads. |
| 2027 (Phase 2) | Expand rack to **4x Blackhole `p150a` (128 GiB VRAM, 2x2 QSFP mesh) + 256 GB ECC** for 120B-125B all-in-VRAM MoEs and 220B-397B hybrid MoEs, alongside an ordered **Mac Studio M5 Ultra 256 GB** (192 GB usable MLX memory cap). Full BOM and phased roadmap: [tenstorrent-epyc-build.md](https://github.com/duycaoxyz/sovereign-ai-stack/blob/main/docs/tenstorrent-epyc-build.md). |
