<div align="center">

<h1>Hey, I'm Gargi Pareek 👋</h1>

<img src="assets/coding.gif" width="360" alt="Animated illustration of a person coding at a laptop" />

<p><b>CSE @ IIIT Pune · Exploring how to make LLMs actually useful</b></p>

<img src="https://img.shields.io/badge/LLM%20Engineering-6D28D9?style=for-the-badge" alt="LLM inference" />
<img src="https://img.shields.io/badge/Open%20to-Internships-16A34A?style=for-the-badge" alt="Open to internships" />

<br/><br/>

<a href="https://www.linkedin.com/in/gargi-pareek-004895364"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:gargipareek2007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://github.com/GargiPareek-27"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>

</div>

---

## ✨ A little about me

I'm a **Computer Science undergrad at IIIT Pune** (Class of 2028), interested in what happens *inside* AI systems—and how to turn that into useful things people can actually rely on.

At the moment, I'm especially exploring **LLM inference and fine-tuning**: how models generate answers, how they can be adapted to a task, and how to evaluate whether those answers are any good. I'm also learning more about **RAG, agentic systems, and reliable LLM application engineering**.

I like building with **Python, FastAPI, and Docker**. My goal? Less “the model said so,” more “we checked.” 🙂

## 🔭 What I'm exploring now

<table>
<tr>
<td width="50%" valign="top">

### ⚡ Inference
How models generate text, what affects their behavior, and how to work with LLM APIs and Hugging Face models.

</td>
<td width="50%" valign="top">

### 🧪 Fine-tuning
Dataset preparation, supervised fine-tuning concepts, training workflows, and how to evaluate adapted models.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📚 RAG & retrieval
Chunking, embeddings, vector stores, hybrid search, reranking, and checking whether retrieval finds useful evidence.

</td>
<td width="50%" valign="top">

### 🤖 Agents & reliability
Tool use, LangChain, LangGraph, MCP fundamentals, structured outputs, safety checks, and evaluation.

</td>
</tr>
</table>

*These are active learning areas—I’m building my knowledge through study and projects.*

## 🧰 My toolkit

| Focus | Skills & tools |
| --- | --- |
| **LLMs & inference** | Transformers, tokenization, attention, embeddings, GPT concepts, training vs. inference, Hugging Face Transformers and Datasets, LLM APIs |
| **Fine-tuning** | Dataset preparation, supervised fine-tuning (SFT) concepts, fine-tuning workflows, evaluation |
| **RAG & retrieval** | Document chunking, embeddings, vector database concepts, retrieval, hybrid search, reranking, RAG evaluation fundamentals |
| **Agents** | LangChain, LangGraph, agent architecture, tool/function calling, MCP fundamentals |
| **Evaluation & safety** | LLM/RAG evaluation, guardrails, prompt-injection awareness and testing, structured-output validation, LangSmith tracing/evaluation fundamentals |
| **Backend & delivery** | Python, FastAPI, REST APIs, Docker, Git, GitHub Actions, CI/CD fundamentals, LLM API integration |
| **Machine learning** | PyTorch, scikit-learn, TensorFlow, classical ML, deep learning, NLP |
| **Languages & frontend** | Python, C++, C, SQL/MySQL · Next.js, TypeScript, Tailwind CSS |

## 🚀 A few things I've built

### 🧮 EquationAI
#### Neuro-Symbolic LLM Math Solver

<a href="https://equation-ai.vercel.app/"><img src="https://img.shields.io/badge/Try%20the%20demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live demo" /></a>
<a href="https://github.com/GargiPareek-27/EquationAI"><img src="https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white" alt="Repository" /></a>
<a href="https://github.com/GargiPareek-27/EquationAI/blob/main/ARCHITECTURE.md"><img src="https://img.shields.io/badge/Architecture-6D28D9?style=flat-square" alt="Architecture" /></a>
<a href="https://github.com/GargiPareek-27/EquationAI/blob/main/docs/EVAL.md"><img src="https://img.shields.io/badge/Evaluation-2563EB?style=flat-square" alt="Evaluation" /></a>

> **The LLM plans. SymPy computes. A verifier checks.**

Gemini turns a natural-language problem into a structured plan. A restricted, isolated SymPy worker executes it, then a verifier checks the result against the model’s independent claim. If something goes wrong, a bounded repair loop can use execution feedback to try again.

<img src="https://img.shields.io/badge/43%20problems-24%20categories-2563EB?style=flat-square" alt="43 problems across 24 categories" />
<img src="https://img.shields.io/badge/200%2B-automated%20tests-16A34A?style=flat-square" alt="200 plus automated tests" />

- AST validation, a restricted execution namespace, and process-level isolation.
- Independent answer checking and error-driven repair.
- Evaluation includes adversarial and prompt-injection inputs.
- GitHub Actions checks.

`Python` `FastAPI` `Gemini API` `SymPy` `Next.js` `Docker`

---

### 🩺 CuraLLM
#### Evidence-Grounded Medical Information Assistant · *In progress*

<a href="https://github.com/GargiPareek-27/CuraLLM"><img src="https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white" alt="Repository" /></a>

Exploring how to make medical information assistants more evidence-grounded, careful about uncertainty, and safer to use.

**Built so far:** FastAPI backend foundation, Docker Compose setup, PostgreSQL/pgvector foundation, source registry, and a demo chat interface. The chat currently uses deterministic mock inference. Real-model responses, embedding-based retrieval, claim-level verification, and measured safety evaluation are still in progress.

`Python` `FastAPI` `Docker Compose` `PostgreSQL/pgvector` `Next.js`

---

### 🌱 AI Farmer Advisory
#### Soybean Leaf Disease Classification

<a href="https://github.com/GargiPareek-27/AI-Farmer-Advisory-Project"><img src="https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white" alt="Repository" /></a>

A six-class soybean leaf-disease classification project using leakage-aware grouping, stratified five-fold cross-validation, transfer learning, and model ensembling.

**Best recorded result:** 0.7602 pooled out-of-fold macro-F1  
**95% confidence interval:** 0.7438–0.7770

The farmer-advisory application layer is not yet implemented.

`PyTorch` `EfficientNet` `ConvNeXt` `Computer Vision` `Model Evaluation`

## 🏅 Outside the terminal

- 🥇 **Finalist — Paytm Hire Hackathon**
- 🏅 Participated in 10+ hackathons including **Bharatiya Antariksh Hackathon 2026** · **Smart India Hackathon** · **Myntra WeForShe HackerRamp**
- 🧩 **300+ DSA problems solved** across LeetCode, GeeksforGeeks, Codeforces, and other platforms

## 📜 Learning & certifications

- **Oracle — OCI AI Foundations Associate**  
  AI, ML, deep learning, and generative AI fundamentals, including applications within Oracle Cloud Infrastructure.
- **Hugging Face — Certificate of Fundamentals of Agents**  
  Agent fundamentals, tool usage, LLM message formats, Think-Act-Observe workflows, and building an introductory agent with smolagents.
- **AI Tools & Claude Workshop — be10x** · July 2025

## 🎓 Education

**B.Tech, Computer Science & Engineering**  
Indian Institute of Information Technology, Pune · Class of 2028

---

<div align="center">

*Still learning, still building, and always curious about what happens between a model and a reliable product.*

<a href="https://www.linkedin.com/in/gargi-pareek-004895364"><img src="https://img.shields.io/badge/Let's%20Connect-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn" /></a>
<a href="mailto:gargipareek2007@gmail.com"><img src="https://img.shields.io/badge/Email%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email me" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0891B2,50:2563EB,100:6D28D9&height=100&section=footer" width="100%" alt="" />

</div>
