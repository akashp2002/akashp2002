# Hi, I'm Akash P

**AI Engineer building LLM applications that are tested, measured and deployed.**

I'm an MCA graduate (2026) from Kerala, India(Open To Relocate). I work mainly with Python, LangGraph, RAG and FastAPI, and I care about proving that an AI system works, not just that it runs.

**Open to AI Engineer, Generative AI and LLM roles.** [Connect on LinkedIn](https://www.linkedin.com/in/akash-p-a80255291/)

🌐 **Personal Portfolio:** [https://akash-p.vercel.app/](https://akash-p.vercel.app/)

## Featured projects

### [CareerPilot AI](https://github.com/akashp2002/careerpilot_ai)

An AI agent that finds jobs matching your resume and backs every claimed strength with a quote from it.

- Ranking quality (NDCG@10) raised from 0.68 to 0.94 on 330 graded resume-job pairs
- 750+ tests, a ranking-quality check and an agent evaluation run before each AWS deployment
- **Built with:** LangGraph, MCP, FastAPI, PostgreSQL, Redis, React, AWS

[Live demo](https://ai-careerpilot.duckdns.org) (no sign-up needed) · [Video](https://youtu.be/81gS3jY-cFY?si=qlEKEdS3ZKA7NSh3)

### [Cloudflare Incident RAG](https://github.com/akashp2002/CLOUDFLARE_ASSISTANT)

Answers questions about Cloudflare outages from 99 public postmortems, with sources, and declines when the reports don't have the answer.

- Top-1 retrieval accuracy raised from 92.5% to 96.9% on 322 questions
- CPU reranking made 4x faster with no loss in accuracy
- **Built with:** LlamaIndex, Qdrant, BM25, cross-encoder reranking, FastAPI, React, Docker

[Live demo](https://cloudflare-assistant.vercel.app/) · [Video](https://youtu.be/mhkmam5SiZw)

## Open source

- **[huggingface/sentence-transformers #4652](https://github.com/huggingface/sentence-transformers/pull/4652)** (merged): made retrieval evaluation skip repeated NDCG work. Same scores, 12% to 49% faster on a synthetic benchmark, depending on how many cutoffs are scored.
- **[FlagOpen/FlagEmbedding #1670](https://github.com/FlagOpen/FlagEmbedding/pull/1670)** (in review): stops the embedder from encoding the first batch twice when it probes the batch size.

## Tech stack

| Area | Tools |
| --- | --- |
| AI | LangGraph, LlamaIndex, LangChain, MCP, RAG, Hugging Face Transformers, Ollama |
| Backend | Python, FastAPI, Node.js, Express.js |
| Data | PostgreSQL, Redis, Qdrant, MongoDB, MySQL |
| Deployment | AWS (EC2, RDS), Docker, GitHub Actions, Nginx |
| Frontend | React, TypeScript, JavaScript |
