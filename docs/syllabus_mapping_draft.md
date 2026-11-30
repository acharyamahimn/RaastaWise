# RaastaWise — Academic Syllabus Mapping (Draft)

> **Status:** Preliminary Phase 0 Draft Mapping  
> **Important Notice:** This document maps agreed academic syllabus topics to planned RaastaWise modules and phases. Final exact file paths, line numbers, class/function names, and SQL object verification will be completed in **Phase 14** (`docs/syllabus_mapping.md`) after implementation.  
> **Source of Truth:** [roadmap.md](../roadmap.md)

---

## 1. FSD-I (Full Stack Development — Frontend & Web Integration)

| Academic Topic | Planned Implementation | RaastaWise Module | Roadmap Phase | Expected Demonstration Evidence |
|---|---|---|---|---|
| **HTML5** | Semantic multi-page layout (`header`, `nav`, `main`, `section`, `article`, `footer`), accessible labels, native input constraints. | Web Frontend (`frontend/*.html`) | Phase 10 | Validated HTML5 pages for planner, stop directory, dashboard, simulator, profile, and admin. |
| **CSS3** | Custom responsive theme variables, route comparison card styling, provenance badges, mobile layout adjustments. | Web Frontend (`frontend/css/`) | Phase 10 | Consistent visual theme and clean layout across `375px`, `768px`, and `1440px` viewports. |
| **Bootstrap 5** | Responsive grid, navbar/offcanvas, cards, tables, modals, confirmation dialogs, alerts/toasts, spinners, badges. | Web Frontend (`frontend/`) | Phase 10, 12 | Interactive Bootstrap components across commuter and administrator dashboards. |
| **JavaScript ES6** | Modular ES6 files (`import`/`export`), arrow functions, destructuring, template literals, `const`/`let`, classes/helpers. | Web Frontend (`frontend/js/`) | Phase 10 | Clean modular ES6 codebase with zero console errors. |
| **DOM Manipulation** | Dynamic rendering of ranked route cards, stop detail modals, sorted/paginated tables, and XSS-safe `textContent` updates. | Web Frontend (`frontend/js/`) | Phase 10, 12 | Live DOM updates on search, filter, sort, pagination, and What-If sliders. |
| **Event Handling** | Form submit listeners, slider `input`/`change` debounced handlers, modal confirmation callbacks, filter/sort clicks. | Web Frontend (`frontend/js/`) | Phase 10 | Responsive UI reactions to user interactions across all pages. |
| **Form Validation** | HTML5 constraint attributes + ES6 custom validation feedback on registration, login, planner (distinct O-D), and admin forms. | Web Frontend (`frontend/js/`) | Phase 10, 12 | Inline validation messages preventing invalid submissions client-side. |
| **LocalStorage** | Persisting non-sensitive UI preferences (theme, default table page size, preferred display settings). Never stores auth secrets. | Web Frontend (`frontend/js/`) | Phase 10 | Preferences persist across browser reloads without storing sensitive tokens. |
| **SessionStorage** | Persisting temporary route comparison selections and draft planner inputs within the active tab session. Never stores auth secrets. | Web Frontend (`frontend/js/`) | Phase 10 | Temporary comparison state survives intra-tab navigation and clears on tab close. |
| **Promises** | Promise-based HTTP wrapper, timeout racing, and error-envelope handling inside API client utilities. | Web Frontend (`frontend/js/`) | Phase 10, 11 | Clean Promise rejection handling for network timeouts and `4xx`/`5xx` API responses. |
| **async / await** | Asynchronous data fetching for route planning, stop details, history logging, and admin CRUD flows. | Web Frontend (`frontend/js/`) | Phase 10, 11 | Non-blocking UI with loading spinners during asynchronous API calls. |
| **Fetch API** | Same-origin `fetch()` calls using `credentials: 'same-origin'` for `HttpOnly` session cookies and `X-CSRF-Token` headers. | Web Frontend + Python HTTP Controller | Phase 10, 11 | Browser network trace demonstrating JSON GET/POST/PUT/DELETE exchanges with cookie auth & CSRF. |

---

## 2. Python-I (Core Python, OOP, Functional Programming & Numerical Analytics)

