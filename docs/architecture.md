# Architecture

## Overview

LegalMind-TrustGPT is a two-service stack:

1. **Flowise (3200)** — RAG/chat for uploads + URL analysis + U.S. legal APIs
2. **Docassemble (3201/3443)** — Guided interviews for trust/estate documents

## Data Flow

1. **User question + uploaded docs/URLs** → Flowise retriever
2. **HTTP nodes** call CourtListener (opinions), eCFR (regs), GovInfo (statutes)
3. **LLM** composes an answer with clickable citations
4. **(Optional)** Docassemble produces document drafts; it can embed citations sourced by Flowise/APIs

## Architecture Diagram

```
┌─────────────┐
│    User     │
└──────┬──────┘
       │
       ├──────────────────────────────────┐
       │                                  │
       v                                  v
┌─────────────────┐              ┌──────────────────┐
│    Flowise      │              │   Docassemble    │
│   Port 3200     │              │  Ports 3201/3443 │
│                 │              │                  │
│ • Upload Docs   │              │ • Trust Wizard   │
│ • URL Analyzer  │              │ • Pour-over Will │
│ • RAG Engine    │              │ • POA Generator  │
│ • Vector Store  │              │                  │
└────────┬────────┘              └──────────────────┘
         │
         ├──────────────┬──────────────┬──────────────┐
         v              v              v              v
┌──────────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐
│CourtListener │ │   eCFR   │ │ GovInfo  │ │OpenAI LLM API│
│ (Case Law)   │ │  (Regs)  │ │(Statutes)│ │  (GPT-4o)    │
└──────────────┘ └──────────┘ └──────────┘ └──────────────┘
```

## Component Details

### Flowise
- **Purpose**: Chatbot with RAG capabilities for legal research
- **Features**:
  - Document upload (PDF, DOCX, TXT, MD, HTML)
  - Web URL scraping and analysis
  - Vector embeddings (OpenAI text-embedding-3-large)
  - In-memory vector store (can be upgraded to pgvector/Weaviate)
  - Integration with three U.S. legal data APIs
  - Citation-backed responses
- **Technology**: Node.js-based visual workflow builder
- **Storage**: Docker volume `flowise_data` at `/root/.flowise`

### Docassemble
- **Purpose**: Interview-driven legal document assembly
- **Features**:
  - Guided questionnaires for trust documents
  - PDF/DOCX generation
  - Support for complex branching logic
  - Multi-language support
- **Technology**: Python-based (Flask/Jinja2)
- **Storage**: Docker volume `docassemble_data` at `/usr/share/docassemble/files`

## Security Notes

1. **API Keys**: Keep API keys in `flowise.env` (not committed to Git)
2. **Network Policies**: Consider firewall rules if exposing ports externally
3. **Authentication**: Both services use basic auth (change default passwords!)
4. **HTTPS**: Docassemble supports HTTPS on port 3443 with self-signed cert
5. **Model Guardrails**: Add prompt engineering to require sources for legal claims

## Extensibility

### Vector Store Upgrades
- Replace in-memory store with **pgvector** (PostgreSQL) for persistence
- Consider **Weaviate** for hybrid search capabilities
- Add **Pinecone** for managed vector database

### State-Specific Trust Codes
- Ingest state-specific statutes (e.g., Florida Probate Code, California Trust Code)
- Create separate vector indexes per jurisdiction
- Add state selector in chatflow

### Contract Analysis
- Add contract playbook templates
- Build clause library with risk scoring
- Integrate redline comparison tools

### Enhanced Citations
- Validate all citations are resolvable
- Add Bluebook formatting
- Link to primary sources with deep links

## Performance Considerations

- **Vector Store**: In-memory is fast but limited by RAM
- **Embeddings**: OpenAI API calls add latency (~200ms per chunk)
- **LLM Generation**: GPT-4o-mini provides good balance of speed and quality
- **Document Processing**: Large PDFs may take 10-30s to chunk and embed

## Deployment Options

### Current (Docker Compose)
- **Pros**: Simple, portable, works on any OS with Docker
- **Cons**: Single-host, manual scaling

### Future Options
- **Kubernetes**: For production-grade scaling and orchestration
- **Cloud**: Deploy to AWS ECS, Google Cloud Run, or Azure Container Instances
- **Serverless**: Consider AWS Lambda + API Gateway for event-driven architecture
