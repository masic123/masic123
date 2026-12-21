<h1 align="center">Zewen Zhang · 张泽文</h1>

<p align="center">
  <strong>Mathematics @ Tianjin University</strong><br/>
  Building AI products that are grounded, measurable, and usable in the real world.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Mathematics-Tianjin%20University-0F766E?style=flat-square" alt="Mathematics at Tianjin University" />
  <img src="https://img.shields.io/badge/Focus-LLM%20Evaluation%20%C2%B7%20Agents%20%C2%B7%20Applied%20AI-1D4ED8?style=flat-square" alt="Focus areas: LLM Evaluation, Agents, and Applied AI" />
  <a href="mailto:2369298082@qq.com"><img src="https://img.shields.io/badge/Email-2369298082%40qq.com-B45309?style=flat-square" alt="Email Zewen Zhang" /></a>
</p>

I'm an undergraduate in **Mathematics and Applied Mathematics** at **Tianjin University** (Class of 2028). I work across **LLM evaluation, agents, and applied AI systems**, and care about the unglamorous parts that make AI usable: the evidence behind an answer, the calibration behind a score, and the guardrail that fails closed.

## Recent builds

<p align="center">
  <a href="https://github.com/masic123/balance-dock"><img src="https://raw.githubusercontent.com/masic123/balance-dock/main/docs/images/preview.png" width="76%" alt="BalanceDock: a transparent Windows desktop widget showing demo API balances in a glass card over a generated night landscape" /></a><br/>
  <sub>BalanceDock preview — all sources and amounts are fictional demo data, over a programmatically generated background.</sub>
</p>

### [余额坞 · BalanceDock](https://github.com/masic123/balance-dock) · Windows desktop

A transparent, local-first desktop widget for API account balances. Connect **any HTTPS GET JSON balance endpoint**, group keys from the same source into one row, verify credentials with a read-only request before saving, and seal them with **Windows DPAPI**. No telemetry. The current **v1.3.0** release is an unsigned pre-release.

`Electron` · `Vanilla JavaScript` · `Windows DPAPI` · `MIT`

### [DeepSeek Harness plugins](https://github.com/masic123/dsh-plugins) · Agent workspace

Three independently installable plugins for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness), built to make long-running agent sessions easier to steer:

- **Side Question** — `/btw` opens an isolated side thread for quick questions; continue it, stop it, promote it to the main conversation, or archive it.
- **Roundtable group chat** — a host model coordinates several models to speak in turn, build on one another, and summarize their discussion.
- **Sidebar Balance** — shows the logged-in DeepSeek account balance as a compact capsule next to the account row, without storing credentials.

<p align="center">
  <a href="https://github.com/masic123/dsh-plugins"><img src="https://raw.githubusercontent.com/masic123/dsh-plugins/main/plugins/dsh-group-chat/docs/roundtable-debate.png" width="68%" alt="DeepSeek Harness roundtable group chat with ChatGPT, Gemini, Qwen, Kimi, and a DeepSeek host" /></a><br/>
  <sub>Roundtable group chat — a virtual demo; the model replies are fictional example data.</sub>
</p>

### [masic-echarts-skill](https://github.com/masic123/masic-echarts-skill) · Agent Skill

Most bad charts are chosen before the first pixel is drawn. This skill makes an agent reason about the data and communication goal first, then render publication-ready figures with bundled **Apache ECharts 6.1.0**. It includes **23 built-in chart types**, four bundled extension runtimes, dedicated `paper` / `ppt` / `report` themes, and SVG or high-resolution PNG output. Built-in charts render offline with no `npm install`; online map adapters use your own provider keys.

<p align="center">
  <a href="https://github.com/masic123/masic-echarts-skill"><img src="https://raw.githubusercontent.com/masic123/masic-echarts-skill/main/assets/previews/paper-grouped-bar.png" width="47%" alt="Publication-style grouped bar chart with three methods across four datasets" /></a>
  <a href="https://github.com/masic123/masic-echarts-skill"><img src="https://raw.githubusercontent.com/masic123/masic-echarts-skill/main/assets/previews/report-liquidfill.png" width="47%" alt="Report-style liquid-fill gauges showing 86%, 74%, and 92%" /></a><br/>
  <sub>Synthetic-data previews rendered with the skill: paper-themed grouped bars and an extended report liquid-fill chart.</sub>