| Academic Topic | Planned Implementation | RaastaWise Module | Roadmap Phase | Expected Demonstration Evidence |
|---|---|---|---|---|
| **Python Fundamentals** | Modular packages, type hints, clean control flow, docstrings, constants, and CLI/script entry points. | `raastawise_core/`, `scripts/` | Phase 4, 6 | Passing `pytest` suite and linter checks across modular Python packages. |
| **Functions** | Pure scoring, Haversine distance, headway wait, fare calculation, and validation functions with clear contracts. | `raastawise_core/routing/`, `utils/` | Phase 4, 6 | Unit-tested functions with edge-case assertions. |
| **Lists, Tuples, Dicts, Sets** | Stop sequences (lists), coordinate pairs/bounds (tuples), stop/mode lookup maps (dicts), unique mode/facility sets (sets). | `raastawise_core/models/`, `services/` | Phase 4, 6 | Domain model tests verifying collection operations in `JourneyAnalytics` and `TransportStop`. |
| **Lambda Functions** | Inline sorting keys and lightweight transformation predicates for route/stop filtering. | `raastawise_core/utils/` | Phase 4 | Unit tests verifying dynamic filter/sort predicates. |
| **map(), filter(), reduce()** | Transforming fare/metric lists (`map`), filtering candidate routes by mode/budget/walk limit (`filter`), aggregating totals (`functools.reduce`). | `raastawise_core/utils/` | Phase 4 | Unit tests demonstrating functional pipeline results matching expected journey totals. |
| **File Handling** | UTF-8 reading/writing with `with open(...)`, `try/except/else/finally`, CSV import/export, and report/chart file export. | `raastawise_core/utils/`, `scripts/` | Phase 2, 4, 8 | Validated CSV import/export round-trips and saved chart artifacts. |
| **datetime** | Peak-hour window classification, journey timestamp parsing, monthly grouping, and session expiry calculations via `datetime`/`timedelta`. | `raastawise_core/utils/`, `services/` | Phase 4, 6 | Unit tests covering boundary times, peak windows, and session expiration. |
| **os (OS / Path Handling)** | Environment variable config loading, directory/path resolution, and safe artifact output path checks (`os`/`pathlib`). | `raastawise_core/`, `scripts/` | Phase 1, 4 | Cross-platform path tests and clean local environment bootstrap. |
| **OOP & Encapsulation** | `Commuter`, `TransportStop`, `TransportRoute`, `Journey`, `JourneyAnalytics` with `__init__`, private/protected attributes, and `@property` validation. | `raastawise_core/models/` | Phase 4 | Unit tests verifying negative/invalid values raise validation errors via properties. |
| **Inheritance** | Base `TransportEntity` / `User` and `TransportRoute` base class extended by `AMTSRoute`, `BRTSRoute`, `MetroRoute`. | `raastawise_core/models/` | Phase 4 | Class hierarchy tests verifying shared and specialized behavior. |
| **Polymorphism & Method Overriding** | Subclasses overriding `calculate_fare()`, `estimate_segment_time()`, and `get_reliability_params()` uniformly via base interface. | `raastawise_core/models/` | Phase 4, 6 | Polymorphic route evaluation test across mixed AMTS/BRTS/Metro route collections. |
| **Exception Handling** | Custom `RaastaWiseError` hierarchy (`InvalidStopError`, `RouteNotFoundError`, `DataValidationError`, `AuthenticationError`, `DatabaseOperationError`). | `raastawise_core/exceptions/` | Phase 4 | Unit tests asserting specific domain exceptions and clean HTTP error mapping. |
| **NumPy** | 1D metric vectors, 2D route-metric matrices, 3D corridor×time×metric cubes, indexing/slicing, reshaping, concat/split, sorting, `np.where()`, stats, percentiles, weighted scoring, What-If kernels. | `raastawise_core/analytics/` | Phase 7, 9 | Hand-verified NumPy unit tests covering all required array dimensions and operations. |
| **Matplotlib** | 10 domain-specific analytical charts + What-If before/after comparison figures with titles, units, legends, and provenance watermarks. | `raastawise_core/analytics/` | Phase 8, 9 | Rendered PNG/SVG charts in Streamlit and export verification tests. |
| **Streamlit** | Interactive Analytics & What-If Simulation Workbench querying read-only non-PII DB views with filters, provenance toggles, and insufficient-data guards. | `streamlit_app/` | Phase 8, 9 | Live Streamlit dashboard demonstration with dynamic What-If sliders and charts. |

