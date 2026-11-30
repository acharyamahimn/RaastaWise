# RaastaWise — Software Requirements Specification (SRS)

> **Project Name:** RaastaWise  
> **Tagline:** *Every journey deserves a better connection.*  
> **Domain:** Smart Mobility, Urban Transportation, and Data Analytics  
> **Initial Geographical Focus:** Ahmedabad, Gujarat, India  
> **Phase:** Phase 0 — Planning, Requirements & Architecture (Specification Only; Not Implemented)  
> **Source of Truth:** [roadmap.md](../roadmap.md)

---

## 1. Project Overview

### 1.1 Identity & Target Users
- **Project Name:** RaastaWise
- **Tagline:** Every journey deserves a better connection.
- **Domain:** Smart Mobility, Urban Transportation, and Data Analytics.
- **Geographical Focus:** Ahmedabad, Gujarat, India.
- **Target Users:**
  - College students commuting across university/educational corridors.
  - Young professionals travelling between residential areas and commercial hubs.
  - Daily commuters using buses, BRTS, metro, and walking transfers.
  - Working adults comparing time, cost, and transfer convenience.

### 1.2 Problem Statement
Daily public transport commuters in Ahmedabad navigate multiple independent transit networks—Ahmedabad Municipal Transport Service (AMTS), Ahmedabad Janmarg Limited (BRTS), and Gujarat Metro Rail Corporation (Ahmedabad Metro)—alongside pedestrian transfer connections. Official information is fragmented across separate portals and schedules, making it difficult to compare multimodal routes holistically across total journey time, walking distance, waiting time, transfers, fare, and reliability. Furthermore, academic mobility analysis requires structured, provenance-tracked numerical tooling rather than ad-hoc estimates.

### 1.3 Proposed Solution
RaastaWise is a modular public transportation intelligence and numerical mobility analysis platform for Ahmedabad. It enables commuters to plan and compare single-mode and multimodal journeys across AMTS, BRTS, Ahmedabad Metro, and walking connections, explore a structured transport stop directory, analyze mobility trends using NumPy, Matplotlib, and Streamlit, run interactive What-If scenario simulations, and manage transit datasets through a role-protected administrator interface backed by a normalized relational database and custom Python data structures.

### 1.4 Project Objectives
1. Provide transparent multimodal journey planning and multi-criteria comparison across AMTS, BRTS, Ahmedabad Metro, and walking transfers.
2. Deliver structured Transport Stop Intelligence (facilities, nearby landmarks, connected stops, and walking distances) without out-of-scope user-review or civic-reporting modules.
3. Demonstrate rigorous academic engineering across Python OOP, 10 custom Python data structures, NumPy numerical analysis (1D/2D/3D arrays), Matplotlib visualizations, Streamlit analytics, relational DBMS (1NF–BCNF, triggers, procedures, transactions), and responsive HTML5/Bootstrap 5/ES6 web engineering.
4. Maintain strict empirical honesty by separating `OFFICIAL`, `FIELD_COLLECTED`, `DERIVED`, and `SIMULATED` data across storage, computation, and presentation.

### 1.5 Expected Academic & Practical Outcomes
- **Academic Outcome:** Complete, verifiable traceability across Semester 3/4 syllabus modules (FSD-I, Python-I, Data Structures in Python, and DBMS) grounded in an authentic domain application.
- **Practical Outcome:** A locally deployable, reproducible prototype demonstrating multimodal route comparison, transparent scoring, numerical mobility analysis, and What-If policy/infrastructure simulations for a representative Ahmedabad corridor network.

---

## 2. User Roles

RaastaWise defines strictly **two** user roles. **No commuter account categories** (such as Student, Working Professional, or General Commuter) and **no language-selection preferences** exist in user accounts or profiles.

### 2.1 Commuter
- Register a new account and authenticate via server-managed login/logout.
- View and update personal profile details and custom journey preferences.
- Plan single-mode and multimodal journeys between source and destination stops.
- Compare candidate routes across duration, walking distance, waiting time, transfers, fare, estimated reliability, and overall weighted score.
- Browse and search Transport Stop Intelligence (bus stops, metro stations, facilities, landmarks, connected stops, and transfer walking distances).
- Save, view, replay, and remove favourite routes.
- View personal journey history and log completed/planned trips.
- Run interactive What-If parameter simulations (where exposed in the web UI or analytics lab).