</p>

## More shipped work

- **[LightMoon · 光幕](https://github.com/masic123/lightmoon)** · [Live ↗](https://lightmoonmovie.xyz) — Grounded movie discovery across **20,018** Chinese-language titles, with Web, Android, and Windows clients. **9,981** evidence-backed tags; hybrid FTS5/BM25 + RRF retrieval and model verification cut 3-genre AND errors **10/12 → 0/12**; **20k+ views** and **237 users**.

- **[SSBY IELTS Studio · 莎试笔雅](https://github.com/masic123/ssby-ielts-writing-studio)** · [Live ↗](https://ssbyielt.xyz) — IELTS Academic writing practice with decoupled rubric scoring and RAG coaching. On a grouped blind holdout of 97 essays, MAE went **0.981 → 0.611 (−37.7%)**, ≤0.5-band accuracy **44.4% → 66.7%**, validated with a 10,000× paired bootstrap.

- **[Yiyang CET Studio · 译洋](https://github.com/masic123/yiyang-cet-writing-studio)** · [Live ↗](https://yiyangcet.xyz) — CET-4/6 writing and translation grading across Web, Android, and Windows. MinerU OCR for handwritten answers, v26 evidence-indexed guardrails, goal-isolated coaching, and a shared SQLite task queue; **~200 real users**.

- **[Claswee](https://github.com/masic123/claswee)** — Shared schedules and free time for couples across a WeChat Mini Program, PWA, and Android app. Two-stage PaddleOCR coordinate anchoring + DeepSeek Vision extraction turns a schedule photo into structured courses; declarative week rules are covered by **123** unit tests. **~3,000 users**.

- **[ppt-chart-cleaner](https://github.com/masic123/ppt-chart-cleaner)** — Fail-closed sanitization of embedded Excel workbooks in editable PowerPoint charts, so hidden rows, formulas, or out-of-scope readings do not leave with the file. Across **6 reports / 184 slides**, it removed **53.3%** redundant cells and **416** formulas with a **0-pixel** render diff, rejected **100%** of out-of-scope cases, and was **54.4%** faster than a manual Office workflow in a CUA-verified benchmark.

## Research & competition highlights

- **Paired Best-of-*k* Verifier Auditing (independent research)** — Derived effective-width saturation bounds under bounded rank displacement, plus minimax-optimal independent inclusion and centered Horvitz–Thompson estimation under shared distinct-label budgets. Across **196,608** independent replays on PPE, PRM800K, and Skywork (k = 1–32), this cut labeling cost by **9.5%–20.8%** versus cached sampling baselines.
- **Kaggle · Name That LLM** — 18-model authorship attribution in a 2×T4, 9-hour offline setting. Peak public LB **0.724** (rank **489 / 6,721**, top **7.3%**) using a multi-backbone discriminative ensemble, layer-streamed quantized GLM likelihood reranking with a 115-dimensional paired token head, and leakage-free grouped cross-validation.

## Toolbox

- **Evaluation & ML** — PyTorch, LoRA, LightGBM, ONNX INT8, grouped cross-validation, bootstrap confidence intervals, LLM-as-a-Judge calibration, statistical sampling.
- **Agents & retrieval** — structured outputs, deterministic and fail-closed guardrails, hybrid retrieval (FTS5 / BM25 / RRF), OCR + VLM pipelines, computer-use agents.
- **Systems** — Python, TypeScript / JavaScript, SQL (SQLite, PostgreSQL RLS), React / Next.js / Vue 3, Node.js, Electron, Windows DPAPI, Docker.

---

<p align="center">
  <strong>Open to 2027 winter internships</strong> (8+ weeks, onsite) in AI algorithms, agents, or evaluation.<br/>
  If you're building AI where correctness matters, <a href="mailto:2369298082@qq.com">email me</a>.
</p>
