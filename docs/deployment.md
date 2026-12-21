# Deployment

## What exists today

| Artifact | Purpose | Status |
|---|---|---|
| `backend/Dockerfile` | Two-stage image: Maven build (tests skipped) then a JRE 21 runtime with the OpenTelemetry agent; runs as UID `65532`; exposes `8080` | Present |
| `docker-compose.yml` | Local/single-host stack: `nexabank`, `mysql`, `ollama`, `ollama-pull-model` | Present |
| `.github/workflows/deploy-docs.yml` | Publishes **this documentation** to GitHub Pages | Present |
| CI for the application (build, test, image push) | — | **Not present** |
| Kubernetes manifests / Helm | — | **Not present**, although `application.properties` and the `Dockerfile` mention Kubernetes |
| Terraform | — | **Not present**, although `.gitignore` lists Terraform files |
| SonarQube Cloud config | — | **Not present**. Only a `pom.xml` comment says the JaCoCo report is imported by it |

Everything below describes what the repository supports. Any other target environment is outside what the code defines.

## Environments

The only environment defined in code is **local / single host via Docker Compose**. The image tags itself `deployment.environment=dev` through `OTEL_RESOURCE_ATTRIBUTES`. Override that variable for other environments.

## Building the image

```bash
docker build -t nexabank ./backend
```

* Stage 1 (`dhi.io/maven:3.9-jdk21-…`) runs `mvn dependency:go-offline`, then `mvn clean package -DskipTests`. **Tests are not run during the image build**, so run `./mvnw verify` beforehand (see [Getting started](getting-started.md#running-the-tests)).
* Stage 2 (`dhi.io/eclipse-temurin:21-…`) copies the JAR and `otel/opentelemetry-javaagent.jar`, and starts `java -javaagent:… -jar app.jar`.
* `backend/.Dockerignore` excludes `target/`, `.git/`, IDE folders and `.env`. Docker looks for a file named exactly `.dockerignore`. On a case-sensitive filesystem (typical on Linux) the capitalised `.Dockerignore` is not picked up, so these exclusions may not apply there.

## Required configuration and secrets

Names only; never commit values. `.env` is git-ignored.

| Name | Secret? | Consumer |
|---|---|---|
| `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE` | no | app |
| `MYSQL_USER` | no | app, MySQL container |
| `MYSQL_PASSWORD` | **yes** | app, MySQL container |
| `MYSQL_ROOT_PASSWORD` | **yes** | MySQL container |
| `OLLAMA_URL`, `OLLAMA_MODEL` | no | app (`OLLAMA_MODEL` also by `ollama-pull-model`) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | no (may need auth headers in some backends) | OpenTelemetry agent; not set anywhere today |
| `OTEL_RESOURCE_ATTRIBUTES` | no | Override `deployment.environment` / `service.version` per environment |

!!! danger "Change the defaults"
    `.env.example` and the fallback in `application.properties` contain sample database passwords. Replace them in every real environment. The JDBC URL also sets `useSSL=false` and `allowPublicKeyRetrieval=true`, which you should review before using a networked database.

## Release ordering

```mermaid
flowchart LR
    A["1. Database reachable<br/>(MySQL healthy)"] --> C
    B["2. Model available<br/>(ollama pull completed)"] --> C
    C["3. App starts:<br/>Flyway migrates,<br/>Hibernate validates"] --> D["4. Readiness OK<br/>(/actuator/health/readiness)"]
```

1. **Database first.** The app has no retry-on-startup, so MySQL must accept connections before the app boots (Compose enforces this with `service_healthy`).
2. **Model before app** (Compose only). The app does not need the model to start, but Compose makes `nexabank` wait for `ollama-pull-model` so the first chat works.
3. **Migrations run inside app startup.** Schema changes ship in the same image as the entity changes that need them. With more than one replica, the first instance to start migrates and others wait on Flyway's lock. Because Hibernate validates strictly, an *old* instance that restarts after a *new* migration may fail validation if the migration altered mapped columns. Prefer additive migrations.
4. **Readiness** flips once the context is up. Liveness/readiness do not check DB or Ollama (see [Health and observability](components/observability.md)).

Scaling caveats from the code: chat rate limits are per instance (in-memory), and sessions are in the default in-memory store, so multiple replicas need sticky sessions or a shared session store. Neither is configured.

## Documentation site

| Item | Value |
|---|---|
| Workflow | `.github/workflows/deploy-docs.yml` |
| Triggers | Push to `main` touching `docs/**`, `mkdocs.yml` or the workflow; manual `workflow_dispatch` |
| Build | Python 3.11, `pip install -r docs/requirements.txt`, `python -m mkdocs build --strict --site-dir _site` |
| Deploy | `actions/upload-pages-artifact` then `actions/deploy-pages` |
| One-time setup | Settings → Pages → Source: **GitHub Actions** |
