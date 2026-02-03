# 📓 Sprint Planning Log

Conventions: [UTC ISO date] (optional sprint-day) — entry

- 2025-09-06 (sprint000-d01) — Created `sprints/` structure, README, roadmap, backlog ✅
- 2025-09-06 (sprint000-d01) — Added `_sprint_template.md` and Sprint 000/001 plans ✅
- 2025-09-06 (sprint000-d01) — Noted API key pending; CSV-first strategy adopted 🚧
- 2025-09-06 (sprint000-d01) — Project skeleton created (requirements, folders, config) ✅
- 2025-09-06 (sprint000-d01) — FastAPI health endpoint scaffolded ✅
- 2025-09-06 (sprint000-d01) — SQLAlchemy models added; Alembic init, revision (autogenerate), and upgrade ✅
- 2025-09-06 (sprint000-d01) — TXT importer built; auto-labeled Lotto vs Lotto Plus by date; 9271 rows loaded ✅
- 2025-09-06 (sprint000-d01) — Added indexes on `draws(draw_date)` and `draws(game_type)` ✅
- 2025-09-06 (sprint000-d01) — Frequency analysis service implemented and exposed at `/api/v1/analysis/frequency` ✅

- 2025-09-08 (sprint000-d02) — Rebranded to "Lottery Lab" and generalized PRD for multi-lottery scope ✅
- 2025-09-08 (sprint000-d02) — Added unit tests (parser, validator, frequency); 7 tests passing ✅
- 2025-09-08 (sprint000-d02) — Implemented minimal logging baseline (UTC, rotating files) and instrumented importer/updater ✅
- 2025-09-08 (sprint000-d02) — Sprint 000 closed ✅

- 2025-09-08 — Decision: keep Python-first UI, plan FastAPI + Jinja2 + HTMX scaffold in Sprint 001 🧭
- 2025-09-08 — Implemented UI scaffold served at `/` with HTMX partial for frequency; added favicon ✅
- 2025-09-08 — Added Plotly.js bar chart to frequency page with HTMX-driven updates ✅
- 2025-09-08 — Added GET `/api/v1/draws` endpoint with filters and Pydantic response ✅
- 2025-09-08 — Enabled CORS for local development ✅
- 2025-09-08 — Applied Jinja UI styling (header/logo, cards, controls, grid) ✅
- 2025-09-08 — Added Recent Draws table (latest 20) ✅
- 2025-09-08 — Frequency now includes expected vs actual; expected line overlay in chart ✅
- 2025-09-08 — Tests updated for expected/delta; 8 tests passing ✅
- 2025-09-08 — Repository layer added for draws; API refactored; 10 tests passing ✅
- 2025-09-08 — Ingestion service (batch/import + incremental) added; 11 tests passing ✅
 
 - 2025-09-21 (sprint001-d??) — UI restyled to Google ML Crash Course-inspired layout (header with tabs, left sidebar, right info panel) ✅
 - 2025-09-21 (sprint001-d??) — Partials aligned: removed inline styles; added `.meta` and `.chart` helpers ✅
 - 2025-09-21 (sprint001-d??) — Light/dark token set added (`html[data-theme="dark"]`) 🌗✅
 - 2025-09-21 (sprint001-d??) — Generator diversified to avoid repeats; feedback weighting increased ✅
 - 2025-09-21 (sprint001-d??) — Auto-update fetched 10 new rows; UI verified locally at :8001 ✅

- 2025-09-21 (sprint001-d??) — Renamed top-level repo directory from `LottoLAB` to `LotteryLAB` ✅
- 2025-09-22 — Removed Streamlit dependency; focusing exclusively on Jinja2+HTMX interface ✅
- 2025-09-22 — Fixed duplicate content in all .mdc rule files; updated outdated references; added project-lottery-lab.mdc ✅
- 2025-09-22 — Updated BACKLOG.md with current completion status and Sprint 002 priorities ✅
- 2025-09-22 — Updated ROADMAP.md milestone statuses to reflect actual progress ✅
- 2025-09-22 — Completed Sprint 001: added packaging (pyproject.toml, Makefile), comprehensive tests for API, repositories, and services ✅
- 2025-09-22 — Sprint 001 MVP fully completed! 🎉 Ready for Sprint 002 (randomness tests)
- 2025-09-22 — Sprint 002 started: Implemented chi-square goodness-of-fit test for lottery randomness analysis ✅
- 2025-09-22 — Added `/api/v1/analysis/randomness` endpoint with comprehensive statistical results ✅
- 2025-09-22 — Created test suite for randomness analysis functions (chi-square, entropy, coverage) ✅
- 2025-09-22 — Integrated randomness analysis into UI: created HTMX partial, added to sidebar navigation, comprehensive statistical display ✅
- 2025-09-22 — Implemented Kolmogorov-Smirnov test for distribution comparison with UI integration ✅
- 2025-09-22 — Implemented runs test for sequence randomness with multiple test types (median, even/odd, high/low) and UI integration ✅
- 2025-09-22 — Implemented autocorrelation analysis for temporal dependencies with lag-based significance testing and UI integration ✅
- 2025-09-22 — Implemented comprehensive pattern detection algorithms (consecutive numbers, arithmetic sequences, digit patterns, sum analysis) ✅
- 2025-09-22 — Added `/api/v1/analysis/patterns` endpoint with full pattern analysis suite ✅
- 2025-09-22 — Created pattern analysis UI with detailed sequence displays and pattern indicators ✅
- 2025-09-22 — Implemented correlation heatmap visualization for number relationships ✅
- 2025-09-22 — Added `/api/v1/analysis/correlation` API endpoint and `/partials/correlation` HTMX partial ✅
- 2025-09-22 — Created interactive correlation heatmap UI with statistical insights and top correlated pairs ✅
- 2025-09-22 — Updated sprint documentation to mark correlation heatmap as completed ✅

