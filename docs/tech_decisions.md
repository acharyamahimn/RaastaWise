# RaastaWise — Technical Decision & Blocker Register

> **Purpose:** Central register tracking architectural, database, frontend, analytical, ethical, and operational decisions (`DEC-01`–`DEC-05`) and blockers (`BLK-01`–`BLK-02`).  
> **Integrity Rule:** No decision is marked approved or resolved without verified faculty, project-guide, or team confirmation.  
> **Phase:** Phase 0 — Planning, Requirements & Architecture

---

## Summary Status Table

| ID | Title | Recommended Baseline | Approval Required | Current Status | Responsible Role |
|---|---|---|---|---|---|
| `DEC-01` | Primary Relational Database Engine | PostgreSQL 16+ (with MySQL 8.0+ fallback if syllabus mandates) | Yes (DBMS Faculty + Team) | **Pending Faculty Approval** | Backend / DBMS Lead |
| `DEC-02` | Python HTTP Controller Mechanism | Stdlib `http.server.ThreadingHTTPServer` (local academic dev/demo only) | Yes (Python/Web Faculty) | **Pending Faculty Approval** | Backend / API Lead |
| `DEC-03` | Frontend Map & Chart Libraries | Leaflet.js + OSM tiles & Chart.js (with HTML5 Canvas/SVG + Matplotlib fallback) | Yes (Frontend Faculty) | **Pending Faculty Approval** | Frontend Lead |
| `DEC-04` | Machine Learning Extension Scope | No mandatory ML; algorithmic/statistical core; optional post-Phase 2 ML extension only if justified | Yes (Analytics Faculty + Team) | **Deferred Until Phase 2** | Analytics Lead |
| `DEC-05` | Commuter Survey Ethics & Sample Protocol | Anonymous, consent-gated survey (suggested initial target: 60–120 responses) | Yes (Project Guide / Dept) | **Pending Faculty Approval** | Data & Survey Lead |
| `BLK-01` | Official Ahmedabad Transit Data Availability | Lawful verification in Phase 2 + scoped corridor fallback if bulk feeds unavailable | N/A (External Fact Check) | **Unverified** | Data Lead |
| `BLK-02` | Git Collaboration Workflow & Direct `main` Access | Main-only workflow: direct development on `main`, mandatory sync, atomic commits, no force-push, single-writer coordination | Confirmed by Project Owner | **Resolved** | Repository Owner (`acharyamahimn`) & Team |

---

## `DEC-01` — Primary Relational Database Selection

- **ID:** `DEC-01`
- **Decision Title:** Selection of Primary Relational Database Management System (PostgreSQL 16+ vs MySQL 8.0+)
- **Context:** RaastaWise requires a relational database demonstrating ER modelling, 1NF–BCNF normalization, primary/foreign keys, `CHECK` constraints, views, stored procedures, SQL functions, triggers, explicit transactions (`COMMIT`, `ROLLBACK`, `SAVEPOINT`), ACID properties, audit trails, and query optimization (`EXPLAIN`). Both the HTML/JS HTTP Controller and the Streamlit Analytics Workbench share this database.
- **Available Options:**
  1. **PostgreSQL 16+** (via `psycopg` v3 driver)
  2. **MySQL 8.0+** (via `mysql-connector-python` driver and MySQL Workbench)
- **Recommended Option:** **PostgreSQL 16+** (initial technical recommendation), with **MySQL 8.0+** retained as an equivalent syllabus-compliant alternative if DBMS coursework requires MySQL Workbench or MySQL-specific procedural syntax.
- **Rationale:** PostgreSQL provides strict SQL standard compliance by default, rich `CHECK` constraints, `EXPLAIN (ANALYZE, BUFFERS)`, clean transactional DDL, and expressive PL/pgSQL functions/procedures and triggers. However, academic DBMS courses frequently standardize on MySQL 8.0 and MySQL Workbench for ER forward/reverse engineering.
- **Advantages:**
  - *PostgreSQL 16+:* Strongest `CHECK`/domain enforcement, expressive `EXPLAIN ANALYZE`, clean read-only role permissions for Streamlit views, full `SAVEPOINT` support.
  - *MySQL 8.0+:* Direct alignment with common university MySQL lab setups and MySQL Workbench ER tools; `InnoDB` supports ACID, FKs, triggers, `SAVEPOINT`, and procedures.
