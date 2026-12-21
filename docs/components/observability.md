# Health and observability

## Health endpoints (Spring Boot Actuator)

Configured in `backend/src/main/resources/application.properties`:

| Endpoint | Includes | Intended use |
|---|---|---|
| `GET /actuator/health` | All health indicators (including DB). Details shown only `when-authorized` | General status |
| `GET /actuator/health/liveness` | `livenessState` only | Liveness probe: restart if the app is broken |
| `GET /actuator/health/readiness` | `readinessState` only | Readiness probe: route traffic only when ready |

* `management.endpoints.web.exposure.include=health`: no other actuator endpoint is exposed over HTTP.
* `management.endpoint.health.probes.add-additional-paths=false`: probes exist only under `/actuator/health/...`, not on the main server root as `/livez` or `/readyz`.
* `/actuator/**` is `permitAll()` in `SecurityConfig`, so probes need no session.
* Liveness and readiness deliberately exclude the database and Ollama. A DB outage does not cause restarts. It shows up only in the aggregate `/actuator/health`.

The comments in `application.properties` say these are for Kubernetes probes, but **no Kubernetes manifests exist in this repository**. Docker Compose does not define a healthcheck for the `nexabank` service.

## Metrics

`micrometer-registry-prometheus` is on the classpath (`backend/pom.xml`), but the `prometheus` endpoint is **not exposed** because only `health` is included. Scraping would need `prometheus` added to `management.endpoints.web.exposure.include` (and a decision on whether it should stay public under `/actuator/**`).

## Tracing (OpenTelemetry)

The container image runs the app with the OpenTelemetry Java agent (`backend/otel/opentelemetry-javaagent.jar`, copied in by `backend/Dockerfile`). The agent auto-instruments HTTP server requests, JDBC and outgoing `RestTemplate` calls without code changes.

| Variable (set in `Dockerfile`) | Value | Meaning |
|---|---|---|
| `OTEL_SERVICE_NAME` | `nexabank` | Service name on spans |
| `OTEL_RESOURCE_ATTRIBUTES` | `deployment.environment=dev,service.version=1.0.0` | Resource attributes. Override per environment |
| `OTEL_TRACES_EXPORTER` | `otlp` | Export traces |
| `OTEL_METRICS_EXPORTER` / `OTEL_LOGS_EXPORTER` | `none` | Metrics and logs are not exported |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | `http/protobuf` | OTLP over HTTP |

!!! warning "No exporter endpoint is configured"
    Neither the `Dockerfile` nor `docker-compose.yml` sets `OTEL_EXPORTER_OTLP_ENDPOINT`, and no collector runs in Compose. Traces therefore go to the agent's default endpoint, where nothing listens locally. Set the endpoint in the target environment. The `Dockerfile` comment mentions a Kubernetes override "see the note below", but that note is not present.

Running with `./mvnw spring-boot:run` does not attach the agent.

## Logging

Console only, with pattern `%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n` (`logging.pattern.console`). Despite the comment "Structured logging", this is plain text, not JSON. `ChatService` logs Ollama failures at `ERROR` level with the configured URL and model name.
