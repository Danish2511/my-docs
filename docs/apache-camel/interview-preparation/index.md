# Interview Preparation

Short, accurate answers. Say the idea in one sentence first, then add a tiny example.

## Basics

**1. What is Apache Camel?**
An open-source integration framework that connects systems using routes, with 300+ components and ready-made Enterprise Integration Patterns.

**2. Is Camel an ESB?**
No. It is a lightweight library you embed in an application (Spring Boot, Quarkus, plain Java). You deploy it like any other service; there is no central bus server.

**3. What is a route?**
A path from one `from` endpoint through steps to one or more `to` endpoints, for example `from("file:inbox").to("kafka:orders")`.

**4. What is an endpoint? A component?**
An endpoint is an address as a URI (`kafka:orders?groupId=g`). A component is the plug-in that creates endpoints for one technology (`camel-kafka`).

**5. What is the CamelContext?**
The runtime container holding routes, components, registry, type converters and error handling. Frameworks create it for you.

**6. What is an Exchange? What is a Message?**
The Exchange is the container that travels through a route: a Message (body + headers), properties, an optional exception and an id. The Message holds the payload and metadata.

**7. Headers vs properties?**
Headers travel with the message to the endpoints (they are sent over HTTP, JMS, Kafka). Properties live only on the exchange, inside the route.

**8. What is a Processor? How do you write custom logic?**
A step that works on the exchange. Use `.process(exchange -> ...)` for small logic or `.bean("name", "method")` for a testable class.

**9. What is the difference between `from` and `to`?**
`from` is a consumer that starts the route. `to` is a producer that sends the message out. A route has one `from` and any number of `to`.

**10. Which DSLs does Camel support?**
Java, YAML and XML are the main ones (plus Kotlin and others). All describe the same routes.

## Patterns and routing

**11. Name some Enterprise Integration Patterns in Camel.**
Content-Based Router (`choice`), Filter, Splitter, Aggregator, Wire Tap, Multicast, Recipient List, Enricher, Idempotent Consumer, Dead Letter Channel, Throttler, Circuit Breaker.

**12. How does `choice` differ from `filter`?**
`choice` selects one of several branches. `filter` lets the message continue only if a condition is true, otherwise it stops there.

**13. Splitter vs aggregator?**
The splitter breaks one message into many (a file into lines). The aggregator groups many into one (collect 10 lines or wait 5 seconds). They are opposites.

**14. What is a wire tap?**
It sends a copy of the message to another endpoint without affecting or waiting for the main flow, typically for audit.

**15. `direct` vs `seda`?**
`direct` is a synchronous call in the same thread. `seda` is an in-memory asynchronous queue with its own thread pool. Both stay inside one JVM.

**16. What is the Simple language?**
Camel's built-in expression language: `${body}`, `${header.x}`, conditions like `${body.total} > 1000`.

**17. What is the idempotent consumer pattern?**
It ignores messages already processed, using an id and a repository, so retries or duplicates do not cause double work.

**18. How do you read a large file without loading it all?**
`split(body().tokenize("\n")).streaming()` processes it part by part.

## Error handling

**19. How does Camel handle errors?**
Through error handlers (default, dead letter channel), `onException` clauses and `doTry/doCatch/doFinally`. Redelivery policies control retries.

**20. What is a dead letter channel?**
A destination for messages that keep failing after retries, so nothing is lost and the main flow continues. Use `useOriginalMessage()` to park the unmodified input.

**21. `handled(true)` vs `continued(true)`?**
`handled(true)`: the error is dealt with, the route stops and the caller sees success. `continued(true)`: the route resumes with the next step after the failing one.

**22. How do you retry with back-off?**
`onException(X.class).maximumRedeliveries(5).redeliveryDelay(1000).useExponentialBackOff()`.

**23. What should you retry and what not?**
Retry transient faults (timeouts, 503). Do not retry permanent ones (validation errors): send them straight to the dead letter.

