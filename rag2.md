# Enterprise RAG System: Architecture, Technology Stack and Development Roadmap

An enterprise RAG (Retrieval-Augmented Generation) system is essentially an **AI-powered enterprise knowledge infrastructure**. It connects large language models with an organization's internal documents, databases, knowledge bases and business systems, allowing employees to obtain answers based on authorized, up-to-date enterprise information.

Following our previous discussion about deploying LLMs for an organization of 10–100 employees, I would recommend building an independent enterprise RAG platform rather than simply deploying an LLM with a chatbot interface.

You can also build the core business platform using your preferred Java technology stack while using Python for specialized AI services.

---

# 1. Enterprise RAG system objectives

A mature enterprise RAG system should support the following capabilities.

| Capability | Example |
|---|---|
| Enterprise knowledge Q&A | Ask questions about company policies |
| Document retrieval | Find historical contracts and reports |
| Document analysis | Summarize a 100-page technical document |
| Cross-document analysis | Compare multiple supplier contracts |
| Technical assistance | Retrieve internal engineering documentation |
| Employee onboarding | Answer questions from new employees |
| Customer support | Retrieve product manuals and solutions |
| AI coding assistance | Retrieve internal APIs and coding standards |
| Business data querying | Query authorized ERP or CRM information |
| Multilingual retrieval | Search Chinese documents using English questions |
| Source citations | Show the original document and page number |
| Access control | Prevent unauthorized access to confidential documents |
| Knowledge management | Upload, classify, update and archive documents |
| Audit management | Record employee queries and document access |

The fundamental difference between personal RAG and enterprise RAG is that enterprise RAG must treat **security, permissions, knowledge governance, reliability and retrieval accuracy as core requirements**.

# 2. Overall system architecture

I recommend a layered architecture with an independent AI processing layer.

```text
                    Enterprise Employees
                             │
                Web / Mobile / Internal Portal
                             │
                  Nginx / API Gateway
                             │
┌────────────────────────────────────────────────────┐
│              Enterprise Application Layer          │
│                                                    │
│  Authentication       User Management              │
│  Knowledge Management Document Management          │
│  AI Conversation      Permission Management        │
│  Administration       Audit Management             │
│                                                    │
│                Java / Spring Boot                  │
└─────────────────────────┬──────────────────────────┘
                          │
┌─────────────────────────▼──────────────────────────┐
│                  RAG Engine                        │
│                                                    │
│  Query Understanding    Query Rewriting            │
│  Hybrid Retrieval       Metadata Filtering         │
│  Reranking              Context Assembly           │
│  Prompt Management      Citation Generation        │
│                                                    │
│              Python / FastAPI                      │
└────────────┬───────────────────────────┬───────────┘
             │                           │
┌────────────▼─────────────┐  ┌──────────▼───────────┐
│     Retrieval Layer      │  │   Model Serving      │
│                          │  │                      │
│ Vector Search            │  │ LLM                  │
│ Full-text Search         │  │ Embedding Model      │
│ Metadata Search          │  │ Reranking Model      │
│                          │  │                      │
│ Qdrant / OpenSearch      │  │ vLLM / Model API     │
└────────────┬─────────────┘  └──────────────────────┘
             │
┌────────────▼───────────────────────────────────────┐
│                    Data Layer                      │
│                                                    │
│ PostgreSQL / MySQL    Redis     Object Storage     │
│                                                    │
│ Documents     Metadata     Permissions     Logs    │
└─────────────────────────┬──────────────────────────┘
                          │
┌─────────────────────────▼──────────────────────────┐
│             Knowledge Ingestion Pipeline           │
│                                                    │
│ Data Connectors → Parsing → Cleaning → Chunking    │
│ → Metadata → Embedding → Indexing → Validation     │
└─────────────────────────┬──────────────────────────┘
                          │
                 Enterprise Data Sources

   PDF / Word / Excel / Email / Wiki / ERP / CRM
       File Servers / Source Code / Databases
```

The Java application handles enterprise business logic, while the Python AI service handles retrieval and model-related processing. This separation allows you to upgrade AI models and retrieval algorithms without rebuilding the entire business system.

