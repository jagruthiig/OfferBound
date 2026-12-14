# OfferBound — AI Resume Analysis & Mock Interview Platform

[![CI](https://github.com/jagruthiig/OfferBound/actions/workflows/ci.yml/badge.svg)](https://github.com/jagruthiig/OfferBound/actions/workflows/ci.yml)
[![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-3178C6?logo=typescript&logoColor=white)](Frontend/)
[![Backend](https://img.shields.io/badge/Backend-Spring%20Boot-6DB33F?logo=springboot&logoColor=white)](backend/)
[![AI Service](https://img.shields.io/badge/AI-Python%20%2B%20FastAPI-009688?logo=fastapi&logoColor=white)](ai-service/)

**OfferBound helps job seekers prepare for a target role by analyzing their resume against a job description, identifying skill gaps, creating tailored resume content, and practicing with a personalized AI mock interviewer.**

The application combines a React frontend, a Spring Boot API, a MySQL database, and a Python AI service powered by Google Gemini.

## What you can do

- **Analyze a resume:** Upload a PDF and extract its text for analysis.
- **Compare against a job description:** Review an ATS-style compatibility score, matched skills, and missing skills.
- **Improve your resume:** Get strengths, weaknesses, and actionable suggestions.
- **Tailor and export:** Generate role-focused resume content and download a PDF.
- **Practice an interview:** Generate questions from the resume and target job description, receive spoken questions, answer using your microphone or typed text, get adaptive follow-up questions, and review interview feedback.

### How the voice interview works

The *Personalized AI Mock Interview* uses browser speech features: the browser's speech synthesis reads each question aloud, and supported browser speech recognition converts spoken answers into editable text. Typed answers remain available as a fallback. Interview follow-ups and feedback are generated through the AI service.

**Scope clarification:** this is a browser-assisted voice interview, not continuous real-time audio streaming or a WebRTC voice conversation. Speech-recognition availability and audio processing depend on the browser and its speech service. Microphone permission is required for spoken answers; use a supported browser and a secure context (HTTPS or localhost).

The optional camera is only a local browser preview. OfferBound does not record or upload webcam video.

## Technology stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS |
| Backend API | Java 17, Spring Boot, Spring Security, JWT, Spring Data JPA |
| Database | MySQL 8, Flyway migrations |
| AI service | Python 3.12, FastAPI, Google Gemini |
| PDF processing | Apache PDFBox |
| Quality and delivery | Frontend typecheck/build, Maven tests, pytest, GitHub Actions, Docker Compose, Caddy |

## Repository structure

- `Frontend/` — user interface and browser-based interview experience
- `backend/` — authenticated application API, persistence, resume workflows, and interview endpoints
- `ai-service/` — resume analysis, interview question/follow-up generation, and feedback
- `docs/` — deployment and project documentation
- `docker-compose.yml`, `Caddyfile` — single-host container deployment scaffold

## Before you deploy

This repository includes security hardening, automated tests, and a container deployment scaffold, but it is **not yet certified or approved as production-ready**. Review [PRODUCTION_READINESS.md](PRODUCTION_READINESS.md) and [SECURITY.md](SECURITY.md). Remaining work includes additional authorization integration coverage, private durable upload storage, migration rehearsal, shared rate limiting for multi-instance deployments, operational monitoring/backups, provider/privacy review, and end-to-end staging verification.

---

## Architecture

```text
React + TypeScript (Vite)
        |
        v
Spring Boot API ---- MySQL
        |
        v
FastAPI AI service ---- Gemini API
```

## Technology

- Frontend: React, TypeScript, Vite, Tailwind CSS
- Backend: Java 17, Spring Boot, Spring Security, JWT, Spring Data JPA
- Database: MySQL
- AI service: Python, FastAPI, Google Gemini
- PDF processing: Apache PDFBox

## Local development

### Prerequisites

- Node.js 22+
- Java 17+
- Python 3.12+
- MySQL 8+

### 1. Clone

```bash
git clone https://github.com/jagruthiig/OfferBound.git
cd OfferBound
```

### 2. Configure environment

Copy the example environment files and supply local values through your shell or a local, untracked environment manager:

- `Frontend/.env.example` → `Frontend/.env`
- `backend/.env.example` → your backend environment
- `ai-service/.env.example` → `ai-service/.env`

Never commit populated `.env` files. Use unique secrets in every deployed environment.

### 3. Start MySQL

Create a database named `offerbound` and configure `DATABASE_URL`, `DATABASE_USERNAME`, and `DATABASE_PASSWORD`.

### 4. Start the backend

```bash
cd backend
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd spring-boot:run`.

### 5. Start the AI service

```bash
cd ai-service
python -m venv .venv
# Activate .venv, then:
pip install -r requirements.txt
uvicorn app:app --host 127.0.0.1 --port 8000
```

Set `GEMINI_API_KEY` before starting the service.

### 6. Start the frontend

```bash
cd Frontend
npm ci
npm run dev
```

Set `VITE_API_URL` to the Spring Boot API base URL.

## Free showcase deployment

For a step-by-step guide to deploying the full application on an Oracle Cloud Always Free ARM VM with Docker Compose and a free DuckDNS HTTPS hostname, see [the free showcase deployment guide](docs/deployment/oracle-cloud-free-tier.md). It includes account setup, networking, SSH, private-repository access, environment secrets, deployment, feature verification, and cost/safety checks. This is a showcase setup, not production approval.

## Single-host container deployment

A Docker Compose deployment scaffold is included for a single Linux host:

1. Point the domain's DNS A/AAAA records at the host and allow inbound TCP ports 80 and 443 (plus UDP 443 for HTTP/3).
2. Install Docker Engine and the Docker Compose plugin.
3. Copy `.env.production.example` to `.env` and replace every placeholder with unique, high-entropy production values. Generate `JWT_SECRET` from at least 32 random bytes. Keep this file out of Git and restrict its permissions (for example, `chmod 600 .env`).
4. Review the database migration against a backup/copy of any existing database before first launch. Do not attach an existing production database without a rehearsed Flyway baseline.
5. Build and start the stack with `docker compose up -d --build`; Caddy obtains and renews HTTPS certificates automatically once DNS and ports are correct.
6. Check `docker compose ps` and `docker compose logs --tail=100 backend ai-service caddy`.

The database, AI service, backend, and frontend are not published directly to the host; only Caddy exposes HTTP(S). MySQL data and private resume uploads use named persistent volumes. This is a single-instance starter deployment, not a substitute for managed secrets, off-host encrypted backups and restore drills, shared rate limiting, monitoring, malware scanning, or a tested disaster-recovery plan. Do not use it as a production release until the remaining items in [PRODUCTION_READINESS.md](PRODUCTION_READINESS.md) are closed.

## Validation

```bash
# Frontend
cd Frontend
npm ci
npm run typecheck
npm run build

# Backend
cd ../backend
./mvnw test

# AI service syntax
cd ../ai-service
python -m compileall -q .
```

GitHub Actions runs these checks on pushes to `main` and on pull requests targeting `main`.

## Security and deployment

Read [SECURITY.md](SECURITY.md) and [PRODUCTION_READINESS.md](PRODUCTION_READINESS.md) before deploying. Production deployment is not approved until the remaining authorization, upload-storage, migration, rate-limit, and secret-history items are completed and verified.

## Project status

The application and its current feature set are maintained on the `main` branch. The repository includes automated frontend, backend, AI-service, and container-build checks. A successful CI run confirms those checks pass; it does not by itself establish production readiness. Review [PRODUCTION_READINESS.md](PRODUCTION_READINESS.md) for the remaining deployment and security work.