### 2.2 Administrator
- Authenticate with administrator privileges verified server-side on every privileged operation.
- Manage user accounts (view accounts, activate/deactivate status, assign `commuter` or `admin` role).
- Manage transportation modes (AMTS, BRTS, Metro configurable parameters).
- Manage transport stops, stop facilities, nearby landmarks, and inter-stop walking connections.
- Manage transport routes, ordered stop sequences, headways, and fare rules.
- Manage journey datasets (inspect records, filter by `data_source_type`, import/export validated CSVs, purge invalid `SIMULATED` test batches).
- View system-wide analytics summaries and immutable administrative audit trails.

---

## 3. Functional Requirements

> **Note:** All functional requirements below specify planned observable behavior for Phases 1–14. None are claimed as implemented in Phase 0.

### 3.1 User Management
- **FR-001:** The system shall allow a visitor to register a commuter account using a unique email, display name, and password validated on both client and server.
- **FR-002:** The system shall hash user passwords using a salted cryptographic key-derivation function (`pbkdf2_hmac`) before database persistence and never store plaintext passwords.
- **FR-003:** The system shall authenticate registered users via `POST /api/auth/login` and issue a server-managed session identifier delivered exclusively through an `HttpOnly` cookie.
- **FR-004:** The system shall allow an authenticated user to view and update their profile name, email (if unique), and default journey preference preset without exposing commuter account categories or language selectors.
- **FR-005:** The system shall invalidate the server-side session record upon logout and reject subsequent requests carrying the invalidated cookie.
- **FR-006:** The system shall restrict user accounts strictly to the roles `commuter` and `admin`.

### 3.2 Journey Planning & Comparison
- **FR-007:** The system shall allow users to select a source stop and destination stop from the Ahmedabad stop directory (preventing identical source and destination submissions with a clear validation message).
- **FR-008:** The system shall display route details for AMTS, BRTS, and Ahmedabad Metro services, including ordered stop sequences, mode labels, and headway/fare metadata.
- **FR-009:** The system shall compute both single-mode and multimodal candidate journeys combining AMTS, BRTS, Ahmedabad Metro, and walking-transfer connections within a configurable transfer walk limit (provisional default `<= 800 m`).
- **FR-010:** For every candidate journey, the system shall calculate and display: estimated journey duration (minutes), total walking distance (meters), estimated waiting time (minutes), number of transfers, estimated transportation expense (INR), estimated route reliability score with a separate confidence indicator, and a query-relative comparative weighted journey score when two or more candidate routes exist (`|C| >= 2`, assigning neutral `0.5` normalized value to any zero-range dimension); when only one candidate route exists (`|C| == 1`), the system shall display its metrics and show the comparative score as `N/A` / `"Not enough alternatives to compare"` without assigning an artificial `100`.
- **FR-011:** The system shall present multiple candidate routes side-by-side and rank them according to the user's selected preset (*Balanced*, *Fastest*, *Cheapest*, *Minimum Walking*, *Minimum Transfers*) or custom normalized weights (rejecting custom weights summing to zero), clearly noting that scores are relative to that origin–destination query and filter set rather than comparable across queries.
- **FR-012:** The system shall provide clear journey recommendations explaining why the top-ranked option outperformed alternatives (e.g., shortest total time vs lowest fare).
- **FR-013:** The system shall allow authenticated commuters to save and remove favourite routes and replay them in the planner.
- **FR-014:** The system shall persist logged journeys to the commuter's journey history and allow retrieval, sorting, and filtering of past journeys.

### 3.3 Transport Stop Intelligence
- **FR-015:** The system shall provide a searchable, filterable, sortable, and paginated Transport Stop Directory covering AMTS bus stops, BRTS stations, and Ahmedabad Metro stations.
- **FR-016:** For each selected stop, the system shall display stop name, code, mode(s), coordinates, available transportation facilities (e.g., shelter, seating, ticket counter, parking where verified), and nearby landmarks.
- **FR-017:** For each selected stop, the system shall list connected nearby stops/stations across modes along with calculated/verified walking distances in meters.
- **FR-018:** The Transport Stop module shall explicitly omit user ratings, user reviews, and last-verification timestamps.

