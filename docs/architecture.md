# RaastaWise — System Architecture Specification

> **Project Name:** RaastaWise  
> **Tagline:** *Every journey deserves a better connection.*  
> **Phase:** Phase 0 — Planning, Requirements & Architecture (Design Blueprint Only; Not Implemented)  
> **Source of Truth:** [roadmap.md](../roadmap.md)

---

## 1. Architecture Overview

RaastaWise uses a **modular shared-core, dual-interface architecture** sharing a single relational database without duplicating business logic or introducing unapproved heavy frameworks.

### 1.1 Interface 1 — Commuter and Administrator Web Application
- **Technologies:** `HTML5`, `CSS3`, `Bootstrap 5`, `Vanilla JavaScript ES6` (`Fetch API`, `async/await`, client-side form validation, `localStorage` and `sessionStorage` strictly for non-sensitive UI/temporary state).
- **Interactive Maps & Charts (`DEC-03`):** Leaflet.js + OpenStreetMap basemap tiles and Chart.js if approved by Frontend faculty; otherwise HTML5 Canvas/SVG + backend Matplotlib image/SVG endpoints. Note: OpenStreetMap basemap tiles function strictly as a **visual map background** (with ODbL attribution) and are never treated as verified transit-network data.
- **Scope:** Serves all commuter workflows (registration, login, profile, journey planning/comparison, stop directory, favourites, history, web What-If UI) and role-protected administrator workflows.

### 1.2 Python HTTP Controller (Baseline Local Server)
- **Baseline Mechanism (`DEC-02`):** Python standard-library `http.server.ThreadingHTTPServer` serving static `frontend/` assets and `/api/*` JSON endpoints from the same origin.
- **Alternative:** Flask or FastAPI may only be considered if explicitly approved by faculty under `DEC-02`.
- **Responsibilities:** Request routing, JSON parsing/serialization, input validation, `HttpOnly` cookie session verification, CSRF verification, server-side role authorization (`commuter` vs `admin`), and delegating domain operations to `raastawise_core/`.
- **Deployment Limitation:** `ThreadingHTTPServer` is intended **strictly for local academic development and demonstration**, not for direct public production exposure.

### 1.3 Shared Python Core (`raastawise_core/`)
Central Python package imported by both the Python HTTP Controller and the Streamlit Workbench:
- **OOP Domain Models (`models/`):** `Commuter`, `AdminUser`, `TransportStop`, `TransportRoute` (`AMTSRoute`, `BRTSRoute`, `MetroRoute`), `Journey`, `JourneyAnalytics`, `WhatIfScenario`.
- **Custom Data Structures (`ds/`):** From-scratch Python implementations of `Stack`, `Queue`, `CircularQueue`, `PriorityQueue`, `SinglyLinkedList`, `DoublyLinkedList`, `BinarySearchTree`, `AVLTree`, `Heap`, `HashTable`, plus sorting algorithms.
- **Routing & Journey Intelligence (`routing/`, `services/`):** Multimodal graph builder, pathfinding, fare/duration/wait calculators, configurable estimated reliability scorer, preference ranking, and stop directory services.
- **NumPy & Analytics (`analytics/`):** 1D/2D/3D NumPy computation engine, statistical summaries, weighted scoring, What-If simulation kernels, insufficient-data guards, and Matplotlib chart generators.
- **Database Repository Layer (`db/`):** Parameterized SQL access, connection/transaction management, and explicit session/audit queries.
- **Utilities & Exceptions (`utils/`, `exceptions/`):** Custom exception hierarchy, CSV I/O, datetime/peak-window helpers, `lambda`/`map`/`filter`/`reduce` filters, password hashing, and cryptographic session/CSRF helpers.

### 1.4 Interface 2 — Analytics and What-If Workbench (Streamlit)
- **Technologies:** `Streamlit`, `Matplotlib`, `NumPy`, and shared Python analytics modules.
- **Process Boundary:** Runs as an **independent Python process** (separate port from the HTML/JS HTTP Controller).
- **Data Access & Session Boundary:** Connects primarily to **aggregated, non-PII database views** using **read-only database credentials**. Streamlit and the HTML/JS browser application **do not automatically share authentication sessions or cookies**, and credentials/tokens are **never** passed through URL query parameters.

