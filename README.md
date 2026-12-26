# India Equity Research Desk

A research-first platform for NSE/BSE-listed Indian equities. This repository is being built in phases.

## Stack
- Frontend: React, TypeScript, Vite
- Backend: Java 17+, Spring Boot, Gradle
- Database: PostgreSQL
- Local infrastructure: Docker Compose

## Phase 1 foundation
The dashboard is an initial UI shell with a searchable sample of the research universe. It deliberately does not display live prices or recommendations until verified market-data providers and source tracking are implemented.

## Run locally
Requirements: Node.js 20+, Java 17+, Gradle 8+, Docker Desktop.

Start PostgreSQL:
```bash
docker compose up -d postgres
```

Start the backend:
```bash
cd backend
gradle bootRun
```
Health endpoint: http://localhost:8080/api/health

Start the frontend in another terminal:
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:5173. The frontend checks the backend health endpoint. Set `VITE_API_BASE_URL` if the API is hosted elsewhere.

The local database password is for development only. Use environment variables and managed secrets outside local development.
