# Camel for webMethods Developers

If you know webMethods Integration Server, you already know the ideas. Only the names change.

## Concept mapping

| webMethods | Apache Camel | Notes |
|---|---|---|
| Package | Maven project / application | The unit you build and deploy |
| Flow service | **Route** | A sequence of steps |
| Pipeline | **Exchange** (body, headers, properties) | Data moving through the flow |
| Document / IS document type | Message body (POJO, JSON, XML) | Camel uses plain Java or text |
| Trigger (broker/UM, JMS) | Consumer: `from("kafka:...")`, `from("jms:...")` | Starts the route |
| Publish document | Producer: `to("kafka:...")`, `to("jms:topic:...")` | Sends out |
| Adapter / connection | **Component** + endpoint | `file`, `sftp`, `http`, `sql`... |
| File polling port | `from("file:inbox?...")` | See [Files and SFTP](../components/file-and-sftp.md) |
| Scheduler | `timer:` / `scheduler:` / `quartz:` | Time-based start |
| INVOKE | `to(...)`, `bean(...)`, `direct:` | Call something |
| MAP / mapping | `setBody`, `transform`, bean, XSLT | Camel has no graphical mapper |
| BRANCH | `choice().when()...otherwise()` | Content-Based Router |
| LOOP | `split(...)` | Iterate over items |
| REPEAT | `onException` redelivery, `loop(n)` | Retry or repeat |
| SEQUENCE | A normal chain of steps | Implicit in a route |
| EXIT | `stop()` or exception | End the route |
| TRY / CATCH / FINALLY | `doTry / doCatch / doFinally` | See [Error Handling](../error-handling/index.md) |
| Error / exception handling service | `onException`, dead letter channel | Global or per route |
| Universal Messaging pub/sub | Kafka or JMS topics | Same pattern, different broker |
| Global variables / properties | `application.properties`, `{{placeholders}}` | Environment-specific config |
| Deployer (promote between servers) | CI/CD pipeline, Docker image, Helm/YAML | Code-first deployment |
| Integration Server runtime | JVM process (Spring Boot, Quarkus) in a container | One service per app |
| Monitoring in Admin UI | Actuator, Prometheus, logs | You assemble the tooling |

## A webMethods flow as a route

webMethods flow:

```text
TRY
  INVOKE  mapOrder
  BRANCH on /priority
     HIGH:  INVOKE publish to HIGH topic
     other: INVOKE publish to NORMAL topic
CATCH
  INVOKE  logError, parkMessage
```

Camel:

```java
from("kafka:incoming-orders?groupId=mapper")
    .doTry()
        .bean("orderMapper", "map")
        .choice()
            .when(simple("${header.priority} == 'HIGH'")).to("kafka:orders-high")
            .otherwise().to("kafka:orders-normal")
        .end()
    .doCatch(Exception.class)
        .log("Error: ${exception.message}")
        .to("direct:park")
    .end();
```

## What is different

| Topic | webMethods | Camel |
|---|---|---|
| Development | Graphical Designer | Code or YAML in an IDE |
| Packaging | IS packages on a shared server | Self-contained app and container |
| Versioning | Package export / Deployer | Git and CI/CD |
| Scaling | Server clusters | More container replicas |
| Mapping | Visual mapper | Java beans, Simple, XSLT |
| Licensing | Commercial | Open source (Apache 2.0) |
| Cost of a small integration | Heavier | Light, pay with developer skill |

## Strengths you bring

- Your instincts about **retries, idempotency, ordering and dead-letter handling** carry over directly.
- Pub/sub with **Universal Messaging** maps well to Kafka consumer groups.
- Interview answers are stronger when you can say *"in webMethods I would use a trigger; in Camel it is a consumer endpoint"*.

!!! tip "Migration advice"
    Do not translate flow-for-flow. For each flow, name the **pattern** (router, splitter, enricher), then implement that pattern in Camel. The result is shorter and clearer.