---

## 2. System Architecture Diagram

```mermaid
flowchart TB
    Commuter["Commuter (Browser)"]
    Admin["Administrator (Browser)"]
    Analyst["Commuter / Analyst (Analytics Browser)"]

    subgraph DataPrep["Offline Data Ingestion & Preparation (Phase 2)"]
        Sources["Official Portals / OSM Overpass / Survey / Field Logs"]
        Scripts["Python Validation, Cleaning & Derivation Scripts"]
        CSVs["Classified CSVs (OFFICIAL, FIELD_COLLECTED, DERIVED, SIMULATED)"]
        Sources --> Scripts --> CSVs
    end

    subgraph WebProcess["Process 1: Primary Web Application"]
        Frontend["HTML5 / CSS3 / Bootstrap 5 / Vanilla JS ES6 (Fetch + Non-Sensitive Storage)"]
        Controller["Python HTTP Controller (Stdlib ThreadingHTTPServer: Static + /api/* JSON + Cookies + CSRF)"]
        Frontend <-->|"Same-Origin HTTP/JSON + HttpOnly Cookies"| Controller
    end

    subgraph CorePkg["Shared Python Core Package: raastawise_core/"]
        Domain["OOP Models & Functional Utils"]
        DS["10 Custom Data Structures & Sorting"]
        Routing["Multimodal Routing & Journey Intelligence"]
        NumPyAnalytics["NumPy Engine (1D/2D/3D) & Matplotlib Charts"]
        Repo["Parameterized SQL Repository Layer"]
        Domain --- Routing
        DS --- Routing
        Routing --- NumPyAnalytics
        Domain --- Repo
        NumPyAnalytics --- Repo
    end

    subgraph StreamlitProcess["Process 2: Analytics & What-If Lab"]
        Streamlit["Streamlit App (Interactive Filters, What-If Sliders, Matplotlib Views)"]
    end

    DB[("Relational Database (PostgreSQL 16+ or MySQL 8.0+ per DEC-01)")]

    Commuter -->|"HTTPS/HTTP UI"| Frontend
    Admin -->|"HTTPS/HTTP Admin UI"| Frontend
    Analyst -->|"HTTP Localhost Analytics"| Streamlit

    Controller -->|"Python Imports"| CorePkg
    Streamlit -->|"Python Imports (Analytics + NumPy + Charts)"| NumPyAnalytics
    Streamlit -->|"Read-Only Non-PII Aggregated Views"| DB
    Repo -->|"Parameterized Read/Write SQL + Transactions"| DB
    CSVs -->|"Validated Seeding Script (Phase 3)"| DB
```

---

## 3. Component Responsibilities

| Component | Primary Responsibilities | Explicit Non-Responsibilities (Separation of Concerns) |
|---|---|---|
| `frontend/` | Responsive Bootstrap 5 UI, client-side form validation, interactive maps/charts, `Fetch API` calls, `localStorage` UI prefs, `sessionStorage` temporary comparison state, XSS-safe DOM rendering. | Does **not** store auth tokens, enforce authoritative RBAC, compute authoritative fares/scores, or access the database directly. |
| `api/` (`ThreadingHTTPServer`) | Serves static `frontend/` files, parses HTTP requests/cookies, enforces CSRF and session checks, authorizes `admin` routes, invokes `raastawise_core/`, returns uniform JSON error/data envelopes. | Does **not** duplicate routing math, NumPy statistics, or raw SQL strings. |
| `raastawise_core/` | Single source of truth for domain rules, OOP entities, custom data structures, multimodal routing, fare/wait/reliability calculations, NumPy analysis, Matplotlib rendering, and parameterized SQL repositories. | Does **not** embed HTML templates or Streamlit widget state. |
| `streamlit_app/` | Interactive analytical filtering, Matplotlib visual dashboard, and What-If simulation sliders calling `raastawise_core/analytics/` and read-only aggregated DB views. | Does **not** manage user accounts, write PII, or accept URL-passed auth/admin tokens. |
| `sql/` & RDBMS | Persistent BCNF storage, integrity constraints, views, stored procedures, SQL functions, trigger-based audit logging, ACID transactions, and indexed queries. | Does **not** store plaintext passwords or unhashed session tokens. |
| `scripts/` | Offline dataset validation, anonymization, derived distance/baseline generation, seeded `SIMULATED` generation, and transactional DB seeding. | Does **not** run inside request-response web paths. |

