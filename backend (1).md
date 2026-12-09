# Backend — Complete Documentation

> **Location:** `app/`
> **Framework:** FastAPI + Uvicorn
> **Database:** Neo4j (async via `neo4j` Python driver)
> **Run:** `uvicorn app.main:app --reload` from `backend/`

---

## 📁 File Structure

```
app/
├── main.py                 ← App factory, middleware, router registration
├── core/
│   ├── config.py           ← Settings loaded from environment / .env
│   └── database.py         ← Neo4j async driver lifecycle
├── api/routes/
│   ├── health.py           ← GET /health
│   ├── doctors.py          ← Doctor lookup and connection routes
│   └── kol.py              ← KOL top-20 and filters routes
├── services/
│   └── doctor_service.py   ← All business logic (Neo4j queries + model pipeline)
└── schemas/
    └── doctor.py           ← Pydantic models for request/response validation
```

---

## 🚀 Application Entry Point — `main.py`

### `get_application() → FastAPI`
Creates and configures the FastAPI app:
1. Registers the **lifespan** context manager (opens/closes Neo4j on startup/shutdown)
2. Adds `CORSMiddleware` with `allow_origins=["*"]` — accepts requests from React at port 3000
3. Registers 3 routers:
   - `health.router` at `/api/v1`
   - `doctors.router` at `/api/v1/doctors`
   - `kol.router` at `/api/v1/kol`

### Lifespan
```python
@asynccontextmanager
async def lifespan(app):
    await neo4j_db.connect()   # opens driver on startup
    yield
    await neo4j_db.close()     # closes driver on shutdown
```

---

## ⚙️ Configuration — `core/config.py`

### `class Settings(BaseSettings)`
Loaded automatically from `.env` file or environment variables.

| Setting | Default | Description |
|---|---|---|
| `PROJECT_NAME` | `"FastAPI Base App"` | Shown in OpenAPI docs |
| `API_V1_STR` | `"/api/v1"` | Prefix for all routes |
| `NEO4J_URI` | `"bolt://145.223.19.170:7687"` | Database address |
| `NEO4J_USER` | `"neo4j"` | Database username |
| `NEO4J_PASSWORD` | `"cts2026#"` | Database password |

`settings` is a module-level singleton imported everywhere.

---

## 🗄️ Database — `core/database.py`

### `class Neo4jConnection`
Manages a single async Neo4j driver instance shared across all requests.

| Method | Description |
|---|---|
| `connect()` | Called at startup. Creates `AsyncGraphDatabase.driver(uri, auth)` |
| `close()` | Called at shutdown. Closes the driver gracefully |

### `get_neo4j_driver() → AsyncDriver`
FastAPI dependency injected into route handlers. Returns the shared driver or raises `RuntimeError` if not initialized.

**Usage in routes:**
```python
@router.get("/{npi}/connections")
async def get_connections(npi: str, driver: AsyncDriver = Depends(get_neo4j_driver)):
    ...
```

---

## 📐 Pydantic Schemas — `schemas/doctor.py`

All request and response bodies are validated by these models.

### Request Models

#### `DoctorListRequest`
```python
{ "npi_ids": ["1234567890", "0987654321", ...] }  # 1–20 items
```
Used by `POST /api/v1/doctors/list`

#### `KOLRequest`
```python
{ "specialty": "Cardiology", "region": "Philadelphia, PA" }
```
Used by `POST /api/v1/kol/top20`

### Response Models

#### `DoctorBasicResponse`
```python
{ "npi": "1234567890", "name": "JOHN SMITH" }
```

#### `ConnectedDoctor`
```python
{
  "npi": "1234567890",
  "name": "JOHN SMITH",
  "relationship_type": "REFERRAL",    # REFERRAL | CO_AUTHORED | CONFERENCE_CONNECTION
  "direction": "OUTGOING"             # OUTGOING | INCOMING
}
```

