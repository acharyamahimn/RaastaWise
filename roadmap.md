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
| Phase 0 | Planning, Requirements & Architecture | 16 | 9 | 7 | In Progress (Pending Approvals) |
| Phase 1 | Environment, Repository & Team Foundation | 13 | 2 | 0 | In Progress |
| Phase 2 | Data Collection, Survey & Preparation | 24 | 0 | 0 | Pending |
| Phase 3 | Database Design & SQL Implementation | 23 | 0 | 0 | Pending |
| Phase 4 | Python Foundation & OOP Domain Layer | 18 | 0 | 0 | Pending |
| Phase 5 | Custom Data Structures & Algorithms (Python) | 19 | 0 | 0 | Pending |
| Phase 6 | Journey Intelligence & Routing Engine | 16 | 0 | 0 | Pending |
| Phase 7 | NumPy Numerical Mobility Analysis | 16 | 0 | 0 | Pending |
| Phase 8 | Analytics & Visualization (Matplotlib + Streamlit) | 24 | 0 | 0 | Pending |
| Phase 9 | What-If Scenario Simulator | 11 | 0 | 0 | Pending |
| Phase 10 | Frontend Development (HTML5 / Bootstrap 5 / ES6) | 20 | 0 | 0 | Pending |
| Phase 11 | Application Integration & Session Architecture | 13 | 0 | 0 | Pending |
| Phase 12 | Administrator Dashboard & Operations | 12 | 0 | 0 | Pending |
| Phase 13 | Testing, Security & Performance Optimization | 16 | 0 | 0 | Pending |
| Phase 14 | Documentation, Syllabus Mapping & Final Demo | 15 | 0 | 0 | Pending |
| **Total** | **All Phases (0–14)** | **256** | **11** | **7** | **245 Remaining** |

> **Phase 0 Note:** 9 specification/design tasks are complete; the 7 unchecked Phase 0 tasks (`Blocked = 7`) await human confirmation (team scope freeze, faculty/guide approvals on `DEC-01`–`DEC-05`, and Phase 0 sign-off).

---

## 2. Pending Decisions and Blockers

| ID | Category | Item / Question | Impact | Owner | Status |
|---|---|---|---|---|---|
| `DEC-01` | Database | Choose primary RDBMS: **PostgreSQL 16+** (recommended baseline) vs **MySQL 8.0+** (if DBMS syllabus mandates MySQL Workbench / MySQL procedural syntax). See [docs/tech_decisions.md](docs/tech_decisions.md). | Phase 3, 11 | Team + DBMS Faculty | Pending Faculty Approval |
| `DEC-02` | Integration | Confirm whether the Python HTTP controller uses **Python stdlib `http.server.ThreadingHTTPServer`** (zero external framework dependencies, baseline recommendation for local demo only) OR whether **Flask / FastAPI** is permitted by faculty as a lightweight JSON API. See [docs/tech_decisions.md](docs/tech_decisions.md). | Phase 1, 11 | Team + Web/Python Faculty | Pending Faculty Approval |
| `DEC-03` | Frontend Libraries | Confirm whether **Leaflet.js** (for interactive maps) and **Chart.js** (for interactive JS charts alongside Matplotlib) via CDN/local vendor are permitted under the Frontend syllabus, or whether interactive JS visualizations should use HTML5 Canvas/SVG + Matplotlib endpoints. See [docs/tech_decisions.md](docs/tech_decisions.md). | Phase 10 | Team + Frontend Faculty | Pending Faculty Approval |
| `DEC-04` | ML Extension | Decide after Phase 2 data audit whether an **optional, separately approved ML extension** (e.g., `scikit-learn` or pure-NumPy regression for journey/wait-time estimation) is warranted by empirical data quality (provisional planning guideline: >= 500 clean labelled empirical observations) or remains strictly algorithmic/statistical. See [docs/tech_decisions.md](docs/tech_decisions.md). | Phase 6, 7 | Team + Analytics Faculty | Deferred Until Phase 2 |
| `DEC-05` | Survey Ethics | Confirm academic department requirements for informed consent text, anonymization retention window, and sample size target (suggested initial academic target: 60–120 commuter responses). See [docs/tech_decisions.md](docs/tech_decisions.md). | Phase 2 | Team + Project Guide | Pending Faculty Approval |
| `BLK-01` | Official Data | Downloadable official bulk datasets (CSV/GTFS/API) from AMTS, Janmarg BRTS, GMRC Metro, and AMC/`data.gov.in` have **not yet been verified** for completeness, schema, currency, or license. See [docs/tech_decisions.md](docs/tech_decisions.md). | Phase 2, 6 | Data Lead | Unverified |
| `BLK-02` | Repository Workflow & Access | Project owner adopted a **main-only Git workflow**: all development happens directly on `main` with no routine task branches or pull requests. Direct write access to `main` is verified via commit/push `bed87413d60c228aff0942ded8603f7dfd8cb87c`; no branch-protection or PR-review setup is required, and contributor safety relies on mandatory sync, atomic commits, no force-pushes, and single-writer coordination on shared files. See [docs/tech_decisions.md](docs/tech_decisions.md). | Phase 1 | Repo Owner / Team | Resolved |

---

## 3. Completed Milestones

