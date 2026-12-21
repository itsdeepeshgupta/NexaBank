---
name: keep-documentation-current
description: Use after a substantial change to NexaBank's features, routes/APIs, configuration, data model, workflows, deployment or architecture, to offer and then make a targeted update to the MkDocs site in docs/.
---

# Keep documentation current

The MkDocs site in `docs/` (navigation in `mkdocs.yml`) documents NexaBank from the actual code. Keep it accurate after behavioural changes.

## 1. Decide whether to offer an update

Offer an update when the change does any of the following:

- Adds, removes or changes a feature, page, route or the `/api/chat` contract.
- Changes business rules (validation, money movement, rate limits, prompts).
- Adds or changes configuration: `application.properties`, environment variables, `.env.example`, `docker-compose.yml`, `Dockerfile`.
- Changes the data model: entities, or Flyway migrations in `backend/src/main/resources/db/migration/`.
- Changes CI/CD workflows, deployment or release ordering.
- Changes architecture: new service, dependency, boundary or integration.

Do **not** offer an update for:

- Formatting-only changes (Spotless, whitespace, import order).
- Lock-file or dependency-pin-only changes with no behaviour change.
- Refactors that do not change behaviour, configuration or interfaces.
- Test-only changes, unless they change how tests are run.

## 2. Ask first

Ask exactly: **"Would you like me to update the documentation for this change?"**

If the answer is no, stop.

## 3. Update only the affected pages

| If the change touches… | Update |
|---|---|
| Routes, controllers, `SecurityConfig`, `AccountService` | `docs/components/backend.md`, and `docs/architecture.md` if a boundary or auth rule changed |
| Templates, static assets | `docs/components/frontend.md` |
| `ChatController`, `ChatService`, `ChatRateLimiter`, Ollama settings | `docs/components/ai-assistant.md` |
| Actuator, logging, OpenTelemetry | `docs/components/observability.md` |
| Entities, repositories, migrations | `docs/data-model.md` |
| Config/env vars | `docs/getting-started.md#configuration-reference` and `docs/deployment.md` |
| Dockerfile, Compose, workflows | `docs/deployment.md`, `docs/getting-started.md` |
| New folders or test setup | `docs/repository-guide.md` |
| New page | Add it to `nav` in `mkdocs.yml` and to the "Where to start" table in `docs/index.md` |

Rules:

- Ground every statement in the code and cite real file paths. Never invent endpoints, tables or settings. If something is unclear, say so.
- Explain why and how parts interact. Prefer tables and Mermaid diagrams over long prose.
- Use relative links with valid anchors.
- Never include secrets, tokens, internal URLs, connection strings or personal data. Name secrets only.
- Do not rewrite unaffected pages.

## 4. Verify

```bash
python -m pip install -r docs/requirements.txt
python -m mkdocs build --strict --site-dir _site
```

Fix every warning until the build passes, then delete `_site/`.