---

## 3. Data Structures (Custom Python Implementations — Not Java)

| Academic Topic | Planned Implementation | RaastaWise Module | Roadmap Phase | Expected Demonstration Evidence |
|---|---|---|---|---|
| **Stack** | Custom pointer/node `Stack` (`push`, `pop`, `peek`, `is_empty`, `size`). | `raastawise_core/ds/` | Phase 5 | Comparison/navigation history & What-If undo stack demo + unit tests. |
| **Queue** | Custom linked FIFO `Queue` (`enqueue`, `dequeue`, `front`, `search`). | `raastawise_core/ds/` | Phase 5 | Journey-request / analytics batch processing queue demo + unit tests. |
| **Circular Queue** | Custom fixed-capacity ring buffer `CircularQueue` with wrap-around `front`/`rear` indices. | `raastawise_core/ds/` | Phase 5 | Rolling recent-searches buffer demo + wrap-around/full/empty tests. |
| **Priority Queue** | Custom `PriorityQueue` backed by custom `Heap` (`insert`, `extract_best`, `peek`, `update_priority`). | `raastawise_core/ds/`, `routing/` | Phase 5, 6 | Ranking candidate multimodal routes by lowest duration, fare, or composite score. |
| **Singly Linked List** | Custom `SinglyLinkedList` (`StopNode(data, next)`) with head/tail/position insert, delete, search, traverse. | `raastawise_core/ds/` | Phase 5 | Unidirectional ordered route-stop chain demonstration + edge-case tests. |
| **Doubly Linked List** | Custom `DoublyLinkedList` (`BiStopNode(data, prev, next)`) with forward/backward traversal, insert, delete, search. | `raastawise_core/ds/`, `services/` | Phase 5 | Bidirectional Metro/BRTS corridor stop navigation demo + unit tests. |
| **Binary Search Tree** | Custom `BinarySearchTree` (`BSTNode`) with insert, 0/1/2-child delete, search, and range queries. | `raastawise_core/ds/` | Phase 5 | Ordered route-fare/code lookup demo + tree invariant tests. |
| **AVL Tree** | Self-balancing `AVLTree` with height, balance factor, and `LL`/`RR`/`LR`/`RL` rotations. | `raastawise_core/ds/`, `services/` | Phase 5 | Guaranteed $O(\log n)$ sorted stop-directory index + rotation & balance tests. |
| **Heap** | Custom array-based `MinHeap` and `MaxHeap` with manual parent/child indexing, `_sift_up`, `_sift_down`, `heapify`. | `raastawise_core/ds/` | Phase 5 | Top-$K$ fastest/cheapest route selection + heap-property tests. |
| **Hash Table** | Custom `HashTable` with hash function, fixed bucket array, separate chaining (custom nodes), collision handling, load-factor rehashing. | `raastawise_core/ds/`, `services/` | Phase 5, 6 | $O(1)$ average-time `stop_code` lookup + collision/resize tests + lookup benchmark. |
| **Tree Traversals** | Inorder, preorder, postorder, and level-order traversals implemented on custom BST/AVL nodes. | `raastawise_core/ds/` | Phase 5 | Traversal output assertions verifying sorted inorder sequence and level-order BFS. |
| **Searching & Sorting** | Linear vs binary/BST/hash search comparisons + custom `merge_sort`, `quick_sort`, `heap_sort`, `insertion_sort`. | `raastawise_core/ds/` | Phase 5 | Sorting/searching verification on candidate journeys and comparative benchmarks. |

---

## 4. DBMS (Relational Database Management System)

