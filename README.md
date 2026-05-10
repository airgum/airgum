## Goumar Zainoulline

AI Product Builder. Granada, Spain. Building production AI systems
with Claude Code as primary IDE. Open to fully remote work.

### Current focus

Solo founder and sole engineer of Comm:ntator (Feb 2026 to present),
a multi-tenant SaaS that runs AI editorial pipelines end to end:
source monitoring, RAG relevance scoring, multi-step generation,
scheduled publication.

Case study: [commintator-showcase](https://github.com/airgum/commintator-showcase)

Stack: FastAPI (async SQLAlchemy + asyncpg), Next.js 15 / React 18 /
TypeScript, PostgreSQL, ChromaDB, Redis, Caddy, Docker Compose,
self-hosted CI runners on Oracle Cloud.

### What I work on day to day

- Multi-tenant isolation patterns: scoped vector collections,
  tenant-context middleware via ContextVar, per-row Postgres
  filtering, RLS readiness.
- LLM routing with a per-task cost-quality matrix: Groq free tier
  for simple tasks (lang detect, relevance, dedup), Gemini for
  complex generation. Per-user $0.10/day hard cap, per-provider
  model-id normalization, Fernet-encrypted keys at rest.
- Dual-write invariants between Postgres and external stores
  (Chroma, R2): single canonical deletion path, scheduled
  reconciler, per-row savepoint isolation. Encoded as CI-enforced
  architecture tests, not as developer discipline.
- CI and deploy discipline: 100% line coverage gate on the
  coverage branch (4273 tests), staging gate that blocks prod
  ships without a green staging run in the last 24h,
  FORCE_DEPLOY audit with redacted-diff Telegram alert.
- Encrypted daily backups to Cloudflare R2 (GPG, GFS retention
  7 / 4 / 6) with a separate verifier job and silent-failure
  alerting.

### Earlier work

- **MedicusMundiSur** (Jul 2025 to Feb 2026). Product Manager,
  AI Knowledge Systems. Shipped a production RAG system on an
  open-source stack (n8n, Postgres, Hugging Face) consolidating
  fragmented internal knowledge. Saved teams ~26h/week.
- **Bianki & Partners** (2013 to 2019, 2020 to 2022). Senior
  Research Strategist & Team Lead. Managed 50+ cross-functional
  teams across 8+ regions and 10K+ respondents. Cut delivery
  time 20% and analytical errors 60% via methodology
  improvements.
- **Intel Corporation** (2019 to 2020). Director of B2B Research.
  360-degree program informing Xeon roadmap: 60 expert interviews
  plus n=500 quantitative, translated into engineering
  requirements.
- **Lovibilet** (2009 to 2014). Founder & Product Lead. NLP-based
  travel discovery, 34K organic users, 42% retention, profitable
  in year 1. Built the intent parser and managed look-to-book
  ratios under strict GDS API limits.

### Education

ITMO University, Saint Petersburg. Master's in Precision
Technologies, Faculty of Computer Technologies and Management
(2007). ITMO Startup Accelerator (2013). Azure AI Fundamentals
(AI-900) certified.

### Contact

- Email: goumar.zainoulline@gmail.com
- LinkedIn: [linkedin.com/in/goumar](https://linkedin.com/in/goumar/)
- Location: Granada, Spain. Spanish permanent residence with full
  work authorization.
