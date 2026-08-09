# Hi there, I'm Sushovit Nanda 👋

[![Website](https://img.shields.io/badge/🌐_Portfolio_Website-sushovitnanda.github.io-E8A33D?style=for-the-badge)](https://sushovitnanda.github.io/Sushovit_Nanda.github.io/)
[![Resume](https://img.shields.io/badge/📄_Download_Resume-PDF-4FC3D9?style=for-the-badge)](https://drive.google.com/file/d/1XR6UE-vc4g9l4mXcDLP8bUZ0asBcKCfL/view?usp=sharing)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-in%2Fsushovit--nanda-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/sushovit-nanda/)
[![GitHub](https://img.shields.io/badge/GitHub-SushovitNanda-181717?style=for-the-badge&logo=github)](https://github.com/SushovitNanda)
[![Email](https://img.shields.io/badge/Email-sushovit21%40iiserb.ac.in-EA4335?style=for-the-badge&logo=gmail)](mailto:sushovit21@iiserb.ac.in?cc=sushovit.nanda@gmail.com)

**AI/ML Research Engineer** specializing in **Multi-Agent Systems**, **Intelligent LLM Routing**, and **AI Security & Red-Teaming**.

> 🔗 **Explore my interactive portfolio website:** [sushovitnanda.github.io/Sushovit_Nanda.github.io/](https://sushovitnanda.github.io/Sushovit_Nanda.github.io/)

---

## 💡 About Me

My research and engineering center on a question sitting underneath most deployed AI systems: *When a system has to decide which model to call, whether a prompt is safe, or how a team of agents should coordinate, on what basis can we trust that decision, and how would we know if it failed?*

I work on both sides of this problem:
- **Building Production Systems**: Multi-signal LLM routing architectures, real-time adversarial detection pipelines (<130ms SLA), and multi-agent frameworks for regulated workflows.
- **Evaluating Reliability**: LLM-as-a-Judge pipelines, hallucination detection, requirements quality benchmarking, and systematic failure surface analysis.

I tend to approach LLMs less as finished, intelligent systems and more as systems with failure surfaces: things to probe, measure, and harden before production.

---

## 🎯 Core Focus Areas

- 🔀 **LLM Routing & Composite Scoring**: Designing multi-signal routing functions $S(m)$ combining Semantic, Econometric, Operational, and continuous Governance signals.
- 🛡️ **AI Security & Agentic Red-Teaming**: Building multi-turn automated adversarial attack frameworks, OWASP LLM Top 10 threat classifiers, and data-leakage egress filters.
- 🤖 **Multi-Agent Systems & Orchestration**: Routing specialized sub-agent networks with multi-tier intent classifiers and semantic caching.
- 📊 **LLM Evaluation & Benchmarking**: LLM-as-a-Judge evaluation pipelines, NF4 quantization, and requirements-quality benchmarking.

---

## 💼 Experience

### **Research Scientist Intern** · *BizNeuro AI*
*May 2026 — Present*
- Sole architect of the composite multi-signal scoring function $S(m)$ for **RouteNeuro**, an intelligent LLM routing system for agentic AI workloads achieving a sub-10ms P99 routing decision SLA.
- Named inventor on **Indian Patent App. No. 202611070588**; designed a four-class routing signal taxonomy (Semantic, Econometric, Operational, Governance).
- Formulated a governance penalty mechanism enabling HIPAA/GDPR compliance tiers and PII sensitivity to act as continuously scored, tradeable dimensions rather than binary hard filters.
- Designed an agentic session-context signal preserving model continuity across multi-turn sessions with rule-based overrides for active tool-call chains.

### **AI/ML Engineer, R&D** · *Innobayt Innovative Solutions LLC*
*Dec 2025 — Present*
- Leading R&D of an intelligent **multi-turn AI red-teaming agentic framework** employing LLMs to automate adversarial attack generation, evaluation orchestration, and vulnerability reporting.
- Architected an asynchronous 2-step hybrid threat detection pipeline in FastAPI (benign prompts detected within 25ms, adversarial prompts classified within 130ms) deployed as a quantized ONNX model on Azure.
- Validated against 500+ adversarial prompts with Promptfoo, achieving 96%+ detection across all OWASP LLM Top 10 categories.
- Built an asynchronous egress-detection module for sensitive data leakage backed by an async RAG pipeline on Azure ML Studio & Cosmos DB.
- 🌐 *Live Platform:* [velyana.com](https://velyana.com/)

### **Master's Thesis** · *IISER Bhopal*
*Aug 2025 — May 2026*
- *Improving the Quality of Agile Requirements Using Machine Learning* — Supervised by Dr. Arpit Sharma.
- Built a curated dataset of 6,170 agile user stories annotated with 6 quality-violation labels; benchmarked 6 open-weight LLMs across 10 prompting strategies (+18% over zero-shot).
- Designed an automated LLM-as-a-Judge pipeline replacing manual annotation at >80% agreement consistency; applied NF4 quantization cutting GPU memory by 50%.

### **Bachelor's Thesis — SCALAR** · *IISER Bhopal*
*Jan 2025 — Jun 2025*
- Semantic clustering & labeling toolkit for crowd-based software requirements.
- Designed a semantic-embedding + unsupervised clustering pipeline requiring zero labeled data (F1: 0.91), cutting manual analysis effort by 60–75%.
- Paper in major revisions at *Science of Computer Programming* (Elsevier).

### **Research Intern** · *IIT Bhubaneswar*
*May 2024 — Aug 2024*
- Counterfactual reasoning, prompt sensitivity, and quantization in LLMs across zero-shot, few-shot, and chain-of-thought prompting.
- Fine-tuned LLMs with LoRA/QLoRA and NF4 quantization (50% lower GPU memory, >95% full-precision accuracy retained).

### **Summer Intern** · *IIT Indore*
*May 2023 — Aug 2023*
- Theoretical foundations, margin optimization, and dual formulation of Support Vector Machines (SVM) for classification and regression.
- Implemented ML algorithms and kernel functions in MATLAB using `fitcsvm`.

---

## 📜 Patents & Publications

- 📜 **[Patent] System and Method for Intelligent Routing of Inference Requests to Language Models**
  - *Indian Patent Application No. 202611070588* · Filed Jun 5, 2026
  - **Sushovit Nanda** · Named inventor and principal architect of the four-class signal taxonomy and composite scoring function $S(m)$.

- 📄 **[Paper] SCALAR: Semantic Clustering and Labeling Based Toolkit for Classification of Crowd-Based Software Requirements**
  - **Sushovit Nanda**, Arpit Sharma
  - *Science of Computer Programming* (Elsevier) — Response submitted for Major Revisions.
  - 🔗 [Read Preprint on SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5588660)

---

## 🛠️ Tech Stack & Skills

| Category | Technologies & Tools |
| :--- | :--- |
| **LLM Systems & Routing** | Multi-Signal Composite Scoring, Signal Taxonomy Design, Agentic Session-Context Routing, Multi-Agent Orchestration, Patent IP Strategy |
| **Generative AI & LLMs** | RAG (Async & Multi-Modal), LangChain, LlamaIndex, Agentic AI, LLM-as-a-Judge, CoT Prompting, LoRA / QLoRA / PEFT, NF4 Quantization, Sentence Embeddings |
| **AI Security & Red-Teaming** | Multi-Turn Agentic Red-Teaming, Promptfoo, OWASP LLM Top 10, Hybrid Threat Detection, Egress Data Leakage Detection |
| **ML & Frameworks** | PyTorch, TensorFlow, HuggingFace Transformers, Scikit-Learn, FAISS, Chroma, Model Evaluation & Benchmarking |
| **Backend & Cloud** | FastAPI (Async), REST APIs, Docker, Streamlit, Azure AI Foundry, Azure ML Studio, Azure OpenAI, Azure Blob Storage, Cosmos DB, GCP, ONNX |
| **Languages** | Python, Git, Bash |

---

## 🚀 Featured Projects

- 🏥 **[Multi-Agent Healthcare AI Assistant](https://github.com/SushovitNanda/Multi-Agent-Healthcare-AI-Assistant)**: Supervisor-routed multi-agent assistant for hospital operations with a 3-tier intent router and 2-tier semantic cache backed by Azure AI Foundry and Content Safety.
- 🛡️ **[Threat Detection Model — Evaluation API](https://github.com/SushovitNanda/Threat-Detection-Model-Evaluation-API)**: FastAPI service exposing a hybrid ML + rules threat-scoring engine with a Streamlit UI, live latency metrics, and JSONL audit logging.
- 📚 **[Multi-Modal RAG-Based QA System](https://github.com/SushovitNanda/Multi-Modal-RAG-Based-QA-System)**: QA chatbot over multi-modal PDFs using hybrid TF-IDF + Word2Vec + SBERT retrieval, reciprocal rank fusion (RRF), and cross-encoder reranking.
- 🎯 **[SHL Assessment Recommender](https://github.com/SushovitNanda/Assessment_Recommender)**: Conversational RAG API shortlisting SHL assessments using slot-based dialogue policy, FastEmbed + FAISS, and Gemini extraction.
- 📊 **[SCALAR Tool](https://github.com/SushovitNanda/SCALAR-Tool)**: Open-source implementation of my bachelor's thesis — mines corpora and clusters crowd requirements via SBERT/RoBERTa embeddings and K-Means/GMM.

---

## 🎓 Education

- **BS-MS Dual Degree in Electrical Engineering & Computer Science** *(Major)* · **Data Science & Engineering** *(Minor)*
  - *Indian Institute of Science Education and Research (IISER) Bhopal* (2021 — 2026)
  - **Master's Thesis:** *Improving the Quality of Agile Requirements Using Machine Learning*, supervised by Dr. Arpit Sharma.

---

## 📬 Connect & Contact

- 🌐 **Portfolio Website:** [sushovitnanda.github.io/Sushovit_Nanda.github.io/](https://sushovitnanda.github.io/Sushovit_Nanda.github.io/)
- 📧 **Email:** [sushovit21@iiserb.ac.in](mailto:sushovit21@iiserb.ac.in?cc=sushovit.nanda@gmail.com) | [sushovit.nanda@gmail.com](mailto:sushovit.nanda@gmail.com)
- 💼 **LinkedIn:** [linkedin.com/in/sushovit-nanda](https://www.linkedin.com/in/sushovit-nanda/)
- 🐙 **GitHub:** [github.com/SushovitNanda](https://github.com/SushovitNanda)
- 📄 **Resume:** [Download PDF](https://drive.google.com/file/d/1XR6UE-vc4g9l4mXcDLP8bUZ0asBcKCfL/view?usp=sharing)