| Academic Topic | Planned Implementation | RaastaWise Module | Roadmap Phase | Expected Demonstration Evidence |
|---|---|---|---|---|
| **ER Diagrams** | Complete conceptual & logical ERD covering identity/session, network topology, journeys, surveys, scenarios, and audit logs. | `docs/database_design.md` | Phase 3, 14 | Rendered ER diagram showing entities, cardinalities, and keys. |
| **Relational Modelling** | Mapping ER entities and M:N relationships (`route_stops`, `stop_facilities`, `stop_connections`, `favourite_routes`) into relational tables. | `sql/01_schema.sql` | Phase 3 | Executable DDL scripts creating all tables cleanly. |
| **Keys & Constraints** | Primary keys, foreign keys (`ON DELETE`/`ON UPDATE`), `NOT NULL`, `UNIQUE`, `DEFAULT`, `CHECK` constraints (`role`, `data_source_type`, non-negative metrics). | `sql/01_schema.sql` | Phase 3 | Automated constraint tests proving invalid rows are rejected. |
| **SQL (CRUD)** | Parameterized `INSERT`, `SELECT`, `UPDATE`, `DELETE` operations across commuter and admin repositories. | `raastawise_core/db/`, `sql/` | Phase 3, 11, 12 | Integration tests verifying CRUD round-trips without SQL injection risks. |
| **Joins** | `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, and self-joins on `stop_connections` and `route_stops` for multimodal queries. | `sql/07_analytical_queries.sql`, `db/` | Phase 3 | Executed query outputs joining stops, routes, modes, and facilities. |
| **Subqueries** | Correlated and non-correlated subqueries (e.g., identifying routes faster/more reliable than mode averages). | `sql/07_analytical_queries.sql` | Phase 3 | Executed analytical SQL results with verified expected outputs. |
| **Aggregate Functions** | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` with `GROUP BY` and `HAVING` powering city mobility KPIs. | `sql/03_views.sql`, `07_analytical_queries.sql` | Phase 3, 8 | Verified dashboard summary outputs matching NumPy checks. |
| **Normalization (1NF–BCNF)** | Documented stepwise normalization eliminating multi-valued attributes (1NF), partial dependencies (2NF), transitive dependencies (3NF), and determinant anomalies (BCNF). | `docs/database_design.md` | Phase 3, 14 | Written functional dependency & decomposition proof in database documentation. |
| **Views** | `v_city_mobility_overview`, `v_route_performance_summary`, `v_peak_vs_nonpeak_trends`, `v_stop_connections_detail`, `v_monthly_commuting_stats` (read-only non-PII views for Streamlit). | `sql/03_views.sql` | Phase 3, 8 | View query tests and Streamlit read-only integration verification. |
| **Transactions & ACID** | Explicit `BEGIN`, `COMMIT`, `SAVEPOINT`, `ROLLBACK TO SAVEPOINT`, and `ROLLBACK` across multi-segment journey saves and CSV batch imports. | `sql/06_transactions_acid_demo.sql`, `db/` | Phase 3, 12 | Tests forcing mid-transaction failures and verifying full rollback atomicity. |
| **Stored Procedures** | Procedures (`sp_save_journey_transaction`, `sp_upsert_route_stop`, `sp_archive_scenario`) encapsulating multi-step DB workflows. | `sql/04_functions_procedures.sql` | Phase 3 | Procedure execution tests verifying expected state transitions. |
| **SQL Functions** | Deterministic functions (`fn_route_reliability_score`, `fn_transfer_walk_minutes`) reusable in queries and views. | `sql/04_functions_procedures.sql` | Phase 3 | Function call tests across normal and edge-case inputs. |
| **Cursors (Where Supported & Required)** | Explicit server-side cursor demonstration inside a batch analytical/maintenance stored procedure (in PostgreSQL PL/pgSQL or MySQL `DECLARE CURSOR` handler per `DEC-01`) for row-by-row route sequence/consistency verification where set-based SQL is supplemented. | `sql/04_functions_procedures.sql` | Phase 3 | Executed procedure test demonstrating cursor open/fetch/close lifecycle cleanly. |
| **Triggers & Audit Trails** | `AFTER INSERT / UPDATE / DELETE` triggers on `users`, `transport_stops`, `transport_routes`, and `transport_modes` writing immutable audit records to `admin_activity_logs`. | `sql/05_triggers_audit.sql` | Phase 3, 12 | Trigger tests confirming automatic audit capture on admin edits and Admin Activity viewer display. |
| **Query Optimization** | Composite B-tree indexes (`sql/02_indexes.sql`) verified with `EXPLAIN` / `EXPLAIN ANALYZE` before/after execution plans. | `sql/02_indexes.sql`, `docs/database_design.md` | Phase 3, 13 | Recorded query plans demonstrating index scans and improved execution cost. |
