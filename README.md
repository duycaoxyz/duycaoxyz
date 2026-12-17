# Duy Cao

Melbourne, Australia. Building sovereign open-silicon inference infrastructure (Tenstorrent Blackhole and AMD ROCm), bare-metal multi-agent gateways, per-VM OAuth 2.1 MCP servers, and eval-gated retrieval systems.

- **Live Hardware and 38-Model Benchmark Tracker:** [ai.duycao.xyz](https://ai.duycao.xyz/)

![Fleet Architecture](assets/fleet-architecture.svg)

## Engineering Approach

- **Own the substrate, then accelerate on top of it:** I treat frontier coding agents and local models as force multipliers while owning the full stack underneath: server hardware topology (EPYC SP3, 8-channel ECC memory bandwidth, PCIe 4.0 lanes, power delivery, thermals), kernel and quantization trade-offs, DMA paths, and production reliability.
- **Engineer under real hardware constraints:** Operating bare-metal local inference forces direct engagement with memory hierarchy, KV-cache footprint, prefill vs decode bottlenecks, and watts per token that cloud-only API wrappers abstract away.
- **Verify from first principles:** Every agent-assisted change is inspected, profiled against live hardware or latency baselines, and gated by deterministic tools, golden eval suites, and automated QA checks so AI accelerates engineering judgment instead of replacing it.

## Featured Repositories

| Repository | Focus | Key Proof Points |
|---|---|---|
| [sovereign-ai-stack](https://github.com/duycaoxyz/sovereign-ai-stack) | Bare-metal inference and agent infra | Live Phase 0 Tenstorrent Blackhole `p150a` + RX 7900 XTX (`tt-lab-qwen4`, 1M ctx, 134.9 tok/s code, 54-60 W, 2,348+ runs / 0 faults), Phase 0 to Phase 3b EPYC + Mac Studio EXO roadmap, OAuth 2.1 PKCE MCP, Hermes routing |
| [ai-deployment-playbook](https://github.com/duycaoxyz/ai-deployment-playbook) | Production patterns and QA gates | Runnable FastAPI analyst, medallion SQL data-assurance pipeline, golden RAG evals (`rag-eval`, `hermes-eval`), Playwright multi-viewport QA (`site-qa`), HITL review (`notes-panel`), zero-dep linters |
| [ai-growth-ops](https://github.com/duycaoxyz/ai-growth-ops) | Autonomous CRM and ops pipelines | Telegram MTProto ingestion, DocSend-to-CRM joiner, room priority classifier, Notion/AFFiNE agent sync, unit tests + CI |
| [ai-video-pipeline](https://github.com/duycaoxyz/ai-video-pipeline) | Local 4K launch-film automation | HyperFrames HTML-to-video, audio beat-grid alignment (`video-beatmap`), local ComfyUI Qwen-Image, FaceID verification (`face-check`), SeedVR2 4K upscaling |

## Core Engineering Focus

1. **Sovereign Bare-Metal Inference (Tenstorrent Blackhole, AMD ROCm, and Apple Silicon):** Running production agent inference on owned hardware without CUDA lock-in:
   - **Live Phase 0 (UM890 Pro single host, Brain + Specialist layout):** Card B (`1x Tenstorrent Blackhole p150a`, 32 GB GDDR6, TB5/USB4) runs bare-metal `tt-lab-qwen4` (`deef4b23a76e`, 120 Tensix tiles, 1 GiB hugepage DMA, FW `19.17.1.0`, `tt-kmd 2.13.1-pre`) on `Qwen4-35B-A3B` (`fast` BFP4/BFP8 images, **1M-token BFP8 KV cache**, MTP to 262K, 21.1 GB int8 n-gram table, 4 GiB host prefix cache) as the sole local LLM brain. Measured live at **1350 MHz AICLK / 54-60 W / 65 C**: **134.9 tok/s** code, **110.2-117.5 tok/s** prose, **3,398 tok/s** 14K prefill (**3,135 tok/s** at 57K), **0.21 s** cached TTFT (**135.7 tok/s**), and **102-107 tok/s** live overnight agent turns at **187K context** with **zero faults across 2,348+ completions**. Card A (`1x Sapphire RX 7900 XTX`, 24 GB, OCuLink) runs resident `card-c-tools` specialists (Whisper STT, Kokoro TTS, PaddleOCR, Qwen3-Embedding, MiniCPM-V 4.6 vision) and stops on demand for `comfyui-c` media or `llm-card-a` (prior `Strata-rdna3` + DFlash2 baseline measured **232-244 tok/s** code and **144.6 tok/s** at 115K). Cloud orchestration runs on Gemini 4 Neon.
   - **Phase 1 to Phase 3b Scaling:** Moving off the single UM890 host into a dedicated **AMD EPYC 7532 + Gigabyte MZ32-AR0** 4-card inference rig in Mid Jan 2027 (`2x p150a` 800G QSFP-DD mesh + `2x RX 7900 XTX` + 128 GB 8-channel ECC), achieving cloud-independent local orchestration in Feb 2027 with a **Mac Studio M5 Ultra 256 GB**, then expanding to **6 cards on EPYC** (`4x p150a` 2x2 mesh + `2x 7900 XTX` + 256 GB ECC) and a **2x Mac Studio EXO cluster** (`512 GB` unified memory over TB5 RDMA). Full BOM, host specs, and model catalog: [tenstorrent-epyc-build.md](https://github.com/duycaoxyz/sovereign-ai-stack/blob/main/docs/tenstorrent-epyc-build.md).
2. **Per-VM OAuth 2.1 MCP and Agent Governance:** Isolated Proxmox VMs exposing Streamable-HTTP Remote MCP servers with RFC 9728 discovery, PKCE S256 verification, `realpath` credential denylists, and sandboxed async agent guards so teammates bring Claude, Gemini, Cursor, or local models safely.
3. **Eval-Gated Hybrid RAG and Automated QA:** SQLite FTS5 BM25 plus 1024-dim local GPU vector search fused via Reciprocal Rank Fusion (19 ms warm query), explicit refusal gates for out-of-scope prompts, golden evaluation sets (`rag-eval`, `hermes-eval`), Playwright checks across 390/768/1440 px (`site-qa`), and split-screen human review (`notes-panel`).
4. **Deterministic Data Pipelines and Tool-Calling Systems:** Python (FastAPI, SQLite/SQL) backends where deterministic SQL and Python tools compute every metric instead of letting LLMs guess over raw data, backed by Bronze/Silver/Gold data quality checks, PII redaction, and SHA-256 audit trails.

![Local Inference Benchmarks](assets/local-benchmarks.svg)

## Sovereign Compute Roadmap (Phase 0 to Phase 3b)

The hardware progression started in Dec 2025 with CLI coding agents, moved through an offline 14B model on a MacBook Pro and a home mini-PC in early 2026, scaled onto AMD R9700 and dual RX 7900 XTX GPUs on Proxmox by Oct 2026 (solving 8.8x NVMe weight loading and a 91% ROCm idle-power drop from 106 W to 9 W), and reached live Tenstorrent Blackhole `p150a` serving in Dec 2026. We are currently in **Phase 0**; **Phase 1** starts Mid Jan 2027.

| Phase | Timeline | Inference Hosts | Accelerators | Inference RAM | Orchestrator |
|---|---|---|---|---|---|
| **Phase 0** | Live now | UM890 Pro (`pve` / CT104) | 1x `p150a` (32 GB) + 1x `7900 XTX` (24 GB) | ~32 to 38 GiB usable (shared 60 GiB host) | Cloud (Gemini 4 Neon) |
| **Phase 1** | Mid Jan 2027 | Dedicated EPYC rig (UM890 inference-free) | 2x `p150a` (64 GB) + 2x `7900 XTX` (48 GB) | ~115 to 120 GiB usable (128 GB ECC) | Cloud (Gemini 4 Neon) |
| **Phase 2** | Feb 2027 | EPYC rig + 1x Mac Studio | Phase 1 + 1x M5 Ultra GPU | EPYC 128 GB + Mac 256 GB (192 GB default / ~220 GB wired) | Local (1x Mac Studio) |
| **Phase 3a** | EPYC expansion | EPYC rig (expanded) + 1x Mac Studio | 4x `p150a` (128 GB) + 2x `7900 XTX` (48 GB) + 1x M5 Ultra GPU | EPYC 256 GB (~240+ GiB usable) + Mac 256 GB | Local (1x Mac Studio) |
| **Phase 3b** | Mac cluster | EPYC rig (expanded) + 2x Mac Studio (EXO) | 4x `p150a` (128 GB) + 2x `7900 XTX` (48 GB) + 2x M5 Ultra GPU | EPYC 256 GB + 2x Mac 512 GB (384 GB default / ~440 GB wired) | Local (2x Mac Studio EXO cluster) |

Full per-phase host breakdowns, EPYC 7532 / Gigabyte MZ32-AR0 BOM, slot-mapping and PSU checklist, and MLX/Tenstorrent model targets live in [sovereign-ai-stack/docs/tenstorrent-epyc-build.md](https://github.com/duycaoxyz/sovereign-ai-stack/blob/main/docs/tenstorrent-epyc-build.md).
