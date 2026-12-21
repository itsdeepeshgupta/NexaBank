# Nexa AI assistant

A chat widget on the dashboard that answers questions about the signed-in customer's own account using a local LLM served by [Ollama](https://ollama.com/). It is **read-only**: it cannot move money, and its system prompt tells it to point users to the dashboard forms.

| Piece | File |
|---|---|
| Endpoint | `backend/src/main/java/com/example/bankapp/controller/ChatController.java` |
| Prompt building and Ollama call | `backend/src/main/java/com/example/bankapp/service/ChatService.java` |
| Per-user throttling | `backend/src/main/java/com/example/bankapp/service/ChatRateLimiter.java` |
| Widget UI | inline script and markup in `backend/src/main/resources/templates/dashboard.html` |
| Model server | `ollama` and `ollama-pull-model` services in `docker-compose.yml` |

## API

`POST /api/chat` (authenticated, CSRF token required in the header)

```json
{ "message": "What was my last transaction?" }
```

Response body is always `{"reply": "<text>"}`:

| Status | When |
|---|---|
| `200` | Normal answer, **and also** for Ollama failures, empty messages and model-not-found, which are returned as friendly `reply` text |
| `429` | The user already has a request in flight (`BUSY`) or has sent 10 requests in the last 60 s (`TOO_MANY`) |

Messages longer than 1000 characters are truncated server-side (the input also has `maxlength="1000"`).

## How a chat request flows

```mermaid
sequenceDiagram
    autonumber
    participant W as Chat widget
    participant C as ChatController
    participant R as ChatRateLimiter
    participant S as ChatService
    participant A as AccountService
    participant O as Ollama

    W->>C: POST /api/chat {message}
    C->>C: truncate to 1000 chars
    C->>R: tryAcquire(username)
    alt BUSY or TOO_MANY
        C-->>W: 429 {reply: "please wait…"}
    else OK
        C->>S: chat(account, message)
        S->>A: getFreshAccount + getRecentTransactions (≤5)
        S->>O: POST {OLLAMA_URL}/api/chat (system + user message)
        O-->>S: {message: {content}}
        S-->>C: reply text (or fallback text on error)
        C->>R: release(username) (in finally)
        C-->>W: 200 {reply}
    end
```

## Prompt design

`ChatService` sends Ollama a two-message conversation with `stream: false` and options `temperature: 0.2`, `num_predict: 200`:

| Message | Content |
|---|---|
| `system` | Fixed rules (`SYSTEM_PROMPT`): answer in 1–3 sentences, do not repeat account details unless asked, never invent figures, say when information is missing, cannot move money |
| `user` | A generated context block (username, current balance, account ID, up to 5 newest transactions with type, amount and date) followed by `My question: <text>` |

The code comment explains why the account data goes in the **user** turn rather than the system prompt: small models follow the user turn far more reliably. The context is built from a fresh DB read, not the session snapshot.

!!! note "Data leaves the app process"
    The username, balance, account ID and recent transactions are sent to whatever server `OLLAMA_URL` points to. In the Compose setup that is the local `ollama` container. Pointing it at a shared or remote Ollama changes where customer data goes.

## Rate limiting

`ChatRateLimiter` keeps a `ConcurrentHashMap<username, state>` in memory:

* **At most one in-flight request per user.** CPU inference can take tens of seconds, and one user could otherwise monopolise the model.
* **At most 10 requests per rolling 60 s window per user.**
* `release()` is called in a `finally` block, so an exception never leaves a user stuck as `BUSY`.

Limitations, inferred from the code: state is per JVM, so limits are not shared across replicas. Entries are never evicted, so the map grows by one small entry per distinct user who has chatted since startup.

## Configuration

| Setting | Source | Default |
|---|---|---|
| `ollama.url` | `OLLAMA_URL` | `http://localhost:11434` (`.env.example` uses the Compose service name) |
| `ollama.model` | `OLLAMA_MODEL` | `tinyllama` in `application.properties`; `.env.example` sets a Qwen 2.5 1.5B model |
| `ollama.connect-timeout-ms` | property | `5000` |
| `ollama.read-timeout-ms` | property | `120000` |

Changing the model under Compose: set `OLLAMA_MODEL` in `.env`. `ollama-pull-model` pulls it before the app starts, and the app sends the same name.

## Failure modes

| Cause | Exception caught in `ChatService` | Reply text |
|---|---|---|
| Blank message | n/a | "Please type a question…" |
| Model not pulled | `HttpClientErrorException.NotFound` | "The AI model '…' is not installed. Run: ollama pull …" |
| Ollama down or slower than the read timeout | `ResourceAccessException` | "AI assistant is unavailable or took too long…" |
| Any other error | `Exception` (logged with stack trace) | "AI assistant ran into an error…" |
| Response without `message.content` | n/a | "Sorry, I couldn't process that." |
| Session expired | n/a (widget side) | Widget shows "Your session has expired. Please sign in again." |
