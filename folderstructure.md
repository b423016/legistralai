legal-ai-platform/
│
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── .env.local
├── .env.staging
├── .env.production
├── package.json                          # Monorepo root (Turborepo)
├── turbo.json                            # Turborepo pipeline config
├── pnpm-workspace.yaml                   # PNPM workspace definition
├── docker-compose.yml                    # Local dev — all services
├── docker-compose.override.yml           # Local dev overrides
├── docker-compose.staging.yml            # Staging environment
├── docker-compose.production.yml         # Production environment
├── Makefile                              # Common commands shortcuts
│
│
│
│ ═══════════════════════════════════════════════════════════════
│                        APPS DIRECTORY
│ ═══════════════════════════════════════════════════════════════
│
├── apps/
│   │
│   │
│   │ ─────────────────────────────────────────────────────────
│   │              BACKEND (FastAPI)
│   │ ─────────────────────────────────────────────────────────
│   │
│   ├── api/
│   │   ├── Dockerfile
│   │   ├── Dockerfile.dev
│   │   ├── requirements.txt
│   │   ├── requirements-dev.txt
│   │   ├── pyproject.toml
│   │   ├── alembic.ini
│   │   ├── pytest.ini
│   │   ├── .env.example
│   │   ├── main.py                       # FastAPI app entry point
│   │   │
│   │   ├── alembic/                      # Database migrations
│   │   │   ├── env.py
│   │   │   ├── script.py.mako
│   │   │   └── versions/
│   │   │       ├── 001_initial_schema.py
│   │   │       ├── 002_documents_table.py
│   │   │       ├── 003_chunks_table.py
│   │   │       ├── 004_digital_twins.py
│   │   │       ├── 005_conversations.py
│   │   │       ├── 006_annotations.py
│   │   │       ├── 007_agent_results.py
│   │   │       ├── 008_calendar_entries.py
│   │   │       ├── 009_compliance_rules.py
│   │   │       ├── 010_comparisons.py
│   │   │       ├── 011_exports.py
│   │   │       ├── 012_notifications.py
│   │   │       └── 013_audit_log.py
│   │   │
│   │   │
│   │   │ ── CORE ─────────────────────────────────────────
│   │   │    Foundation: config, security, logging, exceptions
│   │   │
│   │   ├── app/
│   │   │   ├── __init__.py
│   │   │   │
│   │   │   ├── core/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── config.py             # Settings from env vars (Pydantic BaseSettings)
│   │   │   │   ├── security.py           # JWT validation, Supabase auth verification
│   │   │   │   ├── exceptions.py         # Custom exception classes + handlers
│   │   │   │   ├── logging.py            # Structured logging setup
│   │   │   │   ├── constants.py          # App-wide constants (chunk sizes, model names)
│   │   │   │   ├── rate_limiter.py       # Redis-based rate limiting
│   │   │   │   └── permissions.py        # RBAC: roles, permission checks
│   │   │   │
│   │   │   │
│   │   │   │ ── DATABASE ────────────────────────────────
│   │   │   │    PostgreSQL (Supabase), connection pooling, models
│   │   │   │
│   │   │   ├── db/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── session.py            # SQLAlchemy async session factory
│   │   │   │   ├── base.py              # Declarative base for ORM models
│   │   │   │   ├── deps.py              # Dependency injection (get_db session)
│   │   │   │   │
│   │   │   │   ├── models/               # SQLAlchemy ORM models
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── user.py           # Users table
│   │   │   │   │   ├── workspace.py      # Workspaces + workspace_members
│   │   │   │   │   ├── document.py       # Documents table (metadata, status)
│   │   │   │   │   ├── digital_twin.py   # Digital twin data (JSONB)
│   │   │   │   │   ├── page.py           # Pages table (per-page metadata)
│   │   │   │   │   ├── chunk.py          # Chunks table (text, metadata JSONB)
│   │   │   │   │   ├── extracted_table.py # Extracted tables (structured + markdown)
│   │   │   │   │   ├── extracted_figure.py # Extracted figures
│   │   │   │   │   ├── conversation.py   # Conversations table
│   │   │   │   │   ├── message.py        # Messages table (user + assistant)
│   │   │   │   │   ├── annotation.py     # User annotations/comments
│   │   │   │   │   ├── risk_analysis.py  # Risk analysis results
│   │   │   │   │   ├── compliance_rule.py # Custom compliance rules
│   │   │   │   │   ├── compliance_result.py # Compliance evaluation results
│   │   │   │   │   ├── agent_run.py      # Agent execution records
│   │   │   │   │   ├── calendar_entry.py # Deadline calendar entries
│   │   │   │   │   ├── comparison.py     # Document version comparisons
│   │   │   │   │   ├── export.py         # Export job records
│   │   │   │   │   ├── notification.py   # Notification records
│   │   │   │   │   ├── processing_job.py # Document processing job tracking
│   │   │   │   │   └── audit_log.py      # Immutable audit log
│   │   │   │   │
│   │   │   │   ├── repositories/          # Data access layer (queries)
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── base.py           # Generic CRUD base repository
│   │   │   │   │   ├── document_repo.py
│   │   │   │   │   ├── chunk_repo.py
│   │   │   │   │   ├── conversation_repo.py
│   │   │   │   │   ├── annotation_repo.py
│   │   │   │   │   ├── agent_run_repo.py
│   │   │   │   │   ├── compliance_repo.py
│   │   │   │   │   ├── calendar_repo.py
│   │   │   │   │   ├── comparison_repo.py
│   │   │   │   │   ├── workspace_repo.py
│   │   │   │   │   ├── user_repo.py
│   │   │   │   │   └── audit_log_repo.py
│   │   │   │   │
│   │   │   │   └── rls_policies/         # Row Level Security SQL files
│   │   │   │       ├── documents.sql
│   │   │   │       ├── workspaces.sql
│   │   │   │       ├── chunks.sql
│   │   │   │       └── audit_log.sql
│   │   │   │
│   │   │   │
│   │   │   │ ── SCHEMAS (Pydantic) ──────────────────────
│   │   │   │    Request/Response models, validation
│   │   │   │
│   │   │   ├── schemas/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── common.py             # Pagination, error responses, base schemas
│   │   │   │   ├── auth.py               # Login, register, token schemas
│   │   │   │   ├── user.py               # User CRUD schemas
│   │   │   │   ├── workspace.py          # Workspace CRUD + member schemas
│   │   │   │   ├── document.py           # Upload, status, metadata schemas
│   │   │   │   ├── chunk.py              # Chunk detail, list schemas
│   │   │   │   ├── digital_twin.py       # Twin structure, page, text block schemas
│   │   │   │   ├── query.py              # Query request, decomposed query schemas
│   │   │   │   ├── conversation.py       # Conversation + message schemas
│   │   │   │   ├── annotation.py         # Annotation/comment schemas
│   │   │   │   ├── citation.py           # Citation mapping schemas
│   │   │   │   ├── entity.py             # NER entity schemas
│   │   │   │   ├── obligation.py         # Obligation extraction schemas
│   │   │   │   ├── risk.py               # Risk analysis result schemas
│   │   │   │   ├── compliance.py         # Compliance rule + result schemas
│   │   │   │   ├── agent.py              # Agent run request/response schemas
│   │   │   │   ├── calendar.py           # Calendar entry schemas
│   │   │   │   ├── comparison.py         # Version comparison schemas
│   │   │   │   ├── timeline.py           # Deal timeline schemas
│   │   │   │   ├── table.py              # Table extraction schemas
│   │   │   │   ├── highlight.py          # Smart highlight schemas
│   │   │   │   ├── export.py             # Export request/response schemas
│   │   │   │   ├── notification.py       # Notification schemas
│   │   │   │   ├── dashboard.py          # Dashboard aggregation schemas
│   │   │   │   └── webhook.py            # Webhook/integration schemas
│   │   │   │
│   │   │   │
│   │   │   │ ── API ROUTES ──────────────────────────────
│   │   │   │    All REST endpoints, versioned
│   │   │   │
│   │   │   ├── api/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── middleware.py          # CORS, auth, request logging, error handling
│   │   │   │   │
│   │   │   │   └── v1/
│   │   │   │       ├── __init__.py
│   │   │   │       ├── deps.py           # Shared dependencies (get_current_user, etc.)
│   │   │   │       ├── router.py         # Main v1 router aggregating all sub-routers
│   │   │   │       │
│   │   │   │       └── routes/
│   │   │   │           ├── __init__.py
│   │   │   │           ├── health.py     # GET /health, /health/ready, /health/detailed
│   │   │   │           ├── auth.py       # POST /auth/login, /auth/register, /auth/refresh
│   │   │   │           ├── users.py      # GET/PUT /users/me, /users/{id}
│   │   │   │           ├── workspaces.py # CRUD /workspaces, /workspaces/{id}/members
│   │   │   │           ├── documents.py  # POST /documents/upload, /documents/bulk-upload
│   │   │   │           │                 # GET /documents/{id}, /documents/{id}/status
│   │   │   │           │                 # DELETE /documents/{id}
│   │   │   │           │                 # POST /documents/{id}/reprocess
│   │   │   │           ├── chunks.py     # GET /documents/{id}/chunks, /chunks/{id}
│   │   │   │           ├── queries.py    # POST /documents/{id}/query (single-doc)
│   │   │   │           │                 # POST /workspaces/{id}/query (multi-doc)
│   │   │   │           ├── conversations.py  # CRUD /conversations, /conversations/{id}/messages
│   │   │   │           ├── annotations.py    # CRUD /documents/{id}/annotations
│   │   │   │           ├── highlights.py     # GET /documents/{id}/highlights (entities)
│   │   │   │           ├── agents.py         # POST /agents/run, GET /agents/runs/{id}
│   │   │   │           │                     # POST /agents/runs/{id}/approve (HITL)
│   │   │   │           ├── risks.py          # GET /documents/{id}/risks
│   │   │   │           ├── compliance.py     # CRUD /workspaces/{id}/rules
│   │   │   │           │                     # GET /documents/{id}/compliance
│   │   │   │           ├── calendar.py       # GET /workspaces/{id}/calendar
│   │   │   │           │                     # GET /documents/{id}/deadlines
│   │   │   │           ├── timeline.py       # GET /documents/{id}/timeline
│   │   │   │           ├── comparisons.py    # POST /documents/compare
│   │   │   │           │                     # GET /comparisons/{id}
│   │   │   │           │                     # GET /comparisons/{id}/download
│   │   │   │           ├── tables.py         # GET /documents/{id}/tables
│   │   │   │           │                     # GET /tables/{id}/chart-data
│   │   │   │           ├── fix_it_box.py     # POST /documents/{id}/fix-it (OCR region)
│   │   │   │           ├── exports.py        # POST /documents/{id}/export
│   │   │   │           │                     # GET /exports/{id}/download
│   │   │   │           ├── dashboard.py      # GET /workspaces/{id}/dashboard
│   │   │   │           │                     # GET /workspaces/{id}/risk-map
│   │   │   │           │                     # GET /workspaces/{id}/stats
│   │   │   │           ├── notifications.py  # GET /notifications, PUT /notifications/{id}/read
│   │   │   │           ├── integrations.py   # POST /integrations/slack/command
│   │   │   │           │                     # POST /integrations/slack/events
│   │   │   │           ├── search.py         # POST /workspaces/{id}/search (global search)
│   │   │   │           └── admin.py          # Admin-only routes (user mgmt, system stats)
│   │   │   │
│   │   │   │
│   │   │   │ ── SERVICES (Business Logic) ────────────────
│   │   │   │    Core business logic, orchestration
│   │   │   │
│   │   │   ├── services/
│   │   │   │   ├── __init__.py
│   │   │   │   │
│   │   │   │   │ ── Document Lifecycle ──
│   │   │   │   ├── document_service.py       # Upload, delete, reprocess orchestration
│   │   │   │   ├── processing_service.py     # Processing pipeline orchestration
│   │   │   │   ├── status_service.py         # Status tracking, WebSocket events
│   │   │   │   │
│   │   │   │   │ ── RAG Pipeline ──
│   │   │   │   ├── query_service.py          # Main query orchestration (Layers 6-10)
│   │   │   │   ├── conversation_service.py   # Conversation management, context
│   │   │   │   │
│   │   │   │   │ ── Agent Orchestration ──
│   │   │   │   ├── agent_service.py          # Agent dispatch, status, results
│   │   │   │   ├── auto_analysis_service.py  # Auto-trigger agents on upload
│   │   │   │   │
│   │   │   │   │ ── Feature Services ──
│   │   │   │   ├── comparison_service.py     # Version comparison orchestration
│   │   │   │   ├── export_service.py         # Export generation (PDF, DOCX, Excel)
│   │   │   │   ├── calendar_service.py       # Calendar/deadline management
│   │   │   │   ├── dashboard_service.py      # Dashboard aggregation logic
│   │   │   │   ├── highlight_service.py      # Smart highlights aggregation
│   │   │   │   ├── annotation_service.py     # Annotations/comments + @AI routing
│   │   │   │   ├── notification_service.py   # Notification dispatch (in-app, email, Slack)
│   │   │   │   ├── search_service.py         # Global search across workspace
│   │   │   │   │
│   │   │   │   │ ── Workspace & Auth ──
│   │   │   │   ├── workspace_service.py      # Workspace CRUD, member management
│   │   │   │   ├── user_service.py           # User profile, preferences
│   │   │   │   └── audit_service.py          # Audit log writes
│   │   │   │
│   │   │   │
│   │   │   │ ── INGESTION (Layer 2) ──────────────────────
│   │   │   │    Document parsing, classification, digital twin
│   │   │   │
│   │   │   ├── ingestion/
│   │   │   │   ├── __init__.py
│   │   │   │   │
│   │   │   │   ├── classifier/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── file_type_detector.py     # Magic byte detection
│   │   │   │   │   ├── pdf_quality_assessor.py   # Text layer, DPI, rotation checks
│   │   │   │   │   ├── docx_analyzer.py          # DOCX structure analysis
│   │   │   │   │   ├── image_analyzer.py         # Image quality, orientation
│   │   │   │   │   └── routing_engine.py         # Route to correct parser
│   │   │   │   │
│   │   │   │   ├── parsers/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── base_parser.py            # Abstract base parser interface
│   │   │   │   │   ├── llamaparse_parser.py      # LlamaParse API integration
│   │   │   │   │   ├── pymupdf_parser.py         # PyMuPDF direct text extraction
│   │   │   │   │   ├── ocr_parser.py             # Tesseract + PaddleOCR ensemble
│   │   │   │   │   ├── docx_parser.py            # python-docx parser
│   │   │   │   │   ├── image_parser.py           # Image OCR parser
│   │   │   │   │   └── parser_factory.py         # Factory: returns correct parser
│   │   │   │   │
│   │   │   │   ├── table_extraction/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── table_detector.py         # Detect table regions
│   │   │   │   │   ├── table_structure_parser.py # Parse rows, cols, cells, headers
│   │   │   │   │   ├── table_postprocessor.py    # Clean, merge cells, fix encoding
│   │   │   │   │   ├── table_to_markdown.py      # Convert to markdown text
│   │   │   │   │   ├── table_to_json.py          # Convert to structured JSON
│   │   │   │   │   └── table_image_cropper.py    # Crop table images from pages
│   │   │   │   │
│   │   │   │   ├── figure_extraction/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── figure_detector.py        # Detect figure/image regions
│   │   │   │   │   ├── figure_cropper.py         # Crop figures from pages
│   │   │   │   │   └── figure_captioner.py       # Optional: GPT-4V captioning
│   │   │   │   │
│   │   │   │   ├── page_renderer/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── page_image_renderer.py    # Render pages as PNG (150 DPI)
│   │   │   │   │   ├── thumbnail_renderer.py     # Render thumbnails (50 DPI)
│   │   │   │   │   └── image_preprocessor.py     # Deskew, denoise, binarize (OpenCV)
│   │   │   │   │
│   │   │   │   ├── digital_twin/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── twin_assembler.py         # Merge all parsing into unified twin
│   │   │   │   │   ├── reading_order.py          # Determine text block reading order
│   │   │   │   │   ├── document_type_detector.py # Classify doc type (NDA, MSA, etc.)
│   │   │   │   │   └── metadata_extractor.py     # Title, date, parties, governing law
│   │   │   │   │
│   │   │   │   └── storage/
│   │   │   │       ├── __init__.py
│   │   │   │       └── supabase_storage.py       # Upload/download to Supabase Storage
│   │   │   │
│   │   │   │
│   │   │   │ ── CHUNKING (Layer 3) ───────────────────────
│   │   │   │    Structure detection, definitions, chunking engine
│   │   │   │
│   │   │   ├── chunking/
│   │   │   │   ├── __init__.py
│   │   │   │   │
│   │   │   │   ├── structure_detection/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── legal_structure_detector.py  # Multi-signal heading detection
│   │   │   │   │   ├── regex_patterns.py            # All section detection patterns
│   │   │   │   │   ├── font_analyzer.py             # Font-based heading detection
│   │   │   │   │   ├── indentation_analyzer.py      # Indentation-based level detection
│   │   │   │   │   ├── spacing_analyzer.py          # Vertical spacing analysis
│   │   │   │   │   ├── voting_engine.py             # Multi-signal voting mechanism
│   │   │   │   │   └── section_tree_builder.py      # Build hierarchical section tree
│   │   │   │   │
│   │   │   │   ├── extractors/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── definitions_extractor.py     # Parse defined terms from doc
│   │   │   │   │   ├── cross_reference_detector.py  # Detect "pursuant to Section X"
│   │   │   │   │   └── cross_reference_resolver.py  # Resolve refs to actual chunk IDs
│   │   │   │   │
│   │   │   │   ├── engine/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── chunking_engine.py           # Main chunking pipeline
│   │   │   │   │   ├── clause_chunker.py            # Clause-level chunk creation
│   │   │   │   │   ├── definition_chunker.py        # Definition chunk creation
│   │   │   │   │   ├── table_chunker.py             # Dual table chunk creation
│   │   │   │   │   ├── parent_chunker.py            # Article-level parent chunks
│   │   │   │   │   ├── special_chunker.py           # Preamble, recitals, signature
│   │   │   │   │   ├── chunk_validator.py           # Validate chunks (size, coverage)
│   │   │   │   │   └── chunk_merger.py              # Merge tiny chunks with neighbors
│   │   │   │   │
│   │   │   │   └── utils/
│   │   │   │       ├── __init__.py
│   │   │   │       └── token_counter.py             # tiktoken-based token counting
│   │   │   │
│   │   │   │
│   │   │   │ ── ENRICHMENT (Layer 4) ─────────────────────
│   │   │   │    NER, PII, contextual prepend, obligations, etc.
│   │   │   │
│   │   │   ├── enrichment/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── pipeline.py                  # Enrichment pipeline orchestrator
│   │   │   │   │
│   │   │   │   ├── contextual_prepend/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── document_summarizer.py   # Generate document summary (LLM)
│   │   │   │   │   ├── chunk_contextualizer.py  # Generate per-chunk context (LLM)
│   │   │   │   │   └── template_fallback.py     # Template-based fallback if LLM fails
│   │   │   │   │
│   │   │   │   ├── entity_extraction/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── ner_service.py           # spaCy NER pipeline
│   │   │   │   │   ├── regex_extractors.py      # Money, dates, percentages, durations
│   │   │   │   │   ├── section_ref_extractor.py # Section/Article/Exhibit references
│   │   │   │   │   ├── jurisdiction_extractor.py # State, country, governing law
│   │   │   │   │   └── entity_merger.py         # Deduplicate spaCy + regex results
│   │   │   │   │
│   │   │   │   ├── pii_detection/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── presidio_service.py      # Microsoft Presidio analyzer
│   │   │   │   │   ├── custom_recognizers.py    # Legal-specific PII patterns
│   │   │   │   │   └── redactor.py              # Create redacted text versions
│   │   │   │   │
│   │   │   │   ├── defined_terms/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── term_detector.py         # Scan chunks for defined terms
│   │   │   │   │   └── definition_linker.py     # Link chunks to definition chunks
│   │   │   │   │
│   │   │   │   ├── obligations/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── obligation_extractor.py  # LLM-based obligation extraction
│   │   │   │   │   ├── obligation_classifier.py # Classify obligation types
│   │   │   │   │   └── deadline_parser.py       # Parse deadline strings to dates
│   │   │   │   │
│   │   │   │   ├── party_resolution/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── preamble_analyzer.py     # Extract parties from preamble
│   │   │   │   │   ├── alias_resolver.py        # Map aliases to canonical names
│   │   │   │   │   └── party_tagger.py          # Tag chunks with party mentions
│   │   │   │   │
│   │   │   │   └── clause_classification/
│   │   │   │       ├── __init__.py
│   │   │   │       ├── clause_classifier.py     # LLM-based clause type classification
│   │   │   │       └── risk_indicator_tagger.py # Tag risk indicators per chunk
│   │   │   │
│   │   │   │
│   │   │   │ ── EMBEDDING & INDEXING (Layer 4-5) ─────────
│   │   │   │    Vector embeddings, search indexes
│   │   │   │
│   │   │   ├── embedding/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── dense_embedder.py        # Voyage AI voyage-law-2 embeddings
│   │   │   │   ├── sparse_embedder.py       # SPLADE v3 sparse embeddings
│   │   │   │   ├── embedding_cache.py       # Redis-based embedding cache
│   │   │   │   └── batch_processor.py       # Batch embedding pipeline
│   │   │   │
│   │   │   ├── indexing/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── qdrant_indexer.py        # Qdrant dense + sparse upsert
│   │   │   │   ├── elasticsearch_indexer.py # Elasticsearch bulk indexing
│   │   │   │   ├── neo4j_indexer.py         # Neo4j graph population
│   │   │   │   └── index_orchestrator.py    # Coordinate all three indexes
│   │   │   │
│   │   │   │
│   │   │   │ ── RAG PIPELINE (Layer 5) ───────────────────
│   │   │   │    Query understanding → Retrieval → Reranking
│   │   │   │    → Context Assembly → Generation → Validation
│   │   │   │
│   │   │   ├── rag/
│   │   │   │   ├── __init__.py
│   │   │   │   │
│   │   │   │   ├── query_understanding/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── intent_classifier.py     # Classify query intent (LLM)
│   │   │   │   │   ├── query_decomposer.py      # Break complex queries into sub-queries
│   │   │   │   │   ├── hyde_generator.py         # Hypothetical Document Embedding
│   │   │   │   │   ├── filter_constructor.py     # Build metadata filters from query
│   │   │   │   │   ├── query_rewriter.py         # Rewrite follow-up queries with context
│   │   │   │   │   └── query_router.py           # Route to appropriate retrieval strategy
│   │   │   │   │
│   │   │   │   ├── retrieval/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── dense_retriever.py        # Qdrant dense vector search
│   │   │   │   │   ├── sparse_retriever.py       # Qdrant sparse (SPLADE) search
│   │   │   │   │   ├── keyword_retriever.py      # Elasticsearch BM25 search
│   │   │   │   │   ├── graph_retriever.py        # Neo4j graph traversal retrieval
│   │   │   │   │   ├── hybrid_retriever.py       # Orchestrate all 4 retrievers (parallel)
│   │   │   │   │   └── rrf_fusion.py             # Reciprocal Rank Fusion
│   │   │   │   │
│   │   │   │   ├── reranking/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── jina_reranker.py          # Jina Reranker v2 API
│   │   │   │   │   ├── splade_reranker.py        # SPLADE v3 as first-stage reranker
│   │   │   │   │   └── reranking_pipeline.py     # Two-stage reranking orchestration
│   │   │   │   │
│   │   │   │   ├── context_assembly/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── definition_injector.py    # Fetch and inject definition chunks
│   │   │   │   │   ├── reference_resolver.py     # Fetch cross-referenced chunks
│   │   │   │   │   ├── parent_expander.py        # Fetch parent chunks for context
│   │   │   │   │   ├── context_packer.py         # Priority-based context window packing
│   │   │   │   │   ├── citation_mapper.py        # Build [Source X] → chunk metadata map
│   │   │   │   │   └── context_orderer.py        # Order chunks in document order
│   │   │   │   │
│   │   │   │   ├── generation/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── prompt_builder.py         # Assemble system + context + query prompt
│   │   │   │   │   ├── model_router.py           # Route to appropriate LLM by intent
│   │   │   │   │   ├── llm_client.py             # Unified LLM client (OpenAI, Anthropic)
│   │   │   │   │   ├── stream_handler.py         # SSE streaming response handler
│   │   │   │   │   └── citation_parser.py        # Parse [Source X] from response text
│   │   │   │   │
│   │   │   │   ├── validation/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── quote_verifier.py         # Verify cited claims match sources
│   │   │   │   │   ├── numerical_checker.py      # Cross-check numbers in response vs source
│   │   │   │   │   ├── uncited_claim_detector.py # Find factual claims without citations
│   │   │   │   │   ├── confidence_scorer.py      # Compute overall confidence score
│   │   │   │   │   ├── contradiction_detector.py # Multi-doc contradiction detection
│   │   │   │   │   └── validation_pipeline.py    # Orchestrate all validation checks
│   │   │   │   │
│   │   │   │   ├── prompts/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── system_prompts.py         # System prompt templates
│   │   │   │   │   ├── decomposition_prompts.py  # Query decomposition templates
│   │   │   │   │   ├── hyde_prompts.py           # HyDE generation templates
│   │   │   │   │   ├── classification_prompts.py # Intent classification templates
│   │   │   │   │   ├── validation_prompts.py     # Validation check templates
│   │   │   │   │   └── rewrite_prompts.py        # Follow-up query rewrite templates
│   │   │   │   │
│   │   │   │   └── pipeline.py                   # Main RAG pipeline orchestrator
│   │   │   │
│   │   │   │
│   │   │   │ ── AGENTS (Layer 7) ─────────────────────────
│   │   │   │    LangGraph agents, tools, workflows
│   │   │   │
│   │   │   ├── agents/
│   │   │   │   ├── __init__.py
│   │   │   │   │
│   │   │   │   ├── base/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── base_agent.py             # Abstract base agent (state, tools)
│   │   │   │   │   ├── agent_state.py            # Shared state schema for all agents
│   │   │   │   │   ├── agent_registry.py         # Registry of all available agents
│   │   │   │   │   └── human_in_loop.py          # HITL breakpoint mechanism
│   │   │   │   │
│   │   │   │   ├── tools/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── retrieval_tools.py        # semantic_search, keyword_search, etc.
│   │   │   │   │   ├── chunk_tools.py            # get_chunk_by_section, get_all_by_type
│   │   │   │   │   ├── graph_tools.py            # get_cross_references, get_referenced_by
│   │   │   │   │   ├── definition_tools.py       # get_definitions_for_terms
│   │   │   │   │   ├── computation_tools.py      # calculate_date, extract_numbers
│   │   │   │   │   ├── comparison_tools.py       # compare_texts (diff)
│   │   │   │   │   ├── code_executor.py          # Sandboxed Python execution (tables)
│   │   │   │   │   ├── document_tools.py         # get_page_image, crop_region
│   │   │   │   │   ├── export_tools.py           # export_to_format
│   │   │   │   │   ├── notification_tools.py     # send_notification
│   │   │   │   │   └── audit_tools.py            # log_audit_event
│   │   │   │   │
│   │   │   │   ├── risk_analysis/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── risk_agent.py             # LangGraph state machine
│   │   │   │   │   ├── obligation_retriever.py   # Node 1: retrieve obligations
│   │   │   │   │   ├── category_analyzer.py      # Node 2: analyze per category
│   │   │   │   │   ├── protection_checker.py     # Node 3: check standard protections
│   │   │   │   │   ├── severity_scorer.py        # Node 4: severity scoring
│   │   │   │   │   ├── summary_generator.py      # Node 5: executive summary
│   │   │   │   │   └── prompts.py                # Risk-specific prompt templates
│   │   │   │   │
│   │   │   │   ├── vagueness_scanner/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── vagueness_agent.py        # LangGraph state machine
│   │   │   │   │   ├── regex_scanner.py          # Node 1: regex pattern matching
│   │   │   │   │   ├── context_scorer.py         # Node 2: context-based severity
│   │   │   │   │   ├── vague_patterns.py         # Pattern library + risk explanations
│   │   │   │   │   └── prompts.py
│   │   │   │   │
│   │   │   │   ├── deadline_extraction/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── deadline_agent.py         # LangGraph state machine
│   │   │   │   │   ├── date_collector.py         # Node 1: collect date chunks
│   │   │   │   │   ├── date_classifier.py        # Node 2: classify date types (A/B/C/D)
│   │   │   │   │   ├── date_calculator.py        # Node 3: calculate dates
│   │   │   │   │   ├── timeline_builder.py       # Node 4: build chronological timeline
│   │   │   │   │   ├── calendar_generator.py     # Node 5: generate calendar entries
│   │   │   │   │   └── prompts.py
│   │   │   │   │
│   │   │   │   ├── missing_attachment/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── attachment_agent.py       # LangGraph state machine
│   │   │   │   │   ├── reference_scanner.py      # Node 1: regex scan for exhibits
│   │   │   │   │   ├── existence_checker.py      # Node 2: check if attachment exists
│   │   │   │   │   └── report_generator.py       # Node 3: compile report
│   │   │   │   │
│   │   │   │   ├── compliance_checker/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── compliance_agent.py       # LangGraph state machine
│   │   │   │   │   ├── rule_loader.py            # Node 1: load workspace rules
│   │   │   │   │   ├── rule_evaluator.py         # Node 2: evaluate each rule
│   │   │   │   │   ├── checklist_compiler.py     # Node 3: compile checklist
│   │   │   │   │   └── prompts.py
│   │   │   │   │
│   │   │   │   ├── loophole_finder/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── loophole_agent.py         # LangGraph state machine (most complex)
│   │   │   │   │   ├── candidate_generator.py    # Node 1: generate candidate issues
│   │   │   │   │   ├── grounding_checker.py      # Node 2: verify quotes exist
│   │   │   │   │   ├── plausibility_checker.py   # Node 3: second opinion validation
│   │   │   │   │   ├── cross_clause_checker.py   # Node 4: find mitigating clauses
│   │   │   │   │   ├── severity_scorer.py        # Node 5: final severity
│   │   │   │   │   ├── report_formatter.py       # Node 6: format report
│   │   │   │   │   └── prompts.py
│   │   │   │   │
│   │   │   │   ├── cross_document/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── comparison_agent.py       # LangGraph state machine
│   │   │   │   │   ├── category_identifier.py    # Node 1: identify shared categories
│   │   │   │   │   ├── clause_retriever.py       # Node 2: retrieve per category
│   │   │   │   │   ├── pair_comparator.py        # Node 3: compare pairs
│   │   │   │   │   ├── matrix_generator.py       # Node 4: generate comparison matrix
│   │   │   │   │   ├── report_generator.py       # Node 5: generate report
│   │   │   │   │   └── prompts.py
│   │   │   │   │
│   │   │   │   ├── new_law_scanner/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── law_scanner_agent.py      # LangGraph state machine
│   │   │   │   │   ├── regulation_parser.py      # Node 1: parse regulation text
│   │   │   │   │   ├── workspace_scanner.py      # Node 2: scan workspace docs
│   │   │   │   │   ├── impact_assessor.py        # Node 3: assess impact
│   │   │   │   │   ├── impact_reporter.py        # Node 4: generate impact report
│   │   │   │   │   └── prompts.py
│   │   │   │   │
│   │   │   │   ├── table_reasoning/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── table_agent.py            # Table query detection + reasoning
│   │   │   │   │   ├── table_lookup.py           # Simple table lookups
│   │   │   │   │   └── table_calculator.py       # Code interpreter for calculations
│   │   │   │   │
│   │   │   │   └── entity_resolution/
│   │   │   │       ├── __init__.py
│   │   │   │       └── entity_agent.py           # Entity/party resolution agent
│   │   │   │
│   │   │   │
│   │   │   │ ── ADVANCED FEATURES (Layer 8) ──────────────
│   │   │   │    Version compare, timeline, charts, etc.
│   │   │   │
│   │   │   ├── features/
│   │   │   │   ├── __init__.py
│   │   │   │   │
│   │   │   │   ├── version_compare/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── clause_aligner.py         # Align clauses across versions
│   │   │   │   │   ├── text_differ.py            # Word-level text diff
│   │   │   │   │   ├── change_classifier.py      # Classify change significance (LLM)
│   │   │   │   │   ├── sneaky_edit_detector.py   # Detect small but impactful changes
│   │   │   │   │   └── comparison_report.py      # Generate comparison report
│   │   │   │   │
│   │   │   │   ├── track_changes/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── docx_track_changes.py     # Generate DOCX with track changes
│   │   │   │   │
│   │   │   │   ├── deal_timeline/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── timeline_generator.py     # Generate timeline data from deadlines
│   │   │   │   │
│   │   │   │   ├── table_visualization/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── chart_type_selector.py    # Determine best chart type
│   │   │   │   │   ├── chart_data_generator.py   # Generate Recharts-compatible data
│   │   │   │   │   └── anomaly_detector.py       # Detect data anomalies
│   │   │   │   │
│   │   │   │   ├── auto_redact/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── pii_redactor.py           # Auto-redact PII from exports
│   │   │   │   │
│   │   │   │   └── export/
│   │   │   │       ├── __init__.py
│   │   │   │       ├── pdf_exporter.py           # Generate analysis PDF report
│   │   │   │       ├── docx_exporter.py          # Generate DOCX report
│   │   │   │       ├── excel_exporter.py         # Generate Excel (obligations, risks)
│   │   │   │       └── export_templates/
│   │   │   │           ├── risk_report.html      # HTML template for risk PDF
│   │   │   │           ├── compliance_report.html
│   │   │   │           ├── comparison_report.html
│   │   │   │           └── executive_summary.html
│   │   │   │
│   │   │   │
│   │   │   │ ── INTEGRATIONS ─────────────────────────────
│   │   │   │    External service clients
│   │   │   │
│   │   │   ├── integrations/
│   │   │   │   ├── __init__.py
│   │   │   │   │
│   │   │   │   ├── llm/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── openai_client.py          # OpenAI API (GPT-4o, GPT-4o-mini)
│   │   │   │   │   ├── anthropic_client.py       # Anthropic API (Claude 3.5 Haiku/Sonnet)
│   │   │   │   │   ├── llm_factory.py            # Factory: get LLM client by model name
│   │   │   │   │   └── llm_cache.py              # Redis/Helicone LLM response cache
│   │   │   │   │
│   │   │   │   ├── embedding/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── voyage_client.py          # Voyage AI API (voyage-law-2)
│   │   │   │   │   └── openai_embedding_client.py # OpenAI embeddings (fallback)
│   │   │   │   │
│   │   │   │   ├── reranking/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── jina_client.py            # Jina Reranker API
│   │   │   │   │
│   │   │   │   ├── parsing/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── llamaparse_client.py      # LlamaParse API client
│   │   │   │   │
│   │   │   │   ├── vector_store/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── qdrant_client.py          # Qdrant connection + operations
│   │   │   │   │
│   │   │   │   ├── search/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── elasticsearch_client.py   # Elasticsearch connection + operations
│   │   │   │   │
│   │   │   │   ├── graph/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── neo4j_client.py           # Neo4j connection + Cypher queries
│   │   │   │   │
│   │   │   │   ├── storage/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── supabase_client.py        # Supabase client (auth, storage, DB)
│   │   │   │   │
│   │   │   │   ├── notifications/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── slack_client.py           # Slack API (commands, messages)
│   │   │   │   │   └── email_client.py           # Email sending (SES or similar)
│   │   │   │   │
│   │   │   │   └── observability/
│   │   │   │       ├── __init__.py
│   │   │   │       ├── langfuse_client.py        # Langfuse tracing integration
│   │   │   │       ├── sentry_client.py          # Sentry error tracking
│   │   │   │       └── prometheus_metrics.py     # Custom Prometheus metrics
│   │   │   │
│   │   │   │
│   │   │   │ ── CELERY TASKS ─────────────────────────────
│   │   │   │    Async task definitions for workers
│   │   │   │
│   │   │   ├── tasks/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── celery_app.py                # Celery application configuration
│   │   │   │   │
│   │   │   │   ├── ingestion/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── classify_document.py     # Task: classify uploaded document
│   │   │   │   │   ├── parse_document.py        # Task: parse with LlamaParse/fallback
│   │   │   │   │   ├── extract_tables.py        # Task: extract tables
│   │   │   │   │   ├── render_pages.py          # Task: render page images + thumbnails
│   │   │   │   │   └── build_digital_twin.py    # Task: assemble digital twin
│   │   │   │   │
│   │   │   │   ├── chunking/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── chunk_document.py        # Task: run chunking engine
│   │   │   │   │
│   │   │   │   ├── enrichment/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── enrich_chunks.py         # Task: run enrichment pipeline
│   │   │   │   │   ├── generate_context.py      # Task: contextual prepend (batched)
│   │   │   │   │   ├── extract_entities.py      # Task: NER + regex extraction
│   │   │   │   │   ├── detect_pii.py            # Task: PII detection
│   │   │   │   │   ├── extract_obligations.py   # Task: obligation extraction (batched LLM)
│   │   │   │   │   ├── resolve_parties.py       # Task: party resolution
│   │   │   │   │   └── classify_clauses.py      # Task: clause classification (batched)
│   │   │   │   │
│   │   │   │   ├── embedding/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── embed_dense.py           # Task: voyage-law-2 embeddings
│   │   │   │   │   └── embed_sparse.py          # Task: SPLADE v3 embeddings
│   │   │   │   │
│   │   │   │   ├── indexing/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── index_qdrant.py          # Task: upsert to Qdrant
│   │   │   │   │   ├── index_elasticsearch.py   # Task: index in Elasticsearch
│   │   │   │   │   └── index_neo4j.py           # Task: populate Neo4j graph
│   │   │   │   │
│   │   │   │   ├── agents/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── run_risk_analysis.py     # Task: trigger risk agent
│   │   │   │   │   ├── run_vagueness_scan.py    # Task: trigger vagueness agent
│   │   │   │   │   ├── run_deadline_extraction.py # Task: trigger deadline agent
│   │   │   │   │   ├── run_missing_attachment.py  # Task: trigger attachment check
│   │   │   │   │   ├── run_compliance_check.py    # Task: trigger compliance agent
│   │   │   │   │   ├── run_loophole_finder.py     # Task: trigger loophole agent
│   │   │   │   │   ├── run_cross_doc_comparison.py # Task: trigger comparison agent
│   │   │   │   │   ├── run_law_scanner.py          # Task: trigger law impact agent
│   │   │   │   │   └── run_auto_analysis.py        # Task: trigger all auto-agents
│   │   │   │   │
│   │   │   │   ├── features/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── generate_comparison.py   # Task: version comparison
│   │   │   │   │   ├── generate_export.py       # Task: export generation
│   │   │   │   │   └── generate_track_changes.py # Task: DOCX track changes
│   │   │   │   │
│   │   │   │   ├── notifications/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── send_slack.py            # Task: send Slack message
│   │   │   │   │   ├── send_email.py            # Task: send email
│   │   │   │   │   └── send_in_app.py           # Task: create in-app notification
│   │   │   │   │
│   │   │   │   ├── scheduled/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   ├── calendar_alerts.py       # Scheduled: check upcoming deadlines
│   │   │   │   │   ├── stale_cleanup.py         # Scheduled: clean stale processing jobs
│   │   │   │   │   └── health_ping.py           # Scheduled: worker health ping
│   │   │   │   │
│   │   │   │   └── pipelines/
│   │   │   │       ├── __init__.py
│   │   │   │       └── document_pipeline.py     # Master task chain (classify → parse →
│   │   │   │                                    #   twin → chunk → enrich → embed →
│   │   │   │                                    #   index → analyze)
│   │   │   │
│   │   │   │
│   │   │   │ ── WEBSOCKETS ───────────────────────────────
│   │   │   │    Real-time communication
│   │   │   │
│   │   │   ├── websockets/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── connection_manager.py    # WebSocket connection management
│   │   │   │   ├── document_events.py       # Document status change events
│   │   │   │   ├── chat_events.py           # Chat streaming events
│   │   │   │   ├── annotation_events.py     # Real-time annotation/comment events
│   │   │   │   ├── agent_events.py          # Agent run status events
│   │   │   │   └── notification_events.py   # In-app notification events
│   │   │   │
│   │   │   │
│   │   │   │ ── UTILS ────────────────────────────────────
│   │   │   │    Shared utilities across the backend
│   │   │   │
│   │   │   └── utils/
│   │   │       ├── __init__.py
│   │   │       ├── token_counter.py         # tiktoken-based token counting
│   │   │       ├── text_utils.py            # Text cleaning, normalization
│   │   │       ├── date_utils.py            # Date parsing, business day calculation
│   │   │       ├── hash_utils.py            # Content hashing for caching
│   │   │       ├── diff_utils.py            # Text diff computation (difflib)
│   │   │       ├── bbox_utils.py            # Bounding box coordinate conversion
│   │   │       ├── file_utils.py            # File type detection, magic bytes
│   │   │       ├── regex_utils.py           # Shared legal regex patterns
│   │   │       ├── cost_tracker.py          # LLM cost estimation utility
│   │   │       ├── retry_utils.py           # Retry with exponential backoff
│   │   │       ├── batch_utils.py           # Batching utilities for API calls
│   │   │       └── validators.py            # Common input validators
│   │   │
│   │   │
│   │   │ ── TESTS ───────────────
│   │   │
│   │   └── tests/
│   │       ├── __init__.py
│   │       ├── conftest.py                  # Shared fixtures (test DB, mock clients)
│   │       │
│   │       ├── fixtures/
│   │       │   ├── __init__.py
│   │       │   ├── documents/               # Test document files
│   │       │   │   ├── clean_digital.pdf
│   │       │   │   ├── scanned_contract.pdf
│   │       │   │   ├── poor_quality_scan.pdf
│   │       │   │   ├── complex_tables.pdf
│   │       │   │   ├── with_images.pdf
│   │       │   │   ├── track_changes.docx
│   │       │   │   ├── with_tables.docx
│   │       │   │   ├── multilingual.pdf
│   │       │   │   ├── large_200_pages.pdf
│   │       │   │   ├── corrupted.pdf
│   │       │   │   ├── encrypted.pdf
│   │       │   │   ├── nda_sample.pdf
│   │       │   │   ├── msa_sample.pdf
│   │       │   │   ├── employment_agreement.pdf
│   │       │   │   ├── software_license_v1.pdf
│   │       │   │   └── software_license_v2.pdf
│   │       │   │
│   │       │   ├── chunks/                  # Pre-built chunk fixtures
│   │       │   │   ├── sample_chunks.json
│   │       │   │   └── enriched_chunks.json
│   │       │   │
│   │       │   ├── queries/                 # Test query sets
│   │       │   │   ├── factual_queries.json
│   │       │   │   ├── analytical_queries.json
│   │       │   │   ├── procedural_queries.json
│   │       │   │   ├── extraction_queries.json
│   │       │   │   └── table_queries.json
│   │       │   │
│   │       │   ├── expected_outputs/        # Expected results for validation
│   │       │   │   ├── risk_analysis_expected.json
│   │       │   │   ├── vagueness_expected.json
│   │       │   │   ├── deadline_expected.json
│   │       │   │   └── compliance_expected.json
│   │       │   │
│   │       │   └── mock_responses/          # Mocked LLM/API responses
│   │       │       ├── openai_mock.json
│   │       │       ├── anthropic_mock.json
│   │       │       ├── voyage_mock.json
│   │       │       ├── jina_mock.json
│   │       │       └── llamaparse_mock.json
│   │       │
│   │       ├── unit/
│   │       │   ├── __init__.py
│   │       │   │
│   │       │   ├── test_core/
│   │       │   │   ├── test_config.py
│   │       │   │   ├── test_security.py
│   │       │   │   ├── test_permissions.py
│   │       │   │   └── test_rate_limiter.py
│   │       │   │
│   │       │   ├── test_ingestion/
│   │       │   │   ├── test_file_type_detector.py
│   │       │   │   ├── test_pdf_quality_assessor.py
│   │       │   │   ├── test_routing_engine.py
│   │       │   │   ├── test_pymupdf_parser.py
│   │       │   │   ├── test_ocr_parser.py
│   │       │   │   ├── test_docx_parser.py
│   │       │   │   ├── test_table_detector.py
│   │       │   │   ├── test_table_structure_parser.py
│   │       │   │   ├── test_table_to_markdown.py
│   │       │   │   ├── test_table_to_json.py
│   │       │   │   ├── test_page_renderer.py
│   │       │   │   ├── test_twin_assembler.py
│   │       │   │   ├── test_reading_order.py
│   │       │   │   ├── test_document_type_detector.py
│   │       │   │   └── test_metadata_extractor.py
│   │       │   │
│   │       │   ├── test_chunking/
│   │       │   │   ├── test_legal_structure_detector.py
│   │       │   │   ├── test_regex_patterns.py
│   │       │   │   ├── test_font_analyzer.py
│   │       │   │   ├── test_indentation_analyzer.py
│   │       │   │   ├── test_voting_engine.py
│   │       │   │   ├── test_section_tree_builder.py
│   │       │   │   ├── test_definitions_extractor.py
│   │       │   │   ├── test_cross_reference_detector.py
│   │       │   │   ├── test_chunking_engine.py
│   │       │   │   ├── test_clause_chunker.py
│   │       │   │   ├── test_definition_chunker.py
│   │       │   │   ├── test_table_chunker.py
│   │       │   │   ├── test_chunk_validator.py
│   │       │   │   ├── test_chunk_merger.py
│   │       │   │   └── test_token_counter.py
│   │       │   │
│   │       │   ├── test_enrichment/
│   │       │   │   ├── test_document_summarizer.py
│   │       │   │   ├── test_chunk_contextualizer.py
│   │       │   │   ├── test_ner_service.py
│   │       │   │   ├── test_regex_extractors.py
│   │       │   │   ├── test_entity_merger.py
│   │       │   │   ├── test_presidio_service.py
│   │       │   │   ├── test_redactor.py
│   │       │   │   ├── test_term_detector.py
│   │       │   │   ├── test_obligation_extractor.py
│   │       │   │   ├── test_preamble_analyzer.py
│   │       │   │   ├── test_alias_resolver.py
│   │       │   │   └── test_clause_classifier.py
│   │       │   │
│   │       │   ├── test_embedding/
│   │       │   │   ├── test_dense_embedder.py
│   │       │   │   ├── test_sparse_embedder.py
│   │       │   │   ├── test_embedding_cache.py
│   │       │   │   └── test_batch_processor.py
│   │       │   │
│   │       │   ├── test_rag/
│   │       │   │   ├── test_intent_classifier.py
│   │       │   │   ├── test_query_decomposer.py
│   │       │   │   ├── test_hyde_generator.py
│   │       │   │   ├── test_filter_constructor.py
│   │       │   │   ├── test_query_rewriter.py
│   │       │   │   ├── test_dense_retriever.py
│   │       │   │   ├── test_sparse_retriever.py
│   │       │   │   ├── test_keyword_retriever.py
│   │       │   │   ├── test_graph_retriever.py
│   │       │   │   ├── test_rrf_fusion.py
│   │       │   │   ├── test_jina_reranker.py
│   │       │   │   ├── test_definition_injector.py
│   │       │   │   ├── test_reference_resolver.py
│   │       │   │   ├── test_context_packer.py
│   │       │   │   ├── test_citation_mapper.py
│   │       │   │   ├── test_prompt_builder.py
│   │       │   │   ├── test_model_router.py
│   │       │   │   ├── test_citation_parser.py
│   │       │   │   ├── test_quote_verifier.py
│   │       │   │   ├── test_numerical_checker.py
│   │       │   │   ├── test_uncited_claim_detector.py
│   │       │   │   └── test_confidence_scorer.py
│   │       │   │
│   │       │   ├── test_agents/
│   │       │   │   ├── test_risk_agent.py
│   │       │   │   ├── test_vagueness_agent.py
│   │       │   │   ├── test_deadline_agent.py
│   │       │   │   ├── test_attachment_agent.py
│   │       │   │   ├── test_compliance_agent.py
│   │       │   │   ├── test_loophole_agent.py
│   │       │   │   ├── test_comparison_agent.py
│   │       │   │   ├── test_law_scanner_agent.py
│   │       │   │   └── test_table_agent.py
│   │       │   │
│   │       │   ├── test_features/
│   │       │   │   ├── test_clause_aligner.py
│   │       │   │   ├── test_text_differ.py
│   │       │   │   ├── test_change_classifier.py
│   │       │   │   ├── test_sneaky_edit_detector.py
│   │       │   │   ├── test_docx_track_changes.py
│   │       │   │   ├── test_timeline_generator.py
│   │       │   │   ├── test_chart_type_selector.py
│   │       │   │   ├── test_anomaly_detector.py
│   │       │   │   └── test_exporters.py
│   │       │   │
│   │       │   └── test_utils/
│   │       │       ├── test_token_counter.py
│   │       │       ├── test_text_utils.py
│   │       │       ├── test_date_utils.py
│   │       │       ├── test_bbox_utils.py
│   │       │       ├── test_diff_utils.py
│   │       │       └── test_regex_utils.py
│   │       │
│   │       ├── integration/
│   │       │   ├── __init__.py
│   │       │   ├── test_document_upload_flow.py     # Upload → classify → parse → twin
│   │       │   ├── test_chunking_flow.py            # Twin → structure → chunks
│   │       │   ├── test_enrichment_flow.py          # Chunks → enrichment → embedding
│   │       │   ├── test_indexing_flow.py             # Embedding → Qdrant + ES + Neo4j
│   │       │   ├── test_rag_pipeline.py              # Query → retrieval → rerank → generate
│   │       │   ├── test_validation_pipeline.py       # Generation → validation → confidence
│   │       │   ├── test_agent_workflows.py           # Agent dispatch → execution → results
│   │       │   ├── test_conversation_flow.py         # Multi-turn conversation with context
│   │       │   ├── test_version_comparison_flow.py   # Two versions → diff → classification
│   │       │   ├── test_cross_doc_flow.py            # Multi-doc comparison end-to-end
│   │       │   ├── test_websocket_events.py          # WebSocket event delivery
│   │       │   ├── test_supabase_integration.py      # Auth, storage, realtime
│   │       │   ├── test_qdrant_integration.py        # Vector operations
│   │       │   ├── test_elasticsearch_integration.py # Search operations
│   │       │   └── test_neo4j_integration.py         # Graph operations
│   │       │
│   │       ├── e2e/
│   │       │   ├── __init__.py
│   │       │   ├── test_full_document_lifecycle.py   # Upload → READY → query → cited answer
│   │       │   ├── test_full_analysis_pipeline.py    # Upload → all agents → dashboard
│   │       │   ├── test_multi_user_isolation.py      # Workspace isolation
│   │       │   └── test_concurrent_processing.py     # 10 docs simultaneously
│   │       │
│   │       └── evaluation/
│   │           ├── __init__.py
│   │           ├── rag_accuracy_eval.py             # 200-question evaluation dataset
│   │           ├── citation_accuracy_eval.py        # Citation → source verification
│   │           ├── agent_accuracy_eval.py           # Agent output vs expected
│   │           ├── hallucination_rate_eval.py       # Hallucination detection rate
│   │           ├── latency_benchmark.py             # End-to-end latency benchmarks
│   │           ├── cost_benchmark.py                # Cost per document / per query
│   │           ├── evaluation_datasets/
│   │           │   ├── rag_eval_200_questions.json
│   │           │   ├── citation_eval_50_pairs.json
│   │           │   ├── risk_eval_ground_truth.json
│   │           │   └── compliance_eval_ground_truth.json
│   │           └── reports/
│   │               └── .gitkeep                     # Evaluation report output directory
│   │
│   │
│   │ ─────────────────────────────────────────────────────────
│   │              CELERY WORKERS
│   │ ─────────────────────────────────────────────────────────
│   │
│   ├── workers/
│   │   ├── Dockerfile
│   │   ├── Dockerfile.dev
│   │   ├── requirements.txt                  # Same as API + ML dependencies
│   │   ├── entrypoint.sh                     # Worker startup script
│   │   │
│   │   ├── worker_ingestion.py               # Ingestion queue worker entry
│   │   ├── worker_enrichment.py              # Enrichment queue worker entry
│   │   ├── worker_analysis.py                # Analysis queue worker entry
│   │   ├── worker_notifications.py           # Notification queue worker entry
│   │   ├── worker_beat.py                    # Celery Beat scheduler entry
│   │   │
│   │   └── ml_models/                        # Locally loaded ML models
│   │       ├── __init__.py
│   │       ├── splade_loader.py              # SPLADE v3 model loader + warm cache
│   │       ├── spacy_loader.py               # spaCy model loader + warm cache
│   │       ├── presidio_loader.py            # Presidio analyzer loader
│   │       └── model_manager.py              # Manage model lifecycle in worker memory
│   │
│   │
│   │ ─────────────────────────────────────────────────────────
│   │              FRONTEND (Next.js + React)
│   │ ─────────────────────────────────────────────────────────
│   │
│   └── web/
│       ├── Dockerfile
│       ├── Dockerfile.dev
│       ├── package.json
│       ├── pnpm-lock.yaml
│       ├── next.config.js
│       ├── tsconfig.json
│       ├── tailwind.config.ts
│       ├── postcss.config.js
│       ├── .eslintrc.json
│       ├── .prettierrc
│       ├── next-env.d.ts
│       ├── middleware.ts                     # Next.js middleware (auth redirect)
│       │
│       │
│       │ ── PUBLIC ASSETS ────────────────────────────
│       │
│       ├── public/
│       │   ├── favicon.ico
│       │   ├── logo.svg
│       │   ├── logo-dark.svg
│       │   ├── og-image.png                  # Social media preview image
│       │   ├── robots.txt
│       │   └── fonts/
│       │       ├── inter-var.woff2
│       │       └── jetbrains-mono.woff2
│       │
│       │
│       │ ── APP DIRECTORY (Next.js App Router) ───────
│       │
│       ├── app/
│       │   ├── layout.tsx                    # Root layout (providers, fonts, metadata)
│       │   ├── globals.css                   # Global styles + Tailwind
│       │   ├── loading.tsx                   # Global loading state
│       │   ├── error.tsx                     # Global error boundary
│       │   ├── not-found.tsx                 # 404 page
│       │   │
│       │   │ ── Auth Pages (public) ──
│       │   ├── (auth)/
│       │   │   ├── layout.tsx                # Auth layout (centered, minimal)
│       │   │   ├── login/
│       │   │   │   └── page.tsx              # Login page
│       │   │   ├── register/
│       │   │   │   └── page.tsx              # Registration page
│       │   │   ├── forgot-password/
│       │   │   │   └── page.tsx              # Password reset request
│       │   │   ├── reset-password/
│       │   │   │   └── page.tsx              # Password reset form
│       │   │   ├── verify-email/
│       │   │   │   └── page.tsx              # Email verification
│       │   │   └── accept-invite/
│       │   │       └── page.tsx              # Workspace invitation acceptance
│       │   │
│       │   │ ── Dashboard Pages (protected) ──
│       │   ├── (dashboard)/
│       │   │   ├── layout.tsx                # Dashboard layout (sidebar, topbar)
│       │   │   │
│       │   │   ├── workspaces/
│       │   │   │   ├── page.tsx              # Workspace list / selector
│       │   │   │   ├── new/
│       │   │   │   │   └── page.tsx          # Create new workspace
│       │   │   │   └── [workspaceId]/
│       │   │   │       ├── page.tsx           # Workspace dashboard (docs, stats)
│       │   │   │       ├── documents/
│       │   │   │       │   ├── page.tsx       # Document list for workspace
│       │   │   │       │   └── [documentId]/
│       │   │   │       │       └── page.tsx   # Document workspace (split pane)
│       │   │   │       ├── compare/
│       │   │   │       │   └── page.tsx       # Document version comparison view
│       │   │   │       ├── cross-doc/
│       │   │   │       │   └── page.tsx       # Cross-document comparison view
│       │   │   │       ├── calendar/
│       │   │   │       │   └── page.tsx       # Smart Renewal Calendar
│       │   │   │       ├── risk-map/
│       │   │   │       │   └── page.tsx       # Company-Wide Risk Map dashboard
│       │   │   │       ├── compliance/
│       │   │   │       │   ├── page.tsx       # Compliance overview
│       │   │   │       │   └── rules/
│       │   │   │       │       └── page.tsx   # Custom Rule Builder
│       │   │   │       ├── kanban/
│       │   │   │       │   └── page.tsx       # AI-Powered Triage Board
│       │   │   │       ├── settings/
│       │   │   │       │   ├── page.tsx       # Workspace settings (name, description)
│       │   │   │       │   ├── members/
│       │   │   │       │   │   └── page.tsx   # Member management (invite, roles)
│       │   │   │       │   ├── integrations/
│       │   │   │       │   │   └── page.tsx   # Slack, email integrations
│       │   │   │       │   └── api-keys/
│       │   │   │       │       └── page.tsx   # API key management
│       │   │   │       └── law-scanner/
│       │   │   │           └── page.tsx       # New Law Impact Scanner
│       │   │   │
│       │   │   ├── settings/
│       │   │   │   ├── page.tsx              # User profile settings
│       │   │   │   ├── profile/
│       │   │   │   │   └── page.tsx          # Edit profile
│       │   │   │   ├── preferences/
│       │   │   │   │   └── page.tsx          # App preferences (theme, language)
│       │   │   │   └── notifications/
│       │   │   │       └── page.tsx          # Notification preferences
│       │   │   │
│       │   │   └── admin/
│       │   │       ├── page.tsx              # Admin dashboard
│       │   │       ├── users/
│       │   │       │   └── page.tsx          # User management
│       │   │       ├── analytics/
│       │   │       │   └── page.tsx          # Usage analytics
│       │   │       └── system/
│       │   │           └── page.tsx          # System health, costs
│       │   │
│       │   │ ── API Routes (Next.js API routes) ──
│       │   └── api/
│       │       └── auth/
│       │           └── callback/
│       │               └── route.ts          # Supabase auth callback handler
│       │
│       │
│       │ ── COMPONENTS ───────────────────────────────
│       │
│       ├── components/
│       │   │
│       │   │ ── UI Components (shadcn/ui) ──
│       │   ├── ui/
│       │   │   ├── accordion.tsx
│       │   │   ├── alert.tsx
│       │   │   ├── avatar.tsx
│       │   │   ├── badge.tsx
│       │   │   ├── button.tsx
│       │   │   ├── calendar.tsx
│       │   │   ├── card.tsx
│       │   │   ├── checkbox.tsx
│       │   │   ├── collapsible.tsx
│       │   │   ├── command.tsx
│       │   │   ├── context-menu.tsx
│       │   │   ├── dialog.tsx
│       │   │   ├── dropdown-menu.tsx
│       │   │   ├── form.tsx
│       │   │   ├── hover-card.tsx
│       │   │   ├── input.tsx
│       │   │   ├── label.tsx
│       │   │   ├── menubar.tsx
│       │   │   ├── navigation-menu.tsx
│       │   │   ├── popover.tsx
│       │   │   ├── progress.tsx
│       │   │   ├── radio-group.tsx
│       │   │   ├── scroll-area.tsx
│       │   │   ├── select.tsx
│       │   │   ├── separator.tsx
│       │   │   ├── sheet.tsx
│       │   │   ├── skeleton.tsx
│       │   │   ├── slider.tsx
│       │   │   ├── switch.tsx
│       │   │   ├── table.tsx
│       │   │   ├── tabs.tsx
│       │   │   ├── textarea.tsx
│       │   │   ├── toast.tsx
│       │   │   ├── toaster.tsx
│       │   │   ├── toggle.tsx
│       │   │   ├── tooltip.tsx
│       │   │   └── tree-view.tsx             # Custom: collapsible tree component
│       │   │
│       │   │ ── Layout Components ──
│       │   ├── layout/
│       │   │   ├── sidebar.tsx               # Main sidebar navigation
│       │   │   ├── topbar.tsx                # Top bar (search, notifications, user menu)
│       │   │   ├── dashboard-shell.tsx       # Dashboard wrapper (sidebar + topbar + content)
│       │   │   ├── auth-layout.tsx           # Auth page wrapper (centered card)
│       │   │   ├── workspace-switcher.tsx    # Workspace dropdown switcher
│       │   │   ├── breadcrumbs.tsx           # Dynamic breadcrumb navigation
│       │   │   ├── mobile-nav.tsx            # Mobile responsive navigation
│       │   │   └── theme-toggle.tsx          # Light/dark mode toggle
│       │   │
│       │   │ ── Document Workspace Components ──
│       │   ├── document/
│       │   │   ├── split-pane.tsx            # Resizable split pane (PDF | Tools)
│       │   │   ├── toolbar.tsx               # Document workspace toolbar
│       │   │   │
│       │   │   │ ── PDF Viewer ──
│       │   │   ├── pdf-viewer/
│       │   │   │   ├── pdf-viewer.tsx        # Main PDF.js viewer wrapper
│       │   │   │   ├── pdf-page.tsx          # Single page renderer
│       │   │   │   ├── pdf-page-canvas.tsx   # Canvas layer (PDF rendering)
│       │   │   │   ├── pdf-text-layer.tsx    # Text selection layer
│       │   │   │   ├── pdf-annotation-overlay.tsx  # Highlight overlay layer
│       │   │   │   ├── pdf-controls.tsx      # Zoom, fit width, fit page controls
│       │   │   │   ├── pdf-page-nav.tsx      # Page number input, prev/next
│       │   │   │   ├── pdf-search.tsx        # Search within PDF
│       │   │   │   ├── page-thumbnails.tsx   # Thumbnail sidebar with mini-highlights
│       │   │   │   └── use-pdf-viewer.ts     # Custom hook: PDF.js state management
│       │   │   │
│       │   │   │ ── Highlights ──
│       │   │   ├── highlights/
│       │   │   │   ├── highlight-overlay.tsx       # Overlay renderer (on PDF page)
│       │   │   │   ├── highlight-box.tsx           # Individual highlight rectangle
│       │   │   │   ├── highlight-pulse.tsx         # Pulse animation for citations
│       │   │   │   ├── entity-highlights-panel.tsx # Entity list panel (grouped by type)
│       │   │   │   ├── entity-group.tsx            # Collapsible entity type group
│       │   │   │   ├── entity-item.tsx             # Single entity item (clickable)
│       │   │   │   ├── entity-tooltip.tsx          # Entity detail popup
│       │   │   │   ├── highlight-color-map.ts      # Entity type → color mapping
│       │   │   │   └── use-highlights.ts           # Custom hook: highlight state
│       │   │   │
│       │   │   │ ── Fix-It Box ──
│       │   │   ├── fix-it-box/
│       │   │   │   ├── fix-it-box.tsx        # Main Fix-It Box component
│       │   │   │   ├── region-selector.tsx   # Draw rectangle on PDF
│       │   │   │   ├── ocr-result-popup.tsx  # Display OCR result with edit option
│       │   │   │   └── use-fix-it-box.ts     # Custom hook: Fix-It Box state
│       │   │   │
│       │   │   │ ── Section Navigation ──
│       │   │   ├── section-outline/
│       │   │   │   ├── section-outline.tsx   # Section hierarchy tree
│       │   │   │   ├── section-node.tsx      # Individual section node (collapsible)
│       │   │   │   ├── section-badges.tsx    # Risk count, entity count badges
│       │   │   │   └── use-section-tracking.ts # Auto-track current section on scroll
│       │   │   │
│       │   │   │ ── Document Info ──
│       │   │   └── document-info/
│       │   │       ├── document-metadata.tsx  # Metadata card (title, type, parties)
│       │   │       ├── processing-status.tsx  # Processing progress indicator
│       │   │       └── document-stats.tsx     # Quick stats (chunks, entities, tables)
│       │   │
│       │   │ ── Chat Components ──
│       │   ├── chat/
│       │   │   ├── chat-panel.tsx            # Main chat panel wrapper
│       │   │   ├── message-list.tsx          # Scrollable message list
│       │   │   ├── message-bubble.tsx        # Individual message (user or AI)
│       │   │   ├── ai-message.tsx            # AI response with citations + confidence
│       │   │   ├── user-message.tsx          # User message bubble
│       │   │   ├── citation-pill.tsx         # Clickable [Source X] pill
│       │   │   ├── citation-tooltip.tsx      # Hover preview for citation
│       │   │   ├── confidence-badge.tsx      # Green/yellow/red confidence indicator
│       │   │   ├── sources-footer.tsx        # "Sources: Section 5.1, 8.1..." footer
│       │   │   ├── chat-input.tsx            # Auto-resize input + send button
│       │   │   ├── suggested-questions.tsx   # Initial suggested questions
│       │   │   ├── streaming-indicator.tsx   # "Searching...", "Generating..." states
│       │   │   ├── feedback-buttons.tsx      # Thumbs up/down on AI messages
│       │   │   ├── conversation-list.tsx     # Conversation history sidebar
│       │   │   ├── conversation-item.tsx     # Single conversation in list
│       │   │   └── use-chat.ts              # Custom hook: chat state, SSE streaming
│       │   │
│       │   │ ── Agent & Risk Components ──
│       │   ├── agents/
│       │   │   ├── agent-status.tsx          # Agent run status indicator
│       │   │   ├── agent-results-panel.tsx   # Display agent results
│       │   │   │
│       │   │   ├── risk/
│       │   │   │   ├── risk-panel.tsx        # Risk analysis results panel
│       │   │   │   ├── risk-finding-card.tsx # Individual risk finding
│       │   │   │   ├── risk-severity-badge.tsx # CRITICAL/HIGH/MEDIUM/LOW badge
│       │   │   │   ├── risk-summary.tsx      # Executive risk summary
│       │   │   │   └── risk-filter.tsx       # Filter by severity, category
│       │   │   │
│       │   │   ├── vagueness/
│       │   │   │   ├── vagueness-panel.tsx   # Vagueness findings list
│       │   │   │   └── vague-phrase-card.tsx # Individual vague phrase finding
│       │   │   │
│       │   │   ├── compliance/
│       │   │   │   ├── compliance-panel.tsx  # Compliance checklist panel
│       │   │   │   ├── compliance-rule-row.tsx # PASS/FAIL/REVIEW per rule
│       │   │   │   └── compliance-score.tsx  # Overall compliance score badge
│       │   │   │
│       │   │   ├── loophole/
│       │   │   │   ├── loophole-panel.tsx    # Loophole findings panel
│       │   │   │   └── loophole-card.tsx     # Individual loophole finding
│       │   │   │
│       │   │   ├── deadlines/
│       │   │   │   ├── deadline-panel.tsx    # Extracted deadlines list
│       │   │   │   ├── deadline-card.tsx     # Individual deadline entry
│       │   │   │   └── confidence-indicator.tsx # HIGH/MEDIUM/LOW confidence
│       │   │   │
│       │   │   └── missing-attachment/
│       │   │       ├── attachment-panel.tsx  # Missing attachment alerts
│       │   │       └── attachment-card.tsx   # FOUND/MISSING/UNCERTAIN status
│       │   │
│       │   │ ── Upload Components ──
│       │   ├── upload/
│       │   │   ├── upload-zone.tsx           # Drag-and-drop upload area
│       │   │   ├── upload-progress.tsx       # Per-file upload + processing progress
│       │   │   ├── upload-status-badge.tsx   # Processing stage badge
│       │   │   ├── bulk-upload-panel.tsx     # Multi-file upload panel
│       │   │   └── duplicate-warning.tsx     # Duplicate filename warning dialog
│       │   │
│       │   │ ── Document List Components ──
│       │   ├── documents/
│       │   │   ├── document-list.tsx         # Document table with sort/filter
│       │   │   ├── document-row.tsx          # Single document row
│       │   │   ├── document-card.tsx         # Document grid card (alternative view)
│       │   │   ├── document-type-badge.tsx   # NDA/MSA/etc. type badge
│       │   │   ├── document-actions.tsx      # Dropdown: open, download, delete, reprocess
│       │   │   ├── document-filters.tsx      # Filter by type, status, date
│       │   │   ├── document-search.tsx       # Search across document titles
│       │   │   └── batch-actions.tsx         # Multi-select actions (delete, move)
│       │   │
│       │   │ ── Dashboard Components ──
│       │   ├── dashboard/
│       │   │   ├── workspace-dashboard.tsx   # Main workspace dashboard page
│       │   │   ├── stats-cards.tsx           # Top-level stats (docs, risks, queries)
│       │   │   ├── recent-documents.tsx      # Recently uploaded documents
│       │   │   ├── recent-activity.tsx       # Recent activity feed
│       │   │   ├── risk-overview-chart.tsx   # Risk distribution chart (Recharts)
│       │   │   │
│       │   │   ├── risk-map/
│       │   │   │   ├── risk-map-dashboard.tsx     # Company-wide risk map
│       │   │   │   ├── risk-heatmap.tsx           # Risk heatmap visualization
│       │   │   │   ├── risk-by-document.tsx       # Risks grouped by document
│       │   │   │   ├── risk-by-category.tsx       # Risks grouped by category
│       │   │   │   └── risk-trend-chart.tsx       # Risk trend over time
│       │   │   │
│       │   │   ├── calendar/
│       │   │   │   ├── smart-calendar.tsx         # Smart Renewal Calendar
│       │   │   │   ├── calendar-event.tsx         # Individual calendar event
│       │   │   │   ├── calendar-filters.tsx       # Filter by party, type, confidence
│       │   │   │   ├── upcoming-deadlines.tsx     # Upcoming deadlines list
│       │   │   │   └── notice-window-bar.tsx      # Notice window visualization
│       │   │   │
│       │   │   ├── kanban/
│       │   │   │   ├── triage-board.tsx           # Kanban board for document review
│       │   │   │   ├── kanban-column.tsx          # Board column (New, In Review, etc.)
│       │   │   │   ├── kanban-card.tsx            # Document card on board
│       │   │   │   └── kanban-filters.tsx         # Filter/sort board
│       │   │   │
│       │   │   └── rule-builder/
│       │   │       ├── rule-builder.tsx            # Custom Rule Builder interface
│       │   │       ├── rule-list.tsx               # List of existing rules
│       │   │       ├── rule-editor.tsx             # Create/edit rule form
│       │   │       ├── rule-condition-builder.tsx  # Visual condition builder
│       │   │       └── rule-test-panel.tsx         # Test rule against a document
│       │   │
│       │   │ ── Comparison Components ──
│       │   ├── comparison/
│       │   │   ├── version-compare-view.tsx        # Side-by-side version comparison
│       │   │   ├── diff-panel.tsx                  # Diff display panel
│       │   │   ├── change-badge.tsx                # Change classification badge
│       │   │   ├── sneaky-edit-alert.tsx           # Sneaky edit highlight
│       │   │   ├── change-filter.tsx               # Filter changes by type
│       │   │   ├── cross-doc-matrix.tsx            # Cross-document comparison matrix
│       │   │   ├── cross-doc-cell.tsx              # Matrix cell (CONSISTENT/DIFFERENT/etc.)
│       │   │   └── comparison-report.tsx           # Comparison report view
│       │   │
│       │   │ ── Timeline Components ──
│       │   ├── timeline/
│       │   │   ├── deal-timeline.tsx               # Interactive deal timeline
│       │   │   ├── timeline-node.tsx               # Individual timeline event
│       │   │   ├── timeline-tooltip.tsx            # Event detail tooltip
│       │   │   ├── notice-window-bar.tsx           # Notice period visualization
│       │   │   └── timeline-controls.tsx           # Zoom, pan, today marker
│       │   │
│       │   │ ── Table/Chart Components ──
│       │   ├── tables/
│       │   │   ├── table-viewer.tsx                # Table display component
│       │   │   ├── table-chart.tsx                 # Auto-generated chart from table
│       │   │   ├── chart-renderer.tsx              # Recharts wrapper
│       │   │   ├── anomaly-highlight.tsx           # Anomaly indicator on chart
│       │   │   ├── table-chart-toggle.tsx          # Toggle between table/chart view
│       │   │   └── chart-export.tsx                # Export chart as PNG
│       │   │
│       │   │ ── Annotation/Comment Components ──
│       │   ├── annotations/
│       │   │   ├── annotations-panel.tsx           # Annotations/comments panel
│       │   │   ├── annotation-thread.tsx           # Comment thread (nested replies)
│       │   │   ├── annotation-bubble.tsx           # Individual comment bubble
│       │   │   ├── annotation-input.tsx            # New comment input
│       │   │   ├── mention-autocomplete.tsx        # @user / @AI mention autocomplete
│       │   │   ├── ai-comment-reply.tsx            # AI-generated comment reply
│       │   │   ├── annotation-highlight.tsx        # PDF highlight for annotation
│       │   │   └── use-annotations.ts              # Custom hook: annotation state + realtime
│       │   │
│       │   │ ── Export Components ──
│       │   ├── export/
│       │   │   ├── export-dialog.tsx               # Export options dialog
│       │   │   ├── export-format-selector.tsx      # PDF/DOCX/Excel selector
│       │   │   ├── export-options.tsx              # Include risks, compliance, etc.
│       │   │   └── export-progress.tsx             # Export generation progress
│       │   │
│       │   │ ── Notification Components ──
│       │   ├── notifications/
│       │   │   ├── notification-bell.tsx           # Notification bell icon + badge
│       │   │   ├── notification-dropdown.tsx       # Notification list dropdown
│       │   │   ├── notification-item.tsx           # Individual notification
│       │   │   └── notification-preferences.tsx    # Notification settings
│       │   │
│       │   │ ── Law Scanner Components ──
│       │   ├── law-scanner/
│       │   │   ├── law-scanner-input.tsx           # Paste/upload regulation text
│       │   │   ├── impact-report.tsx               # Impact analysis results
│       │   │   ├── affected-documents.tsx          # List of affected documents
│       │   │   └── provision-impact-card.tsx       # Per-provision impact details
│       │   │
│       │   │ ── Shared Components ──
│       │   └── shared/
│       │       ├── loading-skeleton.tsx             # Skeleton loading screens
│       │       ├── empty-state.tsx                  # Empty state illustrations
│       │       ├── error-boundary.tsx               # React error boundary
│       │       ├── confirm-dialog.tsx               # Confirmation dialog
│       │       ├── file-icon.tsx                    # File type icon (PDF, DOCX)
│       │       ├── party-avatar.tsx                 # Party name avatar
│       │       ├── date-display.tsx                 # Formatted date display
│       │       ├── money-display.tsx                # Formatted money display
│       │       ├── section-link.tsx                 # Clickable section reference
│       │       ├── ai-disclaimer.tsx                # AI suggestion disclaimer banner
│       │       ├── human-review-prompt.tsx          # HITL review prompt component
│       │       ├── keyboard-shortcuts.tsx           # Keyboard shortcut display
│       │       └── copy-button.tsx                  # Copy to clipboard button
│       │
│       │
│       │ ── HOOKS ────────────────────────────────────
│       │
│       ├── hooks/
│       │   ├── use-auth.ts                  # Authentication state + actions
│       │   ├── use-workspace.ts             # Current workspace context
│       │   ├── use-document.ts              # Current document context
│       │   ├── use-sse-stream.ts            # Server-Sent Events connection
│       │   ├── use-websocket.ts             # WebSocket connection management
│       │   ├── use-realtime.ts              # Supabase Realtime subscription
│       │   ├── use-debounce.ts              # Debounce utility hook
│       │   ├── use-local-storage.ts         # Local storage persistence
│       │   ├── use-keyboard-shortcut.ts     # Keyboard shortcut registration
│       │   ├── use-infinite-scroll.ts       # Infinite scroll for lists
│       │   ├── use-intersection-observer.ts # Intersection observer wrapper
│       │   ├── use-media-query.ts           # Responsive breakpoint hook
│       │   └── use-copy-to-clipboard.ts     # Copy text utility hook
│       │
│       │
│       │ ── STATE MANAGEMENT (Zustand) ───────────────
│       │
│       ├── stores/
│       │   ├── auth-store.ts                # Auth state (user, session, tokens)
│       │   ├── workspace-store.ts           # Workspace state (current, members, settings)
│       │   ├── document-store.ts            # Document state (current doc, metadata, twin)
│       │   ├── viewer-store.ts              # PDF viewer state (page, zoom, scroll)
│       │   ├── highlight-store.ts           # Highlights state (active, filters, colors)
│       │   ├── chat-store.ts                # Chat state (conversations, messages, stream)
│       │   ├── annotation-store.ts          # Annotations state (threads, active)
│       │   ├── agent-store.ts               # Agent runs state (status, results)
│       │   ├── comparison-store.ts          # Comparison state (diff, filters)
│       │   ├── upload-store.ts              # Upload state (progress, files, status)
│       │   ├── notification-store.ts        # Notification state (unread, list)
│       │   └── ui-store.ts                  # UI state (sidebar open, active tab, panels)
│       │
│       │
│       │ ── API CLIENT LAYER ─────────────────────────
│       │
│       ├── lib/
│       │   ├── supabase/
│       │   │   ├── client.ts                # Supabase browser client
│       │   │   ├── server.ts                # Supabase server client (SSR)
│       │   │   ├── middleware.ts             # Supabase auth middleware helper
│       │   │   └── types.ts                 # Supabase database types (auto-generated)
│       │   │
│       │   ├── api/
│       │   │   ├── client.ts                # Base API client (Axios/fetch wrapper)
│       │   │   ├── documents.ts             # Document API functions
│       │   │   ├── queries.ts               # Query/chat API functions
│       │   │   ├── conversations.ts         # Conversation API functions
│       │   │   ├── agents.ts                # Agent API functions
│       │   │   ├── annotations.ts           # Annotation API functions
│       │   │   ├── workspaces.ts            # Workspace API functions
│       │   │   ├── compliance.ts            # Compliance rules API functions
│       │   │   ├── calendar.ts              # Calendar API functions
│       │   │   ├── comparisons.ts           # Comparison API functions
│       │   │   ├── exports.ts               # Export API functions
│       │   │   ├── highlights.ts            # Highlights API functions
│       │   │   ├── tables.ts                # Table data API functions
│       │   │   ├── timeline.ts              # Timeline API functions
│       │   │   ├── dashboard.ts             # Dashboard API functions
│       │   │   ├── notifications.ts         # Notification API functions
│       │   │   ├── search.ts                # Global search API functions
│       │   │   └── admin.ts                 # Admin API functions
│       │   │
│       │   ├── utils.ts                     # General utility functions
│       │   ├── constants.ts                 # Frontend constants
│       │   ├── formatters.ts                # Date, money, number formatters
│       │   └── validators.ts                # Form validation rules (zod)
│       │
│       │
│       │ ── TYPES ────────────────────────────────────
│       │
│       ├── types/
│       │   ├── index.ts                     # Re-export all types
│       │   ├── auth.ts                      # Auth types
│       │   ├── user.ts                      # User types
│       │   ├── workspace.ts                 # Workspace types
│       │   ├── document.ts                  # Document types
│       │   ├── chunk.ts                     # Chunk types
│       │   ├── digital-twin.ts              # Digital twin types (page, text block, bbox)
│       │   ├── conversation.ts              # Conversation + message types
│       │   ├── citation.ts                  # Citation mapping types
│       │   ├── entity.ts                    # NER entity types
│       │   ├── highlight.ts                 # Highlight types
│       │   ├── risk.ts                      # Risk analysis types
│       │   ├── compliance.ts                # Compliance rule + result types
│       │   ├── agent.ts                     # Agent run types
│       │   ├── obligation.ts                # Obligation types
│       │   ├── calendar.ts                  # Calendar entry types
│       │   ├── comparison.ts                # Version comparison types
│       │   ├── timeline.ts                  # Deal timeline types
│       │   ├── table.ts                     # Table + chart types
│       │   ├── annotation.ts                # Annotation types
│       │   ├── notification.ts              # Notification types
│       │   ├── export.ts                    # Export types
│       │   ├── dashboard.ts                 # Dashboard data types
│       │   └── api.ts                       # API response wrapper types
│       │
│       │
│       │ ── QUERY HOOKS (TanStack Query) ─────────────
│       │
│       ├── queries/
│       │   ├── use-documents.ts             # Document list, detail, status queries
│       │   ├── use-chunks.ts                # Chunk list, detail queries
│       │   ├── use-conversations.ts         # Conversation list, messages queries
│       │   ├── use-agents.ts                # Agent run status, results queries
│       │   ├── use-risks.ts                 # Risk analysis results queries
│       │   ├── use-compliance.ts            # Compliance rules, results queries
│       │   ├── use-calendar.ts              # Calendar entries queries
│       │   ├── use-comparisons.ts           # Comparison results queries
│       │   ├── use-timeline.ts              # Timeline data queries
│       │   ├── use-highlights.ts            # Entity highlights queries
│       │   ├── use-tables.ts                # Table data, chart data queries
│       │   ├── use-annotations.ts           # Annotation queries
│       │   ├── use-dashboard.ts             # Dashboard aggregation queries
│       │   ├── use-workspaces.ts            # Workspace list, members queries
│       │   ├── use-notifications.ts         # Notification queries
│       │   └── use-search.ts                # Global search queries
│       │
│       │
│       │ ── PROVIDERS ────────────────────────────────
│       │
│       ├── providers/
│       │   ├── auth-provider.tsx             # Supabase auth context provider
│       │   ├── workspace-provider.tsx        # Workspace context provider
│       │   ├── query-provider.tsx            # TanStack Query provider
│       │   ├── theme-provider.tsx            # Theme (light/dark) provider
│       │   ├── toast-provider.tsx            # Toast notification provider
│       │   └── websocket-provider.tsx        # WebSocket connection provider
│       │
│       │
│       │ ── STYLES ───────────────────────────────────
│       │
│       ├── styles/
│       │   ├── pdf-viewer.css               # PDF.js custom styles
│       │   ├── highlights.css               # Highlight overlay animations
│       │   ├── chat.css                     # Chat-specific styles
│       │   ├── timeline.css                 # Timeline component styles
│       │   ├── kanban.css                   # Kanban board styles
│       │   └── print.css                    # Print-specific styles
│       │
│       │
│       │ ── TESTS ────────────────────────────────────
│       │
│       └── __tests__/
│           ├── setup.ts                     # Test setup (vitest)
│           │
│           ├── unit/
│           │   ├── components/
│           │   │   ├── pdf-viewer.test.tsx
│           │   │   ├── chat-panel.test.tsx
│           │   │   ├── citation-pill.test.tsx
│           │   │   ├── highlight-overlay.test.tsx
│           │   │   ├── upload-zone.test.tsx
│           │   │   ├── risk-panel.test.tsx
│           │   │   ├── compliance-panel.test.tsx
│           │   │   ├── deal-timeline.test.tsx
│           │   │   ├── version-compare-view.test.tsx
│           │   │   ├── section-outline.test.tsx
│           │   │   ├── annotation-thread.test.tsx
│           │   │   └── rule-builder.test.tsx
│           │   │
│           │   ├── hooks/
│           │   │   ├── use-auth.test.ts
│           │   │   ├── use-chat.test.ts
│           │   │   ├── use-sse-stream.test.ts
│           │   │   ├── use-websocket.test.ts
│           │   │   └── use-highlights.test.ts
│           │   │
│           │   ├── stores/
│           │   │   ├── document-store.test.ts
│           │   │   ├── chat-store.test.ts
│           │   │   ├── viewer-store.test.ts
│           │   │   └── highlight-store.test.ts
│           │   │
│           │   └── lib/
│           │       ├── api-client.test.ts
│           │       ├── formatters.test.ts
│           │       └── validators.test.ts
│           │
│           └── e2e/
│               ├── playwright.config.ts
│               ├── auth.spec.ts             # Login, register, logout flows
│               ├── document-upload.spec.ts  # Upload → processing → ready
│               ├── document-viewer.spec.ts  # PDF render, scroll, zoom
│               ├── chat-flow.spec.ts        # Ask question → cited answer → click source
│               ├── highlights.spec.ts       # Toggle entity highlights
│               ├── fix-it-box.spec.ts       # Draw region → OCR result
│               ├── risk-panel.spec.ts       # Risk findings display
│               ├── version-compare.spec.ts  # Side-by-side diff
│               ├── calendar.spec.ts         # Calendar view
│               └── workspace.spec.ts        # Workspace CRUD, member management
│
│
│ ═══════════════════════════════════════════════════════════════
│                    PACKAGES DIRECTORY
│ ═══════════════════════════════════════════════════════════════
│
├── packages/
│   │
│   ├── shared/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   │
│   │   ├── src/
│   │   │   ├── types/
│   │   │   │   ├── index.ts                  # Shared types between frontend + backend
│   │   │   │   ├── document-status.ts        # Document processing statuses enum
│   │   │   │   ├── chunk-types.ts            # Chunk type enum
│   │   │   │   ├── clause-types.ts           # Clause classification enum
│   │   │   │   ├── agent-types.ts            # Agent type enum
│   │   │   │   ├── risk-severity.ts          # Risk severity enum
│   │   │   │   ├── confidence-levels.ts      # Confidence level enum
│   │   │   │   ├── query-intents.ts          # Query intent enum
│   │   │   │   ├── compliance-status.ts      # Compliance PASS/FAIL/REVIEW enum
│   │   │   │   ├── change-types.ts           # Version change classification enum
│   │   │   │   ├── notification-types.ts     # Notification type enum
│   │   │   │   └── roles.ts                  # RBAC roles enum
│   │   │   │
│   │   │   ├── constants/
│   │   │   │   ├── index.ts
│   │   │   │   ├── chunk-sizes.ts            # MIN_CHUNK, MAX_CHUNK, etc.
│   │   │   │   ├── highlight-colors.ts       # Entity type → color mapping
│   │   │   │   ├── file-limits.ts            # Max file size, supported types
│   │   │   │   └── api-routes.ts             # API route constants
│   │   │   │
│   │   │   └── utils/
│   │   │       ├── index.ts
│   │   │       ├── formatters.ts             # Shared formatting utilities
│   │   │       └── validators.ts             # Shared validation rules
│   │   │
│   │   └── __tests__/
│   │       └── types.test.ts
│   │
│   ├── eslint-config/
│   │   ├── package.json
│   │   ├── base.js                           # Base ESLint config
│   │   ├── react.js                          # React-specific rules
│   │   └── python.js                         # Python-specific (ruff proxy)
│   │
│   └── tsconfig/
│       ├── package.json
│       ├── base.json                         # Base TypeScript config
│       ├── nextjs.json                       # Next.js TypeScript config
│       └── react-library.json                # Library TypeScript config
│
│
│ ═══════════════════════════════════════════════════════════════
│                    INFRASTRUCTURE
│ ═══════════════════════════════════════════════════════════════
│
├── infra/
│   │
│   │ ── DOCKER ───────────────────────────────────────
│   │
│   ├── docker/
│   │   ├── api/
│   │   │   ├── Dockerfile                    # Production FastAPI image
│   │   │   ├── Dockerfile.dev                # Dev image (hot reload)
│   │   │   └── entrypoint.sh                 # Startup script (migrations, etc.)
│   │   │
│   │   ├── workers/
│   │   │   ├── Dockerfile                    # Production Celery worker image
│   │   │   ├── Dockerfile.dev                # Dev worker image
│   │   │   ├── entrypoint-ingestion.sh       # Ingestion worker startup
│   │   │   ├── entrypoint-enrichment.sh      # Enrichment worker startup
│   │   │   ├── entrypoint-analysis.sh        # Analysis worker startup
│   │   │   ├── entrypoint-notifications.sh   # Notification worker startup
│   │   │   └── entrypoint-beat.sh            # Celery Beat scheduler startup
│   │   │
│   │   ├── web/
│   │   │   ├── Dockerfile                    # Production Next.js image
│   │   │   ├── Dockerfile.dev                # Dev image (hot reload)
│   │   │   └── nginx.conf                    # Nginx config (if not using Vercel)
│   │   │
│   │   ├── qdrant/
│   │   │   └── config.yaml                   # Qdrant configuration
│   │   │
│   │   ├── elasticsearch/
│   │   │   ├── elasticsearch.yml             # Elasticsearch configuration
│   │   │   └── legal-synonyms.txt            # Custom legal synonym dictionary
│   │   │
│   │   ├── neo4j/
│   │   │   ├── neo4j.conf                    # Neo4j configuration
│   │   │   └── init-scripts/
│   │   │       └── 01-create-constraints.cypher  # Initial constraints + indexes
│   │   │
│   │   ├── redis/
│   │   │   └── redis.conf                    # Redis configuration
│   │   │
│   │   ├── prometheus/
│   │   │   └── prometheus.yml                # Prometheus scrape configuration
│   │   │
│   │   ├── grafana/
│   │   │   ├── provisioning/
│   │   │   │   ├── dashboards/
│   │   │   │   │   ├── dashboard.yml         # Dashboard provisioning config
│   │   │   │   │   ├── system-health.json    # System Health dashboard
│   │   │   │   │   ├── product-metrics.json  # Product Metrics dashboard
│   │   │   │   │   ├── ai-quality.json       
│   │   │   │   │   └── cost-dashboard.json   # Cost tracking dashboard
│   │   │   │   └── datasources/
│   │   │   │       └── datasource.yml        # Prometheus datasource config
│   │   │   └── grafana.ini                   # Grafana configuration
│   │   │
│   │   ├── langfuse/
│   │   │   └── docker-compose.langfuse.yml   # Langfuse self-hosted setup
│   │   │
│   │   ├── flower/
│   │   │   └── flowerconfig.py               # Celery Flower configuration
│   │   │
│   │   └── nginx/
│   │       ├── nginx.conf                    # Reverse proxy configuration
│   │       ├── ssl/
│   │       │   └── .gitkeep                  # SSL certs (not committed)
│   │       └── conf.d/
│   │           ├── api.conf                  # API proxy rules
│   │           ├── web.conf                  # Frontend proxy rules
│   │           └── websocket.conf            # WebSocket proxy rules
│   │
│   │
│   │ ── TERRAFORM (Infrastructure as Code) ───────────
│   │
│   ├── terraform/
│   │   ├── main.tf                           # Root Terraform configuration
│   │   ├── variables.tf                      # Input variables
│   │   ├── outputs.tf                        # Output values
│   │   ├── providers.tf                      # AWS provider configuration
│   │   ├── backend.tf                        # Terraform state backend (S3)
│   │   ├── terraform.tfvars.example          # Example variable values
│   │   │
│   │   ├── environments/
│   │   │   ├── staging/
│   │   │   │   ├── main.tf                   # Staging-specific overrides
│   │   │   │   ├── variables.tf
│   │   │   │   └── terraform.tfvars
│   │   │   └── production/
│   │   │       ├── main.tf                   # Production-specific overrides
│   │   │       ├── variables.tf
│   │   │       └── terraform.tfvars
│   │   │
│   │   └── modules/
│   │       ├── vpc/
│   │       │   ├── main.tf                   # VPC, subnets, security groups
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       ├── ecs/
│   │       │   ├── main.tf                   # ECS cluster, services, task definitions
│   │       │   ├── api-service.tf            # FastAPI ECS service
│   │       │   ├── worker-service.tf         # Celery workers ECS service
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       ├── ec2/
│   │       │   ├── main.tf                   # EC2 instances for stateful services
│   │       │   ├── qdrant.tf                 # Qdrant EC2 instance
│   │       │   ├── elasticsearch.tf          # Elasticsearch EC2 instance
│   │       │   ├── neo4j.tf                  # Neo4j EC2 instance
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       ├── elasticache/
│   │       │   ├── main.tf                   # ElastiCache Redis cluster
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       ├── ecr/
│   │       │   ├── main.tf                   # ECR repositories for Docker images
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       ├── alb/
│   │       │   ├── main.tf                   # Application Load Balancer
│   │       │   ├── listeners.tf              # HTTP/HTTPS listeners
│   │       │   ├── target-groups.tf          # Target groups for services
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       ├── cloudfront/
│   │       │   ├── main.tf                   # CloudFront CDN for frontend
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       ├── route53/
│   │       │   ├── main.tf                   # DNS records
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       ├── acm/
│   │       │   ├── main.tf                   # SSL/TLS certificates
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       ├── iam/
│   │       │   ├── main.tf                   # IAM roles and policies
│   │       │   ├── ecs-execution-role.tf     # ECS task execution role
│   │       │   ├── ecs-task-role.tf          # ECS task role (S3, Secrets Manager)
│   │       │   ├── ci-cd-role.tf             # CI/CD deployment role
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       ├── secrets-manager/
│   │       │   ├── main.tf                   # AWS Secrets Manager secrets
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       ├── s3/
│   │       │   ├── main.tf                   # S3 buckets (Terraform state, backups)
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       ├── cloudwatch/
│   │       │   ├── main.tf                   # CloudWatch log groups, alarms
│   │       │   ├── alarms.tf                 # Alert rules (CPU, memory, errors)
│   │       │   ├── variables.tf
│   │       │   └── outputs.tf
│   │       │
│   │       └── monitoring/
│   │           ├── main.tf                   # Prometheus + Grafana EC2 instances
│   │           ├── variables.tf
│   │           └── outputs.tf
│   │
│   │
│   │ ── CI/CD (GitHub Actions) ───────────────────────
│   │
│   ├── .github/
│   │   ├── workflows/
│   │   │   │
│   │   │   ├── pr-checks.yml                # On PR: lint, type check, unit tests
│   │   │   │   # Triggers: pull_request to main
│   │   │   │   # Steps:
│   │   │   │   #   - Backend: ruff lint, mypy, pytest (unit)
│   │   │   │   #   - Frontend: eslint, tsc, vitest
│   │   │   │   #   - Docker build check (build succeeds)
│   │   │   │
│   │   │   ├── staging-deploy.yml            # On merge to main: deploy to staging
│   │   │   │   # Triggers: push to main
│   │   │   │   # Steps:
│   │   │   │   #   - Run all tests (unit + integration)
│   │   │   │   #   - Build Docker images
│   │   │   │   #   - Push to ECR
│   │   │   │   #   - Run Alembic migrations on staging DB
│   │   │   │   #   - Deploy backend to staging ECS
│   │   │   │   #   - Deploy workers to staging ECS
│   │   │   │   #   - Deploy frontend to staging (Vercel preview)
│   │   │   │   #   - Run smoke tests against staging
│   │   │   │   #   - Notify Slack on success/failure
│   │   │   │
│   │   │   ├── production-deploy.yml         # Manual: deploy to production
│   │   │   │   # Triggers: workflow_dispatch (manual)
│   │   │   │   # Steps:
│   │   │   │   #   - Confirm staging smoke tests pass
│   │   │   │   #   - Run Alembic migrations on production DB
│   │   │   │   #   - Deploy backend to production ECS
│   │   │   │   #   - Deploy workers to production ECS
│   │   │   │   #   - Deploy frontend to production (Vercel)
│   │   │   │   #   - Run production smoke tests
│   │   │   │   #   - Notify team on success/failure
│   │   │   │
│   │   │   ├── e2e-tests.yml                 # Scheduled: full E2E test suite
│   │   │   │   # Triggers: schedule (nightly) + manual
│   │   │   │   # Steps:
│   │   │   │   #   - Spin up test environment
│   │   │   │   #   - Run Playwright E2E tests
│   │   │   │   #   - Run evaluation suite (RAG accuracy)
│   │   │   │   #   - Generate test report
│   │   │   │   #   - Upload artifacts
│   │   │   │
│   │   │   ├── security-scan.yml             # Scheduled: security scanning
│   │   │   │   # Triggers: schedule (weekly) + PR
│   │   │   │   # Steps:
│   │   │   │   #   - Dependency vulnerability scan (pip-audit, npm audit)
│   │   │   │   #   - Docker image scan (Trivy)
│   │   │   │   #   - SAST scan (Bandit for Python, ESLint security rules)
│   │   │   │   #   - Secret scan (TruffleHog)
│   │   │   │
│   │   │   ├── dependency-update.yml         # Scheduled: dependency updates
│   │   │   │   # Triggers: schedule (weekly)
│   │   │   │   # Steps:
│   │   │   │   #   - Check for dependency updates
│   │   │   │   #   - Create PR with updates
│   │   │   │   #   - Run tests against updates
│   │   │   │
│   │   │   └── evaluation.yml                # Manual: run RAG evaluation suite
│   │   │       # Triggers: workflow_dispatch
│   │   │       # Steps:
│   │   │       #   - Run 200-question RAG accuracy eval
│   │   │       #   - Run citation accuracy eval
│   │   │       #   - Run agent accuracy eval
│   │   │       #   - Generate evaluation report
│   │   │       #   - Post results to Slack
│   │   │
│   │   ├── PULL_REQUEST_TEMPLATE.md
│   │   ├── ISSUE_TEMPLATE/
│   │   │   ├── bug_report.md
│   │   │   ├── feature_request.md
│   │   │   └── task.md
│   │   │
│   │   └── CODEOWNERS                        # Code ownership for review routing
│   │
│   │
│   │ ── KUBERNETES (Future Scale — Optional) ─────────
│   │
│   └── k8s/
│       ├── README.md                         # "Use when scaling beyond single ECS"
│       ├── namespace.yaml
│       ├── api/
│       │   ├── deployment.yaml
│       │   ├── service.yaml
│       │   └── hpa.yaml                      # Horizontal Pod Autoscaler
│       ├── workers/
│       │   ├── deployment-ingestion.yaml
│       │   ├── deployment-enrichment.yaml
│       │   ├── deployment-analysis.yaml
│       │   └── hpa.yaml
│       ├── web/
│       │   ├── deployment.yaml
│       │   └── service.yaml
│       └── ingress/
│           └── ingress.yaml
│
│
│ ═══════════════════════════════════════════════════════════════
│                    SCRIPTS & TOOLING
│ ═══════════════════════════════════════════════════════════════
│
├── scripts/
│   │
│   │ ── Development Scripts ──
│   ├── dev/
│   │   ├── setup.sh                          # First-time dev environment setup
│   │   ├── reset-db.sh                       # Reset local database + re-run migrations
│   │   ├── seed-data.sh                      # Seed database with test data
│   │   ├── generate-types.sh                 # Generate Supabase types for frontend
│   │   ├── start-services.sh                 # Start all local Docker services
│   │   ├── stop-services.sh                  # Stop all local Docker services
│   │   ├── logs.sh                           # Tail logs from all services
│   │   ├── test-upload.sh                    # Upload a test document via API
│   │   └── warm-models.sh                    # Pre-load ML models into worker memory
│   │
│   │ ── Database Scripts ──
│   ├── db/
│   │   ├── create-migration.sh               # Create new Alembic migration
│   │   ├── run-migrations.sh                 # Run pending migrations
│   │   ├── rollback-migration.sh             # Rollback last migration
│   │   ├── export-schema.sh                  # Export current DB schema
│   │   ├── backup-production.sh              # Manual production backup
│   │   ├── restore-to-staging.sh             # Restore production backup to staging
│   │   └── seed/
│   │       ├── seed_users.py                 # Seed test users
│   │       ├── seed_workspaces.py            # Seed test workspaces
│   │       ├── seed_documents.py             # Seed test documents
│   │       ├── seed_compliance_rules.py      # Seed sample compliance rules
│   │       └── seed_all.py                   # Run all seed scripts
│   │
│   │ ── Deployment Scripts ──
│   ├── deploy/
│   │   ├── deploy-staging.sh                 # Deploy to staging (manual)
│   │   ├── deploy-production.sh              # Deploy to production (manual)
│   │   ├── rollback-production.sh            # Rollback production deployment
│   │   ├── verify-deployment.sh              # Run smoke tests against deployment
│   │   ├── rotate-secrets.sh                 # Rotate API keys and secrets
│   │   └── scale-workers.sh                  # Scale Celery workers up/down
│   │
│   │ ── Data Scripts ──
│   ├── data/
│   │   ├── rebuild-qdrant-index.py           # Rebuild Qdrant from PostgreSQL
│   │   ├── rebuild-elasticsearch-index.py    # Rebuild ES from PostgreSQL
│   │   ├── rebuild-neo4j-graph.py            # Rebuild Neo4j from PostgreSQL
│   │   ├── rebuild-all-indexes.py            # Rebuild all indexes from PG (disaster recovery)
│   │   ├── re-embed-chunks.py               # Re-embed all chunks (model upgrade)
│   │   ├── re-enrich-chunks.py              # Re-run enrichment on all chunks
│   │   ├── export-evaluation-data.py         # Export data for evaluation dataset
│   │   ├── import-legal-synonyms.py          # Import legal synonym dictionary to ES
│   │   └── migrate-vector-collection.py      # Migrate Qdrant collection (dim change)
│   │
│   │ ── Evaluation Scripts ──
│   ├── evaluation/
│   │   ├── run-rag-eval.py                   # Execute RAG accuracy evaluation
│   │   ├── run-citation-eval.py              # Execute citation accuracy evaluation
│   │   ├── run-agent-eval.py                 # Execute agent accuracy evaluation
│   │   ├── run-latency-benchmark.py          # Execute latency benchmarks
│   │   ├── run-cost-benchmark.py             # Execute cost analysis
│   │   ├── generate-eval-report.py           # Generate evaluation report (HTML/PDF)
│   │   └── compare-eval-runs.py              # Compare two evaluation runs
│   │
│   │ ── Monitoring Scripts ──
│   ├── monitoring/
│   │   ├── check-health.sh                   # Quick health check all services
│   │   ├── check-costs.py                    # Check current LLM API costs
│   │   ├── check-queue-depth.sh              # Check Celery queue depths
│   │   ├── check-index-sizes.py              # Check Qdrant/ES/Neo4j index sizes
│   │   ├── generate-cost-report.py           # Weekly cost report
│   │   └── audit-log-export.py               # Export audit log for compliance
│   │
│   │ ── One-time Setup Scripts ──
│   └── setup/
│       ├── init-supabase.sh                  # Initialize Supabase project
│       ├── init-qdrant-collections.py        # Create Qdrant collections + indexes
│       ├── init-elasticsearch-index.py       # Create ES index with mapping
│       ├── init-neo4j-schema.py              # Create Neo4j constraints + indexes
│       ├── init-redis-config.sh              # Configure Redis databases
│       ├── init-langfuse.sh                  # Initialize Langfuse project
│       ├── init-sentry.sh                    # Initialize Sentry projects
│       ├── init-grafana-dashboards.sh        # Import Grafana dashboards
│       ├── verify-all-connections.py         # Verify all service connections
│       └── generate-api-keys.sh              # Generate initial API keys
│
│
│ ═══════════════════════════════════════════════════════════════
│                    DOCUMENTATION
│ ═══════════════════════════════════════════════════════════════
│
├── docs/
│   │
│   │ ── Architecture Docs ──
│   ├── architecture/
│   │   ├── system-overview.md                # High-level architecture overview
│   │   ├── layer-1-ingestion.md              # Layer 1 detailed design
│   │   ├── layer-2-parsing.md                # Layer 2 detailed design
│   │   ├── layer-3-chunking.md               # Layer 3 detailed design
│   │   ├── layer-4-enrichment.md             # Layer 4 detailed design
│   │   ├── layer-5-embedding.md              # Layer 5 detailed design
│   │   ├── layer-6-query.md                  # Layer 6 detailed design
│   │   ├── layer-7-retrieval.md              # Layer 7 detailed design
│   │   ├── layer-8-reranking.md              # Layer 8 detailed design
│   │   ├── layer-9-generation.md             # Layer 9 detailed design
│   │   ├── layer-10-validation.md            # Layer 10 detailed design
│   │   ├── layer-11-agents.md                # Layer 11 detailed design
│   │   ├── data-flow-diagrams.md             # End-to-end data flow
│   │   ├── storage-design.md                 # Storage architecture
│   │   └── decision-log.md                   # Architecture Decision Records (ADRs)
│   │
│   │ ── API Docs ──
│   ├── api/
│   │   ├── README.md                         # API documentation overview
│   │   ├── authentication.md                 # Auth flow documentation
│   │   ├── endpoints.md                      # Endpoint reference (links to OpenAPI)
│   │   ├── websocket-events.md               # WebSocket event documentation
│   │   ├── sse-streaming.md                  # SSE streaming protocol documentation
│   │   ├── error-codes.md                    # Error code reference
│   │   ├── rate-limits.md                    # Rate limiting documentation
│   │   └── pagination.md                     # Pagination conventions
│   │
│   │ ── Development Docs ──
│   ├── development/
│   │   ├── getting-started.md                # Dev environment setup guide
│   │   ├── local-development.md              # How to run locally
│   │   ├── coding-standards.md               # Code style, conventions, patterns
│   │   ├── testing-guide.md                  # How to write and run tests
│   │   ├── adding-an-agent.md                # Guide: how to create a new agent
│   │   ├── adding-an-enrichment-step.md      # Guide: how to add enrichment
│   │   ├── adding-a-feature.md               # Guide: end-to-end feature development
│   │   ├── prompt-engineering.md             # Prompt design guidelines
│   │   ├── database-migrations.md            # Migration workflow
│   │   └── troubleshooting.md                # Common issues and solutions
│   │
│   │ ── Operations Docs ──
│   ├── operations/
│   │   ├── deployment-runbook.md             # Step-by-step deployment guide
│   │   ├── rollback-runbook.md               # Rollback procedures
│   │   ├── incident-response.md              # Incident response playbook
│   │   ├── disaster-recovery.md              # Disaster recovery plan
│   │   ├── monitoring-guide.md               # Monitoring dashboards guide
│   │   ├── alerting-guide.md                 # Alert rules and response actions
│   │   ├── scaling-guide.md                  # How to scale each service
│   │   ├── backup-restore.md                 # Backup and restore procedures
│   │   ├── cost-management.md                # LLM and infrastructure cost management
│   │   └── on-call-guide.md                  # On-call rotation and responsibilities
│   │
│   │ ── User Docs ──
│   ├── user-guide/
│   │   ├── getting-started.md                # User onboarding guide
│   │   ├── uploading-documents.md            # How to upload and manage documents
│   │   ├── asking-questions.md               # How to use document Q&A
│   │   ├── understanding-citations.md        # How citations and click-to-source work
│   │   ├── risk-analysis.md                  # Understanding risk analysis results
│   │   ├── compliance-rules.md               # Setting up custom compliance rules
│   │   ├── version-comparison.md             # How to compare document versions
│   │   ├── deal-timeline.md                  # Understanding the deal timeline
│   │   ├── calendar.md                       # Using the Smart Renewal Calendar
│   │   ├── collaboration.md                  # Comments, annotations, @mentions
│   │   ├── exports.md                        # Exporting reports
│   │   ├── workspace-management.md           # Managing workspaces and members
│   │   ├── integrations.md                   # Slack integration setup
│   │   ├── keyboard-shortcuts.md             # All keyboard shortcuts
│   │   └── faq.md                            # Frequently asked questions
│   │
│   │ ── Security Docs ──
│   ├── security/
│   │   ├── security-overview.md              # Security architecture overview
│   │   ├── data-handling.md                  # How data is handled (PII, encryption)
│   │   ├── pii-policy.md                     # PII detection and redaction policy
│   │   ├── prompt-injection-protection.md    # Prompt injection mitigation
│   │   ├── rbac-model.md                     # Role-based access control model
│   │   ├── audit-trail.md                    # Audit trail documentation
│   │   ├── compliance-certifications.md      # SOC2, GDPR readiness
│   │   └── vulnerability-disclosure.md       # Responsible disclosure policy
│   │
│   │ ── Evaluation Docs ──
│   ├── evaluation/
│   │   ├── evaluation-framework.md           # How we evaluate RAG quality
│   │   ├── evaluation-datasets.md            # Dataset descriptions
│   │   ├── metrics-definitions.md            # Metric definitions and targets
│   │   ├── baseline-results.md               # Initial baseline evaluation results
│   │   └── improvement-log.md                # Log of accuracy improvements over time
│   │
│   │ ── Legal Docs ──
│   └── legal/
│       ├── terms-of-service.md               # Terms of service draft
│       ├── privacy-policy.md                 # Privacy policy draft
│       ├── ai-disclaimer.md                  # AI disclaimer language
│       ├── data-processing-agreement.md      # DPA template for enterprise
│       └── acceptable-use-policy.md          # Acceptable use policy
│
│
│ ═══════════════════════════════════════════════════════════════
│                    ML MODELS & DATA
│ ═══════════════════════════════════════════════════════════════
│
├── models/
│   ├── README.md                             # Model management documentation
│   ├── .gitkeep                              # Models downloaded at runtime, not committed
│   │
│   ├── splade/                               # SPLADE v3 model files (downloaded)
│   │   └── .gitkeep
│   │
│   ├── spacy/                                # spaCy en_core_web_trf (downloaded)
│   │   └── .gitkeep
│   │
│   └── download_models.py                    # Script to download all required models
│
│
│ ═══════════════════════════════════════════════════════════════
│                    PROMPT LIBRARY
│ ═══════════════════════════════════════════════════════════════
│
├── prompts/
│   ├── README.md                             # Prompt versioning and management guide
│   │
│   ├── system/
│   │   ├── document_qa_v1.txt                # System prompt for document Q&A
│   │   ├── document_qa_v2.txt                # Iterated version
│   │   └── multi_doc_qa_v1.txt               # System prompt for multi-doc Q&A
│   │
│   ├── enrichment/
│   │   ├── contextual_prepend_v1.txt         # Contextual prepend generation prompt
│   │   ├── obligation_extraction_v1.txt      # Obligation extraction prompt
│   │   ├── clause_classification_v1.txt      # Clause classification prompt
│   │   └── party_resolution_v1.txt           # Party resolution prompt
│   │
│   ├── query/
│   │   ├── intent_classification_v1.txt      # Intent classification few-shot prompt
│   │   ├── query_decomposition_v1.txt        # Query decomposition prompt
│   │   ├── hyde_generation_v1.txt            # HyDE hypothetical passage prompt
│   │   └── query_rewrite_v1.txt              # Follow-up query rewrite prompt
│   │
│   ├── validation/
│   │   ├── quote_verification_v1.txt         # Quote verification prompt
│   │   ├── claim_detection_v1.txt            # Uncited claim detection prompt
│   │   └── contradiction_check_v1.txt        # Contradiction detection prompt
│   │
│   ├── agents/
│   │   ├── risk_analysis/
│   │   │   ├── analyze_category_v1.txt       # Per-category risk analysis prompt
│   │   │   ├── severity_scoring_v1.txt       # Severity scoring prompt
│   │   │   └── summary_generation_v1.txt     # Executive summary prompt
│   │   │
│   │   ├── vagueness/
│   │   │   └── context_scoring_v1.txt        # Context-based vagueness severity
│   │   │
│   │   ├── deadlines/
│   │   │   └── date_classification_v1.txt    # Date type classification prompt
│   │   │
│   │   ├── compliance/
│   │   │   └── rule_evaluation_v1.txt        # Rule evaluation prompt
│   │   │
│   │   ├── loophole/
│   │   │   ├── candidate_generation_v1.txt   # Loophole candidate generation prompt
│   │   │   └── plausibility_check_v1.txt     # Plausibility verification prompt
│   │   │
│   │   ├── comparison/
│   │   │   ├── pair_comparison_v1.txt        # Clause pair comparison prompt
│   │   │   └── summary_v1.txt                # Comparison summary prompt
│   │   │
│   │   └── law_scanner/
│   │       └── impact_assessment_v1.txt      # Regulation impact assessment prompt
│   │
│   └── features/
│       ├── change_classification_v1.txt      # Version change classification prompt
│       └── anomaly_explanation_v1.txt        # Table anomaly explanation prompt
│
│
│ ═══════════════════════════════════════════════════════════════
│                    CONFIGURATION FILES
│ ═══════════════════════════════════════════════════════════════
│
├── config/
│   │
│   ├── legal_synonyms.json                   # Legal synonym dictionary
│   │   # {
│   │   #   "indemnify": ["hold harmless", "defend", "save harmless"],
│   │   #   "terminate": ["cancel", "rescind", "end"],
│   │   #   "liability": ["exposure", "obligation", "responsibility"],
│   │   #   ...
│   │   # }
│   │
│   ├── vague_patterns.json                   # Vagueness scanner pattern library
│   │   # {
│   │   #   "reasonable efforts": {
│   │   #     "regex": "\\breasonable\\s+efforts?\\b",
│   │   #     "explanation": "Lower standard than 'best efforts'...",
│   │   #     "default_severity": "medium",
│   │   #     "suggested_alternative": "specific performance metrics"
│   │   #   },
│   │   #   ...
│   │   # }
│   │
│   ├── section_patterns.json                 # Section detection regex patterns
│   │   # {
│   │   #   "level_1": ["ARTICLE\\s+[IVXLCDM]+", "ARTICLE\\s+\\d+", ...],
│   │   #   "level_2": ["Section\\s+\\d+\\.\\d+", ...],
│   │   #   "level_3": ["\\([a-z]\\)", "\\(\\d+\\)", ...],
│   │   #   ...
│   │   # }
│   │
│   ├── document_type_patterns.json           # Document type detection patterns
│   │   # {
│   │   #   "nda": ["non-disclosure", "confidentiality agreement", ...],
│   │   #   "msa": ["master service agreement", "master services", ...],
│   │   #   ...
│   │   # }
│   │
│   ├── clause_type_examples.json             # Few-shot examples for clause classification
│   │   # {
│   │   #   "payment": ["The Client shall pay...", ...],
│   │   #   "indemnification": ["The Vendor shall indemnify...", ...],
│   │   #   ...
│   │   # }
│   │
│   ├── compliance_rule_templates.json        # Pre-built compliance rule templates
│   │   # {
│   │   #   "standard_rules": [
│   │   #     {"name": "Liability cap required", "clause_type": "liability", ...},
│   │   #     ...
│   │   #   ]
│   │   # }
│   │
│   ├── risk_patterns.json                    # Known risk patterns and indicators
│   │   # {
│   │   #   "unlimited_liability": {
│   │   #     "indicators": ["no limitation", "unlimited", ...],
│   │   #     "severity": "critical",
│   │   #     "explanation": "..."
│   │   #   },
│   │   #   ...
│   │   # }
│   │
│   ├── attachment_patterns.json              # Exhibit/Schedule reference patterns
│   │   # {
│   │   #   "patterns": [
│   │   #     "Exhibit\\s+[A-Z]",
│   │   #     "Schedule\\s+\\d+",
│   │   #     ...
│   │   #   ]
│   │   # }
│   │
│   ├── entity_type_colors.json               # Entity type → highlight color mapping
│   │   # {
│   │   #   "money": "#22c55e",
│   │   #   "date": "#3b82f6",
│   │   #   "party": "#a855f7",
│   │   #   "section_ref": "#f97316",
│   │   #   "pii": "#ef4444"
│   │   # }
│   │
│   ├── suggested_questions.json              # Suggested questions by document type
│   │   # {
│   │   #   "nda": [
│   │   #     "What information is considered confidential?",
│   │   #     "How long does the confidentiality obligation last?",
│   │   #     ...
│   │   #   ],
│   │   #   "msa": [...],
│   │   #   ...
│   │   # }
│   │
│   └── model_config.json                     # Model selection and configuration
│       # {
│       #   "embedding": {
│       #     "primary": "voyage-law-2",
│       #     "fallback": "text-embedding-3-large",
│       #     "dimensions": 1024
│       #   },
│       #   "generation": {
│       #     "fast": "gpt-4o-mini",
│       #     "standard": "gpt-4o",
│       #     "large_context": "claude-3-5-sonnet-20241022"
│       #   },
│       #   "reranking": {
│       #     "primary": "jina-reranker-v2-base-multilingual",
│       #     "first_stage": "splade-v3"
│       #   }
│       # }
│
│
│ ═══════════════════════════════════════════════════════════════
│                    ROOT CONFIGURATION FILES
│ ═══════════════════════════════════════════════════════════════
│
├── .husky/                                   # Git hooks
│   ├── pre-commit                            # Run lint-staged on commit
│   └── commit-msg                            # Validate commit message format
│
├── .vscode/
│   ├── settings.json                         # Shared VS Code settings
│   ├── extensions.json                       # Recommended extensions
│   └── launch.json                           # Debug configurations
│
├── .editorconfig                             # Editor configuration
├── .dockerignore                             # Docker ignore rules
├── .prettierrc                               # Prettier configuration
├── .eslintrc.json                            # Root ESLint configuration
├── commitlint.config.js                      # Commit message convention rules
├── lint-staged.config.js                     # Pre-commit lint rules
│
│
│ ═══════════════════════════════════════════════════════════════
│                    CHANGELOG & VERSIONING
│ ═══════════════════════════════════════════════════════════════
│
├── CHANGELOG.md                              # Version history and release notes
├── CONTRIBUTING.md                           # Contributing guidelines
├── SECURITY.md                               # Security policy
└── CODE_OF_CONDUCT.md                        # Code of conduct