### 3.4 Journey Intelligence (Python Services)
- **FR-019:** The Python journey engine shall calculate segment travel time, stop dwell time, walking-transfer time, and headway-adjusted waiting time using configurable mode speed and peak-hour parameters.
- **FR-020:** The Python fare calculator shall compute single-mode and combined multimodal fares using verified `OFFICIAL` fare slabs/rules (and clearly flag any provisional fare estimates if official slabs are incomplete).
- **FR-021:** The Python reliability scorer shall compute an **estimated route reliability score** from configurable mode/route parameters and available verified operational or field-collected variance (labelled as provisional heuristic assumptions where empirical data is unavailable), paired with an explicit **confidence / evidence-quality indicator**, and never claimed as measured on-time performance unless supported by empirical schedule-vs-actual telemetry.
- **FR-022:** The Journey Intelligence module shall compute peak-hour vs off-peak comparisons, commuter preference distributions, transport efficiency metrics (e.g., speed-per-INR), and route performance rankings.

### 3.5 Python Data Management, OOP & Custom Data Structures
- **FR-023:** The `raastawise_core` package shall implement `Commuter`, `TransportStop`, `TransportRoute` (with `AMTSRoute`, `BRTSRoute`, `MetroRoute` subclasses), `Journey`, and `JourneyAnalytics` classes demonstrating constructors, encapsulation (`@property`), inheritance, polymorphism, and method overriding.
- **FR-024:** The Python core shall raise and handle custom domain exceptions (`RaastaWiseError` hierarchy), utilize lists, tuples, dictionaries, sets, `lambda`, `map()`, `filter()`, `functools.reduce()`, `datetime`/`timedelta`, and UTF-8 CSV/file I/O.
- **FR-025:** The `raastawise_core/ds/` module shall implement from scratch in Python (without wrapping built-in `list`/`dict` as the core implementation): `Stack`, `Queue`, `CircularQueue`, `PriorityQueue`, `SinglyLinkedList`, `DoublyLinkedList`, `BinarySearchTree`, `AVLTree`, `Heap`, and `HashTable`, supporting insertion, deletion, searching, BST/AVL traversals (inorder, preorder, postorder, level-order), and custom sorting (`merge_sort`, `quick_sort`, `heap_sort`, `insertion_sort`).
- **FR-026:** The application shall integrate custom data structures into live operations (e.g., `HashTable` for stop lookup by code, `PriorityQueue` for route ranking, `DoublyLinkedList` for corridor traversal, `Stack` for comparison/What-If undo history, `AVLTree` for sorted stop indexing) and expose a read-only DS/Algorithms inspection demonstration.

### 3.6 NumPy Numerical Analysis
- **FR-027:** The NumPy analysis engine shall construct and operate on meaningful **1D** (metric vectors), **2D** (route/journey × metric comparison matrices), and **3D** (corridor/mode × time-period × metric cubes) arrays.
- **FR-028:** The NumPy engine shall demonstrate indexing, slicing, reshaping, concatenation (`concatenate`/`vstack`/`hstack`), splitting, sorting (`sort`/`argsort`), and conditional filtering with `np.where()`.
- **FR-029:** The NumPy engine shall compute mean, median, standard deviation, percentiles (`25th`, `50th`, `75th`, `90th`), vectorized weighted journey scores, duration/expense comparisons, peak-hour deltas, and What-If scenario recalculations.

