# WMS Scaffold — NestJS + Postgres + Redis + Next.js PWA

This repository contains a starter scaffold for a Warehouse Management System (WMS) using the stack you requested:

- Backend: NestJS (TypeScript) + TypeORM + PostgreSQL + Redis (for jobs/locks)
- Frontend: Next.js (TypeScript) configured as a PWA skeleton
- Docker Compose for local Postgres + Redis

What you get
- Minimal, working NestJS app with JWT auth skeleton, Product and Inventory modules, TypeORM entities and a small seed script to create sample data.
- Next.js PWA skeleton with a basic admin page and a Receiving page (camera scanning can be added later).
- docker-compose.yml to run Postgres and Redis locally for development.

Quick start (development)
1. Copy or clone this scaffold to your machine.
2. Create a `.env` file under `backend/` from `backend/.env.example` and adjust values if needed.
3. Run services:
   - Start Postgres and Redis:
     docker-compose up -d
   - Start backend:
     cd backend
     npm install
     npm run start:dev
   - Start frontend:
     cd frontend
     npm install
     npm run dev

Seed data
- After backend starts, run:
  npm run seed
  (from the backend directory). This creates an admin user and sample warehouse/product records.

Notes & next steps
- This is a scaffold and intentionally minimal. It uses TypeORM with synchronize=true for rapid dev. For production change to migrations and disable synchronize.
- Authentication uses JWT and a simple user entity; replace with your SSO/OAuth provider if required.
- Add BullMQ and workers (Redis) for background jobs (task generation, integrations) — hooks are included in the scaffold to add them.
- Add more domain entities and flows: receiving/PO, picklist generation (batch/wave/zone strategies), packing, shipping, RMA, cycle counting, reports, audit logs.

If you want, I can:
- Expand the receiving / putaway end-to-end flow with endpoints and a Next.js PWA UI.
- Add BullMQ worker integration and example job for picklist generation.
- Add OpenAPI (Swagger) docs for the backend.
- Add CI/CD configuration and Dockerfiles for production images.

Which of these would you like next?