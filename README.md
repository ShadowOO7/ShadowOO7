
<h1 align="center">Hi, I'm Shekhar Nayak 👋</h1>

<h3 align="center">
AI/ML Engineer | Generative AI | Agentic AI | LLMs & RAG
</h3>

<p align="center">
M.Tech in Machine Learning & Intelligent Systems · IIIT Allahabad '26
</p>

<p align="center">
Building intelligent AI systems that retrieve, reason, validate and deliver reliable results.
</p>

<p align="center">
  <a href="https://shekhar-nayak-portfolio.netlify.app">
    <img src="https://img.shields.io/badge/Portfolio-Visit_Website-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white"/>
  </a>
  <a href="https://askmydata-ask-your-spreadsheet-in-plain-english-37rmutmvi47ujv.streamlit.app">
    <img src="https://img.shields.io/badge/AskMyData-Try_Live_App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/shekhar-nayak/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:shekharn402@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

---

## 👨‍💻 About Me

I'm an AI/ML Engineer and M.Tech graduate from IIIT Allahabad, interested in building reliable, practical AI systems beyond standalone LLM demos.

My work spans multi-agent architectures, retrieval-augmented generation, LLM fine-tuning, multimodal learning, AI guardrails and model evaluation.

- 🎓 M.Tech — Information Technology, ML & Intelligent Systems, IIIT Allahabad | CGPA: 8.70/10
- 🔬 Research experience in multimodal entity linking and parameter-efficient LLM fine-tuning.
- 🤖 Building agentic AI applications using LangGraph, MCP, OpenAI, NVIDIA Nemotron and open-source models.
- 🛡️ Interested in AI reliability, grounded generation, automated evaluations and safe tool execution.
- 🧑‍🏫 Former Teaching Assistant at IIIT Allahabad, mentoring 100+ undergraduate students.
- 🌍 Open to full-time AI/ML and Generative AI opportunities, remote work and employer-sponsored international relocation.

---

## 🚀 Featured Projects

### 01. AskMyData — Multi-Agent AI Data Analyst

> Turn spreadsheets into actionable insights using natural language.

An end-to-end AI data analyst that allows users to upload CSV, TSV or Excel files, ask questions in plain English and receive validated SQL results, visualizations and explanations.

**Engineering highlights:**

- Six-agent architecture orchestrated using LangGraph.
- Three MCP servers for structured tool integration.
- OpenAI, NVIDIA Nemotron and Ollama model integrations.
- Self-correcting SQL generation with validation and retry mechanisms.
- Read-only DuckDB execution and layered SQL security guardrails.
- 77-question evaluation harness with independent pandas-based ground truth.
- Reduced SQL validator bypasses from 52 to 7 across 157 adversarial tests, with zero false blocks across 164 benign queries.
- Interactive Streamlit interface with generated SQL, result tables and charts.

**Tech:** Python · LangGraph · MCP · DuckDB · SQL · pandas · Streamlit · OpenAI · NVIDIA Nemotron · Ollama

