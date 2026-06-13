# FraudShield AI Project Log

## Project Vision

FraudShield AI is being built as a production-ready foundation for an Android malware and fraud investigation platform. The long-term product is a mini AI-powered VirusTotal + MobSF + ChatGPT experience for APK analysis.

The final workflow is planned as:

```text
Upload APK
  -> Classify APK type
  -> Reverse engineer APK
  -> Static analysis
  -> Dynamic analysis
  -> Threat intelligence lookup
  -> AI reasoning
  -> Risk score
  -> Dashboard + report
```

## Current Build Scope

This phase builds the **frontend and backend foundation only**.

The following advanced modules are intentionally left as future plug-ins:

- Multi-AI agent system
- APK reverse-engineering engine
- Dynamic emulator/Frida analysis
- Threat intelligence integrations
- RAG knowledge base

The current system provides realistic data models, API routes, frontend screens, and service boundaries so those modules can be added later without changing the product structure.

## Repository Structure

```text
FraudShield AI/
  backend/              FastAPI backend
  frontend/             Next.js frontend
  docker-compose.yml    Local Postgres service for development
  PROJECT_LOG.md        Living project documentation
  README.md             Setup and usage guide
```

## Backend

The backend is built with:

- FastAPI
- SQLAlchemy
- Pydantic settings and schemas
- SQLite by default, with optional Postgres via Docker Compose
- Modular routers and service layers

Current backend responsibilities:

- Receive APK uploads
- Persist upload files and analysis metadata
- Classify APKs as `native`, `hybrid`, `loader`, or `unknown`
- Return investigation and analysis metadata
- Return explainable risk score data
- Generate structured report payloads
- Support report download exports in PDF, HTML, and JSON
- Provide placeholder AI chat answers
- Allow local browser requests from both `http://localhost:3000` and `http://127.0.0.1:3000`

Current API routes:

```text
GET  /health
POST /api/v1/upload
GET  /api/v1/analysis
GET  /api/v1/analysis/{analysis_id}
DELETE /api/v1/analysis/{analysis_id}
GET  /api/v1/risk/{analysis_id}
GET  /api/v1/report/{analysis_id}
GET  /api/v1/report/{analysis_id}/download?format=pdf|html|json
POST /api/v1/chat
```

### Backend Service Boundaries

These service files are the future integration points:

- `backend/app/services/storage.py`
  - Handles uploaded APK persistence.
- `backend/app/services/classifier.py`
  - Classifies APK type.
  - Later this should inspect manifest, dex files, WebView usage, dynamic loaders, and payload indicators.
- `backend/app/services/analyzer.py`
  - Creates placeholder analysis findings.
  - Later this will call the APK reverse-engineering and static-analysis engine.
- `backend/app/services/risk.py`
  - Calculates explainable risk score.
  - Later this can combine static, dynamic, fraud, and intelligence scores.
- `backend/app/services/chat.py`
  - Returns investigation answers.
  - Later this will call the Multi-AI agent layer.
- `backend/app/services/report.py`
  - Generates structured report data and download rendering.
  - Later this can support richer report generation.

## Frontend

The frontend is built with:

- Next.js App Router
- React
- TypeScript
- Tailwind CSS
- Recharts
- `@xyflow/react` graph visualization
- Lucide icons

Current pages:

```text
/                    Dashboard
/upload              APK upload and analysis launcher
/investigations      Investigation list
/investigations/[id] Investigation detail
/chat                AI investigation chat
/graph               Threat graph
/reports             Report center
```

Current frontend capabilities:

- Dashboard metrics
- Risk trend visualization
- Cyber operations style dashboard with threat mix, priority queue, and pipeline status panels
- Dashboard APK risk chart now uses uploaded records only; no fake time-series trend data
- Dashboard layout constrained to prevent panels/tables from overflowing into the sidebar
- APK upload flow
- Investigation detail view
- Investigation history deletion from list and detail pages
- Permissions, APIs, domains, IPs, and evidence display
- AI chat interface placeholder
- Threat graph visualization
- Per-APK threat graph maps each uploaded APK to risk score and observed indicator categories
- Investigation detail pages include per-APK vulnerability distribution charts, risk-surface radar charts, and interactive indicator graphs
- Investigation and global threat graph nodes are draggable with pan/zoom controls and improved node wrapping/spacing
- Report downloads as PDF, HTML, and JSON
- Reports page now presents final-report styling with risk score, APK snapshot, indicator graph, findings, and recommendations
- Downloaded HTML/PDF reports include risk score, APK type, indicator counts, executive summary, findings, and recommendations
- Reports page findings and recommendations are interactive expandable sections
- Downloaded HTML reports include expandable findings/actions and visual indicator bars
- PDF exports now use a formatted ReportLab report with risk cards, indicator tables, paginated findings, and recommendations

## UI Direction

The frontend has been upgraded from a basic scaffold into a darker, analyst-focused cyber operations interface. The design direction is intended to feel suitable for private-sector and government-facing demos:

- Dark command-center shell
- High-contrast dashboard panels
- Responsive analyst workflows
- Threat mix and risk trend visualizations
- Priority queue for high-risk APKs
- Pipeline readiness status for current and future engines
- Consistent styling across upload, investigations, graph, chat, and reports

## APK Classification Plan

The project includes APK type classification as a headline feature:

```text
APK uploaded
  -> Native APK?
  -> Hybrid APK?
  -> Loader APK?
```

Routing plan:

```text
Native APK -> Reverse engineering pipeline
Hybrid APK -> WebView analysis pipeline
Loader APK -> Dynamic analysis pipeline
```

This is valuable because real Android malware often uses WebView wrappers, remote JavaScript, dynamic code loading, and staged payloads instead of behaving like a simple native APK.

## Risk Scoring Plan

Current MVP scoring is placeholder and explainable.

Future production scoring should combine:

```text
30% Static analysis
30% Dynamic analysis
25% Fraud indicators
15% Threat intelligence
```

Risk levels:

```text
0-39   Low
40-69  Medium
70-84  High
85-100 Critical
```

## Future Work

Next engineering phases:

1. Add real APK parsing with Androguard/APKTool/JADX.
2. Extract manifest permissions, activities, services, receivers, APIs, URLs, domains, IPs, and certificates.
3. Add static suspicious API rules.
4. Add YARA rule support.
5. Add dynamic emulator analysis.
6. Add threat intelligence providers.
7. Add Multi-AI agent orchestration.
8. Add report rendering as PDF/HTML/JSON.
9. Add authentication, roles, audit logs, and organization isolation.
10. Add production deployment configuration.

## Current Status

Frontend and backend foundation scaffolded.

The app is ready for dependency installation, local run, and future cybersecurity engine integration.

## Temporary Report-Backed Intelligence

The backend now includes a temporary structured intelligence profile for the FreeTraderApp fraud report. This is used to enrich current analysis output until the APK reverse-engineering engine and Multi-AI agent layer are implemented.

Current FreeTraderApp enrichment includes:

- Critical risk scoring
- Hybrid/WebView fraud classification
- Domain and hosting indicators
- API endpoint indicators
- Extracted URL evidence for Capacitor/Vue hybrid runtime, UPI routes, payment-order routes, and Telegram assets
- expay.me callback proof and Chinese payment-gateway response evidence
- Telegram/social grooming indicators
- UPI/wallet binding risk
- Prepaid-task fraud mechanics
- Mule-account recycling and money-flow narrative
- Actionable recommendations
- Chat answers grounded in the report-backed evidence profile

Additional evidence sources integrated:

- `all_urls.json`
- `extracted_urls.txt`
- `expay_me_callback_chinese_message.json.txt`
- `notify_url_proof.txt.txt`
- `FreeTraderApp Scam Full Report.docx`

This is implemented in `backend/app/services/intelligence_profiles.py` and connected through analyzer, report, and chat services.