- **Disadvantages:**
  - *PostgreSQL 16+:* Slightly different procedural/trigger syntax (`CREATE FUNCTION ... RETURNS TRIGGER`) than traditional MySQL `DELIMITER //` lab examples.
  - *MySQL 8.0+:* Historically requires explicit `STRICT_TRANS_TABLES` awareness and has less detailed `EXPLAIN ANALYZE` diagnostics than PostgreSQL.
- **Dependencies:** Phase 3 (`sql/*.sql`), Phase 11 (Python DB connector), Phase 14 (`docs/database_design.md`).
- **Approval Required:** DBMS Faculty & Team confirmation.
- **Current Status:** **Pending Faculty Approval** (faculty has **not** yet approved a final choice).
- **Responsible Person or Role:** Backend / DBMS Lead.

---

## `DEC-02` — Python HTTP Controller & Frontend-to-Python Integration

- **ID:** `DEC-02`
- **Decision Title:** Browser Frontend to Python Integration Layer (`ThreadingHTTPServer` vs Flask vs FastAPI)
- **Context:** The HTML5/Bootstrap 5/ES6 frontend requires `Fetch API` JSON communication with Python services (journey routing, stop lookup, auth cookies, NumPy metrics, admin CRUD) without introducing React, Node.js, or unnecessary unapproved frameworks.
- **Available Options:**
  1. **Python standard-library `http.server.ThreadingHTTPServer`** serving static frontend files and `/api/*` JSON routes.
  2. **Flask** (lightweight Python WSGI micro-framework).
  3. **FastAPI** (modern ASGI framework + Uvicorn).
- **Recommended Option:** **Option 1 — Python standard-library `http.server.ThreadingHTTPServer`** as the zero-dependency baseline for local academic development and demonstration.
- **Rationale:** It requires zero third-party web framework installations, remains 100% within baseline Python syllabus boundaries, serves static assets and JSON from the same origin (simplifying `HttpOnly` cookie and CSRF flows), and directly delegates business logic to `raastawise_core/`.
- **Advantages:**
  - Zero external web framework dependencies; zero syllabus-compliance risk.
  - Same-origin serving prevents cross-origin cookie/CORS complications during local demo.
- **Disadvantages:**
  - Requires manual route dispatch, query/JSON body parsing, cookie parsing, and static-file MIME/path-traversal hardening.
  - **Deployment Limitation:** `ThreadingHTTPServer` is strictly for **local academic development and demonstration** and is **not** suitable for direct public production exposure (lacks production reverse-proxy TLS, DoS/slowloris hardening, and worker management).
- **Dependencies:** Phase 1 (dev server setup), Phase 10 (`apiClient.js`), Phase 11 (`api/server.py`).
- **Approval Required:** Python / Web Faculty approval (mandatory if upgrading to Flask/FastAPI; recommended confirmation even for baseline).
- **Current Status:** **Pending Faculty Approval**.
- **Responsible Person or Role:** Backend / API Lead.

---

## `DEC-03` — Frontend Interactive Mapping and Charting Libraries

- **ID:** `DEC-03`
- **Decision Title:** Use of Leaflet.js and Chart.js vs Pure HTML5 Canvas/SVG and Server-Rendered Matplotlib
- **Context:** Section 3M requires interactive maps and interactive charts in the HTML/Bootstrap/Vanilla JS frontend, while the core stack lists HTML5, CSS3, Bootstrap 5, Vanilla JS ES6, Python, NumPy, Matplotlib, and Streamlit.
- **Available Options:**
  1. **Leaflet.js** (with OpenStreetMap tiles) for maps + **Chart.js** for browser charts (loaded via pinned local vendor files or approved CDN).
  2. **Pure Vanilla JS + HTML5 Canvas / SVG** coordinate map/charts + **Matplotlib PNG/SVG endpoints** from Python.
- **Recommended Option:** **Option 1 (Leaflet.js + Chart.js)** if explicitly permitted by Frontend faculty; otherwise **Option 2 (Vanilla JS HTML5 Canvas/SVG + Matplotlib endpoints)** as a zero-library fallback.
- **Rationale:** Leaflet.js provides genuine pan/zoom OpenStreetMap basemap geography for Ahmedabad stops and transfer links, while Chart.js provides responsive tooltips and dynamic slider updates; however, syllabus rules prohibit assuming third-party JS libraries are permitted without checking. Note: OpenStreetMap basemap tiles act strictly as a **visual background layer** (with ODbL attribution) and are never treated as verified transit-network data.
- **Advantages:**
  - *Option 1:* Rich interactive UX, standard OpenStreetMap attribution, minimal custom drawing code.
  - *Option 2:* 100% vanilla ES6/HTML5 compliance with zero external JS dependencies.