[![Live Demo](https://img.shields.io/badge/Live_Demo-Try_AskMyData-FF4B4B?style=flat-square&logo=streamlit)](https://askmydata-ask-your-spreadsheet-in-plain-english-37rmutmvi47ujv.streamlit.app)
[![Source Code](https://img.shields.io/badge/Source_Code-GitHub-181717?style=flat-square&logo=github)](https://github.com/ShadowOO7/AskMyData-Ask-your-spreadsheet-in-plain-English)

---

### 02. VSCE-EL — Multimodal Entity Linking

> Connecting visual and textual mentions to real-world entities through retrieval and LLM fine-tuning.

My M.Tech research at IIIT Allahabad focuses on improving entity disambiguation using multimodal retrieval, candidate reranking and parameter-efficient LLM fine-tuning.

**Research highlights:**

- Entity retrieval over a knowledge base of 90,000+ entities.
- Multi-stage pipeline combining hybrid retrieval, cross-encoder reranking and LLM-based candidate selection.
- Fine-tuned Qwen2-7B using QLoRA and a custom listwise softmax loss.
- Investigated and mitigated candidate position bias in LLM-based reranking.
- Achieved 100% Recall@50 on WikiDiverse.

| Benchmark | Top-1 Accuracy |
|---|---:|
| WikiMEL | 94.75% |
| Richpedia | 93.38% |
| WikiDiverse | 93.12% |

**Tech:** PyTorch · Hugging Face · Qwen2-7B · QLoRA · PEFT · CLIP · FAISS · Sentence-Transformers

[![Source Code](https://img.shields.io/badge/Research_Repository-GitHub-181717?style=flat-square&logo=github)](https://github.com/ShadowOO7/VESC)
[![Related Research](https://img.shields.io/badge/Unified_MEL-GitHub-181717?style=flat-square&logo=github)](https://github.com/ShadowOO7/Unified-MEL)

---

### 03. WebRAG 2.0 — Your Personal Web Knowledge Assistant

> Search, remember and ask questions about the web pages you have visited.

A privacy-focused, local-first RAG application that transforms browsing history into a searchable personal knowledge base.

**Engineering highlights:**

- Chrome extension integrated with a FastAPI backend.
- Hybrid BM25 and dense vector retrieval.
- Reciprocal Rank Fusion for combining retrieval results.
- Local LLM reranking and citation-grounded answers.
- Tested over 100+ web articles.
- Runs locally on an 8 GB RAM laptop without requiring cloud LLM APIs.
- Self-hostable using Docker Compose.

**Tech:** Python · FastAPI · JavaScript · Ollama · BM25 · Vector Search · RRF · Docker

[![Source Code](https://img.shields.io/badge/Source_Code-GitHub-181717?style=flat-square&logo=github)](https://github.com/ShadowOO7/WebRAG2.0)
![Deployment](https://img.shields.io/badge/Deployment-Local_First-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### 04. AskMyDoc — RAG for Research Papers

> Ask questions across research documents and receive answers grounded in source material.

A retrieval-augmented generation system designed to make research literature easier to explore and understand.

**Engineering highlights:**

- Hybrid sparse and dense retrieval.
- SBERT-based candidate reranking.
- Citation-grounded answer generation.
- Achieved 85%+ RAGAS faithfulness.
- Focused on reducing unsupported claims and improving retrieval relevance.

**Tech:** Python · LangChain · ChromaDB · Sentence-Transformers · BM25 · RAGAS

[![Source Code](https://img.shields.io/badge/Source_Code-GitHub-181717?style=flat-square&logo=github)](https://github.com/ShadowOO7/AskMyDoc-RAG-System-for-Research-Papers)

---

## 🧪 What I'm Exploring

- Multi-agent systems and reliable agent orchestration.
- Model Context Protocol (MCP) and tool-augmented LLMs.
- LLM post-training and parameter-efficient fine-tuning.
- Hybrid retrieval, reranking and context engineering.
- Automated LLM evaluations, guardrails and hallucination detection.
- Efficient, privacy-focused local AI deployment.

---

## 📊 Engineering & Research Highlights

| Area | Achievement |
|---|---|
| Agentic AI | 6-agent LangGraph architecture with 3 MCP servers |
| LLM Evaluation | 77-question evaluation harness |
| AI Security | 157 adversarial and 164 benign SQL test cases |
| LLM Fine-Tuning | QLoRA-based Qwen2-7B adaptation |
| Multimodal Retrieval | 90K+ entities |
| Entity Linking | 94.75% Top-1 accuracy on WikiMEL |
| Local AI | RAG pipeline running on an 8 GB RAM laptop |
| Grounded Generation | 85%+ RAGAS faithfulness |
| Teaching | Mentored 100+ undergraduate students |

---

## 🛠️ Technical Toolkit

### Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

### Machine Learning & Generative AI

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Scikit Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![NVIDIA](https://img.shields.io/badge/NVIDIA_Nemotron-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)

`LoRA` `QLoRA` `PEFT` `CLIP` `Sentence-Transformers` `CUDA`

### Agentic AI & Retrieval

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-000000?style=flat-square)

`RAG` `FAISS` `ChromaDB` `BM25` `RRF` `RAGAS` `LLM Guardrails` `Semantic Search`

### Backend, Data & Deployment

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

## 🏆 Achievements & Recognition

- **Amazon ML Summer School 2025** — Selected among 3,000 participants nationwide; mentored by Amazon Scientists.
- **Teaching Assistant, IIIT Allahabad** — Machine Learning and Principles of Programming Languages; mentored 100+ students.
- **Research Publication** — Real-Time Face Mask Detection and Email Alert, published in IJSREM.
- **HDFC Bank Parivartan ECSS Scholarship** — Postgraduate merit-cum-need scholarship recipient.
- **GATE 2024** — Qualified.
- **Competitive Programming** — Solved 350+ DSA problems across LeetCode, GeeksforGeeks and Codeforces.

---

## 🎓 Education

| Degree | Institution | CGPA |
|---|---|---:|
| M.Tech — IT, ML & Intelligent Systems (2024–2026) | IIIT Allahabad | 8.70/10 |
| B.Tech — Information Technology (2018–2022) | Sri Shankaracharya Technical Campus | 8.38/10 |

---

## 📌 Explore My Work

| Project | Domain | Links |
|---|---|---|
| AskMyData | Agentic AI, MCP, Text-to-SQL | [Live App](https://askmydata-ask-your-spreadsheet-in-plain-english-37rmutmvi47ujv.streamlit.app) · [Code](https://github.com/ShadowOO7/AskMyData-Ask-your-spreadsheet-in-plain-English) |
| VSCE-EL | Multimodal AI, LLM Fine-Tuning | [Code](https://github.com/ShadowOO7/VESC) |
| WebRAG 2.0 | Local AI, Hybrid RAG | [Code](https://github.com/ShadowOO7/WebRAG2.0) |
| AskMyDoc | Document Intelligence, RAG | [Code](https://github.com/ShadowOO7/AskMyDoc-RAG-System-for-Research-Papers) |
| Unified-MEL | Multimodal Entity Linking | [Code](https://github.com/ShadowOO7/Unified-MEL) |
| Face Mask Detector | Computer Vision, Deep Learning | [Code](https://github.com/ShadowOO7/Real-Time-Face-Mask-Detector-With-E-mail-Alert-) |

---

## 🌐 Let's Connect

<p align="center">
  <a href="https://shekhar-nayak-portfolio.netlify.app">
    <img src="https://img.shields.io/badge/Portfolio-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white"/>
  </a>
  <a href="https://www.linkedin.com/in/shekhar-nayak/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:shekharn402@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://leetcode.com/u/Shadow_oo7/">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black"/>
  </a>
  <a href="https://codeforces.com/profile/Shekhar_Nayak">
    <img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white"/>
  </a>
  <a href="https://www.geeksforgeeks.org/user/shekharn402/">
    <img src="https://img.shields.io/badge/GeeksforGeeks-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white"/>
  </a>
</p>

---

<p align="center">
  <b>Open to full-time AI/ML Engineer, Generative AI Engineer, Applied AI Engineer and Research Engineer opportunities.</b>
</p>

<p align="center">
  <i>Building AI that doesn't just generate answers, but retrieves, reasons and validates them.</i>
</p>
