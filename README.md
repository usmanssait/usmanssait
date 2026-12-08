# Usman Sait

Artificial Intelligence and Data Science (AI-DS) undergraduate at K J Somaiya Institute of Technology (KJSIT), Sion.

- **Live VeriDesk App:** https://usmanssait.github.io/
- **About & Projects:** https://usmanssait.github.io/about.html

---

## Featured Project: [VeriDesk](https://github.com/usmanssait/veridesk)

Offline grounded Campus FAQ assistant built on the Python 3 standard library (with a matching client-side JavaScript engine running live at https://usmanssait.github.io/).

- **Knowledge Base (`Doc/`):** Answers strictly from 10 AI-DS Markdown handbooks (`SY_AI-DS_A.md`, `TY_AI-DS_A.md`, `SY_COMPS_B.md`, `Department_Records.md`, and policy files) following [`Doc/_RULES_FOR_ADDING_DATA.md`](https://github.com/usmanssait/veridesk/blob/main/Doc/_RULES_FOR_ADDING_DATA.md).
- **Retrieval and Refusal:** BM25 (`k1=1.5`, `b=0.75`) with generic campus-term filtering and distinctive-term coverage gating (`>= 0.60`), returning `"I don't know"` for out-of-scope queries.
- **Guardrails:** Regex PII redaction before retrieval/logging, `Lx-Ly` verbatim citations, and a human approval queue (`outbox/drafts.json` → `outbox/published_faq.md`).
- **Evaluation:** **44 / 45 (97.8%)** overall pass rate, **31 / 32 (96.9%)** grounded & citation accuracy, **13 / 13 (100.0%)** refusal recall, and **3 / 3 (100.0%)** PII redaction ([Full 45-Question Report](https://github.com/usmanssait/veridesk/blob/main/eval/evaluation_results.md)).

---

## Repositories

| Repository | Stack | Summary |
| --- | --- | --- |
| [**VeriDesk**](https://github.com/usmanssait/veridesk) | Python, JavaScript, BM25 | Offline grounded Campus FAQ assistant with 10 `Doc/` files, PII redaction, refusal gating, and 45-question evaluation. |
| [**BloodSampleAnalysis**](https://github.com/usmanssait/BloodSampleAnalysis) | Python, OpenCV, PyQt5 | Microscopic blood cell counter and morphological anomaly detector using a seven-stage OpenCV pipeline and PyQt5 desktop UI. |
| [**ElninoPBLProject**](https://github.com/usmanssait/ElninoPBLProject) | TypeScript, Vite, PyTorch | Spatiotemporal CNN-LSTM Maharashtra Kharif crop-failure platform combining PyTorch modeling with a TypeScript web interface. |
| [**ElNino_Kharif_Rice**](https://github.com/usmanssait/ElNino_Kharif_Rice) | Python | Python data analysis and regional rainfall/yield mapping across 28 Maharashtra districts. |