### 3.7 Analytics Dashboard & Data Visualization
- **FR-030:** The Analytics Dashboard (in Streamlit and corresponding web dashboard endpoints) shall compute and display: City Mobility Overview KPIs (total analysed journeys, average duration, average walking distance, average waiting time, popular modes), route performance comparisons, transportation expense analysis, peak-hour commuting trends, commuter travel-pattern analysis, route reliability statistics (with confidence indicator), and monthly commuting statistics.
- **FR-031:** The Matplotlib visualization module shall generate all 10 required charts with titles, axis units, legends, and provenance watermarks:
  1. Daily commuter activity chart
  2. Transport-mode distribution chart
  3. Route comparison chart
  4. Journey duration graph
  5. Waiting-time distribution chart
  6. Transportation expense graph
  7. Peak vs non-peak comparison chart
  8. Voluntary commuter demographic analysis chart (from anonymized voluntary survey fields only)
  9. Route reliability graph
  10. Monthly travel expenditure trends chart
- **FR-032:** Daily and monthly trend charts shall plot **actual dated journey observations** only when sufficient dated observations exist, explicitly label survey-derived summaries as `FIELD_COLLECTED` (survey-derived), visibly banner any `SIMULATED` series, and display an **insufficient-data state** when real dated observations fall below configured thresholds.

### 3.8 What-If Scenario Simulator
- **FR-033:** The What-If Simulator (in Streamlit and via `POST /api/simulations/what-if`) shall allow interactive adjustment of walking-distance reduction (`0–100%`), waiting-time reduction (`0–100%`), configurable fare adjustment `fare_change_percent` (provisional simulator bounds **`-100%` to `+100%`**, inclusive, where `-100%` reduces fare to zero, `0%` applies no change, and `+100%` doubles the baseline fare; not actual transit fare policy), and scoring weights. Frontend sliders shall enforce `min`/`max` bounds (`0` to `100` for reduction percentages; `-100` to `+100` for `fare_change_percent`) and display the active percentage and resulting simulated fare clearly, while the backend API shall validate incoming values independently, reject out-of-range inputs (`< -100` or `> +100` for `fare_change_percent`; `< 0` or `> 100` for reductions) with HTTP `400 Bad Request` and a structured validation error (never silently clamping), ensure simulated fares never become negative, and leave original baseline fares unchanged.
- **FR-034:** Upon valid parameter adjustment, the simulator shall recalculate duration, walking/waiting impacts, transportation expense deltas, and composite route scores via the NumPy engine, and display dynamic before-and-after tables and graphs tagged explicitly as `SIMULATED`.

### 3.9 Administrator Dashboard
- **FR-035:** The Administrator Dashboard shall provide role-gated CRUD interfaces for managing users, transportation modes, transport stops (with facilities, landmarks, and connections), transport routes, and journey records.
- **FR-036:** The Administrator Dashboard shall support validated CSV import (wrapped in atomic DB transactions with `SAVEPOINT`/rollback on invalid rows) and CSV export, plus an audit-log viewer backed by database triggers (`admin_activity_logs`).

### 3.10 Database & Frontend Operations
- **FR-037:** The relational database shall enforce 1NF–BCNF normalization, primary/foreign keys, `CHECK`/`UNIQUE`/`NOT NULL` constraints, views, stored procedures, SQL functions, triggers, explicit transactions (`COMMIT`, `ROLLBACK`, `SAVEPOINT`), and indexed query optimization.
- **FR-038:** The web frontend (`HTML5`, `CSS3`, `Bootstrap 5`, `Vanilla JS ES6`) shall provide responsive layouts, interactive maps, search/filtering/sorting/pagination, interactive charts, Bootstrap modals and confirmation dialogs, client-side form validation, loading indicators, toast/alert notifications, non-sensitive `localStorage`/`sessionStorage`, and cookie-authenticated `Fetch API` (`async/await`) integration.

---

## 4. Non-Functional Requirements

