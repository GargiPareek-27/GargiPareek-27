<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6D28D9,45:2563EB,100:0891B2&height=220&section=header&text=Gargi%20Pareek&fontSize=56&fontColor=ffffff&fontAlignY=36&animation=fadeIn&desc=LLM%20Engineering%20%C2%B7%20RAG%20%C2%B7%20Agentic%20Systems%20%C2%B7%20Evaluation&descSize=17&descAlignY=58&descColor=F0F9FF" width="100%" alt="Gargi Pareek" />

<a href="https://www.linkedin.com/in/gargi-pareek-004895364"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:gargipareek2007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://github.com/GargiPareek-27"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<img src="https://img.shields.io/badge/Open%20to-Internships-16A34A?style=for-the-badge" alt="Open to internships" />

</div>

## 👋 About

B.Tech Computer Science student at **IIIT Pune** (Class of 2028), focused on **LLM engineering, retrieval-augmented generation, and agentic AI systems**.

I care about the engineering that makes language-model applications dependable: evidence-grounded retrieval, structured outputs, controlled tool use, evaluation, and safe execution. I want to build systems whose behavior can be inspected, tested, and improved—not just prompted.

My work brings together transformer fundamentals and the Hugging Face ecosystem with practical application development using **Python, FastAPI, and Docker**.

<div align="center">

<img src="assets/girl-coding.gif" width="420" alt="Animated illustration of a person coding at a laptop" />

</div>

## 🧠 Engineering Focus

<table>
<tr>
<td width="25%" valign="top"><h3>LLM Foundations</h3>Transformers, tokenization, attention, embeddings, GPT concepts, and training vs. inference.</td>
<td width="25%" valign="top"><h3>RAG & Retrieval</h3>Chunking, embeddings, vector stores, hybrid search, reranking, and retrieval evaluation.</td>
<td width="25%" valign="top"><h3>Agentic Systems</h3>LangChain, LangGraph, agent architecture, tool/function calling, and MCP fundamentals.</td>
<td width="25%" valign="top"><h3>Reliability & Safety</h3>Evaluation, guardrails, prompt-injection awareness, structured-output validation, and tracing.</td>
</tr>
</table>

## 🛠️ Technical Skills

*Frameworks and concepts described as fundamentals represent working knowledge, not claims of production-scale expertise.*

| Area | Skills |
| --- | --- |
| **LLM Foundations** | Transformer architecture, tokenization, attention, embeddings, GPT concepts, training vs. inference, Hugging Face Transformers and Datasets, LLM APIs |
| **RAG & Retrieval** | Document chunking, embeddings, vector database concepts, retrieval, hybrid search, reranking, RAG evaluation fundamentals |
| **Agentic AI** | LangChain, LangGraph, agent architecture, tool/function calling, MCP fundamentals |
| **Evaluation, Safety & Observability** | LLM/RAG evaluation, guardrails, prompt-injection awareness and testing, structured-output validation, LangSmith tracing/evaluation fundamentals |
| **Fine-Tuning Fundamentals** | Dataset preparation, supervised fine-tuning concepts, fine-tuning workflows, evaluation |
| **Backend & Delivery** | Python, FastAPI, REST APIs, Docker, Git, GitHub Actions, CI/CD fundamentals, LLM API integration |
| **Machine Learning** | PyTorch, scikit-learn, TensorFlow, classical ML, deep learning, CNNs, NLP |
| **Programming Languages** | Python, C++, C, SQL/MySQL |
| **Frontend** | Next.js, TypeScript, Tailwind CSS |

## 🚀 Selected Work

### 🧮 EquationAI — Neuro-Symbolic LLM Math Solver

<a href="https://equation-ai.vercel.app/"><img src="https://img.shields.io/badge/Live%20Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live demo" /></a>
<a href="https://github.com/GargiPareek-27/EquationAI"><img src="https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white" alt="Repository" /></a>
<a href="https://github.com/GargiPareek-27/EquationAI/blob/main/ARCHITECTURE.md"><img src="https://img.shields.io/badge/Architecture-6D28D9?style=flat-square" alt="Architecture" /></a>
<a href="https://github.com/GargiPareek-27/EquationAI/blob/main/docs/EVAL.md"><img src="https://img.shields.io/badge/Evaluation-2563EB?style=flat-square" alt="Evaluation" /></a>

> An LLM plans; a deterministic engine computes; an independent verifier checks.

Gemini converts natural-language problems into structured plans. A restricted, isolated SymPy worker executes them, then a verifier compares the result with the model's independent claim. Failed steps can enter a bounded repair loop using execution feedback.

- Structured model output instead of trusting free-form generated answers.
- AST validation, a restricted execution namespace, and process-level isolation.
- Independent answer checking and error-driven repair.
- Rerunnable evaluation across **43 problems in 24 categories**, including adversarial and prompt-injection inputs.
- **200+ automated tests** and GitHub Actions checks.

`Python` `FastAPI` `Gemini API` `SymPy` `Next.js` `Docker`

### 🩺 CuraLLM — Evidence-Grounded Medical Information Assistant *(in progress)*

<a href="https://github.com/GargiPareek-27/CuraLLM"><img src="https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white" alt="Repository" /></a>

An engineering/research project exploring evidence-grounded medical information, uncertainty, and safe response generation.

**Current implementation:** FastAPI backend foundation, Docker Compose setup, PostgreSQL/pgvector foundation, source registry, and demo chat interface. Chat currently uses deterministic mock inference. Real-model responses, embedding-based retrieval, claim-level verification, and measured safety evaluation are still in progress.

`Python` `FastAPI` `Docker Compose` `PostgreSQL/pgvector` `Next.js`

### 🌱 AI Farmer Advisory — Soybean Leaf Disease Classification

<a href="https://github.com/GargiPareek-27/AI-Farmer-Advisory-Project"><img src="https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white" alt="Repository" /></a>

Applied-ML project focused on six-class soybean leaf-disease classification. The implemented ML module uses leakage-aware grouping, stratified five-fold cross-validation, transfer learning, and model ensembling.

**Best recorded result:** 0.7602 pooled out-of-fold macro-F1 (95% confidence interval: 0.7438–0.7770). The farmer-advisory application layer is not yet implemented.

`PyTorch` `EfficientNet` `ConvNeXt` `Computer Vision` `Model Evaluation`

## 🏆 Achievements

- 🥇 **Finalist — Paytm Hire Hackathon**
- 🏅 **Bharatiya Antariksh Hackathon 2026** · **Smart India Hackathon** · **Myntra WeForShe HackerRamp**
- 🧩 **300+ DSA problems solved** across LeetCode, GeeksforGeeks, Codeforces, and other platforms

## 🎓 Certifications & Workshops

- Oracle — Certification
- Hugging Face — Agents Course Certificate
- AI Tools & Claude Workshop — be10x (July 2025)

## 🎓 Education

**B.Tech, Computer Science & Engineering** — Indian Institute of Information Technology, Pune (2028)

<div align="center">

*LLMs generate. Good engineering makes their outputs useful, testable, and trustworthy.*

<a href="https://www.linkedin.com/in/gargi-pareek-004895364"><img src="https://img.shields.io/badge/Let's%20Connect-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn" /></a>
<a href="mailto:gargipareek2007@gmail.com"><img src="https://img.shields.io/badge/Email%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0891B2,50:2563EB,100:6D28D9&height=100&section=footer" width="100%" alt="" />

</div>
