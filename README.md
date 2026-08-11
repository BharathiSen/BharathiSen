![Hero banner](hero.gif)

<h1 align="center">Hi, I'm Bharathi Senthilkumar 👋</h1>
<h3 align="center">AI Engineer · Software Development Engineer · Backend & Full-Stack Developer</h3>

<p align="center">
Building reliable, AI-integrated backend systems - from concurrent API infrastructure to LLM-powered insights.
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
- 🧠 **Focus:** AI Engineering & Backend Software Engineering — building multi-tenant SaaS systems, LLM-integrated APIs, and cloud-native infrastructure
- ⚙️ **What I work on:** concurrent/distributed systems, API reliability & observability, retrieval-augmented and structured-output AI features, secure auth & multi-tenancy
- ⚡ **Problem Solving:** 1,600+ problems solved across LeetCode, CodeChef, and SkillRack
- 📚 **Research:** Published author, [IEEE ICSSS 2025](https://ieeexplore.ieee.org/document/11346190/authors#authors) — Cloud–DevOps synergy for scalable MLOps
- 🌱 **Currently deepening:** retrieval-augmented generation (RAG) with vector databases, and production-grade LLM system design
- 💼 **Open to:** AI Engineer, SDE, and Backend Engineer internship / new-grad roles

---

## 🛠 Tech Stack

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-E34A86?style=flat-square&logo=java&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**AI / LLM Engineering**
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Vercel AI SDK](https://img.shields.io/badge/Vercel%20AI%20SDK-000000?style=flat-square&logo=vercel&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square)

**Backend & Frameworks**
![FastAPI](https://img.shields.io/badge/FastAPI-059688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-black?style=flat-square&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)

**Data & Infra**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Firebase](https://img.shields.io/badge/Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-2088FF?style=flat-square&logo=github-actions&logoColor=white)

---

## 🚀 Featured Projects

### 🔹 API Reliability Lab — *flagship project*
Multi-tenant **AI-powered SaaS** that load-tests and analyzes the reliability of any public API — built to mirror real production observability tooling.

- ⚡ Concurrent probing engine (1–20 parallel GET/POST requests) with **live progress via Server-Sent Events**
- 📊 Computes **p50 / p95 latency and error-rate** metrics, plus **AI-generated reliability insights** (OpenAI + Zod-validated structured output, with a heuristic fallback)
- 🔐 Credentials-based auth (NextAuth + JWT) with route-level middleware; **SHA-256-hashed API keys**, revealed once
- 🛡️ **SSRF-hardened** outbound requests, per-project ownership checks, Redis-backed rate limiting (tiered Free/Pro)
- ✅ 22 unit tests (Vitest) + 5 Playwright end-to-end smoke tests, Dockerized, CI via GitHub Actions, deployed on Vercel

**Stack:** Next.js 14 (App Router) · TypeScript · PostgreSQL + Prisma · Redis · OpenAI · Zod · NextAuth · Docker

🔗 [Live Demo](https://arp-cgpt.vercel.app/) · [GitHub Repo](https://github.com/BharathiSen/ARP-cgpt)

### 🔹 Carbon-Aware Serverless Scheduler
Serverless workload scheduler on GCP that routes jobs to whichever region has the lowest real-time carbon intensity.

**Impact:** ~87.8% reduction in estimated emissions vs. a naive always-on-nearest-region scheduler.

**Stack:** Python · GCP Cloud Run · Firestore

🔗 [GitHub Repo](https://github.com/BharathiSen/cass)

### 🔹 TaskFlow
Multi-tenant backend service for organizations to manage tasks and orders, with role-based access control, pagination, caching, and secure authentication.

**Stack:** Python · PostgreSQL · Redis · JWT/RBAC

🔗 [GitHub Repo](https://github.com/BharathiSen/Taskflow)

### 🔹 VectorShift Frontend
AI workflow-builder frontend assessment project — scalable component architecture for a drag-and-drop LLM pipeline UI.

**Stack:** React · JavaScript

🔗 [Live Demo](https://vector-shift-frontend-theta.vercel.app/) · [GitHub Repo](https://github.com/BharathiSen/vector-shift)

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