- **NFR-001 (Security — Sessions & Cookies):** Server-managed sessions must generate cryptographically random tokens (`secrets.token_urlsafe`), persist only SHA-256 `token_hash` digests in `user_sessions`, deliver tokens exclusively via `HttpOnly` cookies (`Secure` when HTTPS, `SameSite=Lax` or stricter), enforce idle/absolute expiration, invalidate on logout, and rotate on login/privilege change.
- **NFR-002 (Security — CSRF & Input Hardening):** All cookie-authenticated state-changing HTTP endpoints (`POST`, `PUT`, `PATCH`, `DELETE`) must validate a per-session CSRF token (`X-CSRF-Token`). All SQL queries must use parameterized bindings; all user-controlled text rendered in HTML/JS must be escaped against XSS.
- **NFR-003 (Security — Storage & URL Hygiene):** Authentication tokens and administrator credentials must never be stored in `localStorage` or `sessionStorage`, never exposed to client JavaScript, and never transmitted in URL query parameters.
- **NFR-004 (Privacy):** Survey exports must strip direct PII (names, phone numbers, emails, IDs) and use anonymized `respondent_id` keys. Streamlit analytics must access aggregated, non-PII views via read-only database credentials wherever possible.
- **NFR-005 (Data Integrity & Provenance):** Database constraints and Python validators must reject negative fares, distances, or durations and enforce valid `data_source_type` values on all mobility/journey/survey/scenario records.
- **NFR-006 (Data Sufficiency Honesty):** One-time survey data must never be extrapolated into fabricated longitudinal daily/monthly historical trends; sparse time-series queries must return structured insufficient-data indicators.
- **NFR-007 (Performance — Provisional Local Benchmarks):** On a local developer workstation (conditions, hardware specs, and representative seeded dataset/graph size to be finalized in `docs/testing_plan.md`), indexed stop/route SQL queries target `< 50 ms` and interactive multimodal route comparison targets `< 300 ms`. These figures are **provisional initial benchmarks**, not verified production SLAs.
- **NFR-008 (Responsiveness & Usability):** Web pages must render cleanly without horizontal overflow at `375 px` (mobile), `768 px` (tablet), and `1440 px` (desktop) viewports using Bootstrap 5 grid breakpoints.
- **NFR-009 (Error Handling & Reliability):** Invalid inputs and backend/DB failures must return structured JSON error envelopes (`4xx`/`5xx`) and user-friendly UI alerts without exposing stack traces or leaving partial transactions committed.
- **NFR-010 (Reproducibility):** A collaborator must be able to recreate the Python virtual environment, initialize and seed the database from validated CSVs, run the automated test suite, and boot both local servers using documented commands.
- **NFR-011 (Deployment Limitation):** Python's standard-library `ThreadingHTTPServer` is strictly scoped for **local academic development and demonstration** and must not be exposed directly to public internet production traffic without a separate, explicitly approved hardened serving architecture.

---

## 5. Data Requirements & Provenance Classification

All datasets, CSV files, and database records representing **transportation infrastructure, routes, journeys, commuter surveys, What-If scenarios, and analytical evidence** must declare a `data_source_type` classification:

| Classification | Definition | Examples in RaastaWise | Presentation & Usage Rules |
|---|---|---|---|
| **`OFFICIAL`** | Authoritative schedules, station lists, route geometry, or fare matrices published by AMTS, AJL (BRTS), GMRC (Metro), or AMC/OGD portals. | Verified Metro station list & fare matrix; verified BRTS/AMTS route-stop sequences. | Primary source of truth for routing and fare calculation. |
| **`FIELD_COLLECTED`** | Primary empirical data gathered directly by the team via the anonymized commuter survey or lawful stop/landmark field audits. | Anonymized `survey_commuter_clean.csv` rows; observed stop facilities & nearby landmarks. | Explicitly labelled **survey-derived** or **field-observed** in analytics; cross-sectional snapshot unless dated over time. |
| **`DERIVED`** | Values computed deterministically from `OFFICIAL` or `FIELD_COLLECTED` inputs. | Haversine/network transfer walk distances, route length totals, empirical mean wait adjustments. | Reproducible via documented scripts from upstream sources. |
| **`SIMULATED`** | Synthetic journey logs or What-If scenario projections generated deterministically for stress-testing and policy/parameter exploration. | Seeded synthetic commuter trips; What-If reduced-walk/wait scenarios. | Must carry an explicit **`SIMULATED` badge/watermark**; never presented as real Ahmedabad transit statistics or empirical ML training data. |

> **Scope Clarification:** Operational and security tables unrelated to mobility provenance (`users`, `user_sessions`, `favourite_routes`, `admin_activity_logs`) are **not** assigned a `data_source_type` column. No official dataset is claimed to be acquired or verified in Phase 0 (`BLK-01`).

