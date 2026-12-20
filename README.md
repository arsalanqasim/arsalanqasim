# Arsalan Qasim

**AI/ML Engineer · Generative AI, LLM Evaluation & ML Systems · Islamabad, Pakistan**

[Portfolio](https://portfolio-arsalanqasims-projects.vercel.app) · [LinkedIn](https://linkedin.com/in/arsalan-qasim-416a7b258) · [Email](mailto:arsalanqasim400@gmail.com) · [GlycoTwin Live Showcase](https://arsalanqasim.github.io/glycotwin-eval/)

I build machine learning models, LLM evaluation harnesses, and backend systems that stay reliable outside notebooks. My background combines paid e-commerce automation delivery with rigorous offline benchmarking across forecasting, retrieval, and classification.

Open to **AI/ML Engineer**, **Applied AI**, **LLM Evaluation**, and **AI Automation** roles across Pakistan and international remote teams (BS AI, COMSATS University Islamabad, graduating January 2027).

---

## Selected work

| Project | Focus | Verified highlights | Status |
| --- | --- | --- | --- |
| **[glycotwin-eval](https://github.com/arsalanqasim/glycotwin-eval)** · [Live site](https://arsalanqasim.github.io/glycotwin-eval/) | ML evaluation, conformal fairness, multilingual RAG | 47 offline lab experiments kept strictly separate from the two-person Azure FYP capstone. Personalized LightGBM (`30.17 / 30.92 mg/dL` LOPO rise MAE) beat 10 TSFM families; AI-READI (`3,925` subjects, `708,058` anchors) conformal audit exposed `72.3%` T2D vs `88.7%` healthy coverage at 80% target; EN/UR/RU reranking gained `+5.8 pts` R@5 (held offline at `~19s/query` CPU); CLIP linear head hit `70.8%` top-1 / `93.8%` top-5. | CI green · GitHub Pages live |
| **[verity-fact-checker](https://github.com/arsalanqasim/verity-fact-checker)** | LLM evaluation, agent tracing & observability | Slack fact-checking agent upgraded into an evaluation suite: 260 local Qwen2.5-1.5B SciFact benchmark calls (`macro F1 0.257 → 0.478`, `12/33` correct abstentions, diagnosed `37%` joint verdict+citation ceiling), agent tracing, token cost/budget alerts, interactive dashboard, `101` tests. | CI green |
| **[cod-guard](https://github.com/arsalanqasim/cod-guard)** | Production backend, risk scoring & monitoring | Multi-tenant Shopify and WhatsApp COD risk engine hardened for commercial readiness: `312` concurrent synthetic webhook requests (`58.9 RPS` peak, `0` duplicate sends, `0` cross-tenant leaks, `0` 5xx), Prometheus metrics + alerts, drift monitor, backup/restore drill, interactive sandbox. Synthetic precision `71.85%` / recall `40.77%`; merchant pilots deferred. | 4/4 CI jobs green |
| **[triageiq](https://github.com/arsalanqasim/triageiq)** | NLP engineering & MLOps (v2) | 9 models benchmarked on leakage-free SHA-256 grouped splits (TF-IDF, Frozen MiniLM-L12-v2, Fine-tuned DistilBERT `bf16`), data validation, drift monitoring, model registry, confidence review queue, duplicate similarity search, FastAPI + Prometheus + Streamlit, `80/80` tests. | CI green |

---

## Experience

- **CCRI, Asia University — Winter Intern**  
  Designed paired tests of Urdu and Roman Urdu hate-speech classifiers using matched text across both scripts. Poster abstract accepted at SAIQ 2026.

- **Upwork (European E-commerce Client) — Freelance Automation Engineer**  
  Built Python, Streamlit, Playwright, Gemini, and Judge.me API workflows across European Shopify stores, cutting per-product listing time from about 45 minutes to 5 minutes.

- **SafeX Solutions — AI/ML & Automation Intern (Group Lead)**  
  Coordinated 9 interns across weekly sprints and code reviews. Integrated semantic FAQ retrieval and business automation tools into a shared Streamlit portal ([`safex-internship-portfolio`](https://github.com/arsalanqasim/safex-internship-portfolio)).

---

## Core stack

| Area | Tools |
| --- | --- |
| **ML & evaluation** | PyTorch, LightGBM, scikit-learn, Hugging Face Transformers, split-conformal calibration, paired bootstrap CIs, LOPO validation |
| **LLM systems & RAG** | Gemini, OpenAI-compatible APIs, MCP tool calling, hybrid retrieval (BM25 + TF-IDF + MiniLM), reranking, agent tracing |
| **Backend & MLOps** | Python, FastAPI, PostgreSQL, Redis, Streamlit, MLflow, Prometheus, model registries, drift monitoring |
| **Testing & infrastructure** | pytest, Vitest, Playwright, Docker, Azure, Linux, GitHub Actions |

---

## Links

- **Portfolio:** [portfolio-arsalanqasims-projects.vercel.app](https://portfolio-arsalanqasims-projects.vercel.app)
- **GitHub:** [github.com/arsalanqasim](https://github.com/arsalanqasim)
- **LinkedIn:** [linkedin.com/in/arsalan-qasim-416a7b258](https://linkedin.com/in/arsalan-qasim-416a7b258)
- **Email:** [arsalanqasim400@gmail.com](mailto:arsalanqasim400@gmail.com)