- **Disadvantages:**
  - *Option 1:* Depends on faculty syllabus approval and network tile access (or offline local caching for maps).
  - *Option 2:* Simpler schematic map without street tile backgrounds.
- **Dependencies:** Phase 10 (`stops.html`, `planner.html`, `dashboard.html`, `simulator.html`).
- **Approval Required:** Frontend Faculty approval.
- **Current Status:** **Pending Faculty Approval**.
- **Responsible Person or Role:** Frontend Lead.

---

## `DEC-04` — Machine Learning Extension Evaluation

- **ID:** `DEC-04`
- **Decision Title:** Algorithmic/Statistical Core vs Separately Approved Machine Learning Extension
- **Context:** RaastaWise computes journey duration, waiting time, peak-hour adjustments, and route reliability. Official real-time GPS/AVL telemetry is unverified, and the planned academic survey is small (~60–120 responses).
- **Available Options:**
  1. **Algorithmic & Statistical Estimation Only (Baseline):** Transparent schedule headway, distance/speed, and NumPy statistical multipliers.
  2. **Separately Approved ML Extension (Post-Phase 2):** Optional regression models (e.g., `scikit-learn` or pure-NumPy Ridge regression) for journey duration or waiting-time estimation, pursued **only** if Phase 2 yields sufficient clean empirical data (provisional planning guideline: `>= 500` empirical observations) and faculty approves.
- **Recommended Option:** **Option 1 as mandatory MVP baseline**, keeping **Option 2 strictly deferred until Phase 2 data audit**.
- **Rationale:** A 60–120 row one-time survey cannot support generalizable ML without overfitting. **`SIMULATED` data must never substitute for empirical training or evaluation data.** Regression validation (if ever triggered) must use time-based or group-aware splits (`GroupKFold` / `TimeSeriesSplit`) with MAE and RMSE as primary metrics—never ordinary stratification on continuous targets.
- **Advantages:**
  - Eliminates fake ML claims, overfitting, and data-leakage risks.
  - Keeps MVP mathematically transparent, explainable, and verifiable.
- **Disadvantages:**
  - Predictions rely on calibrated statistical/schedule heuristics rather than learned non-linear traffic patterns.
- **Dependencies:** Phase 2 data audit, Phase 6 (Journey Engine), Phase 14 (`docs/model_documentation.md`).
- **Approval Required:** Analytics Faculty & Team confirmation after Phase 2 audit (if ML extension is pursued).
- **Current Status:** **Deferred Until Phase 2** (no ML trained or claimed).
- **Responsible Person or Role:** Analytics Lead.

---

## `DEC-05` — Commuter Survey Ethics, Anonymization & Sampling Protocol

- **ID:** `DEC-05`
- **Decision Title:** Informed Consent, PII Exclusion, Retention, and Sample Target for Commuter Survey
- **Context:** Phase 2 includes an original commuter survey collecting Ahmedabad trip patterns and optional voluntary demographic slices for analytics.
- **Available Options:**
  1. Anonymous, consent-gated digital/intercept survey (suggested initial target: **60–120 valid responses**, minimum floor 50; zero PII fields collected; sequential/hashed `respondent_id`; raw form timestamps stripped after date/time-bucket extraction).
  2. Larger institutional survey (> 200 responses) requiring broader departmental coordination.
- **Recommended Option:** **Option 1** (anonymous, consent-gated 60–120 response academic survey).
- **Rationale:** Feasible within semester timelines, protects participant privacy by design (no names, emails, phone numbers, or enrollment IDs), and aligns with voluntary demographic analytics without creating user account categories.
- **Advantages:** Low privacy risk, fast validation/cleaning, realistic academic workload.
- **Disadvantages:** Cross-sectional snapshot only; cannot establish longitudinal daily/monthly citywide trends; subject to self-reporting rounding bias.
- **Dependencies:** Phase 2 (`docs/survey_questionnaire.md`), Phase 8 (survey-derived analytics).
- **Approval Required:** Project Guide / Academic Department confirmation.
- **Current Status:** **Pending Faculty Approval** (Project Guide confirmation required before survey distribution).
- **Responsible Person or Role:** Data & Survey Lead.

---

## `BLK-01` — Official Ahmedabad Transportation Data Verification

