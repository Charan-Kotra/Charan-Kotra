## Hi, I'm Charan

MS Computer Science student at **Stony Brook University** (May 2028). I build backend, LLM and distributed systems, and I measure them: the READMEs show the benchmarks, how they were run and what they don't prove.

Looking for **Summer 2027 software engineering internships** (backend, AI engineering, distributed systems).

### Projects

| Project | What it is | Result |
|---|---|---|
| [**llm-gateway**](https://github.com/Charan-Kotra/llm-gateway) | OpenAI-compatible gateway over Gemini, Bedrock and Ollama with retries, fallback, circuit breakers and Redis-shared rate limits | 100% success while a provider failed 30% of calls; 784 req/s, 1.8 ms p50 overhead |
| [**bridgeops**](https://github.com/Charan-Kotra/bridgeops) | LLM-assisted pipeline that migrates messy customer data into HubSpot, rules first and an LLM only when unsure | 95.0% automated decisions at 97.4% precision on held-out data |
| [**RAGFORGE**](https://github.com/Charan-Kotra/RAGFORGE) | Local RAG service with hybrid search, reranking and an evaluation harness | Hit@1 0.82 → 0.93 with hybrid search; 19 of 28 answers complete with a 3B local model |
| [**ai-interview-coach**](https://github.com/Charan-Kotra/ai-interview-coach) | Mock interviews graded against a rubric, with evidence quotes checked against the answer | Same score on repeat grading 88.9% of the time; agreement with human graders not measured yet |
| [**raftline**](https://github.com/Charan-Kotra/raftline) | Raft consensus and a replicated key-value store in Go, standard library only, on a simulated network | 305 ms median failover with 5 servers; full test suite passed 100 of 100 runs |

**Open source:** [BerriAI/litellm#48583](https://github.com/BerriAI/litellm/pull/48583), a fix for lost token and request counts under concurrency (open, awaiting review).

### Tools I work with

Python · Go · SQL · TypeScript · FastAPI · PostgreSQL · Redis · Docker · AWS · Terraform · LangGraph · RAG · pytest · Playwright · GitHub Actions

### Contact

[LinkedIn](https://www.linkedin.com/in/charan-kotra) · charankotra348@gmail.com
