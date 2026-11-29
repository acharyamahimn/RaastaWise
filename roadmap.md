# RaastaWise — Master Development Roadmap

> **Tagline:** *Every journey deserves a better connection.*  
> **Domain:** Smart Mobility, Urban Transportation, and Data Analytics  
> **Initial Geographical Focus:** Ahmedabad, Gujarat, India  
> **Repository:** <https://github.com/acharyamahimn/RaastaWise>  
> **Methodology:** Gravitas Engineering Reliability Discipline (scoped contracts, evidence-backed verification, zero unverified claims)

---

## 1. Progress Summary

> **Checkbox Policy:** Every task below starts unchecked (`[ ]`). A task may be checked (`[x]`) **only** after the corresponding artifact, code, schema, or test has been implemented and verified with observed output. Never mark a phase complete solely because planning documentation exists.

| Phase | Title | Total Tasks | Completed | Blocked | Status |
|---|---|---:|---:|---:|---|
| Phase 0 | Planning, Requirements & Architecture | 16 | 0 | 0 | Pending |
| Phase 1 | Environment, Repository & Team Foundation | 13 | 0 | 0 | Pending |
| Phase 2 | Data Collection, Survey & Preparation | 24 | 0 | 0 | Pending |
| Phase 3 | Database Design & SQL Implementation | 23 | 0 | 0 | Pending |
| Phase 4 | Python Foundation & OOP Domain Layer | 18 | 0 | 0 | Pending |
| Phase 5 | Custom Data Structures & Algorithms (Python) | 19 | 0 | 0 | Pending |
| Phase 6 | Journey Intelligence & Routing Engine | 16 | 0 | 0 | Pending |
| Phase 7 | NumPy Numerical Mobility Analysis | 16 | 0 | 0 | Pending |
| Phase 8 | Analytics & Visualization (Matplotlib + Streamlit) | 23 | 0 | 0 | Pending |
| Phase 9 | What-If Scenario Simulator | 11 | 0 | 0 | Pending |
| Phase 10 | Frontend Development (HTML5 / Bootstrap 5 / ES6) | 20 | 0 | 0 | Pending |
| Phase 11 | Application Integration & Session Architecture | 13 | 0 | 0 | Pending |
| Phase 12 | Administrator Dashboard & Operations | 12 | 0 | 0 | Pending |
| Phase 13 | Testing, Security & Performance Optimization | 16 | 0 | 0 | Pending |
| Phase 14 | Documentation, Syllabus Mapping & Final Demo | 15 | 0 | 0 | Pending |
| **Total** | **All Phases (0–14)** | **255** | **0** | **0** | **Initialized** |

---

## 2. Pending Decisions and Blockers

| ID | Category | Item / Question | Impact | Owner | Status |
|---|---|---|---|---|---|
| `DEC-01` | Database | Choose primary RDBMS: **PostgreSQL 16+** (recommended for SQL strictness, `EXPLAIN ANALYZE`, window functions) vs **MySQL 8.0+** (if DBMS syllabus mandates MySQL Workbench / MySQL procedural syntax). | Phase 3, 11 | Team + DBMS Faculty | Open |
| `DEC-02` | Integration | Confirm whether the Python HTTP controller uses **Python stdlib `http.server.ThreadingHTTPServer`** (zero external framework dependencies, default recommendation) OR whether **Flask / FastAPI** is permitted by faculty as a lightweight JSON API. | Phase 1, 11 | Team + Web/Python Faculty | Open |
| `DEC-03` | Frontend Libraries | Confirm whether **Leaflet.js** (for interactive maps) and **Chart.js** (for interactive JS charts alongside Matplotlib) via CDN/local vendor are permitted under the Frontend syllabus, or whether interactive JS visualizations should consume backend-generated SVG/Matplotlib/HTML Canvas directly. | Phase 10 | Team + Frontend Faculty | Open |
| `DEC-04` | ML Extension | Decide after Phase 2 data audit whether a **separately approved ML extension** (e.g., `scikit-learn` or pure-NumPy regression for journey/wait-time estimation) is warranted by dataset size (>= 500 clean labelled observations) or remains strictly algorithmic/statistical. | Phase 6, 7 | Team + Analytics Faculty | Open |
| `DEC-05` | Survey Ethics | Confirm academic department requirements for informed consent text, anonymization retention window, and sample size target (recommended: 60–120 commuter responses). | Phase 2 | Team + Project Guide | Open |
| `BLK-01` | Official Data | Downloadable official bulk datasets (CSV/GTFS/API) from AMTS, Janmarg BRTS, GMRC Metro, and AMC/`data.gov.in` have **not yet been verified** for completeness, schema, currency, or license. | Phase 2, 6 | Data Lead | Unverified |
| `BLK-02` | Repository Access | Remote `https://github.com/acharyamahimn/RaastaWise` is currently empty (0 commits/branches observed via GitHub API and `git ls-remote`). Collaborator push permissions and branch protection rules must be confirmed by the repository owner (`acharyamahimn`). | Phase 1 | Repo Owner | Open |

---

## 3. Completed Milestones

- _No implementation milestones completed yet. Only roadmap initialization (`roadmap.md`) has been performed._

---

## 4. Project Identity & Fixed Scope Guardrails

### 4.1 Project Identity
- **Project Name:** RaastaWise
- **Tagline:** Every journey deserves a better connection.
- **Target Users:** College students, young professionals, daily commuters, and working adults in Ahmedabad, Gujarat, India.
- **Supported Modes:** AMTS (city buses), BRTS / Janmarg (dedicated corridor buses), Ahmedabad Metro (GMRC Blue & Red lines + active corridors), Walking connections, and Multimodal combinations.
- **Core Comparison Metrics:** Estimated journey duration, walking distance, waiting time, transportation expenses (fare in INR), number of transfers, route reliability score, and overall weighted journey score.

### 4.2 Strictly Excluded Features (Do NOT Implement)
The following features are **permanently out of scope** and must not be introduced in any module, database table, UI view, or report:
1. Commuter account categories (e.g., Student, Working Professional, General Commuter as user account types).
2. Multi-language / language-selection UI features.
3. User ratings, star scores, or user-generated reviews for transport stops.
4. Last-verification timestamps on stops or civic records.
5. Last-Mile Connectivity Analysis as a separate standalone module (walking distance exists **only** as an attribute of journey calculation and stop-to-stop transfers).
6. Accessibility Intelligence, accessibility scoring, or accessibility improvement simulation.
7. Footpath condition analysis or footpath improvement simulation.
8. Community Reporting System, Commuter Feedback System, civic issue reporting/management, issue verification, feedback management, or geographic issue visualization.
9. Commuter satisfaction analysis.

> **Demographic Data Rule:** Analytics Dashboard/Visualization includes *commuter demographic analysis using appropriate, voluntarily collected data* (e.g., voluntary survey age bracket or travel-frequency tier in anonymized analytics). This must **never** create commuter account categories in User Management.

---

## 5. Architecture & Technology Decisions

### 5.1 Recommended System Architecture (Realistic, Modular, No Unnecessary Frameworks)

```
+-------------------------------------------------------------------+
|                     USER INTERFACES (TWO PROCESSES)               |
|                                                                   |
|  1. Commuter & Admin Web App          2. Analytics & What-If Lab  |
|     HTML5 + CSS3 + Bootstrap 5           Streamlit (Python)       |
|     Vanilla JS ES6 (Fetch API,           Interactive Sliders,     |
|     localStorage/sessionStorage,         NumPy Simulators,        |
|     Maps, Modals, Validation)            Matplotlib Charts        |
|               |                                  |                |
|               | HTTP/JSON (Fetch API)            | Direct Python  |
|               v                                  | Imports        |
|  +----------------------------------------+      |                |
|  | Python HTTP Controller                 |      |                |
|  | (Stdlib ThreadingHTTPServer + JSON;    |      |                |
|  |  Flask/FastAPI only if DEC-02 approved)|      |                |
|  +----------------------------------------+      |                |
|               |                                  |                |
+---------------|----------------------------------|----------------+
                v                                  v
+-------------------------------------------------------------------+
|                SHARED PYTHON CORE (`raastawise_core/`)            |
|  - OOP Domain Models (Commuter, TransportStop, TransportRoute,    |
|    Journey, JourneyAnalytics)                                     |
|  - Custom Data Structures (`ds/`: Stack, Queue, CircularQueue,    |
|    PriorityQueue, SinglyLinkedList, DoublyLinkedList, BST, AVL,   |
|    Heap, HashTable + Sorting)                                     |
|  - Journey Intelligence & Scoring Engine                          |
|  - NumPy Numerical Analysis Engine (1D/2D/3D arrays, stats)       |
|  - Data Access / Repository Layer (parameterized SQL)             |
+-------------------------------------------------------------------+
                                |
                                v
+-------------------------------------------------------------------+
|            SHARED RELATIONAL DATABASE (MySQL 8 / PostgreSQL 16)   |
|  Tables (BCNF), Views, Stored Procedures, Functions, Triggers,    |
|  Audit Trails, Transactions (COMMIT/ROLLBACK/SAVEPOINT)           |
+-------------------------------------------------------------------+
```

