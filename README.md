<!--
  Visual profile README draft v6 for haikalthrq: portfolio landing page.
  Hero poster, then alternating product sections with live screenshots,
  verification method, selected public work, publication, and contact.
  Screenshots captured 31 Dec 2026. Assets are self-hosted in ./assets.
-->

<p align="center">
  <img src="./assets/poster.svg" alt="Haikal Thoriq Athaya, AI Evaluation and QA. Retrieval systems over Indonesian official statistics, transcription, image generation, and agent-built software. Live screenshot of RINGKAS answering a question about DKI Jakarta open unemployment rate with a verified claim, five citations, and a source fact panel." width="100%">
</p>

<p align="center">
  <a href="https://ringkasdata.com"><strong>Live: RINGKAS</strong></a> ·
  <a href="https://podesbatu.haikalathaya.cv"><strong>PODES Batu</strong></a> ·
  <a href="https://pita.haikalathaya.cv"><strong>Pita</strong></a> ·
  <a href="https://kanvas.haikalathaya.cv"><strong>Kanvas</strong></a> ·
  <a href="https://www.linkedin.com/in/haikalthrq/">LinkedIn</a> ·
  <a href="mailto:haikalthrq@gmail.com">Email</a>
</p>

---

## About

Informatics Engineering graduate from Universitas Brawijaya (2026), based in Bekasi, Indonesia. I build and evaluate AI systems where a wrong answer has a cost: retrieval over official statistics, transcription, and image generation. My part of the work is specification, ground truth, evaluation, and release decisions. Coding agents write much of the implementation; I verify what they produce against primary sources, controlled benchmarks, and scheduled live QA before anything is called done.

| | |
|---|---|
| **Focus** | AI evaluation & QA, retrieval systems, data applications |
| **Currently** | RINGKAS, verified Q&A over Indonesian official statistics |
| **Background** | Data Science Intern, BPS Kota Batu (2025) |
| **Stack** | Python · TypeScript · FastAPI · React · Node.js · Qdrant · PostgreSQL · Docker · Linux |

---

## 01 · RINGKAS

<table>
<tr>
<td width="58%">
<a href="https://ringkasdata.com"><img src="./assets/ringkas.svg" alt="RINGKAS live answer view with verified claim, citation chips, and source fact panel" width="100%"></a>
</td>
<td width="42%">

**Citation-first RAG over official BPS statistics.**

Every number in an answer is bound to a table cell, a quoted passage, or a BPS Web API value. When the evidence is not there, the system refuses instead of estimating.

- 109 BPS publications indexed (99 DKI Jakarta + 10 Malang), plus national BPS Web API
- Answer status labels: answered, partly answered, not found
- Source panel with PDF page preview and verified table facts
- Controlled benchmarks for parsing, chunking, and embedding selection

[Try it live](https://ringkasdata.com) · [Showcase and evaluation](https://github.com/haikalthrq/ringkas-showcase)

</td>
</tr>
</table>

## 02 · PODES Batu 2024

<table>
<tr>
<td width="42%">

**Village statistics for BPS Kota Batu.**

A public dashboard built during my internship at BPS Kota Batu, covering the 2024 Village Potential Statistics across the whole city.

- 24 villages and urban wards, 36 indicators
- Choropleth map, ranking and distribution charts
- Missing data is kept separate from true zeros
- CSV and Excel export

[Open the dashboard](https://podesbatu.haikalathaya.cv) · [Source code](https://github.com/haikalthrq/Website-PODES-Batu-2024)

</td>
<td width="58%">
<a href="https://podesbatu.haikalathaya.cv"><img src="./assets/podes.svg" alt="PODES Batu geospatial map with choropleth of 24 villages" width="100%"></a>
</td>
</tr>
</table>

## 03 · Pita

<table>
<tr>
<td width="58%">
<a href="https://pita.haikalathaya.cv"><img src="./assets/pita.svg" alt="Pita transcription interface, audio to text" width="100%"></a>
</td>
<td width="42%">

**Audio transcription that cleans up after itself.**

Upload or record, get an editable transcript with subtitles. Files are ephemeral and deleted after processing.

- Whisper Large V3 Turbo
- Chunked uploads up to 200 MiB
- TXT, SRT, and VTT export
- Mocked regression tests, scheduled live QA

[Open Pita](https://pita.haikalathaya.cv) · [Showcase](https://github.com/haikalthrq/pita-showcase)

</td>
</tr>
</table>

## 04 · Kanvas

<table>
<tr>
<td width="42%">

**Multi-turn image studio with an AI Director.**

A vision model plans each revision before generation, and the gateway fails over across accounts when one is exhausted.

- FLUX.2 generation and editing
- Reference images and revision history
- Multi-account failover
- Scheduled QA with a hard cap of one generation per run

[Open Kanvas](https://kanvas.haikalathaya.cv) · [Showcase](https://github.com/haikalthrq/kanvas-showcase)

</td>
<td width="58%">
<a href="https://kanvas.haikalathaya.cv"><img src="./assets/kanvas.svg" alt="Kanvas image studio with a generated wooden coffee shop in fog" width="100%"></a>
</td>
</tr>
</table>

---

## How I verify

1. **Ground truth first.** Evaluation cases are built from primary sources before the system is measured against them, and ambiguous cases are preserved, not quietly dropped.
2. **Pre-registered decisions.** Benchmarks state the selection rule and the gate before the run. A result below the gate is reported as below the gate.
3. **Failure cases stay visible.** Misses are classified by cause: parse loss, ranking loss, or oracle limits. Each class points at different work.
4. **Scheduled live QA.** Production systems are tested on a schedule with capped paid calls. Findings are filed only after reproduction and a primary-source check.

Benchmark methodology and results: [RINGKAS evaluation](https://github.com/haikalthrq/ringkas-showcase/blob/main/docs/evaluation.md)

---

## Selected public work

| Project | What it is |
|---|---|
| [RAG-Thesis](https://github.com/haikalthrq/RAG-Thesis) | Controlled chunking evaluation over Indonesian BPS PDFs. 30 QA pairs, 416 chunk relevance annotations. |
| [OpenBill](https://github.com/haikalthrq/OpenBill) | Dashboard for AI coding-agent usage, quotas, cache efficiency, and estimated spend. |
| [TRIAD-Orchestration](https://github.com/haikalthrq/TRIAD-Orchestration) | Agent orchestration workflow with an isolated reviewer role. |
| [Monke-Bot](https://github.com/haikalthrq/Monke-Bot) | Allowlisted systemd service control from chat. |

## Publication

Co-author, "Comparative Analysis of Machine Learning Algorithms for Optimal Decision-Making in Data-Driven Applications," Journal of Information Technology and Computer Science (JITeCS), Universitas Brawijaya, 2025. [DOI](https://doi.org/10.25126/jitecs.2025101921)

---

<p align="center">
  Bekasi, Indonesia · <a href="https://www.linkedin.com/in/haikalthrq/">LinkedIn</a> · <a href="mailto:haikalthrq@gmail.com">haikalthrq@gmail.com</a>
</p>