### 5.1 External Reference Lineage & OpenStreetMap Provenance Rules
Community-contributed open geographic data (such as **OpenStreetMap / Overpass API** extracts) must **not** automatically be classified as `OFFICIAL` or `FIELD_COLLECTED`, and no fifth canonical classification is introduced without a formal project decision. Instead, external reference records track separate source-lineage metadata and an explicit staging/verification status:
- **Lineage Metadata Fields:** `source_origin`, `source_url`, `source_license`, `source_accessed_at`, `source_record_id`, `attribution`, `verification_status`.
- **Mandatory Rules for OSM & External Community Data:**
  1. Unverified OSM stop or route records remain external reference material (`verification_status = 'UNVERIFIED_EXTERNAL_REFERENCE'`).
  2. Unverified OSM records must **not** automatically enter authoritative route or fare database tables.
  3. OSM data may be used in staging/research to identify candidate stop locations and walking connections.
  4. Before promoting an OSM-derived stop or connection into the canonical dataset, the team must independently verify it against an official source or direct team field verification.
  5. OSM ODbL attribution and license metadata must be preserved throughout the pipeline.
  6. Once independently verified, the promoted canonical record is classified (`OFFICIAL` or `FIELD_COLLECTED`, or `DERIVED` for computed metrics) according to the verification evidence actually used.
  7. Any record lacking independent verification remains marked as unverified external reference material and is excluded from authoritative routing and fare claims.
- **Map Background vs. Transit Dataset:** OpenStreetMap basemap tiles rendered in the frontend map widget are strictly a **visual map background** (with proper ODbL attribution) and must never be treated as verified transit-network data.

---

## 6. Scope Boundaries

### 6.1 Included Scope (Approved)
- User registration, login, profiles, and `commuter`/`admin` roles.
- Multimodal journey planning and comparison (AMTS, BRTS, Ahmedabad Metro, walking connections).
- Transport Stop Intelligence (stop details, facilities, landmarks, connected stops, walking distance between connected stops).
- Python OOP domain modeling, custom exceptions, functional utilities, CSV/datetime handling, and 10 custom Python data structures + sorting/traversal algorithms.
- NumPy numerical analysis (1D/2D/3D arrays, filtering, statistics, weighted scoring, scenario kernels).
- Analytics Dashboard, 10 Matplotlib visualizations, Streamlit workbench, and What-If Simulator.
- Administrator Dashboard with trigger-backed audit logs and transactional CSV import/export.
- Relational DBMS concepts (ERD, 1NF–BCNF, views, procedures, functions, triggers, transactions/ACID, query optimization).
- Responsive HTML5, CSS3, Bootstrap 5, Vanilla JS ES6 frontend.

### 6.2 Strictly Excluded Scope (Prohibited)
1. Commuter account categories (Student, Working Professional, General Commuter) as account types.
2. Multi-language / language-selection UI controls.
3. User ratings, star scores, or user-generated reviews for transport stops.
4. Last-verification timestamps on stops or civic records.
5. Last-Mile Connectivity Analysis as a separate standalone module (walking distance remains strictly a journey and transfer-connection metric).
6. Accessibility Intelligence, accessibility scoring, or accessibility improvement simulation.
7. Footpath condition analysis or footpath improvement simulation.
8. Community Reporting System, Commuter Feedback System, civic issue reporting/management, issue verification, feedback management, or geographic issue visualization.
9. Commuter satisfaction analysis.

> **Voluntary Demographic Analytics Note:** Chart 8 (*Commuter demographic analysis using appropriate, voluntarily collected data*) uses anonymized, optional survey attributes (e.g., voluntary age bracket or travel-frequency band) strictly for aggregate analytics—never as user account categories.

---

## 7. Core Use Cases