---

## 4. End-to-End Data Flows

1. **User Registration & Authentication Flow:**
   - Commuter submits registration/login form -> JS validates fields and sends `POST /api/auth/register` or `/api/auth/login` via `Fetch API` (`credentials: 'same-origin'`) -> Controller validates payload -> Repository hashes password (`pbkdf2_hmac`) or verifies stored hash -> On login, server generates high-entropy random token (`secrets.token_urlsafe`), stores SHA-256 `token_hash` + expiry + CSRF token in `user_sessions` (rotating prior session), and responds with `Set-Cookie: rw_session=...; HttpOnly; SameSite=Lax` (+ `Secure` over HTTPS).
2. **Journey Planning & Comparison Flow:**
   - Commuter selects distinct origin/destination stops, mode filter, time slot, and preferences -> `POST /api/journeys/plan` -> Routing Engine builds/queries multimodal graph (`HashTable` stop index + pathfinding) -> Calculates duration, walking distance, waiting time, transfers, fare, estimated reliability (+ confidence indicator) -> NumPy weighted scorer normalizes candidate matrix and ranks options via custom `PriorityQueue` -> JSON response rendered as comparison cards and map polylines.
3. **Transport Stop Search Flow:**
   - Commuter queries `stops.html` (search text, mode filter, sort column, page) -> `GET /api/stops?...` -> Parameterized SQL query (or `AVLTree`/`HashTable` cached lookup) returns paginated stops -> Selecting a stop calls `GET /api/stops/{id}` returning facilities, landmarks, and walking-connected stops.
4. **Journey History & Favourite Persistence Flow:**
   - Authenticated commuter clicks "Log Journey" or "Save Favourite" -> `Fetch API` sends request with `HttpOnly` cookie + `X-CSRF-Token` -> Controller verifies session & CSRF -> Repository executes parameterized `INSERT` inside a DB transaction (writing parent `journeys` row + child `journey_segments`) -> Returns `201 Created`.
5. **Analytics Processing Flow:**
   - Streamlit (via read-only non-PII views) or `GET /api/analytics/*` pulls classified records (`OFFICIAL`, `FIELD_COLLECTED`, `DERIVED`, or opt-in `SIMULATED`) -> `analytics/numpy_engine.py` constructs 1D/2D/3D arrays and computes KPIs -> Longitudinal daily/monthly functions verify minimum dated-observation thresholds (returning an insufficient-data status if unmet) -> `charts.py` renders Matplotlib figures with explicit provenance watermarks.
6. **What-If Simulation Flow:**
   - User adjusts walking-distance reduction % (`0–100%`), waiting-time reduction % (`0–100%`), configurable `fare_change_percent` (`-100%` to `+100%`, where `-100%` reduces fare to zero, `0%` makes no change, and `+100%` doubles baseline fare — provisional simulator bounds, not actual fare policies), or preference weights in Streamlit or `simulator.html` (frontend sliders enforce `min`/`max` bounds and display the active percentage and resulting simulated fare clearly) -> `POST /api/simulations/what-if` validates incoming parameters independently on the server, **rejecting any out-of-range value (`fare_change_percent < -100` or `> +100`, reductions `< 0` or `> 100`) with HTTP `400` and a structured validation error (never silently clamping invalid API inputs)** -> Valid inputs trigger the NumPy vectorized simulation kernel on baseline route arrays while ensuring simulated fares cannot become negative and keeping original baseline fares unchanged -> Computes before/after deltas and updated route scores -> Outputs tagged explicitly as `SIMULATED` (never merged into empirical baselines).
