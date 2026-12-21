# Architecture

NexaBank is a **single deployable** (a Spring Boot fat JAR in a container) with server-side rendered pages. No separate SPA, API gateway, queue or background job exists. The only asynchronous work happens in the browser, where the chat widget calls a JSON endpoint.

## Runtime boundaries

```mermaid
flowchart TB
    subgraph Browser
        Pages["Thymeleaf pages<br/>login · register · dashboard · transactions"]
        Chat["Chat widget JS<br/>(inline in dashboard.html)"]
        Theme["theme.js<br/>(localStorage only)"]
        CDN["Public CDNs<br/>Bootstrap, Bootstrap Icons, Google Fonts"]
    end

    subgraph App["nexabank container (Spring Boot, port 8080)"]
        Sec["Spring Security filter chain<br/>SecurityConfig"]
        BC["BankController<br/>(HTML routes)"]
        CC["ChatController<br/>POST /api/chat"]
        AS["AccountService"]
        CS["ChatService"]
        RL["ChatRateLimiter<br/>(in-memory)"]
        Repo["AccountRepository<br/>TransactionRepository"]
        Fly["Flyway (at startup)"]
        Act["Actuator /actuator/health"]
        OTel["OpenTelemetry Java agent"]
    end

    DB[("MySQL 8.0<br/>accounts, transactions")]
    Ollama["Ollama<br/>POST /api/chat"]
    Collector["OTLP endpoint<br/>(not provided in this repo)"]

    Pages -- "GET pages, POST forms<br/>session cookie + CSRF token" --> Sec
    Chat -- "fetch JSON + X-CSRF header" --> Sec
    Pages -.-> CDN
    Sec --> BC --> AS --> Repo
    Sec --> CC --> RL
    CC --> CS --> AS
    CS -- "HTTP JSON (RestTemplate)" --> Ollama
    Repo -- "JDBC" --> DB
    Fly -- "DDL" --> DB
    OTel -. "OTLP http/protobuf traces" .-> Collector
```

## What crosses each boundary

| Boundary | What crosses it | Format / protocol | Files to change |
|---|---|---|---|
| Browser → app (pages) | `GET /`, `/login`, `/register`, `/dashboard`, `/transactions?page=N`; `POST /login`, `/register`, `/deposit`, `/withdraw`, `/transfer`, `/logout` | HTML form posts with a `_csrf` field; session cookie | `controller/BankController.java`, `config/SecurityConfig.java`, `templates/*.html` |
| Browser → app (chat) | `POST /api/chat` body `{"message": "..."}` → `{"reply": "..."}` | JSON, CSRF token in the header named by the `_csrf_header` meta tag | `controller/ChatController.java`, chat script in `templates/dashboard.html` |
| Browser → public CDNs | Bootstrap 5.3.2 CSS/JS, Bootstrap Icons 1.11.3, Google Fonts | HTTPS | `templates/fragments/layout.html` |
| App → MySQL | Account and transaction reads/writes; row locks (`SELECT … FOR UPDATE`) for money movement | JDBC (`mysql-connector-j`) | `repository/*.java`, `service/AccountService.java`, `application.properties` |
| App → MySQL (startup) | Schema migrations `V1`, `V2` | Flyway | `db/migration/*.sql` |
| App → Ollama | Model name, a system prompt, and a user message containing **the customer's username, balance, account ID and up to 5 recent transactions** | HTTP JSON, `POST {OLLAMA_URL}/api/chat`, `stream: false` | `service/ChatService.java` |
| App → tracing backend | Traces only (metrics and logs exporters are `none`) | OTLP over HTTP/protobuf | `backend/Dockerfile` (`OTEL_*` env vars) |
| Orchestrator → app | Liveness/readiness checks | HTTP `GET /actuator/health`, `/actuator/health/liveness`, `/actuator/health/readiness` | `application.properties` (`management.*`) |

Java paths above are relative to `backend/src/main/java/com/example/bankapp/`; templates and properties live under `backend/src/main/resources/`.

## One request end to end: a transfer

What happens when a signed-in user submits the **Transfer money** form on the dashboard:

```mermaid
sequenceDiagram
    autonumber
    actor U as User (browser)
    participant S as Spring Security
    participant BC as BankController
    participant AS as AccountService
    participant AR as AccountRepository
    participant TR as TransactionRepository
    participant DB as MySQL

    U->>S: POST /transfer (toUsername, amount, _csrf) + session cookie
    S->>S: Validate CSRF token, load Account principal from session
    S->>BC: transfer(account, toUsername, amount)
    BC->>AS: transferAmount(account, toUsername, amount)
    Note over AS,DB: @Transactional: one DB transaction for the whole method
    AS->>AS: normalize(): round to 2 dp, reject ≤ 0
    AS->>AR: findByUsernameIgnoreCase(recipient)
    AR->>DB: SELECT (case-insensitive username match)
    AS->>AR: findByIdForUpdate(lower id)
    AR->>DB: SELECT … FOR UPDATE
    AS->>AR: findByIdForUpdate(higher id)
    AR->>DB: SELECT … FOR UPDATE
    AS->>AS: check sender balance ≥ amount
    AS->>AR: save(from), save(to)
    AS->>TR: save("Transfer Out", from), save("Transfer In", to)
    AR->>DB: UPDATE accounts, INSERT transactions, COMMIT
    AS-->>BC: null (success) or error message
    BC-->>U: 302 redirect:/dashboard (error as flash attribute)
    U->>BC: GET /dashboard
    BC->>AS: getFreshAccount(principal), re-read from DB
    BC-->>U: dashboard.html with new balance
```

