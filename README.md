# Arsalan Qasim

**AI/ML Engineer · Islamabad, Pakistan · Open to roles in Pakistan and international remote teams**

[Portfolio](https://arsalanqasim.vercel.app/) · [Résumé (PDF)](https://arsalanqasim.vercel.app/Arsalan_Qasim.pdf) · [LinkedIn](https://www.linkedin.com/in/arsalan-qasim/) · [Email](mailto:arsalanqasim400@gmail.com)

I build AI agents, retrieval systems and backend services. I test whether models cite the right sources, how fast they run and what happens when a service fails.

## Selected work

### [Verity](https://github.com/arsalanqasim/verity-fact-checker) · Slack fact-checking agent [![CI](https://github.com/arsalanqasim/verity-fact-checker/actions/workflows/tests.yml/badge.svg)](https://github.com/arsalanqasim/verity-fact-checker/actions/workflows/tests.yml)

I built a Gemini agent with citation checks and cost alerts. In a separate [SciFact evaluation](https://github.com/arsalanqasim/verity-fact-checker/blob/master/docs/lab.md), Qwen2.5 1.5B got 49 of 100 verdicts right. Only 37 also cited exactly the required sources.

### [GlycoTwin](https://stranmous.github.io/GlycoTwin-Showcase/) · Glucose forecasting and multilingual search [![Evaluation CI](https://github.com/arsalanqasim/glycotwin-eval/actions/workflows/ci.yml/badge.svg)](https://github.com/arsalanqasim/glycotwin-eval/actions/workflows/ci.yml)

I led backend and ML development for our two-person capstone and deployed the demo on Azure. My separate [evaluation suite](https://github.com/arsalanqasim/glycotwin-eval) exposed a 16.4 percentage-point gap in two-hour forecast interval coverage between the type 2 diabetes and healthy groups in a [study of 3,925 participants](https://arsalanqasim.github.io/glycotwin-eval/).

### [TriageIQ](https://github.com/arsalanqasim/triageiq) · Support ticket classification [![CI](https://github.com/arsalanqasim/triageiq/actions/workflows/ci.yml/badge.svg)](https://github.com/arsalanqasim/triageiq/actions/workflows/ci.yml)

I quantized a DistilBERT priority classifier with ONNX Runtime. On a [256-issue replay](https://github.com/arsalanqasim/triageiq/blob/main/reports/priority_onnx.json), INT8 cut model size by 75% and CPU p95 inference time from 211 to 88 ms. It matched 245 of 256 FP32 predictions.

### [COD-Guard](https://github.com/arsalanqasim/cod-guard) · Cash-on-delivery verification [![CI](https://github.com/arsalanqasim/cod-guard/actions/workflows/verify.yml/badge.svg)](https://github.com/arsalanqasim/cod-guard/actions/workflows/verify.yml)

I built order scoring and WhatsApp verification for Shopify and WooCommerce. In a PostgreSQL recovery drill, 80 requests across four synthetic stores produced 40 unique orders. All 40 survived restoration, and each store could access only its own ten orders.

## Experience

- **Freelance automation engineer · Upwork** — I automated multilingual listings for a European client across 25+ Shopify stores in 5+ countries. The workflow handled 2,000+ listings and cut listing time from 45 to 5 minutes per product.
- **Winter intern · CCRI, Asia University** — I audited English, Urdu and Roman Urdu hate speech labels and designed paired tests across scripts. My poster abstract was accepted at [SAIQ 2026](https://ccri-au.github.io/SAIQ/).
- **AI/ML and automation intern · SafeX Solutions** — I led a nine-person team and integrated FAQ search and automation tools into a [shared Streamlit portal](https://github.com/arsalanqasim/safex-internship-portfolio).

## Core stack

- **Machine learning** · Python, SQL, PyTorch, scikit-learn, Hugging Face Transformers, LightGBM
- **Generative AI** · RAG, pgvector, LoRA, MCP, LangChain, LangGraph
- **Deployment and monitoring** · FastAPI, PostgreSQL, Redis, Docker, Azure, ONNX Runtime, MLflow, OpenTelemetry, Prometheus

## Education and certificates

**BS Artificial Intelligence** · COMSATS University Islamabad · Expected January 2027

[IBM AI Engineering](https://coursera.org/verify/professional-cert/YRJ27YEQCJJ9) · [IBM Generative AI Engineering with LLMs](https://coursera.org/verify/specialization/SCTIBG7ENJWB) · [Machine Learning in Production](https://coursera.org/verify/YHUC3YGZCQUK)
