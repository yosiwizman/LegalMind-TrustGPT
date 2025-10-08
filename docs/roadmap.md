# Roadmap

## Phase 1: Core Functionality ✅ (Current)
- [x] Docker Compose setup
- [x] Flowise chatbot with RAG
- [x] Document upload (PDF, DOCX, TXT, MD, HTML)
- [x] URL/web scraping for legal docs
- [x] CourtListener integration (case law)
- [x] eCFR integration (regulations)
- [x] GovInfo integration (statutes)
- [x] Docassemble service for trust documents
- [x] Basic citation formatting
- [x] MIT license
- [x] Documentation (README, architecture, API docs)

---

## Phase 2: Enhanced Legal Data (Q2 2025)
- [ ] **State-specific trust code ingestion**
  - Florida Probate Code (Title XLII)
  - California Probate Code
  - New York Estates, Powers and Trusts Law (EPTL)
  - Texas Estates Code
  - Add state selector in chatflow

- [ ] **Expanded API coverage**
  - Justia API (alternative case law source)
  - Legal Information Institute (Cornell LII)
  - State-level court databases (where available)

- [ ] **Citation validator**
  - Verify all citations resolve to valid sources
  - Flag broken or outdated links
  - Suggest alternative citations

---

## Phase 3: Production-Grade Infrastructure (Q3 2025)
- [ ] **Persistent vector database**
  - Migrate from in-memory to pgvector (PostgreSQL)
  - Or: Weaviate for hybrid search
  - Or: Pinecone for managed vector DB

- [ ] **User authentication**
  - Multi-user support in Flowise
  - Role-based access control (RBAC)
  - Integration with OAuth providers

- [ ] **Monitoring and logging**
  - Prometheus metrics
  - Grafana dashboards
  - Centralized logging (ELK stack)

- [ ] **Backup and disaster recovery**
  - Automated volume backups
  - Point-in-time recovery
  - Off-site backup storage

---

## Phase 4: Contract Analysis Module (Q4 2025)
- [ ] **Contract playbook library**
  - NDA templates with clause analysis
  - Employment agreement playbooks
  - Real estate purchase agreements
  - Service agreements

- [ ] **Redline comparison tool**
  - Upload two versions of a contract
  - Visual diff with explanations
  - Risk scoring for changes

- [ ] **Clause extraction and classification**
  - Identify key clauses (indemnity, liability, termination)
  - Risk assessment per clause
  - Suggest alternative language

---

## Phase 5: Docassemble Trust Package (Q1 2026)
- [ ] **Revocable living trust templates**
  - Single grantor
  - Joint grantor (married couples)
  - AB trust (credit shelter trust)
  - QTIP trust

- [ ] **Pour-over will generator**
  - Integrated with trust documents
  - Guardian designations for minors
  - Executor appointments

- [ ] **Power of Attorney (POA) documents**
  - Healthcare POA
  - Financial POA
  - HIPAA authorization

- [ ] **Living will / advance directive**
  - State-specific templates
  - End-of-life preferences

---

## Phase 6: AI Enhancements (Q2 2026)
- [ ] **Multi-turn conversation memory**
  - Context retention across sessions
  - User preference learning
  - Project/matter organization

- [ ] **Structured output for legal forms**
  - Extract form data from conversations
  - Pre-fill Docassemble interviews
  - Generate draft documents in chat

- [ ] **Legal research assistant mode**
  - Summarize cases by topic
  - Compare holdings across jurisdictions
  - Timeline visualization for case law evolution

- [ ] **Multilingual support**
  - Spanish legal translations
  - Bilingual document generation
  - Citation format localization

---

## Phase 7: Enterprise Features (Q3 2026)
- [ ] **Matter management integration**
  - Clio integration
  - MyCase integration
  - PracticePanther integration

- [ ] **Document management system (DMS)**
  - NetDocuments integration
  - iManage integration
  - Version control and audit trails

- [ ] **Billing and time tracking**
  - Automatic time entries from chat interactions
  - Billable vs. non-billable classification
  - Export to accounting systems

- [ ] **Collaborative features**
  - Shared workspaces
  - Team chat within matters
  - Document commenting and annotations

---

## Future Considerations

### Compliance and Ethics
- ABA Model Rules of Professional Conduct adherence
- State bar association compliance checks
- Client confidentiality safeguards
- Audit logging for ethical review

### AI Model Improvements
- Fine-tune on legal domain data
- Domain-specific embeddings
- Smaller, faster models for cost efficiency
- On-premise LLM option (Llama, Mistral)

### User Experience
- Mobile app (iOS/Android)
- Voice input/output
- Dark mode
- Accessibility (WCAG 2.1 AA compliance)

### Integration Ecosystem
- Zapier/Make.com connectors
- API for third-party integrations
- Webhooks for event notifications
- Plugin architecture for custom extensions

---

## Contributing

We welcome contributions! If you'd like to work on any of these roadmap items, please:

1. Open an issue on GitHub to discuss your approach
2. Fork the repository
3. Create a feature branch
4. Submit a pull request with tests and documentation

---

## Feedback

Have suggestions for the roadmap? Open an issue with the "enhancement" label or email yosiwizman5638@gmail.com.
