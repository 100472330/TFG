# Cognitive Accessibility Sandbox — Architecture

## Overview

This platform is a research prototype designed to run controlled usability experiments
evaluating UI cognitive accessibility. It supports three evaluation scenario types and
records interaction metrics for later analysis.

---

## Scenario Types

| Type | Description |
|---|---|
| `component-comparison` | Two UI components shown side-by-side; user picks the easier one |
| `text-comparison` | Two text variants shown; user picks the clearer one |
| `single-component` | One component shown; user answers structured usability questions |

---

## Module Map

```
cognitive-accessibility-sandbox/
├── backend/                    ← Node.js + Express REST API
│   └── src/
│       ├── config/             ← Database initialisation
│       ├── types/              ← Shared TypeScript interfaces (server-side)
│       ├── services/           ← Business logic (Experiment Manager, Result Storage)
│       ├── controllers/        ← HTTP request handlers
│       ├── routes/             ← Express route definitions
│       └── index.ts            ← Server entry point
│
└── frontend/                   ← React + TypeScript (Vite)
    └── src/
        ├── types/              ← Shared TypeScript interfaces (client-side)
        ├── services/           ← HTTP API client
        ├── hooks/              ← Interaction Tracker hook
        ├── components/
        │   ├── sandbox/        ← Component Sandbox Renderer (iframe-based isolation)
        │   └── scenarios/      ← Scenario Engine: one component per scenario type
        └── pages/              ← Home page + Experiment Runner page
```

---

## Data Flow

1. **Researcher** creates an experiment via POST /api/experiments (JSON payload with scenarios).
2. **Participant** opens the Experiment Runner page — frontend fetches the experiment.
3. The **Scenario Engine** presents each scenario in order.
4. The **Interaction Tracker** hook records timestamps and events locally.
5. On completion, the frontend POSTs a result payload to POST /api/results.
6. The **Result Service** persists the result to SQLite; a researcher can later GET /api/results.

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| GET | /api/experiments | List all experiments |
| POST | /api/experiments | Create a new experiment |
| GET | /api/experiments/:id | Get a single experiment |
| GET | /api/results | List all results |
| GET | /api/results/:experimentId | Results for one experiment |
| POST | /api/results | Submit a new result |

---

## Database Schema (SQLite)

```sql
-- Experiments are stored with their full scenario tree serialised as JSON
CREATE TABLE experiments (
  id          TEXT PRIMARY KEY,
  title       TEXT NOT NULL,
  description TEXT,
  scenarios   TEXT NOT NULL,   -- JSON array of Scenario objects
  status      TEXT NOT NULL,   -- draft | active | closed
  created_at  TEXT NOT NULL
);

-- Results store per-scenario metric data as JSON
CREATE TABLE results (
  id               TEXT PRIMARY KEY,
  experiment_id    TEXT NOT NULL,
  participant_id   TEXT,
  scenario_results TEXT NOT NULL,  -- JSON array of ScenarioResult objects
  submitted_at     TEXT NOT NULL,
  FOREIGN KEY (experiment_id) REFERENCES experiments(id)
);
```

---

## Key Design Decisions

- **SQLite** is used initially for zero-configuration setup during development.
  Switching to PostgreSQL only requires changing `config/database.ts`.
- **iframe sandbox** isolates rendered components to prevent interference with the host app.
- **JSON columns** for `scenarios` and `scenario_results` keep the schema flexible as
  scenario types evolve — appropriate for a research prototype.
- The frontend **Interaction Tracker** is a React hook so it can be dropped into any
  scenario component without coupling to specific scenario logic.
