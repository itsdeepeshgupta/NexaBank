# Repository guide

## Source map

| Path | Purpose |
|---|---|
| `docker-compose.yml` | Local stack: app, MySQL 8.0, Ollama, one-shot model pull |
| `.env.example` | Template for the git-ignored `.env` used by Compose |
| `mkdocs.yml`, `docs/` | This documentation site; `docs/requirements.txt` pins MkDocs |
| `.github/workflows/deploy-docs.yml` | Builds and publishes the docs to GitHub Pages |
| `.github/instructions/`, `.github/skills/` | Copilot guidance for keeping the docs current |
| `backend/pom.xml` | Maven build: Spring Boot 3.5 parent, Java 21, dependency version overrides, Spotless, Checkstyle, JaCoCo |
| `backend/mvnw`, `backend/mvnw.cmd`, `backend/.mvn/` | Maven wrapper (downloads Maven 3.9.7) |
| `backend/Dockerfile`, `backend/.Dockerignore` | Container image build |
| `backend/otel/opentelemetry-javaagent.jar` | Vendored OpenTelemetry Java agent (≈26 MB binary committed to git) |
| `backend/src/main/java/com/example/bankapp/BankappApplication.java` | Spring Boot entry point |
| `…/bankapp/config/` | Security filter chain, password encoder, global model attributes |
| `…/bankapp/controller/` | HTML routes (`BankController`) and the chat API (`ChatController`) |
| `…/bankapp/service/` | Business logic (`AccountService`), LLM integration (`ChatService`), throttling (`ChatRateLimiter`) |
| `…/bankapp/repository/` | Spring Data JPA repositories |
| `…/bankapp/model/` | JPA entities `Account`, `Transaction` |
| `backend/src/main/resources/application.properties` | All runtime configuration |
| `backend/src/main/resources/db/migration/` | Flyway SQL migrations |
| `backend/src/main/resources/templates/` | Thymeleaf pages and `fragments/layout.html` |
| `backend/src/main/resources/static/` | `css/bankapp.css`, `js/theme.js` |
| `backend/src/test/java/com/example/bankapp/service/` | Unit tests |
| `README.md` | Empty |
| `LICENSE` | MIT |

## Where to make common changes

| Change | Touch |
|---|---|
| New page or route | `BankController` (or a new controller), a template in `templates/`, and `SecurityConfig` if it must be public |
| New money-movement rule | `AccountService` and `AccountServiceTest`. Keep the lock-then-check-then-write order |
| New transaction type | `AccountService` (writer), `transactions.html` (incoming/outgoing styling), and possibly `ChatService.buildContext` |
| New column or table | New `V{n}__*.sql` migration **and** the entity, in the same change |
| Chat behaviour | `SYSTEM_PROMPT` / `buildContext` in `ChatService`; limits in `ChatRateLimiter` |
| New config value | `application.properties` with `${ENV_NAME:default}`, `.env.example`, and [Getting started → Configuration reference](getting-started.md#configuration-reference) |

## Tests

```bash
cd backend
./mvnw test               # JUnit 5 + Mockito unit tests
./mvnw verify             # also writes the JaCoCo report to target/site/jacoco/index.html
./mvnw -Dtest=AccountServiceTest test   # run one class
```

The suite is pure unit tests with mocked repositories. It needs no database, Ollama or Docker. Not covered by automated tests: controllers and security configuration, the Flyway migrations against real MySQL, pessimistic locking behaviour, `ChatService` (prompt building and Ollama error handling), and templates.

Code style checks (`./mvnw spotless:check`, `./mvnw checkstyle:check`) are configured but not run automatically. See [Getting started](getting-started.md#formatting-and-static-analysis).

## Documentation

```bash
python3 -m venv .venv && source .venv/bin/activate
python -m pip install -r docs/requirements.txt
python -m mkdocs serve
python -m mkdocs build --strict --site-dir _site
```

Add new pages to the `nav` in `mkdocs.yml`; the strict build warns about, and therefore fails on, pages missing from `nav` and on broken links or anchors.
