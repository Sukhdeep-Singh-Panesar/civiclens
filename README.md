# CivicLens

**AI-Powered Public Infrastructure Intelligence**

CivicLens is a proposed AI-powered platform designed to make public infrastructure information more accessible, transparent, and understandable.

Initially focused on Winnipeg, Manitoba, CivicLens aims to transform scattered government documents and public records into structured, evidence-backed insights about infrastructure projects, spending, timelines, and decisions.

**Project Status: Planning & Research**

## The Problem

Information about public infrastructure projects is often distributed across council documents, government reports, budget announcements, and open-data portals.

Tracking changes in project costs, deadlines, and commitments can be difficult and time-consuming for residents.

CivicLens aims to address this challenge through artificial intelligence and automated document processing.

## Project Vision

- Collect and process publicly available government documents.
- Extract project names, budgets, deadlines, and decisions.
- Connect related information across multiple documents.
- Detect changes in project costs, timelines, and commitments.
- Generate source-linked project timelines.
- Make public infrastructure information easier to explore and understand.

## Planned Features

| Feature | Description |
| --- | --- |
| Document Ingestion | Collect and process public records and government reports. |
| AI Information Extraction | Extract structured information from unstructured documents. |
| Project Tracking | Organize infrastructure projects into chronological timelines. |
| Change Detection | Identify changes in budgets, schedules, and commitments. |
| Semantic Search | Discover relevant information using natural language queries. |
| Evidence-Backed AI | Generate answers supported by original source documents. |
| Interactive Dashboard | Visualize project progress, spending, and timelines. |
| Notifications | Notify residents about significant project updates. |

## Proposed Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js, TypeScript, Tailwind CSS, shadcn/ui |
| Backend | Python, FastAPI |
| Database | PostgreSQL, pgvector, SQLAlchemy |
| Artificial Intelligence | OpenAI API, NLP, Embeddings, Structured Outputs, RAG |
| Document Processing | PyMuPDF, Beautiful Soup, pandas |
| Data Matching | RapidFuzz |
| Data Visualization | Recharts |
| Background Processing | Redis, RQ |
| Testing | pytest, Playwright |
| Infrastructure | Docker, GitHub Actions |
| Deployment | Vercel, Railway |

The technology stack is preliminary and may evolve during development.

## Proposed Architecture

```mermaid
flowchart TD
    A[Public Government Documents] --> B[Document Ingestion]
    B --> C[Text Extraction and Processing]
    C --> D[AI Information Extraction]
    D --> E[Entity Matching and Change Detection]
    E --> F[PostgreSQL and pgvector]
    F --> G[FastAPI Backend]
    G --> H[Next.js Dashboard]
    F --> I[RAG and Semantic Search]
    I --> G
```

## Planned Data Sources

- City of Winnipeg Open Data Portal
- Public council meeting records
- Municipal budget documents
- Infrastructure project reports
- Government announcements

## Development Roadmap

- [ ] Project research and requirements
- [ ] System architecture and database design
- [ ] UI/UX design
- [ ] Document ingestion pipeline
- [ ] AI-powered structured information extraction
- [ ] Entity matching and change detection
- [ ] Vector search and RAG
- [ ] Backend API development
- [ ] Interactive frontend dashboard
- [ ] AI accuracy evaluation and automated testing
- [ ] Cloud deployment

## Learning Objectives

CivicLens is designed as a practical software engineering and artificial intelligence learning project, with an emphasis on:

- Artificial intelligence and natural language processing
- Retrieval-Augmented Generation (RAG)
- Vector databases and semantic search
- Data engineering and document processing
- Backend architecture and API development
- AI accuracy evaluation
- Full-stack software engineering
- Cloud infrastructure and deployment

## Responsible AI

CivicLens aims to prioritize factual accuracy, source attribution, transparency, and responsible use of public data.

AI-generated information will require verification against original documents. The platform will not present unverified AI-generated claims as established facts.

## Disclaimer

CivicLens is an independent project and is not affiliated with the City of Winnipeg or any government organization.

The project is currently in the planning and research stage. The described features and architecture represent proposed functionality, not completed implementations.

## Author

**Sukhdeep Singh Panesar**

Applied Computer Science | Software Engineering | Artificial Intelligence

---

*Making public infrastructure information more accessible through artificial intelligence.*
