```
# Architecture – Bifurcated Learning Engine

## High‑Level Diagram
```

┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│     Drupal      │────▶│   Event Bus     │────▶│   LRS (Mongo)   │
│  (Orchestrator) │     │  (RabbitMQ/     │     │  xAPI Storage   │
│                 │◀────│   Webhooks)     │◀────│                 │
└────────┬────────┘     └─────────────────┘     └────────┬────────┘
│                                               │
▼                                               ▼
┌─────────────────┐                             ┌─────────────────┐
│  Actools Stack  │                             │   AI Services   │
│ (Tools, Views,  │                             │ (Inference,     │
│  Planner)       │                             │  Interventions) │
└─────────────────┘                             └─────────────────┘

text

Copy

Download

```
## Components

### 1. Drupal Core (SQL)
- Content types: `course`, `module`, `lesson`, `quiz`, `assignment`
- User roles: learner, instructor, admin
- Enrolment, cohort management, gradebook
- REST API + LTI 1.3 provider
- Event emitter (every meaningful action sends a message)

### 2. LRS (MongoDB + xAPI)
- Stores **only pseudonymous UUIDs** – no PII
- Each statement: `actor (UUID)`, `verb`, `object`, `timestamp`, `context`
- Examples: `"User 550e... paused video at 2:34"`, `"User answered quiz Q3 incorrectly"`
- Retention policy: 12 months raw, then aggregated to mastery scores

### 3. AI & Actools Layer
- **actools_brain**: inference (mastery, struggle detection)
- **actools_views**: instructor dashboards, risk views
- **actools_planner**: learning path recommendations, intervention sequencing
- **Knowledge Graph** (Neo4j or relational): concepts, prerequisites, evidence rules

### 4. Event Bus (optional for scale)
- RabbitMQ or Redis Streams to decouple Drupal from LRS ingestion
- Prevents performance bottlenecks during peak usage

## Data Flow

1. Learner interacts with content (video, quiz, assignment).
2. Frontend sends xAPI statement directly to LRS (async).
3. LRS stores statement.
4. Event bus notifies Drupal (if needed – e.g., course completion).
5. Drupal updates progression state.
6. AI layer periodically pulls from LRS to infer mastery and trigger interventions.

## Headless‑Capable

All functionality exposed via REST/JSON:API. Frontend can be React, Next.js, or native mobile. Drupal acts as the backend.
```