<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:0891B2&height=220&section=header&text=ChalanCheck&fontSize=65&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=AI-Powered%20Traffic%20Challan%20Assistant&descAlignY=60&descSize=19"/>

### Understand Traffic Laws Through Grounded AI

An end-to-end Generative AI application combining Retrieval-Augmented Generation, semantic search and agentic workflows to simplify Indian traffic laws.

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](#technology-stack)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](#technology-stack)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](#technology-stack)
[![Google_Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)](#technology-stack)
[![RAG](https://img.shields.io/badge/RAG-0891B2?style=for-the-badge)](#technology-stack)
[![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)](#technology-stack)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F61?style=for-the-badge)](#technology-stack)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#technology-stack)

[![ChalanCheck CI](https://github.com/Prasad4715/Sanjivani-GenAI-Training-Examate/actions/workflows/ci.yml/badge.svg)](https://github.com/Prasad4715/Sanjivani-GenAI-Training-Examate/actions/workflows/ci.yml)

**[Live Application](https://chalancheck-ui.onrender.com) · [API Documentation](https://chalancheck-api.onrender.com/docs) · [API Health](https://chalancheck-api.onrender.com/health) · [Technical Documentation](docs/technical-details.md)**

</div>

---

## Project Overview

ChalanCheck is an AI-powered traffic challan assistant designed to help Indian vehicle owners understand traffic violations, statutory penalties and relevant legal provisions in simple language.

Traffic challans often contain legal section numbers and penalty amounts that are difficult for citizens to interpret. ChalanCheck addresses this problem by combining structured legal records, document retrieval and large language models to provide understandable explanations supported by legal references.

The application integrates a FastAPI backend, Streamlit frontend, Google Gemini, ChromaDB and LangGraph into a unified AI-powered system.

## Key Features

| Feature | Description |
|---|---|
| Traffic Challan Explanation | Simplifies Motor Vehicles Act sections and traffic violations. |
| Retrieval-Augmented Generation | Generates answers using retrieved legal document passages. |
| Semantic Search | Retrieves relevant legal information using vector embeddings. |
| Keyword Search | Uses TF-IDF and cosine similarity to rank traffic offences. |
| Agentic AI | Implements LangGraph workflows with tool execution and conversation state. |
| Human-in-the-Loop | Supports approval-based fine calculation workflows. |
| Legal Citations | Provides references to retrieved legal documents. |
| Penalty Information | Displays first and repeat offence penalties from structured records. |
| REST API | Exposes application functionality through FastAPI endpoints. |
| Response Caching | Reuses eligible RAG responses to reduce repeated retrieval and generation. |
| Input Validation | Validates incoming questions and request parameters. |
| Containerized Deployment | Supports Docker Compose and separate cloud-hosted services. |

## System Architecture

```mermaid
flowchart TD
    A[User] --> B[Streamlit Frontend]
    B --> C[FastAPI Backend]
    C --> D[Structured Search]
    C --> E[RAG Pipeline]
    C --> F[LangGraph Agent]
    D --> G[Legal Records JSON]
    E --> H[Sentence Transformer]
    H --> I[ChromaDB Vector Store]
    I --> J[Retrieved Legal Passages]
    J --> K[Google Gemini]
    F --> L[Agent Tools]
    L --> M[Approval Workflow]
    L --> E
    L --> G
    G --> N[API Response]
    K --> N
    M --> N
    N --> B
```

### Retrieval-Augmented Generation Workflow

1. The user submits a traffic-related question through Streamlit.
2. FastAPI receives and validates the request.
3. Sentence Transformers generate the query embedding.
4. ChromaDB retrieves relevant legal document chunks.
5. The retrieved legal context is provided to Google Gemini.
6. Gemini generates an explanation grounded in the available evidence.
7. The API returns the generated answer with source citations.

### Agentic AI Workflow

The LangGraph agent manages conversation state, tool execution and approval-based operations.

For supported fine calculations, the agent can request user approval before proceeding with the calculation.

This approach combines LLM-based reasoning with structured application tools and human-in-the-loop control.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Generative AI | Google Gemini |
| Agentic AI | LangGraph |
| RAG and Vector Search | ChromaDB, Sentence Transformers |
| Embedding Model | all-MiniLM-L6-v2 |
| Information Retrieval | TF-IDF, Cosine Similarity |
| Data Processing | Pandas, PyMuPDF |
| Backend | FastAPI, Pydantic, Uvicorn |
| Frontend | Streamlit |
| Testing | Pytest |
| Code Quality | Ruff |
| Containerization | Docker, Docker Compose |
| Continuous Integration | GitHub Actions |
| Cloud Deployment | Render |
| Version Control | Git, GitHub |

## Knowledge Base

ChalanCheck uses legal information from four documents:

- Motor Vehicles Act, 1988
- Motor Vehicles (Amendment) Act, 2019
- Central Motor Vehicles Rules, 1989
- Maharashtra Motor Vehicles Rules, 1989

Structured legal records are maintained in `data/records.json`, containing offence descriptions, section numbers, penalty information, additional legal actions and source references.

**Official source:** [India Code – Motor Vehicles Act](https://www.indiacode.nic.in/handle/123456789/1798)

## Implementation Results

| Component | Reported Result |
|---|---|
| Legal source documents | 4 PDFs |
| Indexed document chunks | 1,726 |
| Embedding model | sentence-transformers/all-MiniLM-L6-v2 |
| LLM used in measured test | gemini-3.5-flash-lite |
| Automated testing | 9 tests passed |
| Maximum question length | 2,000 characters |
| RAG response cache | 10-minute TTL, 100 entries |
| Prompt-injection testing | Mocked and live tests passed for the tested attack |
| Deployment | Separate FastAPI and Streamlit services |

These results were recorded during development. They are not production benchmarks or guarantees of legal accuracy.

Detailed measurements, evaluation observations and implementation limitations are available in the [Technical Documentation](docs/technical-details.md).

## Live Application

| Service | Access |
|---|---|
| Streamlit Application | [Launch Application](https://chalancheck-ui.onrender.com) |
| FastAPI Backend | [Backend Service](https://chalancheck-api.onrender.com) |
| Interactive API Documentation | [Swagger UI](https://chalancheck-api.onrender.com/docs) |
| API Health Check | [Health Endpoint](https://chalancheck-api.onrender.com/health) |
| CI Pipeline | [GitHub Actions](https://github.com/Prasad4715/Sanjivani-GenAI-Training-Examate/actions/workflows/ci.yml) |

> Render free-tier services may experience cold-start delays after inactivity.

### Example Questions

- What does Section 185 of the Motor Vehicles Act mean?
- What is the penalty for riding without a helmet?
- What are the consequences of driving without a valid licence?
- What is the difference between first and repeat offence penalties?

## Application Showcase

### Application Interface

ChalanCheck provides a Streamlit-based interface with two interaction modes: Legal Q&A (RAG) and AI Agent.

<div align="center">
  <img src="docs/homepage.png" alt="ChalanCheck application homepage" width="100%"/>
</div>

### RAG-Based Legal Question Answering

A Section 185 query demonstrates an AI-generated legal explanation with inline source citations.

<div align="center">
  <img src="docs/rag-response.png" alt="ChalanCheck RAG response to a Section 185 question" width="100%"/>
</div>

## Getting Started

### Prerequisites

- Python 3.11 recommended
- Git
- Google Gemini API key
- Docker Desktop, if using containerized deployment

### 1. Clone the Repository

```bash
git clone https://github.com/Prasad4715/Sanjivani-GenAI-Training-Examate.git
cd Sanjivani-GenAI-Training-Examate
```

### 2. Create a Virtual Environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Linux or macOS:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file using the existing `.env.example` configuration.

```env
LLM_PROVIDER=gemini
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-3.5-flash-lite
```

Never commit API keys or environment secrets to GitHub.

### 5. Start the FastAPI Backend

```bash
python -m uvicorn app.main:app --reload
```

API documentation: http://127.0.0.1:8000/docs

### 6. Start the Streamlit Frontend

Open a separate terminal and activate the virtual environment.

```bash
python -m streamlit run ui/app.py
```

Application: http://localhost:8501

## Docker Deployment

The application supports containerized execution using Docker Compose.

Configure the `.env` file before starting the services.

```bash
docker compose up --build -d
```

| Service | Local Address |
|---|---|
| Streamlit | http://localhost:8501 |
| FastAPI | http://localhost:8000 |
| Swagger UI | http://localhost:8000/docs |
| Health Check | http://localhost:8000/health |

View container status:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

Stop the containers:

```bash
docker compose down
```

## API Reference

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Application health check |
| GET | `/records` | Retrieve legal records |
| GET | `/records/{id}` | Retrieve a specific legal section |
| GET | `/search?q=helmet` | TF-IDF keyword search |
| GET | `/search/semantic?q=helmet` | Semantic document retrieval |
| POST | `/questions` | Accept a question |
| POST | `/chat` | Generate an LLM-based explanation |
| POST | `/ask` | Generate a RAG answer with citations |
| POST | `/agent` | Execute or resume an agent workflow |

For interactive requests and response schemas, visit the [Swagger API Documentation](https://chalancheck-api.onrender.com/docs).

## Testing and Code Quality

Install development testing dependencies:

```bash
python -m pip install pytest ruff httpx
```

Run automated tests:

```bash
python -m pytest tests/ -q
```

Run code-quality checks:

```bash
python -m ruff check .
```

The project includes tests for legal records, search functionality, API endpoints, mocked LLM responses and agent tools.

### Continuous Integration

The GitHub Actions pipeline performs:

- Python dependency and import verification
- Ruff code-quality checks
- Pytest automated testing
- Docker image build validation

[View CI Workflow](https://github.com/Prasad4715/Sanjivani-GenAI-Training-Examate/actions/workflows/ci.yml)

## Engineering and Reliability

ChalanCheck incorporates several reliability and maintainability practices:

- Environment-based configuration and secret protection.
- FastAPI and Pydantic request validation.
- In-memory RAG response caching.
- Request latency and LLM usage monitoring.
- Prompt-injection testing.
- Approval-based agent operations.
- Automated testing and container build validation.

See [Technical Documentation](docs/technical-details.md) for implementation details, measured observations and limitations.

## Future Enhancements

- Expand legal coverage across Indian states.
- Introduce multilingual question answering.
- Improve retrieval and citation evaluation.
- Expand automated security and reliability testing.
- Improve monitoring and deployment scalability.

These are proposed enhancements, not currently implemented features.

## Limitations and Disclaimer

ChalanCheck is intended for educational and informational purposes only.

Traffic laws, statutory penalties and enforcement practices may change. Generated responses can contain errors, and retrieved legal sources may not reflect the latest amendments.

Users should verify important information against current official government sources.

ChalanCheck does not replace professional legal advice.

---

<div align="center">

## Author

**Prasad Rajesh Tribhuvan**

B.Tech — Artificial Intelligence & Data Science

Generative AI | Machine Learning | LLMs | RAG | Agentic AI

[![GitHub](https://img.shields.io/badge/GitHub-Prasad4715-181717?style=for-the-badge&logo=github)](https://github.com/Prasad4715)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/prasad-tribhuvan-96a664234/)

*Building practical AI solutions for real-world problems.*

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:0891B2&height=100&section=footer"/>

</div>
