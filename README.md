# QueryAI

QueryAI is a **production-grade Text-to-SQL RAG platform** that allows users to query PostgreSQL databases using natural language, with strong safety guardrails, observability, and token-level usage tracking.

## 🧰 Tech Stack

This system is designed with scalability, security, and cost visibility as first-class concerns.

---

### 🖥️ Frontend
- **Next.js** – React framework with server-side rendering
- **React** – Chat-based interactive UI
- **Tailwind CSS** – Utility-first styling

---

### 🔐 Authentication
- **Clerk**
  - Secure authentication and session management
  - User identity (`user_id`) propagation to backend
  - Multi-session support per user

---

### ⚙️ Backend
- **FastAPI**
  - High-performance async APIs
  - Central orchestration and control plane
- **Pydantic**
  - Strong request/response validation
  - Internal data modeling

---

### 🧠 AI Layer
- **Large Language Models (LLMs)**
  - Natural language understanding
  - Text-to-SQL generation
  - Query result explanation
- LLM abstraction layer for easy model swapping

---

### 📚 Retrieval-Augmented Generation (RAG)
- **Chroma (Vector Database)**
  - Stores embedded database schema metadata
  - Table descriptions, column meanings, relationships
  - Prevents hallucinated tables and columns
  - Optimized for lightweight schema-based RAG

- **Embedding Model**
  - Converts user queries and schema metadata into vectors
  - Retrieves only relevant schema context per request

> The vector database layer is abstracted and can be replaced with Pinecone, Weaviate, or other vector stores if required.

---

### 🗄️ Database
- **PostgreSQL**
  - Primary business data store
  - Application metadata storage:
    - Users
    - Sessions
    - Conversations
    - Token usage
    - Query execution logs
  - Read-only access enforced for AI-generated SQL

---

### 🧪 SQL Safety & Guardrails
- SQL parsing and validation layer
- Read-only query enforcement
- Table and column allow-listing
- Query complexity and timeout limits
- Protection against destructive queries

---

### 📊 Observability & Usage Tracking
- Token usage tracking:
  - Input tokens
  - Output tokens
  - Total tokens
  - Cost estimation
- Aggregation per:
  - Request
  - Session
  - User
- SQL execution metrics and error tracking

---

### 🚦 Rate Limiting & Cost Control
- Per-user request limits
- Per-session token budgets
- Query execution timeouts
- Maximum rows returned enforcement

---

### 🔍 Logging & Monitoring
- Structured application logs
- AI request lifecycle tracking
- SQL execution logs
- Error and latency metrics

---

### 🔐 Security
- Read-only database access for AI queries
- No PII exposure in logs or prompts
- Secure secret and credential handling
- Strict access control enforcement

---

### 🧱 Architecture Principles
- Modular, layered architecture
- Clear separation of concerns
- AI treated as an untrusted component
- Fully traceable request lifecycle

---
