
# SeenanaStore

A Redis-inspired in-memory key-value datastore using Python and
FastAPI, demonstrating database internals, caching algorithms,
concurrency, data persistence, and API rate limiting.

## Live Demo

- Swagger UI: https://seenanastore.onrender.com/docs
- Health Check: https://seenanastore.onrender.com/
- API Reference: https://seenanastore.onrender.com/redoc

## Key Features

- In-memory hash-map-based key-value storage
- O(1) average key lookup
- LRU eviction using a doubly linked list
- TTL-based key expiration
- Thread-safe operations using reentrant locks
- Write-Ahead Logging (WAL)
- Snapshot-based persistence and recovery
- Token Bucket rate limiting
- Sliding Window rate limiting
- Strategy Design Pattern
- REST APIs with interactive Swagger documentation

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core database engine |
| FastAPI | REST API framework |
| Uvicorn | ASGI server |
| Pytest | Automated testing |
| Pickle | Data serialization |
| Threading | Concurrency management |
| Render | Cloud deployment |
| Git & GitHub | Version control |

## System Architecture

```mermaid
flowchart TD
    A[Client / Swagger UI] --> B[FastAPI Server]
    B --> C[Rate Limiting Middleware]
    C --> D[API Routes]
    D --> E[Service Layer]
    E --> F[In-Memory Datastore]
    F --> G[Hash Map]
    F --> H[LRU - Doubly Linked List]
    F --> I[TTL Management]
    F --> J[Write-Ahead Logging]
    F --> K[Snapshot Persistence]
    J --> L[Disk Storage]
    K --> L
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | / | Health check |
| POST | /store/{key} | Insert or update a value |
| GET | /store/{key} | Retrieve a value |
| DELETE | /store/{key} | Delete a value |

## Algorithm Complexity

| Operation | Average Complexity |
|---|---|
| Hash-map insertion | O(1) |
| Key retrieval | O(1) |
| Hash-map deletion | O(1) |
| LRU eviction | O(1) |
| LRU access update | O(1) |

Disk logging and serialization introduce additional I/O overhead.

## Testing

The project has been validated using 36 automated tests covering:

- In-memory datastore operations
- LRU cache functionality
- TTL expiration
- Snapshot persistence
- WAL recovery
- Token Bucket rate limiting
- Sliding Window rate limiting

### Test Results

- Total tests: 36
- Passed: 36
- Failed: 0
- Test pass rate: 100%

## Local Installation

```bash
git clone https://github.com/MuskanSharma99177/SeenanaStore.git
cd SeenanaStore

python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the application:

```bash
python -m uvicorn main:app --reload
```

Open http://127.0.0.1:8000/docs

## Run Tests

```bash
python -m pytest tests/ -v
```

## Deployment

Hosted on Render using a single Uvicorn worker to maintain
consistent in-memory state.

## Current Limitations

- Single-instance database architecture
- Default capacity of 20 keys
- Lazy TTL expiration
- No distributed replication
- Temporary filesystem on free cloud hosting
- Public demo endpoints are not authenticated
- Administrative endpoints are disabled in the public demo

Use only non-sensitive demonstration data.

## Attribution and Contributions

Based on the original SeenanaStore implementation by ArjunR00T.

Original source:
https://github.com/ArjunR00T/LLD/tree/main/In-memory-datastore/SeenanaStore

Contributions in this version:

- Resolved standalone Python package import issues
- Validated 36 automated tests
- Configured deployment dependencies
- Excluded generated runtime files from Git tracking
- Restricted public administrative endpoints
- Customized Swagger API documentation
- Deployed the application on Render