- 2025-12-04 — Fixed repository tests: changed dict access instead of ORM object attributes ✅
- 2025-12-04 — Fixed chi-square test logic: corrected expected_frequency formula (total/categories instead of total*6/49) ✅
- 2025-12-04 — Fixed ingestion tests: made tests idempotent and not dependent on database state ✅
- 2025-12-04 — Fixed frequency partial test: corrected HTML content assertion ✅
- 2025-12-04 — All 78 tests passing, coverage at 79% (close to target 80%) ✅
- 2025-12-04 — Added `make update` command to Makefile for manual MBNet update ✅
- 2025-12-04 — Implemented automatic update on server startup using FastAPI lifespan handler ✅
- 2025-12-04 — Added internationalization (i18n) support with Polish and English languages ✅
- 2025-12-04 — Created i18n utility module with translations dictionary ✅
- 2025-12-04 — Added language switcher to header (PL/EN toggle) ✅
- 2025-12-04 — Updated templates (index, frequency, recent_draws) to use translated texts ✅
- 2025-12-04 — Added Makefile commands for i18n: extract, init, update, compile ✅
- 2025-12-04 — Fixed game_type conflict in template context for randomness/patterns/correlation endpoints ✅
- 2025-12-04 — Created comprehensive README.md for GitHub publication ✅
- 2025-12-04 — Added MIT LICENSE file ✅
- 2025-12-04 — Created .gitignore with Python/IDE/data exclusions ✅

- 2025-12-07 — Implemented time series trend analysis with period controls (week/month/quarter) ✅
- 2025-12-07 — Added streak analysis (hot/cold streaks, longest appearance/absence) ✅
- 2025-12-07 — Created interactive Plotly charts for number frequency trends over time ✅
- 2025-12-07 — Added `/api/v1/analysis/trends` and `/partials/trends` endpoints ✅
- 2025-12-07 — Implemented PDF export with ReportLab (tables, styling, branding) ✅
- 2025-12-07 — Implemented Excel export with OpenPyXL (multi-sheet workbooks) ✅
- 2025-12-07 — Added `/api/v1/export/report` endpoint with format parameter ✅
- 2025-12-07 — Added export buttons (PDF/Excel) to UI sidebar ✅
- 2025-12-07 — Full i18n support for all new features (PL/EN) ✅
- 2025-12-07 — Sprint 002 completed! 🎉 All planned deliverables done

- 2025-12-10 — Fixed patterns_partial: added result.pop("window_days") to prevent template context conflict ✅
- 2025-12-10 — Fixed correlation_partial: added result.pop("window_days") ✅
- 2025-12-10 — Fixed trends_partial: added result.pop("period", "num_periods") ✅
- 2025-12-10 — Fixed sidebar active state: JavaScript now toggles .active class on click ✅
- 2025-12-10 — Removed duplicate "Testy hipotez" from sidebar (already in "Testy losowości") ✅
- 2025-12-10 — Updated topics array in app.js to match sidebar items (6 topics) ✅
- 2025-12-10 — Created ONBOARDING.md — comprehensive LLM onboarding guide ✅
- 2025-12-10 — Updated ROADMAP.md, BACKLOG.md with current status ✅
- 2025-12-10 — All UI components working: frequency, randomness, generator, patterns, correlation, trends ✅

