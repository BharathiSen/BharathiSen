![Hero banner](hero.gif)

<h1 align="center">I'm Bharathi Senthilkumar</h1>
<h3 align="center">AI Engineer · Backend & AI Infrastructure Developer</h3>

<p align="center">
Building production-shaped AI systems from concurrent backend infrastructure to agent orchestration and retrieval engineering.
</p>

<p align="center">
<a href="https://www.linkedin.com/in/bharathisenthilkumar28/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" /></a>
<a href="mailto:bharathisenthilkumar28@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" /></a>
<a href="https://medium.com/@bharathisenthilkumar28"><img src="https://img.shields.io/badge/Medium-12100E?style=flat-square&logo=medium&logoColor=white" /></a>
<a href="https://ieeexplore.ieee.org/document/11346190/authors#authors"><img src="https://img.shields.io/badge/IEEE%20Publication-00629B?style=flat-square&logo=ieee&logoColor=white" /></a>
</p>

---

## 🚀 About Me

- 🎓 **Education:** B.E. Electronics & Communication Engineering, [Chennai Institute of Technology](https://www.citchennai.edu.in/) (2023–2027) · **CGPA 8.9/10**
- 🧠 **Focus:** AI Engineering & Backend Software Engineering - multi-tenant SaaS systems, agent orchestration, retrieval-augmented generation (RAG), and secure API infrastructure
- ⚙️ **What I build:** concurrent/distributed backend systems, LLM-integrated APIs with structured outputs, hybrid vector search & retrieval pipelines, observable AI execution platforms
- ⚡ **Problem Solving:** 1,600+ problems solved across LeetCode, CodeChef, and SkillRack
- 📚 **Research:** Published author, [IEEE ICSSS 2025](https://ieeexplore.ieee.org/document/11346190/authors#authors) - Cloud–DevOps synergy for scalable MLOps
- 💼 **Open to:** AI Engineer, SDE, and Backend Engineer internship / new-grad roles

---

## 🛠 Tech Stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**AI / LLM Engineering**
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square)
![Vercel AI SDK](https://img.shields.io/badge/Vercel%20AI%20SDK-000000?style=flat-square&logo=vercel&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-4B8BBE?style=flat-square)

**Backend & Frameworks**
![FastAPI](https://img.shields.io/badge/FastAPI-059688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-black?style=flat-square&logo=react&logoColor=white)

**Data, Vector Search & Infra**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)

---

## 🚀 Featured Projects

### 🔹 API Reliability Lab
Multi-tenant **AI-powered SaaS** that load-tests and analyzes the reliability of any public API — built to mirror real production observability tooling.

- ⚡ Concurrent probing engine (1–20 parallel GET/POST) with custom headers/body and timeout handling, streamed live via **Server-Sent Events**
- 📊 Computes **p50/p95 latency, error %, avg/min/max**, plus **AI-generated reliability insights** — OpenAI output enforced with Zod schemas (risk level, confidence score, recommendations) and a heuristic fallback when the LLM is unavailable
- 🔐 NextAuth (Credentials + JWT) with route-level middleware, project-level ownership checks, and **SHA-256-hashed API keys** revealed once
- 🛡️ **SSRF-hardened** outbound requests, Redis-backed rate limiting and caching with in-memory fallback
- ✅ Vitest unit tests + Playwright smoke tests, Docker Compose, CI/CD via GitHub Actions, deployed on Vercel
- 🏗️ Single Next.js deployable (BFF) by design — no unnecessary service sprawl

**Stack:** Next.js 14 (App Router) · TypeScript · PostgreSQL + Prisma · Redis · OpenAI · Zod · NextAuth · Docker

🔗 [Live Demo](https://arp-cgpt.vercel.app/) · [GitHub Repo](https://github.com/BharathiSen/ARP-cgpt)

### 🔹 Orchestra
AI engineering platform that treats every agent run as a **durable, inspectable, replayable execution record** — not an ephemeral chat response — so developers can actually debug what an agent did.

- 🧩 Three execution pipelines: direct chat, tool-based workflows, and multi-agent orchestration
- 🔧 JSON-schema-based tool registry for predictable tool calling; **SSE streaming** for chat responses and execution events
- 📥 Document ingestion pipeline (PDF/DOCX/TXT → chunking → embeddings → **pgvector** retrieval) with two-tier memory (Redis + PostgreSQL) for conversational and persistent context
- 📈 Every AI turn logs timed steps, token/cost data, searchable history, ratings, and replay — full observability, not a black box
- 🛡️ Graceful degradation by design: Redis failure degrades memory, retrieval failure falls back to an ungrounded response, execution records are created *before* LLM calls so failures stay observable
- ⏱️ Measured, not assumed: ~0.4–0.9s direct chat, ~3.0–4.9s multi-agent runs, ~2.3s warm RAG retrieval

**Stack:** Next.js · React · FastAPI · PostgreSQL + pgvector · Redis · LangGraph · Docker Compose · Cloudflare Workers · Render

🔗 [Live Demo](https://orchestra.bharathis-ece2023.workers.dev/login) · [GitHub Repo](https://github.com/BharathiSen/Orchestra)

### 🔹 CodeAtlas
AI-powered repository intelligence platform that turns an unfamiliar codebase into **navigable, grounded intelligence** — every answer is anchored to real files in the repo, not a generic explanation.

- 🗂️ Point it at any public GitHub repo → ingests it into a searchable, three-pane workspace (file explorer, code/doc viewer, AI assistant) with repo-scoped and file-scoped chat
- 🌳 **Tree-sitter AST-aware chunking** across 15 languages instead of naive fixed-window text splitting
- 🔍 **Qdrant hybrid retrieval** — dense vector search + full-text matching, merged via Reciprocal Rank Fusion (RRF)
- 🔄 Swappable embedding layer (local 384-dim or Gemini 768-dim), incremental indexing via file-content SHA to skip re-embedding unchanged files, and context-budget enforcement for predictable LLM token cost
- 📊 Backed by a retrieval-quality benchmark measuring **recall@k and MRR** — retrieval decisions are validated, not assumed
- 🔐 GitHub OAuth, tiered rate limiting, Gemini failover, structured API responses, automated tests

**Stack:** Next.js 15 · FastAPI · Redis · Qdrant · Gemini

🔗 [GitHub Repo](https://github.com/BharathiSen/codeatlas)

---

## 📄 Research Publication

**IEEE ICSSS 2025** — *"A Literature Review on Cloud–DevOps Synergy for Scalable and Reliable Machine Learning Lifecycle Management"*
Researched scalable Cloud–DevOps–MLOps architectures and proposed the **Adaptive Cloud-DevOps Orchestration Framework (ACDOF)**.

🔗 [Read the paper](https://ieeexplore.ieee.org/document/11346190/authors#authors)

---

## 🌐 Connect With Me

- 📧 Email: [bharathisenthilkumar28@gmail.com](mailto:bharathisenthilkumar28@gmail.com)
- 💼 LinkedIn: [in/bharathisenthilkumar28](https://www.linkedin.com/in/bharathisenthilkumar28/)
- ✍️ Medium: [@bharathisenthilkumar28](https://medium.com/@bharathisenthilkumar28)
