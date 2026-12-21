# Data model

MySQL holds two application tables. **Flyway owns the schema** (`backend/src/main/resources/db/migration/`); the JPA entities in `backend/src/main/java/com/example/bankapp/model/` must match it because Hibernate runs in `validate` mode.

```mermaid
erDiagram
    accounts ||--o{ transactions : "account_id"
    accounts {
        BIGINT id PK "AUTO_INCREMENT"
        VARCHAR username UK "lower-case, unique (uk_accounts_username)"
        VARCHAR password "BCrypt hash"
        DECIMAL balance "19,2"
    }
    transactions {
        BIGINT id PK "AUTO_INCREMENT"
        DECIMAL amount "19,2, always positive"
        VARCHAR type "Deposit | Withdrawal | Transfer Out | Transfer In"
        DATETIME timestamp "DATETIME(6), app server local time"
        BIGINT account_id FK "nullable in DDL"
    }
```

## Entities

### `accounts` ↔ `Account`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `BIGINT` | PK, auto-increment | Shown to users as "Account ID" |
| `username` | `VARCHAR(255)` | `NOT NULL`, unique | Stored lower-case by `registerAccount`. Lookups use `findByUsernameIgnoreCase` |
| `password` | `VARCHAR(255)` | `NOT NULL` | BCrypt hash, never plain text |
| `balance` | `DECIMAL(19,2)` | `NOT NULL` | Starts at `0`. Changed only under a `PESSIMISTIC_WRITE` row lock |

`Account` also implements Spring Security's `UserDetails`, so the entity itself is the logged-in principal stored in the HTTP session. The `transactions` collection is `@OneToMany(mappedBy = "account", cascade = ALL, fetch = LAZY)`. No code path deletes accounts, so the cascade is never exercised today.

### `transactions` ↔ `Transaction`

| Column | Type | Constraints | Notes |
|---|---|---|---|
| `id` | `BIGINT` | PK, auto-increment | Shown as "Reference"; also the tie-breaker for ordering |
| `amount` | `DECIMAL(19,2)` | `NOT NULL` | Always positive. Direction comes from `type` |
| `type` | `VARCHAR(255)` | `NOT NULL` | Free-text string, not an enum. Values written by code: `Deposit`, `Withdrawal`, `Transfer Out`, `Transfer In` |
| `timestamp` | `DATETIME(6)` | `NOT NULL` | `LocalDateTime.now()` with no time zone, so it uses the app server's local clock |
| `account_id` | `BIGINT` | FK → `accounts.id` (`fk_transactions_account`) | Nullable in DDL, but always set by the code |

Index `idx_transactions_account_time (account_id, timestamp)` (migration `V2`) serves both the paginated history and the chat's "latest 5" query.

A transfer creates **two rows**, one per side, with the same timestamp and no column linking them. Pairing them afterwards is only possible by heuristics (amount + time).

## Who writes and reads each record

| Record | Written by | Read by |
|---|---|---|
| `accounts` (insert) | `AccountService.registerAccount` | — |
| `accounts.balance` (update) | `AccountService.deposit`, `withdraw`, `transferAmount` (after `findByIdForUpdate`) | `getFreshAccount` (dashboard, chat), `loadUserByUsername` (login) |
| `transactions` (insert only) | Same three methods, in the same DB transaction as the balance update | `getTransactionPage` (`/transactions`), `getRecentTransactions` (chat context) |

Transactions are never updated or deleted. The balance is stored, not derived from the ledger, and no code reconciles the two. They stay consistent because each balance change and its transaction row are written in one `@Transactional` method.

## Migrations

| File | Change |
|---|---|
| `V1__create_accounts_and_transactions.sql` | Baseline: both tables, unique username, FK. Uses `CREATE TABLE IF NOT EXISTS` |
| `V2__index_transactions_by_account_and_time.sql` | Composite index on `(account_id, timestamp)` |

To change the schema: add `V3__description.sql` (never edit an applied file, because Flyway checksums it) **and** update the entity in the same change, or startup validation fails. With `baseline-on-migrate=true, baseline-version=1`, a database that already has tables but no `flyway_schema_history` is marked as V1 and only V2+ run.

## Worked example: one account's lifecycle

Alice registers, deposits, then sends money to Bob (account ID 2):

| Step | Action | `accounts` (Alice, id 1) | New `transactions` rows |
|---|---|---|---|
| 1 | `POST /register` `username= Alice `, password ok | inserted: `username=alice`, `balance=0.00`, `password=<bcrypt>` | — |
| 2 | `POST /login`. Spring loads `alice` case-insensitively; the `Account` is stored in the session | unchanged | — |
| 3 | `POST /deposit amount=100.005` → normalised to `100.01` | row locked, `balance=100.01` | `(100.01, Deposit, t1, account_id=1)` |
| 4 | `POST /transfer toUsername=BOB amount=30` → recipient found case-insensitively; lock id 1 then id 2 | `balance=70.01` (Bob +30.00) | `(30.00, Transfer Out, t2, 1)` and `(30.00, Transfer In, t2, 2)` |
| 5 | `POST /withdraw amount=500` | row locked, balance check fails, nothing is written | — ("Insufficient funds.") |
| 6 | `GET /transactions` | read | Shows the 2 Alice rows, newest first |
| 7 | Chat: "What's my balance?" | read fresh | Context includes balance `70.01` and the 2 rows |

Note on step 5: `withdraw` returns an error string instead of throwing, so the DB transaction commits rather than rolls back. That is safe only because the balance check happens before any entity is modified. Keep that order when changing these methods.