### 5.2 Integration Strategy Evaluation
| Option | Description | Pros | Cons | Recommendation |
|---|---|---|---|---|
| **Option A (Recommended)** | HTML5/Bootstrap 5/ES6 frontend served by Python stdlib `http.server.ThreadingHTTPServer` exposing JSON endpoints + independent Streamlit app sharing `raastawise_core/` and the SQL database. | Zero unapproved web frameworks (no Flask/FastAPI/React/Node); genuine Fetch API + async JS; clean modular Python reuse; aligns 100% with syllabus. | Manual URL routing & JSON parsing in `ThreadingHTTPServer`; two separate server processes. | **Adopt as Default** |
| **Option B (Faculty-Approved Upgrade)** | Replace `ThreadingHTTPServer` with **Flask** (or **FastAPI**) JSON API + shared DB + Streamlit. | Cleaner routing, request validation, and CORS handling. | Introduces a micro-framework outside the baseline syllabus list. | **Optional only with `DEC-02` approval** |
| **Option C (Rejected)** | Pure Streamlit monolith attempting to embed all HTML/Bootstrap/JS views. | Single server process. | Cannot cleanly demonstrate Fetch API, `localStorage`/`sessionStorage`, Bootstrap 5 responsive UI, and RESTful JSON CRUD. | **Rejected** |

### 5.3 Honest Session & Authentication Boundary
- **Critical Design Constraint:** The HTML/JS web application (e.g., `http://localhost:8000`) and the Streamlit analytics workbench (e.g., `http://localhost:8501`) run as **two independent server processes** and **do not automatically share browser sessions or authentication state**.
- **Design Solution:**
  1. All authenticated commuter and administrator workflows (Registration, Login, Profile, Journey Planner, Stop Directory, Admin CRUD) run inside the **HTML5/JS + Python HTTP Controller** application using DB-persisted session tokens (`user_sessions` table) and `sessionStorage` / `localStorage` client state.
  2. **Streamlit** serves the **Mobility Analytics, Matplotlib Visualization & What-If Simulation Workbench**, querying aggregated/non-PII database tables and views directly.
  3. If an administrator opens Streamlit from the Admin Dashboard, either (a) Streamlit presents aggregated non-PII analytics with read-only DB credentials, or (b) uses an explicit, short-lived, single-use DB-backed handoff token (`?handoff=<token>`) validated against the database — never pretending cookies carry across ports automatically.

### 5.4 Technology Choices & Rationale
- **Frontend (`HTML5`, `CSS3`, `Bootstrap 5`, `Vanilla JS ES6`):** Directly aligns with syllabus; provides responsive grids, modals, alerts, client-side validation, `localStorage`/`sessionStorage`, and `fetch()` integration without React/Node.
- **Core Backend & Analytics (`Python 3.11+`, `NumPy`, `Matplotlib`, `Streamlit`):** Directly covers Python OOP, functional utilities (`lambda`, `map`, `filter`, `reduce`), file/CSV handling, custom data structures, vectorized 1D/2D/3D numerical computing, static/exportable charts, and rapid interactive simulation UI.
- **Database (`PostgreSQL 16+` recommended, or `MySQL 8.0+` per `DEC-01`):** Full support for 1NF–BCNF normalization, foreign keys, `CHECK` constraints, views, stored procedures, SQL functions, triggers, `COMMIT`/`ROLLBACK`/`SAVEPOINT`, ACID transactions, and query plan analysis (`EXPLAIN`).
- **Map & Chart JS Rendering (`DEC-03`):** Prefer **Leaflet.js + OpenStreetMap tiles** for interactive stop/route maps if faculty approves CDN/vendor JS; otherwise use interactive HTML5 Canvas/SVG coordinate plots backed by Python/OSM coordinates.

---

## 6. Data Acquisition & Classification Strategy (Ahmedabad)

### 6.1 Mandatory Data Classification Standard
Every dataset, database record (via `data_source_type` enum/column), chart, and API response must explicitly classify data into one of four categories:
1. **`OFFICIAL`** — Verified official agency schedules, station lists, fare slabs, or municipal open data.
2. **`FIELD_COLLECTED`** — Original commuter survey responses and direct field observations (stop amenities, landmarks, verified walk paths).
3. **`DERIVED`** — Computed metrics derived deterministically from official/field data (e.g., Haversine/network walking distances, transfer counts, headway averages, reliability indices).
4. **`SIMULATED`** — Synthetic trips or parameter stress-test scenarios generated for simulation and scale testing. **Simulated data must carry an explicit visual badge/watermark and must never be presented as real Ahmedabad transit statistics.**

### 6.2 Source Investigation Register

> **Honesty Note:** Initial web reconnaissance confirmed the existence of the portals listed below, **but downloadable bulk dataset availability, completeness, freshness, and licensing have NOT yet been verified** until Phase 2 hands-on inspection.

| Source | Official / Public URL | Potentially Available Fields | Format & Access Method | Verification Status | Known / Potential Limitations | Incorporation Strategy |
|---|---|---|---|---|---|---|
| **AMTS (Ahmedabad Municipal Transport Service)** | `https://amtsamc.com` / `https://amdavadone.in` | Route numbers, origin–destination, intermediate stop names, first/last bus, timetable, fare slabs. | Web portal (Journey Planner, Search by Stop, Time Table, Fare Chart). | **Needs Verification** (existence of portal confirmed; bulk CSV/JSON download not confirmed). | Likely HTML/dynamic portal without direct open CSV download; scraping must NOT violate Terms of Service. | Inspect for official downloadable PDFs/CSVs; otherwise use lawful structured manual transcription for top academic focus corridors + cross-check with OSM/Mobility Database. |
| **Ahmedabad Janmarg Ltd (BRTS)** | `https://janmarg.in` / `https://ajl.ahmedabadcity.gov.in` / `http://www.ahmedabadbrts.org` | BRTS corridors, station names, interchange hubs, service frequency, fare structure. | Official web portals + Mobility Database feed `mdb-3131` (`https://mobilitydatabase.org/feeds/mdb-3131`) & community GTFS (`amd-gtfs`). | **Needs Verification** (official portal & `mdb-3131` listing observed; feed completeness, update date, and license unverified). | Official site may lack raw GTFS; third-party GTFS mirrors may be outdated or partial. | Download `mdb-3131` GTFS archive if license allows, validate against official BRTS corridor maps, and tag source provenance accurately. |
| **Gujarat Metro Rail Corporation (GMRC — Ahmedabad Metro)** | `https://www.gujaratmetrorail.com` | Blue Line (East-West: Thaltej Gam–Vastral Gam), Red Line (North-South: Motera Stadium–APMC + extensions), Old High Court interchange, train timings, distance-based fares. | Official web pages & published fare/schedule tables. | **Needs Verification** (official site & corridor/fare model observed; machine-readable CSV/GTFS unverified). | Usually published as web tables or PDFs rather than GTFS/CSV. | Lawfully transcribe station list, sequence, frequencies, and official fare matrix into versioned `OFFICIAL` CSVs with source citation. |
| **Ahmedabad Municipal Corporation / OGD India** | `https://data.gov.in` (AMC Smart City / transit searches) | Potential municipal transit stop lists, city infrastructure CSV/JSON datasets. | Portal search & CSV/JSON download (requires registration/API key if applicable). | **Needs Verification** (datasets may be stale, partial, or unavailable). | Indian municipal datasets on `data.gov.in` are frequently outdated or incomplete. | Query during Phase 2; incorporate only verified, non-stale datasets with exact download date recorded. |
| **OpenStreetMap (Overpass API) & PTNA** | `https://overpass-turbo.eu/` and `https://ptna.openstreetmap.de/en/config.php?network=IN-GJ-Ahmedabad` | Stop/station lat-long coordinates, stop names, `highway=bus_stop`, `railway=station`, `subway=yes`, nearby landmarks/POIs, pedestrian paths. | Overpass QL HTTP API returning JSON/GeoJSON (ODbL license, attribution required). | **Needs Verification** (query capability confirmed; completeness for all AMTS/BRTS stops in Ahmedabad unverified). | Community-mapped data may have missing AMTS stops or outdated tags. | Run scoped Overpass QL queries for Ahmedabad bounding area; cross-verify coordinates against field observations; attribute OpenStreetMap contributors. |
| **Original Commuter Survey & Field Audits** | Internal Google Form / MS Form + CSV export | Origin, destination, modes, departure slot, duration, wait time, fare, walk distance, transfers, preferences, stop facilities/landmarks. | Structured survey + direct field observation logs. | **Planned (Phase 2)** | Small academic sample size; self-reported time/distance estimation bias. | Validate, clean, anonymize, and classify strictly as `FIELD_COLLECTED`. |
| **Synthetic Mobility Generator** | Internal Python generator script | Large-scale multi-day journey logs, peak/off-peak stress scenarios. | Deterministic seeded Python + NumPy generator. | **Planned (Phase 2/7)** | Not empirical Ahmedabad behavior. | Classify strictly as `SIMULATED` and isolate in UI/analytics. |

### 6.3 Lawful Data Collection Policy
- **Zero Unauthorized Scraping:** Never scrape websites in violation of `robots.txt` or portal Terms of Service, and never bypass CAPTCHAs or anti-bot gates.
- **Scoped Corridor Strategy (Practical Realism):** Ahmedabad has 385+ AMTS routes; manually transcribing every route without a verified GTFS feed is unrealistic for a semester project. If official bulk GTFS is incomplete or unavailable, define a **representative Ahmedabad Mobility Network** (e.g., all operational Ahmedabad Metro stations, all primary BRTS corridors, and high-frequency AMTS feeder/trunk routes serving student & commuter hubs such as Navrangpura/Gujarat University, Paldi, Lal Darwaza, Kalupur Railway Station, SG Highway, Maninagar, Sabarmati/Motera, and Vastral). Document coverage boundaries transparently.

