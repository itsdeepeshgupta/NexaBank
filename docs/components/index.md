# Components

All application code is a single Spring Boot module in `backend/`. These pages split it by responsibility rather than by deployable:

| Component | Responsibility | Main files |
|---|---|---|
| [Web application (backend)](backend.md) | Routes, security, account and money-movement logic, persistence | `controller/`, `config/`, `service/AccountService.java`, `repository/`, `model/` |
| [User interface (frontend)](frontend.md) | Server-rendered Thymeleaf pages, styling, theme toggle, chat widget | `templates/`, `static/` |
| [Nexa AI assistant](ai-assistant.md) | `POST /api/chat`, prompt construction, Ollama call, per-user rate limiting | `controller/ChatController.java`, `service/ChatService.java`, `service/ChatRateLimiter.java` |
| [Health and observability](observability.md) | Actuator health probes, OpenTelemetry tracing, logging | `application.properties`, `backend/Dockerfile`, `backend/otel/` |

External runtime dependencies, run by `docker-compose.yml`, are **MySQL 8.0** (see [Data model](../data-model.md)) and **Ollama** (see [Nexa AI assistant](ai-assistant.md)).
