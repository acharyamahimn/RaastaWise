# RaastaWise — Master Testing & Verification Plan

> **Phase:** Phase 0 — Planning, Requirements & Architecture  
> **Important Notice:** Commands and tools listed below (`pytest`, `ruff`, `EXPLAIN ANALYZE`, browser checks) are **planned verification tooling** for Phases 1–14. None have been installed or executed yet, and no test results exist in Phase 0.  
> **Source of Truth:** [roadmap.md](../roadmap.md)

---

## 1. Testing Principles
1. **Evidence Over Claims:** A task or phase may be marked complete only after the relevant automated or deterministic check executes and passes **after** the final edit.
2. **Isolation:** Tests must run against dedicated test databases (`raastawise_test`) or in-memory/temporary directories—never mutating development or survey source files.
3. **Regression Discipline:** Every bug fix adds a targeted regression test before closing; full affected suites re-run after edits.
4. **Honesty Under Constraints:** Any verification requiring external data or manual UI inspection must record exact scope and limitations without fabricating coverage.

---

## 2. Testing Categories & Strategy

### 2.1 Unit Testing
- **Target:** `raastawise_core/` models, exceptions, functional utilities (`lambda`, `map`, `filter`, `reduce`), datetime helpers, CSV I/O, password/CSRF/token-hash helpers, and scoring formulas.
- **Planned Tool:** `pytest` (e.g., `pytest tests/unit/ -v`).

### 2.2 Integration Testing
- **Target:** Interaction between `api/server.py`, `raastawise_core/`, the relational DB, and `streamlit_app/` read-only views (e.g., registering -> logging in -> planning route -> saving favourite -> logging journey -> verifying view aggregation).
- **Planned Tool:** `pytest tests/integration/ -v` against a freshly seeded test database.

### 2.3 Database Testing
- **Target:** Constraint enforcement (`NOT NULL`, `UNIQUE`, `CHECK`, `FK`), view output accuracy, stored procedures, SQL functions, cursor routine behavior, trigger-driven `admin_activity_logs`, and `BEGIN`/`COMMIT`/`SAVEPOINT`/`ROLLBACK` atomicity.
- **Planned Tool:** SQL test scripts + `pytest tests/db/ -v`.

