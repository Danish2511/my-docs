# Monitoring: Health, Metrics and Logs

## Health checks

Add Spring Boot Actuator:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```properties
management.endpoints.web.exposure.include=health,info,prometheus
management.endpoint.health.probes.enabled=true
management.endpoint.health.show-details=when-authorized
```

Endpoints:

| URL | Use |
|---|---|
| `/actuator/health` | Overall status |
| `/actuator/health/liveness` | Kubernetes liveness probe |
| `/actuator/health/readiness` | Kubernetes readiness probe |

Camel contributes its own health checks (route status, consumer health) to Actuator when the Camel health module is on the classpath. Check the [Camel health check documentation](https://camel.apache.org/manual/health-check.html) for the starter and properties for your version.

!!! tip "Fail readiness when it matters"
    A pod whose Kafka consumer cannot connect should not receive traffic or be treated as healthy. Include the consumer's health in readiness.

## Metrics (Prometheus)

```xml
<dependency>
  <groupId>org.apache.camel.springboot</groupId>
  <artifactId>camel-micrometer-starter</artifactId>
</dependency>
<dependency>
  <groupId>io.micrometer</groupId>
  <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Scrape `/actuator/prometheus`. Camel exposes route and exchange metrics (counts, failures, processing time) tagged by route id; this is why a clear `routeId` on every route matters. Enable route-level metrics according to the [Micrometer component docs](https://camel.apache.org/components/next/micrometer-component.html).

Useful things to alert on:

| Signal | Why |
|---|---|
| Failed exchanges rising | Errors in a route |
| Messages arriving in the dead-letter destination | Something is being parked |
| Kafka consumer lag growing | Consumers cannot keep up |
| Route processing time p95 | Slow downstream system |
| Pod restarts | Crash loops |

## Logging

```properties
logging.level.root=INFO
logging.level.com.example.orders=DEBUG
logging.level.org.apache.camel=INFO

# attach route id and exchange id to each log line
camel.main.use-mdc-logging=true
logging.pattern.level=%5p [%X{camel.routeId:-}] [%X{camel.exchangeId:-}]
```

Log with the `log` step and meaningful messages:

```java
.log("Order ${body.id} routed to ${header[kafka.TOPIC]}")
.log(LoggingLevel.ERROR, "Failed ${exchangeId}: ${exception.message}")
```

!!! warning "Do not log secrets or personal data"
    `.log("${body}")` prints everything, including card numbers or personal data. Log identifiers, not whole payloads, in production.

## Debugging running routes (CLI)

While using the CLI in development:

```bash
camel get route        # status and counters
camel get exchange     # in-flight and recent exchanges
camel log              # follow the log
camel trace            # follow messages step by step
camel top route        # busiest routes
```

Run `camel --help` to see the commands your version supports.

## Tracing across services

For distributed tracing, add Camel's OpenTelemetry support and a collector (for example Jaeger or Azure Monitor), so a request can be followed from the HTTP call through Kafka to downstream services.

Next: [Reference: Cheat sheet](../reference/cheat-sheet.md).