### 6.4 Original Commuter Survey Design Specification
- **Recommended Sample Size:** Target **60–120 valid responses** (minimum viable floor: 50 after cleaning).
- **Survey Method:** Online questionnaire (Google Forms / Microsoft Forms) + optional structured paper/in-person intercept at major Ahmedabad transit hubs/campuses.
- **Consent & Ethics:** Mandatory opening consent checkbox stating academic-only purpose, voluntary participation, right to skip demographic items, and no collection of names, phone numbers, emails, or student IDs.
- **Anonymization:** Strip form timestamps if needed to prevent correlation or retain only date + time-bucket; assign sequential/hashed `respondent_id` (`RESP-001` ...).
- **Survey CSV Schema (`survey_commuter_raw.csv` -> `survey_commuter_clean.csv`):**
  `respondent_id`, `consent_given`, `origin_area`, `destination_area`, `primary_mode`, `modes_used`, `departure_time_slot`, `approx_duration_min`, `approx_wait_time_min`, `travel_expense_inr`, `walking_distance_m`, `num_transfers`, `preferred_criterion`, `commute_frequency`, `voluntary_age_group`, `submission_date`, `data_source_type` (`FIELD_COLLECTED`).
- **Validation & Cleaning Rules:**
  - Reject rows where `consent_given != True`.
  - Enforce numeric bounds (`duration_min` in `[5, 240]`, `wait_time_min` in `[0, 90]`, `travel_expense_inr` in `[0, 500]`, `walking_distance_m` in `[0, 5000]`, `num_transfers` in `[0, 5]`).
  - Handle missing optional values explicitly (`NaN`/NULL flagged; impute wait/walk only in `DERIVED` copies with imputation logged, never overwrite raw values).
  - Deduplicate exact/near-duplicate rapid submissions (same `submission_date`, `origin_area`, `destination_area`, `departure_time_slot`, `approx_duration_min`, `travel_expense_inr`).

---

## 7. Model Training & Prediction Strategy

### 7.1 Honest Justification Assessment
- **Current Reality:** Real-time GPS bus telemetry and historical multi-month AVL/AFC smartcard logs from AMTS/BRTS/GMRC are not publicly verified. A small academic survey (60–120 rows) is **insufficient** to reliably train and generalize complex machine learning models without severe overfitting.
- **Primary Core Approach (No Fake ML):** RaastaWise Phase 6 will use **transparent algorithmic & statistical estimation**:
  - **Journey Duration:** `sum(segment_distance / mode_effective_speed(peak_flag)) + sum(stop_dwell) + sum(transfer_walk_time) + sum(estimated_wait_time)`.
  - **Waiting Time:** Schedule headway-based expected wait (`headway / 2` for uniform arrivals, adjusted by peak-hour congestion/reliability multiplier calibrated from survey statistics).
  - **Peak-Hour Estimation:** Empirical time-window multipliers (Morning Peak `08:30–11:00`, Evening Peak `17:30–20:30`, Off-Peak) computed with NumPy means, medians, and percentiles.

### 7.2 Separately Approved ML Extension Evaluation (`DEC-04`)
Machine Learning will **only** be added if explicitly approved under `DEC-04` **and** dataset volume/quality gates are met (recommended >= 500 clean, non-duplicate, leakage-free observations — never pretending simulated data reflects real transit physics).

| Candidate Task | Prediction Objective | Required Input Features | Target Variable | Minimum Dataset Gate | Split & Validation | Evaluation Metrics | Permitted Library | Key Limitations |
|---|---|---|---|---|---|---|---|---|
| **1. Journey Duration Prediction** | Predict door-to-door trip duration (minutes). | `mode_sequence`, `total_distance_km`, `num_stops`, `num_transfers`, `walking_distance_m`, `time_slot`, `is_peak_hour`, `day_type`. | `actual_duration_min` (float) | >= 500 empirical/validated trips; < 5% missingness. | Stratified 70% train / 15% val / 15% test + 5-fold CV (`random_state=42`). | MAE, RMSE, MAPE, $R^2$ | `scikit-learn` (or pure NumPy Ridge if `sklearn` excluded) | Sensitive to unmeasured traffic disruptions & weather. |
| **2. Waiting-Time Estimation** | Estimate expected boarding wait time at a stop (minutes). | `stop_id`/`zone`, `mode`, `route_headway_min`, `time_slot`, `is_peak_hour`, `is_interchange`. | `observed_wait_min` (float) | >= 400 stop-level wait observations across peak/off-peak. | Time-bucket stratified 80/20 split + 5-fold CV. | MAE, RMSE, 90th-percentile error | `scikit-learn` / NumPy | Self-reported survey wait times exhibit rounding bias (5/10/15 min). |
| **3. Peak-Hour Delay / Travel-Time Band** | Estimate peak-hour travel-time inflation factor or delay tier. | `corridor_id`, `mode`, `hour_of_day`, `baseline_offpeak_min`, `num_intersections`. | `peak_multiplier` or `delay_min` | >= 500 paired peak/off-peak corridor samples. | Group-aware split by corridor/day. | MAE, RMSE (regression) / F1 (if banded) | `scikit-learn` / NumPy | Cannot predict rare incidents without live feed. |

> **Strict Rule:** RaastaWise shall **never** claim a trained ML model in UI, reports, or presentations unless reproducible training scripts, versioned datasets, evaluation metrics output, and saved model artifacts exist in the repository.

---

## 8. Academic Concept-to-Product Mappings

### 8.1 Custom Python Data Structures Mapping (Section K)
All 10 structures must be built from scratch using Python classes/nodes/arrays (not wrapping built-in `dict` or `list` methods as the implementation).

| Data Structure | Implementation Mechanism | RaastaWise Product Use Case | Demonstrated Operations |
|---|---|---|---|
| **Stack** | Node-based or fixed-capacity pointer stack (`_Node`) | Commuter UI navigation/route-comparison history & What-If parameter undo stack. | `push`, `pop`, `peek`, `is_empty`, `size` |
| **Queue** | Linked FIFO queue (`head`/`tail` pointers) | Incoming journey-planning request & batch analytics ingestion queue. | `enqueue`, `dequeue`, `front`, `search` |
| **Circular Queue** | Fixed-size ring buffer array with `front`, `rear`, `count` | Rolling window of the latest $N$ commuter searches / active telemetry buffer in memory. | `enqueue`, `dequeue`, `is_full`, `is_empty`, wrap-around indexing |
| **Priority Queue** | Binary min-heap / max-heap backed priority queue | Ranking candidate multimodal journeys by lowest duration, lowest fare, or highest overall journey score. | `insert` (enqueue with priority), `extract_best`, `peek`, `update_priority` |
| **Singly Linked List** | `StopNode(data, next)` chain | Representing sequential ordered stops along an AMTS/BRTS/Metro route in one direction. | `insert_head`, `insert_tail`, `insert_at`, `delete_by_id`, `search`, `traverse` |
| **Doubly Linked List** | `BiStopNode(data, prev, next)` chain | Bidirectional corridor navigation (forward & reverse Metro/BRTS journey traversal, previous/next stop inspection). | `insert_front`, `insert_back`, `delete_node`, `traverse_forward`, `traverse_backward` |
| **Binary Search Tree (BST)** | `BSTNode(key, payload, left, right)` | Ordered route-code / fare / stop-ID lookup and range queries (e.g., routes within a fare or duration range). | `insert`, `delete` (0/1/2 children), `search`, `inorder`, `preorder`, `postorder`, `level_order` |
| **AVL Tree** | Self-balancing `AVLNode` with height & balance factor (`LL`, `RR`, `LR`, `RL` rotations) | Guaranteed $O(\log n)$ sorted stop-directory / route-score indexing even when routes are inserted in sorted order. | `insert` + rebalance, `delete` + rebalance, `search`, rotations, traversals |
| **Heap** | Array-based Min-Heap & Max-Heap (`parent`, `left`, `right`, `_sift_up`, `_sift_down`) | Top-$K$ fastest/cheapest route selection & **Heap Sort** demonstration for route leaderboards. | `heapify`, `push`, `pop`, `peek`, `heap_sort` |
| **Hash Table** | Bucket array + polynomial/FNV hash + separate chaining (custom linked buckets) + load-factor rehashing | $O(1)$ average-time Transport Stop lookup by `stop_code` / `stop_id` and route-segment caching. | `put` (insert/update), `get` (search), `remove` (delete), collision handling, dynamic resize |