7. **Administrator Data Management Flow:**
   - Admin performs user/mode/stop/route/journey CRUD or CSV upload in `admin.html` -> Controller verifies `HttpOnly` session cookie, `role == 'admin'`, and `X-CSRF-Token` -> DB transaction executes changes (using `SAVEPOINT` for batch CSV imports) -> DB `AFTER INSERT/UPDATE/DELETE` triggers automatically record before/after snapshots in `admin_activity_logs`.
8. **Dataset Ingestion & Validation Flow:**
   - Raw data (`data/raw/`) collected from verified official portals, OSM Overpass, field audits, and anonymized survey -> Python cleaning/anonymization scripts enforce bounds and strip PII -> Derived scripts compute deterministic walk/route baselines -> Validator verifies schemas and `data_source_type` -> Clean CSVs saved to `data/processed/` (and synthetic data isolated in `data/simulated/`) for Phase 3 DB seeding.

---

## 5. Authentication and Security Architecture

- **Server-Managed Sessions:** Session state lives exclusively in the database (`user_sessions`) and server memory/cookies.
- **Cryptographic Token Hygiene:** Session identifiers are generated with `secrets.token_urlsafe(32)`. Only the **SHA-256 hash (`token_hash`)** is stored in `user_sessions`; raw tokens are never persisted in the DB.
- **Cookie Security Flags:** Session cookies are issued with `HttpOnly` (inaccessible to `document.cookie`), `SameSite=Lax` (or `Strict` where compatible with navigation), and `Secure` when served over HTTPS.
- **Lifecycle Controls:** Sessions enforce idle and absolute expiration timestamps, immediate server-side deletion/revocation on logout, and **session ID rotation** upon login and password/role changes.
- **CSRF Protection:** All cookie-authenticated state-changing requests (`POST`, `PUT`, `PATCH`, `DELETE`) require a valid per-session CSRF token delivered in a custom request header (e.g., `X-CSRF-Token`) and verified server-side.
- **Browser Storage Boundary:** `localStorage` stores only theme/UI preferences/non-sensitive settings; `sessionStorage` stores only temporary comparison selections and draft planner inputs. **No authentication secrets or tokens are ever stored in browser storage.**
- **URL Hygiene:** Authentication tokens and administrator credentials are **never** placed in URL query strings.
- **Authorization & Data Layer Hardening:** Every `/api/admin/*` endpoint enforces `role == 'admin'` on the server; all SQL queries use bound parameters; all passwords use per-user salted `hashlib.pbkdf2_hmac`; all dynamic text in JS is escaped via `textContent` / safe DOM APIs.

---

## 6. Database Architecture (Conceptual)

> **Phase Boundary:** Exact table DDL, column types, indexes, and 1NF–BCNF normalization proofs belong to **Phase 3** and are intentionally not finalized here.

- **Target Paradigm:** Normalized relational database (targeting BCNF) managed by PostgreSQL 16+ or MySQL 8.0+ (`DEC-01`).
- **Conceptual Entity Domains:**
  1. **Identity & Security Domain:** Users, `user_sessions` (storing `token_hash`, expiry, CSRF metadata), and immutable `admin_activity_logs` populated by triggers.
  2. **Transit Network Domain:** Transportation modes (with configurable reliability parameters), transport stops, facilities, nearby landmarks, inter-stop walking connections, transport routes, ordered route-stop sequences, and fare rules.
  3. **Commuter Mobility Domain:** Saved favourite routes, planned/logged journeys with ordered segments, anonymized survey observations, and saved What-If scenario configurations.
