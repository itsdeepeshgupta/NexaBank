# Web application (backend)

The Spring Boot application in `backend/` (`BankappApplication.java`, artifact `com.example:bankapp`). It serves HTML pages and one JSON endpoint, enforces authentication, and owns all business rules for money movement.

Java paths on this page are relative to `backend/src/main/java/com/example/bankapp/`.

## Responsibilities

* Register users and authenticate them (form login, BCrypt passwords, HTTP session).
* Deposit, withdraw and transfer money with correct concurrency (row locks, one DB transaction per operation).
* Record every balance change as a `Transaction` row and serve a paginated history.
* Expose `POST /api/chat` for the [AI assistant](ai-assistant.md).
* Run Flyway migrations at startup and validate JPA mappings against the schema.

## Key modules

| Module | Role | Notes |
|---|---|---|
| `config/SecurityConfig.java` | Security filter chain and `PasswordEncoder` bean | Public paths, form login, logout; CSRF left at Spring's default (on) |
| `config/GlobalModelAttributes.java` | `@ControllerAdvice` adding `currentUsername` to every view model | Used by the top bar in `fragments/layout.html` |
| `controller/BankController.java` | All HTML routes | Thin: delegates to `AccountService`, turns error strings into model or flash attributes |
| `controller/ChatController.java` | `POST /api/chat` | See [Nexa AI assistant](ai-assistant.md) |
| `service/AccountService.java` | Registration, `UserDetailsService`, deposit/withdraw/transfer, history paging | All business rules live here |
| `repository/AccountRepository.java` | Account lookups, including `findByIdForUpdate` with a pessimistic write lock | Spring Data JPA |
| `repository/TransactionRepository.java` | Paged history and "latest 5" query | Spring Data derived queries |
| `model/Account.java`, `model/Transaction.java` | JPA entities | See [Data model](../data-model.md) |

## Routes

| Method & path | Auth | Handler | Behaviour |
|---|---|---|---|
| `GET /` | yes | `home` | Redirects to `/dashboard` |
| `GET /login` | public | `loginPage` | Renders `login.html`. Shows a banner for `?error`, `?logout` or `?registered` |
| `POST /login` | public | Spring Security | Form fields `username`, `password`. Success goes to `/dashboard`, failure to `/login?error` |
| `GET /register` | public | `registerPage` | Renders `register.html` |
| `POST /register` | public | `register` | Fields `username`, `password`. Success redirects to `/login?registered`; on error re-renders the form with `error` and the entered username |
| `GET /dashboard` | yes | `dashboard` | Renders `dashboard.html` with a freshly loaded `account` |
| `POST /deposit` | yes | `deposit` | Field `amount`, then redirects to `/dashboard` (error as flash attribute) |
| `POST /withdraw` | yes | `withdraw` | Field `amount`, then redirects to `/dashboard` |
| `POST /transfer` | yes | `transfer` | Fields `toUsername`, `amount`, then redirects to `/dashboard` |
| `GET /transactions?page=N` | yes | `transactions` | 10 rows per page, newest first; an out-of-range `page` is clamped to the last page |
| `POST /logout` | yes | Spring Security | Redirects to `/login?logout` |
| `POST /api/chat` | yes | `ChatController.chat` | JSON chat; see [Nexa AI assistant](ai-assistant.md#api) |
| `GET /actuator/health` (+ `/liveness`, `/readiness`) | public | Actuator | See [Health and observability](observability.md) |

## Business rules (`AccountService`)

| Operation | Validation and messages | Effect on success |
|---|---|---|
| `registerAccount` | Username trimmed and lower-cased, required, `^[a-z0-9._-]{3,30}$`; password required, 4–72 chars; username not already taken (also caught from a `DataIntegrityViolationException` race) | Inserts `Account` with BCrypt hash and balance `0` |
| `deposit` | Amount rounded HALF_UP to 2 dp; must be `> 0` | Balance += amount; inserts `Deposit` transaction |
| `withdraw` | As deposit, plus `Insufficient funds.` if balance < amount | Balance −= amount; inserts `Withdrawal` |
| `transferAmount` | Amount as above; recipient required, not yourself (case-insensitive), must exist; sender balance ≥ amount | Both balances updated; inserts `Transfer Out` (sender) and `Transfer In` (recipient) with the same timestamp |
| `getTransactionPage` | Negative page → 0; page beyond the end → last page | Sorted by `timestamp DESC, id DESC` |
| `getRecentTransactions` | None | Top 5 by `timestamp DESC, id DESC` (used only by the chat) |

Why amounts are normalised before locking: invalid input is rejected without touching the database, which the unit tests verify (`verify(accountRepository, never()).findByIdForUpdate(any())`).

Why validation errors are returned as strings: the controller can show them inline without exception handling, and the HTML `min="0.01"` attributes are only a convenience, because the server re-checks everything.

## Configuration

| Property | Value / source | Effect |
|---|---|---|
| `spring.datasource.*` | `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` | DB connection (SSL disabled in the JDBC URL with `useSSL=false`) |
| `spring.jpa.hibernate.ddl-auto` | `DDL_AUTO`, default `validate` | Hibernate checks, never changes, the schema |
| `spring.flyway.*` | enabled, `baseline-on-migrate=true`, `baseline-version=1` | Migrations run on boot. An existing non-empty schema without Flyway history is baselined at V1 |
| `spring.threads.virtual.enabled` | `true` | Requests run on Java 21 virtual threads, which helps because chat requests block for a long time on Ollama |

Full list: [Getting started → Configuration reference](../getting-started.md#configuration-reference).

## Failure modes

| Failure | What the user sees | Notes |
|---|---|---|
| Invalid amount, insufficient funds, unknown recipient | Red alert on the dashboard | Returned as strings from `AccountService` |
| Non-numeric `amount` posted (bypassing the HTML input) | Spring's error page | `@RequestParam BigDecimal` conversion fails before the service is called |
| Account row deleted while a session is active | Error page | `getFreshAccount` throws `UsernameNotFoundException`; `lock()` throws `IllegalStateException` |
| DB unavailable | Error page on any DB-backed route | No retry logic in the app |
| Two concurrent operations on one account | The second waits for the first's row lock | Pessimistic locking; lock order prevents transfer deadlocks |
