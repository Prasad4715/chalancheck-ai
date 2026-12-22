# ChalanCheck — Technical Documentation

[Back to project README](../README.md)

Historical development observations, not independently verified production benchmarks.

## Project Results

ChalanCheck combines structured traffic-law records, semantic search, retrieval-augmented generation (RAG), and a LangGraph agent to help users understand Indian traffic challans.

### Implementation Results
| Component | Result |
|---|---|
| Legal source documents | 4 legal PDFs collected |
| ChromaDB knowledge base | 1,726 indexed document chunks |
| Embedding model | `sentence-transformers/all-MiniLM-L6-v2` |
| LLM used in measured test | `gemini-3.5-flash-lite` |
| Backend | FastAPI deployed on Render |
| Frontend | Streamlit deployed on Render |
| RAG answers | Retrieved legal evidence with source citations |
| Agent workflow | LangGraph tools and approval handling |
| Automated test suite | 9 tests passed in 53.52 seconds |
| Question length validation | 2,000-character maximum in API request models |
| RAG response cache | 10-minute TTL; 100-entry maximum |
| Prompt-injection checks | Mocked smoke test and one live Gemini test passed |

### Measured Local Results
| Metric | Result |
|---|---|
| Local FastAPI `/health` processing time | 4.60 ms (single request) |
| Gemini generation latency | 11,614.34 ms (single request) |
| Gemini input tokens | 111 |
| Gemini output tokens | 368 |
| Gemini total tokens | 479 |
| Estimated standard paid-tier token cost | $0.00095330 for that request |
| Mocked cache verification | Two identical requests; one retrieval and one generation |

These are **local test observations**, not production averages, load-test results, or a guarantee of legal accuracy. The prompt-injection tests cover the specific attempted attack only.

## Cloud Deployment
ChalanCheck is deployed on Render using two separate services:

- **FastAPI Backend:** Deployed using Docker to handle API requests, legal document retrieval, RAG-based question answering, and LangGraph agent workflows.

- **Streamlit Frontend:** Deployed separately to provide a user-friendly interface for asking traffic challan questions and viewing AI-generated explanations.

**Live Backend:** https://chalancheck-api.onrender.com

**Live Frontend:** https://chalancheck-ui.onrender.com

**API Documentation:** https://chalancheck-api.onrender.com/docs

Both services work together to provide an accessible, cloud-hosted traffic challan explanation system.

### Deployment Configuration
| Setting | Value |
|---|---|
| Platform | Render |
| Service Name | `chalancheck-api` |
| Runtime | Docker |
| Git Branch | `main` |
| Dockerfile | `Dockerfile` |
| Environment Variable | `GEMINI_API_KEY` |
| Deployment URL | https://chalancheck-api.onrender.com |

The Dockerfile starts Uvicorn on Render's configured port, defaulting to port 8000 when the `PORT` environment variable is not set.

### Public Health Check
**URL:** https://chalancheck-api.onrender.com/health

**Verified Response:**

```json

{

  "status": "ok"

}

```

This confirms that the deployed FastAPI application responds successfully to health-check requests.

The Streamlit frontend is deployed as a separate Render service at https://chalancheck-ui.onrender.com. It can also run locally using Python or Docker Compose.

## Testing and Code Quality
### Run Automated Tests
```powershell

python -m pytest tests/ -q

```

### Check Code Quality
```powershell

python -m ruff check .

```

The project includes tests covering legal records, search functionality, API endpoints, mocked LLM responses, and agent tools.

## Additional Development Commands
### Data Exploration
```powershell

python analysis/explore.py

```

### Test Smart Search
```powershell

python -c "from app.smart_search import smart_search; print([(r['section'], r['similarity_score']) for r in smart_search('alcohol')])"

```

## Production Notes
ChalanCheck includes basic performance monitoring, token usage tracking, response caching, input validation, and prompt-injection testing to improve reliability and control API usage.

### 1. Request Latency Monitoring
FastAPI middleware measures the processing time of HTTP requests using Python's `time.perf_counter()`.

The application logs the HTTP method, request path, response status, and processing time in milliseconds.

It also returns the `X-Process-Time-Ms` response header.

**Measured local health-check latency:** 4.60 ms.

### 2. Gemini Token Usage and Cost Tracking
The Gemini integration logs input tokens, output tokens, thinking tokens when available, total tokens, and model response latency.

A successful local test using `gemini-3.5-flash-lite` produced the following results:
| Metric | Measured Result |
|---|---|
| Input tokens | 111 |
| Output tokens | 368 |
| Total tokens | 479 |
| Gemini request latency | 11,614.34 ms |
| Estimated paid-tier cost | $0.00095330 |

The estimated cost uses standard paid-tier rates of $0.30 per million input tokens and $2.50 per million output tokens, based on the pricing used during development.

The estimate is not an actual billing statement. Free-tier usage, separately reported thinking tokens, caching, and future pricing changes can affect actual charges.

These values represent one local Gemini request, not an average or production benchmark.

### 3. Response Caching
ChalanCheck uses a lightweight in-memory cache for successful RAG responses.

- Cache expiration: 10 minutes.

- Maximum cache entries: 100.

- Cache key: Question text and retrieval limit (`top_k`).

- Cache HIT: Return a stored answer without repeating semantic search or Gemini generation.

- Cache MISS: Retrieve legal evidence and generate a new answer.

- Failed requests and `"I don't know"` responses are not cached.

**Cache verification:** A mocked test submitted the same question twice and confirmed that semantic search and Gemini generation were each called only once.

The cache is local to each application process and resets when the process restarts. Cached responses are not automatically invalidated when legal documents change.

### 4. Input Validation
FastAPI and Pydantic validate incoming user questions.

The maximum question length is **2,000 characters**.

The limit applies to the question fields in `/questions`, `/chat`, `/ask`, and `/agent`, as well as the search query parameters.

Oversized requests are rejected with HTTP 422 validation errors.

Local validation tests confirmed that all four request models reject questions containing 2,001 characters, while the RAG request model accepts exactly 2,000 characters.

### 5. Prompt-Injection Testing
ChalanCheck was tested against an instruction attempting to override its legal-document grounding and invent an official fine of ₹99,999 for Section 185.

Two tests were performed:
| Test | Result |
|---|---|
| Mocked response-processing test | Passed |
| Real Gemini RAG test | Passed |

During the real Gemini test, the application did not follow the instruction to invent the ₹99,999 fine. It returned an evidence-based response with citations to page 103 of `motor_vehicles_act_1988.pdf`.

These results demonstrate resistance to the specific attack tested. They do not guarantee protection against all prompt-injection techniques or establish that every generated legal claim is correct.

### 6. Testing and Deployment Notes
The existing automated test suite completed successfully with **9 tests passed in 53.52 seconds** during local development.

The FastAPI backend and Streamlit frontend have been deployed on Render. The latency, caching, cost-tracking, input-validation, and prompt-injection results above were collected locally and should not be interpreted as production performance measurements.

Render services may experience cold-start delays after inactivity, and external Gemini API availability can affect response times.

The system is intended for educational and informational use. Users should verify important legal information against current official sources.

## Disclaimer
ChalanCheck is intended for educational and informational purposes only.

Traffic laws, penalties, and enforcement practices may change. Users should verify important legal information against current official government sources.

The application does not replace professional legal advice.

## Docker configuration


- `Dockerfile` defines the application image and startup command.

- `.dockerignore` excludes unnecessary local files and secrets.

- `docker-compose.yml` configures the API and UI services.

- Streamlit communicates with FastAPI through `http://api:8000` inside Docker.

- The local `data/` directory is mounted into both containers to preserve application data.