### UC-01: Commuter Registration & Cookie-Based Login
- **Actors:** Prospective / Registered Commuter, Python HTTP Controller, Relational DB.
- **Preconditions:** Database is initialized; user accesses `index.html` or `profile.html` over local HTTP server.
- **Main Flow:**
  1. User submits registration form (name, email, password) validated client-side.
  2. Server validates inputs, hashes password (`pbkdf2_hmac`), inserts `users` row (`role='commuter'`) inside a transaction.
  3. User submits login credentials; server verifies password hash, creates a random session token, stores its SHA-256 `token_hash` + expiry + CSRF secret in `user_sessions`, and sets an `HttpOnly`, `SameSite=Lax` cookie.
  4. UI updates authenticated navigation state without storing any auth token in `localStorage`/`sessionStorage`.
- **Alternative / Failure Flow:** Duplicate email returns `409 Conflict`; invalid password returns `401 Unauthorized` with generic error message; expired session cookie returns `401` and prompts re-login.
- **Expected Result:** Commuter is securely authenticated with server-managed session state and CSRF protection enabled.

### UC-02: Multimodal Journey Planning & Route Comparison
- **Actors:** Commuter (anonymous or authenticated), Journey Intelligence Engine, NumPy Scoring Engine.
- **Preconditions:** Seeded Ahmedabad stop/route graph loaded in memory/DB.
- **Main Flow:**
  1. Commuter selects distinct origin and destination stops, optional mode filter, departure time window, and preference preset (or custom weights).
  2. Frontend sends `POST`/`GET` request via `Fetch API` showing a loading spinner.
  3. Journey Engine computes candidate single-mode and multimodal paths (including `WALK_TRANSFER` edges within configurable limit), calculates duration, walking distance, waiting time, transfers, fare, estimated reliability (with separate confidence indicator), and query-relative normalized weighted score (`0.5` for zero-range dimensions when `|C| >= 2`, or `N/A` when `|C| == 1`).
  4. Frontend renders ranked route cards (or single-route metrics with `N/A` comparative score), trade-off explanation, and interactive map segments; temporary comparison state may reside in `sessionStorage`.
- **Alternative / Failure Flow:** Identical origin/destination blocked client-side and server-side (`400`); custom weights summing to zero rejected (`400`); disconnected stops return an empty-route explanation (`200` with informative message, not `500`).
- **Expected Result:** Commuter compares transparent multimodal alternatives and optionally logs a journey or saves a favourite route (if authenticated).

### UC-03: Transport Stop Intelligence Lookup
- **Actors:** Commuter, Stop Directory Service.
- **Preconditions:** Stop, facility, landmark, and stop-connection records exist in DB.
- **Main Flow:**
  1. Commuter opens `stops.html`, enters search text or filters by mode (`AMTS`, `BRTS`, `METRO`), sorts results, and navigates pagination.
  2. Commuter opens a stop detail modal; backend uses `HashTable` / indexed SQL lookup to return stop metadata, facilities, nearby landmarks, and connected stops with walking distances.
- **Alternative / Failure Flow:** Unknown stop ID returns `404`; empty search filter displays clean "No matching stops" state.
- **Expected Result:** Commuter inspects stop connections and landmarks cleanly without ratings, reviews, or verification timestamps.

### UC-04: Analytics Dashboard & Longitudinal Sufficiency Handling
- **Actors:** Commuter / Reviewer / Analyst, Streamlit Workbench, Matplotlib & NumPy Engines.
- **Preconditions:** Read-only DB connection active for Streamlit; dataset contains classified records.
- **Main Flow:**
  1. User opens Streamlit Analytics Dashboard and selects mode, time slot, and data provenance toggle (`OFFICIAL`/`FIELD_COLLECTED`/`DERIVED` vs `SIMULATED`).
  2. Dashboard queries aggregated non-PII views, executes NumPy statistics, and renders KPIs and Matplotlib charts with explicit provenance badges.
  3. For daily/monthly trend charts, service checks minimum dated observation count; if sufficient dated journeys exist, renders trend; otherwise displays an explicit **insufficient-data state** (never extrapolating a one-time survey into historical trends).
- **Alternative / Failure Flow:** Empty filter intersection displays a friendly info banner without tracebacks.
- **Expected Result:** Honest, provenance-tagged mobility insights matching actual data sufficiency.