# 3. How enterprise RAG works

An enterprise RAG system has two fundamental workflows.

## 3.1 Knowledge ingestion pipeline

This workflow converts enterprise information into searchable knowledge.

```text
Original document
       ↓
File security inspection
       ↓
Document parsing / OCR
       ↓
Text and structure extraction
       ↓
Data cleaning
       ↓
Document classification
       ↓
Chunking
       ↓
Metadata and permission assignment
       ↓
Embedding generation
       ↓
Vector and full-text indexing
       ↓
Quality validation
       ↓
Knowledge available for retrieval
```

For example, an employee uploads a 200-page employee handbook.

The system extracts its chapters, paragraphs, tables and page numbers, divides the content into meaningful sections, generates vector embeddings and stores the searchable content together with its permissions and source information.

## 3.2 Question-answering pipeline

When an employee asks:

> How many days of annual leave can an employee with five years of service receive?

The system performs the following processing:

```text
Employee question
       ↓
Authentication and permission resolution
       ↓
Question understanding and rewriting
       ↓
Generate query embedding
       ↓
Permission-filtered hybrid retrieval
       ↓
Retrieve candidate document chunks
       ↓
Rerank candidates
       ↓
Assemble relevant context
       ↓
Send question and context to LLM
       ↓
Generate answer with citations
       ↓
Validate citations and record audit log
       ↓
Return answer to employee
```

The LLM does not need to memorize the employee handbook. It generates an answer based on the retrieved information.

# 4. Recommended technology stack

Considering your Java backend development background, I recommend the following stack.

| Layer | Recommended technology | Alternatives |
|---|---|---|
| Frontend | Vue 3 + TypeScript | React |
| UI components | Element Plus | Ant Design |
| Business backend | Spring Boot 3.x/4.x | Django, NestJS |
| Java version | Java 21 LTS | Java 25 LTS |
| AI integration | Spring AI | LangChain4j |
| RAG processing | Python + FastAPI | Java-only implementation |
| RAG framework | LlamaIndex or Haystack | LangChain, custom pipeline |
| Authentication | Keycloak | Existing enterprise identity provider |
| Relational database | PostgreSQL | MySQL |
| Vector database | Qdrant | pgvector, Milvus |
| Full-text search | OpenSearch | Elasticsearch |
| Cache | Redis | Valkey |
| Object storage | S3-compatible storage | Enterprise NAS |
| Message queue | RabbitMQ | Kafka |
| Document parsing | Apache Tika + Docling | Unstructured |
| OCR | PaddleOCR | Tesseract |
| LLM serving | vLLM | SGLang, llama.cpp |
| Reverse proxy | Nginx | Traefik |
| Monitoring | Prometheus + Grafana | OpenTelemetry-based platforms |
| AI observability | Langfuse | Phoenix |
| Deployment | Linux + Docker Compose | Kubernetes |
| CI/CD | GitLab CI | Jenkins, GitHub Actions |

### Important framework resources