- 2025-12-11 — **Sprint 002.5 started: UI Redesign** 🎨
- 2025-12-11 — Identified UX issues: no landing page, information overload, test data visible (999997/999998)
- 2025-12-11 — Created design mockup: `homepage-v2.html` — landing page "Gdzie szczęście spotyka naukę" ✅
- 2025-12-11 — Created design mockup: `methodology-overview-v2.html` — overview of all statistical methods ✅
- 2025-12-11 — Created design mockup: `methodology-v2.html` — detailed chi-square page with 3-column layout ✅
- 2025-12-11 — Created design mockup: `homepage-v3-themes.html` — added Dark/Light theme toggle ✅
- 2025-12-11 — Created UI Redesign Specification: `.ai/ui-redesign-spec.md` ✅
- 2025-12-11 — Added Epic E8: UI/UX Redesign & Multi-lottery ✅
- 2025-12-11 — Updated ROADMAP.md v2 with Sprint 002.5 ✅
- 2025-12-11 — Updated BACKLOG.md with UI redesign tasks (#26-35) ✅
- 2025-12-11 — Created Sprint 002.5 plan: `sprint002.5/plan.md` ✅
- 2025-12-11 — Moved old designs to `.design/old/` folder for reference ✅

- 2025-12-12 → 2025-12-20 — **Sprint 002.5 Implementation** (undocumented until audit)
- ✅ Created `static/css/design-system.css` — 430+ lines of design tokens (colors, typography, spacing, shadows)
- ✅ Created `static/css/components.css` — 842+ lines of reusable components (buttons, cards, forms, nav, lottery balls)
- ✅ Created `static/css/home.css` — Homepage-specific styles
- ✅ Created `static/css/methodology.css` — Methodology overview styles
- ✅ Created `static/css/methodology-detail.css` — Methodology detail page styles
- ✅ Created `static/js/theme-toggle.js` — 127 lines (dark/light toggle, localStorage, system preference)
- ✅ Created `templates/home.html` — 283 lines (hero, features grid, how-it-works, footer)
- ✅ Created `templates/methodology.html` — 365 lines (overview, hypothesis box, 6 method cards, workflow, lottery grid)
- ✅ Created `templates/methodology/chi-square.html` — 469 lines (3-column layout, interactive demo, code examples)
- ✅ Created `templates/methodology/kolmogorov-smirnov.html` — Full detail page
- ✅ Created `templates/methodology/runs-test.html` — Full detail page
- ✅ Created `templates/methodology/autocorrelation.html` — Full detail page
- ✅ Created `templates/methodology/entropy.html` — Full detail page
- ✅ Added routes: `/` (homepage), `/app` (analyzer), `/methodology`, `/methodology/{method}`
- ✅ Expanded `i18n.py` with translations for all new pages
- ❌ `templates/methodology/monte-carlo.html` — NOT CREATED (oversight)

- 2025-01-06 — **Documentation Audit** 📝
- ✅ Discovered Sprint 002.5 is ~90% complete but documentation was outdated
- ✅ Updated `sprint002.5/plan.md` — marked completed tasks, identified remaining work
- ✅ Updated `BACKLOG.md` — reflected actual completion status
- ✅ Updated `ROADMAP.md` — updated milestone progress
- ✅ Updated `log.md` — added missing implementation entries
- 📋 Identified remaining work: monte-carlo.html, test data cleanup, URL-based i18n

- 2025-01-07 — **Monte Carlo Page Implementation** 🎰
- ✅ Created `templates/methodology/monte-carlo.html` (500+ lines)
  - 3-column layout with sidebar, main content, TOC
  - Interactive Monte Carlo simulation demo
  - Step-by-step methodology explanation
  - Python code example with syntax highlighting
- ✅ Added 50+ translations for Monte Carlo page (EN + PL)
- ✅ Sprint 002.5 Methodology pages: 6/6 complete!
- 📋 Remaining: test data cleanup, URL-based i18n (optional)

- 2025-01-09 — **Test Data Cleanup & Merge Fixes** 🧹
- ✅ Resolved merge conflicts in `index.html` (duplicate CSS, old header, duplicate footers)
- ✅ Verified database is clean — no test records (999997/999998) found
- ✅ Script `cleanup_test_data.py` confirms: "No test records found. Database is clean."
- ✅ Max draw_number = 9377 (real historical data only)
- ✅ Sprint 002.5 now ~98% complete — only optional P2 tasks remaining

- 2025-02-03 — **Navigation UX Improvements** 🧭
- ✅ Unified navigation across ALL pages — consistent 3-link nav: Home | Metodologia | Analizator
- ✅ Removed "Docs" link from navigation (methodology IS the documentation)
- ✅ Removed anchor links (#features, #how-it-works) from global nav on homepage
- ✅ Added main navigation to all 6 methodology detail pages (replaced breadcrumb-only nav)
- ✅ Added prominent "Zacznij od podstaw" CTA button on methodology page hero section
- ✅ Added "Zacznij od podstaw" button to homepage hero section (3 CTAs now)
- ✅ Updated all footers for consistency
- Files modified: `home.html`, `methodology.html`, `methodology/*.html` (6 files)
- 🎯 Sprint 002.5 UX polish complete — only optional P2 tasks remaining (URL i18n, multi-lottery)