- **Roadmap Initialization & Technical Review (Merged to `main` via PR #1):** Established the 15-phase master roadmap (`roadmap.md`), fixed scope guardrails, server-managed `HttpOnly` cookie + CSRF security model, group/time-aware ML validation rules, configurable reliability design, and data sufficiency/classification standards.
- **Phase 0 Foundation Documentation Drafted (9/16 Phase 0 tasks completed; 7 pending team/faculty sign-off):**
  - Created [docs/requirements.md](docs/requirements.md) (`FR-001`–`FR-038`, `NFR-001`–`NFR-011`, roles, use cases, provenance rules, acceptance criteria).
  - Created [docs/architecture.md](docs/architecture.md) (system architecture, Mermaid diagram, 8 data flows, cookie/CSRF security model, provisional Ahmedabad pilot criteria, and configurable 6-metric journey scoring formula).
  - Created [docs/tech_decisions.md](docs/tech_decisions.md) (`DEC-01`–`DEC-05` and `BLK-01`–`BLK-02` with honest pending statuses).
  - Created [docs/syllabus_mapping_draft.md](docs/syllabus_mapping_draft.md) (preliminary traceability tables for FSD-I, Python-I, Data Structures, and DBMS).
  - Created [docs/testing_plan.md](docs/testing_plan.md) (16 testing categories and Phases 1–14 verification matrix).
- **Main-Only Git Workflow Adopted (`BLK-02` Resolved):** Transitioned from historical initial PRs (PR #1 and PR #2) to the permanent **Main-Only Git Collaboration Strategy** (`bed87413d60c228aff0942ded8603f7dfd8cb87c` pushed directly to `origin/main`), verifying direct write access to `main` and completing the corresponding Phase 1 Git access and workflow tasks (2/13 Phase 1 tasks complete).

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
| **Option A (Recommended)** | HTML5/Bootstrap 5/ES6 frontend served by Python stdlib `http.server.ThreadingHTTPServer` exposing JSON endpoints + independent Streamlit app sharing `raastawise_core/` and the SQL database. | Zero unapproved web frameworks (no Flask/FastAPI/React/Node); genuine Fetch API + async JS; clean modular Python reuse; aligns 100% with syllabus. | Manual URL routing & JSON parsing in `ThreadingHTTPServer`; two separate server processes; **local academic dev/demo only (not for direct public production exposure)**. | **Adopt as Default** |
| **Option B (Faculty-Approved Upgrade)** | Replace `ThreadingHTTPServer` with **Flask** (or **FastAPI**) JSON API + shared DB + Streamlit. | Cleaner routing, request validation, and CORS handling. | Introduces a micro-framework outside the baseline syllabus list. | **Optional only with `DEC-02` approval** |
| **Option C (Rejected)** | Pure Streamlit monolith attempting to embed all HTML/Bootstrap/JS views. | Single server process. | Cannot cleanly demonstrate Fetch API, `localStorage`/`sessionStorage`, Bootstrap 5 responsive UI, and RESTful JSON CRUD. | **Rejected** |

### 5.3 Authentication, Session Security, and Process Boundaries
- **Critical Design Constraint:** The HTML/JS web application (e.g., `http://localhost:8000`) and the Streamlit analytics workbench (e.g., `http://localhost:8501`) run as **two independent server processes** and **do not automatically share browser sessions or authentication state**.
- **Server-Managed Authentication & Cookie Security (HTML/JS + Python HTTP Controller):**
  1. All authenticated commuter and administrator workflows (Registration, Login, Profile, Journey Planner, Stop Directory, Admin CRUD) use **server-managed authentication sessions** backed by the `user_sessions` table.
  2. Upon login, the server generates a cryptographically random high-entropy session token (`secrets.token_urlsafe`), stores **only a cryptographic hash/digest** (e.g., SHA-256) of that token in `user_sessions` (never the raw token), and delivers the raw session identifier exclusively via an **`HttpOnly` cookie** (`Secure` when served over HTTPS, `SameSite=Lax` or stricter where compatible).
  3. Authentication tokens are **never exposed to JavaScript** and **never stored in `localStorage` or `sessionStorage`**.
  4. Sessions enforce idle/absolute expiration, server-side invalidation on logout, and **session identifier rotation** on login and privilege/credential changes.
  5. All cookie-authenticated state-changing requests (`POST`, `PUT`, `PATCH`, `DELETE`) enforce **CSRF protection** (e.g., per-session CSRF token validated via `X-CSRF-Token` header against the server-side session record).
  6. **Permitted Browser Storage Only:** `localStorage` is restricted to theme, UI preferences, and non-sensitive settings; `sessionStorage` is restricted to temporary route comparison state, draft planner inputs, and other non-sensitive temporary UI state.
- **Streamlit Authentication Boundary:**
  1. **Streamlit** serves the **Mobility Analytics, Matplotlib Visualization & What-If Simulation Workbench** by querying **non-PII aggregated database tables and views** through **read-only database access** wherever possible.
  2. Authentication or administrator credentials and tokens must **never** be passed through URL query parameters. If any privileged Streamlit view is ever required beyond read-only aggregated analytics, it must require its own separate, properly secured authentication flow.
- **HTTP Server Deployment Limitation:**
  - Python's standard-library `http.server.ThreadingHTTPServer` is intended **strictly for local academic development and demonstration**, not for direct public internet or production exposure (it lacks production-grade reverse-proxy TLS termination, DoS/slowloris hardening, and process supervision). Any future public deployment requires an explicitly approved, hardened serving and security architecture; no unapproved framework is introduced silently here.

### 5.4 Technology Choices & Rationale
- **Frontend (`HTML5`, `CSS3`, `Bootstrap 5`, `Vanilla JS ES6`):** Directly aligns with syllabus; provides responsive grids, modals, alerts, client-side validation, non-sensitive `localStorage`/`sessionStorage` UI state, and cookie-authenticated `fetch()` integration without React/Node.
- **Core Backend & Analytics (`Python 3.11+`, `NumPy`, `Matplotlib`, `Streamlit`):** Directly covers Python OOP, functional utilities (`lambda`, `map`, `filter`, `reduce`), file/CSV handling, custom data structures, vectorized 1D/2D/3D numerical computing, static/exportable charts, and rapid interactive simulation UI.
- **Database (`PostgreSQL 16+` recommended, or `MySQL 8.0+` per `DEC-01`):** Full support for 1NF–BCNF normalization, foreign keys, `CHECK` constraints, views, stored procedures, SQL functions, triggers, `COMMIT`/`ROLLBACK`/`SAVEPOINT`, ACID transactions, and query plan analysis (`EXPLAIN`).
- **Map & Chart JS Rendering (`DEC-03`):** Prefer **Leaflet.js + OpenStreetMap tiles** for interactive stop/route maps if faculty approves CDN/vendor JS; otherwise use interactive HTML5 Canvas/SVG coordinate plots backed by Python/OSM coordinates.

---

## 6. Data Acquisition & Classification Strategy (Ahmedabad)

### 6.1 Mandatory Data Classification Standard
Relevant **transportation, stop/route, journey, survey, What-If scenario, and analytical evidence records** (including CSV datasets, `data_source_type` database columns, charts, and analytics API responses) must explicitly classify provenance into one of the four mandatory categories below (without introducing a fifth classification). Operational, authentication, and security/audit tables unrelated to mobility provenance (such as `users`, `user_sessions`, `favourite_routes`, and `admin_activity_logs`) are **not** forced to carry a transportation `data_source_type` classification.
1. **`OFFICIAL`** — Verified official agency schedules, station lists, fare slabs, or municipal open data.
2. **`FIELD_COLLECTED`** — Original commuter survey responses and direct field observations (stop amenities, landmarks, verified walk paths).
3. **`DERIVED`** — Computed metrics derived deterministically from official/field data (e.g., Haversine/network walking distances, transfer counts, headway averages, estimated reliability indices).
4. **`SIMULATED`** — Synthetic trips or parameter stress-test scenarios generated for simulation and scale testing. **Simulated data must carry an explicit visual badge/watermark and must never be presented as real Ahmedabad transit statistics or actual historical travel trends.**

**External Reference Lineage & OpenStreetMap (OSM) Staging Rules:**
- Community-contributed geographic data (such as OpenStreetMap / Overpass extracts) must **not** automatically be labelled `OFFICIAL` or `FIELD_COLLECTED`.
- External reference datasets track separate source-lineage metadata: `source_origin`, `source_url`, `source_license`, `source_accessed_at`, `source_record_id`, `attribution`, and `verification_status`.
- Unverified OSM stop or route records remain external reference material (`verification_status = 'UNVERIFIED_EXTERNAL_REFERENCE'`), never enter authoritative route/fare tables directly, and may only guide candidate location/connection discovery.
- Before promoting an OSM-derived stop or connection into the canonical project dataset, it must be independently verified via an official source or direct team field verification, preserving OSM ODbL attribution and classifying the canonical record (`OFFICIAL` or `FIELD_COLLECTED`) according to the evidence actually used; unverified items remain excluded from authoritative routing and fare claims.
- Visual OSM basemap tiles in the frontend map widget are strictly a visual background layer (with ODbL attribution) and are never treated as verified transit-network data.

### 6.2 Source Investigation Register

> **Honesty Note:** Initial web reconnaissance confirmed the existence of the portals listed below, **but downloadable bulk dataset availability, completeness, freshness, and licensing have NOT yet been verified** until Phase 2 hands-on inspection.

| Source | Official / Public URL | Potentially Available Fields | Format & Access Method | Verification Status | Known / Potential Limitations | Incorporation Strategy |
|---|---|---|---|---|---|---|
| **AMTS (Ahmedabad Municipal Transport Service)** | `https://amtsamc.com` / `https://amdavadone.in` | Route numbers, origin–destination, intermediate stop names, first/last bus, timetable, fare slabs. | Web portal (Journey Planner, Search by Stop, Time Table, Fare Chart). | **Needs Verification** (existence of portal confirmed; bulk CSV/JSON download not confirmed). | Likely HTML/dynamic portal without direct open CSV download; scraping must NOT violate Terms of Service. | Inspect for official downloadable PDFs/CSVs; otherwise use lawful structured manual transcription for top academic focus corridors + cross-check with OSM/Mobility Database. |
| **Ahmedabad Janmarg Ltd (BRTS)** | `https://janmarg.in` / `https://ajl.ahmedabadcity.gov.in` / `http://www.ahmedabadbrts.org` | BRTS corridors, station names, interchange hubs, service frequency, fare structure. | Official web portals + Mobility Database feed `mdb-3131` (`https://mobilitydatabase.org/feeds/mdb-3131`) & community GTFS (`amd-gtfs`). | **Needs Verification** (official portal & `mdb-3131` listing observed; feed completeness, update date, and license unverified). | Official site may lack raw GTFS; third-party GTFS mirrors may be outdated or partial. | Download `mdb-3131` GTFS archive if license allows, validate against official BRTS corridor maps, and tag source provenance accurately. |
| **Gujarat Metro Rail Corporation (GMRC — Ahmedabad Metro)** | `https://www.gujaratmetrorail.com` | Blue Line (East-West: Thaltej Gam–Vastral Gam), Red Line (North-South: Motera Stadium–APMC + extensions), Old High Court interchange, train timings, distance-based fares. | Official web pages & published fare/schedule tables. | **Needs Verification** (official site & corridor/fare model observed; machine-readable CSV/GTFS unverified). | Usually published as web tables or PDFs rather than GTFS/CSV. | Lawfully transcribe station list, sequence, frequencies, and official fare matrix into versioned `OFFICIAL` CSVs with source citation. |
| **Ahmedabad Municipal Corporation / OGD India** | `https://data.gov.in` (AMC Smart City / transit searches) | Potential municipal transit stop lists, city infrastructure CSV/JSON datasets. | Portal search & CSV/JSON download (requires registration/API key if applicable). | **Needs Verification** (datasets may be stale, partial, or unavailable). | Indian municipal datasets on `data.gov.in` are frequently outdated or incomplete. | Query during Phase 2; incorporate only verified, non-stale datasets with exact download date recorded. |
| **OpenStreetMap (Overpass API) & PTNA** | `https://overpass-turbo.eu/` and `https://ptna.openstreetmap.de/en/config.php?network=IN-GJ-Ahmedabad` | Candidate stop/station lat-long coordinates, stop names, `highway=bus_stop`, `railway=station`, `subway=yes`, nearby landmarks/POIs, pedestrian paths. | Overpass QL HTTP API returning JSON/GeoJSON (ODbL license, attribution required). | **Needs Verification** (query capability confirmed; completeness unverified; community data staged as unverified external reference). | Community-mapped data may have missing/outdated AMTS stops and is not authoritative without verification. | Stage with source-lineage metadata (`verification_status = UNVERIFIED_EXTERNAL_REFERENCE`); promote only after independent official or field verification (preserving ODbL attribution); exclude unverified items from authoritative routing/fares. |
| **Original Commuter Survey & Field Audits** | Internal Google Form / MS Form + CSV export | Origin, destination, modes, departure slot, duration, wait time, fare, walk distance, transfers, preferences, stop facilities/landmarks. | Structured survey + direct field observation logs. | **Planned (Phase 2)** | Small academic sample size; self-reported time/distance estimation bias. | Validate, clean, anonymize, and classify strictly as `FIELD_COLLECTED`. |
| **Synthetic Mobility Generator** | Internal Python generator script | Large-scale multi-day journey logs, peak/off-peak stress scenarios. | Deterministic seeded Python + NumPy generator. | **Planned (Phase 2/7)** | Not empirical Ahmedabad behavior. | Classify strictly as `SIMULATED` and isolate in UI/analytics. |

### 6.3 Lawful Data Collection Policy
- **Zero Unauthorized Scraping:** Never scrape websites in violation of `robots.txt` or portal Terms of Service, and never bypass CAPTCHAs or anti-bot gates.
- **Scoped Corridor Strategy (Practical Realism):** Third-party portal summaries mention "385+ routes" for AMTS (`amdavadone.in` listing, **not yet verified against an official bulk AMTS route registry**); regardless of exact citywide count, manually transcribing an entire metropolitan bus network without a verified GTFS feed is unrealistic for a semester project. If official bulk GTFS is incomplete or unavailable, define a **representative Ahmedabad Mobility Network** (e.g., operational Ahmedabad Metro corridors, primary BRTS corridors, and high-frequency AMTS trunk/feeder routes serving major commuter hubs such as Navrangpura/Gujarat University, Paldi, Lal Darwaza, Kalupur Railway Station, SG Highway, Maninagar, Sabarmati/Motera, and Vastral). Document exact verified route counts and coverage boundaries transparently in Phase 2.

### 6.4 Original Commuter Survey Design Specification
- **Suggested Sample Size Target:** Provisional academic planning target of **60–120 valid responses** (suggested minimum viable floor: 50 after cleaning; cross-sectional snapshot only — does not substitute for longitudinal daily/monthly time series).
- **Survey Method:** Online questionnaire (Google Forms / Microsoft Forms) + optional structured paper/in-person intercept at major Ahmedabad transit hubs/campuses.
- **Consent & Ethics:** Mandatory opening consent checkbox stating academic-only purpose, voluntary participation, right to skip demographic items, and no collection of names, phone numbers, emails, or student IDs.
- **Anonymization:** Strip form timestamps if needed to prevent correlation or retain only date + time-bucket; assign sequential/hashed `respondent_id` (`RESP-001` ...).
- **Survey CSV Schema (`survey_commuter_raw.csv` -> `survey_commuter_clean.csv`):**
  `respondent_id`, `consent_given`, `origin_area`, `destination_area`, `primary_mode`, `modes_used`, `departure_time_slot`, `approx_duration_min`, `approx_wait_time_min`, `travel_expense_inr`, `walking_distance_m`, `num_transfers`, `preferred_criterion`, `commute_frequency`, `voluntary_age_group`, `submission_date`, `data_source_type` (`FIELD_COLLECTED`).
- **Validation & Cleaning Rules:**
  - Reject rows where `consent_given != True`.
  - Enforce configurable provisional sanity bounds (`duration_min` in `[5, 240]`, `wait_time_min` in `[0, 90]`, `travel_expense_inr` in `[0, 500]`, `walking_distance_m` in `[0, 5000]`, `num_transfers` in `[0, 5]` — configurable in validator config).
  - Handle missing optional values explicitly (`NaN`/NULL flagged; impute wait/walk only in `DERIVED` copies with imputation logged, never overwrite raw values).
  - Deduplicate exact/near-duplicate rapid submissions (same `submission_date`, `origin_area`, `destination_area`, `departure_time_slot`, `approx_duration_min`, `travel_expense_inr`).

---

## 7. Model Training, Route Reliability & Prediction Strategy

### 7.1 Honest Justification Assessment (Algorithmic & Statistical Core)
- **Current Reality:** Real-time GPS bus telemetry and historical multi-month AVL/AFC smartcard logs from AMTS/BRTS/GMRC are not publicly verified. A small one-time academic survey (e.g., ~60–120 rows) is **insufficient** to reliably train and generalize machine learning models without severe overfitting. Machine learning is **not** a mandatory project requirement.
- **Primary Core Approach (No Fake ML):** RaastaWise Phase 6 will use **transparent algorithmic & statistical estimation**:
  - **Journey Duration:** `sum(segment_distance / mode_effective_speed(peak_flag)) + sum(stop_dwell) + sum(transfer_walk_time) + sum(estimated_wait_time)`.
  - **Waiting Time:** Schedule headway-based expected wait (`headway / 2` under uniform arrivals, adjusted by configurable peak-hour factor calibrated from empirical survey statistics when available, or clearly marked provisional assumptions otherwise).
  - **Peak-Hour Estimation:** Configurable time-window multipliers (e.g., provisional initial window definitions such as `08:30–11:00` and `17:30–20:30`, made configurable in DB/config and calibrated against Phase 2 official timetables and survey observations) computed with NumPy means, medians, and percentiles.
- **Route Reliability Scoring Design (Correction C):**
  - Do **not** hardcode an unverified fixed mode hierarchy (such as `Metro > BRTS > AMTS`) as an established empirical fact.
  - Store mode and route reliability baseline parameters as **configurable** settings in the database/config.
  - Ground reliability weights and variances in **verified operational or field-collected evidence** wherever available; where empirical evidence is unavailable, clearly label baseline parameters as **provisional heuristic assumptions**.
  - Explicitly distinguish an **estimated reliability score** (composite heuristic/statistical indicator) from **measured on-time performance (OTP)**, surface an accompanying **confidence / evidence-quality indicator** (`High` / `Medium` / `Low` + sample/source provenance), and never claim to measure actual service punctuality unless empirical schedule-vs-actual telemetry supports that claim.

### 7.2 Optional Separately Approved ML Extension (`DEC-04`)
Machine Learning is **optional (not mandatory)** and will **only** be pursued if explicitly approved under `DEC-04` **and** sufficient empirical data is collected. Any observation count below (e.g., `>= 500` empirical trips) is strictly a **provisional project planning guideline**, **not** a universal scientific guarantee that a dataset is sufficient for generalization. **`SIMULATED` records must never be used as a substitute for empirical training or evaluation data.**

**Validation & Partitioning Rules:**
1. Distinguish **regression** (continuous targets) from **classification** (discrete classes); never apply ordinary stratification directly to continuous target values.
2. Prefer **time-based** (chronological cutoff) or **group-aware** (`GroupShuffleSplit` / `GroupKFold`) train/validation/test separation whenever observations share respondents, routes, corridors, or time periods so observations from the same underlying trip or respondent never leak across partitions.
3. If target binning (e.g., quantile or domain-band binning) is ever used for approximate stratification in a regression task, explicitly document the binning method and its justification in `docs/model_documentation.md`.
4. Keep training, validation, and testing data strictly separate (fit all scalers, encoders, and imputers inside training partitions only); use cross-validation only in a way that respects relevant groups or time boundaries (`GroupKFold` / `TimeSeriesSplit`).
5. Use **MAE** and **RMSE** as primary regression metrics; justify any secondary metric specifically for the target variable.

| Candidate Task | Task Type | Prediction Objective | Required Input Features | Target Variable | Planning Guideline Gate | Split & Validation | Evaluation Metrics | Permitted Library | Key Limitations |
|---|---|---|---|---|---|---|---|---|---|
| **1. Journey Duration Prediction** | Regression | Predict door-to-door trip duration (minutes). | `mode_sequence`, `total_distance_km`, `num_stops`, `num_transfers`, `walking_distance_m`, `time_slot`, `is_peak_hour`, `day_type`. | `actual_duration_min` (continuous float) | Provisional guideline: >= 500 empirical/validated trips; < 5% missingness (no `SIMULATED` rows). | Group-aware (`respondent_id`/`corridor_day`) or time-based 70/15/15 split + `GroupKFold` / `TimeSeriesSplit` CV (no ordinary stratification on continuous target). | **Primary:** MAE, RMSE. **Secondary (justified):** $R^2$ (explained variance) or MAPE only if durations strictly > 0. | `scikit-learn` (or pure NumPy Ridge if `sklearn` excluded) | Sensitive to unmeasured traffic disruptions & weather. |
| **2. Waiting-Time Estimation** | Regression | Estimate expected boarding wait time at a stop (minutes). | `stop_id`/`zone`, `mode`, `route_headway_min`, `time_slot`, `is_peak_hour`, `is_interchange`. | `observed_wait_min` (continuous float) | Provisional guideline: >= 400 empirical stop-level wait observations across peak/off-peak (no `SIMULATED` rows). | Group-aware (`stop_id`/`respondent_id`) or time-based 80/20 split + `GroupKFold` / `TimeSeriesSplit` CV. | **Primary:** MAE, RMSE. **Secondary (justified):** 90th-percentile absolute error (tail wait risk). | `scikit-learn` / NumPy | Self-reported survey wait times exhibit rounding bias (5/10/15 min). |
| **3. Peak-Hour Delay / Travel-Time Band** | Regression (or Classification if discretized) | Estimate peak-hour travel-time inflation factor (`delay_min`) or discrete delay tier. | `corridor_id`, `mode`, `hour_of_day`, `baseline_offpeak_min`, `num_intersections`. | `delay_min` (continuous) or discrete delay class | Provisional guideline: >= 500 paired empirical peak/off-peak corridor samples (no `SIMULATED` rows). | Group-aware split by `corridor_id`/`day` or chronological time split + `GroupKFold`. | **Regression:** MAE, RMSE. **Classification (only if discrete):** Macro-F1 / Confusion Matrix. | `scikit-learn` / NumPy | Cannot predict rare incidents without live telemetry feed. |

> **Strict Rule:** RaastaWise shall **never** claim a trained ML model in UI, reports, or presentations unless reproducible training scripts, versioned empirical datasets, evaluation metrics output, and saved model artifacts exist in the repository.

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
- [x] Define exact functional & non-functional requirements in `docs/requirements.md`.
- [x] Document system architecture, process boundaries, and DB-shared integration flow in `docs/architecture.md`.
- [x] Draft baseline stack choices, decision proposals, and rationales in `docs/tech_decisions.md` (finalization pending `DEC-01`–`DEC-05` approvals).
- [x] Create the preliminary academic syllabus-to-feature traceability matrix in `docs/syllabus_mapping_draft.md` (final file/symbol mapping scheduled for Phase 14).
- [x] Define the provisional Ahmedabad pilot corridor coverage strategy and objective selection criteria (`docs/architecture.md` Section 8.2; exact routes/stops pending Phase 2 verification).
- [x] Establish the Data Classification policy (`OFFICIAL`, `FIELD_COLLECTED`, `DERIVED`, `SIMULATED`) scoped to transportation, journey, survey, scenario, and analytical evidence records (excluding unrelated auth/audit tables) and define UI badging standards.
- [x] Define the provisional overall journey scoring formula weights, edge-case rules (neutral `0.5` for zero-range dimensions across `|C| >= 2`, `N/A` comparative score for single candidate `|C| == 1`, query-relative interpretation), configurable peak-hour windows, and configurable route reliability parameters (distinguishing estimated reliability + separate confidence indicator from measured on-time performance).
- [x] Finalize the planned supporting documents register (see Section 10 of this roadmap).
- [x] Define acceptance criteria, benchmark environment/dataset conditions, and verification commands for Phases 1–14 in `docs/testing_plan.md`.
- [ ] Obtain team/guide sign-off on Phase 0 baseline before writing application code.

---

### Phase 1 — Environment, Repository & Team Foundation
**Goal:** Configure reproducible local environments, repository structure, Git collaboration rules, and CI/lint tooling.

- [x] Verify direct write access to `main` on `acharyamahimn/RaastaWise` (verified via direct commit and push `bed87413d60c228aff0942ded8603f7dfd8cb87c` to `origin/main`; `BLK-02` resolved).
- [x] Adopt and verify the project-approved Main-Only Git Collaboration Workflow documented in Section 11.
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
- [ ] Commit and push the completed, verified Phase 1 foundation milestone directly to `origin/main`.

---

### Phase 2 — Data Collection, Survey & Preparation
**Goal:** Verify official Ahmedabad sources lawfully, design and execute the commuter survey, collect field stop metadata, and build validated, classified CSV datasets.

#### 2A. Source Verification & Official / Geographic Data Acquisition
- [ ] Inspect AMTS official portals (`amtsamc.com`, `amdavadone.in`) and record exact accessible fields, formats, Terms of Service, and whether bulk downloads exist (`BLK-01`).
- [ ] Inspect Janmarg / BRTS portals (`janmarg.in`, `ajl.ahmedabadcity.gov.in`) and Mobility Database feed `mdb-3131` (`amd-gtfs`) to verify license, last-updated date, stop count, and route accuracy.
- [ ] Inspect GMRC Ahmedabad Metro portal (`gujaratmetrorail.com`) for Blue & Red Line station lists, interchange rules (Old High Court), train frequencies, and distance-based fare slabs.
- [ ] Search `data.gov.in` for Ahmedabad Municipal Corporation / transit datasets and verify usability and currency.
- [ ] Run scoped Overpass QL queries (`overpass-turbo.eu` / Overpass API) and check PTNA `IN-GJ-Ahmedabad` into an **unverified external reference staging dataset** with full source-lineage metadata (`source_origin`, `source_url`, `source_license`, `source_accessed_at`, `source_record_id`, `attribution`, `verification_status`).
- [ ] Record all verified findings, URLs, access dates, formats, and limitations in `docs/data_source_register.md`.
- [ ] Transcribe/export verified `OFFICIAL` AMTS, BRTS, and Metro route, stop, schedule, and fare tables into `data/raw/official/` with source-citation metadata.
- [ ] Independently verify any OSM-referenced candidate stops/connections via official sources or lawful direct field observations (recording facilities, landmarks, and walking paths without ratings, reviews, or verification timestamps) before promoting them into canonical `OFFICIAL` or `FIELD_COLLECTED` datasets; exclude unverified records from authoritative routing/fares.

#### 2B. Original Commuter Survey
- [ ] Draft commuter survey questionnaire (`docs/survey_questionnaire.md`) covering only approved fields: origin, destination, modes used, departure time slot, approximate duration, waiting time, travel expenses, walking distance, transfers, travel preferences, and optional voluntary non-account-category demographic fields.
- [ ] Add explicit informed consent header and anonymization notice (`DEC-05`).
- [ ] Pilot-test the survey with 5–10 respondents to verify clarity and average completion time (< 3 minutes).
- [ ] Collect suggested initial target sample (60–120 responses) and export raw CSV to `data/raw/survey_commuter_raw.csv` (stored locally/gitignored if containing raw timestamps, committing only anonymized data).
- [ ] Build Python anonymization & deduplication pipeline producing `data/processed/survey_commuter_clean.csv` (`FIELD_COLLECTED`, explicitly tagged as a cross-sectional survey snapshot rather than longitudinal daily/monthly series).

#### 2C. Cleaning, Validation, Derivation & Dataset Documentation
- [ ] Define CSV schemas for `transport_modes.csv`, `transport_stops.csv`, `stop_connections.csv`, `transport_routes.csv`, `route_stops.csv`, `fare_rules.csv`, `landmarks.csv`, and `journeys_survey.csv`.
- [ ] Implement Python CSV schema & bounds validator (`scripts/validate_datasets.py`) checking required columns, data types, configurable provisional Ahmedabad coordinate bounds (initial assumption `lat ~22.90–23.25`, `lon ~72.40–72.75` to be verified against OSM/official extracts), non-negative fares/distances, and valid `data_source_type`.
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

- [ ] Design the complete Entity-Relationship (ER) Diagram covering all entities (`users`, `user_sessions` storing `token_hash` only, `transport_modes`, `transport_stops`, `stop_facilities`, `landmarks`, `stop_connections`, `transport_routes`, `route_stops`, `fare_rules`, `journeys`, `journey_segments`, `favourite_routes`, `commuter_surveys`, `what_if_scenarios`, `admin_activity_logs`).
- [ ] Document stepwise normalization proof from **1NF → 2NF → 3NF → BCNF** (identifying functional dependencies and anomalies eliminated) in `docs/database_design.md`.
- [ ] Write `sql/01_schema.sql` with primary keys, foreign keys (`ON DELETE` / `ON UPDATE` policies), `NOT NULL`, `UNIQUE`, `DEFAULT`, and domain `CHECK` constraints (`role IN ('commuter', 'admin')`; `data_source_type IN ('OFFICIAL', 'FIELD_COLLECTED', 'DERIVED', 'SIMULATED')` scoped strictly to transportation, journey, survey, and scenario evidence tables, excluding unrelated auth/audit tables).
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
- [ ] Verify query optimization benchmarks against the suggested initial local target (`< 50 ms` for stop/route queries on a defined local hardware environment and seeded representative-corridor dataset, with exact conditions documented in `docs/testing_plan.md`).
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
- [ ] Implement password hashing (`hashlib.pbkdf2_hmac` / `hmac` stdlib), cryptographic session token generation (`secrets.token_urlsafe`), SHA-256 `token_hash` digest utilities, session expiry/rotation logic, and CSRF token verification helpers.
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
- [ ] Implement walking-connection edge builder enforcing a configurable transfer walk threshold (provisional initial default `<= 800 m`) using Haversine/network distance.
- [ ] Implement single-mode and multimodal pathfinding (BFS / Dijkstra / Yen's $K$-shortest path variant) finding multiple candidate routes between source and destination.
- [ ] Implement mode-specific fare calculator (`AMTS` stage/slab, `BRTS` distance/zone slab, `Ahmedabad Metro` station/distance slab, multimodal combined sum) using verified `OFFICIAL` rules.
- [ ] Implement estimated journey duration calculator combining in-vehicle travel time, stop dwell time, transfer walking time, and expected waiting time.
- [ ] Implement average waiting-time estimator incorporating route headway and configurable peak-hour congestion adjustment.
- [ ] Implement **estimated route reliability scoring** using configurable mode/route parameters grounded in verified operational or field-collected evidence when available (clearly labelled as provisional heuristic assumptions otherwise), explicitly distinguished from measured on-time performance, and paired with a confidence / evidence-quality indicator.
- [ ] Implement custom commuter journey preference profiles (e.g., *Balanced*, *Fastest*, *Cheapest*, *Minimum Walking*, *Minimum Transfers*) plus custom user slider weights.
- [ ] Implement multi-route comparison & recommendation engine returning ranked alternatives with human-readable trade-off explanations (using Phase 5 `PriorityQueue`).
- [ ] Implement peak-hour analysis service comparing configurable morning/evening peak windows vs off-peak journey metrics for any corridor (calibrated against Phase 2 schedules/survey data).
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
- [ ] Implement Transportation Expense Analysis & Monthly Travel Expenditure Trends (using actual dated journey observations when sufficient dated data exists; otherwise rendering an insufficient-data state).
- [ ] Implement Peak-Hour Commuting Trends & Peak vs Non-Peak Comparison metrics.
- [ ] Implement Commuter Travel-Pattern Analysis & Voluntary Demographic Analysis (using anonymized `FIELD_COLLECTED` survey fields only, explicitly labelled as survey-derived — zero commuter account categories).
- [ ] Implement Route Reliability Statistics (showing estimated score + confidence/evidence indicator) & Monthly Commuting Statistics (strictly gated on sufficient dated journey observations).
- [ ] Implement Matplotlib chart in `raastawise_core/analytics/charts.py` (with explicit titles, units, legends, and `data_source_type` watermark): Daily commuter activity chart (backed by actual dated journeys, or `SIMULATED` banner if simulated, or insufficient-data notice).
- [ ] Implement Matplotlib chart: Transport-mode distribution chart.
- [ ] Implement Matplotlib chart: Route comparison chart (duration / fare / score).
- [ ] Implement Matplotlib chart: Journey duration graph (histogram / box plot).
- [ ] Implement Matplotlib chart: Waiting-time distribution chart.
- [ ] Implement Matplotlib chart: Transportation expense graph.
- [ ] Implement Matplotlib chart: Peak vs non-peak comparison chart.
- [ ] Implement Matplotlib chart: Voluntary commuter demographic analysis chart (explicitly labelled as survey-derived).
- [ ] Implement Matplotlib chart: Route reliability graph (distinguishing estimated reliability from measured punctuality).
- [ ] Implement Matplotlib chart: Monthly travel expenditure trends chart (backed by actual dated journeys when sufficient, never misrepresenting a one-time survey or `SIMULATED` data as historical Ahmedabad trends).
- [ ] Build the **Streamlit Analytics App** (`streamlit_app/app.py`) querying non-PII aggregated DB views via read-only DB access wherever possible, with sidebar filters (mode, time slot, date range, data source classification toggle: Real/Survey vs Simulated).
- [ ] Integrate Matplotlib charts and tabular data-source provenance badges inside Streamlit pages.
- [ ] Implement chart PNG/SVG export capability for reports and optional consumption by the web frontend.
- [ ] Implement and verify explicit insufficient-data states in both analytics services and Streamlit views whenever dated daily/monthly observations are below minimum sufficiency thresholds.
- [ ] Verify Streamlit handles empty filter results gracefully with clear user alerts (no tracebacks).
- [ ] Verify simulated data toggle clearly banners charts when `SIMULATED` records are included and never presents `SIMULATED` series as real historical Ahmedabad trends.
- [ ] Verify every chart and KPI in Sections 3G and 3H renders accurately with seeded database data.

---

### Phase 9 — What-If Scenario Simulator
**Goal:** Deliver interactive before-and-after mobility simulations powered by the NumPy engine and dynamic graph updates.

- [ ] Design `WhatIfScenario` data model & DB persistence schema (scenario name, target route/mode/corridor, walking reduction % `0–100%`, waiting-time reduction % `0–100%`, configurable `fare_change_percent` provisional simulator bounds `-100%` to `+100%`, baseline vs simulated scores).
- [ ] Implement **walking-distance reduction simulation** (adjusting transfer/access walking meters and recalculating walk time + score).
- [ ] Implement **waiting-time reduction simulation** (modeling improved headway/frequency and recalculating total duration + reliability + score).
- [ ] Implement **transportation expense comparison** using `fare_change_percent` (`-100%` to `+100%`, where `-100%` reduces fare to zero, `0%` leaves fare unchanged, and `+100%` doubles baseline fare), ensuring simulated fares never become negative and original baseline fares remain unchanged.
- [ ] Implement **route score recalculation** using Phase 7 vectorized weighted scoring engine.
- [ ] Implement **travel-time comparison** and **before-and-after delta tables** (absolute & percentage change).
- [ ] Build interactive parameter controls (sliders enforcing `min`/`max` bounds: `0–100%` for reductions, `-100` to `+100` for `fare_change_percent`, clearly showing active percentage and resulting simulated fare; mode/route selectors; preference weight adjustments) in Streamlit (`streamlit_app/pages/what_if_simulator.py`).
- [ ] Render **dynamic before-and-after comparison graphs** (grouped bars, radar/multi-metric comparison, duration breakdown stacked bars) updating live on parameter change.
- [ ] Expose What-If simulation calculation via the Python HTTP JSON API (`POST /api/simulations/what-if`) validating all parameters independently on the backend and rejecting out-of-range inputs (`fare_change_percent < -100` or `> +100`; reductions `< 0` or `> 100`) with HTTP `400` structured validation errors (never silently clamping).
- [ ] Enforce explicit `SIMULATED` classification banner on all What-If outputs and saved scenario records, clearly separating simulated projections from empirical baseline trends and showing an insufficient-data notice if baseline real observations are sparse.
- [ ] Write unit tests verifying exact `0%`/`100%` reduction and `-100%`/`0%`/`+100%` `fare_change_percent` boundary execution, out-of-range rejection with HTTP `400` structured validation errors (no silent API clamping), non-negative simulated fares with unchanged baseline fares, monotonic score/duration changes, and zero-division safety.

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
- [ ] Implement **Interactive Web Charts** on `dashboard.html` and `simulator.html` (Chart.js if `DEC-03` approved, or interactive Canvas/SVG + backend Matplotlib endpoints) with explicit `OFFICIAL`/`FIELD_COLLECTED`/`DERIVED`/`SIMULATED` badges, survey-derived labels, and insufficient-data empty states for sparse daily/monthly series.
- [ ] Implement **What-If Simulator UI** in `simulator.html` with interactive sliders (`0–100%` walk/wait reductions; `-100` to `+100` for `fare_change_percent` displaying active percentage and resulting simulated fare), dynamic chart updates, and before-and-after comparison cards.
- [ ] Implement reusable JS utilities for **search, multi-column sorting, and client/server pagination** on stops, routes, and history tables.
- [ ] Implement Bootstrap **modals and confirmation dialogs** (e.g., confirm delete favourite, confirm admin deletion, logout confirmation).
- [ ] Implement centralized **notifications/toasts/alerts** and **loading spinners/skeletons** during async Fetch calls.
- [ ] Implement **`localStorage`** (theme, UI preferences, and non-sensitive settings ONLY) and **`sessionStorage`** (temporary comparison set, draft planner inputs, and non-sensitive temporary state ONLY — never store authentication tokens or secrets in browser storage).
- [ ] Implement `apiClient.js` using **`async/await` and Fetch API** with `credentials: 'same-origin'` for `HttpOnly` session cookies, `X-CSRF-Token` header on state-changing requests, structured error handling, and timeouts (never expose auth tokens to JavaScript).
- [ ] Implement responsive testing across desktop (1440px), tablet (768px), and mobile (375px) viewports with zero horizontal overflow.
- [ ] Verify zero excluded UI controls exist anywhere in HTML/JS templates.
- [ ] Run HTML/CSS/JS static checks and verify all client-side validations work before backend submission.
- [ ] Verify graceful UI error states when backend is unreachable or returns `4xx`/`5xx`.
- [ ] Add link/navigation card to open the companion Streamlit Analytics & Simulation Lab in read-only non-PII aggregated mode, with clear explanation of separate port/session scope and zero credentials/tokens in URL query parameters.
- [ ] Conduct end-to-end manual UI walkthrough across all commuter pages.

---

### Phase 11 — Application Integration & Session Architecture
**Goal:** Wire the HTML5/JS frontend, Python HTTP Controller, shared `raastawise_core` package, SQL database, and Streamlit workbench into one cohesive, honest architecture.

- [ ] Implement Python HTTP Controller (`api/server.py`) using `ThreadingHTTPServer` (explicitly documented as intended for local academic development and demonstration only, not direct public production exposure; or faculty-approved Flask/FastAPI per `DEC-02`) serving static `frontend/` assets and `/api/*` JSON routes.
- [ ] Implement server-managed `/api/auth/*` endpoints (register, login, logout, current profile, update profile) delivering session IDs via `HttpOnly` cookies (`Secure` over HTTPS, `SameSite=Lax` or stricter), storing only SHA-256 `token_hash` in `user_sessions`, enforcing session expiry, logout invalidation, session rotation on login/privilege change, and CSRF verification on state-changing requests.
- [ ] Implement `/api/stops/*` endpoints (list with search/filter/sort/pagination, stop detail with facilities/landmarks/connections).
- [ ] Implement `/api/journeys/*` endpoints (plan/compare routes, log journey transactionally, journey history, favourite routes CRUD).
- [ ] Implement `/api/analytics/*` and `/api/simulations/what-if` endpoints returning NumPy-computed JSON metrics and optional Matplotlib chart images.
- [ ] Implement `/api/admin/*` endpoints guarded by server-side `role == 'admin'` authorization check and CSRF validation (never rely on client-side checks alone).
- [ ] Implement unified JSON error envelope (`{ "error": { "code", "message", "details" } }`) and proper HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `500`).
- [ ] Configure same-origin serving cleanly (serving `frontend/` from the Python HTTP server eliminates cross-origin cookie/CSRF friction on the primary app).
- [ ] Verify Streamlit (`streamlit_app/`) reads non-PII aggregated data via read-only DB credentials from the exact same database instance and shares `raastawise_core/` without duplicating business logic.
- [ ] Document and verify the strict session boundary between the HTML/JS app and Streamlit (no URL query tokens or credentials passed in URLs, no false session-sharing claims).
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
- [ ] Implement **Admin Analytics & Statistics** summary cards (system counts and `OFFICIAL`/`FIELD_COLLECTED`/`DERIVED`/`SIMULATED` breakdown across relevant mobility/journey/survey tables, plus most searched O-D pairs).
- [ ] Implement **Data Import / Export** in UI & API (CSV upload with server-side validation + transactional `SAVEPOINT` batch insert; CSV export of stops, routes, and anonymized journeys).
- [ ] Implement **Activity History & Administrative Records** viewer backed by DB trigger-populated `admin_activity_logs` (filterable by admin, entity type, action, date range).
- [ ] Verify DB triggers automatically log every admin create/update/delete operation without bypassing via raw SQL.
- [ ] Write authorization & CSRF tests confirming `commuter` role cookie sessions receive `403 Forbidden` on all `/api/admin/*` endpoints and missing/invalid CSRF tokens are rejected.
- [ ] Verify admin CSV import rolls back cleanly on malformed rows without partial DB corruption.

---

### Phase 13 — Testing, Security & Performance Optimization
**Goal:** Execute rigorous verification across unit, integration, DS, DB, UI, security, and performance layers.

- [ ] Achieve full `pytest` unit test coverage across OOP models, custom exceptions, functional utilities, all 10 custom Data Structures, sorting algorithms, journey engine, and NumPy analytics.
- [ ] Execute integration test suite against a dedicated test database (transactions, triggers, stored procedures, views, API endpoints).
- [ ] Perform boundary & edge-case testing (zero transfers, disconnected stops, identical origin & destination, extreme What-If 0%/100% sliders, empty search queries, malformed CSV uploads).
- [ ] Perform **Security Audit**: verify parameterized SQL everywhere (SQL injection tests), password hashing (`pbkdf2_hmac` with per-user salt), `HttpOnly`/`SameSite`/`Secure` cookie flags, hashed `token_hash` storage in `user_sessions`, session expiry/logout invalidation/rotation, CSRF enforcement on state-changing endpoints, zero auth tokens in `localStorage`/`sessionStorage` or URL query parameters, server-side RBAC (`401`/`403`), XSS escaping on rendered strings, and no secrets committed in Git.
- [ ] Perform **Scope Compliance Audit**: grep/inspect codebase, DB schema, CSVs, and HTML pages to verify ZERO excluded features exist.
- [ ] Perform **Data Provenance & Sufficiency Audit**: verify `data_source_type` applies to relevant mobility/journey/survey/scenario tables (not unrelated auth/audit tables), survey-derived summaries are clearly labelled, `SIMULATED` data never poses as historical Ahmedabad trends, and insufficient-data states trigger properly on sparse dated series.
- [ ] Profile & optimize SQL queries (`EXPLAIN ANALYZE`) and Python routing/NumPy hotspots; evaluate against the suggested initial local benchmark (`< 300 ms` interactive route comparison on a defined local hardware environment, seeded representative-corridor graph size, and $K$-path configuration documented in `docs/testing_plan.md`).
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
| `docs/requirements.md` | Formal functional & non-functional requirements, excluded scope boundaries, scoring formula specification. | Phase 0 (Drafted) |
| `docs/architecture.md` | System architecture, component diagrams, HTTP API contract, Streamlit/DB boundary, NumPy tensor shapes. | Phase 0 (Drafted) |
| `docs/tech_decisions.md` | Decision & blocker register for `DEC-01`–`DEC-05` and `BLK-01`–`BLK-02`, trade-offs, and approval statuses. | Phase 0 (Drafted) |
| `docs/syllabus_mapping_draft.md` | Preliminary Phase 0 academic syllabus-to-feature traceability matrix (FSD-I, Python-I, DS, DBMS). | Phase 0 (Drafted) |
| `docs/testing_plan.md` | Unit, DS, DB, API, UI, security, and scope-compliance test strategy and exact planned verification commands. | Phase 0 (Drafted) / 13 |
| `docs/setup_guide.md` | Step-by-step Windows/Linux/macOS installation, venv, DB setup, seeding, and run instructions. | Phase 1 / 14 |
| `docs/data_source_register.md` | Verified URLs, access dates, formats, licenses, limitations, and lawful collection logs for Ahmedabad transit sources. | Phase 2 |
| `docs/survey_questionnaire.md` | Final commuter survey questions, consent text, anonymization & sampling protocol. | Phase 2 |
| `docs/data_dictionary.md` | Schema definitions, units, valid ranges, missing-value policies, and `data_source_type` rules for all CSVs. | Phase 2 |
| `docs/database_design.md` | ER diagram, 1NF→BCNF normalization proofs, SQL object catalog, transaction & `EXPLAIN` benchmarks. | Phase 3 |
| `docs/model_documentation.md` | Justification for statistical estimation vs separately approved ML extension (features, split, metrics, artifacts, limitations). | Phase 6 / 14 |
| `docs/syllabus_mapping.md` | Final verified traceability matrix mapping every academic syllabus requirement to exact file paths and symbols. | Phase 14 |

---

## 11. Main-Only Git Collaboration Strategy (2+ Collaborators)

> **Workflow Policy:** Branch-based task development (`feat/*`, `fix/*`, `docs/*`) and routine pull requests have been discontinued by the project owner. **All RaastaWise development happens directly on `main`.** Historical branches already in the repository must not be deleted.

### A. Single Development Branch
- `main` is the sole development and integration branch.
- All documentation, implementation, bug fixes, tests, and roadmap updates happen directly on `main`.
- Do not create feature branches, documentation branches, fix branches, or routine pull requests, and do not perform branch-to-`main` merges for ordinary tasks.

### B. Mandatory Pre-Task Synchronization
Before starting every task:
1. Run `git fetch origin` to retrieve the latest remote state.
2. Inspect the working tree (`git status`) before pulling.
3. If unexpected uncommitted changes exist, stop and inspect/reconcile them safely before continuing—**never** discard, reset, or automatically stash collaborator work.
4. Pull using `git pull --ff-only origin main` only when it is safe to fast-forward.
5. Confirm that the working tree is clean before modifying files.

### C. Task Execution
- Follow `roadmap.md` and the installed Gravitas skill (`.agents/skills/gravitas/SKILL.md`).
- Keep each task strictly within its assigned phase and approved scope.
- Inspect existing files before modifying them and preserve all collaborator contributions.
- Coordinate with collaborators before editing shared files (such as `sql/01_schema.sql`, `roadmap.md`, or shared `raastawise_core/` interfaces) simultaneously.
- Run all relevant tests and validation checks before committing.
- Update roadmap checkboxes only when the corresponding work is genuinely complete and verified.

### D. Commit and Push
- Create small, atomic commits using Conventional Commit prefixes (`feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`).
- Push completed commits directly to `origin/main`.
- **Never force-push** and **never rewrite shared Git history**.
- If a push is rejected because another collaborator updated `main`, run `git fetch origin` and inspect the new remote commits, then reconcile safely without overwriting anyone's changes; if conflicts cannot be resolved safely, stop immediately and report them.

### E. Collaboration Safety
- Only one contributor should actively modify a shared file at a time.
- Always synchronize with `origin/main` before starting work; never assume the local repository is up to date.
- Never commit `.env`, credentials, `.venv/`, local database binaries, or un-anonymized survey data.
- Do not bypass tests or validation checks merely to make a push succeed.