- **Provenance Scoping Rule:** `data_source_type` (`OFFICIAL`, `FIELD_COLLECTED`, `DERIVED`, `SIMULATED`) is stored on **mobility, stop/route, journey, survey, and scenario evidence entities**—**not** on unrelated authentication or administrative audit tables.
- **Read-Only Analytics Boundary:** Analytical SQL views expose aggregated, non-PII mobility summaries for read-only consumption by the Streamlit workbench.

---

## 7. Data Ingestion & External Reference Lineage Architecture

```
[Official Portals / Field Logs / Survey]      [OpenStreetMap Overpass / Community Data]
                  |                                              |
                  |                                              v  (External Reference Staging:
                  |                                                  verification_status = UNVERIFIED_EXTERNAL_REFERENCE;
                  |                                                  never enters authoritative route/fare DB directly)
                  |                                              |
                  |                             [Independent Official or Field Verification Gate]
                  |                                              | (Promoted ONLY if verified; unverified excluded)
                  +----------------------+-----------------------+
                                         |
                                         v  (Lawful capture; zero ToS-violating scraping)
                                 data/raw/ (immutable originals; raw PII stripped)
                                         |
                                         v  (Python cleaning, anonymization, deduplication)
                     Validation Gate (schemas, bounds, consent, source-lineage metadata)
                                         |
                          +--------------+--------------+
                          |                             |
                          v                             v
                   data/processed/               data/simulated/
                (OFFICIAL, FIELD_COLLECTED,       (SIMULATED only;
                       DERIVED)                    seeded generator)
                          |                             |
                          +--------------+--------------+
                                         |
                                         v  (Transactional seeding script in Phase 3)
                                Relational Database
```

- **Four Preserved Classifications:** Canonical project records use strictly the four approved classifications (`OFFICIAL`, `FIELD_COLLECTED`, `DERIVED`, `SIMULATED`) without introducing an unapproved fifth classification.
- **External Reference Lineage & OSM Staging Rules:** Community-contributed geographic data (such as OpenStreetMap Overpass extracts) must **not** automatically be labelled `OFFICIAL` or `FIELD_COLLECTED`. Instead, external reference records carry separate source-lineage metadata (`source_origin`, `source_url`, `source_license`, `source_accessed_at`, `source_record_id`, `attribution`, `verification_status`) and remain in an explicit unverified external-reference staging state (`UNVERIFIED_EXTERNAL_REFERENCE`). Unverified OSM records may guide candidate location/connection discovery, but before promotion into canonical transit tables they must be independently verified via an official source or direct team field observation and classified according to the verification evidence actually used (preserving ODbL attribution). Any unverified record remains excluded from authoritative routing and fare claims. Visual OSM basemap tiles in the UI are purely background layers and are distinct from verified transit datasets.
- **Provenance & Quality Controls:** Every ingested batch records source URL/origin, capture date, and validation summary in `docs/data_source_register.md` (Phase 2). Survey responses undergo consent verification (`consent_given == True`), PII removal, configurable sanity-bound checks, missing-value flagging (never silently overwriting raw values), and near-duplicate filtering.

---

## 8. Routing, Network Coverage & Journey Scoring Design

### 8.1 Conceptual Multimodal Graph & Algorithms
- **Graph Model:** Directed weighted multigraph $G = (V, E)$ where vertices $V$ represent `TransportStop` nodes (tagged with mode `AMTS`, `BRTS`, or `METRO`) and edges $E$ represent:
  - **Transit Segments:** Directed `(stop_u -> stop_v)` along an active route with segment distance, travel time, and route/mode identifier.
  - **Walking Transfers (`WALK_TRANSFER`):** Bidirectional pedestrian edges linking nearby stops (same or different modes) whose Haversine/network walking distance is within a configurable threshold (provisional default `<= 800 m`).