**24. `doTry` vs `onException`?**
`doTry` handles a few steps locally. `onException` is declared for a route builder or globally and applies wherever the exception type occurs.

## Kafka and messaging

**25. How do you consume from Kafka in Camel?**
`from("kafka:orders?brokers=...&groupId=g&autoOffsetReset=earliest")`. Always set `groupId` explicitly.

**26. How do you keep Kafka messages in order?**
Set the `kafka.KEY` header; records with the same key go to the same partition, and one consumer reads a partition in order.

**27. What happens to offsets when a route fails?**
With auto commit the offset may already be committed, so the message can be skipped. Use `breakOnFirstError=true`, manual commit, and a dead letter channel for control.

**28. How do you make processing safe against duplicates?**
Idempotent consumer with a persistent repository and a business key, plus idempotent downstream writes.

**29. JMS vs Kafka in Camel?**
Both are components. JMS is queue/topic messaging that removes messages when consumed; Kafka is a log where consumers track offsets and can replay.

## Spring Boot, testing, operations

**30. How do you use Camel with Spring Boot?**
Import `camel-spring-boot-bom`, add `camel-spring-boot-starter` and one starter per component, and annotate `RouteBuilder` classes with `@Component`.

**31. How do you configure it differently per environment?**
Properties and environment variables: `camel.component.kafka.brokers=${KAFKA_BROKERS}` plus `{{placeholders}}` in routes.

**32. How do you test a route?**
Send a message to a `direct:` entry with `ProducerTemplate`, replace outputs with `mock:` endpoints (`@MockEndpointsAndSkip`, `AdviceWith`) and assert with `MockEndpoint`.

**33. How do you monitor Camel in production?**
Actuator health checks, Micrometer/Prometheus metrics by route id, structured logs with route and exchange ids, and alerts on the dead-letter destination and consumer lag.

**34. How do you deploy to Kubernetes?**
Build a container image of the Spring Boot jar, push it to a registry (ACR), deploy with a Deployment, Service, ConfigMap and Secret, with readiness and liveness probes.

**35. Camel CLI vs Spring Boot?**
The CLI is for learning and prototypes (no security, not for production). Spring Boot (or Quarkus) is for production services, exported with `camel export`.

**36. What is Camel K / Kamelets?** *(awareness)*
Kamelets are reusable route templates (connectors) you configure by parameters. Camel K is the Kubernetes operator for running integrations. For new projects, check the current Camel documentation; the Camel CLI Kubernetes plugin and Spring Boot or Quarkus container images are the commonly used routes.

## Scenario questions

**37. Design: files arrive by SFTP, must be validated and sent to Kafka. How?**

```text
sftp consumer -> split lines (streaming) -> validate bean -> marshal JSON
              -> to kafka (key = business id)
failures: dead letter -> file/topic, alert on it
```

Mention: `readLock`, `move/moveFailed`, idempotent consumer, secrets from a vault, metrics.

**38. A partner API is slow and sometimes down. What do you do?**
Timeouts, retry with exponential back-off for transient errors, circuit breaker with a fallback, throttler to respect limits, and park failures in a dead letter for replay.

**39. How would you migrate a webMethods flow to Camel?**
Identify the pattern in each flow (trigger, mapping, router, publish), implement each as a route using the equivalent component, keep mappings in tested beans, and mirror error handling with `onException` and a dead letter channel. See [Camel for webMethods developers](../reference/camel-for-webmethods-developers.md).

**40. How do you make an integration idempotent and re-runnable?**
Stable business keys, an idempotent consumer, idempotent writes (upserts), and replay from the dead letter or from Kafka offsets.

## Quick self-check

- [ ] I can draw a route and name every part
- [ ] I can explain headers vs properties
- [ ] I can choose between `choice`, `filter`, `split`, `aggregate`
- [ ] I can design retries and a dead letter channel
- [ ] I can write and test a Kafka route
- [ ] I can describe how it is built, containerised and monitored