### 8.2 DBMS & SQL Mapping (Section L)
| DBMS Concept | Concrete RaastaWise Implementation |
|---|---|
| **ER Diagram & Relational Schema** | Conceptual ERD + logical schema covering `users`, `user_sessions`, `transport_modes`, `transport_stops`, `stop_facilities`, `landmarks`, `stop_connections`, `transport_routes`, `route_stops`, `journeys`, `journey_segments`, `favourite_routes`, `commuter_surveys`, `what_if_scenarios`, `admin_activity_logs`. |
| **Normalization (1NF → BCNF)** | Stepwise decomposition documented in `docs/database_design.md`: eliminating multi-valued facilities/landmarks into bridge tables (1NF), splitting partial dependencies in `route_stops` (2NF), removing transitive mode attributes from routes (3NF), ensuring every determinant is a superkey in stop-connection & fare tables (BCNF). |
| **PK, FK & Constraints** | Surrogate & natural keys, cascading/restrictive FKs, `CHECK` constraints (`fare_inr >= 0`, `walking_distance_m >= 0`, `role IN ('commuter', 'admin')`, `data_source_type IN (...)`), `UNIQUE`, `NOT NULL`, `DEFAULT`. |
| **CRUD Operations** | Parameterized `INSERT`/`SELECT`/`UPDATE`/`DELETE` across users, stops, routes, modes, favourites, journey history, and admin records. |
| **Aggregate Functions & Joins** | Analytics dashboard queries (`AVG(duration_min)`, `COUNT(*)`, `SUM(fare_inr)`, `MIN/MAX` wait times) using `INNER JOIN`, `LEFT JOIN`, and self-joins on `stop_connections` for transfer pairs. |
| **Subqueries & Views** | Correlated/non-correlated subqueries (routes outperforming city mode average); SQL views (`v_city_mobility_overview`, `v_route_performance_summary`, `v_peak_vs_nonpeak_stats`, `v_stop_interchange_hubs`). |
| **Stored Procedures & SQL Functions** | Procedures (`sp_record_journey_with_segments`, `sp_admin_deactivate_route`); Functions (`fn_calculate_route_reliability`, `fn_estimate_transfer_penalty`). |
| **Triggers & Audit Trails** | `AFTER INSERT/UPDATE/DELETE` triggers on `transport_routes`, `transport_stops`, and `users` writing immutable before/after audit records to `admin_activity_logs`. |
| **Transactions & ACID** | Multi-table journey logging, user registration + profile init, and CSV bulk import wrapped in explicit `BEGIN` / `COMMIT` / `SAVEPOINT` / `ROLLBACK` blocks. |
| **Query Optimization** | Composite B-tree indexes on `(origin_stop_id, destination_stop_id)`, `(departure_time)`, `(route_id, stop_sequence)` verified with `EXPLAIN` / `EXPLAIN ANALYZE` before/after benchmarks. |

---

## 9. Multi-Phase Development Roadmap

### Phase 0 — Planning, Requirements & Architecture
**Goal:** Finalize scope boundaries, resolve open technical/faculty decisions (`DEC-01`–`DEC-05`), and lock planned supporting documentation.

- [ ] Review and freeze the Fixed Project Scope (Sections 3A–3M) and Strictly Excluded Features list (Section 4) with all team members.
- [ ] Confirm `DEC-01` (PostgreSQL 16+ vs MySQL 8.0+) with DBMS faculty and team.
- [ ] Confirm `DEC-02` (Python stdlib `ThreadingHTTPServer` vs faculty-approved Flask/FastAPI) with Python/Web faculty.
- [ ] Confirm `DEC-03` (Leaflet.js and Chart.js CDN/local vendor approval under Frontend syllabus).
- [ ] Confirm `DEC-04` (defer ML to separately approved extension vs pure algorithmic/statistical estimation).
- [ ] Confirm `DEC-05` (survey consent wording, anonymization rules, and target sample size of 60–120).
- [ ] Define exact functional & non-functional requirements in `docs/requirements.md`.
- [ ] Document system architecture, process boundaries, and DB-shared integration flow in `docs/architecture.md`.
- [ ] Record all finalized stack choices and rationales in `docs/tech_decisions.md`.
- [ ] Create the complete academic syllabus-to-feature traceability matrix (OOP, NumPy, DS, DBMS, Frontend, Analytics).
- [ ] Define the Ahmedabad core corridor coverage boundary (Metro corridors, BRTS corridors, primary AMTS trunk/feeder routes).
- [ ] Establish the Data Classification policy (`OFFICIAL`, `FIELD_COLLECTED`, `DERIVED`, `SIMULATED`) and UI badging standard.
- [ ] Define the overall journey scoring formula weights (duration, walking distance, waiting time, fare, transfers, reliability) and preference presets.
- [ ] Finalize the planned supporting documents register (see Section 10 of this roadmap).
- [ ] Define acceptance criteria and verification commands for Phases 1–14 in `docs/testing_plan.md`.
- [ ] Obtain team/guide sign-off on Phase 0 baseline before writing application code.

---

### Phase 1 — Environment, Repository & Team Foundation
**Goal:** Configure reproducible local environments, repository structure, Git collaboration rules, and CI/lint tooling.

- [ ] Confirm repository write access and branch protection expectations with repository owner (`acharyamahimn`) (`BLK-02`).
- [ ] Adopt the collaborator Git workflow: protected `main`, short-lived feature/docs branches (`feat/<area>`, `fix/<issue>`, `docs/<topic>`), Pull Requests with >= 1 peer review, no force-push to `main`.
- [ ] Create root `.gitignore` excluding `.venv/`, `__pycache__/`, `*.pyc`, `.env`, local DB dumps, OS artifacts, and scratch logs.
- [ ] Set up Python 3.11+ virtual environment (`.venv`) and `requirements.txt` / `pyproject.toml` containing only approved dependencies (`numpy`, `matplotlib`, `streamlit`, DB driver, `pytest`, linter).
- [ ] Install and verify selected RDBMS (`PostgreSQL 16+` or `MySQL 8.0+`) locally and configure `.env.example` (never commit real credentials).
- [ ] Scaffold modular repository directory structure (`raastawise_core/`, `api/`, `streamlit_app/`, `frontend/`, `sql/`, `data/raw/`, `data/processed/`, `data/simulated/`, `tests/`, `docs/`).
- [ ] Configure code quality tooling (`ruff` or `flake8`, `pytest`) and verify baseline `pytest` execution on a smoke test.
- [ ] Create `README.md` with project identity, quickstart placeholders, and contributor guidelines.
- [ ] Verify database connectivity from a minimal Python connection check script (read-only `SELECT 1`).
- [ ] Document local setup steps for Windows PowerShell and macOS/Linux in `docs/setup_guide.md` (draft).
- [ ] Verify Streamlit boots cleanly (`streamlit --version` / hello smoke check).
- [ ] Verify Python `ThreadingHTTPServer` serves a minimal static test page without errors.
- [ ] Tag or merge Phase 1 foundation milestone via Pull Request on GitHub.

---

### Phase 2 — Data Collection, Survey & Preparation
**Goal:** Verify official Ahmedabad sources lawfully, design and execute the commuter survey, collect field stop metadata, and build validated, classified CSV datasets.

#### 2A. Source Verification & Official / Geographic Data Acquisition
- [ ] Inspect AMTS official portals (`amtsamc.com`, `amdavadone.in`) and record exact accessible fields, formats, Terms of Service, and whether bulk downloads exist (`BLK-01`).
- [ ] Inspect Janmarg / BRTS portals (`janmarg.in`, `ajl.ahmedabadcity.gov.in`) and Mobility Database feed `mdb-3131` (`amd-gtfs`) to verify license, last-updated date, stop count, and route accuracy.
- [ ] Inspect GMRC Ahmedabad Metro portal (`gujaratmetrorail.com`) for Blue & Red Line station lists, interchange rules (Old High Court), train frequencies, and distance-based fare slabs.
- [ ] Search `data.gov.in` for Ahmedabad Municipal Corporation / transit datasets and verify usability and currency.
- [ ] Run scoped Overpass QL queries (`overpass-turbo.eu` / Overpass API) and check PTNA `IN-GJ-Ahmedabad` for stop coordinates (`lat`, `lon`), names, and nearby landmarks/POIs.
- [ ] Record all verified findings, URLs, access dates, formats, and limitations in `docs/data_source_register.md`.
- [ ] Transcribe/export verified `OFFICIAL` AMTS, BRTS, and Metro route, stop, schedule, and fare tables into `data/raw/official/` with source-citation metadata.
- [ ] Perform lawful direct field observations for priority interchange stops (available facilities like shelter/seating/ticket counter/parking, nearby landmarks, walking path distances between connected AMTS/BRTS/Metro stops) without recording ratings, reviews, or verification timestamps.

#### 2B. Original Commuter Survey
- [ ] Draft commuter survey questionnaire (`docs/survey_questionnaire.md`) covering only approved fields: origin, destination, modes used, departure time slot, approximate duration, waiting time, travel expenses, walking distance, transfers, travel preferences, and optional voluntary non-account-category demographic fields.
- [ ] Add explicit informed consent header and anonymization notice (`DEC-05`).
- [ ] Pilot-test the survey with 5–10 respondents to verify clarity and average completion time (< 3 minutes).
- [ ] Collect target sample (60–120 responses) and export raw CSV to `data/raw/survey_commuter_raw.csv` (stored locally/gitignored if containing raw timestamps, committing only anonymized data).
- [ ] Build Python anonymization & deduplication pipeline producing `data/processed/survey_commuter_clean.csv` (`FIELD_COLLECTED`).

