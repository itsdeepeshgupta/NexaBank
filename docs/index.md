# NexaBank

NexaBank is a demo banking web application. A customer registers, signs in, and can then **deposit**, **withdraw** and **transfer** money between NexaBank accounts, page through their transaction history, and ask **Nexa AI**, a chat assistant backed by a locally hosted LLM, questions about their account.

Everything runs as one Spring Boot service (`backend/`) that renders server-side HTML pages and talks to two dependencies:

| Part | Technology | Where it lives |
|---|---|---|
| Web application (UI and business logic) | Java 21, Spring Boot 3.5, Spring Security, Spring Data JPA, Thymeleaf | `backend/src/main/java/com/example/bankapp/`, `backend/src/main/resources/templates/` |
| Database | MySQL 8.0, schema managed by Flyway | `backend/src/main/resources/db/migration/` |
| AI assistant model | Ollama serving a small open-weights model | `docker-compose.yml` (services `ollama` and `ollama-pull-model`) |
| Tracing | OpenTelemetry Java agent, bundled into the image | `backend/otel/`, `backend/Dockerfile` |

```mermaid
flowchart LR
    Browser -- "HTML forms + JSON /api/chat" --> App["nexabank<br/>(Spring Boot :8080)"]
    App -- "JDBC" --> DB[("MySQL 8.0")]
    App -- "HTTP POST /api/chat" --> LLM["Ollama :11434"]
```

## Where to start

| I want to… | Read |
|---|---|
| Run the app on my machine and run the tests | [Getting started](getting-started.md) |
| Understand how the pieces fit and what crosses each boundary | [Architecture](architecture.md) |
| Change a page, a route or the money-movement rules | [Web application (backend)](components/backend.md) and [User interface (frontend)](components/frontend.md) |
| Change how the AI assistant answers or is rate-limited | [Nexa AI assistant](components/ai-assistant.md) |
| Add a column, table or migration | [Data model](data-model.md) |
| Configure health checks or tracing | [Health and observability](components/observability.md) |
| Build the container image or deploy | [Deployment](deployment.md) |
| Find which folder holds what | [Repository guide](repository-guide.md) |
| Debug something that is broken | [Architecture → Troubleshooting](architecture.md#troubleshooting) |

## About these docs

This site is built with [MkDocs](https://www.mkdocs.org/) and the Material theme from the Markdown files in `docs/`. The navigation is defined in `mkdocs.yml` at the repository root.

### Preview and build locally

Install everything from `docs/requirements.txt` into a virtual environment. Installing packages one at a time is easy to get wrong: without `mkdocs-material` the build fails with *Unrecognised theme name: 'material'*.

```bash
python3 -m venv .venv                 # Debian/Ubuntu: sudo apt install python3-venv first
source .venv/bin/activate             # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r docs/requirements.txt

python -m mkdocs serve                                  # live preview at http://127.0.0.1:8000
python -m mkdocs build --strict --site-dir _site        # the same build CI runs
```

`.venv/` is git-ignored. `--strict` turns every warning (for example a broken link or a missing anchor) into a build failure. `_site/` and `site/` are git-ignored.

### Publishing

The workflow `.github/workflows/deploy-docs.yml` builds the site and publishes it to GitHub Pages whenever a push to `main` changes `docs/`, `mkdocs.yml` or the workflow itself. It can also be started by hand from the **Actions** tab.

!!! warning "One-time setup by a repository admin"
    In the repository's **Settings → Pages**, set **Build and deployment → Source** to **GitHub Actions**. Until this is done the deploy job fails.

### Keeping the docs current

`.github/instructions/copilot-documentation-reminder.instructions.md` and the skill `.github/skills/keep-documentation-current/SKILL.md` tell GitHub Copilot to offer a documentation update after any substantial behaviour, API, configuration, workflow, deployment or architecture change.