- **ID:** `BLK-01`
- **Decision / Blocker Title:** Verification of Official AMTS, BRTS (Janmarg), GMRC (Metro), and AMC/OGD Datasets
- **Context:** Initial web searches identified portals (`amtsamc.com`, `amdavadone.in`, `janmarg.in`, `ajl.ahmedabadcity.gov.in`, Mobility Database `mdb-3131`, `gujaratmetrorail.com`, `data.gov.in`, OpenStreetMap Overpass API / PTNA). However, actual bulk downloadability, schema completeness, currency, and Terms of Service have **not** been verified.
- **Available Options / Mitigation Paths:**
  1. Verify official downloads / GTFS licenses lawfully in Phase 2A.
  2. Where bulk official downloads are absent, apply lawful alternatives: structured manual transcription of a **scoped representative Ahmedabad corridor network**, OpenStreetMap Overpass queries staged strictly as **unverified external reference material** (tracking `source_origin`, `source_url`, `source_license`, `source_accessed_at`, `source_record_id`, `attribution`, `verification_status`), and direct field observations.
- **Recommended Option:** Execute Phase 2A verification audit first and fall back to the scoped representative network + staged OSM reference + independent official/field verification without violating Terms of Service or scraping gates.
- **Rationale:** Prevents scope creep, legal/ToS violations, and mislabelling community OSM records as `OFFICIAL` or `FIELD_COLLECTED`. Unverified OSM records never enter authoritative route/fare tables and are promoted into canonical datasets only after independent official or direct field verification (classified by the evidence actually used, preserving ODbL attribution).
- **Advantages:** Realistic semester scope; clear `OFFICIAL` vs `FIELD_COLLECTED` vs `DERIVED` provenance.
- **Disadvantages:** Representative corridor subset will not cover every peripheral AMTS route unless a verified GTFS feed is confirmed.
- **Dependencies:** Phase 2A, Phase 3 seeding, Phase 6 transit graph.
- **Approval Required:** Team confirmation of Phase 2 corridor boundaries; Data Lead verification evidence.
- **Current Status:** **Unverified** (scheduled for Phase 2A investigation).
- **Responsible Person or Role:** Data Lead.

---

## `BLK-02` — Git Collaboration Workflow & Direct `main` Access

- **ID:** `BLK-02`
- **Decision / Blocker Title:** Main-Only Git Collaboration Workflow and Direct `main` Write Access on `acharyamahimn/RaastaWise`
- **Context:** Following historical initialization and Phase 0 setup (completed via historical PR #1 and PR #2), the project owner discontinued branch-based development and adopted a **main-only Git workflow** for all ongoing RaastaWise development. Direct write access to `main` was verified by commit and direct push `bed87413d60c228aff0942ded8603f7dfd8cb87c` (`docs: adopt main-only collaboration workflow`) to `origin/main`.
- **Available Options:**
  1. **Main-Only Direct Workflow (Selected):** All development happens directly on `main` with mandatory pre-task sync (`git fetch origin` + `git status` + `git pull --ff-only origin main`), small atomic commits, direct pushes to `origin/main`, no force-pushes or shared-history rewriting, and single-writer coordination on shared files.
  2. **Branch-and-PR Workflow (Discontinued):** Routine `feat/*`, `fix/*`, `docs/*` branches and pull requests for individual tasks.
- **Recommended / Adopted Option:** **Option 1 — Main-Only Direct Workflow** (selected by project owner; no routine feature/documentation/fix branches, no routine pull requests, and no branch-protection or PR-review setup required).
- **Rationale:** Matches the project owner's explicit workflow choice for a small academic team, eliminates branch/PR overhead, and preserves safety through disciplined pre-task synchronization, atomic commits, non-destructive conflict reconciliation, and single-writer file coordination.
- **Advantages:**
  - Simple, transparent commit history directly on `main`.
  - Lower collaboration friction while preserving safety via mandatory `ff-only` sync and test verification before push.
- **Disadvantages:**
  - Collaborators must coordinate carefully on shared files (`sql/01_schema.sql`, `roadmap.md`, `raastawise_core/`) and never push unverified or broken code to `main`.
- **Dependencies:** All Phases (1–14) commit and push procedures (Section 11 of `roadmap.md`).
- **Approval Required:** Confirmed by Project Owner (discontinuing branch/PR workflow); direct write access verified via `bed87413d60c228aff0942ded8603f7dfd8cb87c` (no GitHub repository settings were modified by tooling).
- **Current Status:** **Resolved**.
- **Responsible Person or Role:** Repository Owner (`acharyamahimn`) & Team.