- **Candidate Search Algorithms (Conceptual — To Be Implemented in Phase 6):**
  - **BFS / Unweighted Hop Search:** Baseline minimum-transfer / fewest-hop exploration.
  - **Dijkstra's Algorithm (Label-Setting on State `(stop_id, current_route_id)`):** Optimal single-criterion paths incorporating transfer penalties and mode-change costs.
  - **Yen's $K$-Shortest Paths / Constrained Multi-Label Search:** Generates $K$ distinct, realistic multimodal route alternatives (e.g., direct AMTS vs BRTS+Walk vs Metro+AMTS) for side-by-side comparison.

### 8.2 Provisional Ahmedabad Pilot Coverage Strategy (Section 10.1)
Because citywide official bulk GTFS/CSV availability is currently unverified (`BLK-01`), Phase 2 will verify official sources first and, if needed, scope the initial verified network using objective pilot selection criteria.

- **Candidate Pilot Corridors / Hubs (Provisional Candidates — Not Yet Verified Coverage):**
  - Navrangpura / Gujarat University
  - Paldi
  - Lal Darwaza
  - Kalupur Railway Station
  - SG Highway
  - Maninagar
  - Sabarmati / Motera
  - Vastral
- **Objective Corridor Selection Criteria:**
  1. Availability of lawful, source-backed route and schedule information (`OFFICIAL` or verified OSM/PTNA).
  2. Availability of ordered stop-sequence data.
  3. Multimodal connectivity (overlap or proximity across AMTS, BRTS, and Ahmedabad Metro).
  4. Interchange usefulness for student, young-professional, and daily commuter flows.
  5. Availability of verified geographic coordinates (`lat`, `lon`).
  6. Feasibility of lawful field verification for stop facilities, landmarks, and transfer walk paths.
  7. Manageable academic project scale allowing thorough data validation and testing.
- **Exact route IDs and stop lists will be finalized only after Phase 2 source verification.**