#### 2C. Cleaning, Validation, Derivation & Dataset Documentation
- [ ] Define CSV schemas for `transport_modes.csv`, `transport_stops.csv`, `stop_connections.csv`, `transport_routes.csv`, `route_stops.csv`, `fare_rules.csv`, `landmarks.csv`, and `journeys_survey.csv`.
- [ ] Implement Python CSV schema & bounds validator (`scripts/validate_datasets.py`) checking required columns, data types, coordinate bounding box for Ahmedabad (`lat ~22.90–23.25`, `lon ~72.40–72.75`), non-negative fares/distances, and valid `data_source_type`.
- [ ] Compute `DERIVED` datasets: pairwise walking distances between nearby stops (Haversine + pedestrian factor), route total distances, baseline off-peak durations, and initial reliability baselines.
- [ ] Build deterministic, seeded `SIMULATED` dataset generator (`scripts/generate_simulated_journeys.py`) for stress-testing analytics and What-If scenarios, tagging every row `data_source_type = SIMULATED`.
- [ ] Document every table, column, unit, allowed range, missing-value rule, and classification label in `docs/data_dictionary.md`.
- [ ] Run `scripts/validate_datasets.py` across all `OFFICIAL`, `FIELD_COLLECTED`, `DERIVED`, and `SIMULATED` CSVs and verify 0 validation errors.
- [ ] Verify zero excluded attributes (no stop ratings, no reviews, no verification timestamps, no commuter account categories, no footpath/accessibility columns) exist in any CSV.
- [ ] Review survey missing-value summary and document sample limitations honestly.
- [ ] Archive raw-to-clean provenance logs in `docs/data_source_register.md`.
- [ ] Freeze Phase 2 baseline datasets for Database seeding.
- [ ] Commit validated `processed/` schemas and documentation (excluding any raw un-anonymized data).

---

### Phase 3 — Database Design & SQL Implementation
**Goal:** Design a BCNF-compliant relational database demonstrating every required DBMS concept and seed it with classified Phase 2 data.

