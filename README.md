### Hi, I'm Zewen Zhang (张泽文)

Undergraduate in **Mathematics and Applied Mathematics** at **Tianjin University** (Class of 2028), focused on **LLM Evaluation, Agents, and Verifiable AI Systems**.  
I care about building AI applications that hold up under real constraints—grounded retrieval, leakage-free benchmarks, deterministic guardrails, and production reliability.

---

### Selected Shipped Projects

| Project | What It Solves | Verified Highlights | Live / Code |
| :--- | :--- | :--- | :--- |
| **[ppt-chart-cleaner](https://github.com/masic123/ppt-chart-cleaner)** | Sanitize embedded Excel workbooks in editable PowerPoint charts without leaking hidden rows/formulas | Fail-closed OOXML rebuild; removed **53.3%** redundant cells & **416** formulas across 6 public reports (184 slides, **0-pixel** render diff, 100% out-of-scope rejection); CUA-verified **54.4%** faster than manual Office workflow | [Repo](https://github.com/masic123/ppt-chart-cleaner) |
| **[LightMoon (光幕)](https://github.com/masic123/lightmoon)** | Fine-grained Chinese movie discovery & grounded AI search over **20,018** titles | **20k+ views / 237 users**; multi-stage retrieval (`Query Constructor + FTS5/BM25 RRF + DeepSeek verification`) cutting 3-genre AND errors **10/12 → 0/12**; **9,981** evidence-quoted AI mood tags; **1,115** server tests | [lightmoonmovie.xyz](https://lightmoonmovie.xyz) |
| **[SSBY IELTS Studio (莎试笔雅)](https://github.com/masic123/ssby-ielts-writing-studio)** | IELTS Academic writing evaluation with decoupled rubric scoring & RAG coaching | Grouped blind evaluation on 97 essays (70 dev / 27 holdout) cut MAE **0.981 → 0.611 (-37.7%)** and raised ≤0.5-band accuracy **44.4% → 66.7%** (10,000× paired Bootstrap); 777 prompts & 369 figures | [ssbyielt.xyz](https://ssbyielt.xyz) |
| **[Yiyang CET Studio (译洋)](https://github.com/masic123/yiyang-cet-writing-studio)** | CET-4/6 writing & translation grading across Web, Android, and Windows | **~200 real users**; MinerU OCR for multi-page handwritten answers; v26 evidence-indexed audit guardrails & goal-isolated coaching; shared SQLite persistent task queue with lease recovery | [yiyangcet.xyz](https://yiyangcet.xyz) |
| **[Claswee](https://github.com/masic123/claswee)** | Shared timetable for cross-campus couples (WeChat Mini Program / PWA / Android) | **~3,000 users**; two-stage **PaddleOCR coordinate anchoring + DeepSeek Vision** extraction (chunked upload **2.55s → 1.24s**) + declarative week-rule engine (**123** unit tests) | WeChat Mini Program: `claswee` |

---

### Research & Competition Highlights

- **Paired Best-of-*k* Verifier Auditing (Independent Research)**: Derived effective-width saturation bounds under bounded rank displacement and minimax-optimal independent inclusion + centered Horvitz–Thompson estimation under shared distinct-label budgets. Across **196,608** independent replays on PPE, PRM800K, and Skywork (k = 1–32), cuts labeling cost by **9.5%–20.8%** vs. cached sampling baselines.
- **Kaggle *Name That LLM*** (18-model authorship attribution, 2×T4 9h offline): Peak Public LB **0.724** (peak rank **489 / 6,721 · Top 7.3%**) via multi-backbone discriminative ensemble + layer-streamed quantized GLM likelihood reranking (115-dim paired token head) + leakage-free grouped CV.

---

### Core Stack

- **ML & Evaluation**: PyTorch, LoRA, LightGBM, ONNX INT8, Grouped CV / Bootstrap CI, LLM-as-a-Judge Calibration, Statistical Sampling
- **Agents & Systems**: Structured Schema & Deterministic Guardrails, Hybrid Retrieval (FTS5/BM25/RRF), OCR+VLM Pipelines, Computer Use Agents (CUA)
- **Engineering**: Python, TypeScript / JavaScript, SQL (SQLite / PostgreSQL RLS), Next.js / React / Vue 3, Node.js, Docker

---

📫 **Contact**: `2369298082@qq.com` · Open to **2027 Winter Internships (8+ weeks, onsite)** in **AI Algorithms / Agents / Evaluation**.
