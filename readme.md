# Full-Stack Portfolio Website

A production-ready full-stack portfolio built with **React (Vite)** on the frontend and **FastAPI** on the backend, backed by **PostgreSQL** and deployed across modern cloud platforms.

This project is developed in structured stages to reflect real-world software engineering, DevOps workflows, and cloud deployment practices.

## Architecture Overview

This repository follows a monorepo structure:

```text
portfolio/
├── frontend/   # React + Vite + Tailwind CSS (Vercel)
├── backend/    # FastAPI REST API (Render)
├── db/         # SQL schema and seed scripts
└── README.md
```

## Tech Stack

### Frontend
- **React**
- **Vite**
- **Tailwind CSS**
- **React Router**
- **JavaScript**

### Backend
- **FastAPI**
- **Python**
- **RESTful APIs**
- **psycopg2** (PostgreSQL integration)

### Database
- **PostgreSQL** (Railway)
- Custom schema (`portfolio_schema`)
- Seeded production data

### Deployment & DevOps
- **Vercel** (Frontend Hosting)
- **Render** (Backend + Database)
- **Environment Variables** (Vite + Render)
- **Docker** (local development)
- **Docker Compose** (local orchestration)

## Live Architecture

**User** → **Vercel (Frontend)**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓ *API Calls*  
**Render (FastAPI Backend)**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;↓  
**Railway PostgreSQL (Database)**

## Features
- Dynamic experience and project rendering from database
- REST API-driven frontend
- Contact form with backend persistence
- Health check endpoint for service monitoring
- Cold-start mitigation via frontend ping
- Environment-based configuration (dev vs production)

## Project Stages

### Stage 1: Local Full-Stack Setup (Completed)
- Frontend + backend integration
- REST APIs functional
- Dynamic UI rendering from backend
- Clean project structure

### Stage 2: Containerization (Completed)
- Dockerized backend
- Docker Compose for local PostgreSQL + backend
- Environment variable-based configuration

### Stage 3: Cloud Deployment (Completed)
- Frontend deployed on Vercel
- Backend deployed on Render (Docker)
- PostgreSQL hosted on Render
- Production environment variables configured
- CORS and networking configured

### Stage 4: CI/CD & Production Hardening (In Progress)
- Automated builds and deployments
- Database migration strategy (planned)
- Monitoring and logging improvements
- Performance optimization

## Running the Project Locally

### Frontend
```bash
cd frontend
npm install
npm run dev
```

### Backend
```bash
cd backend
uvicorn main:app --reload
```

### With Docker (Recommended)
```bash
docker-compose up --build
```

## Deployment
- **Frontend**: Vercel
- **Backend**: Render (Docker-based deployment)
- **Database**: Railway PostgreSQL

> [!NOTE]
> Environment variables are used for secure configuration across environments.

## Why This Project Exists

This is not just a portfolio website. It is designed to:
- Reflect real-world backend + cloud architecture
- Demonstrate deployment across multiple platforms
- Practice debugging production issues (CORS, environment variables, database schema mismatches)
- Build hands-on experience with DevOps workflows
- Evolve incrementally like a production system

## Author

**Ishaan**  
*B.Tech in Computer Science*  
Focused on CloudOps, DevOps, SRE, and ML-adjacent roles

## Status

Actively evolving with ongoing improvements in:
- CI/CD pipelines
- Infrastructure design
- Observability and monitoring
