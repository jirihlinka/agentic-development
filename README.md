# Fitness Agent Development Template

## 1. Overview
This Markdown file serves as a **generic scaffold** for building and extending agents or applications within the Fitness Agent project.  It captures the lifecycle from **MVP** to **final release**, outlines the architecture, lists required tools and integrations, and defines test strategies.  Copy or adapt this file when starting a new agent/application – the structure remains largely unchanged, only the feature‑specific details differ.

---

## 2. Development Phases
| Phase | Goal | Deliverables | Key Milestones |
|-------|------|--------------|----------------|
| **MVP** | Deliver core, usable functionality with minimal effort. | Working prototype + basic tests | Code review ✔️, CI pass |
| **Feature Expansion** | Add optional features & polish UX. | Feature branches, integration tests | Branch merge ✔️, regression test pass |
| **Final Release** | Stabilize, document, and ship. | Full docs + end‑to‑end tests | Release candidate ✔️, security audit |

---

## 3. Architecture & Toolset
| Layer | Responsibility | Tools / Libraries |
|-------|---------------|-------------------|
| **Data Layer** | Persistence, caching | `sqlite3`, `redis` (dev), `pydantic` for schemas |
| **API Layer** | REST/GraphQL endpoints | `FastAPI`, `uvicorn` |
| **Agent Core** | Decision logic & orchestration | Custom agent framework (see `fitness_agent/agent.py`), `langchain` for LLM integration |
| **Integration Layer** | External services (Google Fit, Garmin) | `google-api-python-client`, `garminconnect` SDK |
| **Testing** | Unit & acceptance | `pytest`, `hypothesis`, `requests-mock` |
| **CI/CD** | Build, lint, test, deploy | `ruff`, `pytest`, `docker` + GitHub Actions |
| **Monitoring** | Runtime health | `prometheus-client`, `grafana` dashboards |

---

## 4. Remote Services & Integrations
| Service | Purpose | Auth / Credentials |
|---------|----------|---------------------|
| **Google Fit API** | Sync activity data | OAuth2 client ID & secret (stored in `.env`) |
| **Garmin Connect** | Pull health metrics | Username/password + 2FA token (managed via Vault) |
| **OpenAI / Claude** | LLM inference | API key (env var `OPENAI_API_KEY`) |
| **Redis** | Caching & pub/sub | Local dev: `localhost:6379`; prod: managed cluster |
| **PostgreSQL** | Persistent store (optional) | Connection string in `.env` |

> **Tip:** Run a local mock server (`mockserver` or `wiremock`) for external APIs during unit tests to avoid network calls.

---

## 5. Testing Strategy
### Unit Tests
- Target individual functions / classes.
- Use `pytest` with fixtures for dependency injection.
- Aim for **≥90 % line coverage**.

### Acceptance / Integration Tests
- Simulate end‑to‑end flows (e.g., ingesting a Garmin file → LLM processing → database write).
- Use `requests-mock` or local mock servers for external APIs.
- Run in CI on every PR.

### Test Data Generation
- Use `factory_boy` or custom factories for mock entities.
- Store deterministic fixtures in `tests/fixtures/`.

---

## 6. Development Workflow
1. **Create a feature branch** from `main`.
2. Implement code following the architecture diagram.
3. Add unit tests first, run `pytest` locally.
4. Run lint/format: `ruff check . && ruff format .`
5. Push branch → GitHub PR.
6. CI runs lint, tests, and a quick integration test suite.
7. Once approved, merge into `main`.
8. Tag release and deploy to staging.

---

## 7. Continuous Integration (GitHub Actions)
```yaml
name: CI
on:
  pull_request:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: 3.12
      - name: Install dependencies
        run: pip install .[dev]
      - name: Lint & Format
        run: ruff check . && ruff format . --check
      - name: Run Tests
        run: pytest tests/ --cov=fitness_agent
```
> Adjust the `python-version` and dependency installation as needed.

---

## 8. Documentation & Knowledge Base
- Keep README updated with installation, configuration, and usage.
- Store design docs in `docs/` (Markdown or MkDocs).
- Archive run‑time logs and CI reports in `artifacts/`.

---

## 9. Future Enhancements
- Add **Docker Compose** for local dev stack.
- Implement **feature flags** using `launchdarkly` or a simple DB table.
- Extend agent to support **voice commands** via Whisper API.
- Integrate with **HealthKit** on macOS/iOS for cross‑platform data sync.

---

## 10. Versioning & Repository Management
- Use `git flow` or a simple **GitHub Flow**.
- Tag releases with semantic versioning: `vX.Y.Z`.
- Store this template in its own repo (e.g., `fitness-agent-template`).
- Reference it via submodule or copy‑paste when initializing new projects.

---

> **Reminder:** Always keep environment variables out of source control. Store them in `.env.example` and reference a secure vault for production.

---

# End of Template