### 8.3 Provisional Journey Scoring Formula (Section 10.2)
RaastaWise evaluates candidate routes using a **transparent, configurable, normalized weighted scoring model** producing an overall score in $[0, 100]$ (higher is better for the user's preference profile). **Default weights are provisional initial settings requiring team validation and do not represent an objectively measured external quality rating.**

#### Step 1 — Metric Extraction (6 Configurable Dimensions)
For each candidate journey $j$ in candidate set $C = \{1, \dots, K\}$:
1. $d_j$: Estimated journey duration (minutes) — **lower is better**
2. $w_j$: Total walking distance (meters) — **lower is better**
3. $t_j$: Estimated waiting time (minutes) — **lower is better**
4. $f_j$: Estimated fare / transportation expense (INR) — **lower is better**
5. $x_j$: Number of transfers — **lower is better**
6. $r_j$: Estimated route reliability score in $[0, 100]$ — **higher is better**

#### Step 2 — Min-Max Normalization Across Candidate Set $C$
To make heterogeneous units (minutes, meters, INR, counts) comparable across candidate routes for the same origin–destination query:
- For **lower-is-better** metrics $m \in \{d, w, t, f, x\}$:
  $$n_{m,j} = \frac{\max_{k \in C}(m_k) - m_j}{\max_{k \in C}(m_k) - \min_{k \in C}(m_k)}$$
- For **higher-is-better** metric $r$:
  $$n_{r,j} = \frac{r_j - \min_{k \in C}(r_k)}{\max_{k \in C}(r_k) - \min_{k \in C}(r_k)}$$
- **Edge Case Rules:**
  - **Zero-range across two or more candidates ($|C| \ge 2$ and $\max_{k \in C}(m_k) = \min_{k \in C}(m_k)$):** Assign the **neutral normalized value $n_{m,j} = 0.5$** for that dimension so identical candidates are neither artificially rewarded (`1.0`) nor penalized (`0.0`) on a dimension that does not distinguish between them.
  - **Single-candidate set ($|C| = 1$):** Display all available individual journey metrics (duration, walking distance, waiting time, transfers, fare, estimated reliability + confidence badge), and display the comparative weighted score as **`N/A` / `"Not enough alternatives to compare"`**. Do **not** assign an artificial score of `100` and do **not** claim the sole route is objectively optimal.
  - **Missing metric value:** If an optional reliability estimate is unavailable, impute using the neutral normalized value (`0.5`) and downgrade the route's separate **confidence / evidence-quality indicator** (`Low`), never fabricating high precision; missing core path metrics (`d`, `f`, `w`) invalidate the candidate from scoring.

#### Step 3 — Weighted Composite Score
Given configurable preference weights $W = (w_d, w_w, w_t, w_f, w_x, w_r)$ normalized so $\sum w_m = 1$:
$$\text{Score}_j = 100 \times \left( w_d n_{d,j} + w_w n_{w,j} + w_t n_{t,j} + w_f n_{f,j} + w_x n_{x,j} + w_r n_{r,j} \right) \quad \text{for } |C| \ge 2$$

#### Provisional Default Weights & Preference Presets
All six weights are stored in configuration and can be customized by user sliders:

| Preset Profile | Duration ($w_d$) | Walking ($w_w$) | Waiting ($w_t$) | Fare ($w_f$) | Transfers ($w_x$) | Est. Reliability ($w_r$) | Sum |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Balanced (Provisional Default)** | `0.28` | `0.15` | `0.15` | `0.18` | `0.12` | `0.12` | `1.00` |
| **Fastest** | `0.45` | `0.10` | `0.20` | `0.05` | `0.10` | `0.10` | `1.00` |
| **Cheapest** | `0.12` | `0.10` | `0.08` | `0.50` | `0.10` | `0.10` | `1.00` |
| **Minimum Walking** | `0.15` | `0.45` | `0.10` | `0.10` | `0.12` | `0.08` | `1.00` |
| **Minimum Transfers** | `0.18` | `0.15` | `0.10` | `0.10` | `0.37` | `0.10` | `1.00` |

- **Custom User Preferences:** When a user adjusts sliders, raw weights are re-normalized ($w'_m = u_m / \sum u_k$); custom weights summing to zero (`sum <= 0`) must be rejected with a validation error.
- **Relative Interpretation & Scope Clarifications:**
  - The weighted score is strictly **relative to the candidate routes returned for a particular origin–destination query**.
  - Scores from different origin–destination queries or different candidate filter sets must **not** be interpreted as directly comparable absolute quality ratings.
  - **Estimated Reliability & Confidence Display:** Reliability confidence remains **separate** from the weighted score. Every route card displays the estimated reliability score alongside an explicit **Confidence / Evidence-Quality Badge** (`High`, `Medium`, `Low`, or `Provisional Heuristic`) indicating whether the estimate comes from verified empirical/survey observations or provisional mode defaults—explicitly distinguishing it from measured on-time performance.

---

## 9. Numerical and Analytics Architecture

- **Data Pipeline:** Read-only aggregated DB views / repository queries -> Python domain objects -> **NumPy Engine** (`1D` metric vectors, `2D` `(num_journeys, 6_metrics)` matrices, `3D` `(num_corridors_or_modes, num_time_periods, num_metrics)` tensors) -> statistical aggregates & What-If kernels -> **Matplotlib** figures + JSON metrics -> **Streamlit** & **Web Dashboard**.
- **Sufficiency Gating:** Longitudinal daily/monthly views check minimum dated empirical observations per time bucket before rendering trend curves; if insufficient (e.g., only a one-time cross-sectional survey exists), the analytics service returns an explicit `insufficient_data` payload rendered as a clear notice rather than fabricating historical trends.

---

## 10. Deployment Boundaries

- **Local Academic Demonstration Scope:** Both processes (`ThreadingHTTPServer` on local port e.g. `8000` and Streamlit on local port e.g. `8501`) bind to localhost (`127.0.0.1`) for local academic development, testing, and faculty viva demonstration.
- **Public Deployment Boundary:** Direct internet exposure of `ThreadingHTTPServer` or unhardened local Streamlit instances is explicitly out of scope. Any future public hosting would require a separately approved reverse-proxy TLS termination, production WSGI/ASGI serving, hardened database network isolation, and security review.
