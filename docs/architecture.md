# India Equity Research Desk — Architecture

## Product scope
A research-first platform for NSE/BSE-listed Indian equities. It is separate from any personal monthly investment-budget or whole-share purchase workflow.

## Planned stack
- Frontend: React + Vite + TypeScript
- Backend: Java 17+ / Spring Boot REST API, Gradle
- Persistence: PostgreSQL with Spring Data JPA and Flyway migrations
- AI research: provider-agnostic service with structured outputs, source references, and human-reviewable research runs
- Deployment: Vercel for the frontend; container hosting for Spring Boot; managed PostgreSQL

## Initial modules
1. Market overview and Indian index/sector pulse
2. Company universe and screener
3. Individual stock research pages
4. Watchlists and portfolio research (no purchase-budget calculator)
5. Weekly and monthly research reports
6. Source/evidence register and data-quality status
7. Admin/configuration for data providers and AI model settings

## Architecture principles
- Store source URL, publisher, publication date, retrieval time, and relevant excerpt for every material research claim.
- Distinguish observed facts, calculations, AI interpretation, assumptions, and unknowns.
- Never fabricate unavailable prices, financials, classifications, or citations.
- Use official NSE, BSE, SEBI, AMFI, RBI, company filings, and investor-relations sources first.
- Keep provider API keys on the server; never expose them in the browser.
- AI output is research assistance, not a trade execution instruction.

## Deployment topology
React static frontend -> Spring Boot API -> PostgreSQL. Spring Boot calls approved market-data and AI providers through server-side adapters. Scheduled jobs refresh data and generate draft research; published reports retain their source snapshot and timestamps.

## Delivery sequence
- Phase 1: repository foundation, local development, health endpoint, initial dashboard shell, PostgreSQL configuration, CI checks.
- Phase 2: company universe, market-data ingestion, source registry, and stock detail APIs.
- Phase 3: screening, financial metrics, valuation and risk analysis.
- Phase 4: AI-assisted research reports with evidence and review workflow.
- Phase 5: authentication, watchlists, deployment hardening, monitoring, and scheduled reports.
