# LegalMind-TrustGPT

A self-hosted U.S. legal assistant focused on trust/estate and contract workflows:
- Chat in plain English
- Upload PDFs/DOCX and paste URLs for analysis
- Retrieval-augmented answers with clickable U.S. citations via CourtListener (case law), eCFR (regulations), and GovInfo (statutes)
- Optional Docassemble module for guided trust documents (revocable trust, pour-over will, POAs)

## Stack

- Flowise (Port 3200): Visual LLM/RAG builder for chat + uploads + URL analysis
- Docassemble (Ports 3201/3443): Interview-driven legal document assembly
- Docker Compose for clean deployment

## Quick Start

```bash
# 1) Edit env values
# Set OPENAI_API_KEY and GOVINFO_API_KEY inside flowise.env

# 2) Launch services
docker compose pull
docker compose up -d

# 3) Open UIs
# Flowise:       http://localhost:3200  (admin / ChangeMe123!)
# Docassemble:   http://localhost:3201  |  https://localhost:3443

# 4) In Flowise
# - Flows > Import > select trust-law-chatflow.json
# - Upload PDFs / add URLs and start chatting
```

## Legal Data Sources

- CourtListener (opinions & citations): https://www.courtlistener.com/help/api/rest/
- eCFR (regulations): https://www.ecfr.gov/developers/documentation/api/v1
- GovInfo (U.S. Code & official pubs; needs api.data.gov key): https://www.govinfo.gov/features/api

Disclaimer: Outputs are for research/education and are not legal advice.

## Project Structure

```
.
├── docker-compose.yml
├── flowise.env
├── trust-law-chatflow.json
├── README.md
├── LICENSE
├── .gitignore
└── docs/
    ├── architecture.md
    ├── law-apis.md
    └── roadmap.md
```

## Ports

- Flowise: 3200
- Docassemble: 3201 (HTTP), 3443 (HTTPS)

## Configuration

### Flowise Credentials
- Username: admin
- Password: ChangeMe123! (change in flowise.env)

### Docassemble Credentials
- Email: admin@legalmind.local
- Password: ChangeMe123! (change in docker-compose.yml)

### API Keys
Before using the system, edit flowise.env and replace:
- OPENAI_API_KEY=sk-REPLACE_ME with your OpenAI API key
- GOVINFO_API_KEY=REPLACE_ME with your GovInfo API key from api.data.gov

## Usage

1. Start the services:
   ```bash
   docker compose up -d
   ```

2. Access Flowise:
   - Navigate to http://localhost:3200
   - Login with admin / ChangeMe123!
   - Import trust-law-chatflow.json (Flows > Import)

3. Upload documents or add URLs:
   - Use the file upload node to analyze PDFs, DOCX, or text files
   - Use the web loader to analyze online legal documents

4. Ask questions:
   - The assistant will provide answers with clickable citations from CourtListener, eCFR, and GovInfo

5. Access Docassemble (optional):
   - Navigate to http://localhost:3201 or https://localhost:3443
   - Use for guided trust document interviews

## Stopping Services

```bash
docker compose down
```

To remove volumes (data will be lost):
```bash
docker compose down -v
```

## License

MIT — see LICENSE

## Documentation

- Architecture Overview: docs/architecture.md
- Legal API Documentation: docs/law-apis.md
- Roadmap: docs/roadmap.md
