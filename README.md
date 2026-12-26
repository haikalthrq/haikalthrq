# Haikal Thoriq Athaya

**Applied AI & Backend Engineering · Information Retrieval · Evaluation & Developer Tooling**

Informatics Engineering graduate from Universitas Brawijaya (2026), based in Bekasi, Indonesia. I build and evaluate retrieval systems over Indonesian official statistics, full-stack data applications, and self-hosted backend tools—focusing on source grounding, controlled benchmarking, and clear operational boundaries.

[RINGKAS (Live)](https://ringkasdata.com) · [PODES Batu (Live)](https://podesbatu.haikalathaya.cv) · [LinkedIn](https://www.linkedin.com/in/haikalthrq/) · [Email](mailto:haikalthrq@gmail.com)

---

## Live Products

| Product | Description | Links |
| :--- | :--- | :--- |
| **RINGKAS** | Bilingual citation-first RAG platform over the national BPS Web API and 99 verified BPS DKI Jakarta PDF publications, with explicit refusal and controlled retrieval/parsing benchmarks *(private codebase)*. | [Live](https://ringkasdata.com) · [Showcase](https://github.com/haikalthrq/ringkas-showcase) |
| **PODES Batu 2024** | Interactive village-statistics and geospatial IKG analytics portal across 24 villages/urban wards and 36 indicators in Batu, Indonesia, separating true zeros from missing data. | [Live](https://podesbatu.haikalathaya.cv) · [Code](https://github.com/haikalthrq/Website-PODES-Batu-2024) |
| **Pita** | Zero-dependency Node.js + FFmpeg audio transcription app powered by Whisper Large V3 Turbo (chunked uploads up to 200 MiB, ephemeral cleanup, mocked unit tests) *(private codebase, login-protected)*. | [Live](https://pita.haikalathaya.cv) · [Showcase](https://github.com/haikalthrq/pita-showcase) |
| **Kanvas** | Zero-dependency FLUX.2 multi-turn image studio and API gateway with Vision LLM AI Director and 3-account Cloudflare failover *(private codebase, login-protected)*. | [Live](https://kanvas.haikalathaya.cv) · [Showcase](https://github.com/haikalthrq/kanvas-showcase) |

## Selected Public Work

- **[RAG-Thesis](https://github.com/haikalthrq/RAG-Thesis)** — Controlled evaluation of three chunking strategies (`element_based`, `maxmin_semantic`, `recursive`) on Indonesian BPS statistical PDFs using Qwen3 embeddings, ChromaDB, 30 QA pairs, and 416 chunk relevance annotations. · [Evaluation results](https://github.com/haikalthrq/RAG-Thesis/tree/main/results/final/analysis10) · [Audit notes](https://github.com/haikalthrq/RAG-Thesis/blob/main/results/final/analysis10/top1_10_audit_notes.md) · [Sensitivity analysis](https://github.com/haikalthrq/RAG-Thesis/blob/main/results/final/analysis10/matched_26_sensitivity_notes.md)
- **[OpenBill](https://github.com/haikalthrq/OpenBill)** — Zero-dependency PC/VPS monitoring dashboard for AI coding agents tracking token deltas, cache efficiency, plan quotas, and estimated spend with SQLite persistence and unit-tested parsers/auth.
- **[Monke-Bot](https://github.com/haikalthrq/Monke-Bot)** — Privilege-separated Discord control bot for self-hosted Valheim servers using allowlisted `systemd` operations, automated backups, health checks, and CI-verified tests.
- **[TRIAD-Orchestration](https://github.com/haikalthrq/TRIAD-Orchestration)** — Model-agnostic Tri-Agent orchestration framework separating orchestrator, builder, and isolated independent reviewer workflows with automated diff guards and CI testing.

## How I Verify

- **Ground truth before claims:** Build labeled evaluation sets, preserve ambiguous/excluded cases, and audit missing-label sensitivity before comparing retrieval methods.
- **Primary-source grounding & refusal:** Verify statistical figures against official BPS tables/pages and explicitly test abstention when supporting evidence is unavailable.
- **Data semantics & mocked regression tests:** Separate missing values (`N/A`) from real zeros, and verify streaming parsers, failover pools, and auth boundaries with zero-quota mocked test suites.
- **Operational isolation:** Restrict privileged host actions behind allowlisted helpers rather than exposing broad shell or unauthenticated admin surfaces.

## Publication

- Co-author, *"Comparative Analysis of Machine Learning Algorithms for Optimal Decision-Making in Data-Driven Applications,"* **Journal of Information Technology and Computer Science (JITeCS)**, Universitas Brawijaya, 2025. · [DOI `10.25126/jitecs.2025101921`](https://doi.org/10.25126/jitecs.2025101921) · [GARUDA Profile](https://garuda.kemdiktisaintek.go.id/author/view/11132105)

## Core Stack

Python · TypeScript · JavaScript · SQL · FastAPI · React · Node.js · Qdrant · ChromaDB · PostgreSQL · SQLite · Docker · Linux (`systemd`) · GitHub Actions

---

<details>
<summary><strong>Other public work & tooling</strong></summary>

- [System-Monitoring-Dashboard](https://github.com/haikalthrq/System-Monitoring-Dashboard) — Cross-platform Linux/Windows host & Docker metrics over Server-Sent Events (Python stdlib).
- [ai-skillpack-portable](https://github.com/haikalthrq/ai-skillpack-portable) — Backup and restore tooling for coding-agent skills, hooks, and MCP configurations.
- [VPS-Agent](https://github.com/haikalthrq/VPS-Agent) — Self-hosted Linux VPS agent deployment scripts with `systemd` and Discord access controls.
- [Valheim-Narrator](https://github.com/haikalthrq/Valheim-Narrator) — Prototype server-side game-event telemetry pipeline (C# BepInEx + Python + SQLite).
- [roblox-ai-skills](https://github.com/haikalthrq/roblox-ai-skills) — Fork adding Codex & Antigravity adapter paths to upstream Roblox AI skills.

</details>