### 2.4 API Testing
- **Target:** HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`), uniform JSON error envelopes, query parameter filtering/pagination, and cookie/CSRF enforcement using a live local test instance of `ThreadingHTTPServer` (or `DEC-02` alternative).

### 2.5 Frontend Testing
- **Target:** HTML5 validation, ES6 Fetch `credentials: 'same-origin'`, `X-CSRF-Token` attachment, `localStorage`/`sessionStorage` non-sensitive usage, XSS escaping, responsive viewports (`375px`, `768px`, `1440px`), and zero uncaught console errors.
- **Planned Approach:** Structured manual browser walkthrough (Chrome/Edge DevTools) + static HTML/JS linting/grep checks.

### 2.6 Data Validation Testing
- **Target:** CSV schema completeness, UTF-8 encoding, Ahmedabad provisional coordinate bounding box, non-negative fares/distances/durations, consent gating (`consent_given == True`), deduplication, and `data_source_type` validity.
- **Planned Tool:** `python scripts/validate_datasets.py` + `pytest tests/data/`.

### 2.7 Numerical Accuracy & Scoring Edge-Case Testing
- **Target:** Hand-verified reference fixtures for 1D/2D/3D NumPy array slicing, reshaping, concatenation, splitting, `np.where()`, mean/median/std/percentiles, min-max normalization, weighted scoring, and What-If monotonicity.
- **Mandatory Journey Scoring Edge-Case Fixtures:**
  1. **Two candidates with different values across dimensions:** Verify exact normalized scores and weighted composite ranking.
  2. **Two candidates with identical values for one dimension:** Verify the zero-range dimension receives neutral normalized value `0.5` (neither `1.0` nor `0.0`).
  3. **Two candidates identical across all dimensions:** Verify every dimension receives `0.5`, yielding equal comparative scores (`50.0`) without arbitrary inflation to `100`.
  4. **Exactly one candidate (`|C| == 1`):** Verify individual route metrics are returned and comparative weighted score is `N/A` / `"Not enough alternatives to compare"` (never `100`).
  5. **Missing optional reliability:** Verify neutral fallback (`0.5`) and separate `Low` confidence indicator without altering weights.
  6. **Custom weights summing to zero:** Verify explicit rejection (`ValidationError` / HTTP `400`).

### 2.7B What-If Input Validation Testing
- **Frontend:** Verify sliders enforce `min=0` / `max=100` for walking-distance reduction % and waiting-time reduction %, and `min=-100` / `max=100` for `fare_change_percent`, while clearly displaying the selected percentage and resulting simulated fare.
- **Backend API (`POST /api/simulations/what-if`):**
  - Test reduction boundaries: `0%` and `100%` execute successfully (`200`); `< 0%` and `> 100%` reject with HTTP `400` and structured validation error (never silently clamped).
  - Test `fare_change_percent` boundaries (provisional simulator bounds `-100%` to `+100%`):
    - `-100%` -> succeeds (`200`), resulting simulated fare equals `0` (never negative), original baseline fare remains unchanged.
    - `0%` -> succeeds (`200`), simulated fare equals baseline fare.
    - `+100%` -> succeeds (`200`), simulated fare equals `2x` baseline fare, original baseline fare remains unchanged.
    - `< -100%` (e.g., `-101%`) and `> +100%` (e.g., `+101%`) -> rejected with HTTP `400` and structured validation error (never silently clamped).

### 2.8 Custom Data Structure Invariant Testing
- **Target:** All 10 custom Python classes (`Stack`, `Queue`, `CircularQueue`, `PriorityQueue`, `SinglyLinkedList`, `DoublyLinkedList`, `BinarySearchTree`, `AVLTree`, `Heap`, `HashTable`) and 4 sorting algorithms (`merge_sort`, `quick_sort`, `heap_sort`, `insertion_sort`).
- **Invariants Verified:** Empty pops/deletes, single-element delete, `CircularQueue` wrap-around & full state, `AVLTree` height balance ($|\text{BF}| \le 1$) across `LL`/`RR`/`LR`/`RL` rotations, `BST`/`AVL` sorted `inorder` traversal, `Heap` parent-child ordering, and `HashTable` collision chaining + load-factor rehashing without wrapping built-in `dict`/`list` shortcuts.

### 2.9 Authentication and Authorization Testing
- **Target:** Server-managed session lifecycle: `HttpOnly`, `SameSite=Lax` (and `Secure` over HTTPS) cookie attributes, SHA-256 `token_hash` persistence in `user_sessions` (raw token absent from DB), session expiration, logout invalidation, session rotation on login/privilege change, and `403 Forbidden` when `commuter` sessions call `/api/admin/*`.

### 2.10 Security Testing
- **Target:** CSRF rejection when `X-CSRF-Token` is missing/mismatched on `POST`/`PUT`/`PATCH`/`DELETE`, SQL injection payloads in search/auth inputs, XSS payloads (`<script>...`) in stop/user/favourite names, `localStorage`/`sessionStorage` audit confirming zero auth tokens, URL audit confirming zero tokens/credentials in query parameters, and secret-scan ensuring `.env`/credentials are untracked.

### 2.11 Performance Testing (Conditioned Benchmarks)
- **Provisional Targets (Not Verified SLAs):**
  - Indexed stop/route SQL queries: `< 50 ms`
  - Interactive multimodal route comparison API call: `< 300 ms`
- **Mandatory Recorded Test Conditions Before Benchmarking:**
  - Exact CPU model, RAM, OS, and Python/RDBMS versions
  - Exact dataset size (e.g., seeded representative network: $N$ stops, $M$ routes, $E$ edges, $J$ journey logs)
  - Graph search configuration ($K$ candidate paths, max transfer walk threshold, max transfers)
  - Cold vs warm connection/cache state and iteration count (median + 95th percentile latency).

### 2.12 Data Provenance, OSM Verification & Sufficiency Testing
- **Target:** Confirm `data_source_type` (`OFFICIAL`, `FIELD_COLLECTED`, `DERIVED`, `SIMULATED`) is present on mobility/journey/survey/scenario records and absent from unrelated auth/audit tables; verify `SIMULATED` data carries explicit banners and never mixes into empirical ML/analytics baselines; verify insufficient-data states trigger on sparse daily/monthly series; verify survey summaries are labelled survey-derived.
- **Mandatory Phase 2 OSM Provenance Tests (Planned Verification — No OSM Records Verified Yet):**
  1. Unverified OSM records retain `verification_status = 'UNVERIFIED_EXTERNAL_REFERENCE'`.
  2. Required source-lineage metadata is preserved (`source_origin`, `source_url`, `source_license`, `source_accessed_at`, `source_record_id`, `attribution`, `verification_status`).
  3. Unverified OSM records are blocked by validation/seeding gates from entering authoritative route or fare datasets.
  4. Promotion to canonical tables fails unless paired with independent official-source verification or direct team field verification evidence.
  5. Promoted records receive the appropriate canonical classification (`OFFICIAL`, `FIELD_COLLECTED`, or `DERIVED`) matching the actual verification evidence.
  6. ODbL attribution and licensing metadata remain intact after promotion.
  7. Frontend/UI tests confirm visual OSM basemap tiles carry ODbL attribution and are never treated or queried as verified transportation-network records.

### 2.13 Scope Compliance Testing
- **Target:** Automated search/audit across SQL schemas, CSV headers, Python models, and HTML/JS templates confirming **zero** excluded features (no commuter account categories, language selectors, stop ratings/reviews, verification timestamps, standalone last-mile modules, accessibility/footpath scoring, or community/civic reporting).

### 2.14 Regression Testing
- **Target:** Re-running the relevant full `pytest` regression suite (`unit` + `ds` + `db` + `integration`) after defect fixes, re-running affected tests after any correction, and executing the relevant regression suite before committing completed phase work directly to `main`. Before committing and pushing, synchronize safely with the latest `origin/main` (`git fetch origin` and `git pull --ff-only origin main`).

### 2.15 Final Clean-Install Testing
- **Target:** Fresh directory/environment dry run in Phase 13/14: create clean `.venv`, install `requirements.txt`, initialize empty DB (`scripts/init_db.py`), seed CSVs (`scripts/seed_database.py`), run full `pytest`, boot `api/server.py` and `streamlit_app/app.py`, and verify end-to-end smoke journeys.

---

## 3. Phase-by-Phase Verification Matrix (Phases 1–14)

| Phase | Objective | What Must Be Tested | Acceptance Criteria | Expected Evidence | Planned Tools / Commands |
|---|---|---|---|---|---|
| **Phase 1** | Reproducible dev environment & repo setup | Python `.venv`, DB connection (`SELECT 1`), Streamlit boot, `ThreadingHTTPServer` smoke response, linter/test runner boot. | Clean `.gitignore`, zero secrets tracked, smoke test & DB ping succeed. | Command outputs from env checks & smoke test. | `python -m pytest`, `ruff check .`, `streamlit --version` |
| **Phase 2** | Lawful data acquisition, survey cleaning & validation | Official source logs, OSM staging/lineage metadata (`UNVERIFIED_EXTERNAL_REFERENCE`, promotion gate, ODbL attribution, basemap vs dataset separation), survey consent/anonymization/dedup, Ahmedabad bounds, `data_source_type` tags, zero excluded fields. | 0 schema/range errors across `OFFICIAL`, `FIELD_COLLECTED`, `DERIVED`, `SIMULATED` CSVs; unverified OSM blocked from authoritative route/fare datasets; promoted OSM records carry ODbL attribution + verified canonical classification; zero raw PII committed. | Validator pass output + OSM provenance test logs + `docs/data_source_register.md` + `docs/data_dictionary.md`. | `python scripts/validate_datasets.py`, `pytest tests/data/` |
| **Phase 3** | BCNF relational schema, SQL objects & seeding | DDL execution, 1NF–BCNF review, FK/CHECK constraints, views, procedures, functions, cursor routine, triggers, `SAVEPOINT`/`ROLLBACK`, `EXPLAIN`. | All constraints reject invalid rows; triggers log admin edits; `SAVEPOINT` rolls back partial failures; conditioned `< 50 ms` query benchmark logged. | DB test pass counts, trigger audit rows, `EXPLAIN` output. | `python scripts/init_db.py`, `python scripts/seed_database.py`, `pytest tests/db/` |
| **Phase 4** | Python OOP domain layer & utilities | `Commuter`, `TransportStop`, `TransportRoute` subclasses, `Journey`, `JourneyAnalytics`, exceptions, functional utils, CSV/datetime, password/session-hash/CSRF helpers. | All OOP invariants, overriding, and exception cases pass; 0 lint issues. | `pytest` unit test summary + `ruff` output. | `pytest tests/unit/ -v`, `ruff check raastawise_core/` |
| **Phase 5** | 10 custom Python DS & sorting algorithms | All 10 DS ops, edge cases, AVL rotations, hash collisions/resizing, BST traversals, 4 sorts, and benchmarks. | 100% invariant & edge-case pass rate; zero `dict`/`list` shortcut implementations. | `pytest` DS suite output + benchmark table. | `pytest tests/ds/ -v` |
| **Phase 6** | Multimodal routing & journey intelligence | Graph construction, single/multimodal paths, fare/duration/wait/reliability+confidence scoring, preference re-ranking, favourites/history. | Reference Ahmedabad routes rank sensibly; zero `SIMULATED` data in official graph; reliability distinguishes estimate + confidence from OTP. | `pytest` routing test output + reference journey fixture assertions. | `pytest tests/routing/ -v` |
| **Phase 7** | NumPy 1D/2D/3D numerical engine | 1D/2D/3D arrays, slicing, reshaping, concat/split, `np.where()`, stats, percentiles, weighted scoring, scenario kernels. | Outputs match hand-verified small matrix fixtures within floating-point tolerance (`1e-6`). | `pytest` numerical test output. | `pytest tests/analytics/test_numpy_engine.py -v` |
| **Phase 8** | Analytics services, Matplotlib & Streamlit | All KPIs, 10 Matplotlib charts, provenance badges, survey-derived labels, insufficient-data empty states, read-only Streamlit views. | All 10 charts render cleanly without tracebacks; sparse dated series show insufficient-data state; `SIMULATED` banner shown when active. | Chart export files + Streamlit smoke & dashboard service tests. | `pytest tests/analytics/ -v`, `streamlit run streamlit_app/app.py` |
| **Phase 9** | What-If Scenario Simulator | Walk/wait reduction sliders (`0–100%`), `fare_change_percent` (`-100%` to `+100%`), score recalculation, before/after tables & graphs, API boundary validation, `SIMULATED` banner. | Exact `0%`/`100%` reductions and `-100%`/`0%`/`+100%` `fare_change_percent` succeed (non-negative simulated fare, baseline fare unchanged); out-of-range API inputs rejected with HTTP `400` (no silent clamping); monotonic duration/score behavior verified; zero mixing with empirical history. | `pytest` simulator tests + UI/API boundary logs. | `pytest tests/analytics/test_what_if.py -v` |
| **Phase 10** | Responsive HTML5/Bootstrap 5/ES6 frontend | Forms, validation, Fetch `credentials: 'same-origin'`, `X-CSRF-Token`, non-sensitive `localStorage`/`sessionStorage`, maps/charts, modals, 3 viewports. | 0 console errors; 0 horizontal overflow (`375/768/1440 px`); 0 excluded UI controls; 0 auth tokens in browser storage. | Browser DevTools checklist + static grep checks. | Manual browser matrix + static JS/HTML check |
| **Phase 11** | Full integration & session boundary | Same-origin `ThreadingHTTPServer`, `HttpOnly` cookies, hashed tokens, rotation, CSRF, Streamlit read-only DB sync, zero URL tokens. | E2E commuter & admin API flows pass; HTML/JS writes reflect in Streamlit read-only queries; `ThreadingHTTPServer` demo limits documented. | Integration test pass output + API trace logs. | `pytest tests/integration/ -v` |
| **Phase 12** | Administrator Dashboard & audit operations | Role-gated `/api/admin/*`, user/mode/stop/route/journey CRUD, transactional CSV import/export, trigger audit viewer. | `commuter` receives `403`; invalid CSRF rejected; malformed CSV batch rolls back atomically; triggers record all mutations. | Admin RBAC/CSRF/CSV rollback test outputs. | `pytest tests/integration/test_admin.py -v` |
| **Phase 13** | Security, scope, provenance & performance audit | Full regression, SQLi/XSS/CSRF/cookie audits, scope grep, provenance audit, conditioned `< 300 ms` route benchmark, clean-install dry run. | 0 critical/high vulnerabilities; 0 excluded features; 0 lint errors; clean-install dry run passes end-to-end. | Full `pytest` report, `ruff` output, `EXPLAIN` plans, recorded benchmark conditions. | `pytest -v`, `ruff check .`, security/scope audit scripts |
| **Phase 14** | Final docs, syllabus mapping & demo prep | Doc-to-code parity, ER diagram, flowcharts, `syllabus_mapping.md`, screenshots, report accuracy, viva dry run. | 100% alignment between documented paths/symbols/outputs and actual codebase; zero fabricated claims. | Final reviewed `docs/`, clean `git status`, release tag `v1.0-demo`. | `git status`, doc link/symbol check, live demo dry run |
