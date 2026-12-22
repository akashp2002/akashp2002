# Akash P · AI Engineer

I build and evaluate AI agents and retrieval systems in Python. I’m based in Kerala, India, and open to relocation for GenAI engineering roles.

[Portfolio](https://akash-p.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/akash-p-a80255291/)

## Open source

**[Hugging Face Sentence Transformers #4652](https://github.com/huggingface/sentence-transformers/pull/4652) · Merged**  
I removed repeated NDCG calculations from the retrieval evaluator. Retrieval and scoring took **12–49% less time** on a synthetic CPU benchmark, depending on the cutoffs tested. Scores were identical.

**[FlagEmbedding #1670](https://github.com/FlagOpen/FlagEmbedding/pull/1670) · Open**  
I proposed reusing embeddings computed during batch-size selection to avoid encoding the first batch twice.

## Selected projects

### [CareerPilot AI](https://github.com/akashp2002/careerpilot_ai)

A LangGraph agent searches job boards through MCP, retries weak searches and verifies each claimed strength against the résumé. I improved ranking from **0.68 to 0.94 NDCG@10** on 330 graded pairs of six synthetic résumés and 55 real postings.

[Try a sample résumé](https://ai-careerpilot.duckdns.org) · [Video](https://youtu.be/81gS3jY-cFY) · [Architecture](https://github.com/akashp2002/careerpilot_ai/blob/main/docs/ARCHITECTURE.md) · [Evaluation](https://github.com/akashp2002/careerpilot_ai/blob/main/docs/DEVELOPMENT.md#testing-and-quality-checks)

### [Cloudflare Incident RAG](https://github.com/akashp2002/CLOUDFLARE_ASSISTANT)

Answers questions from 99 outage reports with citations. The right report ranked first **96.9%** of the time on 322 questions with reranking, or **96.6%** when tuning settings on separate questions. I cut CPU reranking time from **13.8 to 3.5 seconds** per query.

[Demo](https://cloudflare-assistant.vercel.app/) · [Video](https://youtu.be/mhkmam5SiZw) · [Retrieval benchmark](https://github.com/akashp2002/CLOUDFLARE_ASSISTANT#held-out-check-of-the-tuned-settings) · [Latency tests](https://github.com/akashp2002/CLOUDFLARE_ASSISTANT#reranker-latency-on-cpu)

### [CodeSense](https://github.com/akashp2002/CodeSense)

This coding agent traces dependencies and checks the exact diff against the user’s approval before opening a pull request. In a local copy of CareerPilot, renaming `client_ip` to `visitor_ip` took **10 edits across 3 files**.

[Rename example](https://github.com/akashp2002/portfolio/blob/main/src/content/cases/codesense/rename.ts) · [Approval check](https://github.com/akashp2002/CodeSense/blob/0f6830cf6839a11babb51c317c3ee07e59621796/Backend/src/codesense/api.py#L665-L680)

**Core stack** · Python, FastAPI, LangGraph, MCP, Qdrant, PostgreSQL, Redis, React, Docker, GitHub Actions and AWS
