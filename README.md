# Fortress — Private AI Architecture Overview

A local-first AI assistant platform for law firms, medical consultants, and high-net-worth individuals who require data sovereignty. No client data ever reaches OpenAI, Anthropic, Google, or any public cloud AI provider.

## The Problem

Professional services clients — lawyers, doctors, wealth managers — have genuine AI use cases: document summarisation, correspondence drafting, research synthesis. But their data is confidential, regulated, and in some cases legally privileged. Public cloud AI APIs are not an option.

## The Architecture

```
Client documents
      ↓
  n8n (orchestration)
      ↓
  CrewAI (multi-agent framework)
      ↓ ↓ ↓
 Specialist agents (research, draft, verify, review)
      ↓
  ChromaDB + LlamaIndex (vector retrieval / RAG)
      ↓
  Ollama — Llama 3 70B (local inference, on-premises)
      ↓
  Human review → Draft output (HITL mandatory)
```

**Key constraint:** Every workflow terminates at "Create Draft." No autonomous send. Human-in-the-loop at every output stage. This is non-negotiable.

## Stack

| Layer | Technology |
|-------|-----------|
| Orchestration | n8n (Docker) |
| Agent framework | CrewAI (Python) |
| LLM inference | Ollama — Llama 3 70B + 8B |
| Vector store | ChromaDB |
| Document indexing | LlamaIndex |
| Embeddings | Nomic-Embed-Text |
| Voice | Piper TTS + Whisper.cpp |
| Network | Cloudflare Zero Trust |
| Hardware | Mac Studio (M3/M4 Ultra, 128GB+ UMA) |

## Deployment Model

- Client premises or UK-based private hardware
- No public cloud AI at any point in the pipeline
- UK GDPR compliant — client remains Data Controller throughout
- ICO registration required before live data processing

## Status

**In development.** Architecture defined. Dev environment running on Groq API (LiteLLM abstraction layer allows hot-swap to Ollama for production). First client target: law firms in West Yorkshire.

## Author

Justin McPeake — [LinkedIn](https://www.linkedin.com/in/justin-mcpeake-85492140b)
