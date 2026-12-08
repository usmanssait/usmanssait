# Hi, I'm Usman Sait 👋

**AI & Data Science (AI-DS) Engineering Student** at **K J Somaiya Institute of Technology (KJSIT), Sion** — building grounded offline AI agents, computer vision pipelines, and practical data-driven tools.

🌐 **Portfolio:** [usmanssait.github.io](https://usmanssait.github.io) · 💻 **GitHub:** [@usmanssait](https://github.com/usmanssait)

---

## Featured AI-Agent Project

### [VeriDesk — Offline Grounded Campus FAQ Assistant](https://github.com/usmanssait/veridesk)
A zero-dependency, 100% offline Campus FAQ assistant built with pure Python 3 standard library for KJSIT's AI & Data Science (AI-DS) students.

- **Easy-to-Update `Doc/` Rulebook (10 Documents):** Answers exclusively from 10 defined Markdown handbooks inside [`Doc/`](https://github.com/usmanssait/veridesk/tree/main/Doc) (such as `SY_AI-DS_A.md`, `TY_AI-DS_A.md`, `SY_COMPS_B.md`, `Department_Records.md`), with authoring rules in [`Doc/_RULES_FOR_ADDING_DATA.md`](https://github.com/usmanssait/veridesk/blob/main/Doc/_RULES_FOR_ADDING_DATA.md) and live reload support (`POST /api/reload`).
- **Strict Grounding & Refusal:** Combines BM25 with distinctive-term coverage gating (`>= 0.60`), strictly replying *"I don't know"* on out-of-scope traps.
- **Measured Honestly (45-Question Eval):** **44 / 45 (97.8%)** overall pass rate, **31 / 32 (96.9%)** grounded & citation accuracy, **13 / 13 (100.0%)** refusal recall, and **3 / 3 (100.0%)** PII redaction — with the single multi-hop failure (`Q44`) openly documented in the README.
- **Responsible Use:** Redacts emails, phone numbers, Aadhaar-like IDs, PRN/Roll numbers, and self-introduced names before retrieval/logging, attaches `Lx-Ly` citations, and enforces a **human-in-the-loop approval queue** before publishing.
- **Evidence & Walkthrough:** [45-Question Evaluation Report](https://github.com/usmanssait/veridesk/blob/main/eval/evaluation_results.md) · [2-Minute Demo Script](https://github.com/usmanssait/veridesk/blob/main/DEMO_SCRIPT.md)

---

## Other Projects

| Project | Stack | Summary |
| --- | --- | --- |
| [**BloodSampleAnalysis**](https://github.com/usmanssait/BloodSampleAnalysis) | Python, OpenCV, PyQt5 | Offline blood-smear image analysis desktop app with a seven-stage computer-vision pipeline. |
| [**ElNino_Kharif_Rice**](https://github.com/usmanssait/ElNino_Kharif_Rice) | Python | Statistical data analysis examining El Niño climate anomalies and Kharif rice yield trends. |
| [**ElninoPBLProject**](https://github.com/usmanssait/ElninoPBLProject) | TypeScript | Project-based learning web interface presenting El Niño agricultural findings. |
