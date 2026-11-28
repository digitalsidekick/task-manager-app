# Task Manager App

An offline-first personal task manager web application designed for fast task capture, organization, scheduling, and synchronization.

## Architecture

- [Product Requirements Document](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/TASKMANGER/pages/66140)
- [Architecture Plan](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/TASKMANGER/pages/491521)
- [Architecture source of truth](docs/ARCHITECTURE.md)

## Current foundation

This repository contains the initial FastAPI service skeleton and the agreed backend dependency baseline. The planned product includes a React/TypeScript PWA, IndexedDB offline storage, PostgreSQL persistence, and cursor-based synchronization.

## Local development

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

The API is available at `http://localhost:8000`; OpenAPI documentation is at `/docs`.