#### `KOLDoctor`
```python
{
  "rank": 1,
  "npi": "1073518692",
  "name": "DANIEL RIVLIN",          # from Neo4j (real DB name)
  "model_name": "Dr. Patricia Wilson", # from model's doctors.csv
  "specialty": "Cardiology",
  "region": "Philadelphia, PA",
  "kol_score": 0.7943,
  "degree_score": 0.9234,
  "weighted_degree_score": 0.7537,
  "publication_score": 1.0,
  "conference_score": 0.5
}
```

#### `KOLFilters`
```python
{
  "specialties": ["Cardiology", "Endocrinology", ...],
  "regions": ["Austin, TX", "Boston, MA", ...]
}
```

---

## 🛣️ API Routes

### Health — `api/routes/health.py`

| Method | Path | Response |
|---|---|---|
| `GET` | `/api/v1/health` | `{ "status": "ok" }` |

---

### Doctors — `api/routes/doctors.py`

#### `POST /api/v1/doctors/list`
Fetches `npi` and `name` for a batch of up to 20 NPI IDs.

**Request body:** `DoctorListRequest`
**Response:** `List[DoctorBasicResponse]`

**Calls:** `doctor_service.get_doctors_basic(driver, npi_ids)`

**Example:**
```powershell
$body = @{ npi_ids = @("1073518692", "1104888528") } | ConvertTo-Json
Invoke-RestMethod -Uri "http://127.0.0.1:8000/api/v1/doctors/list" -Method POST -Body $body -ContentType "application/json"
```

---

#### `GET /api/v1/doctors/{npi}/connections`
Fetches all direct 1-hop connections for a single doctor from Neo4j.

**Path param:** `npi` — the doctor's NPI string
**Response:** `List[ConnectedDoctor]`

**Calls:** `doctor_service.get_doctor_connections(driver, npi)`

**Example:**
```powershell
Invoke-RestMethod -Uri "http://127.0.0.1:8000/api/v1/doctors/1073518692/connections"
```

---

### KOL — `api/routes/kol.py`

#### `GET /api/v1/kol/filters`
Returns the distinct specialty and region values from the model's `doctors.csv` — used to populate the React dropdown menus.

**Response:** `KOLFilters`
**Calls:** `doctor_service.get_kol_filters()` (no async, reads CSV synchronously)

**Example:**
```powershell
Invoke-RestMethod -Uri "http://127.0.0.1:8000/api/v1/kol/filters"
```

---

#### `POST /api/v1/kol/top20`
**The main endpoint.** Runs the full KOL scoring pipeline for the requested segment and returns the top 20 doctors.

**Request body:** `KOLRequest`
**Response:** `List[KOLDoctor]`

**Returns 404** if no doctors exist for the given specialty + region combination.

**Calls:** `doctor_service.get_kol_top20(driver, specialty, region)`

**Example:**
```powershell
$body = @{ specialty = "Cardiology"; region = "Philadelphia, PA" } | ConvertTo-Json
Invoke-RestMethod -Uri "http://127.0.0.1:8000/api/v1/kol/top20" -Method POST -Body $body -ContentType "application/json"
```

---

## 🧩 Service Layer — `services/doctor_service.py`

All business logic lives here. Route handlers call these functions and handle HTTP errors.

### Path Resolution

At module load time, two paths are resolved relative to `doctor_service.py`:
- `_MODEL_DIR` → `backend/model/kol_tgat_pipeline_backend/kol_tgat_pipeline_backend/`
- `_STREAMLIT_DIR` → `backend/frontend/KOL-Influence-Mapping/`

---

### `get_doctors_basic(driver, npi_ids) → List[DoctorBasicResponse]`
**Purpose:** Batch NPI → name lookup from Neo4j.

**Cypher query:**
```cypher
MATCH (d:HCP)
WHERE d.npi IN $npi_ids
RETURN d.npi AS npi, d.name AS name
```

**Notes:**
- Uses `async for record in result` (correct async iteration for the neo4j driver)
- Falls back to `"Unknown"` if `d.name` is `null` in the database

