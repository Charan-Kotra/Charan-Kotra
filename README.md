<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Charan Kotra. Backend and LLM systems, measured." src="assets/header-light.svg" width="100%">
</picture>

MS Computer Science student at **Stony Brook University** (May 2028), with internships in backend, test automation and generative AI. I build backend and LLM systems, and each README shows how its numbers were measured and what they don't prove.

**Looking for Summer 2027 software engineering internships.** [Website](https://charan-kotra.github.io) · [LinkedIn](https://www.linkedin.com/in/charan-kotra) · [Email](mailto:charankotra348@gmail.com)

## Projects

<table>
<tr>
<td width="50%" valign="top">

### [LLM Gateway](https://github.com/Charan-Kotra/llm-gateway)

**784 requests/s, 1.8 ms median overhead**

One OpenAI-compatible API over Gemini, Bedrock and Ollama. Requests kept succeeding while a provider failed 30% of its calls.

`Python` `FastAPI` `Redis` `PostgreSQL`

</td>
<td width="50%" valign="top">

### [BridgeOps](https://github.com/Charan-Kotra/bridgeops)

**95.0% automated, 97.4% precision**

Moves messy customer data into HubSpot. Rules decide first, and an LLM is asked only when they are unsure. Measured on held-out data.

`Python` `LangGraph` `Gemini` `PostgreSQL`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [RAGForge](https://github.com/Charan-Kotra/RAGFORGE)

**Right source ranked first: 82% → 93%**

Question answering over documents, running locally. Hybrid search made the difference. A 3B local model gave complete answers to 19 of 28 questions.

`Python` `Qdrant` `BM25` `Ollama`

</td>
<td width="50%" valign="top">

### [raftline](https://github.com/Charan-Kotra/raftline)

**305 ms median failover, 5 servers**

A key-value store on Raft consensus, using only Go's standard library. Runs on a simulated network that crashes servers and drops messages.

`Go` `Raft` `Linearizability testing`

</td>
</tr>
</table>

**Also:** [AI Interview Coach](https://github.com/Charan-Kotra/ai-interview-coach) grades mock interviews against a rubric and checks every quote it cites against the answer.

**Open source:** [LiteLLM #48583](https://github.com/BerriAI/litellm/pull/48583) fixes token and request counts lost under concurrency (open, awaiting review).

## Tools

| | |
|---|---|
| **Languages** | Python, Go, SQL, TypeScript |
| **Backend** | FastAPI, PostgreSQL, Redis, Docker |
| **AI** | LangGraph, RAG, LLM evaluation, Gemini, Bedrock, Ollama |
| **Cloud and testing** | AWS, Terraform, GitHub Actions, pytest, Playwright |
