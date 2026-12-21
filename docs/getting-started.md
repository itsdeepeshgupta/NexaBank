# Getting started

There are two ways to run NexaBank locally:

| Option | What runs where | Use it when |
|---|---|---|
| [A. Docker Compose](#option-a-docker-compose-whole-stack) | App, MySQL and Ollama all in containers | You want the whole stack with one command |
| [B. App on the host](#option-b-run-the-app-on-your-host) | App from Maven; MySQL and Ollama wherever you like | You are changing Java code or templates and want fast restarts |

## Prerequisites

| Tool | Version | Needed for |
|---|---|---|
| Docker with Compose v2 | recent | Option A, or to run MySQL/Ollama for option B |
| JDK | 21 (`<java.version>` in `backend/pom.xml`) | Option B and running tests |
| Maven | Not required: use the wrapper `backend/mvnw` (`mvnw.cmd` on Windows), which downloads Maven 3.9.7 | Option B and tests |

## Option A: Docker Compose (whole stack)

1. Create your environment file from the template, then **change the passwords**:

    ```bash
    cp .env.example .env
    ```

    `.env` is git-ignored. The variables it must define are listed in [Configuration](#configuration-reference).

2. Build and start everything:

    ```bash
    docker compose up --build
    ```

3. Open <http://localhost:8080>. You are redirected to `/login`; choose **Create an account** first.

What Compose does, in order (see `docker-compose.yml`):

```mermaid
flowchart LR
    mysql["mysql<br/>(waits for healthcheck)"] --> app["nexabank"]
    ollama["ollama<br/>(waits for healthcheck)"] --> pull["ollama-pull-model<br/>runs: ollama pull $OLLAMA_MODEL"]
    pull -- "completed successfully" --> app
```

* `nexabank` starts only after MySQL answers `mysqladmin ping` **and** the one-shot `ollama-pull-model` container has finished downloading the model. The first start can take several minutes while the model downloads into the `ollama-data` volume. Later starts reuse it.
* MySQL data persists in the `mysql-data` volume. `docker compose down -v` deletes both volumes, which resets all accounts.
* Ports published to your host: `8080` (app) and `11434` (Ollama). MySQL is **not** published, so it is reachable only from inside the `nexabank` network.

!!! note "Base images"
    `backend/Dockerfile` builds from `dhi.io/maven` and `dhi.io/eclipse-temurin` images. If the build fails while pulling them, check that your Docker client can access that registry.

## Option B: Run the app on your host

The app reads its settings from environment variables with defaults in `backend/src/main/resources/application.properties`. With nothing set, it expects:

* MySQL on `localhost:3306`, database `bankappdb`
* Ollama on `http://localhost:11434` with the model `tinyllama`

1. Start MySQL (any MySQL 8 instance) and create an empty database plus a user. Export `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USER` and `MYSQL_PASSWORD` to match. Do not rely on the fallback password in `application.properties`.
2. Optional, for the chat: install Ollama, run `ollama pull <model>`, and set `OLLAMA_MODEL` to that model (and `OLLAMA_URL` if it is not on `localhost:11434`). Without Ollama the app still works; the chat replies with an "unavailable" message.
3. Run the app:

    ```bash
    cd backend
    ./mvnw spring-boot:run          # Windows: mvnw.cmd spring-boot:run
    ```

On startup Flyway creates the tables. Hibernate then **validates** the entities against them (`spring.jpa.hibernate.ddl-auto=validate`), so a schema mismatch stops the app at boot. Running locally like this does **not** attach the OpenTelemetry agent; only the Docker image does.

## Running the tests

```bash
cd backend
./mvnw test        # unit tests only
./mvnw verify      # tests + JaCoCo coverage report in backend/target/site/jacoco/
```

| Test class | What it covers | Needs DB / Ollama? |
|---|---|---|
| `backend/src/test/java/com/example/bankapp/service/AccountServiceTest.java` | Registration validation, deposit/withdraw/transfer rules, rounding, insufficient funds | No: repositories and the password encoder are Mockito mocks |
| `backend/src/test/java/com/example/bankapp/service/ChatRateLimiterTest.java` | One request in flight per user, 10 requests per minute, per-user isolation | No |

There are no controller, integration or Spring-context tests, so neither security rules nor SQL migrations are exercised by `mvn test`.

### Formatting and static analysis

These plugins are configured in `backend/pom.xml` but are **not bound to a build phase**, so they run only when invoked explicitly:

```bash
./mvnw spotless:check      # Google Java Format + unused imports (spotless:apply fixes)
./mvnw checkstyle:check    # google_checks.xml; fails on violations
```

## Configuration reference

All application settings are in `backend/src/main/resources/application.properties`. Values in `${NAME:default}` form can be overridden by the environment variable `NAME`.

| Environment variable | Read by | Default (app) | Purpose |
|---|---|---|---|
| `MYSQL_HOST` | app | `localhost` | Database host (`mysql` inside Compose) |
| `MYSQL_PORT` | app | `3306` | Database port |
| `MYSQL_DATABASE` | app and `mysql` container | `bankappdb` | Database name; the MySQL image creates it on first start |
| `MYSQL_USER` / `MYSQL_PASSWORD` | app and `mysql` container | fallback in `application.properties` | App's DB credentials; the MySQL image creates this user |
| `MYSQL_ROOT_PASSWORD` | `mysql` container and its healthcheck | none | MySQL root password |
| `MYSQL_DB` | nothing in the code | n/a | Present in `.env.example` but not read by the app |
| `OLLAMA_URL` | app | `http://localhost:11434` | Base URL of the Ollama server |
| `OLLAMA_MODEL` | app and `ollama-pull-model` | `tinyllama` (app) | Model name sent to Ollama and pulled by Compose |
| `DDL_AUTO` | app | `validate` | Hibernate schema mode. Keep `validate`, because Flyway owns the schema |
| `SHOW_SQL` | app | `false` | Log SQL statements |

Other settings in the file have no `${…}` placeholder. You can still override them through Spring Boot's normal property sources. The ones worth knowing:

| Property | Value | Effect |
|---|---|---|
| `ollama.connect-timeout-ms` | `5000` | How long the app waits to connect to Ollama |
| `ollama.read-timeout-ms` | `120000` | How long the app waits for a chat answer |
| `spring.threads.virtual.enabled` | `true` | Requests run on Java 21 virtual threads |
| `management.endpoints.web.exposure.include` | `health` | Only the health actuator endpoint is exposed |