Why it is built this way:

* **Pessimistic locks in ascending ID order.** `AccountRepository.findByIdForUpdate` takes a `PESSIMISTIC_WRITE` lock. `transferAmount` always locks the lower account ID first, so two opposite transfers (A→B and B→A) cannot deadlock. Concurrent deposits to the same account serialize instead of overwriting each other.
* **Errors are values, not exceptions.** Service methods return `null` on success or a user-facing message. The controller puts the message in a flash attribute and redirects (Post/Redirect/Get), so refreshing the page does not resubmit the form.
* **Fresh reads after login.** The `Account` held in the HTTP session is a snapshot from login time. Every page and the chat re-read the row via `getFreshAccount` so balances are never stale.

## Identities and authentication

| Concern | How it works | Code |
|---|---|---|
| User store | The `accounts` table. `Account` implements Spring Security's `UserDetails`; every user has the single authority `ROLE_USER` | `model/Account.java` |
| Login | Spring Security form login at `/login`; `AccountService.loadUserByUsername` looks the user up case-insensitively after trimming | `config/SecurityConfig.java`, `service/AccountService.java` |
| Passwords | BCrypt (`BCryptPasswordEncoder`). Registration limits passwords to 4–72 characters because BCrypt ignores bytes past 72 | `config/SecurityConfig.java`, `AccountService.registerAccount` |
| Usernames | Trimmed and lower-cased at registration; must match `^[a-z0-9._-]{3,30}$`; unique (DB constraint `uk_accounts_username`) | `AccountService.registerAccount`, `V1__…sql` |
| Session | Server-side HTTP session (Spring default). Success redirects to `/dashboard`; logout is `POST /logout` → `/login?logout` | `config/SecurityConfig.java` |
| CSRF | Spring Security default (enabled). Forms get a hidden token from Thymeleaf; the chat sends it as a header read from `<meta name="_csrf">` | `templates/fragments/layout.html`, `templates/dashboard.html` |
| Public routes | `/register`, `/login`, `/css/**`, `/js/**`, `/favicon.ico`, `/error`, `/actuator/**`. Everything else requires authentication | `config/SecurityConfig.java` |
| Authorization | No roles beyond "signed in". Each operation acts only on the principal's own account ID, so a user cannot act on another account except as a transfer recipient | `controller/BankController.java` |
| Service-to-service | The app authenticates to MySQL with `MYSQL_USER`/`MYSQL_PASSWORD`. The Ollama call is unauthenticated | `application.properties`, `service/ChatService.java` |

## Troubleshooting

| Symptom | What to check | Why |
|---|---|---|
| App exits at startup with a Hibernate *schema-validation* error | Did you change an entity without a matching Flyway migration? | `ddl-auto=validate`: Hibernate refuses to start if `Account`/`Transaction` don't match the tables Flyway created |
| App exits at startup with a Flyway error | `flyway_schema_history` in the DB; whether a migration file that already ran was edited | Flyway checksums applied migrations; editing `V1`/`V2` after they ran fails validation. Add a new `V3__…` instead |
| `Communications link failure` at startup | `MYSQL_HOST`/`MYSQL_PORT`; is MySQL up? In Compose, the `mysql` healthcheck | Outside Compose there is no wait-for-DB logic |
| `nexabank` container never starts under Compose | `docker compose logs ollama-pull-model` | The app waits for the model pull to **complete successfully**; a bad `OLLAMA_MODEL` name or no internet blocks it |
| Chat says "AI assistant is unavailable or took too long…" | Is Ollama reachable at `OLLAMA_URL`? Is the model slow on CPU? | `ResourceAccessException`: connect timeout 5 s, read timeout 120 s |
| Chat says "The AI model '…' is not installed" | `ollama list` vs `OLLAMA_MODEL` | Ollama returned 404 for the model name |
| Chat says "I'm still working on your previous question" / "too quickly" (HTTP 429) | Wait, or check `ChatRateLimiter` limits | One in-flight request and 10 requests/minute per user, in memory |
| Chat says "Your session has expired" | Sign in again | An unauthenticated `fetch` is redirected to `/login` and gets HTML, which the widget detects |
| Form posts return 403 | Is the `_csrf` token present? Did a custom form skip `th:action`? | CSRF protection is on; Thymeleaf injects the token only into forms with `th:action` |
| Balance shown looks stale | Is the page reading `account` from `getFreshAccount`? | The session principal is a login-time snapshot |
| Login fails right after registering with mixed-case name | Nothing to fix: usernames are stored lower-case and looked up case-insensitively | `registerAccount` lower-cases; `loadUserByUsername` uses `IgnoreCase` |
| Logs show OTLP export errors | Is an OTLP endpoint configured (`OTEL_EXPORTER_OTLP_ENDPOINT`)? | The image enables the trace exporter but neither the image nor Compose sets an endpoint or runs a collector |
| Pages render unstyled | Can the browser reach the public CDNs? | Bootstrap, icons and fonts are loaded from jsDelivr and Google Fonts, not bundled |