---

### `get_doctor_connections(driver, npi) → List[ConnectedDoctor]`
**Purpose:** Fetch all direct 1-hop neighbors of a doctor with their relationship type and direction.

**Cypher query:**
```cypher
MATCH (d:HCP {npi: $npi})-[r:REFERRAL|CO_AUTHORED|CONFERENCE_CONNECTION]-(indirect:HCP)
RETURN DISTINCT
    indirect.npi AS npi,
    indirect.name AS name,
    type(r) AS relationship_type,
    CASE
        WHEN startNode(r) = d THEN 'OUTGOING'
        ELSE 'INCOMING'
    END AS direction
```

**Notes:**
- The `CASE` statement uses `startNode(r)` to determine if the edge originates from the queried doctor (OUTGOING) or comes in (INCOMING)
- Skips records with `null` NPI (broken edges in the database)

---

### `get_kol_filters() → KOLFilters`
**Purpose:** Reads `doctors.csv` and returns unique sorted lists of specialties and regions.

**No async** — pure pandas, called synchronously inside the route handler.

---

### `_load_model_edges() → DataFrame`
**Purpose:** Load and normalize the 3 edge CSVs into a single DataFrame compatible with `pipeline.compute_scores()`.

Maps real CSV column names to the format expected by `pipeline.py`:

| Source CSV | Source column | Target column |
|---|---|---|
| `referral.csv` | `shared_count` | `shared_count` ✓ (already correct) |
| `referral.csv` | `year` | `year` ✓ |
| `publication.csv` | `num_publications` | `publication_count` |
| `conference.csv` | `num_conferences` | (kept in `conference_id_name` for grouping) |

---

### `_get_compute_scores() → function`
**Purpose:** Lazily imports `compute_scores` from `frontend/KOL-Influence-Mapping/pipeline.py` by adding `_STREAMLIT_DIR` to `sys.path`.

This bridges the model pipeline into FastAPI without copying code.

---

### `get_kol_top20(driver, specialty, region) → List[KOLDoctor]`
**The core function.** 6-step pipeline:

```
Step 1: Filter doctors.csv by specialty + region → get matching NPIs
Step 2: Load all 3 edge CSVs via _load_model_edges()
Step 3: Filter edges to only those involving matching NPIs
Step 4: Call pipeline.compute_scores(filtered_edges) → scored_nodes DataFrame
Step 5: Query Neo4j for real names of top 20 NPIs
Step 6: Build and return List[KOLDoctor]
```

**Name resolution priority:**
- First choice: `d.name` from Neo4j (real medical database)
- Fallback: `name` from model's `doctors.csv`

**Score fields returned:**
- `kol_score` — mean of all 4 final probabilities
- `degree_score` — referral connection frequency score
- `weighted_degree_score` — recency-weighted referral score
- `publication_score` — co-authorship score
- `conference_score` — conference attendance score

---

## 🌐 CORS Configuration

`CORSMiddleware` in `main.py` is set to `allow_origins=["*"]`, which means:
- The React dev server at `http://localhost:3000` can call the API
- Vite's proxy (`/api → http://127.0.0.1:8000`) handles the forwarding

For production, replace `"*"` with your specific allowed origin.

---

## 📋 All API Endpoints Summary

| Method | Path | Auth | Body | Description |
|---|---|---|---|---|
| `GET` | `/api/v1/health` | None | — | Health check |
| `POST` | `/api/v1/doctors/list` | None | `DoctorListRequest` | Bulk NPI → name lookup |
| `GET` | `/api/v1/doctors/{npi}/connections` | None | — | 1-hop connections for a doctor |
| `GET` | `/api/v1/kol/filters` | None | — | Available specialties + regions |
| `POST` | `/api/v1/kol/top20` | None | `KOLRequest` | Top 20 KOLs for a segment |

**Interactive docs:** `http://127.0.0.1:8000/docs`