- [ ] Design the complete Entity-Relationship (ER) Diagram covering all entities (`users`, `user_sessions`, `transport_modes`, `transport_stops`, `stop_facilities`, `landmarks`, `stop_connections`, `transport_routes`, `route_stops`, `fare_rules`, `journeys`, `journey_segments`, `favourite_routes`, `commuter_surveys`, `what_if_scenarios`, `admin_activity_logs`).
- [ ] Document stepwise normalization proof from **1NF → 2NF → 3NF → BCNF** (identifying functional dependencies and anomalies eliminated) in `docs/database_design.md`.
- [ ] Write `sql/01_schema.sql` with primary keys, foreign keys (`ON DELETE` / `ON UPDATE` policies), `NOT NULL`, `UNIQUE`, `DEFAULT`, and domain `CHECK` constraints (`role IN ('commuter', 'admin')`, `data_source_type IN ('OFFICIAL', 'FIELD_COLLECTED', 'DERIVED', 'SIMULATED')`).
- [ ] Verify zero excluded columns exist in the schema (no account categories, no language preference, no stop ratings/reviews, no last-verification timestamps, no civic issue tables).
- [ ] Write `sql/02_indexes.sql` creating B-tree / composite indexes for frequent lookups (stop code, route number, origin–destination stop pairs, journey timestamp, user email).
- [ ] Write `sql/03_views.sql` defining analytical SQL views (`v_city_mobility_overview`, `v_route_performance_summary`, `v_peak_vs_nonpeak_trends`, `v_stop_connections_detail`, `v_monthly_commuting_stats`).
- [ ] Write `sql/04_functions_procedures.sql` implementing SQL functions (e.g., `fn_route_reliability_score`, `fn_transfer_walk_minutes`) and stored procedures (e.g., `sp_save_journey_transaction`, `sp_upsert_route_stop`, `sp_archive_scenario`).
- [ ] Write `sql/05_triggers_audit.sql` implementing `AFTER INSERT / UPDATE / DELETE` triggers on core admin-managed tables to populate `admin_activity_logs` automatically.
- [ ] Implement explicit transaction scripts (`sql/06_transactions_acid_demo.sql`) demonstrating `BEGIN`, `COMMIT`, `SAVEPOINT`, `ROLLBACK TO SAVEPOINT`, full `ROLLBACK`, and ACID isolation/atomicity test cases.
- [ ] Build Python database seeding script (`scripts/seed_database.py`) using parameterized queries and transactions to load validated Phase 2 CSVs.
- [ ] Implement CRUD repository classes/functions in Python (`raastawise_core/db/`) with parameterized queries (zero SQL string interpolation).
- [ ] Write `sql/07_analytical_queries.sql` demonstrating aggregate functions (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`), `INNER`/`LEFT`/`RIGHT`/self-joins, correlated & non-correlated subqueries, and `GROUP BY ... HAVING`.
- [ ] Run `EXPLAIN` / `EXPLAIN ANALYZE` on core route-search and dashboard queries before and after index creation; record latency/plan improvements in `docs/database_design.md`.
- [ ] Test trigger execution by performing an admin stop/route update and verifying `admin_activity_logs` captures before/after values.
- [ ] Test `SAVEPOINT` and `ROLLBACK` behavior on intentionally failing multi-step journey/segment inserts to verify atomicity.
- [ ] Verify constraint enforcement (duplicate email, negative fare, invalid mode FK, invalid `data_source_type`) via automated DB tests.
- [ ] Test CSV export directly from database tables/views cleanly.
- [ ] Add DB migration/reset helper script (`scripts/init_db.py`) for reproducible setup across collaborator machines.
- [ ] Verify end-to-end DB initialization + seeding + analytical query run passes cleanly from a fresh database.
- [ ] Document ER diagram image/Mermaid source and SQL verification evidence in `docs/database_design.md`.
- [ ] Verify stored procedures and SQL functions return expected outputs across edge cases (zero transfers, missing optional fields).
- [ ] Verify query optimization benchmarks meet target local latency (< 50 ms for stop/route queries on seeded dataset).
- [ ] Peer-review all SQL scripts for dialect consistency (`DEC-01`).

---

### Phase 4 — Python Foundation & OOP Domain Layer
**Goal:** Build the modular Python domain package demonstrating every required OOP and Python language concept.

- [ ] Design clean package structure under `raastawise_core/` (`models/`, `exceptions/`, `utils/`, `services/`, `ds/`, `analytics/`, `db/`).
- [ ] Implement custom exception hierarchy (`RaastaWiseError`, `InvalidStopError`, `RouteNotFoundError`, `InvalidJourneyMetricError`, `DataValidationError`, `AuthenticationError`, `DatabaseOperationError`).
- [ ] Implement abstract/base `TransportEntity` / `User` classes to establish clean inheritance and polymorphism contracts.
- [ ] Implement `Commuter` (and `AdminUser` / role model) classes with constructors (`__init__`), private/protected attributes, `@property` getters/setters (encapsulation), and role permissions (strictly no commuter categories).
- [ ] Implement `TransportStop` class (stop ID, name, mode, coordinates, facilities list/set, landmarks tuple/list, connected stops dictionary) with encapsulation and validation.
- [ ] Implement `TransportRoute` class (route ID, code, mode, ordered stops, fare policy, schedule headways, reliability metric) with polymorphism across `AMTSRoute`, `BRTSRoute`, and `MetroRoute` subclasses overriding fare/speed/reliability calculation methods (`method overriding`).
- [ ] Implement `Journey` class encapsulating segments, total duration, walking distance, waiting time, fare, transfer count, overall score, timestamp, and `data_source_type`.
- [ ] Implement `JourneyAnalytics` class aggregating journeys and computing summaries using Python collections (`list`, `tuple`, `dict`, `set`).
- [ ] Implement functional programming helpers in `raastawise_core/utils/functional_filters.py` using `lambda`, `map()`, `filter()`, and `functools.reduce()` for route filtering, fare transformations, and total journey aggregation.
- [ ] Implement date and time processing utilities (`raastawise_core/utils/time_utils.py`) using `datetime`, `time`, and `timedelta` for peak-hour classification, headway wait estimation, and monthly grouping.
- [ ] Implement file handling & CSV import/export service (`raastawise_core/utils/csv_io.py`) with `try/except/else/finally`, UTF-8 handling, and schema validation.
- [ ] Implement password hashing (`hashlib.pbkdf2_hmac` / `hmac` stdlib) and input validation utilities for user registration/login.
- [ ] Write comprehensive `pytest` unit tests for `Commuter`, `TransportStop`, `TransportRoute` subclasses, `Journey`, `JourneyAnalytics`, custom exceptions, and functional helpers.
- [ ] Verify encapsulation invariants (invalid negative duration/fare/coordinates raise custom domain exceptions).
- [ ] Verify polymorphism and method overriding across `AMTSRoute`, `BRTSRoute`, and `MetroRoute`.
- [ ] Verify CSV import/export round-trip integrity without data loss.
- [ ] Verify modular imports work cleanly from both the HTTP API server and Streamlit app.
- [ ] Run linter and full Phase 4 `pytest` suite with 0 failures.

---

### Phase 5 — Custom Data Structures & Algorithms (Python)
**Goal:** Implement all 10 required custom data structures and sorting/traversal algorithms from scratch in Python and connect them to RaastaWise operations.

- [ ] Create `raastawise_core/ds/` package with shared node/base definitions and zero reliance on `dict`/`list` shortcuts for core mechanics.
- [ ] Implement **Singly Linked List** (`SinglyLinkedList`) with node pointers for unidirectional route-stop sequences (insert head/tail/position, delete, search, traverse).
- [ ] Implement **Doubly Linked List** (`DoublyLinkedList`) with `prev`/`next` pointers for bidirectional corridor stop navigation (forward/reverse traversal, insert, delete, search).
- [ ] Implement **Stack** (`Stack`) for UI navigation/comparison history and What-If undo operations (`push`, `pop`, `peek`, `is_empty`).
- [ ] Implement **Queue** (`Queue`) using linked nodes for FIFO journey-request & batch analytics processing (`enqueue`, `dequeue`, `front`).
- [ ] Implement **Circular Queue** (`CircularQueue`) using a fixed-capacity ring buffer with wrap-around `front`/`rear` indices for rolling recent-search buffers.
- [ ] Implement **Heap** (`MinHeap` and `MaxHeap`) using manual parent/child index math and `_sift_up` / `_sift_down` for Top-$K$ route selection.
- [ ] Implement **Priority Queue** (`PriorityQueue`) backed by the custom `Heap` for ranking candidate multimodal routes by duration, fare, or overall journey score.
- [ ] Implement **Binary Search Tree** (`BinarySearchTree`) with `BSTNode`, insert, search, delete (0/1/2 children), and **inorder, preorder, postorder, and level-order traversals** for ordered route/fare lookup and range filtering.
- [ ] Implement **AVL Tree** (`AVLTree`) with height tracking, balance factors, and `LL`/`RR`/`LR`/`RL` rotations for guaranteed $O(\log n)$ stop/route indexing.
- [ ] Implement **Hash Table** (`HashTable`) with custom hash function, fixed bucket array, separate chaining (using custom linked nodes), collision handling, and load-factor rehashing for $O(1)$ stop lookup by `stop_code`.
- [ ] Implement custom sorting algorithms (`merge_sort`, `quick_sort`, `heap_sort`, `insertion_sort`) in `raastawise_core/ds/sorting.py` for sorting candidate journeys and routes by duration, fare, walking distance, or score.
- [ ] Build an interactive/CLI & testable DS Use-Case Demonstration module (`raastawise_core/ds/demos.py`) showing each structure operating on real RaastaWise Ahmedabad stops and routes.
- [ ] Integrate `HashTable` stop index, `PriorityQueue` journey ranking, `DoublyLinkedList` corridor traversal, `Stack` history, and `AVLTree` sorted stop directory into `raastawise_core/services/`.
- [ ] Write unit & edge-case tests for every data structure (empty structure pops/deletes, single-element delete, AVL rotation cases `LL/RR/LR/RL`, hash collisions & resizing, circular queue full/wrap-around).
- [ ] Write property/invariant tests verifying BST/AVL inorder traversal yields sorted keys and Heap satisfies heap property after arbitrary insertions/extractions.
- [ ] Benchmark Hash Table lookup vs linear scan and AVL vs unbalanced BST on sorted Ahmedabad stop insertions; document results.
- [ ] Expose a read-only "Data Structures & Algorithms Inspector" view/endpoint (for academic demonstration) showing live step counts/comparisons without cluttering commuter UX.
- [ ] Verify 100% pass rate on all Phase 5 DS & sorting tests.

---

### Phase 6 — Journey Intelligence & Routing Engine
**Goal:** Build the multimodal Ahmedabad transit graph, route planner, scoring engine, waiting-time/fare/duration calculators, and recommendation system.

- [ ] Build the multimodal transit graph representation (`raastawise_core/routing/transit_graph.py`) with nodes as `TransportStop`s and typed edges (`AMTS`, `BRTS`, `METRO`, `WALK_TRANSFER`).
- [ ] Implement walking-connection edge builder enforcing configurable max transfer walk threshold (e.g., <= 800 m) using Haversine/network distance.
- [ ] Implement single-mode and multimodal pathfinding (BFS / Dijkstra / Yen's $K$-shortest path variant) finding multiple candidate routes between source and destination.
- [ ] Implement mode-specific fare calculator (`AMTS` stage/slab, `BRTS` distance/zone slab, `Ahmedabad Metro` station/distance slab, multimodal combined sum) using verified `OFFICIAL` rules.
- [ ] Implement estimated journey duration calculator combining in-vehicle travel time, stop dwell time, transfer walking time, and expected waiting time.
- [ ] Implement average waiting-time estimator incorporating route headway and peak-hour congestion adjustment.
- [ ] Implement route reliability scoring algorithm combining transfer count penalty, peak congestion sensitivity, mode reliability baseline (Metro > dedicated BRTS > mixed-traffic AMTS), and historical/survey variance.
- [ ] Implement custom commuter journey preference profiles (e.g., *Balanced*, *Fastest*, *Cheapest*, *Minimum Walking*, *Minimum Transfers*) plus custom user slider weights.
- [ ] Implement multi-route comparison & recommendation engine returning ranked alternatives with human-readable trade-off explanations (using Phase 5 `PriorityQueue`).
- [ ] Implement peak-hour analysis service comparing morning/evening peak vs off-peak journey metrics for any corridor.
- [ ] Implement transport efficiency & route performance analyzer (speed-per-rupee, transfer efficiency, corridor reliability ranking).
- [ ] Implement commuter preference analysis aggregating user preference selections vs chosen routes.
- [ ] Integrate journey history persistence and favourite routes save/remove/replay per authenticated commuter.
- [ ] Write comprehensive tests for single-mode routes, multimodal transfers (e.g., AMTS → Metro → BRTS), unreachable stop handling, and preference re-ranking.
- [ ] Verify route calculation outputs against manually checked reference journeys in Ahmedabad (e.g., Gujarat University → Kalupur Railway Station, Motera → Paldi).
- [ ] Verify zero simulated records leak into official route geometry/fare calculations.

---

### Phase 7 — NumPy Numerical Mobility Analysis
**Goal:** Implement domain-grounded 1D, 2D, and 3D NumPy computations powering analytics, comparisons, and what-if simulations.

- [ ] Build `raastawise_core/analytics/numpy_engine.py` converting DB/journey collections into structured NumPy arrays cleanly.
- [ ] Implement **1D NumPy arrays** for single-metric vectors (journey durations, walking distances, waiting times, fares, reliability scores).
- [ ] Implement **2D NumPy arrays** (`shape: (num_journeys, 6_metrics)` or `(num_routes, time_slots)`) for multi-attribute route comparison matrices.
- [ ] Implement **3D NumPy arrays** (`shape: (num_routes_or_modes, num_time_periods, num_metrics)`) for multi-corridor × peak/off-peak × metric tensor analysis.
- [ ] Demonstrate **indexing & slicing** (extracting specific corridors, peak windows, or metric columns from 2D/3D tensors).
- [ ] Demonstrate **reshaping** (`reshape`, `transpose`) to convert flat trip logs into `(days, time_buckets, metrics)` cubes.
- [ ] Demonstrate **concatenation & splitting** (`np.concatenate`, `np.vstack`, `np.hstack`, `np.split` / `np.array_split`) to combine AMTS/BRTS/Metro datasets and partition peak vs non-peak subsets.
- [ ] Demonstrate **sorting** (`np.sort`, `np.argsort`) for vectorized ranking of routes by duration, cost, and composite score.
- [ ] Demonstrate **conditional filtering with `np.where()`** (flagging high-walk routes, peak-hour delays, budget-exceeding trips, and low-reliability segments).
- [ ] Implement statistical summaries: **mean, median, standard deviation (`std`), variance, min/max, and percentiles (`25th`, `50th`, `75th`, `90th`)** for duration, wait time, walking distance, and fares.
- [ ] Implement **vectorized weighted scoring calculations** (min-max normalized 2D metric matrix × normalized preference weight vector).
- [ ] Implement vectorized journey duration comparison and transportation expense comparison across modes.
- [ ] Implement vectorized route performance & peak-hour numerical analysis (peak vs off-peak delta %, reliability dispersion).
- [ ] Implement vectorized scenario-based numerical simulation kernels (applying walking-distance reduction %, waiting-time reduction %, and recalculated composite scores across route arrays).
- [ ] Write `pytest` numerical accuracy tests comparing NumPy outputs against hand-verified small matrices and handling empty/edge-case arrays safely.
- [ ] Document the domain meaning of every 1D/2D/3D array and tensor axis in `docs/architecture.md` / module docstrings.

---

### Phase 8 — Analytics & Visualization (Matplotlib + Streamlit)
**Goal:** Build Python analytics services, publication-grade Matplotlib charts, and the interactive Streamlit Analytics Dashboard.

- [ ] Build `raastawise_core/analytics/dashboard_service.py` querying shared DB views and NumPy engine while keeping `OFFICIAL`/`FIELD_COLLECTED`/`DERIVED` vs `SIMULATED` filters explicit.
- [ ] Implement City Mobility Overview KPIs (total analysed journeys, average journey duration, average walking distance, average waiting time, popular modes).
- [ ] Implement Route Performance Comparison analytics (speed, reliability, transfer burden, cost efficiency).
- [ ] Implement Transportation Expense Analysis & Monthly Travel Expenditure Trends.
- [ ] Implement Peak-Hour Commuting Trends & Peak vs Non-Peak Comparison metrics.
- [ ] Implement Commuter Travel-Pattern Analysis & Voluntary Demographic Analysis (using anonymized `FIELD_COLLECTED` survey fields only — zero commuter account categories).
- [ ] Implement Route Reliability Statistics & Monthly Commuting Statistics.
- [ ] Implement Matplotlib chart in `raastawise_core/analytics/charts.py` (with explicit titles, units, legends, and `data_source_type` watermark): Daily commuter activity chart.
- [ ] Implement Matplotlib chart: Transport-mode distribution chart.
- [ ] Implement Matplotlib chart: Route comparison chart (duration / fare / score).
- [ ] Implement Matplotlib chart: Journey duration graph (histogram / box plot).
- [ ] Implement Matplotlib chart: Waiting-time distribution chart.
- [ ] Implement Matplotlib chart: Transportation expense graph.
- [ ] Implement Matplotlib chart: Peak vs non-peak comparison chart.
- [ ] Implement Matplotlib chart: Voluntary commuter demographic analysis chart.
- [ ] Implement Matplotlib chart: Route reliability graph.
- [ ] Implement Matplotlib chart: Monthly travel expenditure trends chart.
- [ ] Build the **Streamlit Analytics App** (`streamlit_app/app.py`) with sidebar filters (mode, time slot, date range, data source classification toggle: Real/Survey vs Simulated).
- [ ] Integrate Matplotlib charts and tabular data-source provenance badges inside Streamlit pages.
- [ ] Implement chart PNG/SVG export capability for reports and optional consumption by the web frontend.
- [ ] Verify Streamlit handles empty filter results gracefully with clear user alerts (no tracebacks).
- [ ] Verify simulated data toggle clearly banners charts when `SIMULATED` records are included.
- [ ] Verify every chart and KPI in Sections 3G and 3H renders accurately with seeded database data.

---

### Phase 9 — What-If Scenario Simulator
**Goal:** Deliver interactive before-and-after mobility simulations powered by the NumPy engine and dynamic graph updates.

- [ ] Design `WhatIfScenario` data model & DB persistence schema (scenario name, target route/mode/corridor, walking reduction %, waiting-time reduction %, fare delta/comparison, baseline vs simulated scores).
- [ ] Implement **walking-distance reduction simulation** (adjusting transfer/access walking meters and recalculating walk time + score).
- [ ] Implement **waiting-time reduction simulation** (modeling improved headway/frequency and recalculating total duration + reliability + score).
- [ ] Implement **transportation expense comparison** (comparing baseline vs simulated fare structures or mode shifts).
- [ ] Implement **route score recalculation** using Phase 7 vectorized weighted scoring engine.
- [ ] Implement **travel-time comparison** and **before-and-after delta tables** (absolute & percentage change).
- [ ] Build interactive parameter controls (sliders, mode/route selectors, preference weight adjustments) in Streamlit (`streamlit_app/pages/what_if_simulator.py`).
- [ ] Render **dynamic before-and-after comparison graphs** (grouped bars, radar/multi-metric comparison, duration breakdown stacked bars) updating live on parameter change.
- [ ] Expose What-If simulation calculation via the Python HTTP JSON API (`POST /api/simulations/what-if`) so the HTML/JS frontend can also run interactive simulations.
- [ ] Enforce explicit `SIMULATED` classification banner on all What-If outputs and saved scenario records.
- [ ] Write unit tests verifying monotonic score/duration changes under parameter reductions and zero division / boundary clamping (0%–100%).

---

### Phase 10 — Frontend Development (HTML5 / CSS3 / Bootstrap 5 / Vanilla JS ES6)
**Goal:** Build a responsive, accessible, multi-page commuter & admin web UI satisfying every frontend requirement in Section 3M without unapproved JS frameworks.

- [ ] Set up `frontend/` structure (`index.html`, `planner.html`, `stops.html`, `dashboard.html`, `simulator.html`, `admin.html`, `profile.html`, `css/`, `js/`).
- [ ] Implement responsive **Bootstrap 5** layout (navbar, grid system, cards, offcanvas/collapse mobile nav, consistent RaastaWise theme & tagline).
- [ ] Implement Registration & Login pages/modals with client-side HTML5 + ES6 form validation (inline error feedback, password strength, no commuter category fields, no language selector).
- [ ] Implement Profile & Custom Journey Preferences page (edit name/email/preferences, manage favourite routes, view journey history).
- [ ] Implement **Journey Planner & Comparison UI** (source/destination autocomplete, mode filters, preference selector, side-by-side multi-route comparison cards showing duration, walk distance, wait time, transfers, fare, reliability, overall score, and "Save to Favourites" / "Log Journey").
- [ ] Implement **Transport Stop Intelligence Directory** (search & filter by mode/area, sorting, pagination, stop detail modal showing facilities, nearby landmarks, and connected stops with walking distances — zero ratings/reviews/timestamps).
- [ ] Implement **Interactive Map Component** (`DEC-03`: Leaflet.js + OSM tiles or Canvas/SVG fallback) displaying Ahmedabad stops, route polylines, and transfer walk links.
- [ ] Implement **Interactive Web Charts** on `dashboard.html` and `simulator.html` (Chart.js if `DEC-03` approved, or interactive Canvas/SVG + backend Matplotlib endpoints) with explicit `OFFICIAL`/`FIELD_COLLECTED`/`DERIVED`/`SIMULATED` badges.
- [ ] Implement **What-If Simulator UI** in `simulator.html` with interactive sliders, dynamic chart updates, and before-and-after comparison cards.
- [ ] Implement reusable JS utilities for **search, multi-column sorting, and client/server pagination** on stops, routes, and history tables.
- [ ] Implement Bootstrap **modals and confirmation dialogs** (e.g., confirm delete favourite, confirm admin deletion, logout confirmation).
- [ ] Implement centralized **notifications/toasts/alerts** and **loading spinners/skeletons** during async Fetch calls.
- [ ] Implement **`localStorage`** (theme/UI state, recent non-sensitive search preferences, draft planner inputs) and **`sessionStorage`** (active session token, temporary comparison set) cleanly.
- [ ] Implement `apiClient.js` using **`async/await` and Fetch API** with structured error handling, timeouts, and auth headers.
- [ ] Implement responsive testing across desktop (1440px), tablet (768px), and mobile (375px) viewports with zero horizontal overflow.
- [ ] Verify zero excluded UI controls exist anywhere in HTML/JS templates.
- [ ] Run HTML/CSS/JS static checks and verify all client-side validations work before backend submission.
- [ ] Verify graceful UI error states when backend is unreachable or returns `4xx`/`5xx`.
- [ ] Add link/navigation card to open the companion Streamlit Analytics & Simulation Lab with clear explanation of separate port/session scope.
- [ ] Conduct end-to-end manual UI walkthrough across all commuter pages.

---

### Phase 11 — Application Integration & Session Architecture
**Goal:** Wire the HTML5/JS frontend, Python HTTP Controller, shared `raastawise_core` package, SQL database, and Streamlit workbench into one cohesive, honest architecture.

- [ ] Implement Python HTTP Controller (`api/server.py`) using `ThreadingHTTPServer` (or faculty-approved Flask/FastAPI per `DEC-02`) serving static `frontend/` assets and `/api/*` JSON routes.
- [ ] Implement `/api/auth/*` endpoints (register, login, logout, current profile, update profile) backed by `users` and `user_sessions` DB tables.
- [ ] Implement `/api/stops/*` endpoints (list with search/filter/sort/pagination, stop detail with facilities/landmarks/connections).
- [ ] Implement `/api/journeys/*` endpoints (plan/compare routes, log journey transactionally, journey history, favourite routes CRUD).
- [ ] Implement `/api/analytics/*` and `/api/simulations/what-if` endpoints returning NumPy-computed JSON metrics and optional Matplotlib chart images.
- [ ] Implement `/api/admin/*` endpoints guarded by server-side `role == 'admin'` authorization check (never rely on client-side checks alone).
- [ ] Implement unified JSON error envelope (`{ "error": { "code", "message", "details" } }`) and proper HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `500`).
- [ ] Configure CORS / same-origin serving cleanly (serving `frontend/` from the Python HTTP server eliminates cross-origin friction on the primary app).
- [ ] Verify Streamlit (`streamlit_app/`) reads from the exact same database instance and shares `raastawise_core/` without duplicating business logic.
- [ ] Document and test the explicit session boundary between the HTML/JS app and Streamlit (optional single-use DB handoff token or non-PII analytics mode — zero false session-sharing claims).
- [ ] Implement unified launch script (`scripts/run_dev.ps1` / `run_dev.sh`) starting the HTTP Controller + Streamlit cleanly and printing exact local URLs.
- [ ] Run end-to-end API integration tests (register → login → search stop → compare multimodal routes → save favourite → log journey → view in analytics).
- [ ] Verify data written from the HTML/JS app immediately reflects in Streamlit analytics queries against the shared DB.

---

### Phase 12 — Administrator Dashboard & Operations
**Goal:** Implement full role-protected administrative management, data import/export, and immutable audit trails.

- [ ] Build Administrator Dashboard UI (`frontend/admin.html`) gated by `admin` role verification on both UI load and every `/api/admin/*` call.
- [ ] Implement **User Management** panel (view users, toggle active status, promote/demote role between `commuter` and `admin`, view activity — no commuter categories).
- [ ] Implement **Transport Stop Management** (create, edit, deactivate stops, manage facilities, landmarks, and walking-connected stops).
- [ ] Implement **Transport Route Management** (create/edit routes, assign ordered stop sequences, update headways/fares).
- [ ] Implement **Transportation Mode Management** (manage AMTS, BRTS, Metro parameters: default speeds, reliability baselines, base fare rules).
- [ ] Implement **Journey Data Management** (inspect logged & survey journeys, filter by `data_source_type`, purge invalid/test `SIMULATED` batches).
- [ ] Implement **Admin Analytics & Statistics** summary cards (system counts, data breakdown by `OFFICIAL`/`FIELD_COLLECTED`/`DERIVED`/`SIMULATED`, most searched O-D pairs).
- [ ] Implement **Data Import / Export** in UI & API (CSV upload with server-side validation + transactional `SAVEPOINT` batch insert; CSV export of stops, routes, and anonymized journeys).
- [ ] Implement **Activity History & Administrative Records** viewer backed by DB trigger-populated `admin_activity_logs` (filterable by admin, entity type, action, date range).
- [ ] Verify DB triggers automatically log every admin create/update/delete operation without bypassing via raw SQL.
- [ ] Write authorization tests confirming `commuter` role tokens receive `403 Forbidden` on all `/api/admin/*` endpoints.
- [ ] Verify admin CSV import rolls back cleanly on malformed rows without partial DB corruption.

---

### Phase 13 — Testing, Security & Performance Optimization
**Goal:** Execute rigorous verification across unit, integration, DS, DB, UI, security, and performance layers.

- [ ] Achieve full `pytest` unit test coverage across OOP models, custom exceptions, functional utilities, all 10 custom Data Structures, sorting algorithms, journey engine, and NumPy analytics.
- [ ] Execute integration test suite against a dedicated test database (transactions, triggers, stored procedures, views, API endpoints).
- [ ] Perform boundary & edge-case testing (zero transfers, disconnected stops, identical origin & destination, extreme What-If 0%/100% sliders, empty search queries, malformed CSV uploads).
- [ ] Perform **Security Audit**: verify parameterized SQL everywhere (SQL injection tests), password hashing (`pbkdf2_hmac` with per-user salt), server-side RBAC (`401`/`403`), XSS escaping on all rendered stop/route/user strings in JS, and no secrets committed in Git.
- [ ] Perform **Scope Compliance Audit**: grep/inspect codebase, DB schema, CSVs, and HTML pages to verify ZERO excluded features exist.
- [ ] Perform **Data Provenance Audit**: verify every chart, table, and KPI distinguishes `OFFICIAL`, `FIELD_COLLECTED`, `DERIVED`, and `SIMULATED` data.
- [ ] Profile & optimize SQL queries (`EXPLAIN ANALYZE`) and Python routing/NumPy hotspots; verify interactive route comparison responds in < 300 ms on seeded Ahmedabad network.
- [ ] Run Python static analysis / linter (`ruff` / `flake8`) with 0 warnings/errors.
- [ ] Verify end-to-end UI responsiveness and browser console cleanliness (0 uncaught JS errors, 0 failed network calls in happy paths) across Chrome/Edge.
- [ ] Perform clean-install dry run on a fresh database & fresh `.venv` using only documented setup commands.
- [ ] Capture and archive actual test outputs (`pytest -v`, linter output, SQL `EXPLAIN` output) for verification evidence.
- [ ] Fix all critical/high/medium defects found during testing and re-run full regression suite after final edits.
- [ ] Verify Streamlit dashboard loads cleanly under realistic seeded + simulated dataset volumes without memory spikes.
- [ ] Verify CSV import/export works cleanly with UTF-8 Gujarat/Ahmedabad stop names.
- [ ] Verify `roadmap.md` checkboxes accurately reflect real verified completion states.
- [ ] Conduct final team code review before Phase 14 freeze.

---

### Phase 14 — Documentation, Syllabus Mapping & Final Demonstration
**Goal:** Complete all academic deliverables, diagrams, screenshots, user/setup guides, and viva/demonstration readiness.

- [ ] Finalize `docs/requirements.md` and `docs/architecture.md` matching the exact implemented codebase.
- [ ] Finalize `docs/database_design.md` with rendered ER diagram, 1NF→BCNF proof, constraints, triggers, stored procedures, and `EXPLAIN` benchmarks.
- [ ] Finalize `docs/data_source_register.md`, `docs/survey_questionnaire.md`, and `docs/data_dictionary.md` with exact observed counts and provenance classifications.
- [ ] Finalize `docs/model_documentation.md` (either documenting why transparent statistical/algorithmic estimation was chosen, OR full training/evaluation/artifact report if `DEC-04` ML extension was approved and trained).
- [ ] Create system flowcharts (Journey Planning Flow, Data Ingestion & Classification Flow, What-If Simulation Flow, Auth & Admin Audit Flow).
- [ ] Create complete **Academic Syllabus Mapping Document** (`docs/syllabus_mapping.md`) mapping every syllabus topic (Python OOP, NumPy, DS in Python, DBMS, Frontend/UI, Data Analytics) to exact file paths, classes, functions, and SQL objects.
- [ ] Finalize `docs/setup_guide.md` and `README.md` with exact verified commands for installation, DB init, seeding, running tests, and launching both servers.
- [ ] Capture verified UI & Matplotlib/Streamlit screenshots for the final academic report and slides.
- [ ] Compile the Final Academic Project Report synthesizing architecture, data findings, numerical analysis, DS benchmarks, and limitations honestly.
- [ ] Prepare live demonstration script & fallback dataset/screenshots covering: Commuter Journey Comparison, Stop Directory, Custom DS Inspector, DBMS Transactions/Triggers, NumPy/Streamlit Analytics, What-If Simulator, and Admin Dashboard.
- [ ] Verify every claim in the final report and presentation matches observed code, datasets, and test outputs (no fabricated metrics).
- [ ] Conduct full timed mock presentation / viva dry run across all team members.
- [ ] Tag release milestone (`v1.0-demo`) on `main` after final review.
- [ ] Verify repository cleanliness (`git status` clean, no stray temp/credential files).
- [ ] Complete final checklist sign-off in `roadmap.md`.

---

## 10. Planned Supporting Documents Register

> **Note:** These documents are planned for Phases 0–14 and must **not** be prematurely created before their respective phases.

| Planned Path | Purpose | Target Phase |
|---|---|---|
| `docs/requirements.md` | Formal functional & non-functional requirements, excluded scope boundaries, scoring formula specification. | Phase 0 |
| `docs/architecture.md` | System architecture, component diagrams, HTTP API contract, Streamlit/DB boundary, NumPy tensor shapes. | Phase 0 |
| `docs/tech_decisions.md` | Recorded outcomes for `DEC-01`–`DEC-05`, trade-offs, and syllabus compliance sign-offs. | Phase 0 |
| `docs/setup_guide.md` | Step-by-step Windows/Linux/macOS installation, venv, DB setup, seeding, and run instructions. | Phase 1 / 14 |
| `docs/data_source_register.md` | Verified URLs, access dates, formats, licenses, limitations, and lawful collection logs for Ahmedabad transit sources. | Phase 2 |
| `docs/survey_questionnaire.md` | Final commuter survey questions, consent text, anonymization & sampling protocol. | Phase 2 |
| `docs/data_dictionary.md` | Schema definitions, units, valid ranges, missing-value policies, and `data_source_type` rules for all CSVs. | Phase 2 |
| `docs/database_design.md` | ER diagram, 1NF→BCNF normalization proofs, SQL object catalog, transaction & `EXPLAIN` benchmarks. | Phase 3 |
| `docs/model_documentation.md` | Justification for statistical estimation vs separately approved ML extension (features, split, metrics, artifacts, limitations). | Phase 6 / 14 |
| `docs/testing_plan.md` | Unit, DS, DB, API, UI, security, and scope-compliance test strategy and exact verification commands. | Phase 0 / 13 |
| `docs/syllabus_mapping.md` | Traceability matrix mapping every academic syllabus requirement to verified file paths and symbols. | Phase 14 |

---

## 11. Recommended Git Collaboration Strategy (2+ Collaborators)

1. **Branch Structure:**
   - `main` — Protected integration branch; always runnable and passing tests. Never commit directly after Phase 1 setup; never force-push.
   - `docs/<topic>` — Documentation and roadmap updates (e.g., `docs/roadmap`, `docs/data-dictionary`).
   - `feat/<module>` — Feature work scoped to one phase/module (e.g., `feat/db-schema`, `feat/custom-ds`, `feat/journey-engine`, `feat/frontend-planner`).
   - `fix/<issue>` — Targeted bug fixes.
2. **Pull Request & Review Discipline:**
   - Pull latest `main` before creating a new branch (`git checkout main && git pull origin main && git checkout -b feat/<name>`).
   - Keep commits atomic and descriptive using Conventional Commit prefixes (`docs:`, `feat:`, `fix:`, `test:`, `refactor:`, `chore:`).
   - Every PR requires at least one collaborator review and passing `pytest` + linter checks before merging into `main`.
   - Use **Squash & Merge** or **Rebase/Merge** consistently without rewriting shared history (`no git push --force` on shared branches).
3. **Conflict Prevention:**
   - Avoid two collaborators editing `sql/01_schema.sql`, `roadmap.md`, or `raastawise_core/` shared interfaces simultaneously without coordinating via issues/PRs.
   - Never commit `.venv/`, `.env`, un-anonymized survey CSVs, or local database binaries.
