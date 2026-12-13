# Duy Cao

AI and Forward Deployed Engineer in Melbourne, Australia. I build full-stack AI Proof-of-Value systems, eval-gated RAG pipelines, OAuth 2.1 MCP servers, and sovereign open-silicon inference infrastructure (AMD ROCm and Tenstorrent Blackhole).

- **Live AI Proof-of-Value Workbench (FastAPI + React/TS + SSE + Hybrid RAG + Eval Gate):** [ai.duycao.xyz/pov/](https://ai.duycao.xyz/pov/) ([source](https://github.com/duycaoxyz/pov-workbench))
- **Live Hardware and 38-Model Benchmark Tracker:** [ai.duycao.xyz](https://ai.duycao.xyz/)

![Fleet Architecture](assets/fleet-architecture.svg)

## Featured Repositories

| Repository | Focus | Key Proof Points |
|---|---|---|
| [pov-workbench](https://github.com/duycaoxyz/pov-workbench) | Full-stack AI PoV app ([live demo](https://ai.duycao.xyz/pov/)) | FastAPI, React 19/TypeScript, SSE tool-calling SQL telemetry analyst, FTS5 + 1024-dim vector RAG with refusal gates, live PII redaction, 8-case golden eval runner, Docker + CI |
| [sovereign-ai-stack](https://github.com/duycaoxyz/sovereign-ai-stack) | Bare-metal inference and agent infra | Dual RX 7900 XTX (`Strata-rdna3` + DFlash2 at 244 tok/s, `rdna-boosts` Q8_0 KV), custom EPYC + 2x Tenstorrent Blackhole `p150a` 800G mesh rig, OAuth 2.1 PKCE MCP, Hermes routing |
| [ai-deployment-playbook](https://github.com/duycaoxyz/ai-deployment-playbook) | Production patterns and QA gates | Runnable FastAPI analyst, medallion SQL data-assurance pipeline, golden RAG evals (`rag-eval`, `hermes-eval`), Playwright multi-viewport QA (`site-qa`), HITL review (`notes-panel`), zero-dep linters |
| [ai-growth-ops](https://github.com/duycaoxyz/ai-growth-ops) | Autonomous CRM and ops pipelines | Telegram MTProto ingestion, DocSend-to-CRM joiner, room priority classifier, Notion/AFFiNE agent sync, unit tests + CI |
| [ai-video-pipeline](https://github.com/duycaoxyz/ai-video-pipeline) | Local 4K launch-film automation | HyperFrames HTML-to-video, audio beat-grid alignment (`video-beatmap`), local ComfyUI Qwen-Image, FaceID verification (`face-check`), SeedVR2 4K upscaling |

## Core Engineering Focus

1. **Rapid Enterprise Proof-of-Value and Data Assurance:** Shipping production-shaped Python (FastAPI, SQLite/SQL) and React/TypeScript apps in days. Deterministic SQL/Python tools compute every metric so LLMs never hallucinate over raw CSVs, backed by Bronze/Silver/Gold data quality checks, PII redaction, and SHA-256 audit trails.
2. **Eval-Gated Hybrid RAG and Automated QA:** SQLite FTS5 BM25 plus 1024-dim local GPU vector search fused via Reciprocal Rank Fusion (19 ms warm query), explicit refusal gates for out-of-scope prompts, golden evaluation sets (`rag-eval`, `hermes-eval`), Playwright checks across 390/768/1440 px (`site-qa`), and split-screen human review (`notes-panel`).
3. **Sovereign Bare-Metal Inference (Open-Silicon Portability):** Dual AMD RX 7900 XTX GPUs running `Qwen4-35B-A3B` on ROCm 7.2.4 without proprietary CUDA lock-in:
   - **Card A (Interactive + Vision):** `llama.cpp` `rdna-boosts` (`SMX4_L-V2`, 256K unified context, `q8_0` KV cache, Q8_0 vision projector) at **111-121 tok/s short** and **88.4 tok/s at 65K**.
   - **Card B (Coding + Worker Pool):** `Strata-rdna3` + Heretic-distilled DFlash2 + elastic GPU vision (`strata-vision-hip`, 256K `int8` KV, 100% VRAM resident) at **232-244 tok/s code (74% acceptance)**, **144.6 tok/s at 115K**, **5,342 tok/s prefill**, and **220.2 tok/s 3-concurrent aggregate**.
4. **Per-VM OAuth 2.1 MCP and Agent Governance:** Isolated Proxmox VMs exposing Streamable-HTTP Remote MCP servers with RFC 9728 discovery, PKCE S256 verification, `realpath` credential denylists, and sandboxed async agent guards so teammates bring Claude, Gemini, Cursor, or local models safely.

![Local Inference Benchmarks](assets/local-benchmarks.svg)

## From CLI Agents to Owned Open-Silicon Compute (2025 - 2027)

| Period | Milestone |
|---|---|
| Dec 2025 | Started with Claude Code CLI agents to move past sandboxed browser editors and give agents real filesystem, shell, and verification authority. |
| Jan - Feb 2026 | Ran a 14B model offline mid-flight on a MacBook Pro, then progressed to a VPS and a dedicated mini-PC home server running persistent multi-agent gateways (Hermes) across daily ops and RAG. |
| Jun - Oct 2026 | Bought an AMD Radeon R9700 + eGPU to run `Qwen 3.6 35B-A3B` on real business tasks, then scaled to dual RX 7900 XTX GPUs on Proxmox (solving 8.8x NVMe weight loading and a 91% ROCm idle-power drop from 106 W to 9 W). |
| Nov - Dec 2026 | Shipped live AI PoV app ([ai.duycao.xyz/pov/](https://ai.duycao.xyz/pov/)), 38-model benchmark tracker ([ai.duycao.xyz](https://ai.duycao.xyz/)), and tuned Card B to **244 tok/s** on `Strata-rdna3` + DFlash2. Ordered a dedicated bare-metal open-silicon server: **AMD EPYC 7532** (32c/64t, 128 PCIe 4.0 lanes), **Gigabyte MZ32-AR0**, **128 GB 8-channel DDR4-3200 ECC**, **2x 1200 W ATX 3.1 PSUs**, and **2x Tenstorrent Blackhole `p150a` (64 GB)** linked by **4x 800G QSFP-DD cross DACs**. |
| Q1 2027 | Bring-up of the EPYC + Tenstorrent Blackhole `p150a` open-source mesh stack (`TT-Metalium` / `tt-vllm`, expandable to 4x cards) plus an ordered **Mac Studio M5 Ultra 256 GB** (192 GB usable MLX memory cap). Full BOM and build notes: [tenstorrent-epyc-build.md](https://github.com/duycaoxyz/sovereign-ai-stack/blob/main/docs/tenstorrent-epyc-build.md). |