### UC-05: What-If Scenario Simulation
- **Actors:** Commuter / Analyst, What-If Simulator (Streamlit or `simulator.html`).
- **Preconditions:** Baseline route/corridor metrics loaded.
- **Main Flow:**
  1. User selects target mode or corridor and adjusts sliders (`0–100%` walking-distance reduction, `0–100%` waiting-time reduction, `fare_change_percent` from `-100%` to `+100%`, and preference weights); frontend sliders enforce valid `min`/`max` bounds (`-100` to `+100` for `fare_change_percent`) and display the current percentage alongside the resulting simulated fare.
  2. Server/kernel validates all incoming parameters independently (`-100 <= fare_change_percent <= 100`, `0 <= reduction <= 100`), ensures resulting simulated fares remain non-negative while keeping original baseline fares unchanged, and executes the NumPy simulation kernel to recalculate durations, scores, and before-and-after percentage deltas.
  3. UI updates dynamic comparison charts and delta tables under a prominent `SIMULATED` banner.
- **Alternative / Failure Flow:** Values outside permitted bounds (e.g., `< 0%` or `> 100%` for reductions, or `fare_change_percent < -100%` or `> +100%` sent to `POST /api/simulations/what-if`) are **rejected with HTTP `400 Bad Request`** and a structured validation error—never silently clamped.
- **Expected Result:** Clear before-and-after impact analysis clearly distinguished from empirical metrics, with strict input validation and unchanged baseline fares.

### UC-06: Administrator Transit Data Management & CSV Import
- **Actors:** Administrator, Python HTTP Controller, Relational DB Triggers.
- **Preconditions:** User is authenticated with `role='admin'` cookie session and valid `X-CSRF-Token`.
- **Main Flow:**
  1. Admin creates/edits a stop or route or uploads a validated CSV batch in `admin.html`.
  2. Server verifies `admin` role + CSRF token, validates schema/bounds, executes changes inside a DB transaction (`BEGIN` / `SAVEPOINT` / `COMMIT`).
  3. Database `AFTER INSERT/UPDATE/DELETE` triggers automatically append audit rows to `admin_activity_logs`.
- **Alternative / Failure Flow:** Commuter role receives `403 Forbidden`; invalid CSV row triggers `ROLLBACK TO SAVEPOINT` / full `ROLLBACK` leaving DB consistent.
- **Expected Result:** Atomic admin updates with immutable trigger-driven audit records.

---

## 8. High-Level Module Acceptance Criteria (Target Specifications)

| Module | Verifiable Target Acceptance Condition (To Be Verified in Phases 3–13) |
|---|---|
| **Auth & Security** | Password hashes salted (`pbkdf2_hmac`); raw tokens absent from DB (`token_hash` only), JS storage, and URLs; `HttpOnly`/`SameSite=Lax` cookies enforced; CSRF enforced on all mutating endpoints; `commuter` blocked (`403`) on `/api/admin/*`. |
| **Data & Provenance** | 100% of mobility/survey/scenario records carry valid `data_source_type`; zero excluded columns; simulated outputs visibly watermarked; sparse dated series trigger insufficient-data states. |
| **Database** | Schema passes 1NF–BCNF review; FK/CHECK constraints reject invalid rows; triggers log admin mutations; `SAVEPOINT`/`ROLLBACK` prevents partial commits; `EXPLAIN` confirms index usage. |
| **Python Core & DS** | All 5 OOP classes + subclasses pass unit tests; all 10 custom DS classes + 4 sorting algorithms pass invariant & edge-case tests without wrapping `list`/`dict` shortcuts. |
| **Routing & NumPy** | Candidate single/multimodal routes calculated with configurable scoring weights (`sum = 1.0`, zero-sum rejected), neutral `0.5` for zero-range dimensions (`|C| >= 2`), `N/A` score for single candidate (`|C| == 1`), separate reliability confidence indicator, HTTP `400` on invalid What-If bounds (no silent clamping), and 1D/2D/3D NumPy tensor tests matching hand-calculated fixtures. |
| **Frontend & Streamlit** | Zero console errors; responsive at `375/768/1440 px`; client validation + Fetch `credentials: 'same-origin'` work end-to-end; all 10 Matplotlib charts render cleanly in Streamlit. |
