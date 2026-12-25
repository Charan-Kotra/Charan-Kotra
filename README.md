# Hi, I'm Charan 👋

MS Computer Science at **Stony Brook University** ('28) · Backend, LLM & Distributed Systems · **Looking for Summer 2027 SWE internships**

I like finding out what happens when things fail: a provider that hangs, a server that crashes mid-write, a model that isn't sure. Every project below has a benchmark or evaluation you can rerun, and its README says what the numbers don't prove. Three past internships across backend, test automation and generative AI. Based in Stony Brook, NY.

## What I've built

**[LLM Gateway](https://github.com/Charan-Kotra/llm-gateway)** · One OpenAI-compatible API over Gemini, Bedrock and Ollama (Oct-Dec 2026)
- Kept **100% of requests succeeding** while a provider failed 30% of its calls (66.4% with no protection), using retries, fallback and circuit breakers; when a provider hung, the breaker cut mean latency from **1,056 ms to 106 ms**
- Cut median overhead from **6.0 ms to 1.8 ms** and raised throughput from 192 to **784 requests/s** by caching key lookups and batching ledger writes; Redis shares rate limits, breakers and the response cache across processes

![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=4B8BBE) ![FastAPI](https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=009688) ![Redis](https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=FF4438) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=6C95FF) ![Docker](https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED) ![nginx](https://img.shields.io/badge/nginx-161b22?style=flat-square&logo=nginx&logoColor=009639)

<br />

**[raftline](https://github.com/Charan-Kotra/raftline)** · Fault-tolerant key-value store on Raft consensus (Nov-Dec 2026)
- Implements Raft in Go with only the standard library: five servers hold the same data, and any two can fail without losing a confirmed write; a new leader takes over in **305 ms** (median of 200 crashes on a simulated network)
- Passed the full 38-test suite, race detector on, in **100 of 100 runs**, covering crashes, network splits, lost messages and a linearizability checker

![Go](https://img.shields.io/badge/Go-161b22?style=flat-square&logo=go&logoColor=00ADD8) ![Raft](https://img.shields.io/badge/Raft-161b22?style=flat-square) ![Linearizability Testing](https://img.shields.io/badge/Linearizability%20Testing-161b22?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-161b22?style=flat-square&logo=githubactions&logoColor=2088FF)

<br />

**[BridgeOps](https://github.com/Charan-Kotra/bridgeops)** · AI-assisted customer data migration into HubSpot (Oct-Dec 2026)
- Automated **95.0% of decisions at 97.4% precision** on held-out exports, up from 64.6% with rules alone, for about **$0.006** in model cost; anything uncertain goes to a human review queue
- Made imports safe to rerun and reversible: writes are keyed by email, one bad record can't sink a batch, and rollback leaves alone any contact edited since the import

![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=4B8BBE) ![FastAPI](https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=009688) ![LangGraph](https://img.shields.io/badge/LangGraph-161b22?style=flat-square&logo=langgraph&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-161b22?style=flat-square&logo=googlegemini&logoColor=8E75B2) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=6C95FF) ![HubSpot](https://img.shields.io/badge/HubSpot-161b22?style=flat-square&logo=hubspot&logoColor=FF7A59)

<br />

**[RAGForge](https://github.com/Charan-Kotra/RAGFORGE)** · Question answering over documents, running fully locally (Sep-Dec 2026)
- Raised Hit@1 from **0.82 to 0.93** on 28 hand-labeled questions by combining keyword and vector search
- **35 of 35** citations pointed to a real source, and a 3B local model fully answered 19 of 28 questions

![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=4B8BBE) ![Qdrant](https://img.shields.io/badge/Qdrant-161b22?style=flat-square&logo=qdrant&logoColor=DC244C) ![BM25](https://img.shields.io/badge/BM25-161b22?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=009688) ![Redis](https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=FF4438) ![Ollama](https://img.shields.io/badge/Ollama-161b22?style=flat-square&logo=ollama&logoColor=white)

<br />

**[AI Interview Coach](https://github.com/Charan-Kotra/ai-interview-coach)** · Mock interviews graded against a rubric (Oct-Dec 2026)  
Asks behavioral, project and system design questions from your resume and a job description, then follows up on your weakest criterion. Scores are backed by quotes, and a quote that isn't in your answer is dropped.

![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=4B8BBE) ![FastAPI](https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=009688) ![LangGraph](https://img.shields.io/badge/LangGraph-161b22?style=flat-square&logo=langgraph&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=6C95FF) ![Next.js](https://img.shields.io/badge/Next.js-161b22?style=flat-square&logo=nextdotjs&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-161b22?style=flat-square&logo=terraform&logoColor=844FBA)

<br />

## Internships

- **Upfront** · Generative AI Engineer Intern (May-Jul 2026)
- **ChannelSoft IT Services** · Software Test Engineer Intern (Dec 2025-Apr 2026): built **140+ UI regression tests** in Playwright and TypeScript, cutting manual testing from **12 hours to 45 minutes**, plus API suites across 25+ payment endpoints
- **Sollers InfoTech** · Software Engineer Intern (May-Jul 2025): cut nightly reports from **28 to 9 minutes** and webhook ingestion latency by **34%**, and raised test coverage from 68% to 89%

<br />

## Open source

Contributing to **[LiteLLM](https://github.com/BerriAI/litellm)**, an open-source LLM gateway:

- [#48583](https://github.com/BerriAI/litellm/pull/48583) Fixes usage counts lost when requests finish at the same time: a burst of 20 requests was counted as **6 tokens instead of 60**, letting deployments blow past their limits (open, awaiting review)

![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=4B8BBE) ![Redis](https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=FF4438)

<br />

## Tech

**Languages**

![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=4B8BBE) ![Go](https://img.shields.io/badge/Go-161b22?style=flat-square&logo=go&logoColor=00ADD8) ![TypeScript](https://img.shields.io/badge/TypeScript-161b22?style=flat-square&logo=typescript&logoColor=3178C6) ![SQL](https://img.shields.io/badge/SQL-161b22?style=flat-square)

**Backend**

![FastAPI](https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=009688) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=6C95FF) ![Redis](https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=FF4438) ![nginx](https://img.shields.io/badge/nginx-161b22?style=flat-square&logo=nginx&logoColor=009639) ![REST APIs](https://img.shields.io/badge/REST%20APIs-161b22?style=flat-square)

**AI**

![LangGraph](https://img.shields.io/badge/LangGraph-161b22?style=flat-square&logo=langgraph&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-161b22?style=flat-square) ![LLM Evaluation](https://img.shields.io/badge/LLM%20Evaluation-161b22?style=flat-square) ![Qdrant](https://img.shields.io/badge/Qdrant-161b22?style=flat-square&logo=qdrant&logoColor=DC244C) ![Gemini](https://img.shields.io/badge/Gemini-161b22?style=flat-square&logo=googlegemini&logoColor=8E75B2) ![Amazon Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-161b22?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-161b22?style=flat-square&logo=ollama&logoColor=white)

**Cloud & Infrastructure**

![AWS](https://img.shields.io/badge/AWS-161b22?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED) ![Terraform](https://img.shields.io/badge/Terraform-161b22?style=flat-square&logo=terraform&logoColor=844FBA) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-161b22?style=flat-square&logo=githubactions&logoColor=2088FF) ![Linux](https://img.shields.io/badge/Linux-161b22?style=flat-square&logo=linux&logoColor=FCC624)

**Testing**

![pytest](https://img.shields.io/badge/pytest-161b22?style=flat-square&logo=pytest&logoColor=0A9EDC) ![Playwright](https://img.shields.io/badge/Playwright-161b22?style=flat-square) ![Postman](https://img.shields.io/badge/Postman-161b22?style=flat-square&logo=postman&logoColor=FF6C37) ![Load Testing](https://img.shields.io/badge/Load%20Testing-161b22?style=flat-square)

## Connect

[charan-kotra.github.io](https://charan-kotra.github.io) · [LinkedIn](https://www.linkedin.com/in/charan-kotra) · [charankotra348@gmail.com](mailto:charankotra348@gmail.com)