| Technology | Official resource |
|---|---|
| Spring AI | [Documentation](https://docs.spring.io/spring-ai/reference/?utm_source=chatgpt.com) |
| LangChain4j | [Documentation](https://docs.langchain4j.dev/?utm_source=chatgpt.com) |
| LlamaIndex | [Official website](https://www.llamaindex.ai/?utm_source=chatgpt.com) |
| Haystack | [Official website](https://haystack.deepset.ai/?utm_source=chatgpt.com) |
| Qdrant | [Documentation](https://qdrant.tech/documentation/?utm_source=chatgpt.com) |
| OpenSearch | [Official website](https://opensearch.org/?utm_source=chatgpt.com) |
| vLLM | [Documentation](https://docs.vllm.ai/?utm_source=chatgpt.com) |
| Docling | [Official repository](https://github.com/docling-project/docling?utm_source=chatgpt.com) |
| Langfuse | [Official website](https://langfuse.com/?utm_source=chatgpt.com) |

You do not need to deploy every component in the first release. PostgreSQL with pgvector and PostgreSQL full-text search can significantly simplify the initial architecture.

# 5. Three approaches to building enterprise RAG

There are three mainstream implementation approaches.

| Characteristic | Existing RAG platform | Java-native development | Java + Python development |
|---|---|---|---|
| Development speed | Very fast | Medium | Medium |
| Customization | Medium | High | Very high |
| AI ecosystem | High | Medium | Very high |
| Enterprise integration | Medium | Very high | Very high |
| Maintenance complexity | Low–medium | Medium | High |
| Learning value | Medium | High | Very high |
| Suitable for | Rapid adoption | Java enterprises | Customized AI platforms |

## Approach A: Existing open-source RAG platforms

| Platform | Main advantage |
|---|---|
| [Dify](https://dify.ai/?utm_source=chatgpt.com) | Visual AI application and workflow development |
| [RAGFlow](https://github.com/infiniflow/ragflow?utm_source=chatgpt.com) | Document parsing and knowledge retrieval |
| [AnythingLLM](https://anythingllm.com/?utm_source=chatgpt.com) | Relatively simple knowledge workspace deployment |
| [Open WebUI](https://github.com/open-webui/open-webui?utm_source=chatgpt.com) | Self-hosted AI conversation interface |
| [Onyx](https://github.com/onyx-dot-app/onyx?utm_source=chatgpt.com) | Enterprise search and knowledge connectors |
| [FastGPT](https://github.com/labring/FastGPT?utm_source=chatgpt.com) | Knowledge bases and AI workflows |
| [MaxKB](https://github.com/1Panel-dev/MaxKB?utm_source=chatgpt.com) | Knowledge base and enterprise Q&A applications |

These are good starting points for understanding RAG and validating business requirements. Enterprise features, licensing and permission capabilities should be evaluated individually.

## Approach B: Java-native RAG

```text
Vue 3
   ↓
Spring Boot
   ↓
Spring AI / LangChain4j
   ↓
Vector Database
   ↓
Local or Remote LLM
```

This approach is suitable for organizations with an established Java development team and relatively straightforward RAG requirements.

## Approach C: Java + Python hybrid architecture

```text
Java:
    Business logic
    Authentication
    Authorization
    Knowledge management
    Enterprise integration
    Audit management

Python:
    Document processing
    Embedding
    Retrieval
    Reranking
    RAG orchestration
    AI evaluation
```

**I recommend Approach C for your long-term enterprise RAG project.** It combines the maturity of the Java enterprise ecosystem with the extensive Python AI ecosystem.

# 6. Model selection

A common misunderstanding is that an enterprise RAG system only requires one LLM.

A mature RAG system generally uses several types of models.

| Model category | Responsibility | Example candidates |
|---|---|---|
| Generation LLM | Generate final answers | Qwen3, DeepSeek, Llama |
| Embedding model | Convert text into searchable vectors | BGE-M3, Qwen3-Embedding |
| Reranking model | Improve retrieval relevance | BGE-reranker-v2-m3, Qwen3-Reranker |
| OCR model | Extract text from scanned documents | PaddleOCR |
| Vision-language model | Understand images, diagrams and document layouts | Qwen-VL family |
| Lightweight LLM | Classification, query rewriting and routing | Smaller Qwen models |

These are established model families to evaluate, rather than a verified ranking of the latest December 2026 releases.

## Recommended model configuration

| Component | Initial deployment | Advanced deployment |
|---|---|---|
| Main LLM | 14B–32B class model | 70B-class or suitable MoE model |
| Embedding | BGE-M3 | Larger multilingual embedding model |
| Reranking | BGE-reranker-v2-m3 | Larger reranking model |
| OCR | PaddleOCR | OCR + vision-language model |
| Query processing | Shared main LLM | Independent lightweight LLM |
| Coding assistant | Optional coding model | Dedicated coding model |

For an international organization, I would prioritize multilingual models supporting English, Chinese and Arabic.

# 7. Advanced retrieval architecture

A basic RAG implementation uses only vector similarity search. This is often insufficient for enterprise applications.

| Retrieval technology | Purpose | Priority |
|---|---|---|
| Dense vector search | Semantic similarity | Essential |
| BM25 keyword search | Exact terminology and identifiers | Essential |
| Hybrid search | Combine semantic and keyword results | Essential |
| Metadata filtering | Department, date, category and permissions | Essential |
| Reranking | Improve candidate relevance | Essential |
| Query rewriting | Improve poorly formulated questions | High |
| Parent-child retrieval | Retrieve broader document context | High |
| Multi-query retrieval | Search from different perspectives | Medium |
| Table-aware retrieval | Retrieve structured document tables | High |
| GraphRAG | Discover relationships between entities | Optional |
| Agentic RAG | Perform multi-step retrieval and reasoning | Optional |
| Text-to-SQL | Retrieve structured business information | Later phase |

## Recommended retrieval pipeline

```text
                       User Query
                           │
                     Query Rewriting
                           │
                 Permission Resolution
                           │
              ┌────────────┴────────────┐
              │                         │
       Dense Vector Search       BM25 Keyword Search
              │                         │
              └────────────┬────────────┘
                           │
                  Result Fusion (RRF)
                           │
                       Reranking
                           │
                  Context Construction
                           │
                          LLM
                           │
                   Answer + Citations
```

For initial tuning, you could retrieve 30–50 candidates, rerank them and provide the best 5–10 chunks to the LLM. These are starting parameters that should be adjusted through evaluation.

Hybrid retrieval is particularly important in enterprise scenarios because employees frequently search for contract numbers, product models, engineering specifications and financial identifiers.

# 8. Document processing and chunking

Document processing is one of the most important parts of an enterprise RAG system.

## Supported document formats

| Category | Formats |
|---|---|
| Office documents | DOCX, XLSX, PPTX |
| PDF documents | Digital PDF, scanned PDF |
| Text documents | TXT, Markdown, HTML |
| Email | EML, MSG |
| Images | PNG, JPEG, TIFF |
| Structured data | CSV, JSON, XML |
| Source code | Java, Python, JavaScript, TypeScript |
| Enterprise systems | ERP, CRM, Wiki, SharePoint |

## Chunking strategies

| Strategy | Suitable content |
|---|---|
| Fixed-size chunking | Simple text |
| Recursive chunking | General documents |
| Semantic chunking | Complex reports |
| Heading-based chunking | Manuals and policies |
| Parent-child chunking | Long technical documents |
| Table-aware chunking | Financial reports and spreadsheets |
| Function/class-based chunking | Source code |
| Clause-based chunking | Legal and construction contracts |

For your construction contract management projects, clause-based chunking would be particularly valuable.

A contract should ideally be divided according to its actual structure rather than arbitrary character counts.

```text
Contract
 ├── Article 1: Definitions
 ├── Article 2: Scope of Work
 ├── Article 3: Contract Price
 ├── Article 4: Payment Terms
 │    ├── Clause 4.1: Advance Payment
 │    ├── Clause 4.2: Progress Payment
 │    └── Clause 4.3: Retention
 └── Article 5: Claims and Disputes
```

Every chunk should retain its original document ID, version, page number, heading hierarchy and access permissions.

# 9. Enterprise functional modules

I would divide the platform into twelve major modules.

| Module | Responsibilities |
|---|---|
| Identity management | Users, SSO, roles, departments |
| Knowledge base management | Create and organize knowledge spaces |
| Document management | Upload, download, versioning, classification |
| Data connectors | Synchronize external enterprise systems |
| Ingestion management | Parsing, OCR, chunking, indexing |
| Retrieval engine | Hybrid search, reranking, filtering |
| AI conversation | Chat sessions, history, streaming answers |
| Model management | Model configuration, routing, usage limits |
| Prompt management | Prompt templates, versions, testing |
| Security management | ACL, RBAC, data classification |
| Evaluation management | Test datasets, accuracy, user feedback |
| System administration | Monitoring, auditing, backup, configuration |

## Knowledge base organization

```text
Enterprise Knowledge Platform
│
├── Public Company Knowledge
│   ├── Company Policies
│   ├── Employee Handbook
│   └── Office Procedures
│
├── Human Resources
│   ├── Recruitment
│   ├── Training
│   └── Confidential HR Documents
│
├── Finance
│   ├── Accounting Policies
│   ├── Financial Reports
│   └── Budgets
│
├── Engineering
│   ├── Technical Standards
│   ├── API Documentation
│   └── Source Code
│
├── Legal
│   ├── Contracts
│   └── Compliance Documents
│
└── Project Management
    ├── Project A
    ├── Project B
    └── Project C
```

Different employees should have access to different knowledge spaces and documents.

# 10. Database design

## Relational database

| Table | Responsibility |
|---|---|
| `organization` | Organization information |
| `department` | Department hierarchy |
| `user` | User accounts |
| `role` | Role definitions |
| `permission` | System permissions |
| `user_role` | User-role relationships |
| `knowledge_base` | Knowledge base definitions |
| `knowledge_base_acl` | Knowledge base permissions |
| `document` | Document metadata |
| `document_version` | Document version history |
| `document_acl` | Document-level permissions |
| `document_chunk` | Chunk metadata |
| `data_source` | External data source configuration |
| `ingestion_job` | Document processing tasks |
| `model_config` | Model configuration |
| `prompt_template` | Prompt templates |
| `conversation` | AI conversation sessions |
| `message` | Conversation messages |
| `message_citation` | Answer source references |
| `retrieval_log` | Retrieval processing records |
| `audit_log` | Security and operation audit records |
| `user_feedback` | Answer quality feedback |
| `evaluation_dataset` | RAG evaluation datasets |
| `evaluation_result` | Evaluation results |

## Vector database

A vector record might have the following logical structure:

```json
{
  "id": "chunk-10001",
  "vector": [0.012, -0.034, 0.056],
  "payload": {
    "organization_id": "org-001",
    "knowledge_base_id": "kb-003",
    "document_id": "doc-001",
    "document_version": 3,
    "chunk_id": "chunk-10001",
    "title": "Employee Handbook",
    "section": "Annual Leave Policy",
    "page": 25,
    "language": "en",
    "classification": "internal",
    "allowed_group_ids": ["group-001"],
    "content": "Document chunk content..."
  }
}
```

The vector above is illustrative; its actual dimensions depend on the embedding model.

The relational database remains the authoritative source for document metadata and permissions. The search index contains synchronized information needed for efficient retrieval.

# 11. Enterprise security architecture

This is arguably the most important difference between a demonstration RAG system and a production enterprise RAG system.

## 11.1 Access control

| Security mechanism | Purpose |
|---|---|
| SSO | Integrate enterprise identity |
| RBAC | Role-based access control |
| ABAC | Attribute-based access control |
| Document ACL | Individual document permissions |
| Knowledge base ACL | Knowledge space permissions |
| Organization isolation | Separate organizational data |
| Data classification | Public, internal, confidential, restricted |
| Audit logging | Trace access and operations |
| Encryption | Protect stored and transmitted information |

Permissions must be enforced before document content is provided to the LLM.

```text
Correct design:

User → Authorization → Authorized Retrieval → LLM
```

```text
Incorrect design:

User → Retrieve All Documents → LLM → Hide Unauthorized Answer
```

The second design risks exposing confidential information through generated answers.

## 11.2 AI-specific security risks

| Risk | Mitigation |
|---|---|
| Prompt injection | Treat retrieved documents as untrusted data |
| Knowledge poisoning | Document approval and source validation |
| Unauthorized retrieval | Mandatory permission-aware search |
| Sensitive data leakage | Data classification and DLP |
| Cross-user cache leakage | Permission-aware cache isolation |
| Malicious document upload | File scanning and isolated parsing |
| Hallucination | Grounded answers and citation validation |
| External model leakage | Model routing and data egress policies |
| Resource exhaustion | Rate limiting and inference quotas |
| Unauthorized tool execution | Restricted tool permissions and approval |

A system prompt alone cannot provide reliable security. Security must be enforced at the application, retrieval, storage and infrastructure layers.

You can reference the [OWASP GenAI Security Project](https://genai.owasp.org/?utm_source=chatgpt.com) when designing the security architecture.

# 12. Hardware and deployment architecture

For the organization size we previously discussed — approximately 10–100 employees — I recommend separating the application infrastructure from the GPU inference infrastructure.

## Server A: Application and knowledge infrastructure

| Component | Recommended configuration |
|---|---|
| CPU | 12–24 modern CPU cores |
| RAM | 64–128 GB |
| Storage | 2–4 TB NVMe SSD |
| Backup storage | Based on document volume and retention |
| Network | 1–10 GbE |
| GPU | Not normally required |
| OS | Ubuntu Server or Debian |
| Services | Java, Python, database, search, Redis, object storage |

## Server B: AI inference infrastructure

| Component | Recommended configuration |
|---|---|
| CPU | 12–24 modern CPU cores |
| RAM | 128 GB |
| GPU VRAM | 48–96 GB total as an initial planning range |
| Storage | 2 TB NVMe SSD |
| Network | Preferably 10 GbE |
| OS | Ubuntu Server |
| Services | LLM, embedding, reranking, model serving |

## Deployment scale

| Organization size | Initial GPU VRAM planning range | Infrastructure |
|---|---:|---|
| 1–10 employees | 24–48 GB | Single server |
| 10–30 employees | 48 GB | One or two servers |
| 30–100 employees | 48–96 GB | Separate application and inference servers |
| 100–500 employees | 96–192 GB or more | Multiple inference workers |
| 500+ employees | Workload-dependent | Distributed infrastructure |

These are preliminary sizing estimates, not guaranteed capacity figures. Actual requirements depend on concurrent requests, model size, quantization, context length, token throughput and response latency.

For example, 100 registered employees with five concurrent users may require considerably less hardware than 30 employees who continuously use AI coding tools.

I would benchmark the selected models before purchasing expensive GPU hardware.

# 13. RAG quality evaluation

Traditional software testing is necessary but insufficient for an AI knowledge platform.

You also need an independent RAG evaluation system.

| Metric | What it measures |
|---|---|
| Recall@K | Whether relevant information was retrieved |
| Precision@K | How much retrieved information is relevant |
| MRR | Ranking position of the first relevant result |
| nDCG | Overall ranking quality |
| Faithfulness | Whether the answer is supported by retrieved content |
| Answer correctness | Whether the answer is factually correct |
| Citation accuracy | Whether citations support the associated claims |
| Answer relevance | Whether the answer addresses the question |
| Abstention accuracy | Whether the system correctly refuses unsupported questions |
| Permission leakage | Whether unauthorized information is exposed |
| P95 latency | Response time experienced by slower requests |
| Token consumption | Inference resource usage |

I recommend creating an initial evaluation dataset of 100–300 representative enterprise questions.

Include questions with known answers, ambiguous questions, questions without answers, multilingual questions and questions involving restricted documents.

The goal should not be to make the AI answer every question. The goal should be to make it **answer accurately when sufficient authorized evidence exists and acknowledge uncertainty when it does not**.

# 14. Development roadmap

Following your preferred slice-by-slice AI coding workflow, I would divide development into the following stages.

| Slice | Development scope | Deliverable |
|---|---|---|
| 0 | Requirements and architecture | Approved system design |
| 1 | Project infrastructure | Frontend, backend, database, Docker |
| 2 | Identity and authorization | Users, roles, departments, permissions |
| 3 | Knowledge base management | Knowledge spaces and access control |
| 4 | Document management | Upload, download, versioning |
| 5 | Document ingestion | Parsing, chunking, embeddings |
| 6 | Basic RAG | Vector retrieval and AI answers |
| 7 | Advanced retrieval | Hybrid search and reranking |
| 8 | AI conversation | Streaming, history, citations |
| 9 | Enterprise security | ACL enforcement, audit, injection defenses |
| 10 | Model management | Local and remote model integration |
| 11 | RAG evaluation | Evaluation datasets and regression testing |
| 12 | Enterprise connectors | File servers, Wiki, ERP, CRM |
| 13 | Administration | Monitoring, quotas, operational dashboard |
| 14 | Production readiness | Backup, recovery, performance, security testing |
| 15 | Advanced AI | GraphRAG, Agentic RAG, Text-to-SQL |

Security must be implemented throughout the earlier slices, rather than postponed until Slice 9. Slice 9 is dedicated to additional hardening and verification.

Each slice should undergo architecture review, implementation, automated testing, security review where applicable, independent review and your approval before the next slice begins.

# 15. Recommended project directory structure

```text
enterprise-rag-platform/
│
├── AGENTS.md
├── README.md
│
├── docs/
│   ├── requirements/
│   ├── architecture/
│   ├── database/
│   ├── api/
│   ├── security/
│   ├── evaluation/
│   ├── adr/
│   └── slices/
│
├── frontend/
│   └── Vue 3 + TypeScript
│
├── backend/
│   ├── identity/
│   ├── knowledge/
│   ├── document/
│   ├── conversation/
│   ├── model/
│   ├── evaluation/
│   ├── audit/
│   └── administration/
│
├── ai-services/
│   ├── rag-engine/
│   ├── document-processing/
│   ├── embedding/
│   ├── reranking/
│   └── evaluation/
│
├── infrastructure/
│   ├── docker/
│   ├── nginx/
│   ├── database/
│   ├── monitoring/
│   └── backup/
│
├── tests/
│   ├── integration/
│   ├── e2e/
│   ├── security/
│   ├── performance/
│   └── rag-evaluation/
│
└── scripts/
```

Initially, the Java backend should be a **modular monolith**, and the Python components can run as one AI service plus an ingestion worker.

Do not immediately turn every directory into an independent microservice.

# 16. First release recommendation

For your first release, I would deliberately limit the technology stack to the following:

| Component | Selection |
|---|---|
| Frontend | Vue 3 + TypeScript |
| Backend | Java 21 + Spring Boot |
| AI service | Python + FastAPI |
| RAG framework | LlamaIndex or custom retrieval pipeline |
| Database | PostgreSQL + pgvector |
| Keyword search | PostgreSQL full-text search |
| Cache | Redis |
| File storage | Local filesystem with storage abstraction |
| Document parsing | Docling + Apache Tika |
| Embedding | BGE-M3 |
| Reranking | BGE-reranker-v2-m3 |
| LLM serving | Ollama for development, vLLM for production |
| Authentication | Keycloak |
| Deployment | Linux + Docker Compose |

For multilingual keyword retrieval, especially Chinese, you should evaluate appropriate tokenization and consider OpenSearch when PostgreSQL's built-in search becomes insufficient.

The first release should provide secure document upload, knowledge base management, permission-aware retrieval, hybrid search, AI conversations, source citations and basic auditing.

Defer GraphRAG, autonomous agents, Kubernetes, distributed vector databases and complex ERP integrations until the core system has been validated.

# 17. My overall recommendation for your project

Considering your existing Java enterprise application projects and your multi-agent AI coding team, I think this would be a particularly valuable project for you.

It would allow you to combine several technical domains:

|Domain|Knowledge gained|
|---|---|
|Enterprise software engineering|Spring Boot, modular architecture|
|Artificial intelligence|LLM inference and embeddings|
|Information retrieval|Vector search, BM25, reranking|
|Data engineering|Document ingestion and processing|
|Database engineering|Relational and vector databases|
|Cybersecurity|Authorization, AI security, data protection|
|Distributed systems|Asynchronous tasks and service communication|
|DevOps|GPU servers, Docker, monitoring|
|AI engineering|Prompt management and RAG evaluation|

I would also recommend treating the enterprise RAG platform as an independent shared infrastructure platform that can eventually support your other business applications.

```
Enterprise RAG / AI Platform
                     │
       ┌─────────────┼─────────────┐
       │             │             │
 Construction     Financial     Customer
 Contract         Accounting    Support
 Management       System        System
       │             │             │
       └─────────────┼─────────────┘
                     │
            Marine Construction
             Management System
```
Instead of implementing separate AI infrastructure inside every business system, each application could consume the shared enterprise AI platform through authenticated APIs.

This is a scalable architectural direction for your portfolio of enterprise applications.

The guiding principle is: build a secure, reliable enterprise knowledge retrieval system first, and then progressively transform it into an enterprise AI platform.
